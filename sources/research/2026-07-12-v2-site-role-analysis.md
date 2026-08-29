> **Example source doc.** Trimmed from a real project KB (CourtChat) to illustrate
> the `sources/<domain>/` layer. This one was chosen specifically because it
> contains a real "an earlier plan assumption got corrected by later analysis"
> moment — useful for showing how the domain page above handles a dynamic
> conflict. Delete this file once you've replaced the example domain pages
> with your own. See `SETUP.md`.

# V2 site-role power analysis (example source)

Original planning assumption: Cuyahoga County (felony, the larger site) would
serve as the powered site for the primary failure-to-appear (FTA) outcome,
with Garfield Heights (misdemeanor) as a secondary/exploratory site.

A power analysis run against actual site baselines reversed this:

- At n=300/arm against Cuyahoga's 14% felony FTA baseline, the plan's 12%
  relative reduction target has only ~11% power (would need ~4,400/arm to be
  adequately powered) — Cuyahoga cannot be the powered FTA site as planned.
- Garfield Heights, at a NYC-comparable 8-percentage-point effect off a ~30%
  municipal baseline, needs only ~470/arm — feasible given Garfield Heights'
  volume (~81k cases/yr).

Conclusion: **Garfield Heights becomes the powered FTA site; Cuyahoga becomes
the engagement/mechanism site** (feelings-of-preparation is where Cuyahoga's
larger n has real power). This flips the original site-role assumption and
aligns the statistical proof point with the go-to-market muni-first strategy.
