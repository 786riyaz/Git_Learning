# Phase 53: Git Rebase – Complete Learning Guide

## 1. What Is Git Rebase?

**Git Rebase** is a Git operation that moves or replays commits from one branch onto another base commit.

It is commonly used to:
- Keep Git history clean and linear.
- Integrate the latest changes from another branch.
- Update feature branches before creating a Pull Request or Merge Request.
- Clean up commits before merging.
- Reorganize commit history.

### Simple Definition

Rebase takes the commits from your current branch and replays them on top of another branch.

For example, suppose you have two branches:

- `main`
- `feature/login`

Both branches started from the same commit, but `main` received new commits while you were developing the login feature.

You can rebase your feature branch onto `main` to incorporate the latest changes.

---

## 2. Why Do We Use Git Rebase?

Imagine you are developing an Expense Tracker application.

Initially, your project has this history:

```text
A --- B --- C  (main)
       \
        D --- E  (feature/login)
```

Here:

- `A`, `B`, and `C` are commits on `main`.
- `D` and `E` are commits on `feature/login`.
- Both branches share commit `B` as their common ancestor.

Meanwhile, another developer adds a new commit `C` to `main`.

Your feature branch still contains the older history.

You want to bring the latest changes from `main` into your feature branch.

You can use:

```bash
git switch feature/login

git rebase main
```

After rebase:

```text
A --- B --- C  (main)
             \
              D' --- E'  (feature/login)
```

Notice:

- `D` and `E` have been replayed.
- Git creates new commits: `D'` and `E'`.
- The feature branch now starts from the latest commit on `main`.

**Important:** Rebase does not simply move existing commits. It reapplies their changes and creates new commits.

---

## 3. Git Merge vs Git Rebase

Both operations integrate changes from different branches, but they work differently.

Consider this initial history:

```text
A --- B --- C  (main)
       \
        D --- E  (feature)
```

### Using Git Merge

```bash
git switch main

git merge feature
```

Possible result:

```text
A --- B --- C -------- M  (main)
       \              /
        D -------- E
```

Git creates a merge commit `M` when a merge commit is needed.

The original commits remain unchanged.

### Using Git Rebase

```bash
git switch feature

git rebase main
```

Result:

```text
A --- B --- C --- D' --- E'  (feature)
```

Git replays the feature commits on top of `main`.

### Comparison Table

| Feature | Git Merge | Git Rebase |
|---|---|---|
| Purpose | Integrates branches | Replays commits onto another base |
| Creates merge commit | Sometimes | Normally no |
| Rewrites commit history | No | Yes |
| Changes existing commit hashes | No | Yes, for replayed commits |
| Preserves original branch topology | Yes | Usually no |
| Produces linear history | Not necessarily | Usually |
| Best suited for | Shared branches | Local feature branches |

### When Should You Use Each?

**Use Merge when:**
- Working with shared branches.
- You want to preserve the complete history of branch integration.
- You don't want to rewrite existing commits.

**Use Rebase when:**
- Updating your local feature branch.
- Cleaning up commits before submitting a PR/MR.
- You want a linear Git history.
- You are working with commits that have not yet been shared.

---

# 4. Basic Git Rebase Command

The basic syntax is:

```bash
git rebase <base-branch>
```

Example:

```bash
git switch feature/login

git rebase main
```

Here:

- `feature/login` is the current branch.
- `main` is the branch onto which you want to replay your commits.

Git identifies the commits unique to your current branch and replays them on top of `main`.

### Important Commands

| Command | Description |
|---|---|
| `git rebase main` | Rebase current branch onto main |
| `git rebase development` | Rebase current branch onto development |
| `git rebase origin/main` | Rebase current branch onto fetched remote main |
| `git rebase --continue` | Continue after resolving conflicts |
| `git rebase --abort` | Cancel the ongoing rebase |
| `git rebase --skip` | Skip the current commit being replayed |
| `git rebase -i HEAD~3` | Start interactive rebase for recent commits |

---

# 5. Understanding the Rebase Workflow

Let's understand rebase with a practical example.

Suppose you have this project:

```text
expense-tracker/
│
├── app.js
├── auth.js
└── package.json
```

You have two branches:

```text
main
feature/authentication
```

### Step 1: Switch to Main

```bash
git switch main
```

### Step 2: Create a Commit on Main

Modify `app.js`:

```javascript
console.log("Expense Tracker Application");
console.log("Application initialized");
```

Commit:

```bash
git add app.js

git commit -m "feat: initialize application"
```

### Step 3: Create a Feature Branch

```bash
git switch -c feature/authentication
```

Create `auth.js`:

```javascript
function login(username, password) {
    return username && password;
}

module.exports = { login };
```

Commit:

```bash
git add auth.js

git commit -m "feat: add login functionality"
```

### Step 4: Return to Main

```bash
git switch main
```

Make another change in `app.js`:

```javascript
console.log("Expense Tracker Application");
console.log("Application initialized");
console.log("Database connected");
```

Commit:

```bash
git add app.js

git commit -m "feat: add database initialization"
```

Now your history looks like this:

```text
A --- B  (main)
 \
  C      (feature/authentication)
```

### Step 5: Rebase Feature Branch

Switch to the feature branch:

```bash
git switch feature/authentication
```

Execute:

```bash
git rebase main
```

Expected history:

```text
A --- B  (main)
       \
        C'  (feature/authentication)
```

Your feature branch now contains the latest changes from `main`.

### Step 6: Verify History

```bash
git log --oneline --graph --decorate --all
```

You should see the feature commit on top of the latest main commit.

---

# 6. Understanding Commit Rewriting

This is one of the most important concepts in Git Rebase.

Suppose you have this commit:

```text
A --- B --- C
```

Commit `C` contains:
- A particular code change.
- A parent commit (`B`).
- Author information.
- Committer information.
- Commit message.
- Timestamps.

When Git rebases commit `C` onto another base, it creates a new commit.

For example:

```text
Original:

A --- B --- C


After Rebase:

A --- X --- C'
```

Why does the commit hash change?

Because a Git commit object contains information including:

- Tree reference.
- Parent commit reference.
- Author.
- Committer.
- Commit message.

When the parent changes, the commit object changes, resulting in a different hash.

### Important Points

1. Rebase creates new commits for replayed changes.
2. Original commits are not immediately deleted.
3. Their objects may remain in the Git object database until garbage collection removes unreachable objects.
4. Rebase changes the history of the branch being rebased.

This is why rebase is called a **history-rewriting operation**.

---

# 7. How Git Rebase Works Internally

Let's understand the process conceptually.

Suppose you have:

```text
A --- B --- C  (main)
       \
        D --- E  (feature)
```

You execute:

```bash
git switch feature

git rebase main
```

Git performs these conceptual steps:

**Step 1: Find the common ancestor**

Git identifies commit `B` as the common ancestor.

**Step 2: Identify feature commits**

Git identifies commits that are on `feature` but not on `main`:

```text
D
E
```

**Step 3: Move the feature branch to the new base**

Git prepares to replay the commits on top of `C`.

**Step 4: Replay commit D**

Git applies the changes introduced by `D` and creates a new commit `D'`.

**Step 5: Replay commit E**

Git applies the changes introduced by `E` and creates another commit `E'`.

Final result:

```text
A --- B --- C --- D' --- E'
                  (feature)
```

This is a simplified conceptual explanation of the operation. Git internally uses its merge machinery to apply commits.

---

# 8. Rebase Onto Another Branch

You can rebase your current branch onto any branch or commit.

Example:

```bash
git switch feature/payment

git rebase development
```

This replays your feature branch's unique commits onto `development`.

### Rebase Onto a Remote Branch

Suppose the latest changes are on GitHub.

First, fetch them:

```bash
git fetch origin
```

Then:

```bash
git switch feature/payment

git rebase origin/main
```

This is useful when you want to update your feature branch with the latest remote `main`.

**Important:** Fetch first so that `origin/main` represents the latest state Git has retrieved from the remote.

---

# 9. Interactive Rebase

Interactive rebase is an advanced Git feature that lets you modify commit history.

You can use it to:

- Reorder commits.
- Combine commits.
- Change commit messages.
- Remove commits.
- Edit commits.
- Split commits.

### Syntax

```bash
git rebase -i HEAD~N
```

Here, `N` represents how many recent commits you want to include in the interactive rebase.

Example:

```bash
git rebase -i HEAD~4
```

Git opens an editor containing the selected commits.

Example:

```text
pick a123456 feat: add login page
pick b234567 fix: correct login validation
pick c345678 feat: add registration page
pick d456789 docs: update README
```

The first column contains instructions for Git.

You can modify these instructions before saving and closing the editor.

---

# 10. Interactive Rebase Commands

These are the most important commands used in interactive rebase.

| Command | Meaning |
|---|---|
| `pick` | Keep the commit as it is |
| `reword` | Keep the commit but change its message |
| `edit` | Pause to modify the commit |
| `squash` | Combine with the previous commit and edit the combined message |
| `fixup` | Combine with the previous commit and discard its message |
| `drop` | Remove the commit from the rewritten history |
| `exec` | Execute a shell command |
| `break` | Pause the rebase at this point |

Let's understand the most commonly used operations.

---

# 11. Reordering Commits

Suppose your current history is:

```text
A --- B --- C --- D
```

You want to change the order of commits `B`, `C`, and `D`.

Execute:

```bash
git rebase -i HEAD~3
```

Git might show:

```text
pick b234567 feat: add login
pick c345678 feat: add registration
pick d456789 fix: update validation
```

Change the order:

```text
pick d456789 fix: update validation
pick b234567 feat: add login
pick c345678 feat: add registration
```

Save and close the editor.

Git will attempt to replay the commits in the new order.

**Important:** Reordering can cause conflicts if one commit depends on changes introduced by another commit.

---

# 12. Squashing Commits

Squashing means combining multiple commits into one commit.

Suppose you have:

```text
A --- B --- C --- D
```

Your commits are:

```text
B: feat: create login page
C: fix: correct login button
D: fix: update login validation
```

You want to combine these three commits into one meaningful commit.

Execute:

```bash
git rebase -i HEAD~3
```

Git displays:

```text
pick b234567 feat: create login page
pick c345678 fix: correct login button
pick d456789 fix: update login validation
```

Change it to:

```text
pick b234567 feat: create login page
squash c345678 fix: correct login button
squash d456789 fix: update login validation
```

Save and close the editor.

Git will open another editor for the combined commit message.

You can use:

```text
feat: implement login functionality
```

After saving, the three commits become one commit.

Before:

```text
A --- B --- C --- D
```

After:

```text
A --- B'
```

### Squash vs Fixup

| Feature | Squash | Fixup |
|---|---|---|
| Combines commits | Yes | Yes |
| Combines commit messages | Yes | No |
| Allows editing final message | Yes | Yes |
| Typical use | Combine related commits | Remove temporary/fix commit messages |

Example using fixup:

```text
pick b234567 feat: add login
fixup c345678 fix: correct button
fixup d456789 fix: validation issue
```

The final commit keeps the message from the first commit.

---

# 13. Editing Commit Messages

Suppose you have a commit:

```text
B: added login
```

But you want a better message:

```text
feat: implement user authentication
```

Execute:

```bash
git rebase -i HEAD~3
```

Change the relevant instruction from:

```text
pick b234567 added login
```

To:

```text
reword b234567 added login
```

Save and close the editor.

Git will open another editor where you can update the commit message.

Enter:

```text
feat: implement user authentication
```

Save and close.

Git creates a rewritten commit with the updated message.

---

# 14. Dropping Commits

Dropping means removing a commit from the rewritten history.

Suppose:

```text
A --- B --- C --- D
```

You want to remove commit `C`.

Execute:

```bash
git rebase -i HEAD~3
```

Change:

```text
pick b234567 feat: add login
pick c345678 test: temporary debugging
pick d456789 feat: add registration
```

To:

```text
pick b234567 feat: add login
drop c345678 test: temporary debugging
pick d456789 feat: add registration
```

You can also delete the line from the interactive rebase list.

Git will replay the remaining commits without applying the dropped commit.

**Important:** Dropping a commit may cause conflicts if later commits depend on its changes.

---

# 15. Splitting a Commit

Sometimes you accidentally combine multiple unrelated changes into one commit.

For example:

```text
Commit B:
- Add login functionality.
- Add registration functionality.
```

You want two separate commits instead.

Interactive rebase allows this.

### Step 1: Start Interactive Rebase

```bash
git rebase -i HEAD~1
```

Change:

```text
pick b234567 feat: add authentication
```

To:

```text
edit b234567 feat: add authentication
```

Save and close.

### Step 2: Reset the Commit

Git pauses at the selected commit.

Execute:

```bash
git reset HEAD^
```

This moves HEAD back one commit and unstages the changes while keeping the working directory changes.

### Step 3: Stage Login Changes

```bash
git add src/login.js
```

Create a commit:

```bash
git commit -m "feat: add login functionality"
```

### Step 4: Stage Registration Changes

```bash
git add src/register.js
```

Create another commit:

```bash
git commit -m "feat: add registration functionality"
```

### Step 5: Continue Rebase

```bash
git rebase --continue
```

Now the original commit has been split into two separate commits.

---

# 16. Rebase Conflicts

Just like merge, rebase can produce conflicts.

Suppose:

- `main` modifies a particular line.
- Your feature branch modifies the same line.

When Git tries to replay your feature commit, it may not be able to apply the change automatically.

Git pauses the rebase.

You might see:

```text
CONFLICT (content): Merge conflict in app.js
error: could not apply abc1234... update application configuration
```

### How to Resolve Rebase Conflicts

**Step 1: Check Status**

```bash
git status
```

**Step 2: Open the Conflicting File**

Example:

```javascript
<<<<<<< HEAD
console.log("Database connected");
=======
console.log("MongoDB connected");
>>>>>>> abc1234
```

During a rebase, these labels can be confusing:

- `HEAD` represents the current rebased base and changes already replayed.
- The incoming commit is the commit Git is currently trying to replay.

This differs from how people often interpret "current" and "incoming" during a normal merge.

**Step 3: Resolve the Conflict**

For example:

```javascript
console.log("MongoDB connected");
```

Remove all conflict markers.

**Step 4: Stage the Resolved File**

```bash
git add app.js
```

**Step 5: Continue Rebase**

```bash
git rebase --continue
```

Git continues replaying the remaining commits.

**Step 6: Verify History**

```bash
git log --oneline --graph --decorate --all
```

---

# 17. Git Rebase --continue

This command tells Git to continue the ongoing rebase after you have resolved a conflict or completed an edit operation.

Syntax:

```bash
git rebase --continue
```

Typical workflow:

```bash
git status

# Resolve the conflicts manually.

git add app.js

git rebase --continue
```

If another conflict occurs, repeat the process.

**Important:** You must stage resolved files before continuing.

---

# 18. Git Rebase --abort

Sometimes a rebase becomes complicated, and you want to cancel the entire operation.

Use:

```bash
git rebase --abort
```

This aborts the ongoing rebase and restores the branch to its pre-rebase state, subject to Git's operation and working-tree safeguards.

Example:

```bash
git rebase main
```

Suppose conflicts occur and you decide not to continue.

Execute:

```bash
git rebase --abort
```

The rebase stops.

**Remember:** `--abort` is useful when you want to return to the state before the rebase started.

---

# 19. Git Rebase --skip

This command skips the commit currently being replayed.

Syntax:

```bash
git rebase --skip
```

Example:

Suppose Git is trying to replay commit `C`, but you decide that its changes are no longer needed.

Instead of resolving the conflict, you execute:

```bash
git rebase --skip
```

Git moves on to the next commit.

**Warning:** Skipping a commit means its changes are omitted from the rewritten branch. Do not use this command simply to get past a difficult conflict.

### Continue vs Abort vs Skip

| Command | Purpose |
|---|---|
| `git rebase --continue` | Continue after resolving conflicts |
| `git rebase --abort` | Cancel the complete rebase |
| `git rebase --skip` | Omit the current commit and continue |

---

# 20. Git Rebase --onto

This is a more advanced rebase operation.

It allows you to select a range of commits and replay them onto a different base.

### Syntax

```bash
git rebase --onto <new-base> <upstream> [branch]
```

Meaning:

- `new-base`: Where the selected commits should be replayed.
- `upstream`: The commit that defines the lower boundary of the selected range.
- `branch`: Optional branch to rebase. If omitted, Git uses the current branch.

Git selects commits reachable from the specified branch but not from `upstream`, then replays them onto `new-base`.

### Example

Suppose you have:

```text
A --- B --- C  (main)
       \
        D --- E  (feature-A)
               \
                F --- G  (feature-B)
```

Here:

- `feature-A` starts from `main`.
- `feature-B` starts from `feature-A`.
- You now want to move only the `feature-B` commits (`F` and `G`) directly onto `main`.

Execute:

```bash
git switch feature-B

git rebase --onto main feature-A feature-B
```

Result:

```text
A --- B --- C  (main)
       \
        D --- E  (feature-A)

C --- F' --- G'  (feature-B)
```

The commits unique to `feature-B` after `feature-A` have been replayed directly onto `main`.

### Why Is `--onto` Useful?

It is useful when:

- Moving a feature branch to another base.
- Removing an unwanted dependency on another branch.
- Reorganizing complex branch structures.
- Extracting selected commits from a branch.

---

# 21. Git Pull --Rebase

Normally, `git pull` fetches remote changes and integrates them using a merge or rebase strategy, depending on configuration and options.

You can explicitly request rebase:

```bash
git pull --rebase
```

This performs two conceptual operations:

1. Fetch remote changes.
2. Replay your local commits on top of the fetched upstream branch.

### Example

Suppose your local history is:

```text
A --- B  (origin/main)
       \
        C --- D  (local main)
```

Another developer has pushed commit `B` to the remote, while you have local commits `C` and `D`.

The remote branch advances to `E`:

```text
A --- B --- E  (origin/main)
       \
        C --- D  (local main)
```

You execute:

```bash
git pull --rebase
```

Result:

```text
A --- B --- E --- C' --- D'
```

Your local commits are replayed on top of the latest remote commit.

### Configure Pull to Use Rebase

You can configure Git globally:

```bash
git config --global pull.rebase true
```

Now a normal:

```bash
git pull
```

will use rebase for applicable pulls unless overridden.

To check:

```bash
git config --global --get pull.rebase
```

To disable this setting:

```bash
git config --global pull.rebase false
```

### Pull with Autostash

If you have uncommitted local changes, you can use:

```bash
git pull --rebase --autostash
```

Git temporarily stashes local changes, performs the rebase, and attempts to reapply those changes afterward.

Be aware that reapplying them can itself produce conflicts.

---

# 22. Rebase and Shared Branches

This is one of the most important professional Git rules.

**Avoid rebasing commits that other developers have already pulled and are building work on.**

Why?

Because rebase rewrites commit history and creates new commit IDs.

### Example

Suppose you pushed this history:

```text
A --- B --- C  (origin/feature)
```

Another developer pulled commit `C` and started working on it.

You then rebase your branch and force-push a rewritten history:

```text
A --- B --- C'
```

Now the other developer has the old commit `C`, while the remote has the new commit `C'`.

This can create confusing histories and duplicate-looking commits when they synchronize.

### Recommended Practice

| Situation | Recommended Operation |
|---|---|
| Local feature branch | Rebase |
| Feature branch not yet shared | Rebase |
| Updating local feature branch from main | Rebase |
| Shared team branch | Usually merge |
| Production branch | Usually merge through PR/MR |
| Public commits already used by others | Avoid rewriting |

### What If You Must Push After Rebase?

If you have already pushed your feature branch and then intentionally rebased it, a normal push may be rejected.

You may need:

```bash
git push --force-with-lease
```

This is safer than:

```bash
git push --force
```

`--force-with-lease` checks that the remote branch is still at the value Git expects before overwriting it.

However, it does not make rewriting shared history harmless. Coordinate with other contributors before doing this.

---

# 23. Reflog and Rebase Recovery

Sometimes you accidentally perform a rebase and lose track of your previous branch state.

Git provides a feature called **Reflog**, which records recent updates to local references.

We will study it in detail in Phase 54.

For now, understand this recovery technique.

### Step 1: Check Reflog

```bash
git reflog
```

Example:

```text
abc1234 HEAD@{0}: rebase finished
def5678 HEAD@{1}: rebase: checkout main
xyz9876 HEAD@{2}: commit: add authentication
```

### Step 2: Identify the Previous Commit

Find the commit representing your branch before the rebase.

### Step 3: Create a Recovery Branch

Suppose the old commit hash is `xyz9876`.

Execute:

```bash
git branch backup-before-rebase xyz9876
```

Now you have a branch pointing to the old commit.

You can inspect it:

```bash
git switch backup-before-rebase
```

**Important:** Prefer creating a recovery branch before performing a destructive reset. Do not assume `HEAD@{1}` always represents the correct pre-rebase state; inspect the reflog entries first.

---

# 24. Other Useful Rebase Options

| Command | Description |
|---|---|
| `git rebase --continue` | Continue ongoing rebase |
| `git rebase --abort` | Abort ongoing rebase |
| `git rebase --skip` | Skip current commit |
| `git rebase --quit` | Stop rebase without resetting HEAD, index, or working tree |
| `git rebase -i HEAD~3` | Interactive rebase |
| `git rebase --onto main feature-A feature-B` | Replay selected commits onto another base |
| `git rebase --root` | Rebase starting from the root commit |
| `git rebase --rebase-merges main` | Rebase while attempting to recreate merge topology |
| `git rebase --autostash main` | Temporarily stash and reapply local changes |
| `git rebase --update-refs main` | Update eligible local refs pointing into rewritten history |

### Important: `--rebase-merges`

By default, rebase generally flattens branch history rather than preserving merge commits.

If you want Git to recreate merge topology during rebase, you can use:

```bash
git rebase --rebase-merges main
```

This is useful when the original branch contains meaningful merge structure.

---

# 25. Practical Exercise: Git Rebase

Let's practice everything using a local repository.

### Step 1: Create a Repository

```bash
mkdir git-rebase-practice

cd git-rebase-practice

git init
```

### Step 2: Create the First Commit

Create `app.js`:

```javascript
console.log("Expense Tracker");
```

Execute:

```bash
git add .

git commit -m "chore: initialize project"
```

### Step 3: Create a Feature Branch

```bash
git switch -c feature/login
```

Create `login.js`:

```javascript
function login(username, password) {
    return username && password;
}

module.exports = login;
```

Commit:

```bash
git add .

git commit -m "feat: add login functionality"
```

### Step 4: Return to Main

```bash
git switch main
```

Update `app.js`:

```javascript
console.log("Expense Tracker");
console.log("Database initialized");
```

Commit:

```bash
git add .

git commit -m "feat: initialize database"
```

### Step 5: Rebase Feature Branch

```bash
git switch feature/login

git rebase main
```

### Step 6: Verify History

```bash
git log --oneline --graph --decorate --all
```

Your feature branch should now contain the latest main commit followed by your login commit.

### Step 7: Practice Interactive Rebase

Create two additional commits on your feature branch.

Then execute:

```bash
git rebase -i HEAD~2
```

Practice:
1. Changing a commit message using `reword`.
2. Combining commits using `squash`.
3. Removing a commit using `drop`.

Use a disposable practice repository so you can safely experiment.

---

# 26. Common Git Rebase Mistakes

| Mistake | Explanation | Solution |
|---|---|---|
| Rebasing the wrong branch | You may rewrite unintended history | Check `git branch --show-current` |
| Rebasing shared commits | Can disrupt collaborators | Coordinate or use merge |
| Forgetting to resolve conflicts | Rebase cannot continue | Resolve and stage files |
| Using `--skip` unnecessarily | May discard intended changes | Inspect the current commit first |
| Force-pushing without checking | May overwrite remote work | Prefer `--force-with-lease` |
| Losing track of old commits | Rewritten history may be confusing | Use `git reflog` |
| Reordering dependent commits | May introduce conflicts | Preserve logical commit dependencies |

---

# 27. Important Git Rebase Interview Questions

### Q1. What is Git Rebase?

Git Rebase is an operation that replays commits from one branch onto another base commit.

### Q2. What is the difference between Merge and Rebase?

Merge integrates histories and may create a merge commit. Rebase replays commits onto another base and creates new commit hashes.

### Q3. Does Rebase change commit hashes?

Yes. Replayed commits receive new hashes because their commit objects change, typically due to different parent references.

### Q4. Does Rebase delete original commits?

Not immediately. Original commits may remain in Git's object database until they become unreachable and are eventually garbage-collected.

### Q5. What is Interactive Rebase?

Interactive Rebase allows you to modify commit history by reordering, squashing, editing, dropping, or changing commit messages.

### Q6. What is the difference between `squash` and `fixup`?

Both combine commits. `squash` lets you combine commit messages, whereas `fixup` discards the message of the commit being combined.

### Q7. What does `git rebase --continue` do?

It continues an ongoing rebase after conflicts have been resolved and staged.

### Q8. What does `git rebase --abort` do?

It cancels an ongoing rebase and restores the pre-rebase state.

### Q9. What does `git rebase --skip` do?

It skips the commit currently being replayed.

### Q10. Why should we avoid rebasing shared branches?

Because rebase rewrites commit history, potentially causing other developers' local histories to diverge from the rewritten remote history.

### Q11. What is `git pull --rebase`?

It fetches remote changes and replays local commits on top of the fetched upstream branch.

### Q12. What is `git rebase --onto`?

It allows you to select commits based on an upstream boundary and replay them onto a different base.

### Q13. Can we recover commits after rebase?

Yes. Git Reflog can help locate previous commit references and recover them.

### Q14. Does Rebase always create a linear history?

Ordinary rebase generally produces linear history by replaying commits. The `--rebase-merges` option can recreate merge topology.

---

# 28. Knowledge Check

Try answering these questions before moving to the next phase.

1. What is Git Rebase?
2. Why do developers use Rebase?
3. What is the difference between Git Merge and Git Rebase?
4. Does Rebase create new commit hashes?
5. What is a common ancestor?
6. What does `git rebase main` do?
7. What is Interactive Rebase?
8. What is the purpose of `pick`?
9. What is the difference between `squash` and `fixup`?
10. How do you change an existing commit message?
11. How do you remove a commit using Interactive Rebase?
12. How do you resolve a Rebase conflict?
13. What does `git rebase --continue` do?
14. What does `git rebase --abort` do?
15. What does `git rebase --skip` do?
16. What is `git rebase --onto`?
17. What is the purpose of `git pull --rebase`?
18. Why should we avoid rebasing shared branches?
19. What is `git push --force-with-lease`?
20. How can Git Reflog help recover previous commits?

---

# 29. Final Revision – Phase 53

| Concept | Command |
|---|---|
| Rebase current branch onto main | `git rebase main` |
| Rebase onto remote main | `git rebase origin/main` |
| Interactive rebase | `git rebase -i HEAD~3` |
| Change commit message | `reword` |
| Edit commit | `edit` |
| Combine commits | `squash` |
| Combine without keeping message | `fixup` |
| Remove commit | `drop` |
| Continue rebase | `git rebase --continue` |
| Abort rebase | `git rebase --abort` |
| Skip current commit | `git rebase --skip` |
| Rebase selected commits onto another base | `git rebase --onto` |
| Pull using rebase | `git pull --rebase` |
| Rebase while preserving merge topology | `git rebase --rebase-merges` |
| Inspect commit history | `git log --oneline --graph --decorate --all` |
| Inspect previous reference positions | `git reflog` |

### Five Things You Must Remember

1. **Rebase replays commits** onto another base.
2. **Rebase rewrites history**, creating new commit hashes for replayed commits.
3. **Interactive Rebase** helps clean and organize commit history.
4. **Never casually rebase shared commits** that other developers depend on.
5. **Git Reflog** can help recover previous branch positions after an accidental rebase.

---

## Next Phase

**Phase 54: Git Reflog – Complete Learning Guide**

In the next phase, we will learn how Git tracks previous HEAD positions, how to recover deleted branches, how to restore commits after reset or rebase, and how to troubleshoot lost Git history.# Phase 53: Git Rebase – Complete Learning Guide

## 1. What Is Git Rebase?

**Git Rebase** is a Git operation that moves or replays commits from one branch onto another base commit.

It is commonly used to:
- Keep Git history clean and linear.
- Integrate the latest changes from another branch.
- Update feature branches before creating a Pull Request or Merge Request.
- Clean up commits before merging.
- Reorganize commit history.

### Simple Definition

Rebase takes the commits from your current branch and replays them on top of another branch.

For example, suppose you have two branches:

- `main`
- `feature/login`

Both branches started from the same commit, but `main` received new commits while you were developing the login feature.

You can rebase your feature branch onto `main` to incorporate the latest changes.

---

## 2. Why Do We Use Git Rebase?

Imagine you are developing an Expense Tracker application.

Initially, your project has this history:

```text
A --- B --- C  (main)
       \
        D --- E  (feature/login)
```

Here:

- `A`, `B`, and `C` are commits on `main`.
- `D` and `E` are commits on `feature/login`.
- Both branches share commit `B` as their common ancestor.

Meanwhile, another developer adds a new commit `C` to `main`.

Your feature branch still contains the older history.

You want to bring the latest changes from `main` into your feature branch.

You can use:

```bash
git switch feature/login

git rebase main
```

After rebase:

```text
A --- B --- C  (main)
             \
              D' --- E'  (feature/login)
```

Notice:

- `D` and `E` have been replayed.
- Git creates new commits: `D'` and `E'`.
- The feature branch now starts from the latest commit on `main`.

**Important:** Rebase does not simply move existing commits. It reapplies their changes and creates new commits.

---

## 3. Git Merge vs Git Rebase

Both operations integrate changes from different branches, but they work differently.

Consider this initial history:

```text
A --- B --- C  (main)
       \
        D --- E  (feature)
```

### Using Git Merge

```bash
git switch main

git merge feature
```

Possible result:

```text
A --- B --- C -------- M  (main)
       \              /
        D -------- E
```

Git creates a merge commit `M` when a merge commit is needed.

The original commits remain unchanged.

### Using Git Rebase

```bash
git switch feature

git rebase main
```

Result:

```text
A --- B --- C --- D' --- E'  (feature)
```

Git replays the feature commits on top of `main`.

### Comparison Table

| Feature | Git Merge | Git Rebase |
|---|---|---|
| Purpose | Integrates branches | Replays commits onto another base |
| Creates merge commit | Sometimes | Normally no |
| Rewrites commit history | No | Yes |
| Changes existing commit hashes | No | Yes, for replayed commits |
| Preserves original branch topology | Yes | Usually no |
| Produces linear history | Not necessarily | Usually |
| Best suited for | Shared branches | Local feature branches |

### When Should You Use Each?

**Use Merge when:**
- Working with shared branches.
- You want to preserve the complete history of branch integration.
- You don't want to rewrite existing commits.

**Use Rebase when:**
- Updating your local feature branch.
- Cleaning up commits before submitting a PR/MR.
- You want a linear Git history.
- You are working with commits that have not yet been shared.

---

# 4. Basic Git Rebase Command

The basic syntax is:

```bash
git rebase <base-branch>
```

Example:

```bash
git switch feature/login

git rebase main
```

Here:

- `feature/login` is the current branch.
- `main` is the branch onto which you want to replay your commits.

Git identifies the commits unique to your current branch and replays them on top of `main`.

### Important Commands

| Command | Description |
|---|---|
| `git rebase main` | Rebase current branch onto main |
| `git rebase development` | Rebase current branch onto development |
| `git rebase origin/main` | Rebase current branch onto fetched remote main |
| `git rebase --continue` | Continue after resolving conflicts |
| `git rebase --abort` | Cancel the ongoing rebase |
| `git rebase --skip` | Skip the current commit being replayed |
| `git rebase -i HEAD~3` | Start interactive rebase for recent commits |

---

# 5. Understanding the Rebase Workflow

Let's understand rebase with a practical example.

Suppose you have this project:

```text
expense-tracker/
│
├── app.js
├── auth.js
└── package.json
```

You have two branches:

```text
main
feature/authentication
```

### Step 1: Switch to Main

```bash
git switch main
```

### Step 2: Create a Commit on Main

Modify `app.js`:

```javascript
console.log("Expense Tracker Application");
console.log("Application initialized");
```

Commit:

```bash
git add app.js

git commit -m "feat: initialize application"
```

### Step 3: Create a Feature Branch

```bash
git switch -c feature/authentication
```

Create `auth.js`:

```javascript
function login(username, password) {
    return username && password;
}

module.exports = { login };
```

Commit:

```bash
git add auth.js

git commit -m "feat: add login functionality"
```

### Step 4: Return to Main

```bash
git switch main
```

Make another change in `app.js`:

```javascript
console.log("Expense Tracker Application");
console.log("Application initialized");
console.log("Database connected");
```

Commit:

```bash
git add app.js

git commit -m "feat: add database initialization"
```

Now your history looks like this:

```text
A --- B  (main)
 \
  C      (feature/authentication)
```

### Step 5: Rebase Feature Branch

Switch to the feature branch:

```bash
git switch feature/authentication
```

Execute:

```bash
git rebase main
```

Expected history:

```text
A --- B  (main)
       \
        C'  (feature/authentication)
```

Your feature branch now contains the latest changes from `main`.

### Step 6: Verify History

```bash
git log --oneline --graph --decorate --all
```

You should see the feature commit on top of the latest main commit.

---

# 6. Understanding Commit Rewriting

This is one of the most important concepts in Git Rebase.

Suppose you have this commit:

```text
A --- B --- C
```

Commit `C` contains:
- A particular code change.
- A parent commit (`B`).
- Author information.
- Committer information.
- Commit message.
- Timestamps.

When Git rebases commit `C` onto another base, it creates a new commit.

For example:

```text
Original:

A --- B --- C


After Rebase:

A --- X --- C'
```

Why does the commit hash change?

Because a Git commit object contains information including:

- Tree reference.
- Parent commit reference.
- Author.
- Committer.
- Commit message.

When the parent changes, the commit object changes, resulting in a different hash.

### Important Points

1. Rebase creates new commits for replayed changes.
2. Original commits are not immediately deleted.
3. Their objects may remain in the Git object database until garbage collection removes unreachable objects.
4. Rebase changes the history of the branch being rebased.

This is why rebase is called a **history-rewriting operation**.

---

# 7. How Git Rebase Works Internally

Let's understand the process conceptually.

Suppose you have:

```text
A --- B --- C  (main)
       \
        D --- E  (feature)
```

You execute:

```bash
git switch feature

git rebase main
```

Git performs these conceptual steps:

**Step 1: Find the common ancestor**

Git identifies commit `B` as the common ancestor.

**Step 2: Identify feature commits**

Git identifies commits that are on `feature` but not on `main`:

```text
D
E
```

**Step 3: Move the feature branch to the new base**

Git prepares to replay the commits on top of `C`.

**Step 4: Replay commit D**

Git applies the changes introduced by `D` and creates a new commit `D'`.

**Step 5: Replay commit E**

Git applies the changes introduced by `E` and creates another commit `E'`.

Final result:

```text
A --- B --- C --- D' --- E'
                  (feature)
```

This is a simplified conceptual explanation of the operation. Git internally uses its merge machinery to apply commits.

---

# 8. Rebase Onto Another Branch

You can rebase your current branch onto any branch or commit.

Example:

```bash
git switch feature/payment

git rebase development
```

This replays your feature branch's unique commits onto `development`.

### Rebase Onto a Remote Branch

Suppose the latest changes are on GitHub.

First, fetch them:

```bash
git fetch origin
```

Then:

```bash
git switch feature/payment

git rebase origin/main
```

This is useful when you want to update your feature branch with the latest remote `main`.

**Important:** Fetch first so that `origin/main` represents the latest state Git has retrieved from the remote.

---

# 9. Interactive Rebase

Interactive rebase is an advanced Git feature that lets you modify commit history.

You can use it to:

- Reorder commits.
- Combine commits.
- Change commit messages.
- Remove commits.
- Edit commits.
- Split commits.

### Syntax

```bash
git rebase -i HEAD~N
```

Here, `N` represents how many recent commits you want to include in the interactive rebase.

Example:

```bash
git rebase -i HEAD~4
```

Git opens an editor containing the selected commits.

Example:

```text
pick a123456 feat: add login page
pick b234567 fix: correct login validation
pick c345678 feat: add registration page
pick d456789 docs: update README
```

The first column contains instructions for Git.

You can modify these instructions before saving and closing the editor.

---

# 10. Interactive Rebase Commands

These are the most important commands used in interactive rebase.

| Command | Meaning |
|---|---|
| `pick` | Keep the commit as it is |
| `reword` | Keep the commit but change its message |
| `edit` | Pause to modify the commit |
| `squash` | Combine with the previous commit and edit the combined message |
| `fixup` | Combine with the previous commit and discard its message |
| `drop` | Remove the commit from the rewritten history |
| `exec` | Execute a shell command |
| `break` | Pause the rebase at this point |

Let's understand the most commonly used operations.

---

# 11. Reordering Commits

Suppose your current history is:

```text
A --- B --- C --- D
```

You want to change the order of commits `B`, `C`, and `D`.

Execute:

```bash
git rebase -i HEAD~3
```

Git might show:

```text
pick b234567 feat: add login
pick c345678 feat: add registration
pick d456789 fix: update validation
```

Change the order:

```text
pick d456789 fix: update validation
pick b234567 feat: add login
pick c345678 feat: add registration
```

Save and close the editor.

Git will attempt to replay the commits in the new order.

**Important:** Reordering can cause conflicts if one commit depends on changes introduced by another commit.

---

# 12. Squashing Commits

Squashing means combining multiple commits into one commit.

Suppose you have:

```text
A --- B --- C --- D
```

Your commits are:

```text
B: feat: create login page
C: fix: correct login button
D: fix: update login validation
```

You want to combine these three commits into one meaningful commit.

Execute:

```bash
git rebase -i HEAD~3
```

Git displays:

```text
pick b234567 feat: create login page
pick c345678 fix: correct login button
pick d456789 fix: update login validation
```

Change it to:

```text
pick b234567 feat: create login page
squash c345678 fix: correct login button
squash d456789 fix: update login validation
```

Save and close the editor.

Git will open another editor for the combined commit message.

You can use:

```text
feat: implement login functionality
```

After saving, the three commits become one commit.

Before:

```text
A --- B --- C --- D
```

After:

```text
A --- B'
```

### Squash vs Fixup

| Feature | Squash | Fixup |
|---|---|---|
| Combines commits | Yes | Yes |
| Combines commit messages | Yes | No |
| Allows editing final message | Yes | Yes |
| Typical use | Combine related commits | Remove temporary/fix commit messages |

Example using fixup:

```text
pick b234567 feat: add login
fixup c345678 fix: correct button
fixup d456789 fix: validation issue
```

The final commit keeps the message from the first commit.

---

# 13. Editing Commit Messages

Suppose you have a commit:

```text
B: added login
```

But you want a better message:

```text
feat: implement user authentication
```

Execute:

```bash
git rebase -i HEAD~3
```

Change the relevant instruction from:

```text
pick b234567 added login
```

To:

```text
reword b234567 added login
```

Save and close the editor.

Git will open another editor where you can update the commit message.

Enter:

```text
feat: implement user authentication
```

Save and close.

Git creates a rewritten commit with the updated message.

---

# 14. Dropping Commits

Dropping means removing a commit from the rewritten history.

Suppose:

```text
A --- B --- C --- D
```

You want to remove commit `C`.

Execute:

```bash
git rebase -i HEAD~3
```

Change:

```text
pick b234567 feat: add login
pick c345678 test: temporary debugging
pick d456789 feat: add registration
```

To:

```text
pick b234567 feat: add login
drop c345678 test: temporary debugging
pick d456789 feat: add registration
```

You can also delete the line from the interactive rebase list.

Git will replay the remaining commits without applying the dropped commit.

**Important:** Dropping a commit may cause conflicts if later commits depend on its changes.

---

# 15. Splitting a Commit

Sometimes you accidentally combine multiple unrelated changes into one commit.

For example:

```text
Commit B:
- Add login functionality.
- Add registration functionality.
```

You want two separate commits instead.

Interactive rebase allows this.

### Step 1: Start Interactive Rebase

```bash
git rebase -i HEAD~1
```

Change:

```text
pick b234567 feat: add authentication
```

To:

```text
edit b234567 feat: add authentication
```

Save and close.

### Step 2: Reset the Commit

Git pauses at the selected commit.

Execute:

```bash
git reset HEAD^
```

This moves HEAD back one commit and unstages the changes while keeping the working directory changes.

### Step 3: Stage Login Changes

```bash
git add src/login.js
```

Create a commit:

```bash
git commit -m "feat: add login functionality"
```

### Step 4: Stage Registration Changes

```bash
git add src/register.js
```

Create another commit:

```bash
git commit -m "feat: add registration functionality"
```

### Step 5: Continue Rebase

```bash
git rebase --continue
```

Now the original commit has been split into two separate commits.

---

# 16. Rebase Conflicts

Just like merge, rebase can produce conflicts.

Suppose:

- `main` modifies a particular line.
- Your feature branch modifies the same line.

When Git tries to replay your feature commit, it may not be able to apply the change automatically.

Git pauses the rebase.

You might see:

```text
CONFLICT (content): Merge conflict in app.js
error: could not apply abc1234... update application configuration
```

### How to Resolve Rebase Conflicts

**Step 1: Check Status**

```bash
git status
```

**Step 2: Open the Conflicting File**

Example:

```javascript
<<<<<<< HEAD
console.log("Database connected");
=======
console.log("MongoDB connected");
>>>>>>> abc1234
```

During a rebase, these labels can be confusing:

- `HEAD` represents the current rebased base and changes already replayed.
- The incoming commit is the commit Git is currently trying to replay.

This differs from how people often interpret "current" and "incoming" during a normal merge.

**Step 3: Resolve the Conflict**

For example:

```javascript
console.log("MongoDB connected");
```

Remove all conflict markers.

**Step 4: Stage the Resolved File**

```bash
git add app.js
```

**Step 5: Continue Rebase**

```bash
git rebase --continue
```

Git continues replaying the remaining commits.

**Step 6: Verify History**

```bash
git log --oneline --graph --decorate --all
```

---

# 17. Git Rebase --continue

This command tells Git to continue the ongoing rebase after you have resolved a conflict or completed an edit operation.

Syntax:

```bash
git rebase --continue
```

Typical workflow:

```bash
git status

# Resolve the conflicts manually.

git add app.js

git rebase --continue
```

If another conflict occurs, repeat the process.

**Important:** You must stage resolved files before continuing.

---

# 18. Git Rebase --abort

Sometimes a rebase becomes complicated, and you want to cancel the entire operation.

Use:

```bash
git rebase --abort
```

This aborts the ongoing rebase and restores the branch to its pre-rebase state, subject to Git's operation and working-tree safeguards.

Example:

```bash
git rebase main
```

Suppose conflicts occur and you decide not to continue.

Execute:

```bash
git rebase --abort
```

The rebase stops.

**Remember:** `--abort` is useful when you want to return to the state before the rebase started.

---

# 19. Git Rebase --skip

This command skips the commit currently being replayed.

Syntax:

```bash
git rebase --skip
```

Example:

Suppose Git is trying to replay commit `C`, but you decide that its changes are no longer needed.

Instead of resolving the conflict, you execute:

```bash
git rebase --skip
```

Git moves on to the next commit.

**Warning:** Skipping a commit means its changes are omitted from the rewritten branch. Do not use this command simply to get past a difficult conflict.

### Continue vs Abort vs Skip

| Command | Purpose |
|---|---|
| `git rebase --continue` | Continue after resolving conflicts |
| `git rebase --abort` | Cancel the complete rebase |
| `git rebase --skip` | Omit the current commit and continue |

---

# 20. Git Rebase --onto

This is a more advanced rebase operation.

It allows you to select a range of commits and replay them onto a different base.

### Syntax

```bash
git rebase --onto <new-base> <upstream> [branch]
```

Meaning:

- `new-base`: Where the selected commits should be replayed.
- `upstream`: The commit that defines the lower boundary of the selected range.
- `branch`: Optional branch to rebase. If omitted, Git uses the current branch.

Git selects commits reachable from the specified branch but not from `upstream`, then replays them onto `new-base`.

### Example

Suppose you have:

```text
A --- B --- C  (main)
       \
        D --- E  (feature-A)
               \
                F --- G  (feature-B)
```

Here:

- `feature-A` starts from `main`.
- `feature-B` starts from `feature-A`.
- You now want to move only the `feature-B` commits (`F` and `G`) directly onto `main`.

Execute:

```bash
git switch feature-B

git rebase --onto main feature-A feature-B
```

Result:

```text
A --- B --- C  (main)
       \
        D --- E  (feature-A)

C --- F' --- G'  (feature-B)
```

The commits unique to `feature-B` after `feature-A` have been replayed directly onto `main`.

### Why Is `--onto` Useful?

It is useful when:

- Moving a feature branch to another base.
- Removing an unwanted dependency on another branch.
- Reorganizing complex branch structures.
- Extracting selected commits from a branch.

---

# 21. Git Pull --Rebase

Normally, `git pull` fetches remote changes and integrates them using a merge or rebase strategy, depending on configuration and options.

You can explicitly request rebase:

```bash
git pull --rebase
```

This performs two conceptual operations:

1. Fetch remote changes.
2. Replay your local commits on top of the fetched upstream branch.

### Example

Suppose your local history is:

```text
A --- B  (origin/main)
       \
        C --- D  (local main)
```

Another developer has pushed commit `B` to the remote, while you have local commits `C` and `D`.

The remote branch advances to `E`:

```text
A --- B --- E  (origin/main)
       \
        C --- D  (local main)
```

You execute:

```bash
git pull --rebase
```

Result:

```text
A --- B --- E --- C' --- D'
```

Your local commits are replayed on top of the latest remote commit.

### Configure Pull to Use Rebase

You can configure Git globally:

```bash
git config --global pull.rebase true
```

Now a normal:

```bash
git pull
```

will use rebase for applicable pulls unless overridden.

To check:

```bash
git config --global --get pull.rebase
```

To disable this setting:

```bash
git config --global pull.rebase false
```

### Pull with Autostash

If you have uncommitted local changes, you can use:

```bash
git pull --rebase --autostash
```

Git temporarily stashes local changes, performs the rebase, and attempts to reapply those changes afterward.

Be aware that reapplying them can itself produce conflicts.

---

# 22. Rebase and Shared Branches

This is one of the most important professional Git rules.

**Avoid rebasing commits that other developers have already pulled and are building work on.**

Why?

Because rebase rewrites commit history and creates new commit IDs.

### Example

Suppose you pushed this history:

```text
A --- B --- C  (origin/feature)
```

Another developer pulled commit `C` and started working on it.

You then rebase your branch and force-push a rewritten history:

```text
A --- B --- C'
```

Now the other developer has the old commit `C`, while the remote has the new commit `C'`.

This can create confusing histories and duplicate-looking commits when they synchronize.

### Recommended Practice

| Situation | Recommended Operation |
|---|---|
| Local feature branch | Rebase |
| Feature branch not yet shared | Rebase |
| Updating local feature branch from main | Rebase |
| Shared team branch | Usually merge |
| Production branch | Usually merge through PR/MR |
| Public commits already used by others | Avoid rewriting |

### What If You Must Push After Rebase?

If you have already pushed your feature branch and then intentionally rebased it, a normal push may be rejected.

You may need:

```bash
git push --force-with-lease
```

This is safer than:

```bash
git push --force
```

`--force-with-lease` checks that the remote branch is still at the value Git expects before overwriting it.

However, it does not make rewriting shared history harmless. Coordinate with other contributors before doing this.

---

# 23. Reflog and Rebase Recovery

Sometimes you accidentally perform a rebase and lose track of your previous branch state.

Git provides a feature called **Reflog**, which records recent updates to local references.

We will study it in detail in Phase 54.

For now, understand this recovery technique.

### Step 1: Check Reflog

```bash
git reflog
```

Example:

```text
abc1234 HEAD@{0}: rebase finished
def5678 HEAD@{1}: rebase: checkout main
xyz9876 HEAD@{2}: commit: add authentication
```

### Step 2: Identify the Previous Commit

Find the commit representing your branch before the rebase.

### Step 3: Create a Recovery Branch

Suppose the old commit hash is `xyz9876`.

Execute:

```bash
git branch backup-before-rebase xyz9876
```

Now you have a branch pointing to the old commit.

You can inspect it:

```bash
git switch backup-before-rebase
```

**Important:** Prefer creating a recovery branch before performing a destructive reset. Do not assume `HEAD@{1}` always represents the correct pre-rebase state; inspect the reflog entries first.

---

# 24. Other Useful Rebase Options

| Command | Description |
|---|---|
| `git rebase --continue` | Continue ongoing rebase |
| `git rebase --abort` | Abort ongoing rebase |
| `git rebase --skip` | Skip current commit |
| `git rebase --quit` | Stop rebase without resetting HEAD, index, or working tree |
| `git rebase -i HEAD~3` | Interactive rebase |
| `git rebase --onto main feature-A feature-B` | Replay selected commits onto another base |
| `git rebase --root` | Rebase starting from the root commit |
| `git rebase --rebase-merges main` | Rebase while attempting to recreate merge topology |
| `git rebase --autostash main` | Temporarily stash and reapply local changes |
| `git rebase --update-refs main` | Update eligible local refs pointing into rewritten history |

### Important: `--rebase-merges`

By default, rebase generally flattens branch history rather than preserving merge commits.

If you want Git to recreate merge topology during rebase, you can use:

```bash
git rebase --rebase-merges main
```

This is useful when the original branch contains meaningful merge structure.

---

# 25. Practical Exercise: Git Rebase

Let's practice everything using a local repository.

### Step 1: Create a Repository

```bash
mkdir git-rebase-practice

cd git-rebase-practice

git init
```

### Step 2: Create the First Commit

Create `app.js`:

```javascript
console.log("Expense Tracker");
```

Execute:

```bash
git add .

git commit -m "chore: initialize project"
```

### Step 3: Create a Feature Branch

```bash
git switch -c feature/login
```

Create `login.js`:

```javascript
function login(username, password) {
    return username && password;
}

module.exports = login;
```

Commit:

```bash
git add .

git commit -m "feat: add login functionality"
```

### Step 4: Return to Main

```bash
git switch main
```

Update `app.js`:

```javascript
console.log("Expense Tracker");
console.log("Database initialized");
```

Commit:

```bash
git add .

git commit -m "feat: initialize database"
```

### Step 5: Rebase Feature Branch

```bash
git switch feature/login

git rebase main
```

### Step 6: Verify History

```bash
git log --oneline --graph --decorate --all
```

Your feature branch should now contain the latest main commit followed by your login commit.

### Step 7: Practice Interactive Rebase

Create two additional commits on your feature branch.

Then execute:

```bash
git rebase -i HEAD~2
```

Practice:
1. Changing a commit message using `reword`.
2. Combining commits using `squash`.
3. Removing a commit using `drop`.

Use a disposable practice repository so you can safely experiment.

---

# 26. Common Git Rebase Mistakes

| Mistake | Explanation | Solution |
|---|---|---|
| Rebasing the wrong branch | You may rewrite unintended history | Check `git branch --show-current` |
| Rebasing shared commits | Can disrupt collaborators | Coordinate or use merge |
| Forgetting to resolve conflicts | Rebase cannot continue | Resolve and stage files |
| Using `--skip` unnecessarily | May discard intended changes | Inspect the current commit first |
| Force-pushing without checking | May overwrite remote work | Prefer `--force-with-lease` |
| Losing track of old commits | Rewritten history may be confusing | Use `git reflog` |
| Reordering dependent commits | May introduce conflicts | Preserve logical commit dependencies |

---

# 27. Important Git Rebase Interview Questions

### Q1. What is Git Rebase?

Git Rebase is an operation that replays commits from one branch onto another base commit.

### Q2. What is the difference between Merge and Rebase?

Merge integrates histories and may create a merge commit. Rebase replays commits onto another base and creates new commit hashes.

### Q3. Does Rebase change commit hashes?

Yes. Replayed commits receive new hashes because their commit objects change, typically due to different parent references.

### Q4. Does Rebase delete original commits?

Not immediately. Original commits may remain in Git's object database until they become unreachable and are eventually garbage-collected.

### Q5. What is Interactive Rebase?

Interactive Rebase allows you to modify commit history by reordering, squashing, editing, dropping, or changing commit messages.

### Q6. What is the difference between `squash` and `fixup`?

Both combine commits. `squash` lets you combine commit messages, whereas `fixup` discards the message of the commit being combined.

### Q7. What does `git rebase --continue` do?

It continues an ongoing rebase after conflicts have been resolved and staged.

### Q8. What does `git rebase --abort` do?

It cancels an ongoing rebase and restores the pre-rebase state.

### Q9. What does `git rebase --skip` do?

It skips the commit currently being replayed.

### Q10. Why should we avoid rebasing shared branches?

Because rebase rewrites commit history, potentially causing other developers' local histories to diverge from the rewritten remote history.

### Q11. What is `git pull --rebase`?

It fetches remote changes and replays local commits on top of the fetched upstream branch.

### Q12. What is `git rebase --onto`?

It allows you to select commits based on an upstream boundary and replay them onto a different base.

### Q13. Can we recover commits after rebase?

Yes. Git Reflog can help locate previous commit references and recover them.

### Q14. Does Rebase always create a linear history?

Ordinary rebase generally produces linear history by replaying commits. The `--rebase-merges` option can recreate merge topology.

---

# 28. Knowledge Check

Try answering these questions before moving to the next phase.

1. What is Git Rebase?
2. Why do developers use Rebase?
3. What is the difference between Git Merge and Git Rebase?
4. Does Rebase create new commit hashes?
5. What is a common ancestor?
6. What does `git rebase main` do?
7. What is Interactive Rebase?
8. What is the purpose of `pick`?
9. What is the difference between `squash` and `fixup`?
10. How do you change an existing commit message?
11. How do you remove a commit using Interactive Rebase?
12. How do you resolve a Rebase conflict?
13. What does `git rebase --continue` do?
14. What does `git rebase --abort` do?
15. What does `git rebase --skip` do?
16. What is `git rebase --onto`?
17. What is the purpose of `git pull --rebase`?
18. Why should we avoid rebasing shared branches?
19. What is `git push --force-with-lease`?
20. How can Git Reflog help recover previous commits?

---

# 29. Final Revision – Phase 53

| Concept | Command |
|---|---|
| Rebase current branch onto main | `git rebase main` |
| Rebase onto remote main | `git rebase origin/main` |
| Interactive rebase | `git rebase -i HEAD~3` |
| Change commit message | `reword` |
| Edit commit | `edit` |
| Combine commits | `squash` |
| Combine without keeping message | `fixup` |
| Remove commit | `drop` |
| Continue rebase | `git rebase --continue` |
| Abort rebase | `git rebase --abort` |
| Skip current commit | `git rebase --skip` |
| Rebase selected commits onto another base | `git rebase --onto` |
| Pull using rebase | `git pull --rebase` |
| Rebase while preserving merge topology | `git rebase --rebase-merges` |
| Inspect commit history | `git log --oneline --graph --decorate --all` |
| Inspect previous reference positions | `git reflog` |

### Five Things You Must Remember

1. **Rebase replays commits** onto another base.
2. **Rebase rewrites history**, creating new commit hashes for replayed commits.
3. **Interactive Rebase** helps clean and organize commit history.
4. **Never casually rebase shared commits** that other developers depend on.
5. **Git Reflog** can help recover previous branch positions after an accidental rebase.

---

## Next Phase

**Phase 54: Git Reflog – Complete Learning Guide**

In the next phase, we will learn how Git tracks previous HEAD positions, how to recover deleted branches, how to restore commits after reset or rebase, and how to troubleshoot lost Git history.