# BSIM4 (level 14/54) DC operating point outputs in Xyce

## Where Xyce documents N() access
- `doc/Reference_Guide/M_Device.tex:263` documents BSIM3/BSIM4 N() variables: `gm`, `Vth`, `Vds`, `Vgs`, `Vbs`, `Vdsat`.
- `doc/Reference_Guide/PRINT_Command.tex:541` points back to the MOSFET section for the same list.
- `Xyce -namesfile <file> <netlist>` lists fully-qualified names for N() access (noted in `doc/Reference_Guide/M_Device.tex:275`).

## Where the BSIM4 code exposes N() variables
- In `src/DeviceModelPKG/OpenModels/N_DEV_MOSFET_B4.C:6360`, BSIM4 registers its store nodes via `addStoreNode(...)`:
  - Documented list: `gm`, `Vds`, `Vgs`, `Vbs`, `Vdsat`, `Vth`.
  - Extra store nodes present in code but not called out in the guide: `Gds`, `Cgs`, `Cgd`.

## Example .PRINT usage
```
.print dc N(m1:gm) N(m1:Vth) N(m1:Vdsat) N(m1:Vds) N(m1:Vgs) N(m1:Vbs)
.print dc N(m1:Gds) N(m1:Cgs) N(m1:Cgd)
```

## Relevant source anchors
- Store node registration: `src/DeviceModelPKG/OpenModels/N_DEV_MOSFET_B4.C:6360`
- Store node values filled: `src/DeviceModelPKG/OpenModels/N_DEV_MOSFET_B4.C:6919` (Vds/Vgs/Vbs/Vdsat/Vth) and `src/DeviceModelPKG/OpenModels/N_DEV_MOSFET_B4.C:6924` (Gds/Cgs/Cgd).

## Note on versions
- BSIM4 is level 14 (and 54 for HSPICE compatibility). Code paths are in `src/DeviceModelPKG/OpenModels/N_DEV_MOSFET_B4.C` for v4.6.1 (see file header).
