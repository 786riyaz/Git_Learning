# Phase 90: GitHub and GitLab Interview Questions (Complete Guide)

In the previous phases, we covered Git fundamentals, intermediate commands, advanced Git architecture, repository management, and troubleshooting.

Now we will focus on **GitHub and GitLab**, two major platforms used for professional software development, collaboration, DevOps, and CI/CD.

This phase is especially important for Full-Stack Developers, Backend Developers, DevOps Engineers, and Technical Leads.

## Topics Covered

1. GitHub Fundamentals and Architecture.
2. GitHub Repository Management.
3. Pull Requests and Branch Protection.
4. GitHub Actions and CI/CD.
5. GitHub API, Apps, and Webhooks.
6. GitHub Authentication and Security.
7. GitLab Fundamentals and Architecture.
8. GitLab Projects and Groups.
9. Merge Requests and Branch Protection.
10. GitLab CI/CD and Runners.
11. GitLab DevSecOps.
12. GitHub vs GitLab.
13. Real-World Scenarios.
14. Advanced Interview Questions.

---

# Section 1: GitHub Fundamentals and Architecture

## Q1. What is GitHub?

**Answer:**

GitHub is a cloud-based platform built around Git that provides repository hosting, collaboration, code review, project management, automation, and software delivery capabilities.

GitHub helps developers:

- Store Git repositories.
- Collaborate with other developers.
- Review code through Pull Requests.
- Track bugs using Issues.
- Automate workflows using GitHub Actions.
- Manage releases.
- Maintain project documentation.
- Secure source code.
- Contribute to open-source projects.

### Example

Suppose you are developing an Expense Tracker application.

Your local project:

```text
expense-tracker/
│
├── frontend/
├── backend/
├── database/
├── package.json
└── README.md
```

You can push this project to GitHub.

Other developers can:

1. Clone the repository.
2. Create feature branches.
3. Implement features.
4. Create Pull Requests.
5. Review your code.
6. Merge approved changes.

---

## Q2. What is the difference between Git and GitHub?

**Answer:**

| Git | GitHub |
|---|---|
| Version control system | Git repository hosting and collaboration platform |
| Works locally | Primarily cloud-based, with additional local tooling |
| Tracks code history | Hosts repositories and collaboration workflows |
| Supports branching and merging | Provides Pull Requests and code reviews |
| Open-source software | Commercial platform |
| Can work without the internet | Internet is generally required for hosted collaboration |

**Interview Tip:** Git and GitHub are not the same. Git is the version control system; GitHub is a platform that uses Git.

---

## Q3. What is a GitHub Repository?

**Answer:**

A GitHub Repository is a hosted Git repository containing project files and their version history.

A repository can contain:

- Source code.
- Branches.
- Commits.
- Tags.
- Issues.
- Pull Requests.
- Releases.
- GitHub Actions workflows.
- Documentation.

### Types of GitHub Repositories

**Public Repository:**

Anyone can generally view and clone the repository.

**Private Repository:**

Access is restricted to authorized users and teams.

**Internal Repository:**

Available to members of an eligible GitHub Enterprise organization, subject to organization policies.

---

## Q4. What is the difference between Fork and Clone?

**Answer:**

### Clone

Clone creates a local copy of a repository.

```bash
git clone https://github.com/user/project.git
```

### Fork

Fork creates a separate GitHub-hosted copy of another user's repository under your account or organization.

### Comparison

| Fork | Clone |
|---|---|
| Creates a hosted copy | Creates a local copy |
| Happens on GitHub | Happens on your computer |
| Commonly used for open-source contributions | Used for local development |
| Creates an independent repository | Creates a local repository connected to a remote |

**Typical Open-Source Workflow:**

```text
Original Repository
       |
       |
     Fork
       |
       v
Your GitHub Repository
       |
       |
     Clone
       |
       v
Local Computer
       |
       |
Create Feature Branch
       |
       |
Push Changes
       |
       v
Create Pull Request
```

---

## Q5. What is GitHub Organization?

**Answer:**

A GitHub Organization is an account used to manage repositories, teams, users, and permissions for a company or group.

Example:

```text
Company Organization
│
├── frontend-team
│
├── backend-team
│
├── devops-team
│
└── repositories/
    ├── expense-tracker
    ├── authentication-service
    └── payment-service
```

Organizations provide centralized management.

### Advantages

- Team management.
- Repository permissions.
- Centralized security policies.
- Organization-level settings.
- Billing and plan management.
- Shared collaboration.

---

## Q6. What is the difference between GitHub Organization and Repository?

| Organization | Repository |
|---|---|
| Manages users, teams, and projects | Stores project code and history |
| Can contain multiple repositories | Contains one Git repository |
| Manages access at organizational level | Manages repository-level access |
| Used for company or team management | Used for individual projects |

---

# Section 2: GitHub Repository Management

## Q7. What is a README file?

**Answer:**

A README file provides information about a project.

It is usually written in Markdown.

Common contents:

- Project description.
- Features.
- Technologies used.
- Installation instructions.
- Environment configuration.
- Usage instructions.
- API documentation.
- Screenshots.
- Contribution guidelines.

Example:

```markdown
# Expense Tracker

An expense management application built using Next.js
and Node.js.

## Features

- User authentication
- Expense management
- Monthly reports
- Category-wise analytics

## Installation

npm install

## Run

npm run dev
```

GitHub automatically renders a repository's README in its interface.

---

## Q8. What are GitHub Issues?

**Answer:**

GitHub Issues are used to track work, bugs, feature requests, questions, and other project-related tasks.

Example:

```text
Issue #101
Title: Fix login validation

Description:
Users can submit an empty password.

Expected:
Password validation should be applied.

Labels:
bug, authentication

Assignee:
Developer A
```

### Important Issue Features

- Labels.
- Assignees.
- Milestones.
- Projects.
- Comments.
- Task lists.
- Issue templates.

---

## Q9. What are GitHub Labels?

**Answer:**

Labels categorize Issues and Pull Requests.

Examples:

| Label | Purpose |
|---|---|
| `bug` | Indicates a defect |
| `enhancement` | Feature improvement |
| `documentation` | Documentation task |
| `good first issue` | Suitable for new contributors |
| `priority: high` | High-priority work |
| `help wanted` | Requests community contribution |

Labels help teams filter and organize project work.

---

## Q10. What is a GitHub Milestone?

**Answer:**

A Milestone groups Issues and Pull Requests associated with a target objective or release.

Example:

```text
Milestone: Expense Tracker v2.0

Issues:
- Add CSV export
- Add monthly analytics
- Improve authentication
- Add PDF reports
```

Milestones help teams track progress toward a release.

---

## Q11. What is GitHub Projects?

**Answer:**

GitHub Projects is a project-management feature that helps teams organize Issues and Pull Requests.

It supports views such as:

- Table.
- Board.
- Roadmap.

Example Kanban board:

```text
Todo
│
├── Add authentication
└── Add dashboard

In Progress
│
├── Add expense export
└── Improve API validation

Done
│
├── Setup database
└── Configure authentication
```

Projects can use custom fields, filters, and automation.

---

# Section 3: Pull Requests and Branch Protection

## Q12. What is a Pull Request?

**Answer:**

A Pull Request (PR) is a GitHub collaboration feature that proposes changes from one branch into another.

It allows developers to discuss, review, test, and approve changes before merging.

### Example

Suppose your repository contains:

```text
main
│
└── feature/login
```

You implement authentication in:

```text
feature/login
```

Push the branch:

```bash
git push -u origin feature/login
```

Then create a Pull Request:

```text
feature/login → main
```

Other developers can:

- Review code.
- Add comments.
- Request changes.
- Approve the PR.
- Run automated checks.
- Merge the PR.

### Typical PR Workflow

```text
Create Branch
     |
     v
Write Code
     |
     v
Commit Changes
     |
     v
Push Branch
     |
     v
Create Pull Request
     |
     v
Code Review
     |
     v
Automated Tests
     |
     v
Approval
     |
     v
Merge
```

---

## Q13. What is the difference between Pull Request and Merge Request?

**Answer:**

Both represent proposed changes that are reviewed before integration.

| Pull Request | Merge Request |
|---|---|
| GitHub terminology | GitLab terminology |
| Proposes changes between branches | Proposes changes between branches |
| Supports code review | Supports code review |
| Supports approvals and CI checks | Supports approvals and CI checks |
| Can be merged after requirements are satisfied | Can be merged after requirements are satisfied |

The underlying Git concept is similar.

---

## Q14. What are the different Pull Request Merge Methods?

**Answer:**

GitHub supports three common merge methods.

### 1. Create a Merge Commit

Preserves the branch's commit history and creates a merge commit.

```text
A ---- B ---- C
       \      \
        D ---- E
```

### 2. Squash and Merge

Combines the changes from the PR into a single commit on the base branch.

```text
A ---- B ---- S
```

### 3. Rebase and Merge

Replays the PR commits onto the base branch without creating a merge commit.

```text
A ---- B ---- D' ---- E'
```

### Comparison

| Method | Result |
|---|---|
| Merge Commit | Preserves merge topology |
| Squash and Merge | Combines PR changes into one commit |
| Rebase and Merge | Replays commits onto the base branch |

**Important:** GitHub's Rebase and Merge creates new commit identities for the rebased commits.

---

## Q15. What is Branch Protection?

**Answer:**

Branch protection controls how important branches can be modified.

For example, you may want to prevent developers from pushing directly to `main`.

You can configure requirements such as:

- Pull Requests required.
- Required approvals.
- Required status checks.
- Restrictions on force pushes.
- Restrictions on branch deletion.
- Conversation resolution requirements.

Example:

```text
main
│
├── Direct Push: Restricted
├── Pull Request: Required
├── Approval: 2 Required
├── CI Checks: Required
└── Force Push: Restricted
```

GitHub also offers repository rulesets for enforcing rules across selected branches or tags.

Availability of individual settings depends on repository visibility, plan, and organization configuration.

---

## Q16. What are CODEOWNERS?

**Answer:**

A CODEOWNERS file defines individuals or teams responsible for reviewing changes to specific files or directories.

Example:

```text
# Frontend ownership
/frontend/ @frontend-team

# Backend ownership
/backend/ @backend-team

# Infrastructure ownership
/infrastructure/ @devops-team
```

When a Pull Request modifies these files, GitHub can automatically request reviews from the relevant code owners.

Default location:

```text
.github/CODEOWNERS
```

It can also be placed in supported repository root or `docs` locations.

---

## Q17. What is a Draft Pull Request?

**Answer:**

A Draft Pull Request indicates that work is not yet ready for final review or merging.

It is useful when developers want early feedback.

Draft PRs are generally excluded from normal merge readiness until marked ready for review.

Example:

```text
Draft: Add payment gateway
```

After implementation:

```text
Ready for review
```

---

## Q18. What is a GitHub Status Check?

**Answer:**

A Status Check reports whether a particular validation has passed or failed for a commit or Pull Request.

Examples:

- Unit tests.
- Linting.
- Build verification.
- Security scanning.
- Integration tests.

Example:

```text
Pull Request Checks

Build             Passed
Unit Tests        Passed
Lint              Passed
Security Scan     Passed
```

Status checks can be required before merging protected branches.

---

# Section 4: GitHub Actions and CI/CD

## Q19. What is GitHub Actions?

**Answer:**

GitHub Actions is GitHub's automation and CI/CD platform.

It allows you to automate software development workflows.

Common use cases:

- Running tests.
- Building applications.
- Running code quality checks.
- Deploying applications.
- Publishing packages.
- Automating releases.

Workflows are defined using YAML files.

Default location:

```text
.github/workflows/
```

Example:

```text
.github/
│
└── workflows/
    ├── ci.yml
    ├── deploy.yml
    └── release.yml
```

---

## Q20. What are the main components of GitHub Actions?

**Answer:**

Important components:

| Component | Description |
|---|---|
| Workflow | Automated process defined in YAML |
| Event | Trigger that starts a workflow |
| Job | Group of steps executed on a runner |
| Step | Individual action or shell command |
| Runner | Machine that executes jobs |
| Action | Reusable automation component |
| Artifact | File or output preserved between workflow stages |
| Secret | Sensitive value stored securely for workflow use |

### Example

```text
Workflow
   |
   ├── Job 1: Build
   │      |
   │      ├── Step 1: Checkout
   │      ├── Step 2: Install Dependencies
   │      └── Step 3: Build
   │
   └── Job 2: Test
          |
          ├── Step 1: Checkout
          ├── Step 2: Install Dependencies
          └── Step 3: Run Tests
```

---

## Q21. What is a GitHub Actions Workflow?

**Answer:**

A Workflow is an automated process defined in a YAML file.

Example:

```yaml
name: Node.js CI

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install Dependencies
        run: npm ci

      - name: Run Tests
        run: npm test

      - name: Build Application
        run: npm run build
```

This workflow:

1. Runs when code is pushed to `main`.
2. Also runs for Pull Requests targeting `main`.
3. Checks out the source code.
4. Installs Node.js.
5. Installs dependencies.
6. Runs tests.
7. Builds the application.

The Node.js version here is an example; use the version supported by your application.

---

## Q22. What is the difference between Workflow, Job, and Step?

| Workflow | Job | Step |
|---|---|---|
| Complete automation process | Group of tasks | Individual task |
| Contains jobs | Contains steps | Runs a command or action |
| Defined in YAML file | Runs on a runner | Executes within a job |

Example:

```yaml
name: CI

on: push

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - run: npm install

      - run: npm test
```

Here:

- Workflow: `CI`
- Job: `test`
- Steps: Checkout, install, test

---

## Q23. What is a GitHub Actions Runner?

**Answer:**

A Runner is the machine that executes GitHub Actions jobs.

There are two primary types.

### GitHub-Hosted Runner

GitHub provides and manages the execution environment.

Example:

```yaml
runs-on: ubuntu-latest
```

Other examples include Windows and macOS runners.

### Self-Hosted Runner

You configure and maintain your own runner infrastructure.

It may run on:

- Physical servers.
- Virtual machines.
- Cloud instances.
- Containers or Kubernetes-based infrastructure.

### Comparison

| GitHub-Hosted | Self-Hosted |
|---|---|
| Managed by GitHub | Managed by your organization |
| Convenient setup | Requires infrastructure management |
| Standard runner images | Customizable environment |
| Usage-based limits and pricing may apply | Infrastructure and maintenance costs apply |
| Limited control over underlying infrastructure | Greater control over the environment |

**Security Tip:** Be cautious when running untrusted Pull Request code on self-hosted runners, particularly if they have access to internal networks or credentials.

---

## Q24. What is the difference between `needs` and `steps` in GitHub Actions?

**Answer:**

`steps` define tasks inside a job.

`needs` defines dependencies between jobs.

Example:

```yaml
name: CI Pipeline

on: push

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Building application"

  test:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: echo "Running tests"

  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying application"
```

Execution:

```text
Build
  |
  v
Test
  |
  v
Deploy
```

Without dependencies, eligible jobs can run in parallel.

---

## Q25. What are GitHub Actions Secrets?

**Answer:**

Secrets are sensitive values used by workflows.

Examples:

- Database passwords.
- Cloud credentials.
- API keys.
- Deployment tokens.

You can store secrets at supported repository, environment, or organization levels.

Use a secret:

```yaml
steps:
  - name: Deploy
    run: npm run deploy
    env:
      API_KEY: ${{ secrets.API_KEY }}
```

**Important Security Practices:**

- Never hardcode credentials in workflow files.
- Give credentials minimum required permissions.
- Prefer short-lived credentials and OIDC where supported.
- Avoid exposing secrets to untrusted code.
- Be careful with command output and logs.

---

## Q26. What is a GitHub Actions Artifact?

**Answer:**

Artifacts are files generated during workflow execution that you want to preserve or share between jobs.

Examples:

- Build output.
- Test reports.
- Coverage reports.
- Deployment packages.

Upload example:

```yaml
- name: Upload Build
  uses: actions/upload-artifact@v4
  with:
    name: build-files
    path: dist/
```

Download example:

```yaml
- name: Download Build
  uses: actions/download-artifact@v4
  with:
    name: build-files
```

Artifacts are useful when separate jobs need to share generated files.

---

## Q27. What is the difference between GitHub Actions Cache and Artifacts?

**Answer:**

| Cache | Artifact |
|---|---|
| Speeds up repeated workflows | Preserves generated outputs |
| Used for reusable dependencies and build caches | Used for reports and build files |
| Restored using cache keys | Downloaded using artifact names |
| Intended to improve performance | Intended to share or retain workflow outputs |

Example cache:

```yaml
- name: Cache npm
  uses: actions/cache@v4
  with:
    path: ~/.npm
    key: npm-${{ runner.os }}-${{ hashFiles('package-lock.json') }}
```

---

# Section 5: GitHub API, Apps, and Webhooks

## Q28. What is the GitHub REST API?

**Answer:**

GitHub REST API allows external applications to interact with GitHub programmatically.

You can use it to:

- Retrieve repository information.
- Create Issues.
- Manage Pull Requests.
- Access workflow information.
- Manage releases.
- Inspect users and organizations.

Example:

```http
GET https://api.github.com/repos/OWNER/REPO
```

Example using `curl`:

```bash
curl https://api.github.com/repos/OWNER/REPO
```

For authenticated operations, use an appropriate authentication mechanism and permission scope.

---

## Q29. What is GitHub GraphQL API?

**Answer:**

GitHub GraphQL API allows clients to request specific data through GraphQL queries.

Unlike REST, where different resources commonly have different endpoints, GraphQL provides a flexible query interface.

Example:

```graphql
query {
  repository(owner: "OWNER", name: "REPO") {
    name
    description
    stargazerCount

    issues(first: 5) {
      nodes {
        title
        state
      }
    }
  }
}
```

### REST vs GraphQL

| REST API | GraphQL API |
|---|---|
| Uses multiple resource endpoints | Uses a GraphQL endpoint |
| Response structure defined by endpoints | Client selects requested fields |
| May require multiple requests | Can retrieve related data in one query |
| Common HTTP methods include GET, POST, PATCH, DELETE | Commonly uses POST for GraphQL requests |

---

## Q30. What is a GitHub Webhook?

**Answer:**

A Webhook allows GitHub to send an HTTP request to an external application when a configured event occurs.

Examples:

- Push event.
- Pull Request event.
- Issue event.
- Release event.
- Workflow event.

### Example Architecture

```text
Developer Pushes Code
         |
         v
      GitHub
         |
         |
    Webhook Event
         |
         v
   Express Backend
         |
         v
    Process Event
         |
         v
     Notification
```

A Node.js application can receive webhook requests using Express.

### Important Security Practices

- Validate the `X-Hub-Signature-256` header.
- Use HMAC SHA-256 verification against the raw request body.
- Use timing-safe comparison.
- Verify the expected event and repository.
- Handle duplicate deliveries.
- Respond quickly and process lengthy work asynchronously.

---

## Q31. What is the difference between GitHub Apps and OAuth Apps?

**Answer:**

Both allow external applications to interact with GitHub, but they have different authentication and authorization models.

### GitHub Apps

GitHub Apps are designed for integrations that need controlled repository or organization access.

Features include:

- Fine-grained permissions.
- Installation-based access.
- Short-lived installation access tokens.
- Webhook support.
- Organization-level installation.

### OAuth Apps

OAuth Apps allow an application to access GitHub on behalf of an authorized user.

### Comparison

| GitHub Apps | OAuth Apps |
|---|---|
| Installation-based access model | User-authorized access model |
| Fine-grained permissions | OAuth scopes |
| Short-lived installation tokens | User access tokens |
| Suitable for repository integrations | Suitable for user-facing applications |

---

## Q32. What is a Personal Access Token (PAT)?

**Answer:**

A Personal Access Token is a token used to authenticate against GitHub APIs and supported Git operations.

GitHub supports fine-grained and classic PATs.

### Fine-Grained PAT

Allows more specific repository and permission selection.

### Classic PAT

Uses broader scopes and may grant wider access.

**Best Practice:**

- Prefer fine-grained tokens when appropriate.
- Use minimum required permissions.
- Set expiration.
- Store tokens securely.
- Revoke unused tokens.

For organization integrations requiring long-term automation, consider GitHub Apps rather than personal tokens.

---

# Section 6: GitHub Security

## Q33. What is Dependabot?

**Answer:**

Dependabot helps identify and address dependency-related security issues.

It can:

- Alert about vulnerable dependencies.
- Suggest security updates.
- Create dependency update Pull Requests.
- Keep supported dependencies updated.

Example:

Your Node.js application uses:

```json
{
  "dependencies": {
    "express": "an-old-version"
  }
}
```

If a vulnerability affects that dependency, Dependabot may notify you and suggest an update.

---

## Q34. What is CodeQL?

**Answer:**

CodeQL is a code analysis technology used to identify security vulnerabilities and coding errors.

It analyzes source code using queries that examine code structure and data flow.

It supports security analysis across supported programming languages.

Example vulnerabilities it can help identify include:

- SQL injection.
- Cross-site scripting.
- Path traversal.
- Insecure data handling.

CodeQL can be integrated into GitHub code scanning.

---

## Q35. What is Secret Scanning?

**Answer:**

Secret Scanning identifies exposed credentials and sensitive tokens in repositories.

Examples:

- API keys.
- Cloud credentials.
- Access tokens.
- Private keys.

Some configurations also support push protection, which can prevent supported secrets from being pushed.

**Important:** Secret scanning does not guarantee detection of every secret. Credentials should never be committed intentionally.

---

## Q36. What is GitHub Dependabot vs CodeQL?

| Dependabot | CodeQL |
|---|---|
| Focuses on dependencies | Focuses on source-code analysis |
| Finds vulnerable dependency versions | Finds code-level security issues |
| Can suggest dependency updates | Produces code scanning findings |
| Works with dependency information | Analyzes source code |

---

# Section 7: GitLab Fundamentals and Architecture

## Q37. What is GitLab?

**Answer:**

GitLab is a DevSecOps platform that provides Git repository hosting, collaboration, CI/CD, security scanning, project management, and deployment capabilities.

It supports a broad software delivery lifecycle.

Common capabilities include:

- Git repositories.
- Merge Requests.
- Issues.
- Groups and subgroups.
- GitLab CI/CD.
- GitLab Runners.
- Package Registry.
- Container Registry.
- Security scanning.
- Deployment management.

---

## Q38. What is the difference between GitHub and GitLab?

**Answer:**

Both platforms support Git-based collaboration and software development workflows.

However, their product structures and built-in capabilities differ.

| GitHub | GitLab |
|---|---|
| Repository-focused collaboration platform | Integrated DevSecOps platform |
| Pull Requests | Merge Requests |
| GitHub Actions | GitLab CI/CD |
| GitHub Organizations and Teams | Groups and Subgroups |
| GitHub-hosted and self-hosted runners | GitLab Runners |
| GitHub Packages | GitLab Package Registry |
| GitHub Advanced Security capabilities | GitLab security and compliance capabilities |

Both platforms support public and private repositories, collaboration, automation, and integrations.

---

## Q39. What is a GitLab Project?

**Answer:**

A GitLab Project is the main workspace for a repository and its associated development activities.

It can contain:

- Git repository.
- Issues.
- Merge Requests.
- CI/CD configuration.
- Pipelines.
- Packages.
- Container images.
- Project settings.

Example:

```text
expense-tracker/
│
├── frontend/
├── backend/
├── package.json
├── README.md
└── .gitlab-ci.yml
```

---

## Q40. What are GitLab Groups and Subgroups?

**Answer:**

GitLab Groups organize projects and manage users and permissions.

Subgroups allow groups to be organized hierarchically.

Example:

```text
Company
│
├── Engineering
│   │
│   ├── Frontend
│   │   ├── expense-frontend
│   │   └── admin-dashboard
│   │
│   ├── Backend
│   │   ├── authentication-api
│   │   └── payment-api
│   │
│   └── DevOps
│       └── infrastructure
│
└── Marketing
```

Groups can simplify permission management across multiple projects.

---

## Q41. What is the difference between GitLab Project and Group?

| Project | Group |
|---|---|
| Contains a repository and project workflows | Organizes projects and subgroups |
| Manages project-specific settings | Manages users and group-level settings |
| Contains Issues and Merge Requests | Can contain multiple projects |
| Example: `expense-tracker` | Example: `Engineering` |

---

# Section 8: GitLab Merge Requests

## Q42. What is a Merge Request?

**Answer:**

A Merge Request (MR) is GitLab's mechanism for proposing changes from one branch into another.

It supports:

- Code review.
- Discussions.
- Approvals.
- Pipeline results.
- Merge checks.
- Change tracking.

Example:

```text
feature/payment → main
```

A developer creates an MR and requests review from another developer.

After review and successful checks, the changes can be merged.

---

## Q43. What are GitLab Merge Request Approvals?

**Answer:**

Merge Request approvals require designated reviewers to approve proposed changes before merging.

Example:

```text
Merge Request
│
├── Developer Review: Approved
├── Team Lead Review: Approved
├── Pipeline: Passed
└── Merge: Allowed
```

Approval rules and their availability depend on GitLab edition, tier, and configuration.

---

## Q44. What is a GitLab Merge Train?

**Answer:**

A Merge Train helps integrate multiple Merge Requests into a target branch while checking them against the expected combined branch state.

It is useful when multiple developers are merging changes into a busy branch.

Without careful integration checks, two individually passing MRs might fail when combined.

A merge train helps validate the queued changes in sequence.

---

## Q45. What is a GitLab Merge Request Pipeline?

**Answer:**

A Merge Request Pipeline is a CI/CD pipeline associated with a Merge Request.

It can run validation such as:

- Linting.
- Unit tests.
- Integration tests.
- Builds.
- Security checks.

Example:

```text
Create Merge Request
        |
        v
   Pipeline Starts
        |
        v
    Run Tests
        |
        v
   Build Project
        |
        v
  Review Results
        |
        v
      Merge
```

---

# Section 9: GitLab CI/CD and Runners

## Q46. What is GitLab CI/CD?

**Answer:**

GitLab CI/CD is GitLab's built-in automation system for continuous integration, delivery, and deployment.

The configuration is usually stored in:

```text
.gitlab-ci.yml
```

It can automate:

- Building applications.
- Running tests.
- Code quality checks.
- Security scans.
- Package publishing.
- Deployment.

---

## Q47. What are the main components of GitLab CI/CD?

| Component | Description |
|---|---|
| Pipeline | Complete CI/CD execution |
| Stage | Logical phase of a pipeline |
| Job | Individual unit of work |
| Runner | Executes jobs |
| Executor | Defines the environment used by a runner |
| Artifact | Output preserved from a job |
| Cache | Reusable files used to improve performance |
| Variable | Configuration value used by jobs |

### Example Pipeline

```text
Pipeline
│
├── Build Stage
│   └── Build Job
│
├── Test Stage
│   ├── Unit Test Job
│   └── Integration Test Job
│
└── Deploy Stage
    └── Deploy Job
```

---

## Q48. What is a GitLab Runner?

**Answer:**

A GitLab Runner is an application that executes CI/CD jobs.

Runners can be registered and configured at different levels, depending on the GitLab environment and permissions.

Examples:

- Instance Runner.
- Group Runner.
- Project Runner.

A runner can use different executors.

### Common Executors

| Executor | Description |
|---|---|
| Shell | Runs jobs directly in a shell environment |
| Docker | Runs jobs inside Docker containers |
| Kubernetes | Runs jobs using Kubernetes |
| Docker Autoscaler | Dynamically provisions Docker execution capacity through supported configurations |

The available executor choices depend on the Runner version and setup.

---

## Q49. What is the difference between GitLab Runner and Executor?

**Answer:**

A Runner is the service or agent that receives and executes jobs.

An Executor defines how and where a job runs.

Example:

```text
GitLab CI/CD
      |
      v
 GitLab Runner
      |
      v
   Executor
      |
      v
  Job Environment
```

A Runner configured with the Docker executor runs jobs inside Docker containers.

---

## Q50. What is a GitLab CI/CD Pipeline?

**Answer:**

A Pipeline is a collection of jobs that GitLab executes according to its configuration.

Example `.gitlab-ci.yml`:

```yaml
stages:
  - build
  - test
  - deploy

build:
  stage: build
  script:
    - npm ci
    - npm run build

test:
  stage: test
  script:
    - npm test

deploy:
  stage: deploy
  script:
    - echo "Deploying application"
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
```

This pipeline contains three stages:

1. Build.
2. Test.
3. Deploy.

By default, later stages run after earlier stages complete successfully.

---

## Q51. What is the difference between GitLab `stages` and `needs`?

**Answer:**

Stages define broad pipeline phases.

`needs` defines dependencies between jobs and can allow jobs to run as soon as their dependencies are complete, rather than waiting for an entire previous stage.

Example:

```yaml
stages:
  - build
  - test
  - deploy

build_frontend:
  stage: build
  script:
    - echo "Building frontend"

build_backend:
  stage: build
  script:
    - echo "Building backend"

test_frontend:
  stage: test
  needs:
    - build_frontend
  script:
    - echo "Testing frontend"

deploy_frontend:
  stage: deploy
  needs:
    - test_frontend
  script:
    - echo "Deploying frontend"
```

This allows more flexible dependency-based scheduling.

---

## Q52. What is the difference between Cache and Artifacts in GitLab CI/CD?

**Answer:**

### Cache

Cache is primarily used to reuse dependencies and files across job executions.

Example:

```yaml
cache:
  paths:
    - node_modules/
```

### Artifacts

Artifacts preserve job outputs and can be passed to later jobs or downloaded.

Example:

```yaml
build:
  stage: build
  script:
    - npm ci
    - npm run build
  artifacts:
    paths:
      - dist/
```

### Comparison

| Cache | Artifacts |
|---|---|
| Improves execution speed | Preserves job outputs |
| Reuses dependencies | Shares build files and reports |
| May be reused across pipelines | Has defined retention and availability settings |
| Not a reliable source of build truth | Useful for pipeline outputs |

---

## Q53. What are GitLab CI/CD Variables?

**Answer:**

Variables provide configuration values to jobs.

Example:

```yaml
deploy:
  script:
    - echo "Deploying to $DEPLOY_ENV"
```

Variables can be defined at different levels, including:

- Instance.
- Group.
- Project.
- Pipeline.
- Job.

Sensitive values should be configured using protected and masked variables where appropriate.

Avoid printing credentials in logs.

---

# Section 10: GitLab DevSecOps

## Q54. What is DevSecOps?

**Answer:**

DevSecOps integrates security practices into the entire software development and delivery lifecycle.

Traditional development workflow:

```text
Development
     |
     v
Testing
     |
     v
Deployment
     |
     v
Security Review
```

DevSecOps workflow:

```text
Plan
 |
 v
Develop
 |
 v
Build
 |
 v
Test
 |
 v
Security Scanning
 |
 v
Deploy
 |
 v
Monitor
```

Security is incorporated continuously rather than being postponed until the end.

---

## Q55. What security scanning capabilities does GitLab provide?

**Answer:**

GitLab offers several security scanning capabilities, depending on the product tier and configuration.

| Security Capability | Purpose |
|---|---|
| SAST | Static Application Security Testing |
| DAST | Dynamic Application Security Testing |
| Dependency Scanning | Identifies vulnerable dependencies |
| Secret Detection | Identifies exposed secrets |
| Container Scanning | Finds vulnerabilities in container images |
| IaC Scanning | Identifies infrastructure configuration issues |
| Vulnerability Management | Helps track and manage security findings |

### Example

A Node.js application might use:

```text
Express
MongoDB
JWT
Cloudinary
```

A security pipeline can check for:

- Vulnerable npm dependencies.
- Hardcoded credentials.
- Insecure application code.
- Vulnerable container images.
- Misconfigured infrastructure.

---

## Q56. What is the difference between SAST and DAST?

**Answer:**

### SAST

Static Application Security Testing analyzes source code without executing the application in the normal way.

It can identify issues such as:

- SQL injection patterns.
- Insecure coding practices.
- Unsafe data handling.

### DAST

Dynamic Application Security Testing tests a running application.

It can identify issues such as:

- Runtime vulnerabilities.
- Authentication weaknesses.
- Security misconfigurations.
- Exposed application endpoints.

### Comparison

| SAST | DAST |
|---|---|
| Analyzes source code | Tests running application |
| Usually performed during development/build | Usually performed against deployed test environments |
| Does not require a fully running application | Requires an accessible running application |
| Finds code-level weaknesses | Finds runtime-visible weaknesses |

Both are complementary.

---

# Section 11: GitHub vs GitLab Advanced Comparison

## Q57. Compare GitHub Actions and GitLab CI/CD.

| Feature | GitHub Actions | GitLab CI/CD |
|---|---|---|
| Configuration | `.github/workflows/*.yml` | `.gitlab-ci.yml` |
| Main unit | Workflow | Pipeline |
| Execution unit | Job | Job |
| Smaller execution unit | Step | Script command |
| Execution environment | Runner | Runner |
| Dependencies | `needs` | `needs` |
| Reusable automation | Actions and reusable workflows | Includes and CI/CD components |
| Artifacts | Workflow artifacts | Job artifacts |
| Cache | Actions cache | GitLab cache |

Both platforms support advanced pipelines and deployment automation.

---

## Q58. Compare GitHub Organizations and GitLab Groups.

| GitHub Organizations | GitLab Groups |
|---|---|
| Organize repositories and teams | Organize projects and subgroups |
| Can contain teams | Can contain subgroups |
| Manage access to repositories | Manage access to projects |
| Support organization-level policies | Support group-level policies |

---

## Q59. Compare GitHub Apps and GitLab Integrations.

**Answer:**

GitHub Apps provide a formal application integration model with installation-based access and fine-grained permissions.

GitLab supports integrations through several mechanisms, including:

- Project and group integrations.
- OAuth applications.
- Access tokens.
- REST API.
- Webhooks.

The exact integration model depends on the use case.

---

## Q60. Which is better: GitHub or GitLab?

**Answer:**

There is no universal winner.

The correct choice depends on the organization's workflow, infrastructure, security requirements, and existing ecosystem.

### Choose GitHub when:

- You prioritize GitHub's collaboration ecosystem.
- You work heavily with open-source projects.
- You use GitHub Actions and its marketplace.
- You need GitHub Apps and integrations.
- Your organization already uses GitHub.

### Choose GitLab when:

- You prefer an integrated DevSecOps platform.
- You need GitLab's built-in CI/CD workflows.
- You want GitLab Self-Managed.
- You use GitLab's project and group hierarchy.
- Your organization already uses GitLab.

Both are suitable for professional software development.

---

# Section 12: Real-World Interview Scenarios

## Q61. How would you design a CI/CD pipeline for a Next.js application?

**Answer:**

I would divide the workflow into these stages:

```text
Developer Push
      |
      v
   CI Pipeline
      |
      v
Install Dependencies
      |
      v
Lint and Type Check
      |
      v
   Run Tests
      |
      v
  Build Next.js
      |
      v
 Code Review
      |
      v
 Merge to Main
      |
      v
 Deployment
```

Example GitHub Actions workflow:

```yaml
name: Next.js CI

on:
  pull_request:
    branches:
      - main

  push:
    branches:
      - main

jobs:
  build:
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
        run: npm run lint

      - name: Type Check
        run: npx tsc --noEmit

      - name: Test
        run: npm test

      - name: Build
        run: npm run build
```

The scripts must exist in `package.json`, and the Node.js version should match the project's supported version.

---

## Q62. How would you implement CI/CD for a Node.js backend?

**Answer:**

A professional pipeline should:

1. Check out code.
2. Install dependencies.
3. Run linting.
4. Run tests.
5. Build or package the application if required.
6. Scan dependencies.
7. Deploy to a staging environment.
8. Run smoke tests.
9. Promote to production after required approvals.

Example:

```text
Push to Feature Branch
        |
        v
    Run Lint
        |
        v
    Run Tests
        |
        v
    Build
        |
        v
  Create Pull Request
        |
        v
     Merge Main
        |
        v
  Deploy to Staging
        |
        v
   Smoke Testing
        |
        v
  Production Approval
        |
        v
  Deploy Production
```

Deployment credentials should be stored securely and production deployment should use restricted permissions.

---

## Q63. A GitHub Actions workflow is failing. How would you debug it?

**Answer:**

I would follow a structured troubleshooting process.

### Step 1: Open the Failed Workflow

Inspect the Actions tab and select the failed run.

### Step 2: Identify the Failed Job

Determine whether the issue is in:

- Checkout.
- Dependency installation.
- Build.
- Tests.
- Deployment.

### Step 3: Inspect Logs

Look for the first meaningful error rather than only the final failure message.

### Step 4: Reproduce Locally

Run the same command locally when possible.

```bash
npm ci
npm test
npm run build
```

### Step 5: Check Configuration

Verify:

- Node.js version.
- Environment variables.
- Secrets.
- Permissions.
- Working directory.
- Dependency versions.

### Step 6: Fix and Re-run

Commit the fix and verify the workflow again.

---

## Q64. A GitLab pipeline is stuck in Pending. What could be the reason?

**Answer:**

Possible reasons:

1. No available Runner.
2. Runner is offline.
3. Runner does not match the job's tags.
4. Runner is not allowed to execute protected-branch jobs.
5. Runner has insufficient capacity.
6. Runner configuration or permissions are incorrect.

Check:

- Project Runner settings.
- Group and instance Runner availability.
- Runner status.
- Job tags.
- Runner logs.
- Protected Runner configuration.

---

## Q65. How would you secure a GitHub repository for a production project?

**Answer:**

I would configure:

1. Private repository access where appropriate.
2. Least-privilege team permissions.
3. Branch protection or rulesets.
4. Required Pull Request reviews.
5. Required CI status checks.
6. Secret scanning and push protection where available.
7. Dependency vulnerability alerts.
8. Code scanning.
9. Secure GitHub Actions permissions.
10. Credential rotation.
11. Signed commits where appropriate.
12. Auditing of access and repository activity.

---

## Q66. How would you manage multiple environments in CI/CD?

**Answer:**

A typical application may have:

```text
Development
     |
     v
Staging
     |
     v
Production
```

Each environment should have separate configuration.

Example:

| Environment | Purpose |
|---|---|
| Development | Active development |
| Staging | Pre-production validation |
| Production | Live application |

Use environment-specific variables and secrets.

For GitHub Actions, GitHub Environments can support:

- Environment-specific secrets.
- Deployment protection rules.
- Required reviewers, where configured.
- Deployment history.

For GitLab, use environments and deployment-related CI/CD configuration.

---

# Section 13: Additional Advanced Interview Questions

## Q67. What is GitHub Codespaces?

**Answer:**

GitHub Codespaces provides cloud-hosted development environments.

Developers can open a repository in a configured environment without manually setting up every dependency on their local machine.

It supports:

- VS Code-based development.
- Development containers.
- Port forwarding.
- Environment configuration.
- Codespaces secrets.

---

## Q68. What is GitHub Copilot?

**Answer:**

GitHub Copilot is an AI-powered coding assistant.

It can help with:

- Code completion.
- Code generation.
- Explaining code.
- Refactoring.
- Test generation.
- Coding assistance in supported environments.

Developers should review generated code for correctness, security, licensing, and maintainability.

---

## Q69. What is GitLab Self-Managed?

**Answer:**

GitLab Self-Managed allows an organization to host and operate GitLab on its own infrastructure.

Possible infrastructure includes:

- Virtual machines.
- Physical servers.
- Cloud infrastructure.
- Supported containerized deployment configurations.

Advantages include greater infrastructure and operational control.

However, the organization becomes responsible for:

- Installation.
- Upgrades.
- Backups.
- Monitoring.
- Security.
- Availability.
- Infrastructure maintenance.

---

## Q70. What is GitLab Container Registry?

**Answer:**

GitLab Container Registry allows you to store and manage container images associated with GitLab projects.

Example:

```bash
docker build -t registry.example.com/group/project/app:1.0 .
```

Authenticate:

```bash
docker login registry.example.com
```

Push:

```bash
docker push registry.example.com/group/project/app:1.0
```

It is commonly used in container-based CI/CD workflows.

---

## Q71. What is GitHub Packages?

**Answer:**

GitHub Packages is a package-hosting service integrated with GitHub.

It supports package ecosystems such as:

- npm.
- Maven.
- NuGet.
- RubyGems.
- Docker/OCI images through GitHub Container Registry.

It allows teams to publish, store, and consume packages.

---

## Q72. What is the difference between GitHub Pages and GitLab Pages?

**Answer:**

Both provide static website hosting.

| GitHub Pages | GitLab Pages |
|---|---|
| GitHub static site hosting | GitLab static site hosting |
| Commonly used for documentation and project websites | Commonly used for documentation and static project websites |
| Integrates with GitHub repositories | Integrates with GitLab projects and CI/CD |
| Supports static-site workflows | Supports static-site workflows |

Neither is a general-purpose backend hosting platform.

---

# Section 14: Important GitHub and GitLab Commands

## GitHub CLI Commands

GitHub CLI is called `gh`.

Check version:

```bash
gh --version
```

Authenticate:

```bash
gh auth login
```

Create repository:

```bash
gh repo create
```

Clone repository:

```bash
gh repo clone OWNER/REPO
```

View repository:

```bash
gh repo view
```

List Pull Requests:

```bash
gh pr list
```

Create Pull Request:

```bash
gh pr create
```

View Issues:

```bash
gh issue list
```

Create Issue:

```bash
gh issue create
```

List workflows:

```bash
gh workflow list
```

View workflow runs:

```bash
gh run list
```

---

## GitLab CLI Commands

GitLab's official CLI is called `glab`.

Check version:

```bash
glab --version
```

Authenticate:

```bash
glab auth login
```

Clone repository:

```bash
glab repo clone GROUP/PROJECT
```

Create an issue:

```bash
glab issue create
```

List issues:

```bash
glab issue list
```

Create a Merge Request:

```bash
glab mr create
```

List Merge Requests:

```bash
glab mr list
```

View pipelines:

```bash
glab pipeline list
```

View jobs:

```bash
glab ci list
```

Exact command options can vary by CLI version.

---

# Section 15: Final Knowledge Assessment

Try answering these questions without looking at the notes.

### Part A: GitHub Fundamentals

1. What is GitHub?
2. What is the difference between Git and GitHub?
3. What is a GitHub Repository?
4. What is the difference between Fork and Clone?
5. What is a GitHub Organization?
6. What is a README?
7. What are GitHub Issues?
8. What are GitHub Milestones?
9. What are GitHub Projects?
10. What are GitHub Labels?

### Part B: Pull Requests

11. What is a Pull Request?
12. What is the difference between Pull Request and Merge Request?
13. What are the three GitHub PR merge methods?
14. What is Branch Protection?
15. What is CODEOWNERS?
16. What is a Draft Pull Request?
17. What are Status Checks?
18. What is a Merge Conflict in a Pull Request?

### Part C: GitHub Actions

19. What is GitHub Actions?
20. What is a Workflow?
21. What is a Job?
22. What is a Step?
23. What is a Runner?
24. What is the difference between GitHub-hosted and self-hosted runners?
25. What is the purpose of `needs`?
26. What are GitHub Actions Secrets?
27. What are Artifacts?
28. What is the difference between Cache and Artifacts?

### Part D: APIs and Security

29. What is GitHub REST API?
30. What is GraphQL API?
31. What is a Webhook?
32. How do you validate a GitHub webhook?
33. What is the difference between GitHub Apps and OAuth Apps?
34. What is a Personal Access Token?
35. What is Dependabot?
36. What is CodeQL?
37. What is Secret Scanning?

### Part E: GitLab

38. What is GitLab?
39. What is a GitLab Project?
40. What is the difference between Project and Group?
41. What are Subgroups?
42. What is a Merge Request?
43. What is a Merge Train?
44. What is GitLab CI/CD?
45. What is `.gitlab-ci.yml`?
46. What is a GitLab Runner?
47. What is an Executor?
48. What is the difference between Cache and Artifacts?
49. What is SAST?
50. What is DAST?

### Part F: Practical Scenarios

51. How would you design a CI/CD pipeline for Next.js?
52. How would you secure a production repository?
53. How would you debug a failed GitHub Actions workflow?
54. Why might a GitLab pipeline remain Pending?
55. How would you manage development, staging, and production?
56. What is the difference between GitHub Actions and GitLab CI/CD?
57. How would you implement automated security scanning?
58. How would you manage a large team using GitHub or GitLab?
59. How would you recover from a failed deployment?
60. Which platform would you choose for a new enterprise project, and why?

---

# Phase 90: Final Revision

| Concept | Key Point |
|---|---|
| GitHub | Git hosting and collaboration platform |
| GitLab | Integrated DevSecOps platform |
| Fork | Creates a hosted repository copy |
| Clone | Creates a local repository copy |
| Organization | GitHub account for team and repository management |
| Group | GitLab structure for managing projects and users |
| Pull Request | GitHub proposed code change |
| Merge Request | GitLab proposed code change |
| Branch Protection | Controls branch modification |
| CODEOWNERS | Defines code ownership |
| GitHub Actions | GitHub automation and CI/CD |
| Workflow | Complete automation process |
| Job | Group of workflow steps |
| Runner | Executes automation jobs |
| Artifact | Preserved workflow output |
| Cache | Reuses files to improve performance |
| Webhook | Sends event notifications to external systems |
| GitHub App | Installation-based GitHub integration |
| Dependabot | Dependency vulnerability and update management |
| CodeQL | Source-code security analysis |
| GitLab CI/CD | GitLab automation and deployment system |
| GitLab Runner | Executes CI/CD jobs |
| SAST | Static source-code security testing |
| DAST | Dynamic application security testing |
| DevSecOps | Integrating security throughout software delivery |

---

# Phase 90 Completed

You have now completed GitHub and GitLab interview preparation, including repository management, collaboration, CI/CD, APIs, security, and production scenarios.

## Next: Phase 91 – Git Command Mastery

We will focus on practical mastery of Git commands:

1. Essential Git Commands.
2. Advanced Git Commands.
3. Branching Commands.
4. Merge and Rebase Commands.
5. Remote Repository Commands.
6. Reset, Restore, and Revert.
7. Stash and Cherry-Pick.
8. Reflog and Recovery.
9. Git Plumbing Commands.
10. Git Configuration.
11. Git Debugging Commands.
12. Real-World Command Exercises.
13. Git Command Interview Challenges.