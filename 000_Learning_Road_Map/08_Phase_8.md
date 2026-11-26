# Phase 8: Git Log and History

(Beginner → Intermediate) (Git Fundamentals) (Phase 8 of 100)

**Goal\:** Learn how to inspect, visualize, filter, search, and understand Git commit history using `git log`, `git show`, and `git diff`\.

By the end of this phase, you will be able to investigate who changed code, when it changed, what changed, and how a project evolved.

## 1\. What is Git history?

Git history is the record of commits that have been created in a repository.

Every commit contains information such as\:

- Commit hash (unique object identifier)
- Author and committer information
- Commit date
- Commit message
- Reference to the project snapshot
- Parent commit reference(s)

For example, imagine a Node.js application with the following development history\:

Illustrative Git history. The newest commit appears at the top, and each ordinary commit points to its parent.

The command used to display this history is\:

```
git log
```



## 2\. Understanding `git log`

The `git log` command displays commit history.

```
git log
```



Example output\:

```
commit e91f4b2a8c1234567890abcdef1234567890abcd
Author: John <john@example.com>
Date:   Wed Nov 25 14:30:00 2026 +0530

    Add authentication

commit a82d7c1b9e1234567890abcdef1234567890abcd
Author: John <john@example.com>
Date:   Tue Nov 24 11:20:00 2026 +0530

    Create user routes
```



### Understanding the output

| Field | Meaning |
|--------|--------|
| `commit` | Unique commit object ID |
| `Author` | Person who originally authored the change |
| `Date` | Author date, by default |
| Commit message | Description of the changes |

By default, `git log` displays commits reachable from your current `HEAD`, usually in reverse chronological order.

To exit the log viewer, press `q` when Git opens the pager.

## 3\. `git log --oneline`

This displays a compact version of commit history.

```
git log --oneline
```



Output\:

```
e91f4b2 Add authentication
a82d7c1 Create user routes
b53e0f9 Setup Express server
f01a2c3 Initial commit
```



Each line contains\:

```
Short-Commit-Hash Commit-Message
```



This is one of the most frequently used commands in real-world development.

### Limit the number of commits

```
git log -5
```



Displays the latest five commits.

```
git log --oneline -3
```



Displays the latest three commits in compact format.

## 4\. `git log --graph`

Git can visualize the relationships between commits.

```
git log --graph
```



A more readable version\:

```
git log --graph --oneline
```



For multiple branches\:

```
git log --graph --oneline --all
```



Example\:

```
* c42e8a1 (feature/login) Add login page
| * b19f6d2 (main) Fix API bug
|/
* a82d7c1 Create user routes
* b53e0f9 Setup Express server
* f01a2c3 Initial commit
```



This tells us that `feature/login` and `main` have diverged from the same earlier commit.

Visualizing diverged branches

```svg
<svg viewBox="0 0 340 180" width="100%" xmlns="http://www.w3.org/2000/svg"><path d="M30 153 L30 115 L30 76 Q30 60 50 60 L106 60" fill="none" stroke="#64748b" stroke-width="3" stroke-linecap="round" /><path d="M30 115 Q30 100 50 100 L106 100" fill="none" stroke="#16a34a" stroke-width="3" stroke-linecap="round" /><circle cx="30" cy="153" r="7" fill="#64748b" /><circle cx="30" cy="115" r="7" fill="#64748b" /><circle cx="106" cy="60" r="8" fill="#64748b" /><circle cx="106" cy="100" r="8" fill="#16a34a" /><text x="45" y="157" font-size="12" fill="currentColor">Initial commit</text><text x="45" y="132" font-size="11" fill="currentColor">Common ancestor</text><text x="123" y="55" font-size="12" font-weight="bold" fill="currentColor">feature/login</text><text x="123" y="72" font-size="11" fill="currentColor">Add login page</text><text x="123" y="97" font-size="12" font-weight="bold" fill="currentColor">main</text><text x="123" y="114" font-size="11" fill="currentColor">Fix API bug</text></svg>
```

Two branches can have different commits while sharing earlier history.

## 5\. `git log --all` and `--decorate`

### `--all`

```
git log --all
```



Includes commits reachable from all Git references, such as local branches, remote-tracking branches, and tags.

It does not guarantee that unreachable or dangling commits will appear.

### `--decorate`

```
git log --decorate --oneline
```



Shows reference names beside commits.

Example\:

```
e91f4b2 (HEAD -> main, origin/main) Add authentication
a82d7c1 Create user routes
```



Here\:

- `HEAD -> main` means your current checked-out branch is `main`\.
- `origin/main` represents the locally stored remote-tracking reference.

### Recommended combined command

```
git log --graph --oneline --decorate --all
```



This is an excellent command for understanding repository history.

## 6\. `git log --stat`

Displays commit information with file-change statistics.

```
git log --stat
```



Example\:

```
commit e91f4b2...
Author: John <john@example.com>

    Add authentication

 src/auth.js   | 25 +++++++++++++++++++++++++
 src/routes.js |  8 +++++++-
 2 files changed, 32 insertions(+), 1 deletion(-)
```



This helps identify which files changed and the approximate size of the change.

For a compact summary\:

```
git log --oneline --stat
```



## 7\. `git log -p`

The `-p` option displays the actual patch introduced by each commit.

```
git log -p
```



Example\:

```
commit e91f4b2...
    Add authentication

diff --git a/app.js b/app.js
--- a/app.js
+++ b/app.js
@@ -1 +1,2 @@
 console.log("Server started");
+console.log("Authentication enabled");
```



In Git diffs\:

- Lines beginning with `+` were added.
- Lines beginning with `-` were removed.
- Unprefixed lines provide context.

To inspect only the latest commit\:

```
git log -p -1
```



## 8\. `git show`

`git show` inspects an individual Git object, commonly a commit.

### Show the latest commit

```
git show
```



### Show a specific commit

```
git show e91f4b2
```



By default, for an ordinary commit, it displays commit metadata and the patch introduced by that commit.

### Show only commit statistics

```
git show --stat e91f4b2
```



### Show only the commit message and metadata

```
git show --no-patch e91f4b2
```



### Show a file as it existed in a commit

```
git show e91f4b2:src/app.js
```



This is useful when you want to inspect an older version of a file without changing your working directory.

## 9\. Understanding `git diff`

`git diff` compares changes between Git states, files, or commits.

What does each diff command compare?

Use the commands below to compare different pairs of these states.

| Command | Comparison |
|--------|--------|
| `git diff` | Working tree vs staging area |
| `git diff --staged` | Staging area vs `HEAD` |
| `git diff HEAD` | Working tree vs `HEAD` |
| `git diff HEAD~1 HEAD` | Previous commit vs latest commit |
| `git diff main feature/login` | Two branch tips |

`git diff --cached` is equivalent to `git diff --staged`\.

### Example

Suppose `app.js` was committed with\:

```
const port = 3000;
```



You change it to\:

```
const port = 5000;
```



Before staging\:

```
git diff
```



You will see the modification.

After staging\:

```
git add app.js
git diff
```



The unstaged diff is now empty (assuming no further edits).

But\:

```
git diff --staged
```



Displays the staged change.

## 10\. Filtering Git history

You can filter commits by author, date, count, file, or message.

### Filter by author

```
git log --author="John"
```



### Filter by date

```
git log --since="2 weeks ago"
```



```
git log --until="2026-11-26"
```



Combine\:

```
git log --since="2026-11-01" --until="2026-11-26"
```



### Filter by file

```
git log -- src/app.js
```



The `--` separates command options and revisions from file paths.

### Follow file history across renames

```
git log --follow -- src/app.js
```



Git attempts to trace the history of a single file through renames. Rename detection is heuristic, so it is not guaranteed in every case.

### Filter by commit message

```
git log --grep="authentication"
```



### Filter by branch

```
git log feature/login
```



### Commits in one branch but not another

```
git log main..feature/login
```



This shows commits reachable from `feature/login` that are not reachable from `main`\.

## 11\. Searching for code changes

Sometimes you do not know the commit message. You only know a function, variable, or piece of code that changed.

Git provides two useful options.

### `git log -S`

```
git log -S "authenticateUser" --oneline
```



Finds commits where the number of occurrences of the specified string changed.

For example, it can help locate the commit that added or removed a function name.

### `git log -G`

```
git log -G "authenticate.*" --oneline
```



Searches for commits whose patches contain added or removed lines matching a regular expression.

**Difference\:** `-S` is based on occurrence-count changes; `-G` is based on matching changed lines.

## 12\. Customizing Git log output

Git supports custom output formats.

```
git log --pretty=format:"%h - %an - %s"
```



Example\:

```
e91f4b2 - John - Add authentication
a82d7c1 - John - Create user routes
```



Useful placeholders\:

| Placeholder | Meaning |
|--------|--------|
| `%H` | Full commit hash |
| `%h` | Abbreviated commit hash |
| `%an` | Author name |
| `%ae` | Author email |
| `%ad` | Author date |
| `%cn` | Committer name |
| `%cd` | Committer date |
| `%s` | Commit subject |

Example\:

```
git log --pretty=format:"%h | %an | %ad | %s" --date=short
```



## 13\. Practical exercise: Investigate a Node.js repository

This exercise creates a small repository with multiple commits.

**Hands-on lab** (15–20 minutes)

Run these commands in Git Bash or a compatible terminal.

Step 1 — Create a repository [Copy]

```
mkdir git-history-practice
cd git-history-practice
git init
```



---

Step 2 — Create three commits [Copy]

```
echo "console.log('Hello Git');" > app.js
git add app.js
git commit -m "Initial Node.js setup"

echo "console.log('User routes');" >> app.js
git add app.js
git commit -m "Add user routes"

echo "console.log('Authentication');" >> app.js
git add app.js
git commit -m "Add authentication"
```



These commands assume your Git username and email have already been configured.

---

Step 3 — Explore the history

```
git log
git log --oneline
git log --graph --oneline --all
git log --stat
git log -p -1
git show HEAD
git log --grep="authentication"
git log -- app.js
```



---

Step 4 — Compare commits

```
git diff HEAD~1 HEAD
git show HEAD:app.js
```



`HEAD~1` means the first parent of the latest commit. In this linear example, that is the previous commit.

## 14\. Common mistakes

| Mistake | Correct understanding |
|--------|--------|
| `git log` shows every object ever created | It normally shows reachable commit history |
| `git log --all` shows deleted, unreachable commits | It traverses commits reachable from refs |
| `git diff` always compares two commits | Without arguments, it compares working tree and index |
| `git show` modifies the repository | It is a read-only inspection command |
| `git log --grep` searches source code | It searches commit messages |
| `git log -S` is identical to `-G` | They use different matching criteria |

## 15\. Git interview questions

**Q1. What is `git log`?**

`git log` is a Git command used to inspect commit history, including commit hashes, authors, dates, messages, and commit relationships.

**Q2. What is the difference between `git log` and `git show`?**

`git log` lists commit history. `git show` inspects a specific object, commonly showing one commit and its changes.

**Q3. What is the difference between `git log --oneline` and `git log --graph`?**

`--oneline` produces compact commit summaries. `--graph` draws an ASCII representation of commit ancestry.

**Q4. How do you find commits by a specific developer?**

```
git log --author="Developer Name"
```



**Q5. How do you find the commit that introduced a function?**

```
git log -S "functionName" --oneline
```



**Q6. How do you compare the latest two commits?**

```
git diff HEAD~1 HEAD
```



**Q7. How do you see commits affecting a particular file?**

```
git log -- path/to/file
```



**Q8. How do you display all branches in a graphical log?**

```
git log --graph --oneline --decorate --all
```



## 16\. Knowledge check

Phase 8 quiz  of  answered

[Check answers] [Reset]

## 17\. Phase 8 revision notes

| Command | Purpose |
|--------|--------|
| `git log` | View commit history |
| `git log --oneline` | Compact commit history |
| `git log --graph` | Visualize ancestry |
| `git log --all` | Include history from all refs |
| `git log --decorate` | Show branch/tag labels |
| `git log --stat` | File change statistics |
| `git log -p` | View patches |
| `git log --author="Name"` | Filter by author |
| `git log --since="2 weeks ago"` | Filter by date |
| `git log --grep="fix"` | Search commit messages |
| `git log -S "text"` | Search occurrence-count changes |
| `git log -G "regex"` | Search changed lines |
| `git log -- file.js` | View file history |
| `git show HEAD` | Inspect latest commit |
| `git diff` | View unstaged changes |
| `git diff --staged` | View staged changes |
| `git diff HEAD~1 HEAD` | Compare latest two commits |

---

**Phase 8 complete — Git Log and History**

**Next: Phase 9 — Understanding Git Branches**

In Phase 9, we will cover what branches are, why they are important, how branches relate to commits and `HEAD`, how feature development works, and how to create and switch between branches.

[Continue to Phase 9]