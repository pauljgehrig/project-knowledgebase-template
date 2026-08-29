# Playbook: contribute a document

Audience: any AI model (Claude, Codex, or other) helping a teammate add
knowledge to this KB. Follow the steps in order. The goal is a sub-minute
contribution with consistency enforced by this playbook, not by the
contributor.

## Web source path (contribution is a URL)

If the contribution is a website URL rather than a finished document, do this
front-half first, then continue at step 3 below.

**On-page content only.** Do not scan embedded or linked structured sources
(Airtable bases, downloadable datasets, linked PDFs) — out of scope. Only the
legible on-page content is considered.

a. **Fetch the page.** Fetch the URL to markdown. Note the page type
   (article / dataset landing / report wrapper), publisher/org, author(s), and
   publish date.

b. **Judge capture depth — two tiers:**
   - **Snapshot** when the page carries standalone content relevant to a
     domain, or anything the KB might plausibly quote or distill. Extract the
     substance into `contributions/YYYY-MM-DD-<kebab-topic>.md` (date = today)
     with the provenance header below. This is the durable, link-rot-proof
     path. A fetch tool may decline to reproduce copyrighted pages verbatim
     and return a summary instead — so a snapshot is a faithful summary +
     provenance + live link, not a full-text mirror. That's fine; the
     header's Source URL is the canonical original.
   - **Log-only** when the page is a peripheral "see also" pointer you
     wouldn't mind losing. Write no file; the `LOG.md` row plus the domain
     breadcrumb (step d) is the whole record.
   - **Tie-breaker:** if the content would plausibly be quoted or distilled
     into a domain page, snapshot it. If it'd only ever be cited as "see
     also," log-only.

c. **Snapshot provenance header.** A snapshot file starts with:

   ```
   > **Source:** <URL>
   > **Publisher:** <org> · **Author(s):** <names> · **Published:** <YYYY-MM-DD>
   > **Accessed:** <YYYY-MM-DD> (today) · **Why committed:** <one line>
   ```

d. **Append the domain "See also" breadcrumb — always, both tiers.** For each
   domain you tag, add one row to that `domains/_<domain>.md` file's
   `## Sources` table (columns: Doc | What it is | Date). `LOG.md` is not on
   the query retrieval path, so this breadcrumb is what makes the source
   findable.
   - **Snapshot:** Doc = relative link to the `contributions/` file; What it
     is = the why-it-matters one-liner; Date = publish date.
   - **Log-only:** Doc = the external URL directly; What it is = why-it-matters
     + `(external, not snapshotted — live URL, accessed <YYYY-MM-DD>)`; Date =
     publish date.

Then continue at step 3 (Log it). For a **snapshot**, the File cell is the
markdown filename and the Source URL cell is the page URL. For **log-only**,
the File cell is `—`, the Source URL cell is the page URL, and the Status
cell is `logged` (terminal) rather than `dropped` — there is no file, so
there is nothing to distill. Offer distillation (step 8) for snapshots
only — log-only has no file to distill.

## Steps

1. **Take the document as given.** Any finished doc counts: strategy brief,
   research summary, decision memo, meeting readout. No format rules, no
   template, no PR. Markdown preferred; PDF or docx accepted as-is.

2. **File it.** Copy into `contributions/` named
   `YYYY-MM-DD-<kebab-case-topic>.<ext>` (date = today).

3. **Log it.** Append one row to `contributions/LOG.md`:
   `| YYYY-MM-DD | YYYY-MM-DD-topic.md | <contributor name> | <domain> |  | dropped |`
   Domain(s) is your best guess from your project's domain list (see
   `START-HERE.md`). Multiple allowed, comma-separated.

4. **Consistency check — classify before you flag.** Read the
   `domains/_<domain>.md` page(s) you tagged, their Open Questions sections,
   and any other `contributions/` files not yet distilled. If the drop
   conflicts with something already there, classify the conflict before
   deciding what to do — do not flag every difference, and do not
   auto-resolve every conflict either:

   - **Dynamic** — the drop is a true update that should supersede an
     existing entry (a corrected number, a reversed decision, new analysis
     that replaces old analysis). This does not need to be held: note it in
     the log row (`dropped — likely dynamic update to domains/_<domain>.md`)
     and let `distill.md` apply it.
   - **Static** — the drop contradicts a settled entry, but you can't tell
     yet whether the drop or the existing entry is right (competing
     opinions, unverified claim against a confirmed one). This must be
     held: set the log row's Status to `pending-conflict (static)`.
   - **Conditional** — both the drop and the existing entry are true, just
     in different contexts (different states, sites, customer segments,
     time periods). This is not a conflict to resolve by picking a winner —
     note it (`dropped — conditional, context-split candidate`) so
     `distill.md` writes both as an explicit split rather than overwriting
     one with the other.

   Only classify as static/conditional when the disagreement is glaring or
   strategically important — a genuine reversal, a contradicted number or
   date, or a real difference in what should happen next. Wording or framing
   differences are not conflicts; distillation smooths those silently.

5. **If static: resolve now, with the contributor.** They have the context;
   a later distill-runner may not. Ask which statement stands. Record the
   answer as a note at the top of the dropped file:

   ```
   > **Resolution note (YYYY-MM-DD):** supersedes the framing in
   > `domains/_<domain>.md` §Current thinking; that section should be
   > rewritten around this doc's version.
   ```

   If the contributor cannot resolve it, leave the log row as
   `pending-conflict (static)` and add whose input is needed in the note.
   The doc stays readable in `contributions/` but will not be distilled
   until resolved.

6. **Use the moment for clarifications.** If the doc has ambiguous scope, an
   undated decision, or an unstated assumption a reader would trip on, ask
   the contributor and add their answer to the doc (with their approval).
   Keep this brief; it must not turn a 60-second contribution into a review.

7. **Commit to `main` and push.**

   ```bash
   git add contributions/ && git commit -m "contribute: <topic> (<contributor>)" && git push
   ```

8. **Offer distillation.** Ask the contributor: "Want this reflected in the
   domain pages now? I can run `playbooks/distill.md`." If not, it waits for
   the next distillation pass.

## Web-upload path (no AI tool)

A contributor can skip all of the above: use your git host's web UI →
`contributions/` → upload the file → commit. The next distill run handles
logging and consistency for these drops.
