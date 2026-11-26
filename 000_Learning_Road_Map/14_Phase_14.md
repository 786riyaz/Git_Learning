# Phase 14: Git Reset

(Intermediate Level) (Phase 14 of 100) (Git Commands)

## 1\. What is `git reset`?

`git reset` is a Git command used to move the current branch pointer (and therefore `HEAD`\) to another commit.

Depending on the reset mode, it can also update\:

- The **Staging Area (Index)**
- The **Working Directory**

You can use `git reset` to\:

1. Undo the most recent commit.
2. Remove multiple commits from the current branch's history.
3. Unstage files.
4. Move the current branch to an earlier commit.
5. Keep your code changes while removing a commit.

**Important\:** `git reset` changes the current branch's history. It is especially important to understand its three main modes before using it.

---

## 2\. Understanding the three reset modes

Git provides three commonly used reset modes\:

| Mode | Moves HEAD | Resets staging area | Resets working directory |
|--------|--------|--------|--------|
| `--soft` | Yes | No | No |
| `--mixed` | Yes | Yes | No |
| `--hard` | Yes | Yes | Yes |

Let's understand each one.

### 2.1 `git reset --soft`

The `--soft` option moves `HEAD` to the specified commit but keeps your staging area and working directory unchanged.

**Command\:**

```
git reset --soft HEAD~1
```



Suppose your history looks like this\:

```
A → B → C
        ↑
       HEAD
```



You execute\:

```
git reset --soft HEAD~1
```



The result\:

```
A → B
     ↑
    HEAD

C is no longer the current branch's latest commit.
```



However, the changes introduced by commit `C` remain in the staging area.

You can check this using\:

```
git status
```



You will see the changes listed under\:

```
Changes to be committed:
```



**When should you use `--soft`?**

Use it when\:

- You committed too early.
- You want to change the commit message.
- You want to combine your latest changes into a different commit.
- You want to undo a commit but keep all its changes staged.

Example\:

```
git add .
git commit -m "Wrong commit message"

git reset --soft HEAD~1

git commit -m "Correct commit message"
```



The previous commit is replaced by a new commit with the corrected message.

### 2.2 `git reset --mixed`

`--mixed` is the default mode of `git reset`\.

It moves `HEAD` to the specified commit and resets the staging area, but it does not modify your working directory.

**Command\:**

```
git reset --mixed HEAD~1
```



You can also write\:

```
git reset HEAD~1
```



Both commands perform the same operation.

Suppose your history is\:

```
A → B → C
        ↑
       HEAD
```



After executing\:

```
git reset HEAD~1
```



The result\:

```
A → B
     ↑
    HEAD
```



The changes introduced by commit `C` remain in your working directory, but they are no longer staged.

Check the status\:

```
git status
```



You will see\:

```
Changes not staged for commit:
```



**When should you use `--mixed`?**

Use it when\:

- You want to undo a commit but keep your code.
- You want to modify your files before committing again.
- You want to reorganize which files belong in a commit.
- You want to unstage all changes introduced after a particular commit.

Example\:

```
git add .
git commit -m "Add authentication feature"

git reset HEAD~1

# Modify your files

git add .
git commit -m "Implement authentication correctly"
```



### 2.3 `git reset --hard`

The `--hard` option moves `HEAD`, resets the staging area, and updates tracked files in the working directory to match the target commit.

**Command\:**

```
git reset --hard HEAD~1
```



Suppose your history is\:

```
A → B → C
        ↑
       HEAD
```



After executing\:

```
git reset --hard HEAD~1
```



The result\:

```
A → B
     ↑
    HEAD
```



The changes introduced by commit `C` are no longer present in your working directory or staging area.

(Destructive operation)

**Important warnings\:**

- Uncommitted changes to tracked files can be permanently discarded.
- The branch pointer moves to the target commit.
- The discarded commit may remain recoverable through the reflog for some time.
- Untracked files are not normally deleted by `git reset --hard`\.

**When should you use `--hard`?**

Use it when\:

- You want to discard local tracked changes.
- You want your current branch and working directory to match an earlier commit.
- You want to remove unwanted local commits and their tracked changes.

Example\:

```
git reset --hard HEAD~1
```



Only execute this after verifying that you do not need the changes being discarded.

---

## 3\. Understanding HEAD movement

Before going further, let's revise `HEAD`\.

In a normal Git repository\:

```
HEAD → main → C
```



Here\:

- `HEAD` points to the current branch.
- `main` points to commit `C`\.
- Commit `C` is the latest commit on the branch.

When you execute\:

```
git reset --soft HEAD~1
```



Git moves the current branch pointer backward\:

```
HEAD → main → B
```



The commit `C` is no longer referenced by the current `main` branch.

This is why `git reset` changes branch history.

### Important distinction

`git reset` does not necessarily delete a commit object immediately.

It moves references. A commit that is no longer reachable from a branch or another reference may still exist temporarily and can potentially be recovered.

We will study this in detail in **Phase 54: Git Reflog**\.

---

## 4\. Understanding HEAD\~1, HEAD\~2, and commit references

Git allows you to reference earlier commits without writing their complete hashes.

### `HEAD`

Represents the current commit.

```
git show HEAD
```



### `HEAD~1`

Represents the first-parent ancestor one step behind `HEAD`\.

```
git show HEAD~1
```



### `HEAD~2`

Represents the first-parent ancestor two steps behind `HEAD`\.

```
git show HEAD~2
```



### `HEAD~3`

Represents the first-parent ancestor three steps behind `HEAD`\.

```
git show HEAD~3
```



Example history\:

```
A → B → C → D
            ↑
           HEAD
```



| Reference | Commit |
|--------|--------|
| `HEAD` | D |
| `HEAD~1` | C |
| `HEAD~2` | B |
| `HEAD~3` | A |

You can use these references with reset\:

```
git reset --soft HEAD~1
git reset --mixed HEAD~2
git reset --hard HEAD~3
```



### Difference between `HEAD~1` and `HEAD^`

For ordinary non-merge commits\:

```
HEAD~1
HEAD^
```



Both refer to the first parent.

However, for merge commits, the distinction becomes important\:

```
HEAD^1
```



Means the first parent.

```
HEAD^2
```



Means the second parent.

```
HEAD~2
```



Means follow the first-parent chain two steps backward.

---

## 5\. Resetting the latest commit

This is one of the most common real-world uses of Git reset.

Suppose you created a commit\:

```
git add .
git commit -m "Add user authentication"
```



But then you realize that you forgot to include some changes.

You have three choices.

### Option A: Undo commit but keep changes staged

```
git reset --soft HEAD~1
```



Result\:

- Latest commit removed from the current branch history.
- Changes remain staged.
- You can create another commit immediately.

### Option B: Undo commit but keep changes unstaged

```
git reset HEAD~1
```



Result\:

- Latest commit removed from current branch history.
- Changes remain in the working directory.
- Changes become unstaged.

### Option C: Undo commit and discard tracked changes

```
git reset --hard HEAD~1
```



Result\:

- Latest commit removed from current branch history.
- Staging area reset.
- Tracked working directory changes discarded.

### Comparison example

Assume you have committed these files\:

```
project/
├── app.js
├── package.json
└── README.md
```



After resetting the last commit\:

| Reset command | `app.js` | `package.json` | `README.md` |
|--------|--------|--------|--------|
| `--soft` | Staged changes retained | Staged changes retained | Staged changes retained |
| `--mixed` | Unstaged changes retained | Unstaged changes retained | Unstaged changes retained |
| `--hard` | Reverted to target commit | Reverted to target commit | Reverted to target commit |

---

## 6\. Resetting the staging area

You do not always need to move `HEAD` when using reset.

You can also use `git reset` to unstage individual files.

Suppose you execute\:

```
git add app.js
git add package.json
```



Now both files are staged.

But you want to unstage only `package.json`\.

Execute\:

```
git reset HEAD package.json
```



Result\:

- `package.json` becomes unstaged.
- `app.js` remains staged.
- `HEAD` does not move.

You can check\:

```
git status
```



### Modern alternative

Git also provides\:

```
git restore --staged package.json
```



This is a clearer command for unstaging files.

| Command | Purpose |
|--------|--------|
| `git reset HEAD filename` | Unstage a file |
| `git restore --staged filename` | Unstage a file |

**Important\:** When you use `git reset` with a file path, it does not move `HEAD`\.

This is different from resetting a commit.

---

## 7\. Resetting a file to a previous version

You can also reset the staging area entry for a particular file to match a specific commit.

Consider this command\:

```
git reset HEAD~1 -- app.js
```



This means\:

- Take the version of `app.js` from `HEAD~1`\.
- Update the staging area entry for `app.js`\.
- Do not move `HEAD`\.
- Do not modify the working directory.

This is a path-specific reset.

A modern alternative is\:

```
git restore --staged --source=HEAD~1 -- app.js
```



### What if you want to discard the working-directory changes too?

Use\:

```
git restore --source=HEAD~1 --worktree -- app.js
```



This restores the working-tree version of `app.js` from the specified commit.

If you want to update both the index and working tree\:

```
git restore --source=HEAD~1 --staged --worktree -- app.js
```



Be careful: these restore operations can overwrite changes in the affected file.

---

## 8\. Resetting to a specific commit hash

You are not limited to using `HEAD~1` or `HEAD~2`\.

You can reset to any commit that exists in your repository.

First, inspect your history\:

```
git log --oneline
```



Example\:

```
d4e5f6a Add payment integration
c3d4e5f Add authentication
b2c3d4e Add user registration
a1b2c3d Initial project setup
```



Suppose you want to move your branch back to\:

```
b2c3d4e Add user registration
```



Execute\:

```
git reset --soft b2c3d4e
```



Or\:

```
git reset --mixed b2c3d4e
```



Or\:

```
git reset --hard b2c3d4e
```



The outcome depends on the selected reset mode.

**Practical rule\:** Always inspect the commit history before resetting to a specific commit.

---

## 9\. Understanding the Git history after reset

Let's understand what happens to commits after resetting.

Initial history\:

```
A → B → C → D
            ↑
           main
```



Now execute\:

```
git reset --soft B
```



New branch history\:

```
A → B
     ↑
    main
```



Commits `C` and `D` are no longer part of the current branch's reachable history.

However, Git has not necessarily deleted their underlying objects.

If you create a new commit after the reset, the history may become\:

```
A → B → E
         ↑
        main
```



Here, `E` contains the changes that were retained and committed again.

This is a rewritten history, not a normal forward-moving history.

---

## 10\. Reset vs Restore vs Revert

These three commands are often confused.

| Feature | `git reset` | `git restore` | `git revert` |
|--------|--------|--------|--------|
| Main purpose | Move branch or reset index | Restore file contents | Undo a commit with a new commit |
| Moves HEAD? | Usually yes; not in path form | No | Moves HEAD forward with a new commit |
| Can unstage files? | Yes | Yes | No |
| Can discard file changes? | Yes, with `--hard` | Yes, with appropriate options | Creates inverse changes |
| Rewrites existing branch history? | Yes, when moving the branch | No | No |

### Example scenarios

**Scenario 1\:** You accidentally committed too early.

```
git reset --soft HEAD~1
```



**Scenario 2\:** You staged a file by mistake.

```
git restore --staged app.js
```



**Scenario 3\:** You pushed a commit to a shared branch and need to undo its changes safely.

```
git revert <commit-hash>
```



We will study `git revert` in detail in **Phase 16**\.

---

## 11\. Important Git reset commands

Here is a command reference for this phase.

| Command | Explanation |
|--------|--------|
| `git reset --soft HEAD~1` | Undo latest commit, retain staged changes |
| `git reset --mixed HEAD~1` | Undo latest commit, retain unstaged changes |
| `git reset HEAD~1` | Same as mixed reset |
| `git reset --hard HEAD~1` | Undo latest commit and discard affected tracked changes |
| `git reset --soft HEAD~2` | Move branch back two first-parent commits |
| `git reset <hash>` | Reset to a specific commit |
| `git reset HEAD app.js` | Unstage `app.js` |
| `git reset <hash> -- app.js` | Reset the index entry for `app.js` |
| `git reset --hard` | Reset tracked files and index to current `HEAD` |
| `git status` | Inspect current changes |
| `git log --oneline` | Inspect commit history |

---

## 12\. Real-world scenarios

### Scenario A: You committed with the wrong message

You executed\:

```
git commit -m "Add login"
```



But you wanted\:

```
Add user login functionality
```



One option is\:

```
git commit --amend -m "Add user login functionality"
```



Alternatively\:

```
git reset --soft HEAD~1
git commit -m "Add user login functionality"
```



For simply correcting the latest commit message, `git commit --amend` is usually more direct.

### Scenario B: You committed files that should have been separate

Suppose you committed\:

```
Add login and registration
```



But you want separate commits.

Execute\:

```
git reset HEAD~1
```



Now your changes are unstaged.

Stage only login-related files\:

```
git add login.js login.css
git commit -m "Add login functionality"
```



Then stage registration-related files\:

```
git add register.js register.css
git commit -m "Add registration functionality"
```



### Scenario C: You want to discard all tracked local modifications

Suppose you modified\:

```
app.js
server.js
package.json
```



You do not want to keep those modifications.

Execute\:

```
git reset --hard
```



This restores tracked files to the current commit.

It does not normally remove untracked files.

### Scenario D: You accidentally reset the wrong commit

Suppose you execute\:

```
git reset --hard HEAD~3
```



Then realize you wanted to reset only one commit.

Do not panic immediately.

Git's reflog may still contain the previous branch position.

Inspect it\:

```
git reflog
```



Example\:

```
a1b2c3d HEAD@{0}: reset: moving to HEAD~3
f4e5d6a HEAD@{1}: commit: Add payment feature
```



You may be able to recover the previous position\:

```
git reset --hard f4e5d6a
```



Only do this after checking the correct commit reference and ensuring you are not overwriting newer work.

We will study reflog and recovery in depth in Phase 54.

---

## 13\. Important warnings about Git reset

Remember these rules\:

1. Avoid `git reset --hard` unless you are certain you want to discard the affected tracked changes.
2. Do not casually reset commits that have already been pushed to a shared branch.
3. Use `git revert` when you need to undo a published commit without rewriting shared history.
4. Inspect your commit history before resetting.
5. Use `git status` before and after reset.
6. Remember that `--soft`, `--mixed`, and `--hard` affect the staging area and working directory differently.
7. Remember that a path-specific reset does not move `HEAD`\.
8. A reset commit may be recoverable through reflog, but do not rely on recovery as a substitute for caution.

---

## 14\. Practical exercises

Perform these exercises in a separate practice repository. Do not experiment with destructive reset commands in an important project.

### Exercise 1: Create a practice repository

```
mkdir git-reset-practice
cd git-reset-practice

git init
git config user.name "Your Name"
git config user.email "your-email@example.com"
```



Create a file\:

```
echo "Initial project" > app.js
```



Commit it\:

```
git add app.js
git commit -m "Initial commit"
```



### Exercise 2: Practice `--soft`

Add another line\:

```
echo "Login feature" >> app.js
```



Commit it\:

```
git add app.js
git commit -m "Add login feature"
```



Now undo the commit\:

```
git reset --soft HEAD~1
```



Check\:

```
git status
```



Expected result: `app.js` should appear under staged changes.

### Exercise 3: Practice `--mixed`

Create a commit again\:

```
git commit -m "Add login feature"
```



Now execute\:

```
git reset HEAD~1
```



Check\:

```
git status
```



Expected result: `app.js` should appear under unstaged changes.

### Exercise 4: Practice unstaging a file

Create another file\:

```
echo "Database configuration" > database.js
```



Stage it\:

```
git add database.js
```



Unstage it\:

```
git restore --staged database.js
```



Check\:

```
git status
```



Expected result: `database.js` should be untracked, not staged.

### Exercise 5: Practice `--hard`

First, create a commit\:

```
git add .
git commit -m "Add database configuration"
```



Modify the tracked file\:

```
echo "Temporary changes" >> app.js
```



Now execute\:

```
git reset --hard HEAD
```



Check\:

```
git status
```



Expected result: tracked modifications should be discarded and the working directory should match the current commit.

### Exercise 6: Practice resetting to a specific commit

Inspect history\:

```
git log --oneline
```



Choose an earlier commit hash and execute\:

```
git reset --soft <commit-hash>
```



Inspect the result\:

```
git log --oneline
git status
```



Observe how the branch history and staging area have changed.

---

## 15\. Git Reset interview questions

### Beginner questions

**Q1. What is `git reset`?**

`git reset` is a Git command used to move the current branch pointer to another commit and optionally update the staging area and working directory.

**Q2. What are the three main modes of Git reset?**

- `--soft`
- `--mixed`
- `--hard`

**Q3. Which reset mode is the default?**

`--mixed` is the default mode.

**Q4. What does `git reset --soft HEAD~1` do?**

It moves the current branch back one commit while keeping the changes staged.

**Q5. What does `git reset --hard HEAD~1` do?**

It moves the branch back one commit and resets the staging area and tracked working directory to that commit.

### Intermediate questions

**Q6. What is the difference between `--soft` and `--mixed`?**

Both move the branch pointer. However\:

- `--soft` preserves the staging area.
- `--mixed` resets the staging area.

**Q7. What is the difference between `git reset HEAD filename` and `git reset HEAD~1`?**

- `git reset HEAD filename` unstages a file without moving `HEAD`\.
- `git reset HEAD~1` moves the current branch back one commit.

**Q8. Does `git reset --hard` delete untracked files?**

No. It normally resets tracked files and the staging area. Untracked files are not generally deleted by this command.

**Q9. What does `HEAD~2` mean?**

It refers to the commit two first-parent steps behind the current `HEAD`\.

**Q10. Can you recover a commit after using `git reset --hard`?**

Often, yes. If the commit is still available in the repository, the reflog may help recover it. Recovery is not guaranteed indefinitely.

### Advanced questions

**Q11. Why is `git reset` risky on shared branches?**

Because it rewrites the branch history. Other developers may already have based their work on the commits that were removed from the branch.

**Q12. What is the difference between `git reset` and `git revert`?**

`git reset` moves a branch reference backward, potentially rewriting history. `git revert` creates a new commit that reverses the changes introduced by an earlier commit.

**Q13. Does `git reset --soft` delete the commit object?**

Not immediately. It moves the branch reference. The old commit may remain available and potentially recoverable.

**Q14. What happens when you run `git reset --hard` without specifying a commit?**

Git resets the index and tracked working-tree files to the current `HEAD` commit.

**Q15. How can you inspect previous HEAD positions?**

Use\:

```
git reflog
```



---

## 16\. Interactive knowledge check

Test your understanding of Git Reset.

**Git Reset Quiz** (/ answered)

[Check my answers]

---

## 17\. Phase 14 final revision

Before moving to the next phase, make sure you understand these concepts\:

| Concept | What you should remember |
|--------|--------|
| `git reset` | Moves the current branch pointer |
| `--soft` | Keeps changes staged |
| `--mixed` | Keeps changes unstaged |
| `--hard` | Resets tracked files and staging area |
| `HEAD~1` | One first-parent commit backward |
| `HEAD~2` | Two first-parent commits backward |
| Path-specific reset | Resets the index entry without moving HEAD |
| `git restore --staged` | Modern way to unstage files |
| `git revert` | Safer way to undo shared commits |
| `git reflog` | Helps recover previous HEAD positions |

### The most important thing to remember

**Three reset modes in one example**

```
git reset --soft HEAD~1
```



Keeps changes staged.

```
git reset --mixed HEAD~1
```



Keeps changes unstaged.

```
git reset --hard HEAD~1
```



Discards affected tracked changes.

## Next phase

(Phase 15) **Git Restore**

In the next phase, we will cover\:

1. What is `git restore`?
2. Difference between `git restore` and `git reset`\.
3. Restoring modified files.
4. Discarding working-directory changes.
5. Unstaging files using `git restore --staged`\.
6. Restoring files from specific commits.
7. Understanding `--source`, `--staged`, and `--worktree`\.
8. Restoring deleted files.
9. Real-world scenarios and practical exercises.

**When you're ready, say: "OK, Continue to Phase 15 — Git Restore."**