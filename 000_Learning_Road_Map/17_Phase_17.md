# Phase 17: Git Stash

(Intermediate Level) (Phase 17 of 100) (Git Commands)

## 1\. What is Git Stash?

`git stash` is a Git command used to temporarily save changes that you have made in your working directory and staging area without creating a commit.

It allows you to temporarily put your unfinished work aside and return to a clean working directory.

You can restore those changes later when you are ready to continue working.

### Why do we need Git Stash?

Imagine you are working on a Next.js project.

You are developing a login feature on a branch\:

```
feature/login
```



You have modified these files\:

```
app/
├── login/
│   └── page.js
├── components/
│   └── LoginForm.js
└── styles/
    └── login.css
```



You have not completed the login feature yet.

Suddenly, your team leader asks you to fix a critical bug on the `main` branch.

You cannot conveniently switch branches if your unfinished changes conflict with the target branch.

You have two choices\:

1. Commit your incomplete work.
2. Temporarily save your changes using Git Stash.

The second option is useful here.

Execute\:

```
git stash
```



Git saves your tracked changes and restores your working directory to a clean state.

Now you can switch branches\:

```
git switch main
```



Fix the bug, commit your changes, and return to your feature branch\:

```
git switch feature/login
```



Restore your unfinished work\:

```
git stash pop
```



You can continue developing the login feature.

(Key concept)

**Git Stash temporarily shelves your changes so you can work on something else without creating an ordinary commit.**

---

## 2\. Understanding how Git Stash works

Before understanding stash commands, remember the three important Git areas\:

1. Working Directory
2. Staging Area (Index)
3. Local Repository

Suppose your repository initially looks like this\:

```
HEAD:
    app.js       Version 1
    server.js    Version 1
```



You modify both files\:

```
Working Directory:
    app.js       Version 2
    server.js    Version 2
```



You stage only `app.js`\:

```
git add app.js
```



Now the state is\:

```
HEAD:
    app.js       Version 1
    server.js    Version 1

Staging Area:
    app.js       Version 2

Working Directory:
    app.js       Version 2
    server.js    Version 2
```



Now execute\:

```
git stash
```



Git saves the tracked changes, including the staged and unstaged state, and normally cleans those changes from your working directory.

The changes are saved in Git's stash stack.

### Important: Does Git Stash create a commit?

Git Stash internally stores snapshots using Git commit objects.

However, it does not create an ordinary commit on your current branch or advance your branch pointer.

You can think of it as a temporary saved workspace rather than a normal project commit.

---

## 3\. Basic Git Stash command

The simplest stash command is\:

```
git stash
```



It saves tracked modifications in the working directory and staging area.

Example\:

Modify `app.js`\:

```
console.log("Application started");
console.log("Login feature");
```



Check the status\:

```
git status
```



Output\:

```
Changes not staged for commit:
  modified: app.js
```



Stash the changes\:

```
git stash
```



Example output\:

```
Saved working directory and index state WIP on main
```



Check again\:

```
git status
```



Output\:

```
nothing to commit, working tree clean
```



Your tracked changes are now saved in the stash.

### Important behavior

By default, `git stash`\:

- Saves modifications to tracked files.
- Saves staged changes.
- Does not normally save untracked files.
- Does not save ignored files.

We will examine untracked files and ignored files later.

---

## 4\. Understanding `git stash push`

`git stash push` is the explicit form of creating a stash.

```
git stash push
```



This is equivalent to\:

```
git stash
```



You can also provide a message\:

```
git stash push -m "Login feature in progress"
```



Example\:

```
Saved working directory and index state
On feature/login: Login feature in progress
```



This message helps you identify the stash later.

### Why use stash messages?

Imagine you have several unfinished tasks\:

- Login page
- Payment integration
- Dashboard design
- API error handling

You can create separate stash entries with descriptive messages.

```
git stash push -m "Login page development"
git stash push -m "Payment integration"
git stash push -m "Dashboard UI changes"
```



This makes stash management easier.

---

## 5\. Understanding `git stash list`

Every time you create a stash, Git stores it in a stash stack.

To see all saved stashes\:

```
git stash list
```



Example output\:

```
stash@{0}: On feature/dashboard: Dashboard UI changes
stash@{1}: On feature/payment: Payment integration
stash@{2}: On feature/login: Login page development
```



### Understanding stash references

| Reference | Meaning |
|--------|--------|
| `stash@{0}` | Most recent stash |
| `stash@{1}` | Second most recent stash |
| `stash@{2}` | Third most recent stash |
| `stash@{3}` | Fourth most recent stash |

The newest stash is always at index `0`\.

When you create another stash, existing entries move down the list.

Example\:

Before\:

```
stash@{0}: Dashboard changes
stash@{1}: Payment changes
```



Create another stash\:

```
git stash push -m "API changes"
```



After\:

```
stash@{0}: API changes
stash@{1}: Dashboard changes
stash@{2}: Payment changes
```



---

## 6\. Understanding `git stash apply`

`git stash apply` restores changes from a stash entry without deleting that stash entry.

Syntax\:

```
git stash apply
```



By default, it applies the latest stash.

Example\:

```
git stash
```



Now your working directory is clean.

Later, you want to restore the saved changes\:

```
git stash apply
```



Git applies the changes to your current working directory.

Check\:

```
git status
```



Your modifications should appear again.

### Applying a specific stash

Suppose you have\:

```
stash@{0}: Dashboard changes
stash@{1}: Payment changes
stash@{2}: Login changes
```



To apply the login changes\:

```
git stash apply "stash@{2}"
```



The quotes are useful because some shells, including PowerShell, may interpret the braces specially.

### Important behavior

`git stash apply`\:

- Restores the selected stash's changes.
- Does not delete the stash entry.
- Allows you to apply the same stash again later.
- Can produce conflicts if the current files have incompatible changes.

---

## 7\. Understanding `git stash pop`

`git stash pop` restores a stash and removes the stash entry if the application succeeds.

Syntax\:

```
git stash pop
```



Example\:

```
git stash
git switch main

# Complete another task

git switch feature/login
git stash pop
```



Git restores the latest stash.

If the application succeeds, the stash entry is removed from the stash list.

### Difference between Apply and Pop

| Feature | `git stash apply` | `git stash pop` |
|--------|--------|--------|
| Restores changes | Yes | Yes |
| Removes stash entry | No | Yes, if application succeeds |
| Can be used again | Yes | Not from that stash entry after successful removal |
| Can cause conflicts | Yes | Yes |

(Practical recommendation)

Use `git stash apply` when you want to keep the saved copy until you verify that everything was restored correctly.

Use `git stash pop` when you are confident that you no longer need the stash entry after successful restoration.

**Important\:** If `git stash pop` causes conflicts, Git generally keeps the stash entry so that you can recover or retry after resolving the conflict.

---

## 8\. Stashing untracked files

By default\:

```
git stash
```



does not include untracked files.

Suppose your project contains\:

```
project/
├── app.js
├── server.js
└── new-feature.js
```



Here\:

- `app.js` is tracked and modified.
- `server.js` is tracked and modified.
- `new-feature.js` is untracked.

You execute\:

```
git stash
```



The tracked changes are saved, but `new-feature.js` normally remains in the working directory.

### How to stash untracked files?

Use\:

```
git stash -u
```



Or\:

```
git stash --include-untracked
```



This saves\:

- Tracked modified files.
- Staged changes.
- Untracked files.

After execution, the untracked file is also removed from the working directory.

### How to stash ignored files?

Use\:

```
git stash -a
```



Or\:

```
git stash --all
```



This includes\:

- Tracked changes.
- Untracked files.
- Ignored files.

For example, ignored files might include\:

```
node_modules/
.env
.next/
dist/
```



Whether a file is ignored depends on your `.gitignore` and other Git exclude rules.

(Use carefully)

Stashing ignored files may capture large directories such as `node_modules`\. This can make the stash unnecessarily large.

### Comparison

| Command | Tracked changes | Untracked files | Ignored files |
|--------|--------|--------|--------|
| `git stash` | Yes | No | No |
| `git stash -u` | Yes | Yes | No |
| `git stash -a` | Yes | Yes | Yes |

---

## 9\. Stashing specific files

Sometimes you do not want to stash the entire working directory.

You may want to save only a particular file.

For example\:

```
git stash push -m "Save login changes" -- app.js
```



This stashes changes to `app.js` rather than all modified tracked files.

Another example\:

```
git stash push -m "Save frontend changes" -- app.js styles.css
```



This saves changes to the selected paths.

### Important

Path-specific stashing can behave differently depending on whether changes are staged or unstaged.

By default, Git may preserve staged changes outside the selected paths.

If you need to understand the exact effect, inspect\:

```
git status
git diff
git diff --staged
```



Also remember that ordinary path-specific stash operations do not automatically include untracked files.

---

## 10\. Understanding `--keep-index`

Git provides an option called `--keep-index`\.

```
git stash push --keep-index
```



This saves changes but keeps the staged changes in the index.

Why is this useful?

Suppose you have\:

```
app.js       Staged changes
server.js    Unstaged changes
```



You want to temporarily save the unstaged work while keeping the staged work ready for a commit.

Execute\:

```
git stash push --keep-index
```



The intended result is\:

- Staged changes remain staged.
- Unstaged changes are stashed.
- You can commit the staged work separately.

This is particularly useful when you are preparing a clean, focused commit.

---

## 11\. Understanding `--staged` / `--index`

When you create a stash, Git records the index state as well as working-tree changes.

When restoring a stash, Git normally attempts to restore the working-tree changes but does not necessarily restore the original staging state.

To restore the original index state too, use\:

```
git stash apply --index
```



Or\:

```
git stash pop --index
```



### Example

Before stashing\:

```
app.js       Staged
server.js    Unstaged
```



Execute\:

```
git stash
```



Later, restore\:

```
git stash apply --index
```



Git attempts to restore\:

- `app.js` as staged.
- `server.js` as unstaged.

This is useful when you want to continue from the exact staged/unstaged state you had before creating the stash.

---

## 12\. Understanding `git stash show`

You can inspect the contents of a stash without applying it.

Basic command\:

```
git stash show
```



This displays a summary of the changes.

Example\:

```
 app.js    | 5 +++++
 server.js | 3 ++-
 2 files changed, 7 insertions(+), 1 deletion(-)
```



### Show detailed changes

Use\:

```
git stash show -p
```



Or\:

```
git stash show --patch
```



This displays the actual diff.

### Inspect a specific stash

```
git stash show "stash@{1}"
```



Detailed version\:

```
git stash show -p "stash@{1}"
```



### When should you use this?

Use `git stash show` when\:

- You have many stash entries.
- You are unsure which stash contains a particular feature.
- You want to inspect changes before restoring them.
- You want to avoid applying the wrong stash.

---

## 13\. Understanding `git stash drop`

Sometimes you no longer need a saved stash.

You can delete an individual stash entry using\:

```
git stash drop
```



By default, it removes the latest stash.

Example\:

```
git stash list
```



Output\:

```
stash@{0}: Dashboard changes
stash@{1}: Payment changes
stash@{2}: Login changes
```



Delete the latest stash\:

```
git stash drop
```



Delete a specific stash\:

```
git stash drop "stash@{1}"
```



After deletion, the remaining entries are renumbered.

**Important\:** `git stash drop` removes the stash reference. Do not assume that you can easily recover a dropped stash.

---

## 14\. Understanding `git stash clear`

If you want to remove all stash entries\:

```
git stash clear
```



Example\:

Before\:

```
stash@{0}: Dashboard changes
stash@{1}: Payment changes
stash@{2}: Login changes
```



After\:

```
git stash clear
git stash list
```



The stash list will be empty.

(Destructive operation)

`git stash clear` removes all stash references. Recovery may be difficult, so use it only when you are certain you no longer need any saved stashes.

---

## 15\. Understanding `git stash branch`

This is a very useful command.

Suppose you created a stash on\:

```
feature/login
```



Later, you want to continue that work on a separate branch.

You can create a new branch directly from a stash\:

```
git stash branch feature/login-rework
```



Git will\:

1. Create the new branch from the commit where the stash was originally created.
2. Check out the new branch.
3. Apply the stash.
4. Drop the stash entry if the application succeeds.

### Applying a specific stash to a new branch

```
git stash branch feature/login-rework "stash@{1}"
```



This is particularly useful when a stash was created on a branch that has changed significantly since then.

---

## 16\. Understanding stash conflicts

Stash application can cause conflicts.

For example\:

1. You stash changes to `app.js`\.
2. You switch branches.
3. Someone modifies the same lines on the new branch.
4. You apply your stash.

Git may not be able to combine the changes automatically.

### How to resolve stash conflicts

**Step 1: Apply the stash**

```
git stash apply
```



**Step 2: Check status**

```
git status
```



You may see\:

```
both modified: app.js
```



**Step 3: Open the conflicting file**

You may see conflict markers\:

```
<<<<<<< Updated upstream
console.log("Current branch version");
=======
console.log("Stashed version");
>>>>>>> Stashed changes
```



**Step 4: Resolve the conflict manually**

Choose the correct code or combine both versions.

**Step 5: Stage the resolved file**

```
git add app.js
```



**Step 6: Verify**

```
git status
```



If you used `git stash apply`, the original stash entry remains.

You can remove it after verifying that your changes are safely restored\:

```
git stash drop "stash@{0}"
```



### Important distinction

There is no direct `git stash --continue` command equivalent to `git merge --continue`\.

You resolve the conflicts, stage the files, and continue your normal work.

---

## 17\. Git Stash vs Git Commit

These commands are used for different purposes.

| Feature | Git Stash | Git Commit |
|--------|--------|--------|
| Purpose | Temporarily save unfinished work | Permanently record a project snapshot in branch history |
| Creates ordinary branch commit | No | Yes |
| Moves branch pointer | No | Yes |
| Intended for unfinished work | Yes | Usually completed logical changes |
| Can be restored later | Yes | Through normal Git history and operations |
| Shared with remote by default | No | Not until pushed |

### Example

You are working on a payment feature.

You have unfinished changes and need to switch to another task.

Use\:

```
git stash push -m "Payment feature in progress"
```



If the payment feature is complete and ready to record\:

```
git add .
git commit -m "Implement payment integration"
```



**Remember\:** Stash is temporary task switching. Commit is project history.

---

## 18\. Git Stash command reference

| Command | Purpose |
|--------|--------|
| `git stash` | Save tracked modifications |
| `git stash push` | Explicitly create a stash |
| `git stash push -m "message"` | Create named stash |
| `git stash list` | List all stashes |
| `git stash apply` | Apply latest stash without removing it |
| `git stash apply "stash@{1}"` | Apply a specific stash |
| `git stash pop` | Apply and remove latest stash after success |
| `git stash pop --index` | Apply and attempt to restore original index state |
| `git stash -u` | Include untracked files |
| `git stash -a` | Include untracked and ignored files |
| `git stash show` | Show stash summary |
| `git stash show -p` | Show detailed stash diff |
| `git stash drop` | Remove one stash entry |
| `git stash clear` | Remove all stash entries |
| `git stash branch name` | Create a branch from a stash |
| `git stash push --keep-index` | Keep staged changes in the index while stashing other changes |

---

## 19\. Real-world development scenarios

### Scenario A: Switch tasks without committing unfinished code

You are developing authentication\:

```
git switch -c feature/authentication
```



You modify\:

```
app/login/page.js
components/LoginForm.js
```



Your manager asks you to fix an urgent issue.

Save your work\:

```
git stash push -m "Authentication development in progress"
```



Switch to main\:

```
git switch main
```



Create a bug-fix branch\:

```
git switch -c fix/login-validation
```



Fix and commit\:

```
git add .
git commit -m "Fix login validation"
```



Return to authentication\:

```
git switch feature/authentication
git stash pop
```



Continue development.

### Scenario B: Save multiple unfinished tasks

You have three separate sets of changes.

```
git stash push -m "Login UI changes"
git stash push -m "Payment API changes"
git stash push -m "Dashboard redesign"
```



Inspect\:

```
git stash list
```



Apply the payment changes\:

```
git stash apply "stash@{1}"
```



Remember that the stash indices can change when entries are added or removed. Always check `git stash list` before selecting an entry.

### Scenario C: Recover an old stash on a new branch

```
git stash list
```



Select a stash\:

```
git stash branch feature/old-payment-work "stash@{2}"
```



Git creates a new branch from the stash's original base and attempts to apply its changes.

### Scenario D: Preserve staged and unstaged work

Suppose\:

```
app.js       Staged
server.js    Unstaged
```



Save both\:

```
git stash
```



Restore their previous staged/unstaged state\:

```
git stash apply --index
```



This can help you resume work exactly where you left off.

---

## 20\. Practical exercises

Perform these exercises in a separate repository.

### Exercise 1: Create a practice repository

```
mkdir git-stash-practice
cd git-stash-practice

git init

git config user.name "Your Name"
git config user.email "your-email@example.com"
```



Create `app.js`\:

```
console.log("Application started");
```



Commit\:

```
git add app.js
git commit -m "Initial commit"
```



### Exercise 2: Create and apply a stash

Modify `app.js`\:

```
console.log("Application started");
console.log("Login feature");
```



Save\:

```
git stash
```



Check\:

```
git status
git stash list
```



Restore\:

```
git stash apply
```



Verify that the login feature is back.

### Exercise 3: Apply vs Pop

Modify `app.js` again\:

```
console.log("Payment feature");
```



Create a stash\:

```
git stash push -m "Payment work"
```



Apply it\:

```
git stash apply
```



Check\:

```
git stash list
```



The stash should still exist.

Now reset your practice file to a clean state or commit the applied changes before continuing.

Create another stash and test\:

```
git stash pop
```



Observe how the stash entry is removed after a successful application.

### Exercise 4: Stash untracked files

Create a new file\:

```
echo "Temporary feature" > feature.js
```



Check\:

```
git status
```



Now execute\:

```
git stash
```



Observe that `feature.js` normally remains.

Next\:

```
git stash -u
```



Check the working directory.

The untracked file should now be included in the stash and removed from the working directory.

### Exercise 5: Create multiple named stashes

Make a tracked modification and create\:

```
git stash push -m "Login changes"
```



Make another tracked modification and create\:

```
git stash push -m "Payment changes"
```



Make another modification and create\:

```
git stash push -m "Dashboard changes"
```



Inspect\:

```
git stash list
```



Apply a specific stash\:

```
git stash apply "stash@{1}"
```



### Exercise 6: Inspect stash contents

```
git stash show
git stash show -p
```



Inspect a specific stash\:

```
git stash show -p "stash@{1}"
```



Understand which files and lines were saved.

### Exercise 7: Delete a stash

List\:

```
git stash list
```



Drop one\:

```
git stash drop "stash@{0}"
```



Check again\:

```
git stash list
```



Only use `git stash clear` in this practice repository if you want to remove every saved stash.

---

## 21\. Git Stash interview questions

### Beginner questions

**Q1. What is Git Stash?**

Git Stash temporarily saves working-directory and staging-area changes without creating an ordinary commit on the current branch.

**Q2. Why do developers use Git Stash?**

To temporarily save unfinished work so they can switch tasks or branches.

**Q3. What does `git stash` do?**

It saves tracked modifications and cleans those changes from the working directory.

**Q4. Does Git Stash create a normal commit on the current branch?**

No. It stores stash data using Git objects, but it does not create an ordinary commit on the current branch.

**Q5. How do you see all saved stashes?**

```
git stash list
```



### Intermediate questions

**Q6. What is the difference between `git stash apply` and `git stash pop`?**

Apply restores the stash but keeps the stash entry. Pop restores it and removes the entry after successful application.

**Q7. How do you stash untracked files?**

```
git stash -u
```



**Q8. How do you stash ignored files too?**

```
git stash -a
```



**Q9. How do you create a named stash?**

```
git stash push -m "My changes"
```



**Q10. How do you inspect the actual changes stored in a stash?**

```
git stash show -p
```



### Advanced questions

**Q11. What is `stash@{0}`?**

It is the reference to the most recently created stash.

**Q12. What does `git stash apply --index` do?**

It applies the stash and attempts to restore the original staging-area state as well.

**Q13. What does `git stash branch` do?**

It creates a new branch from the stash's original base commit, checks out that branch, and applies the stash.

**Q14. Can Git Stash cause conflicts?**

Yes. If the current branch contains incompatible changes, applying a stash can produce conflicts.

**Q15. What is the difference between Git Stash and Git Commit?**

Stash temporarily saves unfinished work outside normal branch history. Commit records a snapshot in the current branch's history.

**Q16. Does `git stash clear` delete only the latest stash?**

No. It removes all stash entries.

**Q17. Can you stash only specific files?**

Yes\:

```
git stash push -m "Save selected files" -- app.js server.js
```



**Q18. What happens if `git stash pop` causes conflicts?**

The stash application may fail to complete, and Git generally retains the stash entry. Resolve the conflicts and verify the result before dropping the stash manually.

---

## 22\. Interactive knowledge check

Test your understanding of Git Stash.

**Git Stash Quiz** (/ answered)

[Check my answers]

---

## 23\. Phase 17 final revision

| Concept | What you should remember |
|--------|--------|
| Git Stash | Temporarily saves unfinished changes |
| `git stash` | Saves tracked modifications |
| `git stash push -m` | Creates a named stash |
| `git stash list` | Lists all stashes |
| `git stash apply` | Restores without removing the entry |
| `git stash pop` | Restores and removes after success |
| `git stash -u` | Includes untracked files |
| `git stash -a` | Includes ignored files too |
| `git stash show -p` | Displays detailed changes |
| `git stash drop` | Removes one stash |
| `git stash clear` | Removes all stashes |
| `git stash branch` | Creates a branch from a stash |
| `--index` | Attempts to restore original staging state |

### Five commands worth remembering

```
# Save unfinished work
git stash push -m "Work in progress"

# List saved work
git stash list

# Restore but retain stash
git stash apply

# Restore and remove stash after success
git stash pop

# Include untracked files
git stash -u
```



---

## Next phase: Phase 18 — Git Cherry-Pick

(Phase 18) **Git Cherry-Pick**

In the next phase, we will cover\:

1. What is Git Cherry-Pick?
2. Why developers use cherry-pick.
3. How cherry-pick works internally.
4. Cherry-picking a single commit.
5. Cherry-picking multiple commits.
6. Cherry-picking specific commits from another branch.
7. Cherry-pick vs merge vs rebase.
8. Handling cherry-pick conflicts.
9. Using `--continue`, `--abort`, and `--skip`\.
10. Cherry-picking without automatically committing.
11. Real-world development and production bug-fix scenarios.

**When you're ready, say: "OK, Continue to Phase 18 — Git Cherry-Pick."**