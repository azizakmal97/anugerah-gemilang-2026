---
name: push-blocked-ssh-in-claude-shell
description: git push from Claude's shell here fails with "Permission denied (publickey)", so the commit stays local and the live site does not change
metadata:
  type: project
---

Symptom (2026-12-03): `git commit` succeeded, but `git fetch origin` and `git push` in the
Bash tool both returned `git@github.com: Permission denied (publickey). fatal: Could not read
from remote repository`. `git branch -vv` showed `[origin/main: ahead 1]`.

Root cause: no SSH key usable from the shell this session runs in. The remote is SSH
(`git@github.com:azizakmal97/anugerah-gemilang-2026.git`).

Fix: the owner pushes from VS Code / Cursor (Source Control → Sync Changes), which uses their
own credential. Their push is what makes it live, since GitHub Pages publishes from `main`.

**How to apply next time:** after any commit made from this shell, run `git status -sb` before
reporting. `ahead N` means it is NOT on the remote and the live page has not changed — say so
plainly instead of treating the commit as a deploy. Never claim the site is updated on a
local-only commit.
