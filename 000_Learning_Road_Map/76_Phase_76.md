# Phase 76: Project 2 – Team Collaboration (Complete Practical Project)

In this phase, we will simulate a real-world software development team working on a shared GitHub repository.

In Project 1, you created and managed your own repository. Now you will learn how multiple developers collaborate on the same project without overwriting each other's work.

We will simulate a team of three developers working on an **Expense Tracker Application**.

---

# 1. Project Overview

### Project Name

`expense-tracker-team`

### Team Members

We will simulate three developers:

| Developer | Responsibility |
|---|---|
| Developer A – Team Lead | Repository management and authentication |
| Developer B – Frontend Developer | Next.js frontend |
| Developer C – Backend Developer | Node.js and Express APIs |

You can simulate all three developers using separate branches and directories on your computer. If you have other developers available, they can perform the corresponding steps on their own machines.

### Technology Stack

| Technology | Purpose |
|---|---|
| Git | Version control |
| GitHub | Remote repository |
| Next.js | Frontend |
| Node.js | Backend |
| Express.js | REST APIs |
| MongoDB | Database |
| VS Code | Code editor |

### What You Will Learn

1. Create a shared GitHub repository.
2. Configure team collaboration.
3. Understand repository permissions.
4. Clone a shared repository.
5. Create feature branches.
6. Work on different features simultaneously.
7. Push branches to GitHub.
8. Create Pull Requests.
9. Review team members' code.
10. Resolve merge conflicts.
11. Synchronize local repositories.
12. Maintain a professional team workflow.

---

# 2. Understand the Team Collaboration Workflow

Before starting, understand how developers work together.

Suppose Developer A creates the repository.

Developer B and Developer C clone it.

Each developer creates their own feature branch and works independently.

```text
                  GitHub Repository
                         |
                         |
                    main branch
                         |
             +-----------+-----------+
             |                       |
             v                       v
       Developer B              Developer C
             |                       |
             v                       v
       feature/frontend         feature/backend
             |                       |
             v                       v
        Make Changes             Make Changes
             |                       |
             v                       v
        Commit Changes           Commit Changes
             |                       |
             v                       v
        Push Branch              Push Branch
             |                       |
             v                       v
        Pull Request             Pull Request
             |                       |
             +-----------+-----------+
                         |
                         v
                    Code Review
                         |
                         v
                  Merge into main
                         |
                         v
                  Updated Project
```

The most important concept is:

**Developers do not need to work directly on the same branch. They can work independently and integrate their changes through Pull Requests.**

---

# 3. Step 1 – Create the Shared GitHub Repository

Developer A, acting as the team lead, will create the repository.

Open:

[GitHub](https://github.com?utm_source=chatgpt.com)

Follow these steps:

1. Log in to GitHub.
2. Click the `+` icon.
3. Select **New repository**.
4. Enter:

```text
Repository Name: expense-tracker-team
```

5. Description:

```text
A collaborative full-stack Expense Tracker application
developed using GitHub team workflows.
```

6. Select Public or Private.
7. Initialize the repository with a README.
8. Click **Create repository**.

Your repository will look like:

```text
expense-tracker-team/
│
└── README.md
```

---

# 4. Step 2 – Configure Repository Settings

As the team lead, you should configure repository settings before inviting developers.

Open your repository.

Navigate to:

```text
Settings → Collaborators
```

The exact navigation labels may vary with GitHub's interface.

Add the other developers as collaborators.

For example:

```text
Developer B → Frontend Developer
Developer C → Backend Developer
```

GitHub will send invitations.

They must accept the invitations before accessing the repository with the granted permissions.

### Understanding Repository Permissions

GitHub provides different repository access levels.

| Permission | Typical Capabilities |
|---|---|
| Read | View and clone the repository. |
| Triage | Manage issues and Pull Requests without directly modifying repository contents. |
| Write | Push changes and contribute to the repository. |
| Maintain | Manage repository settings and maintenance tasks without full administrative control. |
| Admin | Full repository administration. |

For this project, Developer B and Developer C can generally use **Write** access.

Give administrative access only when necessary.

### Important

In a professional organization, teams and organization-level permissions are often preferable to individually managing every collaborator.

---

# 5. Step 3 – Configure Branch Protection

We do not want developers to accidentally push incomplete or unreviewed changes directly into `main`.

Therefore, we will protect the main branch.

Navigate to the repository settings and find:

```text
Settings → Rules → Rulesets
```

Alternatively, depending on repository settings and GitHub's available features, you may find branch protection rules under:

```text
Settings → Branches
```

Create a rule targeting:

```text
main
```

Recommended settings:

- Require a Pull Request before merging.
- Require at least one approval.
- Require status checks to pass, once CI checks exist.
- Block force pushes.
- Restrict branch deletion.

Some options depend on repository type, organization policies, and GitHub plan.

### What Is Branch Protection?

Branch protection prevents certain operations on important branches unless specified conditions are met.

For example:

Without protection:

```text
Developer → Push directly to main
```

With protection:

```text
Developer
    |
    v
Feature Branch
    |
    v
Pull Request
    |
    v
Code Review
    |
    v
Approval
    |
    v
Merge into main
```

This helps maintain code quality.

---

# 6. Step 4 – Create the Initial Project Structure

Developer A will create the initial project structure.

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/expense-tracker-team.git
```

Navigate into it:

```bash
cd expense-tracker-team
```

Create directories:

```bash
mkdir frontend
mkdir backend
mkdir docs
mkdir .github
```

Create:

```text
expense-tracker-team/
│
├── frontend/
│
├── backend/
│
├── docs/
│
├── .github/
│
└── README.md
```

Now create a README:

```markdown
# Expense Tracker Team Project

A collaborative full-stack Expense Tracker application.

## Team Responsibilities

- Developer A: Team Lead and Authentication
- Developer B: Frontend Development
- Developer C: Backend Development

## Technology Stack

- Next.js
- Node.js
- Express.js
- MongoDB

## Project Structure

- frontend/: Frontend application
- backend/: Backend application
- docs/: Project documentation
- .github/: GitHub workflows and templates

## Collaboration Workflow

All development work should be performed on feature branches.

Changes must be submitted through Pull Requests.
```

Stage and commit:

```bash
git add .
git commit -m "chore: initialize team expense tracker project"
```

Push:

```bash
git push origin main
```

The shared repository now contains the initial project structure.

---

# 7. Step 5 – Developer B Clones the Repository

Developer B should clone the shared repository.

On Developer B's computer:

```bash
git clone https://github.com/YOUR_USERNAME/expense-tracker-team.git
```

Navigate into the project:

```bash
cd expense-tracker-team
```

Check the remote:

```bash
git remote -v
```

Expected output:

```text
origin  https://github.com/YOUR_USERNAME/expense-tracker-team.git (fetch)
origin  https://github.com/YOUR_USERNAME/expense-tracker-team.git (push)
```

Check the branch:

```bash
git branch
```

Expected:

```text
* main
```

Developer B now has a local copy of the shared repository.

---

# 8. Step 6 – Developer C Clones the Repository

Developer C performs the same operation.

```bash
git clone https://github.com/YOUR_USERNAME/expense-tracker-team.git
```

Navigate into the repository:

```bash
cd expense-tracker-team
```

Check:

```bash
git status
```

Expected:

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

Now Developer B and Developer C both have independent local copies of the same shared repository.

### Important Concept: Independent Working Directories

When two developers clone the same repository:

- They get separate local working directories.
- They have separate local branches and indexes.
- They can make independent commits.
- They share the remote GitHub repository as the common integration point.

One developer's uncommitted changes do not automatically appear on another developer's machine.

---

# 9. Step 7 – Developer B Creates a Frontend Feature Branch

Developer B is responsible for the frontend.

First, synchronize with the remote:

```bash
git switch main
git pull --ff-only origin main
```

Create a feature branch:

```bash
git switch -c feature/frontend-setup
```

Verify:

```bash
git branch
```

Expected:

```text
* feature/frontend-setup
  main
```

Now create:

```text
frontend/
│
├── README.md
└── package.json
```

For demonstration, add the following to `frontend/README.md`:

```markdown
# Expense Tracker Frontend

This directory contains the frontend application.

## Technology

- Next.js
- React.js
- TypeScript

## Planned Features

- Dashboard
- Expense listing
- Add expense form
- Expense categories
- Reports
```

Commit the change:

```bash
git add frontend/
git commit -m "feat(frontend): initialize frontend documentation"
```

Push the feature branch:

```bash
git push -u origin feature/frontend-setup
```

Developer B's feature branch is now available on GitHub.

---

# 10. Step 8 – Developer C Creates a Backend Feature Branch

Developer C is responsible for the backend.

First, synchronize:

```bash
git switch main
git pull --ff-only origin main
```

Create a feature branch:

```bash
git switch -c feature/backend-setup
```

Create:

```text
backend/
│
├── README.md
└── package.json
```

Add the following to `backend/README.md`:

```markdown
# Expense Tracker Backend

This directory contains the backend application.

## Technology

- Node.js
- Express.js
- MongoDB

## Planned Features

- Authentication API
- Expense API
- Category API
- Dashboard API
- Database integration
```

Commit:

```bash
git add backend/
git commit -m "feat(backend): initialize backend documentation"
```

Push:

```bash
git push -u origin feature/backend-setup
```

Now GitHub has three branches:

```text
main
feature/frontend-setup
feature/backend-setup
```

Developer B and Developer C have worked independently.

---

# 11. Step 9 – Developer B Creates a Pull Request

Developer B opens the GitHub repository.

GitHub may display:

```text
Compare & pull request
```

Click it.

Set:

```text
Base: main
Compare: feature/frontend-setup
```

Pull Request title:

```text
Initialize frontend structure
```

Description:

```markdown
## Summary

Initialize frontend project documentation.

## Changes

- Added frontend directory.
- Added frontend README.
- Documented planned frontend features.

## Testing

Documentation-only change. No application tests required.
```

Click **Create pull request**.

The frontend changes are now submitted for review.

### What Is a Pull Request?

A Pull Request is a request to integrate changes from one branch into another branch.

It allows team members to:

- Review code.
- Discuss implementation.
- Suggest improvements.
- Run automated checks.
- Approve or request changes.
- Merge changes.

---

# 12. Step 10 – Developer A Reviews the Pull Request

Developer A acts as the reviewer.

Open the Pull Request.

Navigate to:

```text
Files changed
```

Review the following:

1. Is the folder structure correct?
2. Are filenames meaningful?
3. Is documentation understandable?
4. Are unnecessary files included?
5. Are there any obvious security problems?
6. Are changes within the expected scope?

Developer A can leave a comment:

```text
The frontend documentation looks good.

Please add a section describing how to install
and run the frontend application.
```

Developer B receives the feedback.

### Review Decisions

GitHub provides three common review actions:

| Action | Meaning |
|---|---|
| Comment | Submit feedback without approving or requesting changes. |
| Approve | Approve the proposed changes. |
| Request changes | Ask the author to make changes before merging. |

If the repository requires approvals, the Pull Request cannot be merged until the required conditions are satisfied.

---

# 13. Step 11 – Developer B Updates the Pull Request

Developer B returns to the local repository.

The current branch is:

```text
feature/frontend-setup
```

Update:

```text
frontend/README.md
```

Add:

```markdown
## Installation

Navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Run the development server:

```bash
npm run dev
```
```

Save the file.

Stage:

```bash
git add frontend/README.md
```

Commit:

```bash
git commit -m "docs(frontend): add installation instructions"
```

Push:

```bash
git push
```

**Important:** Because the feature branch is already tracking its remote branch, you do not need to specify `origin` and the branch name again.

GitHub automatically updates the existing Pull Request with the new commit.

Developer A can review the updated changes.

Once approved, merge the Pull Request into `main`.

---

# 14. Step 12 – Developer C Creates a Pull Request

Developer C performs the same workflow.

Open GitHub.

Create a Pull Request:

```text
Base: main
Compare: feature/backend-setup
```

Title:

```text
Initialize backend structure
```

Description:

```markdown
## Summary

Initialize backend project documentation.

## Changes

- Added backend directory.
- Added backend README.
- Documented planned API features.

## Testing

Documentation-only change.
```

Developer A reviews it.

If everything is correct, approve and merge it.

Now the shared `main` branch contains:

```text
expense-tracker-team/
│
├── frontend/
│   └── README.md
│
├── backend/
│   └── README.md
│
├── docs/
│
├── .github/
│
└── README.md
```

---

# 15. Step 13 – Synchronize Developers' Local Repositories

This is one of the most important parts of team collaboration.

After both Pull Requests are merged, Developer B and Developer C must update their local `main` branches.

### Developer B

```bash
git switch main
git fetch origin
git pull --ff-only origin main
```

### Developer C

```bash
git switch main
git fetch origin
git pull --ff-only origin main
```

Both developers now have the latest shared repository state.

### Why Is Synchronization Necessary?

Suppose Developer B merged frontend changes.

Developer C's local repository does not automatically receive those changes.

Developer C must fetch and integrate the remote changes.

Remember:

```text
Developer B's Local Repository
              |
              v
         Push Changes
              |
              v
          GitHub
              |
              v
       Developer C Fetches
              |
              v
       Developer C Updates
```

---

# 16. Step 14 – Understand a Real Team Conflict

Now let's simulate a situation that commonly occurs in professional development teams.

Suppose both developers need to update the root `README.md`.

Developer B wants to add:

```markdown
## Frontend Setup

Navigate to frontend and run npm install.
```

Developer C wants to add:

```markdown
## Backend Setup

Navigate to backend and run npm install.
```

Both developers start from the same version of `main`.

They create separate branches:

```text
feature/frontend-readme
feature/backend-readme
```

Developer B adds the frontend section and pushes it.

Developer C adds the backend section and pushes it.

Both create Pull Requests.

Assume Developer B's Pull Request is merged first.

Now the remote `main` branch has changed.

Developer C's branch is based on the older version of `main`.

If Developer C's change conflicts with the updated README, GitHub may show a merge conflict.

---

# 17. Step 15 – Resolve a Team Merge Conflict

Let's reproduce this locally.

You can simulate both developers using separate Git worktrees or separate clones.

For simplicity, we will use separate branches in one local repository.

### Step 1: Ensure Main Is Updated

```bash
git switch main
git pull --ff-only origin main
```

### Step 2: Create Developer B's Branch

```bash
git switch -c feature/frontend-readme
```

Modify the same line in `README.md`:

```markdown
# Expense Tracker - Frontend Application
```

Commit:

```bash
git add README.md
git commit -m "docs: update project title for frontend"
```

Push:

```bash
git push -u origin feature/frontend-readme
```

### Step 3: Create Developer C's Branch From the Original Main

In a separate clone, Developer C should start from the original `main` version.

If simulating in one repository, first return to `main` without merging Developer B's changes:

```bash
git switch main
```

Create:

```bash
git switch -c feature/backend-readme
```

Modify the same original line:

```markdown
# Expense Tracker - Backend Application
```

Commit:

```bash
git add README.md
git commit -m "docs: update project title for backend"
```

Push:

```bash
git push -u origin feature/backend-readme
```

### Step 4: Merge Developer B's Branch First

For the local simulation:

```bash
git switch main
git merge feature/frontend-readme
```

Now `main` contains the frontend title.

Push it:

```bash
git push origin main
```

This direct push is only for a simplified local simulation. In our protected team workflow, Developer B's Pull Request would be merged instead.

### Step 5: Merge Developer C's Branch

Now run:

```bash
git merge feature/backend-readme
```

Git should report a conflict because both branches changed the same line differently.

### Step 6: Inspect the Conflict

Open `README.md`.

You may see:

```text
<<<<<<< HEAD
# Expense Tracker - Frontend Application
=======
# Expense Tracker - Backend Application
>>>>>>> feature/backend-readme
```

Choose a combined title:

```markdown
# Expense Tracker – Full Stack Application
```

Remove the conflict markers.

### Step 7: Stage the Resolution

```bash
git add README.md
```

### Step 8: Complete the Merge

```bash
git commit -m "merge: resolve project readme conflict"
```

Verify:

```bash
git status
```

You have successfully resolved a conflict created by two developers working on the same file.

### Professional Lesson

To reduce conflicts:

- Communicate before modifying shared files.
- Keep feature branches short-lived.
- Fetch and integrate changes frequently.
- Avoid unnecessary changes to shared configuration files.
- Assign clear ownership when files are likely to overlap.

---

# 18. Step 16 – Understand Fetch vs Pull in Team Collaboration

These two commands are extremely important.

### Git Fetch

```bash
git fetch origin
```

Downloads updates from the remote repository.

It updates remote-tracking references, such as:

```text
origin/main
```

It does not automatically modify your current branch or working files.

### Git Pull

```bash
git pull origin main
```

Fetches remote changes and integrates them into your current branch.

Depending on configuration, integration may use merge or rebase.

### Comparison

| Feature | Git Fetch | Git Pull |
|---|---|---|
| Downloads remote updates | Yes | Yes |
| Updates remote-tracking refs | Yes | Yes |
| Integrates into current branch | No | Yes |
| Can cause merge conflicts immediately | No | Yes |
| Allows inspection before integration | Yes | Less directly |

### Professional Recommendation

Use:

```bash
git fetch origin
```

When you want to inspect remote changes before integrating them.

Use:

```bash
git pull --ff-only origin main
```

When updating your local `main` branch and you want to avoid creating an unexpected merge commit.

Follow your team's merge/rebase policy when updating feature branches.

---

# 19. Step 17 – Update an Existing Feature Branch

Suppose Developer B is still working on a feature branch.

Meanwhile, another developer merges changes into `main`.

Developer B should synchronize the feature branch with the latest `main`.

First:

```bash
git fetch origin
```

Switch to the feature branch:

```bash
git switch feature/frontend-setup
```

There are two common approaches.

### Option A: Merge Main Into Feature Branch

```bash
git merge origin/main
```

This integrates the latest `main` changes into the feature branch.

Advantages:

- Does not rewrite existing feature commits.
- Suitable for shared branches.
- Preserves merge history.

### Option B: Rebase Feature Branch Onto Main

```bash
git rebase origin/main
```

This replays feature commits on top of the latest `main`.

Advantages:

- Produces a more linear history.
- Useful for short-lived private feature branches.

If the feature branch is already shared with other developers, coordinate before rebasing because its commit hashes change.

If the rebase creates conflicts:

```bash
git status
```

Resolve the files, stage them:

```bash
git add .
```

Continue:

```bash
git rebase --continue
```

To cancel:

```bash
git rebase --abort
```

---

# 20. Step 18 – Add CODEOWNERS

In a larger team, different developers may own different parts of the repository.

GitHub supports a special file named:

```text
.github/CODEOWNERS
```

Create it.

Example:

```text
# Default repository owners
* @YOUR_USERNAME

# Frontend ownership
/frontend/ @FRONTEND_USERNAME

# Backend ownership
/backend/ @BACKEND_USERNAME

# Documentation ownership
/docs/ @YOUR_USERNAME
```

Replace these placeholders with actual GitHub usernames or valid team handles.

### What Does CODEOWNERS Do?

It identifies people or teams responsible for specific files or directories.

For example:

```text
/frontend/
```

means the specified owner is associated with changes in the frontend directory.

When configured with appropriate repository rules, code owners can be automatically requested for review, and their approval may be required.

**Important:** CODEOWNERS is a review-routing mechanism, not a security boundary. It does not itself prevent unauthorized users from modifying files.

---

# 21. Step 19 – Add a Pull Request Template

A Pull Request template helps developers create consistent PR descriptions.

Create:

```text
.github/PULL_REQUEST_TEMPLATE.md
```

Add:

```markdown
## Summary

Describe the changes introduced by this Pull Request.

## Related Issue

Closes #

## Changes Made

- Change 1
- Change 2
- Change 3

## Testing

- [ ] Unit tests passed
- [ ] Integration tests passed
- [ ] Build successful
- [ ] Manual testing completed

## Screenshots

Add screenshots if UI changes are involved.

## Checklist

- [ ] Code follows project conventions.
- [ ] No unnecessary files are included.
- [ ] Documentation has been updated.
- [ ] No secrets or credentials are committed.
```

Commit:

```bash
git add .github/
git commit -m "chore: add pull request template and code owners"
```

Push your changes through an appropriate branch and Pull Request.

### Why Use Pull Request Templates?

They help reviewers understand:

- What changed.
- Why it changed.
- Which issue it addresses.
- How it was tested.
- Whether documentation was updated.

---

# 22. Step 20 – Establish Team Commit Conventions

A professional team should follow consistent commit messages.

We will use Conventional Commits.

### Examples

Frontend:

```bash
git commit -m "feat(frontend): add expense dashboard"
```

Backend:

```bash
git commit -m "feat(backend): create expense API"
```

Bug fix:

```bash
git commit -m "fix(backend): handle invalid expense amount"
```

Documentation:

```bash
git commit -m "docs: update installation instructions"
```

Testing:

```bash
git commit -m "test(backend): add expense controller tests"
```

### Why Are Consistent Commit Messages Important?

They make it easier to:

- Understand project history.
- Identify changes.
- Review commits.
- Generate changelogs.
- Automate releases.

---

# 23. Step 21 – Add a Basic GitHub Actions Workflow

In a professional team, Pull Requests should pass automated checks before merging.

Create:

```text
.github/workflows/ci.yml
```

Add this example:

```yaml
name: Expense Tracker CI

on:
  pull_request:
    branches:
      - main

  push:
    branches:
      - main

jobs:
  frontend-check:
    name: Frontend Validation
    runs-on: ubuntu-latest

    defaults:
      run:
        working-directory: frontend

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
          cache-dependency-path: frontend/package-lock.json

      - name: Install dependencies
        run: npm ci

      - name: Run lint
        run: npm run lint

      - name: Build frontend
        run: npm run build
```

This workflow assumes:

- `frontend/package.json` exists.
- `frontend/package-lock.json` exists.
- The frontend defines `lint` and `build` scripts.
- Node.js 22 is compatible with the application.

If these files or scripts do not exist yet, the workflow will fail. Add the actual application setup before enabling it as a required check.

For production workflows, pin third-party GitHub Actions to verified full commit SHAs rather than relying solely on mutable version tags.

### What Happens?

```text
Developer Pushes Branch
          |
          v
     Creates PR
          |
          v
    GitHub Actions
          |
          v
    Install Packages
          |
          v
       Run Lint
          |
          v
      Run Build
          |
          v
   Checks Pass or Fail
          |
          v
     Review and Merge
```

Automated checks reduce the chance of merging broken code.

---

# 24. Step 22 – Complete Team Collaboration Workflow

Now let's combine everything.

### Developer Workflow

```text
1. Clone Repository
        |
        v
2. Fetch Latest Changes
        |
        v
3. Switch to Main
        |
        v
4. Update Main Branch
        |
        v
5. Create Feature Branch
        |
        v
6. Write Code
        |
        v
7. Test Code
        |
        v
8. Stage Changes
        |
        v
9. Commit Changes
        |
        v
10. Push Feature Branch
        |
        v
11. Create Pull Request
        |
        v
12. Automated Checks
        |
        v
13. Code Review
        |
        v
14. Address Review Feedback
        |
        v
15. Get Approval
        |
        v
16. Merge Pull Request
        |
        v
17. Synchronize Local Main
        |
        v
18. Start Next Feature
```

This is a typical feature-branch collaboration workflow.

---

# 25. Step 23 – Repository Maintenance for the Team

As a team grows, maintaining the repository becomes increasingly important.

The team lead should regularly review:

| Area | Maintenance Activity |
|---|---|
| Branches | Delete obsolete merged feature branches. |
| Permissions | Remove unnecessary collaborator access. |
| Pull Requests | Close abandoned or outdated PRs. |
| Issues | Keep task status updated. |
| Documentation | Update setup instructions and architecture. |
| Dependencies | Review outdated packages and vulnerabilities. |
| CI/CD | Fix failing automated workflows. |
| Secrets | Rotate exposed or compromised credentials. |
| Releases | Maintain consistent version tags. |

Useful commands:

```bash
git fetch --prune
```

```bash
git branch --merged main
```

```bash
git count-objects -vH
```

```bash
git status
```

Remember to verify a branch is safe to delete before removing it.

---

# 26. Project Completion Checklist

| Task | Expected Result |
|---|---|
| Create GitHub repository | Shared repository exists. |
| Configure collaborators | Developers have appropriate access. |
| Protect main branch | Direct unreviewed changes are restricted. |
| Create project structure | Frontend, backend and docs directories exist. |
| Clone repository | Developers have local copies. |
| Create frontend branch | Frontend work is isolated. |
| Create backend branch | Backend work is isolated. |
| Push feature branches | Both branches exist remotely. |
| Create Pull Requests | Changes are submitted for review. |
| Review changes | Team lead reviews proposed changes. |
| Update Pull Request | Developer addresses feedback. |
| Merge Pull Requests | Approved work reaches main. |
| Synchronize repositories | Developers have the latest changes. |
| Resolve merge conflict | Competing README changes are resolved. |
| Add CODEOWNERS | Ownership is documented. |
| Add PR template | PR descriptions are standardized. |
| Add CI workflow | Automated validation is configured. |
| Maintain repository | Old branches and access are reviewed. |

---

# 27. Interview Questions – Team Collaboration

### Q1. How do multiple developers work on the same Git repository?

Developers clone the shared repository, create separate feature branches, commit changes independently, push their branches, and submit Pull Requests for review and integration.

### Q2. Why should developers avoid working directly on main?

Direct changes can introduce incomplete or unreviewed code into the main branch. Feature branches provide isolation and support code review.

### Q3. What is the difference between a local branch and a remote-tracking branch?

A local branch is a branch in your repository that you can work on.

A remote-tracking branch represents the last fetched state of a branch on a remote repository.

### Q4. What happens when two developers modify the same file?

Git may merge their changes automatically if they do not conflict. If Git cannot reconcile the changes, a merge conflict occurs and must be resolved.

### Q5. What is the purpose of a Pull Request?

A Pull Request proposes changes for review and integration into another branch.

### Q6. What is branch protection?

Branch protection is a set of repository rules that restricts certain operations on important branches and can require reviews or status checks.

### Q7. What is CODEOWNERS?

CODEOWNERS is a special file that identifies the people or teams responsible for reviewing changes to particular parts of a repository.

### Q8. What is the difference between merging and rebasing a feature branch?

Merging integrates another branch while preserving its existing commit identities.

Rebasing replays commits onto a new base and creates new commit identities.

### Q9. How do you synchronize your local main branch?

```bash
git switch main
git fetch origin
git pull --ff-only origin main
```

### Q10. What is the purpose of GitHub Actions in team collaboration?

GitHub Actions automates tasks such as linting, testing, building and deployment. It helps teams validate changes before merging or releasing them.

### Q11. Why should feature branches be short-lived?

Short-lived branches reduce divergence from main, simplify integration and lower the likelihood of difficult merge conflicts.

### Q12. Why should you avoid force-pushing to a shared branch?

Force-pushing rewrites remote branch history and can overwrite or invalidate work that other developers depend on.

---

# 28. Final Knowledge Check

Try answering these questions yourself.

1. What is a shared repository?
2. What is the difference between cloning and forking?
3. Why do developers create separate feature branches?
4. What is the purpose of repository permissions?
5. What is branch protection?
6. What is the difference between a Pull Request and a commit?
7. What happens when a developer pushes new commits to an existing PR branch?
8. How can another developer obtain the latest changes?
9. What is the difference between `git fetch` and `git pull`?
10. How can two developers accidentally create a merge conflict?
11. How do you resolve a merge conflict?
12. What is CODEOWNERS?
13. Why do teams use Pull Request templates?
14. How does GitHub Actions improve collaboration?
15. Why should developers communicate before modifying shared files?

---

## Phase 76 Complete – Project 2

You have now studied a realistic GitHub team collaboration workflow.

The most important concepts are:

- Shared repository management.
- Collaborator permissions.
- Branch protection.
- Independent feature development.
- Pull Requests and code reviews.
- Merge conflict resolution.
- Remote synchronization.
- CODEOWNERS.
- Pull Request templates.
- Automated CI checks.
- Repository maintenance.

### Next: Phase 77 – Project 3: Open Source Contribution

In the next phase, you will simulate contributing to an existing open-source project. We will practice finding issues, forking repositories, configuring upstream remotes, creating contribution branches, submitting Pull Requests, following contribution guidelines, and responding to maintainer feedback.