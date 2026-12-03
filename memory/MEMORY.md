# Memory Index

One line per lesson. Detail lives in the linked file. Keep entries short — this
index is read at session start, so it must stay skimmable.

Format:

```
- [Short title](file-name.md) — the one-line hook that tells you whether to open it.
```

A note with no line here is a note nobody finds. See `.claude/rules/memory.md`
for what is worth capturing and what is not.

## Lessons

- [Owner asks how, not do it](owner-asks-how-not-do-it.md) — "how do I change X" means give the editor steps and stop, never edit/commit for them.
- [Push blocked in Claude's shell](push-blocked-ssh-in-claude-shell.md) — SSH push fails here; origin now https with gh auth (2026-12-03), so plain `git push origin main` works.
- [Gate exits 1 on soft warn](gate-exit-1-on-soft-warn.md) — check-file-sizes.mjs exit 1 is normal; only exit 2 / 🛑 HARD FAIL is a real breach.
