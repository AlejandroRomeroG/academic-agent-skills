---
name: python-research-workbench
description: Set up, organize, and run reproducible Python workflows for academic and quantitative research. Use when creating a Python project, setting up environments, cleaning data, estimating models, producing figures, running sensitivity checks, or structuring a research pipeline with notebooks, scripts, pandas, statsmodels, scikit-learn, polars, or Quarto.
---

# Python Research Workbench

Use this skill when the task is operational Python research work rather than theory or prose.

## Default workflow

1. Identify whether the task is setup, data cleaning, modeling, visualization, export, replication, or automation.
2. Prefer a project structure over loose notebooks.
3. Keep raw data, processed data, code, and outputs separate.
4. Prefer reproducibility over cleverness.
5. Use the lightest stack that fits the job.

## Recommended project skeleton

- `data_raw/`
- `data/`
- `src/`
- `notebooks/` only if interactive work genuinely helps
- `outputs/figures/`
- `outputs/tables/`
- `env/` or environment spec files only if the user wants local reproducibility
- `README.md` only when useful

## Operating rules

- Prefer scripts for repeatable research and notebooks for exploration or presentation.
- Prefer `pandas` by default; use `polars` or `duckdb` when scale or speed matters.
- Prefer `statsmodels` for transparent econometrics.
- Prefer `linearmodels` when panel or IV structure matters.
- Prefer `matplotlib`/`seaborn` or `plotnine` depending on whether grammar-of-graphics helps.
- Suggest `pyproject.toml` and `requirements.txt` or `environment.yml` when the project should be shareable.
- Suggest `quarto` when the user wants reproducible reports.

## Typical tasks

### Quick demo
Create one script, one figure, and one saved output in a dedicated folder.

### Research project bootstrap
Create folders, environment spec, starter scripts, and clean paths.

### Regression workflow
Load data, construct variables, estimate models, export tables/figures, and save diagnostics.

### Replication / audit workflow
Mirror an existing result, vary key implementation choices, and record what changes.

## References

Read as needed:
- `references/project-patterns.md`
- `references/package-stacks.md`
- `references/reproducibility-checklist.md`
