# Implementation plan: N(*) store-node wildcard output

## Goal
Add a `.PRINT` wildcard expansion for `N(*)` so that all device store nodes are emitted as columns in print output. This should work for every analysis that uses `fixupOutputVariables` (DC, TRAN, AC, NOISE, HB, MPDE, etc.), with no new `.PRINT` type or outputter.

## Strategy (minimal, wide-table output)
Reuse the existing wildcard expansion mechanism (`removeWildcardVariables`) to expand `N(*)` into all store-node names from the topology's store map. The expansion should produce `N(<storeNode>)` tokens (not bare store-node names) so op resolution stays on the existing `N()`/StoreOp path. This yields a wide table: one column per store node (e.g., `N(M1:gm)`, `N(M2:Vth)`) and the usual row semantics (single row for OP/DC, multiple rows for sweeps/TRAN).

## Planned changes
1) **Add a store-node wildcard helper**
   - Add `getNWildcardList(...)` in `src/IOInterfacePKG/N_IO_OutputMgr.C` alongside `getVWildcardList/getIWildcardList/getPWildcardList`.
   - Inputs: `varString` (pattern), `store_nodes` (store NodeNameMap), `wildcard_list` (output set).
   - Behavior: iterate `store_nodes`, uppercase key for matching, and add names that match `*`/`?`/regex, similar to the V/I/P helpers.

2) **Extend wildcard expansion to recognize N()**
   - Update `removeWildcardVariables(...)` in `src/IOInterfacePKG/N_IO_OutputMgr.C` to handle `varType == "N"` and call `getNWildcardList`.
   - Continue using the existing `makeParamList` + `AllGatherV` pattern to ensure parallel-consistent expansion.

3) **Plumb store map into wildcard expansion**
   - Modify `removeWildcardVariables` signature to accept `store_nodes` (a `NodeNameMap` reference) in addition to `external_nodes`/`branch_vars`.
   - Update `fixupOutputVariables(...)` in `src/IOInterfacePKG/N_IO_OutputMgr.C` to pass `getStoreNodeMap()`.
   - Ensure both call sites (branch current only vs lead + branch) pass the store map.

4) **Deterministic ordering and de-duplication**
   - After `AllGatherV`, consolidate names into a sorted container (e.g., `std::set`) before calling `makeParamList` so CSV headers are deterministic across ranks/runs.
   - Use the same sorted container to de-duplicate store names.
   - If preserving legacy order for V/I/P/W is important, apply sorting only when `varType == "N"`.

5) **Optional safety valve (large expansions)**
   - Consider a limit/opt-in for expansion size to prevent accidental huge outputs (e.g., `.OPTIONS OUTPUT MAX_N_WILDCARD=<N>` or `ENABLE_N_WILDCARD=1`). This is optional but worth noting.

6) **No changes needed in op evaluation**
   - The `InternalVariableOpBuilder` already resolves `N(<name>)` to store nodes via `getStoreNodeMap()` (`src/IOInterfacePKG/N_IO_OpBuilders.C`). No changes required there.

## Files and functions
- `src/IOInterfacePKG/N_IO_OutputMgr.C`
  - `removeWildcardVariables(...)`: add `N` handling + store_nodes parameter.
  - `fixupOutputVariables(...)`: pass store map to wildcard expansion.
  - Add `getNWildcardList(...)` helper.

## Expected behavior
- `.PRINT DC FORMAT=CSV N(*)` expands to `N(<storeNode>)` tokens and prints them as columns.
- Works for any analysis type that calls `fixupOutputVariables`.
- Parallel runs remain consistent via `AllGatherV` (same as existing V/I/P wildcard logic).

## Edge cases
- Store node names may include `:` or `.` depending on `Util::separator`. Matching should treat the string as-is (use uppercase for matching, preserve original name when emitting).
- If no store nodes exist, `N(*)` expands to an empty list (should be handled gracefully like other wildcards).

## Tests/validation (manual)
- Run a small netlist with a MOS device:
  - `.PRINT DC FORMAT=CSV N(*)` should include columns like `M1:gm`, `M1:Vth`, etc.
- Verify a transient example with store nodes also expands without error.
- If available, run an AC/noise netlist with `N(*)` to ensure expansion doesn’t regress existing wildcards.

## End-to-end test plan
- DC/OP smoke test: simple MOS netlist with `.PRINT DC FORMAT=CSV N(*)`; confirm headers include store nodes and output is generated.
- Mixed devices: add diode/BJT; confirm union of store-node columns appears in CSV.
- Pattern filtering: `N(m1:*)` or `N(*:gm)` should filter on full store-node names; case-insensitive.
- TRAN/DC sweep: verify multiple rows with stable columns; no errors in output manager.
- AC/NOISE/HB/MPDE: run with `.PRINT <analysis> FORMAT=CSV N(*)`; ensure parsing/op creation works (values reflect DCOP store values).
- No-store-node case: netlist with only passive devices; `N(*)` expands to empty list but output still succeeds.
- Regression: `V(*)/I(*)/P(*)` outputs unchanged in at least one DC/TRAN run.
- Determinism: identical CSV headers across runs and across MPI ranks.

## Notes for implementation agent
- Keep output wide (no pivot).
- Preserve existing wildcard behavior for V/I/P/W unless ordering changes are acceptable.
- Prefer minimal changes confined to `N_IO_OutputMgr.C`.
