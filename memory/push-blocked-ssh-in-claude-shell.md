---
name: push-blocked-ssh-in-claude-shell
description: git push from Claude's shell here fails on publickey (no ssh-agent); fix is gh auth over https, verified 2026-12-03
metadata:
  type: project
---

Symptom (2026-12-03): `git commit` worked, but `git fetch` / `git push` in the Bash tool
returned `git@github.com: Permission denied (publickey). fatal: Could not read from remote
repository`. `git branch -vv` showed `[origin/main: ahead 2]`.

Root cause: `origin` is SSH (`git@github.com:azizakmal97/anugerah-gemilang-2026.git`) and the
shell has no usable SSH identity. Checked: `SSH_AUTH_SOCK` empty, `ssh-add -l` says "Could not
open a connection to your authentication agent", and `~/.ssh/config` has no `Host github.com`
block, so ssh offered the default key and GitHub rejected it. The owner's VS Code pushes work
because it holds its own credential. Nothing about the repo changed — pushes from Claude's
shell were always going down this path.

Fix (verified: `905f5cb..a06d787 main -> main`, CI green, Pages live):

```bash
gh auth setup-git                                     # once per machine, already done 2026-12-03
git push https://github.com/azizakmal97/anugerah-gemilang-2026.git main
```

`gh auth status` shows azizakmal97 logged in with `repo` and `workflow` scopes over https, so
the push needs no SSH key. Origin is left as SSH so the owner's VS Code keeps working.

**How to apply next time:** commit as normal, then push with the https URL above and verify the
remote sha (`gh api repos/azizakmal97/anugerah-gemilang-2026/commits/main --jq .sha`). The
auto-push hook still fails on SSH, so a commit is not a deploy until this push lands. Never
report the site as updated on a local-only commit.
