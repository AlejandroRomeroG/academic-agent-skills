# academic-agent-skills

![status](https://img.shields.io/badge/status-active-2ea44f)
![focus](https://img.shields.io/badge/focus-academic%20research-1f6feb)
![skills](https://img.shields.io/badge/skills-6-blueviolet)
![license](https://img.shields.io/badge/license-TBD-lightgrey)

A small collection of reusable AgentSkills for serious academic work.

This repository is built around a simple idea: academic agents should do more than generate polished text. They should help researchers **read better, think more clearly, audit identification, organize notes, and operationalize work in code**.

The skills here were designed for practical research workflows in economics and adjacent quantitative social science.

## What this repo is for

These skills are meant to help with tasks like:
- turning reading into reusable research notes
- stress-testing causal inference designs
- reading drafts like a useful referee
- sharpening academic prose without inflating it
- setting up reproducible work in R or Python

The emphasis is on:
- **clarity over hype**
- **verification over speed**
- **structured criticism over performative harshness**
- **reusable workflows over one-off demos**

## Included skills

### academic-writing
Draft, restructure, revise, and polish academic prose.

Best for:
- abstracts
- introductions
- literature reviews
- referee responses
- academic English rewriting

### causal-econ
Evaluate identification strategies and stress-test empirical credibility.

Best for:
- diff-in-diff and event-study audits
- IV / RDD / synthetic control critique
- robustness planning
- mapping analyst discretion

### research-notes
Create structured paper notes, literature notes, idea notes, and project notes.

Best for:
- paper summaries that are actually reusable
- compare notes across papers
- extension idea capture
- referee-style reading notes

### referee-mode
Read a paper or draft like a serious referee, seminar discussant, or skeptical coauthor.

Best for:
- referee reports
- desk-reject triage
- seminar attack questions
- revision memos

### r-research-workbench
Set up and organize reproducible R research workflows.

Best for:
- project skeletons
- regressions, figures, and tables
- reproducible empirical work in R

### python-research-workbench
Set up and organize reproducible Python research workflows.

Best for:
- project setup
- data cleaning pipelines
- model estimation and replication workflows
- shareable, reproducible Python analysis

## Example use cases

### 1. Reading a paper with future-you in mind
Use:
- `research-notes`
- `causal-econ`

Example:
- summarize the paper
- extract the identification logic
- note the biggest limitation
- record one extension idea worth revisiting later

### 2. Stress-testing a design before writing the paper
Use:
- `causal-econ`
- `referee-mode`

Example:
- run an identification audit
- ask what a skeptical referee would attack first
- list the missing robustness checks before drafting the results section

### 3. Turning a rough draft into cleaner academic prose
Use:
- `academic-writing`

Example:
- rewrite an abstract
- sharpen the contribution paragraph
- downgrade overclaims
- convert Spanish notes into polished academic English

### 4. Building a reproducible empirical workflow
Use:
- `r-research-workbench` or `python-research-workbench`

Example:
- bootstrap a project structure
- separate raw data, scripts, and outputs
- estimate models
- export tables and figures cleanly

### 5. Preparing seminar or referee feedback
Use:
- `referee-mode`
- `research-notes`

Example:
- write a structured referee memo
- separate fatal flaws from repairable issues
- generate seminar questions that actually matter

## Suggested workflow

A natural workflow across these skills looks like this:

1. **research-notes** — read and extract
2. **causal-econ** — audit identification
3. **referee-mode** — prioritize criticism
4. **academic-writing** — rewrite and sharpen
5. **r-research-workbench** or **python-research-workbench** — operationalize the analysis

## Installation

### Inspect the source skills
Browse:
- `skills/`

### Use the packaged `.skill` files
Grab the packaged skills from:
- `dist/`

If your AgentSkills environment supports packaged imports, use the `.skill` files directly.

If you prefer inspecting or editing before import, start from the source folders under `skills/`.

## Repository structure

- `skills/` — source skill folders
- `dist/` — packaged `.skill` files ready to import or share
- `SKILLS.md` — short practical index of the skills

## Who this is for

This repo is especially useful for people doing work like:
- academic research
- applied micro / econometrics
- causal inference
- paper writing and revision
- reading-heavy literature workflows
- reproducible quantitative analysis

## Philosophy

A lot of AI tooling is optimized for speed, spectacle, or generic productivity.

This repo is trying to optimize for something else:
- better judgment
- better criticism
- better research hygiene
- and better interfaces between thinking, writing, and coding

If that sounds like your kind of workflow, these skills should be useful.
