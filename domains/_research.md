---
domain: research
updated: 2026-08-29
---

> **Example domain page.** Paired with `_product.md` — read that file's header
> first for what this pair is demonstrating. This page's Current-thinking
> section specifically illustrates a **dynamic conflict**: an earlier planning
> assumption (`[superseded]`) that a later analysis (`[settled]`) corrected.
> `playbooks/distill.md` auto-applies dynamic conflicts like this one — it
> rewrites forward rather than holding it for a human, unlike the
> `[static-conflict]` example in `_product.md`. Delete this file (and its
> matching `sources/research/` folder) once you've replaced the examples with
> your own. See `SETUP.md`.

# Research

## Current thinking

2026-05-10 [superseded — see 2026-07-12 entry below]: The original pilot
design plan assumed Cuyahoga County (the larger, felony site) would serve as
the powered site for the primary failure-to-appear (FTA) outcome, with
Garfield Heights (misdemeanor) as a secondary, exploratory site.

2026-07-12 [settled]: A power analysis reversed the assumption above —
**dynamic conflict, auto-resolved** (the new analysis is a true update, not a
competing opinion, so it replaces rather than sits alongside the prior entry;
see `playbooks/distill.md`'s conflict-taxonomy step for why this one wasn't
held for a human). At n=300/arm against Cuyahoga's 14% felony FTA baseline,
the original 12% relative-reduction target has only ~11% power (would need
~4,400/arm); Garfield Heights, needing only ~470/arm for a comparable effect,
is feasible at its volume. Conclusion: **Garfield Heights becomes the powered
FTA site; Cuyahoga becomes the engagement/mechanism site** — this also aligns
the statistical proof point with the go-to-market muni-first strategy (see
`domains/_product.md` Open questions — the `[static-conflict]` positioning
question there is a related but separate, still-open disagreement about
narrative, not resolved by this analysis).

## Open questions

- [ ] Baseline FTA rate for Garfield Heights needs to be computed from its
  historical docket before final per-site targets can be set — owner TBD,
  raised 2026-07-12

## Assumptions

- Defendants who reply to structured prompts are more engaged at baseline
  than non-repliers (selection on engagement) — an observed
  engagement-to-appearance correlation may overstate the true causal effect.
- An opt-in, compensated study captures more motivated participants than a
  scaled opt-out deployment would (external-validity gap).

## Sources

| Doc | What it is | Date |
|---|---|---|
| [2026-07-12-v2-site-role-analysis.md](../sources/research/2026-07-12-v2-site-role-analysis.md) | Power analysis behind the site-role reversal used as this page's conflict-resolution example | 2026-07-12 |
