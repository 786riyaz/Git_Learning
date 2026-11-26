# Phase 87: Git Basic Interview Questions (Complete Guide)

We have completed the learning portion covering Git, GitHub, and GitLab fundamentals and advanced concepts.

Now we are entering the **Interview Preparation Section** of our roadmap.

In this phase, we will revise the most important Git fundamentals through interview questions and answers.

The objective is not simply to memorize definitions. You should be able to explain Git concepts, demonstrate commands, and answer practical questions confidently.

### Topics Covered

1. Git Fundamentals.
2. Version Control Systems.
3. Git vs GitHub vs GitLab.
4. Git Architecture.
5. Git Repository.
6. Working Directory.
7. Staging Area.
8. Git Commits.
9. Git Branches.
10. Git Merge.
11. Git Fetch vs Git Pull.
12. Git Clone.
13. Git Push.
14. Git Status.
15. Git Log.
16. `.gitignore`.
17. Git HEAD.
18. Basic Git Commands.
19. Practical Interview Scenarios.
20. Common Interview Mistakes.

---

# Section 1: Git Fundamentals

## Q1. What is Git?

**Answer:**

Git is a free, open-source, distributed version control system used to track changes in source code and other files.

It allows developers to:

- Track changes in files.
- Maintain project history.
- Create and manage branches.
- Collaborate with other developers.
- Revert unwanted changes.
- Merge changes from different branches.
- Work independently without requiring a central server.

**Example:**

Suppose you are developing an Expense Tracker application.

Initially, your application contains:

```text
expense-tracker/
│
├── index.html
├── style.css
└── app.js
```

You create your first commit:

```bash
git add .
git commit -m "Initial commit"
```

After some time, you modify `app.js` and add a new feature.

You create another commit:

```bash
git add .
git commit -m "Add expense calculation"
```

Git maintains a history of these changes.

You can inspect it using:

```bash
git log --oneline
```

**Interview Tip:**

Always mention that Git is a distributed version control system, not just a tool for uploading code.

---

## Q2. What is Version Control?

**Answer:**

Version Control is a system that tracks changes made to files over time.

It allows developers to maintain different versions of a project and recover previous versions when necessary.

### Example Without Version Control

Suppose you manually maintain different project versions:

```text
project/
│
├── app-final.js
├── app-final-updated.js
├── app-final-new.js
├── app-final-latest.js
└── app-final-latest-2.js
```

This quickly becomes difficult to manage.

### Example With Version Control

Git maintains the history of your project:

```text
Commit 1: Initial application
Commit 2: Add authentication
Commit 3: Add expense CRUD
Commit 4: Fix validation
Commit 5: Add CSV export
```

You can inspect or recover earlier versions without manually creating duplicate files.

---

## Q3. What are the types of Version Control Systems?

**Answer:**

There are three commonly discussed categories.

### 1. Local Version Control System

Version history is maintained on a local computer.

```text
Developer Computer
       |
       v
Local Version Database
```

Example: RCS.

### 2. Centralized Version Control System (CVCS)

A central server stores the repository, and developers connect to it.

```text
         Central Server
          /    |    \
         /     |     \
       Dev1   Dev2   Dev3
```

Examples:

- SVN.
- CVS.
- Perforce in centralized workflows.

### 3. Distributed Version Control System (DVCS)

Each developer has a complete local repository containing project history.

```text
        Remote Repository
          /     |     \
         /      |      \
       Dev1    Dev2    Dev3
        |       |       |
     Local    Local   Local
      Repo     Repo    Repo
```

Examples:

- Git.
- Mercurial.

**Important:** Git is a Distributed Version Control System.

---

## Q4. What is the difference between Centralized and Distributed Version Control?

| Centralized VCS | Distributed VCS |
|---|---|
| Central server stores the main repository | Every developer has a local repository |
| Network access is generally needed to communicate with the central server | Many Git operations work offline |
| Developers depend more heavily on the central server | Developers can commit locally |
| Example: SVN | Example: Git |
| Central server failure can disrupt repository operations | Local repository copies provide additional resilience |

**Interview Tip:**

The biggest advantage of Git's distributed architecture is that developers can perform most version-control operations locally without requiring an internet connection.

---

## Q5. What is the difference between Git and GitHub?

**Answer:**

Git is a version control system, whereas GitHub is a cloud-based platform that hosts Git repositories and provides collaboration tools.

| Git | GitHub |
|---|---|
| Version control system | Development collaboration platform |
| Installed locally | Primarily accessed through a hosted service |
| Tracks file changes | Hosts Git repositories |
| Supports commits and branches | Supports Pull Requests and Issues |
| Works offline | Hosted collaboration requires network access |
| Open-source software | Commercial platform with free and paid offerings |

**Example:**

You use Git commands:

```bash
git add .
git commit -m "Add login"
git push origin main
```

Git manages the version history.

GitHub hosts the remote repository and provides collaboration features.

---

## Q6. What is the difference between GitHub and GitLab?

**Answer:**

Both are platforms built around Git.

GitHub focuses strongly on software development collaboration and its integration ecosystem.

GitLab emphasizes an integrated DevSecOps platform that combines source control, CI/CD, security, and deployment workflows.

| GitHub | GitLab |
|---|---|
| Repository | Project |
| Pull Request | Merge Request |
| GitHub Actions | GitLab CI/CD |
| GitHub Packages | GitLab Package Registry |
| GitHub Codespaces | Remote development capabilities |
| GitHub Copilot | GitLab Duo |

---

# Section 2: Git Architecture

## Q7. What are the main areas of Git architecture?

**Answer:**

Git primarily works with three areas:

1. Working Directory.
2. Staging Area (Index).
3. Git Repository.

### Architecture

```text
        Working Directory
                |
                |
             git add
                |
                v
          Staging Area
                |
                |
            git commit
                |
                v
          Git Repository
```

### 1. Working Directory

The working directory contains the files you are currently working on.

Example:

```text
expense-tracker/
│
├── index.html
├── style.css
└── app.js
```

When you modify `app.js`, the change initially exists in the working directory.

### 2. Staging Area

The staging area contains changes selected for the next commit.

Command:

```bash
git add app.js
```

### 3. Git Repository

The repository stores committed project history.

Command:

```bash
git commit -m "Update application"
```

**Important:** The staging area is also called the Index in Git terminology.

---

## Q8. What is a Working Directory in Git?

**Answer:**

A Working Directory is the checked-out version of the repository's files where developers make changes.

Example:

```bash
git status
```

Suppose you modify:

```text
app.js
```

Git identifies it as modified.

You can inspect the modification using:

```bash
git diff
```

The working directory is where you edit files before staging and committing them.

---

## Q9. What is the Staging Area in Git?

**Answer:**

The Staging Area is an intermediate area where developers select changes that should be included in the next commit.

Command:

```bash
git add filename
```

Example:

```bash
git add app.js
```

Now `app.js` is staged.

You can check:

```bash
git status
```

### Why Do We Need a Staging Area?

Suppose you modify three files:

```text
app.js
style.css
README.md
```

You only want to commit `app.js`.

You can stage only that file:

```bash
git add app.js
git commit -m "Fix expense calculation"
```

The other files remain unstaged.

This allows you to create focused commits.

---

## Q10. What is the difference between Working Directory and Staging Area?

| Working Directory | Staging Area |
|---|---|
| Contains current working files | Contains selected changes for next commit |
| Changes happen here when editing files | Changes enter through staging operations |
| Changes may be unstaged | Changes are staged |
| Inspected using `git diff` | Inspected using `git diff --staged` |
| `git add` moves selected changes into the staging area | `git commit` records the staged snapshot |

---

## Q11. What is a Git Repository?

**Answer:**

A Git Repository is a data structure that stores project history, commits, references, and Git metadata.

When you initialize Git:

```bash
git init
```

Git creates a `.git` directory.

Example:

```text
expense-tracker/
│
├── .git/
├── index.html
├── style.css
└── app.js
```

The `.git` directory contains Git's internal data.

It includes:

- Objects.
- References.
- Configuration.
- Index.
- HEAD.
- Logs.

**Important:** Do not manually delete or modify `.git` internals unless you understand the consequences.

---

## Q12. What is the `.git` directory?

**Answer:**

The `.git` directory stores the internal information required by Git to manage a repository.

Some important components:

| Component | Purpose |
|---|---|
| `objects/` | Stores Git objects |
| `refs/` | Stores references |
| `HEAD` | Identifies the current checkout |
| `index` | Stores staging information |
| `config` | Repository configuration |
| `logs/` | Reference history and reflogs |

To inspect the directory:

```bash
ls -la .git
```

On Windows PowerShell:

```powershell
Get-ChildItem -Force .git
```

---

# Section 3: Git Commits

## Q13. What is a Commit in Git?

**Answer:**

A commit is a saved snapshot of the repository's staged state.

It records:

- A reference to a project Tree.
- Parent commit information.
- Author information.
- Committer information.
- Timestamp information.
- Commit message.

Example:

```bash
git add .
git commit -m "Add authentication"
```

A commit creates a new point in the project's history.

### Commit History

```text
A ---- B ---- C ---- D
```

Each letter represents a commit.

---

## Q14. What is a Commit Hash?

**Answer:**

A commit hash is a unique identifier generated from a Git object.

For example:

```text
a4f8d3c2b1e7...
```

Git traditionally used SHA-1 object IDs, while it also supports SHA-256 repository formats.

Check the current repository's object format:

```bash
git rev-parse --show-object-format
```

View commit hashes:

```bash
git log --oneline
```

### Full vs Short Hash

Full hash:

```bash
git rev-parse HEAD
```

Short hash:

```bash
git rev-parse --short HEAD
```

Short hashes are convenient for displaying commit references.

---

## Q15. What is the difference between `git add` and `git commit`?

| `git add` | `git commit` |
|---|---|
| Stages changes | Records staged changes |
| Updates the Index | Creates a commit object |
| Does not create a commit | Creates a commit |
| Can stage individual files | Commits the staged snapshot |

Example:

```bash
git add app.js
```

This stages the file.

```bash
git commit -m "Fix application"
```

This commits the staged changes.

---

## Q16. What is a Commit Message?

**Answer:**

A commit message describes the purpose of a commit.

Example:

```bash
git commit -m "Add user authentication"
```

Good commit messages should be:

- Clear.
- Concise.
- Meaningful.
- Related to the actual changes.

### Bad Commit Messages

```text
update
changes
final
done
fix
```

### Good Commit Messages

```text
feat(auth): add Google login
fix(expense): correct monthly total
docs(readme): update installation steps
refactor(api): simplify expense controller
```

This format follows Conventional Commits conventions.

---

# Section 4: Git Branches

## Q17. What is a Branch in Git?

**Answer:**

A branch is a movable reference to a commit that allows developers to work on different features or fixes independently.

Suppose your project has a `main` branch.

You want to develop authentication without directly modifying the main development line.

Create a branch:

```bash
git branch feature/authentication
```

Switch to it:

```bash
git switch feature/authentication
```

Now you can work independently.

### Branch Architecture

```text
                C ---- D
               /
A ---- B -----+
               \
                E ---- F

main             feature/authentication
```

The exact graph depends on the project's history.

---

## Q18. Why do we use Git Branches?

**Answer:**

Branches help developers isolate changes and work on different tasks independently.

Advantages:

1. Independent feature development.
2. Safer experimentation.
3. Parallel team collaboration.
4. Easier code review.
5. Better release management.
6. Reduced risk of directly modifying stable code.

Example:

```text
main
│
├── feature/authentication
├── feature/expense-export
└── bugfix/monthly-total
```

---

## Q19. What is the difference between `git branch` and `git switch`?

**Answer:**

`git branch` is used to create, list, and delete branches.

`git switch` is used to switch between branches and can also create a branch.

Examples:

List branches:

```bash
git branch
```

Create a branch:

```bash
git branch feature/login
```

Switch branch:

```bash
git switch feature/login
```

Create and switch in one command:

```bash
git switch -c feature/login
```

---

## Q20. What is the difference between `git checkout` and `git switch`?

**Answer:**

Both can switch branches.

However, `git checkout` is an older, multipurpose command.

It can be used for:

- Switching branches.
- Checking out commits.
- Restoring files in older workflows.

`git switch` is specifically designed for branch switching.

Example:

```bash
git checkout main
```

Equivalent:

```bash
git switch main
```

Create a branch:

```bash
git checkout -b feature/login
```

Equivalent:

```bash
git switch -c feature/login
```

**Interview Tip:** Prefer `git switch` for branch operations and `git restore` for file restoration in modern Git workflows.

---

## Q21. What is a Main Branch?

**Answer:**

The main branch is commonly used as the primary development or integration branch of a repository.

It often contains the latest integrated code.

Historically, many repositories used the name `master`.

Today, `main` is a common default branch name.

The default branch can be configured:

```bash
git config --global init.defaultBranch main
```

---

## Q22. Can we create multiple branches in Git?

**Answer:**

Yes.

Git supports creating many branches within a repository.

Example:

```bash
git branch feature/authentication
git branch feature/dashboard
git branch bugfix/login-error
```

List them:

```bash
git branch
```

You can switch between them using:

```bash
git switch feature/dashboard
```

There is no small fixed limit on the number of branches in an ordinary Git repository.

---

# Section 5: Git Merge

## Q23. What is Git Merge?

**Answer:**

Git Merge combines changes from one branch into another branch.

Suppose you have:

```text
main
feature/authentication
```

After completing authentication, you want to integrate it into `main`.

Run:

```bash
git switch main
git merge feature/authentication
```

Git combines the histories.

### Example

Before merge:

```text
A ---- B ---- C  main
       \
        D ---- E  feature/authentication
```

After merge:

```text
A ---- B ---- C -------- M  main
       \                /
        D ---- E -------
```

Here, `M` represents a merge commit.

A merge does not always create a merge commit. If a fast-forward is possible, Git can simply move the target branch reference forward.

---

## Q24. What are the types of Git Merge?

**Answer:**

Two common merge outcomes are:

### 1. Fast-Forward Merge

A fast-forward merge happens when the target branch can advance directly to the source branch's commit.

Before:

```text
A ---- B  main
        \
         C ---- D feature
```

After:

```text
A ---- B ---- C ---- D  main
```

Command:

```bash
git merge feature
```

### 2. Three-Way Merge

A three-way merge combines the histories of two branches using their common ancestor.

Before:

```text
A ---- B ---- C  main
       \
        D ---- E feature
```

After:

```text
A ---- B ---- C -------- M
       \                /
        D ---- E -------
```

The resulting merge commit records both parent histories.

---

## Q25. What is a Merge Conflict?

**Answer:**

A merge conflict occurs when Git cannot automatically reconcile changes from different branches.

For example:

In `main`:

```javascript
const tax = 5;
```

In `feature/tax`:

```javascript
const tax = 10;
```

Both branches changed the same line differently.

Git may report:

```text
CONFLICT (content): Merge conflict in app.js
```

The file may contain:

```javascript
<<<<<<< HEAD
const tax = 5;
=======
const tax = 10;
>>>>>>> feature/tax
```

You must manually decide which change to keep or combine.

After resolving:

```bash
git add app.js
git merge --continue
```

You can also complete the merge with:

```bash
git commit
```

depending on the merge state.

Abort the merge:

```bash
git merge --abort
```

---

## Q26. What is the difference between Merge and Rebase?

**Answer:**

Both integrate changes from one branch into another, but they handle project history differently.

### Merge

Merge combines histories and may create a merge commit.

```bash
git switch feature
git merge main
```

### Rebase

Rebase replays commits onto another base commit.

```bash
git switch feature
git rebase main
```

### Comparison

| Merge | Rebase |
|---|---|
| Combines branch histories | Replays commits onto a new base |
| May create a merge commit | Usually creates a linear history |
| Original commits remain part of history | Replayed commits receive new hashes |
| Preserves branch integration topology | Rewrites the branch's commit history |
| Suitable for integrating shared work | Useful for updating private feature branches |

**Important:** Avoid rebasing commits that other developers already depend on unless the team coordinates the history rewrite.

---

# Section 6: Remote Repositories

## Q27. What is a Remote Repository?

**Answer:**

A remote repository is a Git repository hosted elsewhere, usually on a server or cloud platform.

Examples:

- GitHub.
- GitLab.
- Bitbucket.
- Self-hosted Git servers.

Example remote URL:

```text
https://github.com/username/expense-tracker.git
```

A local repository can communicate with a remote repository through configured remotes.

Check:

```bash
git remote -v
```

---

## Q28. What is the difference between Local Repository and Remote Repository?

| Local Repository | Remote Repository |
|---|---|
| Exists on your computer | Hosted on another system |
| Stores local Git history | Stores remote Git history |
| Allows local commits | Receives pushed commits |
| Can work offline | Requires connectivity for remote communication |
| Managed through local Git commands | Accessed through remotes |

---

## Q29. What is `origin` in Git?

**Answer:**

`origin` is the conventional default name Git assigns to the remote repository when you clone a repository.

Example:

```bash
git clone https://github.com/user/project.git
```

Git generally creates a remote named:

```text
origin
```

Check:

```bash
git remote -v
```

Important: `origin` is not a special Git keyword. It is simply a conventional remote name.

You can rename it:

```bash
git remote rename origin github
```

---

## Q30. What is the difference between `git fetch` and `git pull`?

**Answer:**

Both retrieve information from a remote repository.

However, they behave differently.

### Git Fetch

`git fetch` downloads remote objects and updates remote-tracking references.

It does not integrate the fetched changes into your current branch.

```bash
git fetch origin
```

### Git Pull

`git pull` fetches changes and then integrates them into the current branch.

The integration generally uses merge or rebase, depending on configuration and options.

```bash
git pull origin main
```

### Comparison

| Git Fetch | Git Pull |
|---|---|
| Downloads remote changes | Fetches and integrates changes |
| Does not automatically modify the current branch's checked-out files | Can update the current branch and working tree |
| Allows inspection before integration | Combines retrieval and integration |
| Safer when you want to inspect changes first | Convenient for routine synchronization |

**Interview Tip:**

Remember:

```text
git pull = git fetch + integration
```

The integration step may use merge or rebase.

---

## Q31. What is `git push`?

**Answer:**

`git push` uploads local commits and updates the corresponding remote references.

Example:

```bash
git push origin main
```

This pushes the local `main` branch to the remote named `origin`.

To push a new branch and establish upstream tracking:

```bash
git push -u origin feature/login
```

After upstream tracking is configured, you can often use:

```bash
git push
```

---

## Q32. What is `git clone`?

**Answer:**

`git clone` creates a local copy of an existing remote Git repository.

Example:

```bash
git clone https://github.com/username/project.git
```

It normally downloads:

- Repository history.
- Git objects.
- Branch references.
- Files for the checked-out branch.
- Remote configuration.

It usually creates a remote named `origin`.

---

## Q33. What is the difference between `git clone` and `git init`?

| `git init` | `git clone` |
|---|---|
| Initializes a new Git repository | Copies an existing Git repository |
| Starts a repository in the current directory | Downloads repository history and files |
| Does not automatically configure a remote | Usually configures `origin` |
| Used to start tracking a new project | Used to obtain an existing project |

Examples:

```bash
git init
```

```bash
git clone https://github.com/user/project.git
```

---

## Q34. What is Upstream Branch?

**Answer:**

An upstream branch is the remote-tracking branch associated with a local branch for operations such as default push and pull.

Example:

```bash
git push -u origin main
```

This sets `origin/main` as the upstream for the local `main` branch.

Check:

```bash
git branch -vv
```

You may see:

```text
* main  abc1234 [origin/main] Initial commit
```

Here, `origin/main` is the upstream tracking branch.

---

# Section 7: Git Status and History

## Q35. What is `git status`?

**Answer:**

`git status` displays the current state of your working directory and staging area.

Command:

```bash
git status
```

It shows:

- Current branch.
- Staged changes.
- Unstaged changes.
- Untracked files.
- Merge or rebase state.
- Whether the branch is ahead of or behind its upstream.

Example:

```text
On branch main

Changes to be committed:
  modified: app.js

Changes not staged for commit:
  modified: style.css

Untracked files:
  README.md
```

---

## Q36. What is `git log`?

**Answer:**

`git log` displays the commit history of a repository.

Command:

```bash
git log
```

Short format:

```bash
git log --oneline
```

Graphical history:

```bash
git log --oneline --graph --all
```

### Example Output

```text
a1b2c3d Add CSV export
d4e5f6a Fix authentication
g7h8i9j Initial commit
```

It helps developers understand the project's history.

---

## Q37. What is the difference between `git status` and `git log`?

| `git status` | `git log` |
|---|---|
| Displays current repository state | Displays commit history |
| Shows staged changes | Shows recorded commits |
| Shows unstaged changes | Does not normally show uncommitted changes |
| Shows current branch | Shows historical commits |
| Used frequently during development | Used to inspect history |

---

## Q38. What is `git diff`?

**Answer:**

`git diff` displays differences between versions of files.

Common commands:

Working directory vs staging area:

```bash
git diff
```

Staging area vs latest commit:

```bash
git diff --staged
```

Working directory vs latest commit:

```bash
git diff HEAD
```

Difference between two branches:

```bash
git diff main feature
```

It is useful for reviewing modifications before committing.

---

# Section 8: Git Ignore

## Q39. What is `.gitignore`?

**Answer:**

`.gitignore` is a file that specifies patterns for files and directories that Git should ignore when they are untracked.

Example:

```text
node_modules/
.env
.next/
dist/
*.log
```

This is especially useful for Node.js and Next.js applications.

### Example

A Node.js project may contain:

```text
project/
│
├── node_modules/
├── .env
├── package.json
├── package-lock.json
└── app.js
```

You generally do not want to commit:

- `node_modules/`
- `.env`

So you add:

```gitignore
node_modules/
.env
```

### Important

`.gitignore` does not automatically stop tracking files that Git already tracks.

If `.env` is already tracked:

```bash
git rm --cached .env
```

Then commit the change:

```bash
git commit -m "Stop tracking environment file"
```

If the file contained an exposed credential, rotate that credential as well.

---

## Q40. What is the difference between `.gitignore` and `.git/info/exclude`?

| `.gitignore` | `.git/info/exclude` |
|---|---|
| Can be committed and shared | Local repository configuration |
| Useful for team-wide ignore rules | Useful for personal ignore rules |
| Supports nested ignore files | Applies locally to that repository |
| Part of normal project files | Stored inside `.git` |

Example `.gitignore`:

```text
node_modules/
.env
```

Example `.git/info/exclude`:

```text
my-local-test-file.txt
```

---

# Section 9: HEAD and References

## Q41. What is HEAD in Git?

**Answer:**

HEAD is a special reference that identifies the current checkout.

In normal branch mode, HEAD usually points symbolically to the current branch.

Example:

```text
HEAD
 |
 v
refs/heads/main
 |
 v
Latest Commit
```

Inspect HEAD:

```bash
cat .git/HEAD
```

Example:

```text
ref: refs/heads/main
```

Check current commit:

```bash
git rev-parse HEAD
```

---

## Q42. What is Detached HEAD?

**Answer:**

Detached HEAD means HEAD points directly to a commit instead of pointing to a branch.

Example:

```bash
git checkout HEAD~1
```

Now HEAD points to the previous commit.

You can inspect files and create commits in this state, but new commits may not belong to a named branch.

To preserve new work, create a branch:

```bash
git switch -c experiment
```

**Interview Tip:**

Detached HEAD is not necessarily an error. It is a valid Git state, often used for inspecting historical commits.

---

## Q43. What is the difference between HEAD and a Branch?

| HEAD | Branch |
|---|---|
| Identifies the current checkout | Identifies a commit in project history |
| Usually points symbolically to a branch | Directly references a commit |
| Can point directly to a commit in detached mode | Moves when new commits are added to that branch |
| Special reference | Named reference |

---

# Section 10: Basic Git Commands

## Q44. What does `git init` do?

Initializes a new Git repository in the current directory.

```bash
git init
```

Git creates a `.git` directory.

## Q45. What does `git add` do?

Stages changes for the next commit.

```bash
git add app.js
```

Stage all current changes:

```bash
git add .
```

## Q46. What does `git commit` do?

Records the staged snapshot in repository history.

```bash
git commit -m "Add authentication"
```

## Q47. What does `git branch` do?

Lists, creates, or deletes branches.

```bash
git branch
```

Create:

```bash
git branch feature/login
```

Delete safely:

```bash
git branch -d feature/login
```

## Q48. What does `git switch` do?

Switches to another branch.

```bash
git switch main
```

Create and switch:

```bash
git switch -c feature/login
```

## Q49. What does `git merge` do?

Integrates another branch into the current branch.

```bash
git merge feature/login
```

## Q50. What does `git fetch` do?

Downloads remote changes and updates remote-tracking references without automatically integrating them into the current branch.

```bash
git fetch origin
```

## Q51. What does `git pull` do?

Fetches remote changes and integrates them into the current branch.

```bash
git pull origin main
```

## Q52. What does `git push` do?

Uploads local commits to a remote repository.

```bash
git push origin main
```

## Q53. What does `git clone` do?

Creates a local copy of an existing remote repository.

```bash
git clone REPOSITORY_URL
```

## Q54. What does `git restore` do?

Restores files in the working tree or staging area.

Discard unstaged changes in a file:

```bash
git restore app.js
```

Unstage a file:

```bash
git restore --staged app.js
```

Be careful: restoring a file can discard changes.

## Q55. What does `git reset` do?

Moves the current branch reference to another commit and can update the staging area or working directory depending on the selected mode.

Common modes:

```bash
git reset --soft HEAD~1
```

Moves HEAD while keeping changes staged.

```bash
git reset --mixed HEAD~1
```

Moves HEAD and resets the staging area, keeping working-tree changes.

```bash
git reset --hard HEAD~1
```

Moves HEAD and resets both staging area and working tree.

**Important:** `--hard` can permanently discard uncommitted work.

---

# Section 11: Practical Interview Scenarios

These questions are particularly important because interviewers often test your understanding through real situations.

## Q56. You modified a file but have not staged it. How can you see the changes?

**Answer:**

Use:

```bash
git diff
```

This displays differences between the working directory and the staging area.

---

## Q57. You staged a file accidentally. How can you unstage it?

**Answer:**

Use:

```bash
git restore --staged app.js
```

This removes the file's staged changes while keeping the working-tree changes.

---

## Q58. You committed a change but have not pushed it. Can you undo the commit?

**Answer:**

Yes.

If you want to remove the commit but keep the changes staged:

```bash
git reset --soft HEAD~1
```

If you want to remove the commit and keep the changes unstaged:

```bash
git reset HEAD~1
```

The second command uses the default mixed reset mode.

---

## Q59. You want to create a new branch and switch to it in one command. What will you use?

**Answer:**

```bash
git switch -c feature/login
```

---

## Q60. You want to check all local branches. Which command will you use?

**Answer:**

```bash
git branch
```

---

## Q61. You want to see remote branches. Which command will you use?

**Answer:**

```bash
git branch -r
```

To see local and remote branches:

```bash
git branch -a
```

---

## Q62. Your teammate pushed new commits to GitHub. How can you download them without merging them into your current branch?

**Answer:**

```bash
git fetch origin
```

This downloads the changes and updates remote-tracking references.

---

## Q63. Your local branch is behind the remote branch. How can you synchronize it?

**Answer:**

You can use:

```bash
git pull
```

Or explicitly specify the remote and branch:

```bash
git pull origin main
```

If your team uses rebase:

```bash
git pull --rebase origin main
```

Follow the project's integration policy.

---

## Q64. You want to see the last five commits. Which command will you use?

**Answer:**

```bash
git log -5 --oneline
```

---

## Q65. You accidentally committed `node_modules`. How can you stop tracking it?

**Answer:**

First, add this to `.gitignore`:

```gitignore
node_modules/
```

Then remove it from Git tracking:

```bash
git rm -r --cached node_modules
```

Commit the change:

```bash
git add .gitignore
git commit -m "Stop tracking node_modules"
```

This removes it from the current version of the repository, but does not erase it from earlier history.

---

## Q66. You want to check which files are staged. Which command will you use?

**Answer:**

```bash
git status
```

For a detailed staged diff:

```bash
git diff --staged
```

---

## Q67. You want to create a remote branch from your local branch. Which command will you use?

**Answer:**

```bash
git push -u origin feature/login
```

This pushes the branch and configures upstream tracking.

---

## Q68. You want to see the configured remote URL. Which command will you use?

**Answer:**

```bash
git remote -v
```

---

## Q69. You want to rename a branch. Which command will you use?

**Answer:**

Rename the current branch:

```bash
git branch -m new-name
```

Rename a different local branch:

```bash
git branch -m old-name new-name
```

If the branch has already been pushed, the remote branch requires a separate update.

---

## Q70. You want to delete a local branch. Which command will you use?

**Answer:**

```bash
git branch -d feature/login
```

This safely refuses to delete a branch with unmerged changes in the normal case.

Force deletion:

```bash
git branch -D feature/login
```

Use force deletion only when you are certain the branch's work is no longer needed.

---

# Section 12: Common Git Interview Mistakes

These are common incorrect answers that you should avoid.

| Incorrect Statement | Correct Understanding |
|---|---|
| Git and GitHub are the same | Git is a VCS; GitHub is a hosting and collaboration platform |
| Git is centralized | Git is distributed |
| `git add` commits changes | `git add` stages changes |
| `git commit` pushes changes to GitHub | `git commit` creates a local commit |
| `git fetch` merges remote changes | Fetch downloads changes but does not integrate them into the current branch |
| `git pull` only downloads changes | Pull fetches and integrates changes |
| `origin` is a special Git keyword | It is a conventional remote name |
| Every merge creates a merge commit | Fast-forward merges do not create a merge commit |
| HEAD always points to a branch | HEAD can point directly to a commit |
| `.gitignore` removes tracked files | It only affects matching untracked files |
| Branches contain complete copies of the repository | A branch is a movable reference to a commit |
| Git stores only the latest file version | Git maintains project history through objects and commits |
| Rebase and merge are identical | They integrate history differently |
| Detached HEAD is always an error | It is a valid checkout state |

---

# Section 13: Important Git Commands – Quick Revision

| Command | Purpose |
|---|---|
| `git init` | Initialize repository |
| `git clone URL` | Clone repository |
| `git status` | Check repository status |
| `git add .` | Stage changes |
| `git commit -m "message"` | Create commit |
| `git log` | View commit history |
| `git log --oneline` | Compact commit history |
| `git diff` | View unstaged changes |
| `git diff --staged` | View staged changes |
| `git branch` | List branches |
| `git branch name` | Create branch |
| `git switch name` | Switch branch |
| `git switch -c name` | Create and switch branch |
| `git merge branch` | Merge branch |
| `git rebase branch` | Rebase current branch |
| `git remote -v` | List remotes |
| `git remote add` | Add remote |
| `git fetch` | Download remote changes |
| `git pull` | Fetch and integrate |
| `git push` | Push commits |
| `git restore file` | Restore working-tree file |
| `git reset` | Move branch and optionally reset index/worktree |
| `git revert` | Create a commit that reverses another commit |
| `git stash` | Temporarily save working changes |
| `git tag` | Manage tags |
| `git show` | Display commit or object information |
| `git reflog` | View local reference history |
| `git cherry-pick` | Apply a specific commit |
| `git config` | Manage Git configuration |

---

# Section 14: Final Knowledge Assessment

Try answering these questions without looking at the notes.

### Part A: Fundamentals

1. What is Git?
2. What is Version Control?
3. What are the three major types of Version Control Systems?
4. What is the difference between centralized and distributed VCS?
5. What is the difference between Git and GitHub?
6. What is the difference between GitHub and GitLab?

### Part B: Architecture

7. What are the three main areas of Git?
8. What is the Working Directory?
9. What is the Staging Area?
10. What is a Git Repository?
11. What is the `.git` directory?
12. What is the Index?

### Part C: Commits and Branches

13. What is a Git commit?
14. What is a commit hash?
15. What is the purpose of `git add`?
16. What is the purpose of `git commit`?
17. What is a Git branch?
18. Why do developers use branches?
19. What is the difference between `git branch` and `git switch`?
20. What is the difference between `git checkout` and `git switch`?

### Part D: Merge and Remote Repositories

21. What is Git Merge?
22. What is a fast-forward merge?
23. What is a three-way merge?
24. What is a merge conflict?
25. What is the difference between merge and rebase?
26. What is a remote repository?
27. What is `origin`?
28. What is the difference between `git fetch` and `git pull`?
29. What is `git push`?
30. What is `git clone`?

### Part E: Practical Questions

31. How do you initialize a repository?
32. How do you stage one file?
33. How do you create a commit?
34. How do you create a new branch?
35. How do you switch branches?
36. How do you merge a branch?
37. How do you resolve a merge conflict?
38. How do you unstage a file?
39. How do you undo the latest commit while keeping changes staged?
40. How do you view the latest five commits?

---

# Phase 87: Final Revision

You should be comfortable explaining these concepts without memorizing every word:

- Git is a distributed version control system.
- Version Control tracks changes over time.
- GitHub and GitLab host Git repositories and provide collaboration tools.
- Git has a Working Directory, Staging Area, and Repository.
- `git add` stages changes.
- `git commit` records staged changes.
- Branches enable independent development.
- Merge integrates branch histories.
- Rebase replays commits onto a new base.
- Fetch downloads remote changes.
- Pull fetches and integrates remote changes.
- Push uploads local commits.
- Clone creates a local copy of a remote repository.
- HEAD identifies the current checkout.
- `.gitignore` specifies patterns for untracked files.
- Git status shows the current repository state.
- Git log displays commit history.

---

## Phase 87 Completed

You have completed the first Git interview preparation phase.

### Next: Phase 88 – Git Intermediate Interview Questions

We will cover more challenging questions involving:

1. Git Reset vs Restore vs Revert.
2. Git Stash.
3. Git Cherry-Pick.
4. Git Rebase in depth.
5. Git Reflog.
6. Git Bisect.
7. Git Worktree.
8. Git Hooks.
9. Git Tags.
10. Git Remote Tracking.
11. Merge Strategies.
12. Conflict Resolution.
13. Git Internals.
14. Practical debugging scenarios.
15. Intermediate interview questions with detailed answers.