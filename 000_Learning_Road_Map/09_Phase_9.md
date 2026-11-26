# Phase 9: Understanding Git Branches

(Beginner → Intermediate) (Git Fundamentals) (Phase 9 of 100)

**Goal\:** Understand Git branches, how they work internally, why developers use them, and how branches make parallel development possible.

By the end of this phase, you will understand how to create independent development paths, switch between branches, and work on multiple features without disturbing the main codebase.

## 1\. What is a Git branch?

A Git branch is an independent line of development within a Git repository.

It allows developers to work on new features, bug fixes, experiments, or improvements without directly modifying the main development branch.

For example, imagine you are developing a Node.js application.

Your application currently has\:

- User registration
- User login
- User profile

Now you want to develop a password-reset feature.

Instead of directly modifying the existing application, you can create a separate branch called `feature/password-reset`\.

You can develop and test the feature independently.



### Example

```
main
 |
 A
 |
 B
 |
 C
```



Suppose `C` is your latest commit.

You create a new branch\:

```
main
 |
 A
 |
 B
 |
 C
      \
       D
        \
         E  feature/password-reset
```



Now you have two development paths\:

- `main`\: Existing stable application.
- `feature/password-reset`\: New password-reset development.

The important point is that both branches share the earlier history, but they can develop independently.

## 2\. Why do we need Git branches?

Imagine you are working on a production application.

Your current application is working correctly, but you need to implement three new features\:

1. User authentication
2. Payment integration
3. Email notifications

If you develop everything directly on `main`, you may introduce bugs into the stable application.

Branches solve this problem.

### Main benefits

| Benefit | Explanation |
|--------|--------|
| Independent development | Develop features separately |
| Safe experimentation | Test ideas without disturbing the main branch |
| Parallel development | Multiple developers can work simultaneously |
| Bug fixing | Fix production issues independently |
| Code review | Review changes before merging |
| Release management | Maintain separate release branches |

### Real-world development example

A team might maintain these branches\:

```
main
develop
feature/user-authentication
feature/payment
feature/email-notifications
bugfix/login-error
hotfix/payment-failure
```



Each branch has a specific responsibility.

We will explore branching strategies in later phases.

## 3\. Understanding the main branch

The `main` branch is commonly used as the primary branch of a repository.

It generally represents the main development line or the code intended to be stable and releasable.

Historically, Git repositories commonly used `master` as the default branch name.

Today, `main` is widely used.

You can check your current branch with\:

```
git branch
```



Example\:

```
* main
```



The `*` symbol indicates your currently checked-out branch.

To see your current branch name\:

```
git branch --show-current
```



Example output\:

```
main
```



To view all local branches\:

```
git branch
```



Example\:

```
  feature/login
  feature/payment
* main
```



## 4\. Understanding how Git branches work internally

This is one of the most important concepts in Git.

A Git branch is not a complete copy of your project.

A branch is essentially a movable reference (pointer) to a commit.

Let's understand this.

Suppose you have three commits\:

```
A → B → C
```



Your `main` branch points to commit `C`\.

Conceptually\:

```
A → B → C
        ↑
       main
```



Now create a branch named `feature/login`\.

Initially\:

```
A → B → C
        ↑
       main
       feature/login
```



Both branch names point to the same commit.

No new commit is created simply by creating the branch.

Now switch to `feature/login` and create a new commit `D`\.

```
A → B → C → D
        ↑     ↑
       main  feature/login
```



Now\:

- `main` points to `C`\.
- `feature/login` points to `D`\.

The two branches have different latest commits.

**Important concept**

- A branch is a reference to a commit.
- Creating a branch does not duplicate your entire project.
- Creating a branch does not automatically create a commit.
- New commits move the current branch reference forward.

## 5\. Understanding HEAD

`HEAD` is a special reference that tells Git what you currently have checked out.

In normal branch-based development, `HEAD` points to the current branch.

Example\:

```
HEAD → main → Commit C
```



When you switch to `feature/login`\:

```
HEAD → feature/login → Commit D
```



This is how Git knows which branch you are currently working on.

### Check HEAD

```
cat .git/HEAD
```



Example output\:

```
ref: refs/heads/main
```



This means `HEAD` points to the local `main` branch.

You can also inspect it using\:

```
git symbolic-ref HEAD
```



Example\:

```
refs/heads/main
```



For the current commit hash\:

```
git rev-parse HEAD
```



For the current branch name\:

```
git branch --show-current
```



**Important\:** Later, in detached HEAD mode, `HEAD` can point directly to a commit instead of a branch. We will cover that separately.

## 6\. Creating a new branch

Git provides the `git branch` command for branch management.

### Syntax

```
git branch <branch-name>
```



### Example

```
git branch feature/login
```



This creates a branch called `feature/login`\.

Verify it\:

```
git branch
```



Output\:

```
  feature/login
* main
```



Notice that the new branch is created, but you are still on `main`\.

**Creating a branch does not automatically switch to it.**

## 7\. Switching between branches

To switch between branches, use\:

```
git switch <branch-name>
```



Example\:

```
git switch feature/login
```



Output\:

```
Switched to branch 'feature/login'
```



Check\:

```
git branch
```



Output\:

```
* feature/login
  main
```



Now you are working on `feature/login`\.

### Older command: `git checkout`

Before `git switch` was introduced, developers commonly used\:

```
git checkout feature/login
```



Both commands can switch branches.

However, `git switch` is more focused and easier to understand.

| Command | Purpose |
|--------|--------|
| `git switch branch-name` | Switch branches |
| `git checkout branch-name` | Switch branches using the older command |
| `git branch branch-name` | Create a branch without switching |

## 8\. Create and switch in one command

Instead of executing two commands\:

```
git branch feature/payment
git switch feature/payment
```



You can use\:

```
git switch -c feature/payment
```



This performs both operations\:

1. Creates the branch.
2. Switches to the new branch.

Example\:

```
git switch -c feature/payment
```



Output\:

```
Switched to a new branch 'feature/payment'
```



The older equivalent is\:

```
git checkout -b feature/payment
```



## 9\. Working independently on branches

Let's understand what happens when you make commits on different branches.

Suppose your project contains\:

```
app.js
package.json
```



You currently have\:

```
A → B → C
        ↑
       main
```



Create a feature branch\:

```
git switch -c feature/login
```



Now modify `app.js`\:

```
console.log("Application started");
console.log("Login functionality added");
```



Stage and commit\:

```
git add app.js
git commit -m "Add login functionality"
```



Your history becomes\:

```
A → B → C → D
        ↑     ↑
       main  feature/login
```



Now switch back\:

```
git switch main
```



Open `app.js`\.

You will see the version from commit `C`, without the login functionality.

Why?

Because the `main` branch still points to commit `C`, while `feature/login` points to commit `D`\.

Switching branches updates the working tree and index to reflect the checked-out commit, subject to Git's rules for preserving local changes.

This is the central idea behind independent branch development.

## 10\. Understanding branch switching with a real example

Imagine the following repository\:

```
my-node-app/
│
├── app.js
├── package.json
├── routes/
│   └── userRoutes.js
│
└── controllers/
    └── userController.js
```



You have a stable application on `main`\.

Now you want to create a payment feature.

First\:

```
git switch -c feature/payment
```



Create a new file\:

```
controllers/paymentController.js
```



Add some code\:

```
function processPayment() {
    console.log("Payment processing started");
}

module.exports = { processPayment };
```



Commit\:

```
git add .
git commit -m "Add payment controller"
```



Now switch to `main`\:

```
git switch main
```



The new file may no longer appear in your working tree because it belongs to the feature branch's commit, not the current `main` commit.

Switch back\:

```
git switch feature/payment
```



The file appears again.

This demonstrates how Git maintains separate snapshots across branches.

## 11\. Understanding branch pointers visually

Let's consider a more complete example.

Initially\:

```
A → B → C
        ↑
       main
```



Create `feature/login`\:

```
A → B → C
        ↑
       main
       feature/login
```



Create two commits on `feature/login`\:

```
A → B → C → D → E
        ↑         ↑
       main      feature/login
```



Switch back to `main` and create a separate bug-fix commit\:

```
           D → E
          /
A → B → C
        ↑
       main
```



More accurately\:

```
A → B → C → F  main
         \
          D → E  feature/login
```



Now\:

- `main` contains commit `F`\.
- `feature/login` contains commits `D` and `E`\.
- Both branches share commits `A`, `B`, and `C`\.
- Neither branch contains the other branch's newest commit yet.

This is called diverged branch history.

We will learn how to combine these branches using `git merge` in Phase 11.

## 12\. Listing and inspecting branches

Here are some useful commands.

### List local branches

```
git branch
```



### List remote-tracking branches

```
git branch -r
```



### List local and remote-tracking branches

```
git branch -a
```



### Show the latest commit of each branch

```
git branch -v
```



Example\:

```
* main              a82d7c1 Fix API issue
  feature/login     e91f4b2 Add login
  feature/payment   b53e0f9 Add payment controller
```



### Show branches merged into the current branch

```
git branch --merged
```



### Show branches not merged into the current branch

```
git branch --no-merged
```



These two commands are particularly useful when cleaning up old branches.

## 13\. Naming conventions for branches

Branch names should be meaningful and consistent.

Common naming conventions\:

| Prefix | Purpose | Example |
|--------|--------|--------|
| `feature/` | New feature | `feature/user-login` |
| `bugfix/` | Bug correction | `bugfix/login-error` |
| `hotfix/` | Urgent production fix | `hotfix/payment-failure` |
| `refactor/` | Code restructuring | `refactor/auth-service` |
| `docs/` | Documentation | `docs/api-guide` |
| `test/` | Testing changes | `test/user-auth` |
| `release/` | Release preparation | `release/1.0.0` |

### Good branch names

```
feature/user-registration
feature/payment-integration
bugfix/password-validation
hotfix/server-crash
refactor/database-connection
```



### Bad branch names

```
test
new
abc
mybranch
changes
```



Use descriptive names so other developers can understand the purpose of a branch.

## 14\. What happens when you switch branches with uncommitted changes?

This is an important practical concept.

Suppose you are on `main` and modify `app.js` without committing.

Then you execute\:

```
git switch feature/login
```



What happens?

It depends on whether the changes can be carried safely into the target branch.

### Case 1: Changes do not conflict

Git may allow switching while preserving your uncommitted modifications.

### Case 2: Changes would be overwritten

Git prevents the switch and displays an error.

For example\:

```
error: Your local changes to the following files
would be overwritten by checkout
```



Git protects your uncommitted work.

### Recommended approach

Commit your changes before switching when they are ready\:

```
git add .
git commit -m "Save current changes"
git switch feature/login
```



Or temporarily save them using\:

```
git stash
```



We will study `git stash` in Phase 17.

**Important\:** Do not assume Git always allows branch switching with uncommitted changes. It depends on whether the changes can be preserved without overwriting target-branch content.

## 15\. Branches are lightweight

Git branches are lightweight because a branch is essentially a small reference pointing to a commit.

Creating a branch is generally very fast.

For example\:

```
git branch feature/dashboard
```



This does not duplicate all project files or create another complete repository.

Git stores repository objects and references efficiently.

That is why developers can create many branches without the overhead associated with copying entire project directories.

## 16\. Practical exercise: Build a multi-branch Node.js project

**Hands-on project** (Recommended)

**Objective\:** Create a Node.js project with separate branches for authentication, payment, and bug fixing.

**Step 1 — Initialize the project**

```
mkdir git-branch-practice
cd git-branch-practice

git init
```



**Step 2 — Create the initial application**

```
echo "console.log('Application started');" > app.js

git add .
git commit -m "Initial application setup"
```



**Step 3 — Create an authentication branch**

```
git switch -c feature/authentication
```



Modify `app.js`\:

```
console.log("Application started");
console.log("Authentication feature");
```



Commit\:

```
git add .
git commit -m "Add authentication feature"
```



**Step 4 — Return to main**

```
git switch main
```



Check `app.js`\. The authentication feature should not be present.

**Step 5 — Create a payment branch**

```
git switch -c feature/payment
```



Create `payment.js`\:

```
function makePayment() {
    console.log("Payment successful");
}

module.exports = makePayment;
```



Commit\:

```
git add .
git commit -m "Add payment functionality"
```



**Step 6 — Return to main and create a bug-fix branch**

```
git switch main
git switch -c bugfix/server-message
```



Modify `app.js` and commit\:

```
git add .
git commit -m "Fix server startup message"
```



**Step 7 — Inspect your branches and history**

```
git branch
git branch -v
git log --graph --oneline --decorate --all
```



---

**Expected outcome**

You should have these branches\:

```
main
feature/authentication
feature/payment
bugfix/server-message
```



Each feature or bug-fix branch has its own commits, while the branches share their earlier history.

## 17\. Important Git branch commands — Quick reference

| Command | Description |
|--------|--------|
| `git branch` | List local branches |
| `git branch name` | Create a branch |
| `git switch name` | Switch branches |
| `git switch -c name` | Create and switch |
| `git branch -a` | List local and remote-tracking branches |
| `git branch -r` | List remote-tracking branches |
| `git branch -v` | Show latest commit per local branch |
| `git branch --merged` | List branches merged into current branch |
| `git branch --no-merged` | List branches not merged into current branch |
| `git branch --show-current` | Show current branch |
| `git log --all --graph --oneline` | Visualize history across refs |
| `git rev-parse HEAD` | Show current commit hash |

## 18\. Git branch interview questions

**Q1. What is a Git branch?**

A branch is a lightweight movable reference to a commit that represents an independent line of development.

**Q2. Why do we use branches in Git?**

Branches allow developers to work independently on features, bug fixes, experiments, and releases without directly affecting the primary development line.

**Q3. Is a Git branch a complete copy of the repository?**

No. A branch is a reference to a commit. Git shares repository objects and does not create a complete repository copy for each branch.

**Q4. What is the difference between `git branch` and `git switch`?**

- `git branch` manages branch references, including creating and listing branches.
- `git switch` changes the currently checked-out branch.

**Q5. What does `git switch -c` do?**

It creates a new branch and switches to it.

**Q6. What is HEAD in Git?**

HEAD is a special reference identifying the currently checked-out commit, normally through the current branch.

**Q7. What happens when you create a new branch?**

Git creates a new reference pointing to the current commit. It does not create a new commit.

**Q8. Can two branches point to the same commit?**

Yes. Immediately after creating a new branch from the current branch, both branch references usually point to the same commit.

**Q9. Can multiple developers work on different branches?**

Yes. Each developer can work on separate branches and later integrate changes through merging or rebasing.

**Q10. What is the difference between `main` and `feature/login`?**

`main` is commonly the primary development branch, while `feature/login` is a separate branch created to develop the login functionality.

**Q11. What happens if you switch branches with uncommitted changes?**

Git may allow switching if it can preserve those changes safely. Otherwise, it blocks the operation to protect the working tree.

**Q12. How can you see all branches in a repository?**

```
git branch -a
```



## 19\. Knowledge check

**Phase 9 quiz** / answered

[Submit answers] [Reset]

## 20\. Phase 9 final revision

Make sure you understand these concepts before proceeding\:

1. A branch represents an independent line of development.
2. A branch is a lightweight reference to a commit.
3. Creating a branch does not create a new commit.
4. Multiple branches can point to the same commit.
5. `main` is commonly the primary branch.
6. `HEAD` identifies the currently checked-out commit, usually through a branch.
7. `git branch` lists or creates branches.
8. `git switch` switches branches.
9. `git switch -c` creates and switches to a branch.
10. Git protects uncommitted changes when switching branches.

---

**Phase 9 complete — Understanding Git Branches**

**Next: Phase 10 — Branch Management**

In Phase 10, we will learn\:

- Creating branches with different commands.
- Renaming branches.
- Deleting local branches.
- Understanding safe and force deletion.
- Listing and inspecting branches.
- Checking out remote-tracking branches.
- Branch naming best practices.
- Managing branches in real-world projects.

[Continue to Phase 10]