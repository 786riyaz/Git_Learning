# Phase 93: GitHub Mastery – Complete Guide

In Phase 92, we studied Git branching and merging in depth.

Now we will focus on **GitHub**, a platform used by software development teams to host Git repositories, collaborate on projects, review code, automate workflows, manage deployments, and maintain software security.

This phase goes beyond basic repository creation and GitHub usage. We will explore the features and workflows used by professional development teams.

## Learning Objectives

By the end of this phase, you should understand:

1. GitHub architecture and ecosystem.
2. Repository administration.
3. Organizations and teams.
4. Advanced Pull Request management.
5. Branch protection and rulesets.
6. GitHub Actions.
7. CI/CD pipelines.
8. GitHub Environments and deployments.
9. GitHub API.
10. GitHub Apps and webhooks.
11. GitHub security features.
12. GitHub CLI.
13. Open-source contribution.
14. Professional GitHub workflows.
15. Practical project implementation.

---

# Section 1: GitHub Architecture and Fundamentals

## Q1. What is GitHub?

GitHub is a cloud-based platform built around Git.

It provides tools for:

- Source code hosting.
- Version control collaboration.
- Code review.
- Issue tracking.
- Project management.
- CI/CD automation.
- Software security.
- Package management.
- Documentation.
- Open-source development.

Git and GitHub are different things.

| Git | GitHub |
|---|---|
| Version control system | Git hosting and collaboration platform |
| Runs locally | Primarily cloud-based |
| Tracks project history | Hosts repositories and collaboration tools |
| Works without internet | Requires network access for cloud operations |
| Command-line tool | Web interface, APIs, CLI and integrations |

For example:

You can use Git locally without GitHub.

But GitHub uses Git to manage repository history.

---

## Q2. What is a GitHub Repository?

A GitHub repository is a project space that stores source code, Git history, documentation, and other project-related information.

Example:

```text
expense-tracker/
│
├── frontend/
├── backend/
├── config/
├── tests/
├── package.json
├── README.md
├── LICENSE
└── .gitignore
```

A GitHub repository can contain:

- Git commits.
- Branches.
- Tags.
- Releases.
- Pull Requests.
- Issues.
- Discussions.
- Actions workflows.
- Security configuration.
- Documentation.

### Repository Types

| Type | Description |
|---|---|
| Public | Accessible publicly |
| Private | Accessible only to authorized users |
| Internal | Available within an eligible GitHub organization |

**Important:** Internal repositories are an organization-level feature, not a repository visibility option available to every personal account.

---

## Q3. What is the difference between a Fork and a Clone?

These concepts are frequently confused.

### Fork

A fork creates a separate GitHub repository under another account or organization.

Example:

```text
Original Repository:
github.com/company/project

Your Fork:
github.com/your-account/project
```

Your fork is hosted on GitHub.

### Clone

Clone downloads a repository to your local machine.

```bash
git clone https://github.com/company/project.git
```

This creates a local working copy.

### Comparison

| Fork | Clone |
|---|---|
| Creates a GitHub-side repository copy | Creates a local repository copy |
| Used for independent contribution | Used for local development |
| Hosted on GitHub | Stored on your computer |
| Does not automatically create a local working copy | Downloads repository history and files |

You can fork a repository and then clone your fork.

---

# Section 2: GitHub Repository Administration

## Q4. How do you create a GitHub repository?

You can create a repository using GitHub's web interface.

General steps:

1. Sign in to GitHub.
2. Select the New Repository option.
3. Enter a repository name.
4. Add a description.
5. Choose visibility.
6. Optionally initialize it with a README.
7. Add a `.gitignore` template if needed.
8. Select a license if appropriate.
9. Create the repository.

You can then connect an existing local repository:

```bash
git remote add origin https://github.com/username/expense-tracker.git
git branch -M main
git push -u origin main
```

---

## Q5. What is the purpose of README.md?

README.md is the primary documentation file displayed on a repository's main page.

A professional README should explain:

- What the project does.
- Why it exists.
- Technologies used.
- Installation steps.
- Configuration.
- Environment variables.
- How to run the project.
- API documentation.
- Screenshots, where useful.
- Contribution instructions.
- License.

Example:

```markdown
# Expense Tracker

A full-stack application for managing personal expenses.

## Tech Stack

- Next.js
- Node.js
- Express.js
- MongoDB

## Installation

npm install

## Development

npm run dev

## Environment Variables

Create a .env file and configure the required variables.

## Features

- User authentication
- Expense management
- Dashboard
- Monthly reports
```

**Best Practice:** A README should help a new developer understand and run your project without needing to ask you basic setup questions.

---

## Q6. What is a GitHub Release?

A GitHub Release represents a packaged version of your software.

Example:

```text
v1.0.0
v1.1.0
v1.2.0
v2.0.0
```

A release can include:

- Version tag.
- Release notes.
- Changelog.
- Downloadable assets.
- Compiled binaries.
- Source code archives.

Example:

```bash
git tag -a v1.0.0 -m "First stable release"
git push origin v1.0.0
```

You can then create a GitHub Release associated with that tag.

### Tag vs Release

| Tag | Release |
|---|---|
| Git reference to a specific commit | GitHub release-management feature |
| Exists in Git | Exists as GitHub platform metadata |
| Identifies a version or point in history | Provides release notes and downloadable assets |
| Can exist without a GitHub Release | Usually references a Git tag |

---

## Q7. What is GitHub Pages?

GitHub Pages is a hosting service for static websites.

It can host:

- HTML.
- CSS.
- JavaScript.
- Static documentation.
- Static site generator output.

Example:

```text
username.github.io
```

Common use cases:

- Developer portfolios.
- Documentation websites.
- Project landing pages.
- Static demos.

**Limitation:** GitHub Pages is static hosting. It does not directly run your Node.js Express backend or execute server-side application code.

---

# Section 3: GitHub Organizations and Teams

## Q8. What is a GitHub Organization?

A GitHub Organization is a shared account for managing repositories, members, teams, and permissions.

Example:

```text
company/
│
├── frontend-project
├── backend-project
├── mobile-project
└── documentation
```

Organizations are useful for:

- Companies.
- Development teams.
- Open-source communities.
- Educational institutions.

---

## Q9. What are GitHub Teams?

Teams allow organizations to group members and assign repository permissions.

Example:

```text
Organization: Tech Company

Teams:
│
├── Frontend Team
│   ├── Developer A
│   └── Developer B
│
├── Backend Team
│   ├── Developer C
│   └── Developer D
│
└── DevOps Team
    ├── Developer E
    └── Developer F
```

Instead of granting permissions individually, you can manage permissions at the team level.

---

## Q10. What are GitHub Repository Permissions?

GitHub provides different permission levels.

Common repository roles include:

| Role | Typical Capabilities |
|---|---|
| Read | View and clone repository |
| Triage | Manage issues and Pull Requests without write access to code |
| Write | Push changes and contribute |
| Maintain | Manage repository without certain sensitive administrative permissions |
| Admin | Full repository administration |

The exact capabilities depend on repository settings and organization policies.

### Example

Suppose your organization has:

- Two frontend developers.
- Three backend developers.
- One DevOps engineer.

You can assign permissions based on each team's responsibilities.

This is more manageable than individually granting every person access to every repository.

---

# Section 4: GitHub Pull Request Mastery

## Q11. What is a Pull Request?

A Pull Request (PR) is a GitHub collaboration feature used to propose changes from one branch into another.

Example:

```text
feature/login → main
```

A Pull Request allows developers to:

- Review code.
- Discuss implementation.
- Suggest modifications.
- Run automated tests.
- Check security results.
- Approve or request changes.
- Merge code.

### Typical Workflow

```text
Developer
   |
   v
Create Feature Branch
   |
   v
Make Changes
   |
   v
Push to GitHub
   |
   v
Create Pull Request
   |
   v
Code Review
   |
   v
Automated Checks
   |
   v
Approval
   |
   v
Merge into Main
```

---

## Q12. What are the different Pull Request states?

Common Pull Request states include:

| State | Meaning |
|---|---|
| Open | PR is active and awaiting review or integration |
| Draft | Work is not ready for final review |
| Closed | PR has been closed |
| Merged | Changes have been integrated |

A draft PR is useful when you want early feedback without indicating that the work is ready for final approval.

---

## Q13. What is a Draft Pull Request?

A Draft Pull Request indicates that the implementation is still in progress.

Example:

You are implementing authentication in a Next.js application.

You have completed:

- Login UI.
- Registration UI.

But you still need:

- Backend integration.
- Validation.
- Unit tests.

You can create a draft PR to get early feedback.

When ready, convert it into a regular PR.

---

## Q14. What is a Pull Request Review?

A Pull Request review allows another developer to evaluate proposed changes.

Common review outcomes:

1. Comment – Provide feedback without a formal approval decision.
2. Approve – Indicate that the changes are acceptable.
3. Request Changes – Identify changes that should be addressed.

### Example Review

Developer submits:

```javascript
function calculateTotal(price, tax) {
    return price + tax;
}
```

Reviewer comments:

```text
Please validate the input values before performing calculations.
```

Developer updates the code:

```javascript
function calculateTotal(price, tax) {
    if (typeof price !== "number" || typeof tax !== "number") {
        throw new TypeError("Price and tax must be numbers");
    }

    return price + tax;
}
```

The reviewer can then inspect the updated changes.

---

## Q15. What is a Pull Request Review Comment?

A review comment is feedback associated with a particular file or line in a Pull Request.

It may be used to:

- Identify bugs.
- Suggest improvements.
- Ask questions.
- Recommend better implementation.
- Highlight security concerns.

### Best Practice

Review the implementation, not the developer.

Prefer:

```text
This query may be vulnerable to SQL injection.
Could we use parameterized queries here?
```

Avoid personal or disrespectful comments.

---

## Q16. What are the different Pull Request merge methods?

GitHub provides three common merge methods.

### 1. Merge Commit

Creates a merge commit that preserves the branch integration history.

```text
A ---- B -------- M
       \          /
        C ---- D
```

### 2. Squash and Merge

Combines the Pull Request's changes into one commit on the base branch.

```text
A ---- B ---- S
```

### 3. Rebase and Merge

Replays the Pull Request commits onto the base branch without creating a merge commit.

```text
A ---- B ---- C' ---- D'
```

### Comparison

| Method | Merge Commit | Preserves Individual PR Commits on Base |
|---|---|---|
| Merge Commit | Yes | Yes |
| Squash and Merge | No | No; combined into one commit |
| Rebase and Merge | No | Yes, as replayed commits with new identities |

The repository administrator can control which merge methods are available.

---

# Section 5: Branch Protection and Rulesets

## Q17. What is Branch Protection?

Branch protection is a collection of rules that restrict certain actions on important branches.

For example, you might want to prevent developers from directly pushing changes to `main`.

Instead, they must create Pull Requests.

Typical protections include:

- Require Pull Requests.
- Require approvals.
- Require status checks.
- Require resolved conversations.
- Restrict force pushes.
- Restrict branch deletion.
- Require signed commits, where configured.

---

## Q18. What is a GitHub Ruleset?

Rulesets allow repository or organization administrators to define rules for branches and tags.

For example:

```text
Ruleset: Production Branch Protection

Target:
main

Rules:
- Require Pull Request
- Require 2 Approvals
- Require CI Tests
- Require Code Review
- Block Force Push
- Restrict Deletion
```

Rulesets provide centralized and flexible repository governance.

### Branch Protection vs Rulesets

| Branch Protection Rules | Rulesets |
|---|---|
| Traditional branch protection configuration | More flexible rule-management system |
| Configured around protected branches | Can target branches and tags |
| Established protection mechanism | Supports layered rules and organization-level governance |
| Useful for individual branch protection | Useful for centralized policies |

---

## Q19. What are Required Status Checks?

Required status checks prevent changes from being integrated until specified automated checks pass.

Example:

```text
Pull Request Checks

✓ ESLint
✓ TypeScript Check
✓ Unit Tests
✓ Build
✗ Integration Tests
```

The PR cannot be merged while a required check is failing.

This helps prevent broken code from entering protected branches.

---

## Q20. What is CODEOWNERS?

`CODEOWNERS` is a file used to specify people or teams responsible for reviewing particular parts of a repository.

Example:

Create:

```text
.github/CODEOWNERS
```

Add:

```text
# Default owners
* @company/maintainers

# Frontend
/frontend/ @company/frontend-team

# Backend
/backend/ @company/backend-team

# CI/CD
/.github/workflows/ @company/devops-team
```

Now GitHub can automatically request reviews from the specified owners when relevant files change.

**Important:** CODEOWNERS review requirements must be configured through repository rules if you want them to block merging.

---

# Section 6: GitHub Actions Mastery

## Q21. What is GitHub Actions?

GitHub Actions is GitHub's automation and CI/CD platform.

It can automate tasks such as:

- Running tests.
- Building applications.
- Checking code quality.
- Publishing packages.
- Deploying applications.
- Running scheduled jobs.
- Automating repository maintenance.

For example, whenever someone pushes code to `main`, GitHub Actions can automatically:

1. Install dependencies.
2. Run ESLint.
3. Run tests.
4. Build a Next.js application.
5. Deploy the application if all checks pass.

---

## Q22. What is a Workflow?

A workflow is an automated process defined in a YAML file.

Workflows are stored in:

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
    └── security.yml
```

A repository can contain multiple workflows.

---

## Q23. What is a Workflow Trigger?

A trigger determines when a workflow runs.

Example:

```yaml
name: CI Pipeline

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main
```

This workflow runs when:

- Code is pushed to main.
- A Pull Request targets main.

Other common triggers include:

```yaml
on:
  workflow_dispatch:
```

Manual execution.

```yaml
on:
  schedule:
    - cron: "0 0 * * *"
```

Scheduled execution.

Other triggers include:

- `release`
- `issues`
- `issue_comment`
- `workflow_call`
- `workflow_run`
- `delete`
- `create`

---

## Q24. What is a Job?

A job is a collection of steps executed on a runner.

Example:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Display Message
        run: echo "Running tests"
```

A workflow can contain multiple jobs.

Example:

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest

  test:
    runs-on: ubuntu-latest

  build:
    runs-on: ubuntu-latest
```

By default, independent jobs can run in parallel.

---

## Q25. What is a Runner?

A runner is the machine that executes a workflow job.

Common GitHub-hosted runner labels include:

```yaml
runs-on: ubuntu-latest
```

```yaml
runs-on: windows-latest
```

```yaml
runs-on: macos-latest
```

You can also configure self-hosted runners.

### GitHub-Hosted vs Self-Hosted Runners

| GitHub-Hosted | Self-Hosted |
|---|---|
| Managed by GitHub | Managed by your organization |
| Easier to configure | Requires infrastructure management |
| Standard runner environments | Customizable environment |
| Usage subject to plan limits and billing | Uses your own infrastructure resources |
| Isolated hosted execution environments | Security depends on your runner configuration |

---

## Q26. What is a Step?

A step is an individual operation inside a job.

Example:

```yaml
steps:
  - name: Checkout
    uses: actions/checkout@v4

  - name: Install Dependencies
    run: npm install

  - name: Run Tests
    run: npm test
```

A step can:

- Execute shell commands using `run`.
- Execute a GitHub Action using `uses`.

---

## Q27. What is an Action?

An Action is a reusable unit of automation.

Example:

```yaml
- name: Checkout Repository
  uses: actions/checkout@v4
```

This uses the official checkout action.

Other examples include:

```yaml
uses: actions/setup-node@v4
```

```yaml
uses: actions/cache@v4
```

Actions can be:

- Official GitHub-maintained actions.
- Community actions.
- Custom actions developed by your team.

**Security Best Practice:** Pin third-party actions to a full commit SHA when strict supply-chain security is required. Version tags are convenient but can move.

---

## Q28. What is the difference between Workflow, Job, Step, and Action?

| Component | Meaning |
|---|---|
| Workflow | Complete automation process |
| Job | Group of steps executed on a runner |
| Step | Individual operation |
| Action | Reusable automation component |

Example:

```text
Workflow
   |
   ├── Job: Test
   │      |
   │      ├── Step: Checkout
   │      │      └── Action: checkout
   │      |
   │      └── Step: Run Tests
   │
   └── Job: Build
          |
          ├── Step: Setup Node
          │      └── Action: setup-node
          |
          └── Step: Build Application
```

---

# Section 7: Build a GitHub Actions CI Pipeline

Let's create a practical CI pipeline for a Node.js project.

## Project Structure

```text
expense-tracker/
│
├── src/
├── tests/
├── package.json
├── package-lock.json
└── .github/
    └── workflows/
        └── ci.yml
```

## Step 1: Create the Workflow File

Create:

```text
.github/workflows/ci.yml
```

## Step 2: Add Workflow Configuration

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

      - name: Build Application
        run: npm run build
```

This example assumes that your project has:

- A valid `package-lock.json`.
- A test script in `package.json`.
- A build script in `package.json`.

For an application that does not have tests or a build script, adjust the workflow accordingly.

## Step 3: Push the Workflow

```bash
git add .github/workflows/ci.yml
git commit -m "ci: add Node.js GitHub Actions workflow"
git push origin main
```

## Step 4: Check Workflow Execution

Open your repository.

Navigate to:

```text
Actions → Node.js CI
```

You should see the workflow execution.

Possible outcomes:

```text
✓ Checkout Repository
✓ Setup Node.js
✓ Install Dependencies
✓ Run Tests
✓ Build Application
```

If all steps pass, your CI pipeline is successful.

---

# Section 8: Advanced GitHub Actions Concepts

## Q29. What is a Job Dependency?

A job dependency specifies that one job must finish before another job starts.

Use `needs`.

Example:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Testing"

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - run: echo "Building"
```

Execution:

```text
Test
  |
  v
Build
```

Without `needs`, independent jobs normally run in parallel.

---

## Q30. What is a Matrix Strategy?

A matrix strategy allows the same job to run across multiple configurations.

Example:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [20, 22, 24]

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}

      - run: npm ci
      - run: npm test
```

This runs the tests against three Node.js versions.

Matrix builds are useful for compatibility testing.

---

## Q31. What are Artifacts?

Artifacts are files generated by a workflow that you want to preserve or share between jobs.

Examples:

- Test reports.
- Build output.
- Coverage reports.
- Compiled packages.
- Diagnostic logs.

Example:

```yaml
- name: Upload Build Artifact
  uses: actions/upload-artifact@v4
  with:
    name: build-output
    path: dist/
```

Artifacts can be downloaded from the workflow run.

---

## Q32. What is Caching?

Caching stores reusable data between workflow runs to reduce execution time.

For example, Node.js dependency caching.

```yaml
- uses: actions/setup-node@v4
  with:
    node-version: 22
    cache: npm
```

This configures npm dependency caching through the setup-node action.

### Artifact vs Cache

| Artifact | Cache |
|---|---|
| Stores workflow output | Stores reusable data |
| Used to share build results and reports | Used to speed up future workflow runs |
| Often downloaded or transferred | Automatically restored when a matching key is available |
| Intended to preserve generated output | Intended for reusable dependencies and similar data |

**Important:** Caches are not guaranteed to be available forever. Your workflow must remain correct even when a cache is missed.

---

## Q33. What are GitHub Actions Secrets?

Secrets are encrypted values used to store sensitive information.

Examples:

```text
DATABASE_URL
OPENAI_API_KEY
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
DEPLOY_TOKEN
```

You can add repository secrets through:

```text
Repository
  → Settings
  → Secrets and variables
  → Actions
  → New repository secret
```

Use them in workflows:

```yaml
steps:
  - name: Deploy
    env:
      API_KEY: ${{ secrets.API_KEY }}
    run: node deploy.js
```

### Important Security Rules

- Never hardcode API keys in workflow files.
- Never commit `.env` files containing real secrets.
- Avoid printing secrets in logs.
- Use the minimum required permissions.
- Prefer short-lived credentials through OpenID Connect when supported.

---

## Q34. What is GITHUB_TOKEN?

`GITHUB_TOKEN` is a temporary authentication token that GitHub automatically provides to workflows.

Example:

```yaml
permissions:
  contents: read
  pull-requests: write
```

A workflow can use it for supported GitHub API operations.

Example:

```yaml
- name: Display Repository
  env:
    GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
  run: gh repo view
```

The token's permissions should be restricted to what the workflow actually needs.

---

## Q35. What is OpenID Connect (OIDC) in GitHub Actions?

OIDC allows GitHub Actions to authenticate with supported cloud providers without storing long-lived cloud credentials as GitHub secrets.

Example:

```text
GitHub Actions
      |
      v
OIDC Identity Token
      |
      v
Cloud Provider
      |
      v
Temporary Credentials
      |
      v
Deploy Application
```

Benefits:

- Avoids long-lived cloud access keys.
- Supports temporary credentials.
- Enables identity-based access.
- Reduces credential-management risk.

This is particularly useful when deploying applications to AWS, Azure, or Google Cloud.

---

# Section 9: GitHub Environments and Deployment

## Q36. What are GitHub Environments?

GitHub Environments represent deployment targets.

Common environments:

```text
Development
Staging
Production
```

Each environment can have its own:

- Secrets.
- Variables.
- Deployment protection rules.
- Required reviewers, where supported by the plan and configuration.
- Deployment history.

Example:

```text
GitHub Repository
       |
       v
GitHub Actions
       |
       ├── Development
       |
       ├── Staging
       |
       └── Production
```

---

## Q37. What are Deployment Protection Rules?

Deployment protection rules control when a workflow is allowed to deploy to an environment.

For example:

```text
Production Deployment

Required:
- Successful CI
- Approval from authorized reviewer
- Correct deployment branch
```

This helps prevent accidental production deployments.

---

## Q38. How do you use an Environment in a workflow?

Example:

```yaml
name: Production Deployment

on:
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest

    environment: production

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Deploy
        run: echo "Deploying to production"
```

The job references the `production` environment.

Configure the environment in:

```text
Repository
  → Settings
  → Environments
```

---

# Section 10: GitHub API Mastery

## Q39. What is the GitHub REST API?

The GitHub REST API allows applications to interact programmatically with GitHub.

You can use it to:

- Create repositories.
- Retrieve repository information.
- List Pull Requests.
- Create issues.
- Manage releases.
- Access workflow runs.
- Manage supported repository settings.

Official documentation:

[GitHub REST API Documentation](https://docs.github.com/en/rest?utm_source=chatgpt.com)

---

## Q40. What is a REST API Endpoint?

An endpoint is a URL representing a particular resource or operation.

Example:

```http
GET https://api.github.com/repos/OWNER/REPO
```

This retrieves repository information.

Another example:

```http
GET https://api.github.com/repos/OWNER/REPO/pulls
```

This retrieves Pull Requests.

---

## Q41. How do you call the GitHub API using JavaScript?

Using Node.js:

```javascript
const response = await fetch(
    "https://api.github.com/repos/nodejs/node"
);

if (!response.ok) {
    throw new Error(`GitHub API error: ${response.status}`);
}

const repository = await response.json();

console.log({
    name: repository.name,
    stars: repository.stargazers_count,
    forks: repository.forks_count,
    language: repository.language
});
```

Example output structure:

```javascript
{
    name: "node",
    stars: 100000,
    forks: 30000,
    language: "JavaScript"
}
```

The numbers above are illustrative, not live values.

---

## Q42. What is GitHub API Authentication?

Some API endpoints can be accessed without authentication, but authenticated requests provide higher rate limits and access to protected resources.

Authentication methods include:

- Personal Access Tokens.
- GitHub Apps.
- OAuth-based authentication.
- GitHub Actions `GITHUB_TOKEN`.

Example:

```javascript
const response = await fetch(
    "https://api.github.com/user/repos",
    {
        headers: {
            Authorization: `Bearer ${process.env.GITHUB_TOKEN}`,
            Accept: "application/vnd.github+json"
        }
    }
);
```

Never expose a GitHub token in frontend JavaScript or public source code.

---

## Q43. What are GitHub API Rate Limits?

GitHub limits API requests to protect its services.

Limits vary depending on:

- Authentication method.
- Endpoint category.
- App installation.
- Enterprise configuration.
- Secondary rate limits.

Applications should:

1. Inspect rate-limit headers.
2. Handle HTTP 403 and 429 responses appropriately.
3. Respect `Retry-After` when supplied.
4. Implement backoff.
5. Avoid unnecessary repeated requests.

---

# Section 11: GitHub Apps, OAuth Apps, and Webhooks

## Q44. What is a GitHub App?

A GitHub App is an integration that can interact with GitHub repositories and organizations using configured permissions.

Examples:

- Automated code review tools.
- Deployment integrations.
- Security scanning integrations.
- Project management integrations.

GitHub Apps support installation-based access and fine-grained permissions.

---

## Q45. What is an OAuth App?

An OAuth App allows an application to obtain delegated access to GitHub on behalf of a user.

Example:

You create an application that allows users to sign in using GitHub.

The user authorizes the application, and the application receives an access token according to the authorization flow.

### GitHub App vs OAuth App

| GitHub App | OAuth App |
|---|---|
| Installation-based integration model | User authorization-based model |
| Fine-grained permissions | OAuth scopes |
| Can act as an installation or as a user, depending on token type | Primarily acts with user-authorized access |
| Designed for GitHub integrations | Commonly used for user sign-in and delegated access |

---

## Q46. What is a GitHub Webhook?

A webhook allows GitHub to send an HTTP request to your application when a specified event happens.

Examples:

- New Pull Request.
- New issue.
- Push event.
- Release published.
- Workflow completed.

### Example Architecture

```text
Developer Pushes Code
        |
        v
GitHub Repository
        |
        v
Webhook Event
        |
        v
Your Express Server
        |
        v
Process Event
        |
        v
Send Notification
```

---

## Q47. How do you implement a GitHub Webhook using Express.js?

Install dependencies:

```bash
npm install express
```

Example:

```javascript
const express = require("express");
const crypto = require("crypto");

const app = express();

const WEBHOOK_SECRET = process.env.GITHUB_WEBHOOK_SECRET;

app.post(
    "/github-webhook",
    express.raw({ type: "application/json" }),
    (req, res) => {
        const signature = req.headers["x-hub-signature-256"];

        if (!signature || !WEBHOOK_SECRET) {
            return res.status(401).send("Unauthorized");
        }

        const expectedSignature =
            "sha256=" +
            crypto
                .createHmac("sha256", WEBHOOK_SECRET)
                .update(req.body)
                .digest("hex");

        const received = Buffer.from(signature);
        const expected = Buffer.from(expectedSignature);

        if (
            received.length !== expected.length ||
            !crypto.timingSafeEqual(received, expected)
        ) {
            return res.status(401).send("Invalid signature");
        }

        const event = req.headers["x-github-event"];
        const payload = JSON.parse(req.body.toString("utf8"));

        console.log("GitHub Event:", event);

        if (event === "push") {
            console.log("Pushed Repository:", payload.repository.full_name);
        }

        if (event === "pull_request") {
            console.log("Pull Request Action:", payload.action);
        }

        return res.status(200).send("Webhook received");
    }
);

app.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

### Important Details

- Use `express.raw()` so the original request body is available for signature verification.
- Verify `X-Hub-Signature-256`.
- Use constant-time comparison.
- Never process unverified webhook payloads.
- Handle duplicate event deliveries using the delivery ID.
- Return responses promptly and process longer tasks asynchronously.
- Keep the webhook secret in environment variables.

---

# Section 12: GitHub Security Mastery

## Q48. What is Dependabot?

Dependabot helps identify and update vulnerable or outdated dependencies.

Example:

Your Node.js project contains:

```json
{
  "dependencies": {
    "express": "^4.17.0"
  }
}
```

If a dependency update is needed, Dependabot can create a Pull Request proposing an updated version.

It supports dependency updates and security-related alerts.

---

## Q49. What is Dependabot Security Alerts?

Dependabot alerts notify repository maintainers when dependencies have known security vulnerabilities.

Example:

```text
Security Alert

Package: example-package
Installed Version: 1.0.0
Affected Version: 1.0.0
Fixed Version: 1.0.5
Severity: High
```

The exact alert information depends on the vulnerability advisory.

---

## Q50. What is CodeQL?

CodeQL is GitHub's code analysis technology for identifying potential security vulnerabilities in source code.

It analyzes code using queries that identify patterns associated with security problems.

Examples:

- SQL injection.
- Cross-site scripting.
- Path traversal.
- Insecure data handling.

CodeQL can be integrated into GitHub Actions.

---

## Q51. What is Secret Scanning?

Secret scanning identifies credentials and sensitive values accidentally committed to repositories.

Examples:

- API keys.
- Cloud credentials.
- Access tokens.
- Private keys.

Example:

```javascript
const API_KEY = "real-secret-key";
```

This should never be committed.

If a real secret is exposed:

1. Revoke or rotate the credential immediately.
2. Check for unauthorized usage.
3. Remove the secret from the current code.
4. Review repository history and access.
5. Update secure configuration.

**Important:** Removing a secret from the latest commit does not make the exposed credential safe. Rotate it.

---

## Q52. What is GitHub Advanced Security?

GitHub Advanced Security is a collection of security capabilities for protecting code and software supply chains.

Depending on the plan and repository configuration, capabilities can include:

- Code scanning.
- Secret protection.
- Dependency review.
- Security campaigns and governance capabilities.

For many repositories, some security features have different availability depending on the GitHub plan and repository visibility.

---

# Section 13: GitHub CLI Mastery

## Q53. What is GitHub CLI?

GitHub CLI (`gh`) is a command-line tool for interacting with GitHub.

It allows you to manage repositories, issues, Pull Requests, workflows, releases, and more without relying entirely on the browser.

Official website:

[GitHub CLI](https://cli.github.com/?utm_source=chatgpt.com)

### Installation

Download and install GitHub CLI for your operating system.

Check installation:

```bash
gh --version
```

Authenticate:

```bash
gh auth login
```

Check authentication:

```bash
gh auth status
```

---

## Q54. How do you create a repository using GitHub CLI?

```bash
gh repo create expense-tracker --public
```

Create a private repository:

```bash
gh repo create expense-tracker --private
```

Create and push an existing local repository:

```bash
gh repo create expense-tracker --source=. --private --push
```

---

## Q55. How do you manage Pull Requests using GitHub CLI?

Create a PR:

```bash
gh pr create
```

List PRs:

```bash
gh pr list
```

View a PR:

```bash
gh pr view 12
```

Check out a PR locally:

```bash
gh pr checkout 12
```

Approve a PR:

```bash
gh pr review 12 --approve
```

Request changes:

```bash
gh pr review 12 --request-changes --body "Please fix the validation issue."
```

Merge a PR:

```bash
gh pr merge 12
```

---

## Q56. How do you manage GitHub Issues using CLI?

Create an issue:

```bash
gh issue create
```

List issues:

```bash
gh issue list
```

View an issue:

```bash
gh issue view 15
```

Close an issue:

```bash
gh issue close 15
```

---

## Q57. How do you inspect GitHub Actions workflows using CLI?

List workflows:

```bash
gh workflow list
```

View workflow runs:

```bash
gh run list
```

View a specific run:

```bash
gh run view RUN_ID
```

Watch a running workflow:

```bash
gh run watch
```

Download workflow artifacts:

```bash
gh run download RUN_ID
```

---

# Section 14: Open-Source Contribution Mastery

## Q58. What is Open-Source Contribution?

Open-source contribution means participating in the development or improvement of publicly available software projects.

You can contribute by:

- Fixing bugs.
- Adding features.
- Improving documentation.
- Writing tests.
- Reviewing code.
- Reporting issues.
- Improving accessibility.
- Improving performance.

---

## Q59. What is the Standard Open-Source Contribution Workflow?

```text
Original Repository
        |
        v
       Fork
        |
        v
      Clone
        |
        v
Create Feature Branch
        |
        v
Implement Changes
        |
        v
Commit Changes
        |
        v
Push to Your Fork
        |
        v
Create Pull Request
        |
        v
Maintainer Review
        |
        v
Changes Accepted
        |
        v
Merged into Original Repository
```

### Step 1: Fork

Fork the project using GitHub.

### Step 2: Clone Your Fork

```bash
git clone https://github.com/your-username/project.git
```

### Step 3: Add Original Repository

```bash
git remote add upstream https://github.com/original-owner/project.git
```

### Step 4: Create a Branch

```bash
git switch -c fix/login-validation
```

### Step 5: Make Changes

Implement the required fix.

### Step 6: Commit

```bash
git add .
git commit -m "fix: improve login validation"
```

### Step 7: Push

```bash
git push -u origin fix/login-validation
```

### Step 8: Create Pull Request

Create a PR from your fork's feature branch into the original repository's target branch.

---

## Q60. What is a Good First Open-Source Contribution?

For beginners, useful contributions include:

1. Fixing documentation errors.
2. Improving README instructions.
3. Adding missing tests.
4. Fixing small bugs.
5. Improving error messages.
6. Adding examples.
7. Correcting incorrect configuration.

You do not need to implement a large feature to make a useful contribution.

---

# Section 15: Professional GitHub Repository Structure

A professional repository should have a consistent and understandable structure.

Example:

```text
expense-tracker/
│
├── .github/
│   ├── workflows/
│   │   ├── ci.yml
│   │   └── deploy.yml
│   │
│   ├── ISSUE_TEMPLATE/
│   │   └── bug_report.md
│   │
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── CODEOWNERS
│
├── frontend/
│
├── backend/
│
├── tests/
│
├── docs/
│
├── scripts/
│
├── .gitignore
├── .env.example
├── LICENSE
├── README.md
├── CONTRIBUTING.md
├── SECURITY.md
└── package.json
```

### Important Files

| File | Purpose |
|---|---|
| README.md | Project overview and setup instructions |
| LICENSE | Defines how others can use the software |
| CONTRIBUTING.md | Contribution guidelines |
| SECURITY.md | Security vulnerability reporting instructions |
| CODEOWNERS | Defines code ownership |
| PULL_REQUEST_TEMPLATE.md | Standardizes PR descriptions |
| .env.example | Documents required environment variables |
| .gitignore | Prevents selected files from being tracked |

---

# Section 16: Pull Request and Issue Templates

## Q61. What is a Pull Request Template?

A Pull Request Template provides a standard structure for Pull Request descriptions.

Create:

```text
.github/PULL_REQUEST_TEMPLATE.md
```

Example:

```markdown
## Description

Explain what this Pull Request changes.

## Related Issue

Closes #

## Changes Made

- Added authentication.
- Added input validation.
- Updated API routes.

## Testing

- [ ] Unit tests passed.
- [ ] Integration tests passed.
- [ ] Build successful.

## Checklist

- [ ] Code follows project standards.
- [ ] Documentation updated.
- [ ] No secrets committed.
```

GitHub can automatically display this template when someone creates a PR.

---

## Q62. What is an Issue Template?

Issue templates standardize bug reports, feature requests, and other issue submissions.

Example location:

```text
.github/ISSUE_TEMPLATE/
```

Bug report example:

```markdown
---
name: Bug Report
about: Report a problem
title: "[BUG] "
labels: bug
---

## Description

Describe the problem.

## Steps to Reproduce

1.
2.
3.

## Expected Behavior

What should happen?

## Actual Behavior

What actually happens?

## Environment

- OS:
- Browser:
- Node.js Version:
```

---

# Section 17: Advanced GitHub Concepts

## Q63. What is GitHub Discussions?

GitHub Discussions is a space for community conversations that are not necessarily bugs or feature requests.

Examples:

- Questions and answers.
- Announcements.
- General discussions.
- Ideas.
- Community support.

### Issues vs Discussions

| Issues | Discussions |
|---|---|
| Track actionable work | Support broader conversations |
| Bugs and feature requests | Questions and community topics |
| Often associated with a specific task | Often exploratory or conversational |

---

## Q64. What is GitHub Projects?

GitHub Projects is a project-management feature for planning and tracking work.

It supports views such as:

- Table.
- Board.
- Roadmap.

You can organize:

```text
Backlog
   |
   v
Todo
   |
   v
In Progress
   |
   v
In Review
   |
   v
Done
```

Projects can connect to Issues and Pull Requests.

---

## Q65. What are GitHub Packages?

GitHub Packages is a package-hosting service integrated with GitHub.

It can host supported package formats, such as:

- npm.
- Docker/Container images.
- Maven.
- NuGet.
- RubyGems.

Example use case:

You develop a reusable Node.js library and publish it as an npm package.

Your team can then consume that package in multiple projects.

---

## Q66. What is a GitHub Codespace?

GitHub Codespaces provides cloud-hosted development environments.

It allows developers to work in a configured development environment without manually installing every dependency on their local machine.

A Codespace can include:

- VS Code-based editor experience.
- Development container configuration.
- Preinstalled tools.
- Project dependencies.
- Port forwarding.

It is useful for onboarding developers and contributing to projects from different machines.

---

## Q67. What is GitHub Copilot?

GitHub Copilot is an AI-powered developer tool that assists with coding tasks.

Depending on the product and plan, capabilities can include:

- Code completion.
- Code explanations.
- Chat-based coding assistance.
- Test generation.
- Code review assistance.
- Agentic development workflows.

It is an AI development assistant, not a replacement for code review, testing, or security verification.

---

# Section 18: Real-World GitHub Workflow for a Full-Stack Project

Let's design a professional GitHub workflow for your Expense Tracker application.

### Project Technology

```text
Frontend:
Next.js
TypeScript

Backend:
Node.js
Express.js

Database:
MongoDB

Version Control:
Git

Repository Hosting:
GitHub

Automation:
GitHub Actions

Deployment:
Vercel + Render
```

### Repository Structure

```text
expense-tracker/
│
├── frontend/
├── backend/
│
├── .github/
│   ├── workflows/
│   │   ├── frontend-ci.yml
│   │   ├── backend-ci.yml
│   │   └── deploy.yml
│   │
│   ├── CODEOWNERS
│   └── PULL_REQUEST_TEMPLATE.md
│
├── README.md
├── LICENSE
├── CONTRIBUTING.md
└── .gitignore
```

### Branch Strategy

```text
main
 |
 ├── feature/authentication
 |
 ├── feature/expense-management
 |
 ├── feature/dashboard
 |
 ├── bugfix/expense-calculation
 |
 └── hotfix/payment-validation
```

### Pull Request Rules

For `main`:

- Require Pull Requests.
- Require at least one approval.
- Require successful CI checks.
- Require resolved review conversations.
- Block force pushes.
- Restrict branch deletion.

### CI Workflow

```text
Pull Request
     |
     v
Checkout Repository
     |
     v
Install Dependencies
     |
     v
Run ESLint
     |
     v
Run TypeScript Checks
     |
     v
Run Unit Tests
     |
     v
Build Frontend
     |
     v
Build Backend
     |
     v
All Checks Pass?
     |
     v
Allow Merge
```

### Deployment Workflow

```text
Changes Merged into main
          |
          v
      CI Pipeline
          |
          v
      Build Success
          |
          v
    Deploy to Staging
          |
          v
   Staging Verification
          |
          v
    Production Approval
          |
          v
   Deploy to Production
```

This is a typical structure for a professional application, although the exact pipeline depends on the hosting provider and deployment requirements.

---

# Section 19: Important GitHub Interview Questions

### Basic

1. What is GitHub?
2. What is the difference between Git and GitHub?
3. What is a repository?
4. What is a fork?
5. What is a clone?
6. What is a Pull Request?
7. What is a GitHub Issue?
8. What is GitHub Pages?
9. What is a GitHub Release?
10. What is a GitHub Organization?

### Intermediate

11. What are GitHub Teams?
12. What are repository permissions?
13. What is a Draft Pull Request?
14. What are the different PR merge methods?
15. What is branch protection?
16. What are rulesets?
17. What is CODEOWNERS?
18. What are required status checks?
19. What is GitHub Actions?
20. What is a workflow trigger?

### Advanced

21. What is the difference between a workflow and a job?
22. What is a runner?
23. What is a matrix strategy?
24. What is the difference between artifacts and caches?
25. What is `GITHUB_TOKEN`?
26. What is OIDC?
27. What is a GitHub Environment?
28. What is a deployment protection rule?
29. What is the GitHub REST API?
30. What is API rate limiting?

### Security and Integration

31. What is Dependabot?
32. What is CodeQL?
33. What is Secret Scanning?
34. What is a GitHub App?
35. What is an OAuth App?
36. What is a webhook?
37. Why should webhook signatures be verified?
38. What is the difference between a GitHub App and OAuth App?
39. What is GitHub Advanced Security?
40. How can you securely deploy applications using GitHub Actions?

---

# Section 20: Practical Assignments

Complete these exercises to test your understanding.

| No. | Assignment | Objective |
|---|---|---|
| 1 | Create a public GitHub repository | Repository management |
| 2 | Create a private repository | Repository visibility |
| 3 | Add a professional README | Documentation |
| 4 | Create a GitHub Organization | Organization management |
| 5 | Create two teams | Team permissions |
| 6 | Create a feature branch and PR | Collaboration |
| 7 | Review another PR | Code review |
| 8 | Configure branch protection | Repository governance |
| 9 | Create a CODEOWNERS file | Code ownership |
| 10 | Configure a PR template | Workflow standardization |
| 11 | Create a GitHub Actions workflow | Automation |
| 12 | Run automated tests | CI |
| 13 | Configure a matrix build | Compatibility testing |
| 14 | Upload a build artifact | Artifact management |
| 15 | Configure dependency caching | Workflow optimization |
| 16 | Configure repository secrets | Secret management |
| 17 | Create a staging environment | Deployment management |
| 18 | Use GitHub REST API | API integration |
| 19 | Create an Express webhook endpoint | Webhook integration |
| 20 | Use GitHub CLI | Command-line administration |
| 21 | Enable Dependabot | Dependency security |
| 22 | Configure CodeQL | Code security |
| 23 | Configure secret scanning | Credential protection |
| 24 | Fork an open-source repository | Open-source contribution |
| 25 | Submit a Pull Request | Contribution workflow |

---

# Phase 93: Final Revision

| Concept | Meaning |
|---|---|
| GitHub | Git hosting and collaboration platform |
| Repository | Project storage and collaboration space |
| Fork | GitHub-side copy of a repository |
| Clone | Local copy of a repository |
| Pull Request | Proposal to integrate changes |
| Review | Code evaluation |
| Organization | Shared account for team collaboration |
| Team | Group of organization members |
| Branch Protection | Rules protecting important branches |
| Rulesets | Configurable repository governance rules |
| CODEOWNERS | File defining code ownership |
| GitHub Actions | Automation and CI/CD platform |
| Workflow | Automated process |
| Job | Collection of steps |
| Runner | Environment executing a job |
| Action | Reusable automation component |
| Artifact | Stored workflow output |
| Cache | Reusable data for faster workflows |
| Secret | Protected sensitive value |
| GITHUB_TOKEN | Temporary workflow authentication token |
| OIDC | Identity federation for temporary credentials |
| Environment | Deployment target with associated controls |
| REST API | Programmatic GitHub interface |
| GitHub App | Installation-based GitHub integration |
| OAuth App | User-authorized integration |
| Webhook | Event-driven HTTP notification |
| Dependabot | Dependency update and vulnerability tooling |
| CodeQL | Code security analysis technology |
| GitHub CLI | Command-line interface for GitHub |

---

# Phase 93 Completed

You have now covered GitHub from basic repository administration to advanced collaboration, automation, APIs, security, and production workflows.

**Next: Phase 94 – GitLab Mastery**

We will cover:

1. GitLab Architecture.
2. GitLab Projects and Groups.
3. GitLab Repository Management.
4. Merge Requests.
5. GitLab CI/CD Advanced.
6. GitLab Runners and Executors.
7. GitLab Pipeline Optimization.
8. GitLab Environments and Deployments.
9. GitLab Container Registry.
10. GitLab Security and DevSecOps.
11. GitLab API.
12. GitLab CLI.
13. GitLab Self-Managed.
14. Enterprise GitLab Workflows.
15. Complete Practical GitLab Project.