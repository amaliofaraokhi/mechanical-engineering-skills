---
name: fea-workflow
description: Plan, run, verify, and document finite-element analyses for stress, deformation, vibration, buckling, thermal, and coupled mechanical problems.
---

# FEA Workflow

## Workflow

1. Define the objective, acceptance criteria, and governing physical model.
2. Simplify geometry only after identifying retained features and removed details.
3. Define loads, constraints, contact, joints, preloads, and environmental conditions.
4. Select element types and convergence targets appropriate to the physics.
5. Build independent verification models or closed-form checks.
6. Perform mesh convergence and boundary-condition sensitivity studies.
7. Report results with uncertainty, limitations, and post-processing criteria.

## Required report

- Analysis objective and acceptance criteria
- Material properties, source, and temperature dependence
- Geometry and idealizations
- Loads and boundary conditions
- Mesh, element type, and contact formulation
- Verification and convergence evidence
- Result plots with units and legend ranges
- Extracted stresses, displacements, and margins
- Sensitivity and limitations
- Validation plan or test correlation

## Engineering rules

- Do not confuse nodal stress peaks with material capacity.
- Distinguish nominal stress, membrane stress, bending stress, hot spots, and singularities.
- Check units and reaction-force equilibrium.
- Use mesh convergence, not a single visually smooth contour.
- Separate model error, discretization error, and input uncertainty.
- State whether nonlinearities are geometric, material, or contact-related.
- A passing solver run is not validation.
