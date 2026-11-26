# Phase 78: Project 4 – GitHub Actions CI/CD (Complete Practical Project)

In this phase, we will build a practical CI/CD pipeline using GitHub Actions.

In previous phases, you learned how to manage repositories, collaborate with developers, create Pull Requests, and contribute to open-source projects.

Now we will automate the software development workflow.

Instead of manually running tests and building your application every time someone pushes code, GitHub Actions will perform these tasks automatically.

We will use a **Next.js application** as our example project.

---

# 1. Project Overview

### Project Name

`expense-tracker-ci-cd`

### Technology Stack

| Technology | Purpose |
|---|---|
| Git | Version control |
| GitHub | Repository hosting |
| GitHub Actions | CI/CD automation |
| Next.js | Frontend application |
| Node.js | JavaScript runtime |
| npm | Package management |
| Render | Deployment platform |

### What Will We Build?

We will create an automated workflow:

```text
Developer Writes Code
        |
        v
   Git Commit
        |
        v
   Git Push
        |
        v
   GitHub Repository
        |
        v
   GitHub Actions
        |
        v
 Install Dependencies
        |
        v
     Run Lint
        |
        v
    Run Tests
        |
        v
   Build Next.js
        |
        v
   All Checks Pass?
       / \
     No   Yes
     |      |
     v      v
  Failure  Deploy
              |
              v
        Production App
```

### Project Objectives

By the end of this phase, you will understand:

1. What GitHub Actions is.
2. What CI/CD means.
3. How GitHub Actions workflows work.
4. How to create workflow YAML files.
5. How to configure workflow triggers.
6. How to run automated tests.
7. How to build a Next.js application.
8. How to use environment variables and secrets.
9. How to upload build artifacts.
10. How to cache npm dependencies.
11. How to deploy an application automatically.
12. How to troubleshoot failed workflows.

---

# 2. What Is CI/CD?

Before creating the project, understand CI/CD.

CI/CD stands for:

- CI = Continuous Integration
- CD = Continuous Delivery or Continuous Deployment

Let's understand each concept.

## 2.1 Continuous Integration (CI)

Continuous Integration is a development practice in which developers frequently integrate their code changes into a shared repository.

Whenever code is pushed, automated checks can run.

For example:

```text
Developer Pushes Code
         |
         v
  GitHub Repository
         |
         v
   Automated Workflow
         |
         v
  Install Dependencies
         |
         v
       Run Tests
         |
         v
      Build App
         |
         v
   Report Results
```

Suppose three developers are working on an Expense Tracker.

| Developer | Changes |
|---|---|
| Developer A | Authentication |
| Developer B | Dashboard |
| Developer C | Expense API |

Every time they submit changes, CI can verify whether the application still builds and passes its tests.

### Benefits of CI

- Detects bugs earlier.
- Reduces manual testing.
- Prevents broken code from being merged.
- Improves code quality.
- Gives developers faster feedback.
- Makes collaboration easier.

## 2.2 Continuous Delivery (CD)

Continuous Delivery means that software changes are automatically built, tested and prepared for release.

However, production deployment may still require manual approval.

Example:

```text
Code Push
    |
    v
Automated Tests
    |
    v
Application Build
    |
    v
Deployment Preparation
    |
    v
Manual Approval
    |
    v
Production Deployment
```

The application is always maintained in a state that is ready to deploy.

## 2.3 Continuous Deployment

Continuous Deployment takes automation further.

Every change that successfully passes the required checks can be deployed automatically to production.

Example:

```text
Developer Pushes Code
         |
         v
    Run Tests
         |
         v
    Build App
         |
         v
    All Checks Pass
         |
         v
  Automatic Deployment
         |
         v
      Production
```

No manual deployment approval is required for each successful change.

### CI vs Continuous Delivery vs Continuous Deployment

| Feature | CI | Continuous Delivery | Continuous Deployment |
|---|---|---|---|
| Automated testing | Yes | Yes | Yes |
| Automated build | Yes | Yes | Yes |
| Deployment preparation | Not necessarily | Yes | Yes |
| Production deployment | Not required | Usually approval-based | Automatic |
| Human approval | Not required for CI | Often required | Not required for each deployment |

---

# 3. What Is GitHub Actions?

**GitHub Actions** is an automation and CI/CD platform integrated into GitHub.

It allows you to automate tasks when specific events happen in your repository.

For example:

- Run tests when code is pushed.
- Build an application when a Pull Request is created.
- Deploy an application when code reaches `main`.
- Run scheduled tasks.
- Publish packages.
- Automate repository maintenance.

GitHub Actions uses workflow files written in YAML.

These files are stored inside:

```text
.github/workflows/
```

Example:

```text
expense-tracker/
│
├── src/
├── package.json
├── package-lock.json
│
└── .github/
    └── workflows/
        └── ci.yml
```

GitHub automatically detects workflow files in this directory.

---

# 4. Understand GitHub Actions Architecture

GitHub Actions has several important components.

## 4.1 Workflow

A workflow is an automated process defined in a YAML file.

Example:

```text
.github/workflows/ci.yml
```

A repository can contain multiple workflows.

For example:

```text
.github/workflows/
│
├── ci.yml
├── deploy.yml
├── tests.yml
└── security.yml
```

Each workflow can perform different tasks.

## 4.2 Event

An event is something that triggers a workflow.

Examples:

- Push.
- Pull Request.
- Release.
- Scheduled execution.
- Manual execution.

## 4.3 Job

A job is a collection of steps that execute on a runner.

Example:

```text
Workflow
   |
   +--- Job 1: Test
   |
   +--- Job 2: Build
   |
   +--- Job 3: Deploy
```

Jobs run in parallel by default unless dependencies are specified.

## 4.4 Step

A step is an individual task inside a job.

Examples:

- Check out repository.
- Set up Node.js.
- Install dependencies.
- Run tests.
- Build application.

## 4.5 Runner

A runner is the machine or execution environment that runs your workflow jobs.

GitHub-hosted runners are managed by GitHub.

Common runner labels include:

```yaml
runs-on: ubuntu-latest
```

Other examples:

```yaml
runs-on: windows-latest
```

```yaml
runs-on: macos-latest
```

You can also use self-hosted runners.

### Runner Comparison

| Runner | Environment |
|---|---|
| `ubuntu-latest` | Linux |
| `windows-latest` | Windows |
| `macos-latest` | macOS |
| Self-hosted | Your own configured machine |

For most Node.js and Next.js CI workflows, Ubuntu runners are a convenient default.

---

# 5. Understand a GitHub Actions Workflow File

Consider this simple workflow:

```yaml
name: My First Workflow

on:
  push:
    branches:
      - main

jobs:
  example:
    runs-on: ubuntu-latest

    steps:
      - name: Print Hello
        run: echo "Hello from GitHub Actions"
```

Let's understand it line by line.

### `name`

```yaml
name: My First Workflow
```

Defines the workflow's display name.

You will see this name in the GitHub Actions interface.

### `on`

```yaml
on:
  push:
    branches:
      - main
```

Defines when the workflow should run.

Here, it runs when a push event occurs on `main`.

### `jobs`

```yaml
jobs:
```

Defines the jobs inside the workflow.

### Job ID

```yaml
example:
```

This is the unique identifier of the job within this workflow.

### `runs-on`

```yaml
runs-on: ubuntu-latest
```

Specifies the runner environment.

### `steps`

```yaml
steps:
```

Defines the individual tasks that the job will execute.

### `name`

```yaml
- name: Print Hello
```

Provides a readable name for the step.

### `run`

```yaml
run: echo "Hello from GitHub Actions"
```

Executes a shell command on the runner.

---

# 6. Step 1 – Create the Project

Now let's create our practical project.

Open your terminal.

Create the directory:

```bash
mkdir expense-tracker-ci-cd
```

Navigate inside:

```bash
cd expense-tracker-ci-cd
```

Initialize Git:

```bash
git init
```

Set the branch name:

```bash
git branch -M main
```

Open VS Code:

```bash
code .
```

Create the following structure:

```text
expense-tracker-ci-cd/
│
├── app/
│   ├── page.js
│   └── layout.js
│
├── tests/
│   └── basic.test.js
│
├── public/
│
├── package.json
├── package-lock.json
├── next.config.mjs
├── .gitignore
│
└── .github/
    └── workflows/
```

We will create the Next.js application manually for learning purposes.

You can alternatively generate it using `create-next-app` and adapt the workflow to the generated structure.

---

# 7. Step 2 – Create package.json

Create:

```text
package.json
```

Add:

```json
{
  "name": "expense-tracker-ci-cd",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint .",
    "test": "node --test"
  },
  "dependencies": {
    "next": "^15.0.0",
    "react": "^19.0.0",
    "react-dom": "^19.0.0"
  },
  "devDependencies": {
    "eslint": "^9.0.0",
    "eslint-config-next": "^15.0.0"
  }
}
```

These are illustrative version ranges. In an actual project, use compatible current package versions and commit the generated lockfile.

Install dependencies:

```bash
npm install
```

This creates:

```text
node_modules/
package-lock.json
```

### Why Is package-lock.json Important?

It records the resolved dependency tree.

CI should generally install dependencies using:

```bash
npm ci
```

This performs a clean installation based on the lockfile.

**Important:** Always commit `package-lock.json` for this npm-based project.

---

# 8. Step 3 – Create the Next.js Application Files

Create:

```text
app/layout.js
```

Add:

```javascript
export const metadata = {
  title: "Expense Tracker",
  description: "Expense Tracker CI/CD demonstration"
};

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

Create:

```text
app/page.js
```

Add:

```javascript
export default function Home() {
  return (
    <main>
      <h1>Expense Tracker</h1>

      <p>
        Welcome to the Expense Tracker application.
      </p>

      <p>
        This application uses GitHub Actions
        for continuous integration and deployment.
      </p>
    </main>
  );
}
```

Create:

```text
next.config.mjs
```

Add:

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {};

export default nextConfig;
```

---

# 9. Step 4 – Configure ESLint

Create:

```text
eslint.config.mjs
```

Add:

```javascript
import { defineConfig, globalIgnores } from "eslint/config";
import nextVitals from "eslint-config-next/core-web-vitals";

export default defineConfig([
  ...nextVitals,
  globalIgnores([
    ".next/**",
    "out/**",
    "build/**",
    "next-env.d.ts"
  ])
]);
```

This is an example configuration for a compatible Next.js and ESLint setup.

If your installed Next.js version provides a different recommended ESLint configuration, follow the configuration generated for that version.

Run:

```bash
npm run lint
```

This checks your project for linting problems.

---

# 10. Step 5 – Create a Test

Create:

```text
tests/basic.test.js
```

Add:

```javascript
import test from "node:test";
import assert from "node:assert/strict";

test("expense calculation works correctly", () => {
  const expenses = [100, 200, 300];

  const total = expenses.reduce(
    (sum, expense) => sum + expense,
    0
  );

  assert.equal(total, 600);
});

test("empty expense list returns zero", () => {
  const expenses = [];

  const total = expenses.reduce(
    (sum, expense) => sum + expense,
    0
  );

  assert.equal(total, 0);
});
```

This uses Node.js's built-in test runner.

Run:

```bash
npm test
```

Expected output will be similar to:

```text
✔ expense calculation works correctly
✔ empty expense list returns zero

tests 2
pass 2
fail 0
```

Our tests are intentionally simple so that you can focus on understanding CI/CD.

In a real Next.js application, you would also test application components, API routes, business logic and integration behavior.

---

# 11. Step 6 – Test the Application Locally

Run:

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

You should see:

```text
Expense Tracker

Welcome to the Expense Tracker application.

This application uses GitHub Actions
for continuous integration and deployment.
```

Stop the development server using:

```text
Ctrl + C
```

Now run the production build:

```bash
npm run build
```

If the build succeeds, your application is ready for the CI pipeline.

---

# 12. Step 7 – Create Your First GitHub Actions Workflow

Now comes the most important part.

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

jobs:
  build-and-test:
    name: Build and Test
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

      - name: Run ESLint
        run: npm run lint

      - name: Build Next.js Application
        run: npm run build
```

This is your first complete CI workflow.

The action versions above are illustrative major-version references. Before using a workflow in production, check the current official action versions and pin third-party actions to verified full commit SHAs according to your organization's security policy.

Let's understand every section.

---

# 13. Understand Workflow Triggers

Our workflow contains:

```yaml
on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main
```

This means the workflow runs for:

1. Push events targeting `main`.
2. Pull Requests targeting `main`.

### Example 1: Push Event

Suppose you execute:

```bash
git push origin main
```

GitHub receives the push event.

The workflow runs.

### Example 2: Pull Request Event

Suppose you create a Pull Request:

```text
feature/add-expense
        |
        v
       main
```

GitHub triggers the workflow because the PR targets `main`.

### Other Common Triggers

#### Run on Every Push

```yaml
on:
  push:
```

#### Run on a Specific Branch

```yaml
on:
  push:
    branches:
      - main
      - develop
```

#### Run on Pull Requests

```yaml
on:
  pull_request:
    branches:
      - main
```

#### Run Manually

```yaml
on:
  workflow_dispatch:
```

This enables manual execution through the GitHub Actions interface.

#### Run on a Schedule

```yaml
on:
  schedule:
    - cron: "0 0 * * *"
```

This runs according to the specified cron schedule.

GitHub Actions scheduled workflows use UTC and may be delayed during periods of high load.

#### Combine Multiple Triggers

```yaml
on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

  workflow_dispatch:
```

You can combine multiple events in one workflow.

---

# 14. Understand Jobs and Steps

Our workflow contains:

```yaml
jobs:
  build-and-test:
```

This defines a job with the ID:

```text
build-and-test
```

The job contains:

```yaml
runs-on: ubuntu-latest
```

This tells GitHub to run it on an Ubuntu runner.

Inside the job:

```yaml
steps:
```

We have six steps.

| Step | Purpose |
|---|---|
| Checkout Repository | Downloads repository code into the runner. |
| Setup Node.js | Configures the Node.js environment. |
| Install Dependencies | Installs packages from the lockfile. |
| Run Tests | Executes automated tests. |
| Run ESLint | Checks code quality. |
| Build Next.js | Creates a production build. |

### Why Is Checkout Required?

```yaml
- name: Checkout Repository
  uses: actions/checkout@v4
```

GitHub Actions runners start with an execution environment.

They do not automatically contain your repository files.

The checkout action downloads the repository content into the runner's working directory.

### Why Use Setup Node.js?

```yaml
- name: Setup Node.js
  uses: actions/setup-node@v4
  with:
    node-version: 22
```

This configures the required Node.js version.

Your local machine and CI environment should use compatible Node.js versions.

### Why Use npm ci Instead of npm install?

```yaml
- name: Install Dependencies
  run: npm ci
```

`npm ci`:

- Installs dependencies using `package-lock.json`.
- Performs a clean installation.
- Does not update the lockfile.
- Is suitable for automated CI environments.

---

# 15. Step 8 – Create a GitHub Repository

Open GitHub and create:

```text
expense-tracker-ci-cd
```

Do not initialize it with another README or `.gitignore`, because we already created the project locally.

In your terminal:

```bash
git init
git branch -M main
```

Configure your Git identity if necessary:

```bash
git config user.name "Your Name"
git config user.email "your-email@example.com"
```

Stage the files:

```bash
git add .
```

Commit:

```bash
git commit -m "feat: initialize expense tracker CI project"
```

Connect the remote:

```bash
git remote add origin https://github.com/YOUR_USERNAME/expense-tracker-ci-cd.git
```

Push:

```bash
git push -u origin main
```

---

# 16. Step 9 – Execute the GitHub Actions Workflow

After pushing your code:

1. Open your GitHub repository.
2. Navigate to the **Actions** tab.
3. Find `Expense Tracker CI`.
4. Open the latest workflow run.
5. Select the `Build and Test` job.

You should see the workflow steps:

```text
Checkout Repository       ✓
Setup Node.js              ✓
Install Dependencies       ✓
Run Tests                  ✓
Run ESLint                 ✓
Build Next.js Application  ✓
```

If all steps pass, the workflow is successful.

### What If a Step Fails?

Suppose the test step fails.

GitHub displays a failure:

```text
Run Tests

Error: Test failed
```

The workflow normally stops executing subsequent steps in that job.

You can:

1. Open the failed step.
2. Read the error logs.
3. Fix the issue locally.
4. Commit the fix.
5. Push again.

GitHub Actions automatically starts another workflow run if the push event matches the workflow triggers.

---

# 17. Step 10 – Understand Workflow Execution Order

By default, steps inside one job execute sequentially.

Example:

```yaml
steps:
  - name: Step 1
    run: echo "First"

  - name: Step 2
    run: echo "Second"

  - name: Step 3
    run: echo "Third"
```

Execution:

```text
First
  |
  v
Second
  |
  v
Third
```

If Step 2 fails, Step 3 normally does not run.

You can configure conditional execution:

```yaml
- name: Run Even After Failure
  if: always()
  run: echo "This step runs regardless of earlier step results"
```

Another useful condition:

```yaml
if: success()
```

Runs only when previous relevant steps have succeeded.

And:

```yaml
if: failure()
```

Runs when an earlier step or job fails.

These conditions are useful for cleanup and reporting.

---

# 18. Step 11 – Create Multiple Jobs

Until now, we used one job.

Professional workflows often contain multiple jobs.

For example:

```text
Workflow
   |
   +------ Test Job
   |
   +------ Lint Job
   |
   +------ Build Job
```

Create:

```text
.github/workflows/ci.yml
```

Update it:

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
    name: Run Tests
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

  lint:
    name: Run ESLint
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

      - name: Run ESLint
        run: npm run lint

  build:
    name: Build Application
    runs-on: ubuntu-latest

    needs:
      - test
      - lint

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

      - name: Build Application
        run: npm run build
```

### Understand `needs`

```yaml
needs:
  - test
  - lint
```

This means the build job depends on the test and lint jobs.

Execution:

```text
       Workflow
           |
     +-----+-----+
     |           |
     v           v
   Test         Lint
     |           |
     +-----+-----+
           |
           v
         Build
```

The test and lint jobs can run in parallel.

The build job waits until both have succeeded.

### Why Separate Jobs?

- Clear separation of responsibilities.
- Better visibility into failures.
- Parallel execution.
- Easier maintenance.
- Different jobs can use different runner environments.

### Important

Jobs run on separate runner environments.

Files created by one job are not automatically available to another job.

If you need to transfer files between jobs, use artifacts or another storage mechanism.

---

# 19. Step 12 – Use GitHub Actions Artifacts

An artifact is a file or collection of files produced during a workflow run and stored for later access.

Examples:

- Test reports.
- Build outputs.
- Coverage reports.
- Compiled application files.
- Debugging files.

Let's upload a simple artifact.

Add this step to your build job after the build:

```yaml
- name: Upload Build Artifact
  uses: actions/upload-artifact@v4
  with:
    name: nextjs-build-output
    path: .next/
    if-no-files-found: error
```

Now the workflow stores the `.next` build directory as an artifact.

After the workflow completes:

1. Open GitHub Actions.
2. Open the workflow run.
3. Find the Artifacts section.
4. Download `nextjs-build-output`.

### Download an Artifact in Another Job

Example:

```yaml
download:
  name: Download Build Artifact
  runs-on: ubuntu-latest

  needs: build

  steps:
    - name: Download Artifact
      uses: actions/download-artifact@v4
      with:
        name: nextjs-build-output
        path: downloaded-build
```

This assumes the artifact was uploaded by a previous job in the same workflow run.

### Artifact vs Cache

| Feature | Artifact | Cache |
|---|---|---|
| Purpose | Store and transfer workflow outputs | Reuse dependencies or reusable data |
| Example | Build output, test report | npm package cache |
| Typical usage | Deployment and debugging | Faster workflow execution |
| Access | Workflow run artifacts | Cache key and restore mechanism |

**Remember:** Artifacts are not the same as deployment hosting. Uploading a build artifact does not make your application publicly accessible.

---

# 20. Step 13 – Understand Dependency Caching

Installing dependencies on every workflow run can consume time.

GitHub Actions supports caching.

In our workflow, we already used:

```yaml
- name: Setup Node.js
  uses: actions/setup-node@v4
  with:
    node-version: 22
    cache: npm
```

This configures npm caching through the setup-node action.

The cache is associated with dependency lockfile information.

### Why Use Caching?

Without caching:

```text
Workflow Run
     |
     v
Download Dependencies
     |
     v
Install Packages
     |
     v
Run Tests
```

With caching:

```text
Workflow Run
     |
     v
Check Dependency Cache
     |
     v
Cache Available?
    / \
  Yes  No
  |     |
  v     v
Restore Download
Cache  Packages
  |     |
  +-----+
     |
     v
Install Dependencies
     |
     v
Run Tests
```

Caching can significantly reduce repeated dependency-download time.

**Important:** Caching does not replace `npm ci`. You should continue installing dependencies from your lockfile.

---

# 21. Step 14 – Understand Environment Variables

Applications often require environment-specific configuration.

For example:

```text
DATABASE_URL
JWT_SECRET
API_BASE_URL
```

These values should not be hardcoded in source code.

### Example: Local Environment Variables

Create:

```text
.env.local
```

Add:

```env
DATABASE_URL=mongodb://localhost:27017/expense-tracker

JWT_SECRET=local-development-secret

API_BASE_URL=http://localhost:3000
```

Add to `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

Create:

```text
.env.example
```

Add placeholders:

```env
DATABASE_URL=

JWT_SECRET=

API_BASE_URL=
```

Commit `.env.example`, but do not commit `.env.local`.

### Important Next.js Rule

In Next.js, environment variables prefixed with:

```text
NEXT_PUBLIC_
```

are intended to be exposed to browser-side code.

Example:

```env
NEXT_PUBLIC_API_URL=https://api.example.com
```

Never put passwords, private API keys, JWT secrets or database credentials in `NEXT_PUBLIC_` variables.

---

# 22. Step 15 – Configure GitHub Secrets

Suppose your deployment platform provides a secret deployment URL.

You should not hardcode it in your workflow.

GitHub provides repository and environment secrets.

Open:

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
```

Click **New repository secret**.

Create:

```text
Name: RENDER_DEPLOY_HOOK
```

Value:

```text
Your actual Render deploy hook URL
```

Save it.

Now the secret can be accessed inside a workflow:

```yaml
${{ secrets.RENDER_DEPLOY_HOOK }}
```

### Example

```yaml
- name: Deploy Application
  run: |
    curl -X POST "${{ secrets.RENDER_DEPLOY_HOOK }}"
```

The secret is stored in GitHub, not in your source code.

**Important security practices:**

- Never print secrets in workflow logs.
- Give deployment credentials only to the jobs that need them.
- Use environment protection for production deployments.
- Restrict who can modify deployment workflows.
- Avoid exposing secrets to untrusted fork Pull Requests.
- Use least-privilege credentials.

---

# 23. Step 16 – Understand GitHub Variables vs Secrets

GitHub Actions provides both variables and secrets.

| Feature | Variables | Secrets |
|---|---|---|
| Purpose | Store configuration values | Store sensitive values |
| Sensitive information | Not intended for secrets | Intended for sensitive data |
| Access syntax | `vars.NAME` | `secrets.NAME` |
| Example | `NODE_ENV` | `DATABASE_PASSWORD` |

Example:

```yaml
env:
  NODE_ENV: production
  API_URL: ${{ vars.API_URL }}
```

Access a secret:

```yaml
env:
  DATABASE_PASSWORD: ${{ secrets.DATABASE_PASSWORD }}
```

Do not store credentials in ordinary variables.

---

# 24. Step 17 – Create a Deployment Workflow

Now we will configure automatic deployment.

For this demonstration, we will use a **Render Deploy Hook**.

### What Is a Render Deploy Hook?

A deploy hook is a URL that triggers a deployment of a configured Render service when requested.

You can generate a deploy hook from the relevant service settings in Render.

Open:

[Render Dashboard](https://dashboard.render.com/?utm_source=chatgpt.com)

Create or select your Next.js web service.

Configure its build settings appropriately.

For a typical Next.js Node.js service, the commands may be:

**Build command:**

```bash
npm ci && npm run build
```

**Start command:**

```bash
npm run start
```

Make sure the service uses a compatible Node.js version and the correct repository and branch.

### Generate a Deploy Hook

In your Render service settings, locate the deploy hook option.

Create a deploy hook.

Copy the generated URL.

Store it in GitHub Secrets as:

```text
RENDER_DEPLOY_HOOK
```

Treat this URL as a credential. Anyone with access to it may be able to trigger deployments.

---

# 25. Step 18 – Create the Deployment Workflow

Create:

```text
.github/workflows/deploy.yml
```

Add:

```yaml
name: Expense Tracker Deployment

on:
  push:
    branches:
      - main

jobs:
  deploy:
    name: Deploy to Render

    runs-on: ubuntu-latest

    steps:
      - name: Trigger Render Deployment
        env:
          RENDER_DEPLOY_HOOK: ${{ secrets.RENDER_DEPLOY_HOOK }}
        run: |
          if [ -z "$RENDER_DEPLOY_HOOK" ]; then
            echo "Render deploy hook is not configured"
            exit 1
          fi

          curl --fail --silent --show-error \
            -X POST "$RENDER_DEPLOY_HOOK"
```

### Understand This Workflow

```yaml
on:
  push:
    branches:
      - main
```

Deployment runs when code is pushed to `main`.

```yaml
env:
  RENDER_DEPLOY_HOOK: ${{ secrets.RENDER_DEPLOY_HOOK }}
```

Makes the GitHub secret available to the deployment step.

```bash
curl -X POST "$RENDER_DEPLOY_HOOK"
```

Sends a request to Render to trigger deployment.

### Important Deployment Detail

This example triggers Render to deploy the configured service.

Render performs the actual application build and deployment according to the service's settings.

It does not transfer the `.next` artifact from your GitHub Actions runner to Render.

Also, this deployment workflow is separate from the CI workflow. A push to `main` can trigger both workflows at the same time.

For a stricter production pipeline, connect deployment to successful CI completion using workflow dependencies or a single workflow with dependent jobs. We will build that structure next.

---

# 26. Step 19 – Build a Complete CI/CD Pipeline

Now let's combine testing, linting, building and deployment into one workflow.

Create:

```text
.github/workflows/ci-cd.yml
```

Add:

```yaml
name: Expense Tracker CI/CD

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

jobs:
  test:
    name: Run Tests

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

  lint:
    name: Run Lint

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

      - name: Run ESLint
        run: npm run lint

  build:
    name: Build Application

    runs-on: ubuntu-latest

    needs:
      - test
      - lint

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

      - name: Build Next.js Application
        run: npm run build

  deploy:
    name: Deploy Application

    runs-on: ubuntu-latest

    needs:
      - build

    if: github.event_name == 'push' && github.ref == 'refs/heads/main'

    steps:
      - name: Trigger Render Deployment
        env:
          RENDER_DEPLOY_HOOK: ${{ secrets.RENDER_DEPLOY_HOOK }}
        run: |
          if [ -z "$RENDER_DEPLOY_HOOK" ]; then
            echo "Missing deployment secret"
            exit 1
          fi

          curl --fail --silent --show-error \
            -X POST "$RENDER_DEPLOY_HOOK"
```

### Understand the Complete Workflow

```text
                 Push to Main
                      |
                      v
                 GitHub Actions
                      |
              +-------+-------+
              |               |
              v               v
            Tests            Lint
              |               |
              +-------+-------+
                      |
                      v
                    Build
                      |
                      v
                 Build Success?
                    /     \
                  No       Yes
                  |          |
                  v          v
                Stop      Deploy
                             |
                             v
                          Render
                             |
                             v
                         Production
```

### Why Use `needs`?

```yaml
needs:
  - test
  - lint
```

The build job waits for both test and lint jobs to complete successfully.

Similarly:

```yaml
needs:
  - build
```

The deployment job waits for the build job.

### Why Use `if`?

```yaml
if: github.event_name == 'push' && github.ref == 'refs/heads/main'
```

This condition prevents deployment on Pull Request events.

It ensures that deployment is attempted only for push events targeting `main`.

### Important: What Does This Pipeline Guarantee?

It guarantees that the deployment job is attempted only after the test, lint and build jobs succeed.

However, Render performs its own deployment process after receiving the hook.

You should also configure Render to deploy the intended branch and verify the deployed application after the deployment is triggered.

---

# 27. Step 20 – Configure Branch Protection With CI Checks

Now we will combine GitHub Actions with branch protection.

Open:

```text
Repository
    |
    v
Settings
    |
    v
Rules
    |
    v
Rulesets
```

Create or update a rule targeting:

```text
main
```

Enable:

- Require a Pull Request before merging.
- Require status checks to pass.
- Require approvals if appropriate.
- Block force pushes.

Select the required checks generated by your workflow.

For example:

```text
Run Tests
Run Lint
Build Application
```

The exact status-check names depend on your workflow and job configuration.

### Result

Developers cannot merge Pull Requests into protected `main` until the required conditions are satisfied.

Your workflow now becomes:

```text
Developer Creates PR
        |
        v
GitHub Actions Runs
        |
        v
Tests + Lint + Build
        |
        v
All Required Checks Pass?
        |
        v
Code Review
        |
        v
Merge into Main
        |
        v
Deployment Workflow
        |
        v
Production
```

This is a common professional CI/CD workflow.

---

# 28. Step 21 – Understand GitHub Actions Security

GitHub Actions workflows can execute commands and access credentials.

Therefore, workflow security is extremely important.

### 1. Use Minimum Permissions

Example:

```yaml
permissions:
  contents: read
```

This grants the workflow read access to repository contents where required.

For workflows that need additional permissions, explicitly grant only what is necessary.

For example:

```yaml
permissions:
  contents: read
  pull-requests: write
```

Do not grant broad write permissions without a clear requirement.

### 2. Protect Secrets

Never write:

```yaml
run: echo "My API key is abc123"
```

Use:

```yaml
env:
  API_KEY: ${{ secrets.API_KEY }}
```

Avoid printing the variable.

### 3. Be Careful With Pull Requests From Forks

Workflows triggered by untrusted fork Pull Requests should not receive sensitive secrets.

Do not switch casually from `pull_request` to `pull_request_target` to gain access to secrets.

`pull_request_target` runs in a more privileged context and requires careful security design, especially if it checks out or executes untrusted contribution code.

### 4. Review Third-Party Actions

A workflow can execute third-party actions.

Example:

```yaml
uses: actions/checkout@v4
```

Before using an action:

- Review its source.
- Check its publisher.
- Review permissions.
- Understand what it does.
- Pin it to a verified full commit SHA in production.

### 5. Protect Deployment Environments

GitHub provides environments such as:

```text
development
staging
production
```

You can configure environment-specific secrets and protection rules.

For example:

```yaml
jobs:
  deploy:
    environment: production
```

This associates the job with the production environment.

Depending on your repository and organization settings, you can require approval before production deployment.

---

# 29. Step 22 – Understand Workflow Artifacts and Deployment

An important distinction:

**CI artifacts are not automatically production deployments.**

Consider these three operations:

| Operation | Purpose |
|---|---|
| Build | Compiles the application. |
| Upload Artifact | Stores build output for later retrieval. |
| Deploy | Makes the application available in a target environment. |

Example:

```text
Source Code
    |
    v
Build
    |
    v
.next/
    |
    v
Upload Artifact
    |
    v
Deployment Process
    |
    v
Production
```

Depending on the deployment platform, you may:

- Deploy directly from the Git repository.
- Download and deploy a workflow artifact.
- Build a Docker image and publish it.
- Deploy through a platform CLI.
- Deploy through an SSH-based deployment process.

For this project, Render is building from the connected Git repository after the deploy hook is triggered.

That is different from deploying the GitHub Actions artifact directly.

---

# 30. Step 23 – Understand Common GitHub Actions Failures

Here are common problems you may encounter.

| Error | Possible Cause | Solution |
|---|---|---|
| `npm ci` fails | Lockfile is missing or inconsistent | Commit a valid package-lock.json. |
| Node version error | Wrong Node.js version | Configure a compatible version. |
| Tests fail | Incorrect application logic | Fix the tests or code. |
| ESLint fails | Code-quality problems | Resolve lint errors. |
| Build fails | Invalid Next.js configuration or code | Run `npm run build` locally. |
| Secret is empty | Incorrect secret name or missing secret | Verify repository secrets. |
| Permission denied | Workflow lacks permissions | Configure minimum required permissions. |
| Deployment fails | Invalid deploy hook or platform configuration | Verify deployment settings and logs. |
| Workflow not triggered | Event or branch filter mismatch | Check `on` configuration. |
| YAML parsing error | Incorrect indentation or syntax | Validate YAML structure. |

### Debugging Workflow

When a workflow fails:

1. Open the GitHub Actions tab.
2. Select the failed workflow run.
3. Open the failed job.
4. Identify the failed step.
5. Read the error message.
6. Reproduce the problem locally if possible.
7. Fix the issue.
8. Commit and push again.

---

# 31. Step 24 – Add a Workflow for Manual Execution

Sometimes you want to run a workflow without pushing code.

Create:

```text
.github/workflows/manual.yml
```

Add:

```yaml
name: Manual Workflow

on:
  workflow_dispatch:

jobs:
  example:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Print Message
        run: echo "Manual workflow executed successfully"
```

Push the file.

Open:

```text
GitHub → Actions → Manual Workflow
```

You should see a **Run workflow** option.

Click it to start the workflow manually.

This is useful for:

- Manual deployment.
- Maintenance tasks.
- Database backup triggers.
- On-demand tests.
- Release preparation.

---

# 32. Step 25 – Understand GitHub Actions Expressions

GitHub Actions supports expressions that allow workflows to access information and evaluate conditions.

Expressions use:

```yaml
${{ ... }}
```

### Example 1: Access Repository Name

```yaml
${{ github.repository }}
```

### Example 2: Access Branch Reference

```yaml
${{ github.ref }}
```

### Example 3: Access Event Name

```yaml
${{ github.event_name }}
```

### Example 4: Access Secret

```yaml
${{ secrets.API_KEY }}
```

### Example 5: Access Variable

```yaml
${{ vars.API_URL }}
```

### Example 6: Conditional Execution

```yaml
if: github.ref == 'refs/heads/main'
```

This condition runs the step or job only when the current Git reference is `main`.

### Common GitHub Context Values

| Expression | Meaning |
|---|---|
| `github.repository` | Repository name with owner. |
| `github.ref` | Full Git reference. |
| `github.ref_name` | Short branch or tag name. |
| `github.sha` | Commit SHA associated with the event. |
| `github.actor` | User or actor that triggered the workflow. |
| `github.event_name` | Event that triggered the workflow. |
| `runner.os` | Runner operating system. |
| `secrets.NAME` | Secret value. |
| `vars.NAME` | Repository or environment variable. |

---

# 33. Step 26 – Final Repository Structure

After completing the project, your repository should look approximately like this:

```text
expense-tracker-ci-cd/
│
├── app/
│   ├── layout.js
│   └── page.js
│
├── tests/
│   └── basic.test.js
│
├── public/
│
├── .github/
│   └── workflows/
│       ├── ci.yml
│       ├── deploy.yml
│       ├── ci-cd.yml
│       └── manual.yml
│
├── package.json
├── package-lock.json
├── next.config.mjs
├── eslint.config.mjs
├── .gitignore
└── README.md
```

For the final repository, you do not need to keep every experimental workflow enabled.

A clean professional setup could use:

```text
.github/
└── workflows/
    ├── ci.yml
    ├── deploy.yml
    └── manual.yml
```

Avoid running duplicate workflows that perform the same build and deployment tasks.

---

# 34. Complete GitHub Actions CI/CD Workflow – Quick Revision

Here is a simplified example of a combined pipeline:

```yaml
name: Expense Tracker CI/CD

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
        run: npm test

  build:
    runs-on: ubuntu-latest

    needs: test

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

      - name: Build
        run: npm run build

  deploy:
    runs-on: ubuntu-latest

    needs: build

    if: github.event_name == 'push' && github.ref == 'refs/heads/main'

    steps:
      - name: Deploy to Render
        env:
          DEPLOY_HOOK: ${{ secrets.RENDER_DEPLOY_HOOK }}
        run: |
          test -n "$DEPLOY_HOOK"
          curl --fail --silent --show-error \
            -X POST "$DEPLOY_HOOK"
```

This simplified version runs tests, builds the application, and triggers deployment after a successful build.

For your actual project, include the lint job and configure branch protection to require all relevant checks.

---

# 35. Important GitHub Actions Terminology

| Term | Meaning |
|---|---|
| Workflow | Complete automated process. |
| Event | Trigger that starts a workflow. |
| Job | Collection of steps running on a runner. |
| Step | Individual task within a job. |
| Runner | Machine that executes jobs. |
| Action | Reusable unit of automation. |
| Artifact | File or output saved from a workflow. |
| Cache | Stored data reused to speed up workflows. |
| Secret | Sensitive configuration value. |
| Variable | Non-sensitive configuration value. |
| Environment | Deployment target or environment-specific configuration. |
| Matrix | Runs jobs across multiple configurations. |
| Expression | Dynamic value or condition in a workflow. |
| `needs` | Defines job dependencies. |
| `if` | Controls conditional execution. |

---

# 36. Interview Questions – GitHub Actions CI/CD

### Q1. What is GitHub Actions?

GitHub Actions is an automation platform that allows developers to automate workflows such as testing, building, deployment and repository maintenance.

### Q2. What is CI/CD?

CI/CD refers to Continuous Integration and Continuous Delivery or Continuous Deployment.

It automates software integration, testing, build and release processes.

### Q3. What is a workflow?

A workflow is an automated process defined in a YAML file inside `.github/workflows/`.

### Q4. What is a runner?

A runner is the machine or execution environment that executes workflow jobs.

### Q5. What is a job?

A job is a collection of steps that execute on a runner.

### Q6. What is a step?

A step is an individual task inside a job.

### Q7. What is the purpose of `actions/checkout`?

It checks out the repository source code into the workflow runner.

### Q8. What is the purpose of `actions/setup-node`?

It configures a Node.js environment for the workflow.

### Q9. What is the difference between jobs and steps?

A job is a group of tasks running on a runner. Steps are the individual tasks within that job.

### Q10. What is the purpose of `needs`?

It defines dependencies between jobs and controls execution order.

### Q11. What is the difference between an artifact and a cache?

Artifacts store workflow outputs, while caches store reusable data to improve workflow performance.

### Q12. How do you store API keys in GitHub Actions?

Use GitHub Secrets and access them through expressions such as:

```yaml
${{ secrets.API_KEY }}
```

### Q13. How do you trigger a workflow manually?

Use:

```yaml
on:
  workflow_dispatch:
```

### Q14. How do you trigger a workflow on a push to main?

```yaml
on:
  push:
    branches:
      - main
```

### Q15. What is the purpose of GitHub Actions branch protection integration?

It allows repositories to require successful CI status checks before merging changes into protected branches.

### Q16. What happens if a required CI job fails?

The corresponding required check is unsuccessful, and branch protection can prevent the Pull Request from being merged.

### Q17. What is a deployment environment?

An environment represents a deployment target, such as development, staging or production, and can have environment-specific secrets and protection rules.

### Q18. What is the difference between Continuous Delivery and Continuous Deployment?

Continuous Delivery prepares changes for release, often with a manual production approval. Continuous Deployment automatically releases successful changes to production.

### Q19. Why should we use `npm ci` in CI?

It installs dependencies from the lockfile using a clean installation, helping provide reproducible dependency installation.

### Q20. Why should GitHub Actions workflows use minimum permissions?

To reduce the impact of compromised workflows, malicious dependencies or untrusted code execution.

---

# 37. Knowledge Check

Try answering these questions without looking at the notes.

1. What is GitHub Actions?
2. What is the difference between CI and CD?
3. What is the difference between Continuous Delivery and Continuous Deployment?
4. Where are GitHub Actions workflow files stored?
5. What is a workflow?
6. What is an event?
7. What is a job?
8. What is a step?
9. What is a runner?
10. What is the purpose of `actions/checkout`?
11. Why do we use `actions/setup-node`?
12. What is the difference between `npm install` and `npm ci`?
13. How do you trigger a workflow on a push to main?
14. How do you trigger a workflow manually?
15. What is the purpose of `needs`?
16. What is the difference between an artifact and a cache?
17. How do you access a GitHub Secret?
18. Why should secrets not be hardcoded in YAML files?
19. How can you ensure deployment happens only after successful tests and builds?
20. What is the purpose of branch protection with CI checks?

---

# 38. Project Completion Checklist

| Task | Expected Result |
|---|---|
| Create Next.js project | Application runs locally. |
| Configure npm scripts | Test, lint and build scripts exist. |
| Create unit tests | Automated tests execute successfully. |
| Create workflow directory | `.github/workflows/` exists. |
| Create CI workflow | GitHub Actions detects the workflow. |
| Configure triggers | Push and PR events start workflows. |
| Configure Node.js | Runner uses the intended Node.js version. |
| Install dependencies | `npm ci` succeeds. |
| Run tests | Test job passes. |
| Run ESLint | Lint job passes. |
| Build application | Next.js production build succeeds. |
| Configure artifacts | Build outputs can be stored. |
| Configure caching | npm dependency cache is enabled. |
| Configure secrets | Deployment hook is stored securely. |
| Create deployment workflow | Deployment can be triggered automatically. |
| Configure branch protection | Required checks must pass before merging. |
| Verify deployment | Production application is accessible. |

---

# 39. Final Revision

You have now learned how to build a CI/CD pipeline using GitHub Actions.

The most important concepts are:

1. **CI:** Automatically integrate and validate code changes.
2. **CD:** Prepare or automatically deploy software releases.
3. **Workflow:** An automated process defined in YAML.
4. **Event:** The trigger that starts a workflow.
5. **Job:** A group of tasks running on a runner.
6. **Step:** An individual task inside a job.
7. **Runner:** The environment that executes jobs.
8. **Actions:** Reusable automation components.
9. **Artifacts:** Stored workflow outputs.
10. **Caching:** Reuses data to improve execution speed.
11. **Secrets:** Stores sensitive credentials securely.
12. **`needs`:** Controls job dependencies.
13. **Branch Protection:** Requires checks and reviews before merging.
14. **Deployment:** Publishes an application to a target environment.

## Phase 78 Complete – Project 4

You have now covered four practical Git projects:

| Phase | Project | Main Learning |
|---|---|---|
| 75 | Personal Git Repository | Individual Git workflow. |
| 76 | Team Collaboration | Shared repository and Pull Requests. |
| 77 | Open Source Contribution | Fork-based contribution workflow. |
| 78 | GitHub Actions CI/CD | Automated testing, building and deployment. |

### Next: Phase 79 – Project 5: GitLab CI/CD

In the next phase, we will build a similar CI/CD pipeline using GitLab.

You will learn:

- GitLab project configuration.
- `.gitlab-ci.yml`.
- Stages and jobs.
- GitLab Runners.
- Pipeline execution.
- Variables and protected secrets.
- Artifacts and caching.
- Docker-based CI/CD.
- Automated testing and building.
- Deployment to a production environment.

We will also compare GitHub Actions and GitLab CI/CD through practical examples.