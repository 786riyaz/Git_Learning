# Phase 65: Git Workflow Strategies – Complete Learning Guide

## 1. Introduction

In previous phases, you learned Git commands and features such as:

- Branching and merging
- Rebase and cherry-pick
- GitHub Pull Requests
- GitLab Merge Requests
- Git Hooks
- Git Worktree
- Sparse Checkout
- Partial Clone

Now let's understand how development teams use these features together in real-world projects.

**A Git Workflow is a defined process that developers follow to manage code changes, branches, commits, code reviews, testing, and releases.**

Without a proper workflow, teams can experience:

- Conflicting code changes.
- Unstable production branches.
- Poor commit history.
- Difficult code reviews.
- Accidental production deployments.
- Problems coordinating multiple developers.

Different teams use different Git workflows depending on their project size, release frequency, and development process.

We will study seven important workflows.

---

# PART 1: CENTRALIZED WORKFLOW

## 2. What Is Centralized Workflow?

The Centralized Workflow is one of the simplest Git workflows.

All developers work with a single shared branch, usually:

```text
main
```

There are no separate long-lived feature branches.

Developers clone the repository, make changes, commit them, and push them to the shared branch.

### Architecture

```text
                 Remote Repository
                       |
                       |
                      main
                       |
          +------------+------------+
          |            |            |
       Dev A         Dev B         Dev C
          |            |            |
       Changes       Changes       Changes
          |            |            |
       Commit        Commit        Commit
          |            |            |
          +------------+------------+
                       |
                       |
                 Shared main
```

### Example

Suppose three developers are working on an Expense Tracker application.

- Developer A: Adds login functionality.
- Developer B: Adds expense functionality.
- Developer C: Adds dashboard functionality.

All developers push their changes to `main`.

### Commands

Clone the repository:

```bash
git clone https://github.com/company/expense-tracker.git

cd expense-tracker
```

Check the current branch:

```bash
git branch
```

Make changes and commit:

```bash
git add .

git commit -m "Add login functionality"
```

Before pushing, get the latest changes:

```bash
git pull --rebase origin main
```

Push changes:

```bash
git push origin main
```

### Advantages

- Simple to understand.
- Easy to implement.
- Minimal branch management.
- Suitable for small teams and simple projects.

### Disadvantages

- Developers can interfere with each other's work.
- Changes go directly into the shared branch.
- Code reviews are not naturally enforced.
- A mistake can affect the entire team.
- Not ideal for large teams.

### When Should You Use It?

Suitable for:

- Small personal projects.
- Very small development teams.
- Simple applications.
- Projects where developers coordinate closely.

**Professional recommendation:** For most collaborative production projects, use feature branches with code review rather than allowing everyone to push directly to `main`.

---

# PART 2: FEATURE BRANCH WORKFLOW

## 3. What Is Feature Branch Workflow?

Feature Branch Workflow is one of the most commonly used Git workflows.

Instead of allowing developers to work directly on `main`, each developer creates a separate branch for a particular feature or task.

Once development is complete, the branch is merged into `main` through a Pull Request or Merge Request.

### Architecture

```text
                    main
                      |
          +-----------+-----------+
          |           |           |
      feature-1   feature-2   feature-3
          |           |           |
       Login       Expenses     Dashboard
          |           |           |
          +-----------+-----------+
                      |
                 Pull Requests
                      |
                      |
                    main
```

### Example

Suppose you are developing an Expense Tracker.

Your team has three tasks:

| Developer | Task | Branch |
|---|---|---|
| Developer A | Login API | `feature/login-api` |
| Developer B | Expense API | `feature/expense-api` |
| Developer C | Dashboard UI | `feature/dashboard-ui` |

Each developer works independently.

### Step-by-Step Workflow

#### Step 1: Clone the repository

```bash
git clone https://github.com/company/expense-tracker.git

cd expense-tracker
```

#### Step 2: Get the latest main branch

```bash
git switch main

git pull origin main
```

#### Step 3: Create a feature branch

```bash
git switch -c feature/login-api
```

The command creates a new branch and switches to it.

#### Step 4: Develop the feature

For example, you create:

```text
src/
└── controllers/
    └── authController.js
```

#### Step 5: Stage and commit changes

```bash
git add .

git commit -m "feat: add login API"
```

#### Step 6: Push the feature branch

```bash
git push -u origin feature/login-api
```

The `-u` option sets the upstream tracking branch.

After that, you can generally use:

```bash
git push
```

#### Step 7: Create a Pull Request

Go to GitHub and create a Pull Request:

```text
feature/login-api → main
```

The team can now:

- Review the code.
- Discuss improvements.
- Request changes.
- Run automated tests.
- Approve the Pull Request.

#### Step 8: Merge the Pull Request

After approval and successful checks, merge the feature branch into `main`.

#### Step 9: Update your local main branch

```bash
git switch main

git pull origin main
```

#### Step 10: Delete the feature branch

Delete the local branch:

```bash
git branch -d feature/login-api
```

Delete the remote branch:

```bash
git push origin --delete feature/login-api
```

### Advantages

- Developers work independently.
- Features are isolated.
- Code reviews are possible.
- Changes can be tested before merging.
- The main branch can remain stable.

### Disadvantages

- Too many long-lived branches can become difficult to manage.
- Large feature branches can create merge conflicts.
- Integration problems may appear late if branches remain separate for too long.

### When Should You Use It?

Suitable for:

- Small and medium-sized development teams.
- Full-stack applications.
- SaaS applications.
- Projects using GitHub Pull Requests or GitLab Merge Requests.
- Teams that need code reviews before merging.

**Important:** Keep feature branches small and short-lived. Merge frequently to reduce integration problems.

---

# PART 3: GITFLOW WORKFLOW

## 4. What Is Gitflow?

Gitflow is a structured Git branching model designed around different branch types and release management.

It uses two important long-lived branches:

1. `main`
2. `develop`

It also defines temporary branches for:

- Features.
- Releases.
- Hotfixes.

Gitflow is particularly associated with projects that have planned release cycles and versioned releases.

### Gitflow Architecture

```text
                    main
                      |
                      |
                Release v1.0
                      |
                      |
                    develop
                      |
          +-----------+-----------+
          |           |           |
       feature-1   feature-2   feature-3
          |           |           |
          +-----------+-----------+
                      |
                    develop
                      |
                 release/1.0
                      |
                      |
                    main
                      |
                  Tag v1.0.0
```

Let's understand each branch.

## 4.1 Main Branch

```text
main
```

The `main` branch contains production-ready code.

It represents released versions of your application.

For example:

```text
v1.0.0
v1.1.0
v2.0.0
```

## 4.2 Develop Branch

```text
develop
```

The `develop` branch is the integration branch for upcoming development.

Completed features are merged into `develop`.

It represents the next planned release.

## 4.3 Feature Branch

Feature branches are created from `develop`.

Naming examples:

```text
feature/login
feature/payment
feature/dashboard
feature/user-profile
```

After completing a feature, merge it back into `develop`.

Example:

```bash
git switch develop

git pull origin develop

git switch -c feature/payment
```

After development:

```bash
git add .

git commit -m "feat: add payment integration"

git push -u origin feature/payment
```

Create a Pull Request:

```text
feature/payment → develop
```

After approval, merge it into `develop`.

## 4.4 Release Branch

A release branch is created when the team decides that the upcoming version is ready for release preparation.

Example:

```text
release/1.0.0
```

Create it:

```bash
git switch develop

git switch -c release/1.0.0
```

This branch is used for release-related work, such as:

- Final bug fixes.
- Version number updates.
- Release documentation.
- Final testing.
- Release preparation.

When the release is ready, merge it into `main` and `develop`.

Conceptually:

```text
release/1.0.0
       |
       +------> main
       |
       +------> develop
```

Then create a version tag:

```bash
git switch main

git tag -a v1.0.0 -m "Release version 1.0.0"

git push origin v1.0.0
```

## 4.5 Hotfix Branch

Suppose your production application has a critical bug.

You cannot wait until the next planned release.

Gitflow provides a Hotfix Branch.

Hotfix branches are created from `main`.

Example:

```bash
git switch main

git switch -c hotfix/login-security
```

Fix the production bug:

```bash
git add .

git commit -m "fix: resolve login security issue"
```

Once complete, merge the hotfix into:

- `main`
- `develop`

This ensures that the fix is available in production and future development.

Create a new release tag if appropriate:

```bash
git switch main

git tag -a v1.0.1 -m "Hotfix release 1.0.1"
```

### Gitflow Branch Summary

| Branch | Created From | Purpose |
|---|---|---|
| `main` | Initial branch | Production-ready code |
| `develop` | `main` | Upcoming development |
| `feature/*` | `develop` | New features |
| `release/*` | `develop` | Release preparation |
| `hotfix/*` | `main` | Urgent production fixes |

### Advantages

- Clearly defined branching strategy.
- Suitable for scheduled releases.
- Separate development and production code.
- Organized hotfix process.
- Supports versioned software releases.

### Disadvantages

- More complex than Feature Branch Workflow.
- Requires additional branch management.
- Long-lived branches can cause integration problems.
- Can slow down continuous delivery.
- May be excessive for applications that deploy continuously.

### When Should You Use Gitflow?

Suitable for:

- Desktop software.
- Mobile applications with scheduled releases.
- Enterprise software with formal release cycles.
- Products that maintain multiple supported versions.

---

# PART 4: GITHUB FLOW

## 5. What Is GitHub Flow?

GitHub Flow is a lightweight branching workflow centered around:

- A stable `main` branch.
- Short-lived feature branches.
- Pull Requests.
- Continuous integration and deployment.

Unlike Gitflow, GitHub Flow does not require a separate `develop` branch.

The basic principle is:

**Keep main deployable, make changes in short-lived branches, and merge them through Pull Requests.**

### Architecture

```text
                    main
                      |
                      |
                Create Branch
                      |
                      |
                 feature/login
                      |
                 Make Changes
                      |
                   Commit
                      |
                Push to GitHub
                      |
                Create Pull Request
                      |
                Code Review + Tests
                      |
                 Merge into main
                      |
                   Deploy
```

### Step-by-Step Example

Suppose you are developing a Next.js application.

You want to add a registration page.

#### Step 1: Update main

```bash
git switch main

git pull origin main
```

#### Step 2: Create a feature branch

```bash
git switch -c feature/registration-page
```

#### Step 3: Implement the feature

Create your page:

```text
app/
└── register/
    └── page.tsx
```

#### Step 4: Commit changes

```bash
git add .

git commit -m "feat: add registration page"
```

#### Step 5: Push your branch

```bash
git push -u origin feature/registration-page
```

#### Step 6: Open a Pull Request

Create:

```text
feature/registration-page → main
```

#### Step 7: Run tests and review code

Your team reviews the code and checks whether the implementation is correct.

#### Step 8: Merge into main

After successful review and tests, merge the Pull Request.

#### Step 9: Deploy

Your CI/CD pipeline can automatically deploy the application after the merge.

### Advantages

- Simple workflow.
- Minimal branch management.
- Encourages frequent integration.
- Works well with CI/CD.
- Supports continuous delivery.
- Easy to understand.

### Disadvantages

- Requires a reliable automated testing process.
- `main` must be protected.
- Teams need disciplined code reviews.
- Not designed around complex, scheduled release branching.

### When Should You Use GitHub Flow?

Suitable for:

- Web applications.
- SaaS products.
- Startups.
- Full-stack development teams.
- Applications deployed frequently.

---

# PART 5: GITLAB FLOW

## 6. What Is GitLab Flow?

GitLab Flow combines feature-based development with environment-oriented or release-oriented workflows.

It helps teams manage the movement of code from development to production.

Unlike GitHub Flow's simplest form, GitLab Flow provides additional patterns for projects that need separate deployment environments or release branches.

Two common approaches are:

1. Environment-based workflow.
2. Release-based workflow.

## 6.1 Environment-Based Workflow

Imagine your application has three environments:

- Development
- Staging
- Production

You can use branches to represent the deployment environments.

Conceptually:

```text
                 feature/login
                       |
                       |
                    main
                       |
                       |
                     staging
                       |
                       |
                    production
```

A possible workflow:

1. Developers create feature branches from `main`.
2. Completed changes are merged into `main`.
3. Changes are deployed to the development environment.
4. Once tested, changes are promoted to staging.
5. After acceptance testing, changes are promoted to production.

**Important:** These branch names and promotion mechanisms are a workflow choice, not a mandatory GitLab requirement. Many modern teams use one main branch and promote the same build artifact between environments instead.

## 6.2 Release-Based Workflow

Some projects maintain separate branches for supported releases.

Example:

```text
main
 |
 +---- release/1.0
 |
 +---- release/2.0
```

Suppose your company maintains versions 1.0 and 2.0 simultaneously.

A bug fix may need to be applied to both release lines.

This can be handled through cherry-picking or merging.

Example:

```bash
git switch release/1.0

git cherry-pick <commit-hash>
```

You can then apply the relevant fix to another supported release branch.

### Advantages

- Flexible release management.
- Supports environment-oriented workflows.
- Supports multiple maintained release versions.
- Integrates well with GitLab CI/CD.

### Disadvantages

- More complex than a simple feature branch workflow.
- Branch promotion needs clear rules.
- Multiple release branches require maintenance.
- Teams must prevent environments from receiving inconsistent code.

### When Should You Use GitLab Flow?

Suitable for:

- Enterprise applications.
- Projects with multiple environments.
- Software with multiple supported releases.
- Teams using GitLab CI/CD.

---

# PART 6: TRUNK-BASED DEVELOPMENT

## 7. What Is Trunk-Based Development?

Trunk-Based Development is a development approach in which developers integrate their changes into a shared main development branch, called the trunk.

In Git, the trunk is usually represented by:

```text
main
```

Developers integrate changes frequently rather than maintaining long-lived feature branches.

Small, short-lived branches may still be used, but they are merged quickly.

### Architecture

```text
                  main (Trunk)
                       |
             +---------+---------+
             |         |         |
          Commit A  Commit B  Commit C
             |         |         |
             +---------+---------+
                       |
                    main
```

The important idea is frequent integration.

### Example

Suppose you are developing an Expense Tracker.

Instead of creating a feature branch for an entire month, you break the work into smaller changes.

For example:

```text
Commit 1: Add expense model
Commit 2: Add expense validation
Commit 3: Add expense controller
Commit 4: Add expense API tests
```

These changes are integrated into `main` frequently.

### How Do Developers Work Safely?

Trunk-Based Development commonly uses:

**1. Small Commits**

Developers commit small, understandable changes.

**2. Automated Testing**

Every change is tested before or immediately after integration.

**3. Feature Flags**

Incomplete functionality can be merged but kept disabled for users.

**4. Short-Lived Branches**

If feature branches are used, they are merged quickly.

**5. Continuous Integration**

The shared branch is continuously built and tested.

### What Are Feature Flags?

Feature flags allow developers to control whether a feature is enabled without needing to change the deployed code.

Example:

```javascript
const features = {
  newDashboard: false
};

if (features.newDashboard) {
  showNewDashboard();
} else {
  showOldDashboard();
}
```

In a production application, feature flags are usually managed through configuration or a dedicated feature-flag service rather than hardcoded values.

### Advantages

- Frequent integration.
- Smaller merge conflicts.
- Faster feedback.
- Supports continuous delivery.
- Keeps the shared branch close to a releasable state.

### Disadvantages

- Requires strong automated testing.
- Requires good engineering discipline.
- Feature flags need proper management.
- Large incomplete changes must be carefully isolated.

### When Should You Use Trunk-Based Development?

Suitable for:

- Teams practicing continuous integration.
- SaaS applications.
- Large engineering teams.
- Teams deploying frequently.
- Organizations with mature automated testing.

---

# PART 7: COMPARISON OF ALL WORKFLOWS

## 8. Git Workflow Comparison

| Workflow | Main Branches | Complexity | Best Use Case |
|---|---|---|---|
| Centralized | `main` | Low | Small teams |
| Feature Branch | `main` + feature branches | Low–Medium | General team development |
| Gitflow | `main`, `develop`, feature, release, hotfix | High | Scheduled releases |
| GitHub Flow | `main` + short-lived branches | Low | Continuous deployment |
| GitLab Flow | `main` + environment/release branches as needed | Medium–High | Enterprise release management |
| Trunk-Based | `main`/trunk + short-lived branches | Medium | Continuous integration |

### Gitflow vs GitHub Flow

This is a particularly important comparison.

| Feature | Gitflow | GitHub Flow |
|---|---|---|
| Main branch | `main` | `main` |
| Develop branch | Required in classic Gitflow | Not required |
| Feature branches | Yes | Yes |
| Release branches | Yes | Not required |
| Hotfix branches | Yes | Usually handled through short-lived branches |
| Complexity | Higher | Lower |
| Release model | Planned releases | Frequent integration and deployment |
| Best for | Scheduled releases | Continuously delivered applications |

### Feature Branch Workflow vs Trunk-Based Development

| Feature Branch Workflow | Trunk-Based Development |
|---|---|
| Feature branches may live longer | Branches are short-lived |
| Features can be developed independently | Changes are integrated frequently |
| Pull Requests are commonly used | Direct integration or fast-reviewed PRs |
| Integration may happen later | Integration happens frequently |
| Suitable for general team development | Particularly useful for continuous integration |

---

# PART 8: WHICH WORKFLOW SHOULD YOU CHOOSE?

## 9. Practical Recommendations

Consider these scenarios.

| Project | Recommended Workflow | Reason |
|---|---|---|
| Personal portfolio | Centralized | Simple development |
| Small Node.js application | Feature Branch | Easy collaboration |
| Next.js SaaS application | GitHub Flow | Frequent deployments |
| Large enterprise software | GitLab Flow or Gitflow | Structured releases |
| Mobile application with scheduled releases | Gitflow | Versioned release management |
| High-frequency deployment platform | Trunk-Based Development | Frequent integration |
| Open-source project | Feature Branch | Pull Request-based collaboration |

These are recommendations, not strict rules. A team can adapt a workflow to its actual release and collaboration requirements.

---

# PART 9: REAL-WORLD FULL-STACK PROJECT WORKFLOW

## 10. Professional Workflow for an Expense Tracker

Let's combine what you have learned into a practical development scenario.

### Project Structure

```text
expense-tracker/
│
├── frontend/
│   └── Next.js
│
├── backend/
│   └── Node.js + Express
│
├── database/
│   └── MongoDB
│
└── README.md
```

Suppose a team has four developers.

| Developer | Responsibility |
|---|---|
| Developer A | Authentication |
| Developer B | Expense APIs |
| Developer C | Dashboard UI |
| Developer D | Reports and analytics |

### Step 1: Repository Setup

The team maintains:

```text
main
```

Everyone clones the repository:

```bash
git clone https://github.com/company/expense-tracker.git
```

### Step 2: Create Feature Branches

Developer A:

```bash
git switch -c feature/authentication
```

Developer B:

```bash
git switch -c feature/expense-api
```

Developer C:

```bash
git switch -c feature/dashboard
```

Developer D:

```bash
git switch -c feature/reports
```

### Step 3: Development

Each developer works independently.

They create commits:

```bash
git add .

git commit -m "feat: implement expense creation API"
```

### Step 4: Push Branches

```bash
git push -u origin feature/expense-api
```

### Step 5: Create Pull Requests

Each developer creates a Pull Request targeting:

```text
main
```

### Step 6: Automated Testing

GitHub Actions or GitLab CI/CD can run:

- ESLint.
- Unit tests.
- Integration tests.
- Build checks.
- Security checks.

### Step 7: Code Review

A reviewer checks:

- Code quality.
- Business logic.
- Security.
- Error handling.
- Performance.
- Test coverage.

### Step 8: Merge

After approval and successful checks, merge the Pull Request.

### Step 9: Deployment

After merging, CI/CD can deploy the application to the staging environment.

After successful testing, the team promotes the release to production.

### Step 10: Clean Up

```bash
git switch main

git pull origin main
```

Delete the local feature branch:

```bash
git branch -d feature/expense-api
```

This workflow gives the team a predictable development process.

---

# PART 10: IMPORTANT WORKFLOW BEST PRACTICES

## 11. Professional Git Workflow Rules

Regardless of which workflow you choose, follow these practices.

### 1. Keep Main Stable

The main branch should ideally contain code that meets your team's integration and release standards.

### 2. Use Meaningful Branch Names

Good examples:

```text
feature/user-authentication
feature/expense-filter
bugfix/login-validation
hotfix/payment-failure
release/2.0.0
```

Avoid:

```text
branch1
test
new
final
my-work
```

### 3. Make Small Commits

Good:

```bash
git commit -m "feat: add expense validation"
```

Avoid:

```bash
git commit -m "changes"
```

### 4. Pull Latest Changes Regularly

```bash
git fetch origin

git rebase origin/main
```

Run this from your feature branch when your team uses a rebase-based integration policy.

If your team prefers merge-based integration, merge the latest `main` into your feature branch instead.

### 5. Use Pull Requests

Avoid directly pushing unreviewed changes into protected production branches.

### 6. Automate Testing

Use GitHub Actions or GitLab CI/CD to automatically validate changes.

### 7. Protect Important Branches

Configure branch protection or equivalent repository rules for branches such as:

```text
main
develop
release/*
```

Depending on your platform and repository configuration, rules can require:

- Pull Requests.
- Minimum approvals.
- Successful CI checks.
- Resolved review conversations.
- Restricted direct pushes.

### 8. Avoid Long-Lived Feature Branches

Long-lived branches increase the risk of merge conflicts and integration problems.

### 9. Use Tags for Releases

Example:

```bash
git tag -a v1.0.0 -m "Release 1.0.0"

git push origin v1.0.0
```

### 10. Document Your Workflow

A project should explain:

- Branch naming conventions.
- Commit message conventions.
- Pull Request requirements.
- Testing requirements.
- Merge strategy.
- Release process.

---

# PART 11: INTERVIEW QUESTIONS

## 12. Important Interview Questions and Answers

### Q1. What is a Git Workflow?

A Git Workflow is a defined process for managing branches, commits, code reviews, merges, and releases in a software development project.

### Q2. What is Centralized Workflow?

It is a simple workflow in which all developers collaborate through a shared branch, usually `main`.

### Q3. What is Feature Branch Workflow?

It is a workflow in which developers create separate branches for individual features or tasks and merge them into the main branch through Pull Requests or Merge Requests.

### Q4. What is Gitflow?

Gitflow is a branching model that uses separate branches for production, development, features, releases, and hotfixes.

### Q5. What is the difference between `main` and `develop` in Gitflow?

- `main` contains production-ready releases.
- `develop` integrates features intended for the next release.

### Q6. What is a Hotfix Branch?

A Hotfix Branch is created to fix an urgent production issue without waiting for the next planned release.

### Q7. What is GitHub Flow?

GitHub Flow is a lightweight workflow that uses a stable main branch, short-lived feature branches, Pull Requests, and frequent integration.

### Q8. What is GitLab Flow?

GitLab Flow is a set of workflow patterns that combine feature-based development with environment-oriented or release-oriented branching.

### Q9. What is Trunk-Based Development?

It is a development approach in which developers integrate small changes into a shared main development branch frequently.

### Q10. What are Feature Flags?

Feature Flags allow teams to enable or disable functionality through configuration without necessarily deploying new code.

### Q11. What is the difference between Gitflow and GitHub Flow?

Gitflow uses separate development, release, and hotfix branches.

GitHub Flow uses a simpler model centered around `main` and short-lived feature branches.

### Q12. Which Git Workflow is best for a startup?

GitHub Flow or a lightweight Feature Branch Workflow is often a good choice because they are simple and support frequent deployment.

### Q13. Which workflow is suitable for applications with scheduled releases?

Gitflow can be suitable because it provides dedicated release and hotfix branches.

### Q14. Why should developers avoid long-lived feature branches?

Because they can drift significantly from the main branch, increasing merge conflicts and integration problems.

### Q15. What is the purpose of branch protection?

Branch protection helps enforce repository rules such as Pull Request reviews, successful CI checks, and restrictions on direct pushes.

---

# PART 12: KNOWLEDGE CHECK

## 13. Test Your Understanding

Try answering these questions without looking at the notes.

1. What is a Git Workflow?
2. How does Centralized Workflow work?
3. What is Feature Branch Workflow?
4. Why do developers create separate feature branches?
5. What are the two main long-lived branches in Gitflow?
6. What is the purpose of the `develop` branch?
7. From which branch is a feature branch created in Gitflow?
8. What is a Release Branch?
9. What is a Hotfix Branch?
10. What is the main difference between Gitflow and GitHub Flow?
11. Does GitHub Flow require a separate `develop` branch?
12. What is GitLab Flow?
13. What is Trunk-Based Development?
14. What are Feature Flags?
15. Why is frequent integration important?
16. Which workflow is suitable for scheduled software releases?
17. Which workflow is commonly used for continuous deployment?
18. Why should the main branch be protected?
19. What is the role of Pull Requests?
20. Which workflow would you choose for a Node.js + Next.js SaaS application, and why?

---

# 14. Final Revision Cheat Sheet

| Workflow | Key Idea |
|---|---|
| Centralized Workflow | Everyone works through one shared branch |
| Feature Branch Workflow | Separate branch for each feature |
| Gitflow | Separate branches for development, release, and hotfixes |
| GitHub Flow | Main branch + short-lived branches + Pull Requests |
| GitLab Flow | Feature development combined with environment/release management |
| Trunk-Based Development | Frequent integration into a shared trunk |

### Important Git Commands

```bash
# Create feature branch
git switch -c feature/login

# Push feature branch
git push -u origin feature/login

# Fetch latest remote changes
git fetch origin

# Rebase feature branch onto latest main
git rebase origin/main

# Merge feature branch locally
git switch main
git merge feature/login

# Delete local feature branch
git branch -d feature/login

# Delete remote feature branch
git push origin --delete feature/login

# Create release tag
git tag -a v1.0.0 -m "Release 1.0.0"

# Push tag
git push origin v1.0.0
```

---

## Phase 65 Completed: What You Learned

You now understand:

- Centralized Workflow.
- Feature Branch Workflow.
- Gitflow Workflow.
- GitHub Flow.
- GitLab Flow.
- Trunk-Based Development.
- Feature Flags.
- Branch naming conventions.
- Professional collaboration practices.
- How to select a workflow for a real-world project.

**Next Phase: Phase 66 – Semantic Versioning (SemVer)**

We will cover:

- What is software versioning?
- Major, Minor, and Patch versions.
- Understanding `1.0.0`.
- Breaking changes.
- Pre-release versions.
- Build metadata.
- Version ranges (`^`, `~`, `>=`).
- `package.json` versioning.
- Git tags and releases.
- Practical Node.js project versioning.