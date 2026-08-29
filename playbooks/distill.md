# Playbook: distill contributions into domain pages

Audience: any AI model. Run by anyone who wants the domain pages current —
on a schedule if your team keeps one, or on request.

**This is an agent-driven curation model, by design.** There is no fixed
algorithm deciding what gets kept, rewritten, or held — the AI running this
playbook reads each drop, makes a judgment call about how it changes the
domain page's Current thinking, and writes the result in its own words. That
is a deliberate choice: it trades determinism for flexibility (an algorithmic
summarizer would be more consistent run-to-run, but less able to weigh
"is this actually a reversal or just a rewording"). Practically, it means
distillation quality tracks the judgment of whichever AI ran it — read a
distilled page as one competent reading of the sources, not as a verified
transformation. Distillation improves findability and consistency; it is not
a gate on availability — query agents already read `contributions/` directly
per `query.md`, so nothing is invisible while it waits to be folded in.

## Steps

1. **Find undistilled drops.** Files in `contributions/` whose LOG.md Status
   is `dropped` (including `dropped — likely dynamic update...` and
   `dropped — conditional...` sub-notes from `contribute.md` step 4), plus
   any files present in `contributions/` but missing from LOG.md entirely
   (e.g. web uploads). Add LOG.md rows for the missing ones. Skip
   `pending-conflict (static)` rows, but report them to whoever ran this
   playbook, naming who needs to resolve each.

2. **Process each drop, oldest first.**

   a. Read the drop and any Resolution note at its top.

   b. Confirm the domain tag(s); correct LOG.md if the guess was wrong.
      Domain(s) always matches your project's domain vocabulary (see
      `START-HERE.md`) and the folder the file is filed under. A drop about
      the KB itself, team process, or anything cross-cutting gets filed
      under the closest domain, with its nature explained in the
      Sources-table description and the commit body, never a new domain tag.

   c. **Classify any conflict the contribution check missed** (web uploads
      had no check) using the same dynamic/static/conditional taxonomy as
      `contribute.md` step 4:

      - **Dynamic** — rewrite the affected Current-thinking entry. Tag the
        new entry with its current status (usually `[settled]`, or
        `[provisional]` if still draft). Do not delete the entry it
        replaces — retag it `[superseded — see <date> entry below]` and
        leave it in place, so the page keeps its own history. Add a
        cross-reference note in the new entry pointing back at what it
        superseded, and — if the superseded entry touches another domain
        page — a matching cross-reference there too (see the
        `_product.md`/`_research.md` example pair in `domains/` for the
        exact phrasing pattern). This cross-reference is not optional: it's
        what lets a later reader (human or agent) discover a conflict was
        already found and resolved, instead of re-deriving it from prose.
      - **Static** — do not rewrite anything. If a real conflict surfaces
        and you lack the context to resolve it, set Status to
        `pending-conflict (static)`, and add to the domain page's Open
        Questions: `- [ ] ⚠ [static-conflict] <one-line description> —
        needs <contributor> (see contributions/<file>)`. Then move to the
        next drop.
      - **Conditional** — rewrite the Current-thinking entry as an explicit
        context-split ("For <context A>: X. For <context B>: Y.") rather
        than picking a winner. Tag it `[settled]` — the split itself is the
        settled understanding, even though it contains two values.

      Do NOT flag wording differences, framing differences, or minor
      semantic drift as any conflict type — smooth those silently. The
      threshold is: a genuine reversal, a contradicted number or date, or a
      real difference in what should happen next.

   d. **Update `domains/_<domain>.md`:** apply the change from (c); add new
      Open Questions; mark settled ones
      `- [x] ... — settled YYYY-MM-DD, see <source link>`; update
      Assumptions. Update the page's `updated:` frontmatter.

   e. **Move the original:** `git mv contributions/<file> sources/<domain>/<file>`
      (first tagged domain wins for multi-domain drops).
      - **Normal drop (no pre-existing breadcrumb):** add a row to the
        domain page's Sources table:
        `| [<file>](../sources/<domain>/<file>) | <one-line what it is> | <date> |`.
      - **Web snapshot (a Sources breadcrumb row for this file already
        exists on the tagged domain page(s), from `contribute.md`'s Web
        source path):** do NOT add a new row — this avoids a duplicate.
        Instead, on EVERY tagged domain page, repoint the existing
        breadcrumb link from `../contributions/<file>` to
        `../sources/<first-domain>/<file>` (first tagged domain wins),
        fixing the links the move just broke.

   f. Set the LOG.md Status to one of:
      `distilled (YYYY-MM-DD)` (normal) ·
      `distilled (YYYY-MM-DD) — dynamic update (superseded <ref>)` ·
      `distilled (YYYY-MM-DD) — conditional (context-split)` ·
      `logged` (web log-only, unchanged, terminal).

3. **Update `START-HERE.md`.** Refresh the "What's new" table row (Status as
   of + Topline) for every domain touched. Refresh a domain's row only when
   its page's Current thinking or Open Questions changed; a Sources-only
   addition does not bump the row.

4. **Commit and push.**

   ```bash
   git add -A && git commit -m "distill: <files> -> <domains>" && git push
   ```

5. **Report.** Tell whoever ran this what was folded in (naming which
   entries were dynamic/static/conditional), what was flagged
   `pending-conflict (static)` and who owns each, and anything observed but
   not captured.
