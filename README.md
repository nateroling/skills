# skills

Nate's personal Claude Code skills, packaged as one plugin (`nate`) in a plugin marketplace (also `nate`).

## Install

In Claude Code, on any machine:

```
/plugin marketplace add nateroling/skills
/plugin install nate@nate
```

Skills show up as `nate:<skill>`. Get new versions with `/plugin marketplace update nate`, or turn on
auto-update for the marketplace in `/plugin`.

## Skills

- `bubbles`: a stable spatial map of a git repository (files as dots, folders as nested cells) with
  overlays, such as the files a pull request changes. Needs Node 22.18+ and git.
- `proportional-doc-entries`: keeps a new entry in a rules doc, runbook, FAQ or CLAUDE.md the same size and
  shape as its neighbours.
- `phonebook`: writes a phonebook, a standalone, shareable 15–30 page PDF on one topic, laid out
  (90 × 160 mm) to be read once on a phone. Needs Python with ReportLab and poppler-utils (`pdftoppm`).

## Adding a skill

1. Add `plugins/nate/skills/<name>/SKILL.md` (frontmatter `name` and `description`), plus any files it uses.
2. Bump `version` in both `plugins/nate/.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`.
   Installed plugins are cached by version, so a change without a bump won't reach other machines.
3. Check with `claude plugin validate .`, then push.

## Layout

```
.claude-plugin/marketplace.json        the marketplace (lists the one plugin)
plugins/nate/.claude-plugin/plugin.json
plugins/nate/skills/<name>/SKILL.md
```
