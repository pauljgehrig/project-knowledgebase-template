# Contributions log

One row per drop. A model following `playbooks/contribute.md` appends the
row; `playbooks/distill.md` updates the Status column. Statuses:

- `dropped` (filed, not yet distilled) — may carry a sub-note from
  `contribute.md` step 4, e.g. `dropped — likely dynamic update to
  domains/_<domain>.md` or `dropped — conditional, context-split candidate`
- `pending-conflict (static)` (held out of domain pages until the named
  person resolves it)
- `distilled (YYYY-MM-DD)`, or with a suffix: `— dynamic update (superseded
  <ref>)` / `— conditional (context-split)`
- `logged` (web log-only pointer; no file, nothing to distill; terminal)

The Source URL column holds the page URL for web-source contributions
(blank for document drops). A web log-only entry has no file: its File cell
is `—`, its Source URL cell holds the page URL, and the row itself is the
record.

The two rows below are for the example domain pages in `domains/` — delete
them along with `_product.md` / `_research.md` when you replace the
examples with your own content (see `SETUP.md`). Otherwise, this table
starts empty for your project; new rows append at the bottom as
`contribute.md` runs.

| Date | File | Contributor | Domain(s) | Source URL | Status |
|---|---|---|---|---|---|
| 2026-05-10 | 2026-05-10-product-overview.md | (example, from CourtChat) | product |  | distilled (2026-08-29) — seed/example content |
| 2026-07-12 | 2026-07-12-v2-site-role-analysis.md | (example, from CourtChat) | research |  | distilled (2026-08-29) — dynamic update (superseded the 2026-05-10 entry in domains/_research.md); seed/example content |
