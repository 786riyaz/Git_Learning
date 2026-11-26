# Phase 61: Git Ignore – Complete Learning Guide

## 1. What Is `.gitignore`?

`.gitignore` is a special configuration file that tells Git which files and directories should be ignored.

In software development, projects generate many files that should not be included in version control.

For example, a Node.js project may contain:

```text
node_modules/
.env
dist/
build/
coverage/
```

These files and directories generally should not be committed to Git.

Instead of manually avoiding them every time, you can define ignore rules inside a `.gitignore` file.

### Simple Definition

`.gitignore` is a file containing patterns that tell Git which untracked files and directories to ignore.

### Example

Suppose your project looks like this:

```text
expense-tracker/
│
├── node_modules/
├── src/
│   ├── app.js
│   └── database.js
│
├── .env
├── package.json
├── package-lock.json
└── README.md
```

You want Git to track:

- `src/`
- `package.json`
- `package-lock.json`
- `README.md`

But you don't want Git to track:

- `node_modules/`
- `.env`

Create a file named:

```text
.gitignore
```

Add:

```gitignore
node_modules/
.env
```

Now Git ignores these untracked files and directories.

---

# 2. Why Do We Need `.gitignore`?

Without `.gitignore`, developers may accidentally commit unnecessary or sensitive files.

### Common Reasons

| Reason | Explanation |
|---|---|
| Reduce repository size | Avoid committing large generated directories |
| Security | Prevent accidental commits of environment files and credentials |
| Clean repository | Keep unnecessary files out of version control |
| Avoid conflicts | Prevent committing machine-specific files |
| Improve collaboration | Ensure developers share only relevant project files |
| Reduce build artifacts | Avoid tracking generated output |

### Real-World Example: Node.js

When you install Node.js dependencies:

```bash
npm install
```

npm creates:

```text
node_modules/
```

This directory may contain thousands of files.

You generally don't need to commit it because dependencies can be restored using:

```bash
npm install
```

or:

```bash
npm ci
```

You should normally commit:

```text
package.json
package-lock.json
```

These files describe your dependencies and help other developers install them.

Therefore, your `.gitignore` should contain:

```gitignore
node_modules/
```

---

# 3. Understanding How Git Tracks Files

Before learning ignore patterns, you need to understand how Git handles files.

Git generally classifies files into these categories:

1. Untracked files.
2. Tracked files.
3. Ignored files.

Let's understand each.

## A. Untracked Files

An untracked file is a file that Git knows exists in the working directory but has not yet been added to version control.

Example:

```bash
touch app.js
```

Check:

```bash
git status
```

You may see:

```text
Untracked files:
    app.js
```

Git has detected the file, but it is not tracking it.

## B. Tracked Files

A tracked file is a file Git has started managing through its index and repository history.

You can make a file tracked by executing:

```bash
git add app.js
```

Now Git tracks the file through the staging area.

After committing:

```bash
git commit -m "feat: add app"
```

The file becomes part of repository history.

## C. Ignored Files

An ignored file is an untracked file that matches an applicable ignore rule.

Example:

```gitignore
node_modules/
```

Now Git ignores the untracked `node_modules` directory.

### Important Comparison

| File Type | Git Behavior |
|---|---|
| Untracked | Git detects it but does not track it |
| Tracked | Git manages its changes |
| Ignored | Git excludes matching untracked files from normal status reporting and addition |

**Important:** `.gitignore` does not automatically stop Git from tracking files that are already tracked.

We will explore this in detail later.

---

# 4. Creating a `.gitignore` File

Let's create a `.gitignore` file in a project.

### Step 1: Initialize a Repository

```bash
mkdir expense-tracker

cd expense-tracker

git init
```

### Step 2: Create Some Files

```bash
mkdir node_modules
mkdir dist

touch app.js
touch .env
touch package.json
```

### Step 3: Create `.gitignore`

```bash
touch .gitignore
```

### Step 4: Add Ignore Rules

```gitignore
node_modules/
dist/
.env
```

### Step 5: Check Git Status

```bash
git status
```

Expected output will show the files Git wants you to track:

```text
Untracked files:
    .gitignore
    app.js
    package.json
```

Notice that:

```text
node_modules/
dist/
.env
```

are not displayed.

Git is ignoring them because they match your rules.

---

# 5. Understanding `.gitignore` Syntax

Now let's understand how ignore patterns work.

This is one of the most important parts of this phase.

## A. Ignore a Specific File

Example:

```gitignore
.env
```

This ignores files named `.env` at the repository root and in directories where the pattern applies.

For example:

```text
.env
src/.env
config/.env
```

All can match this pattern.

If you want to ignore only the root-level `.env`, use:

```gitignore
/.env
```

## B. Ignore a Directory

Example:

```gitignore
node_modules/
```

This ignores directories named `node_modules` at any level.

Example:

```text
node_modules/
src/node_modules/
backend/node_modules/
```

All matching directories are ignored.

## C. Ignore All Files with a Particular Extension

Example:

```gitignore
*.log
```

This ignores files ending in `.log`.

Example:

```text
app.log
error.log
debug.log
```

## D. Ignore Multiple Extensions

```gitignore
*.log
*.tmp
*.bak
```

This ignores log, temporary, and backup files.

## E. Ignore Files Starting with a Name

```gitignore
temp*
```

Matches names such as:

```text
temp
temp.txt
temporary.js
```

## F. Ignore Files Ending with a Name

```gitignore
*temp
```

Matches names such as:

```text
mytemp
filetemp
```

## G. Ignore Files with a Particular Pattern

```gitignore
test-*.js
```

Matches:

```text
test-login.js
test-auth.js
test-payment.js
```

## H. Ignore a Directory at the Repository Root

```gitignore
/build/
```

The leading `/` means the pattern is anchored to the directory containing the `.gitignore` file.

For a root-level `.gitignore`, it ignores only:

```text
build/
```

It does not match:

```text
src/build/
```

### Summary

| Pattern | Meaning |
|---|---|
| `.env` | Ignore matching `.env` files at any level |
| `/.env` | Ignore only root-level `.env` |
| `node_modules/` | Ignore matching directories at any level |
| `/node_modules/` | Ignore only root-level `node_modules` |
| `*.log` | Ignore files ending in `.log` |
| `test-*.js` | Ignore matching JavaScript filenames |
| `/build/` | Ignore root-level `build` directory |
| `temp*` | Ignore names beginning with `temp` |

---

# 6. Understanding Wildcards

Git ignore patterns support wildcard characters.

The three important wildcard concepts are:

1. `*`
2. `?`
3. `**`

## A. Asterisk (`*`)

Matches zero or more characters, except directory separators.

Example:

```gitignore
*.log
```

Matches:

```text
app.log
error.log
server.log
```

## B. Question Mark (`?`)

Matches exactly one character, except a directory separator.

Example:

```gitignore
file?.txt
```

Matches:

```text
file1.txt
file2.txt
fileA.txt
```

But does not match:

```text
file10.txt
```

## C. Double Asterisk (`**`)

Matches across directory boundaries.

Example:

```gitignore
**/logs/
```

Matches:

```text
logs/
src/logs/
backend/logs/
backend/src/logs/
```

Another example:

```gitignore
**/temp.txt
```

Matches:

```text
temp.txt
src/temp.txt
backend/logs/temp.txt
```

### Important Difference

| Pattern | Meaning |
|---|---|
| `*.log` | Matches filenames ending in `.log` within the relevant directory context |
| `**/*.log` | Matches `.log` files at any directory depth |
| `logs/` | Matches directories named `logs` at any level |
| `**/logs/` | Explicitly matches `logs` directories at any depth |

For many common cases, `*.log` already matches `.log` files at different directory levels because patterns without a slash can match at any level.

---

# 7. Ignoring Specific Directories

Suppose your project has:

```text
project/
│
├── src/
│   ├── components/
│   └── logs/
│
├── backend/
│   └── logs/
│
├── frontend/
│   └── logs/
│
└── README.md
```

You want to ignore all directories named `logs`.

Use:

```gitignore
logs/
```

Git ignores matching directories.

If you want to ignore only the root-level directory:

```gitignore
/logs/
```

This does not ignore:

```text
src/logs/
backend/logs/
```

### Practical Example

Ignore all generated build directories:

```gitignore
dist/
build/
.next/
out/
```

This is common in frontend projects.

---

# 8. Negation Patterns (`!`)

This is an advanced and important `.gitignore` concept.

The exclamation mark `!` is used to reverse an ignore rule.

In other words, it tells Git to re-include a matching path that was previously ignored.

### Example

Suppose you have:

```text
project/
│
├── logs/
│   ├── app.log
│   ├── error.log
│   └── important.log
│
└── app.js
```

You want to ignore all `.log` files except `important.log`.

Use:

```gitignore
*.log

!important.log
```

Now:

- `app.log` is ignored.
- `error.log` is ignored.
- `important.log` is not ignored.

### Another Example

Ignore all `.txt` files except `README.txt`:

```gitignore
*.txt

!README.txt
```

### Important Rule: Parent Directories

Consider:

```gitignore
logs/
!important.log
```

You might expect `important.log` to become visible.

However, Git cannot re-include a file if its parent directory is excluded.

A better configuration is:

```gitignore
logs/*

!logs/important.log
```

This ignores the contents of `logs/` but allows `important.log` to be re-included.

### Another Example

```gitignore
config/*
!config/example.json
```

This ignores everything directly inside `config/` except:

```text
config/example.json
```

**Remember:** The parent directory must remain accessible to Git for the exception to work.

---

# 9. Ignoring Already Tracked Files

This is one of the most commonly misunderstood Git concepts.

Suppose you have already committed:

```text
.env
```

Later, you add:

```gitignore
.env
```

Will Git stop tracking `.env`?

**No.**

Why?

Because `.gitignore` primarily controls which untracked files Git should ignore.

It does not automatically remove tracked files from the index.

### Example

Suppose:

```bash
git add .env

git commit -m "feat: add environment file"
```

Now `.env` is tracked.

Later, add:

```gitignore
.env
```

Modify `.env`:

```text
DATABASE_URL=mysql://localhost:3306/test
```

Check:

```bash
git status
```

Git may still show:

```text
modified: .env
```

This happens because `.env` is already tracked.

### Solution

Remove the file from Git tracking without deleting it from your computer.

Execute:

```bash
git rm --cached .env
```

Now commit the change:

```bash
git add .gitignore

git commit -m "chore: stop tracking environment file"
```

After this:

- `.env` remains on your computer.
- Git removes it from the repository's tracked files.
- Future untracked changes to `.env` are ignored by the rule.

### Important Difference

| Command | Behavior |
|---|---|
| `git rm file` | Removes file from working directory and index |
| `git rm --cached file` | Removes file from index but keeps it in working directory |

### Remove a Tracked Directory

Suppose you accidentally committed:

```text
node_modules/
```

You can stop tracking it with:

```bash
git rm -r --cached node_modules/
```

Then:

```bash
git add .gitignore

git commit -m "chore: stop tracking node_modules"
```

**Important:** Removing a sensitive file from tracking does not remove it from previous Git commits. If credentials were committed, rotate them immediately and follow an appropriate history-cleaning procedure if necessary.

---

# 10. Global Git Ignore

Sometimes you want to ignore certain files across all your repositories.

For example:

```text
.DS_Store
Thumbs.db
.vscode/
.idea/
```

You may not want to add these rules to every project's `.gitignore`.

Git supports global ignore configuration.

### Step 1: Create a Global Ignore File

For example:

```text
C:/Users/YourUsername/.gitignore_global
```

Add:

```gitignore
.DS_Store
Thumbs.db
desktop.ini
*.swp
*.swo
```

### Step 2: Configure Git

```bash
git config --global core.excludesFile ~/.gitignore_global
```

Now Git uses this file as a global ignore file.

### Step 3: Verify

```bash
git config --global --get core.excludesFile
```

### Difference Between Local and Global Ignore

| Feature | `.gitignore` | Global Ignore |
|---|---|---|
| Scope | Repository | All repositories for your user |
| Stored in Git | Usually yes | Usually no |
| Shared with team | Yes, when committed | No |
| Example | `node_modules/` | `Thumbs.db` |
| Purpose | Project-specific exclusions | Personal or machine-specific exclusions |

### Professional Recommendation

Use project `.gitignore` for files that should be ignored by everyone working on the project.

Use global ignore for operating-system and personal editor files.

---

# 11. `.git/info/exclude`

Git also supports another ignore mechanism:

```text
.git/info/exclude
```

This file works similarly to `.gitignore`, but it is local to your repository.

### Example

Suppose you have a temporary file:

```text
debug-local.txt
```

You don't want to commit it, but you also don't want to modify the project's shared `.gitignore`.

Add this to:

```text
.git/info/exclude
```

```gitignore
debug-local.txt
```

Git will ignore that file in your local repository.

### Comparison

| Feature | `.gitignore` | `.git/info/exclude` |
|---|---|---|
| Shared with team | Yes, if committed | No |
| Repository-specific | Yes | Yes |
| Stored in Git history | Yes, if committed | No |
| Main use | Project-wide ignore rules | Personal repository exclusions |

### When Should You Use It?

Use `.git/info/exclude` when you want to ignore temporary local files without changing the shared project configuration.

---

# 12. Debugging `.gitignore` Rules

Sometimes a file is not being ignored even though you have added it to `.gitignore`.

Git provides a useful command:

```bash
git check-ignore
```

### Example

Suppose your `.gitignore` contains:

```gitignore
*.log
```

You have:

```text
app.log
```

Execute:

```bash
git check-ignore app.log
```

If ignored, Git identifies the matching ignore rule.

### Show the Exact Matching Rule

```bash
git check-ignore -v app.log
```

Example output:

```text
.gitignore:1:*.log    app.log
```

This tells you:

- `.gitignore` is the file containing the rule.
- `1` is the line number.
- `*.log` is the matching pattern.
- `app.log` is the ignored file.

### Check Multiple Files

```bash
git check-ignore -v app.log error.log debug.log
```

### Check Files Even If They Are Already Tracked

```bash
git check-ignore -v --no-index .env
```

This is particularly useful when debugging ignore rules for tracked files.

### Important

If a file is already tracked, it can still appear in `git status` even when it matches `.gitignore`.

The `--no-index` option helps inspect the matching ignore rule without considering the index.

---

# 13. Common `.gitignore` for Node.js Projects

Let's create a practical `.gitignore` file for a Node.js and Express application.

```gitignore
# Dependencies
node_modules/

# Environment variables
.env
.env.*
!.env.example

# Logs
logs/
*.log
npm-debug.log*
yarn-debug.log*
pnpm-debug.log*

# Build output
dist/
build/

# Test coverage
coverage/

# Temporary files
tmp/
temp/
*.tmp

# Operating system files
.DS_Store
Thumbs.db
desktop.ini

# Editor settings
.vscode/
.idea/

# Runtime files
*.pid
*.seed
*.pid.lock

# Cache
.cache/
.npm/
```

### Understanding Important Rules

```gitignore
node_modules/
```

Ignores dependencies.

```gitignore
.env
.env.*
```

Ignores environment files and environment-specific variants.

```gitignore
!.env.example
```

Allows an example environment file to be committed.

```gitignore
coverage/
```

Ignores generated test coverage.

```gitignore
dist/
build/
```

Ignores generated build output.

### Why Keep `.env.example`?

Suppose your real `.env` contains:

```env
PORT=5000
DATABASE_URL=mysql://user:password@localhost:3306/app
JWT_SECRET=secret-value
```

You should not commit this file.

Instead, create:

```text
.env.example
```

With placeholder values:

```env
PORT=5000
DATABASE_URL=
JWT_SECRET=
```

Add `.env.example` to Git so other developers understand which environment variables are required.

---

# 14. Common `.gitignore` for Next.js Projects

Next.js projects generate several directories and files that should generally not be committed.

Example:

```gitignore
# Dependencies
/node_modules

# Next.js
/.next/
/out/

# Production build
/build

# Environment variables
.env
.env.*
!.env.example

# Logs
npm-debug.log*
yarn-debug.log*
pnpm-debug.log*

# Testing
/coverage

# TypeScript
*.tsbuildinfo

# Deployment
.vercel

# Operating system
.DS_Store
Thumbs.db
```

### Important Next.js Directories

| Directory | Purpose | Usually Ignored? |
|---|---|---|
| `node_modules/` | Installed dependencies | Yes |
| `.next/` | Next.js build and development output | Yes |
| `out/` | Static export output | Usually |
| `build/` | Build output in some setups | Usually |
| `.vercel/` | Local Vercel project configuration | Usually |
| `coverage/` | Test coverage reports | Yes |

**Important:** Ignore rules should match your actual project setup. Do not blindly ignore files that your deployment or build workflow needs to track.

---

# 15. Understanding `.gitignore` and `.gitattributes`

These two files are different.

### `.gitignore`

Controls which untracked files Git ignores.

Example:

```gitignore
node_modules/
.env
dist/
```

### `.gitattributes`

Controls attributes of files and paths.

It can define:

- Line-ending normalization.
- Text and binary file handling.
- Diff behavior.
- Merge behavior.
- Export behavior.

Example:

```gitattributes
* text=auto

*.js text eol=lf
*.ts text eol=lf
*.json text eol=lf

*.png binary
*.jpg binary
```

### Comparison

| Feature | `.gitignore` | `.gitattributes` |
|---|---|---|
| Main purpose | Ignore untracked files | Define file attributes |
| Ignore files | Yes | No |
| Configure line endings | No | Yes |
| Configure diff behavior | No | Yes |
| Shared with team | Usually | Usually |

Remember:

`.gitignore` decides whether an untracked file should be ignored.

`.gitattributes` defines how Git should handle files.

---

# 16. Common `.gitignore` Mistakes

| Mistake | Why It Happens | Solution |
|---|---|---|
| `.gitignore` does not work | File is already tracked | Use `git rm --cached` |
| Wrong directory ignored | Pattern anchoring misunderstood | Understand leading `/` |
| Important file ignored | Overly broad pattern | Use specific patterns |
| Exception does not work | Parent directory is excluded | Keep parent directory accessible |
| Environment file committed | `.env` was not ignored early enough | Add `.env` to `.gitignore` |
| Dependencies committed | Missing `node_modules/` rule | Add it and untrack existing files |
| Team sees different files | Global ignore rules differ | Put shared rules in project `.gitignore` |
| Build files keep appearing | Ignore rule is incorrect | Debug with `git check-ignore -v` |

---

# 17. Practical Project – Create a Professional `.gitignore`

Let's create a complete example for an Expense Tracker Node.js application.

### Step 1: Create Project

```bash
mkdir expense-tracker

cd expense-tracker

git init
```

### Step 2: Create Files

```text
expense-tracker/
│
├── src/
│   └── app.js
│
├── node_modules/
│
├── dist/
│
├── logs/
│   └── app.log
│
├── .env
├── .env.example
├── package.json
└── README.md
```

### Step 3: Create `.gitignore`

```gitignore
# Dependencies
node_modules/

# Environment variables
.env
.env.*
!.env.example

# Build output
dist/
build/

# Logs
logs/
*.log

# Testing
coverage/

# Temporary files
tmp/
temp/
*.tmp

# Operating system
.DS_Store
Thumbs.db
desktop.ini
```

### Step 4: Check Status

```bash
git status
```

Git should show relevant project files:

```text
Untracked files:
    .gitignore
    .env.example
    package.json
    README.md
    src/
```

It should not show ignored files and directories.

### Step 5: Stage Files

```bash
git add .
```

### Step 6: Verify Staged Files

```bash
git status
```

### Step 7: Commit

```bash
git commit -m "feat: initialize expense tracker"
```

### Step 8: Verify Ignore Rules

```bash
git check-ignore -v .env
```

```bash
git check-ignore -v node_modules/
```

```bash
git check-ignore -v dist/
```

You should see the matching rules.

---

# 18. Advanced Concept: Ignore Rules and Nested `.gitignore` Files

Git supports `.gitignore` files inside subdirectories.

For example:

```text
project/
│
├── .gitignore
│
├── frontend/
│   ├── .gitignore
│   └── src/
│
└── backend/
    ├── .gitignore
    └── src/
```

The root `.gitignore` can contain general project rules.

The frontend `.gitignore` can contain frontend-specific rules.

The backend `.gitignore` can contain backend-specific rules.

### Root `.gitignore`

```gitignore
node_modules/
.env
```

### Frontend `.gitignore`

```gitignore
.next/
out/
```

### Backend `.gitignore`

```gitignore
logs/
uploads/temp/
```

Git combines applicable ignore rules.

**Important:** An ignore rule in a parent `.gitignore` file cannot always be undone by a nested `.gitignore` file when the parent rule excludes the directory itself. This is related to Git's parent-directory traversal behavior.

For debugging, use:

```bash
git check-ignore -v path/to/file
```

---

# 19. Important Git Ignore Interview Questions

### Q1. What is `.gitignore`?

`.gitignore` is a file containing patterns that tell Git which untracked files and directories to ignore.

### Q2. Why do we use `.gitignore`?

To avoid committing unnecessary, generated, temporary, machine-specific, or sensitive files.

### Q3. Does `.gitignore` stop tracking already tracked files?

No. You must remove them from the index using `git rm --cached`.

### Q4. What is the difference between tracked and ignored files?

Tracked files are managed by Git. Ignored files are matching untracked files excluded by ignore rules.

### Q5. How do you ignore a directory?

```gitignore
node_modules/
```

### Q6. How do you ignore all `.log` files?

```gitignore
*.log
```

### Q7. What does `!` mean in `.gitignore`?

It negates an ignore pattern and can re-include a previously ignored path, provided its parent directories are not excluded.

### Q8. What does `**` mean?

It matches across directory boundaries.

### Q9. What is global Git Ignore?

A user-level ignore file that applies across multiple repositories.

### Q10. How do you configure global Git Ignore?

```bash
git config --global core.excludesFile ~/.gitignore_global
```

### Q11. What is `.git/info/exclude`?

A repository-specific ignore file that is not normally committed or shared with other developers.

### Q12. What is the difference between `.gitignore` and `.git/info/exclude`?

`.gitignore` can be committed and shared with the team. `.git/info/exclude` is local to the repository.

### Q13. How do you debug an ignore rule?

```bash
git check-ignore -v filename
```

### Q14. What does `git rm --cached` do?

It removes a file from Git's index without deleting the local file.

### Q15. Why should `node_modules/` be ignored?

Because dependencies can be restored using the package manager and are generally not necessary in version control.

### Q16. Why should `.env` be ignored?

Because it often contains sensitive credentials and environment-specific configuration.

### Q17. Why do we commit `.env.example`?

It provides a template of the required environment variables without exposing actual secrets.

### Q18. What is the difference between `.gitignore` and `.gitattributes`?

`.gitignore` controls which untracked files Git ignores. `.gitattributes` controls attributes and handling behavior for files.

### Q19. Can you ignore a file globally without modifying project `.gitignore`?

Yes, use `core.excludesFile`.

### Q20. Does removing a sensitive file from Git tracking remove it from previous commits?

No. It remains in Git history unless the history is rewritten. Exposed credentials should be rotated immediately.

---

# 20. Knowledge Check

Try answering these questions before moving to the next phase.

1. What is `.gitignore`?
2. Why do we need `.gitignore`?
3. What is the difference between tracked and untracked files?
4. What are ignored files?
5. How do you ignore a specific file?
6. How do you ignore a directory?
7. What does `*.log` mean?
8. What does `**` mean?
9. What is the purpose of `!`?
10. Why might a negation rule fail to re-include a file?
11. Does `.gitignore` stop tracking already tracked files?
12. What does `git rm --cached` do?
13. How do you stop tracking `node_modules/` without deleting it locally?
14. What is global Git Ignore?
15. What is `.git/info/exclude`?
16. What is the difference between global ignore and project `.gitignore`?
17. How do you debug an ignore rule?
18. What is the purpose of `git check-ignore -v`?
19. Why should `.env` be ignored?
20. Why should `.env.example` be committed?
21. What is the difference between `.gitignore` and `.gitattributes`?
22. How would you create a `.gitignore` for Next.js?
23. Can multiple `.gitignore` files exist in one repository?
24. Why should `node_modules/` generally not be committed?
25. If a password was accidentally committed, is adding `.env` to `.gitignore` sufficient to remove the password from Git history?

---

# 21. Final Revision – Phase 61

| Concept | Command / Pattern |
|---|---|
| Ignore a file | `.env` |
| Ignore root-level file | `/.env` |
| Ignore a directory | `node_modules/` |
| Ignore root-level directory | `/build/` |
| Ignore extension | `*.log` |
| Match across directories | `**/logs/` |
| Re-include ignored file | `!important.log` |
| Remove file from tracking | `git rm --cached .env` |
| Remove directory from tracking | `git rm -r --cached node_modules/` |
| Create global ignore | `.gitignore_global` |
| Configure global ignore | `git config --global core.excludesFile ~/.gitignore_global` |
| Repository-local ignore | `.git/info/exclude` |
| Debug ignore rules | `git check-ignore -v filename` |
| Debug tracked file ignore rule | `git check-ignore -v --no-index filename` |
| Shared project ignore | `.gitignore` |
| File attribute configuration | `.gitattributes` |

## Five Things You Must Remember

1. `.gitignore` tells Git which untracked files and directories to ignore.
2. Adding a tracked file to `.gitignore` does not stop Git from tracking it.
3. Use `git rm --cached` to remove a file from tracking without deleting it locally.
4. Use global ignore for personal and operating-system files.
5. Never commit real environment credentials; use `.env.example` as a safe template.

---

## Next Phase

**Phase 62: Git Large File Storage (Git LFS) – Complete Learning Guide**

In the next phase, we will explore:

- What is Git LFS?
- Why normal Git struggles with large binary files.
- Git LFS architecture.
- Installing Git LFS on Windows.
- Tracking large files.
- Understanding `.gitattributes`.
- Git LFS pointer files.
- Git LFS storage and downloading.
- Migrating existing repository history to LFS.
- Git LFS with GitHub and GitLab.
- Git LFS bandwidth and storage considerations.
- Removing files from LFS tracking.
- Git LFS vs normal Git.
- Practical project and interview questions.