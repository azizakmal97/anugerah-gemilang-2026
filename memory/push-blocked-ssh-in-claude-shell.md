---
name: push-blocked-ssh-in-claude-shell
description: SSH push fails from Claude's shell here (no ssh-agent); fixed 2026-12-03 by pointing origin at https with gh auth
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
the push needs no SSH key. `origin` was then switched to https for good, owner-approved
2026-12-03:

```bash
git remote set-url origin https://github.com/azizakmal97/anugerah-gemilang-2026.git
```

Verified with `git fetch origin` (silent, success) and `git push origin main` ("Everything
up-to-date"). The credential comes from `credential.https://github.com.helper`, which
`gh auth setup-git` wrote into the global config.

**How to apply next time:** plain `git push origin main` works from this shell now. After any
push, confirm it landed (`git status -sb` shows no `ahead N`, or
`gh api repos/azizakmal97/anugerah-gemilang-2026/commits/main --jq .sha`). If a push ever fails
on publickey again, the remote was changed back to SSH: push the https URL directly instead of
re-debugging. A commit is not a deploy until the push lands.
