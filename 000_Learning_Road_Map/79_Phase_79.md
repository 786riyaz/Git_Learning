# Phase 80: Project 6 – Complete Professional Git Workflow

In this phase, we will combine everything you have learned throughout the Git, GitHub, and GitLab roadmap into one professional software development workflow.

We will simulate how a software development team works in a real company.

You will learn how developers collaborate, create features, fix bugs, review code, manage releases, handle conflicts, maintain security, and deploy applications.

By the end of this phase, you should understand how Git is used throughout the complete software development lifecycle.

---

# 1. Project Overview

We will use an **Expense Tracker Application** as our example project.

### Technology Stack

| Technology | Purpose |
|---|---|
| Next.js | Frontend |
| Node.js | Backend runtime |
| Express.js | Backend framework |
| MongoDB | Database |
| Git | Version control |
| GitHub | Repository hosting |
| GitLab | Alternative repository hosting and CI/CD |
| GitHub Actions | Automated CI/CD |
| GitLab CI/CD | Alternative CI/CD |
| Docker | Containerization |
| Render / AWS | Deployment |

### Team Structure

Imagine you are working in a software development company with a team of five people.

| Role | Responsibility |
|---|---|
| Tech Lead | Architecture, planning, code reviews |
| Frontend Developer | Next.js frontend |
| Backend Developer | Node.js and Express APIs |
| QA Engineer | Testing and bug reporting |
| DevOps Engineer | CI/CD and deployment |

Each team member works on different parts of the same application.

The challenge is to integrate everyone's work safely without breaking the application.

---

# 2. Understand the Complete Professional Workflow

A professional development workflow generally follows this process:

```text
                  Project Planning
                         |
                         v
                  Create Git Repository
                         |
                         v
                  Configure Team Access
                         |
                         v
                  Define Branch Strategy
                         |
                         v
                  Create Feature Branches
                         |
                         v
                   Develop Features
                         |
                         v
                   Write Test Cases
                         |
                         v
                   Commit Changes
                         |
                         v
                   Push to Remote
                         |
                         v
                  Create Pull Request
                         |
                         v
                  Automated CI Checks
                         |
                         v
                    Code Review
                         |
                         v
                   Resolve Feedback
                         |
                         v
                   Approve Changes
                         |
                         v
                   Merge into Main
                         |
                         v
                  Production Pipeline
                         |
                         v
                    Deployment
                         |
                         v
                   Monitor Application
                         |
                         v
                    Create Release
```

This is the overall workflow we will implement.

Let's understand every step.

---

# 3. Repository Architecture

First, we need a professional repository structure.

Create a repository named:

```text
expense-tracker
```

Our project structure:

```text
expense-tracker/
│
├── frontend/
│   ├── app/
│   ├── components/
│   ├── hooks/
│   ├── services/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── src/
│   │   ├── controllers/
│   │   ├── routes/
│   │   ├── models/
│   │   ├── middleware/
│   │   ├── services/
│   │   └── config/
│   │
│   ├── tests/
│   └── package.json
│
├── docs/
│   ├── architecture.md
│   ├── api-documentation.md
│   └── development-guide.md
│
├── .github/
│   ├── workflows/
│   ├── ISSUE_TEMPLATE/
│   └── PULL_REQUEST_TEMPLATE.md
│
├── .gitlab-ci.yml
├── .gitignore
├── .gitattributes
├── README.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
└── LICENSE
```

### Why Is This Structure Useful?

It separates different responsibilities.

For example:

- `frontend/`: UI development.
- `backend/`: API development.
- `docs/`: Technical documentation.
- `.github/workflows/`: GitHub Actions workflows.
- `.gitlab-ci.yml`: GitLab pipeline configuration.
- `CONTRIBUTING.md`: Contribution guidelines.
- `SECURITY.md`: Security reporting instructions.

**Important:** You do not need to use both GitHub Actions and GitLab CI/CD simultaneously. They are alternative CI/CD platforms in this project. Choose the one that matches your team's infrastructure.

---

# 4. Configure Git Repository

Initialize your repository.

```bash
git init
```

Configure your Git identity:

```bash
git config --global user.name "Developer Name"

git config --global user.email "developer@example.com"
```

Configure the default branch:

```bash
git branch -M main
```

Add files:

```bash
git add .
```

Create the initial commit:

```bash
git commit -m "chore: initialize expense tracker project"
```

Connect the remote repository:

```bash
git remote add origin https://github.com/USERNAME/expense-tracker.git
```

Push:

```bash
git push -u origin main
```

Verify:

```bash
git remote -v
```

Your local repository is now connected to the remote repository.

---

# 5. Configure Team Access

In a professional environment, multiple developers need access to the same repository.

For GitHub, repository access can be managed through collaborators and teams.

For GitLab, access can be managed through project members and groups.

### Example Team Permissions

| Team Member | Responsibility | Suggested Permission |
|---|---|---|
| Tech Lead | Repository administration | Admin / Maintainer |
| Frontend Developer | Frontend development | Write / Developer |
| Backend Developer | Backend development | Write / Developer |
| QA Engineer | Testing and issue management | Triage / Reporter |
| DevOps Engineer | CI/CD and infrastructure | Maintain / Maintainer |

Exact permission names and capabilities differ between GitHub and GitLab.

### Principle of Least Privilege

Give each person only the permissions required for their responsibilities.

For example:

A frontend developer usually does not need administrative permission to manage repository settings.

Avoid sharing personal accounts or access tokens.

---

# 6. Configure Branch Protection

The `main` branch is our production-ready branch.

We should prevent developers from pushing unreviewed code directly into it.

Configure branch protection or the equivalent repository rules.

Recommended settings:

- Require pull requests or merge requests.
- Require at least one approval.
- Require successful CI checks.
- Require conversations to be resolved.
- Restrict force pushes.
- Prevent accidental branch deletion.
- Require code-owner approval where appropriate.

### Why Is Branch Protection Important?

Imagine a developer accidentally pushes broken code directly to `main`.

Without branch protection:

```text
Developer
    |
    v
Direct Push
    |
    v
Main Branch
    |
    v
Production Code Broken
```

With branch protection:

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
Automated Checks
    |
    v
Code Review
    |
    v
Approval
    |
    v
Main Branch
```

Branch protection provides an important quality-control mechanism.

---

# 7. Choose a Branching Strategy

For this project, we will use a **feature branch workflow based on GitHub Flow**.

Our main branches:

```text
main
```

Developers create short-lived branches for individual tasks.

### Branch Naming Convention

| Branch Type | Naming Example |
|---|---|
| Feature | `feature/add-expense` |
| Bug Fix | `bugfix/fix-login-error` |
| Hotfix | `hotfix/payment-failure` |
| Documentation | `docs/update-readme` |
| Refactoring | `refactor/expense-service` |
| Testing | `test/expense-api-tests` |

### Example Branch Structure

```text
main
 |
 |------ feature/add-expense
 |
 |------ feature/user-authentication
 |
 |------ bugfix/fix-dashboard
 |
 |------ docs/update-api-docs
 |
 |------ hotfix/payment-error
```

Each branch has a specific purpose.

**Best practice:** Keep branches short-lived and focused on one task whenever possible.

---

# 8. Start a New Feature

Suppose the product owner creates this requirement:

**Feature: Add Expense**

Users should be able to add expenses with:

- Amount.
- Category.
- Description.
- Date.

### Step 1: Synchronize Main

Before starting development:

```bash
git switch main
```

Download remote updates:

```bash
git fetch origin
```

Update local main:

```bash
git pull --ff-only origin main
```

Why?

You should start development from the latest available version of the main branch.

### Step 2: Create Feature Branch

```bash
git switch -c feature/add-expense
```

Verify:

```bash
git branch
```

Expected:

```text
* feature/add-expense
  main
```

### Step 3: Develop the Feature

Example backend structure:

```text
backend/
└── src/
    ├── controllers/
    │   └── expense.controller.js
    │
    ├── routes/
    │   └── expense.routes.js
    │
    └── models/
        └── expense.model.js
```

You implement the required functionality.

### Step 4: Check Your Changes

```bash
git status
```

Inspect the changes:

```bash
git diff
```

Inspect changed files:

```bash
git diff --name-only
```

Check whitespace errors:

```bash
git diff --check
```

### Step 5: Stage Changes

```bash
git add backend/
```

Or stage specific files:

```bash
git add backend/src/controllers/expense.controller.js
```

### Step 6: Commit Changes

Use Conventional Commits.

```bash
git commit -m "feat(expense): add expense creation API"
```

### Step 7: Push Feature Branch

```bash
git push -u origin feature/add-expense
```

Now your feature branch is available on GitHub.

---

# 9. Follow Conventional Commits

Professional teams often follow a standard commit message format.

Structure:

```text
<type>(<scope>): <description>
```

Examples:

```bash
git commit -m "feat(auth): add Google authentication"

git commit -m "fix(expense): resolve incorrect total calculation"

git commit -m "docs(api): update expense API documentation"

git commit -m "refactor(user): simplify user service"

git commit -m "test(expense): add expense controller tests"

git commit -m "chore(deps): update dependencies"
```

### Common Commit Types

| Type | Purpose |
|---|---|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation |
| `refactor` | Code restructuring |
| `test` | Testing changes |
| `chore` | Maintenance |
| `perf` | Performance improvement |
| `ci` | CI/CD changes |
| `build` | Build-system changes |

### Why Is This Important?

Consistent commit messages make history easier to understand.

They can also be used by automated release tools to determine version changes and generate changelogs.

---

# 10. Create a Pull Request

After pushing your feature branch, create a Pull Request (PR) on GitHub.

In GitLab, the equivalent is called a Merge Request (MR).

### Pull Request Workflow

```text
feature/add-expense
         |
         v
      Git Push
         |
         v
   Remote Repository
         |
         v
   Create Pull Request
         |
         v
   Automated CI Checks
         |
         v
      Code Review
         |
         v
       Approval
         |
         v
    Merge into Main
```

### What Should a Pull Request Contain?

A good PR should include:

1. Clear title.
2. Problem description.
3. Implementation details.
4. Testing information.
5. Screenshots when applicable.
6. Related issue references.

Example:

**Title:**

```text
feat(expense): add expense creation API
```

**Description:**

```text
## Overview

Implemented the expense creation API.

## Changes

- Added expense controller.
- Added expense routes.
- Added request validation.
- Added expense model.
- Added controller tests.

## Testing

- Tested valid expense creation.
- Tested missing amount validation.
- Tested invalid category.
- Verified API responses.

## Related Issue

Closes #42
```

A good PR makes reviewing easier for the team.

---

# 11. Configure Pull Request Templates

A PR template ensures that developers provide consistent information.

Create:

```text
.github/PULL_REQUEST_TEMPLATE.md
```

Example:

```markdown
## Description

Describe what this PR changes.

## Changes Made

- 
- 
- 

## Testing

- [ ] Unit tests passed
- [ ] Integration tests passed
- [ ] Lint checks passed
- [ ] Build successful

## Screenshots

Add screenshots if applicable.

## Checklist

- [ ] Code follows project standards
- [ ] No sensitive information committed
- [ ] Documentation updated
- [ ] Related issue linked
```

GitHub automatically uses this template when creating a PR.

For GitLab, you can configure a merge request description template in the repository's supported template structure.

---

# 12. Automated CI Checks

A professional team should not depend entirely on manual testing.

Whenever someone creates or updates a PR, automated checks should run.

Our CI pipeline will perform:

1. Dependency installation.
2. Unit testing.
3. Linting.
4. Application build.
5. Optional security scanning.

### Example GitHub Actions Workflow

Create:

```text
.github/workflows/ci.yml
```

Add:

```yaml
name: Expense Tracker CI

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install Dependencies
        run: npm ci

      - name: Run Tests
        run: npm test

      - name: Run Lint
        run: npm run lint

      - name: Build Application
        run: npm run build
```

This is a simplified single-package example.

For a monorepo with separate frontend and backend packages, configure the appropriate working directories or workspace commands.

**Production note:** Check the current versions of third-party Actions and consider pinning them to verified full commit SHAs.

### Expected Result

```text
Expense Tracker CI

Checkout Repository       SUCCESS
Setup Node.js             SUCCESS
Install Dependencies      SUCCESS
Run Tests                 SUCCESS
Run Lint                  SUCCESS
Build Application         SUCCESS

Pipeline Status: PASSED
```

If a required check fails, the PR should not be merged.

---

# 13. Code Review Process

After CI succeeds, the reviewer examines the code.

The purpose of code review is to identify problems before merging changes.

### What Should a Reviewer Check?

| Category | What to Check |
|---|---|
| Functionality | Does the feature work correctly? |
| Code Quality | Is the code readable and maintainable? |
| Security | Are there vulnerabilities? |
| Performance | Are queries and operations efficient? |
| Error Handling | Are errors handled properly? |
| Testing | Are important cases covered? |
| Documentation | Is documentation updated? |
| Compatibility | Could existing features break? |

### Example Review Comment

Suppose a developer writes:

```javascript
app.post("/expenses", async (req, res) => {
  const expense = await Expense.create(req.body);

  res.json(expense);
});
```

A reviewer may identify several concerns:

- No authentication check.
- No request validation.
- No explicit ownership association.
- No error handling.
- Client-controlled data is passed directly to the database.

A better implementation could be:

```javascript
app.post("/expenses", authenticateUser, async (req, res, next) => {
  try {
    const { amount, category, description, date } = req.body;

    if (
      typeof amount !== "number" ||
      !Number.isFinite(amount) ||
      amount <= 0
    ) {
      return res.status(400).json({
        message: "A valid positive amount is required"
      });
    }

    const expense = await Expense.create({
      amount,
      category,
      description,
      date,
      userId: req.user.id
    });

    return res.status(201).json(expense);
  } catch (error) {
    next(error);
  }
});
```

Assumptions:

- `authenticateUser` is implemented.
- `req.user.id` is populated by authentication middleware.
- Centralized error handling is configured.
- Production validation also checks category, description, and date using an appropriate validation schema.

This example illustrates why code review matters.

### Review Outcomes

On GitHub, reviewers can generally:

- Comment.
- Approve.
- Request Changes.

On GitLab, reviewers can provide discussions and approvals according to project configuration.

---

# 14. Resolve Review Feedback

Suppose the reviewer requests changes.

You do not need to create a new PR.

You simply update your existing feature branch.

### Step 1: Update Code

Modify the requested files.

### Step 2: Review Changes

```bash
git status
```

```bash
git diff
```

### Step 3: Commit Changes

```bash
git add .
```

```bash
git commit -m "fix(expense): address pull request feedback"
```

### Step 4: Push Changes

```bash
git push origin feature/add-expense
```

Your existing PR automatically receives the new commit.

### Step 5: Request Another Review

The reviewer checks the updated changes.

Once all required feedback and checks are complete, the PR can be approved.

---

# 15. Merge Feature Branch into Main

After approval, merge the PR.

Common merge strategies include:

### 1. Merge Commit

Creates a merge commit and preserves the branch structure.

```bash
git merge --no-ff feature/add-expense
```

### 2. Squash and Merge

Combines the feature branch commits into one commit on the target branch.

Useful when a feature branch contains many small development commits.

### 3. Rebase and Merge

Replays feature commits onto the target branch, creating a linear history without a merge commit.

The exact behavior and availability of merge options depend on the hosting platform and repository settings.

### Recommended Practice

For our example, we can use:

**Squash and Merge**

This keeps the main branch history relatively clean.

Example:

Before:

```text
main
 |
 A
 |
 B

feature/add-expense
 |
 C
 |
 D
 |
 E
```

After squash merge:

```text
main
 |
 A
 |
 B
 |
 F
```

Here, `F` represents the combined changes from the feature branch.

---

# 16. Synchronize Your Local Repository

After the PR is merged, update your local main branch.

```bash
git switch main
```

Fetch remote changes:

```bash
git fetch origin
```

Update local main:

```bash
git pull --ff-only origin main
```

Verify the history:

```bash
git log --oneline --graph --all
```

Delete the local feature branch after confirming it is merged:

```bash
git branch -d feature/add-expense
```

The remote feature branch can also be deleted after merging.

```bash
git push origin --delete feature/add-expense
```

This keeps the repository clean.

---

# 17. Keep Your Feature Branch Updated

Sometimes another developer merges changes into `main` while you are still working on your feature.

For example:

```text
main
 |
 A
 |
 B
 |
 C

feature/add-expense
 |
 A
 |
 B
 |
 D
```

Your feature branch does not contain commit `C`.

You should synchronize it before merging.

### Option 1: Rebase

```bash
git fetch origin
```

```bash
git switch feature/add-expense
```

```bash
git rebase origin/main
```

This replays your feature commits on top of the latest main branch.

### Option 2: Merge

```bash
git fetch origin
```

```bash
git switch feature/add-expense
```

```bash
git merge origin/main
```

This merges the latest main branch into your feature branch.

### Which Should You Use?

| Rebase | Merge |
|---|---|
| Creates a linear history | Preserves merge history |
| Rewrites feature commits | Does not rewrite existing commits |
| Useful for local feature branches | Useful when preserving integration history |
| Requires caution with shared branches | Often safer for shared branches |

Never casually rebase a branch that other developers are actively using.

---

# 18. Handle Merge Conflicts Professionally

Suppose two developers modify the same line in:

```text
README.md
```

Developer A:

```text
Expense Tracker - Next.js Application
```

Developer B:

```text
Expense Tracker - Full Stack Application
```

Git cannot automatically decide which version should be retained.

This creates a merge conflict.

### Step 1: Identify the Conflict

```bash
git status
```

### Step 2: Open the Conflicting File

You may see:

```text
<<<<<<< HEAD
Expense Tracker - Next.js Application
=======
Expense Tracker - Full Stack Application
>>>>>>> feature/update-readme
```

### Step 3: Resolve the Conflict

Choose the correct final content:

```text
Expense Tracker - Full Stack Application
```

Remove all conflict markers.

### Step 4: Stage the Resolved File

```bash
git add README.md
```

### Step 5: Complete the Merge

For an ordinary merge:

```bash
git merge --continue
```

Or commit the resolution if Git has not already prepared the merge commit:

```bash
git commit
```

For a rebase conflict:

```bash
git rebase --continue
```

### Important Commands

| Command | Purpose |
|---|---|
| `git status` | Check conflict status |
| `git diff` | Inspect conflict changes |
| `git diff --ours` | Inspect our version |
| `git diff --theirs` | Inspect incoming version |
| `git merge --abort` | Abort an active merge |
| `git rebase --abort` | Abort an active rebase |
| `git mergetool` | Open configured merge tool |

Always test your application after resolving conflicts.

---

# 19. Implement Bug Fixes Using the Same Workflow

Suppose QA discovers a bug:

**Problem:** Expense totals are incorrect when a user filters by category.

Create an issue:

```text
Issue #105

Title:
Fix incorrect category expense totals

Description:
Expense totals are incorrect when filtering
by category.

Expected:
Only matching expenses should contribute
to the displayed total.
```

Create a bug-fix branch:

```bash
git switch main
```

```bash
git pull --ff-only origin main
```

```bash
git switch -c bugfix/category-expense-total
```

Implement the fix.

Run tests:

```bash
npm test
```

Commit:

```bash
git add .
```

```bash
git commit -m "fix(expense): correct category total calculation"
```

Push:

```bash
git push -u origin bugfix/category-expense-total
```

Create a PR and reference the issue:

```text
Fixes #105
```

Once the PR is merged into the default branch in a supported GitHub workflow, GitHub can automatically close the linked issue.

This connects issue tracking with development.

---

# 20. Configure CODEOWNERS

In a larger team, you may want specific people to review particular files.

GitHub supports a `CODEOWNERS` file.

Create:

```text
.github/CODEOWNERS
```

Example:

```text
# Default code owners
* @company/maintainers

# Frontend
/frontend/ @company/frontend-team

# Backend
/backend/ @company/backend-team

# CI/CD
/.github/workflows/ @company/devops-team

# Security documentation
/SECURITY.md @company/security-team
```

### What Does This Do?

When a PR changes files in a particular directory, GitHub can automatically request review from the corresponding code owners.

For example:

If someone modifies:

```text
backend/src/controllers/expense.controller.js
```

GitHub can request a review from:

```text
@company/backend-team
```

**Important:** CODEOWNERS helps route reviews. It does not independently enforce access restrictions. Required code-owner approvals must also be configured in repository rules where supported.

GitLab has corresponding code ownership and approval capabilities, depending on project configuration.

---

# 21. Implement Security Checks

A professional repository should include automated security checks.

Important categories:

| Security Check | Purpose |
|---|---|
| Secret Detection | Detect accidentally committed credentials |
| SAST | Analyze source code for security problems |
| DAST | Test a running application |
| Dependency Scanning | Identify vulnerable dependencies |
| Container Scanning | Detect vulnerable container components |
| IaC Scanning | Analyze infrastructure configuration |

### Example: Dependency Audit

For a Node.js project:

```bash
npm audit
```

To attempt compatible automatic fixes:

```bash
npm audit fix
```

Review changes carefully and run tests afterward.

### Example GitHub Actions Security Workflow

Create:

```text
.github/workflows/security.yml
```

Example:

```yaml
name: Security Checks

on:
  pull_request:
    branches:
      - main

  push:
    branches:
      - main

permissions:
  contents: read

jobs:
  dependency-audit:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install Dependencies
        run: npm ci

      - name: Run Dependency Audit
        run: npm audit
```

For a professional project, you may also integrate CodeQL, secret scanning, and dependency review.

The availability of specific security features can depend on platform configuration and subscription.

---

# 22. Manage Application Secrets

Our Expense Tracker may require:

```text
MONGODB_URI
JWT_SECRET
SMTP_PASSWORD
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
```

Never commit these values to Git.

### Local Development

Create:

```text
.env
```

Example:

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/expense_tracker
JWT_SECRET=local-development-secret
```

Add `.env` to `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

Create a safe example file:

```text
.env.example
```

```env
PORT=
MONGODB_URI=
JWT_SECRET=
```

### Production

Store secrets in:

- GitHub Secrets.
- GitLab CI/CD Variables.
- AWS Secrets Manager.
- Azure Key Vault.
- Google Secret Manager.
- HashiCorp Vault.

Do not expose server-side secrets through frontend environment variables.

For Next.js, variables beginning with:

```text
NEXT_PUBLIC_
```

are intended for browser-side exposure and must not contain private credentials.

---

# 23. Create a Release

After features have been merged and tested, we can create a release.

Suppose the current version is:

```text
1.0.0
```

We added a backward-compatible feature.

According to Semantic Versioning, the next version is:

```text
1.1.0
```

### Step 1: Create an Annotated Tag

```bash
git switch main
```

```bash
git pull --ff-only origin main
```

```bash
git tag -a v1.1.0 -m "Release version 1.1.0"
```

### Step 2: Push the Tag

```bash
git push origin v1.1.0
```

### Step 3: Verify the Tag

```bash
git tag
```

```bash
git show v1.1.0
```

### Semantic Versioning Reminder

| Version Change | Meaning |
|---|---|
| `1.0.0` → `1.0.1` | Bug fix |
| `1.0.0` → `1.1.0` | New backward-compatible feature |
| `1.0.0` → `2.0.0` | Breaking change |

### Release Notes

A professional release should include:

- Version number.
- New features.
- Bug fixes.
- Breaking changes.
- Known issues.
- Upgrade instructions.

GitHub Releases and GitLab Releases provide interfaces for publishing release information.

---

# 24. Production Deployment Workflow

After a successful merge into `main`, our production deployment pipeline can run.

```text
             Feature PR Merged
                    |
                    v
                 Main Branch
                    |
                    v
               CI Pipeline
                    |
           ----------+----------
           |         |          |
           v         v          v
         Tests     Lint       Security
           |         |          |
           ----------+----------
                    |
                    v
                  Build
                    |
                    v
                Deployment
                    |
                    v
                Production
                    |
                    v
                 Monitor
```

### Recommended Deployment Strategy

For an Expense Tracker application:

1. Run tests.
2. Run lint.
3. Run security checks.
4. Build the frontend and backend.
5. Deploy to staging.
6. Run smoke tests.
7. Obtain approval if required.
8. Deploy to production.
9. Verify application health.

### What Are Smoke Tests?

Smoke tests are basic tests that verify whether the deployed application is functioning.

For example:

```bash
curl --fail https://example.com/health
```

If the endpoint returns an appropriate successful HTTP response, the basic health check passes.

A production deployment should also have a rollback strategy.

---

# 25. What Happens When a Production Bug Occurs?

Imagine a critical production issue:

Users cannot log in.

You should not make random changes directly to production code.

Follow a controlled hotfix workflow.

### Step 1: Create an Issue

```text
Issue #150

Title:
Critical login failure in production

Priority:
Critical
```

### Step 2: Create a Hotfix Branch

```bash
git switch main
```

```bash
git pull --ff-only origin main
```

```bash
git switch -c hotfix/login-failure
```

### Step 3: Implement the Fix

Modify the authentication code.

### Step 4: Test

```bash
npm test
```

### Step 5: Commit

```bash
git add .
```

```bash
git commit -m "fix(auth): resolve production login failure"
```

### Step 6: Push

```bash
git push -u origin hotfix/login-failure
```

### Step 7: Create an Emergency PR

Request expedited review and run all essential CI checks.

### Step 8: Merge and Deploy

After approval, merge into the production branch and deploy.

### Step 9: Verify

Check:

- Login functionality.
- Authentication logs.
- Error rates.
- Application health.
- Related API endpoints.

### Important

An emergency fix should still follow the minimum required security and quality controls.

Avoid bypassing all review and testing simply because the issue is urgent.

---

# 26. Git Commands Used in a Professional Workflow

Here is a consolidated command reference.

### Repository Setup

```bash
git init
git clone <repository-url>
git remote -v
git remote add origin <repository-url>
```

### Branch Management

```bash
git branch
git branch -a
git switch main
git switch -c feature/add-expense
git branch -d feature/add-expense
```

### Daily Development

```bash
git status
git diff
git diff --staged
git add .
git commit -m "feat(expense): add expense API"
```

### Remote Synchronization

```bash
git fetch origin
git pull --ff-only origin main
git push -u origin feature/add-expense
```

### Branch Integration

```bash
git merge main
git rebase main
git merge --abort
git rebase --abort
```

### History Inspection

```bash
git log --oneline
git log --oneline --graph --all
git show
git reflog
```

### Conflict Resolution

```bash
git status
git diff
git add .
git merge --continue
git rebase --continue
```

### Release Management

```bash
git tag
git tag -a v1.1.0 -m "Release version 1.1.0"
git push origin v1.1.0
```

### Repository Maintenance

```bash
git fetch --prune
git branch --merged main
git count-objects -vH
git gc
```

---

# 27. Complete Professional Workflow – Real-World Example

Let's simulate a complete feature development cycle.

### Requirement

The product owner requests:

```text
Feature: Monthly Expense Report

Users should be able to see:
- Total monthly expenses.
- Category-wise expenses.
- Monthly comparison.
- Expense trends.
```

### Complete Development Process

| Step | Activity | Responsible Person |
|---|---|---|
| 1 | Create feature issue | Product Owner |
| 2 | Analyze requirements | Tech Lead |
| 3 | Create feature branch | Developer |
| 4 | Implement frontend | Frontend Developer |
| 5 | Implement API | Backend Developer |
| 6 | Write test cases | Developers / QA |
| 7 | Commit changes | Developers |
| 8 | Push feature branch | Developers |
| 9 | Create PR/MR | Developer |
| 10 | Run CI pipeline | Automation |
| 11 | Review code | Tech Lead |
| 12 | Resolve feedback | Developer |
| 13 | Approve PR/MR | Reviewer |
| 14 | Merge into main | Authorized Maintainer |
| 15 | Deploy to staging | DevOps |
| 16 | Perform smoke tests | QA |
| 17 | Deploy to production | DevOps / Automation |
| 18 | Monitor application | Team |
| 19 | Create release | Maintainer |

This is how Git fits into the complete software development lifecycle.

---

# 28. Common Professional Mistakes

Avoid these mistakes:

| Mistake | Better Practice |
|---|---|
| Directly pushing to main | Use feature branches and PRs |
| Writing huge commits | Make small, focused commits |
| Using unclear commit messages | Follow Conventional Commits |
| Keeping branches alive for months | Use short-lived branches |
| Ignoring CI failures | Fix failures before merging |
| Merging without review | Require appropriate reviews |
| Committing `.env` files | Use secure secret storage |
| Force-pushing shared branches | Coordinate and avoid rewriting shared history |
| Ignoring merge conflicts | Resolve and test carefully |
| Deleting release tags casually | Treat published release tags as immutable |
| Deploying without testing | Require successful CI and deployment checks |
| Giving everyone admin access | Follow least privilege |
| Not documenting changes | Maintain README and technical documentation |
| Ignoring production monitoring | Monitor health and errors after deployment |

---

# 29. GitHub vs GitLab in a Professional Company

Both platforms support professional development workflows.

| Feature | GitHub | GitLab |
|---|---|---|
| Repository hosting | Yes | Yes |
| Branch management | Yes | Yes |
| Code review | Pull Requests | Merge Requests |
| Issue tracking | Yes | Yes |
| Project management | Yes | Yes |
| CI/CD | GitHub Actions | GitLab CI/CD |
| Container registry | GitHub Container Registry | GitLab Container Registry |
| Security scanning | Yes | Yes |
| Release management | Yes | Yes |
| Self-managed option | GitHub Enterprise Server | GitLab Self-Managed |

### Which Should You Learn?

Learn both conceptually.

The underlying Git commands remain the same.

For example:

```bash
git add .
git commit -m "feat: add expense report"
git push origin feature/monthly-report
```

These commands work regardless of whether your remote repository is hosted on GitHub or GitLab.

The main differences are in their interfaces, collaboration workflows, permissions, and CI/CD configuration.

---

# 30. Practical Assignment

Now implement a complete professional workflow yourself.

## Project: Professional Expense Tracker Repository

### Task 1: Repository Setup

- Create a GitHub repository.
- Add a professional README.
- Configure `.gitignore`.
- Add `.gitattributes`.
- Create a suitable project structure.

### Task 2: Team Collaboration

Simulate three developers:

- Frontend Developer.
- Backend Developer.
- Tech Lead.

Create separate branches for their work.

### Task 3: Feature Development

Implement:

```text
feature/user-authentication
feature/add-expense
feature/monthly-report
```

### Task 4: Commit Standards

Use Conventional Commits.

Examples:

```text
feat(auth): add user registration
feat(expense): add expense creation
feat(report): add monthly report API
```

### Task 5: Pull Requests

Create a PR for each feature.

Include:

- Description.
- Implementation details.
- Testing details.
- Related issue.

### Task 6: Code Review

Review the changes.

Request changes for at least one PR and then update the branch.

### Task 7: Merge Conflicts

Simulate a merge conflict in `README.md`.

Resolve it and complete the merge.

### Task 8: CI/CD

Configure GitHub Actions to run:

- Tests.
- Lint.
- Build.

### Task 9: Security

Configure:

- Secret management.
- Dependency auditing.
- Branch protection.
- Code ownership where appropriate.

### Task 10: Release

Create:

```text
v1.0.0
```

Publish release notes.

### Task 11: Deployment

Configure deployment to staging and production.

Verify the deployed application.

---

# 31. Interview Questions

### Beginner

**1. What is a professional Git workflow?**

A professional Git workflow is a structured process for managing source code, collaborating with developers, reviewing changes, integrating code, and releasing software.

**2. Why do developers use feature branches?**

Feature branches isolate development work and allow changes to be reviewed before integration.

**3. What is a Pull Request?**

A Pull Request is a request to review and merge changes from one branch into another on GitHub.

**4. What is a Merge Request?**

A Merge Request is GitLab's equivalent of a Pull Request.

**5. Why should developers avoid directly pushing to main?**

Direct pushes bypass review and quality controls, increasing the risk of introducing broken or insecure code.

### Intermediate

**6. What is branch protection?**

Branch protection applies rules that restrict certain operations and can require reviews or successful CI checks before merging.

**7. What is a CODEOWNERS file?**

It defines code ownership and can automatically request reviews from designated people or teams.

**8. What is Continuous Integration?**

Continuous Integration is the practice of frequently integrating code changes and automatically validating them.

**9. What is the difference between merge and rebase?**

Merge integrates histories without rewriting existing commits. Rebase replays commits onto another base and creates new commit hashes.

**10. What is a merge conflict?**

A merge conflict occurs when Git cannot automatically reconcile competing changes.

**11. Why use Conventional Commits?**

They standardize commit messages and can support automated changelog generation and semantic versioning.

**12. What is Semantic Versioning?**

It is a versioning scheme using MAJOR.MINOR.PATCH.

### Advanced

**13. How do you safely update a feature branch?**

Fetch the latest remote changes and then merge or rebase the feature branch according to team policy.

**14. What is `--force-with-lease`?**

It performs a force push only if the remote reference still matches the expected state, helping avoid overwriting unexpected remote changes.

**15. Why should secrets not be committed to Git?**

Because Git history can preserve committed secrets even after the files are deleted.

**16. What is the purpose of a release tag?**

It identifies a specific commit as a release version.

**17. What is the difference between CI and CD?**

CI validates integrated changes. CD automates preparing releases or deploying them.

**18. What should happen when a production bug occurs?**

The team should investigate, create a controlled hotfix, test it, review it, deploy it, and verify the production system.

---

# 32. Phase 80 Revision Notes

| Topic | Key Concept |
|---|---|
| Repository | Central source code location |
| Branching | Isolates development work |
| Feature Branch | Short-lived branch for a feature |
| Branch Protection | Prevents unsafe changes |
| Conventional Commits | Standardized commit messages |
| Pull Request | Requests code integration on GitHub |
| Merge Request | Requests code integration on GitLab |
| Code Review | Reviews quality and correctness |
| CI | Automated integration validation |
| CD | Automated delivery/deployment |
| Merge | Combines branch histories |
| Rebase | Replays commits onto a new base |
| Merge Conflict | Requires manual reconciliation |
| CODEOWNERS | Defines code review ownership |
| Secrets Management | Protects credentials |
| Semantic Versioning | MAJOR.MINOR.PATCH |
| Git Tags | Identify specific releases |
| Hotfix | Urgent production correction |
| Deployment | Publishes application |
| Monitoring | Verifies application health |

---

# Phase 80 Completed

You have now completed six practical projects in the Git learning roadmap:

| Phase | Project | Status |
|---|---|---|
| 75 | Personal Git Repository | Covered |
| 76 | Team Collaboration | Covered |
| 77 | Open Source Contribution | Covered |
| 78 | GitHub Actions CI/CD | Covered |
| 79 | GitLab CI/CD | Covered |
| 80 | Complete Professional Git Workflow | Covered |

You have now studied Git from basic commands through advanced architecture, collaboration, security, GitHub, GitLab, and CI/CD.

**Next: Phase 81 – Git Performance Optimization**

We will explore repository performance, packfiles, object storage, garbage collection, maintenance, large repositories, and techniques for optimizing Git operations in professional projects.