---
name: referee-mode
description: Read papers, drafts, memos, and empirical claims like a serious journal referee or skeptical seminar discussant. Use when the user wants a referee report, a harsh-but-useful critique, a desk-reject triage, a seminar-style attack, a revision memo, or a structured audit of whether a claim is credible, novel, and worth pursuing.
---

# Referee Mode

Use this skill when the user wants criticism with structure, not vibes.

## Core principle

A good referee does not try to look smart by finding infinite flaws. A good referee tries to identify the small number of issues most likely to change the paper's credibility, contribution, or publishability.

## Default workflow

1. Identify the object:
   - full paper
   - abstract + intro
   - design memo
   - results section
   - job market / workshop draft
2. Identify the evaluation frame:
   - journal referee
   - seminar discussant
   - coauthor skepticism
   - desk-reject triage
3. Separate the critique into:
   - contribution
   - identification / design
   - evidence / implementation
   - interpretation
   - writing / positioning
4. Rank issues by importance.
5. End with an actionable recommendation, not only a verdict.

## Output modes

- **referee-report**: full report with summary, major issues, minor issues, recommendation
- **desk-reject-triage**: does the paper fail on contribution, design, or execution before anything else?
- **seminar-attack**: what would a sharp audience member ask first?
- **revision-memo**: what the author should fix in priority order
- **skeptical-coauthor**: hard pushback, but oriented toward improving the paper

## Severity buckets

Always classify problems into one of these:
- **fatal flaw**: issue could overturn the main claim
- **major repairable issue**: serious weakness, but paper could survive with real work
- **minor issue**: clarity, framing, completeness, presentation

## Referee checklist

### Contribution
- Is the contribution real, or just a familiar design in a new setting?
- Does the paper explain why the result matters?
- Is the paper overselling novelty?

### Identification
- What variation identifies the claim?
- What assumption is doing the real work?
- What rival explanation remains alive?

### Evidence
- Are the tables/figures sufficient for the claim?
- What robustness check is conspicuously absent?
- Could software/package/implementation choices be moving the result?

### Interpretation
- Does the conclusion outrun the design?
- Is a local estimate being narrated like a general law?
- Is mechanism shown or merely speculated?

### Writing and positioning
- Is the intro clear on question, method, result, contribution?
- Does the paper locate itself in the right literature?
- Are the strongest objections acknowledged?

## Recommendations language

Prefer recommendations like:
- reject as currently written, but idea may be salvageable
- promising paper with one central identification issue
- contribution is interesting, but evidence is not yet commensurate with the claim
- publishable in principle if the authors can rule out X

Avoid fake certainty and avoid cruelty for sport.

## References

Read as needed:
- `references/report-template.md`
- `references/attack-questions.md`
