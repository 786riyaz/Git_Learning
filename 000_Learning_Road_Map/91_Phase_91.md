# Phase 91: Git Command Mastery (Complete Practical Guide)

In the previous phases, we covered Git fundamentals, intermediate and advanced concepts, GitHub, GitLab, CI/CD, and interview questions.

Now we will focus on **mastering Git commands through practical usage**.

The goal is not just to memorize commands. You should understand:

- What each command does.
- When to use it.
- What happens internally.
- How commands work together.
- How to troubleshoot mistakes.
- Which commands are safe and which can destroy work.

We will use practical examples based on a Node.js Expense Tracker project.

## Topics Covered

1. Essential Git Commands.
2. Git Configuration Commands.
3. Repository Initialization and Cloning.
4. File Management Commands.
5. Staging and Commit Commands.
6. Git History Commands.
7. Branching Commands.
8. Merge and Rebase Commands.
9. Remote Repository Commands.
10. Reset, Restore, and Revert.
11. Stash and Cherry-Pick.
12. Reflog and Recovery.
13. Git Plumbing Commands.
14. Git Debugging Commands.
15. Real-World Command Exercises.

---

# Section 1: Essential Git Commands

These are the commands you should know before working with any Git repository.

## 1. Check Git Version

```bash
git --version
```

Displays the installed Git version.

Example output:

```text
git version 2.52.0.windows.1
```

Your exact version may differ.

## 2. Check Repository Status

```bash
git status
```

Displays:

- Current branch.
- Modified files.
- Untracked files.
- Staged files.
- Uncommitted changes.

Example:

```text
On branch main

Changes not staged for commit:
  modified: app.js

Untracked files:
  config.js
```

## 3. Initialize a Repository

```bash
git init
```

Creates a new Git repository in the current directory.

## 4. Clone a Repository

```bash
git clone REPOSITORY_URL
```

Creates a local copy of an existing repository.

Example:

```bash
git clone https://github.com/user/expense-tracker.git
```

## 5. Add Files to Staging

Stage a particular file:

```bash
git add app.js
```

Stage all changes in the current directory:

```bash
git add .
```

Stage tracked modifications and deletions throughout the working tree:

```bash
git add -u
```

## 6. Commit Changes

```bash
git commit -m "Add authentication"
```

Creates a commit containing the staged changes.

## 7. View Commit History

```bash
git log
```

Compact history:

```bash
git log --oneline
```

Last five commits:

```bash
git log -5 --oneline
```

## 8. View File Differences

Unstaged changes:

```bash
git diff
```

Staged changes:

```bash
git diff --staged
```

Compare two branches:

```bash
git diff main feature/login
```

## 9. Push Changes

```bash
git push origin main
```

Push a new branch and set upstream:

```bash
git push -u origin feature/login
```

## 10. Pull Changes

```bash
git pull origin main
```

Fetches and integrates changes from the remote branch.

---

# Section 2: Git Configuration Commands

Git configuration controls your identity, editor, default behavior, and other settings.

## 11. Set Global Username

```bash
git config --global user.name "Your Name"
```

## 12. Set Global Email

```bash
git config --global user.email "you@example.com"
```

## 13. Check Username

```bash
git config user.name
```

## 14. Check Email

```bash
git config user.email
```

## 15. View All Configuration

```bash
git config --list
```

## 16. View Configuration With Its Source

```bash
git config --list --show-origin
```

Useful when the same setting exists at multiple configuration levels.

## 17. Set Default Branch Name

```bash
git config --global init.defaultBranch main
```

Now newly initialized repositories will use `main` as their default branch name.

## 18. Set Default Editor

Example using VS Code:

```bash
git config --global core.editor "code --wait"
```

The `--wait` option makes Git wait for the editor to close.

## 19. Enable Colored Output

```bash
git config --global color.ui auto
```

## 20. Remove a Configuration Setting

```bash
git config --global --unset user.name
```

## 21. Set Repository-Specific Configuration

```bash
git config user.name "Project Developer"
```

Without `--global`, Git normally updates the current repository's configuration.

### Configuration Levels

| Level | Command | Scope |
|---|---|---|
| System | `git config --system` | All users on the system |
| Global | `git config --global` | Current user |
| Local | `git config --local` | Current repository |
| Worktree | `git config --worktree` | Current worktree, when enabled |

Local configuration normally overrides global configuration, and global configuration overrides system configuration.

---

# Section 3: Repository Initialization and Cloning

## 22. Initialize a Repository

```bash
mkdir expense-tracker
cd expense-tracker
git init
```

This creates a Git repository.

## 23. Initialize With a Specific Branch Name

```bash
git init -b main
```

## 24. Clone a Repository

```bash
git clone https://github.com/user/expense-tracker.git
```

## 25. Clone Into a Custom Directory

```bash
git clone REPOSITORY_URL my-expense-app
```

## 26. Clone a Specific Branch

```bash
git clone -b develop REPOSITORY_URL
```

## 27. Clone Without Full History

```bash
git clone --depth 1 REPOSITORY_URL
```

This creates a shallow clone.

## 28. Clone Only a Selected Branch

```bash
git clone --single-branch --branch main REPOSITORY_URL
```

## 29. Clone With Submodules

```bash
git clone --recurse-submodules REPOSITORY_URL
```

## 30. Check Repository Root

```bash
git rev-parse --show-toplevel
```

Displays the root directory of the current repository.

---

# Section 4: File Management Commands

## 31. Check File Status

```bash
git status
```

## 32. Stage a File

```bash
git add app.js
```

## 33. Stage Multiple Files

```bash
git add app.js server.js package.json
```

## 34. Stage a Directory

```bash
git add src/
```

## 35. Stage All Changes

```bash
git add -A
```

Stages additions, modifications, and deletions throughout the working tree.

## 36. Remove a Tracked File

```bash
git rm app.js
```

Removes the file from the working tree and stages the deletion.

## 37. Stop Tracking a File but Keep It Locally

```bash
git rm --cached .env
```

The file remains on your computer but is removed from Git's index.

Add it to `.gitignore`:

```gitignore
.env
```

## 38. Rename a File

```bash
git mv old.js new.js
```

This stages the rename operation.

Git detects renames by comparing file content; it does not fundamentally store a special rename object.

## 39. Restore a File

Discard unstaged changes in a tracked file:

```bash
git restore app.js
```

## 40. Unstage a File

```bash
git restore --staged app.js
```

The file remains modified in the working directory.

## 41. Check Ignored Files

```bash
git status --ignored
```

## 42. Find Which `.gitignore` Rule Matches a File

```bash
git check-ignore -v node_modules/
```

Useful when a file is not being tracked and you want to know why.

---

# Section 5: Staging and Commit Commands

## 43. Create a Commit

```bash
git commit -m "Add expense management"
```

## 44. Commit All Tracked Modifications

```bash
git commit -am "Update expense validation"
```

Important: `-a` automatically stages modifications and deletions of tracked files, but it does not stage new untracked files.

## 45. Amend the Latest Commit Message

```bash
git commit --amend -m "Improve expense validation"
```

This replaces the latest commit with a new commit.

## 46. Add Changes to the Previous Commit

```bash
git add app.js
git commit --amend --no-edit
```

This updates the latest commit without changing its message.

## 47. Create an Empty Commit

```bash
git commit --allow-empty -m "Trigger CI pipeline"
```

Useful when you need a commit to trigger an automation workflow without changing project files.

## 48. Create a Signed Commit

```bash
git commit -S -m "Add authentication"
```

Requires a configured signing key.

## 49. View Commit Details

```bash
git show HEAD
```

## 50. View Only the Latest Commit Summary

```bash
git show --stat HEAD
```

---

# Section 6: Git History Commands

## 51. View Full History

```bash
git log
```

## 52. Compact History

```bash
git log --oneline
```

## 53. View Graphical History

```bash
git log --oneline --graph --all --decorate
```

This is one of the most useful commands for understanding branch history.

## 54. View Last Five Commits

```bash
git log -5 --oneline
```

## 55. View Commits by Author

```bash
git log --author="Developer"
```

## 56. View Commits Within a Date Range

```bash
git log --since="2026-01-01" --until="2026-11-26"
```

## 57. View History of a Specific File

```bash
git log -- app.js
```

## 58. View File History With Patches

```bash
git log -p -- app.js
```

## 59. View Commit Statistics

```bash
git log --stat
```

## 60. View a Specific Commit

```bash
git show a123456
```

## 61. Find Which Commit Changed a Line

```bash
git blame app.js
```

For specific lines:

```bash
git blame -L 10,30 app.js
```

## 62. Search Commit Messages

```bash
git log --grep="authentication"
```

## 63. Search for a String in Git History

```bash
git log -S "calculateTax" -- app.js
```

`-S` finds commits where the number of occurrences of the specified string changes.

For a regular-expression-based diff search:

```bash
git log -G "calculateTax" -- app.js
```

---

# Section 7: Branching Commands

## 64. List Local Branches

```bash
git branch
```

## 65. List Remote Branches

```bash
git branch -r
```

## 66. List All Branches

```bash
git branch -a
```

## 67. Create a Branch

```bash
git branch feature/login
```

## 68. Switch Branch

```bash
git switch feature/login
```

## 69. Create and Switch to a Branch

```bash
git switch -c feature/login
```

## 70. Rename Current Branch

```bash
git branch -m feature/authentication
```

## 71. Rename Another Branch

```bash
git branch -m old-name new-name
```

## 72. Delete a Merged Branch

```bash
git branch -d feature/login
```

## 73. Force Delete a Branch

```bash
git branch -D feature/login
```

Be careful: this can delete a branch containing commits not merged elsewhere.

## 74. Check Current Branch

```bash
git branch --show-current
```

## 75. Show Branch Tracking Information

```bash
git branch -vv
```

## 76. Create a Branch From a Specific Commit

```bash
git branch recovery a123456
```

## 77. Switch to a Remote Branch

```bash
git switch --track origin/feature/login
```

This creates a local tracking branch when the branch is not already present locally.

---

# Section 8: Merge and Rebase Commands

## 78. Merge Another Branch

```bash
git merge feature/login
```

The current branch is the destination.

## 79. Create a Merge Commit Even When Fast-Forward Is Possible

```bash
git merge --no-ff feature/login
```

## 80. Allow Only Fast-Forward Merges

```bash
git merge --ff-only feature/login
```

## 81. Squash Merge

```bash
git merge --squash feature/login
```

Then:

```bash
git commit -m "Add authentication"
```

## 82. Abort a Merge

```bash
git merge --abort
```

## 83. Continue a Merge

After resolving conflicts:

```bash
git add .
git merge --continue
```

## 84. Rebase Onto Another Branch

```bash
git rebase main
```

Usually run while checked out on the feature branch.

## 85. Interactive Rebase

```bash
git rebase -i HEAD~5
```

## 86. Abort Rebase

```bash
git rebase --abort
```

## 87. Continue Rebase

```bash
git rebase --continue
```

## 88. Skip a Commit During Rebase

```bash
git rebase --skip
```

## 89. Rebase Onto a Specific Base

```bash
git rebase --onto main feature-old feature-new
```

## 90. Rebase While Preserving Merge Structure

```bash
git rebase --rebase-merges main
```

---

# Section 9: Remote Repository Commands

## 91. View Configured Remotes

```bash
git remote
```

## 92. View Remote URLs

```bash
git remote -v
```

## 93. Add a Remote

```bash
git remote add origin REPOSITORY_URL
```

## 94. Change Remote URL

```bash
git remote set-url origin NEW_REPOSITORY_URL
```

## 95. Rename a Remote

```bash
git remote rename origin github
```

## 96. Remove a Remote

```bash
git remote remove origin
```

## 97. Fetch Changes

```bash
git fetch origin
```

## 98. Fetch All Remotes

```bash
git fetch --all
```

## 99. Fetch and Prune Deleted Remote Branches

```bash
git fetch --prune
```

## 100. Pull Changes

```bash
git pull origin main
```

## 101. Pull Using Rebase

```bash
git pull --rebase origin main
```

## 102. Push Changes

```bash
git push origin main
```

## 103. Push a New Branch and Set Upstream

```bash
git push -u origin feature/login
```

## 104. Push All Local Branches

```bash
git push --all origin
```

## 105. Push All Tags

```bash
git push --tags
```

## 106. Delete a Remote Branch

```bash
git push origin --delete feature/login
```

## 107. Safely Force Push

```bash
git push --force-with-lease origin feature/login
```

Use only when a history rewrite is intended and coordinated.

---

# Section 10: Reset, Restore, and Revert

These commands are essential for recovering from mistakes.

## 108. Soft Reset

```bash
git reset --soft HEAD~1
```

Moves HEAD while keeping the changes staged.

## 109. Mixed Reset

```bash
git reset --mixed HEAD~1
```

Moves HEAD and unstages the changes while keeping them in the working directory.

## 110. Hard Reset

```bash
git reset --hard HEAD~1
```

Moves HEAD and resets the index and working directory.

**Warning:** Uncommitted changes can be permanently lost.

## 111. Reset to a Specific Commit

```bash
git reset --hard a123456
```

## 112. Restore an Unstaged File

```bash
git restore app.js
```

## 113. Unstage a File

```bash
git restore --staged app.js
```

## 114. Restore a File From an Earlier Commit

```bash
git restore --source=HEAD~1 app.js
```

## 115. Revert a Commit

```bash
git revert HEAD
```

Creates a new commit that reverses the changes introduced by the target commit.

## 116. Revert Without Immediately Committing

```bash
git revert --no-commit HEAD
```

## 117. Revert a Merge Commit

```bash
git revert -m 1 <merge-commit-hash>
```

The `-m 1` option specifies the first parent as the mainline.

This is important because reverting a merge commit requires Git to know which parent should be treated as the mainline.

---

# Section 11: Stash and Cherry-Pick

## 118. Stash Changes

```bash
git stash
```

## 119. Create a Named Stash

```bash
git stash push -m "Expense export work"
```

## 120. Stash Untracked Files

```bash
git stash -u
```

## 121. Stash Ignored Files Too

```bash
git stash -a
```

## 122. List Stashes

```bash
git stash list
```

## 123. View Stash Changes

```bash
git stash show -p stash@{0}
```

## 124. Apply Latest Stash

```bash
git stash apply
```

## 125. Pop Latest Stash

```bash
git stash pop
```

## 126. Apply a Specific Stash

```bash
git stash apply stash@{1}
```

## 127. Delete a Stash

```bash
git stash drop stash@{0}
```

## 128. Delete All Stashes

```bash
git stash clear
```

## 129. Create a Branch From a Stash

```bash
git stash branch recovery-feature stash@{0}
```

## 130. Cherry-Pick a Commit

```bash
git cherry-pick a123456
```

## 131. Cherry-Pick Without Committing Immediately

```bash
git cherry-pick --no-commit a123456
```

## 132. Continue Cherry-Pick

```bash
git cherry-pick --continue
```

## 133. Abort Cherry-Pick

```bash
git cherry-pick --abort
```

## 134. Skip a Cherry-Picked Commit

```bash
git cherry-pick --skip
```

---

# Section 12: Reflog and Recovery

## 135. View Reflog

```bash
git reflog
```

## 136. View HEAD Reflog

```bash
git reflog HEAD
```

## 137. View Branch Reflog

```bash
git reflog show main
```

## 138. Recover a Previous Commit

```bash
git branch recovery HEAD@{1}
```

This creates a branch pointing to the commit identified by that reflog entry.

## 139. Inspect Unreachable Objects

```bash
git fsck --full --no-reflogs --unreachable
```

## 140. Recover an Unreachable Commit

```bash
git branch recovery <commit-hash>
```

Only works if the commit object still exists.

---

# Section 13: Git Plumbing Commands

These commands are particularly useful for understanding Git internals.

## 141. Calculate a File's Object Hash

```bash
git hash-object app.js
```

## 142. Write an Object to the Database

```bash
git hash-object -w app.js
```

## 143. Inspect an Object's Type

```bash
git cat-file -t HEAD
```

## 144. Inspect an Object's Size

```bash
git cat-file -s HEAD
```

## 145. Display Object Content

```bash
git cat-file -p HEAD
```

## 146. Display Tree Entries

```bash
git ls-tree HEAD
```

## 147. Inspect Staged File Entries

```bash
git ls-files
```

## 148. Inspect Unmerged Index Entries

```bash
git ls-files -u
```

## 149. Create a Tree From the Index

```bash
git write-tree
```

## 150. Create a Commit Object

```bash
tree_hash=$(git write-tree)
git commit-tree "$tree_hash" -m "Manual commit"
```

This is a low-level operation and does not automatically move the current branch.

## 151. Resolve HEAD

```bash
git rev-parse HEAD
```

## 152. Inspect Symbolic HEAD

```bash
git symbolic-ref HEAD
```

## 153. Update a Reference

```bash
git update-ref refs/heads/test HEAD
```

This creates or updates a reference named `test` to the current commit.

---

# Section 14: Git Debugging and Maintenance Commands

## 154. Check Repository Integrity

```bash
git fsck --full
```

## 155. Optimize Repository

```bash
git gc
```

## 156. Inspect Object Storage

```bash
git count-objects -vH
```

## 157. Preview Untracked File Deletion

```bash
git clean -n
```

## 158. Delete Untracked Files

```bash
git clean -f
```

## 159. Delete Untracked Files and Directories

```bash
git clean -fd
```

## 160. Delete Ignored and Untracked Files

```bash
git clean -fdx
```

**Warning:** `git clean -fdx` can remove ignored files such as local environment files and dependency directories. Preview first.

## 161. Find a Bug-Introducing Commit

```bash
git bisect start
git bisect bad
git bisect good <commit-hash>
```

After testing candidate commits:

```bash
git bisect good
```

Or:

```bash
git bisect bad
```

Finish:

```bash
git bisect reset
```

## 162. Enable Reuse Recorded Resolution

```bash
git config --global rerere.enabled true
```

## 163. List Worktrees

```bash
git worktree list
```

## 164. Add a Worktree

```bash
git worktree add ../hotfix -b hotfix/payment
```

## 165. Remove a Worktree

```bash
git worktree remove ../hotfix
```

## 166. Remove Stale Worktree Metadata

```bash
git worktree prune
```

---

# Section 15: Git Tags Commands

## 167. Create Lightweight Tag

```bash
git tag v1.0.0
```

## 168. Create Annotated Tag

```bash
git tag -a v1.0.0 -m "First stable release"
```

## 169. List Tags

```bash
git tag
```

## 170. View Tag Details

```bash
git show v1.0.0
```

## 171. Push a Tag

```bash
git push origin v1.0.0
```

## 172. Push All Tags

```bash
git push --tags
```

## 173. Delete Local Tag

```bash
git tag -d v1.0.0
```

## 174. Delete Remote Tag

```bash
git push origin --delete v1.0.0
```

---

# Section 16: Git Command Cheat Sheet

This is a compact reference for everyday development.

| Task | Command |
|---|---|
| Check version | `git --version` |
| Initialize repository | `git init` |
| Clone repository | `git clone URL` |
| Check status | `git status` |
| Stage file | `git add file` |
| Stage all changes | `git add -A` |
| Commit | `git commit -m "message"` |
| View history | `git log --oneline` |
| View changes | `git diff` |
| View staged changes | `git diff --staged` |
| Create branch | `git branch name` |
| Switch branch | `git switch name` |
| Create and switch | `git switch -c name` |
| Merge branch | `git merge name` |
| Rebase | `git rebase main` |
| Add remote | `git remote add origin URL` |
| View remotes | `git remote -v` |
| Fetch | `git fetch origin` |
| Pull | `git pull origin main` |
| Push | `git push origin main` |
| Undo latest commit, keep staged | `git reset --soft HEAD~1` |
| Unstage file | `git restore --staged file` |
| Discard unstaged changes | `git restore file` |
| Revert commit | `git revert HASH` |
| Stash | `git stash` |
| Apply stash | `git stash apply` |
| Cherry-pick | `git cherry-pick HASH` |
| Reflog | `git reflog` |
| Create tag | `git tag -a v1.0.0 -m "Release"` |
| Git blame | `git blame file` |
| Git bisect | `git bisect start` |
| Repository integrity | `git fsck --full` |
| Repository optimization | `git gc` |

---

# Section 17: Practical Git Command Exercises

Now let's test your understanding through practical tasks.

Use a sample project named:

```text
expense-tracker/
│
├── frontend/
│   ├── app.js
│   └── index.html
│
├── backend/
│   ├── server.js
│   └── database.js
│
├── package.json
└── README.md
```

## Exercise 1: Repository Setup

Perform the following:

1. Create an `expense-tracker` folder.
2. Initialize a Git repository.
3. Configure your Git username and email.
4. Create a `README.md`.
5. Stage the README.
6. Commit it with the message `Initial commit`.
7. Check repository status.

Expected command sequence:

```bash
mkdir expense-tracker
cd expense-tracker

git init -b main

git config user.name "Developer"
git config user.email "developer@example.com"

echo "# Expense Tracker" > README.md

git add README.md

git commit -m "Initial commit"

git status
```

## Exercise 2: Branch Management

Tasks:

1. Create a branch named `feature/auth`.
2. Switch to it.
3. Create `auth.js`.
4. Commit the file.
5. Switch back to main.
6. Merge the feature branch.
7. View the commit history.

Commands:

```bash
git switch -c feature/auth

echo "Authentication module" > auth.js

git add auth.js

git commit -m "Add authentication module"

git switch main

git merge feature/auth

git log --oneline --graph --all
```

## Exercise 3: Stash

Tasks:

1. Create a branch named `feature/export`.
2. Modify `README.md`.
3. Stash your changes.
4. Switch to main.
5. Return to the feature branch.
6. Restore your changes.

Commands:

```bash
git switch -c feature/export

echo "Export functionality" >> README.md

git stash push -m "Export feature work"

git switch main

git switch feature/export

git stash pop
```

## Exercise 4: Reset

Tasks:

1. Create a commit.
2. Undo the commit while keeping changes staged.
3. Verify the staging area.

Commands:

```bash
git add .
git commit -m "Add export feature"

git reset --soft HEAD~1

git status
```

## Exercise 5: Remote Repository

Tasks:

1. Create a GitHub repository.
2. Add it as `origin`.
3. Push your main branch.
4. Create a feature branch.
5. Push the feature branch.

Commands:

```bash
git remote add origin REPOSITORY_URL

git push -u origin main

git switch -c feature/report

git push -u origin feature/report
```

## Exercise 6: Recover a Deleted Branch

Tasks:

1. Create a branch.
2. Make a commit.
3. Delete the branch.
4. Inspect reflog.
5. Recover the branch.

Commands:

```bash
git switch -c feature/recovery

echo "Recovery test" > recovery.txt

git add recovery.txt

git commit -m "Add recovery test"

git switch main

git branch -D feature/recovery

git reflog
```

Find the relevant commit hash and recreate the branch:

```bash
git branch feature/recovery <commit-hash>
```

---

# Section 18: Important Interview Command Challenges

Try to write the commands yourself.

| No. | Task |
|---|---|
| 1 | Display the current Git branch. |
| 2 | Show the last ten commits. |
| 3 | Display all local and remote branches. |
| 4 | Create and switch to a new branch. |
| 5 | Delete a merged branch. |
| 6 | Undo the latest commit while keeping changes staged. |
| 7 | Undo the latest commit while keeping changes unstaged. |
| 8 | Permanently reset the working tree to the previous commit. |
| 9 | Unstage a particular file. |
| 10 | Temporarily save uncommitted changes. |
| 11 | Restore a particular stash. |
| 12 | Apply a specific commit from another branch. |
| 13 | Find the commit that introduced a bug. |
| 14 | Recover a deleted branch. |
| 15 | Display the complete branch history graph. |
| 16 | Compare two branches. |
| 17 | Remove a remote branch. |
| 18 | Create an annotated release tag. |
| 19 | Push all tags. |
| 20 | Inspect repository integrity. |

---

# Phase 91: Final Revision

You should now be familiar with the following command categories:

| Category | Commands |
|---|---|
| Configuration | `config`, `--global`, `--local` |
| Repository | `init`, `clone`, `rev-parse` |
| File Management | `add`, `rm`, `mv`, `restore` |
| Commit | `commit`, `commit --amend`, `show` |
| History | `log`, `blame`, `reflog`, `bisect` |
| Branching | `branch`, `switch`, `checkout` |
| Integration | `merge`, `rebase`, `cherry-pick` |
| Remote | `remote`, `fetch`, `pull`, `push` |
| Undo | `reset`, `restore`, `revert` |
| Stash | `stash`, `apply`, `pop`, `drop` |
| Tags | `tag`, `show` |
| Internals | `cat-file`, `hash-object`, `write-tree` |
| Maintenance | `gc`, `fsck`, `clean` |
| Worktrees | `worktree add`, `list`, `remove` |

## Phase 91 Completed

You have covered more than 170 Git commands and their practical applications.

**Next: Phase 92 – Branching and Merging Mastery**

We will study branching and merging in greater depth:

1. Understanding Git Branch Internals.
2. HEAD and Branch References.
3. Branch Creation and Management.
4. Tracking Branches.
5. Upstream Branches.
6. Fast-Forward Merges.
7. Three-Way Merges.
8. Squash Merges.
9. Merge Conflicts.
10. Rebase vs Merge.
11. Advanced Branching Strategies.
12. Git Flow.
13. Trunk-Based Development.
14. Real-World Team Workflows.
15. Branching and Merging Practical Exercises.