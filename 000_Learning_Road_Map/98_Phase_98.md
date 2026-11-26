# Phase 98: Professional Repository Management

**Level:** Advanced to Professional  
**Domain:** Git, GitHub, GitLab, Repository Architecture, Governance, Security, Maintenance

## 1. Introduction to Professional Repository Management

Repository management is the process of organizing, securing, maintaining, and governing source code repositories throughout their lifecycle.

In a professional software development environment, a repository is more than a place to store code.

It contains:

- Application source code.
- Project documentation.
- Configuration files.
- Automated tests.
- CI/CD workflows.
- Release history.
- Security policies.
- Contribution guidelines.
- Development standards.

A poorly managed repository can create problems such as:

- Difficult onboarding for new developers.
- Inconsistent coding standards.
- Accidental exposure of secrets.
- Unnecessary merge conflicts.
- Unclear ownership.
- Difficult releases.
- Poor code maintainability.
- Security vulnerabilities.

Professional repository management ensures that a repository remains secure, organized, understandable, and maintainable as a project grows.

### Repository Management Lifecycle

```text
        Repository Creation
                |
                v
       Repository Architecture
                |
                v
       Access & Permissions
                |
                v
       Development Standards
                |
                v
       Code Review & CI/CD
                |
                v
       Security & Compliance
                |
                v
       Release Management
                |
                v
       Repository Maintenance
                |
                v
       Archival / Retirement
```

---

# 2. Repository Architecture and Organization

The first responsibility is designing a proper repository structure.

Consider an Expense Tracker application built with:

- Next.js frontend.
- Node.js and Express backend.
- MongoDB database.
- GitHub for source control.
- GitHub Actions for CI/CD.

There are two common repository architectures.

## 2.1 Monorepo

A monorepo stores multiple applications or packages in one Git repository.

Example:

```text
expense-tracker/
│
├── apps/
│   │
│   ├── frontend/
│   │   ├── app/
│   │   ├── components/
│   │   ├── public/
│   │   └── package.json
│   │
│   └── backend/
│       ├── controllers/
│       ├── routes/
│       ├── models/
│       ├── middleware/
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
│   └── workflows/
│
├── .gitignore
├── .env.example
├── README.md
└── package.json
```

### Advantages

1. Frontend and backend changes can be coordinated in one commit.
2. Shared code can be maintained centrally.
3. Developers can review changes across applications together.
4. Dependency management can be centralized.
5. Cross-application refactoring becomes easier.

### Disadvantages

1. Repository size can grow significantly.
2. CI/CD configuration can become complex.
3. Access control is generally repository-wide.
4. Developers may need to understand a larger codebase.
5. Incorrect CI configuration can cause unnecessary builds.

### When Should You Use a Monorepo?

Use it when:

- Frontend and backend are closely related.
- Applications share code.
- One team manages multiple packages.
- Cross-project changes are frequent.

## 2.2 Polyrepo

A polyrepo architecture maintains separate repositories for different applications or services.

Example:

```text
GitHub Organization
│
├── expense-tracker-frontend
│
├── expense-tracker-backend
│
├── expense-tracker-mobile
│
├── expense-tracker-docs
│
└── shared-ui-library
```

### Advantages

- Independent application deployments.
- Separate repository permissions.
- Smaller individual repositories.
- Independent release cycles.
- Clear service ownership.

### Disadvantages

- Shared code management can be more difficult.
- Cross-repository changes require coordination.
- Dependency version synchronization becomes important.
- Developers may need to manage several repositories.

### Monorepo vs Polyrepo

| Feature | Monorepo | Polyrepo |
|---|---|---|
| Repository count | One main repository | Multiple repositories |
| Shared code | Easier to centralize | Requires packages or services |
| CI/CD | Can be complex | Usually independent |
| Permissions | Generally repository-wide | Per repository |
| Cross-project changes | Easier to coordinate | Requires coordination |
| Independent deployment | Supported with configuration | Natural separation |
| Best suited for | Related applications | Independent services |

**Important:** Neither architecture is universally better. Choose based on team structure, application boundaries, deployment requirements, and access-control needs.

---

# 3. Repository Naming Conventions

Professional organizations follow consistent repository naming conventions.

Examples:

```text
expense-tracker-frontend
expense-tracker-backend
expense-tracker-api
expense-tracker-mobile
expense-tracker-docs
```

Good repository names should be:

- Descriptive.
- Consistent.
- Easy to understand.
- Short enough to use comfortably.
- Appropriate for the organization's naming standards.

Avoid names such as:

```text
new-project
final-project
test123
my-code
project-final-final
```

### Example Naming Strategy

| Project | Repository Name |
|---|---|
| Frontend | `expense-tracker-frontend` |
| Backend | `expense-tracker-backend` |
| Mobile App | `expense-tracker-mobile` |
| Documentation | `expense-tracker-docs` |
| Shared Package | `expense-tracker-shared` |

---

# 4. Repository Documentation Standards

Documentation is one of the most important parts of professional repository management.

A developer joining your project should be able to understand how to install, configure, run, test, and contribute to the application.

## 4.1 README.md

The README is usually the first document developers see.

A professional README should contain:

1. Project overview.
2. Features.
3. Technology stack.
4. Prerequisites.
5. Installation instructions.
6. Environment configuration.
7. Development commands.
8. Testing instructions.
9. Deployment instructions.
10. Project structure.
11. Contribution guidelines.
12. License information.

### Example README

```markdown
# Expense Tracker

A full-stack expense management application.

## Features

- User authentication
- Expense management
- Category filtering
- Monthly reports
- Excel export

## Technology Stack

Frontend:
- Next.js
- TypeScript

Backend:
- Node.js
- Express.js

Database:
- MongoDB

## Prerequisites

- Node.js
- npm
- MongoDB

## Installation

Clone the repository:

git clone https://github.com/user/expense-tracker.git

Navigate into the project:

cd expense-tracker

Install dependencies:

npm install

## Environment Variables

Create a .env file using .env.example.

## Development

npm run dev

## Testing

npm test

## Build

npm run build
```

## 4.2 CONTRIBUTING.md

This document explains how developers should contribute to the repository.

Example:

```markdown
# Contributing Guidelines

## Branch Naming

feature/feature-name
fix/bug-name
hotfix/issue-name

## Commit Convention

Use Conventional Commits.

Examples:

feat(auth): add Google login
fix(expenses): fix total calculation
docs(readme): update setup guide

## Pull Request Rules

1. Create a feature branch.
2. Follow commit conventions.
3. Add relevant tests.
4. Update documentation.
5. Create a Pull Request.
6. Wait for required approvals.
7. Ensure CI checks pass.
```

## 4.3 CHANGELOG.md

A changelog records important changes between releases.

Example:

```markdown
# Changelog

## [1.2.0] - 2026-11-26

### Added
- Expense category filtering.
- Excel export functionality.

### Fixed
- Login validation issue.
- Incorrect monthly total.

### Changed
- Improved dashboard performance.

## [1.1.0] - 2026-11-10

### Added
- Monthly reports.
- Expense analytics.
```

A changelog helps developers understand what changed between versions.

## 4.4 SECURITY.md

This document explains how security vulnerabilities should be reported.

Example:

```markdown
# Security Policy

## Reporting a Vulnerability

Please do not report security vulnerabilities
through public issues.

Use the organization's approved private
security reporting process.

## Supported Versions

| Version | Supported |
|---------|-----------|
| 1.2.x   | Yes       |
| 1.1.x   | Yes       |
| 1.0.x   | No        |
```

## 4.5 LICENSE

A LICENSE file explains the legal terms under which others may use, modify, and distribute the project.

Common licenses include:

- MIT.
- Apache License 2.0.
- GNU General Public License.
- BSD licenses.

**Important:** Do not choose a license casually. The choice has legal implications, especially for commercial software and dependencies.

### Recommended Documentation Files

| File | Responsibility |
|---|---|
| `README.md` | Project overview and setup |
| `CONTRIBUTING.md` | Contribution process |
| `CHANGELOG.md` | Version history |
| `SECURITY.md` | Vulnerability reporting |
| `LICENSE` | Legal usage terms |
| `CODE_OF_CONDUCT.md` | Community behavior standards |
| `ARCHITECTURE.md` | System architecture |
| `API.md` | API documentation |

Not every project needs every document, but production repositories should provide documentation appropriate to their complexity.

---

# 5. Repository Access Control and Permissions

In a professional organization, not every developer should have unlimited repository access.

Access control defines who can view, modify, approve, and administer a repository.

## 5.1 Common Repository Roles

GitHub and GitLab use different permission models, but the general responsibilities are similar.

| Role | Typical Responsibility |
|---|---|
| Read | View and clone repository |
| Triage | Manage issues and pull requests |
| Write | Push branches and contribute code |
| Maintain | Manage many repository settings and workflows |
| Admin/Owner | Full administrative control |

Exact capabilities vary by platform and configuration.

## 5.2 Example Team Structure

Suppose your organization has:

```text
Expense Tracker Organization
│
├── Frontend Team
│   ├── Frontend Lead
│   └── Frontend Developers
│
├── Backend Team
│   ├── Backend Lead
│   └── Backend Developers
│
├── QA Team
│
└── DevOps Team
```

A sensible permission arrangement might be:

| Team | Permission |
|---|---|
| Frontend Team | Write |
| Backend Team | Write |
| QA Team | Triage or Read |
| DevOps Team | Maintain |
| Engineering Lead | Admin, where necessary |

Grant the minimum permissions required for each role.

This is called the **Principle of Least Privilege**.

## 5.3 GitHub Organization

GitHub Organizations allow multiple repositories and teams to be managed centrally.

Useful features include:

- Organization members.
- Teams.
- Repository permissions.
- Organization rulesets.
- Security policies.
- Centralized settings.

Official documentation:

[GitHub Organizations Documentation](https://docs.github.com/en/organizations?utm_source=chatgpt.com)

## 5.4 GitLab Groups and Subgroups

GitLab supports groups and nested subgroups.

Example:

```text
Company
│
├── Engineering
│   ├── Frontend
│   │   └── frontend-app
│   │
│   ├── Backend
│   │   └── backend-api
│   │
│   └── DevOps
│       └── deployment-config
│
└── Documentation
    └── technical-docs
```

Groups can centralize access and repository management.

Official documentation:

[GitLab Groups Documentation](https://docs.gitlab.com/user/group/?utm_source=chatgpt.com)

---

# 6. Branch Policies and Repository Governance

Repository governance means defining rules for how developers work with source code.

A professional repository should have clear policies for:

- Branch creation.
- Commit messages.
- Pull Requests.
- Code reviews.
- Testing.
- Releases.
- Emergency fixes.
- Access permissions.

## 6.1 Branch Naming Policy

Use consistent branch names.

Examples:

```text
feature/123-expense-filter
feature/124-google-auth
fix/125-login-validation
hotfix/126-payment-failure
release/1.5.0
```

A naming policy makes branches easier to identify.

## 6.2 Main Branch Policy

Example:

```text
Branch: main

Rules:
- No direct pushes.
- Pull Request required.
- Minimum two approvals for sensitive changes.
- CI checks must pass.
- Force pushes prohibited.
- Branch deletion restricted.
```

The number of required approvals should depend on project risk and team size.

## 6.3 CODEOWNERS

A CODEOWNERS file defines ownership of different parts of a repository.

Example:

```text
# Default owner
* @engineering-team

# Frontend
/apps/frontend/ @frontend-team

# Backend
/apps/backend/ @backend-team

# Database migrations
/database/migrations/ @database-team

# Deployment workflows
/.github/workflows/ @devops-team
```

This helps route code reviews to the right people.

## 6.4 Pull Request Templates

Create:

```text
.github/PULL_REQUEST_TEMPLATE.md
```

Example:

```markdown
## Summary

Describe what this PR changes.

## Related Issue

Closes #

## Changes

- Change 1
- Change 2
- Change 3

## Testing

- [ ] Unit tests passed
- [ ] Integration tests passed
- [ ] Build successful
- [ ] Manual testing completed

## Checklist

- [ ] Code follows project standards
- [ ] Documentation updated
- [ ] No secrets committed
- [ ] Breaking changes documented
```

This standardizes Pull Request submissions.

## 6.5 Issue Templates

Create:

```text
.github/ISSUE_TEMPLATE/
```

Possible templates:

```text
bug_report.md
feature_request.md
technical_debt.md
```

Example bug report:

```markdown
## Bug Description

Describe the issue.

## Steps to Reproduce

1. Open the application.
2. Navigate to expenses.
3. Apply a category filter.

## Expected Behavior

Filtered expenses should be displayed.

## Actual Behavior

No expenses are displayed.

## Environment

Browser:
Application Version:
Operating System:
```

Templates help developers collect consistent information.

---

# 7. Repository Security Management

Repository security is a critical responsibility.

A repository may contain:

- Source code.
- Database configuration.
- API integrations.
- Deployment workflows.
- Authentication logic.
- Sensitive infrastructure configuration.

An exposed credential can compromise an entire application.

## 7.1 Secret Management

Never commit real secrets.

Examples:

```text
.env
.env.production
private-key.pem
database-password.txt
aws-credentials
```

Recommended `.gitignore`:

```gitignore
.env
.env.*
!.env.example

*.pem
*.key

node_modules/
.next/
dist/
coverage/
```

Remember that `.gitignore` does not remove already tracked files.

## 7.2 Secret Scanning

Secret scanning tools detect credentials accidentally committed to repositories.

Examples:

- GitHub Secret Scanning.
- GitLab Secret Detection.
- Gitleaks.
- TruffleHog.

For example, Gitleaks can be used to scan a repository.

Official project:

[Gitleaks GitHub Repository](https://github.com/gitleaks/gitleaks?utm_source=chatgpt.com)

A typical local command is:

```bash
gitleaks detect --source .
```

Check the tool's current documentation for command options and configuration.

## 7.3 Dependency Security

Applications depend on external packages.

For example, a Node.js application may use:

```text
express
mongoose
jsonwebtoken
bcrypt
```

These dependencies can contain vulnerabilities.

Useful tools include:

```bash
npm audit
```

To request compatible fixes:

```bash
npm audit fix
```

Be careful with:

```bash
npm audit fix --force
```

It can introduce breaking dependency upgrades.

Also use:

- Dependabot.
- GitHub dependency review.
- GitLab dependency scanning.
- Software Composition Analysis (SCA).

## 7.4 Signed Commits

Signed commits help verify that commits were signed using a trusted signing key.

Example:

```bash
git log --show-signature
```

Signing policies can be enforced through repository settings where supported.

## 7.5 Security Policies

A professional repository should define:

- Who can access the repository.
- How secrets are managed.
- How vulnerabilities are reported.
- How dependencies are updated.
- Who approves production changes.
- How deployment credentials are protected.

---

# 8. Repository Automation

Automation reduces repetitive manual work.

Professional repositories commonly automate:

- Linting.
- Testing.
- Builds.
- Security scans.
- Release creation.
- Dependency updates.
- Stale issue management.
- Branch validation.

## 8.1 GitHub Actions Automation

Example:

Create:

```text
.github/workflows/repository-checks.yml
```

```yaml
name: Repository Checks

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
  checks:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install Dependencies
        run: npm ci

      - name: Run Lint
        run: npm run lint

      - name: Run Tests
        run: npm test

      - name: Build Application
        run: npm run build
```

This example assumes the repository root contains a Node.js project with these scripts.

For a monorepo, configure the correct working directory or workspace commands.

**Production note:** In a long-lived production workflow, review and pin third-party Actions to verified commit SHAs according to your organization's security policy.

## 8.2 GitLab CI/CD Automation

Example:

```yaml
stages:
  - validate
  - test
  - build

validate:
  stage: validate
  image: node:22
  script:
    - npm ci
    - npm run lint

test:
  stage: test
  image: node:22
  script:
    - npm ci
    - npm test

build:
  stage: build
  image: node:22
  script:
    - npm ci
    - npm run build
```

For production, also configure:

- Protected variables.
- Protected branches.
- Runner permissions.
- Deployment environments.
- Required approval rules.
- Artifact retention.

---

# 9. Repository Maintenance

Repositories require regular maintenance.

Without maintenance, they can become slow, cluttered, and difficult to manage.

## 9.1 Delete Merged Branches

List branches:

```bash
git branch
```

Delete a merged local branch:

```bash
git branch -d feature/expense-filter
```

Delete a remote branch:

```bash
git push origin --delete feature/expense-filter
```

Prune stale remote-tracking references:

```bash
git fetch --prune
```

## 9.2 Inspect Repository Size

Git Bash:

```bash
du -sh .git
```

Inspect object storage:

```bash
git count-objects -vH
```

Example output:

```text
count: 120
size: 1.2 MiB
in-pack: 1500
packs: 2
size-pack: 45.6 MiB
```

This helps identify repository storage usage.

## 9.3 Git Garbage Collection

Git stores objects that may become unreachable after operations such as resets or history rewriting.

Run:

```bash
git gc
```

Git performs maintenance such as packing objects and cleaning up eligible unreachable objects according to its rules.

Do not treat garbage collection as a general recovery tool. It can eventually remove unreachable objects that you hoped to recover.

## 9.4 Git Maintenance

Run:

```bash
git maintenance run
```

Git maintenance can perform background repository optimization tasks.

For large repositories, scheduled maintenance can help manage performance.

## 9.5 Review Old Branches

Identify branches that have not been updated recently.

```bash
git branch --sort=-committerdate
```

This sorts local branches by recent commit activity.

Before deleting old branches, confirm that their changes are merged, backed up, or intentionally abandoned.

---

# 10. Large Repository Management

As applications grow, repositories can become very large.

For example:

```text
expense-tracker/
│
├── frontend/
├── backend/
├── database/
├── videos/
├── images/
├── backups/
└── generated-reports/
```

Storing generated reports, backups, videos, and large binary files directly in normal Git history can cause problems.

### Better Approach

| File Type | Recommended Storage |
|---|---|
| Source code | Git |
| Documentation | Git |
| Configuration templates | Git |
| Environment secrets | Secret manager |
| Large binary assets | Git LFS or object storage |
| Database backups | Dedicated backup storage |
| Build artifacts | CI/CD artifact storage |
| Docker images | Container registry |
| User-uploaded files | S3 or Cloudinary |

## 10.1 Git LFS

Git Large File Storage manages large files using pointers in Git and stores file contents separately.

Example:

```bash
git lfs install
```

Track large files:

```bash
git lfs track "*.psd"

git lfs track "*.mp4"
```

Commit the attributes file and relevant files:

```bash
git add .gitattributes

git add design.psd video.mp4

git commit -m "chore: add large assets using Git LFS"
```

## 10.2 Sparse Checkout

Sparse checkout allows you to work with selected parts of a repository.

Example:

```bash
git sparse-checkout init --cone
```

Select a directory:

```bash
git sparse-checkout set apps/frontend
```

This is useful in large monorepos where you do not need every directory in your working tree.

## 10.3 Partial Clone

Partial clone allows Git to defer downloading certain Git objects until needed.

Example:

```bash
git clone --filter=blob:none https://github.com/user/project.git
```

This can reduce initial download size for suitable repositories.

### Important Difference

| Feature | Purpose |
|---|---|
| Git LFS | Manages large file contents outside normal Git object storage |
| Sparse Checkout | Limits which paths appear in the working tree |
| Partial Clone | Defers downloading certain Git objects |

These features solve different repository management problems.

---

# 11. Repository Lifecycle Management

Repositories have a lifecycle.

They are created, actively developed, maintained, and eventually archived or retired.

## 11.1 Repository Creation

Before creating a repository, define:

- Repository name.
- Visibility.
- Ownership.
- Default branch.
- License.
- README.
- `.gitignore`.
- Contribution rules.
- Security policy.

## 11.2 Active Development

During development:

- Follow branch naming conventions.
- Use consistent commit messages.
- Require reviews.
- Run automated tests.
- Keep documentation updated.
- Manage dependencies.
- Monitor security alerts.

## 11.3 Maintenance

During maintenance:

- Update dependencies.
- Fix vulnerabilities.
- Remove unused branches.
- Optimize repository storage.
- Review access permissions.
- Maintain release notes.
- Update supported versions.

## 11.4 Repository Archival

Sometimes a project is no longer actively maintained.

Instead of deleting it immediately, you can archive it.

Example:

```text
expense-tracker-v1
```

An archived repository is preserved for reference.

Depending on the platform, archiving restricts ordinary modifications.

Before archiving:

1. Document the final version.
2. Identify replacement repositories.
3. Preserve release tags.
4. Record outstanding issues.
5. Review access and retention requirements.
6. Communicate the archival decision.

## 11.5 Repository Deletion

Deletion should be treated as a high-risk administrative operation.

Before deletion:

- Confirm that no production system depends on it.
- Preserve required backups.
- Preserve release artifacts.
- Check legal and compliance retention requirements.
- Obtain required approval.

---

# 12. Repository Governance in Large Organizations

Large organizations often manage hundreds or thousands of repositories.

They need centralized policies.

### Common Governance Areas

| Area | Governance Requirement |
|---|---|
| Repository Creation | Approved naming and ownership |
| Access Control | Role-based permissions |
| Branching | Standard branch policies |
| Commits | Commit conventions |
| Reviews | Required approvals |
| CI/CD | Mandatory automated checks |
| Security | Secret and vulnerability scanning |
| Releases | Versioning and release standards |
| Documentation | Required project documents |
| Maintenance | Regular cleanup and dependency updates |
| Archival | Defined project retirement procedure |

## 12.1 Repository Templates

A repository template provides a predefined starting structure.

Example:

```text
nodejs-project-template/
│
├── src/
├── tests/
├── docs/
│
├── .github/
│   ├── workflows/
│   ├── CODEOWNERS
│   └── PULL_REQUEST_TEMPLATE.md
│
├── .gitignore
├── .env.example
├── README.md
├── CONTRIBUTING.md
├── SECURITY.md
├── LICENSE
└── package.json
```

When developers create a new project from this template, they inherit the standard structure.

### Benefits

- Consistent project organization.
- Faster project creation.
- Standardized CI/CD.
- Better documentation.
- Consistent security practices.

GitHub supports repository templates, while GitLab supports project templates and other project creation approaches depending on configuration.

---

# 13. Dependency Management

Dependencies are external libraries required by your application.

Example:

```json
{
  "dependencies": {
    "express": "^5.1.0",
    "mongoose": "^8.0.0"
  },
  "devDependencies": {
    "typescript": "^5.0.0"
  }
}
```

A professional repository should manage dependencies carefully.

## 13.1 Package Lock Files

For npm projects, commit:

```text
package.json
package-lock.json
```

Install exact dependency versions from the lock file:

```bash
npm ci
```

Why is `npm ci` useful in CI/CD?

- Uses the lock file.
- Provides reproducible dependency installation.
- Fails if the lock file and package manifest are inconsistent.
- Does not update the lock file as part of installation.

## 13.2 Dependency Updates

A dependency update should follow a review process:

```text
Dependency Update
       |
       v
Automated Security Scan
       |
       v
Install Updated Version
       |
       v
Run Automated Tests
       |
       v
Review Breaking Changes
       |
       v
Merge Approved Update
```

Useful tools:

- Dependabot.
- Renovate.
- npm audit.
- GitHub dependency review.

## 13.3 Avoid Blind Dependency Updates

Do not automatically assume that the latest package version is always appropriate.

Check:

- Compatibility.
- Breaking changes.
- Security advisories.
- Maintenance status.
- License.
- Test results.

---

# 14. Repository Monitoring and Auditing

Professional repositories should be monitored continuously.

Important areas include:

### 14.1 Security Monitoring

Monitor:

- Secret scanning alerts.
- Dependency vulnerabilities.
- Suspicious access.
- Token exposure.
- Unauthorized changes.

### 14.2 Activity Monitoring

Track:

- Commits.
- Pull Requests.
- Review activity.
- Releases.
- Branch changes.
- Workflow failures.

### 14.3 Access Auditing

Regularly review:

- Organization members.
- Team membership.
- External collaborators.
- Personal Access Tokens.
- SSH keys.
- Automation credentials.

Remove access when it is no longer required.

### 14.4 Audit Logs

GitHub and GitLab provide audit-related capabilities for supported account types and configurations.

These can help administrators investigate:

- Permission changes.
- Repository setting changes.
- Organization activity.
- Authentication-related events.

Retention and event coverage depend on the platform and subscription.

---

# 15. Repository Management Best Practices

Use the following checklist when creating or managing a production repository.

| Category | Best Practice |
|---|---|
| Naming | Use clear and consistent repository names |
| Architecture | Choose monorepo or polyrepo intentionally |
| Documentation | Maintain README and contribution guidelines |
| Branching | Use short-lived feature branches |
| Commits | Follow Conventional Commits |
| Reviews | Require PR/MR reviews |
| Security | Never commit real secrets |
| Permissions | Follow least privilege |
| CI/CD | Require automated validation |
| Dependencies | Maintain lock files |
| Releases | Use Semantic Versioning where appropriate |
| Tags | Preserve release tag integrity |
| Maintenance | Delete obsolete branches |
| Storage | Avoid unnecessary large binaries |
| Monitoring | Review alerts and audit logs |
| Archival | Define a repository retirement process |

---

# 16. Complete Practical Project: Professional Repository Setup

Now let's create a professional repository structure for your Expense Tracker project.

### Project Requirements

```text
Project:
Expense Tracker

Frontend:
Next.js + TypeScript

Backend:
Node.js + Express

Database:
MongoDB

Version Control:
GitHub

CI/CD:
GitHub Actions
```

## Step 1: Create Repository

Create:

```text
expense-tracker
```

Choose an appropriate visibility setting.

Initialize it with a README.

## Step 2: Create Project Structure

```text
expense-tracker/
│
├── apps/
│   ├── frontend/
│   └── backend/
│
├── packages/
│   └── shared/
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
│   │   └── ci.yml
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

## Step 3: Configure `.gitignore`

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
.vscode/
.idea/
```

If your team intentionally commits selected VS Code workspace settings, adjust the `.vscode/` rule accordingly.

## Step 4: Create `.env.example`

```env
# Frontend
NEXT_PUBLIC_API_URL=

# Backend
PORT=5000
NODE_ENV=development

# Database
MONGODB_URI=

# Authentication
JWT_SECRET=
```

Never place actual secrets in this file.

## Step 5: Configure CODEOWNERS

```text
* @engineering-team

/apps/frontend/ @frontend-team

/apps/backend/ @backend-team

/database/ @database-team

/.github/workflows/ @devops-team
```

## Step 6: Create Contribution Guidelines

Define:

- Branch naming.
- Commit conventions.
- PR requirements.
- Testing requirements.
- Review requirements.

## Step 7: Configure Repository Permissions

Assign:

- Frontend team: Write.
- Backend team: Write.
- QA team: Appropriate review and issue-management permissions.
- DevOps team: Maintain.
- Repository administrator: Admin.

Use only the permissions required for each responsibility.

## Step 8: Configure Branch Protection

For `main`:

```text
Require Pull Requests: Enabled

Require Approvals: 2

Require CI Checks: Enabled

Require Resolved Conversations: Enabled

Restrict Force Pushes: Enabled

Restrict Deletion: Enabled
```

These are example settings. Adjust them to your team size and risk level.

## Step 9: Configure CI/CD

Add automated checks for:

- Frontend linting.
- Backend linting.
- Type checking.
- Unit tests.
- Integration tests.
- Production builds.
- Security scanning.

## Step 10: Configure Release Management

Use version tags:

```text
v1.0.0
v1.1.0
v1.1.1
v2.0.0
```

Maintain release notes and changelog entries.

## Step 11: Establish Maintenance Schedule

Example:

| Activity | Frequency |
|---|---|
| Review security alerts | Weekly |
| Review dependency updates | Weekly |
| Remove merged branches | Regularly |
| Audit repository permissions | Monthly or after team changes |
| Review documentation | Quarterly |
| Review repository architecture | When project requirements change |
| Review archival candidates | Periodically |

### Final Repository Architecture

```text
             GitHub Organization
                     |
                     v
             Expense Tracker
                     |
       +-------------+-------------+
       |             |             |
       v             v             v
   Frontend       Backend       Shared Code
       |             |             |
       +-------------+-------------+
                     |
                     v
             Repository Policies
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Security   CI/CD     Documentation
          |          |          |
          +----------+----------+
                     |
                     v
              Production Release
```

---

# 17. Professional Repository Management Interview Questions

### Q1. What is repository management?

The process of organizing, securing, governing, maintaining, and managing a source code repository.

### Q2. What is a monorepo?

A single repository containing multiple related applications or packages.

### Q3. What is a polyrepo?

An architecture where different applications or services are maintained in separate repositories.

### Q4. What is the difference between monorepo and polyrepo?

A monorepo centralizes multiple projects in one repository, while polyrepo separates them into independent repositories.

### Q5. What is repository governance?

The policies and rules that define how repositories are created, accessed, maintained, reviewed, and released.

### Q6. What is the Principle of Least Privilege?

Giving users and systems only the permissions necessary to perform their responsibilities.

### Q7. What is CODEOWNERS?

A repository file that identifies the people or teams responsible for reviewing changes to particular files or directories.

### Q8. What is a repository template?

A predefined repository structure that developers can reuse when creating new projects.

### Q9. What is the purpose of CONTRIBUTING.md?

It explains the standards and procedures developers must follow when contributing.

### Q10. What is the purpose of SECURITY.md?

It explains how security vulnerabilities should be reported and handled.

### Q11. What is the purpose of CHANGELOG.md?

It records important changes between application releases.

### Q12. What is Git LFS?

Git Large File Storage manages large files outside normal Git object storage while keeping pointer files in Git.

### Q13. What is sparse checkout?

A Git feature that allows selected repository paths to be checked out into the working tree.

### Q14. What is partial clone?

A Git feature that allows certain objects to be downloaded only when needed.

### Q15. Why should generated build files generally not be committed?

They can increase repository size, create unnecessary changes, and often can be reproduced from source code.

### Q16. Why should package-lock.json be committed?

It records dependency resolution and helps ensure consistent installations.

### Q17. What is repository archival?

Preserving a repository that is no longer actively developed while restricting ordinary modifications.

### Q18. Why is dependency scanning important?

It identifies known vulnerabilities in external packages used by an application.

### Q19. What is secret scanning?

A security process that detects potentially exposed credentials in source code and Git history.

### Q20. Why should repository permissions be reviewed regularly?

To ensure that users and systems retain only the access they currently need.

---

# 18. Practical Assignments

Complete these assignments using a test GitHub repository.

| No. | Assignment |
|---|---|
| 1 | Create a professional repository structure |
| 2 | Create a README.md with installation instructions |
| 3 | Write CONTRIBUTING.md |
| 4 | Create SECURITY.md |
| 5 | Create CHANGELOG.md |
| 6 | Configure `.gitignore` and `.env.example` |
| 7 | Create a CODEOWNERS file |
| 8 | Create a Pull Request template |
| 9 | Create issue templates |
| 10 | Configure branch protection |
| 11 | Configure team permissions |
| 12 | Configure GitHub Actions CI |
| 13 | Run dependency security checks |
| 14 | Configure Git LFS for a large test file |
| 15 | Practice sparse checkout |
| 16 | Inspect repository size using `git count-objects` |
| 17 | Remove obsolete branches |
| 18 | Create a tagged release |
| 19 | Audit repository access |
| 20 | Archive a test repository |

---

# 19. Final Revision Sheet

| Topic | Key Concept |
|---|---|
| Repository Management | Organizing and maintaining source code repositories |
| Monorepo | Multiple projects in one repository |
| Polyrepo | Separate repositories for different projects |
| Repository Naming | Consistent and descriptive naming |
| README | Project overview and setup |
| CONTRIBUTING | Contribution guidelines |
| CHANGELOG | Release change history |
| SECURITY | Vulnerability reporting process |
| LICENSE | Legal usage terms |
| Repository Roles | Read, Triage, Write, Maintain, Admin |
| Least Privilege | Minimum necessary access |
| Branch Governance | Rules for branch management |
| CODEOWNERS | Code ownership |
| PR Template | Standardized code review requests |
| Issue Template | Standardized issue reporting |
| Secret Scanning | Detect exposed credentials |
| Dependency Scanning | Detect vulnerable packages |
| Git LFS | Manage large files |
| Sparse Checkout | Selectively check out repository paths |
| Partial Clone | Download selected Git objects on demand |
| Git GC | Repository object maintenance |
| Repository Template | Reusable project structure |
| Repository Archival | Preserve inactive repositories |
| Repository Audit | Review permissions and activity |

## Phase 98 Completion

You have covered:

- Professional repository architecture.
- Monorepo vs polyrepo.
- Repository naming conventions.
- Documentation standards.
- GitHub Organizations and GitLab Groups.
- Access control and permissions.
- Repository governance.
- Branch policies.
- CODEOWNERS and templates.
- Repository security.
- Secret and dependency scanning.
- Repository automation.
- Repository maintenance.
- Large repository management.
- Git LFS, sparse checkout, and partial clone.
- Repository lifecycle management.
- Enterprise repository governance.
- Dependency management.
- Monitoring and auditing.
- Complete professional repository setup.

**Phase 98: Professional Repository Management — Completed.**

**Next: Phase 99 – Complete End-to-End Git Workflow**

We will combine everything you have learned into a realistic professional software development workflow, from creating a repository and developing features to collaboration, CI/CD, releases, production deployment, and troubleshooting.