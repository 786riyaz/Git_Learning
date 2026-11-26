# Phase 37: CI/CD with GitHub Actions – Complete Learning Guide

In Phase 35, we learned GitHub Actions fundamentals.

In Phase 36, we implemented practical workflows for Node.js applications.

Now we will learn how to build a complete **CI/CD pipeline using GitHub Actions**.

CI/CD is one of the most important concepts in modern software development and DevOps.

By the end of this phase, you will understand how to automatically test, build, and deploy applications whenever developers push code to GitHub.

---

# 1. What Is CI/CD?

CI/CD stands for:

- CI – Continuous Integration
- CD – Continuous Delivery or Continuous Deployment

CI/CD is a software development practice that automates the process of integrating, testing, building, and delivering software.

Traditionally, developers performed many of these activities manually.

For example:

1. Write application code.
2. Test the application manually.
3. Build the application.
4. Upload files to a server.
5. Configure the server.
6. Restart the application.
7. Verify whether deployment succeeded.

This process can be time-consuming and error-prone.

CI/CD automates many of these steps.

### Traditional Development Workflow

```text
Developer Writes Code
         |
         v
    Manual Testing
         |
         v
    Manual Building
         |
         v
   Manual Deployment
         |
         v
   Production Server
```

### Automated CI/CD Workflow

```text
Developer Writes Code
         |
         v
     Git Push
         |
         v
   GitHub Actions
         |
         v
  Automated Testing
         |
         v
   Build Application
         |
         v
  Automated Deployment
         |
         v
   Production Server
```

The main objective is to make software delivery faster, more reliable, and repeatable.

---

# 2. Understanding Continuous Integration (CI)

Continuous Integration is a development practice in which developers frequently integrate their code changes into a shared repository.

Every integration can trigger automated validation.

### Example

Suppose five developers are working on an Expense Tracker application.

```text
Developer 1 → Expense Module
Developer 2 → Authentication Module
Developer 3 → Dashboard
Developer 4 → Reports
Developer 5 → User Profile
```

Each developer works on a separate feature branch.

When they push their changes and create Pull Requests, GitHub Actions can automatically:

- Install dependencies.
- Run unit tests.
- Run integration tests.
- Check code quality.
- Run ESLint.
- Perform TypeScript checks.
- Build the application.

### CI Workflow

```text
Developer
    |
    v
Feature Branch
    |
    v
Create Pull Request
    |
    v
GitHub Actions Triggered
    |
    v
Install Dependencies
    |
    v
Run Automated Tests
    |
    v
Run Code Quality Checks
    |
    v
Build Application
    |
    v
Validation Result
```

If everything succeeds, the Pull Request can become eligible for merging, subject to repository rules and required reviews.

If something fails, developers can investigate before merging.

### Benefits of CI

| Benefit | Explanation |
|---|---|
| Early Bug Detection | Detects problems before merging |
| Automated Testing | Reduces manual testing effort |
| Code Quality | Helps maintain coding standards |
| Faster Integration | Makes frequent integration easier |
| Reduced Risk | Finds integration issues earlier |
| Better Collaboration | Provides consistent validation for developers |

### Important Concept

Continuous Integration does not mean automatically deploying your application.

Its primary responsibility is integrating and validating code changes.

---

# 3. Understanding Continuous Delivery (CD)

Continuous Delivery is the practice of automatically preparing and validating software so that it is always in a deployable state.

After CI succeeds, the application can be built and prepared for deployment.

However, production deployment generally requires an explicit approval or manual action.

### Example

Suppose you are developing a Next.js application.

Whenever code is merged into `main`:

1. GitHub Actions runs tests.
2. GitHub Actions builds the application.
3. The build output is prepared.
4. The application is ready for deployment.
5. A team member approves production deployment.
6. The application is deployed.

### Continuous Delivery Workflow

```text
Code Push
    |
    v
CI Pipeline
    |
    v
Automated Tests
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

The important point is that production deployment is not necessarily automatic.

---

# 4. Understanding Continuous Deployment

Continuous Deployment goes one step further.

In Continuous Deployment, every change that successfully passes the required automated checks is automatically deployed to production.

There is no routine manual production approval step.

### Example

Suppose a developer fixes a small bug.

```text
Developer Fixes Bug
        |
        v
      Git Push
        |
        v
  Automated Tests
        |
        v
  Build Application
        |
        v
  Deployment Pipeline
        |
        v
 Production Updated
```

If all required checks succeed, the application is automatically deployed.

### Continuous Delivery vs Continuous Deployment

| Feature | Continuous Delivery | Continuous Deployment |
|---|---|---|
| Automated Testing | Yes | Yes |
| Automated Building | Yes | Yes |
| Deployment Preparation | Yes | Yes |
| Production Deployment | Usually requires approval | Automatic |
| Manual Approval | Commonly used | Not normally required |
| Human Intervention | Before production release | Not required for routine releases |

### Simple Difference

**Continuous Delivery:**

The application is always ready to deploy, but a person may decide when to release it.

**Continuous Deployment:**

The application is automatically released whenever changes pass the required checks.

---

# 5. Understanding the Complete CI/CD Pipeline

Let's understand the architecture of a complete CI/CD pipeline.

A typical pipeline contains these stages:

1. Source
2. Build
3. Test
4. Package
5. Deploy
6. Verify

### Complete Pipeline Architecture

```text
             Developer
                 |
                 v
           GitHub Repository
                 |
                 v
          GitHub Actions
                 |
                 v
           SOURCE STAGE
                 |
                 v
            BUILD STAGE
                 |
                 v
             TEST STAGE
                 |
                 v
           PACKAGE STAGE
                 |
                 v
          DEPLOYMENT STAGE
                 |
                 v
          VERIFICATION STAGE
                 |
                 v
           Production App
```

Let's understand each stage.

### 5.1 Source Stage

The source stage receives code changes from the repository.

Example:

```yaml
on:
  push:
    branches:
      - main
```

### 5.2 Build Stage

The application is compiled or prepared for execution.

Example:

```yaml
- name: Build application
  run: npm run build
```

### 5.3 Test Stage

Automated tests are executed.

Example:

```yaml
- name: Run tests
  run: npm test
```

### 5.4 Package Stage

The application output is packaged or stored.

Example:

```yaml
- name: Upload artifact
  uses: actions/upload-artifact@v7
  with:
    name: application-build
    path: dist/
```

### 5.5 Deployment Stage

The application is deployed to a hosting platform or server.

For example:

- Vercel
- AWS
- Azure
- Google Cloud
- Render
- A self-managed VPS

### 5.6 Verification Stage

After deployment, you can check whether the application is available.

For example:

```bash
curl -f https://example.com/health
```

The `-f` option makes curl return a failure status for HTTP error responses.

---

# 6. CI vs CD – Complete Comparison

| Feature | CI | Continuous Delivery | Continuous Deployment |
|---|---|---|---|
| Code Integration | Yes | Yes | Yes |
| Automated Testing | Yes | Yes | Yes |
| Automated Build | Yes | Yes | Yes |
| Release Preparation | Not necessarily | Yes | Yes |
| Production Deployment | No | Approval/manual release commonly required | Automatic |
| Primary Objective | Validate changes | Keep software deployable | Automatically release changes |

Remember:

- CI validates code.
- Continuous Delivery prepares code for release.
- Continuous Deployment automatically releases code.

---

# 7. Creating Your First Complete CI Pipeline

Now let's create a practical CI pipeline for a Node.js application.

### Objective

Whenever developers push code to `main` or create a Pull Request targeting `main`:

1. Checkout repository.
2. Set up Node.js.
3. Install dependencies.
4. Run tests.
5. Build application.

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

### Step 1: Create Workflow

Create:

```text
.github/workflows/ci.yml
```

### Step 2: Add Workflow Configuration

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
  ci:
    name: Build and Test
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
```

### Step 3: Push to GitHub

```bash
git add .

git commit -m "ci: configure continuous integration"

git push origin main
```

### Step 4: Verify Workflow

Open:

```text
GitHub Repository → Actions
```

You should see:

```text
Expense Tracker CI
```

### Expected Execution

```text
Git Push / Pull Request
          |
          v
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
          |
          v
    CI Completed
```

**Important:** Your `package.json` must contain the `test` and `build` scripts. If your application does not have tests yet, configure a real test command before using this workflow.

---

# 8. Understanding Deployment Pipelines

A deployment pipeline automates the process of publishing an application to a hosting environment.

Suppose you have developed an Express.js application.

You want to deploy it to a server whenever changes are merged into `main`.

Traditionally, you might:

1. Connect to the server using SSH.
2. Pull the latest code.
3. Install dependencies.
4. Restart the application using PM2.
5. Check whether the application is running.

You can automate these operations using GitHub Actions.

### Traditional Deployment

```text
Developer
    |
    v
SSH into VPS
    |
    v
Git Pull
    |
    v
Install Dependencies
    |
    v
Restart PM2
    |
    v
Application Running
```

### Automated Deployment

```text
Developer
    |
    v
Git Push
    |
    v
GitHub Actions
    |
    v
CI Pipeline
    |
    v
Deployment Pipeline
    |
    v
Connect to VPS
    |
    v
Deploy Application
    |
    v
Restart Application
```

This is the foundation of automated deployment.

---

# 9. Understanding Deployment Environments

Professional applications generally use multiple environments.

The three common environments are:

1. Development
2. Staging
3. Production

### 9.1 Development Environment

This environment is used during active development.

Developers test new features and bug fixes.

Example:

```text
dev.example.com
```

### 9.2 Staging Environment

Staging is used to validate the application before production release.

It should resemble the production environment as closely as practical.

Example:

```text
staging.example.com
```

### 9.3 Production Environment

Production is the live environment used by actual customers.

Example:

```text
example.com
```

### Environment Workflow

```text
Developer Creates Feature
          |
          v
   Development Branch
          |
          v
   Development Deploy
          |
          v
      Pull Request
          |
          v
     Merge to Main
          |
          v
    Staging Deploy
          |
          v
   Testing and Approval
          |
          v
   Production Deploy
```

### Environment Comparison

| Environment | Purpose | Users |
|---|---|---|
| Development | Develop and test features | Developers |
| Staging | Validate release before production | QA and stakeholders |
| Production | Live application | Actual customers |

### Important

Each environment may have different:

- Database connection strings.
- API keys.
- Application URLs.
- Environment variables.
- Third-party credentials.
- Deployment configurations.

Do not use production credentials in development workflows unnecessarily.

---

# 10. Understanding GitHub Environments

GitHub provides a feature called **Environments**.

You can use it to manage deployment-specific configuration and protection rules.

Examples:

```text
development
staging
production
```

Each environment can have its own secrets and variables.

### Step 1: Open Repository Settings

Navigate to:

```text
Repository → Settings → Environments
```

### Step 2: Create Environments

Create:

```text
development
staging
production
```

### Step 3: Configure Environment Secrets

For example:

```text
Environment: production

Secret:
DATABASE_URL

Secret:
DEPLOY_HOST

Secret:
DEPLOY_USER
```

You can configure separate values for each environment.

### Step 4: Reference Environment in Workflow

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest

    environment: production

    steps:
      - name: Display deployment environment
        run: echo "Deploying to production"
```

### What Does This Do?

```yaml
environment: production
```

Associates the job with the GitHub Environment named `production`.

GitHub can then apply that environment's configured protection rules, secrets, and variables.

### Why Is This Useful?

Suppose your application has three environments.

```text
Development DATABASE_URL
Staging DATABASE_URL
Production DATABASE_URL
```

You can use the same secret name in each environment but configure a different value.

The deployment job receives the value associated with the environment it references.

---

# 11. Understanding Deployment Approvals

Production deployment should often require human approval.

For example, your application may automatically deploy to staging, but production deployment requires approval from a team member.

GitHub Environments supports deployment protection rules, including required reviewers where available and configured.

### Configuration

Navigate to:

```text
Repository
    |
    v
Settings
    |
    v
Environments
    |
    v
production
    |
    v
Deployment Protection Rules
```

Configure required reviewers.

### Workflow Example

```yaml
name: Production Deployment

on:
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest

    environment: production

    steps:
      - name: Deploy application
        run: echo "Deploying to production"
```

When the workflow reaches the protected production environment, GitHub can pause the job and request approval.

After approval, the job continues.

### Execution Flow

```text
Workflow Starts
       |
       v
Production Job
       |
       v
Approval Required
       |
       v
Reviewer Approves
       |
       v
Deployment Continues
       |
       v
Production Updated
```

**Important:** Approval behavior depends on the environment protection rules and repository or organization configuration. Some protection features have plan or repository visibility restrictions.

---

# 12. Deploying Node.js Applications

Now let's understand the deployment process for a Node.js application.

Suppose your Express.js application has the following structure:

```text
expense-tracker/
│
├── src/
│   └── app.js
│
├── package.json
├── package-lock.json
└── .github/
    └── workflows/
        └── deploy.yml
```

Your application runs on port `3000`.

### Example Express Server

```javascript
const express = require("express");

const app = express();

app.get("/", (req, res) => {
    res.send("Expense Tracker API is running");
});

app.get("/health", (req, res) => {
    res.json({
        status: "ok"
    });
});

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});
```

### Example package.json

```json
{
  "name": "expense-tracker",
  "version": "1.0.0",
  "scripts": {
    "start": "node src/app.js"
  },
  "dependencies": {
    "express": "^5.0.0"
  }
}
```

Your actual project should use its own committed dependency versions and lockfile.

### General Deployment Process

```text
GitHub Repository
       |
       v
CI Validation
       |
       v
Connect to Hosting Server
       |
       v
Update Application Code
       |
       v
Install Dependencies
       |
       v
Restart Application
       |
       v
Verify Deployment
```

There are different ways to implement this.

For example:

- Hosting provider's GitHub integration.
- Hosting provider's deployment API.
- SSH deployment to a VPS.
- Container-based deployment.
- Cloud deployment services.

We will explore specific platforms below.

---

# 13. Deploying Next.js Applications

Next.js applications can be deployed using several methods.

Common options include:

- Vercel.
- AWS.
- Docker-based hosting.
- Self-managed VPS.
- Other Node.js-compatible hosting platforms.

### Example Next.js Build Workflow

```yaml
name: Next.js CI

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

      - name: Build Next.js application
        run: npm run build
```

This workflow validates the Next.js application by building it.

It does not deploy the application.

### Important Difference

```text
npm run build
```

Creates a production build.

```text
Deployment
```

Publishes that build to a hosting environment.

A successful build does not automatically mean that your application has been deployed.

---

# 14. GitHub Actions With Vercel

Now let's understand how GitHub Actions can be used with Vercel.



Vercel provides deployment capabilities for Next.js and other supported frameworks.

There are two common approaches.

### Approach 1: Vercel Git Integration

You can connect your GitHub repository directly to Vercel.

Workflow:

```text
GitHub Repository
       |
       v
Vercel Git Integration
       |
       v
Detect New Commit
       |
       v
Build Application
       |
       v
Deploy Application
```

Typical setup:

1. Sign in to Vercel.
2. Import your GitHub repository.
3. Configure project settings.
4. Configure environment variables.
5. Deploy the application.

After integration, Vercel can automatically create deployments for supported Git events.

This is generally the simplest approach for Next.js applications hosted on Vercel.

Official documentation: [Vercel Git Deployments](https://vercel.com/docs/deployments/git?utm_source=chatgpt.com)

### Approach 2: Deploy Using GitHub Actions

You can also deploy using the Vercel CLI.

First, create the required Vercel credentials and project configuration.

Common credentials include:

```text
VERCEL_TOKEN
VERCEL_ORG_ID
VERCEL_PROJECT_ID
```

Store these as GitHub Secrets.

Example workflow:

```yaml
name: Deploy to Vercel

on:
  push:
    branches:
      - main

jobs:
  deploy:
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

      - name: Install Vercel CLI
        run: npm install --global vercel

      - name: Pull Vercel Environment
        run: |
          vercel pull --yes \
            --environment=production \
            --token=${{ secrets.VERCEL_TOKEN }}

      - name: Build project
        run: |
          vercel build --prod \
            --token=${{ secrets.VERCEL_TOKEN }}

      - name: Deploy project
        run: |
          vercel deploy --prebuilt --prod \
            --token=${{ secrets.VERCEL_TOKEN }}
```

This is an illustrative deployment workflow. It assumes the repository is linked to the correct Vercel project and that the required Vercel project and organization configuration is available to the CLI.

### Important

You should choose one deployment strategy intentionally.

If you use Vercel's Git integration and also configure an independent GitHub Actions deployment workflow, you may create duplicate deployments.

---

# 15. GitHub Actions With AWS

Now let's understand how GitHub Actions can deploy applications to AWS.



Amazon Web Services provides multiple deployment services.

Common options include:

| AWS Service | Purpose |
|---|---|
| EC2 | Virtual servers |
| S3 | Object storage and static website assets |
| Elastic Beanstalk | Application deployment and management |
| ECS | Container orchestration |
| EKS | Managed Kubernetes |
| CodeDeploy | Deployment automation |
| Lambda | Serverless application execution |

### Example: Deploying a Node.js Application to EC2

Suppose:

- Your Node.js application is stored on GitHub.
- Your EC2 instance runs Ubuntu.
- Your application uses PM2.
- Your deployment process uses SSH.

The deployment workflow could:

1. Checkout the repository.
2. Connect to EC2.
3. Pull the latest code.
4. Install dependencies.
5. Restart the application.

### Step 1: Configure GitHub Secrets

Add:

```text
EC2_HOST
EC2_USER
EC2_SSH_KEY
```

Example:

```text
EC2_HOST = your-server-public-ip
EC2_USER = ubuntu
EC2_SSH_KEY = your-private-SSH-key
```

Never store the private key directly in your workflow file.

### Step 2: Create Deployment Workflow

```yaml
name: Deploy Node.js to EC2

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    permissions:
      contents: read

    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Configure SSH
        env:
          EC2_SSH_KEY: ${{ secrets.EC2_SSH_KEY }}
          EC2_HOST: ${{ secrets.EC2_HOST }}
        run: |
          mkdir -p ~/.ssh
          chmod 700 ~/.ssh

          printf '%s\n' "$EC2_SSH_KEY" > ~/.ssh/deploy_key

          chmod 600 ~/.ssh/deploy_key

          ssh-keyscan -H "$EC2_HOST" >> ~/.ssh/known_hosts

      - name: Deploy application
        env:
          EC2_HOST: ${{ secrets.EC2_HOST }}
          EC2_USER: ${{ secrets.EC2_USER }}
        run: |
          ssh -i ~/.ssh/deploy_key \
            "$EC2_USER@$EC2_HOST" \
            "cd /var/www/expense-tracker && \
             git pull origin main && \
             npm ci && \
             pm2 restart expense-tracker"
```

### Understanding the Commands

**Create SSH Directory**

```bash
mkdir -p ~/.ssh
```

Creates the SSH configuration directory.

**Set Directory Permissions**

```bash
chmod 700 ~/.ssh
```

Restricts access to the directory.

**Save Private Key**

```bash
printf '%s\n' "$EC2_SSH_KEY" > ~/.ssh/deploy_key
```

Writes the private key into a temporary file on the GitHub runner.

**Set Private Key Permissions**

```bash
chmod 600 ~/.ssh/deploy_key
```

Restricts access to the private key.

**Connect to EC2**

```bash
ssh -i ~/.ssh/deploy_key "$EC2_USER@$EC2_HOST"
```

Connects to the remote server using SSH.

**Update Application**

```bash
git pull origin main
```

Pulls the latest code.

**Install Dependencies**

```bash
npm ci
```

Installs dependencies.

**Restart Application**

```bash
pm2 restart expense-tracker
```

Restarts the application using PM2.

### Important Security Considerations

This example demonstrates the deployment flow, but production deployments require additional safeguards:

- Use a dedicated deployment account.
- Restrict SSH access to trusted sources where practical.
- Use a dedicated SSH key with limited permissions.
- Verify SSH host keys using a trusted, preconfigured fingerprint rather than blindly trusting newly scanned keys.
- Protect the deployment branch.
- Avoid allowing untrusted Pull Request workflows to access deployment secrets.
- Consider AWS IAM-based authentication and GitHub OIDC instead of long-lived AWS credentials where appropriate.

### Alternative: AWS OIDC

GitHub Actions can authenticate with AWS using OpenID Connect.

This allows GitHub Actions to assume an AWS IAM role without storing long-lived AWS access keys in GitHub Secrets.

Official documentation: [GitHub Actions OIDC for AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws?utm_source=chatgpt.com)

---

# 16. Automatic Deployment on Push

One of the most common CI/CD requirements is automatic deployment whenever code is pushed to a particular branch.

Example:

```yaml
name: Automatic Deployment

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Deploy application
        run: echo "Deploying application to production"
```

### Execution

```text
Developer Pushes to main
          |
          v
GitHub Detects Push
          |
          v
Workflow Starts
          |
          v
Deployment Job Runs
          |
          v
Application Deployed
```

### Important

This example only prints a message.

A real deployment requires a hosting-provider integration, deployment command, or server connection.

Also, automatic production deployment should normally happen only after successful CI checks.

---

# 17. Deployment on Release Tags

Sometimes you do not want to deploy every push.

Instead, you want to deploy only when a release version is created.

For example:

```text
v1.0.0
v1.1.0
v2.0.0
```

GitHub Actions can trigger workflows when tags are pushed.

### Example

```yaml
name: Release Deployment

on:
  push:
    tags:
      - 'v*'

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Display release version
        run: echo "Deploying release ${{ github.ref_name }}"

      - name: Deploy application
        run: echo "Release deployment started"
```

### Understanding the Trigger

```yaml
on:
  push:
    tags:
      - 'v*'
```

This matches pushed tags beginning with `v`.

Examples:

```text
v1.0.0
v1.1.0
v2.0.0
```

### Creating a Release Tag

```bash
git tag -a v1.0.0 -m "First production release"
```

Push the tag:

```bash
git push origin v1.0.0
```

GitHub Actions can now execute the release workflow.

### Why Is This Useful?

Suppose your development branch receives commits every day.

You may not want to deploy every commit.

Instead, you deploy only when a stable release tag is created.

This creates a controlled release process.

---

# 18. Understanding Rollback Strategies

Sometimes a deployment introduces a production bug.

For example:

You deployed version:

```text
v1.5.0
```

But after deployment, users experience errors.

Your previous stable version was:

```text
v1.4.0
```

You need to restore the previous working version.

This process is called a **Rollback**.

### Example

```text
Production
    |
    v
Deploy v1.5.0
    |
    v
Application Errors
    |
    v
Rollback Required
    |
    v
Restore v1.4.0
    |
    v
Production Stable
```

### Common Rollback Strategies

#### 1. Previous Version Deployment

Deploy the previous stable version.

For example:

```text
Current Version: v1.5.0
Previous Version: v1.4.0
```

You deploy `v1.4.0` again.

#### 2. Git Revert

If the problem was introduced by a specific commit, you can create a new commit that reverses its changes.

```bash
git revert <commit-hash>
```

Then deploy the resulting code.

This is often appropriate for shared branches because it preserves published history.

#### 3. Blue-Green Deployment

Maintain two environments:

```text
Blue Environment
Green Environment
```

Suppose Blue is currently serving users.

You deploy the new version to Green and test it.

If successful, redirect traffic to Green.

If something goes wrong, redirect traffic back to Blue.

#### 4. Canary Deployment

Release the new version to a small percentage of users first.

For example:

```text
5% Traffic → New Version
95% Traffic → Old Version
```

If the new version behaves correctly, gradually increase traffic.

If problems occur, redirect traffic back to the stable version.

### Comparison

| Strategy | Explanation |
|---|---|
| Previous Version | Redeploy an older stable release |
| Git Revert | Create a commit reversing a problematic change |
| Blue-Green | Switch traffic between two environments |
| Canary | Gradually release to a small percentage of users |

### Important

A rollback does not automatically reverse database schema changes.

Database migrations need a separate rollback or forward-fix strategy. Some migrations are destructive or irreversible.

---

# 19. Practical Project: Complete End-to-End CI/CD Pipeline

Now let's combine everything into a realistic project.

We will create a CI/CD workflow for an Express.js application.

### Project Requirements

Whenever a developer pushes code to `main`:

1. Checkout repository.
2. Set up Node.js.
3. Install dependencies.
4. Run tests.
5. Build the application.
6. Upload the build artifact.
7. Wait for production approval.
8. Deploy the application.
9. Verify deployment.

### Project Structure

```text
expense-tracker/
│
├── src/
│   ├── app.js
│   └── server.js
│
├── tests/
│   └── app.test.js
│
├── package.json
├── package-lock.json
│
└── .github/
    │
    └── workflows/
        │
        └── cicd.yml
```

### Complete Workflow

Create:

```text
.github/workflows/cicd.yml
```

Add:

```yaml
name: Expense Tracker CI/CD

on:
  push:
    branches:
      - main

jobs:
  ci:
    name: Test and Build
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

      - name: Upload build artifact
        uses: actions/upload-artifact@v7
        with:
          name: expense-tracker-build
          path: dist/
          if-no-files-found: error

  deploy:
    name: Deploy to Production
    needs: ci

    runs-on: ubuntu-latest

    environment: production

    permissions:
      contents: read

    steps:
      - name: Download build artifact
        uses: actions/download-artifact@v7
        with:
          name: expense-tracker-build
          path: dist/

      - name: Deploy application
        run: |
          echo "Deploying Expense Tracker"
          echo "Deployment completed"

      - name: Verify deployment
        run: |
          echo "Verifying application"
          echo "Application verification completed"
```

### Understanding the Pipeline

**CI Job**

```yaml
ci:
```

This job validates the application.

It performs:

- Checkout.
- Node.js setup.
- Dependency installation.
- Testing.
- Building.
- Artifact upload.

**Deployment Job**

```yaml
deploy:
  needs: ci
```

The deployment job waits for CI to succeed.

If CI fails, deployment is skipped by default.

**Production Environment**

```yaml
environment: production
```

Associates the deployment job with the production environment.

If approval protection is configured, GitHub can pause the job until approval is granted.

**Artifact Download**

```yaml
uses: actions/download-artifact@v7
```

Downloads the build output generated by the CI job.

### Execution Flow

```text
              Git Push
                 |
                 v
             CI JOB
                 |
        +--------+--------+
        |        |        |
        v        v        v
      Test     Build   Artifact
        |        |        |
        +--------+--------+
                 |
                 v
           CI Successful
                 |
                 v
          DEPLOYMENT JOB
                 |
                 v
        Production Approval
                 |
                 v
        Download Artifact
                 |
                 v
        Deploy Application
                 |
                 v
         Verify Deployment
                 |
                 v
         Deployment Complete
```

### Important Practical Notes

This workflow demonstrates CI/CD orchestration, but the deployment commands are placeholders.

To make it a real deployment:

1. Configure the actual deployment credentials.
2. Replace the deployment commands with your hosting provider's deployment procedure.
3. Ensure the build produces `dist/`.
4. Configure the production environment.
5. Add approval protection if required.
6. Implement a real health check.

Also remember that a deployment job running on a separate runner does not automatically receive files from the CI job. That is why we download the artifact.

---

# 20. Important CI/CD Best Practices

Follow these practices when designing production pipelines.

| Practice | Why It Matters |
|---|---|
| Run tests before deployment | Prevents deploying unvalidated code |
| Use separate environments | Separates development from production |
| Protect production deployments | Prevents accidental releases |
| Use GitHub Secrets | Protects credentials |
| Use least-privilege permissions | Reduces security risks |
| Cache dependencies | Improves workflow performance |
| Upload build artifacts | Preserves build output |
| Use release tags | Supports controlled releases |
| Verify deployment | Detects deployment failures |
| Maintain rollback strategy | Helps recover from failed releases |
| Monitor production | Detects runtime issues |
| Pin sensitive Actions to commit SHAs | Reduces supply-chain risk |

---

# 21. CI/CD vs DevOps

These terms are related but not identical.

### DevOps

DevOps is a broader software engineering culture and set of practices that brings development and operations teams together.

Its objectives include:

- Faster software delivery.
- Better collaboration.
- Infrastructure automation.
- Continuous monitoring.
- Improved reliability.
- Automated testing and deployment.

### CI/CD

CI/CD is one important part of DevOps.

It focuses on automating software integration, validation, release, and deployment.

### Relationship

```text
             DevOps
                |
     +----------+----------+
     |          |          |
     v          v          v
   CI/CD   Infrastructure  Monitoring
            Automation
     |
     v
 Automated Testing
     |
     v
 Automated Building
     |
     v
 Automated Deployment
```

### Difference

| DevOps | CI/CD |
|---|---|
| Broader culture and practices | Software delivery automation |
| Includes development and operations | Focuses on integration, testing, and delivery |
| Includes monitoring and infrastructure management | Includes build and deployment pipelines |
| Organizational and technical practices | Primarily automated workflows |

---

# 22. Interview Questions and Answers

### Q1. What is CI/CD?

CI/CD is a collection of software development practices that automate integration, testing, building, and delivery or deployment.

### Q2. What is Continuous Integration?

Continuous Integration is the practice of frequently integrating code changes into a shared repository and validating them through automated checks.

### Q3. What is Continuous Delivery?

Continuous Delivery ensures that software is automatically built, tested, and kept ready for release. Production deployment commonly requires a manual approval or action.

### Q4. What is Continuous Deployment?

Continuous Deployment automatically releases changes to production after they pass the required checks.

### Q5. What is the difference between Continuous Delivery and Continuous Deployment?

Continuous Delivery generally requires a manual production release decision, while Continuous Deployment automatically releases successful changes.

### Q6. What is a CI/CD pipeline?

A CI/CD pipeline is an automated sequence of steps that validates, builds, packages, and deploys software.

### Q7. What is the purpose of a build stage?

It prepares the application for execution or deployment by compiling, bundling, or generating production output.

### Q8. What is the purpose of a test stage?

It verifies that the application behaves as expected and helps detect defects before deployment.

### Q9. What is a deployment pipeline?

A deployment pipeline automates the process of publishing an application to a target environment.

### Q10. What are deployment environments?

They are separate environments used for different stages of application development and delivery, such as development, staging, and production.

### Q11. What is a staging environment?

A staging environment is used to validate an application before releasing it to production.

### Q12. What is a production environment?

Production is the live environment used by actual application users.

### Q13. What are GitHub Environments?

GitHub Environments allow repositories to manage deployment-specific secrets, variables, and protection rules.

### Q14. What are deployment protection rules?

They control whether a deployment can proceed, for example by requiring approval before production deployment.

### Q15. How can you automatically deploy an application after pushing code?

Configure a GitHub Actions workflow with a push trigger and a deployment job.

### Q16. How can you deploy only when a release tag is pushed?

Use:

```yaml
on:
  push:
    tags:
      - 'v*'
```

### Q17. What is rollback?

Rollback is the process of returning an application to a previously stable version after a failed or problematic deployment.

### Q18. What is Blue-Green Deployment?

It uses two environments so traffic can be switched between the current version and the new version.

### Q19. What is Canary Deployment?

It gradually releases a new application version to a small portion of users before increasing the rollout.

### Q20. Can GitHub Actions deploy a Node.js application to AWS EC2?

Yes. It can use SSH-based deployment or other AWS deployment mechanisms.

### Q21. What is AWS OIDC integration?

It allows GitHub Actions to obtain temporary AWS credentials by assuming an IAM role without storing long-lived AWS access keys.

### Q22. Can GitHub Actions deploy a Next.js application to Vercel?

Yes. You can use Vercel's Git integration or the Vercel CLI from a GitHub Actions workflow.

### Q23. What is the difference between CI and deployment?

CI validates code changes. Deployment publishes the application to a hosting environment.

### Q24. Why should testing happen before deployment?

To reduce the risk of publishing code with known defects.

### Q25. Why are artifacts useful in CI/CD?

They preserve build outputs and allow different jobs in a pipeline to exchange files.

---

# 23. Knowledge Check

Try answering these questions without looking at the notes.

1. What is CI/CD?
2. What is Continuous Integration?
3. What is Continuous Delivery?
4. What is Continuous Deployment?
5. What is the difference between Continuous Delivery and Continuous Deployment?
6. Why is CI important in team development?
7. What are the stages of a typical CI/CD pipeline?
8. What happens during the source stage?
9. What happens during the build stage?
10. What happens during the test stage?
11. What is a deployment pipeline?
12. What is the difference between development, staging, and production?
13. What are GitHub Environments?
14. How do you associate a job with a production environment?
15. How can you require production deployment approval?
16. How do you deploy a Node.js application?
17. What is the difference between building and deploying an application?
18. What are the two common ways to deploy a Next.js application to Vercel?
19. How can GitHub Actions connect to AWS?
20. What is AWS OIDC?
21. How can you automatically deploy after a push to `main`?
22. How can you deploy only after a release tag is pushed?
23. What is rollback?
24. What is Blue-Green Deployment?
25. What is Canary Deployment?
26. Why should a CI job complete successfully before deployment?
27. Why should production credentials be stored securely?
28. What is the role of artifacts in a CI/CD pipeline?
29. What is the relationship between DevOps and CI/CD?
30. Explain the complete CI/CD workflow created in this phase.

---

# 24. Final Revision

| Topic | Key Point |
|---|---|
| CI | Continuous Integration |
| Continuous Integration | Frequently integrate and validate code |
| Continuous Delivery | Keep software ready for release |
| Continuous Deployment | Automatically release successful changes |
| CI Pipeline | Tests and validates code |
| CD Pipeline | Prepares and/or deploys software |
| Build Stage | Creates production output |
| Test Stage | Validates application behavior |
| Package Stage | Stores or packages application output |
| Deployment Stage | Publishes application |
| Development | Active development environment |
| Staging | Pre-production testing environment |
| Production | Live application environment |
| GitHub Environments | Manage deployment configuration and protection |
| Deployment Approval | Controls production releases |
| Vercel | Popular hosting platform for Next.js |
| AWS EC2 | Virtual server for application hosting |
| AWS OIDC | Temporary AWS authentication for workflows |
| Release Tag | Identifies a versioned release |
| Rollback | Restores a previous stable version |
| Blue-Green | Switches traffic between two environments |
| Canary | Gradually releases to a subset of users |
| DevOps | Broader development and operations practices |

---

# Phase 37 Completed

You now understand:

- CI/CD fundamentals.
- Continuous Integration.
- Continuous Delivery.
- Continuous Deployment.
- CI/CD architecture.
- Automated testing pipelines.
- Build pipelines.
- Deployment pipelines.
- Development, Staging, and Production.
- GitHub Environments.
- Deployment approvals.
- Node.js deployment.
- Next.js deployment.
- Vercel integration.
- AWS deployment.
- Automatic deployment on push.
- Deployment using release tags.
- Rollback strategies.
- Blue-Green Deployment.
- Canary Deployment.
- End-to-end CI/CD pipeline.

---

## Next Phase: Phase 38 – GitHub Security

Topics we will cover:

1. Understanding GitHub Security.
2. Repository security settings.
3. Branch protection rules.
4. Repository rulesets.
5. Required Pull Request reviews.
6. Required status checks.
7. CODEOWNERS.
8. Dependabot introduction.
9. Dependabot alerts.
10. Dependency security.
11. Security advisories.
12. Secret scanning.
13. Push protection.
14. Code scanning.
15. CodeQL introduction.
16. Security policies.
17. Private vulnerability reporting.
18. Security best practices.
19. Practical repository security configuration.
20. Interview questions.

**Next: Phase 38 – GitHub Security.**