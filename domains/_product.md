---
domain: product
updated: 2026-08-29
---

> **Example domain page.** This file (and `_research.md` next to it) is filled
> with real, trimmed content from a live project KB (CourtChat) so the format
> is easy to read cold instead of staring at empty placeholders. It illustrates:
> - **Status tags** on each dated Current-thinking entry — `[settled]`,
>   `[provisional]`, `[disputed]`, `[superseded]` — see `playbooks/distill.md`
>   for what each means and when to use it.
> - The **Open questions** checkbox convention, including the `⚠ [static-conflict]`
>   prefix for an open question that is specifically an unresolved conflict.
> - A **mandatory cross-reference** to another domain page at the exact point a
>   conflict was resolved (see the Open questions section below, and compare
>   with `domains/_research.md`'s matching note).
>
> Everything below this box is real (if lightly trimmed) CourtChat content,
> **not fictional project content of yours** — delete this whole file (and its
> matching `sources/product/` folder) once you've read enough to build your
> own domain pages. See `SETUP.md` for the full checklist. If your project
> happens to have a "product" domain, feel free to gut this file and reuse the
> frontmatter/section skeleton instead of starting from `_TEMPLATE.md`.

# Product

## Current thinking

2026-05-10 [settled]: CourtChat is a two-channel SMS service for defendants
navigating court. Intervention participants receive a primary content channel
(case updates, structured educational prompts, human-reviewed Q&A) plus a
secondary feedback channel (post-hearing preparation surveys); control
participants receive the feedback channel only. The product is framed against
a three-horizon vision: **1.0** proves impact via RCT, **2.0** scales and
automates Q&A to cut Legal Support Specialist (LSS) load, **3.0** extends to
higher-impact legal use cases beyond court navigation.

2026-05-10 [settled]: Onboarding is a 3-page web form — name + DOB trigger a
docket scrape, the defendant selects their matching case, then consents to
study terms — at which point the defendant is immediately block-randomized
into intervention or control.

2026-07-12 [provisional]: The next product build-out is an expanded admin
panel — an operational console (review queue, drill-downs, pipeline health)
plus an analytics view (onboarding funnel, engagement/retention,
cost-savings). Provisional because it's specified but not yet built; treat as
direction, not shipped behavior.

## Open questions

- [ ] ⚠ [static-conflict] Misdemeanor vs. felony **positioning** — external
  narrative could lead muni-only or acknowledge both sites in parallel; this
  contradicts nothing settled yet but two stakeholders hold genuinely
  different views, so it's held rather than silently picking one — needs Paul,
  raised 2026-07-12
- [ ] Roadmap triggers — what pilot outcomes move the product from 1.0 → 2.0,
  and who decides? — unowned, raised 2026-07-12
- [x] V2 pilot **site roles** (which site is the powered FTA site vs. the
  engagement/mechanism site) — settled 2026-07-12, a power analysis reversed
  the original assumption (dynamic conflict, auto-resolved — see
  `domains/_research.md` Current thinking, 2026-07-12 entry, for the full
  analysis and the `[superseded]`-tagged prior entry it replaces)

## Assumptions

- The product's differentiator over reminder-only systems is the full stack —
  case-trajectory updates + structured prompts + human-reviewed Q&A — not
  just hearing reminders.
- Human-in-the-loop Q&A is a 1.0 constraint; automating it is the central 2.0
  bet and gates how far the product can scale.

## Sources

| Doc | What it is | Date |
|---|---|---|
| [2026-05-10-product-overview.md](../sources/product/2026-05-10-product-overview.md) | Product mechanics: two-channel system, onboarding, three-horizon vision, next build-out | 2026-05-10 |
