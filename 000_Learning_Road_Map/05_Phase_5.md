# Phase 5: Git Basic Commands

(Beginner Level) (Git Roadmap – Phase 5)

In Phase 4, we learned about Git repositories, Working Directory, Staging Area, Local Repository, Remote Repository, and the `.git` directory.

Now we will start learning actual Git commands.

This is a very important phase because you will use these commands regularly while working on real-world projects.

# 1\. What are Git Commands?

Git commands are instructions that we execute through a terminal to interact with Git.

Using Git commands, we can\:

- Initialize repositories.
- Track changes.
- Stage files.
- Create commits.
- View project history.
- Compare changes.
- Rename files.
- Delete tracked files.
- Manage repositories.

Example\:

```
git init
```



This command initializes a new Git repository.

### Where can we execute Git commands?

You can execute Git commands in\:

- Git Bash.
- Windows PowerShell.
- Command Prompt.
- VS Code Terminal.
- Windows Terminal.

---

# 2\. Understanding Git Command Syntax

A typical Git command follows this structure\:

```
git <command> [options] [arguments]
```



Let's understand each part.

| Part | Meaning |
|--------|--------|
| `git` | Git executable |
| `<command>` | Operation to perform |
| `[options]` | Optional flags or settings |
| `[arguments]` | Values supplied to the command |

Example\:

```
git commit -m "Initial commit"
```



Here\:

- `git` \= Git executable.
- `commit` \= Command.
- `-m` \= Option to provide a commit message.
- `"Initial commit"` \= Commit message.

---

# 3\. `git init` – Initialize a Repository

We already introduced this command in Phase 4. Now let's understand it more deeply.

**Definition\:** `git init` initializes a new Git repository in the current directory.

### Syntax

```
git init
```



### Example

Suppose you create a project\:

```
mkdir git-practice
cd git-practice
```



Now initialize Git\:

```
git init
```



Expected output\:

```
Initialized empty Git repository in
.../git-practice/.git/
```



Git creates a hidden `.git` directory.

Your project becomes\:

```
git-practice/
│
└── .git/
```



### Additional usage

Initialize a specific directory\:

```
git init my-project
```



Initialize a bare repository\:

```
git init --bare
```



### Important points

- `git init` does not automatically track files.
- It does not create a commit.
- It does not connect your project to GitHub.
- It creates the Git repository metadata.

---

# 4\. `git status` – Check Repository Status

**Definition\:** `git status` displays the current state of your Git repository.

It tells you\:

- Which files are modified.
- Which files are staged.
- Which files are untracked.
- Whether there are changes to commit.
- Which branch you are currently using.

### Syntax

```
git status
```



### Example 1: Empty Repository

Execute\:

```
git status
```



Output\:

```
On branch main

No commits yet

nothing to commit
```



This means\:

- Current branch is `main`\.
- No commits exist.
- No changes are pending.

### Example 2: Create a New File

Create a file\:

```
touch app.js
```



Now execute\:

```
git status
```



Output\:

```
On branch main

No commits yet

Untracked files:
  app.js

nothing added to commit but untracked files present
```



Why is `app.js` untracked?

Because Git knows the repository exists, but you haven't instructed Git to track this file.

### Example 3: Short Status

```
git status --short
```



Example output\:

```
?? app.js
```



Here\:

\- `??` means the file is untracked.

We will understand the other status symbols in Phase 6.

### Important

`git status` does not modify your files or repository history. It only reports the current state.

---

# 5\. `git add` – Add Files to Staging Area

**Definition\:** `git add` stages changes from the Working Directory into the Staging Area.

This tells Git which changes you want to include in your next commit.

### Syntax

```
git add <file-name>
```



### Example 1: Add a Specific File

Suppose your project contains\:

```
git-practice/
│
├── app.js
├── index.html
└── style.css
```



To stage only `app.js`\:

```
git add app.js
```



Now `app.js` is staged.

### Example 2: Add Multiple Files

```
git add app.js index.html
```



This stages both files.

### Example 3: Add All Changes

```
git add .
```



This stages changes under the current directory, including new, modified and deleted files.

### Example 4: Add All Changes in the Repository

```
git add -A
```



This stages additions, modifications and deletions throughout the repository, regardless of the current subdirectory.

### Example 5: Add All JavaScript Files

```
git add *.js
```



This matches JavaScript files in the current directory.

For matching files recursively or using more advanced patterns, Git pathspecs can be used.

### Important Difference

| Command | Purpose |
|--------|--------|
| `git add app.js` | Stage one file |
| `git add app.js index.html` | Stage specific files |
| `git add .` | Stage changes under current directory |
| `git add -A` | Stage all repository changes |

**Important\:** `git add` does not create a commit. It only updates the Staging Area.

---

# 6\. `git commit` – Save Changes in Local Repository

**Definition\:** `git commit` records the staged changes as a new commit in your local Git repository.

A commit represents a snapshot of your project at a particular point in time.

### Syntax

```
git commit -m "Commit message"
```



### Example

First, create a file\:

```
// app.js

console.log("Hello Git");
```



Stage it\:

```
git add app.js
```



Now commit it\:

```
git commit -m "Add initial application file"
```



Example output\:

```
[main (root-commit) a1b2c3d] Add initial application file
 1 file changed, 1 insertion(+)
 create mode 100644 app.js
```



Let's understand this output.

| Output | Meaning |
|--------|--------|
| `main` | Current branch |
| `root-commit` | First commit in the history |
| `a1b2c3d` | Abbreviated commit hash (illustrative) |
| `1 file changed` | One file was included |
| `1 insertion(+)` | One line was added |

### What happens internally?

When you execute\:

```
git commit -m "Add initial application file"
```



Git\:

1. Reads the staged changes.
2. Creates or reuses required Git objects.
3. Creates a commit object.
4. Updates the current branch reference.
5. Records the commit in local repository history.

### Important

Only staged changes are included in a normal commit.

If you modify a file after staging it, those later modifications are not automatically included in the previous staging operation.

---

# 7\. `git log` – View Commit History

**Definition\:** `git log` displays the commit history of your repository.

It helps you understand\:

- Who made a commit.
- When the commit was created.
- What the commit message was.
- The commit hash.
- The parent commit.

### Syntax

```
git log
```



Example output\:

```
commit a1b2c3d4e5f6...
Author: Riyaz Khan <riyaz@example.com>
Date:   Thu Nov 26 08:30:00 2026

    Add initial application file
```



### Useful Git Log Options

**1\. One-line history**

```
git log --oneline
```



Output\:

```
a1b2c3d Add initial application file
```



**2\. Show graphical history**

```
git log --graph
```



**3\. Show all branches**

```
git log --all
```



**4\. Show statistics**

```
git log --stat
```



**5\. Show actual code changes**

```
git log -p
```



**6\. Show a limited number of commits**

```
git log -5
```



Displays the latest five commits.

### Why is `git log` important?

Suppose your application worked correctly yesterday but is broken today.

You can inspect commit history to understand what changed between those versions.

---

# 8\. `git diff` – Compare Changes

**Definition\:** `git diff` displays differences between versions of files or different Git states.

It helps developers identify exactly what changed.

### Example

Initially, your `app.js` contains\:

```
console.log("Hello World");
```



You modify it\:

```
console.log("Hello Git");
```



Now execute\:

```
git diff
```



Example output\:

```
-console.log("Hello World");
+console.log("Hello Git");
```



Understanding the output\:

| Symbol | Meaning |
|--------|--------|
| `-` | Removed line |
| `+` | Added line |

### Important Git Diff Commands

**1\. Compare Working Directory with Staging Area**

```
git diff
```



Displays unstaged changes.

**2\. Compare Staging Area with Last Commit**

```
git diff --cached
```



Displays staged changes.

**3\. Compare Working Directory with Last Commit**

```
git diff HEAD
```



Displays changes relative to the current commit, including staged and unstaged tracked-file changes.

**4\. Compare Two Commits**

```
git diff commit1 commit2
```



Compares the project states represented by the two commits.

### Important

`git diff` only displays differences. It does not modify files or create commits.

---

# 9\. `git show` – Display Commit Details

**Definition\:** `git show` displays detailed information about Git objects, commonly commits.

It can show\:

- Commit information.
- Author.
- Date.
- Commit message.
- File changes.
- Code differences.

### Syntax

```
git show
```



This displays details of the current commit.

### Show a Specific Commit

```
git show a1b2c3d
```



Here, `a1b2c3d` represents an example commit hash.

### Show Only Commit Statistics

```
git show --stat
```



### Show a Specific File from a Commit

```
git show HEAD:app.js
```



This displays the version of `app.js` stored in the current commit.

### Difference Between `git log` and `git show`

| git log | git show |
|--------|--------|
| Displays commit history | Displays details of an object |
| Useful for browsing commits | Useful for inspecting a specific commit |
| Shows commit summaries | Can show the commit's code changes |

---

# 10\. `git rm` – Remove Files

**Definition\:** `git rm` removes files from the Working Directory and stages their removal from Git's index.

### Example

Suppose your project contains\:

```
my-project/
│
├── app.js
├── test.js
└── README.md
```



You want to delete `test.js`\.

Execute\:

```
git rm test.js
```



Git\:

1. Removes `test.js` from the Working Directory.
2. Stages the deletion.

You can verify this using\:

```
git status
```



### Useful Options

**1\. Remove a file from Git and disk**

```
git rm test.js
```



**2\. Remove a file only from Git tracking, keeping it on disk**

```
git rm --cached .env
```



This is useful when you accidentally started tracking a file that should not be committed.

**3\. Force removal**

```
git rm -f test.js
```



This forces removal when Git would otherwise refuse due to certain staged or working-tree changes.

### Important

`git rm` stages the deletion. You still need to commit it to record the deletion in repository history.

---

# 11\. `git mv` – Rename or Move Files

**Definition\:** `git mv` moves or renames a file and updates Git's index accordingly.

### Example 1: Rename a File

Initially\:

```
my-project/
└── app.js
```



Execute\:

```
git mv app.js server.js
```



Now\:

```
my-project/
└── server.js
```



### Example 2: Move a File

Initially\:

```
my-project/
│
├── app.js
└── src/
```



Execute\:

```
git mv app.js src/app.js
```



Now\:

```
my-project/
│
└── src/
    └── app.js
```



### Important

Git does not store file renames as a special object operation in commit history.

It stores snapshots, and Git detects renames when comparing changes.

`git mv` is essentially a convenient combination of moving a file on disk and updating the Git index.

---

# 12\. `git help` – Access Git Documentation

**Definition\:** `git help` displays documentation about Git commands.

It helps developers understand command syntax, options, and behavior.

### Example 1: General Git Help

```
git help
```



### Example 2: Help for a Specific Command

```
git help commit
```



### Example 3: Short Help

```
git commit -h
```



You can also use\:

```
git --help
```



Official documentation\:

[Git Official Command Documentation](https://git-scm.com/docs)

---

# 13\. Complete Practical Exercise

Now let's combine everything we learned.

We will create a small project and perform Git operations.

(Hands-on Practice)

### Step 1: Create a project

```
mkdir git-phase-5
cd git-phase-5
```



### Step 2: Initialize Git

```
git init
```



### Step 3: Create files

```
touch app.js
touch README.md
```



Add this content to `app.js`\:

```
console.log("Welcome to Git");
```



### Step 4: Check repository status

```
git status
```



You should see two untracked files.

### Step 5: Stage files

```
git add .
```



### Step 6: Check status again

```
git status
```



Now both files should be staged.

### Step 7: Create your first commit

```
git commit -m "Initial project setup"
```



### Step 8: Check commit history

```
git log --oneline
```



### Step 9: Modify app.js

Change\:

```
console.log("Welcome to Git");
```



To\:

```
console.log("Welcome to Git and GitHub");
```



### Step 10: Compare changes

```
git diff
```



You should see the removed and added lines.

### Step 11: Stage and commit the modification

```
git add app.js

git commit -m "Update welcome message"
```



### Step 12: View complete history

```
git log --oneline
```



Expected output (example)\:

```
b2c3d4e Update welcome message
a1b2c3d Initial project setup
```



Congratulations\! You have now performed your first complete Git workflow.

---

# 14\. Git Commands Cheat Sheet

Here is a quick revision table.

| Command | Purpose |
|--------|--------|
| `git init` | Initialize repository |
| `git status` | Check repository status |
| `git status --short` | Compact repository status |
| `git add app.js` | Stage a specific file |
| `git add .` | Stage changes under current directory |
| `git add -A` | Stage all repository changes |
| `git commit -m "message"` | Create a commit |
| `git log` | View commit history |
| `git log --oneline` | Compact commit history |
| `git diff` | View unstaged changes |
| `git diff --cached` | View staged changes |
| `git show` | Inspect current commit |
| `git rm file.js` | Remove and stage deletion |
| `git rm --cached file.js` | Stop tracking a file but keep it locally |
| `git mv old.js new.js` | Move or rename a file |
| `git help commit` | Open command documentation |

---

# 15\. Interview Questions

### Basic

**Q1. What does `git init` do?**

It initializes a new Git repository in the current directory.

**Q2. What is the purpose of `git status`?**

It displays the current state of the repository, including staged, unstaged and untracked changes.

**Q3. What does `git add` do?**

It stages changes for the next commit.

**Q4. What does `git commit` do?**

It records staged changes as a new commit in the local repository.

**Q5. What is the purpose of `git log`?**

It displays the commit history.

### Intermediate

**Q6. What is the difference between `git add .` and `git add -A`?**

`git add .` stages changes under the current directory, whereas `git add -A` stages additions, modifications and deletions throughout the repository.

**Q7. What is the difference between `git diff` and `git diff --cached`?**

`git diff` displays unstaged changes, whereas `git diff --cached` displays staged changes.

**Q8. What does `git show` do?**

It displays detailed information about a Git object, commonly a commit and its changes.

**Q9. What does `git rm --cached` do?**

It removes a file from Git's index while keeping the file in the Working Directory.

**Q10. Does Git track file renames directly?**

No. Git detects renames by comparing file content across snapshots.

### Advanced

**Q11. What happens if you modify a file after executing `git add`?**

The new modification is unstaged because the index contains the version staged by the previous `git add`\.

**Q12. Can you commit without staging files?**

Normally, Git commits staged changes. There is also `git commit -a`, which automatically stages modifications and deletions of already tracked files, but does not include new untracked files.

**Q13. Does `git diff` modify repository files?**

No. It only displays differences.

**Q14. What does `git log --oneline` do?**

It displays a compact commit history with abbreviated commit hashes and commit messages.

---

# 16\. Phase 5 – Knowledge Check

Try answering these questions yourself.

**Phase 5 Test** (/ completed)

---

## Phase 5 – Final Revision

You should now understand\:

- Git command syntax.
- `git init`
- `git status`
- `git add`
- `git commit`
- `git log`
- `git diff`
- `git show`
- `git rm`
- `git mv`
- `git help`
- Git command options.
- Practical Git workflow.
- How to create and inspect commits.

## Next: Phase 6 – Understanding Git Staging Area

This phase will go deeper into one of the most important Git concepts.

We will cover\:

1. What exactly is the Staging Area?
2. Why does Git need a Staging Area?
3. Working Directory vs Staging Area.
4. Staging specific files.
5. Staging multiple files.
6. Staging all changes.
7. Unstaging files.
8. Removing changes from the Staging Area.
9. Understanding staged and unstaged changes.
10. Practical staging workflows.

**When ready, say: OK, Phase 6.**