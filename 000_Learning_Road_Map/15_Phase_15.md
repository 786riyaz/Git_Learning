# Phase 15: Git Restore

(Intermediate Level) (Phase 15 of 100) (Git Commands)

## 1\. What is `git restore`?

`git restore` is a Git command used to restore files to a particular version.

It is mainly used to\:

1. Discard modifications in the working directory.
2. Restore files from a previous commit.
3. Unstage files.
4. Restore deleted files.
5. Restore files from another branch or commit.

The command was introduced in **Git 2.23** to provide a clearer way to restore file contents.

Before `git restore`, developers commonly used `git checkout` and `git reset` for these operations.

**Basic syntax\:**

```
git restore [options] <file>
```



Example\:

```
git restore app.js
```



This restores `app.js` in the working directory from the index (staging area).

Let's understand this in detail.

---

## 2\. Understanding where Git Restore works

Remember the three important areas of Git\:

**Local Repository**

Committed version (HEAD)

**Staging Area (Index)**

Version prepared for next commit

**Working Directory**

Files you are currently editing

Git Restore primarily works with the staging area and working directory.

There are two important options\:

- `--staged`\: Restore the staging area.
- `--worktree`\: Restore the working directory.

Understanding these two options is essential.

---

## 3\. Understanding `git restore` without options

Suppose you have a file\:

```
// app.js

console.log("Hello World");
```



You modify it\:

```
// app.js

console.log("Hello World");
console.log("New feature");
```



Now check\:

```
git status
```



Example\:

```
Changes not staged for commit:
  modified: app.js
```



You want to discard the modification and restore the file.

Execute\:

```
git restore app.js
```



Git restores the working-directory version of `app.js` from the staging area.

If the file was not staged, the staging area normally contains the committed version.

After restoration\:

```
// app.js

console.log("Hello World");
```



The new line is discarded.

Check\:

```
git status
```



If there are no other changes, Git will report\:

```
nothing to commit, working tree clean
```



**Important\:** `git restore app.js` does not move HEAD and does not create a commit.

It changes the working-directory copy of the file.

(Warning)

Any discarded, uncommitted changes may be difficult or impossible to recover. Inspect your changes before restoring.

---

## 4\. Understanding `--worktree`

The `--worktree` option tells Git to restore files in the working directory.

Syntax\:

```
git restore --worktree <file>
```



Example\:

```
git restore --worktree app.js
```



This is equivalent to\:

```
git restore app.js
```



For a modified tracked file, Git restores the working-directory copy from the index.

### When should you use it?

Use `--worktree` when\:

- You want to discard modifications in your working directory.
- You want to replace a file with the version currently staged.
- You want to restore a file without changing the commit history.

### Example: Working directory vs staging area

Suppose `app.js` has these versions\:

**Staging area\:**

```
console.log("Version 2");
```



**Working directory\:**

```
console.log("Version 3");
```



Execute\:

```
git restore --worktree app.js
```



The working directory becomes\:

```
console.log("Version 2");
```



Notice that Git restored the file from the staging area, not necessarily from the latest commit.

---

## 5\. Understanding `--staged`

The `--staged` option restores the staging area.

It is commonly used to unstage files.

Suppose you modify\:

```
// app.js

console.log("Original");
console.log("New feature");
```



Stage the file\:

```
git add app.js
```



Now execute\:

```
git restore --staged app.js
```



The file is removed from the staging area, but its modifications remain in the working directory.

Check\:

```
git status
```



Expected output\:

```
Changes not staged for commit:
  modified: app.js
```



### What happened?

Before\:

```
HEAD:             Original
Staging Area:     New feature
Working Directory: New feature
```



After `git restore --staged app.js`\:

```
HEAD:             Original
Staging Area:     Original
Working Directory: New feature
```



The working-directory changes are preserved.

### When should you use it?

Use it when\:

- You staged the wrong file.
- You staged more files than intended.
- You want to reorganize your next commit.
- You want to remove a file from the staging area without losing its changes.

**Important\:** `git restore --staged` does not discard your working-directory changes.

---

## 6\. Understanding `--source`

By default, Git Restore uses the index as the source when restoring working-directory files.

However, you can specify a different source.

Syntax\:

```
git restore --source=<commit> <file>
```



Example\:

```
git restore --source=HEAD~1 app.js
```



This restores the working-directory version of `app.js` from the commit one first-parent step before HEAD.

Suppose your commit history is\:

```
A → B → C
        ↑
       HEAD
```



And the versions are\:

| Commit | `app.js` content |
|--------|--------|
| A | `console.log("Version 1")` |
| B | `console.log("Version 2")` |
| C | `console.log("Version 3")` |

Execute\:

```
git restore --source=HEAD~1 app.js
```



The working-directory file becomes\:

```
console.log("Version 2");
```



But notice\:

- HEAD still points to C.
- The current branch history is unchanged.
- Only the working-directory file is restored.
- The file now differs from the committed version.

Check\:

```
git status
```



You should see `app.js` as modified.

### Other source examples

Restore from the latest commit\:

```
git restore --source=HEAD app.js
```



Restore from a specific commit\:

```
git restore --source=a1b2c3d app.js
```



Restore from another branch\:

```
git restore --source=main app.js
```



Restore from a tag\:

```
git restore --source=v1.0.0 app.js
```



---

## 7\. Combining `--source`, `--staged`, and `--worktree`

You can combine these options.

### 7.1 Restore a file from a previous commit in the working directory

```
git restore --source=HEAD~1 --worktree app.js
```



Effect\:

- Working directory gets the older version.
- Staging area remains unchanged.
- HEAD remains unchanged.

### 7.2 Restore a file from a previous commit in the staging area

```
git restore --source=HEAD~1 --staged app.js
```



Effect\:

- Staging area gets the older version.
- Working directory remains unchanged.
- HEAD remains unchanged.

### 7.3 Restore a file from a previous commit in both areas

```
git restore --source=HEAD~1 --staged --worktree app.js
```



Effect\:

- Staging area gets the older version.
- Working directory gets the older version.
- HEAD remains unchanged.

### Comparison table

| Command | Staging Area | Working Directory | HEAD |
|--------|--------|--------|--------|
| `git restore app.js` | Unchanged | Restored from index | Unchanged |
| `git restore --staged app.js` | Restored from HEAD by default | Unchanged | Unchanged |
| `git restore --worktree app.js` | Unchanged | Restored from index | Unchanged |
| `git restore --source=HEAD~1 app.js` | Unchanged | Restored from older commit | Unchanged |
| `git restore --source=HEAD~1 --staged app.js` | Restored from older commit | Unchanged | Unchanged |
| `git restore --source=HEAD~1 --staged --worktree app.js` | Restored from older commit | Restored from older commit | Unchanged |

---

## 8\. Restoring deleted files

Suppose you accidentally delete a tracked file\:

```
project/
├── app.js
├── server.js
└── database.js
```



You delete\:

```
database.js
```



Git detects the deletion\:

```
git status
```



Example\:

```
Changes not staged for commit:
  deleted: database.js
```



To restore the file\:

```
git restore database.js
```



Git restores it from the staging area.

If the deletion has already been staged\:

```
git add database.js
```



You can restore the file and unstage the deletion using\:

```
git restore --staged --worktree database.js
```



This restores both the index and working-directory copy from HEAD by default.

**Important\:** This applies to files tracked by Git. Git Restore is not a general file-recovery tool for untracked files that were deleted.

---

## 9\. Restoring multiple files

You can restore multiple files in one command.

Example\:

```
git restore app.js server.js database.js
```



Restore all tracked working-directory changes from the index\:

```
git restore .
```



Unstage all staged changes\:

```
git restore --staged .
```



Restore both staged and working-directory versions from HEAD\:

```
git restore --source=HEAD --staged --worktree .
```



Be careful when using `.` because it can affect many files under the current directory.

### Restore files using patterns

You can use pathspecs\:

```
git restore "*.js"
```



This can restore matching JavaScript files. Quoting the pattern lets Git interpret the pathspec rather than relying on your shell's wildcard expansion.

---

## 10\. Understanding `git restore` vs `git reset`

This is one of the most important interview topics.

Both commands can unstage files, but their purpose and behavior differ.

| Feature | `git restore` | `git reset` |
|--------|--------|--------|
| Restore working-directory files | Yes | With `--hard` or path-related forms |
| Unstage files | Yes, with `--staged` | Yes, with path form |
| Move branch pointer | No | Yes, in commit-reset form |
| Undo commits | No | Yes |
| Restore from a specific commit | Yes | Yes, in path-specific form |
| Main purpose | Restore file contents | Move branch or reset index |

### Example 1: Unstage a file

Using restore\:

```
git restore --staged app.js
```



Using reset\:

```
git reset HEAD app.js
```



Both unstage the file.

### Example 2: Discard working-directory changes

Using restore\:

```
git restore app.js
```



Using reset\:

```
git reset --hard
```



These are not equivalent\:

- `git restore app.js` affects the specified file.
- `git reset --hard` resets the entire tracked working tree and index to HEAD.

### Example 3: Undo the latest commit

Using reset\:

```
git reset --soft HEAD~1
```



Can undo the latest commit on the current branch while retaining changes staged.

There is no direct `git restore` equivalent because restore does not move branch references or undo commits.

---

## 11\. Understanding `git checkout` vs `git restore`

Before Git 2.23, developers commonly used `git checkout` for several different tasks.

For example\:

```
git checkout -- app.js
```



This restored the file from the index.

Now the clearer alternative is\:

```
git restore app.js
```



Another example\:

```
git checkout main
```



This switches branches.

The modern command is\:

```
git switch main
```



### Comparison

| Older command | Modern command | Purpose |
|--------|--------|--------|
| `git checkout main` | `git switch main` | Switch branch |
| `git checkout -b feature` | `git switch -c feature` | Create and switch branch |
| `git checkout -- app.js` | `git restore app.js` | Restore file from index |
| `git checkout <commit> -- app.js` | `git restore --source=<commit> app.js` | Restore file from a specific commit |

`git checkout` still exists and remains useful, but `git switch` and `git restore` provide clearer, specialized interfaces.

---

## 12\. Real-world scenarios

### Scenario A: You accidentally modified a file

You changed `server.js`, but you do not want to keep the changes.

```
git status
git diff server.js
git restore server.js
```



The working-directory file is restored from the index.

### Scenario B: You staged the wrong file

You executed\:

```
git add .
```



But you want to unstage `config.js`\.

```
git restore --staged config.js
```



The file remains modified in the working directory.

### Scenario C: You want an older version of a file

You want to recover the previous version of `app.js` from the last commit.

```
git restore --source=HEAD~1 app.js
```



Review the changes\:

```
git diff app.js
```



If you want to commit this restored version\:

```
git add app.js
git commit -m "Restore previous app implementation"
```



Notice that you are creating a new commit. You are not moving the branch backward.

### Scenario D: You accidentally deleted a tracked file

```
git restore database.js
```



The file is restored from the index.

### Scenario E: You staged a file and then modified it again

Suppose\:

1. You modify `app.js`\.
2. You stage it.
3. You make more modifications.

Now you have both staged and unstaged changes.

You can inspect\:

```
git diff --staged
git diff
```



To discard only the newer, unstaged changes\:

```
git restore app.js
```



This makes the working directory match the staged version.

To unstage the staged version afterward\:

```
git restore --staged app.js
```



The original committed version is now staged, while the working directory contains the version that was previously staged.

This example demonstrates why understanding the index and working directory separately is essential.

---

## 13\. Important Git Restore commands

| Command | Purpose |
|--------|--------|
| `git restore app.js` | Restore working file from index |
| `git restore --worktree app.js` | Restore working file from index |
| `git restore --staged app.js` | Unstage file |
| `git restore --source=HEAD~1 app.js` | Restore file from previous commit |
| `git restore --source=main app.js` | Restore file from main branch |
| `git restore --source=v1.0.0 app.js` | Restore file from tag |
| `git restore --staged --worktree app.js` | Restore index and working file from HEAD |
| `git restore .` | Restore tracked working-directory files under current path |
| `git restore --staged .` | Unstage changes under current path |
| `git restore --source=HEAD~1 --staged --worktree app.js` | Restore both areas from an older commit |

---

## 14\. Practical exercises

Use a separate practice repository.

### Exercise 1: Create a repository

```
mkdir git-restore-practice
cd git-restore-practice

git init
git config user.name "Your Name"
git config user.email "your-email@example.com"
```



Create `app.js`\:

```
console.log("Version 1");
```



Commit it\:

```
git add app.js
git commit -m "Initial commit"
```



### Exercise 2: Restore a modified file

Modify `app.js`\:

```
console.log("Version 1");
console.log("New feature");
```



Check\:

```
git status
```



Restore\:

```
git restore app.js
```



Verify\:

```
cat app.js
git status
```



Expected result: The file should contain only `Version 1`\.

### Exercise 3: Unstage a file

Modify the file\:

```
console.log("Version 1");
console.log("Login feature");
```



Stage it\:

```
git add app.js
```



Unstage it\:

```
git restore --staged app.js
```



Verify\:

```
git status
```



Expected result: The file should appear as modified but not staged.

### Exercise 4: Restore from a previous commit

Create a second commit\:

```
git add app.js
git commit -m "Add login feature"
```



Modify the file again\:

```
console.log("Version 1");
console.log("Login feature");
console.log("Payment feature");
```



Restore from the previous commit\:

```
git restore --source=HEAD~1 app.js
```



Verify\:

```
cat app.js
git status
```



Expected result: The working-directory file should contain the version from the initial commit.

### Exercise 5: Restore a deleted file

Delete `app.js`\:

```
git rm app.js
```



Restore both the staged deletion and working-directory file\:

```
git restore --staged --worktree app.js
```



Verify\:

```
git status
```



Expected result: `app.js` should exist again, and its deletion should no longer be staged.

### Exercise 6: Compare staged and unstaged changes

Modify `app.js`\:

```
console.log("Version 1");
console.log("Feature A");
```



Stage it\:

```
git add app.js
```



Modify it again\:

```
console.log("Version 1");
console.log("Feature A");
console.log("Feature B");
```



Inspect both differences\:

```
git diff --staged
git diff
```



Now restore\:

```
git restore app.js
```



Inspect again\:

```
git diff
```



Expected result: The unstaged `Feature B` change is gone, but the staged `Feature A` change remains.

---

## 15\. Git Restore interview questions

### Beginner questions

**Q1. What is `git restore`?**

It is a Git command used to restore file contents in the working directory or staging area.

**Q2. When was `git restore` introduced?**

Git 2.23.

**Q3. What does `git restore app.js` do?**

It restores the working-directory version of `app.js` from the index.

**Q4. What does `git restore --staged app.js` do?**

It unstages `app.js` while preserving its working-directory changes.

**Q5. Does Git Restore create a commit?**

No. It restores file contents without creating a commit.

### Intermediate questions

**Q6. What is the purpose of `--worktree`?**

It tells Git to restore the working-directory copy of a file.

**Q7. What is the purpose of `--staged`?**

It tells Git to restore the index entry for a file.

**Q8. What is the purpose of `--source`?**

It specifies the commit, branch, or other tree-ish from which Git should restore the file.

**Q9. How do you restore a deleted tracked file?**

```
git restore filename
```



If the deletion was staged, restore both areas\:

```
git restore --staged --worktree filename
```



**Q10. How do you restore a file from the previous commit?**

```
git restore --source=HEAD~1 filename
```



### Advanced questions

**Q11. What is the difference between `git restore` and `git reset`?**

Restore focuses on file contents in the index and working directory. Reset can move the current branch pointer and also reset the index or working directory.

**Q12. What happens when you execute `git restore app.js` after staging changes?**

The working-directory version is replaced with the staged version. The staged changes remain.

**Q13. Does `git restore --source=HEAD~1 app.js` move HEAD?**

No. It restores the file from an older commit but leaves the current branch and HEAD unchanged.

**Q14. What happens when you use `--staged --worktree` together?**

Both the index and working-directory versions are restored from the specified source.

**Q15. What is the modern alternative to `git checkout -- filename`?**

```
git restore filename
```



---

## 16\. Interactive knowledge check

Test your understanding of Git Restore.

**Git Restore Quiz** (/ answered)

[Check my answers]

---

## 17\. Phase 15 final revision

| Command | Remember this |
|--------|--------|
| `git restore app.js` | Restore working file from index |
| `git restore --staged app.js` | Unstage file |
| `git restore --worktree app.js` | Restore working file |
| `git restore --source=HEAD~1 app.js` | Restore older file version |
| `git restore --staged --worktree app.js` | Restore both areas |
| `git restore .` | Restore tracked working-directory files under current path |
| `git restore --staged .` | Unstage changes under current path |

**The key distinction\:**

- `git reset` can move the branch pointer.
- `git restore` restores file contents.
- `git revert` creates a new commit to reverse an earlier commit.

These three commands serve different purposes.

---

## Next phase: Phase 16 — Git Revert

(Phase 16) **Git Revert**

In the next phase, we will cover\:

1. What is `git revert`?
2. How Git Revert works internally.
3. Difference between `git revert` and `git reset`\.
4. Reverting the latest commit.
5. Reverting a specific commit.
6. Reverting multiple commits.
7. Reverting merge commits.
8. Handling revert conflicts.
9. Reverting commits already pushed to GitHub.
10. Real-world team collaboration scenarios.

**When you're ready, say: "OK, Continue to Phase 16 — Git Revert."**