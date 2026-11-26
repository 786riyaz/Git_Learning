# Phase 63: Git Advanced Diff and Merge – Complete Learning Guide

## 1. Introduction to Git Diff

`git diff` is a command used to compare changes between different versions of files in a Git repository.

It helps you understand:

- What files have changed.
- Which lines were added.
- Which lines were removed.
- What changes are staged.
- What changes are not staged.
- Differences between commits.
- Differences between branches.
- Differences between working directories.

### Simple Definition

Git Diff is a comparison mechanism that identifies differences between two versions of files.

### Example

Suppose you have a file:

**app.js**

```javascript
function greet() {
    console.log("Hello");
}
```

You modify it:

```javascript
function greet() {
    console.log("Hello World");
}
```

Now execute:

```bash
git diff
```

Output:

```diff
-    console.log("Hello");
+    console.log("Hello World");
```

Explanation:

| Symbol | Meaning |
|---|---|
| `-` | Line removed from the compared version |
| `+` | Line added in the compared version |
| No prefix | Context line, unchanged in the comparison |

Git shows exactly what changed.

---

# 2. Understanding Git's Three Important Areas

Before learning advanced diff commands, you must understand the three important areas of Git.

1. Working Directory.
2. Staging Area.
3. Repository (Commit History).

Let's understand them.

### A. Working Directory

The working directory contains your actual project files.

Example:

```text
expense-tracker/
│
├── src/
│   ├── app.js
│   └── auth.js
│
├── package.json
└── README.md
```

When you modify `app.js`, the change initially exists in your working directory.

### B. Staging Area

The staging area contains changes selected for the next commit.

You add changes using:

```bash
git add app.js
```

Now the changes are staged.

### C. Repository

The repository contains committed snapshots and their history.

You create commits using:

```bash
git commit -m "feat: update greeting"
```

### Git Workflow

```text
Working Directory
       |
       | git add
       v
 Staging Area
       |
       | git commit
       v
 Git Repository
```

Git Diff allows you to compare these areas.

---

# 3. Understanding the Four Important Git Diff Comparisons

This is one of the most important concepts in this phase.

## A. Working Directory vs Staging Area

Command:

```bash
git diff
```

This compares:

```text
Working Directory
        VS
Staging Area
```

It shows changes that you have modified but not staged.

### Example

You modify:

```javascript
console.log("Hello World");
```

But you haven't executed:

```bash
git add app.js
```

Now:

```bash
git diff
```

Displays the unstaged changes.

## B. Staging Area vs Last Commit

Command:

```bash
git diff --staged
```

You can also use:

```bash
git diff --cached
```

Both commands perform the same comparison.

They compare:

```text
Staging Area
      VS
HEAD (Latest Commit)
```

### Example

You modify:

```javascript
console.log("Hello World");
```

Then:

```bash
git add app.js
```

Now execute:

```bash
git diff --staged
```

It shows the staged changes that will be included in your next commit.

## C. Working Directory vs Last Commit

Command:

```bash
git diff HEAD
```

This compares:

```text
Working Directory
       VS
HEAD (Latest Commit)
```

It includes both staged and unstaged changes relative to the latest commit.

## D. Compare Two Commits

Command:

```bash
git diff commit1 commit2
```

This compares the file trees represented by two commits.

Example:

```bash
git diff HEAD~1 HEAD
```

This displays the differences between the previous commit and the current commit.

### Comparison Table

| Command | Comparison |
|---|---|
| `git diff` | Working directory vs staging area |
| `git diff --staged` | Staging area vs HEAD |
| `git diff --cached` | Staging area vs HEAD |
| `git diff HEAD` | Working directory vs HEAD |
| `git diff commit1 commit2` | One commit vs another commit |

**Remember:** Understanding these four comparisons will make Git Diff much easier.

---

# 4. Understanding Git Diff Output

Let's examine a more detailed diff.

Suppose the original file is:

```javascript
function calculateTotal(price, tax) {
    return price + tax;
}

function calculateDiscount(price, discount) {
    return price - discount;
}
```

You modify it:

```javascript
function calculateTotal(price, tax) {
    return price + tax;
}

function calculateDiscount(price, discount) {
    return price - discount;
}

function calculateFinalPrice(price, tax, discount) {
    return price + tax - discount;
}
```

Now:

```bash
git diff
```

Example output:

```diff
diff --git a/app.js b/app.js
index abc1234..def5678 100644
--- a/app.js
+++ b/app.js
@@ -5,3 +5,7 @@ function calculateDiscount(price, discount) {
     return price - discount;
 }

+function calculateFinalPrice(price, tax, discount) {
+    return price + tax - discount;
+}
```

Let's understand each part.

### A. `diff --git`

```text
diff --git a/app.js b/app.js
```

Indicates that Git is comparing two versions of `app.js`.

- `a/app.js` represents the old side.
- `b/app.js` represents the new side.

### B. `index`

```text
index abc1234..def5678 100644
```

Displays abbreviated object identifiers for the compared versions and the file mode.

### C. `---` and `+++`

```text
--- a/app.js
+++ b/app.js
```

- `---` identifies the old version.
- `+++` identifies the new version.

### D. `@@`

```text
@@ -5,3 +5,7 @@
```

This is called a hunk header.

It identifies the line ranges in the old and new versions.

The general format is:

```text
@@ -old_start,old_count +new_start,new_count @@
```

For example:

```text
@@ -5,3 +5,7 @@
```

Means:

- Old version: starts at line 5 and contains 3 lines.
- New version: starts at line 5 and contains 7 lines.

### E. Added Lines

```diff
+function calculateFinalPrice(price, tax, discount) {
+    return price + tax - discount;
+}
```

The `+` indicates added lines.

### F. Removed Lines

If a line is removed:

```diff
-function calculateDiscount(price, discount) {
-    return price - discount;
-}
```

The `-` indicates removed lines.

---

# 5. Advanced Git Diff Commands

Now let's explore advanced diff options.

## A. Show Only Changed File Names

```bash
git diff --name-only
```

Displays only filenames that differ.

Example:

```text
src/app.js
src/auth.js
README.md
```

## B. Show Changed Files with Status

```bash
git diff --name-status
```

Example:

```text
M       src/app.js
A       src/auth.js
D       old-file.js
```

Common status indicators:

| Status | Meaning |
|---|---|
| `M` | Modified |
| `A` | Added |
| `D` | Deleted |
| `R` | Renamed |
| `C` | Copied |

## C. Show Statistics

```bash
git diff --stat
```

Example:

```text
src/app.js   | 10 +++++-----
src/auth.js  | 15 +++++++++++++++
README.md    |  5 +++--
```

This provides a summary of changes.

## D. Show Summary

```bash
git diff --summary
```

Displays summary information such as:

- File creation.
- File deletion.
- File mode changes.
- Renames.
- Copies.

## E. Ignore Whitespace Changes

```bash
git diff -w
```

Ignores whitespace differences.

Example:

Original:

```javascript
const name="Riyaz";
```

Modified:

```javascript
const name = "Riyaz";
```

Normally, Git detects the formatting change.

With:

```bash
git diff -w
```

Git ignores whitespace differences.

Other useful options:

```bash
git diff --ignore-space-at-eol
```

Ignores whitespace differences at the ends of lines.

```bash
git diff --ignore-blank-lines
```

Ignores changes where lines are entirely blank.

## F. Show Word-Level Differences

```bash
git diff --word-diff
```

Instead of comparing entire lines, Git highlights changed words.

Example:

Original:

```text
The application is fast.
```

Modified:

```text
The application is very fast.
```

Word-level diff highlights the added word:

```text
The application is {+very +}fast.
```

Another useful option:

```bash
git diff --word-diff=color
```

This uses terminal colors to highlight word-level changes.

## G. Show Only Added and Deleted Lines

```bash
git diff --numstat
```

Example:

```text
5       2       src/app.js
10      0       src/auth.js
0       3       README.md
```

The columns represent:

```text
Added Lines    Deleted Lines    Filename
```

## H. Limit Diff to a Particular File

```bash
git diff -- src/app.js
```

Only compares changes in `src/app.js`.

You can also compare a particular file between commits:

```bash
git diff HEAD~1 HEAD -- src/app.js
```

**Important:** The `--` separates revision arguments from file paths.

---

# 6. Comparing Branches with Git Diff

Git Diff can compare two branches.

Suppose you have:

```text
main
feature/authentication
```

You want to see what is different between them.

Execute:

```bash
git diff main feature/authentication
```

This compares the two branch tips.

### Example

```text
main
 |
 A
 |
 B
 |
 C
```

Another branch:

```text
main
 |
 A
 |
 B
 |
 D
 |
 E
 |
 feature/authentication
```

Command:

```bash
git diff main feature/authentication
```

Shows the differences between the current file trees at the two branch tips.

### Compare Only a Particular File

```bash
git diff main feature/authentication -- src/auth.js
```

### Compare Branches Using Three-Dot Syntax

Command:

```bash
git diff main...feature/authentication
```

This compares:

```text
Merge Base of main and feature/authentication
                  VS
          feature/authentication
```

This is particularly useful when reviewing changes introduced by a feature branch.

### Important Difference: Two Dots vs Three Dots

| Command | Meaning |
|---|---|
| `git diff main feature` | Compares the two branch tips |
| `git diff main..feature` | Same endpoint comparison as above |
| `git diff main...feature` | Compares merge base of main and feature against feature |

**Important:** Three-dot syntax has different behavior in `git diff` and `git log`.

For `git diff`, `A...B` compares the merge base of A and B with B.

For `git log`, `A...B` is commonly used to show commits reachable from either side but not both.

---

# 7. Understanding Git Diff Algorithms

Git uses algorithms to determine how differences between two file versions should be represented.

Different algorithms can produce different diff outputs.

Git supports four commonly discussed algorithms.

1. Myers.
2. Minimal.
3. Patience.
4. Histogram.

### A. Myers Algorithm

This is Git's default general-purpose diff algorithm.

It aims to find a shortest edit script efficiently.

Example:

```bash
git diff --diff-algorithm=myers
```

### B. Minimal Algorithm

Attempts to find the smallest possible diff.

Command:

```bash
git diff --diff-algorithm=minimal
```

It can require more computation.

### C. Patience Algorithm

Patience diff can produce more readable results for certain types of code changes.

Command:

```bash
git diff --diff-algorithm=patience
```

It is useful when repeated lines make ordinary diffs difficult to read.

### D. Histogram Algorithm

Histogram is an extension of the patience approach.

Command:

```bash
git diff --diff-algorithm=histogram
```

It often produces readable diffs for source code.

### Comparison

| Algorithm | Main Characteristic |
|---|---|
| Myers | General-purpose default |
| Minimal | Focuses on minimizing the diff |
| Patience | Uses unique lines to improve readability |
| Histogram | Extends patience-style matching |

### Configure Default Algorithm

For example:

```bash
git config --global diff.algorithm histogram
```

Now Git uses histogram for applicable diff operations unless overridden.

---

# 8. Understanding Git Diff Context

By default, Git displays a few unchanged lines around modified sections.

These are called context lines.

Example:

```diff
 function greet() {
     console.log("Hello");
-    console.log("Old Message");
+    console.log("New Message");
 }
```

The unchanged lines help you understand where modifications occurred.

### Increase Context Lines

```bash
git diff -U10
```

Displays 10 context lines around changes.

### Remove Context Lines

```bash
git diff -U0
```

Displays only changed lines and necessary hunk information.

### Why Is This Useful?

When reviewing large source files, more context helps you understand the changes.

When generating compact reports, fewer context lines may be useful.

---

# 9. Understanding Git Diff Against a Specific Commit

You can compare the working directory against any commit.

### A. Compare with Previous Commit

```bash
git diff HEAD~1
```

Compares the working tree against the previous commit.

### B. Compare with a Specific Commit

```bash
git diff abc1234
```

Compares the working tree with the specified commit.

### C. Compare Two Commits

```bash
git diff abc1234 def5678
```

Compares the file trees represented by those commits.

### D. Compare a File Between Two Commits

```bash
git diff abc1234 def5678 -- src/app.js
```

### E. Compare Latest Two Commits

```bash
git diff HEAD~1 HEAD
```

This is useful for reviewing the changes introduced by the latest commit.

---

# 10. Understanding Git Merge

Now let's move to the second major topic: Git Merge.

**Git Merge is the process of combining changes from different branches into one branch.**

For example, suppose you have:

```text
main
 |
 A
 |
 B
 |
 C
```

You create a feature branch:

```text
main
 |
 A
 |
 B
 | \
 |  D
 |  |
 |  E
 |  feature
 |
 C
```

Now you want to combine the feature branch with `main`.

You can execute:

```bash
git switch main

git merge feature
```

Git combines the changes.

### Why Do We Need Merge?

In team development, developers often work on separate branches.

For example:

```text
main
│
├── feature/authentication
├── feature/dashboard
└── bugfix/payment
```

After completing development, these branches need to be integrated.

Git Merge performs this integration.

---

# 11. Understanding Different Types of Merge

Git supports several merge behaviors.

The most important are:

1. Fast-forward merge.
2. Three-way merge.
3. Squash merge.
4. Octopus merge.

Let's understand each.

## A. Fast-Forward Merge

A fast-forward merge happens when the target branch has not diverged from the source branch.

Example:

Initially:

```text
A---B---C  main
         \
          D---E  feature
```

If `main` has not received any new commits since the feature branch was created, Git can simply move the `main` reference forward.

Result:

```text
A---B---C---D---E  main
```

No new merge commit is required.

### Command

```bash
git switch main

git merge feature
```

Git performs a fast-forward when possible.

### Force a Fast-Forward Merge

```bash
git merge --ff-only feature
```

If fast-forward is impossible, Git refuses to merge.

### Why Use It?

- Keeps history linear.
- Avoids unnecessary merge commits.
- Useful for simple feature integrations.

## B. Three-Way Merge

A three-way merge occurs when two branches have diverged.

Example:

```text
       C---D  feature
      /
A---B
      \
       E---F  main
```

Git identifies three important commits:

1. Common ancestor.
2. Current branch tip.
3. Incoming branch tip.

These are the three inputs to a traditional three-way merge.

Git combines the changes and usually creates a merge commit.

Result:

```text
       C---D
      /     \
A---B       M  main
      \     /
       E---F
```

Here:

- `B` is the common ancestor.
- `D` is the feature branch tip.
- `F` is the main branch tip.
- `M` is the merge commit.

### Command

```bash
git switch main

git merge feature
```

### Important

Modern Git uses the `ort` merge strategy by default for ordinary two-head merges.

`ort` is a modern merge strategy implementation based on three-way merge concepts.

## C. Squash Merge

A squash merge combines changes from another branch into one new commit without preserving the source branch's individual commits as separate commits on the target branch.

Example:

Feature branch:

```text
A---B---C
         \
          D---E---F  feature
```

On `main`:

```text
A---B---C
```

Execute:

```bash
git switch main

git merge --squash feature
```

Git stages the combined changes.

Now create a commit:

```bash
git commit -m "feat: add authentication"
```

Result:

```text
A---B---C---S  main
```

Here `S` represents the squash commit.

### Important

A squash merge does not create a normal merge commit with the source branch as a second parent.

The individual source commits are not added to the target branch's history through this operation.

The original feature branch still exists unless you delete it.

### When Should You Use Squash Merge?

- When a feature branch contains many small development commits.
- When you want a cleaner target branch history.
- When your team prefers one commit per feature.

## D. Octopus Merge

An octopus merge combines more than two branches in a single merge operation.

Example:

```text
feature/login
feature/payment
feature/dashboard
```

Command:

```bash
git merge feature/login feature/payment feature/dashboard
```

Git attempts to merge all supplied branches together.

Octopus merges are useful when integrating multiple independent branches.

However, they are generally not suitable for complex merges that require manual conflict resolution.

---

# 12. Understanding Git Merge Strategies

A merge strategy determines how Git combines branches.

Common strategies include:

| Strategy | Description |
|---|---|
| `ort` | Modern default strategy for ordinary two-head merges |
| `recursive` | Older strategy for two-head merges |
| `octopus` | Combines multiple branches |
| `ours` | Keeps the current branch's tree for the merge result |
| `resolve` | Older two-head merge strategy |

### A. ORT Strategy

Modern Git uses `ort` by default for ordinary two-branch merges.

Example:

```bash
git merge feature
```

You normally do not need to specify the strategy.

### B. Octopus Strategy

```bash
git merge -s octopus feature1 feature2
```

Used to combine multiple branches.

### C. Ours Strategy

```bash
git merge -s ours feature
```

This creates a merge result that keeps the current branch's tree.

The incoming branch is recorded as a merge parent, but its file changes are not incorporated into the resulting tree.

**Important:** This is different from the `-X ours` option, which resolves conflicting hunks in favor of the current branch while still incorporating non-conflicting changes from the other branch.

### D. Recursive Strategy

```bash
git merge -s recursive feature
```

This is an older strategy. Modern Git generally uses `ort` for ordinary two-head merges.

---

# 13. Understanding Merge Options

Let's explore important merge options.

## A. Fast-Forward Only

```bash
git merge --ff-only feature
```

Allows the merge only if it can be completed as a fast-forward.

## B. No Fast-Forward

```bash
git merge --no-ff feature
```

Forces Git to create a merge commit even if a fast-forward would be possible.

### Example

Without `--no-ff`:

```text
A---B---C---D  main
```

With `--no-ff`:

```text
A---B---C-------M  main
         \     /
          D---
```

This preserves an explicit merge point in history.

## C. Squash Merge

```bash
git merge --squash feature
```

Stages the combined changes without creating a merge commit.

## D. Abort Merge

```bash
git merge --abort
```

Attempts to return the working tree and index to the state before the merge began.

Use it when you want to cancel an unfinished merge.

## E. Continue Merge

After resolving conflicts:

```bash
git add .
```

Then:

```bash
git merge --continue
```

Alternatively, for a normal merge, you can complete the operation using:

```bash
git commit
```

## F. No Commit

```bash
git merge --no-commit feature
```

Performs the merge but stops before creating the merge commit.

This is useful when you want to inspect the combined changes before committing.

**Important:** `--no-commit` cannot stop a fast-forward merge from simply moving the branch reference. Combine it with `--no-ff` if you need to force a merge commit point.

## G. Edit Merge Commit Message

```bash
git merge --edit feature
```

Allows you to edit the merge commit message.

---

# 14. Understanding Three-Way Merge Internals

Let's understand how Git actually performs a three-way merge.

Suppose you have a common ancestor:

```javascript
function greet() {
    console.log("Hello");
}
```

You create two branches.

### Main Branch

```javascript
function greet() {
    console.log("Hello from main");
}
```

### Feature Branch

```javascript
function greet() {
    console.log("Hello from feature");
}
```

Both branches modified the same line differently.

Git compares:

1. Common ancestor.
2. Main branch version.
3. Feature branch version.

Since both branches changed the same location, Git cannot automatically decide which version is correct.

This produces a merge conflict.

### Conflict Markers

```javascript
function greet() {
<<<<<<< HEAD
    console.log("Hello from main");
=======
    console.log("Hello from feature");
>>>>>>> feature
}
```

Let's understand the markers.

| Marker | Meaning |
|---|---|
| `<<<<<<< HEAD` | Beginning of current branch version |
| `=======` | Separator between versions |
| `>>>>>>> feature` | End of incoming branch version |

### Resolve Manually

You might decide the final code should be:

```javascript
function greet() {
    console.log("Hello from main and feature");
}
```

Then:

```bash
git add app.js

git merge --continue
```

The merge is completed.

---

# 15. Understanding Merge Conflict Resolution Options

Git provides options for choosing between conflicting changes.

Two important options are:

```bash
git merge -X ours feature
```

and:

```bash
git merge -X theirs feature
```

### A. Ours

```bash
git merge -X ours feature
```

Prefers the current branch's version when resolving conflicting hunks.

### B. Theirs

```bash
git merge -X theirs feature
```

Prefers the incoming branch's version when resolving conflicting hunks.

### Important Difference

`-X ours` is not the same as:

```bash
git merge -s ours feature
```

| Option | Behavior |
|---|---|
| `-X ours` | Prefer current branch for conflicting hunks; incorporate non-conflicting incoming changes |
| `-X theirs` | Prefer incoming branch for conflicting hunks; incorporate non-conflicting current changes |
| `-s ours` | Keep the current branch's entire tree as the merge result |

Be careful when using these options because they can discard conflicting changes.

---

# 16. Understanding Git Merge Drivers

A merge driver is a mechanism that tells Git how to merge particular files.

This is useful when different file types require custom merge behavior.

For example:

- JSON configuration files.
- Generated files.
- Specialized binary formats.
- Custom project-specific formats.

### Example

Suppose you have a file:

```text
config.json
```

You want Git to use a custom merge driver for this file.

You can configure attributes in `.gitattributes`:

```gitattributes
config.json merge=myjson
```

Then configure the driver:

```bash
git config merge.myjson.name "Custom JSON Merge Driver"

git config merge.myjson.driver "node scripts/merge-json.js %O %A %B"
```

### Meaning of Parameters

| Parameter | Meaning |
|---|---|
| `%O` | Common ancestor version |
| `%A` | Current branch version |
| `%B` | Incoming branch version |

Your script must combine these inputs and write the merge result to the file represented by `%A`.

A custom merge driver must follow Git's expected exit-code behavior:

- Exit `0` when the merge succeeds.
- Exit nonzero when the merge cannot be completed cleanly.

### Important

A custom merge driver requires an actual executable script or program.

Simply configuring a driver name does not create the merge logic.

Also, avoid using custom drivers for ordinary text files unless there is a clear need.

---

# 17. Understanding Git Rerere

`rerere` means:

**Reuse Recorded Resolution.**

It is a Git feature that remembers how you resolved previous merge conflicts and can reuse those resolutions when similar conflicts occur again.

### Enable Rerere

```bash
git config --global rerere.enabled true
```

### How Does It Work?

Suppose you encounter a conflict:

```text
<<<<<<< HEAD
console.log("Hello Main");
=======
console.log("Hello Feature");
>>>>>>> feature
```

You manually resolve it:

```javascript
console.log("Hello from both branches");
```

Git records the conflict resolution.

Later, a similar conflict occurs.

Git may automatically reuse the previous resolution.

### Check Rerere Status

```bash
git rerere status
```

### View Recorded Resolution

```bash
git rerere diff
```

### Forget a Resolution

```bash
git rerere forget app.js
```

This tells Git to forget the recorded resolution for the specified file.

### Why Is Rerere Useful?

It is particularly helpful when:

- You frequently merge long-running branches.
- Similar conflicts appear repeatedly.
- You regularly rebase feature branches.
- You want to avoid manually resolving identical conflicts.

**Important:** Always inspect automatically reused resolutions before completing a merge or rebase.

---

# 18. Understanding Git Merge Base

The merge base is the best common ancestor of two commits.

It is important for three-way merges and branch comparisons.

### Example

```text
       C---D  feature
      /
A---B
      \
       E---F  main
```

Here:

```text
B
```

is the merge base.

### Find Merge Base

```bash
git merge-base main feature
```

This displays the commit hash of their common ancestor.

### Why Is It Important?

Git uses the common ancestor as a reference when combining changes from two diverged branches.

### Show Merge Base Information

```bash
git merge-base --octopus main feature1 feature2
```

This finds a common ancestor suitable for the supplied commits.

### Multiple Merge Bases

In complex histories, there can be multiple best merge bases.

Git's modern `ort` strategy can handle these situations by constructing a virtual merge base.

You generally do not need to manage this manually.

---

# 19. Understanding Merge vs Rebase

This is an important interview topic.

Both merge and rebase integrate changes from different branches, but they produce different histories.

### Merge

```bash
git switch main

git merge feature
```

Merge combines branch histories.

It may create a merge commit.

### Rebase

```bash
git switch feature

git rebase main
```

Rebase replays feature commits on top of the updated main branch.

### Comparison

| Feature | Merge | Rebase |
|---|---|---|
| Purpose | Integrate branch histories | Replay commits onto another base |
| Creates merge commit | Sometimes | No normal merge commit |
| Rewrites commits | No | Yes, replayed commits receive new hashes |
| Preserves original branch topology | Yes | Usually linearizes history |
| Conflict resolution | During merge | During replay |
| Shared history safety | Generally safer | Requires care with shared commits |

### Example

Before:

```text
A---B---C  main
     \
      D---E  feature
```

After merge:

```text
A---B---C------M  main
     \        /
      D------E
```

After rebase:

```text
A---B---C---D'---E'  feature
```

### Which Should You Use?

Use merge when preserving branch history is important.

Use rebase when your team prefers linear history and the commits being replayed are safe to rewrite.

---

# 20. Practical Project – Advanced Diff and Merge

Let's create a small project to practice.

### Step 1: Create Repository

```bash
mkdir git-advanced-merge

cd git-advanced-merge

git init
```

### Step 2: Create a File

Create:

```text
app.js
```

Add:

```javascript
function greet() {
    console.log("Hello");
}
```

### Step 3: Create Initial Commit

```bash
git add .

git commit -m "feat: add greeting function"
```

### Step 4: Create Feature Branch

```bash
git switch -c feature/greeting
```

Modify `app.js`:

```javascript
function greet() {
    console.log("Hello from feature");
}
```

Commit:

```bash
git add .

git commit -m "feat: improve greeting"
```

### Step 5: Return to Main

```bash
git switch main
```

Modify the same file:

```javascript
function greet() {
    console.log("Hello from main");
}
```

Commit:

```bash
git add .

git commit -m "feat: update main greeting"
```

### Step 6: Compare Branches

```bash
git diff main feature/greeting
```

You can also inspect:

```bash
git diff main...feature/greeting
```

Observe the difference between the two comparisons.

### Step 7: Merge Feature

```bash
git merge feature/greeting
```

Git should report a merge conflict because both branches changed the same line differently.

### Step 8: Inspect Conflict

```bash
git status
```

Open:

```text
app.js
```

You will see conflict markers.

### Step 9: Resolve Conflict

Choose the final implementation:

```javascript
function greet() {
    console.log("Hello from main and feature");
}
```

### Step 10: Complete Merge

```bash
git add app.js

git merge --continue
```

### Step 11: Inspect History

```bash
git log --oneline --graph --all
```

You should see the merge history.

### Step 12: Inspect Merge Commit

```bash
git show --stat HEAD
```

This displays information about the merge commit.

---

# 21. Common Git Diff and Merge Mistakes

| Mistake | Explanation | Solution |
|---|---|---|
| Wrong diff comparison | Confusing working directory and staging area | Understand `git diff` and `git diff --staged` |
| Unexpected branch diff | Confusing two-dot and three-dot syntax | Understand merge-base comparison |
| Merge conflict | Both branches modified overlapping content | Resolve conflicts manually |
| Accidental merge commit | Forgot to use `--ff-only` | Use an appropriate merge policy |
| Lost incoming changes | Used `-s ours` without understanding it | Understand `-s ours` vs `-X ours` |
| Unwanted merge history | Feature commits are noisy | Consider squash merge |
| Merge cannot continue | Conflicts are not fully resolved | Resolve files and stage them |
| Incorrect custom merge driver | Driver script is misconfigured | Validate arguments and exit codes |
| Repeated conflict resolution | Same conflicts appear again | Consider enabling `rerere` |

---

# 22. Important Git Diff and Merge Interview Questions

### Q1. What is Git Diff?

Git Diff compares different versions of files and displays their changes.

### Q2. What is the difference between `git diff` and `git diff --staged`?

`git diff` compares the working directory with the staging area.

`git diff --staged` compares the staging area with the latest commit.

### Q3. What does `git diff HEAD` do?

It compares the working directory with HEAD, including staged and unstaged changes.

### Q4. How do you compare two commits?

```bash
git diff commit1 commit2
```

### Q5. What is the difference between two-dot and three-dot diff syntax?

Two-dot syntax compares the endpoints. Three-dot syntax compares the merge base of the two commits with the second commit.

### Q6. What does `git diff --stat` do?

It displays a summary of changed files and the number of added and deleted lines.

### Q7. What does `git diff -w` do?

It ignores whitespace differences.

### Q8. What is word-level diff?

It compares changes at the word level rather than displaying only line-level changes.

### Q9. What is a diff algorithm?

It is the algorithm Git uses to determine how changes between two versions should be represented.

### Q10. What are the common Git diff algorithms?

Myers, Minimal, Patience, and Histogram.

### Q11. What is Git Merge?

Git Merge combines changes from different branches.

### Q12. What is a fast-forward merge?

A merge where Git can simply move the target branch reference forward without creating a merge commit.

### Q13. What is a three-way merge?

A merge that combines changes using a common ancestor and the two branch versions.

### Q14. What is a squash merge?

It combines changes into one commit without preserving the source branch's individual commits as separate commits in the target history.

### Q15. What is an octopus merge?

A merge operation that combines more than two branches.

### Q16. What is the ORT strategy?

It is Git's modern default strategy for ordinary two-head merges.

### Q17. What is the difference between `--ff-only` and `--no-ff`?

`--ff-only` permits only fast-forward merges. `--no-ff` prevents fast-forwarding and forces a merge commit when the merge succeeds.

### Q18. What does `git merge --abort` do?

It attempts to return the repository to its state before the unfinished merge.

### Q19. What is a merge conflict?

A conflict occurs when Git cannot automatically combine changes.

### Q20. What is the difference between `-X ours` and `-s ours`?

`-X ours` prefers the current branch's conflicting hunks. `-s ours` keeps the entire current branch tree as the merge result.

### Q21. What is a merge driver?

A custom mechanism for combining particular file types or resolving their content.

### Q22. What is Git rerere?

Rerere records conflict resolutions and can reuse them when similar conflicts occur again.

### Q23. What is a merge base?

The best common ancestor of two commits.

### Q24. What is the difference between merge and rebase?

Merge combines branch histories, while rebase replays commits onto another base and creates new commit hashes for replayed commits.

### Q25. Can Git merge multiple branches at once?

Yes. Git supports octopus merges for multiple branches.

---

# 23. Knowledge Check

Try answering these questions before moving to the next phase.

1. What is Git Diff?
2. What are the three important areas of Git?
3. What does `git diff` compare?
4. What does `git diff --staged` compare?
5. What does `git diff HEAD` compare?
6. How do you compare two commits?
7. What does `git diff --name-only` display?
8. What does `git diff --stat` display?
9. What does `git diff -w` do?
10. What is word-level diff?
11. What is the difference between two-dot and three-dot diff syntax?
12. What are the four commonly discussed diff algorithms?
13. What is a merge?
14. What is a fast-forward merge?
15. What is a three-way merge?
16. What is a squash merge?
17. What is an octopus merge?
18. What is the ORT strategy?
19. What is the difference between `--ff-only` and `--no-ff`?
20. What does `git merge --abort` do?
21. What is a merge conflict?
22. What are `<<<<<<<`, `=======`, and `>>>>>>>`?
23. What is the difference between `-X ours` and `-s ours`?
24. What is a merge driver?
25. What is Git rerere?
26. What is a merge base?
27. How do you find the merge base?
28. What is the difference between merge and rebase?
29. When should you use squash merge?
30. How can you inspect a merge commit?

---

# 24. Final Revision – Phase 63

| Concept | Command |
|---|---|
| Show unstaged changes | `git diff` |
| Show staged changes | `git diff --staged` |
| Compare working tree with HEAD | `git diff HEAD` |
| Compare two commits | `git diff commit1 commit2` |
| Show changed filenames | `git diff --name-only` |
| Show file change status | `git diff --name-status` |
| Show change statistics | `git diff --stat` |
| Ignore whitespace | `git diff -w` |
| Show word-level differences | `git diff --word-diff` |
| Show number of added/deleted lines | `git diff --numstat` |
| Compare two branches | `git diff main feature` |
| Compare merge base with feature | `git diff main...feature` |
| Show merge base | `git merge-base main feature` |
| Perform normal merge | `git merge feature` |
| Fast-forward only | `git merge --ff-only feature` |
| Force merge commit | `git merge --no-ff feature` |
| Squash merge | `git merge --squash feature` |
| Abort merge | `git merge --abort` |
| Continue merge | `git merge --continue` |
| Prefer current branch in conflicts | `git merge -X ours feature` |
| Prefer incoming branch in conflicts | `git merge -X theirs feature` |
| Keep current branch's entire tree | `git merge -s ours feature` |
| Enable rerere | `git config --global rerere.enabled true` |
| Check rerere status | `git rerere status` |
| Inspect merge commit | `git show --stat HEAD` |

## Five Things You Must Remember

1. `git diff` compares working directory changes against the staging area.
2. `git diff --staged` displays changes prepared for the next commit.
3. Three-dot diff syntax compares the merge base against the second branch.
4. Git supports fast-forward, three-way, squash, and octopus merge workflows.
5. `ort` is the modern default strategy for ordinary two-branch merges.

---

## Next Phase

**Phase 64: Git Sparse Checkout and Partial Clone – Complete Learning Guide**

In the next phase, we will explore:

- What is Sparse Checkout?
- Why do we need Sparse Checkout?
- Understanding monorepositories.
- Sparse Checkout architecture.
- Cone mode vs non-cone mode.
- `git sparse-checkout init`.
- `git sparse-checkout set`.
- `git sparse-checkout add`.
- `git sparse-checkout list`.
- `git sparse-checkout disable`.
- What is Partial Clone?
- Blob filtering.
- `--filter=blob:none`.
- `--filter=blob:limit`.
- Lazy downloading of Git objects.
- Sparse Checkout vs Partial Clone.
- Working with large monorepositories.
- Practical exercises and interview questions.