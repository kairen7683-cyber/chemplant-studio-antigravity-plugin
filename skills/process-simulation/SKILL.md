---
name: process-simulation
description: >-
  Run rigorous chemical process simulations, multicomponent VLE/VLLE flash
  calculations, IAPWS-IF97 steam properties, and multistage MESH distillation
  columns using ChemPlant Studio MCP tools. Use when the user asks for bubble/dew
  points, azeotropes, steam tables, distillation column sizing, or flowsheet
  mass and energy balances.
---

# Chemical Process Simulation Workflow

Use the connected ChemPlant Studio MCP server (`simulator`) to execute verified thermodynamic and process calculations.

## Step 1: Resolve Exact Component Keys
- Call `list_components` (unlimited free calls) with a query string to confirm exact component keys, molecular weights, normal boiling points, and supported thermodynamic packages before building any mixture payload.

## Step 2: Select the Appropriate Thermodynamic Package
- **Pure Water / Steam**: Use `steam_properties` (IAPWS-IF97 + Pitzer real-gas departure).
- **Hydrocarbons / Natural Gas / Cryogenic / High-Pressure Gases**: Use `PR` or `SRK`.
- **Polar / Hydrogen-Bonding / Azeotropic / LLE Mixtures** (e.g., Ethanol–Water, Acetone–Chloroform, n-Butanol–Water): Use `NRTL` (or `NRTL_HOC` for associating organic acids such as acetic acid, or `UNIFAC` for uncalibrated organic pairs).
- **Aqueous Electrolytes & Reactive Acid/Alkali/Amine Systems** (e.g., NaCl/NaOH brine, HCl/H₂SO₄, MEA CO₂ capture): Use `ENRTL`.

## Step 3: Execute the Target Calculation
- **Steam / Water State**: Call `steam_properties` with temperature and pressure (absolute).
- **Phase Equilibrium & Azeotrope Check**: Call `calc_vle_flash` with composition, temperature/pressure, and thermodynamic model.
- **Rigorous Multistage Column**: Call `solve_distillation` specifying feed conditions, stage count, feed stage, reflux ratio, distillate/bottoms spec, and pressure profile.
- **Full Multi-Unit Process**: Call `solve_flowsheet` with feed streams, unit operations, connections, and thermodynamic package.

## Step 4: Present Verified Engineering Results
Always summarize in a clear table:
1. Input basis (components, composition basis `mol%` vs `wt%`, T, P, thermodynamic package).
2. Key results (phase split, Bubble/Dew T, distillate/bottoms purities and temperatures, condenser/reboiler duties `Qc`/`Qr`).
3. Solver diagnostics (convergence status, iterations/residual, mass & energy balance closure, and any warnings or BIP provenance notes).
4. Link to interactive web exploration at `https://chemplantstudio.com/flowsheet-simulator/` if the user wants to inspect stage profiles visually.
