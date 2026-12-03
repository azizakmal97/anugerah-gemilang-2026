---
name: owner-asks-how-not-do-it
description: When the owner asks "how do I change X", answer with the steps — do not make the edit for them
metadata:
  type: feedback
---

When the owner asks a "how do I do this" question (how to change, how to deploy, how to
edit), answer with the steps. Do not edit the file, commit or push. The owner asked
2026-12-03, after a one-word copy change had already been edited and committed:
"broo.. i'm asking u how to do it. not do it for me". The owner works in VS Code / Cursor
on the local folder, so the useful answer is editor steps (open folder, `Ctrl+P` the file,
`Ctrl+G` the line, save, Source Control panel, Commit, Sync Changes), not a GitHub web edit.

**Why:** An edit made for them removes the thing they asked to learn, and it also hides the
lesson — once the file already holds the new value, their editor shows nothing to change.

**How to apply:** If the ask contains "how", "teach me", "mana", "macam mana", give steps and
stop. Offer the doing in one line at the end ("cakap 'buat' kalau nak aku edit"), never as the
opening action. Doing it unasked is only correct when the ask is plainly an instruction.
See [[push-blocked-ssh-in-claude-shell]] for what a local-only commit does to the live site.
