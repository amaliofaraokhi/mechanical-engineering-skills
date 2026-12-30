---
name: mechanical-analysis
description: Perform transparent mechanical engineering calculations for loads, stress, deflection, vibration, fatigue, and factor of safety. Use when analyzing parts, assemblies, fasteners, shafts, beams, pressure vessels, or supports.
---

# Mechanical Analysis

## Workflow

1. Restate the problem and required outputs.
2. Identify the relevant load cases, boundary conditions, and free-body diagram.
3. State assumptions and distinguish known values from estimates.
4. Use SI units consistently; include a units check for every result.
5. Calculate with conservative but justified model simplifications.
6. Compare outputs with allowable values, code limits, or test data.
7. Report factors of safety, uncertainty, governing failure mode, and required validation.

## Required result format

- **Problem and design objective**
- **Inputs**: values, units, sources, and assumed values
- **Loads and boundary conditions**
- **Model and assumptions**
- **Equations and calculation trace**
- **Results**
- **Margins and governing failure modes**
- **Sensitivity or limiting assumptions**
- **Recommended next verification**

## Engineering rules

- Never silently change units or significant figures.
- Separate nominal, minimum, maximum, and design values.
- Use consistent sign conventions and state them.
- Check static equilibrium, deflection logic, buckling, fatigue, bearing, and contact behavior only when applicable.
- Do not present a handbook formula as validated for a geometry outside its assumptions.
- Flag missing data rather than inventing it.
- For safety-critical components, state that an independent professional review is required.
