# Phase 16: Git Revert

(Intermediate Level) (Phase 16 of 100) (Git Commands)

## 1\. What is `git revert`?

`git revert` is a Git command used to undo the changes introduced by an earlier commit.

Unlike `git reset`, which moves a branch pointer backward, `git revert` creates a **new commit that reverses the changes** made by an existing commit.

This makes Git Revert particularly useful when working with shared repositories and team projects.

**Basic syntax\:**

```
git revert <commit-hash>
```



Example\:

```
git revert a1b2c3d
```



Git creates a new commit that reverses the changes introduced by commit `a1b2c3d`\.

### Why do we need Git Revert?

Imagine you are working on a Next.js project.

Your commit history\:

```
A → B → C → D
            ↑
           main
```



Commit `C` introduced a payment feature, but that feature contains a serious bug.

You want to undo the payment feature without deleting the commit from the repository history.

You can execute\:

```
git revert C
```



The resulting history looks like\:

```
A → B → C → D → E
                    ↑
                   main
```



Here\:

- `C` introduced the payment feature.
- `E` reverses the changes introduced by `C`\.
- The original commits remain in the history.
- A new commit records the reversal.

(Key concept)

**Git Revert does not remove the original commit. It creates another commit that reverses its changes.**

---

## 2\. How Git Revert works internally

Let's understand this with an example.

Suppose your `app.js` file initially contains\:

```
console.log("Application started");
```



You create commit A\:

```
git add app.js
git commit -m "Initial application setup"
```



Then you add a login feature\:

```
console.log("Application started");
console.log("Login feature added");
```



You create commit B\:

```
git add app.js
git commit -m "Add login feature"
```



Then you add a payment feature\:

```
console.log("Application started");
console.log("Login feature added");
console.log("Payment feature added");
```



You create commit C\:

```
git add app.js
git commit -m "Add payment feature"
```



Your history\:

```
A → B → C
        ↑
       HEAD
```



Now you discover that the payment feature is causing problems.

Execute\:

```
git revert HEAD
```



Git creates a new commit that reverses the payment feature.

The file becomes\:

```
console.log("Application started");
console.log("Login feature added");
```



The history\:

```
A → B → C → D
            ↑
           HEAD
```



Here, D is the revert commit.

Notice that commit C still exists.

### What does Git actually reverse?

Git compares the changes introduced by the target commit with its parent commit and applies the inverse changes.

For example\:

**Original commit C\:**

```
+ console.log("Payment feature added");
```



**Revert commit D\:**

```
- console.log("Payment feature added");
```



Git records this inverse change in a new commit.

---

## 3\. Understanding the basic Git Revert command

**Syntax\:**

```
git revert <commit-hash>
```



First, inspect your commit history\:

```
git log --oneline
```



Example output\:

```
d4e5f6a Add payment integration
c3d4e5f Add authentication
b2c3d4e Add user registration
a1b2c3d Initial project setup
```



Suppose you want to reverse the authentication commit.

Execute\:

```
git revert c3d4e5f
```



Git will\:

1. Identify the changes introduced by that commit.
2. Calculate the inverse changes.
3. Apply those changes to your working directory and staging area.
4. Create a new revert commit, normally using your configured editor for the commit message.

The resulting history will look like\:

```
A → B → C → D → E
                    ↑
                   HEAD
```



Where E reverses C.

**Important\:** Reverting an older commit does not remove later commits. Git attempts to reverse the selected commit's changes against the current state. If later commits depend on those changes, the result may need manual conflict resolution or additional corrections.

---

## 4\. Reverting the latest commit

This is one of the most common use cases.

Suppose your latest commit introduced a bug.

Your history\:

```
A → B → C
        ↑
       HEAD
```



Execute\:

```
git revert HEAD
```



Git reverses the latest commit and creates a new commit.

Result\:

```
A → B → C → D
            ↑
           HEAD
```



Where D reverses C.

### Useful variations

Revert the latest commit without automatically creating the commit\:

```
git revert --no-commit HEAD
```



Short form\:

```
git revert -n HEAD
```



This applies the inverse changes and leaves them staged, allowing you to review or modify them before committing.

You can inspect\:

```
git status
git diff --staged
```



Then commit\:

```
git commit -m "Revert latest changes"
```



### When should you use `--no-commit`?

Use it when\:

- You want to inspect the reversal before committing.
- You want to combine multiple revert operations.
- You want to make additional adjustments to the reversed changes.

---

## 5\. Reverting a specific commit

You do not have to revert only the latest commit.

You can revert any commit that is available in your repository history.

Example\:

```
A → B → C → D → E
                ↑
               HEAD
```



Suppose commit C introduced a broken payment feature.

Inspect the history\:

```
git log --oneline
```



Then execute\:

```
git revert <commit-C-hash>
```



Git creates a new commit F\:

```
A → B → C → D → E → F
```



Commit F reverses the changes introduced by C.

### Important point

Git does not simply delete C.

It creates a new commit on top of the current branch.

This is why reverting is generally suitable for commits that have already been shared with other developers.

---

## 6\. Reverting multiple commits

Sometimes you want to reverse several commits.

There are different ways to do this.

### 6.1 Revert commits individually

Suppose your history is\:

```
A → B → C → D
            ↑
           HEAD
```



You want to reverse C and D.

You can execute\:

```
git revert D
git revert C
```



The resulting history\:

```
A → B → C → D → E → F
```



Where\:

- E reverses D.
- F reverses C.

This approach creates separate revert commits.

### 6.2 Revert multiple commits without committing each one

Use\:

```
git revert --no-commit D
git revert --no-commit C
```



Then inspect\:

```
git status
git diff --staged
```



Finally\:

```
git commit -m "Revert payment and authentication changes"
```



This creates one commit containing the combined reversal.

**Important\:** Revert commits in an order that accounts for their dependencies. Reversing newer changes before older changes is often the practical approach.

### 6.3 Revert a commit range

You can also use a commit range.

Example\:

```
git revert B..D
```



This selects commits reachable from D but not from B. In a simple linear history, that means C and D.

Git processes the selected commits in reverse chronological order so that newer changes are reverted first.

You can also prevent automatic commits\:

```
git revert --no-commit B..D
```



Review the result before creating the final commit.

**Note\:** A range such as `B..D` excludes B and includes D. It does not mean "B through D inclusive."

---

## 7\. Understanding Git Revert conflicts

Just like Git Merge, Git Revert can produce conflicts.

A conflict occurs when Git cannot cleanly apply the inverse changes of a commit.

### Example

Suppose commit B introduced\:

```
const paymentStatus = "pending";
```



Later, commit C modified it\:

```
const paymentStatus = "processing";
```



Now you attempt to revert commit B\:

```
git revert B
```



Git may not be able to remove the original line cleanly because later work depends on or modifies it.

You may see\:

```
error: could not revert <commit>
```



And Git status may show\:

```
You are currently reverting a commit.
```



### How to resolve revert conflicts

**Step 1: Check the conflict**

```
git status
```



**Step 2: Open the conflicting file**

You may see conflict markers\:

```
<<<<<<< HEAD
const paymentStatus = "processing";
=======
const paymentStatus = "pending";
>>>>>>> parent of <commit>
```



The exact conflict content depends on the changes and Git's merge machinery.

**Step 3: Resolve the conflict manually**

Decide what the correct final code should be.

For example\:

```
const paymentStatus = "pending";
```



This is only an illustrative resolution. In a real project, preserve any later changes that are still required.

**Step 4: Stage the resolved file**

```
git add app.js
```



**Step 5: Continue the revert**

```
git revert --continue
```



Git completes the revert commit.

### If you want to cancel the revert

Execute\:

```
git revert --abort
```



This cancels the in-progress revert and restores the pre-revert state.

### Useful commands

| Command | Purpose |
|--------|--------|
| `git status` | Inspect conflicts |
| `git diff` | Inspect unstaged differences |
| `git diff --staged` | Inspect staged differences |
| `git add filename` | Mark a conflict as resolved |
| `git revert --continue` | Continue the revert |
| `git revert --abort` | Cancel the revert |

---

## 8\. Reverting merge commits

This is an important advanced topic.

A merge commit is a commit that has two or more parents.

Example\:

```
          C1 → C2
         /       \
A → B →           M
         \       /
          F1 → F2
```



Here\:

- `M` is a merge commit.
- Its first parent is typically the branch that was checked out during the merge.
- Its second parent is typically the branch that was merged in.

When reverting a merge commit, Git needs to know which parent should be treated as the mainline.

This is done using\:

```
git revert -m <parent-number> <merge-commit>
```



### Understanding `-m 1`

Example\:

```
git revert -m 1 M
```



This tells Git to use the first parent as the mainline.

Git reverses the changes introduced by the merge relative to that first parent.

### Understanding `-m 2`

```
git revert -m 2 M
```



This tells Git to use the second parent as the mainline.

### Which parent should you choose?

In a typical feature-branch merge\:

```
main:     A → B ─────── M
               \      /
feature:        C → D
```



If you merged `feature` into `main`, the first parent of M is usually the previous `main` commit B.

Therefore\:

```
git revert -m 1 <merge-commit>
```



usually reverses the feature merge while keeping the first-parent side as the mainline.

**Important\:** Reverting a merge commit does not erase the merged commits from history. It also affects how future merges behave: Git still considers the original merged commits part of the ancestry. Reintroducing the same changes may require reverting the revert commit or creating new commits containing the desired changes.

---

## 9\. Git Revert with GitHub collaboration

Consider a real-world team project.

You are working with three developers\:

- Developer A: Authentication
- Developer B: Payment integration
- Developer C: User dashboard

All developers contribute to the shared `main` branch through pull requests.

The payment feature is merged and deployed.

Later, you discover a critical bug.

The commit is already pushed to GitHub.

You should generally avoid resetting the shared branch because other developers may have based their work on that commit.

Instead, execute\:

```
git revert <payment-commit-hash>
```



Then push\:

```
git push origin main
```



The history will contain both\:

- The original payment feature commit.
- The new commit that reverses it.

This preserves the shared history and communicates the correction to the team.

### Important distinction

If the commit is already pushed, `git revert` is generally preferable to `git reset`\.

You normally do not need to force-push after a successful revert.

---

## 10\. Understanding Git Revert vs Git Reset vs Git Restore

This is one of the most important concepts in Git.

| Feature | Git Reset | Git Restore | Git Revert |
|--------|--------|--------|--------|
| Main purpose | Move branch or reset index | Restore file contents | Reverse an existing commit |
| Creates a new commit? | No | No | Yes, normally |
| Moves branch backward? | Yes, in commit-reset form | No | No |
| Can unstage files? | Yes | Yes | No |
| Can discard working changes? | Yes | Yes | Through a committed inverse change |
| Rewrites existing branch history? | Yes, when moving a branch | No | No |
| Suitable for shared commits? | Generally avoid | Not relevant to commit history | Yes |

### Simple examples

**Undo a local commit but keep changes staged\:**

```
git reset --soft HEAD~1
```



**Unstage a file\:**

```
git restore --staged app.js
```



**Discard modifications to a file\:**

```
git restore app.js
```



**Reverse an already-pushed commit\:**

```
git revert <commit-hash>
```



### Remember this rule

**Git Reset**

Move the branch pointer or reset the index.

```
git reset --soft HEAD~1
```



---

**Git Restore**

Restore file contents.

```
git restore app.js
```



---

**Git Revert**

Create a new commit to reverse an old commit.

```
git revert HEAD
```



---

## 11\. Important Git Revert options

| Command | Explanation |
|--------|--------|
| `git revert HEAD` | Revert the latest commit |
| `git revert <hash>` | Revert a specific commit |
| `git revert --no-commit HEAD` | Apply reversal without creating a commit |
| `git revert -n <hash>` | Short form of `--no-commit` |
| `git revert --continue` | Continue after resolving conflicts |
| `git revert --abort` | Cancel an in-progress revert |
| `git revert --quit` | Stop the revert sequence and forget its sequencer state |
| `git revert -m 1 <merge-hash>` | Revert a merge using first parent as mainline |
| `git revert -m 2 <merge-hash>` | Revert a merge using second parent as mainline |
| `git revert B..D` | Revert commits in the selected range |

---

## 12\. Real-world practical examples

### Scenario A: Undo the latest buggy feature

Your latest commit introduced a bug\:

```
git log --oneline -5
```



Inspect the latest commit, then\:

```
git revert HEAD
```



Test your application\:

```
npm test
```



Push the reversal\:

```
git push origin main
```



### Scenario B: Undo a specific payment feature

```
git log --oneline
```



Find the payment feature commit\:

```
d4e5f6a Add payment integration
```



Execute\:

```
git revert d4e5f6a
```



Review and test the result, then push if appropriate.

### Scenario C: Undo multiple commits in one new commit

```
git revert --no-commit B..D
```



Inspect\:

```
git status
git diff --staged
```



Create the combined revert commit\:

```
git commit -m "Revert recent feature changes"
```



### Scenario D: Revert a merge from a feature branch

Inspect the merge history\:

```
git log --oneline --graph --all
```



Identify the merge commit.

Then\:

```
git revert -m 1 <merge-commit-hash>
```



Review the changes carefully, resolve conflicts if necessary, test, and push.

---

## 13\. Practical exercises

Perform these exercises in a separate practice repository.

### Exercise 1: Create a repository

```
mkdir git-revert-practice
cd git-revert-practice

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
git commit -m "Initial application setup"
```



### Exercise 2: Create multiple commits

Add a login feature\:

```
console.log("Application started");
console.log("Login feature added");
```



Commit\:

```
git add app.js
git commit -m "Add login feature"
```



Add a payment feature\:

```
console.log("Application started");
console.log("Login feature added");
console.log("Payment feature added");
```



Commit\:

```
git add app.js
git commit -m "Add payment feature"
```



Your history should look like\:

```
A → B → C
        ↑
       HEAD
```



### Exercise 3: Revert the latest commit

Execute\:

```
git revert HEAD
```



If Git opens an editor, save and close it to accept the default revert message.

Inspect\:

```
git log --oneline
```



Verify that the payment feature has been removed from the current file\:

```
cat app.js
```



### Exercise 4: Revert a specific commit

Create another feature\:

```
console.log("Application started");
console.log("Login feature added");
console.log("Dashboard feature added");
```



Commit\:

```
git add app.js
git commit -m "Add dashboard feature"
```



Find the login commit\:

```
git log --oneline
```



Revert its hash\:

```
git revert <login-commit-hash>
```



Inspect the result and understand how Git reverses an older commit without deleting later commits.

### Exercise 5: Practice `--no-commit`

Find a commit to reverse.

Execute\:

```
git revert --no-commit <commit-hash>
```



Inspect\:

```
git status
git diff --staged
```



Now create the commit yourself\:

```
git commit -m "Reverse selected feature"
```



### Exercise 6: Practice merge revert

Create a branch\:

```
git switch -c feature/profile
```



Create a file\:

```
echo "Profile feature" > profile.js
```



Commit\:

```
git add profile.js
git commit -m "Add profile feature"
```



Switch back\:

```
git switch main
```



Merge\:

```
git merge --no-ff feature/profile -m "Merge profile feature"
```



Inspect\:

```
git log --oneline --graph
```



Find the merge commit and revert it\:

```
git revert -m 1 <merge-commit-hash>
```



Verify that `profile.js` is removed from the current tracked project state.

---

## 14\. Git Revert interview questions

### Beginner questions

**Q1. What is `git revert`?**

Git Revert is a command that creates a new commit to reverse the changes introduced by an earlier commit.

**Q2. Does Git Revert delete the original commit?**

No. The original commit remains in the history.

**Q3. Which command reverts the latest commit?**

```
git revert HEAD
```



**Q4. Does Git Revert create a new commit?**

Yes, by default.

**Q5. Can you revert an older commit?**

Yes. Provide its commit hash\:

```
git revert <commit-hash>
```



### Intermediate questions

**Q6. What is the difference between Git Reset and Git Revert?**

Git Reset moves the current branch reference and may rewrite history. Git Revert creates a new commit that reverses an earlier commit.

**Q7. Why is Git Revert preferred for shared branches?**

It preserves existing commit history and avoids rewriting commits that other developers may already have fetched.

**Q8. What does `git revert --no-commit` do?**

It applies the inverse changes without automatically creating a commit.

**Q9. How do you cancel an in-progress revert?**

```
git revert --abort
```



**Q10. Can Git Revert cause merge conflicts?**

Yes. If later changes overlap with the changes being reversed, manual conflict resolution may be necessary.

### Advanced questions

**Q11. How do you revert a merge commit?**

Use the `-m` option\:

```
git revert -m 1 <merge-commit>
```



**Q12. What does `-m 1` mean?**

It selects the first parent as the mainline when calculating the changes to reverse.

**Q13. What is the difference between `git revert A..B` and `git revert A`?**

`git revert A` reverses a single commit. `git revert A..B` selects commits reachable from B but not A.

**Q14. What happens if you revert a commit that has already been pushed?**

Git creates a new commit that reverses its changes. You can push that new commit normally, without rewriting the shared branch history.

**Q15. Can you revert a revert commit?**

Yes. Reverting a revert commit generally reapplies the changes that the original revert had removed, although conflicts may occur.

---

## 15\. Interactive knowledge check

Test your understanding of Git Revert.

**Git Revert Quiz** (/ answered)

[Check my answers]

---

## 16\. Phase 16 final revision

| Concept | Remember this |
|--------|--------|
| Git Revert | Reverses an earlier commit |
| New commit | Created by default |
| Original commit | Remains in history |
| `git revert HEAD` | Reverts the latest commit |
| `git revert <hash>` | Reverts a specific commit |
| `--no-commit` | Applies reversal without automatic commit |
| `--continue` | Continues after conflict resolution |
| `--abort` | Cancels an in-progress revert |
| `-m 1` | Uses first parent as merge mainline |
| Shared branches | Revert is generally safer than reset |

### The most important distinction

- **Reset\:** Move a branch pointer backward.
- **Restore\:** Restore file contents.
- **Revert\:** Create a new commit that reverses earlier changes.

You should now be able to choose the correct command depending on whether you are undoing local work, restoring a file, or reversing a shared commit.

---

## Next phase: Phase 17 — Git Stash

(Phase 17) **Git Stash**

In the next phase, we will cover\:

1. What is Git Stash?
2. Why do developers need Git Stash?
3. Understanding `git stash`\.
4. `git stash push` and its options.
5. `git stash list`\.
6. `git stash apply` vs `git stash pop`\.
7. Stashing untracked files.
8. Stashing specific files.
9. Naming stash entries.
10. Viewing stash changes.
11. Deleting and clearing stash entries.
12. Applying stash to another branch.
13. Handling stash conflicts.
14. Real-world development scenarios.

**When you're ready, say: "OK, Continue to Phase 17 — Git Stash."**