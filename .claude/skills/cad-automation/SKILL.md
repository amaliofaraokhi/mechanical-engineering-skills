---
name: cad-automation
description: Create robust parametric CAD models and automation scripts with stable feature names, constraints, reusable inputs, and manufacture-aware design intent.
---

# CAD Automation

## Workflow

1. Identify the CAD platform and available API or scripting environment.
2. Extract the design parameters, interfaces, and expected part variants.
3. Separate fixed references, variable dimensions, and derived values.
4. Build reference geometry before feature-dependent geometry.
5. Preserve topology and feature names when regenerating or updating.
6. Add validation for limits, self-intersections, invalid configurations, and units.
7. Export or inspect a regeneration report and key dimensions.

## Implementation checklist

- Explicit units and conversion helpers
- Parameter table or configuration schema
- Stable names for features and custom properties
- Controlled degrees of freedom
- Regeneration-safe references
- Configuration bounds and invalid-case handling
- Drawing or PMI association
- Export settings and file naming
- Build-in model inspection

## Engineering rules

- Keep dimensions tied to a single source of truth.
- Avoid models whose behavior depends on selection order or internal temporary IDs.
- State the exact CAD version and API.
- Design for the manufacturing process, draft, radii, wall thickness, and tolerances.
- Include mass, center-of-gravity, and material updates when relevant.
- Preserve an intermediate state or undoable operations for interactive scripts.
