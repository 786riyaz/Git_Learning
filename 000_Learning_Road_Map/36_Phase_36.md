# Phase 36: GitHub Actions Practical – Complete Hands-on Guide

In Phase 35, we learned the concepts and architecture of GitHub Actions.

Now we will implement GitHub Actions workflows practically.

By the end of this phase, you will be able to create automated workflows for Node.js applications that can:

- Run automatically when code is pushed.
- Execute tests when Pull Requests are created.
- Run workflows manually.
- Execute multiple jobs.
- Manage job dependencies.
- Install Node.js and project dependencies.
- Run tests and build applications.
- Use environment variables and GitHub Secrets.
- Upload and download workflow artifacts.
- Cache npm dependencies.
- Debug failed workflows.

We will use a **Node.js Expense Tracker application** for practical examples.

---

# 1. Understanding the Practical Project Structure

First, let's understand the project we will use.

Suppose your Node.js application has this structure:

```text
expense-tracker/
│
├── src/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   └── app.js
│
├── tests/
│   └── app.test.js
│
├── package.json
├── package-lock.json
├── .gitignore
│
└── .github/
    └── workflows/
```

We will create different workflows inside:

```text
.github/workflows/
```

For example:

```text
.github/
│
└── workflows/
    │
    ├── ci.yml
    ├── pull-request.yml
    ├── manual.yml
    ├── multi-job.yml
    └── build.yml
```

Each YAML file defines a separate workflow.

**Important:** You do not need to create all these files immediately. We will create them one by one.

---

# 2. Creating a Workflow Triggered by Push

Let's start with the simplest practical workflow.

### Objective

Whenever you push code to the `main` branch, GitHub Actions should automatically execute a workflow.

### Step 1: Open Your Project

Open your Expense Tracker project in VS Code.

### Step 2: Create the Workflow Directory

Create:

```text
.github/workflows/
```

Using PowerShell:

```powershell
New-Item -ItemType Directory -Force .github/workflows
```

### Step 3: Create a Workflow File

Create:

```text
.github/workflows/push.yml
```

### Step 4: Add the Following YAML

```yaml
name: Push Workflow

on:
  push:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Print message
        run: echo "Code pushed to main branch"

      - name: Show current directory
        run: pwd

      - name: List project files
        run: ls -la
```

### Step 5: Understand the Code

**Workflow Name**

```yaml
name: Push Workflow
```

Defines the workflow name.

**Trigger**

```yaml
on:
  push:
    branches:
      - main
```

The workflow executes when a push event occurs on the `main` branch.

**Job**

```yaml
jobs:
  test:
```

Defines a job named `test`.

**Runner**

```yaml
runs-on: ubuntu-latest
```

The job executes on an Ubuntu runner.

**Steps**

```yaml
steps:
  - name: Print message
    run: echo "Code pushed to main branch"
```

Executes a shell command.

### Step 6: Commit and Push

```bash
git add .

git commit -m "ci: add push workflow"

git push origin main
```

### Step 7: Check GitHub Actions

Open your GitHub repository.

Navigate to:

```text
Repository → Actions
```

You should see:

```text
Push Workflow
```

Click the workflow run to inspect its execution logs.

### Expected Result

```text
Print message          ✓
Show current directory ✓
List project files     ✓
```

Congratulations! You have created your first practical GitHub Actions workflow.

---

# 3. Creating a Workflow Triggered by Pull Requests

In professional development, testing code before merging it into the main branch is extremely important.

GitHub Actions allows you to execute workflows whenever Pull Request activities occur.

### Objective

Whenever a developer creates or updates a Pull Request targeting `main`, automatically execute tests.

### Step 1: Create a Workflow File

```text
.github/workflows/pull-request.yml
```

### Step 2: Add the Following YAML

```yaml
name: Pull Request Workflow

on:
  pull_request:
    branches:
      - main

jobs:
  validate:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Print message
        run: echo "Pull Request validation started"

      - name: Show branch information
        run: echo "Pull Request validation completed"
```

### Step 3: Understand the Trigger

```yaml
on:
  pull_request:
    branches:
      - main
```

This means:

- A Pull Request targeting `main` can trigger the workflow.
- A Pull Request targeting another branch will not match this filter.

**Important:** The `branches` filter under `pull_request` refers to the target branch, not the source branch.

### Step 4: Create a Feature Branch

```bash
git switch -c feature/user-profile
```

Make a small change.

For example, create:

```text
profile.js
```

Add:

```javascript
function getUserProfile() {
    return {
        name: "John",
        email: "john@example.com"
    };
}

module.exports = getUserProfile;
```

Commit and push:

```bash
git add .

git commit -m "feat: add user profile"

git push -u origin feature/user-profile
```

### Step 5: Create a Pull Request

Open GitHub.

Create a Pull Request:

```text
Base: main

Compare: feature/user-profile
```

After creating the Pull Request, GitHub Actions should automatically execute the workflow.

### Expected Workflow

```text
Create Pull Request
        |
        v
GitHub Detects Event
        |
        v
Pull Request Workflow Starts
        |
        v
Checkout Repository
        |
        v
Execute Validation
        |
        v
Show Result
```

### Why Is This Important?

Suppose five developers are working on the same application.

Every Pull Request can automatically trigger:

- Unit tests.
- Integration tests.
- ESLint.
- TypeScript checks.
- Application builds.

This helps identify problems before merging code into `main`.

---

# 4. Understanding Pull Request Event Types

The `pull_request` event supports different activity types.

You can specify which activities should trigger your workflow.

### Example

```yaml
name: Pull Request Events

on:
  pull_request:
    types:
      - opened
      - synchronize
      - reopened
```

Let's understand them.

| Event Type | Meaning |
|---|---|
| `opened` | Pull Request created |
| `synchronize` | New commits pushed to the PR branch |
| `reopened` | Previously closed Pull Request reopened |
| `closed` | Pull Request closed |
| `edited` | Pull Request information edited |
| `ready_for_review` | Draft PR marked ready for review |
| `converted_to_draft` | PR converted into a draft |

### Example Workflow

```text
Developer Creates PR
        |
        v
      opened
        |
        v
GitHub Actions Runs
        |
        v
Developer Pushes More Commits
        |
        v
    synchronize
        |
        v
GitHub Actions Runs Again
```

This ensures that new code changes are also validated.

**Important:** If you do not specify `types`, GitHub uses the default activity types for that event.

---

# 5. Creating a Manually Triggered Workflow

Sometimes you don't want a workflow to execute automatically.

You want to start it manually.

For example:

- Run tests when required.
- Generate a report.
- Perform a maintenance task.
- Start a deployment.
- Run database validation.

GitHub Actions provides:

```yaml
workflow_dispatch
```

### Step 1: Create a Workflow File

```text
.github/workflows/manual.yml
```

### Step 2: Add the Following YAML

```yaml
name: Manual Workflow

on:
  workflow_dispatch:

jobs:
  manual-job:
    runs-on: ubuntu-latest

    steps:
      - name: Start workflow
        run: echo "Manual workflow started"

      - name: Execute task
        run: echo "Executing maintenance task"

      - name: Finish workflow
        run: echo "Workflow completed"
```

### Step 3: Commit and Push

```bash
git add .

git commit -m "ci: add manual workflow"

git push origin main
```

### Step 4: Open GitHub Actions

Navigate to:

```text
Repository → Actions
```

Select:

```text
Manual Workflow
```

You should see:

```text
Run workflow
```

Click it to start the workflow.

### Execution Flow

```text
User Clicks Run Workflow
          |
          v
workflow_dispatch Event
          |
          v
GitHub Starts Workflow
          |
          v
Runner Executes Job
          |
          v
Workflow Completed
```

### Important

A manually triggered workflow must be present on the repository's default branch to be available through the normal GitHub UI workflow dispatch process.

---

# 6. Understanding Workflow Inputs

You can accept input values when a workflow is triggered manually.

For example, suppose you want to select an environment:

- Development
- Staging
- Production

### Example

```yaml
name: Manual Deployment

on:
  workflow_dispatch:
    inputs:
      environment:
        description: Select deployment environment
        required: true
        type: choice
        options:
          - development
          - staging
          - production

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Display selected environment
        run: echo "Selected environment is ${{ inputs.environment }}"
```

### Understanding the Input Configuration

```yaml
inputs:
  environment:
```

Defines an input named `environment`.

```yaml
description: Select deployment environment
```

Explains the input.

```yaml
required: true
```

Makes the input mandatory.

```yaml
type: choice
```

Creates a dropdown selection.

```yaml
options:
  - development
  - staging
  - production
```

Defines the available choices.

### Accessing the Input

```yaml
${{ inputs.environment }}
```

This is a GitHub Actions expression.

It retrieves the value selected by the user.

### Example

Suppose you select:

```text
staging
```

The workflow prints:

```text
Selected environment is staging
```

### Other Input Types

| Type | Purpose |
|---|---|
| `string` | Text input |
| `boolean` | True or false |
| `choice` | Dropdown selection |
| `number` | Numeric input |
| `environment` | Select a GitHub environment |

**Security Note:** Never use manually supplied input directly in shell commands without proper validation and quoting. Treat user-controlled input as untrusted data.

---

# 7. Creating a Workflow With Multiple Jobs

A workflow can contain multiple jobs.

Let's understand this practically.

### Objective

Create two jobs:

1. Test Job.
2. Build Job.

### Workflow File

```text
.github/workflows/multi-job.yml
```

### YAML Code

```yaml
name: Multiple Jobs Workflow

on:
  push:
    branches:
      - main

jobs:
  test:
    name: Test Application
    runs-on: ubuntu-latest

    steps:
      - name: Execute tests
        run: echo "Running application tests"

  build:
    name: Build Application
    runs-on: ubuntu-latest

    steps:
      - name: Build application
        run: echo "Building application"
```

### What Happens?

Both jobs are independent.

GitHub can execute them in parallel.

```text
          Workflow
              |
        +-----+-----+
        |           |
        v           v
     Test Job    Build Job
        |           |
        v           v
     Complete    Complete
```

### Important Concept

Each job normally receives its own fresh runner environment.

Therefore, files created inside one job are not automatically available in another job.

If one job needs files from another, you can transfer them using artifacts.

We will cover this shortly.

---

# 8. Understanding Job Dependencies Using `needs`

Sometimes one job must finish before another job starts.

For example:

- First run tests.
- Then build the application.
- Finally deploy the application.

You can use:

```yaml
needs
```

### Example

```yaml
name: Sequential Workflow

on:
  push:
    branches:
      - main

jobs:
  test:
    name: Test Application
    runs-on: ubuntu-latest

    steps:
      - name: Run tests
        run: echo "Tests completed"

  build:
    name: Build Application
    needs: test
    runs-on: ubuntu-latest

    steps:
      - name: Build application
        run: echo "Build completed"

  deploy:
    name: Deploy Application
    needs: build
    runs-on: ubuntu-latest

    steps:
      - name: Deploy application
        run: echo "Deployment completed"
```

### Execution Flow

```text
Test Job
    |
    v
Build Job
    |
    v
Deploy Job
```

The `needs` keyword defines the dependency.

### Multiple Dependencies

Suppose deployment requires both tests and security checks to pass.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - run: echo "Tests passed"

  security:
    runs-on: ubuntu-latest

    steps:
      - run: echo "Security checks passed"

  deploy:
    needs:
      - test
      - security

    runs-on: ubuntu-latest

    steps:
      - run: echo "Deployment started"
```

Execution:

```text
         +----------+
         |          |
         v          v
      Test Job  Security Job
         |          |
         +-----+----+
               |
               v
           Deploy Job
```

### What Happens if a Required Job Fails?

Suppose:

```text
Test Job → Failed
Build Job → Skipped
Deploy Job → Skipped
```

By default, dependent jobs are skipped if a required dependency fails or is skipped.

You can change this behavior using conditional expressions such as:

```yaml
if: always()
```

For example:

```yaml
cleanup:
  needs: test
  if: always()
  runs-on: ubuntu-latest

  steps:
    - run: echo "Cleanup task executed"
```

This allows the cleanup job to run even if the test job fails.

**Important:** `always()` is useful for cleanup and reporting. It should not be used carelessly for production deployment.

---

# 9. Understanding Shell Commands in GitHub Actions

You can execute shell commands directly inside workflow steps using:

```yaml
run:
```

### Example

```yaml
steps:
  - name: Print message
    run: echo "Hello GitHub Actions"

  - name: Display current directory
    run: pwd

  - name: List files
    run: ls -la
```

### Executing Multiple Commands

You can use the pipe symbol:

```yaml
steps:
  - name: Execute multiple commands
    run: |
      echo "Starting workflow"

      pwd

      ls -la

      echo "Workflow completed"
```

The `|` syntax allows multiline YAML strings.

### Windows PowerShell Example

If you use a Windows runner:

```yaml
jobs:
  test:
    runs-on: windows-latest

    steps:
      - name: Print message
        run: Write-Output "Hello from Windows"

      - name: Display directory
        run: Get-Location

      - name: List files
        run: Get-ChildItem
```

### Common Commands

| Command | Purpose |
|---|---|
| `pwd` | Display current directory |
| `ls -la` | List files on Linux/macOS |
| `echo` | Print text |
| `node --version` | Display Node.js version |
| `npm --version` | Display npm version |
| `npm ci` | Install dependencies from lockfile |
| `npm test` | Run tests |
| `npm run build` | Build application |

### Important

The default shell depends on the runner operating system.

You can explicitly configure the shell:

```yaml
- name: Execute command
  shell: bash
  run: echo "Hello"
```

Or on Windows:

```yaml
- name: Execute PowerShell command
  shell: pwsh
  run: Write-Output "Hello"
```

---

# 10. Setting Up Node.js in GitHub Actions

Now let's work with a real Node.js environment.

GitHub-hosted runners may have multiple tools preinstalled, but you should explicitly configure the Node.js version your project requires.

GitHub provides:

```text
actions/setup-node
```

### Example

```yaml
name: Node.js Setup

on:
  push:
    branches:
      - main

jobs:
  setup:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Setup Node.js
        uses: actions/setup-node@v7
        with:
          node-version: 22

      - name: Display Node.js version
        run: node --version

      - name: Display npm version
        run: npm --version
```

### Understanding the Setup

```yaml
uses: actions/setup-node@v7
```

Uses the official Node.js setup Action.

```yaml
with:
  node-version: 22
```

Specifies Node.js 22.

### Why Explicitly Set Node.js Version?

Suppose your local development environment uses Node.js 22.

But the GitHub runner uses another version.

This can create differences in:

- Package compatibility.
- JavaScript features.
- Build behavior.
- Runtime behavior.

Setting the version explicitly helps maintain consistency.

### Alternative: Use `.nvmrc`

You can maintain your Node.js version in a file:

```text
.nvmrc
```

Example content:

```text
22
```

Then configure:

```yaml
- name: Setup Node.js
  uses: actions/setup-node@v7
  with:
    node-version-file: '.nvmrc'
```

Now GitHub Actions reads the version from your project file.

The `setup-node` Action also supports npm caching and other package-manager options. See its official documentation for current inputs and behavior. [GitHub](https://github.com/actions/setup-node?utm_source=chatgpt.com)

---

# 11. Installing Project Dependencies

Once Node.js is configured, you can install dependencies.

For npm projects, the recommended command in CI is generally:

```bash
npm ci
```

### What Is `npm ci`?

`npm ci` performs a clean and reproducible installation using the dependency versions recorded in `package-lock.json`.

### `npm install` vs `npm ci`

| Feature | `npm install` | `npm ci` |
|---|---|---|
| Purpose | Install or update dependencies | Clean CI installation |
| Lockfile | Can update it | Uses it as the installation source |
| Existing `node_modules` | May update existing installation | Removes existing `node_modules` first |
| Lockfile Required | Not always | Yes |
| CI Usage | Possible | Generally preferred |

### Example Workflow

```yaml
name: Install Dependencies

on:
  push:
    branches:
      - main

jobs:
  install:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Setup Node.js
        uses: actions/setup-node@v7
        with:
          node-version: 22

      - name: Install dependencies
        run: npm ci
```

### Important

If you use `npm ci`, commit your `package-lock.json` file to GitHub.

Also ensure that `package.json` and `package-lock.json` are synchronized.

---

# 12. Running Automated Tests

Testing is one of the most important CI activities.

Suppose your Node.js project has a test script.

Example `package.json`:

```json
{
  "name": "expense-tracker",
  "version": "1.0.0",
  "scripts": {
    "test": "node --test"
  }
}
```

Suppose you have:

```text
tests/
    app.test.js
```

Example test:

```javascript
const test = require("node:test");
const assert = require("node:assert");

function calculateTotal(expenses) {
    return expenses.reduce((total, expense) => {
        return total + expense.amount;
    }, 0);
}

test("should calculate total expenses", () => {
    const expenses = [
        { amount: 100 },
        { amount: 200 },
        { amount: 300 }
    ];

    assert.strictEqual(calculateTotal(expenses), 600);
});
```

### Workflow

```yaml
name: Node.js Tests

on:
  push:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Setup Node.js
        uses: actions/setup-node@v7
        with:
          node-version: 22

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test
```

### Expected Result

If tests pass:

```text
Tests: 1 passed
```

If a test fails:

```text
Tests: 1 failed
```

The workflow will normally fail when the test command exits with a non-zero status.

### Why Is This Useful?

Suppose a developer changes the expense calculation logic.

If the change breaks existing functionality, GitHub Actions can detect it before the Pull Request is merged.

---

# 13. Building a Node.js Application

After testing, you may want to build your application.

For example, a Next.js project generally has a build command:

```bash
npm run build
```

### Example `package.json`

```json
{
  "name": "expense-tracker",
  "version": "1.0.0",
  "scripts": {
    "test": "node --test",
    "build": "next build"
  },
  "dependencies": {
    "next": "^15.0.0",
    "react": "^19.0.0",
    "react-dom": "^19.0.0"
  }
}
```

The versions above are illustrative. Your actual project should use its committed dependencies and lockfile.

### Workflow

```yaml
name: Node.js Build

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Setup Node.js
        uses: actions/setup-node@v7
        with:
          node-version: 22

      - name: Install dependencies
        run: npm ci

      - name: Build application
        run: npm run build
```

### What Happens?

```text
Push Code
    |
    v
Checkout Repository
    |
    v
Setup Node.js
    |
    v
Install Dependencies
    |
    v
Build Next.js Application
    |
    v
Check Build Result
```

If the build succeeds, GitHub Actions marks the job as successful.

**Important:** A successful build does not necessarily mean the application works correctly in production. Runtime testing and deployment validation are separate activities.

---

# 14. Understanding Environment Variables

Environment variables allow you to configure an application without hardcoding values in your source code.

Suppose your application uses:

```text
NODE_ENV
PORT
DATABASE_NAME
API_BASE_URL
```

You can define these variables in GitHub Actions.

### Workflow-Level Environment Variables

```yaml
name: Environment Variables

on:
  push:
    branches:
      - main

env:
  NODE_ENV: test
  APP_NAME: expense-tracker

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Display environment
        run: |
          echo "Environment: $NODE_ENV"
          echo "Application: $APP_NAME"
```

The variables are available throughout the workflow.

### Job-Level Environment Variables

```yaml
jobs:
  test:
    runs-on: ubuntu-latest

    env:
      NODE_ENV: test

    steps:
      - name: Display environment
        run: echo "$NODE_ENV"
```

The variable is available within that job.

### Step-Level Environment Variables

```yaml
steps:
  - name: Run tests
    run: npm test
    env:
      NODE_ENV: test
```

The variable is available only to that step.

### Environment Variable Scope

| Location | Scope |
|---|---|
| Workflow-level `env` | All jobs and their steps |
| Job-level `env` | All steps in that job |
| Step-level `env` | Only that step |

When the same variable is defined at multiple levels, the most specific definition takes precedence.

For example:

```text
Workflow NODE_ENV = development

Job NODE_ENV = test

Step NODE_ENV = production
```

Inside that step, the value is:

```text
production
```

GitHub documents these variable scopes in its workflow configuration reference. [GitHub Docs](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-variables?WT.mc_id=DP-MVP-5004032\&utm_source=chatgpt.com)

---

# 15. Understanding GitHub Secrets Practically

Suppose your application needs a database connection string.

Example:

```text
mongodb+srv://username:password@cluster.example.mongodb.net/expense
```

You should never directly write this connection string inside a workflow file.

Instead, store it as a GitHub Secret.

### Step 1: Open Repository Settings

Navigate to:

```text
Repository → Settings
```

### Step 2: Open Secrets and Variables

Select:

```text
Secrets and variables → Actions
```

### Step 3: Create a Repository Secret

Click:

```text
New repository secret
```

Enter:

```text
Name:
MONGODB_URI

Secret:
Your actual MongoDB connection string
```

### Step 4: Access the Secret in YAML

```yaml
name: Database Test

on:
  workflow_dispatch:

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Test database configuration
        run: node test-database.js
        env:
          MONGODB_URI: ${{ secrets.MONGODB_URI }}
```

### Understanding This Expression

```yaml
${{ secrets.MONGODB_URI }}
```

It retrieves the secret named `MONGODB_URI`.

The secret is passed to the process as an environment variable.

### Access It in Node.js

```javascript
const uri = process.env.MONGODB_URI;

if (!uri) {
    throw new Error("MONGODB_URI is not configured");
}

console.log("Database configuration is available");
```

Do not print the actual connection string.

### Important Security Rules

- Never commit passwords.
- Never print secrets in workflow logs.
- Do not expose deployment credentials to untrusted Pull Request workflows.
- Use least-privilege credentials.
- Rotate credentials if they are exposed.

GitHub provides repository, organization, and environment-level secrets, subject to permissions and configuration.

---

# 16. Understanding Workflow Artifacts

An **Artifact** is a file or collection of files produced during a workflow run and stored by GitHub.

Artifacts allow you to preserve and share build outputs between jobs or download them after the workflow completes.

### Example

Suppose you build a Next.js application.

The build produces:

```text
.next/
```

You may want to upload the build output as an artifact.

Other examples include:

- Test reports.
- Coverage reports.
- Compiled application files.
- ZIP packages.
- Log files.
- Generated documentation.

### Artifact Workflow

```text
Build Job
    |
    v
Generate Files
    |
    v
Upload Artifact
    |
    v
GitHub Stores Artifact
    |
    v
Download Artifact
    |
    v
Another Job Uses Files
```

### Step 1: Create an Artifact Workflow

File:

```text
.github/workflows/artifact.yml
```

### Step 2: Add YAML

```yaml
name: Artifact Workflow

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Create build directory
        run: |
          mkdir -p dist
          echo "Expense Tracker Build" > dist/index.txt

      - name: Upload build artifact
        uses: actions/upload-artifact@v7
        with:
          name: expense-tracker-build
          path: dist/
```

### Understanding Upload

```yaml
uses: actions/upload-artifact@v7
```

Uses the official artifact upload Action.

```yaml
name: expense-tracker-build
```

Defines the artifact name.

```yaml
path: dist/
```

Specifies which files should be uploaded.

### Step 3: Push the Workflow

```bash
git add .

git commit -m "ci: add artifact upload workflow"

git push origin main
```

### Step 4: Check GitHub

Open:

```text
Repository → Actions
```

Open the workflow run.

You should find an artifact named:

```text
expense-tracker-build
```

You can download it from the workflow run summary.

GitHub automatically stores workflow artifacts for a retention period. The default is generally 90 days, and the period can be configured within supported limits. [GitHub Docs](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/download-workflow-artifacts?utm_source=chatgpt.com)

---

# 17. Downloading Workflow Artifacts

Now suppose one job creates an artifact and another job needs to use it.

You can use:

```text
actions/download-artifact
```

### Example

```yaml
name: Upload and Download Artifact

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Create build directory
        run: |
          mkdir -p dist
          echo "Build output" > dist/index.txt

      - name: Upload artifact
        uses: actions/upload-artifact@v7
        with:
          name: build-output
          path: dist/

  test:
    needs: build
    runs-on: ubuntu-latest

    steps:
      - name: Download artifact
        uses: actions/download-artifact@v7
        with:
          name: build-output
          path: downloaded/

      - name: Display downloaded files
        run: ls -la downloaded/
```

### Execution Flow

```text
Build Job
    |
    v
Create dist/
    |
    v
Upload Artifact
    |
    v
Test Job Starts
    |
    v
Download Artifact
    |
    v
Use Downloaded Files
```

### Important

Jobs normally run on separate runner environments.

The second job does not automatically receive the first job's filesystem.

Artifacts provide a way to transfer files between jobs.

### Artifact vs Cache

| Artifact | Cache |
|---|---|
| Stores workflow output files | Stores reusable dependencies or data |
| Used to share build outputs | Used to speed up future workflows |
| Can be downloaded from workflow runs | Restored when a matching cache key is found |
| Example: build ZIP | Example: npm package cache |

---

# 18. Understanding Dependency Caching

Dependency installation can take time.

Suppose your Node.js application contains 100 npm packages.

Every workflow run executes:

```bash
npm ci
```

Installing dependencies repeatedly can increase execution time.

Caching helps reduce this overhead.

### What Is Caching?

Caching means temporarily storing reusable data so future workflow runs can restore it instead of downloading everything again.

For npm, the cache typically stores downloaded package data, not the project's `node_modules` directory.

### Using `setup-node` to Cache npm

The simplest approach is:

```yaml
name: Node.js CI With Cache

on:
  push:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Setup Node.js and npm cache
        uses: actions/setup-node@v7
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test
```

### What Does This Do?

```yaml
cache: npm
```

Configures npm dependency caching through the setup-node Action.

It uses the dependency lockfile to generate a cache key.

### Why Is the Lockfile Important?

Suppose your project has:

```text
package-lock.json
```

You install a new package.

The lockfile changes.

GitHub Actions can calculate a different cache key based on the changed lockfile.

This prevents the workflow from incorrectly reusing a cache associated with a different dependency set.

### What Happens?

First run:

```text
No Matching Cache
       |
       v
Download npm Package Data
       |
       v
Install Dependencies
       |
       v
Save Cache
```

Later run:

```text
Find Matching Cache
       |
       v
Restore npm Package Data
       |
       v
Install Dependencies
```

**Important:** Caching does not eliminate the need to run `npm ci`. It makes the installation process more efficient.

The official setup-node Action provides built-in caching support for npm, Yarn, and pnpm. [GitHub](https://github.com/actions/setup-node?utm_source=chatgpt.com)

---

# 19. Understanding Cache Keys

When using the lower-level `actions/cache` Action, you can define your own cache key.

Example:

```yaml
- name: Cache npm packages
  uses: actions/cache@v6
  with:
    path: ~/.npm
    key: npm-${{ runner.os }}-${{ hashFiles('**/package-lock.json') }}
    restore-keys: |
      npm-${{ runner.os }}-
```

Let's understand each part.

### `path`

```yaml
path: ~/.npm
```

Defines the directory to cache.

### `key`

```yaml
key: npm-${{ runner.os }}-${{ hashFiles('**/package-lock.json') }}
```

Defines the unique cache key.

It contains:

- `npm`: Cache name.
- `${{ runner.os }}`: Operating system.
- `${{ hashFiles(...) }}`: Hash of matching lockfiles.

### `restore-keys`

```yaml
restore-keys: |
  npm-${{ runner.os }}-
```

Provides fallback keys when an exact cache key is unavailable.

### Understanding `hashFiles()`

```yaml
${{ hashFiles('**/package-lock.json') }}
```

Calculates a hash based on matching package-lock files.

If the dependency lockfile changes, the hash can change too.

### Why Are Cache Keys Important?

They help ensure that cached dependencies correspond to the correct dependency configuration.

**Security Note:** Be careful when sharing caches across trusted and untrusted workflows. Do not give untrusted workflows unnecessary cache write access. GitHub documents cache isolation and access controls in its dependency-caching reference. [GitHub](https://github.com/actions/setup-node/blob/main/README.md?utm_source=chatgpt.com)

---

# 20. Debugging Failed GitHub Actions Workflows

Sometimes your workflow fails.

Debugging is an important skill for working with GitHub Actions.

### Example

Suppose your workflow shows:

```text
Checkout repository       ✓
Setup Node.js             ✓
Install dependencies      ✓
Run tests                 ✗
Build application         Skipped
```

The test step failed.

You need to identify why.

## 20.1 Check Workflow Logs

Open:

```text
Repository → Actions
```

Select the failed workflow run.

Click the failed job.

Expand the failed step.

GitHub displays the execution logs.

### Example Error

```text
Error: Cannot find module 'express'
```

Possible cause:

Dependencies were not installed correctly, or the dependency is missing from the project configuration.

Solution:

Check:

```text
package.json
package-lock.json
```

Then run locally:

```bash
npm install express
```

Commit the updated dependency files.

## 20.2 Check YAML Syntax

Incorrect indentation can cause workflow parsing errors.

Incorrect:

```yaml
jobs:
test:
runs-on: ubuntu-latest
```

Correct:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
```

YAML indentation matters.

## 20.3 Check the Workflow File Location

Make sure the file is stored inside:

```text
.github/workflows/
```

## 20.4 Check the Trigger

Example:

```yaml
on:
  push:
    branches:
      - main
```

If you push to `development`, the workflow will not run.

## 20.5 Check Required Scripts

If your workflow executes:

```yaml
run: npm run build
```

But `package.json` does not contain a build script, the workflow fails.

Check:

```json
{
  "scripts": {
    "build": "next build"
  }
}
```

## 20.6 Enable Debug Logging

GitHub Actions supports additional debugging logs.

You can configure repository or organization secrets:

```text
ACTIONS_STEP_DEBUG=true
ACTIONS_RUNNER_DEBUG=true
```

These settings enable additional diagnostic information.

Use them when necessary because logs can become very detailed.

Never expose credentials while debugging.

---

# 21. Understanding Conditions Using `if`

Sometimes you want a step or job to execute only when a particular condition is true.

GitHub Actions provides:

```yaml
if:
```

### Example 1: Execute Only on Main Branch

```yaml
jobs:
  deploy:
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest

    steps:
      - run: echo "Deploying main branch"
```

The job executes only when the reference matches `main`.

### Example 2: Execute After Failure

```yaml
steps:
  - name: Run tests
    run: npm test

  - name: Report failure
    if: failure()
    run: echo "Tests failed"
```

The second step executes if an earlier step in the job has failed.

### Example 3: Execute Always

```yaml
steps:
  - name: Cleanup
    if: always()
    run: echo "Cleanup executed"
```

This step runs regardless of the previous step outcomes, subject to workflow cancellation and other execution constraints.

### Common Conditional Functions

| Function | Purpose |
|---|---|
| `success()` | Previous required steps or dependencies succeeded |
| `failure()` | A previous step or dependency failed |
| `always()` | Evaluate as true even after failure or cancellation, subject to cancellation behavior |
| `cancelled()` | Workflow run was cancelled |
| `hashFiles()` | Calculate a file hash |

---

# 22. Practical Project: Complete Node.js CI Pipeline

Now let's combine everything we learned.

We will create a professional CI workflow for a Node.js application.

### Objective

Whenever code is pushed to `main` or a Pull Request targets `main`:

1. Check out the repository.
2. Set up Node.js.
3. Cache npm package data.
4. Install dependencies.
5. Run tests.
6. Build the application.
7. Upload build output.

### Project Structure

```text
expense-tracker/
│
├── src/
│
├── tests/
│
├── package.json
├── package-lock.json
│
└── .github/
    │
    └── workflows/
        │
        └── ci.yml
```

### Complete Workflow

File:

```text
.github/workflows/ci.yml
```

Code:

```yaml
name: Expense Tracker CI

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

jobs:
  test:
    name: Test and Build Application
    runs-on: ubuntu-latest

    permissions:
      contents: read

    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Setup Node.js
        uses: actions/setup-node@v7
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Build application
        run: npm run build

      - name: Upload build output
        uses: actions/upload-artifact@v7
        with:
          name: expense-tracker-build
          path: dist/
          if-no-files-found: error
```

### Understanding the Complete Workflow

**1. Workflow Name**

```yaml
name: Expense Tracker CI
```

**2. Events**

```yaml
on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main
```

Runs on pushes to `main` and qualifying Pull Request events targeting `main`.

**3. Job**

```yaml
jobs:
  test:
```

Defines the job.

**4. Runner**

```yaml
runs-on: ubuntu-latest
```

Runs the job on Ubuntu.

**5. Permissions**

```yaml
permissions:
  contents: read
```

Grants the workflow's `GITHUB_TOKEN` read access to repository contents.

This follows the principle of least privilege for a workflow that only needs to check out source code.

**6. Checkout**

```yaml
uses: actions/checkout@v7
```

Checks out the repository.

**7. Setup Node.js**

```yaml
uses: actions/setup-node@v7
with:
  node-version: 22
  cache: npm
```

Sets up Node.js 22 and configures npm caching.

**8. Install Dependencies**

```yaml
run: npm ci
```

Installs dependencies.

**9. Run Tests**

```yaml
run: npm test
```

Executes the test script.

**10. Build**

```yaml
run: npm run build
```

Builds the application.

**11. Upload Artifact**

```yaml
uses: actions/upload-artifact@v7
with:
  name: expense-tracker-build
  path: dist/
```

Uploads the generated `dist/` directory.

The `dist/` directory must actually exist after your build. If your application generates output elsewhere, change the path accordingly.

### Expected Execution

```text
Push / Pull Request
        |
        v
Checkout Repository
        |
        v
Setup Node.js
        |
        v
Restore npm Cache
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
Upload Artifact
        |
        v
Workflow Completed
```

---

# 23. Important GitHub Actions Security Practices

Before using GitHub Actions in production, understand these security practices.

### 1. Use Least-Privilege Permissions

Avoid giving every workflow unrestricted repository access.

Example:

```yaml
permissions:
  contents: read
```

Only add write permissions when necessary.

### 2. Never Hardcode Secrets

Bad:

```yaml
env:
  API_KEY: abc123secret
```

Better:

```yaml
env:
  API_KEY: ${{ secrets.API_KEY }}
```

### 3. Review Third-Party Actions

Use trusted and maintained Actions.

For sensitive production workflows, consider pinning Actions to full commit SHAs rather than relying only on movable version tags.

### 4. Protect Production Deployment

Use GitHub Environments and deployment protection rules for production deployments.

### 5. Be Careful With Pull Requests From Forks

Untrusted code from external contributors should not automatically receive sensitive secrets or privileged write permissions.

### 6. Do Not Print Sensitive Values

Avoid commands such as:

```bash
echo "$DATABASE_URL"
```

### 7. Protect Self-Hosted Runners

Do not execute untrusted code on privileged self-hosted runners.

---

# 24. Important GitHub Actions Commands and Syntax

| Syntax | Purpose |
|---|---|
| `on: push` | Trigger on push |
| `on: pull_request` | Trigger on Pull Request |
| `on: workflow_dispatch` | Manual execution |
| `on: schedule` | Scheduled execution |
| `jobs:` | Define jobs |
| `runs-on:` | Select runner |
| `steps:` | Define steps |
| `uses:` | Execute an Action |
| `run:` | Execute shell commands |
| `with:` | Pass Action inputs |
| `needs:` | Define job dependencies |
| `if:` | Set execution conditions |
| `env:` | Define environment variables |
| `secrets:` | Access secrets |
| `actions/checkout` | Check out repository |
| `actions/setup-node` | Set up Node.js |
| `actions/upload-artifact` | Upload artifacts |
| `actions/download-artifact` | Download artifacts |
| `actions/cache` | Cache reusable files |

---

# 25. Interview Questions and Answers

### Q1. How do you create a GitHub Actions workflow?

Create a YAML file inside:

```text
.github/workflows/
```

Define the workflow name, events, jobs, runners, and steps.

### Q2. How do you trigger a workflow whenever code is pushed to main?

```yaml
on:
  push:
    branches:
      - main
```

### Q3. How do you trigger a workflow when a Pull Request targets main?

```yaml
on:
  pull_request:
    branches:
      - main
```

### Q4. How do you manually trigger a workflow?

```yaml
on:
  workflow_dispatch:
```

### Q5. How do you create multiple jobs?

Define multiple job identifiers under the `jobs` keyword.

### Q6. How do you execute jobs sequentially?

Use the `needs` keyword.

```yaml
build:
  needs: test
```

### Q7. How do you execute shell commands?

Use the `run` keyword.

```yaml
- name: Run tests
  run: npm test
```

### Q8. How do you set up Node.js?

Use:

```yaml
- uses: actions/setup-node@v7
  with:
    node-version: 22
```

### Q9. Why is `npm ci` commonly used in CI workflows?

It installs dependencies using the lockfile and provides a clean, reproducible installation.

### Q10. How do you run tests in GitHub Actions?

```yaml
- name: Run tests
  run: npm test
```

### Q11. How do you build a Node.js application?

```yaml
- name: Build application
  run: npm run build
```

### Q12. What are GitHub Actions artifacts?

Artifacts are files generated during workflow execution that can be stored and downloaded later or shared between jobs.

### Q13. How do you upload artifacts?

Use:

```yaml
uses: actions/upload-artifact@v7
```

### Q14. How do you download artifacts?

Use:

```yaml
uses: actions/download-artifact@v7
```

### Q15. What is dependency caching?

Dependency caching stores reusable package data so future workflow runs can reduce installation time.

### Q16. Does npm caching store the node_modules directory?

The standard setup-node npm cache stores npm's package cache, not the project's `node_modules` directory.

### Q17. How do you configure npm caching?

```yaml
- uses: actions/setup-node@v7
  with:
    node-version: 22
    cache: npm
```

### Q18. What is the purpose of GitHub Secrets?

Secrets store sensitive information such as API keys, passwords, and deployment credentials.

### Q19. What is the purpose of `if: failure()`?

It allows a step or job to execute when a previous step or dependency has failed.

### Q20. How do you debug a failed workflow?

Open the Actions tab, select the failed workflow run, open the failed job, and inspect the step logs.

### Q21. What happens if a required job fails?

Jobs depending on it are normally skipped unless their conditions explicitly allow execution.

### Q22. What is the difference between Artifacts and Cache?

Artifacts store workflow output files, while caches store reusable data such as package-manager files to speed up future runs.

### Q23. What is the purpose of `permissions`?

It controls the permissions granted to the workflow's `GITHUB_TOKEN`.

### Q24. Can GitHub Actions build a Next.js application?

Yes. You can configure a workflow to install dependencies, run tests, and execute `npm run build`.

### Q25. Can GitHub Actions deploy an application automatically?

Yes. You can configure deployment workflows that publish applications to supported hosting platforms.

---

# 26. Knowledge Check

Try answering these questions without referring to the notes.

1. How do you create a workflow triggered by a push?
2. How do you create a workflow triggered by a Pull Request?
3. What does the `branches` filter do?
4. What is the difference between `opened` and `synchronize` Pull Request events?
5. How do you create a manually triggered workflow?
6. What is `workflow_dispatch`?
7. How can you accept input values in a manually triggered workflow?
8. How do you create multiple jobs?
9. What is the default execution behavior of independent jobs?
10. What is the purpose of `needs`?
11. What happens when a dependent job fails?
12. How do you execute multiple shell commands in one step?
13. How do you configure a Windows runner?
14. How do you set up Node.js?
15. What is the purpose of `npm ci`?
16. How do you run tests?
17. How do you build a Node.js application?
18. What are environment variables?
19. What is the difference between workflow-level and job-level environment variables?
20. What are GitHub Secrets?
21. How do you access a secret inside a workflow?
22. What are workflow artifacts?
23. How do you upload an artifact?
24. How do you download an artifact?
25. What is the difference between an artifact and a cache?
26. What is dependency caching?
27. Why is `package-lock.json` important for npm caching?
28. How do you debug a failed workflow?
29. What does `if: failure()` do?
30. Why should workflow permissions follow the principle of least privilege?
31. Explain the complete Node.js CI workflow created in this phase.

---

# 27. Final Revision

| Topic | Key Point |
|---|---|
| Push Workflow | Runs on push events |
| Pull Request Workflow | Runs on qualifying PR events |
| Manual Workflow | Uses `workflow_dispatch` |
| Workflow Inputs | Accept user-provided values |
| Multiple Jobs | Multiple jobs in one workflow |
| `needs` | Controls job dependencies |
| `run` | Executes shell commands |
| Node.js Setup | Uses `actions/setup-node` |
| Dependency Installation | `npm ci` |
| Testing | `npm test` |
| Build | `npm run build` |
| Environment Variables | Store non-sensitive configuration |
| GitHub Secrets | Store sensitive information |
| Artifacts | Store and transfer workflow output |
| Cache | Reuse package data |
| Cache Key | Identifies a cache |
| `if` | Controls conditional execution |
| `failure()` | Executes after failure |
| `always()` | Allows execution despite previous failures or cancellation, subject to cancellation behavior |
| Debugging | Inspect Actions workflow logs |
| Permissions | Control `GITHUB_TOKEN` access |

---

## Phase 36 Completed

You now understand how to practically:

- Create GitHub Actions workflows.
- Trigger workflows on push.
- Trigger workflows on Pull Requests.
- Create manually triggered workflows.
- Accept workflow inputs.
- Execute multiple jobs.
- Manage job dependencies.
- Execute shell commands.
- Set up Node.js.
- Install npm dependencies.
- Run automated tests.
- Build Node.js applications.
- Configure environment variables.
- Use GitHub Secrets.
- Upload and download artifacts.
- Cache npm dependencies.
- Debug failed workflows.
- Create a complete Node.js CI pipeline.

---

## Useful Official Documentation

For additional practical reference:

- [GitHub Actions Workflow Syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax?utm_source=chatgpt.com)
- [actions/setup-node Documentation](https://github.com/actions/setup-node?utm_source=chatgpt.com)
- [GitHub Actions Dependency Caching](https://github.com/actions/setup-node/blob/main/README.md?utm_source=chatgpt.com)
- [GitHub Actions Artifact Upload](https://github.com/actions/upload-artifact/blob/main/README.md?utm_source=chatgpt.com)
- [GitHub Actions Artifact Download](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/download-workflow-artifacts?utm_source=chatgpt.com)

**Version note:** The examples use current action major-version references such as `checkout@v7`, `setup-node@v7`, and artifact actions `@v7`. Action versions evolve, so check their official repositories when creating production workflows.

---

# Next Phase: Phase 37 – CI/CD with GitHub Actions

Topics we will cover:

1. Understanding CI/CD architecture.
2. Complete CI/CD pipeline.
3. CI vs CD.
4. Automated testing pipelines.
5. Build pipelines.
6. Deployment pipelines.
7. Deploying Node.js applications.
8. Deploying Express.js applications.
9. Deploying Next.js applications.
10. GitHub Actions with Vercel.
11. GitHub Actions with AWS.
12. Environment-based deployments.
13. Development, Staging, and Production.
14. GitHub Environments.
15. Deployment approvals.
16. Deployment secrets.
17. Automatic deployment on push.
18. Deployment on release tags.
19. Rollback strategies.
20. Practical end-to-end CI/CD project.
21. Interview questions.

**Next: Phase 37 – CI/CD with GitHub Actions.**