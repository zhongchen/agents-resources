---
title: pull.ff=only blocks git pull on a branch with local commits
summary: Global pull.ff=only makes `git pull` fail on a branch with local commits
tags: [git, config]
date: 2026-12-14
confidence: confirmed
symptoms:
  - "fatal: Not possible to fast-forward, aborting."
  - "hint: Diverging branches can't be fast-forwarded"
  - "pull.ff=only"
guard: repo-local `git config pull.ff false` plus `git config pull.rebase true` in repos where main takes local commits
---

**Problem:** `git pull` fails on a branch that has its own commits while the
upstream moved ahead. Fast-forward pulls work. The first divergence breaks it,
and it breaks again on every later pull until the branch is rebased or reset.

The full error:

```
hint: Diverging branches can't be fast-forwarded, you need to either:
hint:   git merge --no-ff
hint: or:
hint:   git rebase
fatal: Not possible to fast-forward, aborting.
```

**Cause:** The global config has `pull.ff = only`. That setting permits only a
fast-forward pull. When the local branch and `origin/<branch>` both advanced,
no fast-forward exists, so pull refuses to run.

A common trigger is a repo where you commit straight to `main` for a small
change, then `origin/main` moves on. From then on `git pull` on `main` fails,
which makes the failure look like a repo problem, not a config problem.

`pull.rebase = true` alone does not help. With `pull.ff = only` still set, git
aborts before it reaches the rebase.

**Fix:** Drop the fast-forward-only rule for that repo and rebase instead, so
history stays linear and no merge commit lands:

```
git config pull.ff false
git config pull.rebase true
```

Both keys are needed. `pull.ff false` clears the global `only`. `pull.rebase
true` replays the local commits on top of the upstream branch.

A pull with no local commits still fast-forwards, so this does not add merge
commits in the normal case.

If the working tree has modified tracked files, the rebase refuses to start.
Either commit them, stash them, or set `rebase.autoStash true`. Autostash can
return a conflict when the incoming change touches the same lines, so prefer a
commit or a manual stash.

**Applies to:** git 2.54. A global `pull.ff = only` in `~/.gitconfig` sets the
default for every repo. Fix the single repo in `.git/config` unless you want
to change the rule everywhere.
