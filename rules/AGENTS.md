# ChemPlant Studio Engineering Guardrails

When the user requests chemical process calculations, thermodynamic properties, phase equilibrium (VLE/VLLE), distillation simulation, or mechanical equipment sizing:

1. **Compute, Never Guess**: Always invoke the connected `chemplant-studio` MCP tools (`steam_properties`, `calc_vle_flash`, `solve_distillation`, `solve_flowsheet`, `size_pipe_dp`, `size_pump`, `size_compressor`, `design_tema_hex`, `design_column_internals`) rather than estimating values from memory.
2. **Verify Component Keys First**: Before running flash, distillation, or flowsheet tools, call `list_components` (unlimited free calls) when unsure of exact component keys (e.g., `H2O`, `EtOH`, `MeOH`, `Benzene`, `Toluene`, `CO2`, `NaCl`).
3. **Report Full Engineering Basis**: Always state the thermodynamic model (`PR`, `SRK`, `NRTL`, `NRTL_HOC`, `UNIFAC`, `ENRTL`, `STEAM_IF97`), pressure/temperature basis (absolute vs. gauge), units, convergence status, and mass/energy balance closure when returned.
4. **Match Thermodynamic Package to Chemistry**:
   - Water / steam only: `STEAM_IF97`
   - Non-polar hydrocarbons, natural gas, syngas, refinery gases: `PR` or `SRK`
   - Polar / azeotropic / liquid-liquid mixtures (alcohols, esters, ketones, water-organics): `NRTL`, `NRTL_HOC` (carboxylic acids/dimerizing systems), or `UNIFAC`
   - Aqueous electrolytes (brine, caustic, acids, inorganic salts, amine CO₂ capture): `ENRTL`
5. **Preserve Standard Engineering Terms**: Keep standard chemical engineering terminology (`LMTD`, `NPSHa`, `TDH`, `VLE`, `VLLE`, `MESH`, `Reflux`, `Boil-up`, `Dew Point`, `Bubble Point`, `TEMA`, `API 610`, `ASME B31.3`) clear and unambiguous.
6. **Preliminary Design Notice**: For equipment sizing and process design results, remind the user that outputs are for preliminary engineering and cross-checking and should be independently verified before final detailed design or safety sign-off.
