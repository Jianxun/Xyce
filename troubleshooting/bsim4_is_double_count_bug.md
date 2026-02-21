# BSIM4 `IS(Mx)` Double-Count Bug

## Summary

For BSIM4 MOSFET devices, `.PRINT ... IS(Mx)` was reporting approximately **2x** the expected source lead current in a DC sweep test, while `.PRINT ... ID(Mx)` was correct.  
Observed relation before fix:

`IS(Mx) ~= -2 * ID(Mx)` (with `IG(Mx) ~ 0`, `IB(Mx) ~ 0`).

## Reproduction

Testcase:

- `troubleshooting/dc_tb/tb_dc.spice`

Output:

- `troubleshooting/dc_tb/tb_dc.spice.csv`

Example rows before fix:

- `ID = -8.44539302e-05`
- `IS =  1.68907838e-04`

Across the sweep, `avg(IS/(-ID)) = 1.999999927`.

## Root Cause

In BSIM4 lead-current assembly, the source lead current (`IS`) was initialized with `Isource` and then had intrinsic source-current terms added again.

Affected locations:

- `src/DeviceModelPKG/OpenModels/N_DEV_MOSFET_B4.C:8050`
- `src/DeviceModelPKG/OpenModels/N_DEV_MOSFET_B4.C:10949`

Problem pattern (simplified):

1. `leadF[...is] = Isource * numberParallel;`
2. `leadF[...is] += -(ceqdrn - ceqbs + ceqjs + Istoteq) * numberParallel;`

This produced a duplicate source-current contribution in the reported lead current.

## Fix

Use zero initialization for source lead current, then accumulate only the intended equation contributions:

- `leadF[...is] = 0.0;`

Applied in both instance and master load paths:

- `src/DeviceModelPKG/OpenModels/N_DEV_MOSFET_B4.C:8050`
- `src/DeviceModelPKG/OpenModels/N_DEV_MOSFET_B4.C:10949`

## Validation

After fix, running:

- `./xyce-build/src/Xyce troubleshooting/dc_tb/tb_dc.spice`

produces:

- `avg(IS/(-ID)) = 0.999999971`

and representative row:

- `ID = -8.44539302e-05`
- `IS =  8.44539274e-05`

which is consistent with expected current conservation/sign convention.
