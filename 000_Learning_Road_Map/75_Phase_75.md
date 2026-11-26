# Phase 75: Project 1 – Personal Git Repository (Complete Practical Project)

In this phase, we will build a professional personal Git repository from scratch.

Until now, you have learned individual Git, GitHub and GitLab concepts. Now we will combine them into one practical project.

You will create a repository, organize files, manage commits, create branches, resolve merge conflicts, use tags, connect GitHub, and publish your project.

---

# 1. Project Overview

We will create a repository called:

**`my-developer-portfolio`**

This repository will contain your personal developer information, technical skills, learning notes, and project information.

### Project Objectives

By the end of this project, you will know how to:

1. Create a local Git repository.
2. Organize a project professionally.
3. Create a `.gitignore` file.
4. Write a meaningful README.
5. Make commits using Conventional Commits.
6. Create and manage branches.
7. Merge branches.
8. Resolve merge conflicts.
9. Create and manage Git tags.
10. Connect a local repository to GitHub.
11. Push code to GitHub.
12. Maintain your repository professionally.

### Technologies and Tools

| Tool | Purpose |
|---|---|
| Git | Version control |
| GitHub | Remote repository hosting |
| VS Code | Code editor |
| Git Bash | Git command execution |
| Markdown | Documentation |

---

# 2. Understand the Final Project Structure

Our final repository will look like this:

```text
my-developer-portfolio/
│
├── README.md
├── .gitignore
├── LICENSE
│
├── about/
│   └── profile.md
│
├── skills/
│   └── technical-skills.md
│
├── projects/
│   ├── expense-tracker.md
│   ├── ludo-game.md
│   └── chatbot.md
│
├── learning/
│   ├── javascript.md
│   ├── react.md
│   ├── nodejs.md
│   ├── mongodb.md
│   └── git.md
│
└── assets/
    └── images/
```

This structure separates different types of information.

For example:

- `about/`: Personal developer information.
- `skills/`: Technical skills.
- `projects/`: Project descriptions.
- `learning/`: Technical learning notes.
- `assets/`: Images and other project assets.
- `README.md`: Main repository documentation.

---

# 3. Step 1 – Create the Project Directory

First, open your terminal.

You can use:

- Git Bash
- PowerShell
- VS Code Terminal

Navigate to the directory where you want to create your project.

Example:

```bash
cd Desktop
```

Create the project directory:

```bash
mkdir my-developer-portfolio
```

Navigate inside it:

```bash
cd my-developer-portfolio
```

Check your current location:

```bash
pwd
```

Expected output will look similar to:

```text
/c/Users/YourUsername/Desktop/my-developer-portfolio
```

List the directory contents:

```bash
ls
```

Initially, it should be empty.

### Understanding the Commands

| Command | Purpose |
|---|---|
| `pwd` | Displays the current working directory. |
| `mkdir` | Creates a directory. |
| `cd` | Changes the current directory. |
| `ls` | Lists files and directories. |

---

# 4. Step 2 – Initialize Git Repository

Now initialize Git.

```bash
git init
```

Expected output:

```text
Initialized empty Git repository in .../my-developer-portfolio/.git/
```

Git has now created a hidden `.git` directory.

Your structure:

```text
my-developer-portfolio/
│
└── .git/
```

The `.git` directory stores:

- Git objects.
- Repository configuration.
- Commit history.
- Branch references.
- Tags.
- Other repository metadata.

Check the repository status:

```bash
git status
```

Expected output:

```text
On branch main

No commits yet

nothing to commit
```

Depending on your Git configuration, the initial branch might have another name. You can rename it to `main`:

```bash
git branch -M main
```

Verify:

```bash
git branch
```

The current branch should be:

```text
* main
```

---

# 5. Step 3 – Configure Git Identity

Git stores author and committer information with commits.

Configure your name:

```bash
git config user.name "Your Name"
```

Configure your email:

```bash
git config user.email "your-email@example.com"
```

For example:

```bash
git config user.name "Developer"
git config user.email "developer@example.com"
```

Check your configuration:

```bash
git config --list
```

For a personal machine, you can also configure these globally:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

**Important:** The email address recorded in Git commits may be visible to people who can access the repository. If you want to protect your personal email, GitHub provides a no-reply email option.

---

# 6. Step 4 – Create Project Directories

Now create the required directories.

Run:

```bash
mkdir about
mkdir skills
mkdir projects
mkdir learning
mkdir assets
mkdir assets/images
```

Your directory structure should now look like:

```text
my-developer-portfolio/
│
├── about/
├── skills/
├── projects/
├── learning/
└── assets/
    └── images/
```

Alternatively, you can create the structure using VS Code Explorer.

Open the current directory:

```bash
code .
```

If the `code` command is unavailable, open VS Code manually and select the project directory.

---

# 7. Step 5 – Create Project Files

Create these files:

```text
README.md
.gitignore
LICENSE

about/profile.md

skills/technical-skills.md

projects/expense-tracker.md
projects/ludo-game.md
projects/chatbot.md

learning/javascript.md
learning/react.md
learning/nodejs.md
learning/mongodb.md
learning/git.md
```

Using Git Bash:

```bash
touch README.md
touch .gitignore
touch LICENSE

touch about/profile.md

touch skills/technical-skills.md

touch projects/expense-tracker.md
touch projects/ludo-game.md
touch projects/chatbot.md

touch learning/javascript.md
touch learning/react.md
touch learning/nodejs.md
touch learning/mongodb.md
touch learning/git.md
```

You can also create these files directly through VS Code.

---

# 8. Step 6 – Write the Profile Information

Open:

```text
about/profile.md
```

Add:

```markdown
# About Me

## Introduction

I am a Full Stack Developer interested in building scalable
and efficient web applications.

## Professional Interests

- Full Stack Development
- Backend Engineering
- Frontend Development
- Artificial Intelligence
- Database Design
- Cloud Technologies

## Current Learning Goals

- Advanced JavaScript
- TypeScript
- React.js
- Next.js
- Node.js
- MongoDB
- SQL
- Git and GitHub
```

Save the file.

### Why Separate Profile Information?

Keeping profile information in a separate file makes the repository easier to maintain.

For example, you can update your professional information without modifying the main README.

---

# 9. Step 7 – Add Technical Skills

Open:

```text
skills/technical-skills.md
```

Add:

```markdown
# Technical Skills

## Frontend Development

- HTML
- CSS
- JavaScript
- TypeScript
- React.js
- Next.js

## Backend Development

- Node.js
- Express.js
- REST APIs

## Databases

- MongoDB
- MySQL
- Sequelize ORM
- Mongoose

## AI and Machine Learning

- OpenAI API
- Prompt Engineering
- Retrieval-Augmented Generation
- Vector Databases

## Tools and Platforms

- Git
- GitHub
- VS Code
- AWS
- Docker
- Vercel
```

This file will serve as your technical skills reference.

---

# 10. Step 8 – Add Project Documentation

Now document three sample projects.

### Project 1: Expense Tracker

File:

```text
projects/expense-tracker.md
```

Content:

```markdown
# Expense Tracker

## Overview

An application for managing personal income and expenses.

## Tech Stack

- Next.js
- Node.js
- Express.js
- MySQL
- Sequelize ORM

## Features

- User authentication
- Add expenses
- Update expenses
- Delete expenses
- Expense categories
- Monthly expense reports
- Dashboard

## Learning Outcomes

- REST API development
- Database relationships
- Authentication
- Full-stack integration
```

### Project 2: Ludo Game

File:

```text
projects/ludo-game.md
```

Content:

```markdown
# Ludo Game

## Overview

A web-based Ludo game.

## Tech Stack

- Next.js
- JavaScript
- MongoDB
- Cloudinary

## Features

- Player management
- Game board
- Dice functionality
- Game rules
- Game state management

## Learning Outcomes

- Game logic
- State management
- Database integration
- Application deployment
```

### Project 3: Commerce Chatbot

File:

```text
projects/chatbot.md
```

Content:

```markdown
# Commerce Chatbot

## Overview

An AI-powered chatbot for assisting customers with product
discovery and commerce-related questions.

## Technologies

- Node.js
- Conversational AI
- OpenAI
- Vector Databases
- SQL

## Features

- Product discovery
- Natural language processing
- Conversational interactions
- Product information retrieval
```

---

# 11. Step 9 – Add Learning Notes

Now add your learning documentation.

For example, open:

```text
learning/javascript.md
```

Add:

```markdown
# JavaScript Learning Notes

## Fundamentals

- Variables
- Data Types
- Operators
- Conditional Statements
- Loops
- Functions

## Advanced JavaScript

- Closures
- Hoisting
- Scope
- Prototypes
- Promises
- Async/Await
- Event Loop
- Modules

## Browser JavaScript

- DOM
- Events
- Event Delegation
- Fetch API
- Local Storage
- Session Storage
```

Create similar documentation for:

- React.js
- Node.js
- MongoDB
- Git

You do not need to write complete tutorials for this project. The objective is to practice organizing and version-controlling documentation.

---

# 12. Step 10 – Create `.gitignore`

The `.gitignore` file tells Git which untracked files or directories it should ignore.

Open:

```text
.gitignore
```

Add:

```gitignore
# Dependencies
node_modules/

# Environment variables
.env
.env.*
!.env.example

# Build directories
dist/
build/
.next/
out/

# Logs
*.log
logs/

# Operating system files
.DS_Store
Thumbs.db
desktop.ini

# IDE
.vscode/
.idea/

# Temporary files
tmp/
temp/

# Backup files
*.bak
*.backup
```

### Why Do We Need `.gitignore`?

Suppose your project contains:

```text
my-developer-portfolio/
│
├── README.md
├── .gitignore
├── node_modules/
├── .env
└── projects/
```

You generally do not want to commit:

- `node_modules/`
- `.env`
- Temporary files.
- Generated build files.
- Local editor configuration.

Git will ignore matching untracked files.

**Important:** `.gitignore` does not automatically stop tracking files that Git already tracks. For those, you must remove them from the index using `git rm --cached`.

---

# 13. Step 11 – Create README.md

The README is the main documentation file displayed on your GitHub repository page.

Open:

```text
README.md
```

Add:

```markdown
# My Developer Portfolio

Welcome to my personal developer portfolio repository.

This repository contains information about my technical skills,
projects, and continuous learning journey.

## Repository Structure

```text
my-developer-portfolio/
│
├── about/
├── skills/
├── projects/
├── learning/
├── assets/
├── README.md
└── .gitignore
```

## Technical Skills

- JavaScript
- TypeScript
- React.js
- Next.js
- Node.js
- Express.js
- MongoDB
- MySQL
- Git
- GitHub

## Projects

### Expense Tracker

A full-stack application for managing income and expenses.

### Ludo Game

A browser-based Ludo game.

### Commerce Chatbot

An AI-powered commerce chatbot.

## Learning Journey

This repository also contains technical notes covering:

- JavaScript
- React.js
- Node.js
- MongoDB
- Git

## Purpose

The purpose of this repository is to maintain my developer
portfolio and document my technical learning journey.
```

### Why Is README Important?

When someone visits your GitHub repository, README content helps them understand:

1. What the project is.
2. Why the repository exists.
3. What technologies it uses.
4. How the project is organized.
5. Where to find additional information.

---

# 14. Step 12 – Check Git Status

Now check:

```bash
git status
```

You should see untracked files.

Example:

```text
On branch main

Untracked files:
  .gitignore
  README.md
  about/
  skills/
  projects/
  learning/
```

Git has detected your new files, but they are not yet staged.

Remember the three main areas:

```text
Working Directory
       |
       v
Staging Area
       |
       v
Repository
```

- Working Directory: Where you create and modify files.
- Staging Area: Where you prepare changes for the next commit.
- Repository: Where committed snapshots are stored.

---

# 15. Step 13 – Stage Files

Add all files to the staging area:

```bash
git add .
```

Check the status:

```bash
git status
```

Expected output:

```text
Changes to be committed:

  new file: .gitignore
  new file: README.md
  new file: about/profile.md
  new file: skills/technical-skills.md
  new file: projects/expense-tracker.md
  new file: projects/ludo-game.md
  new file: projects/chatbot.md
```

### Inspect Staged Changes

```bash
git diff --staged
```

This command shows the changes currently staged for commit.

It is good practice to inspect your staged changes before committing.

---

# 16. Step 14 – Create Your First Commit

Now create your first commit.

```bash
git commit -m "feat: initialize developer portfolio repository"
```

Expected output:

```text
[main a1b2c3d] feat: initialize developer portfolio repository
 12 files changed
```

Congratulations! You have created your first commit in this project.

### Why Use This Commit Message?

We are following Conventional Commits.

```text
feat: initialize developer portfolio repository
```

- `feat`: New feature or functionality.
- `initialize developer portfolio repository`: Description of the change.

Other examples:

```bash
git commit -m "docs: add developer profile"
```

```bash
git commit -m "docs: document technical skills"
```

```bash
git commit -m "chore: update gitignore"
```

---

# 17. Step 15 – Inspect Commit History

Run:

```bash
git log
```

This displays detailed commit information.

For a compact history:

```bash
git log --oneline
```

Example:

```text
a1b2c3d feat: initialize developer portfolio repository
```

To inspect the complete commit:

```bash
git show HEAD
```

To display a graphical history:

```bash
git log --oneline --graph --decorate --all
```

This is useful when working with multiple branches.

---

# 18. Step 16 – Create a Feature Branch

Suppose you want to add a new section describing your professional experience.

You should not necessarily modify `main` directly.

Create a feature branch:

```bash
git switch -c feature/professional-experience
```

This command:

1. Creates a new branch.
2. Switches to it.

Verify:

```bash
git branch
```

Example:

```text
* feature/professional-experience
  main
```

Now create:

```text
about/experience.md
```

Add:

```markdown
# Professional Experience

## Technical Consultant

### Responsibilities

- Full-stack application development
- Conversational AI development
- API integration
- Database management
- AI-powered application development

### Technologies

- JavaScript
- Node.js
- React.js
- Next.js
- MongoDB
- SQL
- OpenAI
```

Save the file.

Check status:

```bash
git status
```

Stage it:

```bash
git add about/experience.md
```

Commit it:

```bash
git commit -m "feat: add professional experience section"
```

Your new branch now contains the professional experience section.

---

# 19. Step 17 – Merge the Feature Branch

Your feature is complete.

Now merge it into `main`.

First switch to `main`:

```bash
git switch main
```

Merge the feature branch:

```bash
git merge feature/professional-experience
```

Git will integrate the feature branch into `main`.

Depending on the commit history, Git may perform a fast-forward merge or create a merge commit.

Check history:

```bash
git log --oneline --graph --all
```

Your new file should now exist in `main`.

### Delete the Feature Branch

Once the branch is merged and no longer needed:

```bash
git branch -d feature/professional-experience
```

This keeps your local branch list clean.

---

# 20. Step 18 – Practice Merge Conflict Resolution

Now let's deliberately create a merge conflict.

This is an important practical exercise.

### Step 1: Create a Branch

```bash
git switch -c feature/update-readme
```

Open:

```text
README.md
```

Change this line:

```markdown
# My Developer Portfolio
```

To:

```markdown
# My Professional Developer Portfolio
```

Save and commit:

```bash
git add README.md
git commit -m "docs: update portfolio title"
```

### Step 2: Switch to Main

```bash
git switch main
```

Change the same line in `README.md` to:

```markdown
# My Full Stack Developer Portfolio
```

Save and commit:

```bash
git add README.md
git commit -m "docs: update portfolio description"
```

### Step 3: Merge the Feature Branch

```bash
git merge feature/update-readme
```

Git will likely report a conflict because both branches changed the same line differently.

Example:

```text
Auto-merging README.md
CONFLICT (content): Merge conflict in README.md
Automatic merge failed; fix conflicts and then commit the result.
```

### Step 4: Open the Conflicted File

You may see:

```text
<<<<<<< HEAD
# My Full Stack Developer Portfolio
=======
# My Professional Developer Portfolio
>>>>>>> feature/update-readme
```

Explanation:

| Marker | Meaning |
|---|---|
| `<<<<<<< HEAD` | Beginning of the current branch's conflicting content. |
| `=======` | Separates the two conflicting versions. |
| `>>>>>>> feature/update-readme` | End of the incoming branch's conflicting content. |

Choose the final content.

For example:

```markdown
# My Professional Full Stack Developer Portfolio
```

Remove all conflict markers.

### Step 5: Stage the Resolved File

```bash
git add README.md
```

### Step 6: Complete the Merge

```bash
git commit -m "merge: resolve readme title conflict"
```

Your merge conflict is now resolved.

Verify:

```bash
git status
```

### Step 7: Delete the Feature Branch

```bash
git branch -d feature/update-readme
```

**Learning outcome:** You have now practiced creating, merging, and resolving conflicts between branches.

---

# 21. Step 19 – Create a Release Tag

Suppose your portfolio repository has reached its first stable version.

You want to mark it as:

```text
v1.0.0
```

Create an annotated tag:

```bash
git tag -a v1.0.0 -m "Initial portfolio release"
```

List tags:

```bash
git tag
```

Expected output:

```text
v1.0.0
```

Inspect the tag:

```bash
git show v1.0.0
```

Annotated tags are useful for software releases because they include metadata and a message.

### Create Another Release

Suppose you add a new project.

You can later create:

```bash
git tag -a v1.1.0 -m "Add additional portfolio projects"
```

Remember that the version number should follow Semantic Versioning according to the changes made.

---

# 22. Step 20 – Create a GitHub Repository

Now we will publish our local repository on GitHub.

Open:

[GitHub](https://github.com?utm_source=chatgpt.com)

Follow these steps:

1. Log in to your GitHub account.
2. Click the `+` icon.
3. Select **New repository**.
4. Enter repository name:

```text
my-developer-portfolio
```

5. Add a description:

```text
My personal developer portfolio and technical learning repository.
```

6. Select Public or Private.
7. **Do not initialize the remote repository with a README, `.gitignore`, or license**, because we have already created these locally.
8. Click Create repository.

GitHub will display commands for connecting an existing local repository.

---

# 23. Step 21 – Connect Local Repository to GitHub

Copy your GitHub repository URL.

It will look like:

```text
https://github.com/YOUR_USERNAME/my-developer-portfolio.git
```

Add it as a remote:

```bash
git remote add origin https://github.com/YOUR_USERNAME/my-developer-portfolio.git
```

Check the remote:

```bash
git remote -v
```

Expected output:

```text
origin  https://github.com/YOUR_USERNAME/my-developer-portfolio.git (fetch)
origin  https://github.com/YOUR_USERNAME/my-developer-portfolio.git (push)
```

### What Is `origin`?

`origin` is the conventional default name for the remote repository created from your main remote URL.

It is only a name. You could use another name, but `origin` is the standard convention for most projects.

---

# 24. Step 22 – Push Your Repository to GitHub

Now push the `main` branch:

```bash
git push -u origin main
```

Explanation:

| Part | Meaning |
|---|---|
| `git push` | Uploads local commits to a remote. |
| `-u` | Sets the upstream tracking relationship. |
| `origin` | Remote repository name. |
| `main` | Branch to push. |

After the first push, you can generally use:

```bash
git push
```

Git knows which remote branch your local branch tracks.

### What Happens After Push?

Git uploads the necessary Git objects and updates the remote branch reference.

Your GitHub repository now contains your project.

Open GitHub and refresh the repository page.

You should see:

```text
my-developer-portfolio/
│
├── README.md
├── .gitignore
├── LICENSE
├── about/
├── skills/
├── projects/
├── learning/
└── assets/
```

---

# 25. Step 23 – Push Your Tags to GitHub

Your local Git tags are not automatically pushed by a normal `git push`.

Push a specific tag:

```bash
git push origin v1.0.0
```

Or push all local tags:

```bash
git push origin --tags
```

You can now see your tags on GitHub.

**Important:** Use `--tags` carefully when a repository contains many tags. For this project, pushing the specific release tag is sufficient.

---

# 26. Step 24 – Create Another Feature and Push It

Let's practice the complete professional workflow again.

Create a branch:

```bash
git switch -c feature/add-learning-roadmap
```

Create a file:

```text
learning/roadmap.md
```

Add:

```markdown
# Learning Roadmap

## Frontend

- HTML
- CSS
- JavaScript
- TypeScript
- React.js
- Next.js

## Backend

- Node.js
- Express.js
- REST APIs

## Databases

- SQL
- MongoDB

## Version Control

- Git
- GitHub
- GitLab
```

Stage and commit:

```bash
git add learning/roadmap.md
git commit -m "feat: add developer learning roadmap"
```

Push the feature branch:

```bash
git push -u origin feature/add-learning-roadmap
```

Your branch is now available on GitHub.

---

# 27. Step 25 – Create a Pull Request

Open your repository on GitHub.

You should see an option to create a Pull Request for your recently pushed branch.

Follow these steps:

1. Select **Compare & pull request**.
2. Confirm the base branch is `main`.
3. Confirm the compare branch is `feature/add-learning-roadmap`.
4. Add a title:

```text
Add developer learning roadmap
```

5. Add a description:

```markdown
## Summary

Added a developer learning roadmap.

## Changes

- Added frontend learning topics.
- Added backend learning topics.
- Added database topics.
- Added version control topics.

## Testing

- Reviewed the Markdown file.
- Verified the repository structure.
```

6. Create the Pull Request.
7. Review the changed files.
8. Merge the Pull Request when satisfied.

### What Did We Practice?

You have now completed the basic collaboration workflow:

```text
Local Feature Branch
        |
        v
     Make Changes
        |
        v
       Commit
        |
        v
    Push to GitHub
        |
        v
 Create Pull Request
        |
        v
   Review Changes
        |
        v
   Merge into Main
```

---

# 28. Step 26 – Synchronize Your Local Repository

After merging the Pull Request on GitHub, update your local repository.

Switch to main:

```bash
git switch main
```

Fetch remote updates:

```bash
git fetch origin
```

Pull the latest changes:

```bash
git pull --ff-only origin main
```

The `--ff-only` option ensures Git updates your branch only when it can do so as a fast-forward.

Check status:

```bash
git status
```

You should see something similar to:

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

---

# 29. Step 27 – Final Repository Verification

Let's verify that our repository is healthy.

### Check Current Branch

```bash
git branch --show-current
```

Expected:

```text
main
```

### Check Working Directory

```bash
git status
```

Expected:

```text
nothing to commit, working tree clean
```

### Check Commit History

```bash
git log --oneline --graph --decorate --all
```

### Check Remotes

```bash
git remote -v
```

### Check Tags

```bash
git tag
```

### Check Repository Integrity

```bash
git fsck --full
```

### Check Repository Size

```bash
git count-objects -vH
```

### Check Tracked Files

```bash
git ls-files
```

Your repository is now ready for continued development.

---

# 30. Complete Project Workflow – Command Revision

Here is the complete workflow in one place.

### Initialize Repository

```bash
mkdir my-developer-portfolio
cd my-developer-portfolio

git init
git branch -M main
```

### Create Files and Directories

```bash
mkdir about skills projects learning assets
mkdir assets/images
```

Create your Markdown files using VS Code.

### Stage and Commit

```bash
git status

git add .

git diff --staged

git commit -m "feat: initialize developer portfolio repository"
```

### Create a Feature Branch

```bash
git switch -c feature/add-experience
```

### Make Changes and Commit

```bash
git add .
git commit -m "feat: add professional experience"
```

### Merge Feature Branch

```bash
git switch main

git merge feature/add-experience
```

### Delete Merged Branch

```bash
git branch -d feature/add-experience
```

### Create Release Tag

```bash
git tag -a v1.0.0 -m "Initial portfolio release"
```

### Connect GitHub

```bash
git remote add origin https://github.com/USERNAME/my-developer-portfolio.git
```

### Push Main

```bash
git push -u origin main
```

### Push Tag

```bash
git push origin v1.0.0
```

### Create and Push Another Feature Branch

```bash
git switch -c feature/add-roadmap

git add .

git commit -m "feat: add learning roadmap"

git push -u origin feature/add-roadmap
```

### Create Pull Request

Create it through GitHub, review the changes, and merge it.

### Synchronize Local Main

```bash
git switch main

git fetch origin

git pull --ff-only origin main
```

---

# 31. Project Completion Checklist

Use this checklist while completing the project.

| Task | Expected Result |
|---|---|
| Create project directory | Project folder exists. |
| Initialize Git | `.git` directory exists. |
| Configure Git identity | Name and email are configured. |
| Create project structure | All required directories exist. |
| Create `.gitignore` | Unnecessary files are ignored. |
| Create README | Project is documented. |
| Create Markdown files | Profile, skills and projects are documented. |
| Stage files | Changes appear in staging area. |
| First commit | Initial commit is created. |
| Create feature branch | Feature branch exists. |
| Merge feature branch | Changes are integrated into main. |
| Resolve conflict | Conflict is resolved successfully. |
| Create tag | `v1.0.0` exists locally. |
| Create GitHub repository | Remote repository exists. |
| Connect remote | `origin` is configured. |
| Push main | Main branch is available on GitHub. |
| Push tag | Release tag is available remotely. |
| Create Pull Request | Feature branch is reviewed and merged. |
| Synchronize local repository | Local main matches remote main. |

---

# 32. Interview Questions Based on This Project

**Q1. Why do we initialize Git using `git init`?**

To create a Git repository in the current directory and enable version control.

**Q2. Why should we create a `.gitignore` file?**

To prevent unnecessary untracked files, such as dependencies, build output and local environment files, from being added to commits.

**Q3. What is the purpose of README.md?**

It provides an introduction to the repository, including its purpose, structure, setup instructions and other documentation.

**Q4. Why do we create feature branches?**

To isolate development work from the main branch and make changes easier to review and integrate.

**Q5. What happens when we merge a feature branch?**

Git integrates the changes from the feature branch into the target branch. Depending on history, this may be a fast-forward or a merge commit.

**Q6. What is a merge conflict?**

A merge conflict occurs when Git cannot automatically reconcile competing changes.

**Q7. What is the purpose of `git remote add origin`?**

It associates a remote repository URL with the local repository under the name `origin`.

**Q8. What does `git push -u origin main` do?**

It pushes the local `main` branch to `origin` and establishes upstream tracking.

**Q9. Why do we create Git tags?**

To mark important commits, commonly software release versions.

**Q10. What is a Pull Request?**

A Pull Request is a platform feature for proposing, reviewing and merging changes from one branch into another.

---

# 33. Final Knowledge Check

Answer these questions to test your understanding.

1. What is the difference between `git init` and `git clone`?
2. What is the purpose of the `.git` directory?
3. Why do we use `git branch -M main`?
4. What is the difference between `git add .` and `git commit`?
5. Why should we inspect `git diff --staged` before committing?
6. Why did we create a feature branch instead of working directly on `main`?
7. What is the difference between a fast-forward merge and a three-way merge?
8. How did we create a merge conflict in this project?
9. What is the purpose of an annotated Git tag?
10. Why did we avoid initializing the GitHub repository with another README?
11. What is the difference between `git push` and `git fetch`?
12. What does the `-u` option do in `git push -u origin main`?
13. Why are local Git tags not automatically pushed with an ordinary `git push`?
14. What is a Pull Request?
15. Why do we run `git pull --ff-only origin main` after merging a Pull Request on GitHub?

---

## Phase 75 Complete – Project 1

You have learned how to create and publish a personal Git repository using a professional workflow.

The important outcome is not just creating files or running Git commands. It is understanding how all the pieces work together:

**Working Directory → Staging Area → Commit → Branch → Merge → Tag → Remote Repository → Pull Request → Release**

### Next Phase: Phase 76 – Project 2: Team Collaboration

We will simulate a real development team with multiple developers, shared branches, feature development, remote synchronization, Pull Requests, code reviews, merge conflicts and collaboration workflows.