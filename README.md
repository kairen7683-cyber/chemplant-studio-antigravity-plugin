# ChemPlant Studio for Antigravity

Rigorous chemical process simulation, thermodynamic property calculations, and industrial equipment sizing directly inside Antigravity — powered by the hosted [ChemPlant Studio](https://chemplantstudio.com) Streamable HTTP MCP server (`https://chemplantstudio.com/mcp`).

No local installation or login is required to start using the free daily tier.

---

## Included MCP Tools (10)

| Tool | Engineering Scope | Standards & Models |
|---|---|---|
| `list_components` | Search 150 Tier-1 simulator components (exact keys, formulas, MW, Tb, supported thermo models) | Core Databank (unlimited free calls) |
| `steam_properties` | Water & steam state properties (`T`, `P`, phase, saturation `Tsat`/`Psat`, `H`, `S`, `ρ`, `Cp`) | IAPWS-IF97 + Pitzer real-gas departure |
| `calc_vle_flash` | Multicomponent VLE / VLLE TP-flash, bubble/dew points, K-values, phase split | PR, SRK, NRTL, NRTL-HOC, UNIFAC, ENRTL |
| `solve_distillation` | Rigorous multistage MESH distillation column (stage profiles, duties, purity, mass/energy closure) | Inside-Out / Naphtali-Sandholm MESH |
| `solve_flowsheet` | Steady-state multi-unit chemical process flowsheets with recycle loops | Sequential-modular + Wegstein acceleration |
| `size_pipe_dp` | Process line sizing, velocity, Reynolds number, Darcy friction factor, and ΔP | ASME B31.3, Churchill (1977) |
| `size_pump` | Centrifugal pump TDH, hydraulic/shaft/motor power, IEC motor selection, NPSHa | API 610 |
| `size_compressor` | Single- or multi-stage real-gas centrifugal compressor head, discharge temperature, and power | API 617, PR/SRK real-gas EOS |
| `design_tema_hex` | Shell-and-tube heat exchanger thermal/hydraulic rating, `U`, LMTD/Ft, ΔP, and FIV check | TEMA / Bell-Delaware |
| `design_column_internals` | Distillation column diameter, flooding %, pressure drop, and weeping/entrainment checks | Fair correlation (Sieve/Valve trays) & Structured packing |

---

## Bundled Skills & Rules

- **`/process-simulation`**: Guided workflow for selecting thermodynamic packages (`PR`/`SRK` vs `NRTL`/`NRTL-HOC`/`UNIFAC` vs `ENRTL` vs `STEAM_IF97`), verifying component keys, running VLE/VLLE flash and rigorous MESH columns, and checking mass/energy closure.
- **`/equipment-sizing`**: Guided workflow for TEMA Bell-Delaware heat exchangers, ASME B31.3 piping ΔP, API 610 pumps, API 617 compressors, and tray/packing column internals.
- **Engineering Guardrails (`rules/AGENTS.md`)**: Ensures the agent executes verified MCP calculations instead of guessing physical properties, reports thermodynamic models and units explicitly, and includes a preliminary-design verification notice.

---

## Usage & Quotas (Free Tier vs. Engineer Pro)

- **Free Daily Tier (no login or API key required)**:
  - `list_components`: Unlimited
  - `steam_properties` & `calc_vle_flash`: 5 calls/day (shared)
  - Process simulations & equipment sizing (`solve_distillation`, `solve_flowsheet`, `size_*`, `design_*`): 2 calls/day (shared)
- **Higher Volume / Commercial Use**:
  - For higher monthly quotas, interactive web flowsheet editing, and Excel/PDF engineering datasheets, visit [ChemPlant Studio Pricing](https://chemplantstudio.com/pricing) and [SDK / API Docs](https://chemplantstudio.com/sdk).
- **Support & Legal**:
  - Support: `support@chemplantstudio.com`
  - Website: https://chemplantstudio.com
  - Privacy Policy: https://chemplantstudio.com/privacy
  - Terms of Service: https://chemplantstudio.com/terms

---

## Engineering Disclaimer

All simulation and sizing outputs are intended for preliminary process engineering, conceptual screening, and cross-checking. Independently verify final detailed designs, mechanical integrity, and process safety decisions with validated commercial software and a qualified Professional Engineer (PE).
