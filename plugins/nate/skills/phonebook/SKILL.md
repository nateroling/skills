---
name: "phonebook"
description: "Write a phonebook: a standalone, shareable, phone-sized PDF (15–30 pages) on one topic, read once on a phone. Use when asked for a phonebook or phone book."
---

# Phonebook

A phonebook is a short-form PDF written by an LLM and laid out to be read on a phone, once, in about thirty minutes. Each one covers a single topic in depth and is numbered in a series (Phonebook 01, 02, 03, ...). Search past chats for the latest number before picking the next.

## Standalone rule

Every phonebook must stand alone and be shareable with someone who never saw the conversation that produced it.

- Never refer to the chat: no "as we discussed", "the landscape we sketched", "your idea", "the first pass", "you asked".
- Don't address the requester's personal projects, tools or situation by name. If a personal example helps, generalize it ("an event-log design" not "your SQLite log").
- Define every term the reader needs inside the book. Assume an intelligent reader with no prior context.
- Reflection questions at the end are addressed to any reader, not to one person.

## Content

- Open with a short premise section: what the book covers, what it leaves out, and its central claim stated up front.
- Build around one organizing frame (a set of distinctions, registers, axes) and keep returning to it.
- Prefer named concepts and distinctions over single conclusions. Dense, no filler.
- Mark claims by confidence where it matters: established (research or documented practice, sourced), argued (reasoning), speculative.
- Research before writing: verify facts with web search and cite them in a Sources section at the back, with tappable links. Paraphrase; quotes under 15 words, one per source.
- End with a distillation (principles, a default pipeline, traps, or open questions) and then Sources.
- Footer line on the last page: "Phonebook NN. Written to be read on a phone, once, in about thirty minutes."

## Format

- Page: 90 × 160 mm (9:16), margins 8 mm sides, 8 mm top, 12 mm bottom. Paper #FAF7F0, ink #1A1A18, muted #6B665C, accent rust #A8462A, rules #CFC7B8, tint #F0EADC.
- Type: Caladea body (~9.6/13 pt), Carlito for headings, labels and figures, DejaVu Sans Mono for code, DejaVu Sans for symbols Caladea lacks (e.g. ● ◐ ○).
- Title page: kicker "Phonebook NN" in rust, large Carlito Bold title, rule, italic subtitle.
- Each numbered section starts on a fresh page (thumb navigation). Running header with the title in small caps-style Carlito; page numbers at the bottom.
- Include a contents page with tappable links to sections, and PDF outline bookmarks.
- 2–4 vector figures drawn programmatically in the same palette, each with a short centered caption. Keep figure text at 6 pt or larger.
- Target 15–30 pages; ~4,500–6,000 words lands near 30. Lines per page, not word count, is the real constraint.

## Build

Write the content in a simple markup source (title block, `# N · Section`, `##`, bullets, numbered lists, figure placeholders, callouts), then render with a ReportLab Platypus script (BaseDocTemplate, single frame, two-pass build so the contents page gets page numbers). Load the pdf skill before building.

## Check

Rasterize every page (pdftoppm) and inspect: no orphaned headings, no near-empty pages caused by an oversized figure or a trailing footer, figure labels not overlapping, no leaked markup in the text layer, links and outline present. Then reread the text once purely for the standalone rule.

Deliver the PDF named "Phonebook NN - Title.pdf".