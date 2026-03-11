---
name: r-research-workbench
description: Set up, organize, and execute reproducible R workflows for academic research. Use when creating or cleaning an R project, installing or checking packages, structuring analysis folders, running regressions, exporting tables or plots, or building a small research pipeline with scripts, Quarto, renv, or targets.
---

# R Research Workbench

Use this skill when the task is operational: make R analysis cleaner, reproducible, and easier to extend.

## Default workflow

1. Identify whether the task is setup, cleaning, analysis, visualization, export, or reproducibility.
2. Prefer a project structure over one-off scripts.
3. Use the simplest stack that fits the task.
4. Keep outputs separate from source scripts and raw data.
5. Record package dependencies when the work matters beyond a one-off exploration.

## Recommended project skeleton

- `data-raw/`
- `data/`
- `R/`
- `outputs/figures/`
- `outputs/tables/`
- `paper/` or `report/`
- `README.md` only if the user wants a human-facing overview

## Operating rules

- Use base datasets for demos; use explicit paths for real projects.
- For install tasks, batch package installs rather than one-by-one bursts.
- Prefer `ggplot2` for publication-style figures.
- Prefer `fixest` or `lm`/`glm` depending on complexity.
- Prefer `modelsummary` for exportable regression tables.
- Suggest `renv` when reproducibility matters.
- Suggest `targets` only when the project is large enough to justify it.

## Typical tasks

### Quick demo
Create a minimal script, generate one figure, save outputs in a dedicated folder.

### Empirical project bootstrap
Create folders, package install block, starter scripts, and a reproducible entrypoint.

### Regression workflow
Load data, clean variables, estimate models, export a clean table, and save at least one diagnostic or presentation plot.

## References

Read as needed:
- `references/project-patterns.md` for folder and file conventions
- `references/package-stacks.md` for package bundles by task
