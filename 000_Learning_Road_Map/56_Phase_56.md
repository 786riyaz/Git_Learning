# Phase 56: Git Worktree – Complete Learning Guide

## 1. What Is Git Worktree?

**Git Worktree allows you to have multiple working directories connected to a single Git repository.**

Normally, when you work with Git, you have one working directory and switch between branches using:

```bash
git switch main
```

```bash
git switch feature/login
```

Every time you switch branches, Git updates the files in your working directory to match the selected branch.

But what if you want to work on two branches simultaneously?

For example:
- You are developing a new feature on `feature/dashboard`.
- Suddenly, a production bug appears on `main`.
- You need to fix the production bug without disturbing your ongoing feature work.

This is where **Git Worktree** becomes useful.

Instead of switching branches repeatedly, you can create another working directory for the production fix.

### Simple Definition

Git Worktree allows you to check out multiple branches of the same repository into separate working directories while sharing the same underlying Git repository.

---

## 2. Why Do We Need Git Worktree?

Consider that you are developing an Expense Tracker application.

Your project has these branches:

```text
main
feature/login
feature/dashboard
bugfix/payment
```

You are currently working on:

```text
feature/dashboard
```

Suddenly, your team reports a critical bug in the payment functionality.

You need to switch to:

```text
bugfix/payment
```

Normally, you would do:

```bash
git stash

git switch bugfix/payment
```

After fixing the bug, you would return to your previous branch:

```bash
git switch feature/dashboard

git stash pop
```

This workflow works, but it has some disadvantages:

- You must stash unfinished work.
- You must remember to restore your changes.
- Switching branches can be inconvenient.
- You cannot conveniently run both branch versions simultaneously in one working directory.

Git Worktree provides a better approach.

You can create separate directories:

```text
expense-tracker/
│
├── main project directory
│
└── feature-dashboard/     (feature/dashboard)
│
└── bugfix-payment/        (bugfix/payment)
```

Now you can work on both branches simultaneously.

---

# 3. Understanding Git Worktree Architecture

Let's understand how Git Worktree works internally.

Suppose you have a repository:

```text
expense-tracker/
│
├── .git/
│
├── app.js
├── package.json
└── src/
```

This is your primary working directory.

Now you create another worktree:

```bash
git worktree add ../expense-dashboard feature/dashboard
```

Your directory structure becomes:

```text
projects/
│
├── expense-tracker/
│   │
│   ├── .git/
│   ├── app.js
│   ├── package.json
│   └── src/
│
└── expense-dashboard/
    │
    ├── app.js
    ├── package.json
    └── src/
```

Both directories belong to the same Git repository.

### Important Concept

Git Worktree shares the repository's Git object database and most repository metadata.

It does not create a completely independent clone of the entire Git history.

Each worktree has its own:

- Working directory.
- Checked-out branch or detached HEAD.
- Index (staging area).
- Worktree-specific Git metadata.

The repository's commits, trees, blobs, and common references are shared.

### Architecture Diagram

```text
                 Git Repository
                       |
             Shared Git Object Database
                       |
             Shared Repository Metadata
                       |
              ---------------------
              |                   |
        Main Worktree       Linked Worktree
              |                   |
          Branch main       feature/dashboard
              |                   |
         Working Files       Working Files
              |                   |
          Own Index           Own Index
```

---

# 4. Git Worktree vs Git Clone

Both Git Worktree and Git Clone allow you to have multiple working directories, but their architectures are different.

| Feature | Git Worktree | Git Clone |
|---|---|---|
| Creates another working directory | Yes | Yes |
| Shares Git object database | Yes | No, normally |
| Shares repository history | Yes, through shared storage | Initially copies available history |
| Independent repository | No, linked to the original repository | Yes |
| Separate working directory | Yes | Yes |
| Separate staging area | Yes | Yes |
| Can work on different branches simultaneously | Yes | Yes |
| Independent remote configuration | Shared repository configuration, subject to worktree-specific config | Yes |
| Storage requirements | Generally lower | Generally higher |
| Independent repository operations | Limited by shared repository structure | Yes |

### When Should You Use Git Worktree?

Use Git Worktree when:

- You want to work on multiple branches simultaneously.
- You need to fix a production bug while developing another feature.
- You want to compare two branch versions.
- You want to run different branches in separate directories.
- You want to avoid repeatedly switching branches.

### When Should You Use Git Clone?

Use Git Clone when:

- You need a completely independent repository.
- You want separate remote configurations and repository settings.
- You want to work independently from another developer.
- You need an independent repository copy for backup or experimentation.

---

# 5. Basic Git Worktree Commands

Let's learn the important commands.

| Command | Purpose |
|---|---|
| `git worktree add` | Create another working directory |
| `git worktree list` | List all worktrees |
| `git worktree remove` | Remove a linked worktree |
| `git worktree prune` | Remove stale worktree metadata |
| `git worktree lock` | Lock a worktree |
| `git worktree unlock` | Unlock a worktree |
| `git worktree move` | Move a worktree |
| `git worktree repair` | Repair worktree administrative links |
| `git worktree add --detach` | Create a worktree without checking out a branch |

Now let's understand these commands practically.

---

# 6. Git Worktree Add

This command creates a new working directory.

### Syntax

```bash
git worktree add <path> <branch>
```

Example:

```bash
git worktree add ../feature-dashboard feature/dashboard
```

This creates a directory named:

```text
feature-dashboard/
```

The directory checks out the branch:

```text
feature/dashboard
```

### Important Requirement

The branch must already exist.

For example:

```bash
git branch feature/dashboard
```

Then:

```bash
git worktree add ../feature-dashboard feature/dashboard
```

### What If the Branch Does Not Exist?

You can create a new branch and worktree together.

Use:

```bash
git worktree add -b feature/dashboard ../feature-dashboard
```

Here:

- `-b` creates a new branch.
- `feature/dashboard` is the branch name.
- `../feature-dashboard` is the new directory.

Git creates the branch and checks it out in the new worktree.

### Alternative: Create from a Starting Point

```bash
git worktree add -b feature/dashboard ../feature-dashboard main
```

This creates `feature/dashboard` starting from `main`.

---

# 7. Git Worktree Practical Example

Let's create a complete example using an Expense Tracker project.

### Step 1: Create a Repository

```bash
mkdir expense-tracker

cd expense-tracker

git init
```

Create `app.js`:

```javascript
console.log("Expense Tracker Application");
```

Commit:

```bash
git add .

git commit -m "chore: initialize expense tracker"
```

### Step 2: Create a Main Feature Branch

```bash
git switch -c feature/dashboard
```

Create `dashboard.js`:

```javascript
function getDashboard() {
    return "Dashboard loaded";
}

module.exports = getDashboard;
```

Commit:

```bash
git add .

git commit -m "feat: add dashboard"
```

### Step 3: Return to Main

```bash
git switch main
```

### Step 4: Create Another Worktree

Suppose you want to work on a payment bug separately.

Execute:

```bash
git worktree add -b bugfix/payment ../payment-fix main
```

This command:

1. Creates a branch named `bugfix/payment`.
2. Creates a directory named `payment-fix`.
3. Checks out the new branch in that directory.
4. Connects it to the existing Git repository.

Your directory structure:

```text
projects/
│
├── expense-tracker/
│   │
│   ├── .git/
│   ├── app.js
│   └── ...
│
└── payment-fix/
    │
    ├── app.js
    └── ...
```

Now you can work on both branches independently.

### Step 5: Open the Second Worktree in VS Code

From the second directory:

```bash
cd ../payment-fix
```

Open VS Code:

```bash
code .
```

Now you have two separate project windows:

- Original project: `feature/dashboard` or whichever branch is checked out there.
- Second project: `bugfix/payment`.

You can work on both simultaneously.

---

# 8. Git Worktree List

To see all registered worktrees:

```bash
git worktree list
```

Example output:

```text
C:/projects/expense-tracker   abc1234 [main]
C:/projects/payment-fix       def5678 [bugfix/payment]
```

Let's understand the output.

| Part | Meaning |
|---|---|
| Directory path | Location of the worktree |
| Commit hash | Current checked-out commit |
| Branch name | Branch checked out in that worktree |

You can also get more detailed information:

```bash
git worktree list --porcelain
```

Example:

```text
worktree C:/projects/expense-tracker
HEAD abc123456789
branch refs/heads/main

worktree C:/projects/payment-fix
HEAD def567890123
branch refs/heads/bugfix/payment
```

### Why Is This Useful?

You can quickly identify:

- How many worktrees exist.
- Which branch each worktree uses.
- Which commit each worktree currently references.
- Where each worktree is located.

---

# 9. Can We Use the Same Branch in Multiple Worktrees?

Normally, Git does not allow the same local branch to be checked out in two linked worktrees simultaneously.

For example:

Suppose `main` is already checked out in your primary worktree.

You try:

```bash
git worktree add ../another-main main
```

Git generally rejects this because the branch is already checked out elsewhere.

You may see an error similar to:

```text
fatal: 'main' is already checked out at 'C:/projects/expense-tracker'
```

### Why Does Git Prevent This?

Because both working directories would attempt to update the same branch reference independently.

This could cause confusion and unexpected branch movement.

Git protects you from this situation.

### What Is the Solution?

Create another branch:

```bash
git worktree add -b feature/new-dashboard ../new-dashboard main
```

Now the two worktrees use different branches.

**Advanced exception:** Git provides `--force` in certain situations, but checking out the same branch in multiple worktrees is generally discouraged because of the risk of conflicting updates.

---

# 10. Git Worktree Remove

Suppose you no longer need this worktree:

```text
payment-fix/
```

You can remove it using:

```bash
git worktree remove ../payment-fix
```

This removes the linked worktree directory and its associated administrative metadata.

### Important

Git normally prevents removal if the worktree contains modifications or untracked files.

If you are certain that you want to remove a worktree with changes, you can use:

```bash
git worktree remove --force ../payment-fix
```

**Warning:** This can discard uncommitted work. Make sure you have saved anything important before using `--force`.

### Does Removing a Worktree Delete Its Branch?

No.

Removing a worktree does not automatically delete the associated branch.

You can still see the branch:

```bash
git branch
```

If you no longer need it, delete it separately:

```bash
git branch -d bugfix/payment
```

The branch can be deleted only when Git considers it safely merged.

For an unmerged branch, Git may require:

```bash
git branch -D bugfix/payment
```

Use force deletion only when you are certain that the branch's work is no longer needed.

---

# 11. Git Worktree Prune

Sometimes a linked worktree directory is deleted manually through File Explorer or another file manager.

For example:

```text
payment-fix/
```

You delete this folder manually.

However, Git may still have administrative metadata referring to it.

If you execute:

```bash
git worktree list
```

Git might display a stale worktree entry.

You can clean up stale metadata using:

```bash
git worktree prune
```

### What Does Prune Do?

It removes administrative data for worktrees that no longer exist or are no longer valid.

### Example

Before pruning:

```text
C:/projects/expense-tracker   abc1234 [main]
C:/projects/payment-fix       def5678 [bugfix/payment] prunable
```

After:

```bash
git worktree prune
```

The stale entry is removed.

### Dry Run

Before pruning, you can preview what Git would remove:

```bash
git worktree prune --dry-run
```

This is useful when cleaning up repositories.

---

# 12. Git Worktree Lock and Unlock

Sometimes you have a worktree on an external drive or removable storage.

You might temporarily disconnect that drive.

Git may not be able to access the worktree directory.

You can lock a worktree to prevent it from being pruned automatically.

### Lock a Worktree

```bash
git worktree lock ../external-project
```

You can also provide a reason:

```bash
git worktree lock --reason "External drive temporarily disconnected" ../external-project
```

### Unlock a Worktree

```bash
git worktree unlock ../external-project
```

### Why Is Lock Useful?

- External drives.
- Removable storage.
- Network-mounted directories.
- Worktrees that are temporarily unavailable.

A locked worktree is protected from automatic pruning.

---

# 13. Git Worktree Move

Suppose your worktree is located at:

```text
C:/projects/payment-fix
```

You want to move it to:

```text
C:/development/payment-fix
```

You can use:

```bash
git worktree move ../payment-fix ../development/payment-fix
```

Git updates the associated worktree metadata.

### Important

The destination must be valid and must not already contain an unrelated directory.

If you manually move worktree directories outside Git, you may need:

```bash
git worktree repair
```

This repairs administrative links when the repository structure has been moved.

---

# 14. Git Worktree with Detached HEAD

Sometimes you do not want to create or check out a branch.

You only want to inspect a specific commit.

Git Worktree supports detached HEAD worktrees.

### Syntax

```bash
git worktree add --detach <path> <commit>
```

Example:

```bash
git worktree add --detach ../old-version v1.0.0
```

This creates another working directory at the commit referenced by `v1.0.0`.

The worktree is not attached to a local branch.

### Why Is This Useful?

- Inspect an older release.
- Compare old and new application versions.
- Run tests against historical commits.
- Investigate regressions.
- Examine production bugs without changing the main branch.

### Example

```text
projects/
│
├── expense-tracker/
│   └── main
│
└── old-version/
    └── detached HEAD at v1.0.0
```

You can inspect the older version independently.

If you want to save new commits made in this detached worktree, create a branch before leaving it:

```bash
git switch -c investigation/old-version
```

---

# 15. Git Worktree with Remote Branches

You can also create worktrees from remote-tracking branches.

Suppose your remote contains:

```text
origin/main
origin/feature/payment
```

First, fetch remote updates:

```bash
git fetch origin
```

Then create a local tracking branch and worktree:

```bash
git worktree add --track -b feature/payment ../payment origin/feature/payment
```

Here:

- `--track` configures upstream tracking.
- `-b feature/payment` creates the local branch.
- `../payment` is the new worktree directory.
- `origin/feature/payment` is the starting remote-tracking branch.

You can now work on the payment feature independently.

---

# 16. Working on Multiple Branches Simultaneously

This is one of the biggest advantages of Git Worktree.

Consider a real-world development scenario.

You are developing a Next.js application.

You have three requirements:

1. Develop the dashboard.
2. Fix a login bug.
3. Test an older production release.

You can create three worktrees.

### Step 1: Main Development Worktree

```text
C:/projects/expense-tracker
```

Branch:

```text
feature/dashboard
```

### Step 2: Bug Fix Worktree

```text
C:/projects/login-fix
```

Branch:

```text
bugfix/login
```

### Step 3: Old Release Worktree

```text
C:/projects/old-release
```

Detached HEAD:

```text
v1.0.0
```

### Final Structure

```text
projects/
│
├── expense-tracker/
│   ├── .git/
│   ├── app/
│   ├── components/
│   └── package.json
│
├── login-fix/
│   ├── app/
│   ├── components/
│   └── package.json
│
└── old-release/
    ├── app/
    ├── components/
    └── package.json
```

Now you can:

- Run the dashboard development server.
- Fix login functionality.
- Test the old release.

All without repeatedly switching branches.

---

# 17. Git Worktree and Node.js Projects

There is an important practical consideration when using Worktree with Node.js.

Each worktree has a separate working directory.

For example:

```text
expense-tracker/
│
├── node_modules/
├── package.json
└── package-lock.json
```

Another worktree:

```text
payment-fix/
│
├── package.json
└── package-lock.json
```

Notice that `node_modules` is not automatically shared between worktrees.

You may need to install dependencies separately:

```bash
npm install
```

Or, if you have a lockfile:

```bash
npm ci
```

### Why?

Because each branch may contain different dependency versions or package configurations.

Sharing `node_modules` between different worktrees can create dependency conflicts.

### Next.js Example

For each worktree, you can run:

```bash
npm run dev
```

However, if both applications use the same default port, you may encounter a port conflict.

For example:

```bash
npm run dev -- --port 3001
```

In another worktree:

```bash
npm run dev -- --port 3002
```

Now both applications can run simultaneously.

---

# 18. Git Worktree and Staging Area

Every worktree has its own index, also known as the staging area.

Suppose you have:

```text
Worktree A:
feature/dashboard

Worktree B:
bugfix/login
```

In Worktree A:

```bash
git add dashboard.js
```

This stages the file in Worktree A.

In Worktree B:

```bash
git add login.js
```

This stages the file in Worktree B.

The staging areas are independent.

However, both worktrees share the same underlying repository and commit database.

### Comparison

| Component | Shared or Separate? |
|---|---|
| Git object database | Shared |
| Commit objects | Shared |
| Branch references | Shared repository references |
| Working directory | Separate |
| Index/staging area | Separate |
| Checked-out branch | Separate |
| Worktree-specific HEAD | Separate |
| Remote configuration | Generally shared |

---

# 19. Git Worktree and Commit Operations

Suppose you have two worktrees:

```text
Worktree A: feature/dashboard
Worktree B: bugfix/login
```

You make a commit in Worktree A:

```bash
git add .

git commit -m "feat: add dashboard"
```

This creates a commit in the shared Git object database and updates the `feature/dashboard` branch reference.

You can see that commit from another worktree because both worktrees share the repository.

Similarly, if you commit in Worktree B:

```bash
git add .

git commit -m "fix: resolve login issue"
```

The commit is visible from the other worktree as well.

### Important

The commits are shared, but each branch has its own history.

A commit made on one branch does not automatically become part of another branch's history.

You still need to merge, rebase, or cherry-pick if you want to integrate changes.

---

# 20. Git Worktree vs Git Stash

Both features help you manage multiple tasks, but they solve different problems.

| Feature | Git Stash | Git Worktree |
|---|---|---|
| Purpose | Temporarily save changes | Create another working directory |
| Multiple branches simultaneously | No | Yes |
| Separate working directories | No | Yes |
| Preserves unfinished work | Yes | Yes, in its own worktree |
| Requires branch switching | Usually | No, for the separate worktree |
| Best use case | Temporarily save local changes | Work on multiple branches simultaneously |

### Example: Stash

```bash
git stash push -m "dashboard work"
```

Switch branches:

```bash
git switch bugfix/login
```

Restore:

```bash
git stash pop
```

### Example: Worktree

```bash
git worktree add -b bugfix/login ../login-fix main
```

Now both working directories exist simultaneously.

---

# 21. Git Worktree Best Practices

Follow these practices when using Git Worktree professionally.

1. Use descriptive directory names.
2. Use separate branches for different tasks.
3. Avoid checking out the same branch in multiple worktrees.
4. Remove unused worktrees when finished.
5. Use `git worktree list` to monitor existing worktrees.
6. Use `git worktree prune` to clean stale metadata.
7. Lock worktrees that are temporarily unavailable.
8. Install dependencies separately when required.
9. Use different ports when running multiple development servers.
10. Commit or preserve important work before removing a worktree.
11. Use detached worktrees for inspecting older commits.
12. Remember that Git configuration and repository references are largely shared.

---

# 22. Common Git Worktree Errors

| Error or Situation | Reason | Solution |
|---|---|---|
| Branch already checked out | Same local branch is active in another worktree | Use another branch |
| Worktree contains modifications | Git protects uncommitted changes | Commit or preserve changes before removal |
| Directory already exists | Destination path is occupied | Choose another path |
| Worktree path is missing | Directory was manually deleted | Run `git worktree prune` |
| Worktree metadata is broken | Directory was moved manually | Use `git worktree repair` |
| Port already in use | Multiple applications use the same port | Run on different ports |
| Dependencies are missing | Worktree has a separate working directory | Run `npm ci` or `npm install` |

---

# 23. Important Git Worktree Interview Questions

### Q1. What is Git Worktree?

Git Worktree allows multiple working directories to be connected to one Git repository.

### Q2. Why do we use Git Worktree?

To work on multiple branches simultaneously without repeatedly switching branches.

### Q3. What is the difference between Git Worktree and Git Clone?

Worktree shares the original repository's Git object database, whereas Clone creates an independent repository copy.

### Q4. Which command creates a new worktree?

```bash
git worktree add
```

### Q5. How do you create a worktree with a new branch?

```bash
git worktree add -b feature/login ../login
```

### Q6. How do you list all worktrees?

```bash
git worktree list
```

### Q7. How do you remove a worktree?

```bash
git worktree remove ../login
```

### Q8. Does removing a worktree delete its branch?

No. The branch remains unless you delete it separately.

### Q9. What does `git worktree prune` do?

It removes stale administrative metadata for worktrees that no longer exist or are no longer valid.

### Q10. Can two worktrees use the same branch?

Normally, Git prevents the same local branch from being checked out in multiple worktrees simultaneously.

### Q11. What is a detached worktree?

A worktree that checks out a commit directly instead of attaching HEAD to a local branch.

### Q12. Does every worktree have its own staging area?

Yes. Each worktree has its own index.

### Q13. Are Git commits shared between worktrees?

Yes. Worktrees connected to the same repository share the underlying Git object database.

### Q14. Does Git Worktree share node_modules?

No. Each worktree has its own working directory, so dependencies generally need to be installed separately.

### Q15. What is the purpose of `git worktree lock`?

It prevents a worktree from being automatically pruned while it is temporarily unavailable.

---

# 24. Knowledge Check

Try answering these questions before moving to the next phase.

1. What is Git Worktree?
2. Why do developers use Git Worktree?
3. What is the difference between Git Worktree and Git Clone?
4. What does `git worktree add` do?
5. How do you create a new branch and worktree together?
6. What does `git worktree list` display?
7. How do you remove a linked worktree?
8. Does removing a worktree delete its branch?
9. What is `git worktree prune`?
10. What does `git worktree lock` do?
11. What is the purpose of `git worktree unlock`?
12. What does `git worktree move` do?
13. What does `git worktree repair` do?
14. What is a detached worktree?
15. Can two worktrees normally check out the same local branch?
16. Does every worktree have its own staging area?
17. Are commits shared between worktrees?
18. Does Git Worktree share `node_modules`?
19. How can you run two Next.js worktrees simultaneously?
20. What is the difference between Git Worktree and Git Stash?

---

# 25. Final Revision – Phase 56

| Concept | Command |
|---|---|
| Create worktree from existing branch | `git worktree add ../folder branch` |
| Create worktree with new branch | `git worktree add -b branch ../folder` |
| Create from a specific starting branch | `git worktree add -b branch ../folder main` |
| List worktrees | `git worktree list` |
| Detailed worktree information | `git worktree list --porcelain` |
| Remove worktree | `git worktree remove ../folder` |
| Force-remove worktree | `git worktree remove --force ../folder` |
| Clean stale metadata | `git worktree prune` |
| Preview prune operation | `git worktree prune --dry-run` |
| Lock worktree | `git worktree lock ../folder` |
| Unlock worktree | `git worktree unlock ../folder` |
| Move worktree | `git worktree move ../old ../new` |
| Repair worktree links | `git worktree repair` |
| Create detached worktree | `git worktree add --detach ../folder commit` |
| Create tracking worktree | `git worktree add --track -b branch ../folder origin/branch` |

### Five Things You Must Remember

1. Git Worktree allows multiple working directories connected to one repository.
2. Each worktree has its own working directory and staging area.
3. Git objects and repository history are shared.
4. Git normally prevents the same local branch from being checked out in multiple worktrees simultaneously.
5. Git Worktree is particularly useful when developing features and fixing production bugs simultaneously.

---

## Next Phase

**Phase 57: Git Submodules – Complete Learning Guide**

In the next phase, we will learn how to include one Git repository inside another Git repository.

Topics include:

- What are Git Submodules?
- Why do we need Submodules?
- Parent repository and child repository.
- `git submodule add`.
- `.gitmodules` file.
- Cloning repositories with submodules.
- `git submodule update --init --recursive`.
- Updating submodules.
- Removing submodules.
- Git Submodules vs Git Subtree.
- Practical Node.js and Next.js examples.