# Phase 22: Git Fetch

(Phase 22 of 100) (Intermediate)

In Phase 21, we learned how to publish local commits to a remote repository using `git push`\.

Now we will learn the opposite side of remote synchronization: **Git Fetch**\.

Git Fetch is particularly important when working in a team because it allows you to retrieve other developers' changes without immediately modifying your current working branch.

By the end of this phase, you will understand how to fetch remote branches, inspect incoming changes, fetch tags, use `FETCH_HEAD`, and manage remote-tracking branches.

## 1\. What Is Git Fetch?

`git fetch` is a Git command used to download new commits, objects, and references from a remote repository into your local repository.

In simple words\:

**Git Fetch = Retrieve the latest remote changes without automatically merging them into your current local branch.**

Suppose you and another developer are working on the same project.

Your colleague pushes a new commit to GitHub\:

```
Remote main:

A --- B --- C --- D
```



But your local repository still has\:

```
Local main:

A --- B --- C
```



You want to retrieve the latest remote changes.

Execute\:

```
git fetch origin
```



After fetching\:

```
Local main:

A --- B --- C

Remote-tracking branch:

A --- B --- C --- D
               origin/main
```



Your local `main` branch has not moved.

However, your local reference `origin/main` now points to the latest fetched remote commit.

This is the most important concept of Git Fetch.

---

## 2\. Why Do We Need Git Fetch?

Imagine you are developing a Node.js application with three developers.

- Developer A works on authentication.
- Developer B works on the dashboard.
- Developer C works on the payment API.

Developer B pushes some changes to GitHub.

You want to know what Developer B has changed before integrating those changes into your local branch.

You can use\:

```
git fetch origin
```



Then inspect the changes\:

```
git log --oneline main..origin/main
```



You can also inspect the actual code differences\:

```
git diff main origin/main
```



Only after reviewing the changes do you decide whether to merge or rebase them.

### Main benefits of Git Fetch

1. Retrieves changes from remote repositories.
2. Updates remote-tracking branches.
3. Allows you to inspect incoming commits.
4. Does not automatically merge changes into your current branch.
5. Helps prevent unexpected changes to your working branch.
6. Supports safe collaboration in development teams.

---

## 3\. Understanding How Git Fetch Works

Let's understand the process step by step.

Suppose your remote repository has\:

```
A --- B --- C --- D
```



Your local repository currently has\:

```
A --- B --- C
```



You execute\:

```
git fetch origin
```



Git performs the following operations\:

1. Contacts the remote repository.
2. Determines which objects and references are needed.
3. Downloads missing Git objects.
4. Updates the corresponding remote-tracking references.
5. Records fetch-related information, including `FETCH_HEAD`\.

After fetching\:

```
Local main:

A --- B --- C

origin/main:

A --- B --- C --- D
```



Notice that your local `main` is still at `C`\.

Your remote-tracking reference has moved to `D`\.

### Important

Git Fetch does not automatically\:

- Merge changes into your current branch.
- Create a merge commit.
- Change your current branch.
- Modify your tracked working-directory files.

It retrieves remote data and updates remote-tracking information.

---

## 4\. Basic Syntax of Git Fetch

Basic syntax\:

```
git fetch <remote-name>
```



Example\:

```
git fetch origin
```



Here\:

| Part | Meaning |
|--------|--------|
| `git` | Execute Git |
| `fetch` | Retrieve remote changes |
| `origin` | Remote repository name |

### Fetch from another remote

If you have\:

```
origin
upstream
backup
```



You can fetch from each remote separately\:

```
git fetch origin
```



```
git fetch upstream
```



```
git fetch backup
```



Each command retrieves information from the specified remote.

---

## 5\. Fetching All Remote Branches

Suppose your GitHub repository has\:

```
main
development
feature/login
feature/payment
```



You want to retrieve updates from all branches configured for fetching from `origin`\.

Use\:

```
git fetch origin
```



By default, Git fetches references according to the remote's fetch configuration.

For a typical remote configured by cloning or `git remote add`, this includes the configured remote branches.

Check remote-tracking branches\:

```
git branch -r
```



Example\:

```
origin/main
origin/development
origin/feature/login
origin/feature/payment
```



**Important\:** Fetching a remote branch does not automatically create a corresponding local development branch.

For example, fetching\:

```
origin/feature/login
```



does not necessarily create\:

```
feature/login
```



as a local branch.

You can create one separately\:

```
git switch --track origin/feature/login
```



---

## 6\. Fetching a Specific Branch

Sometimes you only want to fetch a particular branch.

For example\:

```
git fetch origin development
```



This fetches the specified branch from `origin`\.

Git records the fetched result in `FETCH_HEAD`\.

However, this command does not necessarily update the normal remote-tracking reference `origin/development` in the same way as a regular `git fetch origin` using the remote's configured refspec.

If you want to explicitly fetch the branch into its corresponding remote-tracking reference, use\:

```
git fetch origin development:refs/remotes/origin/development
```



For normal daily development, fetching the remote as a whole is usually simpler\:

```
git fetch origin
```



### Difference

| Command | Behavior |
|--------|--------|
| `git fetch origin` | Fetches according to the configured remote refspecs |
| `git fetch origin development` | Fetches the specified branch, recording its result in `FETCH_HEAD` |
| `git fetch origin development:refs/remotes/origin/development` | Explicitly updates the specified remote-tracking reference |

---

## 7\. Fetching from All Remotes

Suppose your project has multiple remotes\:

```
origin
upstream
backup
```



You want to fetch updates from all configured remotes.

Use\:

```
git fetch --all
```



This fetches from all configured remotes.

You can combine it with pruning\:

```
git fetch --all --prune
```



This\:

1. Fetches from all configured remotes.
2. Updates their remote-tracking references.
3. Removes stale remote-tracking references for deleted remote branches.

### Important

`git fetch --all` does not mean fetching every branch regardless of configuration. It fetches according to the configured fetch refspecs for each remote.

---

## 8\. Understanding Remote-Tracking Branches

This is one of the most important concepts in Git Fetch.

Suppose you have\:

```
Local branches:

main
development
feature/login
```



And remote-tracking branches\:

```
origin/main
origin/development
origin/feature/login
```



A remote-tracking branch represents the state of a remote branch as last observed by your local repository.

### Before Fetch

```
Remote main:              A --- B --- C --- D

Local main:               A --- B --- C

Local origin/main:        A --- B --- C
```



### After Fetch

```
Remote main:              A --- B --- C --- D

Local main:               A --- B --- C

Local origin/main:        A --- B --- C --- D
```



Only the remote-tracking reference moves.

### Commands to inspect remote-tracking branches

List remote-tracking branches\:

```
git branch -r
```



List all branches\:

```
git branch -a
```



Inspect tracking information\:

```
git branch -vv
```



Inspect the remote branch history\:

```
git log origin/main --oneline
```



---

## 9\. Understanding `FETCH_HEAD`

`FETCH_HEAD` is a special file maintained by Git inside the `.git` directory.

Its path is generally\:

```
.git/FETCH_HEAD
```



It records information about the references fetched during the most recent fetch operation.

For example, after executing\:

```
git fetch origin
```



You can inspect it\:

```
cat .git/FETCH_HEAD
```



Example output\:

```
abc1234... branch 'main' of https://github.com/user/my-app
def5678... branch 'development' of https://github.com/user/my-app
```



The exact content and formatting depend on what was fetched.

### Why is FETCH\_HEAD useful?

It allows Git to identify the commit fetched by the most recent fetch operation.

For example, you can inspect it\:

```
git log FETCH_HEAD --oneline
```



Or compare it with your current branch\:

```
git diff HEAD FETCH_HEAD
```



You can also merge the fetched result\:

```
git merge FETCH_HEAD
```



### Important distinction

`FETCH_HEAD` is not the same as `origin/main`\.

| FETCH\_HEAD | origin/main |
|--------|--------|
| Records fetched references from the latest fetch | Remote-tracking reference for remote main |
| Can contain information about multiple fetched refs | Represents one particular remote branch |
| Updated by subsequent fetch operations | Updated when the corresponding remote-tracking reference is fetched |
| Located in `.git/FETCH_HEAD` | Stored as a Git reference |

A normal fetch can overwrite the previous `FETCH_HEAD` information.

---

## 10\. Inspecting Changes After Fetch

One of the biggest advantages of Git Fetch is that you can review remote changes before integrating them.

Suppose\:

```
Local main: A --- B --- C

origin/main: A --- B --- C --- D --- E
```



You fetch\:

```
git fetch origin
```



Now you can inspect incoming changes.

### A. View incoming commits

```
git log main..origin/main --oneline
```



This shows commits reachable from `origin/main` that are not reachable from your local `main`\.

Example\:

```
e5f6789 Add payment API
d4e5678 Fix dashboard bug
```



### B. View code differences

```
git diff main origin/main
```



This displays the code differences between your local branch and the remote-tracking branch.

### C. View a summary of changes

```
git diff --stat main origin/main
```



Example\:

```
controllers/paymentController.js | 45 +++++++++
routes/paymentRoutes.js          | 12 +++
2 files changed, 57 insertions(+)
```



### D. Inspect commit details

```
git show origin/main
```



### E. Visualize history

```
git log --oneline --graph --decorate --all
```



This helps you understand how local and remote histories differ.

---

## 11\. Understanding `git fetch --prune`

Suppose a developer creates a branch\:

```
feature/payment
```



You fetch it\:

```
git fetch origin
```



Your local repository now has\:

```
origin/feature/payment
```



Later, the developer deletes the branch from GitHub.

Your local repository may still display\:

```
origin/feature/payment
```



This is a stale remote-tracking reference.

To remove it\:

```
git fetch --prune
```



Or\:

```
git fetch origin --prune
```



### What does prune do?

It removes remote-tracking references for branches that no longer exist on the remote.

### Example

Before pruning\:

```
origin/main
origin/development
origin/feature/payment
```



After pruning, if `feature/payment` was deleted remotely\:

```
origin/main
origin/development
```



### Important

Pruning does not delete your local branch\:

```
feature/payment
```



It only removes the stale remote-tracking reference\:

```
origin/feature/payment
```



---

## 12\. Understanding `git fetch --tags`

Git tags are references that identify specific commits, commonly for software releases.

Suppose the remote repository contains\:

```
v1.0.0
v1.1.0
v2.0.0
```



To fetch tags from a remote\:

```
git fetch origin --tags
```



This fetches tags from the remote.

### List tags

```
git tag
```



### Inspect a tag

```
git show v1.0.0
```



### Important distinction

A normal fetch generally retrieves tags that point to commits being fetched, subject to your configuration.

Using\:

```
git fetch origin --tags
```



explicitly requests all tags from the remote, rather than relying only on automatic tag following.

---

## 13\. Understanding `git fetch --depth`

Git supports shallow repositories.

A shallow clone retrieves only a limited portion of the repository's history.

For example\:

```
git clone --depth 1 https://github.com/username/my-app.git
```



This creates a shallow clone with limited history.

If you later need more history, you can deepen the repository.

Example\:

```
git fetch --deepen=5 origin
```



This attempts to retrieve five more commits of history beyond the current shallow boundary.

You can also unshallow a repository\:

```
git fetch --unshallow origin
```



This retrieves the remaining reachable history from the remote, when supported by the remote.

### When is this useful?

- Large repositories.
- CI/CD pipelines.
- Faster initial cloning.
- Projects where complete history is unnecessary.

We will explore shallow clones and partial clones further in Phase 64.

---

## 14\. Understanding `git fetch --dry-run`

Sometimes you want to check what Git would fetch without actually downloading and updating references.

Use\:

```
git fetch --dry-run origin
```



This performs a dry-run fetch operation.

It can help you preview remote updates.

**Note\:** It does not guarantee that the remote state will remain unchanged until your next actual fetch.

---

## 15\. Understanding `git fetch` vs `git pull`

This is a very important interview question.

Both commands retrieve changes from a remote repository, but they behave differently.

### Git Fetch

```
git fetch origin
```



- Downloads remote changes.
- Updates remote-tracking references.
- Does not automatically integrate changes into your current branch.
- Allows you to inspect changes first.

### Git Pull

```
git pull origin main
```



- Fetches remote changes.
- Integrates them into the current branch.
- Integration generally uses merge or rebase depending on configuration and options.

### Visual comparison

**Git Fetch**

Remote Repository

**git fetch**

Remote-tracking branch updated

Local working branch stays unchanged

---

**Git Pull**

Remote Repository

**Fetch + Integrate**

Current local branch updated

Through merge or rebase

### Comparison table

| Feature | Fetch | Pull |
|--------|--------|--------|
| Downloads remote changes | Yes | Yes |
| Updates remote-tracking references | Yes | Yes |
| Automatically integrates into current branch | No | Yes |
| Changes current branch | No automatic change | Usually yes |
| Allows inspection before integration | Yes | Not by default |
| Suitable for cautious review | Yes | Yes, but integration happens immediately |

**Remember\:**

```
git pull = git fetch + integration
```



The integration step can be a merge or rebase, depending on configuration and options.

We will study Git Pull in detail in Phase 23.

---

## 16\. Understanding Fetch with Multiple Remotes

Suppose your project has\:

```
origin
upstream
backup
```



You can fetch each remote separately\:

```
git fetch origin
git fetch upstream
git fetch backup
```



Or fetch from all configured remotes\:

```
git fetch --all
```



### Real-world open-source example

You fork an open-source project.

Your remotes\:

```
origin    -> Your fork
upstream  -> Original project
```



The original project receives new commits.

You want to retrieve those commits\:

```
git fetch upstream
```



Git updates your local remote-tracking references\:

```
upstream/main
upstream/development
```



Now inspect the original project's changes\:

```
git log main..upstream/main --oneline
```



You can then integrate the changes into your local branch when ready.

This workflow is common in open-source development.

---

## 17\. Understanding Fetch Refspecs

This is a more advanced Git concept.

A refspec tells Git which references to fetch and where to store them locally.

General syntax\:

```
<src>:<dst>
```



Example\:

```
git fetch origin main:refs/remotes/origin/main
```



Here\:

- `main` is the source branch on the remote.
- `refs/remotes/origin/main` is the local destination reference.

A common fetch refspec in `.git/config` is\:

```
[remote "origin"]
    url = https://github.com/username/my-app.git
    fetch = +refs/heads/*:refs/remotes/origin/*
```



This tells Git to fetch remote branches and map them to corresponding local remote-tracking references.

### Why is the `+` used?

The leading `+` allows certain non-fast-forward updates to the destination reference during fetching.

This is important because a remote branch can sometimes be rewritten, such as after a force push.

For remote-tracking branches, Git must be able to reflect the new remote state.

---

## 18\. Practical Exercise: Git Fetch with GitHub

Let's perform a real exercise.

You need two repositories or two local clones of the same GitHub repository.

For simplicity, use the repository you created in Phase 21.

### Step 1: Clone the repository into a second directory

```
git clone https://github.com/username/git-push-practice.git git-fetch-practice
```



Now you have\:

```
git-push-practice/
git-fetch-practice/
```



Both directories contain independent local Git repositories connected to the same GitHub repository.

### Step 2: Open the original project

```
cd git-push-practice
```



Create a file named\:

```
dashboard.js
```



Add\:

```
function dashboard() {
    console.log("Dashboard loaded");
}

module.exports = dashboard;
```



### Step 3: Commit and push

```
git add .
git commit -m "feat: add dashboard module"
git push
```



### Step 4: Open the second clone

```
cd ../git-fetch-practice
```



Check the current branch\:

```
git branch
```



### Step 5: Inspect remote-tracking information before fetching

```
git log --oneline origin/main
```



Assuming the remote's main branch is being tracked, you should see its last fetched history, which may not yet include the new commit.

### Step 6: Fetch remote changes

```
git fetch origin
```



### Step 7: Inspect the latest remote-tracking history

```
git log --oneline origin/main
```



Now you should see the new commit.

### Step 8: Inspect incoming commits

```
git log main..origin/main --oneline
```



Expected result should include\:

```
<commit-hash> feat: add dashboard module
```



### Step 9: Inspect the code differences

```
git diff main origin/main
```



You should see the new `dashboard.js` file.

### Step 10: Integrate the changes

For this exercise, use\:

```
git merge origin/main
```



Now your local `main` branch includes the fetched changes.

### Step 11: Verify

```
git status
git log --oneline --graph --all
```



You have successfully retrieved, inspected, and integrated remote changes.

---

## 19\. Common Git Fetch Errors

### Error 1: Could not resolve host

Example\:

```
fatal: unable to access 'https://github.com/...':
Could not resolve host: github.com
```



Possible causes\:

- Internet connection problem.
- DNS issue.
- Network restrictions.
- Proxy or VPN configuration.

Check your internet connection and remote URL.

### Error 2: Authentication failed

Example\:

```
fatal: Authentication failed
```



Possible causes\:

- Invalid credentials.
- Expired personal access token.
- Incorrect account.
- Missing repository permissions.

Verify your authentication configuration.

### Error 3: Remote origin not found

Example\:

```
fatal: 'origin' does not appear to be a git repository
```



Possible causes\:

- Remote name is incorrect.
- Remote has not been configured.
- Remote URL is invalid.

Check\:

```
git remote -v
```



Add the remote if necessary\:

```
git remote add origin https://github.com/username/my-app.git
```



### Error 4: Not a Git repository

Example\:

```
fatal: not a git repository (or any of the parent directories): .git
```



You are executing the command outside a Git repository.

Navigate into your project\:

```
cd my-app
```



Then execute\:

```
git fetch origin
```



---

## 20\. Important Git Fetch Commands Revision

| Command | Purpose |
|--------|--------|
| `git fetch origin` | Fetch from origin |
| `git fetch upstream` | Fetch from upstream |
| `git fetch --all` | Fetch from all configured remotes |
| `git fetch origin main` | Fetch a specific branch |
| `git fetch origin --prune` | Fetch and remove stale tracking references |
| `git fetch --all --prune` | Fetch all remotes and prune stale references |
| `git fetch origin --tags` | Fetch tags |
| `git fetch --dry-run origin` | Simulate fetching |
| `git fetch --deepen=5 origin` | Deepen shallow history |
| `git fetch --unshallow origin` | Retrieve remaining reachable history |
| `git branch -r` | List remote-tracking branches |
| `git log main..origin/main` | Inspect incoming commits |
| `git diff main origin/main` | Compare local and remote-tracking branches |
| `git log FETCH_HEAD` | Inspect fetched commit history |
| `git merge FETCH_HEAD` | Integrate the fetched result |

---

## 21\. Interview Questions and Answers

**Q1. What is Git Fetch?**

Git Fetch downloads remote objects and references into your local repository without automatically integrating them into your current branch.

**Q2. Does Git Fetch modify the working directory?**

No. A normal fetch does not automatically modify your tracked working-directory files or integrate changes into your current branch.

**Q3. What is the difference between `git fetch` and `git pull`?**

Fetch retrieves remote changes without automatically integrating them. Pull retrieves changes and integrates them into the current branch through merge or rebase.

**Q4. What is a remote-tracking branch?**

It is a local reference that represents the state of a branch on a remote repository as last fetched.

**Q5. What is `FETCH_HEAD`?**

It is a file inside the Git directory that records information about references fetched during the most recent fetch operation.

**Q6. How do you fetch from all configured remotes?**

```
git fetch --all
```



**Q7. How do you fetch a specific branch?**

```
git fetch origin development
```



**Q8. How do you remove stale remote-tracking branches?**

```
git fetch --prune
```



**Q9. How do you inspect incoming commits after fetching?**

```
git log main..origin/main --oneline
```



**Q10. Does Git Fetch create local branches automatically for every remote branch?**

No. It updates remote-tracking references. You can create a local tracking branch separately using `git switch --track`\.

**Q11. What does `git fetch --tags` do?**

It explicitly fetches tags from the remote repository.

**Q12. What does `git fetch --unshallow` do?**

It attempts to retrieve the remaining reachable history from the remote to convert a shallow repository into a complete-history repository.

**Q13. Can you merge fetched changes without using Git Pull?**

Yes.

```
git fetch origin
git merge origin/main
```



This gives you control over the inspection and integration steps.

---

## 22\. Knowledge Check

**Test your understanding** (/ answered)

---

## 23\. Final Revision

After completing Phase 22, you should understand\:

- What Git Fetch is and why developers use it.
- How Git Fetch works internally.
- How to fetch from one or multiple remotes.
- How to fetch specific branches and tags.
- What remote-tracking branches are.
- What `FETCH_HEAD` represents.
- How to inspect incoming commits and code changes.
- How to remove stale remote-tracking references.
- How shallow repositories can be deepened.
- The difference between Git Fetch and Git Pull.

**Most important concept\:**

```
git fetch origin
```



Retrieves remote changes and updates your remote-tracking references without automatically merging those changes into your current local branch.

---

## Next: Phase 23 – Git Pull

In the next phase, we will cover\:

1. What is Git Pull?
2. How Git Pull works internally.
3. `git pull origin main`\.
4. Understanding Fetch + Merge.
5. Git Pull with Rebase.
6. `git pull --rebase`\.
7. `git pull --ff-only`\.
8. Configuring `pull.rebase`\.
9. Pulling specific branches.
10. Handling pull conflicts.
11. Pulling before pushing.
12. Real-world team collaboration workflows.

(Phase 22 completed)

Continue with **"OK phase 23"** when you're ready.