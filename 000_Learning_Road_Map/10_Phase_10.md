# Phase 10: Git Branch Management

(Beginner → Intermediate) (Git Fundamentals) (Phase 10 of 100)

**Goal\:** Learn how to create, rename, delete, inspect, organize, and maintain Git branches effectively.

In Phase 9, we learned what branches are and how they work internally. Now we will focus on managing branches in real-world development projects.

By the end of this phase, you will be able to manage local branches, understand remote-tracking branches, clean up old branches, and maintain a well-organized repository.

## 1\. Understanding branch management

Branch management means controlling the lifecycle of branches in a Git repository.

A typical branch lifecycle looks like this\:

1. **Create a branch**
   
   ```bash
   git branch feature/login
   ```
2. **Switch to the branch**
   
   ```bash
   git switch feature/login
   ```
3. **Develop and commit changes**
   
   ```bash
   git add .
   git commit -m "Add login feature"
   ```
4. **Integrate the branch**
   
   ```bash
   git switch main
   git merge feature/login
   ```
   
   We will study merging in Phase 11.
5. **Delete the completed branch**
   
   ```bash
   git branch -d feature/login
   ```

The idea is simple: create branches for specific tasks, complete the work, integrate the changes, and clean up branches that are no longer needed.

## 2\. Creating branches

We have already learned basic branch creation. Let's explore the different ways.

### Method 1: Create a branch

```bash
git branch feature/dashboard
```

This creates a new branch but does not switch to it.

### Method 2: Create and switch simultaneously

```bash
git switch -c feature/dashboard
```

This creates the branch and switches to it.

### Method 3: Create a branch from a specific branch

Suppose you have\:

```text
main
develop
```

You want to create a new branch starting from `develop`\.

```bash
git branch feature/profile develop
```

This creates `feature/profile` pointing to the same commit as `develop`\.

To switch\:

```bash
git switch feature/profile
```

You can also do both operations in one command\:

```bash
git switch -c feature/profile develop
```

### Method 4: Create a branch from a specific commit

Sometimes you want to start development from an older commit.

```bash
git branch feature/old-version a82d7c1
```

Here, `a82d7c1` is an example commit hash.

This creates a branch pointing to that specific commit.

You can then switch to it\:

```bash
git switch feature/old-version
```

**Important\:** Creating a branch from an older commit does not automatically include commits that were created after that commit.

## 3\. Renaming branches

Sometimes you create a branch with an incorrect or unclear name.

Git allows you to rename branches.

### Rename the current branch

```bash
git branch -m new-branch-name
```

Example\:

You are currently on\:

```text
feature/login-page
```

You want to rename it\:

```bash
git branch -m feature/user-login
```

### Rename a branch without switching to it

```bash
git branch -m old-name new-name
```

Example\:

```bash
git branch -m feature/login feature/authentication
```

### Force rename

```bash
git branch -M old-name new-name
```

The difference\:

| Command | Behaviour |
|--------|--------|
| `git branch -m` | Rename; refuses to overwrite an existing branch name |
| `git branch -M` | Force rename; can overwrite an existing destination branch reference |

**Caution\:** Force renaming can replace an existing branch reference. Use it only when you understand the consequences.

### Rename the default branch

For example, suppose your repository uses `master` and you want to rename it to `main`\.

```bash
git branch -m master main
```

This renames the local branch. If the repository is hosted on GitHub or GitLab, you must also update the remote repository's default branch settings and coordinate the remote branch changes.

We will study remote branch management in more detail later.

## 4\. Deleting local branches

After completing a feature, you generally no longer need its development branch.

Git provides two main deletion options.

### Method 1: Safe deletion using `-d`

```bash
git branch -d feature/login
```

Git checks whether the branch has been merged into its upstream branch or the current branch when no upstream is configured.

If Git considers the branch safely merged, it deletes the branch reference.

If the branch contains unmerged commits, Git normally refuses.

Example\:

```text
Deleted branch feature/login (was e91f4b2).
```

### Method 2: Force deletion using `-D`

```bash
git branch -D feature/login
```

This forcibly deletes the local branch reference even if Git considers it unmerged.

(Use with caution)

If the branch contains commits that are not reachable from another reference, deleting it can make those commits harder to find later.

### Difference between `-d` and `-D`

| Command | Meaning |
|--------|--------|
| `git branch -d name` | Safe deletion |
| `git branch -D name` | Force deletion |

### Important restriction

You cannot delete the branch you are currently using.

For example, if you are on `feature/login`, this will fail\:

```bash
git branch -d feature/login
```

First switch to another branch\:

```bash
git switch main
git branch -d feature/login
```

## 5\. Understanding merged and unmerged branches

Before deleting branches, you should know whether they have been merged.

### List merged branches

```bash
git branch --merged
```

This displays branches whose tips are reachable from the current branch.

Example\:

```text
  feature/login
* main
```

The `feature/login` branch has been merged into the current `main` history.

### List unmerged branches

```bash
git branch --no-merged
```

Example\:

```text
feature/payment
feature/dashboard
```

These branches have tips that are not reachable from the current branch.

This does not necessarily mean their work has been lost or is unfinished. It only means their commits are not integrated into the current branch's history.

### Why is this important?

Suppose you have five branches\:

```text
main
feature/login
feature/payment
feature/dashboard
bugfix/api-error
```

After completing development\:

- `feature/login` is merged.
- `feature/payment` is merged.
- `feature/dashboard` is still under development.
- `bugfix/api-error` has not been merged.

You can inspect them with\:

```bash
git branch --merged
git branch --no-merged
```

This helps identify branches that can potentially be cleaned up.

## 6\. Understanding remote-tracking branches

So far, we have mostly discussed local branches.

In real projects, developers also work with remote repositories hosted on platforms such as GitHub and GitLab.

Let's understand the terminology.

Suppose your remote repository is\:

```text
https://github.com/username/my-node-app.git
```

You have a local branch\:

```text
main
```

The remote repository has a branch\:

```text
main
```

After fetching information from the remote, Git maintains a local reference called\:

```text
origin/main
```

This is a remote-tracking branch.

**Three different branch concepts**

**Local branch**

`main`

Your local development branch. You can commit directly to it.

**Remote name**

`origin`

A local nickname for a configured remote repository.

**Remote-tracking branch**

`origin/main`

Your local record of the remote's main branch as last observed through fetch or another remote update operation.

**Important\:** `origin/main` is not a live connection to GitHub. It is a local reference updated by Git when you fetch from the remote.

## 7\. Listing remote branches

To list local branches\:

```bash
git branch
```

To list remote-tracking branches\:

```bash
git branch -r
```

Example\:

```text
origin/main
origin/develop
origin/feature/login
origin/feature/payment
```

To list both local and remote-tracking branches\:

```bash
git branch -a
```

Example\:

```text
* main
  feature/dashboard
  remotes/origin/main
  remotes/origin/develop
  remotes/origin/feature/login
```

Remember\:

- `main` is a local branch.
- `remotes/origin/main` is a remote-tracking branch.

## 8\. Creating a local branch from a remote branch

Suppose your teammate created this branch on GitHub\:

```text
origin/feature/payment
```

You want to work on it locally.

First, fetch the latest remote information\:

```bash
git fetch origin
```

Then create a local branch that tracks the remote branch\:

```bash
git switch --track origin/feature/payment
```

Git usually creates a local branch named `feature/payment` and configures its upstream as `origin/feature/payment`\.

Alternatively, specify the local branch name\:

```bash
git switch -c payment-work --track origin/feature/payment
```

Now\:

```text
Local branch: feature/payment
Upstream:     origin/feature/payment
```

You can inspect the tracking relationship using\:

```bash
git branch -vv
```

Example\:

```text
* feature/payment  e91f4b2 [origin/feature/payment] Add payment API
  main             a82d7c1 [origin/main] Initial setup
```

## 9\. Understanding upstream branches

An upstream branch is the branch that a local branch is configured to track.

For example\:

```text
Local branch: feature/login
Upstream:     origin/feature/login
```

This relationship helps Git determine the default remote branch for operations such as `git pull` and `git push`\.

### Set upstream while pushing

Suppose you created a local branch\:

```bash
git switch -c feature/login
```

Now push it for the first time\:

```bash
git push -u origin feature/login
```

The `-u` option sets the upstream tracking relationship.

After this, you can usually use\:

```bash
git push
git pull
```

without specifying the remote and branch each time.

You can also set upstream explicitly\:

```bash
git branch --set-upstream-to=origin/feature/login feature/login
```

This requires the remote-tracking reference to exist locally.

## 10\. Deleting remote branches

Deleting a local branch does not automatically delete the corresponding branch on GitHub or GitLab.

Suppose you have\:

```text
Local:  feature/login
Remote: origin/feature/login
```

Delete the remote branch with\:

```bash
git push origin --delete feature/login
```

Example output\:

```text
- [deleted] feature/login
```

This requests deletion of the branch from the remote repository.

If you also want to delete your local branch\:

```bash
git switch main
git branch -d feature/login
```

### Difference between local and remote deletion

| Command | What it deletes |
|--------|--------|
| `git branch -d feature/login` | Local branch |
| `git branch -D feature/login` | Local branch, forcefully |
| `git push origin --delete feature/login` | Remote branch |
| `git remote prune origin` | Stale remote-tracking references |

## 11\. Cleaning stale remote-tracking branches

Imagine your teammate deletes this branch from GitHub\:

```text
origin/feature/old-login
```

Your local Git repository may still show\:

```text
remotes/origin/feature/old-login
```

Why?

Because your local repository has not yet cleaned up the stale remote-tracking reference.

To remove stale references\:

```bash
git fetch --prune
```

Or\:

```bash
git remote prune origin
```

The difference\:

- `git fetch --prune` fetches remote updates and removes stale remote-tracking references.
- `git remote prune origin` removes stale remote-tracking references without performing a normal fetch.

**Important\:** These commands do not delete your local branches. They clean up references that represented branches deleted from the remote.

## 12\. Checking branch information

Git offers several useful commands for inspecting branch information.

### Show the current branch

```bash
git branch --show-current
```

### Show branches with their latest commit

```bash
git branch -v
```

### Show upstream tracking information

```bash
git branch -vv
```

### Show all branches merged into the current branch

```bash
git branch --merged
```

### Show all branches not merged into the current branch

```bash
git branch --no-merged
```

### Show the commit referenced by a branch

```bash
git rev-parse feature/login
```

### Show the commit history of a specific branch

```bash
git log feature/login --oneline
```

### Show the difference between two branches

```bash
git diff main feature/login
```

This compares the two branch tips.

## 13\. Renaming the default branch on GitHub or GitLab

Let's say your repository currently uses\:

```text
master
```

You want to use\:

```text
main
```

First, rename the local branch\:

```bash
git branch -m master main
```

Then push the new branch\:

```bash
git push -u origin main
```

Next, change the default branch in the hosting platform's repository settings.

Finally, after verifying that the new default branch works and updating any relevant branch protections, workflows, integrations, and collaborators, you can remove the old remote branch\:

```bash
git push origin --delete master
```

**Important\:** Do not delete the old remote default branch before changing the remote repository's default branch setting. GitHub and GitLab may prevent deletion of the current default branch.

Also, renaming a local branch does not automatically rename the remote branch.

## 14\. Branch management best practices

When working on professional projects, follow these practices\:

1. Use descriptive branch names.
2. Create a separate branch for each feature or bug fix.
3. Avoid developing unrelated features in the same branch.
4. Keep feature branches reasonably short-lived.
5. Regularly synchronize with the relevant base branch.
6. Avoid force-deleting branches unless you understand the consequences.
7. Delete merged branches when they are no longer needed.
8. Do not commit directly to protected production branches when team policy requires pull requests.
9. Configure upstream branches for convenient push and pull operations.
10. Coordinate branch renames and deletions with teammates.

### Recommended naming structure

```text
feature/user-authentication
feature/payment-gateway
feature/admin-dashboard

bugfix/login-validation
bugfix/database-connection

hotfix/payment-timeout

refactor/user-controller
docs/api-documentation
```

## 15\. Practical exercise: Complete branch management workflow

(Recommended practical lab)

Let's create a project and practice the branch lifecycle.

### Step 1 — Create a repository

```bash
mkdir git-branch-management
cd git-branch-management

git init
```

Create a file\:

```bash
echo "console.log('Main application');" > app.js
```

Commit it\:

```bash
git add .
git commit -m "Initial application setup"
```

### Step 2 — Create multiple branches

```bash
git switch -c feature/login
```

Make a change\:

```bash
echo "console.log('Login feature');" >> app.js
```

Commit\:

```bash
git add .
git commit -m "Add login feature"
```

Create another branch from `main`\:

```bash
git switch main
git switch -c feature/payment
```

Create a file\:

```bash
echo "console.log('Payment feature');" > payment.js
```

Commit\:

```bash
git add .
git commit -m "Add payment feature"
```

### Step 3 — Rename a branch

Rename the payment branch\:

```bash
git branch -m feature/payment feature/payment-gateway
```

Verify\:

```bash
git branch
```

### Step 4 — Inspect branch information

```bash
git branch -v
git branch --merged
git branch --no-merged
git log --graph --oneline --decorate --all
```

### Step 5 — Practice branch deletion

Switch to main\:

```bash
git switch main
```

Try deleting the login branch\:

```bash
git branch -d feature/login
```

Because the login branch has not been merged into `main`, Git should normally refuse this deletion.

Now understand the force-deletion command\:

```bash
git branch -D feature/login
```

This deletes the local branch reference even though its work has not been merged.

For this exercise, use it only after you have inspected the branch and confirmed that you do not need its unmerged work.

### Step 6 — Final inspection

```bash
git branch -a
git log --graph --oneline --decorate --all
```

You should now understand how to create, rename, inspect, and delete branches.

### Optional advanced practice: Remote branch management

If you have a GitHub repository available\:

```bash
git remote add origin YOUR_REPOSITORY_URL
git push -u origin main
```

Create a new branch\:

```bash
git switch -c feature/profile
```

Push it\:

```bash
git push -u origin feature/profile
```

List remote branches\:

```bash
git branch -r
```

Delete the remote branch\:

```bash
git push origin --delete feature/profile
```

Replace `YOUR_REPOSITORY_URL` with your actual repository URL.

## 16\. Common mistakes and troubleshooting

| Problem | Explanation / Solution |
|--------|--------|
| Cannot delete current branch | Switch to another branch first |
| `-d` refuses deletion | Branch is not considered merged; inspect it before deciding whether `-D` is appropriate |
| Remote branch not visible | Run `git fetch origin` |
| Local branch does not track remote | Configure upstream using `git branch --set-upstream-to` |
| Deleted remote branch still appears | Run `git fetch --prune` |
| Renamed local branch but old remote remains | Push the new name and update remote default settings before deleting the old branch |
| Cannot switch due to local changes | Commit, stash, or otherwise safely preserve the changes |

## 17\. Git branch management interview questions

**Q1. How do you create a new branch?**

```
git branch feature/login
```



**Q2. How do you create and switch to a branch in one command?**

```bash
git switch -c feature/login
```

**Q3. How do you rename a branch?**

```
git branch -m old-name new-name
```



**Q4. What is the difference between `git branch -d` and `git branch -D`?**

`-d` performs a safety check for merged work. `-D` forcibly deletes the local branch reference even when Git considers it unmerged.

**Q5. How do you delete a remote branch?**

```bash
git push origin --delete feature/login
```

**Q6. How do you list remote branches?**

```bash
git branch -r
```

**Q7. What is a remote-tracking branch?**

A local reference representing the state of a branch on a remote repository as last observed through remote updates.

**Q8. What is an upstream branch?**

A branch configured as the tracking reference for a local branch, commonly used as the default for push and pull operations.

**Q9. How do you clean up stale remote-tracking branches?**

```bash
git fetch --prune
```

**Q10. How do you see the latest commit of every local branch?**

```bash
git branch -v
```

**Q11. How do you see which branches have been merged into the current branch?**

```
git branch --merged
```



**Q12. Does deleting a local branch delete its remote branch?**

No. Local and remote branch deletion are separate operations.

**Q13. What does `git branch -vv` display?**

It displays local branches, their latest commits, and configured upstream tracking information.

**Q14. How do you create a local branch from an existing remote-tracking branch?**

```
git switch --track origin/feature/login
```



## 18\. Knowledge check

**Phase 10 quiz** / answered

[Submit answers] [Reset]

## 19\. Phase 10 final revision

| Topic | Important command |
|--------|--------|
| Create branch | `git branch name` |
| Create and switch | `git switch -c name` |
| Rename branch | `git branch -m old new` |
| Force rename | `git branch -M old new` |
| Safe deletion | `git branch -d name` |
| Force deletion | `git branch -D name` |
| List local branches | `git branch` |
| List remote branches | `git branch -r` |
| List all branches | `git branch -a` |
| Inspect upstream | `git branch -vv` |
| List merged branches | `git branch --merged` |
| List unmerged branches | `git branch --no-merged` |
| Create tracking branch | `git switch --track origin/name` |
| Set upstream | `git branch --set-upstream-to=origin/name` |
| Delete remote branch | `git push origin --delete name` |
| Clean stale references | `git fetch --prune` |

---

**Phase 10 complete — Git Branch Management**

### What you have learned so far

You have completed the first 10 phases of the Git, GitHub, and GitLab roadmap.

**Roadmap progress**

# 10%

10 completed phases out of 100.

### Next: Phase 11 — Git Merge

In Phase 11, we will cover\:

1. What is Git merge?
2. Why do we need merging?
3. How to merge one branch into another.
4. Fast-forward merge.
5. Three-way merge.
6. Merge commit.
7. Understanding merge history.
8. Practical feature-branch merging.
9. Common merge mistakes and troubleshooting.

[Continue to Phase 11]