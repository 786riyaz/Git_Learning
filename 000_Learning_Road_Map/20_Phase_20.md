# Phase 20: Git Remote Commands

(Phase 20 of 100) (Intermediate)

In Phase 19, we learned what remote repositories are, why they are needed, and how local repositories communicate with remote repositories.

In this phase, we will study Git remote commands in greater detail and learn how to manage multiple remotes in real-world development.

## 1\. What Is the `git remote` Command?

The `git remote` command is used to manage connections between your local Git repository and remote repositories.

Using this command, you can\:

- Add a remote repository.
- List configured remotes.
- Inspect remote details.
- Change remote URLs.
- Rename remote repositories.
- Remove remote configurations.
- Manage fetch and push URLs.
- Inspect remote-tracking information.

Basic syntax\:

```
git remote [command] [options] [arguments]
```



For example\:

```
git remote -v
```



Displays all configured remote names and URLs.

---

## 2\. Understanding Remote Configuration

When you add a remote repository, Git stores its configuration inside your local repository's `.git/config` file.

Example\:

```
git remote add origin https://github.com/username/my-app.git
```



Your `.git/config` may contain\:

```
[remote "origin"]
    url = https://github.com/username/my-app.git
    fetch = +refs/heads/*:refs/remotes/origin/*
```



Let's understand these entries.

| Configuration | Meaning |
|--------|--------|
| `[remote "origin"]` | Defines a remote named origin |
| `url` | Remote repository URL |
| `fetch` | Defines how remote branches map to local remote-tracking references |

The fetch configuration is particularly important.

This part\:

```
+refs/heads/*:refs/remotes/origin/*
```



Means\:

- `refs/heads/*`\: Remote branches.
- `refs/remotes/origin/*`\: Corresponding local remote-tracking references.
- `+`\: Allows certain non-fast-forward reference updates during fetch.

For example, the remote branch\:

```
refs/heads/main
```



maps to the local reference\:

```
refs/remotes/origin/main
```



This is how Git maintains remote-tracking branches.

---

## 3\. Adding a Remote Repository

The command\:

```
git remote add <remote-name> <remote-url>
```



Example\:

```
git remote add origin https://github.com/username/my-app.git
```



You can use any valid remote name.

For example\:

```
git remote add github https://github.com/username/my-app.git
```



Or\:

```
git remote add gitlab https://gitlab.com/username/my-app.git
```



### Adding multiple remotes

Suppose your project is hosted on both GitHub and GitLab.

You can configure both\:

```
git remote add github https://github.com/username/my-app.git

git remote add gitlab https://gitlab.com/username/my-app.git
```



Verify\:

```
git remote -v
```



Example\:

```
github  https://github.com/username/my-app.git (fetch)
github  https://github.com/username/my-app.git (push)

gitlab  https://gitlab.com/username/my-app.git (fetch)
gitlab  https://gitlab.com/username/my-app.git (push)
```



Now your local repository has two remotes.

**Important\:** Adding two remotes does not automatically synchronize them. You must explicitly fetch or push to the remote you want.

---

## 4\. Listing Remote Repositories

### A. Display remote names

```
git remote
```



Output\:

```
github
gitlab
```



### B. Display remote names and URLs

```
git remote -v
```



Output\:

```
github  https://github.com/username/my-app.git (fetch)
github  https://github.com/username/my-app.git (push)
gitlab  https://gitlab.com/username/my-app.git (fetch)
gitlab  https://gitlab.com/username/my-app.git (push)
```



### C. Display only the fetch URL

```
git remote get-url --all github
```



### D. Display only the push URL

```
git remote get-url --push --all github
```



The `--all` option is useful when multiple URLs are configured for a remote.

---

## 5\. Inspecting Remote Details

Use\:

```
git remote show origin
```



This provides detailed information about the remote.

Example\:

```
* remote origin
  Fetch URL: https://github.com/username/my-app.git
  Push  URL: https://github.com/username/my-app.git
  HEAD branch: main
  Remote branches:
    development tracked
    main tracked
  Local branch configured for 'git pull':
    main merges with remote main
  Local ref configured for 'git push':
    main pushes to main
```



### Understanding the output

| Output | Meaning |
|--------|--------|
| Fetch URL | URL used to retrieve remote information |
| Push URL | URL used to publish changes |
| HEAD branch | Remote's default branch reference |
| Remote branches | Branches available on the remote |
| Local branch configured for pull | Pull tracking configuration |
| Local ref configured for push | Push destination configuration |

### Important distinction

```
git remote -v
```



Displays remote URLs.

```
git remote show origin
```



Displays more detailed remote information, including branch relationships.

The second command may contact the remote server to obtain updated information.

---

## 6\. Changing a Remote URL

Suppose you initially configured\:

```
https://github.com/old-username/my-app.git
```



But later moved the repository to\:

```
https://github.com/new-username/my-app.git
```



You can update the URL without deleting the remote.

Command\:

```
git remote set-url origin https://github.com/new-username/my-app.git
```



Verify\:

```
git remote -v
```



### Changing from HTTPS to SSH

Previous URL\:

```
https://github.com/username/my-app.git
```



New URL\:

```
git@github.com:username/my-app.git
```



Command\:

```
git remote set-url origin git@github.com:username/my-app.git
```



You must have SSH authentication configured for the SSH connection to work.

We will cover that in Phase 39.

---

## 7\. Understanding Fetch URL and Push URL

Normally, Git uses the same URL for fetching and pushing.

However, Git supports separate URLs.

For example\:

```
Fetch URL: https://github.com/username/my-app.git
Push URL:  https://gitlab.com/username/my-app.git
```



This means\:

- Fetch changes from GitHub.
- Push changes to GitLab.

### Configure a separate push URL

First, configure the normal remote\:

```
git remote add origin https://github.com/username/my-app.git
```



Then configure a separate push URL\:

```
git remote set-url --add --push origin https://gitlab.com/username/my-app.git
```



Inspect\:

```
git remote -v
```



Possible output\:

```
origin  https://github.com/username/my-app.git (fetch)
origin  https://github.com/username/my-app.git (push)
origin  https://gitlab.com/username/my-app.git (push)
```



Now Git fetches from GitHub and pushes to GitLab.

**Note\:** When you configure explicit push URLs, Git's push behavior changes. Multiple push URLs can also be configured, causing pushes to be sent to multiple destinations. This is useful in some workflows but should be configured carefully.

---

## 8\. Renaming a Remote

Suppose you have\:

```
origin
```



But you want to rename it to\:

```
github
```



Use\:

```
git remote rename origin github
```



Verify\:

```
git remote
```



Output\:

```
github
```



Git also updates the related remote-tracking reference names and relevant configuration.

For example\:

Before\:

```
origin/main
origin/development
```



After\:

```
github/main
github/development
```



The actual GitHub repository is not renamed. Only your local remote name changes.

---

## 9\. Removing a Remote

To remove a remote\:

```
git remote remove origin
```



Alternative\:

```
git remote rm origin
```



Verify\:

```
git remote -v
```



The remote configuration and associated remote-tracking references are removed locally.

However\:

- Your local branches remain.
- Your local commits remain.
- Your local working files remain.
- The remote server repository is not deleted.

---

## 10\. Managing Multiple Remotes in a Real Project

Let's understand a practical scenario.

Suppose you are working on a Next.js project.

You have\:

1. GitHub repository for the main project.
2. GitLab repository for backup.
3. Original company repository from which you forked.

You could configure\:

```
origin
backup
upstream
```



Their purposes\:

| Remote | Purpose |
|--------|--------|
| `origin` | Your personal GitHub repository |
| `backup` | Your GitLab repository |
| `upstream` | Original company repository |

Add them\:

```
git remote add origin https://github.com/username/my-app.git

git remote add backup https://gitlab.com/username/my-app.git

git remote add upstream https://github.com/company/my-app.git
```



Verify\:

```
git remote -v
```



Now you have three remotes.

### Fetch from the original repository

```
git fetch upstream
```



### Push your work to GitHub

```
git push origin main
```



### Push your work to GitLab

```
git push backup main
```



Notice that the remote name specifies the destination.

We will learn the exact behavior of fetch and push in the upcoming phases.

---

## 11\. Understanding Remote-Tracking Branch Management

A remote-tracking branch is a local reference representing the last fetched state of a remote branch.

Example\:

```
origin/main
origin/development
origin/feature/login
```



### A. List remote-tracking branches

```
git branch -r
```



### B. List all branches

```
git branch -a
```



### C. Show tracking relationships

```
git branch -vv
```



Example\:

```
* main          abc1234 [origin/main] Initial commit
  development   def5678 [origin/development] Add API
```



This shows the remote-tracking branch associated with each local branch.

### D. Create a local branch tracking a remote branch

Suppose you have\:

```
origin/development
```



You want a local branch named `development` that tracks it.

Use\:

```
git switch --track origin/development
```



Git creates and switches to a local branch named `development`, configured to track `origin/development`\.

You can also specify the local branch name\:

```
git switch -c dev origin/development
```



Now your local branch is named `dev`, and its starting point is `origin/development`\.

---

## 12\. Understanding Stale Remote-Tracking Branches

Suppose a developer creates a branch on GitHub\:

```
feature/payment
```



After you fetch, your local repository knows about\:

```
origin/feature/payment
```



Later, the developer deletes the branch on GitHub.

Your local repository may still display\:

```
origin/feature/payment
```



Why?

Because your local repository has a previously fetched reference to that branch.

This is called a **stale remote-tracking branch**\.

### Remove stale remote-tracking references

Use\:

```
git fetch --prune
```



Or for a particular remote\:

```
git fetch origin --prune
```



Another command\:

```
git remote prune origin
```



This cleans up local remote-tracking references for branches that no longer exist on the remote.

(Important)

Pruning does not delete your local development branches.

It removes stale remote-tracking references.

---

## 13\. Understanding `git remote update`

Another useful command is\:

```
git remote update
```



It fetches updates from configured remotes according to their fetch configuration.

For example, if your repository has\:

```
origin
upstream
backup
```



Git can update information from multiple configured remotes.

You can also specify a remote\:

```
git remote update origin
```



And prune stale references\:

```
git remote update --prune
```



### Difference between `git fetch` and `git remote update`

| `git fetch` | `git remote update` |
|--------|--------|
| Fetches from a specified remote or configured default | Updates one or more remotes |
| Commonly used for everyday synchronization | Useful when managing multiple remotes |
| Can prune with `--prune` | Can prune with `--prune` |

---

## 14\. Understanding `git ls-remote` in Detail

This command\:

```
git ls-remote origin
```



Displays references available on the remote repository.

Example\:

```
a1b2c3d4    HEAD
a1b2c3d4    refs/heads/main
e5f6g7h8    refs/heads/development
```



### Display only remote branches

```
git ls-remote --heads origin
```



### Display only remote tags

```
git ls-remote --tags origin
```



### Why is this useful?

Suppose you want to check whether a branch exists on GitHub without updating your local remote-tracking references.

You can use\:

```
git ls-remote --heads origin
```



This queries the remote and lists its advertised branch references.

---

## 15\. Troubleshooting Common Remote Errors

Let's understand some common problems.

### Error 1: Remote origin already exists

Command\:

```
git remote add origin https://github.com/user/app.git
```



Error\:

```
error: remote origin already exists.
```



Reason\:

A remote named `origin` is already configured.

Solution 1: Change its URL.

```
git remote set-url origin https://github.com/user/app.git
```



Solution 2: Remove and recreate it.

```
git remote remove origin

git remote add origin https://github.com/user/app.git
```



### Error 2: Repository not found

Possible error\:

```
remote: Repository not found.
fatal: repository not found
```



Possible reasons\:

- Incorrect repository URL.
- Repository does not exist.
- Private repository access is missing.
- Incorrect account authentication.

Check\:

```
git remote -v
```



Then verify the repository URL and your permissions.

### Error 3: Could not resolve host

Example\:

```
fatal: unable to access 'https://github.com/...':
Could not resolve host: github.com
```



Possible reasons\:

- No internet connection.
- DNS resolution issue.
- Network restrictions.
- Proxy or VPN configuration problem.

### Error 4: Permission denied (publickey)

Example\:

```
Permission denied (publickey).
fatal: Could not read from remote repository.
```



Reason\:

SSH authentication failed.

Possible solutions\:

- Check whether your SSH key exists.
- Add the public key to your GitHub or GitLab account.
- Verify your SSH agent.
- Confirm the remote URL.

SSH authentication will be covered in Phase 39.

### Error 5: Not a Git repository

Example\:

```
fatal: not a git repository (or any of the parent directories): .git
```



Reason\:

You are running a Git repository command outside a Git repository.

Solution\:

Navigate into the correct project directory\:

```
cd my-app
```



Then verify\:

```
git status
```



---

## 16\. Practical Exercise: Manage Multiple Remotes

Let's perform a complete exercise on your Windows computer.

### Step 1: Create a project

```
mkdir remote-management-practice
cd remote-management-practice
```



### Step 2: Initialize Git

```
git init
```



### Step 3: Create `app.js`

```
const appName = "Remote Management Practice";

console.log(`Welcome to ${appName}`);
```



### Step 4: Create the first commit

```
git add .
git commit -m "Initial commit"
```



### Step 5: Create two empty repositories

Create these repositories on your accounts\:

```
GitHub: remote-management-practice
GitLab: remote-management-practice
```



For this exercise, do not initialize either remote with a README or other files.

### Step 6: Add both remotes

```
git remote add origin https://github.com/username/remote-management-practice.git

git remote add backup https://gitlab.com/username/remote-management-practice.git
```



Replace the example usernames with your actual usernames.

### Step 7: Verify both remotes

```
git remote -v
```



### Step 8: Inspect each remote

```
git remote show origin

git remote show backup
```



### Step 9: Rename a remote

```
git remote rename backup gitlab
```



### Step 10: Verify the new name

```
git remote
```



Expected output\:

```
gitlab
origin
```



### Step 11: Change a remote URL

Use your actual repository URL\:

```
git remote set-url gitlab https://gitlab.com/your-username/remote-management-practice.git
```



### Step 12: Remove a remote

```
git remote remove gitlab
```



Verify\:

```
git remote -v
```



At the end, only `origin` should remain.

---

## 17\. Important Commands Revision

| Command | Purpose |
|--------|--------|
| `git remote` | List remote names |
| `git remote -v` | List remote URLs |
| `git remote add name URL` | Add a remote |
| `git remote show origin` | Inspect remote details |
| `git remote get-url origin` | Get remote URL |
| `git remote set-url origin URL` | Change remote URL |
| `git remote set-url --add --push origin URL` | Add another push URL |
| `git remote rename old new` | Rename a remote |
| `git remote remove origin` | Remove a remote |
| `git remote update` | Fetch updates from configured remotes |
| `git fetch --prune` | Fetch and remove stale remote-tracking references |
| `git remote prune origin` | Remove stale tracking references |
| `git branch -r` | List remote-tracking branches |
| `git branch -a` | List all branches |
| `git branch -vv` | Show branch tracking information |
| `git ls-remote origin` | List remote references |
| `git ls-remote --heads origin` | List remote branches |
| `git ls-remote --tags origin` | List remote tags |

---

## 18\. Interview Questions and Answers

**Q1. What is the purpose of `git remote`?**

It manages remote repository configurations in a local Git repository.

**Q2. What is the difference between `git remote` and `git remote -v`?**

`git remote` displays remote names, whereas `git remote -v` displays remote names along with fetch and push URLs.

**Q3. How do you add multiple remotes to one local repository?**

Use `git remote add` with a different remote name for each repository.

```
git remote add origin URL1
git remote add backup URL2
```



**Q4. What is the difference between fetch URL and push URL?**

The fetch URL is used to retrieve information from a remote. The push URL is used to publish commits to a remote.

**Q5. How do you change a remote URL?**

```
git remote set-url origin NEW_URL
```



**Q6. How do you rename a remote?**

```
git remote rename old-name new-name
```



**Q7. What is a stale remote-tracking branch?**

It is a local remote-tracking reference that points to a branch that has already been deleted from the remote repository.

**Q8. How do you remove stale remote-tracking branches?**

```
git fetch --prune
```



**Q9. What does `git ls-remote` do?**

It lists references advertised by a remote repository without updating local remote-tracking references.

**Q10. What is the difference between `git remote remove` and deleting a repository from GitHub?**

`git remote remove` removes the remote configuration locally. Deleting a repository from GitHub removes the hosted repository itself.

**Q11. Can one remote have different fetch and push URLs?**

Yes. Git supports separate fetch and push URLs.

**Q12. What does `git remote update` do?**

It fetches updates from configured remotes according to their remote-tracking configuration.

---

## 19\. Knowledge Check

**Test your understanding** (/ answered)

---

## 20\. Final Revision

After completing this phase, you should be able to\:

- Understand how Git stores remote configurations.
- Add and manage multiple remotes.
- Inspect remote information.
- Change fetch and push URLs.
- Rename and remove remotes.
- Understand remote-tracking branches.
- Identify and remove stale remote-tracking references.
- Use `git remote update` and `git ls-remote`\.
- Troubleshoot common remote configuration errors.

**Important distinction to remember\:**

- `git remote` manages remote configuration.
- `git fetch` retrieves remote changes.
- `git push` publishes local commits.
- `git pull` retrieves and integrates remote changes.

---

## Next: Phase 21 – Git Push

In the next phase, we will cover\:

1. What is Git Push?
2. How pushing works internally.
3. `git push origin main`\.
4. Understanding upstream branches.
5. `git push -u`\.
6. Pushing new branches.
7. Pushing multiple branches.
8. Pushing tags.
9. Push rejection errors.
10. Non-fast-forward errors.
11. Force push vs `--force-with-lease`\.
12. Real-world GitHub and GitLab push workflows.

**Phase 20 completed.**

Continue with **"OK phase 21"** when you're ready.