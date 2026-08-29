# <Project> Knowledgebase — team knowledgebase

<One or two sentences: what the project is. Replace along with the rest of
this file's placeholders — see SETUP.md.>

This repo is the team's curated, queryable knowledge layer. Route by intent:

- **User asks a question about the project** → follow `playbooks/query.md`.
- **User shares project knowledge, a doc, or a website URL** → follow
  `playbooks/contribute.md` (its Web source path handles URLs). Offer this
  proactively whenever a user shares a decision, finding, direction, or link
  not yet in the KB.
- **User asks to distill, sync, or fold in contributions** → follow
  `playbooks/distill.md`.

Map: `START-HERE.md` (orientation) → `domains/_<domain>.md` (current
thinking, open questions, assumptions per domain — see `START-HERE.md` for
this project's domain list) → `sources/` (full original docs) →
`contributions/` (drop-box; may hold newer-than-pages material).

**`START-HERE.md`, this file, and each domain page's frontmatter are meant
to be loaded once per session as authoritative, cached context** — read them
first and treat them as ground truth for the session rather than
re-verifying them against `sources/` every turn. Only drop back into
`sources/` when a question needs primary-source depth (see
`playbooks/query.md` step 4).
