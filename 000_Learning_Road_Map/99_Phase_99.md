# Phase 99: Complete End-to-End Git Workflow

**Level:** Advanced to Professional  
**Domain:** Git, GitHub, GitLab, Collaboration, CI/CD, Docker, Release Management, Production Deployment

## 1. Introduction

In this phase, we will combine everything you have learned throughout the Git, GitHub, and GitLab roadmap into one complete professional workflow.

Until now, we have studied Git concepts individually:

- Git fundamentals.
- Branching and merging.
- GitHub and GitLab.
- Pull Requests and Merge Requests.
- CI/CD.
- Git security.
- Release management.
- Production workflows.
- Troubleshooting.
- Repository management.

Now we will understand how these concepts work together in a real software development environment.

### Our Practical Project

We will use a realistic Expense Tracker application.

| Component | Technology |
|---|---|
| Frontend | Next.js + TypeScript |
| Backend | Node.js + Express |
| Database | MongoDB |
| Version Control | Git |
| Repository Hosting | GitHub |
| CI/CD | GitHub Actions |
| Containerization | Docker |
| Container Registry | GitHub Container Registry |
| Deployment | AWS / Render |
| Code Editor | VS Code |

### Complete Development Lifecycle

```text
             PROJECT PLANNING
                    |
                    v
             REPOSITORY SETUP
                    |
                    v
             TEAM CONFIGURATION
                    |
                    v
             LOCAL DEVELOPMENT
                    |
                    v
             FEATURE BRANCH
                    |
                    v
             CODE CHANGES
                    |
                    v
             COMMITS & PUSH
                    |
                    v
             PULL REQUEST
                    |
                    v
             CODE REVIEW
                    |
                    v
             AUTOMATED CI
                    |
                    v
             MERGE TO MAIN
                    |
                    v
             BUILD ARTIFACT
                    |
                    v
             STAGING DEPLOYMENT
                    |
                    v
             PRODUCTION RELEASE
                    |
                    v
             MONITORING
                    |
                    v
             MAINTENANCE
```

Let's understand every step.

---

# 2. Step 1: Create a GitHub Organization

In professional environments, repositories are often maintained under an organization rather than an individual developer's account.

Suppose our company is:

```text
Company: Tech Solutions
Organization: tech-solutions
```

Create a GitHub organization.

Official documentation:

[GitHub Organizations](https://docs.github.com/en/organizations?utm_source=chatgpt.com)

Inside the organization, create a repository:

```text
expense-tracker
```

Repository URL:

```text
https://github.com/tech-solutions/expense-tracker
```

### Configure Repository Settings

Recommended initial settings:

| Setting | Configuration |
|---|---|
| Repository Name | expense-tracker |
| Visibility | Private |
| Default Branch | main |
| README | Enabled |
| License | According to project requirements |
| `.gitignore` | Node |
| Branch Protection | Configure |
| Issues | Enabled |
| Pull Requests | Enabled |

**Why private?**

For a commercial application, source code should generally be accessible only to authorized team members unless the organization intentionally publishes it.

---

# 3. Step 2: Configure the Development Team

Suppose the project has five team members.

| Member | Role |
|---|---|
| Developer A | Frontend Developer |
| Developer B | Backend Developer |
| Developer C | Full-Stack Developer |
| Developer D | QA Engineer |
| Developer E | DevOps Engineer |

Create teams:

```text
tech-solutions
│
├── frontend-team
├── backend-team
├── qa-team
└── devops-team
```

Assign appropriate repository permissions.

Example:

| Team | Permission |
|---|---|
| Frontend | Write |
| Backend | Write |
| QA | Triage or Read |
| DevOps | Maintain |
| Engineering Lead | Admin, if required |

Follow the Principle of Least Privilege.

Do not give every developer administrative access.

---

# 4. Step 3: Create the Repository Structure

We will use a monorepo architecture.

```text
expense-tracker/
│
├── apps/
│   │
│   ├── frontend/
│   │   ├── app/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── public/
│   │   └── package.json
│   │
│   └── backend/
│       ├── controllers/
│       ├── routes/
│       ├── models/
│       ├── middleware/
│       ├── services/
│       └── package.json
│
├── packages/
│   └── shared/
│       ├── types/
│       └── utils/
│
├── database/
│   └── migrations/
│
├── docs/
│
├── tests/
│
├── .github/
│   ├── workflows/
│   │   ├── ci.yml
│   │   └── release.yml
│   │
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   │
│   ├── CODEOWNERS
│   └── PULL_REQUEST_TEMPLATE.md
│
├── .gitignore
├── .env.example
├── README.md
├── CONTRIBUTING.md
├── SECURITY.md
├── CHANGELOG.md
└── package.json
```

This structure separates frontend, backend, shared code, database-related files, and documentation.

---

# 5. Step 4: Clone the Repository

Install Git and configure your identity.

```bash
git config --global user.name "Your Name"

git config --global user.email "you@example.com"
```

Clone the repository:

```bash
git clone https://github.com/tech-solutions/expense-tracker.git
```

Navigate into it:

```bash
cd expense-tracker
```

Check:

```bash
git status
```

Expected output:

```text
On branch main

Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

### Understand What Happened

When you clone a repository, Git:

1. Downloads repository data.
2. Creates a local repository.
3. Checks out the default branch.
4. Configures the remote repository as `origin`.

Check the remote:

```bash
git remote -v
```

---

# 6. Step 5: Configure Project Files

## 6.1 `.gitignore`

Create:

```gitignore
# Dependencies
node_modules/

# Environment variables
.env
.env.*
!.env.example

# Next.js
.next/
out/

# Build output
dist/
build/

# Testing
coverage/

# Logs
*.log

# OS files
.DS_Store
Thumbs.db

# IDE
.idea/
```

Adjust editor-specific exclusions according to your team's requirements.

## 6.2 `.env.example`

```env
# Frontend
NEXT_PUBLIC_API_URL=

# Backend
PORT=5000
NODE_ENV=development

# MongoDB
MONGODB_URI=

# Authentication
JWT_SECRET=
```

Never commit actual production credentials.

## 6.3 Root `package.json`

For a simple npm-workspaces monorepo:

```json
{
  "name": "expense-tracker",
  "private": true,
  "workspaces": [
    "apps/frontend",
    "apps/backend",
    "packages/shared"
  ],
  "scripts": {
    "dev:frontend": "npm run dev --workspace=apps/frontend",
    "dev:backend": "npm run dev --workspace=apps/backend",
    "build:frontend": "npm run build --workspace=apps/frontend",
    "build:backend": "npm run build --workspace=apps/backend",
    "test:backend": "npm test --workspace=apps/backend",
    "lint:frontend": "npm run lint --workspace=apps/frontend"
  }
}
```

The workspace commands assume each package defines the corresponding scripts.

Install dependencies from the repository root:

```bash
npm install
```

Commit the package lock file.

---

# 7. Step 6: Establish Branching Strategy

For this project, we will use a simplified trunk-based workflow with short-lived feature branches.

Our primary branches:

```text
main
│
├── feature/user-authentication
├── feature/expense-filter
├── feature/excel-export
├── fix/login-validation
└── hotfix/payment-error
```

### Branch Responsibilities

| Branch | Purpose |
|---|---|
| `main` | Stable integration branch |
| `feature/*` | New functionality |
| `fix/*` | Non-emergency bug fixes |
| `hotfix/*` | Urgent production fixes |

We will not maintain a permanent development branch.

Developers create short-lived branches from the latest `main`, open PRs, and merge after validation.

### Why This Strategy?

- Less branch divergence.
- Smaller Pull Requests.
- Easier integration.
- Faster CI/CD.
- Suitable for frequent deployments.

If the project later requires scheduled stabilization or multiple maintained versions, release branches can be introduced.

---

# 8. Step 7: Create Your First Feature Branch

Suppose we receive this task:

**Issue #145: Add Expense Category Filter**

Issue description:

```text
Title:
Add Expense Category Filter

Requirements:

1. Display expense categories.
2. Allow category selection.
3. Filter expenses by category.
4. Allow clearing the filter.
5. Add automated tests.
```

Update your local main branch:

```bash
git switch main

git pull origin main
```

Create a feature branch:

```bash
git switch -c feature/145-expense-category-filter
```

Verify:

```bash
git branch
```

Expected:

```text
* feature/145-expense-category-filter
  main
```

You are now working independently from `main`.

---

# 9. Step 8: Implement the Feature

Suppose you add the following frontend component.

`apps/frontend/components/ExpenseFilter.tsx`

```tsx
"use client";

interface ExpenseFilterProps {
  categories: string[];
  selectedCategory: string;
  onChange: (category: string) => void;
}

export default function ExpenseFilter({
  categories,
  selectedCategory,
  onChange
}: ExpenseFilterProps) {
  return (
    <select
      value={selectedCategory}
      onChange={(event) => onChange(event.target.value)}
    >
      <option value="">All Categories</option>

      {categories.map((category) => (
        <option key={category} value={category}>
          {category}
        </option>
      ))}
    </select>
  );
}
```

This component allows users to select a category.

You would also implement:

- Backend filtering logic.
- API integration.
- Error handling.
- Automated tests.

For example, your backend might expose:

```text
GET /api/expenses?category=Food
```

The API should also validate the category and enforce user authorization.

### Run Local Validation

From the repository root:

```bash
npm run lint:frontend
```

Run backend tests:

```bash
npm run test:backend
```

Build the frontend:

```bash
npm run build:frontend
```

Run the relevant commands for the packages you changed.

---

# 10. Step 9: Review Your Git Changes

Before committing, inspect the repository.

```bash
git status
```

Inspect unstaged changes:

```bash
git diff
```

Inspect staged changes:

```bash
git diff --cached
```

Check whitespace errors:

```bash
git diff --check
```

Check recent history:

```bash
git log --oneline -5
```

You should understand exactly what you are committing.

### Why Is This Important?

Suppose you accidentally modified:

```text
.env
package-lock.json
```

You may not want to include every modified file.

Git inspection helps catch these mistakes before they enter repository history.

---

# 11. Step 10: Create Professional Commits

Use Conventional Commits.

Example:

```bash
git add apps/frontend/components/ExpenseFilter.tsx

git commit -m "feat(expenses): add category filter component"
```

Commit backend functionality separately:

```bash
git add apps/backend/

git commit -m "feat(expenses): support category filtering in API"
```

Add tests:

```bash
git add tests/

git commit -m "test(expenses): add category filter tests"
```

### Why Multiple Commits?

Each commit represents a logical change.

This makes the history easier to inspect, review, and debug.

Check:

```bash
git log --oneline
```

Example:

```text
a1b2c3d test(expenses): add category filter tests
e4f5g6h feat(expenses): support category filtering in API
i7j8k9l feat(expenses): add category filter component
```

---

# 12. Step 11: Push Your Feature Branch

Push:

```bash
git push -u origin feature/145-expense-category-filter
```

The `-u` option establishes the upstream tracking relationship.

After the first push, you can usually use:

```bash
git push
```

Check tracking:

```bash
git branch -vv
```

Your branch should now be available on GitHub.

---

# 13. Step 12: Create a Pull Request

Open the GitHub repository.

Create a Pull Request:

```text
Base:
main

Compare:
feature/145-expense-category-filter
```

PR title:

```text
feat(expenses): add category filter
```

PR description:

```markdown
## Summary

Added category-based expense filtering.

## Changes

- Added ExpenseFilter component.
- Added backend category filtering.
- Integrated filter with expense API.
- Added automated tests.

## Testing

- Frontend lint passed.
- Backend tests passed.
- Frontend build passed.

## Related Issue

Closes #145
```

### Pull Request Workflow

```text
Feature Branch
      |
      v
Create Pull Request
      |
      v
Automated CI
      |
      v
Code Review
      |
      v
Review Comments
      |
      v
Developer Updates Code
      |
      v
CI Runs Again
      |
      v
Approval
      |
      v
Merge
```

---

# 14. Step 13: Configure Automated CI

A CI pipeline should validate every Pull Request.

Create:

```text
.github/workflows/ci.yml
```

Example for a Node.js workspace repository:

```yaml
name: CI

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
  frontend:
    name: Frontend Validation
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install Dependencies
        run: npm ci

      - name: Lint
        run: npm run lint:frontend

      - name: Build
        run: npm run build:frontend

  backend:
    name: Backend Validation
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install Dependencies
        run: npm ci

      - name: Test
        run: npm run test:backend

      - name: Build
        run: npm run build:backend
```

This example assumes:

- The root `package-lock.json` exists.
- All workspace dependencies are represented in that lock file.
- Each workspace defines the required scripts.
- The backend has a build script.

If the backend is plain JavaScript and has no build step, adjust the workflow accordingly.

### What Happens?

When a developer opens a PR:

```text
Pull Request
     |
     v
GitHub Actions
     |
     +--------------------+
     |                    |
     v                    v
Frontend Job         Backend Job
     |                    |
     v                    v
Lint + Build         Test + Build
     |                    |
     +----------+---------+
                |
                v
          Final Result
                |
         +------+------+
         |             |
         v             v
       Passed        Failed
         |             |
         v             v
    Ready for      Fix Errors
      Review
```

Configure required status checks in the repository's branch protection rules or ruleset.

**Security note:** In production, review and pin third-party Actions to verified commit SHAs according to your organization's security policy.

---

# 15. Step 14: Perform Code Review

A reviewer should evaluate the implementation.

### Frontend Review

- Is the component reusable?
- Are TypeScript types correct?
- Is the UI accessible?
- Are loading and error states handled?
- Does the filter work on mobile screens?

### Backend Review

- Is input validated?
- Is authentication enforced?
- Is authorization correct?
- Is the database query efficient?
- Are API errors handled correctly?

### Testing Review

- Does the test cover normal behavior?
- Are empty results handled?
- Are invalid inputs tested?
- Are regression tests included?

### Security Review

- Are there hardcoded secrets?
- Is user data properly protected?
- Can users access another user's expenses?
- Are dependencies safe?

After review, the developer may need to make additional changes.

Push new commits:

```bash
git add .

git commit -m "fix(expenses): handle empty category results"

git push
```

The existing PR updates automatically.

---

# 16. Step 15: Merge the Pull Request

Once:

- Required reviews are approved.
- CI checks pass.
- All requested changes are resolved.

Merge the PR.

For this project, we will use **Squash Merge**.

Why?

We want a clean `main` history with one logical commit per PR.

Example:

```text
Before Squash:

Add filter component
Fix filter UI
Update API
Add tests
Fix empty state

After Squash:

feat(expenses): add category filter
```

You can merge using GitHub's interface or GitHub CLI:

```bash
gh pr merge 145 --squash
```

After merging, delete the feature branch.

```bash
git push origin --delete feature/145-expense-category-filter
```

Update local main:

```bash
git switch main

git pull origin main
```

Your local repository now contains the merged feature.

---

# 17. Step 16: Configure Production CI/CD

CI validates changes. CD handles the delivery and deployment process.

We will create a simplified release workflow.

### Production Deployment Architecture

```text
             Merge to Main
                   |
                   v
             CI Validation
                   |
                   v
             Build Docker Images
                   |
                   v
             Push to Registry
                   |
                   v
             Deploy to Staging
                   |
                   v
             Smoke Tests
                   |
                   v
             Production Approval
                   |
                   v
             Deploy to Production
                   |
                   v
             Health Monitoring
```

For production, we will use Docker images.

### Backend Dockerfile

`apps/backend/Dockerfile`

```dockerfile
FROM node:22-alpine AS base

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY . .

ENV NODE_ENV=production

EXPOSE 5000

CMD ["npm", "start"]
```

This is a simplified example.

For a production application, use a lock-file-aware build process, a suitable multi-stage build if compilation is needed, a non-root runtime user, and a health-check strategy appropriate to your hosting platform.

### Frontend Dockerfile

`apps/frontend/Dockerfile`

```dockerfile
FROM node:22-alpine AS build

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

FROM node:22-alpine AS production

WORKDIR /app

ENV NODE_ENV=production

COPY --from=build /app/.next ./.next
COPY --from=build /app/public ./public
COPY --from=build /app/package*.json ./

RUN npm ci --omit=dev

EXPOSE 3000

CMD ["npm", "start"]
```

This example assumes a standard Next.js build with the required runtime dependencies available in the production installation. If you use Next.js standalone output, a different and often smaller runtime image can be used.

### Important Docker Concept

The application should be built into an artifact that can be deployed consistently.

For example:

```text
expense-frontend:commit-a1b2c3d

expense-backend:commit-a1b2c3d
```

In production, deploy using immutable image digests where possible.

---

# 18. Step 17: Publish Docker Images

We will use GitHub Container Registry (GHCR).

A registry stores Docker images.

Example image names:

```text
ghcr.io/tech-solutions/expense-frontend

ghcr.io/tech-solutions/expense-backend
```

The release pipeline should:

1. Build images.
2. Run required image checks.
3. Publish images.
4. Record the image digests.
5. Deploy the same images to staging and production.

Official documentation:

[GitHub Container Registry Documentation](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry?utm_source=chatgpt.com)

### Example Docker Commands

Build backend:

```bash
docker build \
  -t ghcr.io/tech-solutions/expense-backend:1.0.0 \
  -f apps/backend/Dockerfile \
  apps/backend
```

Build frontend:

```bash
docker build \
  -t ghcr.io/tech-solutions/expense-frontend:1.0.0 \
  -f apps/frontend/Dockerfile \
  apps/frontend
```

Authenticate:

```bash
docker login ghcr.io
```

Push:

```bash
docker push ghcr.io/tech-solutions/expense-backend:1.0.0

docker push ghcr.io/tech-solutions/expense-frontend:1.0.0
```

For automated pipelines, prefer short-lived authentication through GitHub's workflow token and the minimum required package permissions rather than storing long-lived credentials unnecessarily.

---

# 19. Step 18: Deploy to Staging

Staging is a production-like environment used for final validation.

Example:

```text
Staging Frontend:
https://staging.example.com

Staging Backend:
https://api-staging.example.com
```

Deploy the same images that will later be promoted to production.

### Staging Validation Checklist

| Test | Purpose |
|---|---|
| Login | Verify authentication |
| Expense Creation | Verify data creation |
| Expense Filtering | Verify new functionality |
| Excel Export | Verify export |
| API Health | Verify backend availability |
| Database | Verify connectivity |
| Authorization | Verify user access restrictions |
| Performance | Check response times |
| Error Handling | Verify failure behavior |

### Smoke Test

A smoke test checks whether the deployed application is functioning at a basic level.

For example:

```bash
curl -f https://api-staging.example.com/health
```

Expected response:

```json
{
  "status": "ok"
}
```

A successful health endpoint does not replace functional tests, but it is useful for detecting basic deployment failures.

---

# 20. Step 19: Manage Database Migrations

Suppose you need to add a new field:

```json
{
  "category": "Food"
}
```

Your application is already running in production.

You must ensure that the database change does not break the existing application.

Use an expand-and-contract approach.

### Expand

Introduce the new field while keeping existing fields compatible.

### Migrate

Backfill existing documents if necessary.

### Switch

Update application code to use the new field.

### Contract

Remove the old field only after no supported application version depends on it.

**Important:** Do not automatically roll back database changes just because an application deployment is rolled back. Some database migrations are irreversible or unsafe to reverse. Plan database recovery separately.

---

# 21. Step 20: Create a Production Release

After staging validation, prepare the release.

Suppose the new version is:

```text
v1.1.0
```

Create an annotated Git tag on the approved release commit:

```bash
git switch main

git pull origin main

git tag -a v1.1.0 -m "Release v1.1.0"
```

Push:

```bash
git push origin v1.1.0
```

Create a GitHub Release with release notes.

Example:

```markdown
# Expense Tracker v1.1.0

## Added
- Expense category filtering.
- Excel export.

## Fixed
- Login validation issue.
- Incorrect expense totals.

## Improved
- Dashboard performance.
```

Treat the published release tag as immutable.

If the release needs correction, create a new version.

---

# 22. Step 21: Deploy to Production

Once production approval is received, promote the same validated images used in staging.

Example:

```text
Frontend:
ghcr.io/tech-solutions/expense-frontend

Backend:
ghcr.io/tech-solutions/expense-backend
```

Use the exact image digests recorded during the build.

Production configuration should be supplied separately through approved secret and configuration management.

### Production Deployment Checklist

- [ ] Correct release approved.
- [ ] Staging validation passed.
- [ ] Correct image digests selected.
- [ ] Production secrets available.
- [ ] Database migrations reviewed.
- [ ] Backup and recovery requirements checked.
- [ ] Deployment approval received.
- [ ] Health checks configured.
- [ ] Monitoring enabled.
- [ ] Rollback procedure available.

### Deployment Strategies

| Strategy | Description |
|---|---|
| Rolling | Gradually replace application instances |
| Blue-Green | Maintain two environments and switch traffic |
| Canary | Gradually expose a new version to selected traffic |
| Recreate | Stop the old version and start the new version |

Choose the strategy based on application architecture and infrastructure.

---

# 23. Step 22: Monitor Production

Deployment is not the end of the development lifecycle.

You must monitor the application.

Important metrics:

| Metric | What It Indicates |
|---|---|
| Error Rate | Frequency of failed requests |
| Response Time | API and page performance |
| CPU Usage | Processor consumption |
| Memory Usage | Memory consumption |
| Database Latency | Database performance |
| Availability | Whether the application is reachable |
| Deployment Failures | Problems during releases |

Tools can include:

- AWS CloudWatch.
- Prometheus.
- Grafana.
- Sentry.
- OpenTelemetry-based monitoring.
- Platform-specific application logs.

### Example Monitoring Workflow

```text
Production Deployment
        |
        v
Health Checks
        |
        v
Monitor Errors
        |
        v
Monitor Performance
        |
        v
Check User Functionality
        |
        v
Release Healthy?
       / \
      /   \
    Yes    No
     |      |
     v      v
 Continue  Investigate
 Monitoring   |
              v
          Rollback or
          Hotfix
```

---

# 24. Step 23: Production Rollback

Suppose:

```text
Current Release:
v1.1.0

Previous Release:
v1.0.0
```

After deploying `v1.1.0`, users experience an authentication failure.

### Application Rollback

Redeploy the previous known-good images.

Prefer exact image digests rather than relying only on mutable tags.

### Git History Rollback

If a bad change was merged into `main`, create a revert commit:

```bash
git revert <commit-hash>
```

Push the change through the normal review process.

### Important Difference

| Action | Purpose |
|---|---|
| Revert | Reverses source changes through a new commit |
| Deployment rollback | Restores a previous application artifact |
| Database recovery | Restores or repairs database state |

These are separate operations.

A deployment rollback does not automatically reverse database changes.

---

# 25. Step 24: Handle an Emergency Hotfix

Suppose a critical payment issue appears in production.

Create a hotfix branch:

```bash
git switch main

git pull origin main

git switch -c hotfix/payment-error
```

Fix the bug:

```bash
git add .

git commit -m "fix(payment): resolve production payment failure"
```

Push:

```bash
git push -u origin hotfix/payment-error
```

Create a PR.

For an emergency:

- Use expedited review.
- Run the essential safety checks.
- Validate the fix.
- Obtain the required emergency approval.
- Deploy the approved artifact.
- Monitor production.

Create the next patch release:

```bash
git tag -a v1.1.1 -m "Hotfix release v1.1.1"

git push origin v1.1.1
```

If your release strategy uses separate maintained branches, ensure the hotfix is incorporated into all relevant branches.

---

# 26. Step 25: Maintain the Repository

After completing a release, maintain the repository.

### Delete Merged Feature Branches

```bash
git branch -d feature/145-expense-category-filter
```

Delete remote branch:

```bash
git push origin --delete feature/145-expense-category-filter
```

### Prune Remote References

```bash
git fetch --prune
```

### Inspect Repository History

```bash
git log --oneline --graph --decorate --all
```

### Check Repository Status

```bash
git status
```

### Inspect Tags

```bash
git tag
```

### Review Dependencies

```bash
npm audit
```

Review reported vulnerabilities and choose compatible fixes.

### Review Access

Check:

- Organization members.
- Repository collaborators.
- Team permissions.
- Automation tokens.
- Deployment credentials.

Repository maintenance should be an ongoing activity rather than something performed only when problems occur.

---

# 27. Complete GitHub Workflow Summary

Here is the complete workflow in one diagram.

```text
              ORGANIZATION
                    |
                    v
              CREATE REPO
                    |
                    v
              TEAM ACCESS
                    |
                    v
              CLONE REPO
                    |
                    v
              LOCAL SETUP
                    |
                    v
              CREATE ISSUE
                    |
                    v
              FEATURE BRANCH
                    |
                    v
              IMPLEMENT CODE
                    |
                    v
              RUN LOCAL TESTS
                    |
                    v
              CREATE COMMITS
                    |
                    v
              PUSH BRANCH
                    |
                    v
              CREATE PR
                    |
                    v
              AUTOMATED CI
                    |
                    v
              CODE REVIEW
                    |
                    v
              APPROVAL
                    |
                    v
              SQUASH MERGE
                    |
                    v
              BUILD ARTIFACT
                    |
                    v
              PUSH TO REGISTRY
                    |
                    v
              DEPLOY STAGING
                    |
                    v
              STAGING VALIDATION
                    |
                    v
              RELEASE TAG
                    |
                    v
              PRODUCTION APPROVAL
                    |
                    v
              DEPLOY PRODUCTION
                    |
                    v
              MONITOR APPLICATION
                    |
                    v
              MAINTAIN REPOSITORY
```

---

# 28. GitLab Alternative Workflow

Everything we have learned can also be implemented using GitLab.

The equivalent terminology is:

| GitHub | GitLab |
|---|---|
| Organization | Top-level Group |
| Team | Group or Project Members |
| Repository | Project |
| Pull Request | Merge Request |
| GitHub Actions | GitLab CI/CD |
| Workflow | Pipeline |
| Job | Job |
| GitHub Runner | GitLab Runner |
| Branch Protection | Protected Branches |
| GitHub Packages | GitLab Package Registry |
| GitHub Container Registry | GitLab Container Registry |
| GitHub Release | GitLab Release |
| CODEOWNERS | Code Owners |

### Example GitLab Workflow

```text
GitLab Group
     |
     v
GitLab Project
     |
     v
Feature Branch
     |
     v
Merge Request
     |
     v
GitLab Pipeline
     |
     v
Review and Approval
     |
     v
Merge to Main
     |
     v
Build Container
     |
     v
GitLab Container Registry
     |
     v
Staging Deployment
     |
     v
Production Deployment
     |
     v
Monitoring
```

### Example GitLab CI/CD Configuration

`.gitlab-ci.yml`

```yaml
stages:
  - validate
  - test
  - build

frontend:
  stage: validate
  image: node:22
  script:
    - npm ci
    - npm run lint:frontend
    - npm run build:frontend

backend:
  stage: test
  image: node:22
  script:
    - npm ci
    - npm run test:backend
    - npm run build:backend
```

For actual deployment, add the appropriate artifact, registry, environment, and deployment jobs.

---

# 29. Common End-to-End Workflow Mistakes

| Mistake | Consequence | Better Approach |
|---|---|---|
| Direct push to main | Bypasses review | Use PR/MR |
| No branch naming standards | Confusing branch management | Define conventions |
| Large Pull Requests | Difficult reviews | Keep changes small |
| No automated testing | Bugs reach production | Require CI |
| Committing `.env` | Exposes secrets | Use secret management |
| No release tags | Poor version traceability | Use annotated tags |
| Different staging and production builds | Deployment inconsistencies | Promote the same artifact |
| Breaking database migrations | Application failures | Use backward-compatible migrations |
| No rollback plan | Longer outages | Preserve previous artifacts |
| Ignoring security alerts | Increased security risk | Monitor vulnerabilities |
| Never deleting old branches | Repository clutter | Clean merged branches |
| Excessive permissions | Security exposure | Follow least privilege |
| Unreviewed dependency upgrades | Compatibility problems | Validate dependency changes |
| No production monitoring | Problems remain undetected | Configure monitoring and alerts |

---

# 30. Professional Git Workflow Interview Questions

### Q1. Explain a complete professional Git workflow.

A typical workflow begins with an issue, followed by a feature branch, development, commits, pushing changes, opening a PR/MR, automated validation, code review, merging, release creation, deployment, and monitoring.

### Q2. Why do teams use feature branches?

They isolate changes and allow developers to work independently without directly modifying the main branch.

### Q3. What is the difference between CI and CD?

CI continuously validates integrated changes through automated builds and tests.

CD extends this process to delivery or deployment, depending on the team's implementation.

### Q4. What is the purpose of branch protection?

To prevent unsafe changes from entering important branches without required reviews and checks.

### Q5. Why use Squash Merge?

It combines a PR's commits into one commit on the target branch, creating a cleaner history.

### Q6. What is the purpose of an annotated release tag?

It provides a named reference to a specific commit, along with release metadata.

### Q7. What is the difference between staging and production?

Staging is used to validate changes in a production-like environment. Production serves actual users.

### Q8. What does build once, deploy many mean?

Build an artifact once, then promote that exact artifact across environments rather than rebuilding it separately for each environment.

### Q9. Why are immutable artifacts important?

They provide reliable deployment traceability and reduce differences between environments.

### Q10. What is a hotfix branch?

A branch created to resolve an urgent issue affecting a production application.

### Q11. What is a rollback?

Returning an application deployment to a previous known-good version.

### Q12. Why should you use `git revert` instead of `git reset` on shared production history?

Revert creates a new commit and preserves shared history, whereas reset can rewrite branch history.

### Q13. What is expand-and-contract migration?

A database migration strategy that introduces compatible changes first and removes obsolete structures only after the application has stopped depending on them.

### Q14. Why should database migrations be backward-compatible?

Because multiple application versions may run simultaneously during rolling deployments.

### Q15. What is the purpose of a container registry?

It stores and distributes container images used by deployment systems.

### Q16. What is the difference between Git and GitHub?

Git is a distributed version control system. GitHub is a platform that hosts Git repositories and provides collaboration and automation features.

### Q17. What is the difference between GitHub Actions and GitLab CI/CD?

Both provide pipeline automation, but they belong to different repository platforms and use different configuration systems.

### Q18. Why is production monitoring necessary?

It helps detect errors, performance problems, and availability issues after deployment.

### Q19. Why should repository permissions be reviewed?

To ensure that only authorized people and systems can access or modify sensitive code.

### Q20. What is the purpose of a release process?

To create a controlled, traceable, tested, and documented application version for distribution or deployment.

---

# 31. Final Practical Assessment

This assessment combines concepts from the entire Git roadmap.

Complete it using a test repository.

## Part A: Git Fundamentals

1. Initialize a repository.
2. Configure Git identity.
3. Create files and commit changes.
4. Inspect commit history.
5. Create and merge branches.
6. Resolve a merge conflict.
7. Practice reset, restore, and revert.
8. Recover a commit using reflog.

## Part B: GitHub

1. Create a GitHub repository.
2. Configure repository visibility.
3. Configure organization teams.
4. Create issues.
5. Create feature branches.
6. Open Pull Requests.
7. Review changes.
8. Configure branch protection.
9. Create releases and tags.
10. Configure CODEOWNERS.

## Part C: GitLab

1. Create a GitLab project.
2. Configure groups and permissions.
3. Create feature branches.
4. Open Merge Requests.
5. Configure protected branches.
6. Create `.gitlab-ci.yml`.
7. Configure GitLab Runner.
8. Create a pipeline.
9. Publish a release.
10. Configure container registry access.

## Part D: Advanced Git

1. Perform an interactive rebase.
2. Recover lost commits.
3. Use Git bisect.
4. Use Git blame.
5. Create Git worktrees.
6. Configure Git hooks.
7. Work with submodules.
8. Configure Git LFS.
9. Practice sparse checkout.
10. Inspect Git internals.

## Part E: Production Workflow

1. Create a professional repository.
2. Implement a feature.
3. Follow Conventional Commits.
4. Create a Pull Request.
5. Pass automated CI.
6. Complete code review.
7. Merge to main.
8. Build a Docker image.
9. Publish an image.
10. Deploy to staging.
11. Create a release tag.
12. Deploy to production.
13. Monitor application health.
14. Perform a simulated rollback.
15. Create a hotfix.

---

# 32. Final End-to-End Git Cheat Sheet

These are the commands you should be comfortable using in daily development.

### Repository Setup

```bash
git init

git clone <repository-url>

git status

git remote -v
```

### Branch Management

```bash
git branch

git switch main

git switch -c feature/my-feature

git branch -d feature/my-feature
```

### Development

```bash
git add .

git diff

git diff --cached

git commit -m "feat: add new feature"
```

### Remote Operations

```bash
git fetch origin

git pull origin main

git push -u origin feature/my-feature
```

### Merge and Rebase

```bash
git merge feature/my-feature

git rebase main

git merge --abort

git rebase --abort
```

### Undo and Recovery

```bash
git restore file.js

git restore --staged file.js

git reset --soft HEAD~1

git reset --mixed HEAD~1

git revert <commit-hash>

git reflog
```

### Advanced Operations

```bash
git stash

git stash pop

git cherry-pick <commit-hash>

git bisect start

git blame file.js

git worktree list
```

### Release Management

```bash
git tag

git tag -a v1.0.0 -m "Release v1.0.0"

git push origin v1.0.0
```

### Repository Maintenance

```bash
git fetch --prune

git gc

git maintenance run

git count-objects -vH

git fsck --full
```

---

# 33. Final Revision: Complete Git Ecosystem

| Area | What You Learned |
|---|---|
| Git Fundamentals | Version control, repositories, commits |
| Git Architecture | Objects, references, HEAD, index |
| Branching | Branches, merging, rebasing |
| Recovery | Reset, restore, revert, reflog |
| Advanced Git | Bisect, worktree, submodules, hooks |
| GitHub | Repositories, issues, PRs, Actions |
| GitLab | Groups, MRs, pipelines, runners |
| Collaboration | Reviews, approvals, team workflows |
| Security | Secrets, signing, permissions |
| CI/CD | Automated testing and deployment |
| Release Management | Tags, releases, Semantic Versioning |
| Production Workflow | Feature development to production |
| Troubleshooting | Debugging and recovering Git problems |
| Repository Management | Governance, documentation, maintenance |
| End-to-End Workflow | Complete professional development lifecycle |

## Phase 99 Completion

You have now studied the complete end-to-end Git workflow:

- Creating professional repositories.
- Configuring organizations and teams.
- Structuring projects.
- Establishing branching strategies.
- Developing features.
- Writing professional commits.
- Pushing changes.
- Creating Pull Requests.
- Performing code reviews.
- Configuring GitHub Actions.
- Building Docker images.
- Publishing container images.
- Deploying to staging.
- Managing database migrations.
- Creating production releases.
- Deploying to production.
- Monitoring applications.
- Handling rollbacks and hotfixes.
- Maintaining repositories.
- Understanding equivalent GitLab workflows.

**Phase 99: Complete End-to-End Git Workflow — Completed.**

---

## Next: Phase 100 – Final Assessment

The final phase will evaluate your knowledge across the entire Git, GitHub, and GitLab roadmap.

It will include:

1. Git fundamentals assessment.
2. Git command-line challenges.
3. Branching and merging problems.
4. Advanced Git scenarios.
5. GitHub practical questions.
6. GitLab practical questions.
7. CI/CD questions.
8. Production workflow scenarios.
9. Troubleshooting challenges.
10. A complete practical final project.

**Phase 100 will be the final phase of your Git learning roadmap.**