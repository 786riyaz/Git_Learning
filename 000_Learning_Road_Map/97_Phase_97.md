# Phase 97: Git Troubleshooting
**Level:** Advanced to Professional  
**Domain:** Git, GitHub, GitLab, Repository Debugging, Recovery, Authentication, Collaboration

## 1. Introduction to Git Troubleshooting

Git troubleshooting is the process of identifying, diagnosing, and fixing problems that occur while working with Git repositories.

As a developer, you will regularly encounter problems such as:

- Git commands not working.
- Merge conflicts.
- Authentication failures.
- Push and pull errors.
- Accidentally deleted commits.
- Lost changes.
- Detached HEAD.
- Corrupted repositories.
- Incorrect branch history.
- GitHub or GitLab connection failures.

Understanding how to troubleshoot these problems is an essential skill for professional developers.

### A Professional Troubleshooting Approach

Whenever you encounter a Git problem, follow this sequence:

```text
       Identify the Error
               |
               v
       Check Repository State
               |
               v
       Inspect Git History
               |
               v
       Identify Root Cause
               |
               v
       Choose Safe Solution
               |
               v
       Apply the Fix
               |
               v
       Verify the Result
```

**Important:** Before executing destructive commands such as `reset --hard`, `clean -fd`, or force push, inspect your repository and protect any work you need to keep.

---

# 2. Essential Git Debugging Commands

Before learning individual errors, understand these commands.

### 2.1 Check Repository Status

```bash
git status
```

Shows:

- Current branch.
- Modified files.
- Staged files.
- Untracked files.
- Merge or rebase status.

Example:

```text
On branch feature/login

Changes not staged for commit:
  modified: src/login.js

Untracked files:
  src/auth.js
```

This is usually the first command you should run when something goes wrong.

### 2.2 Check Commit History

```bash
git log --oneline
```

Example:

```text
a1b2c3d Add login feature
e4f5g6h Fix authentication bug
i7j8k9l Initial commit
```

Display a graphical history:

```bash
git log --oneline --graph --decorate --all
```

This is particularly useful for understanding branch relationships.

### 2.3 Inspect Changes

```bash
git diff
```

Compare staged changes:

```bash
git diff --cached
```

Compare two commits:

```bash
git diff commit1 commit2
```

### 2.4 Inspect a Commit

```bash
git show <commit-hash>
```

Example:

```bash
git show a1b2c3d
```

### 2.5 Check Branches

```bash
git branch
```

Include remote-tracking branches:

```bash
git branch -a
```

### 2.6 Check Remotes

```bash
git remote -v
```

Example:

```text
origin  https://github.com/user/expense-tracker.git (fetch)
origin  https://github.com/user/expense-tracker.git (push)
```

### 2.7 Inspect Git Configuration

```bash
git config --list
```

Check a specific configuration:

```bash
git config --get user.name

git config --get user.email
```

### 2.8 Check Git Version

```bash
git --version
```

### 2.9 Check Repository Integrity

```bash
git fsck
```

This checks Git object connectivity and validity.

It can help identify missing, corrupt, or unreachable objects.

---

# 3. Git Installation and Configuration Errors

## Problem 1: `git is not recognized`

You execute:

```bash
git --version
```

But Windows displays:

```text
'git' is not recognized as an internal or external command
```

### Cause

Git may not be installed, or its executable directory is missing from the system PATH.

### Solution

1. Install Git for Windows.
2. Ensure Git is added to PATH during installation.
3. Restart PowerShell, Command Prompt, or VS Code.
4. Verify:

```bash
git --version
```

Official download:

[Git for Windows](https://git-scm.com/install/windows?utm_source=chatgpt.com)

## Problem 2: Author Identity Unknown

You execute:

```bash
git commit -m "Initial commit"
```

Error:

```text
Author identity unknown

Please tell me who you are.
```

### Cause

Git does not know which author identity to attach to the commit.

### Solution

Configure your name:

```bash
git config --global user.name "Your Name"
```

Configure your email:

```bash
git config --global user.email "you@example.com"
```

Verify:

```bash
git config --global --list
```

**Important:** Git commit identity is metadata. It does not authenticate you with GitHub or GitLab.

---

# 4. Git Repository Errors

## Problem 3: `fatal: not a git repository`

Example:

```bash
git status
```

Output:

```text
fatal: not a git repository (or any of the parent directories): .git
```

### Cause

You are executing Git commands outside a Git repository.

For example:

```text
C:\Users\Developer\
```

Your actual project is:

```text
C:\Users\Developer\expense-tracker\
```

### Solution

Navigate into your project:

```bash
cd expense-tracker
```

Then:

```bash
git status
```

Alternatively, initialize a repository if this is a new project:

```bash
git init
```

### Troubleshooting Tip

Check your current directory:

PowerShell:

```powershell
Get-Location
```

Command Prompt:

```cmd
cd
```

Git Bash:

```bash
pwd
```

## Problem 4: `remote origin already exists`

You execute:

```bash
git remote add origin https://github.com/user/project.git
```

Error:

```text
error: remote origin already exists.
```

### Cause

A remote named `origin` already exists.

### Solution A: Inspect Existing Remote

```bash
git remote -v
```

### Solution B: Change Existing Remote URL

```bash
git remote set-url origin https://github.com/user/new-project.git
```

### Solution C: Remove and Re-add Remote

```bash
git remote remove origin

git remote add origin https://github.com/user/new-project.git
```

**Recommendation:** Use `set-url` when you simply need to change the existing remote URL.

## Problem 5: Incorrect Remote URL

Your project is connected to the wrong GitHub repository.

Check:

```bash
git remote -v
```

Correct it:

```bash
git remote set-url origin https://github.com/username/correct-repository.git
```

Verify:

```bash
git remote -v
```

---

# 5. Git Commit Errors

## Problem 6: Nothing to Commit

You execute:

```bash
git commit -m "Added login feature"
```

Output:

```text
nothing to commit, working tree clean
```

### Possible Causes

1. You did not modify any files.
2. You already committed your changes.
3. You are working in a different repository.
4. The changes were ignored by `.gitignore`.
5. The files are not where you expect them to be.

### Solution

Check:

```bash
git status
```

Inspect the current branch:

```bash
git branch --show-current
```

Check recent commits:

```bash
git log --oneline -5
```

If the file is ignored, inspect why:

```bash
git check-ignore -v path/to/file
```

## Problem 7: Accidentally Committed the Wrong File

Suppose you staged:

```bash
git add .
```

But accidentally included:

```text
.env
```

You have not committed yet.

### Solution

Remove it from the staging area:

```bash
git restore --staged .env
```

Add it to `.gitignore`:

```gitignore
.env
```

Check:

```bash
git status
```

If the file contains secrets, ensure they are not committed.

If a secret was already committed or pushed, rotate the credential immediately. Removing the file in a later commit does not erase the secret from Git history.

## Problem 8: Accidentally Committed the Wrong Changes

You made a commit but want to undo it while keeping your changes.

### Option A: Undo Commit, Keep Changes Staged

```bash
git reset --soft HEAD~1
```

Result:

- Latest commit removed from the current branch.
- Changes remain staged.
- You can create a corrected commit.

### Option B: Undo Commit, Keep Changes Unstaged

```bash
git reset HEAD~1
```

This normally uses mixed reset behavior.

Result:

- Latest commit removed from the current branch.
- Changes remain in the working directory.
- Changes are unstaged.

### Option C: Undo Commit and Discard Changes

```bash
git reset --hard HEAD~1
```

Result:

- Latest commit removed from the current branch.
- Index and tracked working files are reset.
- Uncommitted changes may be lost.

**Warning:** Avoid `--hard` when you are unsure whether the changes are needed.

---

# 6. Git Push Errors

Push errors are among the most common Git problems.

## Problem 9: `rejected - non-fast-forward`

You execute:

```bash
git push origin main
```

Error:

```text
! [rejected] main -> main (non-fast-forward)

error: failed to push some refs
```

### Cause

The remote branch contains commits that your local branch does not have.

Example:

```text
Local main:
A → B → C

Remote main:
A → B → D
```

Your local branch does not contain commit `D`.

Git rejects the push to prevent you from accidentally overwriting remote history.

### Solution

Fetch remote changes:

```bash
git fetch origin
```

Rebase your local work:

```bash
git pull --rebase origin main
```

Resolve conflicts if necessary.

Then push:

```bash
git push origin main
```

Alternatively, if your team uses merge commits:

```bash
git pull --no-rebase origin main

git push origin main
```

**Professional recommendation:** Follow your team's merge or rebase policy. Do not force push simply because a normal push was rejected.

## Problem 10: `src refspec main does not match any`

You execute:

```bash
git push origin main
```

Error:

```text
error: src refspec main does not match any
```

### Possible Causes

- You do not have a local branch named `main`.
- You have not created your first commit.
- Your branch has a different name.

### Solution A: Check Current Branch

```bash
git branch
```

If your current branch is `master`, you can push:

```bash
git push origin master
```

Or rename the branch:

```bash
git branch -M main
```

### Solution B: Create Your First Commit

```bash
git add .

git commit -m "Initial commit"
```

Then:

```bash
git push -u origin main
```

## Problem 11: `failed to push some refs`

This is a general error message.

It does not always indicate the same problem.

Possible causes:

- Non-fast-forward rejection.
- Branch protection rules.
- Missing permissions.
- Authentication failure.
- Remote branch restrictions.
- Server-side hooks rejecting the push.

### Troubleshooting

Run:

```bash
git status

git remote -v

git branch -vv

git log --oneline --graph --decorate --all -15
```

Read the complete error message above `failed to push some refs`.

That preceding message usually identifies the actual cause.

## Problem 12: Branch Protection Rejected Your Push

Error:

```text
remote: error: GH006: Protected branch update failed
```

Or another message indicating that direct pushes are prohibited.

### Cause

The repository protects `main`.

### Solution

Create a feature branch:

```bash
git switch -c feature/add-expense-filter
```

Commit and push:

```bash
git add .

git commit -m "feat(expenses): add expense filter"

git push -u origin feature/add-expense-filter
```

Then create a Pull Request.

Do not try to bypass branch protection.

---

# 7. Git Pull and Fetch Errors

## Problem 13: `You have divergent branches`

You execute:

```bash
git pull
```

Git displays:

```text
fatal: Need to specify how to reconcile divergent branches.
```

### Cause

Your local and remote branches have diverged.

Example:

```text
       C (local)
      /
A → B
      \
       D (remote)
```

Git needs to know whether you want to merge or rebase.

### Solution A: Merge

```bash
git pull --no-rebase
```

### Solution B: Rebase

```bash
git pull --rebase
```

### Solution C: Configure a Default

Always merge:

```bash
git config --global pull.rebase false
```

Always rebase:

```bash
git config --global pull.rebase true
```

Only allow fast-forward pulls:

```bash
git config --global pull.ff only
```

Understand the difference before selecting a default.

| Option | Behavior |
|---|---|
| `--no-rebase` | Fetch and merge |
| `--rebase` | Fetch and replay local commits |
| `--ff-only` | Only update if fast-forward is possible |

## Problem 14: Local Changes Would Be Overwritten by Merge

Error:

```text
error: Your local changes to the following files
would be overwritten by merge
```

### Cause

You have uncommitted changes that conflict with incoming changes.

Example:

```text
Local modified:
src/app.js

Remote modified:
src/app.js
```

### Solution A: Commit Your Work

```bash
git add .

git commit -m "WIP: save local changes"

git pull
```

### Solution B: Stash Your Changes

```bash
git stash push -m "temporary work"
```

Pull:

```bash
git pull
```

Restore your changes:

```bash
git stash pop
```

Resolve conflicts if they occur.

### Solution C: Discard Local Changes

Only if you are certain you do not need them:

```bash
git restore .
```

This discards unstaged modifications to tracked files.

It does not remove untracked files.

---

# 8. Git Authentication Errors

## Problem 15: GitHub Authentication Failed

You execute:

```bash
git push origin main
```

Error:

```text
remote: Support for password authentication was removed.
```

### Cause

GitHub does not support ordinary account passwords for Git operations over HTTPS.

Use an approved authentication method.

Common options:

1. Personal Access Token (PAT).
2. SSH authentication.
3. Git Credential Manager.
4. GitHub CLI authentication.

### Option A: GitHub CLI

Install GitHub CLI and authenticate:

```bash
gh auth login
```

Follow the interactive instructions.

Check authentication:

```bash
gh auth status
```

### Option B: SSH Authentication

Generate an SSH key:

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

Start the SSH agent and add the key.

For Git Bash, a common approach is:

```bash
eval "$(ssh-agent -s)"

ssh-add ~/.ssh/id_ed25519
```

Copy the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Add the public key to your GitHub account's SSH keys.

Test:

```bash
ssh -T git@github.com
```

Change the remote URL:

```bash
git remote set-url origin git@github.com:username/repository.git
```

Then:

```bash
git push
```

## Problem 16: `Permission denied (publickey)`

Error:

```text
git@github.com: Permission denied (publickey).
```

### Possible Causes

- SSH key is missing.
- SSH key is not loaded.
- Public key is not registered with GitHub.
- Incorrect SSH remote URL.
- Wrong SSH identity is being used.

### Troubleshooting

Check whether the SSH directory exists:

```bash
ls -la ~/.ssh
```

Check loaded keys:

```bash
ssh-add -l
```

If necessary, add the key:

```bash
ssh-add ~/.ssh/id_ed25519
```

Test:

```bash
ssh -T git@github.com
```

For detailed diagnostics:

```bash
ssh -vT git@github.com
```

This shows the SSH connection process.

## Problem 17: `Repository not found`

Error:

```text
remote: Repository not found.
fatal: repository not found
```

### Possible Causes

1. Incorrect repository URL.
2. Repository was deleted.
3. Repository is private.
4. Your account does not have access.
5. You authenticated using the wrong account.

### Solution

Check:

```bash
git remote -v
```

Verify:

- Repository owner.
- Repository name.
- Account permissions.
- Authentication identity.

If necessary:

```bash
git remote set-url origin https://github.com/owner/repository.git
```

Remember: A private repository may return a not-found response when you do not have permission to access it.

---

# 9. Git Merge Conflict Troubleshooting

## Problem 18: Merge Conflict

Suppose two developers modify the same line.

Developer A:

```javascript
const price = 100;
```

Developer B:

```javascript
const price = 200;
```

Git cannot automatically determine which version should be used.

Example:

```text
<<<<<<< HEAD
const price = 100;
=======
const price = 200;
>>>>>>> feature/update-price
```

These are conflict markers.

### Solution

Open the file and decide the correct implementation.

For example:

```javascript
const price = 200;
```

Remove the conflict markers.

Then:

```bash
git add src/product.js

git commit -m "fix: resolve product price conflict"
```

For a merge conflict, Git generally expects you to create the merge commit after staging the resolved files.

### Check Conflict Status

```bash
git status
```

### Abort a Merge

If you want to cancel an unfinished merge:

```bash
git merge --abort
```

This attempts to restore the state from before the merge began.

### During a Rebase

If the conflict happened during a rebase:

```bash
git status
```

Resolve the conflict, then:

```bash
git add .
git rebase --continue
```

To cancel:

```bash
git rebase --abort
```

**Important:** `git merge --abort` and `git rebase --abort` are not interchangeable. Use the command corresponding to the operation in progress.

---

# 10. Detached HEAD Troubleshooting

## Problem 19: Detached HEAD

You execute:

```bash
git checkout a1b2c3d
```

Git displays:

```text
You are in 'detached HEAD' state.
```

### What Happened?

Normally, HEAD points to a branch.

```text
HEAD → main → Commit C
```

In detached HEAD state:

```text
HEAD → Commit B
```

HEAD points directly to a commit instead of a branch.

You can inspect historical commits, but new commits are not automatically attached to a branch.

### Solution A: Return to Main

```bash
git switch main
```

### Solution B: Create a Branch From Detached HEAD

If you made useful changes:

```bash
git switch -c feature/recover-work
```

Your current commit and its reachable changes are now associated with the new branch.

### Solution C: Attach Existing Commit to a Branch

You can create a branch at your current position:

```bash
git branch recovered-work
```

Then switch to it:

```bash
git switch recovered-work
```

**Important:** Do not switch away from a detached HEAD containing uncommitted work until you have protected that work.

---

# 11. Recovering Lost Commits

This is one of the most important advanced Git troubleshooting skills.

## Problem 20: Accidentally Deleted a Commit

Suppose your history is:

```text
A → B → C → D
```

You accidentally execute:

```bash
git reset --hard HEAD~2
```

Now your branch points to:

```text
A → B
```

Commits `C` and `D` are no longer reachable from that branch.

Are they permanently deleted?

Not necessarily.

Git may still have references to them in the reflog.

### Step 1: Inspect Reflog

```bash
git reflog
```

Example:

```text
a1b2c3d HEAD@{0}: reset: moving to HEAD~2
d4e5f6g HEAD@{1}: commit: Add dashboard
h7i8j9k HEAD@{2}: commit: Add authentication
```

### Step 2: Identify the Lost Commit

Suppose the lost commit is:

```text
d4e5f6g
```

### Step 3: Recover It

Create a recovery branch:

```bash
git branch recovery-branch d4e5f6g
```

Switch to it:

```bash
git switch recovery-branch
```

Your commit history is accessible again.

### Alternative: Reset to the Recovered Commit

If you have confirmed the correct commit and want your current branch to point to it:

```bash
git reset --hard d4e5f6g
```

Only do this after protecting any other changes.

**Important:** Reflog is local. It is not a replacement for a remote backup.

Reflog entries can expire, and unreachable objects may eventually be garbage-collected.

---

# 12. Recovering Deleted Files

## Problem 21: Accidentally Deleted a Tracked File

You execute:

```bash
rm src/app.js
```

But you have not committed the deletion.

### Solution

Restore the file from the index:

```bash
git restore src/app.js
```

If you staged the deletion:

```bash
git restore --staged src/app.js
```

Then:

```bash
git restore src/app.js
```

### Restore From a Specific Commit

```bash
git restore --source=<commit-hash> -- src/app.js
```

This retrieves the version of the file from the selected commit.

## Problem 22: Accidentally Deleted an Untracked File

Suppose you created:

```text
src/new-feature.js
```

But never staged or committed it.

Then you deleted it.

Can Git restore it?

Generally, no.

Git does not track untracked files.

Your options may include:

- Operating system recycle bin.
- IDE local history.
- Backup software.
- File recovery tools.

This is why important work should be committed or otherwise backed up.

---

# 13. Git Stash Troubleshooting

## Problem 23: Stash Pop Causes Conflict

You execute:

```bash
git stash pop
```

But Git reports a conflict.

### Cause

The changes stored in the stash conflict with the current working tree.

### Solution

Check:

```bash
git status
```

Resolve the conflict manually.

Then:

```bash
git add .
```

The stash entry may remain if `stash pop` could not complete successfully.

Check:

```bash
git stash list
```

Once you have verified that your changes are safely restored, remove the stash if it remains:

```bash
git stash drop stash@{0}
```

### Useful Commands

List stashes:

```bash
git stash list
```

Inspect a stash:

```bash
git stash show -p stash@{0}
```

Apply without deleting:

```bash
git stash apply stash@{0}
```

Delete a stash:

```bash
git stash drop stash@{0}
```

**Recommendation:** When unsure, use `git stash apply` instead of `git stash pop`. It preserves the stash entry until you explicitly remove it.

---

# 14. Git Rebase Troubleshooting

## Problem 24: Rebase Conflict

You execute:

```bash
git rebase main
```

Git reports:

```text
CONFLICT (content): Merge conflict in src/app.js
```

### Solution

Check:

```bash
git status
```

Resolve the file.

Stage the resolution:

```bash
git add src/app.js
```

Continue:

```bash
git rebase --continue
```

If more conflicts appear, repeat the process.

### Abort Rebase

If you want to cancel:

```bash
git rebase --abort
```

### Skip a Commit

If a commit is intentionally unnecessary:

```bash
git rebase --skip
```

Use this carefully because it omits the current commit's changes from the rebased history.

## Problem 25: Accidentally Rebased the Wrong Branch

Suppose you rebased `main` accidentally.

Before making further changes, inspect:

```bash
git reflog
```

Find the branch's previous position.

You may be able to recover it:

```bash
git reset --hard <previous-commit>
```

This should only be done after confirming the target and protecting any valuable work.

If the branch was shared, coordinate with the team before attempting to repair the remote history.

---

# 15. Git Cherry-Pick Troubleshooting

## Problem 26: Cherry-Pick Conflict

You execute:

```bash
git cherry-pick a1b2c3d
```

Git reports a conflict.

### Solution

Check:

```bash
git status
```

Resolve the conflict.

Stage the resolved files:

```bash
git add .
```

Continue:

```bash
git cherry-pick --continue
```

To cancel:

```bash
git cherry-pick --abort
```

### When Should You Use Cherry-Pick?

Example:

You have two branches:

```text
main
  |
  A
  |
  B

feature/payment
  |
  C
  |
  D
```

Commit `D` contains a small production bug fix.

You need only that fix in `main`.

```bash
git switch main

git cherry-pick <commit-D-hash>
```

Git applies the selected change as a new commit.

**Important:** Cherry-pick creates a new commit with a different commit identity. The original commit remains in the source branch.

---

# 16. Git Branch Troubleshooting

## Problem 27: Branch Already Exists

You execute:

```bash
git switch -c feature/login
```

Error:

```text
fatal: a branch named 'feature/login' already exists
```

### Solution

Switch to the existing branch:

```bash
git switch feature/login
```

Or choose another branch name:

```bash
git switch -c feature/login-v2
```

## Problem 28: Cannot Delete a Branch

You execute:

```bash
git branch -d feature/login
```

Error:

```text
error: The branch is not fully merged.
```

### Cause

Git detects that the branch contains commits that are not integrated into the current branch or its upstream.

### Solution A: Merge the Branch

If you still need the changes:

```bash
git switch main

git merge feature/login
```

Then:

```bash
git branch -d feature/login
```

### Solution B: Force Delete

If you are certain the branch is no longer needed:

```bash
git branch -D feature/login
```

**Warning:** `-D` deletes the local branch reference even if it has unmerged commits.

Protect any valuable commits before doing this.

## Problem 29: Remote Branch Deleted But Still Appears Locally

You deleted a branch from GitHub, but it still appears in:

```bash
git branch -r
```

### Cause

Your local remote-tracking reference is outdated.

### Solution

```bash
git fetch --prune
```

Or:

```bash
git remote prune origin
```

This removes stale remote-tracking references.

It does not delete active remote branches.

---

# 17. Git Ignore Troubleshooting

## Problem 30: `.gitignore` Is Not Working

You added:

```gitignore
.env
```

But Git still shows:

```text
modified: .env
```

### Cause

The `.env` file was already tracked by Git.

`.gitignore` only prevents untracked matching files from being added automatically. It does not stop Git from tracking an existing file.

### Solution

Remove the file from Git tracking without deleting it locally:

```bash
git rm --cached .env
```

Commit the change:

```bash
git add .gitignore

git commit -m "chore: stop tracking environment file"
```

Now Git will ignore future untracked changes to that file.

### Find Why a File Is Ignored

```bash
git check-ignore -v .env
```

This identifies the ignore rule responsible.

### Check Whether Git Tracks a File

```bash
git ls-files .env
```

If the path appears in the output, Git tracks it.

**Security note:** If `.env` contained real credentials and was pushed, rotate those credentials. Removing the file from tracking does not remove previous copies from Git history.

---

# 18. Git Submodule Troubleshooting

Submodules are separate Git repositories referenced by a parent repository.

## Problem 31: Submodule Directory Is Empty

You clone a repository containing submodules:

```bash
git clone https://github.com/user/project.git
```

But a submodule directory appears empty.

### Cause

Git does not automatically populate submodules unless requested.

### Solution

Initialize and update submodules:

```bash
git submodule update --init --recursive
```

Alternatively, clone everything initially:

```bash
git clone --recurse-submodules https://github.com/user/project.git
```

## Problem 32: Submodule Points to an Incorrect Commit

Inspect:

```bash
git submodule status
```

Update to the commit recorded by the parent repository:

```bash
git submodule update --init --recursive
```

If you intentionally update a submodule to a newer commit, update the parent repository's recorded submodule pointer and commit that change.

---

# 19. Git LFS Troubleshooting

Git LFS is used to manage large files such as videos, audio, and design assets.

## Problem 33: Git LFS Command Not Found

You execute:

```bash
git lfs version
```

Error:

```text
git: 'lfs' is not a git command
```

### Cause

Git LFS is not installed or not available in PATH.

### Solution

Install Git LFS:

[Git LFS Installation Guide](https://git-lfs.com/?utm_source=chatgpt.com)

Then initialize it:

```bash
git lfs install
```

## Problem 34: Large File Rejected by GitHub

GitHub rejects a normal Git push because a file exceeds its normal per-file limit.

### Solution

Track the file using Git LFS:

```bash
git lfs track "*.mp4"
```

Check `.gitattributes`:

```text
*.mp4 filter=lfs diff=lfs merge=lfs -text
```

Stage and commit:

```bash
git add .gitattributes

git add video.mp4

git commit -m "chore: track video using Git LFS"
```

Push:

```bash
git push
```

**Important:** Tracking a file with Git LFS does not automatically remove copies already committed to normal Git history. Previously committed large files may require a history migration.

---

# 20. Git Repository Corruption Troubleshooting

## Problem 35: Repository Object Corruption

Git repositories store objects such as:

- Blob objects.
- Tree objects.
- Commit objects.
- Tag objects.

If repository objects become damaged or missing, Git operations may fail.

Example:

```text
error: object file .git/objects/ab/cdef... is empty
fatal: loose object ... is corrupt
```

### Step 1: Stop Destructive Operations

Avoid running commands that rewrite history or clean up objects.

### Step 2: Check Repository Integrity

```bash
git fsck --full
```

This checks object connectivity and validity.

### Step 3: Check Whether Another Clone Exists

If you have a healthy remote repository, the safest solution is often to clone it again.

First, preserve any uncommitted work or valuable local files.

Then clone:

```bash
git clone https://github.com/username/repository.git
```

### Step 4: Recover Missing Work

If local work was never pushed, you may need to recover it from:

- Another developer's clone.
- IDE local history.
- Backups.
- Reflog, if available.
- Remaining Git objects.

**Important:** Do not assume `git fsck` can repair every corruption problem. It primarily diagnoses repository integrity. Recovery depends on which objects are damaged and whether copies exist elsewhere.

---

# 21. Git Performance Troubleshooting

## Problem 36: Git Commands Are Very Slow

You execute:

```bash
git status
```

But it takes several seconds or longer.

### Possible Causes

1. Huge number of files.
2. Large repository.
3. Large untracked directories.
4. Slow filesystem.
5. Antivirus scanning.
6. Network filesystem.
7. Many nested repositories.

### Solution A: Check Repository Size

Git Bash:

```bash
du -sh .git
```

PowerShell:

```powershell
(Get-ChildItem .git -Recurse -File |
  Measure-Object -Property Length -Sum).Sum
```

### Solution B: Clean Up Unnecessary Files

Check:

```bash
git status --short
```

Ensure generated directories are ignored:

```gitignore
node_modules/
.next/
dist/
build/
coverage/
```

### Solution C: Run Git Maintenance

```bash
git maintenance run
```

You can also use:

```bash
git gc
```

Garbage collection can improve repository storage efficiency.

Avoid running aggressive cleanup commands as an emergency experiment without understanding their effects.

### Solution D: Diagnose Status Performance

```bash
git status --untracked-files=no
```

If this is substantially faster, scanning large numbers of untracked files may be contributing to the delay.

---

# 22. GitHub and GitLab Troubleshooting

## Problem 37: GitHub Actions Pipeline Failed

Your repository contains:

```text
.github/workflows/ci.yml
```

But the workflow fails.

### Common Causes

| Problem | Solution |
|---|---|
| YAML syntax error | Validate indentation and syntax |
| Incorrect event trigger | Check `on` configuration |
| Missing dependency installation | Add dependency installation step |
| Wrong Node.js version | Configure correct Node.js version |
| Missing environment variables | Configure required secrets |
| Permission denied | Review workflow token permissions |
| Incorrect working directory | Set the correct `working-directory` |
| Test failures | Inspect test output and fix failing tests |

Example debugging command:

```bash
npm test
```

Run the same command locally to help reproduce the failure.

## Problem 38: GitLab Pipeline Failed

Your `.gitlab-ci.yml` pipeline fails.

Check:

1. YAML syntax.
2. Runner availability.
3. Executor configuration.
4. Required CI/CD variables.
5. Docker image availability.
6. Job dependencies.
7. Artifact paths.
8. Pipeline rules.

Example:

```yaml
stages:
  - install
  - test
  - build

install:
  stage: install
  image: node:22
  script:
    - npm ci

test:
  stage: test
  image: node:22
  script:
    - npm test

build:
  stage: build
  image: node:22
  script:
    - npm run build
```

This is a simplified example. In a real multi-job pipeline, remember that each job may run in a separate environment, so dependency availability and artifact transfer must be configured deliberately.

---

# 23. Advanced Git Troubleshooting Commands

These commands are especially useful when normal commands are insufficient.

| Command | Purpose |
|---|---|
| `git status` | Check repository state |
| `git reflog` | Inspect recent reference movements |
| `git fsck --full` | Check repository integrity |
| `git bisect` | Find the commit that introduced a bug |
| `git blame` | Identify line-level history |
| `git show` | Inspect commits and objects |
| `git cat-file` | Inspect Git objects |
| `git rev-parse` | Resolve Git references |
| `git diff` | Compare changes |
| `git log --graph` | Understand branch history |
| `git ls-files` | List tracked files |
| `git check-ignore` | Diagnose ignore rules |
| `git remote -v` | Inspect remote URLs |
| `git branch -vv` | Inspect branch tracking |
| `git fetch --prune` | Remove stale remote-tracking references |
| `git count-objects -vH` | Inspect object storage statistics |
| `git maintenance run` | Run repository maintenance |

## 23.1 Git Bisect

Suppose your application worked yesterday but is broken today.

You have 50 commits and do not know which commit introduced the problem.

`git bisect` performs a binary search through the commit history.

Start:

```bash
git bisect start
```

Mark the current commit as bad:

```bash
git bisect bad
```

Mark a known working commit:

```bash
git bisect good <commit-hash>
```

Git checks out an intermediate commit.

Test your application.

If the commit is broken:

```bash
git bisect bad
```

If it works:

```bash
git bisect good
```

Repeat until Git identifies the first bad commit.

Finish:

```bash
git bisect reset
```

### Example

```text
Commit A: Good
Commit B: Good
Commit C: Good
Commit D: Bad
Commit E: Bad
Commit F: Bad
```

Git bisect helps identify commit D without manually checking every commit.

## 23.2 Git Blame

Suppose this code has a bug:

```javascript
const total = price * quantity;
```

You want to know who introduced it and when.

Execute:

```bash
git blame src/expense.js
```

Git shows the commit associated with each line.

To inspect a particular range:

```bash
git blame -L 10,20 src/expense.js
```

Use blame as an investigation tool, not as a way to assign personal blame.

## 23.3 Git Cat-File

Inspect a Git object:

```bash
git cat-file -t <object-hash>
```

Display its contents:

```bash
git cat-file -p <object-hash>
```

Example:

```bash
git cat-file -t HEAD
```

Output:

```text
commit
```

This helps when debugging Git's internal object structure.

---

# 24. Troubleshooting Decision Table

Use this table when you encounter common Git errors.

| Error | First Command | Likely Solution |
|---|---|---|
| Not a Git repository | `pwd` | Navigate to repository |
| Git not recognized | `git --version` | Install Git or fix PATH |
| Author identity unknown | `git config --list` | Configure name and email |
| Remote already exists | `git remote -v` | Use `set-url` |
| Non-fast-forward | `git fetch origin` | Integrate remote changes |
| RefSpec main not found | `git branch` | Check branch and first commit |
| Authentication failed | `gh auth status` | Reauthenticate |
| Permission denied publickey | `ssh -T git@github.com` | Fix SSH key configuration |
| Repository not found | `git remote -v` | Check URL and permissions |
| Merge conflict | `git status` | Resolve conflicting files |
| Detached HEAD | `git status` | Switch to a branch or create one |
| Lost commit | `git reflog` | Recover commit reference |
| Ignored file still tracked | `git ls-files` | Remove from index |
| Slow Git status | `git status --untracked-files=no` | Inspect untracked files |
| Corrupt object | `git fsck --full` | Diagnose and recover from backup/clone |

---

# 25. Real-World Troubleshooting Scenarios

Let's test your understanding with practical situations.

### Scenario 1: Lost Commit

You accidentally execute:

```bash
git reset --hard HEAD~1
```

You realize that the previous commit contained important code.

**What should you do?**

Solution:

```bash
git reflog
```

Find the lost commit and recover it:

```bash
git branch recovery-branch <commit-hash>
```

### Scenario 2: Push Rejected

Your colleague pushed changes to `main`, and your push is rejected.

**What should you do?**

Solution:

```bash
git fetch origin

git pull --rebase origin main

git push origin main
```

Follow your team's branch protection and integration policy. In a protected production workflow, you should generally push your feature branch and open a PR rather than push directly to `main`.

### Scenario 3: `.env` Is Still Tracked

You added `.env` to `.gitignore`, but Git still shows it.

**What should you do?**

Solution:

```bash
git rm --cached .env
```

Then commit the change.

If real credentials were exposed, rotate them.

### Scenario 4: Accidentally Committed to Main

You made a commit directly on `main`, but the commit has not been pushed.

**What should you do?**

If you want to move the commit onto a feature branch:

```bash
git branch feature/my-change
```

Now switch to the feature branch:

```bash
git switch feature/my-change
```

Your commit is preserved there.

Then return to main:

```bash
git switch main
```

If your team expects main to remain unchanged and you are certain the commit was never shared, you can move it back:

```bash
git reset --hard HEAD~1
```

If the commit was already pushed or shared, use `git revert` instead of rewriting shared history.

### Scenario 5: Wrong Remote Repository

Your project pushes to an old GitHub repository.

**What should you do?**

```bash
git remote -v
```

Correct it:

```bash
git remote set-url origin https://github.com/username/new-repository.git
```

### Scenario 6: Merge Conflict During Rebase

You run:

```bash
git rebase main
```

Git reports conflicts.

**What should you do?**

```bash
git status
```

Resolve the conflicts.

```bash
git add .
git rebase --continue
```

If you want to cancel:

```bash
git rebase --abort
```

---

# 26. Practical Assignments

Complete these exercises in a test repository.

| No. | Assignment |
|---|---|
| 1 | Resolve a `not a git repository` error |
| 2 | Configure Git username and email |
| 3 | Fix an incorrect remote URL |
| 4 | Resolve a non-fast-forward push rejection |
| 5 | Recover a deleted local commit using reflog |
| 6 | Recover a deleted tracked file |
| 7 | Resolve a merge conflict |
| 8 | Resolve a rebase conflict |
| 9 | Recover work from detached HEAD |
| 10 | Fix an ignored-but-tracked `.env` file |
| 11 | Resolve an SSH authentication problem |
| 12 | Find a bug-introducing commit using bisect |
| 13 | Investigate a file's history using blame |
| 14 | Remove stale remote-tracking branches |
| 15 | Diagnose repository integrity using `git fsck` |

**Safety recommendation:** Perform destructive troubleshooting exercises in a disposable repository, not in your production project.

---

# 27. Git Troubleshooting Interview Questions

**Q1. What should you check first when a Git command fails?**

Run:

```bash
git status
```

It shows the current repository state.

**Q2. What causes a non-fast-forward push rejection?**

The remote branch contains commits that the local branch does not have.

**Q3. How do you recover a deleted commit?**

Use:

```bash
git reflog
```

Then create a branch at the recovered commit.

**Q4. What is detached HEAD?**

A state where HEAD points directly to a commit instead of a branch reference.

**Q5. How do you recover from detached HEAD?**

Create a branch:

```bash
git switch -c recovery-branch
```

**Q6. Why does `.gitignore` not work for an already tracked file?**

Because `.gitignore` only controls untracked files. Remove an existing file from tracking using:

```bash
git rm --cached filename
```

**Q7. What is the difference between `git merge --abort` and `git rebase --abort`?**

The first cancels an unfinished merge. The second cancels an unfinished rebase.

**Q8. What does `git fsck` do?**

Checks Git object connectivity and validity.

**Q9. What does `git bisect` do?**

Uses binary search to identify the commit that introduced a problem.

**Q10. What does `git blame` do?**

Shows the commit history associated with individual lines in a file.

**Q11. How do you fix `Permission denied (publickey)`?**

Check SSH key generation, agent loading, GitHub registration, and remote configuration.

**Q12. How do you resolve a stash conflict?**

Resolve the conflicted files, stage them, verify the restored changes, and remove the stash only when safe.

**Q13. Can Git recover an untracked file deleted before staging?**

Usually not. Git does not track untracked files.

**Q14. What is the difference between `git reset --soft` and `git reset --hard`?**

Soft reset moves HEAD while keeping changes staged. Hard reset also resets the index and tracked working files, potentially discarding changes.

**Q15. Why should you avoid force pushing to main?**

It can rewrite shared history and remove commits that other developers depend on.

---

# 28. Final Revision Sheet

| Topic | Command / Concept |
|---|---|
| Repository status | `git status` |
| Commit history | `git log --oneline` |
| Graph history | `git log --graph --oneline --all` |
| Inspect changes | `git diff` |
| Inspect staged changes | `git diff --cached` |
| Check remote | `git remote -v` |
| Change remote URL | `git remote set-url` |
| Configure identity | `git config --global user.name` |
| Fix untracked repository | `git init` |
| Recover deleted commit | `git reflog` |
| Recover tracked file | `git restore` |
| Cancel merge | `git merge --abort` |
| Cancel rebase | `git rebase --abort` |
| Continue rebase | `git rebase --continue` |
| Continue cherry-pick | `git cherry-pick --continue` |
| Abort cherry-pick | `git cherry-pick --abort` |
| Inspect ignored files | `git check-ignore -v` |
| Stop tracking a file | `git rm --cached` |
| Remove stale remote references | `git fetch --prune` |
| Repository integrity | `git fsck --full` |
| Find bug-introducing commit | `git bisect` |
| Inspect line history | `git blame` |
| Inspect Git objects | `git cat-file` |
| Repository maintenance | `git maintenance run` |

## Phase 97 Completion

You have covered:

- Git installation and configuration errors.
- Repository errors.
- Commit troubleshooting.
- Push and pull errors.
- Authentication and SSH issues.
- Merge and rebase conflicts.
- Detached HEAD recovery.
- Lost commit and deleted file recovery.
- Stash and cherry-pick conflicts.
- Branch troubleshooting.
- `.gitignore` issues.
- Submodule and Git LFS errors.
- Repository corruption.
- Git performance problems.
- GitHub Actions and GitLab pipeline troubleshooting.
- Advanced debugging commands.
- Real-world troubleshooting scenarios.

**Phase 97: Git Troubleshooting — Completed.**

**Next: Phase 98 – Professional Repository Management**

We will cover professional repository structure, governance, permissions, documentation, branch policies, repository maintenance, versioning, security, and long-term management of enterprise repositories.