# Phase 35: GitHub Actions Introduction – Complete Guide

## 1. What Is GitHub Actions?

**GitHub Actions** is an automation and CI/CD platform integrated into GitHub.

It allows developers to automatically execute tasks when specific events occur in a repository.

For example, whenever you push code to GitHub, you can configure GitHub Actions to automatically:

- Install project dependencies.
- Run tests.
- Check code quality.
- Build your application.
- Deploy your application.
- Send notifications.
- Publish software releases.

### Example

Suppose you are developing a Node.js application.

Normally, whenever you update your code, you might manually perform these steps:

```text
Write Code
    |
    v
Push Code to GitHub
    |
    v
Install Dependencies
    |
    v
Run Tests
    |
    v
Build Application
    |
    v
Deploy Application
```

You can automate this entire process using GitHub Actions.

```text
Write Code
    |
    v
Push Code to GitHub
    |
    v
GitHub Actions Triggered
    |
    v
Install Dependencies
    |
    v
Run Tests
    |
    v
Build Application
    |
    v
Deploy Application
```

You no longer need to manually execute every step.

**In simple words: GitHub Actions allows you to automate development workflows directly from your GitHub repository.**

---

# 2. Why Do We Need GitHub Actions?

Imagine you are working on a project with five developers.

Every developer pushes code to GitHub.

Without automation, someone might need to:

1. Pull the latest code.
2. Install dependencies.
3. Run tests.
4. Check for errors.
5. Build the application.
6. Deploy the application.

Performing these tasks manually takes time and can introduce mistakes.

GitHub Actions automates repetitive development tasks.

### Main Benefits

| Benefit | Explanation |
|---|---|
| Automation | Automatically execute development tasks |
| Continuous Integration | Test code whenever changes are submitted |
| Continuous Delivery | Prepare application changes for release |
| Continuous Deployment | Automatically deploy approved changes |
| Testing | Run automated tests |
| Code Quality | Execute linting and formatting checks |
| Deployment | Deploy applications automatically |
| Release Management | Automate software releases |
| Collaboration | Ensure consistent workflows across developers |

### Real-World Example

Suppose your team develops a Next.js application.

You configure GitHub Actions to run whenever someone creates a Pull Request.

The workflow:

```text
Developer Creates Pull Request
             |
             v
GitHub Actions Starts
             |
             v
Install Dependencies
             |
             v
Run ESLint
             |
             v
Run Tests
             |
             v
Build Next.js Application
             |
       +-----+-----+
       |           |
      Pass        Fail
       |           |
       v           v
   Checks Pass   Checks Fail
       |           |
       v           v
  Review PR     Fix Problems
```

This helps prevent broken code from being merged into the main branch.

---

# 3. Understanding CI – Continuous Integration

CI stands for **Continuous Integration**.

Continuous Integration is a software development practice in which developers frequently integrate their code changes into a shared repository.

Whenever changes are submitted, automated processes validate those changes.

### Example

Suppose three developers are working on an Expense Tracker application.

```text
Developer A → Login Feature
Developer B → Expense API
Developer C → Dashboard
```

All three developers create Pull Requests.

Without CI, integration problems may remain unnoticed until someone manually tests the application.

With CI:

```text
Developer A ──┐
              |
Developer B ──┼──> GitHub Repository
              |           |
Developer C ──┘           v
                    GitHub Actions
                           |
                    +------+------+
                    |             |
                 Run Tests     Build App
                    |             |
                    +------+------+
                           |
                           v
                    Check Results
```

GitHub Actions can automatically run tests and builds whenever code changes are submitted.

### Common CI Activities

| Activity | Purpose |
|---|---|
| Dependency Installation | Install required packages |
| Unit Testing | Test individual functions |
| Integration Testing | Test interactions between components |
| Linting | Identify code-quality problems |
| Type Checking | Detect TypeScript errors |
| Building | Verify that the application builds |
| Security Scanning | Identify potential vulnerabilities |

### Example

A Node.js project may use:

```bash
npm ci
npm test
npm run lint
npm run build
```

GitHub Actions can execute these commands automatically.

**Remember: CI focuses on frequently integrating and automatically validating code changes.**

---

# 4. Understanding CD – Continuous Delivery and Continuous Deployment

CD can refer to two related practices:

1. Continuous Delivery
2. Continuous Deployment

They are related but not identical.

## 4.1 Continuous Delivery

Continuous Delivery means that code changes are automatically built, tested, and prepared for release.

The application is kept in a deployable state.

However, production deployment generally requires a manual approval or release decision.

### Example

```text
Developer Pushes Code
         |
         v
GitHub Actions
         |
         v
Install Dependencies
         |
         v
Run Tests
         |
         v
Build Application
         |
         v
Prepare Release
         |
         v
Manual Approval
         |
         v
Production Deployment
```

The deployment process is automated, but the final production release requires approval.

## 4.2 Continuous Deployment

Continuous Deployment goes one step further.

Every change that successfully passes the required automated checks can be deployed automatically to production.

### Example

```text
Developer Pushes Code
         |
         v
GitHub Actions
         |
         v
Run Tests
         |
         v
Build Application
         |
         v
All Checks Pass?
         |
         v
Automatic Deployment
         |
         v
Production Application
```

There is no mandatory manual production approval in this workflow.

### Continuous Delivery vs Continuous Deployment

| Feature | Continuous Delivery | Continuous Deployment |
|---|---|---|
| Automated Testing | Yes | Yes |
| Automated Build | Yes | Yes |
| Deployment Preparation | Yes | Yes |
| Production Deployment | Usually requires approval | Automatically performed |
| Human Approval | Generally before production release | Not required for each qualifying deployment |

### Easy Way to Remember

- **CI:** Integrate and validate code.
- **Continuous Delivery:** Keep software ready for release.
- **Continuous Deployment:** Automatically deploy qualifying changes to production.

---

# 5. What Is GitHub Actions Architecture?

GitHub Actions uses several important components.

The main components are:

1. Workflow
2. Event
3. Job
4. Step
5. Action
6. Runner

Let's understand each one.

```text
              GITHUB ACTIONS
                     |
                     v
                 Workflow
                     |
                     v
                   Event
                     |
                     v
                    Job
                     |
             +-------+-------+
             |       |       |
           Step 1  Step 2  Step 3
             |       |       |
             v       v       v
           Action   Run     Action
                     |
                     v
                   Runner
```

The diagram is conceptual. A workflow is triggered by an event, jobs are scheduled on runners, and steps execute sequentially within each job.

---

# 6. Understanding Workflows

A **Workflow** is an automated process defined in a YAML file.

It contains instructions describing:

- When automation should run.
- Which jobs should execute.
- Which runner should execute the jobs.
- Which steps should run.
- Which actions should be used.

### Example

Suppose you want to run tests whenever someone pushes code.

You create a workflow file:

```text
.github/
    |
    └── workflows/
          |
          └── test.yml
```

Example `test.yml`:

```yaml
name: Node.js CI

on:
  push:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test
```

This workflow:

1. Runs when code is pushed to `main`.
2. Starts a job named `test`.
3. Uses an Ubuntu runner.
4. Checks out the repository.
5. Installs dependencies.
6. Runs tests.

We will examine every part of this YAML file later.

### Can a Repository Have Multiple Workflows?

Yes.

For example:

```text
.github/
│
└── workflows/
    │
    ├── ci.yml
    ├── deploy.yml
    ├── security.yml
    └── release.yml
```

Each file defines a separate workflow.

### Examples

| Workflow | Purpose |
|---|---|
| `ci.yml` | Run tests and builds |
| `deploy.yml` | Deploy application |
| `security.yml` | Run security checks |
| `release.yml` | Automate software releases |

**Remember: A workflow is the complete automation process defined in a YAML file.**

---

# 7. Understanding Events and Triggers

An **Event** is something that happens in GitHub that can trigger a workflow.

For example:

- Someone pushes code.
- Someone creates a Pull Request.
- Someone creates a GitHub Release.
- Someone creates an Issue.
- Someone manually starts a workflow.
- A scheduled time is reached.

GitHub Actions listens for configured events and starts workflows when their conditions are satisfied.

### Common GitHub Actions Events

| Event | When It Happens |
|---|---|
| `push` | Code is pushed to a repository |
| `pull_request` | A Pull Request activity occurs |
| `issues` | An Issue activity occurs |
| `release` | A Release activity occurs |
| `workflow_dispatch` | A user manually starts a workflow |
| `schedule` | A scheduled time is reached |
| `create` | A branch or tag is created |
| `delete` | A branch or tag is deleted |
| `workflow_run` | Another workflow completes |
| `issue_comment` | Someone comments on an Issue or Pull Request |

### Example 1: Trigger on Push

```yaml
on:
  push:
```

This runs when a push event occurs in the repository.

### Example 2: Trigger on Pull Request

```yaml
on:
  pull_request:
```

This runs when a qualifying Pull Request event occurs.

### Example 3: Trigger on Issues

```yaml
on:
  issues:
    types:
      - opened
```

This runs when an Issue is opened.

### Example 4: Trigger Manually

```yaml
on:
  workflow_dispatch:
```

This allows a user to manually trigger the workflow through GitHub's interface or supported API.

### Example 5: Trigger on Schedule

```yaml
on:
  schedule:
    - cron: '0 0 * * *'
```

This schedules the workflow to run daily at 00:00 UTC.

**Note:** Scheduled workflows use UTC. Actual start times can be delayed due to GitHub scheduling load.

---

# 8. Understanding Event Filters

You can configure events with filters.

For example, you may want a workflow to run only when code is pushed to the `main` branch.

### Example

```yaml
on:
  push:
    branches:
      - main
```

This means:

```text
Push to main → Workflow Runs

Push to development → Workflow Does Not Run
```

### Multiple Branches

```yaml
on:
  push:
    branches:
      - main
      - development
```

Now the workflow runs when code is pushed to either branch.

### Excluding Branches

```yaml
on:
  push:
    branches-ignore:
      - development
```

This excludes pushes to the `development` branch.

### Pull Request Branch Filtering

```yaml
on:
  pull_request:
    branches:
      - main
```

This triggers when a Pull Request targets the `main` branch.

**Important:** For `pull_request`, the `branches` filter applies to the target/base branch, not the source branch.

### Filtering by File Paths

You can also configure workflows to run only when specific files change.

```yaml
on:
  push:
    paths:
      - 'src/**'
      - 'package.json'
```

This workflow runs when matching files change.

### Why Are Event Filters Useful?

Suppose your repository contains:

```text
expense-tracker/
│
├── frontend/
├── backend/
├── docs/
└── README.md
```

You might want backend tests to run only when backend files change.

Example:

```yaml
on:
  push:
    paths:
      - 'backend/**'
```

This helps avoid unnecessary workflow executions.

---

# 9. Understanding Jobs

A **Job** is a collection of steps that execute on a runner.

A workflow can contain one or multiple jobs.

### Example

```yaml
name: Application CI

on:
  push:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Run tests
        run: npm test

  build:
    runs-on: ubuntu-latest

    steps:
      - name: Build application
        run: npm run build
```

Here, the workflow contains two jobs:

```text
Workflow
   |
   +------ Job 1: test
   |
   +------ Job 2: build
```

### Do Jobs Run Sequentially or in Parallel?

By default, independent jobs can run in parallel.

In the previous example:

```text
         Workflow
             |
       +-----+-----+
       |           |
       v           v
    Test Job    Build Job
       |           |
       v           v
     Finish      Finish
```

They do not automatically wait for each other.

### Making One Job Depend on Another

Use the `needs` keyword.

Example:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Run tests
        run: echo "Running tests"

  build:
    needs: test
    runs-on: ubuntu-latest

    steps:
      - name: Build application
        run: echo "Building application"
```

Now:

```text
Test Job
    |
    v
Build Job
```

The build job waits for the test job to complete successfully.

### Multiple Dependencies

```yaml
jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - run: echo "Testing"

  security:
    runs-on: ubuntu-latest

    steps:
      - run: echo "Security checks"

  deploy:
    needs:
      - test
      - security

    runs-on: ubuntu-latest

    steps:
      - run: echo "Deploying"
```

The deployment job waits for both `test` and `security`.

**Remember: Jobs organize workflow execution. Independent jobs can run in parallel, while `needs` establishes dependencies.**

---

# 10. Understanding Steps

A **Step** is an individual operation inside a job.

Steps execute sequentially within the same job.

For example:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Build application
        run: npm run build
```

Execution order:

```text
Step 1: Checkout Code
          |
          v
Step 2: Install Dependencies
          |
          v
Step 3: Run Tests
          |
          v
Step 4: Build Application
```

Each step starts after the previous step finishes successfully, unless its execution condition changes.

### Important

If a step fails, later steps in that job are normally skipped.

For example:

```text
Checkout Code → Success
       |
       v
Install Dependencies → Success
       |
       v
Run Tests → Failed
       |
       v
Build Application → Skipped
```

You can customize this behavior using conditions such as `if: always()`.

---

# 11. Understanding Actions

An **Action** is a reusable unit of automation that performs a particular task.

Instead of writing every operation manually, you can use actions created by GitHub, third-party developers, or your organization.

### Example

You want to download your repository's source code onto a runner.

You can use:

```yaml
- name: Checkout repository
  uses: actions/checkout@v4
```

Here:

```text
actions/checkout
```

is the action.

The action checks out your repository so subsequent steps can access its files.

### Another Example

You want to configure Node.js on your runner.

```yaml
- name: Setup Node.js
  uses: actions/setup-node@v4

  with:
    node-version: 22
```

Here:

- `actions/setup-node` is the action.
- `with` passes configuration to the action.
- `node-version: 22` specifies the Node.js version.

### Common GitHub Actions

| Action | Purpose |
|---|---|
| `actions/checkout` | Check out repository code |
| `actions/setup-node` | Set up Node.js |
| `actions/setup-python` | Set up Python |
| `actions/setup-java` | Set up Java |
| `actions/upload-artifact` | Upload workflow artifacts |
| `actions/download-artifact` | Download workflow artifacts |
| `actions/cache` | Cache dependencies and files |

Action versions change over time. These examples use familiar version syntax; when creating production workflows, check the action's official documentation and use a maintained, trusted version.

### Action vs Command

Consider:

```yaml
- name: Checkout repository
  uses: actions/checkout@v4
```

This uses an Action.

Now consider:

```yaml
- name: Install dependencies
  run: npm ci
```

This executes a shell command.

### Difference

| `uses` | `run` |
|---|---|
| Executes a reusable Action | Executes shell commands |
| Uses an action reference | Uses command-line instructions |
| Example: `actions/checkout@v4` | Example: `npm ci` |

**Remember: Actions are reusable automation components, while `run` executes commands directly.**

---

# 12. Understanding Runners

A **Runner** is the machine or execution environment that runs your GitHub Actions jobs.

When a workflow starts, GitHub schedules its jobs on available runners.

The runner executes the steps defined in the workflow.

### Example

```yaml
jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Print message
        run: echo "Hello from GitHub Actions"
```

Here:

```yaml
runs-on: ubuntu-latest
```

means the job should run on an Ubuntu runner.

### What Does a Runner Do?

A runner:

1. Receives a job.
2. Prepares the execution environment.
3. Executes workflow steps.
4. Collects logs and results.
5. Reports the job status.

### Runner Operating Systems

GitHub-hosted runners commonly provide:

- Ubuntu Linux.
- Windows.
- macOS.

### Examples

```yaml
runs-on: ubuntu-latest
```

Ubuntu runner.

```yaml
runs-on: windows-latest
```

Windows runner.

```yaml
runs-on: macos-latest
```

macOS runner.

### Why Are Different Operating Systems Useful?

Suppose you are developing a cross-platform Node.js application.

You may want to test it on:

```text
Linux
Windows
macOS
```

You can configure separate jobs to test the application on different operating systems.

---

# 13. GitHub-Hosted Runners vs Self-Hosted Runners

GitHub Actions supports two major runner categories.

1. GitHub-hosted runners.
2. Self-hosted runners.

## 13.1 GitHub-Hosted Runners

GitHub provides and manages the runner infrastructure.

Example:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Print message
        run: echo "Running on GitHub-hosted runner"
```

You do not need to maintain the underlying machine.

### Benefits

- No need to manage runner infrastructure.
- Easy setup.
- Multiple operating systems.
- Suitable for most standard workflows.
- Managed execution environments.

## 13.2 Self-Hosted Runners

A self-hosted runner is a machine that you configure and maintain yourself.

It could be:

- Your own computer.
- A company server.
- A virtual machine.
- An on-premises machine.
- A cloud-hosted server.

Example:

```yaml
jobs:
  build:
    runs-on: self-hosted

    steps:
      - name: Print message
        run: echo "Running on self-hosted runner"
```

You can also assign labels to self-hosted runners.

Example:

```yaml
runs-on: [self-hosted, linux, x64]
```

This requests a self-hosted runner matching those labels.

### Benefits

- Greater control over the environment.
- Access to internal networks.
- Custom hardware and software.
- Useful for specialized workloads.
- Useful when company infrastructure must be used.

### Comparison

| Feature | GitHub-Hosted | Self-Hosted |
|---|---|---|
| Infrastructure | Managed by GitHub | Managed by you |
| Setup | Easier | Requires configuration |
| Maintenance | GitHub manages runner infrastructure | You maintain it |
| Customization | More limited | Greater control |
| Internal Network Access | Requires suitable connectivity and configuration | Can access permitted internal resources |
| Hardware | Available hosted configurations | Your configured hardware |
| Best For | Standard CI/CD | Specialized environments |

### Security Warning

Self-hosted runners require careful security management.

Running untrusted Pull Request code on a self-hosted runner can expose:

- Internal systems.
- Repository credentials.
- Environment variables.
- Persistent machine data.
- Other sensitive resources.

Do not run untrusted code on privileged self-hosted runners without appropriate isolation and security controls.

---

# 14. Understanding Workflow YAML Files

GitHub Actions workflows are written in YAML.

YAML is a human-readable data serialization format.

A workflow file defines the automation configuration.

### File Extension

Common extensions:

```text
.yml
.yaml
```

Both are supported.

Example:

```text
ci.yml
```

### Where Should Workflow Files Be Stored?

GitHub expects repository workflow files in:

```text
.github/workflows/
```

Example project structure:

```text
expense-tracker/
│
├── src/
│
├── tests/
│
├── package.json
│
├── package-lock.json
│
└── .github/
    │
    └── workflows/
        │
        ├── ci.yml
        ├── deploy.yml
        └── release.yml
```

### Important

If you create a workflow file outside `.github/workflows/`, GitHub Actions will not recognize it as a repository workflow.

---

# 15. Understanding the Main YAML Keywords

Let's understand the most important workflow keywords.

Consider this example:

```yaml
name: Node.js CI

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install dependencies
        run: npm ci

      - name: Build application
        run: npm run build
```

Now let's break it down.

## 15.1 `name`

```yaml
name: Node.js CI
```

Defines the workflow name.

You can see this name in the GitHub Actions interface.

## 15.2 `on`

```yaml
on:
  push:
```

Defines the event that triggers the workflow.

Here, the workflow runs on a push event.

## 15.3 `jobs`

```yaml
jobs:
  build:
```

Defines the jobs in the workflow.

Here, `build` is the job identifier.

## 15.4 `runs-on`

```yaml
runs-on: ubuntu-latest
```

Defines the runner environment for the job.

## 15.5 `steps`

```yaml
steps:
  - name: Checkout code
    uses: actions/checkout@v4
```

Defines the individual operations performed by the job.

## 15.6 `name`

```yaml
- name: Install dependencies
```

Provides a readable name for a step.

## 15.7 `uses`

```yaml
uses: actions/checkout@v4
```

Specifies a reusable Action.

## 15.8 `run`

```yaml
run: npm ci
```

Executes a shell command on the runner.

## 15.9 `with`

```yaml
with:
  node-version: 22
```

Passes configuration inputs to an Action.

### Quick Reference

| Keyword | Purpose |
|---|---|
| `name` | Workflow or step name |
| `on` | Trigger events |
| `jobs` | Define jobs |
| `runs-on` | Select runner |
| `steps` | Define job steps |
| `uses` | Execute an Action |
| `run` | Execute shell commands |
| `with` | Pass inputs to an Action |
| `needs` | Define job dependencies |
| `if` | Define execution conditions |
| `env` | Define environment variables |
| `permissions` | Configure workflow token permissions |

---

# 16. Understanding the Workflow Execution Lifecycle

Let's understand what happens after you push code to GitHub.

Suppose you push changes to the `main` branch.

### Step 1: Developer Pushes Code

```bash
git add .

git commit -m "feat: add expense API"

git push origin main
```

### Step 2: GitHub Detects the Event

GitHub detects:

```text
push
```

### Step 3: GitHub Checks Workflow Configuration

GitHub checks:

```text
.github/workflows/
```

It identifies workflows configured to respond to that event.

### Step 4: Workflow Starts

The workflow begins executing.

### Step 5: Jobs Are Scheduled

GitHub schedules the jobs on suitable runners.

### Step 6: Steps Execute

The runner executes each step.

For example:

```text
Checkout Code
      |
      v
Setup Node.js
      |
      v
Install Dependencies
      |
      v
Run Tests
      |
      v
Build Application
```

### Step 7: Results Are Reported

GitHub displays the result:

```text
Success
```

or:

```text
Failure
```

### Complete Lifecycle

```text
Developer Pushes Code
          |
          v
GitHub Detects Event
          |
          v
Find Matching Workflow
          |
          v
Start Workflow Run
          |
          v
Schedule Jobs
          |
          v
Assign Runner
          |
          v
Execute Steps
          |
          v
Collect Logs and Results
          |
          v
Workflow Completed
```

---

# 17. Understanding GitHub Actions Marketplace

GitHub Marketplace provides reusable Actions created by GitHub, third-party developers, and organizations.

Instead of implementing everything yourself, you can discover existing Actions.

### Examples of Tasks

- Configure programming languages.
- Install dependencies.
- Run security scans.
- Build Docker images.
- Deploy applications.
- Upload artifacts.
- Send notifications.
- Generate release notes.

### Example

Suppose you want to set up Node.js.

You can use:

```yaml
- name: Setup Node.js
  uses: actions/setup-node@v4

  with:
    node-version: 22
```

You do not need to write the installation logic manually.

### Before Using an Action, Check:

1. Who maintains it?
2. Is it actively maintained?
3. Is its source code available?
4. What permissions does it require?
5. Does it access secrets?
6. Is the version trustworthy?
7. Does it have documented security practices?

**Important:** Do not blindly use third-party Actions. They execute code inside your workflow environment and may access information available to the job.

---

# 18. Understanding Environment Variables

Environment variables allow you to provide configuration values to workflow steps and applications.

### Example

```yaml
jobs:
  test:
    runs-on: ubuntu-latest

    env:
      NODE_ENV: test

    steps:
      - name: Print environment
        run: echo "Environment is $NODE_ENV"
```

Here:

```yaml
env:
  NODE_ENV: test
```

defines an environment variable.

### Environment Variables at Different Levels

GitHub Actions supports environment variables at:

1. Workflow level.
2. Job level.
3. Step level.

### Workflow-Level Variable

```yaml
name: Node.js CI

on:
  push:

env:
  NODE_ENV: test

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - run: echo "$NODE_ENV"
```

The variable is available to jobs and steps in the workflow unless overridden.

### Job-Level Variable

```yaml
jobs:
  test:
    runs-on: ubuntu-latest

    env:
      NODE_ENV: test

    steps:
      - run: echo "$NODE_ENV"
```

The variable applies to the job.

### Step-Level Variable

```yaml
steps:
  - name: Run test
    run: npm test
    env:
      NODE_ENV: test
```

The variable applies only to that step.

---

# 19. Understanding GitHub Secrets

Secrets are used to store sensitive information required by workflows.

Examples:

- API keys.
- Database passwords.
- Deployment tokens.
- Cloud credentials.
- Private service credentials.

You should not write sensitive values directly inside workflow files.

### Bad Practice

```yaml
env:
  DATABASE_PASSWORD: mypassword123
```

This exposes the password in repository code.

### Better Practice

Store the password as a GitHub Secret.

For example:

```text
Repository
   |
   v
Settings
   |
   v
Secrets and variables
   |
   v
Actions
   |
   v
New repository secret
```

Create a secret:

```text
Name:
DATABASE_PASSWORD

Value:
Your actual database password
```

Then access it in a workflow:

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Deploy application
        run: node deploy.js
        env:
          DATABASE_PASSWORD: ${{ secrets.DATABASE_PASSWORD }}
```

Here:

```yaml
${{ secrets.DATABASE_PASSWORD }}
```

is a GitHub Actions expression that accesses the configured secret.

### Important Security Practices

1. Never hardcode API keys in workflow files.
2. Never print secrets in logs.
3. Give workflows only the permissions they need.
4. Avoid exposing secrets to untrusted Pull Request code.
5. Use environment protection rules where appropriate.
6. Rotate credentials if they are exposed.

We will explore GitHub Actions security in more detail in a later phase.

---

# 20. Practical Project: Create Your First GitHub Actions Workflow

Now let's create a real CI workflow for a Node.js application.

### Objective

Whenever you push code to GitHub, automatically:

1. Check out the repository.
2. Set up Node.js.
3. Install dependencies.
4. Run tests.
5. Build the application.

### Step 1: Open Your Node.js Project

Example:

```text
expense-tracker/
```

Make sure your project contains:

```text
expense-tracker/
│
├── src/
│
├── tests/
│
├── package.json
│
└── package-lock.json
```

### Step 2: Check Your Package.json

Example:

```json
{
  "name": "expense-tracker",
  "version": "1.0.0",
  "scripts": {
    "test": "node --test",
    "build": "echo \"Build completed successfully\""
  }
}
```

The commands in your workflow must correspond to scripts or tools that actually exist in your project.

For example, if you do not have a `build` script, `npm run build` will fail.

### Step 3: Create the Workflow Directory

Inside your project, create:

```text
.github/workflows/
```

On Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force .github/workflows
```

### Step 4: Create a Workflow File

Create:

```text
.github/workflows/ci.yml
```

### Step 5: Add the Following YAML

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
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Build application
        run: npm run build
```

### Step 6: Understand the Workflow

**Workflow Name:**

```yaml
name: Node.js CI
```

The workflow is named Node.js CI.

**Trigger:**

```yaml
on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main
```

The workflow runs when:

- Code is pushed to `main`.
- A qualifying Pull Request targeting `main` is created or updated.

**Job:**

```yaml
jobs:
  test:
```

The workflow contains one job named `test`.

**Runner:**

```yaml
runs-on: ubuntu-latest
```

The job runs on Ubuntu.

**Checkout:**

```yaml
uses: actions/checkout@v4
```

Checks out the repository code.

**Node.js Setup:**

```yaml
uses: actions/setup-node@v4

with:
  node-version: 22
```

Sets up Node.js 22.

**Install Dependencies:**

```yaml
run: npm ci
```

Installs dependencies using the lockfile.

**Run Tests:**

```yaml
run: npm test
```

Runs the project's test script.

**Build:**

```yaml
run: npm run build
```

Runs the project's build script.

### Step 7: Commit the Workflow

```bash
git add .github/workflows/ci.yml

git commit -m "ci: add GitHub Actions workflow"
```

### Step 8: Push to GitHub

```bash
git push origin main
```

### Step 9: Open GitHub Actions

Open your GitHub repository.

Click:

```text
Actions
```

You should see:

```text
Node.js CI
```

Click the workflow run to inspect its execution.

### Step 10: Inspect the Results

If everything succeeds:

```text
Checkout repository       ✓
Setup Node.js             ✓
Install dependencies      ✓
Run tests                 ✓
Build application         ✓
```

If a step fails, GitHub provides logs to help you identify the problem.

**Congratulations! You have created your first automated CI workflow.**

---

# 21. Understanding Workflow Statuses

GitHub Actions displays different statuses during workflow execution.

| Status | Meaning |
|---|---|
| Queued | Waiting for a runner |
| In Progress | Workflow is executing |
| Success | Workflow completed successfully |
| Failure | One or more required steps failed |
| Cancelled | Workflow execution was cancelled |
| Skipped | Job or step did not execute |
| Neutral | Execution completed without a success or failure conclusion |

### Example

Suppose your workflow executes:

```text
Install Dependencies → Success
Run Tests → Success
Build Application → Failure
```

Overall, the workflow will generally be marked as failed.

This is useful because it immediately tells developers that the latest changes have a problem.

---

# 22. Common GitHub Actions Mistakes

| Mistake | Better Practice |
|---|---|
| Wrong workflow directory | Use `.github/workflows/` |
| Invalid YAML indentation | Use consistent spaces |
| Incorrect event configuration | Verify `on` and its filters |
| Wrong Node.js version | Match your project's requirements |
| Missing `package-lock.json` with `npm ci` | Commit the appropriate lockfile |
| Missing test script | Configure a valid test script |
| Missing build script | Add a valid build command or remove that step |
| Incorrect runner | Choose a compatible operating system |
| Hardcoded secrets | Use GitHub Secrets |
| Excessive workflow permissions | Apply least-privilege permissions |
| Untrusted third-party Actions | Review and pin trusted Actions |
| Running every workflow unnecessarily | Use appropriate event and path filters |

---

# 23. Important GitHub Actions Concepts – Quick Comparison

| Concept | Meaning | Example |
|---|---|---|
| Workflow | Complete automation process | `ci.yml` |
| Event | Something that triggers automation | `push` |
| Job | Group of steps | `test` |
| Step | Individual operation | Install dependencies |
| Action | Reusable automation component | `actions/checkout` |
| Runner | Environment executing jobs | `ubuntu-latest` |
| `uses` | Executes an Action | `actions/setup-node@v4` |
| `run` | Executes shell commands | `npm test` |
| `needs` | Defines job dependencies | `needs: test` |
| `with` | Passes inputs to an Action | `node-version: 22` |
| `env` | Defines environment variables | `NODE_ENV: test` |
| `secrets` | Accesses stored sensitive values | `${{ secrets.API_KEY }}` |

---

# 24. Interview Questions and Answers

### Q1. What is GitHub Actions?

GitHub Actions is an automation platform integrated into GitHub that allows developers to automate workflows such as testing, building, deploying, and releasing applications.

### Q2. What is CI?

Continuous Integration is a development practice in which code changes are frequently integrated and automatically validated through processes such as testing and building.

### Q3. What is CD?

CD stands for Continuous Delivery or Continuous Deployment.

Continuous Delivery prepares software for release, while Continuous Deployment automatically deploys qualifying changes to production.

### Q4. What is a GitHub Actions Workflow?

A workflow is an automated process defined in a YAML file that contains events, jobs, and steps.

### Q5. Where are GitHub Actions workflow files stored?

Inside:

```text
.github/workflows/
```

### Q6. What is an Event in GitHub Actions?

An event is an occurrence in GitHub that triggers a workflow, such as a push, Pull Request, or release.

### Q7. What is a Job?

A job is a collection of steps that execute on a runner.

### Q8. What is a Step?

A step is an individual operation inside a job.

### Q9. What is an Action?

An Action is a reusable unit of automation that performs a specific task.

### Q10. What is a Runner?

A runner is the machine or execution environment that executes workflow jobs.

### Q11. What is the difference between GitHub-hosted and self-hosted runners?

GitHub-hosted runners are managed by GitHub, while self-hosted runners are configured and maintained by the user or organization.

### Q12. What is the difference between `run` and `uses`?

`run` executes shell commands, while `uses` executes a reusable Action.

### Q13. What is the purpose of `runs-on`?

It specifies the runner environment on which a job should execute.

Example:

```yaml
runs-on: ubuntu-latest
```

### Q14. What is the purpose of `needs`?

It defines dependencies between jobs.

Example:

```yaml
build:
  needs: test
```

The build job waits for the test job.

### Q15. Can multiple jobs execute in parallel?

Yes. Independent jobs can execute in parallel by default. Dependencies can be configured using `needs`.

### Q16. What is `workflow_dispatch`?

It is an event that allows users to manually trigger a workflow.

### Q17. What is the purpose of GitHub Secrets?

GitHub Secrets store sensitive information such as API keys, passwords, and deployment credentials.

### Q18. What is the purpose of `actions/checkout`?

It checks out the repository code so that workflow steps can access it.

### Q19. What is the purpose of `actions/setup-node`?

It configures a Node.js environment on the runner.

### Q20. What is the GitHub Actions Marketplace?

It is a directory of reusable Actions that developers can discover and use in their workflows.

### Q21. What is the difference between Continuous Delivery and Continuous Deployment?

Continuous Delivery prepares changes for release, usually with a manual production approval. Continuous Deployment automatically deploys qualifying changes to production.

### Q22. Can GitHub Actions automatically deploy a Next.js application?

Yes. You can configure workflows to build and deploy a Next.js application to a supported hosting platform.

### Q23. What happens if a workflow step fails?

By default, subsequent steps in that job are skipped unless their execution conditions allow them to run.

### Q24. What is a YAML file?

YAML is a human-readable data serialization format used by GitHub Actions to define workflow configuration.

### Q25. Why should third-party Actions be reviewed before use?

Actions execute code within the workflow environment and may have access to repository files, permissions, and secrets. Untrusted Actions can introduce security risks.

---

# 25. Knowledge Check

Try answering these questions without referring to the notes.

1. What is GitHub Actions?
2. Why do we need workflow automation?
3. What is Continuous Integration?
4. What is Continuous Delivery?
5. What is Continuous Deployment?
6. What is the difference between Continuous Delivery and Continuous Deployment?
7. What is a GitHub Actions Workflow?
8. What is an Event?
9. Name ten GitHub Actions events.
10. What is the purpose of the `push` event?
11. What is the purpose of the `pull_request` event?
12. What is `workflow_dispatch`?
13. What is a Job?
14. What is a Step?
15. What is an Action?
16. What is a Runner?
17. What is the difference between GitHub-hosted and self-hosted runners?
18. Where should workflow YAML files be stored?
19. What is the purpose of `name`?
20. What is the purpose of `on`?
21. What is the purpose of `jobs`?
22. What is the purpose of `runs-on`?
23. What is the difference between `run` and `uses`?
24. What is the purpose of `with`?
25. What is the purpose of `needs`?
26. Can independent jobs execute in parallel?
27. What are GitHub Secrets?
28. Why should you avoid hardcoding passwords in workflow files?
29. What is GitHub Actions Marketplace?
30. Explain the complete lifecycle of a GitHub Actions workflow.

---

# 26. Final Revision

| Topic | Key Point |
|---|---|
| GitHub Actions | Automation and CI/CD platform |
| CI | Continuous Integration |
| CD | Continuous Delivery / Deployment |
| Workflow | Complete automation process |
| Event | Trigger for a workflow |
| Job | Collection of steps |
| Step | Individual operation |
| Action | Reusable automation component |
| Runner | Environment that executes jobs |
| GitHub-hosted Runner | Managed by GitHub |
| Self-hosted Runner | Managed by you |
| YAML | Workflow configuration format |
| `.github/workflows/` | Workflow directory |
| `on` | Defines triggers |
| `jobs` | Defines jobs |
| `runs-on` | Selects runner |
| `steps` | Defines operations |
| `uses` | Executes an Action |
| `run` | Executes shell commands |
| `with` | Passes Action inputs |
| `needs` | Defines job dependencies |
| `env` | Defines environment variables |
| `secrets` | Provides access to stored secrets |
| Marketplace | Discover reusable Actions |

---

## Phase 35 Completed

You now understand:

- What GitHub Actions is.
- Why automation is important.
- Continuous Integration.
- Continuous Delivery.
- Continuous Deployment.
- GitHub Actions architecture.
- Workflows and events.
- Jobs and steps.
- Actions and runners.
- GitHub-hosted vs self-hosted runners.
- Workflow YAML structure.
- Important YAML keywords.
- Workflow execution lifecycle.
- GitHub Actions Marketplace.
- Environment variables and Secrets.
- Creating your first Node.js CI workflow.

---

## Next Phase: Phase 36 – GitHub Actions Practical

Topics we will cover:

1. Creating GitHub Actions workflows from scratch.
2. Understanding workflow YAML in depth.
3. Creating a workflow triggered by push.
4. Creating a workflow triggered by Pull Requests.
5. Creating manually triggered workflows.
6. Running multiple jobs.
7. Understanding job dependencies.
8. Using multiple steps.
9. Executing shell commands.
10. Setting up Node.js.
11. Installing dependencies.
12. Running automated tests.
13. Building a Node.js application.
14. Working with environment variables.
15. Using GitHub Secrets.
16. Uploading workflow artifacts.
17. Downloading workflow artifacts.
18. Caching npm dependencies.
19. Debugging failed workflows.
20. Practical Node.js CI pipeline.
21. Interview questions.

**Next: Phase 36 – GitHub Actions Practical.**