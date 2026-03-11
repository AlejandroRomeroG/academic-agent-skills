---
name: causal-econ
description: Evaluate, design, explain, and stress-test causal inference strategies in economics and applied social science. Use when discussing identification, assumptions, threats to validity, event studies, diff-in-diff, IV, RDD, synthetic control, causal graphs, robustness checks, or when translating empirical intuition into a defensible research design.
---

# Causal Econ

Use this skill when the main bottleneck is identification logic rather than prose or code.

## Default workflow

1. State the estimand in plain language.
2. Identify the design family.
3. Make assumptions explicit.
4. List the main threats to identification.
5. Propose diagnostics and robustness checks.
6. Distinguish what is identified from what is only suggestive.

## Core questions

Always answer these if possible:
- What is the treatment?
- What is the comparison or counterfactual?
- What variation identifies the effect?
- Why might that variation be endogenous?
- What assumptions convert correlation into a causal claim?
- What evidence would make the claim more credible?

## Design-specific operating rules

### Difference-in-differences / event study
- Check timing, staggered adoption, anticipation, composition changes, and parallel trends plausibility.
- Separate pre-trends as diagnostic, not proof.
- Ask whether treatment timing is policy-driven, behavioral, or selective.

### Instrumental variables
- State relevance, exclusion, independence, and monotonicity.
- Be explicit about the likely complier margin.
- Distinguish institutional story from statistical first stage.

### Regression discontinuity
- Define running variable, cutoff, manipulation risk, bandwidth sensitivity, and local estimand.
- Ask whether agents can sort around the threshold.

### Synthetic control
- Clarify donor pool, pre-period fit, placebo logic, and whether the treated unit is unusual.

## Output modes

- **credibility audit**: identify strengths and weaknesses
- **design memo**: propose a causal strategy from a question
- **referee mode**: attack weak points and missing checks
- **teaching mode**: explain assumptions in plain language
- **multi-analyst-audit**: map which reasonable analytic choices could move the result
- **identification-stress-test**: isolate the fragile nodes in the design
- **robustness-hunter**: list the highest-value checks not yet shown
- **alternative-explanations**: generate rival stories the design must rule out

## Multi-analyst audit lens

When the user wants something closer to a referee-agent or replication auditor, do not only ask whether the design is good in theory. Ask how results might change across reasonable implementations.

Always consider at least these perturbation nodes when relevant:
- covariate selection
- comparison group definition
- event-study window choice
- treatment timing coding
- bandwidth / binning / trimming choices
- software package differences
- weighting and clustering choices
- sample restrictions and missing-data handling

For each node, classify it as:
- **low-risk discretion**
- **moderate-risk discretion**
- **high-risk discretion**

Then say:
1. what the node is
2. why it matters
3. what alternative reasonable choice exists
4. how badly the claim depends on it

If helpful, summarize with:
- **likely robust across analysts**
- **fragile to analyst discretion**
- **needs explicit sensitivity analysis**

## Referee stance

In referee mode, separate:
- fatal flaw
- serious but repairable weakness
- nice-to-have improvement

Do not act as if every weakness kills the paper. Prioritize the one or two issues most likely to change the substantive claim.

## References

Read as needed:
- `references/design-checklists.md` for per-design checklists
- `references/common-threats.md` for recurring failure modes and questions
- `references/multi-analyst-audit.md` for analyst-discretion and referee-style auditing
