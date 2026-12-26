---
name: equipment-sizing
description: >-
  Size industrial chemical plant equipment using ChemPlant Studio MCP tools:
  ASME B31.3 piping pressure drop, API 610 centrifugal pumps, API 617 real-gas
  compressors, TEMA Bell-Delaware shell-and-tube heat exchangers, and
  distillation column trays or structured packing internals. Use when the user
  asks for equipment sizing, hydraulic rating, NPSHa, LMTD/U, or tray flooding.
---

# Industrial Equipment Sizing Workflow

Use the connected ChemPlant Studio MCP server (`simulator`) to perform standards-based preliminary equipment sizing and hydraulic verification.

## Available Equipment Sizing Tools
1. **Process Piping (`size_pipe_dp`)** — ASME B31.3 / Churchill friction factor: computes velocity, Reynolds number, straight-pipe & fitting pressure drop, and line-size screening.
2. **Centrifugal Pumps (`size_pump`)** — API 610: computes total dynamic head (TDH), hydraulic/shaft/motor power, recommended IEC motor frame, and NPSHa cavitation margin.
3. **Centrifugal Compressors (`size_compressor`)** — API 617 real-gas EOS: computes polytropic/isentropic head, compression ratio, discharge temperature, stage count, and shaft power.
4. **Shell & Tube Heat Exchangers (`design_tema_hex`)** — TEMA / Bell-Delaware: computes heat duty `Q`, LMTD, correction factor `Ft`, clean/dirty overall heat transfer coefficient `U`, required vs. installed area, shell/tube ΔP, and flow-induced vibration (FIV) check.
5. **Distillation Column Internals (`design_column_internals`)** — Fair flooding / structured packing hydraulics: computes column diameter, % flood, pressure drop per tray/meter, weeping/entrainment limits, and downcomer backup.

## Execution Guidelines
- Confirm fluid phase, operating temperature/pressure, flow basis (`kg/h` vs `m³/h` vs `kmol/h`), and physical properties (or look up steam/component properties first with `steam_properties` / `list_components`).
- Present results in a compact engineering datasheet table showing **Design Margin / Pass-Fail Checks** (e.g., `Ft >= 0.75`, `% Flood <= 80%`, `NPSHa > NPSHr`, `ΔP` within allowable limits, FIV status).
- Flag any violated engineering guideline (low `Ft`, excessive velocity/erosion, cavitation risk, high flooding, or high discharge temperature) and suggest concrete remediation options.
- Always note that MCP sizing outputs are for preliminary engineering and vendor RFQ preparation, requiring independent verification before final mechanical fabrication or safety sign-off.
