# Phase 21: Git Push

(Phase 21 of 100) (Intermediate)

In this phase, we will learn how to upload local commits to a remote repository using Git Push.

This is one of the most frequently used Git operations in professional software development.

By the end of this phase, you should understand how to publish commits, push branches and tags, configure upstream branches, and troubleshoot push errors.

## 1\. What Is Git Push?

`git push` is a Git command used to send local commits and their required Git objects to a remote repository.

In simple words\:

**Git Push = Publish your local commits to a remote repository.**

Suppose you are developing a Node.js application.

You have made some changes\:

```
my-node-app/
│
├── controllers/
├── routes/
├── models/
├── app.js
└── package.json
```



You create a commit locally\:

```
git add .
git commit -m "Add authentication API"
```



At this point, the commit exists in your local repository.

It is not automatically available on GitHub.

To publish it, you use\:

```
git push origin main
```



Now Git attempts to send the necessary commits to the remote repository's `main` branch.

---

## 2\. Understanding the Git Push Workflow

Before understanding the command, let's understand the complete workflow.

**Working Directory**

You modify project files

git add

**Staging Area**

Select changes for the next commit

git commit

**Local Repository**

Your commit is saved locally

git push

**Remote Repository**

Your commits are published

### Important

Git Push sends commits, not simply a collection of changed files.

Git transfers the required Git objects and updates the destination branch reference when the push is accepted.

---

## 3\. Basic Syntax of Git Push

The basic syntax is\:

```
git push <remote-name> <branch-name>
```



Example\:

```
git push origin main
```



Let's understand each part.

| Part | Meaning |
|--------|--------|
| `git` | Execute Git |
| `push` | Publish commits |
| `origin` | Remote repository name |
| `main` | Destination branch |

This command attempts to push your local `main` branch to the remote branch named `main` on `origin`\.

### Another example

```
git push github development
```



This pushes your local `development` branch to the `development` branch on the remote named `github`\.

---

## 4\. Prerequisites Before Git Push

Before pushing, make sure you have\:

1. A Git repository initialized locally.
2. At least one local commit to publish.
3. A configured remote repository.
4. Permission to push to the remote repository.
5. Valid authentication.
6. A suitable destination branch.

Check your repository\:

```
git status
```



Check your commits\:

```
git log --oneline
```



Check your remotes\:

```
git remote -v
```



Check your current branch\:

```
git branch
```



If everything is configured correctly, you can push your commits.

---

## 5\. First Push to GitHub

Let's understand the most common first-push scenario.

Suppose you have a local project\:

```
my-nextjs-app/
```



You have initialized Git and created your first commit.

```
git init
git add .
git commit -m "Initial commit"
```



You have also created an empty GitHub repository\:

```
https://github.com/username/my-nextjs-app.git
```



### Step 1: Add the remote

```
git remote add origin https://github.com/username/my-nextjs-app.git
```



### Step 2: Check the current branch

```
git branch
```



Example\:

```
* main
```



If your current branch is `main`, continue.

### Step 3: Push the branch

```
git push origin main
```



Example output\:

```
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Writing objects: 100% (5/5), done.
To https://github.com/username/my-nextjs-app.git
 * [new branch]      main -> main
```



Your local commits are now published to GitHub.

(Push successful)

You can open your GitHub repository and verify the files and commit history.

---

## 6\. Understanding `git push -u`

You will frequently see this command\:

```
git push -u origin main
```



What does `-u` mean?

`-u` is shorthand for\:

```
--set-upstream
```



It establishes an upstream tracking relationship between your local branch and the remote branch.

For example\:

```
git push -u origin main
```



This configures your local `main` branch to track\:

```
origin/main
```



### Why is upstream tracking useful?

Without upstream tracking, you may need to specify the remote and branch every time\:

```
git push origin main
```



With upstream tracking configured, you can usually simply run\:

```
git push
```



Git knows which remote branch your local branch is configured to push to.

Similarly, you can often run\:

```
git pull
```



Git knows which remote branch to integrate from, subject to the branch's pull configuration.

### Verify upstream tracking

```
git branch -vv
```



Example output\:

```
* main abc1234 [origin/main] Initial commit
```



Here\:

- `main` is your local branch.
- `origin/main` is its upstream tracking branch.
- `abc1234` is the abbreviated commit hash.

**Important\:** Upstream tracking is configuration. It does not mean that your local branch automatically synchronizes with the remote.

---

## 7\. Pushing a New Branch

Suppose you are developing a login feature.

You create a new branch\:

```
git switch -c feature/login
```



You make changes\:

```
function login(username, password) {
    return username && password;
}

module.exports = { login };
```



Stage and commit\:

```
git add .
git commit -m "feat: add login functionality"
```



At this point, the branch exists locally.

It does not necessarily exist on GitHub yet.

To publish it\:

```
git push -u origin feature/login
```



This creates or updates the remote branch and configures upstream tracking.

Your remote repository will now contain\:

```
main
feature/login
```



### Verify remote branches

```
git branch -r
```



Possible output\:

```
origin/main
origin/feature/login
```



### Why do we use `-u` for a new branch?

Because Git may not know which remote branch should be associated with your new local branch.

The `-u` option establishes that relationship.

---

## 8\. Pushing Multiple Branches

Suppose your local repository has\:

```
main
development
feature/login
feature/payment
```



You can push each branch separately\:

```
git push origin main

git push origin development

git push origin feature/login

git push origin feature/payment
```



Alternatively, if you need to publish all local branches\:

```
git push --all origin
```



This pushes all local branches to the remote.

### Important distinction

```
git push
```



Pushes the current branch according to its configured upstream or push configuration.

```
git push --all origin
```



Pushes all local branches to `origin`\.

It does not automatically publish all tags.

---

## 9\. Pushing Tags

A tag is a Git reference used to mark a specific commit.

Tags are commonly used for software releases.

For example\:

```
v1.0.0
v1.1.0
v2.0.0
```



Suppose you create a tag\:

```
git tag v1.0.0
```



Check your tags\:

```
git tag
```



Output\:

```
v1.0.0
```



### Push a specific tag

```
git push origin v1.0.0
```



### Push all tags

```
git push origin --tags
```



### Push an annotated tag

Create an annotated tag\:

```
git tag -a v1.1.0 -m "Version 1.1.0 release"
```



Push it\:

```
git push origin v1.1.0
```



### Lightweight vs annotated tags

| Lightweight Tag | Annotated Tag |
|--------|--------|
| Simple reference to a commit | Full Git tag object |
| No tag message or tagger metadata | Includes tagger information, date and message |
| Suitable for temporary or simple labels | Commonly used for releases |

We will explore tags and versioning in greater detail in Phase 34 and Phase 66.

---

## 10\. Understanding `git push --delete`

Suppose you have a remote branch\:

```
origin/feature/login
```



You have completed the feature and merged it into `main`\.

You want to delete the remote branch.

Use\:

```
git push origin --delete feature/login
```



This deletes the branch from the remote repository.

Example\:

```
- [deleted]         feature/login
```



### Important distinction

Delete a local branch\:

```
git branch -d feature/login
```



Delete a remote branch\:

```
git push origin --delete feature/login
```



These are two different operations.

Deleting a remote branch does not automatically delete your local branch.

---

## 11\. Understanding `git push --force`

Sometimes Git rejects a push because the remote branch has commits that your local branch does not contain.

A developer may be tempted to use\:

```
git push --force
```



This forces the remote branch reference to be updated, potentially discarding remote commits from that branch's visible history.

### Example

Remote branch\:

```
A --- B --- C
```



Your local branch\:

```
A --- B --- D
```



The histories have diverged.

A normal push is rejected because updating the remote from `C` to `D` would not be a fast-forward update.

Using\:

```
git push --force origin main
```



may move the remote branch from `C` to `D`, making commit `C` no longer reachable through that branch.

This can overwrite another developer's work.

(Use with caution)

### Why is force push dangerous?

Consider a team\:

- Developer A pushes commit `C`\.
- Developer B has a different local history.
- Developer B force-pushes commit `D`\.

Now the remote branch may no longer point to the history containing `C`\.

Other developers may need to recover or reconcile the overwritten history.

Do not force-push shared branches without understanding the consequences and coordinating with your team.

---

## 12\. Understanding `git push --force-with-lease`

A safer alternative is\:

```
git push --force-with-lease origin main
```



This tells Git to update the remote branch only if its current value matches the remote-tracking information your local repository expects.

In other words, Git checks whether the remote branch has moved unexpectedly since your last observation.

### Example

Your local repository believes\:

```
origin/main -> C
```



You rewrite your local history and want to push\:

```
A --- B --- D
```



But another developer has pushed\:

```
A --- B --- C --- E
```



Your remote-tracking information may still say the remote is at `C`\.

With\:

```
git push --force-with-lease origin main
```



Git detects that the actual remote is at `E`, not `C`, and normally rejects the update.

This helps prevent accidentally overwriting commits you have not accounted for.

### Force vs Force-with-lease

| `--force` | `--force-with-lease` |
|--------|--------|
| Forces the reference update | Checks an expected remote state first |
| Can overwrite unseen remote changes | Helps protect against overwriting unexpected changes |
| More dangerous | Generally safer |
| Requires caution | Still requires caution |

**Important\:** `--force-with-lease` is not a guarantee of safety in every configuration. In particular, explicit expected-value forms provide stronger control than relying on a remote-tracking reference that another background fetch might update.

For example\:

```
git push \
  --force-with-lease=refs/heads/main:<expected-commit> \
  origin HEAD:main
```



Replace `<expected-commit>` with the exact commit ID you expect the remote branch to point to.

---

## 13\. Understanding Non-Fast-Forward Push Rejection

This is one of the most common Git errors.

Example\:

```
! [rejected] main -> main (non-fast-forward)
error: failed to push some refs
```



### Why does it happen?

Suppose the remote repository has\:

```
A --- B --- C
```



But your local repository has\:

```
A --- B --- D
```



Your local branch does not contain commit `C`\.

A normal push would move the remote branch from `C` to `D`, discarding the branch's path through `C`\.

Git rejects this to protect existing remote history.

### Solution

First, retrieve the remote changes\:

```
git fetch origin
```



Inspect the differences\:

```
git log --oneline --graph --all
```



Then integrate the remote changes.

For example, merge\:

```
git merge origin/main
```



Resolve conflicts if necessary and create the merge commit if required.

Then push\:

```
git push origin main
```



You can also use rebase\:

```
git rebase origin/main
```



After successful integration\:

```
git push origin main
```



We will study Git Fetch in Phase 22 and Git Rebase in Phase 53.

---

## 14\. Understanding `git push --dry-run`

Sometimes you want to check what a push would do without actually updating the remote.

Use\:

```
git push --dry-run origin main
```



This simulates the push operation and reports what Git would attempt.

It is useful when\:

- Checking which references would be updated.
- Verifying push configuration.
- Testing a push before publishing.

**Important\:** A dry run does not guarantee that a later real push will succeed. Remote state and permissions can change between the two operations.

---

## 15\. Understanding `git push --set-upstream` vs `git push -u`

These commands are equivalent\:

```
git push -u origin main
```



```
git push --set-upstream origin main
```



Both configure upstream tracking.

You can use either form.

For readability, many developers use `-u` because it is shorter.

---

## 16\. Understanding Push Default Configuration

Git provides a configuration option called\:

```
git config --global push.default simple
```



This controls the default behavior of `git push` when you do not explicitly specify a refspec.

Common values\:

| Value | Meaning |
|--------|--------|
| `simple` | Push the current branch to its upstream branch, with matching branch names |
| `current` | Push the current branch to a branch of the same name |
| `upstream` | Push the current branch to its configured upstream |
| `matching` | Push all local branches that have matching branch names on the remote |
| `nothing` | Refuse to push unless a refspec is explicitly provided |

The default in modern Git is generally `simple`\.

You can inspect your current configuration\:

```
git config --get push.default
```



If it returns nothing, the setting may not be explicitly configured, and Git uses its built-in default.

---

## 17\. Understanding `git push origin HEAD`

You may see this command\:

```
git push origin HEAD
```



Here, `HEAD` refers to the currently checked-out commit.

Git uses the current branch name as the destination branch when pushing this form.

For example, if you are currently on\:

```
feature/payment
```



Then\:

```
git push origin HEAD
```



pushes the current branch to the corresponding branch on `origin`\.

For an explicit destination, you can use\:

```
git push origin HEAD:feature/payment
```



The general refspec syntax is\:

```
<source>:<destination>
```



For example\:

```
git push origin local-branch:remote-branch
```



This allows you to push one local branch to a differently named remote branch.

Be careful when using explicit refspecs because you can update a different remote branch than the one you are currently working on.

---

## 18\. Understanding Common Git Push Errors

### Error 1: No upstream branch

Example\:

```
fatal: The current branch feature/login has no upstream branch.
```



Reason\:

Your local branch is not configured to track a remote branch.

Solution\:

```
git push -u origin feature/login
```



### Error 2: Authentication failed

Example\:

```
remote: Invalid username or token.
fatal: Authentication failed
```



Possible reasons\:

- Invalid access token.
- Expired token.
- Incorrect credentials.
- Missing repository permissions.

Solution\:

Verify your credentials and authentication configuration.

### Error 3: Permission denied

Example\:

```
remote: Permission to username/my-app.git denied.
fatal: unable to access remote repository
```



Possible reasons\:

- You do not have write permission.
- You are authenticated using the wrong account.
- The repository is private and your account lacks access.

### Error 4: Non-fast-forward rejection

Example\:

```
! [rejected] main -> main (non-fast-forward)
```



Solution\:

Fetch the remote changes, integrate them, and retry the push.

```
git fetch origin
git merge origin/main
git push origin main
```



### Error 5: Remote contains work that you do not have locally

This can happen when someone initializes the remote with a README or creates commits on the hosting platform.

Your local history may be unrelated to the remote history.

You need to retrieve and reconcile the histories before pushing.

One possible approach, when the histories are intentionally separate, is\:

```
git fetch origin
git merge origin/main --allow-unrelated-histories
```



Resolve any conflicts, commit the merge if required, and push.

Avoid using `--allow-unrelated-histories` unless you understand why the two histories are unrelated.

---

## 19\. Complete Practical Exercise: Push a Next.js Project

Let's perform a realistic exercise.

### Step 1: Create a project

```
mkdir git-push-practice
cd git-push-practice
```



### Step 2: Initialize Git

```
git init
```



### Step 3: Create `app.js`

```
const appName = "Git Push Practice";

function startApp() {
    console.log(`Starting ${appName}`);
}

startApp();
```



### Step 4: Create the first commit

```
git add .
git commit -m "Initial commit"
```



### Step 5: Create an empty GitHub repository

Repository name\:

```
git-push-practice
```



Do not initialize it with a README or another file for this exercise.

### Step 6: Add the remote

```
git remote add origin https://github.com/username/git-push-practice.git
```



### Step 7: Push the main branch

```
git push -u origin main
```



### Step 8: Create a feature branch

```
git switch -c feature/dashboard
```



### Step 9: Modify `app.js`

```
const appName = "Git Push Practice";

function startApp() {
    console.log(`Starting ${appName}`);
}

function openDashboard() {
    console.log("Dashboard opened");
}

startApp();
openDashboard();
```



### Step 10: Commit your changes

```
git add .
git commit -m "feat: add dashboard functionality"
```



### Step 11: Push the feature branch

```
git push -u origin feature/dashboard
```



### Step 12: Verify remote branches

```
git branch -r
```



Expected output\:

```
origin/main
origin/feature/dashboard
```



### Step 13: Create a tag

```
git tag -a v1.0.0 -m "First release"
```



### Step 14: Push the tag

```
git push origin v1.0.0
```



### Step 15: Inspect your repository

```
git log --oneline --all --decorate
git branch -a
git tag
git remote -v
```



You have now practiced pushing\:

- Your main branch.
- A new feature branch.
- A release tag.

---

## 20\. Important Git Push Commands Revision

| Command | Purpose |
|--------|--------|
| `git push origin main` | Push local main to remote main |
| `git push -u origin main` | Push and configure upstream |
| `git push` | Push according to configured upstream/push settings |
| `git push origin feature/login` | Push a feature branch |
| `git push --all origin` | Push all local branches |
| `git push origin v1.0.0` | Push a specific tag |
| `git push origin --tags` | Push all tags |
| `git push origin --delete branch-name` | Delete a remote branch |
| `git push --force origin main` | Force-update the remote branch |
| `git push --force-with-lease origin main` | Force-update with an expected-state check |
| `git push --dry-run origin main` | Simulate a push |
| `git push --set-upstream origin main` | Set upstream tracking |
| `git push origin HEAD` | Push the current branch to the corresponding remote branch |

---

## 21\. Interview Questions and Answers

**Q1. What is Git Push?**

Git Push is a command that publishes local commits and their required Git objects to a remote repository.

**Q2. What is the difference between `git push` and `git push -u`?**

`git push` uses the configured upstream or push configuration. `git push -u` also establishes an upstream tracking relationship.

**Q3. What does upstream mean in Git?**

An upstream branch is the branch configured as the tracking reference for a local branch, commonly used as its default pull source and push destination.

**Q4. How do you push a newly created branch?**

```
git push -u origin feature/login
```



**Q5. What is a non-fast-forward push rejection?**

It occurs when the remote branch cannot be updated through a fast-forward operation because the proposed update does not contain the remote branch's current history.

**Q6. What is the difference between `--force` and `--force-with-lease`?**

`--force` forces a reference update. `--force-with-lease` checks an expected remote state before updating, helping prevent accidental overwrites.

**Q7. How do you push all local branches?**

```
git push --all origin
```



**Q8. How do you push all tags?**

```
git push origin --tags
```



**Q9. How do you delete a remote branch?**

```
git push origin --delete feature/login
```



**Q10. Does Git Push upload uncommitted changes?**

No. Git Push publishes commits. You must stage and commit your changes before they can be pushed.

**Q11. What happens if you push a branch without upstream tracking?**

Git may ask you to specify the destination or configure an upstream branch.

**Q12. What is `git push --dry-run`?**

It simulates a push operation without actually updating remote references.

**Q13. Can you push a local branch to a remote branch with a different name?**

Yes. You can use a refspec\:

```
git push origin local-branch:remote-branch
```



---

## 22\. Knowledge Check

**Test your understanding** (/ answered)

---

## 23\. Final Revision

You should now understand\:

- What Git Push does.
- How local commits are published to remote repositories.
- How to push the `main` branch.
- How to push newly created feature branches.
- Why upstream tracking is important.
- How to push multiple branches and tags.
- How to delete remote branches.
- The difference between force push and force-with-lease.
- How to troubleshoot non-fast-forward errors.
- How to simulate a push using `--dry-run`\.

**Remember this professional workflow\:**

```
git status

git add .

git commit -m "feat: add new feature"

git push
```



Once upstream tracking is configured, this is a common everyday Git workflow.

---

## Next: Phase 22 – Git Fetch

In the next phase, we will learn\:

1. What is Git Fetch?
2. How Git Fetch works internally.
3. `git fetch origin`\.
4. Fetching a specific branch.
5. Fetching all remotes.
6. Fetching tags.
7. Understanding `FETCH_HEAD`\.
8. Remote-tracking branch updates.
9. Difference between Fetch and Pull.
10. Inspecting fetched changes before merging.
11. Fetch and prune.
12. Real-world team collaboration workflows.

**Phase 21 completed.**

Continue with **"OK phase 22"** when you're ready.