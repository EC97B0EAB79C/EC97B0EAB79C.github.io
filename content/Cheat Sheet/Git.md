---
title: Git Cheat Sheet
tags:
  - CheatSheet
---
## Worktree

Use a worktree to get a second working folder for another branch.

**Add a worktree with a new branch**
```bash
git worktree add -b feature-name ../feature-name
```

**Add a worktree with an existing branch**
```bash
git worktree add ../feature-name feature-name
```

**List all worktrees**
```bash
git worktree list
```

**Remove a worktree**
```bash
git worktree remove ../feature-name
```

**Delete records of missing worktrees**
```bash
git worktree prune
```

## Cherry-pick

Cherry-pick copies a commit onto the current branch.

**Copy one commit**
```bash
git cherry-pick <commit>
```

**Copy a range of commits**
```bash
git cherry-pick <oldest-commit>^..<newest-commit>
```

**Copy a commit without a new commit**
```bash
git cherry-pick -n <commit>
```

**Continue after you fix a conflict**
```bash
git cherry-pick --continue
```

**Stop and go back to the state before**
```bash
git cherry-pick --abort
```

## Revert One File

Restore one file to its state in another commit.

**Restore the working tree file from a commit**
```bash
git restore --source=<commit> -- <file>
```

**Restore the staged file from a commit**
```bash
git restore --source=<commit> --staged -- <file>
```

**Restore the staged and working tree file from a commit**
```bash
git restore --source=<commit> --staged --worktree -- <file>
```

## Revert

Revert makes a new commit that undoes an old commit.

**Revert one commit**
```bash
git revert <commit>
```

**Revert a range of commits**
```bash
git revert <oldest-commit>^..<newest-commit>
```

**Revert without a new commit**
```bash
git revert -n <commit>
```

**Revert a merge commit and keep parent 1**
```bash
git revert -m 1 <merge-commit>
```

**Continue after you fix a conflict**
```bash
git revert --continue
```

**Stop and go back to the state before**
```bash
git revert --abort
```

## Restore

Restore copies files from the index or from a commit.

**Discard unstaged changes in a file**
```bash
git restore <file>
```

**Unstage a file**
```bash
git restore --staged <file>
```

**Restore a file from a commit**
```bash
git restore --source=<commit> <file>
```

**Pick which changes to discard**
```bash
git restore -p <file>
```

## Reset

Reset moves the branch to another commit. The option sets what else changes.

| Option    | HEAD    | Index   | Working tree |
|:--------- |:------- |:------- |:------------ |
| `--soft`  | Changes | No      | No           |
| `--mixed` | Changes | Changes | No           |
| `--hard`  | Changes | Changes | Changes      |

**Move HEAD and keep the changes staged**
```bash
git reset --soft HEAD~1
```

**Move HEAD and keep the changes unstaged**
```bash
git reset --mixed HEAD~1
```

**Move HEAD and delete the changes**
```bash
git reset --hard HEAD~1
```

Warning: `--hard` deletes uncommitted work. Git cannot restore it.

**Find an old HEAD after a reset**
```bash
git reflog
```

Reflog shows where HEAD was. It does not save uncommitted changes.
