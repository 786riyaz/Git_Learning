# Phase 95: CI/CD Mastery – Complete Guide

In Phase 94, we studied GitLab, including GitLab CI/CD, runners, pipelines, environments, deployment management, and DevSecOps.

Now we will study **CI/CD (Continuous Integration and Continuous Delivery/Deployment)** from beginner to advanced level.

CI/CD is one of the most important concepts in modern software engineering. It allows development teams to automate building, testing, securing, and deploying applications.

As a full-stack developer working with technologies such as Next.js, Node.js, Express, MongoDB, Docker, AWS, Vercel, and Render, understanding CI/CD will help you build and maintain production-ready applications.

# Learning Objectives

By the end of this phase, you should understand:

1. CI/CD fundamentals.
2. Continuous Integration.
3. Continuous Delivery.
4. Continuous Deployment.
5. CI/CD architecture.
6. Build automation.
7. Automated testing.
8. GitHub Actions.
9. GitLab CI/CD.
10. Docker-based CI/CD.
11. CI/CD for Node.js and Next.js.
12. CI/CD with AWS.
13. CI/CD with Vercel and Render.
14. Deployment strategies.
15. Blue-Green Deployment.
16. Canary Deployment.
17. Rolling Deployment.
18. Rollback strategies.
19. Pipeline security.
20. Pipeline optimization.
21. Production-grade CI/CD architecture.
22. Complete end-to-end CI/CD project.

---

# Section 1: CI/CD Fundamentals

## Q1. What is CI/CD?

CI/CD is a software development practice that automates the process of integrating code changes, testing applications, building software, and delivering or deploying applications.

CI/CD stands for:

- CI: Continuous Integration.
- CD: Continuous Delivery.
- CD: Continuous Deployment.

A typical CI/CD workflow:

```text
Developer Writes Code
         |
         v
     Git Commit
         |
         v
   Push to Repository
         |
         v
   CI/CD Pipeline Starts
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
    Security Checks
         |
         v
      Deployment
         |
         v
   Production Application
```

Without CI/CD, developers may have to perform many of these steps manually.

With CI/CD, repetitive operations are automated.

---

## Q2. Why is CI/CD Important?

Imagine you are developing an Expense Tracker using:

```text
Frontend: Next.js
Backend: Node.js + Express
Database: MongoDB
Hosting: Vercel + Render
```

Every time you update the application, you may need to:

1. Install dependencies.
2. Run lint checks.
3. Run tests.
4. Build the frontend.
5. Build or validate the backend.
6. Deploy the frontend.
7. Deploy the backend.
8. Verify the deployment.

Performing all these operations manually is time-consuming.

CI/CD automates these repetitive operations.

### Benefits

| Benefit | Explanation |
|---|---|
| Faster Delivery | Reduces manual deployment work |
| Early Bug Detection | Tests run automatically |
| Better Code Quality | Automated checks validate changes |
| Consistency | Same deployment process is repeated |
| Reduced Human Error | Fewer manual steps |
| Faster Feedback | Developers receive pipeline results |
| Improved Collaboration | Teams integrate changes frequently |
| Reliable Deployment | Deployment follows a defined process |

---

# Section 2: Continuous Integration (CI)

## Q3. What is Continuous Integration?

Continuous Integration is a development practice in which developers frequently integrate their code changes into a shared repository.

Every integration can trigger automated validation.

Example:

```text
Developer A ──┐
              |
Developer B ──┼──> Shared Repository
              |          |
Developer C ──┘          |
                          v
                    CI Pipeline
                          |
                          v
                    Automated Tests
                          |
                          v
                     Build Check
```

The objective is to identify integration problems as early as possible.

### Example

Suppose three developers are working on an Expense Tracker.

```text
Developer A → Authentication
Developer B → Expense Management
Developer C → Dashboard
```

They frequently push their changes.

Whenever a Pull Request is created or updated, the CI pipeline runs:

```text
Checkout Code
     |
     v
Install Dependencies
     |
     v
Run ESLint
     |
     v
Run Unit Tests
     |
     v
Run Integration Tests
     |
     v
Build Application
```

If everything passes, the team has more confidence in integrating the changes.

---

## Q4. What are the Main Activities in CI?

Continuous Integration generally includes:

1. Source code management.
2. Frequent code integration.
3. Dependency installation.
4. Static code analysis.
5. Automated testing.
6. Build validation.
7. Reporting pipeline results.

Example:

```yaml
name: Continuous Integration

on:
  pull_request:
    branches:
      - main

jobs:
  validate:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - run: npm ci
      - run: npm run lint
      - run: npm test
      - run: npm run build
```

This is an example of a CI workflow using GitHub Actions.

---

# Section 3: Continuous Delivery

## Q5. What is Continuous Delivery?

Continuous Delivery means that every validated code change can be prepared for release and deployment.

The application is kept in a deployable state.

However, production deployment may require manual approval.

Example:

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
Deploy to Staging
    |
    v
Staging Verification
    |
    v
Manual Approval
    |
    v
Production Deployment
```

The important point is that the software is ready for production, but the final release decision can remain under human control.

### Example

You develop a payment feature.

After testing:

- Application builds successfully.
- Automated tests pass.
- Application is deployed to staging.
- QA team verifies the functionality.
- Release manager approves production deployment.

This is a Continuous Delivery workflow.

---

# Section 4: Continuous Deployment

## Q6. What is Continuous Deployment?

Continuous Deployment means that every change passing the required automated checks can be automatically deployed to production.

No separate manual production approval is required for each successful change.

Example:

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
Security Checks
    |
    v
Build Application
    |
    v
Automated Deployment
    |
    v
Production
```

### Important

Continuous Deployment requires confidence in:

- Automated tests.
- Deployment automation.
- Monitoring.
- Rollback mechanisms.
- Security checks.
- Production reliability.

Without these controls, automatically deploying every change can increase production risk.

---

## Q7. What is the Difference Between Continuous Integration, Delivery, and Deployment?

| Feature | Continuous Integration | Continuous Delivery | Continuous Deployment |
|---|---|---|---|
| Code Integration | Frequent | Frequent | Frequent |
| Automated Testing | Yes | Yes | Yes |
| Automated Build | Usually | Yes | Yes |
| Deployment Preparation | Not necessarily | Yes | Yes |
| Production Deployment | Not implied | Usually requires approval | Automatic |
| Human Approval | Not applicable to integration itself | May be required before production | Not required for each successful release |

### Simple Explanation

**Continuous Integration:** Is the code working?

**Continuous Delivery:** Is the application ready to deploy?

**Continuous Deployment:** Can we automatically deploy the application?

---

# Section 5: Understanding CI/CD Pipeline Architecture

## Q8. What is a CI/CD Pipeline?

A CI/CD pipeline is an automated sequence of jobs that validates, builds, tests, and deploys software.

Example:

```text
                CI/CD PIPELINE
                      |
                      v
                Source Code
                      |
                      v
                 Build Stage
                      |
                      v
                 Test Stage
                      |
                      v
               Security Stage
                      |
                      v
               Package Stage
                      |
                      v
               Deploy Stage
                      |
                      v
               Monitor Stage
```

Each stage performs a particular responsibility.

---

## Q9. What are the Common Stages of a CI/CD Pipeline?

| Stage | Responsibility |
|---|---|
| Source | Obtain application source code |
| Install | Install dependencies |
| Lint | Check code quality |
| Test | Run automated tests |
| Security | Identify security issues |
| Build | Compile or package application |
| Package | Prepare deployment artifacts or container images |
| Deploy | Release application to an environment |
| Verify | Check application health |
| Monitor | Observe application performance and failures |

Not every pipeline needs every stage.

The pipeline should match the application's architecture and risk.

---

## Q10. What is a CI/CD Runner?

A runner is the machine or execution environment that runs CI/CD jobs.

Examples:

- GitHub-hosted runners.
- GitHub self-hosted runners.
- GitLab Runners.

Architecture:

```text
Git Repository
      |
      v
Pipeline Triggered
      |
      v
CI/CD Platform
      |
      v
Runner Assigned
      |
      v
Execute Pipeline Jobs
      |
      v
Return Results
```

The runner executes commands such as:

```bash
npm ci
npm test
npm run build
docker build .
```

---

## Q11. What is a Build Artifact?

A build artifact is a file or collection of files generated during a build process.

Examples:

- Compiled JavaScript.
- Next.js build output.
- Docker images.
- ZIP deployment packages.
- Test reports.
- Coverage reports.

Example:

```text
Source Code
    |
    v
Build Process
    |
    v
dist/
    |
    v
Build Artifact
```

Artifacts can be stored and reused by later pipeline jobs.

**Important:** A Docker image is a container artifact, while a test report is a reporting artifact. Both are generated outputs, but they serve different purposes.

---

# Section 6: Build Automation

## Q12. What is Build Automation?

Build Automation is the process of automatically converting source code into a deployable or executable output.

For example:

A Next.js application may require:

```bash
npm ci
npm run build
```

The build process generates the production output.

A backend application may require:

```bash
npm ci
npm run build
```

If the backend uses TypeScript, the build command may compile TypeScript into JavaScript.

### Benefits

- Repeatable builds.
- Reduced manual work.
- Early detection of build failures.
- Consistent output.
- Easier deployment.

---

## Q13. What is the Difference Between Development and Production Builds?

### Development Build

Used during application development.

Characteristics:

- Fast feedback.
- Debugging support.
- Development tools.
- Hot reloading in supported frameworks.

Example:

```bash
npm run dev
```

### Production Build

Optimized output intended for deployment.

Example:

```bash
npm run build
npm start
```

For Next.js, the exact production commands depend on the project's configuration and deployment target.

| Development | Production |
|---|---|
| Focuses on developer experience | Focuses on deployment and runtime |
| Debugging features | Optimizations |
| Development server | Production server or platform runtime |
| Often includes hot reload | Does not normally use hot reload |

---

# Section 7: Automated Testing in CI/CD

## Q14. What is Automated Testing?

Automated Testing means executing tests through software instead of manually checking every behavior.

In CI/CD, automated tests help determine whether code changes introduce problems.

Common test types:

1. Unit Testing.
2. Integration Testing.
3. End-to-End Testing.
4. Regression Testing.
5. Smoke Testing.
6. Performance Testing.
7. Security Testing.

---

## Q15. What is Unit Testing?

Unit Testing verifies small individual units of application code.

Example:

```javascript
function add(a, b) {
    return a + b;
}

module.exports = add;
```

Test:

```javascript
const add = require("./add");

test("adds two numbers", () => {
    expect(add(2, 3)).toBe(5);
});
```

The test verifies the behavior of the `add` function.

Popular JavaScript testing tools:

- Jest.
- Vitest.
- Node.js built-in test runner.

---

## Q16. What is Integration Testing?

Integration Testing verifies whether multiple components work correctly together.

Example:

```text
Express API
    |
    v
Controller
    |
    v
Service
    |
    v
MongoDB
```

An integration test might:

1. Send an HTTP request.
2. Execute the API controller.
3. Access the database.
4. Verify the returned response.

Example:

```javascript
const request = require("supertest");
const app = require("../app");

test("GET /health returns success", async () => {
    const response = await request(app).get("/health");

    expect(response.status).toBe(200);
    expect(response.body.status).toBe("ok");
});
```

This example assumes your Express application exposes a `/health` endpoint and exports the app for testing.

---

## Q17. What is End-to-End Testing?

End-to-End (E2E) Testing verifies an application from the user's perspective.

Example:

```text
User Opens Application
        |
        v
Enters Login Credentials
        |
        v
Clicks Login
        |
        v
Backend Authenticates User
        |
        v
Dashboard Opens
```

The objective is to verify the complete user journey.

Popular tools include:

- Playwright.
- Cypress.

Example Playwright test:

```javascript
const { test, expect } = require("@playwright/test");

test("login page loads", async ({ page }) => {
    await page.goto("http://localhost:3000/login");

    await expect(
        page.getByRole("heading", { name: "Login" })
    ).toBeVisible();
});
```

---

## Q18. What is Regression Testing?

Regression Testing verifies that existing functionality continues working after new changes.

Example:

You add a new expense filtering feature.

You should verify that:

- Login still works.
- Expense creation still works.
- Expense deletion still works.
- Dashboard calculations still work.
- Filtering works.

Automated regression tests are commonly executed in CI pipelines.

---

## Q19. What is Smoke Testing?

Smoke Testing performs a small set of basic checks to determine whether an application is functioning after a build or deployment.

Example:

```text
Application Deployment
       |
       v
GET /health
       |
       v
HTTP 200?
       |
       v
Basic Application Available
```

A smoke test is not a replacement for complete functional testing.

---

## Q20. What is the Testing Pyramid?

The Testing Pyramid describes a common strategy for organizing automated tests.

```text
             /\
            /  \
           / E2E\
          /------\
         /Integration\
        /------------\
       /  Unit Tests  \
      /________________\
```

### Unit Tests

- Many tests.
- Fast execution.
- Small isolated components.

### Integration Tests

- Fewer than unit tests in many architectures.
- Verify interactions between components.

### E2E Tests

- Usually fewer.
- Test complete user workflows.
- Often slower and more expensive to maintain.

The exact proportions depend on the application.

---

# Section 8: GitHub Actions vs GitLab CI/CD

## Q21. What is GitHub Actions?

GitHub Actions is GitHub's automation platform.

Workflow files are stored in:

```text
.github/workflows/
```

Example:

```yaml
name: CI

on:
  push:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 22

      - run: npm ci
      - run: npm test
```

---

## Q22. What is GitLab CI/CD?

GitLab CI/CD is GitLab's integrated automation platform.

Pipeline configuration is stored in:

```text
.gitlab-ci.yml
```

Example:

```yaml
stages:
  - test

test:
  stage: test
  image: node:22

  script:
    - npm ci
    - npm test
```

---

## Q23. What is the Difference Between GitHub Actions and GitLab CI/CD?

| Feature | GitHub Actions | GitLab CI/CD |
|---|---|---|
| Configuration | Workflow YAML files | `.gitlab-ci.yml` |
| Job Execution | Runners | GitLab Runners |
| Main Automation Unit | Workflow | Pipeline |
| Reusable Components | Actions | Components, includes and templates |
| Job Dependencies | `needs` | `needs` |
| Secrets | GitHub Secrets | CI/CD Variables |
| Deployment Targets | Environments | Environments |
| Container Registry | GitHub Container Registry | GitLab Container Registry |

Both can implement sophisticated CI/CD pipelines.

---

# Section 9: Docker-Based CI/CD

## Q24. Why is Docker Used in CI/CD?

Docker packages an application and its dependencies into a container image.

This helps maintain consistent execution environments.

Without containers:

```text
Developer Machine
    Node.js 22
    npm Version A

CI Server
    Node.js 20
    npm Version B

Production Server
    Node.js 18
    npm Version C
```

Different environments can create compatibility problems.

With Docker:

```text
Docker Image
    |
    ├── Application
    ├── Node.js
    ├── Dependencies
    └── Runtime Configuration
```

The same image can be promoted through testing and deployment environments.

---

## Q25. What is a Dockerfile?

A Dockerfile defines instructions for building a Docker image.

Example for Node.js:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

Build image:

```bash
docker build -t expense-api:1.0 .
```

Run container:

```bash
docker run -p 3000:3000 expense-api:1.0
```

For production, consider a multi-stage build, a non-root user, minimal runtime dependencies, and an appropriate `.dockerignore`.

---

## Q26. What is Docker Image Tagging?

An image tag identifies a particular image version.

Example:

```text
expense-api:1.0.0
expense-api:1.1.0
expense-api:latest
```

In CI/CD, commit-based tags are useful:

```text
expense-api:a1b2c3d
```

Build:

```bash
docker build -t expense-api:a1b2c3d .
```

**Best Practice:** Avoid relying only on `latest` for production deployments. Prefer immutable identifiers such as commit SHAs or image digests.

---

## Q27. What is a Container Registry?

A Container Registry stores Docker or OCI container images.

Examples:

- Docker Hub.
- GitHub Container Registry.
- GitLab Container Registry.
- Amazon Elastic Container Registry.

Typical workflow:

```text
Source Code
     |
     v
Docker Build
     |
     v
Docker Image
     |
     v
Container Registry
     |
     v
Production Server
     |
     v
Run Container
```

---

# Section 10: CI/CD for Node.js Applications

Let's create a complete CI workflow for a Node.js backend.

## Project Structure

```text
expense-api/
│
├── src/
├── tests/
├── package.json
├── package-lock.json
├── Dockerfile
└── .github/
    └── workflows/
        └── ci.yml
```

## Step 1: Configure package.json

Example:

```json
{
  "scripts": {
    "start": "node src/server.js",
    "test": "jest",
    "lint": "eslint ."
  }
}
```

This assumes Jest and ESLint are installed and configured.

## Step 2: Create GitHub Actions Workflow

File:

```text
.github/workflows/ci.yml
```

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
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install Dependencies
        run: npm ci

      - name: Run Lint
        run: npm run lint

      - name: Run Tests
        run: npm test
```

## Step 3: Push Changes

```bash
git add .
git commit -m "ci: configure Node.js pipeline"
git push origin main
```

GitHub Actions will execute the workflow.

---

# Section 11: CI/CD for Next.js Applications

## Q28. How does CI/CD work for Next.js?

A Next.js application usually requires:

1. Dependency installation.
2. Linting.
3. TypeScript validation, if applicable.
4. Automated tests.
5. Production build.
6. Deployment.

Example workflow:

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

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node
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

This assumes your project provides the listed scripts and TypeScript configuration.

If you use a different lint command or test framework, adjust the workflow.

---

# Section 12: CI/CD with Vercel

## Q29. What is Vercel?

Vercel is a cloud platform commonly used to deploy frontend applications and Next.js applications.

It supports:

- Git-based deployments.
- Preview deployments.
- Production deployments.
- Environment variables.
- Build automation.
- Deployment management.

Official website:

[Vercel](https://vercel.com/?utm_source=chatgpt.com)

---

## Q30. How does CI/CD work with Vercel?

A typical Git-based workflow:

```text
Developer Pushes Code
         |
         v
GitHub Repository
         |
         v
Vercel Detects Changes
         |
         v
Install Dependencies
         |
         v
Build Next.js
         |
         v
Deployment Created
         |
         v
Preview or Production URL
```

Common behavior:

| Git Event | Typical Deployment |
|---|---|
| Push to feature branch | Preview Deployment |
| Pull Request | Preview Deployment |
| Push to production branch | Production Deployment |

The exact behavior depends on Vercel project configuration and Git integration settings.

### Important

When using Vercel's native Git integration, Vercel can handle deployment automatically.

You do not necessarily need to create a separate GitHub Actions deployment workflow.

You may still use GitHub Actions for additional tests and checks.

---

# Section 13: CI/CD with Render

## Q31. What is Render?

Render is a cloud hosting platform used to deploy applications and services.

It supports:

- Web services.
- Static sites.
- Background workers.
- Scheduled jobs.
- Managed databases.
- Git-based deployment.

Official website:

[Render](https://render.com/?utm_source=chatgpt.com)

---

## Q32. How does CI/CD work with Render?

Example:

```text
Developer Pushes Code
         |
         v
GitHub Repository
         |
         v
Render Detects Changes
         |
         v
Install Dependencies
         |
         v
Build Application
         |
         v
Start Application
         |
         v
Live Service
```

Render can deploy from a connected Git repository.

It can also support deployments triggered through supported deployment integrations and APIs.

### Example Node.js Service Configuration

A Render web service might use:

```text
Build Command:
npm install

Start Command:
npm start
```

For a project with a lockfile, prefer a reproducible install command such as:

```text
npm ci
```

For production applications, configure environment variables in the hosting platform instead of committing secrets.

---

# Section 14: CI/CD with AWS

## Q33. What is AWS CI/CD?

AWS provides services that can participate in CI/CD workflows.

Examples:

| AWS Service | Purpose |
|---|---|
| AWS CodePipeline | Pipeline orchestration |
| AWS CodeBuild | Build and test automation |
| Amazon ECR | Container image registry |
| Amazon ECS | Container orchestration |
| Amazon EKS | Managed Kubernetes |
| AWS Lambda | Serverless compute |
| Amazon EC2 | Virtual machines |
| AWS CodeDeploy | Deployment automation for supported targets |

You can also use GitHub Actions or GitLab CI/CD to deploy to AWS.

---

## Q34. What is a CI/CD Pipeline Using GitHub Actions and AWS?

Example architecture:

```text
GitHub Repository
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
Build Docker Image
        |
        v
Authenticate with AWS
        |
        v
Push Image to ECR
        |
        v
Deploy to ECS
        |
        v
Production Application
```

### Important AWS Components

**Amazon ECR:** Stores container images.

**Amazon ECS:** Runs and manages containers.

**AWS IAM:** Controls permissions.

**AWS OIDC Integration:** Allows GitHub Actions to authenticate with AWS using short-lived credentials.

---

## Q35. Why Should We Use OIDC Instead of Permanent AWS Access Keys?

Traditional approach:

```text
GitHub Actions
      |
      v
Stored AWS Access Key
      |
      v
AWS Authentication
```

OIDC approach:

```text
GitHub Actions
      |
      v
OIDC Token
      |
      v
AWS IAM Role
      |
      v
Temporary Credentials
```

Benefits:

- Avoids storing long-lived AWS credentials.
- Supports short-lived credentials.
- Enables identity-based trust.
- Reduces credential exposure risk.

---

# Section 15: Deployment Strategies

Deployment strategy determines how application changes are released.

Different strategies are useful for different application architectures and availability requirements.

## Q36. What is a Rolling Deployment?

Rolling Deployment gradually replaces old application instances with new ones.

Example:

Suppose you have four application instances.

Old version:

```text
Server 1 → V1
Server 2 → V1
Server 3 → V1
Server 4 → V1
```

During deployment:

```text
Server 1 → V2
Server 2 → V1
Server 3 → V1
Server 4 → V1
```

Later:

```text
Server 1 → V2
Server 2 → V2
Server 3 → V1
Server 4 → V1
```

Finally:

```text
Server 1 → V2
Server 2 → V2
Server 3 → V2
Server 4 → V2
```

### Advantages

- Gradual rollout.
- Reduced simultaneous replacement.
- Can maintain service availability with proper capacity planning.

### Disadvantages

- Old and new versions may run simultaneously.
- Database changes must support both versions during rollout.
- Rollback may require another rolling deployment.

---

## Q37. What is Blue-Green Deployment?

Blue-Green Deployment maintains two production-like environments.

- Blue: Current production version.
- Green: New version.

Example:

```text
             Load Balancer
                   |
             Current Traffic
                   |
            Blue Environment
                   |
                 V1
```

Prepare Green:

```text
             Load Balancer
                   |
             Current Traffic
                   |
            Blue Environment
                   |
                 V1

            Green Environment
                   |
                 V2
```

After validating Green, switch traffic:

```text
             Load Balancer
                   |
             Current Traffic
                   |
            Green Environment
                   |
                 V2
```

Blue can remain available for a period as a rollback target.

### Advantages

- Fast traffic switching.
- Strong isolation between versions.
- Easier application rollback.

### Disadvantages

- May require nearly double application infrastructure.
- Database changes can complicate rollback.
- Environment consistency must be maintained.

---

## Q38. What is Canary Deployment?

Canary Deployment releases a new version to a small percentage of users before expanding to everyone.

Example:

```text
Version 1 → 95% Traffic
Version 2 → 5% Traffic
```

If the new version performs well:

```text
Version 1 → 70% Traffic
Version 2 → 30% Traffic
```

Eventually:

```text
Version 2 → 100% Traffic
```

### Advantages

- Limits initial exposure.
- Allows production validation.
- Helps detect problems before full rollout.

### Disadvantages

- Requires traffic-routing capability.
- Requires monitoring and deployment automation.
- Can introduce complexity in session and data handling.

---

## Q39. What is Recreate Deployment?

Recreate Deployment stops the existing application version and starts the new version.

Example:

```text
V1 Running
    |
    v
Stop V1
    |
    v
Deploy V2
    |
    v
Start V2
```

### Advantages

- Simple deployment model.
- No simultaneous old and new versions.
- Useful for applications where brief downtime is acceptable.

### Disadvantages

- Usually causes downtime.
- Deployment failures can extend downtime.
- Requires careful restart and recovery procedures.

---

## Q40. Compare Deployment Strategies.

| Strategy | Downtime | Risk | Infrastructure |
|---|---|---|---|
| Recreate | Usually possible | Higher | Relatively simple |
| Rolling | Can avoid downtime | Moderate | Gradual replacement |
| Blue-Green | Can avoid downtime | Lower traffic-switching risk | Often requires two environments |
| Canary | Can avoid downtime | Controlled exposure | Requires traffic management |

No deployment strategy guarantees zero downtime by itself. Health checks, load balancing, database compatibility, and operational procedures matter.

---

# Section 16: Rollback Strategies

## Q41. What is Rollback?

Rollback means returning an application to a previously working version after a failed or problematic deployment.

Example:

```text
Production V1
     |
     v
Deploy V2
     |
     v
Application Error
     |
     v
Rollback to V1
```

Rollback is an important part of production reliability.

---

## Q42. How do you Roll Back a Docker Deployment?

Suppose you have:

```text
expense-api:v1
expense-api:v2
```

Your deployment currently uses:

```text
expense-api:v2
```

If V2 causes problems, redeploy the previously validated image:

```text
expense-api:v1
```

Example:

```bash
docker pull expense-api:v1
```

Then update the running deployment to use V1.

The exact deployment command depends on whether you use Docker Compose, ECS, Kubernetes, or another platform.

---

## Q43. What is Database Rollback?

Database rollback is more complicated than application rollback.

Suppose V2 changes a database column:

```text
V1:
user_name

V2:
full_name
```

If you roll the application back to V1, it may fail because the old column no longer exists.

This is why database changes should be designed to support safe application transitions.

### Expand-and-Contract Migration

A safer strategy:

**Step 1: Expand**

Add the new column without removing the old one.

```text
user_name
full_name
```

**Step 2: Migrate**

Update the application to support both fields or gradually move data.

**Step 3: Switch**

Make the application use the new column.

**Step 4: Contract**

After all old application versions are retired, remove the old column.

This reduces deployment compatibility risks.

---

# Section 17: Pipeline Security

## Q44. What is CI/CD Pipeline Security?

CI/CD Pipeline Security protects the automation process, source code, credentials, build artifacts, and deployment infrastructure.

Potential risks include:

- Exposed API keys.
- Malicious dependency packages.
- Compromised third-party actions.
- Unauthorized pipeline execution.
- Excessive deployment permissions.
- Insecure build artifacts.
- Compromised self-hosted runners.

---

## Q45. What is Least Privilege in CI/CD?

Least Privilege means granting only the permissions required for a particular job.

Example:

A workflow that only checks source code does not need permission to deploy to production.

GitHub Actions example:

```yaml
permissions:
  contents: read
```

For a deployment workflow, grant only the additional permissions it requires.

Similarly, AWS IAM roles should be restricted to the required resources and operations.

---

## Q46. What is Secret Management in CI/CD?

Secret Management involves securely storing and using credentials.

Examples:

```text
DATABASE_URL
JWT_SECRET
AWS credentials
API keys
Deployment tokens
```

Good practices:

1. Store secrets in platform secret managers.
2. Avoid hardcoding secrets.
3. Rotate credentials.
4. Restrict access.
5. Use environment-specific credentials.
6. Avoid printing sensitive values.
7. Prefer OIDC for supported cloud authentication.
8. Revoke exposed credentials immediately.

---

## Q47. What is Software Supply Chain Security?

Software Supply Chain Security protects the software development process and its dependencies.

It includes:

- Dependency vulnerability scanning.
- Lockfile management.
- Trusted package sources.
- Pinned build tools.
- Action and plugin verification.
- Container image scanning.
- Artifact provenance.
- Software Bill of Materials (SBOM).

### What is an SBOM?

SBOM stands for Software Bill of Materials.

It is an inventory of software components and dependencies used in an application.

Example:

```text
Expense Tracker
│
├── express
├── mongoose
├── jsonwebtoken
├── bcrypt
└── dotenv
```

An SBOM helps organizations understand which dependencies are included in their software.

---

# Section 18: Pipeline Optimization

## Q48. What is CI/CD Pipeline Optimization?

Pipeline Optimization means improving execution speed, resource consumption, reliability, and maintainability.

A slow pipeline reduces developer productivity.

Example:

```text
Before Optimization:

Install Dependencies → 3 minutes
Tests                → 5 minutes
Build                → 4 minutes

Total                → 12 minutes
```

After optimization:

```text
Parallel Tests       → 3 minutes
Dependency Cache     → 1 minute saved
Optimized Build      → 2 minutes

Total                → 5 minutes
```

These numbers are illustrative.

---

## Q49. How Can You Optimize CI/CD Pipelines?

### 1. Dependency Caching

Reuse dependencies when appropriate.

### 2. Parallel Jobs

Run independent jobs simultaneously.

### 3. Run Only Relevant Tests

Avoid executing unrelated project tests for every small change when safe to do so.

### 4. Use Efficient Docker Images

Use appropriate lightweight images.

### 5. Avoid Repeated Installation

Use artifacts and caching correctly.

### 6. Optimize Build Process

Use incremental builds where supported.

### 7. Use Matrix Builds Carefully

Test multiple configurations only when required.

### 8. Avoid Unnecessary Pipeline Triggers

Use path filters and workflow rules.

### 9. Monitor Execution Time

Identify slow jobs.

### 10. Reuse Pipeline Components

Use reusable workflows, templates, and shared configuration.

---

# Section 19: CI/CD Monitoring and Observability

## Q50. What is CI/CD Monitoring?

CI/CD Monitoring tracks the performance and reliability of pipelines and deployments.

Important metrics include:

| Metric | Meaning |
|---|---|
| Pipeline Duration | Time taken by a pipeline |
| Build Success Rate | Percentage of successful builds |
| Deployment Frequency | How frequently changes are deployed |
| Change Failure Rate | Percentage of deployments causing failures |
| Mean Time to Recovery | Average time required to recover from failures |
| Pipeline Failure Rate | Percentage of failed pipeline executions |

These metrics help teams identify process problems.

---

## Q51. What is DORA?

DORA refers to the DevOps Research and Assessment framework and its associated software delivery performance research.

Four commonly discussed software delivery metrics are:

1. Deployment Frequency.
2. Lead Time for Changes.
3. Change Failure Rate.
4. Failed Deployment Recovery Time.

These metrics help teams evaluate software delivery performance.

**Important:** Metrics should be used to improve systems and workflows, not to blame individual developers.

---

# Section 20: Production-Grade CI/CD Architecture

Now let's combine everything into a professional architecture.

Suppose we are deploying an Expense Tracker.

### Technology Stack

```text
Frontend:
Next.js

Backend:
Node.js + Express

Database:
MongoDB

Version Control:
GitHub

CI/CD:
GitHub Actions

Containerization:
Docker

Frontend Hosting:
Vercel

Backend Hosting:
AWS ECS or Render

Container Registry:
Amazon ECR
```

### Architecture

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
GitHub
    |
    v
CI Pipeline
    |
    ├── Install Dependencies
    |
    ├── ESLint
    |
    ├── TypeScript Checks
    |
    ├── Unit Tests
    |
    ├── Integration Tests
    |
    ├── Security Scanning
    |
    └── Build
           |
           v
      Pull Request Review
           |
           v
       Merge to Main
           |
           v
      Build Docker Image
           |
           v
      Push to ECR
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

### Production Safety Requirements

A professional pipeline should consider:

- Automated tests.
- Deployment approvals.
- Secure credentials.
- Immutable build artifacts.
- Health checks.
- Monitoring and alerting.
- Rollback procedures.
- Database migration compatibility.
- Access control.
- Auditability.

---

# Section 21: Complete Practical Project – CI/CD for Node.js + Next.js

Let's design a practical CI/CD project using technologies you have studied.

## Project Structure

```text
expense-tracker/
│
├── frontend/
│   ├── app/
│   ├── package.json
│   └── package-lock.json
│
├── backend/
│   ├── src/
│   ├── tests/
│   ├── package.json
│   └── package-lock.json
│
├── docker/
│   └── backend.Dockerfile
│
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── deploy.yml
│
├── .gitignore
└── README.md
```

## Step 1: Configure Frontend CI

Create:

```text
.github/workflows/ci.yml
```

```yaml
name: Expense Tracker CI

on:
  pull_request:
    branches:
      - main

  push:
    branches:
      - main

jobs:
  frontend:
    name: Frontend Validation
    runs-on: ubuntu-latest

    defaults:
      run:
        working-directory: frontend

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
          cache-dependency-path: frontend/package-lock.json

      - name: Install Dependencies
        run: npm ci

      - name: Run Lint
        run: npm run lint

      - name: Type Check
        run: npx tsc --noEmit

      - name: Build
        run: npm run build
```

This assumes the frontend has the required scripts and TypeScript setup.

## Step 2: Add Backend CI

Add another job:

```yaml
  backend:
    name: Backend Validation
    runs-on: ubuntu-latest

    defaults:
      run:
        working-directory: backend

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
          cache-dependency-path: backend/package-lock.json

      - name: Install Dependencies
        run: npm ci

      - name: Run Tests
        run: npm test

      - name: Run Lint
        run: npm run lint
```

Now the frontend and backend jobs can run in parallel.

## Step 3: Add a Dockerfile for Backend

Create:

```text
docker/backend.Dockerfile
```

```dockerfile
FROM node:22-alpine AS production

WORKDIR /app

ENV NODE_ENV=production

COPY backend/package*.json ./

RUN npm ci --omit=dev

COPY backend/src ./src

USER node

EXPOSE 5000

CMD ["node", "src/server.js"]
```

This example assumes the backend application can run using `src/server.js` and does not require additional runtime files.

If your backend uses TypeScript, a build step and multi-stage Dockerfile will be required.

## Step 4: Build Docker Image

```bash
docker build \
  -f docker/backend.Dockerfile \
  -t expense-tracker-api:1.0.0 \
  .
```

## Step 5: Test Docker Container Locally

```bash
docker run -p 5000:5000 expense-tracker-api:1.0.0
```

Verify the application:

```bash
curl http://localhost:5000/health
```

This assumes your Express application exposes `/health`.

## Step 6: Configure Deployment

You can deploy the frontend through Vercel and the backend through Render or AWS.

A deployment pipeline should:

1. Build the application.
2. Run required tests.
3. Create the deployment artifact.
4. Authenticate securely.
5. Deploy to staging.
6. Verify health.
7. Obtain approval if required.
8. Deploy to production.

---

# Section 22: Advanced CI/CD Interview Questions

### Fundamentals

1. What is CI/CD?
2. What is Continuous Integration?
3. What is Continuous Delivery?
4. What is Continuous Deployment?
5. What is the difference between Continuous Delivery and Continuous Deployment?
6. What is a CI/CD pipeline?
7. What is a pipeline runner?
8. What is a build artifact?
9. What is build automation?
10. Why is CI/CD important?

### Testing

11. What is Unit Testing?
12. What is Integration Testing?
13. What is E2E Testing?
14. What is Regression Testing?
15. What is Smoke Testing?
16. What is the Testing Pyramid?
17. Why should automated tests run before deployment?
18. What is a flaky test?

### Infrastructure

19. What is Docker-based CI/CD?
20. What is a Container Registry?
21. What is a Docker image tag?
22. What is an immutable artifact?
23. Why should the same artifact be promoted between environments?
24. What is Infrastructure as Code?

### Deployment

25. What is Rolling Deployment?
26. What is Blue-Green Deployment?
27. What is Canary Deployment?
28. What is Recreate Deployment?
29. What is a deployment rollback?
30. What is database migration compatibility?

### Security and Optimization

31. What is OIDC?
32. What is Least Privilege?
33. What is Secret Management?
34. What is Software Supply Chain Security?
35. What is an SBOM?
36. How do you optimize a slow pipeline?
37. What is dependency caching?
38. What is the difference between artifacts and caches?
39. What is a protected deployment environment?
40. How do you secure a production deployment pipeline?

---

# Section 23: Practical Assignments

Complete these assignments to test your understanding.

| No. | Assignment | Objective |
|---|---|---|
| 1 | Create a simple CI workflow | CI fundamentals |
| 2 | Automate npm dependency installation | Build automation |
| 3 | Configure ESLint | Code quality |
| 4 | Configure TypeScript checks | Static validation |
| 5 | Add Jest or Vitest tests | Unit testing |
| 6 | Add API integration tests | Integration testing |
| 7 | Configure Playwright | E2E testing |
| 8 | Create a Node.js CI pipeline | Backend CI |
| 9 | Create a Next.js CI pipeline | Frontend CI |
| 10 | Configure GitHub Actions | Workflow automation |
| 11 | Configure GitLab CI/CD | Pipeline automation |
| 12 | Build a Docker image | Containerization |
| 13 | Push an image to a registry | Artifact publishing |
| 14 | Deploy an application to staging | Continuous Delivery |
| 15 | Configure production approval | Deployment control |
| 16 | Deploy through Vercel | Frontend deployment |
| 17 | Deploy through Render | Backend deployment |
| 18 | Configure AWS OIDC | Cloud authentication |
| 19 | Deploy a container to AWS | Cloud deployment |
| 20 | Implement a smoke test | Deployment verification |
| 21 | Simulate a failed deployment | Failure handling |
| 22 | Perform a rollback | Recovery |
| 23 | Configure dependency caching | Optimization |
| 24 | Configure parallel jobs | Pipeline performance |
| 25 | Implement a complete CI/CD pipeline | End-to-end automation |

---

# Phase 95: Final Revision

| Concept | Key Meaning |
|---|---|
| CI/CD | Automated software integration and delivery |
| Continuous Integration | Frequently integrate and validate code |
| Continuous Delivery | Keep software ready for deployment |
| Continuous Deployment | Automatically deploy validated changes |
| Pipeline | Automated sequence of jobs |
| Runner | Executes pipeline jobs |
| Build Automation | Automatically creates deployable output |
| Unit Testing | Tests individual units |
| Integration Testing | Tests component interactions |
| E2E Testing | Tests complete user workflows |
| Regression Testing | Verifies existing functionality |
| Smoke Testing | Performs basic application checks |
| Docker | Packages applications into containers |
| Container Registry | Stores container images |
| Artifact | Generated build or test output |
| Cache | Reusable data for faster execution |
| Rolling Deployment | Gradually replaces application instances |
| Blue-Green | Switches traffic between two environments |
| Canary | Releases to a small percentage of users first |
| Recreate | Stops old version and starts new version |
| Rollback | Returns to a previous working version |
| OIDC | Identity federation for short-lived credentials |
| SBOM | Inventory of software components |
| DORA | Software delivery performance research and metrics |

---

# Phase 95 Completed

You have now studied CI/CD from fundamental concepts to production deployment architecture.

You should understand how to automate the development and deployment lifecycle of a full-stack application using GitHub Actions, GitLab CI/CD, Docker, Vercel, Render, and AWS.

## Next: Phase 96 – Production Git Workflow

We will cover:

1. Professional Git Workflow.
2. Production Branch Management.
3. Feature Branch Lifecycle.
4. Release Branch Management.
5. Hotfix Workflow.
6. Versioning and Tagging.
7. Release Management.
8. Pull Request and Merge Request Policies.
9. Production Code Review.
10. CI/CD Integration with Git.
11. Deployment and Rollback Workflow.
12. Database Migration Workflow.
13. Emergency Production Fixes.
14. Git Security in Production.
15. Complete Enterprise Git Workflow.