# mechanical-engineering-skills

Mechanical engineering skills and workflows for Claude.

## Available skills

The repository follows Claude's `.claude/skills/<skill>/SKILL.md` layout.

- [`mechanical-analysis`](.claude/skills/mechanical-analysis/SKILL.md) - loads, stresses, deflections, factors of safety, and assumptions.
- [`gd-t-tolerance`](.claude/skills/gd-t-tolerance/SKILL.md) - GD&T interpretation, datum schemes, and tolerance stacks.
- [`fea-workflow`](.claude/skills/fea-workflow/SKILL.md) - finite-element model planning, verification, and reporting.
- [`cad-automation`](.claude/skills/cad-automation/SKILL.md) - parametric CAD design conventions and automation patterns.
- [`engineering-report`](.claude/skills/engineering-report/SKILL.md) - calculation records, design reviews, and engineering reports.

## Installation

Claude Code can load repository skills from `.claude/skills/`. For Claude.ai projects, place the relevant `SKILL.md` files in the project instructions or upload the skill directories to the project when supported.

```text
.claude/
  skills/
    mechanical-analysis/SKILL.md
    gd-t-tolerance/SKILL.md
    fea-workflow/SKILL.md
    cad-automation/SKILL.md
    engineering-report/SKILL.md
```

This repository is for engineering assistance, not a substitute for licensed professional review. Verify units, governing codes, safety factors, and manufacturing constraints before releasing a design.
