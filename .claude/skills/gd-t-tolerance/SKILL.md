---
name: gd-t-tolerance
description: Interpret and apply GD&T and dimensional tolerances for drawings, datum selection, feature control frames, inspection, and worst-case or statistical tolerance stacks.
---

# GD&T and Tolerance Analysis

## Workflow

1. Identify the function, assembly interfaces, and inspection requirements.
2. Record nominal dimensions, tolerances, datums, and feature-control frames.
3. Select a datum reference frame that constrains the function's degrees of freedom.
4. Build a dimensional loop for each critical assembly condition.
5. Distinguish worst-case, RSS, Monte Carlo, and measured-distribution analysis.
6. Include material modifiers and maximum/minimum material effects where applicable.
7. Check whether the design intent can be verified with available inspection equipment.

## Tolerance-stack report

- Function and acceptance criterion
- Datum scheme and degrees of freedom
- Dimensioned loop or stack table
- Distribution and correlation assumptions
- Nominal result
- Worst-case and probabilistic minimum/maximum outcomes
- Sensitivity to the largest contributors
- Drawing clarification questions
- Recommended redesign or inspection changes

## Engineering rules

- Follow the applicable ASME or ISO standard and state the edition.
- Do not convert GD&T between ASME and ISO systems without expert review.
- Keep inspection datums and functional datums aligned when possible.
- Avoid over-tolerancing features that do not control a critical function.
- Preserve signed gaps and direction in the stack loop.
- State whether analysis is linearized, independent, or nonlinear.
