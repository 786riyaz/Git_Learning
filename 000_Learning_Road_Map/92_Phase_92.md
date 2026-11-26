# Phase 92: Branching and Merging Mastery (Complete Guide)

In Phase 91, we covered more than 170 Git commands.

Now we will focus specifically on **Git Branching and Merging**, two of the most important concepts in professional software development.

Branching allows multiple developers to work on different features independently, while merging integrates their changes into a shared codebase.

By the end of this phase, you should understand how professional development teams manage branches, integrate changes, resolve conflicts, and maintain clean Git history.

## Topics Covered

1. Understanding Git Branch Internals.
2. HEAD and Branch References.
3. Branch Creation and Management.
4. Tracking Branches.
5. Upstream Branches.
6. Fast-Forward Merge.
7. Three-Way Merge.
8. Squash Merge.
9. Merge Conflicts.
10. Rebase vs Merge.
11. Advanced Branching Strategies.
12. Git Flow.
13. Trunk-Based Development.
14. Real-World Team Workflows.
15. Branching and Merging Practical Exercises.

---

# Section 1: Understanding Git Branch Internals

## Q1. What is a Git Branch?

A Git branch is a movable reference pointing to a commit.

It allows developers to work on different features, bug fixes, or releases independently.

Example:

```text
A ---- B ---- C
             ^
            main
```

Here:

- A, B, and C are commits.
- `main` points to commit C.

When you create another branch:

```bash
git branch feature/login
```

The history becomes:

```text
A ---- B ---- C
             ^
            main
             ^
        feature/login
```

Both branches initially point to the same commit.

When you commit on `feature/login`, only that branch reference moves forward.

```text
A ---- B ---- C ---- D
             ^       ^
            main    feature/login
```

Now:

- `main` points to C.
- `feature/login` points to D.

**Important:** A branch is not a separate copy of your entire project. It is essentially a lightweight reference to a commit.

---

## Q2. How does Git internally store branches?

Git stores branch references in its reference system.

Traditionally, loose branch references are stored under:

```text
.git/refs/heads/
```

Example:

```text
.git/
│
└── refs/
    │
    └── heads/
        ├── main
        ├── develop
        └── feature/
            ├── login
            └── payment
```

Each branch reference identifies a commit.

For example, `.git/refs/heads/main` might contain:

```text
a123456789abcdef...
```

This is the commit hash.

**Important:** Git may also store references in the `packed-refs` file rather than as individual loose files. The internal storage format is an implementation detail.

---

## Q3. Why are Git Branches Lightweight?

Git branches are lightweight because creating a branch generally creates only a reference to an existing commit.

Command:

```bash
git branch feature/dashboard
```

Git does not copy all project files or duplicate the complete commit history.

This makes branch creation very fast.

### Comparison

| Traditional Copy-Based Approach | Git Branch |
|---|---|
| May copy project files | Creates a reference |
| Can consume additional disk space | Very little additional storage |
| Switching may require copying files | Git updates the working tree |
| Managing parallel work can be cumbersome | Designed for parallel development |

---

# Section 2: HEAD and Branch References

## Q4. What is HEAD in Git?

HEAD identifies the current checkout.

When you are working on the `main` branch, HEAD normally points symbolically to `main`.

```text
HEAD
 |
 v
main
 |
 v
Commit C
```

Inspect HEAD:

```bash
cat .git/HEAD
```

Example output:

```text
ref: refs/heads/main
```

Check the current branch:

```bash
git branch --show-current
```

---

## Q5. What happens to HEAD when you switch branches?

Suppose your repository contains:

```text
A ---- B ---- C main
       \
        D ---- E feature/login
```

You execute:

```bash
git switch feature/login
```

Now HEAD points to `feature/login`.

```text
HEAD
 |
 v
feature/login
 |
 v
Commit E
```

Your working directory is updated to reflect the selected branch.

---

## Q6. What is Detached HEAD?

Detached HEAD means HEAD points directly to a commit instead of pointing symbolically to a branch.

Example:

```bash
git switch --detach a123456
```

Now:

```text
HEAD
 |
 v
Commit A
```

You can inspect or test the repository at that commit.

However, if you create commits and switch away without creating a branch, those commits may eventually become unreachable.

To preserve work:

```bash
git switch -c recovery-branch
```

---

## Q7. What is the difference between HEAD, Branch, and Commit?

| Term | Meaning |
|---|---|
| Commit | Represents a project snapshot and metadata |
| Branch | Movable reference pointing to a commit |
| HEAD | Identifies the current checkout |

Example:

```text
HEAD
 |
 v
main
 |
 v
Commit C
```

---

# Section 3: Branch Creation and Management

## Q8. How do you create a branch?

```bash
git branch feature/login
```

This creates the branch but does not switch to it.

To create and switch simultaneously:

```bash
git switch -c feature/login
```

Older alternative:

```bash
git checkout -b feature/login
```

---

## Q9. How do you rename a branch?

Rename the current branch:

```bash
git branch -m feature/authentication
```

Rename another branch:

```bash
git branch -m old-name new-name
```

---

## Q10. How do you delete a branch?

Delete a merged branch:

```bash
git branch -d feature/login
```

Force-delete a branch:

```bash
git branch -D feature/login
```

Remote branch deletion:

```bash
git push origin --delete feature/login
```

**Best Practice:** Delete feature branches after their work has been integrated, unless your team has a reason to keep them.

---

## Q11. What is the difference between Local and Remote Branches?

A local branch is a branch reference in your local repository.

A remote-tracking branch is your local record of the state of a branch on a remote repository.

Example:

```text
Local Branches:
main
feature/login

Remote-Tracking Branches:
origin/main
origin/feature/login
```

Commands:

```bash
git branch
```

```bash
git branch -r
```

```bash
git branch -a
```

**Important:** `origin/main` is not a live connection to the remote. It represents the last fetched state.

---

# Section 4: Tracking Branches and Upstream Branches

## Q12. What is a Tracking Branch?

A tracking branch is a local branch configured to track another branch, commonly a remote-tracking branch.

Example:

```text
Local:
feature/login

Upstream:
origin/feature/login
```

The relationship allows Git to determine which remote branch should be used for operations such as pull and push when no explicit branch is provided.

---

## Q13. What is an Upstream Branch?

An upstream branch is the branch that a local branch tracks.

For example:

```bash
git branch --set-upstream-to=origin/main main
```

This configures local `main` to track `origin/main`.

To see tracking information:

```bash
git branch -vv
```

Example:

```text
* main           abc123 [origin/main] Initial commit
  feature/login  def456 [origin/feature/login] Add login
```

---

## Q14. How do you create a local branch that tracks a remote branch?

```bash
git switch --track origin/feature/login
```

Or explicitly:

```bash
git switch -c feature/login --track origin/feature/login
```

Git creates the local branch and configures its upstream.

---

## Q15. What is the difference between `origin/main` and `upstream/main`?

These are remote-tracking branch references associated with different remote names.

Example:

```text
origin/main
upstream/main
```

Common open-source setup:

- `origin`: Your fork.
- `upstream`: Original project repository.

Example:

```bash
git remote add upstream https://github.com/original/project.git
```

Fetch original repository changes:

```bash
git fetch upstream
```

Update your local main branch:

```bash
git switch main
git merge upstream/main
```

Alternatively, use rebase if that is your team's preferred workflow and the branch history is suitable.

---

# Section 5: Fast-Forward Merge

## Q16. What is Fast-Forward Merge?

A Fast-Forward Merge happens when the current branch is an ancestor of the branch being merged.

Git can simply move the current branch reference forward.

### Example

Before:

```text
A ---- B ---- C main
              \
               D ---- E feature
```

Actually, for a fast-forward merge, `main` must point to an ancestor of `feature`.

The graph can be represented as:

```text
A ---- B ---- C ---- D ---- E
             ^             ^
            main          feature
```

Now:

```bash
git switch main
git merge feature
```

Result:

```text
A ---- B ---- C ---- D ---- E
                            ^
                           main
```

No merge commit is required.

---

## Q17. When does Fast-Forward Merge happen?

A fast-forward merge is possible when:

1. The destination branch has not moved ahead independently.
2. The destination branch is an ancestor of the source branch.
3. No divergent history requires a merge commit.

Check whether a fast-forward-only merge is possible:

```bash
git merge --ff-only feature
```

If it is not possible, Git refuses to merge.

---

## Q18. What is `--no-ff`?

The `--no-ff` option prevents fast-forward merging and creates a merge commit.

```bash
git merge --no-ff feature
```

Example:

Before:

```text
A ---- B ---- C ---- D
             ^      ^
            main   feature
```

After:

```text
A ---- B ---- C -------- M
             \          /
              D --------
```

This preserves an explicit record of branch integration.

**When to use it:**

- When the team wants merge commits to represent feature integration.
- When branch-level history is important.
- When using a workflow that preserves feature-branch boundaries.

---

# Section 6: Three-Way Merge

## Q19. What is Three-Way Merge?

A Three-Way Merge combines changes using three versions:

1. Common ancestor.
2. Current branch.
3. Incoming branch.

Example:

```text
          A
          |
          B
         / \
        C   D
        |   |
        E   F
```

Suppose:

- E contains changes from the current branch.
- F contains changes from the incoming branch.
- B is their common ancestor.

Git compares E and F against B.

It uses these comparisons to determine how to combine the changes.

If changes are compatible, Git combines them.

If changes conflict, Git asks you to resolve them.

---

## Q20. When does a Three-Way Merge happen?

A three-way merge occurs when branches have diverged and the destination branch is not simply an ancestor of the source branch.

Example:

```text
A ---- B ---- C main
       \
        D ---- E feature
```

Run:

```bash
git switch main
git merge feature
```

Result:

```text
A ---- B ---- C ------ M
       \              /
        D ---- E ----
```

M is a merge commit with two parents.

---

## Q21. What is a Merge Commit?

A merge commit is a commit that combines two or more lines of development.

A normal two-branch merge commit generally has two parents.

Inspect it:

```bash
git show --no-patch --pretty=raw HEAD
```

You can identify the parent commit hashes.

---

# Section 7: Squash Merge

## Q22. What is Squash Merge?

A Squash Merge combines changes from a branch into one staged change set without preserving the branch's individual commits as part of a normal merge history.

Example:

Before:

```text
main:
A ---- B

feature:
       \
        C ---- D ---- E
```

Run:

```bash
git switch main
git merge --squash feature
git commit -m "Add authentication"
```

Result:

```text
A ---- B ---- S
```

S contains the combined changes.

The original commits C, D, and E are not connected to S through a merge commit.

---

## Q23. What are the advantages of Squash Merge?

Advantages:

1. Cleaner main branch history.
2. One commit per feature.
3. Easier high-level history review.
4. Reduces noisy intermediate commits.
5. Simplifies release notes in some workflows.

Disadvantages:

1. Individual feature commits are not preserved in the destination branch's ancestry.
2. Some debugging information may be less accessible from the main branch history.
3. Repeated integration of the same branch can require additional care.

---

# Section 8: Merge Conflicts

## Q24. What is a Merge Conflict?

A merge conflict occurs when Git cannot automatically combine changes.

Example:

`main` contains:

```javascript
const tax = 5;
```

`feature/tax` contains:

```javascript
const tax = 10;
```

Both branches changed the same line differently.

Git cannot determine which version is correct.

---

## Q25. How do you resolve a Merge Conflict?

First, start the merge:

```bash
git switch main
git merge feature/tax
```

Check status:

```bash
git status
```

Open the conflicting file.

You may see:

```javascript
<<<<<<< HEAD
const tax = 5;
=======
const tax = 10;
>>>>>>> feature/tax
```

Interpretation:

- `<<<<<<< HEAD`: Current branch version begins.
- `=======`: Separates the versions.
- `>>>>>>> feature/tax`: Incoming branch version ends.

Edit the file to the intended result:

```javascript
const tax = 10;
```

Stage the resolved file:

```bash
git add app.js
```

Complete the merge:

```bash
git merge --continue
```

Alternatively, create the merge commit using `git commit` if required.

---

## Q26. How do you abort a Merge Conflict?

```bash
git merge --abort
```

This attempts to restore the state from before the merge began.

If you have uncommitted work, protect it before starting complicated merge operations.

---

## Q27. What are the different types of Merge Conflicts?

Common conflict categories include:

| Conflict Type | Explanation |
|---|---|
| Content conflict | Both branches modify the same lines differently |
| Add/Add conflict | Both branches independently add a file with the same path |
| Modify/Delete conflict | One branch modifies a file while the other deletes it |
| Rename/Delete conflict | One branch renames a file while the other deletes it |
| Rename/Rename conflict | Both branches rename the same file differently |
| Directory/File conflict | One branch uses a path as a file while another uses it as a directory |

---

## Q28. How do you inspect conflict versions?

Git stores unmerged file versions in its Index.

The stages are:

| Stage | Meaning |
|---|---|
| 1 | Common ancestor |
| 2 | Current branch (ours) |
| 3 | Incoming branch (theirs) |

Inspect them:

```bash
git ls-files -u
```

Show the base version:

```bash
git show :1:app.js
```

Show the current branch version:

```bash
git show :2:app.js
```

Show the incoming branch version:

```bash
git show :3:app.js
```

This is especially useful for complicated conflicts.

---

# Section 9: Rebase vs Merge

## Q29. What is Git Rebase?

Rebase replays commits from one branch onto another base.

Example:

Before:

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

After:

```text
A ---- B ---- C main
              \
               D' ---- E' feature
```

The commits are replayed, producing new commit identities.

---

## Q30. What is the difference between Merge and Rebase?

| Merge | Rebase |
|---|---|
| Combines branch histories | Replays commits onto another base |
| Can create a merge commit | Usually creates a linear history |
| Preserves existing commit identities | Creates new commit identities for replayed commits |
| Useful for integrating shared branches | Useful for updating private feature branches |
| Does not normally rewrite existing branch commits | Rewrites the replayed branch history |

### Merge Example

```bash
git switch main
git merge feature
```

### Rebase Example

```bash
git switch feature
git rebase main
```

**Best Practice:** Avoid rebasing shared branches without coordination.

---

## Q31. When should you use Merge?

Use merge when:

- You want to preserve branch integration history.
- You work on shared branches.
- You want an explicit merge commit.
- You want to integrate a completed feature branch.
- Your team follows a merge-based workflow.

## Q32. When should you use Rebase?

Use rebase when:

- You want a linear history.
- You are updating your private feature branch.
- You want to clean up commits before a Pull Request.
- Your team follows a rebase-based workflow.

---

# Section 10: Advanced Branching Strategies

Branching strategies define how developers create, integrate, and release branches.

Let's study the most common approaches.

## Q33. What is Git Flow?

Git Flow is a branching model that uses separate long-running branches and temporary supporting branches.

Common branches:

```text
main
develop
feature/*
release/*
hotfix/*
```

### Main Branch

Contains production-ready code.

### Develop Branch

Contains integrated development changes for the next release.

### Feature Branch

Used for implementing individual features.

Example:

```text
feature/login
feature/payment
feature/dashboard
```

### Release Branch

Used for stabilizing a planned release.

Example:

```text
release/1.0.0
```

### Hotfix Branch

Used to fix urgent production issues.

Example:

```text
hotfix/payment-error
```

### Git Flow Diagram

```text
                    feature/login
                   /
main -------------+----------------
                   \
                    develop
                       |
                       |
                  release/1.0
                       |
                       v
                      main
                       |
                       v
                 hotfix/critical
                       |
                       v
                      main
```

### Advantages

- Clear release management.
- Separate production and development work.
- Useful for scheduled releases.
- Dedicated hotfix workflow.

### Disadvantages

- More branches to manage.
- More integration complexity.
- Can slow continuous delivery.
- Requires disciplined branch maintenance.

---

## Q34. What is GitHub Flow?

GitHub Flow is a lightweight branching workflow centered on the main branch.

Typical process:

1. Start from main.
2. Create a feature branch.
3. Make changes.
4. Push the branch.
5. Create a Pull Request.
6. Review and test.
7. Merge into main.
8. Deploy when appropriate.

Diagram:

```text
main
 |
 |
Create Feature Branch
 |
 v
feature/login
 |
 |
Commit Changes
 |
 |
Create Pull Request
 |
 |
Review and Test
 |
 |
Merge into main
 |
 v
Deploy
```

### Advantages

- Simple workflow.
- Frequent integration.
- Supports continuous delivery.
- Less branch-management overhead.

### Disadvantages

- Requires reliable CI/CD.
- Requires strong review practices.
- Not always sufficient by itself for complex release-management requirements.

---

## Q35. What is Trunk-Based Development?

Trunk-Based Development is a development approach where developers integrate small changes into a shared mainline, often called the trunk.

Developers may work directly on the trunk or use very short-lived feature branches.

### Workflow

```text
             Developer A
                  |
                  v
              Small Change
                  |
                  v
                 Trunk
                  ^
                  |
              Small Change
                  ^
                  |
             Developer B
```

### Key Principles

- Small, frequent commits.
- Short-lived branches.
- Frequent integration.
- Automated tests.
- Continuous feedback.
- Feature flags for incomplete functionality.

### Advantages

- Reduces long-running branch divergence.
- Encourages continuous integration.
- Makes integration problems visible earlier.
- Supports frequent releases.

### Disadvantages

- Requires strong automated testing.
- Requires disciplined development practices.
- Incomplete features need appropriate isolation.

---

## Q36. Compare Git Flow, GitHub Flow, and Trunk-Based Development.

| Feature | Git Flow | GitHub Flow | Trunk-Based Development |
|---|---|---|---|
| Main branches | Multiple | Usually one primary branch | Shared trunk |
| Feature branches | Usually longer-lived | Usually short-lived | None or very short-lived |
| Release management | Explicit release branches | Often simpler | Usually supported through automation and release practices |
| Integration frequency | Can be less frequent | Frequent | Very frequent |
| Complexity | Higher | Lower | Low branching complexity, high discipline |
| Best suited for | Structured release cycles | Web applications and continuous delivery | Teams practicing continuous integration |

**Important:** These are workflow models, not strict Git features. Teams often adapt or combine them.

---

# Section 11: Real-World Team Workflows

## Q37. How do multiple developers work on the same project using Git branches?

Suppose three developers work on an Expense Tracker.

```text
Developer A → Authentication
Developer B → Expense Management
Developer C → Dashboard
```

They create separate branches:

```text
feature/authentication
feature/expense-management
feature/dashboard
```

### Workflow

**Step 1: Clone the Repository**

```bash
git clone REPOSITORY_URL
cd expense-tracker
```

**Step 2: Create a Feature Branch**

```bash
git switch -c feature/authentication
```

**Step 3: Implement Changes**

```bash
git add .
git commit -m "feat: add authentication"
```

**Step 4: Push Branch**

```bash
git push -u origin feature/authentication
```

**Step 5: Create Pull Request**

```text
feature/authentication → main
```

**Step 6: Review**

Another developer reviews the implementation.

**Step 7: Merge**

After required reviews and checks, the feature is merged into main.

**Step 8: Update Local Main**

```bash
git switch main
git pull origin main
```

---

## Q38. How do you update your feature branch with the latest main changes?

There are two common approaches.

### Approach 1: Merge

```bash
git switch feature/login
git fetch origin
git merge origin/main
```

This integrates the latest main changes into your feature branch.

### Approach 2: Rebase

```bash
git switch feature/login
git fetch origin
git rebase origin/main
```

This replays your feature commits on top of the latest main.

Choose the approach according to your team's workflow.

---

## Q39. What happens if two developers modify the same file?

Git does not automatically create a conflict merely because two developers modify the same file.

A conflict depends on the overlapping changes.

### Example

Developer A changes:

```javascript
const tax = 5;
```

To:

```javascript
const tax = 10;
```

Developer B changes the same original line to:

```javascript
const tax = 15;
```

When Git attempts to combine the changes, it may produce a conflict.

The team must determine the correct result.

---

## Q40. How do you prevent frequent merge conflicts?

**Answer:**

Good practices include:

1. Keep feature branches short-lived.
2. Integrate changes frequently.
3. Communicate file ownership.
4. Divide work into smaller modules.
5. Avoid unnecessary shared-file changes.
6. Keep main updated.
7. Use automated tests.
8. Review Pull Requests frequently.
9. Avoid long-running unmerged branches.
10. Establish consistent code formatting.

---

# Section 12: Advanced Branching Commands

Here are some additional commands worth mastering.

## 41. Create a Branch From a Specific Branch

```bash
git switch -c feature/payment main
```

## 42. Create a Branch From a Specific Commit

```bash
git branch recovery a123456
```

## 43. List Branches Merged Into Current Branch

```bash
git branch --merged
```

## 44. List Branches Not Merged Into Current Branch

```bash
git branch --no-merged
```

## 45. Delete All Local Branches Already Merged Into Main

First inspect:

```bash
git branch --merged main
```

Then delete individual branches after reviewing them:

```bash
git branch -d feature/login
```

Avoid blindly deleting all branches with a single command.

## 46. Compare Branches

```bash
git diff main feature/login
```

## 47. Compare Commits Between Branches

```bash
git log main..feature/login --oneline
```

## 48. Show Commits Unique to Either Branch

```bash
git log --left-right --oneline main...feature/login
```

## 49. Show the Common Ancestor

```bash
git merge-base main feature/login
```

## 50. Preview a Merge Without Committing

```bash
git merge --no-commit --no-ff feature/login
```

Inspect the resulting changes:

```bash
git status
git diff --staged
```

Then either commit or abort:

```bash
git merge --abort
```

---

# Section 13: Practical Branching and Merging Project

Now let's build a complete branching workflow.

We will simulate a team developing an Expense Tracker.

## Initial Repository

```text
expense-tracker/
│
├── frontend/
│   ├── app.js
│   └── dashboard.js
│
├── backend/
│   ├── server.js
│   └── expense.js
│
├── package.json
└── README.md
```

## Step 1: Create Main Branch

```bash
git init -b main
```

Create initial files and commit:

```bash
git add .
git commit -m "Initial project setup"
```

## Step 2: Create Authentication Branch

```bash
git switch -c feature/authentication
```

Implement authentication.

```bash
git add .
git commit -m "feat: add authentication"
```

## Step 3: Create Expense Management Branch

Return to main:

```bash
git switch main
```

Create branch:

```bash
git switch -c feature/expense-management
```

Implement expense management.

```bash
git add .
git commit -m "feat: add expense management"
```

## Step 4: Create Dashboard Branch

```bash
git switch main
git switch -c feature/dashboard
```

Implement dashboard.

```bash
git add .
git commit -m "feat: add dashboard"
```

## Step 5: Merge Authentication

```bash
git switch main
git merge --no-ff feature/authentication
```

## Step 6: Merge Expense Management

```bash
git merge --no-ff feature/expense-management
```

## Step 7: Merge Dashboard

```bash
git merge --no-ff feature/dashboard
```

## Step 8: Inspect History

```bash
git log --oneline --graph --all --decorate
```

Your repository now contains multiple integrated feature branches.

---

# Section 14: Important Branching Interview Questions

### Q41. Can two branches point to the same commit?

Yes.

When a branch is created from the current branch, both initially point to the same commit.

### Q42. Does creating a branch copy all files?

No.

Git creates a reference to an existing commit. Switching branches updates the working directory when necessary.

### Q43. Can you merge a branch into itself?

Git does not create a meaningful merge when the current branch is merged with itself. It will generally report that there is nothing to merge.

### Q44. Can you delete the branch you are currently using?

Git does not normally allow you to delete the currently checked-out branch.

Switch to another branch first.

### Q45. Can a merge create multiple parents?

Yes.

A merge commit can have multiple parents.

An ordinary two-branch merge commit has two parents. Octopus merges can have more than two.

### Q46. Does rebase preserve commit hashes?

No.

Replayed commits normally receive new hashes because their parent references and potentially other commit metadata change.

### Q47. What happens when you delete a branch?

The branch reference is removed.

The commits are not immediately deleted just because the branch reference is deleted.

They may remain reachable through other references or temporarily recoverable through reflogs and the object database.

### Q48. What is the difference between `git merge --ff-only` and `git merge --no-ff`?

- `--ff-only`: Merge only if a fast-forward is possible.
- `--no-ff`: Prevent fast-forward and create a merge commit.

### Q49. What is the difference between Git Flow and Trunk-Based Development?

Git Flow uses several long-running branch types, while Trunk-Based Development emphasizes frequent integration into a shared mainline.

### Q50. Which branching strategy is best?

There is no universally best strategy.

It depends on:

- Team size.
- Release frequency.
- Deployment model.
- Testing maturity.
- Branch protection.
- Production stability requirements.

---

# Section 15: Practical Knowledge Assessment

Try these tasks yourself.

### Part A: Branch Fundamentals

1. What is a Git branch internally?
2. Why are branches lightweight?
3. What is HEAD?
4. What is a Detached HEAD?
5. What happens when you switch branches?
6. How do you rename a branch?
7. How do you delete a local branch?
8. How do you delete a remote branch?
9. What is a remote-tracking branch?
10. What is an upstream branch?

### Part B: Merge Concepts

11. What is a Fast-Forward Merge?
12. What is a Three-Way Merge?
13. What is a Squash Merge?
14. What is a Merge Commit?
15. What does `--no-ff` do?
16. What does `--ff-only` do?
17. What is a common ancestor?
18. How does Git identify a common ancestor?
19. What are merge conflict stages?
20. How do you abort a merge?

### Part C: Rebase

21. What is Git Rebase?
22. What is the difference between Rebase and Merge?
23. Why does rebase create new commit hashes?
24. When should you use rebase?
25. When should you use merge?
26. What is interactive rebase?
27. Why should you avoid rebasing shared branches?
28. How do you continue a rebase after resolving conflicts?

### Part D: Branching Strategies

29. What is Git Flow?
30. What is GitHub Flow?
31. What is Trunk-Based Development?
32. What is a feature branch?
33. What is a release branch?
34. What is a hotfix branch?
35. Which strategy is suitable for continuous deployment?

### Part E: Practical Scenarios

36. Two developers modified the same line. How do you resolve the conflict?
37. Your feature branch is behind main. How do you update it?
38. You accidentally committed on the wrong branch. How do you recover?
39. You need to work on a production hotfix without interrupting your feature development. What would you do?
40. How would you design a branching workflow for a team of five developers?

---

# Phase 92: Final Revision

| Concept | Key Point |
|---|---|
| Branch | Movable reference to a commit |
| HEAD | Identifies current checkout |
| Tracking Branch | Local branch configured to track another branch |
| Upstream | Branch tracked by a local branch |
| Fast-Forward | Moves branch pointer forward |
| Three-Way Merge | Combines changes using a common ancestor |
| Merge Commit | Records integration of multiple histories |
| Squash Merge | Combines changes into one staged change set |
| Merge Conflict | Git cannot automatically combine changes |
| Rebase | Replays commits onto another base |
| Git Flow | Structured branching model |
| GitHub Flow | Lightweight Pull Request-based workflow |
| Trunk-Based Development | Frequent integration into a shared mainline |

---

# Phase 92 Completed

You have now studied Git branching and merging from internal branch references to professional team workflows.

You should understand when to use:

- Feature branches.
- Release branches.
- Hotfix branches.
- Fast-forward merges.
- Three-way merges.
- Squash merges.
- Rebase.
- Git Flow.
- GitHub Flow.
- Trunk-Based Development.

## Next: Phase 93 – GitHub Mastery

We will cover:

1. GitHub Repository Administration.
2. Advanced GitHub Collaboration.
3. Pull Request Management.
4. Branch Rulesets and Protection.
5. GitHub Actions Mastery.
6. GitHub Environments and Deployments.
7. GitHub API Mastery.
8. GitHub Apps and Webhooks.
9. GitHub Security.
10. GitHub CLI.
11. Open-Source Contribution.
12. Professional GitHub Workflows.
13. Real-World GitHub Project.