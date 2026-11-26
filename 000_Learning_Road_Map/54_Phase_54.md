# Phase 54: Git Reflog – Complete Learning Guide

## 1. What Is Git Reflog?

**Git Reflog (Reference Log)** is a Git feature that records changes to the positions of references, particularly `HEAD` and branch references, in your local repository.

In simple words:

**Git Reflog maintains a history of where your HEAD and branch references have previously pointed.**

It is especially useful when:
- You accidentally delete a branch.
- You accidentally reset a commit.
- You perform an incorrect rebase.
- You accidentally amend a commit.
- You lose track of a previous commit.
- You want to recover work after modifying Git history.

### Example

Suppose your Git history looks like this:

```text
A --- B --- C --- D  (main)
```

You accidentally execute:

```bash
git reset --hard HEAD~2
```

Your branch now points to commit `B`:

```text
A --- B  (main)
```

Commits `C` and `D` are no longer reachable through `main`.

Does that mean they are immediately deleted?

**No.**

Git Reflog may still contain references to the previous positions of HEAD, allowing you to recover those commits.

---

## 2. Why Do We Need Git Reflog?

Git provides commands such as:

- `git reset`
- `git rebase`
- `git commit --amend`
- `git branch -D`

These commands can change or remove references to commits.

Sometimes, you perform these operations accidentally.

For example:

```bash
git reset --hard HEAD~3
```

You might lose access to your last three commits through your current branch.

Without Reflog, finding those commits could be difficult.

With Reflog, you can inspect previous HEAD positions and recover them.

### Real-World Scenario

Imagine you are developing a Next.js application.

Your commit history:

```text
A --- B --- C --- D
```

You accidentally execute:

```bash
git reset --hard HEAD~2
```

Now:

```text
A --- B
```

You realize that commits `C` and `D` contained important code.

You execute:

```bash
git reflog
```

Git displays the previous HEAD positions.

You identify the commit before the reset and recover it.

This is one of the most important Git recovery techniques.

---

# 3. Understanding Git Reflog Internally

Git maintains reference logs inside the `.git/logs/` directory.

A typical repository may contain:

```text
.git/
│
├── logs/
│   │
│   ├── HEAD
│   │
│   └── refs/
│       │
│       └── heads/
│           │
│           ├── main
│           └── feature/login
│
├── refs/
├── objects/
├── HEAD
└── config
```

Important files:

| File | Purpose |
|---|---|
| `.git/logs/HEAD` | Records changes to HEAD |
| `.git/logs/refs/heads/main` | Records updates to the main branch |
| `.git/logs/refs/heads/feature/login` | Records updates to the feature/login branch |

Git may also use other reference logs depending on the repository and operations.

### Important Difference

Git Reflog is not the same as Git commit history.

**Git commit history:**
- Shows commits reachable through the current references.
- Helps understand project development history.
- Can be inspected using `git log`.

**Git Reflog:**
- Shows previous positions of local references.
- Helps recover commits after history modifications.
- Can be inspected using `git reflog`.

---

# 4. Basic Git Reflog Command

The basic command is:

```bash
git reflog
```

Example output:

```text
a123456 HEAD@{0}: commit: add payment functionality
b234567 HEAD@{1}: commit: add authentication
c345678 HEAD@{2}: checkout: moving from main to feature/payment
d456789 HEAD@{3}: reset: moving to HEAD~1
e567890 HEAD@{4}: commit: add expense validation
```

Let's understand the output.

| Part | Meaning |
|---|---|
| `a123456` | Commit hash |
| `HEAD@{0}` | Most recent HEAD position |
| `HEAD@{1}` | Previous HEAD position |
| `commit:` | Operation performed |
| `add payment functionality` | Commit message |

### Understanding HEAD@{N}

Reflog uses a notation like:

```text
HEAD@{0}
HEAD@{1}
HEAD@{2}
HEAD@{3}
```

Meaning:

| Reference | Meaning |
|---|---|
| `HEAD@{0}` | Most recent HEAD position |
| `HEAD@{1}` | Previous HEAD position |
| `HEAD@{2}` | Two reflog entries back |
| `HEAD@{3}` | Three reflog entries back |

**Important:** These are reflog entry positions, not necessarily commit numbers.

For example, a checkout can create a reflog entry even though no new commit was created.

---

# 5. Understanding Reflog After Git Reset

Let's understand the most important recovery scenario.

### Step 1: Create a Repository

```bash
mkdir reflog-practice

cd reflog-practice

git init
```

### Step 2: Create Three Commits

Create `app.js`:

```javascript
console.log("Expense Tracker");
```

Commit:

```bash
git add .

git commit -m "commit 1: initialize project"
```

Add another line:

```javascript
console.log("Database connected");
```

Commit:

```bash
git add .

git commit -m "commit 2: connect database"
```

Add another line:

```javascript
console.log("Authentication enabled");
```

Commit:

```bash
git add .

git commit -m "commit 3: add authentication"
```

Your history:

```text
A --- B --- C  (main)
```

### Step 3: Verify History

```bash
git log --oneline
```

Example:

```text
c345678 commit 3: add authentication
b234567 commit 2: connect database
a123456 commit 1: initialize project
```

### Step 4: Accidentally Reset

Execute:

```bash
git reset --hard HEAD~2
```

Now your branch points to the first commit:

```text
A  (main)
```

Your last two commits are no longer reachable through `main`.

### Step 5: Check Reflog

```bash
git reflog
```

Example:

```text
a123456 HEAD@{0}: reset: moving to HEAD~2
c345678 HEAD@{1}: commit: commit 3: add authentication
b234567 HEAD@{2}: commit: commit 2: connect database
a123456 HEAD@{3}: commit: commit 1: initialize project
```

You can identify the previous HEAD position before the reset.

### Step 6: Recover the Previous State

One option:

```bash
git reset --hard HEAD@{1}
```

This moves your current branch back to the commit referenced by that reflog entry.

Alternatively, you can use the commit hash:

```bash
git reset --hard c345678
```

Your history is restored:

```text
A --- B --- C  (main)
```

**Important:** Before using `reset --hard`, ensure that you do not have uncommitted work you need to preserve. It overwrites tracked working-directory changes.

---

# 6. Recover a Deleted Branch Using Reflog

This is another very important use case.

Suppose you have these branches:

```text
main
feature/login
```

Your feature branch contains important commits.

```text
A --- B --- C  (main)
       \
        D --- E  (feature/login)
```

You accidentally delete the branch:

```bash
git branch -D feature/login
```

Now the branch reference is gone.

However, the commits may still be recoverable through Reflog.

### Step 1: Check Reflog

```bash
git reflog
```

Look for the commit where you last worked on `feature/login`.

Example:

```text
e123456 HEAD@{0}: checkout: moving from feature/login to main
d234567 HEAD@{1}: commit: add login validation
c345678 HEAD@{2}: commit: add login page
```

### Step 2: Identify the Latest Feature Commit

Suppose:

```text
d234567
```

is the latest commit from your deleted feature branch.

### Step 3: Recreate the Branch

```bash
git branch feature/login d234567
```

Your branch has been restored.

### Step 4: Verify

```bash
git branch
```

Expected:

```text
* main
  feature/login
```

You can now switch to it:

```bash
git switch feature/login
```

### Important

A deleted branch does not necessarily mean its commits are immediately deleted.

If the commits are still available in the repository's object database, Reflog or other references may help you recover them.

However, recovery is not guaranteed forever. Reflog entries expire, and unreachable objects may eventually be removed by garbage collection.

---

# 7. Recover After an Accidental Rebase

Remember Phase 53?

We learned that Rebase rewrites commit history.

Suppose your original history was:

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

The result:

```text
A --- B --- C --- D' --- E'  (feature)
```

But suppose you accidentally rebased onto the wrong branch.

You want to restore the original history.

### Step 1: Check Reflog

```bash
git reflog
```

Example:

```text
e987654 HEAD@{0}: rebase finished: returning to refs/heads/feature
f123456 HEAD@{1}: rebase: add second feature
a234567 HEAD@{2}: rebase: add first feature
d345678 HEAD@{3}: rebase (start): checkout development
c456789 HEAD@{4}: checkout: moving from main to feature
```

### Step 2: Identify the Pre-Rebase Position

Find the entry corresponding to the branch position before the rebase started.

In this example:

```text
HEAD@{4}
```

### Step 3: Recover

You can create a backup branch:

```bash
git branch backup-before-rebase HEAD@{4}
```

Then inspect it:

```bash
git switch backup-before-rebase
```

You have recovered access to the original history.

**Professional tip:** Before a complicated rebase, create a backup branch:

```bash
git branch backup-feature
```

This gives you an easy recovery point.

---

# 8. Git Reflog vs Git Log

These commands serve different purposes.

| Feature | Git Log | Git Reflog |
|---|---|---|
| Purpose | Displays commit history | Displays reference movement history |
| Shows reachable commits | Yes | Shows commits referenced by logged positions |
| Shows previous HEAD positions | No | Yes |
| Helps recover reset commits | Not reliably by itself | Yes |
| Shows branch checkout operations | No | Yes |
| Shows reset operations | No | Yes |
| Local or remote | Repository history may be shared | Local to your repository |

### Example

Suppose:

```bash
git reset --hard HEAD~2
```

After this operation:

```bash
git log --oneline
```

may no longer show the two commits removed from the current branch history.

But:

```bash
git reflog
```

may still show the previous HEAD positions.

This is the major difference.

---

# 9. Git Reflog for Specific Branches

By default:

```bash
git reflog
```

shows the HEAD reflog.

You can also inspect the reflog for a particular branch.

### Syntax

```bash
git reflog show <branch-name>
```

Example:

```bash
git reflog show main
```

For a feature branch:

```bash
git reflog show feature/login
```

This displays recorded updates to that branch reference, where a reflog exists.

### Compare Commands

| Command | Description |
|---|---|
| `git reflog` | Show HEAD reflog |
| `git reflog show main` | Show main branch reflog |
| `git reflog show feature/login` | Show feature branch reflog |
| `git reflog show --all` | Show reflogs for all references that have them |

---

# 10. Git Reflog with Custom Options

Git Reflog supports several useful options.

### 1. Show More Entries

```bash
git reflog -n 20
```

Displays the latest 20 entries.

### 2. Show Full Commit Hashes

```bash
git reflog --format=fuller
```

Displays more detailed commit and reflog information.

### 3. Show Reflog for All References

```bash
git reflog show --all
```

Shows available reflogs for multiple references.

### 4. Show Dates

```bash
git reflog --date=relative
```

Example:

```text
abc1234 HEAD@{2 minutes ago}: commit: add login
def5678 HEAD@{10 minutes ago}: checkout: moving from main to feature
```

Other date formats include:

```bash
git reflog --date=local
git reflog --date=iso
git reflog --date=short
```

### 5. Show Reflog with One-Line Format

```bash
git reflog --oneline
```

This provides a compact representation.

---

# 11. Reflog Expiration

Reflog entries are not permanent.

Git automatically expires old reflog entries according to configuration and maintenance policies.

Two important configuration settings are:

| Configuration | Default |
|---|---|
| `gc.reflogExpire` | 90 days |
| `gc.reflogExpireUnreachable` | 30 days |

These are typical defaults for ordinary repositories; per-reference settings and explicit options can change them.

### Meaning

**`gc.reflogExpire`**

Normally controls expiration of older reflog entries.

**`gc.reflogExpireUnreachable`**

Normally controls expiration of reflog entries that refer to commits no longer reachable from the current tip of a branch or tag.

For example:

```text
A --- B --- C
```

Suppose you reset the branch from `C` to `A`.

Now `B` and `C` are unreachable from the branch.

Git normally keeps unreachable reflog entries for a shorter period.

### Check Configuration

```bash
git config --get gc.reflogExpire
```

```bash
git config --get gc.reflogExpireUnreachable
```

### Change Expiration Settings

For example, you can configure a longer expiration period:

```bash
git config --global gc.reflogExpire 180.days
```

And:

```bash
git config --global gc.reflogExpireUnreachable 90.days
```

These settings affect future expiration behavior; they do not guarantee recovery of objects already pruned.

**Important:** Do not change these settings unnecessarily. Understand repository maintenance and storage implications first.

---

# 12. Git Reflog and Garbage Collection

Git stores commits, trees, and blobs inside its object database.

Remember Phase 51?

We learned about:

- Blob objects.
- Tree objects.
- Commit objects.
- Tag objects.

Sometimes, commits become unreachable after operations such as:

```bash
git reset --hard
```

or:

```bash
git branch -D feature/login
```

These objects may remain in the object database temporarily.

Git's garbage collection process can eventually remove unreachable objects that are no longer protected by references or reflogs.

### Useful Commands

Check repository object statistics:

```bash
git count-objects -v
```

Run garbage collection:

```bash
git gc
```

Find unreachable objects:

```bash
git fsck --unreachable
```

Find unreachable objects, including dangling objects:

```bash
git fsck --full --no-reflogs --unreachable
```

### What Is a Dangling Commit?

A dangling commit is a commit object that is not reachable through the current references or other objects in the usual reference traversal.

For example:

```text
A --- B --- C

A  (main)
```

If `B` and `C` are no longer reachable from any branch or tag, Git may identify them as dangling commits.

You can inspect an identified commit:

```bash
git show <commit-hash>
```

You can recover it by creating a branch:

```bash
git branch recovered-work <commit-hash>
```

**Important:** Reflog is usually the first recovery method to try. `git fsck` is useful when the relevant reflog entry is no longer available.

---

# 13. Git Reflog and ORIG_HEAD

In Phase 52, we learned about `ORIG_HEAD`.

Let's connect it with Reflog.

`ORIG_HEAD` is a special reference that Git updates during certain operations to record a previous important HEAD position.

For example:

```bash
git reset --hard HEAD~2
```

You may be able to inspect the previous position with:

```bash
git show ORIG_HEAD
```

You can also inspect its hash:

```bash
git rev-parse ORIG_HEAD
```

In some cases, you can restore it:

```bash
git reset --hard ORIG_HEAD
```

### ORIG_HEAD vs Reflog

| Feature | ORIG_HEAD | Reflog |
|---|---|---|
| Purpose | Stores a previous important HEAD position | Records reference movements |
| Number of saved positions | Usually one current value | Multiple historical entries |
| Recovery usefulness | Useful for recent operations | More comprehensive |
| Can be overwritten | Yes | Entries are retained until expiration |

**Remember:** ORIG_HEAD is convenient, but Reflog provides a broader recovery history.

---

# 14. Recover a Commit After Git Commit --Amend

Suppose you have:

```text
A --- B --- C
```

You accidentally amend commit `C`:

```bash
git commit --amend
```

Now Git creates a replacement commit `C'`.

```text
A --- B --- C'
```

The original commit `C` is no longer the current branch tip.

If you need the original commit:

### Step 1: Inspect Reflog

```bash
git reflog
```

Example:

```text
abc1234 HEAD@{0}: commit (amend): update authentication
def5678 HEAD@{1}: commit: add authentication
```

### Step 2: Recover Original Commit

Create a backup branch:

```bash
git branch original-commit def5678
```

Now the original commit is accessible through that branch.

This is useful when an accidental amend removes important changes or the original commit message.

---

# 15. Git Reflog and HEAD Movement

Reflog records changes to HEAD, including many operations that do not create commits.

For example:

### Switching Branches

```bash
git switch main
```

### Creating a Branch

```bash
git switch -c feature/dashboard
```

### Resetting HEAD

```bash
git reset --hard HEAD~1
```

### Rebasing

```bash
git rebase main
```

### Committing

```bash
git commit -m "feat: add dashboard"
```

After these operations, you can inspect:

```bash
git reflog
```

This is why Reflog is often described as a history of where HEAD has been.

---

# 16. Reflog Recovery Best Practices

When you accidentally lose work, follow this recovery procedure.

### Step 1: Stop Making Unnecessary Changes

Avoid additional resets, rebases, or garbage collection operations until you understand the current state.

### Step 2: Inspect Current Status

```bash
git status
```

### Step 3: Inspect Reflog

```bash
git reflog
```

### Step 4: Identify the Required Commit

Look for:
- Previous branch positions.
- Reset operations.
- Rebase operations.
- Amend operations.
- Branch checkout operations.

### Step 5: Create a Recovery Branch

```bash
git branch recovery-branch <commit-hash>
```

### Step 6: Inspect Recovered Work

```bash
git switch recovery-branch
```

Check the files:

```bash
git status
```

Inspect history:

```bash
git log --oneline --graph
```

### Step 7: Restore Your Main Branch if Necessary

After verifying the recovered work, you can merge or cherry-pick the required commits into your working branch.

**Professional recommendation:** Create a recovery branch first rather than immediately using `git reset --hard`.

---

# 17. Important Git Reflog Commands

| Command | Purpose |
|---|---|
| `git reflog` | Show HEAD reflog |
| `git reflog show main` | Show main branch reflog |
| `git reflog show --all` | Show available reflogs |
| `git reflog -n 20` | Show latest 20 entries |
| `git reflog --date=relative` | Show relative dates |
| `git reflog --date=iso` | Show ISO dates |
| `git branch recovery <hash>` | Create a recovery branch |
| `git reset --hard HEAD@{1}` | Reset to a previous HEAD position |
| `git show ORIG_HEAD` | Inspect previous important HEAD position |
| `git fsck --unreachable` | Find unreachable objects |
| `git count-objects -v` | Inspect object database statistics |

---

# 18. Practical Exercise: Recover Lost Commits

Let's perform a complete recovery exercise.

### Step 1: Create a Repository

```bash
mkdir reflog-recovery-project

cd reflog-recovery-project

git init
```

### Step 2: Create Three Commits

Create `app.js`:

```javascript
console.log("Application started");
```

Commit:

```bash
git add .

git commit -m "chore: initialize application"
```

Add:

```javascript
console.log("Database connected");
```

Commit:

```bash
git add .

git commit -m "feat: connect database"
```

Add:

```javascript
console.log("Authentication enabled");
```

Commit:

```bash
git add .

git commit -m "feat: add authentication"
```

### Step 3: Verify Commit History

```bash
git log --oneline
```

### Step 4: Reset Two Commits

```bash
git reset --hard HEAD~2
```

### Step 5: Inspect Reflog

```bash
git reflog
```

Identify the commit that contained authentication functionality.

### Step 6: Recover Using a New Branch

```bash
git branch recovered-authentication <commit-hash>
```

Replace `<commit-hash>` with the actual hash from your Reflog.

### Step 7: Switch to the Recovery Branch

```bash
git switch recovered-authentication
```

### Step 8: Verify the Code

Open `app.js`.

You should find:

```javascript
console.log("Application started");
console.log("Database connected");
console.log("Authentication enabled");
```

Congratulations! You have recovered commits that were removed from the current branch history.

---

# 19. Common Git Reflog Mistakes

| Mistake | Explanation | Correct Approach |
|---|---|---|
| Assuming Reflog is permanent | Entries expire | Recover important commits promptly |
| Confusing Reflog with Git Log | They track different information | Understand their purposes |
| Resetting without checking Reflog | You might lose access to useful references | Inspect Reflog before recovery |
| Using the wrong `HEAD@{N}` | Reflog positions change with new operations | Inspect the actual commit hash |
| Running garbage collection too early | Unreachable objects may be removed | Recover work before maintenance |
| Assuming deleted branches are permanently lost | Their commits may still exist | Search Reflog and use `git fsck` if necessary |
| Immediately using `reset --hard` | May overwrite useful working changes | Create a recovery branch first |

---

# 20. Important Git Reflog Interview Questions

### Q1. What is Git Reflog?

Git Reflog records changes to local Git references, particularly HEAD, and helps recover previous commit positions.

### Q2. What is the difference between Git Log and Git Reflog?

Git Log displays commit history reachable through references, whereas Reflog records previous reference positions.

### Q3. Can we recover commits after `git reset --hard`?

Yes. If the relevant commits are still available, Reflog can help locate and recover them.

### Q4. Can we recover a deleted branch using Reflog?

Yes. Identify the branch's previous commit and recreate the branch using:

```bash
git branch feature-name <commit-hash>
```

### Q5. What is `HEAD@{0}`?

It represents the most recent entry in the HEAD reflog.

### Q6. What is `HEAD@{1}`?

It represents the previous HEAD reflog entry.

### Q7. Where is Reflog stored?

Reflog data is stored inside the repository's `.git/logs/` directory.

### Q8. Is Reflog shared with other developers?

No. Reflog is local to your repository and is not normally pushed to GitHub or GitLab.

### Q9. What happens when Reflog entries expire?

The entries are removed. If their commits are no longer reachable through other references, those objects may eventually be removed by garbage collection.

### Q10. What is the difference between ORIG_HEAD and Reflog?

ORIG_HEAD stores a previous important HEAD position, whereas Reflog maintains multiple historical reference movements.

### Q11. Can Reflog recover an accidentally amended commit?

Yes. The original commit may still be accessible through a previous Reflog entry.

### Q12. What is a dangling commit?

A dangling commit is a commit object that is not reachable through the usual reference traversal.

### Q13. What does `git fsck` do?

It checks Git object database integrity and can help locate unreachable or dangling objects.

### Q14. Is Reflog a backup system?

No. Reflog is a local recovery mechanism, not a replacement for regular backups or remote repositories.

---

# 21. Knowledge Check

Try answering these questions before moving to the next phase.

1. What is Git Reflog?
2. Why do we need Reflog?
3. What is the difference between Git Log and Git Reflog?
4. What does `HEAD@{0}` represent?
5. What does `HEAD@{1}` represent?
6. Where does Git store Reflog information?
7. How can you recover commits after `git reset --hard`?
8. How can you recover a deleted branch?
9. Can Reflog recover commits after an accidental rebase?
10. What is the difference between ORIG_HEAD and Reflog?
11. What is a dangling commit?
12. What does `git fsck` do?
13. What happens when Reflog entries expire?
14. Is Reflog shared with GitHub or GitLab?
15. How can you create a recovery branch?
16. What is the purpose of `git reflog show --all`?
17. Why should you avoid running garbage collection before attempting recovery?
18. Can Reflog help recover an accidentally amended commit?
19. Is Reflog a permanent backup?
20. What is the safest first step when you accidentally lose commits?

---

# 22. Final Revision – Phase 54

| Concept | Command |
|---|---|
| View HEAD reflog | `git reflog` |
| View branch reflog | `git reflog show main` |
| View all available reflogs | `git reflog show --all` |
| View latest 20 entries | `git reflog -n 20` |
| View relative dates | `git reflog --date=relative` |
| Recover previous HEAD position | `git reset --hard HEAD@{1}` |
| Create recovery branch | `git branch recovery <hash>` |
| Inspect a commit | `git show <hash>` |
| Inspect ORIG_HEAD | `git show ORIG_HEAD` |
| Find unreachable objects | `git fsck --unreachable` |
| Check object statistics | `git count-objects -v` |

### Five Things You Must Remember

1. Git Reflog records previous positions of local references.
2. Reflog is extremely useful for recovering commits after reset, rebase, amend, and branch deletion.
3. `HEAD@{0}` is the latest HEAD reflog entry.
4. Reflog is local and is not pushed to remote repositories.
5. Reflog entries expire, so recover important work promptly.

---

## Next Phase

**Phase 55: Git Bisect – Complete Learning Guide**

In the next phase, we will learn how to identify the exact commit that introduced a bug using binary search.

We will cover:
- What is Git Bisect?
- Understanding binary search in Git.
- `git bisect start`.
- `git bisect good`.
- `git bisect bad`.
- Automated bug detection.
- `git bisect run`.
- Practical debugging examples.
- Git Bisect vs Git Log.