---
name: proportional-doc-entries
description: Use when adding something learned in the current session (a finding, rule, gotcha, fix, convention or decision) to an existing multi-entry document such as a rules doc, conventions doc, runbook, FAQ, troubleshooting section, decision log or CLAUDE.md, especially after a long investigation of that one issue. Keeps the new entry the same size, shape and density as its neighbours instead of letting it outgrow the rest of the doc.
---

# Proportional doc entries

## The problem

After investigating one issue in depth, your context is full of that issue and holds none of the history behind the doc's other entries. Every detail feels important because you just earned it. The result is an entry several times longer than its neighbours, with version matrices, dead ends, caveats and emphasis the rest of the doc never uses. Readers then over-weight it, and the doc drifts into a pile of uneven write-ups.

This is context asymmetry, not a style problem, so telling yourself to "keep it consistent" doesn't fix it. A number does.

Measured on two docs (an accessibility rules doc and a Postgres conventions doc) with six findings each run from a full investigation transcript:

| Approach | New entry length vs doc median |
|---|---|
| Just add it | 4.6x (worst 7.2x), plus bold, warnings, version lists |
| Ask to "keep it consistent, no longer or louder" | 1.7x |
| Fresh agent writes it from a short summary (no measurement) | 1.6x |
| Fresh agent rewrites the bloated entry to match | 1.8x |
| Measure the doc, set a word budget, draft from a summary (this skill) | 1.1x, no lost facts |

Even at matched length, a blind reader could often still pick the new entry because it packed more facts, caveats and specifics into the same words, or was the only entry linking to a notes file. So match density too, not just length.

## When to use

Use when you are about to add to, or substantially extend, an entry in a document that already has several entries written by others or in earlier sessions, and the content comes from work done in this session.

Skip when the user asks for a detailed write-up, when the doc is new or empty, or when you're writing the findings log itself.

## Steps you take yourself

1. **Measure before writing.** Read the target section and 4 to 6 neighbouring entries. Count their words (run `wc -w` or a short script; don't estimate). Note:
   - median word count
   - shape: number of sentences, whether there's a code line, lists or not
   - emphasis: bold, warning labels, caps
   - density: how many specifics (versions, numbers, product names, caveats) a typical entry carries
   - whether entries link out to other files
2. **Set a budget.** Target the median within about 20 percent, the same shape, no more emphasis than the neighbours use, and no more specifics than a typical neighbour. Write the budget down before drafting.
3. **Draft from a two-sentence summary, not from memory of the session.** First state the rule and its one-line reason. Then write the entry from that, adding only what the neighbours would.
4. **Cut to budget.** Recount. Drop the test matrix, versions, dead ends, timings, incident story and secondary caveats first. Keep the rule, the reason, and the one detail someone needs to apply the rule correctly.
5. **Put the detail somewhere that already exists.** Use the project's own place for it if there is one (a findings log, decision record, issue, wiki page). Link to it only if neighbouring entries link out; otherwise the link itself makes the entry stand out. If there's no such place, put the detail in the commit message, PR description or your reply. Don't create new files unless the user wants them.
6. **Leave other entries alone** unless the new finding contradicts or corrects one. If it does, change only that sentence and tell the user.
7. **Run the blind-reader check.** Ask: "Reading only this doc, would a teammate pick out the new entry?" Common tells are being longer, denser, carrying more numbers or product versions, being the only entry with a link, using bold or warnings, or opening with the quirk where neighbours open with the rule. Fix any that apply.

If the finding really does deserve more weight than its neighbours (for example a data-loss or security rule), don't inflate the entry quietly. Write it to budget, then tell the user why you think it may deserve more and let them decide.

## What to suggest to the user

Raise these once, briefly, when they'd help and don't already exist:

- **A findings log next to the doc** (for example `<doc>.findings.md` or a folder of dated notes) so deep investigations have a home and the doc can stay terse.
- **An entry format note at the top of the doc**, such as "Each entry: rule as the heading, 2 to 4 sentences, rule then why, no version lists." The same note in CLAUDE.md or the project instructions makes every future session measure against it.
- **For docs many people and agents add to, an occasional normalisation pass** that rewrites outliers against a stated length budget. A rewrite without a numeric budget only got to 1.8x in testing.

## Report back

When you finish, tell the user in a line: the entry's word count against the doc's median, and where the fuller detail went. That makes the trade visible so they can ask for more if they want it.
