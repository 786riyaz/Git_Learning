# Phase 18: Git Cherry-Pick

(Intermediate Level) (Phase 18 of 100) (Git Commands)

## 1\. What is Git Cherry-Pick?

`git cherry-pick` is a Git command used to take a specific commit from one branch and apply its changes to another branch.

It allows you to select individual commits instead of merging an entire branch.

**Basic syntax\:**

```
git cherry-pick <commit-hash>
```



For example\:

```
git cherry-pick a1b2c3d
```



Git takes the changes introduced by commit `a1b2c3d` and applies them to your current branch.

If successful, Git creates a new commit containing those changes.

### Why do we need Git Cherry-Pick?

Imagine you are working on a Node.js application.

You have two branches\:

```
main
feature/payment
```



The `feature/payment` branch contains several commits\:

```
A → B → C → D → E
```



Here\:

- C fixes an important authentication bug.
- D implements payment validation.
- E adds payment gateway integration.

Your `main` branch needs only the authentication bug fix from commit C.

You do not want to merge the entire payment branch because the other features are unfinished.

You can cherry-pick commit C\:

```
git switch main
git cherry-pick <commit-C-hash>
```



Now `main` receives the changes introduced by C without merging D and E.

(Key concept)

**Cherry-Pick lets you select individual commits from another branch and apply their changes to your current branch.**

---

## 2\. Understanding how Cherry-Pick works

Let's understand this with a commit graph.

Suppose you have two branches\:

```
                  C1 → C2 → C3
                 /            feature
A → B ──────────
     main
```



Assume\:

- C1 adds authentication.
- C2 adds payment integration.
- C3 adds a dashboard.

You are currently on `main`\.

You want only the authentication changes from C1.

Execute\:

```
git cherry-pick <C1-hash>
```



Git applies the changes introduced by C1 to `main` and creates a new commit.

Result\:

```
                  C1 → C2 → C3
                 /            feature
A → B ──────────
     \
      C1'
      main
```



Here, `C1'` is a new commit.

Notice that\:

- C1 remains on the feature branch.
- C1' exists on the main branch.
- Both commits represent equivalent changes in this simple example.
- They have different commit hashes because they have different commit identities and parent relationships.

### Important concept

Cherry-picking does not move the original commit from one branch to another.

It creates a new commit on the current branch that applies the selected commit's changes.

---

## 3\. Understanding the basic Cherry-Pick command

**Syntax\:**

```
git cherry-pick <commit-hash>
```



Let's create a practical example.

Suppose your commit history is\:

```
a1b2c3d Initial project
b2c3d4e Add login feature
c3d4e5f Fix authentication bug
d4e5f6a Add payment integration
```



You want to apply the authentication fix to another branch.

First, inspect the history\:

```
git log --oneline
```



Switch to the target branch\:

```
git switch main
```



Cherry-pick the commit\:

```
git cherry-pick c3d4e5f
```



If successful, Git creates a new commit on `main`\.

Inspect\:

```
git log --oneline
```



You should see the new cherry-picked commit at the top.

---

## 4\. Cherry-Picking a commit from another branch

This is the most common use case.

Suppose you have the following branches\:

```
main
feature/authentication
```



Your `feature/authentication` branch contains a commit that fixes an important bug.

You want that fix in `main`\.

### Step 1: Switch to the target branch

```
git switch main
```



### Step 2: Find the commit hash

You can inspect the feature branch\:

```
git log feature/authentication --oneline
```



Example\:

```
e5f6a7b Add authentication validation
d4e5f6a Add login API
c3d4e5f Initial authentication setup
```



### Step 3: Cherry-pick the required commit

```
git cherry-pick e5f6a7b
```



### Step 4: Verify

```
git log --oneline
```



The selected changes should now be part of the current branch.

**Important\:** You must be on the branch where you want the changes to be applied. Cherry-pick applies changes to the current branch.

---

## 5\. Cherry-Picking multiple commits

You can cherry-pick more than one commit.

There are several ways to do this.

### 5.1 Cherry-pick commits individually

```
git cherry-pick <commit-1>
git cherry-pick <commit-2>
git cherry-pick <commit-3>
```



Each successful command normally creates a separate commit.

### 5.2 Cherry-pick a range of commits

Suppose the history is\:

```
A → B → C → D → E
```



You want to cherry-pick C, D, and E.

Use\:

```
git cherry-pick C^..E
```



Here\:

- `C^` refers to the parent of C.
- `..E` selects commits reachable from E but not from C's parent.
- The selected commits are applied in order.

Another example\:

```
git cherry-pick A..D
```



This selects commits reachable from D but not from A.

In a simple linear history, this includes B, C, and D.

**Remember\:** A range `A..D` excludes A and includes D if D is a descendant of A.

### 5.3 Cherry-pick multiple explicit commit hashes

```
git cherry-pick <hash-1> <hash-2> <hash-3>
```



Git attempts to apply them in the specified order.

**Practical recommendation\:** When commits depend on each other, preserve their original chronological order.

---

## 6\. Understanding `git cherry-pick --no-commit`

By default, cherry-pick creates a commit automatically.

But sometimes you want to apply changes without immediately creating a commit.

Use\:

```
git cherry-pick --no-commit <commit-hash>
```



Short form\:

```
git cherry-pick -n <commit-hash>
```



This applies the selected commit's changes to your working tree and staging area without automatically creating a commit.

### Example

You cherry-pick two commits\:

```
git cherry-pick -n <commit-1>
git cherry-pick -n <commit-2>
```



Now inspect\:

```
git status
git diff --staged
```



You can modify the changes and create one combined commit\:

```
git commit -m "Apply selected authentication fixes"
```



### When should you use it?

Use `--no-commit` when\:

- You want to combine multiple cherry-picked changes into one commit.
- You want to inspect the changes before committing.
- You want to make adjustments before recording the result.
- You want to apply selected changes without automatically creating separate commits.

---

## 7\. Understanding Cherry-Pick conflicts

Just like merge and revert, cherry-pick can produce conflicts.

A conflict occurs when Git cannot cleanly apply the selected commit's changes to your current branch.

### Example

Suppose the feature branch contains\:

```
const paymentStatus = "completed";
```



But your current branch contains\:

```
const paymentStatus = "pending";
```



Now you execute\:

```
git cherry-pick <commit-hash>
```



Git may be unable to apply the change automatically.

You may see\:

```
error: could not apply <commit-hash>
hint: After resolving the conflicts, mark them with
hint: git add/rm <pathspec>
```



### How to resolve cherry-pick conflicts

**Step 1: Inspect the conflict**

```
git status
```



**Step 2: Open the conflicting file**

You may see\:

```
<<<<<<< HEAD
const paymentStatus = "pending";
=======
const paymentStatus = "completed";
>>>>>>> <commit-hash>
```



The exact content depends on the conflicting changes.

**Step 3: Resolve the conflict manually**

Choose the correct final implementation.

For example\:

```
const paymentStatus = "completed";
```



This is only an illustrative resolution. In a real application, preserve any valid changes from both sides.

**Step 4: Stage the resolved file**

```
git add app.js
```



**Step 5: Continue cherry-pick**

```
git cherry-pick --continue
```



Git completes the operation and creates the cherry-pick commit.

### If you want to cancel the cherry-pick

Execute\:

```
git cherry-pick --abort
```



This returns the repository to its state before the in-progress cherry-pick began.

### If you want to skip the current commit

```
git cherry-pick --skip
```



This skips the current commit in a multi-commit cherry-pick sequence and proceeds with the remaining commits.

**Important\:** `--skip` discards the changes being applied by the current cherry-pick. Use it only when you intentionally do not want that commit.

---

## 8\. Understanding Cherry-Pick vs Merge vs Rebase

These three commands are important for understanding Git workflows.

Suppose you have\:

```
main:       A → B
                 \
feature:          C → D → E
```



You want to bring feature changes into main.

### Option 1: Merge

```
git switch main
git merge feature
```



Merge integrates the histories of both branches.

Conceptually\:

```
A → B ─────────── M
     \           /
      C → D → E
```



All relevant branch history is preserved.

### Option 2: Rebase

```
git switch feature
git rebase main
```



Rebase reapplies the feature commits on top of the updated main branch.

Conceptually\:

```
A → B → C' → D' → E'
```



The feature commits are recreated with new hashes.

### Option 3: Cherry-Pick

```
git switch main
git cherry-pick <commit-C>
```



Cherry-pick applies only the selected commit.

Conceptually\:

```
A → B → C'
```



### Comparison table

| Feature | Merge | Rebase | Cherry-Pick |
|--------|--------|--------|--------|
| Main purpose | Integrate branch histories | Replay commits onto another base | Apply selected commits |
| Applies entire branch? | Usually | Usually | No |
| Creates new commits? | Sometimes creates a merge commit | Recreates replayed commits | Yes, normally |
| Preserves original selected commits? | Yes | Replayed commits get new hashes | Original commits remain |
| Rewrites branch history? | No | Yes, for rebased commits | Does not rewrite source branch history |
| Best use | Integrating branches | Cleaning up or updating feature history | Selecting individual changes |

**Remember\:**

- Merge: Integrate branches.
- Rebase: Replay commits on a new base.
- Cherry-pick: Select individual commits.

---

## 9\. Cherry-Picking merge commits

Cherry-picking a normal commit is straightforward.

However, cherry-picking a merge commit requires additional information.

A merge commit has multiple parents.

Example\:

```
          C → D
         /     \
A → B →         M
         \     /
          E → F
```



Here, M is a merge commit.

To cherry-pick a merge commit, Git needs to know which parent should be used as the mainline.

Use\:

```
git cherry-pick -m 1 <merge-commit-hash>
```



Or\:

```
git cherry-pick -m 2 <merge-commit-hash>
```



### What does `-m 1` mean?

It tells Git to calculate the merge commit's changes relative to its first parent.

### What does `-m 2` mean?

It tells Git to calculate the changes relative to its second parent.

### How do you identify the parents?

Inspect the merge commit\:

```
git show --no-patch --pretty=raw <merge-commit-hash>
```



You can also inspect\:

```
git log --graph --oneline --decorate --all
```



**Important\:** Cherry-picking a merge commit can apply a large set of changes. Inspect its parents and diff carefully before doing this.

In many cases, cherry-picking the individual non-merge commits is easier to reason about.

---

## 10\. Understanding `git cherry-pick -x`

Git provides the `-x` option.

```
git cherry-pick -x <commit-hash>
```



This adds a reference to the original commit hash in the new commit message.

Example commit message\:

```
Fix authentication validation

(cherry picked from commit a1b2c3d...)
```



### Why is this useful?

Suppose your team has\:

```
main
release/1.0
development
```



A bug fix is committed on `development`, but it must also be applied to `release/1.0`\.

Using\:

```
git cherry-pick -x <commit-hash>
```



makes it easier to identify the original source commit later.

This is particularly useful for maintenance branches and release workflows.

---

## 11\. Understanding `git cherry-pick -e`

The `-e` option allows you to edit the commit message before creating the cherry-pick commit.

```
git cherry-pick -e <commit-hash>
```



Git opens your configured editor with the original commit message.

You can modify the message and save it.

This is useful when\:

- The original message does not make sense in the target branch.
- You want to add context.
- Your team follows a specific commit-message convention.

---

## 12\. Understanding cherry-pick and empty commits

Sometimes a cherry-picked commit does not produce any changes.

For example\:

- The same changes already exist in the target branch.
- The commit's changes were independently implemented.
- The changes were already applied by another commit.

Git may report that the cherry-pick is empty.

You can inspect\:

```
git status
```



If the commit is intentionally unnecessary, skip it\:

```
git cherry-pick --skip
```



If you deliberately need an empty commit for tracking purposes, Git supports\:

```
git commit --allow-empty -m "Record cherry-pick"
```



Do not create empty commits unnecessarily.

---

## 13\. Understanding cherry-pick and remote repositories

Cherry-pick is a local Git operation.

It does not automatically push changes to GitHub or GitLab.

Suppose you cherry-pick a commit\:

```
git switch main
git cherry-pick <commit-hash>
```



The new commit exists locally.

To publish it\:

```
git push origin main
```



If you are working on a feature branch\:

```
git switch -c fix/authentication
git cherry-pick <commit-hash>
git push -u origin fix/authentication
```



You can then create a pull request on GitHub or a merge request on GitLab.

### Important

The original commit does not need to be on the target branch, but it must be available in your local repository.

If it is only on a remote branch, fetch first\:

```
git fetch origin
```



Then inspect\:

```
git log origin/feature/authentication --oneline
```



Cherry-pick the required commit hash\:

```
git cherry-pick <commit-hash>
```



---

## 14\. Real-world scenarios

### Scenario A: Apply a production bug fix

Your team is developing a new version of a Node.js application.

Branches\:

```
main
development
```



A bug is fixed in development\:

```
Fix login token validation
```



But the fix is also needed immediately in production.

Find the commit\:

```
git log development --oneline
```



Switch to the production branch\:

```
git switch main
```



Apply the fix\:

```
git cherry-pick <fix-commit-hash>
```



Push\:

```
git push origin main
```



Now production receives the bug fix without merging all development changes.

### Scenario B: Select one feature from a larger branch

Your Next.js project has\:

```
feature/ecommerce
```



This branch contains\:

- Product listing
- Shopping cart
- Payment integration
- Checkout UI

However, you only need the product listing feature in another branch.

Find the relevant commit\:

```
git log feature/ecommerce --oneline
```



Switch to the target\:

```
git switch feature/catalog
```



Cherry-pick\:

```
git cherry-pick <product-listing-commit>
```



Only the selected commit's changes are applied.

### Scenario C: Apply one bug fix to multiple release branches

Suppose you maintain\:

```
main
release/1.0
release/2.0
```



A bug fix is created on `main`\.

Apply it to both release branches\:

```
git switch release/1.0
git cherry-pick -x <fix-commit-hash>
```



Then\:

```
git switch release/2.0
git cherry-pick -x <fix-commit-hash>
```



The original fix is applied independently to both branches.

The cherry-picked commits have different hashes because their parent commits differ.

---

## 15\. Important Cherry-Pick commands

| Command | Purpose |
|--------|--------|
| `git cherry-pick <hash>` | Apply one commit |
| `git cherry-pick <hash1> <hash2>` | Apply multiple commits |
| `git cherry-pick A..B` | Apply selected commit range |
| `git cherry-pick C^..E` | Include C through E in a linear history |
| `git cherry-pick --no-commit <hash>` | Apply without automatic commit |
| `git cherry-pick -n <hash>` | Short form of no-commit |
| `git cherry-pick --continue` | Continue after conflict resolution |
| `git cherry-pick --abort` | Cancel the in-progress operation |
| `git cherry-pick --skip` | Skip current commit in a sequence |
| `git cherry-pick -x <hash>` | Add original commit reference to message |
| `git cherry-pick -e <hash>` | Edit commit message |
| `git cherry-pick -m 1 <merge-hash>` | Cherry-pick merge using first parent as mainline |
| `git cherry-pick -m 2 <merge-hash>` | Cherry-pick merge using second parent as mainline |

---

## 16\. Practical exercises

Use a separate practice repository.

### Exercise 1: Create a repository

```
mkdir git-cherry-pick-practice
cd git-cherry-pick-practice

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



### Exercise 2: Create a feature branch

```
git switch -c feature/authentication
```



Create `auth.js`\:

```
function login(username, password) {
    return username && password;
}

module.exports = login;
```



Commit\:

```
git add auth.js
git commit -m "Add login functionality"
```



Now create a second commit\:

```
echo "Authentication validation added" >> auth.js

git add auth.js
git commit -m "Add authentication validation"
```



Create another commit\:

```
echo "Token validation added" >> auth.js

git add auth.js
git commit -m "Add token validation"
```



Inspect\:

```
git log --oneline
```



### Exercise 3: Cherry-pick one commit

Switch to main\:

```
git switch main
```



Find the authentication validation commit\:

```
git log feature/authentication --oneline
```



Cherry-pick it\:

```
git cherry-pick <authentication-validation-hash>
```



Inspect\:

```
git log --oneline
```



Verify that the selected changes were applied.

### Exercise 4: Cherry-pick multiple commits

Switch back\:

```
git switch feature/authentication
```



Inspect\:

```
git log --oneline
```



Switch to main\:

```
git switch main
```



Select two commits from the feature branch\:

```
git cherry-pick <commit-1> <commit-2>
```



Observe how Git creates new commits.

### Exercise 5: Cherry-pick without committing

Find another commit\:

```
git log feature/authentication --oneline
```



Execute\:

```
git cherry-pick -n <commit-hash>
```



Inspect\:

```
git status
git diff --staged
```



Create your own commit\:

```
git commit -m "Apply selected authentication changes"
```



### Exercise 6: Practice cherry-pick conflicts

Create two branches that modify the same line in `app.js`\.

On one branch\:

```
const status = "pending";
```



On another branch\:

```
const status = "completed";
```



Commit both changes separately.

Switch to one branch and attempt to cherry-pick the other branch's commit.

Resolve the conflict, then\:

```
git add app.js
git cherry-pick --continue
```



### Exercise 7: Practice `-x`

Find a commit from your feature branch\:

```
git log feature/authentication --oneline
```



Switch to main\:

```
git switch main
```



Cherry-pick with source information\:

```
git cherry-pick -x <commit-hash>
```



Inspect the new commit\:

```
git show --format=fuller HEAD
```



Check the commit message for the original commit reference.

---

## 17\. Git Cherry-Pick interview questions

### Beginner questions

**Q1. What is Git Cherry-Pick?**

Git Cherry-Pick applies the changes introduced by a selected commit to the current branch.

**Q2. Does cherry-pick move the original commit from one branch to another?**

No. It creates a new commit on the target branch.

**Q3. What is the basic cherry-pick command?**

```
git cherry-pick <commit-hash>
```



**Q4. Why would you use cherry-pick instead of merge?**

When you need only selected commits from another branch rather than the entire branch's history.

**Q5. Does cherry-pick automatically push changes to GitHub?**

No. You must push the new commit separately.

### Intermediate questions

**Q6. What is the difference between cherry-pick and merge?**

Merge integrates branch histories. Cherry-pick applies selected commit changes to the current branch.

**Q7. What does `git cherry-pick --no-commit` do?**

It applies changes without automatically creating a commit.

**Q8. How do you resolve a cherry-pick conflict?**

Resolve the conflicting files, stage them, and execute\:

```
git cherry-pick --continue
```



**Q9. How do you cancel a cherry-pick operation?**

```
git cherry-pick --abort
```



**Q10. What does `git cherry-pick -x` do?**

It adds the original commit hash to the new commit message.

### Advanced questions

**Q11. Why does a cherry-picked commit have a different hash?**

Because it is a new commit with a different parent relationship and potentially different metadata.

**Q12. Can you cherry-pick multiple commits?**

Yes\:

```
git cherry-pick <hash1> <hash2> <hash3>
```



**Q13. What is the purpose of `-m` when cherry-picking a merge commit?**

It specifies the mainline parent used to calculate the changes introduced by the merge.

**Q14. Can cherry-pick cause conflicts?**

Yes. If the selected changes conflict with the current branch, manual resolution is necessary.

**Q15. What is the difference between `git cherry-pick --skip` and `git cherry-pick --abort`?**

- `--skip` skips the current commit in a sequence.
- `--abort` cancels the entire in-progress cherry-pick operation.

**Q16. Can the same commit be cherry-picked into multiple branches?**

Yes. Each target branch receives its own new commit.

**Q17. Does cherry-pick preserve the original commit's hash?**

No. The new commit has its own hash.

---

## 18\. Interactive knowledge check

Test your understanding of Git Cherry-Pick.

**Git Cherry-Pick Quiz** (/ answered)

[Check my answers]

---

## 19\. Phase 18 final revision

| Concept | What you should remember |
|--------|--------|
| Cherry-Pick | Applies selected commit changes |
| New commit | Created by default |
| Original commit | Remains on its original branch |
| `git cherry-pick <hash>` | Applies one commit |
| `git cherry-pick A..B` | Applies a commit range |
| `--no-commit` | Applies changes without automatic commit |
| `--continue` | Continues after conflict resolution |
| `--abort` | Cancels the operation |
| `--skip` | Skips the current commit in a sequence |
| `-x` | Records the original commit reference |
| `-m` | Selects the mainline parent for a merge commit |

### The five most important commands

```
# Apply one commit
git cherry-pick <commit-hash>

# Apply without automatically committing
git cherry-pick -n <commit-hash>

# Continue after resolving conflicts
git cherry-pick --continue

# Cancel the operation
git cherry-pick --abort

# Preserve original commit reference in message
git cherry-pick -x <commit-hash>
```



**Final takeaway\:**

Use cherry-pick when you need a specific change from another branch without integrating the entire branch.

---

## Next phase: Phase 19 — Understanding Remote Repositories

(Phase 19) **Understanding Remote Repositories**

In the next phase, we will cover\:

1. What is a remote repository?
2. Local repository vs remote repository.
3. Why remote repositories are needed.
4. Understanding GitHub and GitLab as remote hosting platforms.
5. What is `origin`?
6. Understanding remote URLs.
7. Adding a remote repository.
8. Listing remote repositories.
9. Inspecting remote details.
10. Changing remote URLs.
11. Removing remote repositories.
12. Understanding local branches and remote-tracking branches.
13. Real-world full-stack development workflows.

**When you're ready, say: "OK, Continue to Phase 19 — Understanding Remote Repositories."**