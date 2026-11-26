# Phase 88: Git Intermediate Interview Questions (Complete Guide)

In Phase 87, we covered Git fundamentals and basic interview questions.

Now we will move to the intermediate level.

At this level, interviewers expect you to understand not only what Git commands do but also **how they work, when to use them, and how to recover from common Git problems.**

We will cover:

1. Git Reset vs Restore vs Revert.
2. Git Stash.
3. Git Cherry-Pick.
4. Git Rebase.
5. Git Reflog.
6. Git Bisect.
7. Git Worktree.
8. Git Hooks.
9. Git Tags.
10. Remote Tracking Branches.
11. Merge Strategies.
12. Conflict Resolution.
13. Git Internals.
14. Practical Debugging Scenarios.
15. Intermediate Interview Questions.

---

# Section 1: Git Reset, Restore, and Revert

These three commands are frequently asked about in Git interviews.

## Q1. What is the difference between `git reset`, `git restore`, and `git revert`?

**Answer:**

All three commands are used to undo or reverse changes, but they operate differently.

| Command | Purpose |
|---|---|
| `git reset` | Moves the current branch reference and can reset the staging area or working directory |
| `git restore` | Restores file contents in the working directory or staging area |
| `git revert` | Creates a new commit that reverses the changes introduced by an earlier commit |

### 1. Git Reset

Suppose your history is:

```text
A ---- B ---- C ---- D
                  ^
                 HEAD
```

Run:

```bash
git reset --soft HEAD~1
```

Now:

```text
A ---- B ---- C
             ^
            HEAD
```

The branch moves back to commit C.

The changes introduced by D remain staged.

There are three important reset modes:

**Soft Reset:**

```bash
git reset --soft HEAD~1
```

- Moves HEAD.
- Keeps changes staged.
- Keeps working-directory files unchanged.

**Mixed Reset:**

```bash
git reset --mixed HEAD~1
```

- Moves HEAD.
- Resets the staging area.
- Keeps changes in the working directory.

Mixed is the default mode.

**Hard Reset:**

```bash
git reset --hard HEAD~1
```

- Moves HEAD.
- Resets the staging area.
- Resets the working directory.
- Can discard uncommitted changes.

### 2. Git Restore

Restore is primarily used to restore file contents.

Discard unstaged changes:

```bash
git restore app.js
```

Unstage a file:

```bash
git restore --staged app.js
```

Restore a file from a specific commit:

```bash
git restore --source=HEAD~1 app.js
```

### 3. Git Revert

Revert creates a new commit that reverses the changes introduced by an earlier commit.

```bash
git revert HEAD
```

Suppose your history is:

```text
A ---- B ---- C ---- D
```

After reverting D:

```text
A ---- B ---- C ---- D ---- E
```

Here, E reverses the changes introduced by D.

### Interview Summary

- Use `reset` when you need to move a branch reference and potentially reset the index or working tree.
- Use `restore` when you need to restore file contents.
- Use `revert` when you want to safely reverse a commit while preserving existing history.

**Important:** `git reset --hard` can destroy uncommitted work. Always inspect your working tree before using it.

---

## Q2. What is the difference between `git reset --soft`, `--mixed`, and `--hard`?

**Answer:**

All three modes move the current branch reference to another commit.

Their difference is how they handle the staging area and working directory.

| Feature | Soft | Mixed | Hard |
|---|---|---|---|
| Moves HEAD | Yes | Yes | Yes |
| Resets staging area | No | Yes | Yes |
| Resets working directory | No | No | Yes |
| Keeps changes staged | Yes | No | No |
| Keeps changes unstaged | No | Yes | No |
| Risk of losing uncommitted changes | Low | Low | High |

### Example

Suppose you have:

```text
A ---- B ---- C
             ^
            HEAD
```

You execute:

```bash
git reset --soft HEAD~1
```

Now HEAD points to B, and the changes introduced by C remain staged.

With:

```bash
git reset --mixed HEAD~1
```

HEAD moves to B, but the changes introduced by C become unstaged.

With:

```bash
git reset --hard HEAD~1
```

HEAD moves to B, and the changes introduced by C are removed from the working tree and staging area.

---

## Q3. What is the difference between Git Reset and Git Revert?

**Answer:**

The main difference is how they handle project history.

### Git Reset

Reset moves a branch reference backward or to another commit.

It can rewrite the visible branch history.

```bash
git reset --hard HEAD~1
```

### Git Revert

Revert creates a new commit that reverses an earlier commit.

```bash
git revert HEAD
```

### Comparison

| Git Reset | Git Revert |
|---|---|
| Moves branch reference | Creates a new commit |
| Can rewrite branch history | Preserves existing history |
| Useful for local history cleanup | Useful for reversing shared commits |
| Can discard working changes with `--hard` | Normally does not discard unrelated work |
| Risky on shared branches | Safer for shared branches |

**Interview Tip:** For a commit that has already been pushed to a shared branch, `git revert` is generally preferable to resetting and force-pushing.

---

# Section 2: Git Stash

## Q4. What is Git Stash?

**Answer:**

Git Stash temporarily saves changes from your working directory and staging area so that you can work on something else without creating a commit.

### Example

Suppose you are working on:

```text
feature/expense-export
```

You have modified:

```text
export.js
```

Suddenly, your team asks you to fix a production bug.

You do not want to commit your incomplete feature.

You can temporarily save your changes:

```bash
git stash
```

Now your working directory is cleaned of the stashed changes.

You can switch branches:

```bash
git switch main
```

After completing the bug fix, return to your feature:

```bash
git switch feature/expense-export
```

Restore your changes:

```bash
git stash pop
```

### Stash Workflow

```text
Working Directory
       |
       |
   git stash
       |
       v
Changes Temporarily Saved
       |
       |
Switch Branch
       |
       v
Complete Another Task
       |
       |
Return to Original Branch
       |
       |
git stash pop
       |
       v
Restore Changes
```

---

## Q5. What is the difference between `git stash pop` and `git stash apply`?

**Answer:**

Both restore stashed changes.

However, they handle the stash entry differently.

### Git Stash Pop

```bash
git stash pop
```

- Applies the latest stash.
- Removes that stash entry if application succeeds.
- If application conflicts, the stash is generally retained.

### Git Stash Apply

```bash
git stash apply
```

- Applies the latest stash.
- Keeps the stash entry.

### Comparison

| `git stash pop` | `git stash apply` |
|---|---|
| Applies changes | Applies changes |
| Removes stash entry after successful application | Keeps stash entry |
| Useful when you no longer need the stash | Useful when you may need to reuse it |

---

## Q6. How do you create a named stash?

**Answer:**

Use:

```bash
git stash push -m "Expense export work"
```

You can inspect your stashes:

```bash
git stash list
```

Example:

```text
stash@{0}: On feature/export: Expense export work
stash@{1}: On feature/login: Authentication changes
```

Apply a specific stash:

```bash
git stash apply stash@{1}
```

---

## Q7. How do you stash untracked files?

**Answer:**

By default, `git stash` does not include untracked files.

Use:

```bash
git stash -u
```

Or:

```bash
git stash --include-untracked
```

To include ignored files as well:

```bash
git stash -a
```

Be careful with `-a`, because it can include large files and local configuration files.

---

## Q8. How do you delete a stash?

**Answer:**

Delete one stash:

```bash
git stash drop stash@{0}
```

Delete all stashes:

```bash
git stash clear
```

**Important:** `git stash clear` removes all stash references. Do not use it unless you are certain you no longer need those changes.

---

# Section 3: Git Cherry-Pick

## Q9. What is Git Cherry-Pick?

**Answer:**

Git Cherry-Pick applies the changes introduced by a specific commit onto your current branch.

It is useful when you want one particular commit from another branch without merging the entire branch.

### Example

Suppose your history looks like this:

```text
main:
A ---- B ---- C

feature:
       \
        D ---- E ---- F
```

You only want commit E in `main`.

First, switch to main:

```bash
git switch main
```

Then cherry-pick E:

```bash
git cherry-pick <commit-hash>
```

Result:

```text
A ---- B ---- C ---- E'
       \
        D ---- E ---- F
```

E' is a new commit that applies the changes introduced by E.

The original commit E remains on the feature branch.

### Important

Cherry-picking does not move the original commit.

It creates a new commit with equivalent changes, normally with a different commit hash.

---

## Q10. When should we use Git Cherry-Pick?

**Answer:**

Cherry-pick is useful when:

1. You need one bug fix from another branch.
2. You want to backport a fix to an older release.
3. You need a specific feature commit without merging unrelated work.
4. You need to transfer a small change between branches.

### Example

Suppose you have:

```text
main
release/1.0
feature/payment
```

A critical bug fix exists in `main`, but the old release also needs that fix.

You can cherry-pick the relevant commit into the release branch.

```bash
git switch release/1.0
git cherry-pick <commit-hash>
```

---

## Q11. What happens if a Cherry-Pick causes a conflict?

**Answer:**

Git pauses the cherry-pick operation.

First, inspect:

```bash
git status
```

Resolve the conflicting files.

Then stage the resolved files:

```bash
git add .
```

Continue:

```bash
git cherry-pick --continue
```

Abort:

```bash
git cherry-pick --abort
```

Skip the current commit:

```bash
git cherry-pick --skip
```

---

## Q12. What is the difference between Git Merge and Git Cherry-Pick?

| Git Merge | Git Cherry-Pick |
|---|---|
| Integrates branch history | Applies selected commit changes |
| Usually combines the source branch's reachable changes | Applies only selected commits |
| Can create a merge commit | Creates new commit(s) |
| Useful for integrating a completed feature branch | Useful for transferring specific fixes or features |

---

# Section 4: Git Rebase

## Q13. What is Git Rebase?

**Answer:**

Git Rebase moves or replays commits from one branch onto another base commit.

It is commonly used to update feature branches with changes from the main branch.

### Example

Before rebase:

```text
A ---- B ---- C main
       \
        D ---- E feature
```

Run:

```bash
git switch feature
git rebase main
```

After rebase:

```text
A ---- B ---- C main
              \
               D' ---- E' feature
```

Git replays D and E on top of C.

D' and E' are new commits with different hashes.

---

## Q14. What is Interactive Rebase?

**Answer:**

Interactive rebase allows you to edit, reorder, combine, rename, or remove commits.

Command:

```bash
git rebase -i HEAD~3
```

It opens an editor containing the last three commits.

Example:

```text
pick a123 Add login page
pick b456 Fix login validation
pick c789 Update login styling
```

You can change commands.

| Command | Purpose |
|---|---|
| `pick` | Keep commit |
| `reword` | Change commit message |
| `edit` | Pause to modify commit |
| `squash` | Combine commit with previous commit and edit combined message |
| `fixup` | Combine commit and discard its message |
| `drop` | Remove commit |
| `exec` | Execute a shell command |
| `break` | Pause the rebase |

### Example: Squashing Commits

Before:

```text
A ---- B ---- C ---- D
```

Suppose C and D are related changes.

Interactive rebase:

```bash
git rebase -i HEAD~3
```

Change:

```text
pick B
pick C
squash D
```

The result combines the changes from C and D into one commit.

The exact todo list depends on the commits included in the selected range.

---

## Q15. What is the difference between `git rebase` and `git rebase --onto`?

**Answer:**

Normal rebase moves the current branch's unique commits onto a specified base.

```bash
git rebase main
```

`git rebase --onto` gives you more control over which commits are replayed and where they are placed.

Syntax:

```bash
git rebase --onto <new-base> <upstream> <branch>
```

Example:

```bash
git rebase --onto main feature-old feature-new
```

This replays commits reachable from `feature-new` but not from `feature-old` onto `main`.

It is useful when you need to move a specific range of commits to a different base.

---

## Q16. What is the difference between `git rebase --abort`, `--continue`, and `--skip`?

| Command | Purpose |
|---|---|
| `git rebase --abort` | Cancels the rebase and restores the original pre-rebase state |
| `git rebase --continue` | Continues after resolving the current conflict or edit |
| `git rebase --skip` | Omits the current commit being replayed |

Example:

```bash
git rebase main
```

If a conflict occurs:

```bash
git status
```

Resolve the conflict:

```bash
git add .
git rebase --continue
```

---

## Q17. Why should we avoid rebasing shared branches?

**Answer:**

Rebase creates new commits with new hashes.

If other developers already have the original commits, rewriting that shared history can cause confusion and integration problems.

Example:

Before rebase:

```text
A ---- B ---- C
```

After rebase:

```text
A ---- B' ---- C'
```

The new commits are not the same commit objects as B and C.

Other developers may still have the old history.

**Best Practice:**

- Rebase private feature branches when appropriate.
- Avoid rewriting shared branches.
- Coordinate history rewrites when unavoidable.
- Use `git push --force-with-lease` rather than casually using `git push --force`.

---

# Section 5: Git Reflog

## Q18. What is Git Reflog?

**Answer:**

Git Reflog records changes to local references, especially HEAD and branch references.

It is useful for recovering commits or branch positions that are no longer visible in the normal branch history.

Command:

```bash
git reflog
```

Example:

```text
a123456 HEAD@{0}: reset: moving to HEAD~1
b234567 HEAD@{1}: commit: Add authentication
c345678 HEAD@{2}: commit: Initial project
```

Suppose you accidentally reset a branch.

You can inspect the reflog and recover the previous commit.

---

## Q19. How can you recover a commit after an accidental Git Reset?

**Answer:**

Suppose you accidentally execute:

```bash
git reset --hard HEAD~2
```

First, inspect the reflog:

```bash
git reflog
```

Find the previous commit hash.

Create a recovery branch:

```bash
git branch recovery-branch <commit-hash>
```

Now your previous commit is accessible through that branch.

Alternatively, if you intentionally want to move your current branch back to that commit:

```bash
git reset --hard <commit-hash>
```

Only do this after checking that no valuable uncommitted changes will be lost.

---

## Q20. What is the difference between Git Log and Git Reflog?

| Git Log | Git Reflog |
|---|---|
| Displays commit history reachable through selected references | Records local reference movements |
| Shows project commits | Shows operations that moved references |
| Can show history shared with remote repositories | Local reflog is not normally shared |
| Useful for understanding project history | Useful for recovering lost commits and branch positions |

**Important:** Reflog is local recovery information. It is not a backup system and entries can expire.

---

# Section 6: Git Bisect

## Q21. What is Git Bisect?

**Answer:**

Git Bisect is a Git debugging tool that helps identify the commit that introduced a bug.

It uses binary search.

Suppose:

- Commit A is known to work.
- Commit Z contains a bug.
- Somewhere between A and Z, a commit introduced the problem.

Instead of checking every commit manually, Git Bisect repeatedly checks a midpoint.

### Example

```text
A -- B -- C -- D -- E -- F -- G -- H
^                                ^
Good                             Bad
```

Git checks a middle commit.

Depending on whether the bug exists, it searches either the earlier or later half.

This continues until it identifies the first bad commit in the tested history.

---

## Q22. How do you use Git Bisect?

**Answer:**

Start:

```bash
git bisect start
```

Mark the current commit as bad:

```bash
git bisect bad
```

Mark an older working commit as good:

```bash
git bisect good <commit-hash>
```

Git checks out a candidate commit.

Test your application.

If it works:

```bash
git bisect good
```

If it fails:

```bash
git bisect bad
```

Continue until Git identifies the first bad commit.

Finish:

```bash
git bisect reset
```

This returns you to your original checkout.

---

## Q23. What is the difference between Git Bisect and Git Blame?

**Answer:**

Both help investigate bugs, but their purposes differ.

### Git Bisect

Finds the commit that introduced a bug by searching through commit history.

```bash
git bisect start
```

### Git Blame

Shows the commit and author information associated with individual lines of a file.

```bash
git blame app.js
```

| Git Bisect | Git Blame |
|---|---|
| Finds a potentially faulty commit | Shows line-level change history |
| Uses binary search | Examines file history |
| Useful for regression debugging | Useful for understanding who changed a line and when |
| Requires good and bad test points | Can be used directly on a file |

---

# Section 7: Git Worktree

## Q24. What is Git Worktree?

**Answer:**

Git Worktree allows you to have multiple working directories associated with one Git repository.

This is useful when you need to work on multiple branches simultaneously.

### Example

You are working on:

```text
feature/payment
```

Suddenly, you need to fix a production bug in:

```text
main
```

Without worktrees, you might need to stash your changes or create another clone.

With worktrees:

```bash
git worktree add ../expense-hotfix -b hotfix/payment-error main
```

Now you have two working directories:

```text
Projects/
│
├── expense-tracker/
│     └── feature/payment
│
└── expense-hotfix/
      └── hotfix/payment-error
```

You can work on both simultaneously.

---

## Q25. What is the difference between Git Clone and Git Worktree?

| Git Clone | Git Worktree |
|---|---|
| Creates another repository clone | Creates another working directory for an existing repository |
| Has separate repository administration | Shares most repository administration and object storage |
| Has separate local configuration | Shares repository configuration in the common repository |
| Can check out the same branch independently | Normally prevents the same local branch from being checked out in multiple worktrees |
| Uses additional repository storage | Can save storage by sharing objects |

---

## Q26. How do you list and remove Git Worktrees?

List:

```bash
git worktree list
```

Add:

```bash
git worktree add ../hotfix -b hotfix/login
```

Remove:

```bash
git worktree remove ../hotfix
```

Remove stale worktree metadata:

```bash
git worktree prune
```

Be careful when using force removal because uncommitted changes may be lost.

---

# Section 8: Git Hooks

## Q27. What are Git Hooks?

**Answer:**

Git Hooks are scripts that execute automatically when specific Git events occur.

They help automate tasks such as:

- Running tests.
- Checking code formatting.
- Validating commit messages.
- Checking code quality.
- Preventing invalid pushes.

Git hooks are commonly stored in:

```text
.git/hooks/
```

### Example: Pre-Commit Hook

Suppose you want to execute tests before every commit.

Create a hook named:

```text
.git/hooks/pre-commit
```

Example Git Bash script:

```bash
#!/bin/sh

echo "Running tests..."

npm test

if [ $? -ne 0 ]; then
    echo "Tests failed. Commit rejected."
    exit 1
fi
```

Make it executable where required:

```bash
chmod +x .git/hooks/pre-commit
```

Now Git runs this script before creating a commit.

If the hook exits with a nonzero status, the commit is rejected.

---

## Q28. What are the different types of Git Hooks?

**Answer:**

Hooks are broadly divided into client-side and server-side hooks.

### Client-Side Hooks

| Hook | Purpose |
|---|---|
| `pre-commit` | Runs before creating a commit |
| `prepare-commit-msg` | Runs before the commit message editor |
| `commit-msg` | Validates the commit message |
| `post-commit` | Runs after a commit |
| `pre-push` | Runs before pushing |
| `post-checkout` | Runs after checkout or switch |
| `post-merge` | Runs after a merge |
| `pre-rebase` | Runs before a rebase |

### Server-Side Hooks

| Hook | Purpose |
|---|---|
| `pre-receive` | Runs before accepting pushed references |
| `update` | Runs for individual reference updates |
| `post-receive` | Runs after successful reference updates |
| `post-update` | Runs after references have been updated |

---

## Q29. What is the difference between Git Hooks and GitHub Actions?

**Answer:**

Git Hooks run locally or on a Git server in response to Git operations.

GitHub Actions is a hosted or self-hosted automation platform that runs workflows based on GitHub events and other triggers.

| Git Hooks | GitHub Actions |
|---|---|
| Triggered by Git operations | Triggered by GitHub events and configured schedules/manual events |
| Commonly run locally | Run on configured runners |
| Stored in `.git/hooks/` by default | Stored in `.github/workflows/` |
| Local hooks are not automatically shared through a normal Git push | Workflow files are committed to the repository |
| Useful for local validation | Useful for CI/CD and broader automation |

**Important:** Local hooks are not a reliable security boundary because users can bypass or modify them. Enforce important checks through CI and server-side policies.

---

# Section 9: Git Tags

## Q30. What is a Git Tag?

**Answer:**

A Git Tag is a reference used to mark a specific point in repository history.

Tags are commonly used for software releases.

Example:

```text
v1.0.0
v1.1.0
v2.0.0
```

Create a lightweight tag:

```bash
git tag v1.0.0
```

Create an annotated tag:

```bash
git tag -a v1.0.0 -m "First stable release"
```

List tags:

```bash
git tag
```

Inspect:

```bash
git show v1.0.0
```

---

## Q31. What is the difference between Lightweight and Annotated Tags?

**Answer:**

### Lightweight Tag

A lightweight tag is simply a reference to an object, usually a commit.

```bash
git tag v1.0.0
```

### Annotated Tag

An annotated tag creates a separate Git Tag object containing:

- Tagger information.
- Date.
- Message.
- Target object reference.
- Optional cryptographic signature.

```bash
git tag -a v1.0.0 -m "Release 1.0.0"
```

### Comparison

| Lightweight Tag | Annotated Tag |
|---|---|
| Simple reference | Separate Tag object |
| No tag message | Supports tag message |
| No tagger metadata stored in a tag object | Stores tagger metadata |
| Suitable for simple local markers | Commonly preferred for formal releases |
| No built-in tag-object signature | Can be cryptographically signed |

---

## Q32. How do you push and delete Git Tags?

Push one tag:

```bash
git push origin v1.0.0
```

Push all tags:

```bash
git push origin --tags
```

Delete local tag:

```bash
git tag -d v1.0.0
```

Delete remote tag:

```bash
git push origin --delete v1.0.0
```

**Important:** Published release tags should generally be treated as immutable. Deleting or replacing them can create confusion for users and deployment systems.

---

# Section 10: Remote Tracking Branches

## Q33. What is a Remote-Tracking Branch?

**Answer:**

A remote-tracking branch is a local reference that records the last fetched state of a branch on a remote repository.

Example:

```text
origin/main
origin/develop
origin/feature/login
```

These references are updated when you fetch from the remote.

Command:

```bash
git fetch origin
```

List remote-tracking branches:

```bash
git branch -r
```

### Important

`origin/main` is not the actual live remote branch.

It is your local record of the last fetched state of that remote branch.

---

## Q34. What is the difference between Local Branch and Remote-Tracking Branch?

| Local Branch | Remote-Tracking Branch |
|---|---|
| Example: `main` | Example: `origin/main` |
| Can be directly checked out | Normally used as a reference for remote state |
| Moves when you commit or otherwise update it | Moves when you fetch |
| Represents your local branch history | Represents the last fetched remote branch state |

---

## Q35. What is the difference between `origin/main` and `main`?

**Answer:**

`main` is your local branch.

`origin/main` is your local remote-tracking reference for the remote repository's `main` branch.

Example:

```text
Local Repository
│
├── main
│
└── origin/main
```

If someone pushes new commits to the remote, `origin/main` does not automatically update.

Run:

```bash
git fetch origin
```

to update it.

---

# Section 11: Merge Strategies

## Q36. What are the different Git Merge Strategies?

**Answer:**

Git supports different strategies for combining histories.

Some important strategies include:

### 1. Ort

`ort` is the default strategy for ordinary two-branch merges in modern Git.

```bash
git merge feature
```

### 2. Octopus

Used for merging multiple branches.

```bash
git merge feature1 feature2 feature3
```

It is generally suitable for combining multiple branches that do not require complicated conflict resolution.

### 3. Ours Strategy

The `ours` strategy records a merge with the current branch's entire tree.

```bash
git merge -s ours feature
```

It effectively ignores the other branch's file-tree changes while recording its history as merged.

### 4. Ours Option

This is different from the `ours` strategy.

```bash
git merge -X ours feature
```

It prefers the current branch's version for conflicting hunks while still incorporating non-conflicting changes from the incoming branch.

### Important Distinction

| `-s ours` | `-X ours` |
|---|---|
| Uses the current branch's entire tree | Prefers current-side changes for conflicts |
| Ignores incoming tree changes | Includes non-conflicting incoming changes |
| Selects the `ours` merge strategy | Supplies an option to a merge strategy |

---

## Q37. What is a Squash Merge?

**Answer:**

A squash merge combines changes from another branch into a single staged change set, without creating a normal two-parent merge commit.

Example:

```bash
git merge --squash feature/login
```

Then create a commit:

```bash
git commit -m "Add authentication"
```

### Before

```text
main:       A ---- B
                  \
feature:           C ---- D ---- E
```

### After Squash Merge

```text
A ---- B ---- S
```

S represents a new commit containing the combined changes.

**Important:** A squash merge does not preserve the original branch's commit topology as a normal merge would.

---

## Q38. What is the difference between Fast-Forward and No-Fast-Forward Merge?

**Answer:**

Fast-forward merge:

```bash
git merge feature
```

Git moves the current branch forward if the branch histories permit it.

No-fast-forward merge:

```bash
git merge --no-ff feature
```

Git creates a merge commit even when a fast-forward would otherwise be possible.

| Fast-Forward | No-Fast-Forward |
|---|---|
| Moves branch pointer | Creates a merge commit |
| No merge commit | Explicit merge commit |
| Produces linear history | Preserves explicit merge record |
| Simpler history | Makes branch integration visible |

---

# Section 12: Git Internals

## Q39. What are Git Objects?

**Answer:**

Git stores information in four primary object types:

1. Blob.
2. Tree.
3. Commit.
4. Tag.

### Blob

Stores file content.

### Tree

Stores directory structure and references to Blobs and other Trees.

### Commit

Stores a reference to a Tree, parent commit references, and commit metadata.

### Tag

Stores annotated tag information and a reference to its target object.

Objects are stored in Git's object database.

---

## Q40. What is the difference between Blob and Tree?

| Blob | Tree |
|---|---|
| Stores file content | Stores directory entries |
| Does not store the filename | Stores filenames and references |
| Represents file data | Represents directory structure |
| Can be referenced by a Tree | References Blobs and other Trees |

---

## Q41. What is the difference between Git Working Tree and Git Index?

**Answer:**

The Working Tree contains the checked-out project files.

The Index is Git's staging area.

Example:

```text
Working Tree
     |
     | git add
     v
Index
     |
     | git commit
     v
Commit Object
```

The Index is used to construct the next commit's snapshot.

---

## Q42. What is the difference between SHA-1 and SHA-256 in Git?

**Answer:**

Git uses object identifiers generated by hashing object contents and headers.

Traditional Git repositories use SHA-1 object identifiers.

Git also supports SHA-256 repository formats.

| SHA-1 | SHA-256 |
|---|---|
| 160-bit hash | 256-bit hash |
| 40 hexadecimal characters | 64 hexadecimal characters |
| Traditional Git repository format | Supported alternative repository format |

Check your repository:

```bash
git rev-parse --show-object-format
```

---

# Section 13: Practical Debugging Scenarios

These scenarios are especially useful in technical interviews.

## Q43. You accidentally committed to the wrong branch. What will you do?

**Answer:**

Suppose you are on `main` and accidentally create a commit that should belong to `feature/login`.

First, identify the commit:

```bash
git log --oneline -5
```

Create or switch to the intended branch:

```bash
git switch -c feature/login
```

The new branch now points to the commit you just created.

If the commit was not pushed and you want to remove it from `main`, return to `main` and reset it carefully:

```bash
git switch main
git reset --hard HEAD~1
```

Only do this after verifying the commit and ensuring no unrelated work will be lost.

If the commit has already been shared, coordinate with the team and consider using revert rather than rewriting shared history.

---

## Q44. You accidentally deleted a branch. Can you recover it?

**Answer:**

Often, yes.

Git Reflog may contain the commit to which the deleted branch pointed.

Inspect:

```bash
git reflog
```

Find the relevant commit hash.

Recreate the branch:

```bash
git branch recovered-feature <commit-hash>
```

This works as long as the relevant commit object is still available.

---

## Q45. Your Git Push was rejected because the remote contains new commits. What will you do?

**Answer:**

The remote branch contains commits that your local branch does not have.

First, fetch:

```bash
git fetch origin
```

Then integrate the remote changes according to the team's policy.

For a merge-based workflow:

```bash
git merge origin/main
```

For a rebase-based workflow:

```bash
git rebase origin/main
```

Resolve any conflicts, run tests, and push again:

```bash
git push origin main
```

Do not immediately use `--force`.

---

## Q46. You have a merge conflict. How do you resolve it?

**Answer:**

First, inspect:

```bash
git status
```

Open the conflicting file.

Example:

```javascript
<<<<<<< HEAD
const tax = 5;
=======
const tax = 10;
>>>>>>> feature/tax
```

Edit the file and remove the conflict markers.

For example:

```javascript
const tax = 10;
```

Stage the resolved file:

```bash
git add app.js
```

Complete the operation according to its type.

For a merge:

```bash
git merge --continue
```

For a rebase:

```bash
git rebase --continue
```

For a cherry-pick:

```bash
git cherry-pick --continue
```

---

## Q47. Your latest commit contains the wrong commit message. How can you fix it?

**Answer:**

If the latest commit has not been pushed, use:

```bash
git commit --amend -m "Correct commit message"
```

This creates a replacement commit with a different hash.

If the commit has already been pushed, coordinate with your team before rewriting history and pushing the replacement.

---

## Q48. You want to remove a file from the latest commit but keep it on your computer. What will you do?

**Answer:**

If the commit has not yet been shared, you can amend it.

```bash
git rm --cached .env
```

Then add a `.gitignore` rule:

```gitignore
.env
```

Stage and amend:

```bash
git add .gitignore
git commit --amend
```

The file remains in your working directory but is removed from the amended commit.

If the secret was committed, remember that the previous commit may still exist elsewhere, including in remote history. Rotate the secret.

---

## Q49. Your application worked yesterday but stopped working after recent commits. How will you find the problematic commit?

**Answer:**

Use Git Bisect.

```bash
git bisect start
git bisect bad
git bisect good <known-good-commit>
```

Test each selected commit and mark it good or bad.

Git narrows the search using binary search.

Finish:

```bash
git bisect reset
```

---

## Q50. You need to fix a production issue while working on an unfinished feature. What will you do?

**Answer:**

You have two good options.

### Option 1: Git Stash

```bash
git stash push -m "Unfinished feature"
git switch main
```

Fix the production issue.

Then return:

```bash
git switch feature
git stash pop
```

### Option 2: Git Worktree

Create another working directory:

```bash
git worktree add ../hotfix -b hotfix/production-bug main
```

Now you can work on the hotfix without disturbing the current feature working directory.

---

# Section 14: Additional Intermediate Interview Questions

## Q51. What is Git Garbage Collection?

**Answer:**

Git Garbage Collection optimizes repository storage and cleans up unnecessary objects according to Git's maintenance and retention rules.

Command:

```bash
git gc
```

It can:

- Pack loose objects.
- Optimize object storage.
- Clean up eligible unreachable objects.
- Update repository metadata.

---

## Q52. What is Git Reflog Expiration?

**Answer:**

Reflog entries are not retained forever.

Git has configurable expiration policies.

Common defaults are:

- Reachable reflog entries: 90 days.
- Unreachable reflog entries: 30 days.

These are configurable through:

```bash
git config --get gc.reflogExpire
git config --get gc.reflogExpireUnreachable
```

Actual cleanup timing depends on maintenance and garbage collection.

---

## Q53. What is Git Submodule?

**Answer:**

A Git Submodule is an independent Git repository embedded inside another Git repository.

The parent repository records the submodule's specific commit.

Command:

```bash
git submodule add REPOSITORY_URL libraries/auth
```

Clone with submodules:

```bash
git clone --recurse-submodules REPOSITORY_URL
```

---

## Q54. What is Git Subtree?

**Answer:**

Git Subtree allows you to integrate another Git repository into a subdirectory of your repository.

Unlike submodules, the integrated files are tracked as ordinary files in the parent repository.

Example:

```bash
git subtree add --prefix=packages/auth REPOSITORY_URL main --squash
```

---

## Q55. What is Git LFS?

**Answer:**

Git Large File Storage is an extension that manages large files separately from ordinary Git object storage.

Instead of storing the full file content in normal Git history, Git stores a small pointer file and Git LFS manages the actual content.

Example:

```bash
git lfs install
git lfs track "*.mp4"
```

It is useful for large binary files such as videos, audio, and design assets.

---

## Q56. What is Git Bisect's time complexity?

**Answer:**

Git Bisect uses binary search.

Its approximate search complexity is:

\[
O(\log_2 n)
\]

where `n` represents the number of commits in the search range.

For example, finding a bad commit among 1,024 commits requires approximately:

\[
\log_2(1024) = 10
\]

search steps, assuming each test is conclusive and the history fits the search assumptions.

---

## Q57. What is Git Worktree's main advantage?

**Answer:**

Its main advantage is allowing multiple working directories connected to the same repository.

You can work on multiple branches simultaneously without repeatedly switching branches or creating completely independent clones.

---

## Q58. What is `git push --force-with-lease`?

**Answer:**

It is a safer alternative to `git push --force` when pushing rewritten history.

It checks that the remote reference is still at the value your local repository expects before replacing it.

Example:

```bash
git push --force-with-lease origin feature/login
```

It helps avoid accidentally overwriting new remote work that you have not fetched.

However, it is still a history rewrite and should be coordinated on shared branches.

---

## Q59. What is the difference between `git fetch --all` and `git fetch origin`?

**Answer:**

```bash
git fetch origin
```

Fetches from the remote named `origin`.

```bash
git fetch --all
```

Fetches from all configured remotes, subject to Git's fetch configuration and exclusions.

---

## Q60. What is `git clean`?

**Answer:**

`git clean` removes untracked files and directories from the working tree.

Preview:

```bash
git clean -n
```

Remove untracked files:

```bash
git clean -f
```

Remove untracked files and directories:

```bash
git clean -fd
```

Remove ignored files as well:

```bash
git clean -fdx
```

**Important:** `git clean` can permanently delete untracked files. Always preview with `-n` first.

---

# Section 15: Important Command Comparison Table

| Command | Main Purpose |
|---|---|
| `git reset` | Move branch reference and optionally reset index/worktree |
| `git restore` | Restore file contents |
| `git revert` | Create a commit reversing earlier changes |
| `git stash` | Temporarily save working changes |
| `git stash pop` | Apply and remove stash after successful application |
| `git stash apply` | Apply stash but keep it |
| `git cherry-pick` | Apply selected commit changes |
| `git rebase` | Replay commits onto another base |
| `git reflog` | Inspect local reference history |
| `git bisect` | Find a problematic commit |
| `git worktree` | Manage multiple working directories |
| `git hook` | Automate Git event handling |
| `git tag` | Mark specific repository versions |
| `git gc` | Optimize repository storage |
| `git clean` | Remove untracked files |
| `git blame` | Inspect line-level history |

---

# Section 16: Intermediate Knowledge Assessment

Try answering these questions without referring to the notes.

### Part A: Reset, Restore and Revert

1. What is the difference between reset, restore, and revert?
2. What happens when you execute `git reset --soft HEAD~1`?
3. What happens when you execute `git reset --mixed HEAD~1`?
4. What happens when you execute `git reset --hard HEAD~1`?
5. Why is revert generally safer for shared history?

### Part B: Stash and Cherry-Pick

6. What is Git Stash?
7. What is the difference between `stash pop` and `stash apply`?
8. How do you stash untracked files?
9. How do you apply a specific stash?
10. What is Git Cherry-Pick?
11. What happens when you cherry-pick a commit?
12. How do you resolve a cherry-pick conflict?

### Part C: Rebase and Reflog

13. What is Git Rebase?
14. What is Interactive Rebase?
15. What is the difference between `pick`, `squash`, and `fixup`?
16. What is `git rebase --onto`?
17. Why should you avoid rebasing shared branches?
18. What is Git Reflog?
19. How can you recover a deleted branch?
20. What is the difference between Git Log and Git Reflog?

### Part D: Debugging and Advanced Operations

21. What is Git Bisect?
22. How does binary search help in debugging?
23. What is Git Blame?
24. What is Git Worktree?
25. What is the difference between Clone and Worktree?
26. What are Git Hooks?
27. What is the difference between client-side and server-side hooks?
28. What is the difference between Git Hooks and GitHub Actions?
29. What is a Git Tag?
30. What is the difference between lightweight and annotated tags?

### Part E: Practical Scenarios

31. How would you recover after an accidental hard reset?
32. How would you transfer one commit from another branch?
33. How would you fix a wrong commit message?
34. How would you find which commit introduced a bug?
35. How would you work on two branches simultaneously?
36. How would you remove accidentally tracked `node_modules`?
37. How would you safely force-push rewritten history?
38. How would you remove untracked files?
39. How would you recover a deleted branch?
40. How would you resolve a conflict during rebase?

---

# Phase 88: Final Revision Notes

Remember these concepts:

| Concept | Key Point |
|---|---|
| Reset | Moves branch reference |
| Restore | Restores file contents |
| Revert | Creates a commit that reverses another commit |
| Stash | Temporarily saves working changes |
| Cherry-Pick | Applies selected commit changes |
| Rebase | Replays commits onto another base |
| Reflog | Records local reference movements |
| Bisect | Uses binary search to find a bad commit |
| Worktree | Allows multiple working directories |
| Hooks | Automates Git events |
| Tags | Marks specific versions |
| Remote Tracking | Records fetched remote branch state |
| Squash Merge | Combines branch changes into a single staged change set |
| Git GC | Optimizes repository storage |
| Git Clean | Removes untracked files |

---

# Phase 88 Completed

You have now covered intermediate Git interview topics, including:

- Reset, Restore, and Revert.
- Stash and Cherry-Pick.
- Rebase and Interactive Rebase.
- Reflog and recovery.
- Bisect and Blame.
- Worktree.
- Git Hooks.
- Lightweight and Annotated Tags.
- Remote-Tracking Branches.
- Merge Strategies.
- Git Internals.
- Practical debugging scenarios.

## Next: Phase 89 – Git Advanced Interview Questions

We will cover advanced topics expected in experienced developer and DevOps interviews:

1. Git Internal Architecture.
2. Blob, Tree, Commit, and Tag Objects.
3. Git Packfiles and Delta Compression.
4. Git Plumbing vs Porcelain Commands.
5. Git Refs and Symbolic References.
6. Git Reflog Recovery.
7. Advanced Rebase Scenarios.
8. Advanced Merge Strategies.
9. Git Performance Optimization.
10. Git Partial Clone and Sparse Checkout.
11. Git Submodules vs Subtrees.
12. Git Security.
13. Repository Corruption and Recovery.
14. Advanced Production Scenarios.
15. Senior-Level Git Interview Questions.