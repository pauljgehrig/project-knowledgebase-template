# Setup — turn this template into your own KB

About 10 minutes. Do these in order; each step's placeholders are marked
`<like this>`.

1. **Fill in the project description.** Replace `<Project>` and the
   `## What is <Project>` section in `README.md`, and the one-liner at the
   top of `START-HERE.md`, `CLAUDE.md`, and `AGENTS.md`, with your project's
   real name and a paragraph on what it is / who it's for.

2. **Decide your domains.** A domain is a topic or workstream people will
   ask questions about — product, engineering, research, whatever splits
   your project's knowledge into natural chunks. There's no fixed list;
   pick what fits. For each domain:
   - Copy `domains/_TEMPLATE.md` to `domains/_<your-domain>.md` and fill it
     in (or leave it mostly empty — it's fine to start thin and grow it via
     `playbooks/contribute.md` + `distill.md` over time).
   - Create a matching `sources/<your-domain>/` folder.

3. **Remove the example content.** Delete `domains/_product.md`,
   `domains/_research.md`, `sources/product/`, and `sources/research/`, and
   the two example rows in `contributions/LOG.md` (keep the header — see
   note in that file). If one of your real domains happens to be "product"
   or "research," you can instead gut the example file's content and keep
   its frontmatter/section skeleton — just make sure none of the CourtChat
   example text survives.

   Not required, but if you have an existing corpus of docs to seed the KB
   with (the way this template's examples were seeded from another
   project's KB), you can distill them the same way: drop each into
   `contributions/`, log it, and run `playbooks/distill.md` — see
   `contributions/LOG.md` in the CourtChat or Emmy project-context KBs for
   what a "seed corpus" batch of log rows looks like.

4. **Update `START-HERE.md`'s "What's new" table.** One row per real domain,
   replacing the two example rows. Leave "Status as of" and "Topline" blank
   or provisional until you've run a first real distillation pass.

5. **Update the "Map" line in `CLAUDE.md` and `AGENTS.md`** if you want to
   name your domains explicitly there (optional — both files already point
   readers to `START-HERE.md` for the domain list).

6. **First commit.**

   ```bash
   git add -A && git commit -m "Set up <project> knowledgebase"
   git push
   ```

   If you created this repo via GitHub's "Use this template" button, your
   remote is already your own repo — just push. If you cloned this repo
   directly instead, re-point the remote to your own repo first:
   `git remote set-url origin <your-repo-url>`.

That's it — the KB is live. From here, use `playbooks/contribute.md` to add
knowledge, `playbooks/distill.md` to fold it into domain pages, and
`playbooks/query.md` (automatic, via `CLAUDE.md`/`AGENTS.md`) to ask it
questions.
