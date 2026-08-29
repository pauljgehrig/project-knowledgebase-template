> **Example source doc.** Trimmed from a real project KB (CourtChat) to illustrate
> what belongs in `sources/<domain>/` — a full original document, filed by domain,
> that a `domains/_<domain>.md` page cites and links back to. Delete this file
> (and the rest of `sources/product/`) once you've replaced the example domain
> pages with your own. See `SETUP.md`.

# Product overview (example source)

CourtChat is a two-channel SMS service for defendants navigating court.
Intervention participants receive a primary content channel (case updates,
structured educational prompts, human-reviewed Q&A) plus a secondary feedback
channel (post-hearing preparation surveys); control participants receive the
feedback channel only.

Three-horizon vision:
- **1.0** — prove impact via RCT (reminders + explainers + human-reviewed Q&A)
- **2.0** — scale and automate Q&A to cut Legal Support Specialist (LSS) load
  and widen court deployment
- **3.0** — extend to higher-impact legal use cases beyond court navigation

Onboarding is a 3-page web form: name + DOB trigger a docket scrape, the
defendant selects their matching case, then consents to study terms — at
which point onboarding messages fire and the defendant is immediately
block-randomized into intervention or control.

The next product build-out is an expanded admin panel: an operational console
(review queue, user- and message-level drill-downs, pipeline health) plus an
analytics view (onboarding funnel, engagement/retention, outcomes and
cost-savings by court).
