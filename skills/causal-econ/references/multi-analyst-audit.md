# Multi-analyst audit

Use this reference when the user wants something like a referee-agent, replication auditor, or sensitivity map.

## Core idea

A result may be sensitive not only to sampling uncertainty or treatment assignment, but also to analyst discretion. The goal is to identify which reasonable implementation choices could change the estimate, interpretation, or credibility of the claim.

## Analyst-discretion nodes

Common nodes to inspect:
- covariate inclusion
- sample restrictions
- missing-data treatment
- package / software implementation
- treatment timing definition
- comparison group construction
- bandwidth/window choices
- weighting and clustering
- outlier handling
- functional form choices

## Reporting template

For each node:
- node:
- baseline choice:
- plausible alternative:
- why alternative is reasonable:
- likely effect on estimate or interpretation:
- risk level: low / medium / high

## Bottom-line labels

- robust across analysts
- modestly sensitive to analyst discretion
- highly sensitive; explicit perturbation analysis recommended

## Referee translation

If a paper is fragile to one high-risk node, do not bury it. Put it near the top of the memo.
