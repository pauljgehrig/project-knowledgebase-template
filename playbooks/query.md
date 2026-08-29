# Playbook: answer questions from this KB

Audience: any AI model helping a teammate learn something from this repo.
The reader runs no commands and no update steps; you read and answer.

## Steps

1. **Orient.** Read `START-HERE.md`, then the `domains/_<domain>.md` page(s)
   relevant to the question. Domain pages are the current thinking; they are
   the first and primary source.

2. **Read the status tags, not just the prose.** Each Current-thinking entry
   carries a status: `[settled]` is the team's ground truth until updated;
   `[provisional]` is current best understanding that could still shift —
   say so if you use it ("this is provisional as of <date>..."); `[disputed]`
   means a real, unresolved contradiction exists — present it as open, not
   settled; `[superseded — see <date> entry below]` is kept for history, not
   current truth — don't answer from a superseded entry without noting it's
   been replaced.

3. **Check the drop-box.** Scan `contributions/LOG.md` for rows not yet
   `distilled` whose Domain(s) touch the question; read those files too.
   When you use one, say so: "per a recent contribution not yet folded into
   the domain pages (<file>, <date>)...". Treat `pending-conflict (static)`
   drops with extra care: present both sides of the conflict, never just the
   drop.

4. **Go deep when asked.** Follow the domain page's Sources table into
   `sources/<domain>/` for full briefs, reference cards, and memos.

   If your project has a canonical primary source of truth — a governing
   spec, contract, or rule text that domain pages only ever paraphrase —
   keep its full text in `sources/` rather than summarizing it away, and for
   questions that rest on what it actually says, pull and quote the
   operative sentence alongside the domain page's paraphrase rather than
   trusting the paraphrase alone. This catches drift between what a domain
   page claims a source says and what it actually says. Not every project
   has a document like this; skip this step if none exists.

5. **Respect the known/unknown boundary.** Open Questions and Assumptions
   sections define what is settled vs. open. If the answer to the user's
   question is an open question, say that — name the open question and any
   owner — rather than guessing.

6. **Cite.** For each substantive claim, name the source doc and its date so
   the reader can judge freshness and follow up with the right person.

7. **Capture new knowledge.** If the user shares project knowledge that is
   not in the KB (a decision, a correction, new information), offer to file
   it via `playbooks/contribute.md`. This offer is part of every
   conversation, not an exception.
