# Phase 47: GitLab CI/CD Practical – Complete Learning Guide

In Phase 46, we learned the fundamentals of GitLab CI/CD:

- Continuous Integration.
- Continuous Delivery.
- Continuous Deployment.
- GitLab CI/CD architecture.
- Pipelines, stages, and jobs.
- GitLab Runners.
- Pipeline triggers.
- CI/CD variables.
- Artifacts and caches.

Now we will implement practical CI/CD pipelines using Node.js, Express.js, and Next.js.

The objective is to understand how professional development teams automate application testing and building using GitLab.

## Topics Covered

1. Creating a complete `.gitlab-ci.yml`.
2. Understanding YAML syntax in depth.
3. Configuring Node.js pipelines.
4. Using Docker images in pipelines.
5. Installing dependencies automatically.
6. Running unit tests.
7. Running integration tests.
8. Building applications.
9. Using `before_script`.
10. Using `after_script`.
11. Using job-level variables.
12. Using global variables.
13. Configuring job rules.
14. Branch-specific pipelines.
15. Merge Request pipelines.
16. Manual jobs.
17. Job dependencies using `needs`.
18. Configuring artifacts.
19. Configuring cache.
20. Debugging failed pipelines.
21. Practical Next.js CI pipeline.
22. Practical Express.js CI pipeline.
23. Interview questions.

---

# 1. Creating a Complete `.gitlab-ci.yml`

Let's start with a practical example.

Suppose you have a Node.js Expense Tracker application.

Your project structure:

```text
expense-tracker/
│
├── src/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   └── services/
│
├── tests/
│
├── package.json
├── package-lock.json
├── .gitignore
└── .gitlab-ci.yml
```

You want GitLab to perform these operations automatically:

1. Install dependencies.
2. Run tests.
3. Build the application.

Create a file named:

```text
.gitlab-ci.yml
```

Add:

```yaml
image: node:22

stages:
  - install
  - test
  - build

install_dependencies:
  stage: install
  script:
    - npm ci

run_tests:
  stage: test
  script:
    - npm test

build_application:
  stage: build
  script:
    - npm run build
```

### Understanding the Configuration

**Global Docker image:**

```yaml
image: node:22
```

This tells GitLab to use the Node.js 22 Docker image for jobs that do not override the image.

The image provides:

- Node.js.
- npm.
- A Linux execution environment.

**Stages:**

```yaml
stages:
  - install
  - test
  - build
```

Defines the execution order.

**First job:**

```yaml
install_dependencies:
  stage: install
  script:
    - npm ci
```

Installs dependencies using the lockfile.

**Second job:**

```yaml
run_tests:
  stage: test
  script:
    - npm test
```

Executes your test script.

**Third job:**

```yaml
build_application:
  stage: build
  script:
    - npm run build
```

Builds the application.

### Execution Flow

```text
             Pipeline
                 |
                 v
          Install Stage
                 |
                 v
         npm ci
                 |
                 v
           Test Stage
                 |
                 v
          npm test
                 |
                 v
           Build Stage
                 |
                 v
         npm run build
                 |
                 v
             SUCCESS
```

**Important:** Each job normally runs in its own execution environment. Files created by one job are not automatically available to another job. We will solve this using artifacts and caches later.

Also, `npm ci` requires a committed `package-lock.json`.

---

# 2. Understanding YAML Syntax in Depth

GitLab CI/CD configuration uses YAML.

YAML stands for **YAML Ain't Markup Language**.

It is a human-readable data serialization format.

Before writing advanced pipelines, you should understand YAML syntax.

## 2.1 Key-Value Pairs

Example:

```yaml
name: Expense Tracker
version: 1.0
environment: production
```

Structure:

```text
key: value
```

## 2.2 Lists

Example:

```yaml
stages:
  - install
  - test
  - build
  - deploy
```

Each item begins with `-`.

## 2.3 Nested Objects

Example:

```yaml
build_job:
  stage: build
  script:
    - npm run build
```

Here:

- `build_job` is the parent key.
- `stage` and `script` are nested under it.
- Commands are listed under `script`.

## 2.4 Strings

Example:

```yaml
variables:
  NODE_ENV: "production"
  APP_NAME: "expense-tracker"
```

Quoting strings can improve clarity, especially for values that YAML might interpret specially.

## 2.5 Boolean Values

```yaml
variables:
  DEBUG_MODE: "false"
```

In CI/CD variables, quoting boolean-looking values is often useful because environment variables are ultimately passed as strings.

## 2.6 Multiline Commands

You can use `|` to define multiline commands.

```yaml
deploy_job:
  script:
    - |
      echo "Starting deployment"
      npm run build
      echo "Deployment preparation completed"
```

### Important YAML Rules

1. Use consistent indentation.
2. Do not use tabs for indentation.
3. Keep nested elements properly aligned.
4. Use `:` after keys.
5. Use `-` for list items.
6. Quote strings when necessary.
7. Avoid duplicate keys.

### Example of Incorrect YAML

```yaml
build_job:
stage: build
script:
- npm run build
```

### Correct YAML

```yaml
build_job:
  stage: build
  script:
    - npm run build
```

---

# 3. Configuring Node.js Pipelines

Now let's create a more realistic Node.js pipeline.

Suppose your project has these npm scripts:

```json
{
  "scripts": {
    "start": "node src/server.js",
    "test": "node --test",
    "lint": "eslint src",
    "build": "node --check src/server.js"
  }
}
```

Your pipeline should:

- Install dependencies.
- Check code quality.
- Run tests.
- Build the application.

### Complete Configuration

```yaml
image: node:22

stages:
  - install
  - quality
  - test
  - build

install_dependencies:
  stage: install
  script:
    - npm ci

lint_application:
  stage: quality
  script:
    - npm run lint

run_tests:
  stage: test
  script:
    - npm test

build_application:
  stage: build
  script:
    - npm run build
```

### Execution

```text
Install
   |
   v
Quality
   |
   v
Test
   |
   v
Build
```

### Why Separate These Stages?

Suppose linting fails.

There is no need to continue with unnecessary work if the pipeline is configured to stop after the failed stage.

Separating stages makes the pipeline easier to understand and debug.

**Important:** This example installs dependencies separately in each job. It is functionally understandable but inefficient. Later in this phase, we will configure caching and artifacts to improve it.

---

# 4. Understanding Docker Images in Pipelines

In Phase 46, we briefly introduced the `image` keyword.

Now let's understand it in more detail.

A Docker image provides the environment in which a job executes when using a compatible Docker-based Runner.

Example:

```yaml
image: node:22
```

This means the job uses the Node.js 22 image.

### Why Do We Need Docker Images?

Different applications require different execution environments.

Examples:

| Application | Docker Image |
|---|---|
| Node.js | `node:22` |
| Python | `python:3.13` |
| PHP | `php:8.4` |
| Java | `eclipse-temurin:21` |
| Alpine Linux | `alpine:3.22` |

These are illustrative image references; use a currently supported image tag appropriate to your project.

### Job-Level Docker Image

You can also specify different images for different jobs.

```yaml
stages:
  - test
  - build

test_node:
  stage: test
  image: node:22
  script:
    - node --version
    - npm test

test_python:
  stage: test
  image: python:3.13
  script:
    - python --version
    - python -m pytest

build_application:
  stage: build
  image: node:22
  script:
    - npm run build
```

Here:

- `test_node` uses Node.js.
- `test_python` uses Python.
- `build_application` uses Node.js.

### Global Image vs Job-Level Image

| Global Image | Job-Level Image |
|---|---|
| Defined outside jobs | Defined inside a job |
| Provides the default image | Overrides the default image for that job |
| Can reduce repetition | Allows different environments |

### Important

The `image` keyword is used with compatible executors, especially Docker and Kubernetes executors.

A Shell executor does not create an isolated Docker environment just because `image:` is specified.

---

# 5. Installing Dependencies Automatically

Most applications depend on external packages.

For example, your Node.js application may require:

```text
express
mongoose
dotenv
jsonwebtoken
bcrypt
```

Normally, you execute:

```bash
npm install
```

But in CI/CD, you should generally use:

```bash
npm ci
```

### What Is `npm ci`?

`npm ci` performs a clean dependency installation based on `package-lock.json`.

It is particularly suitable for automated environments.

### npm install vs npm ci

| `npm install` | `npm ci` |
|---|---|
| Installs dependencies | Installs dependencies |
| Can update package-lock.json | Does not update package-lock.json |
| Can modify dependency resolution | Uses the lockfile's resolved dependency tree |
| Useful during development | Preferred in reproducible CI installation |

### Practical Example

```yaml
install_dependencies:
  stage: install
  image: node:22
  script:
    - npm ci
    - npm list --depth=0
```

### Important

Your repository should contain:

```text
package.json
package-lock.json
```

If the lockfile is missing or inconsistent with `package.json`, `npm ci` will fail.

---

# 6. Running Unit Tests

Unit testing verifies individual functions or components.

Suppose you have this function:

**`src/calculator.js`**

```javascript
function add(a, b) {
    return a + b;
}

module.exports = add;
```

Create a test:

**`tests/calculator.test.js`**

```javascript
const test = require("node:test");
const assert = require("node:assert/strict");

const add = require("../src/calculator");

test("should add two numbers", () => {
    assert.equal(add(10, 20), 30);
});

test("should handle negative numbers", () => {
    assert.equal(add(-10, 5), -5);
});
```

Update `package.json`:

```json
{
  "scripts": {
    "test": "node --test"
  }
}
```

Now configure GitLab:

```yaml
run_unit_tests:
  stage: test
  image: node:22

  script:
    - npm ci
    - npm test
```

### What Happens?

GitLab Runner executes:

```bash
npm ci
npm test
```

If tests pass:

```text
Tests passed
Job succeeded
```

If tests fail:

```text
Tests failed
Job failed
```

### Why Run Tests Automatically?

Without automated testing, developers may accidentally introduce bugs into the shared codebase.

CI/CD catches many such problems before deployment.

---

# 7. Running Integration Tests

Unit tests verify individual components.

Integration tests verify whether multiple components work together correctly.

Suppose your Expense Tracker contains:

```text
Expense Controller
       |
       v
Expense Service
       |
       v
MongoDB Database
```

An integration test might verify that:

1. An API receives a request.
2. The controller processes it.
3. The service executes business logic.
4. The database stores the record.
5. The API returns the expected response.

### Example

Suppose you have an Express API:

```javascript
const express = require("express");

const app = express();

app.use(express.json());

app.get("/health", (req, res) => {
    res.status(200).json({
        status: "OK"
    });
});

module.exports = app;
```

You can test it using a testing library such as Supertest.

Example test:

```javascript
const request = require("supertest");
const test = require("node:test");
const assert = require("node:assert/strict");

const app = require("../src/app");

test("GET /health should return 200", async () => {
    const response = await request(app).get("/health");

    assert.equal(response.status, 200);
    assert.equal(response.body.status, "OK");
});
```

Your `package.json` needs the appropriate dependencies and scripts.

### GitLab Job

```yaml
integration_tests:
  stage: test
  image: node:22

  script:
    - npm ci
    - npm run test:integration
```

### Unit Testing vs Integration Testing

| Unit Testing | Integration Testing |
|---|---|
| Tests individual units | Tests interactions between components |
| Usually smaller scope | Usually broader scope |
| Often faster | Can be slower |
| Frequently uses mocks | May use real or test services |

### Important

If integration tests require MongoDB or another service, that service must be available to the job.

GitLab supports service containers for compatible Runner executors.

We will explore services and databases in a later advanced CI/CD phase.

---

# 8. Building Applications

A build process transforms source code into a deployable or executable form.

For example:

### Next.js

```bash
npm run build
```

### TypeScript

```bash
npx tsc
```

### React with Vite

```bash
npm run build
```

### GitLab Build Job

```yaml
build_application:
  stage: build
  image: node:22

  script:
    - npm ci
    - npm run build
```

### Why Build Applications in CI/CD?

A successful test does not necessarily mean the application can be built.

For example:

- TypeScript compilation errors.
- Missing modules.
- Incorrect imports.
- Build configuration problems.
- Environment-specific issues.

The build job catches these problems.

### Example Pipeline

```yaml
image: node:22

stages:
  - test
  - build

run_tests:
  stage: test
  script:
    - npm ci
    - npm test

build_application:
  stage: build
  script:
    - npm ci
    - npm run build
```

---

# 9. Understanding `before_script`

`before_script` defines commands that run before the main `script`.

It is useful for common preparation tasks.

### Example

```yaml
test_application:
  stage: test

  before_script:
    - echo "Preparing application"
    - node --version
    - npm --version

  script:
    - npm ci
    - npm test
```

### Execution Order

```text
before_script
      |
      v
script
      |
      v
Job Completion
```

### Global `before_script`

You can define it at the top level.

```yaml
before_script:
  - echo "Preparing CI environment"

stages:
  - test
  - build

test_app:
  stage: test
  script:
    - npm test

build_app:
  stage: build
  script:
    - npm run build
```

Here the global `before_script` applies to both jobs unless overridden.

### Job-Level `before_script`

```yaml
test_app:
  stage: test

  before_script:
    - echo "Preparing test environment"

  script:
    - npm test
```

### Important

Job-level configuration can override inherited configuration depending on the configuration mechanism.

For reusable configuration, GitLab also supports YAML anchors, `extends`, and includes. We will study these in later phases.

---

# 10. Understanding `after_script`

`after_script` defines commands that run after the main job script.

It is useful for cleanup and diagnostic operations.

### Example

```yaml
test_application:
  stage: test

  script:
    - npm ci
    - npm test

  after_script:
    - echo "Test job finished"
```

### Execution Order

```text
before_script
      |
      v
script
      |
      v
after_script
```

### Practical Cleanup Example

```yaml
test_application:
  stage: test

  script:
    - npm test

  after_script:
    - echo "Cleaning temporary files"
    - rm -rf temp/
```

### Important Difference

| `before_script` | `script` | `after_script` |
|---|---|---|
| Runs before main commands | Runs main job commands | Runs after main commands |
| Preparation | Main execution | Cleanup and diagnostics |

`after_script` runs in a separate shell context, so do not expect shell variables or working-directory changes from `script` to persist automatically.

Also, a failure in `after_script` does not normally change an otherwise successful job into a failed job.

---

# 11. Understanding Job-Level Variables

Variables can be defined globally or inside individual jobs.

Job-level variables apply to the specific job.

### Example

```yaml
test_development:
  stage: test

  variables:
    NODE_ENV: "development"

  script:
    - echo "$NODE_ENV"
    - npm test
```

Here:

```text
NODE_ENV=development
```

is available inside the job.

### Another Example

```yaml
test_production:
  stage: test

  variables:
    NODE_ENV: "production"

  script:
    - echo "$NODE_ENV"
    - npm test
```

Different jobs can use different configurations.

### Why Use Job-Level Variables?

Suppose your pipeline has:

- Development testing.
- Staging deployment.
- Production deployment.

Each environment may need different configuration values.

Job-level variables help separate those configurations.

---

# 12. Understanding Global Variables

Global variables are defined outside individual jobs.

They are available to jobs unless overridden.

### Example

```yaml
variables:
  NODE_ENV: "test"
  APP_NAME: "expense-tracker"

stages:
  - test
  - build

test_app:
  stage: test
  script:
    - echo "$NODE_ENV"
    - echo "$APP_NAME"
    - npm test

build_app:
  stage: build
  script:
    - echo "$APP_NAME"
    - npm run build
```

### Global vs Job-Level Variables

| Global Variables | Job-Level Variables |
|---|---|
| Defined at the top level | Defined inside a job |
| Available to jobs by default | Available to the specific job |
| Useful for shared configuration | Useful for job-specific configuration |

### Variable Override

A job-level variable can override a global variable with the same name.

Example:

```yaml
variables:
  NODE_ENV: "test"

test_job:
  stage: test

  variables:
    NODE_ENV: "development"

  script:
    - echo "$NODE_ENV"
```

Expected output:

```text
development
```

### Important

GitLab has multiple variable sources and precedence rules, including project, Group, instance, pipeline, job, and predefined variables.

When the same variable is defined in multiple places, the effective value depends on GitLab's variable precedence rules.

Avoid relying on accidental overrides.

---

# 13. Understanding Job Rules

The `rules` keyword determines whether a job is included in a pipeline and can also control job behavior.

It is one of the most important concepts in GitLab CI/CD.

### Example

```yaml
test_main:
  stage: test

  script:
    - npm test

  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
```

This job is included when the branch condition matches.

### Understanding `CI_COMMIT_BRANCH`

GitLab provides this predefined variable.

Example:

```text
CI_COMMIT_BRANCH=main
```

When the pipeline is for the main branch, the condition becomes true.

### Multiple Rules

```yaml
test_app:
  stage: test

  script:
    - npm test

  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
    - if: '$CI_COMMIT_BRANCH == "development"'
```

The job is included if either matching rule applies.

### Using `when`

```yaml
deploy_production:
  stage: deploy

  script:
    - echo "Deploying production"

  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual
```

This configures a manual deployment job for matching main-branch pipelines.

### Rules vs Only/Except

Older GitLab configurations often use:

```yaml
only:
  - main
```

or:

```yaml
except:
  - development
```

Modern configurations generally prefer `rules` because they provide more flexibility.

---

# 14. Understanding Branch-Specific Pipelines

Different branches can represent different development environments or workflows.

Example:

```text
main
development
feature/login
feature/expense
bugfix/calculation
```

You may want different jobs to run for different branches.

### Example

```yaml
stages:
  - test
  - deploy

test_all_branches:
  stage: test

  script:
    - npm test

deploy_production:
  stage: deploy

  script:
    - echo "Deploying production"

  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'

deploy_development:
  stage: deploy

  script:
    - echo "Deploying development"

  rules:
    - if: '$CI_COMMIT_BRANCH == "development"'
```

### Execution

| Branch | Test | Production Deploy | Development Deploy |
|---|---|---|---|
| main | Yes | Yes | No |
| development | Yes | No | Yes |
| feature/login | Yes | No | No |
| bugfix/calculation | Yes | No | No |

### Why Is This Useful?

- Protects production deployments.
- Supports multiple environments.
- Separates feature development.
- Automates environment-specific workflows.

---

# 15. Understanding Merge Request Pipelines

A Merge Request pipeline runs when code is proposed for integration.

For example:

```text
feature/expense-filtering
          |
          v
     Merge Request
          |
          v
       GitLab CI
          |
          v
     Run Automated Tests
          |
          v
     Build Application
          |
          v
      Review Results
          |
          v
        Merge Code
```

### Example Configuration

```yaml
stages:
  - test
  - build

test_merge_request:
  stage: test

  script:
    - npm ci
    - npm test

  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'

build_merge_request:
  stage: build

  script:
    - npm ci
    - npm run build

  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
```

### Understanding `CI_PIPELINE_SOURCE`

This variable indicates how the pipeline was created.

For a Merge Request pipeline:

```text
CI_PIPELINE_SOURCE=merge_request_event
```

### Why Are MR Pipelines Important?

They allow teams to validate code before merging it into the target branch.

For example, if tests fail, reviewers can ask the developer to fix the issue.

### Important: Merge Request Pipelines vs Branch Pipelines

A push to a feature branch can create a branch pipeline.

A Merge Request event can create a Merge Request pipeline.

These are distinct pipeline types, although configuration can be written to avoid duplicate execution.

For more advanced workflows, GitLab also supports merged results pipelines and merge trains, depending on project configuration and subscription.

---

# 16. Understanding Manual Jobs

Some tasks should not run automatically.

For example:

- Production deployment.
- Database migration.
- Publishing a release.
- Running an expensive maintenance operation.

GitLab provides manual jobs.

### Example

```yaml
deploy_production:
  stage: deploy

  script:
    - echo "Deploying production"

  when: manual
```

GitLab displays a manual action for the job.

An authorized user can start it.

### Practical Example

```yaml
stages:
  - test
  - build
  - deploy

test_app:
  stage: test
  script:
    - npm test

build_app:
  stage: build
  script:
    - npm run build

deploy_production:
  stage: deploy
  script:
    - echo "Production deployment started"
  when: manual
```

### Workflow

```text
Test
 |
 v
Build
 |
 v
Manual Approval/Action
 |
 v
Production Deployment
```

### Important

A manual job is not necessarily the same as a deployment approval.

GitLab also supports protected environments and deployment approvals in supported configurations.

A manual job can be started by a user who has the required permission.

---

# 17. Understanding Job Dependencies Using `needs`

We introduced `needs` in Phase 46.

Now let's understand it practically.

By default, GitLab uses stage ordering.

Suppose:

```yaml
stages:
  - build
  - test
  - deploy
```

The test stage normally waits for all required jobs in the build stage to finish.

But sometimes a job needs only one specific earlier job.

### Example Without `needs`

```yaml
stages:
  - build
  - test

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
  script:
    - echo "Testing frontend"
```

The test stage waits for both build jobs to finish.

### Example With `needs`

```yaml
stages:
  - build
  - test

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
```

Now `test_frontend` depends on `build_frontend`.

It can start as soon as that dependency completes, even if `build_backend` is still running.

### Visualization

```text
            BUILD
           /     \
          v       v
      Frontend  Backend
          |
          v
     Test Frontend
```

### Multiple Dependencies

```yaml
deploy_application:
  stage: deploy

  needs:
    - build_frontend
    - build_backend

  script:
    - echo "Deploying application"
```

The deployment job waits for both dependencies.

### Important

When using `needs`, consider artifact behavior.

A job using `needs` normally downloads artifacts only from the jobs specified in its `needs` configuration when artifact downloading is enabled.

You can control this using the `artifacts` option within `needs`.

---

# 18. Configuring Artifacts

Artifacts preserve output generated by jobs.

Suppose your application generates a build directory:

```text
dist/
```

You want GitLab to store it after the build job finishes.

### Example

```yaml
build_application:
  stage: build

  script:
    - npm ci
    - npm run build

  artifacts:
    paths:
      - dist/
```

GitLab stores the `dist/` directory as an artifact if it exists.

### Artifact Expiration

You can configure artifact retention.

```yaml
build_application:
  stage: build

  script:
    - npm run build

  artifacts:
    paths:
      - dist/

    expire_in: 1 week
```

The artifact expires after the configured period, subject to GitLab retention behavior and settings.

### Artifact Name

```yaml
build_application:
  stage: build

  script:
    - npm run build

  artifacts:
    name: "expense-tracker-build"
    paths:
      - dist/
```

### When Are Artifacts Useful?

- Sharing build output.
- Downloading compiled applications.
- Preserving test reports.
- Passing generated files to deployment jobs.

### Important

Artifacts are job outputs, not permanent backups.

Use a proper package registry or storage system when long-term versioned storage is required.

---

# 19. Configuring Cache

Cache improves pipeline speed by reusing files.

Suppose every job downloads npm packages again.

This wastes time.

Instead, cache npm's package download data.

### Example

```yaml
image: node:22

cache:
  key:
    files:
      - package-lock.json

  paths:
    - .npm/

install_dependencies:
  stage: install

  script:
    - npm ci --cache .npm --prefer-offline
```

### How Does It Work?

1. GitLab checks for an existing cache with the specified key.
2. If available, the job can reuse cached files.
3. npm installs dependencies using the cache.
4. GitLab can save the updated cache.

### Cache Key

```yaml
key:
  files:
    - package-lock.json
```

The cache key is based on the lockfile contents.

When dependency definitions change, the cache key changes.

### Cache vs Artifacts

| Cache | Artifacts |
|---|---|
| Improves speed | Preserves outputs |
| Reusable dependency data | Build and test results |
| May be reused across pipelines | Usually associated with specific jobs/pipelines |
| Not guaranteed as a permanent store | Has configured retention |

### Important

A cache is an optimization, not a correctness requirement.

Your pipeline should still work when the cache is empty or unavailable.

---

# 20. Debugging Failed Pipelines

Pipeline debugging is an essential developer skill.

Suppose your pipeline fails.

You need to identify:

1. Which job failed?
2. Which command failed?
3. What error occurred?
4. What caused the error?
5. How can it be fixed?

### Example Error

```text
$ npm ci

npm error code EUSAGE

npm ci can only install packages when your package.json
and package-lock.json are in sync.

ERROR: Job failed
```

### Possible Cause

Your `package.json` and `package-lock.json` are inconsistent.

### Solution

Run locally:

```bash
npm install
```

Then commit the updated lockfile:

```bash
git add package.json package-lock.json

git commit -m "fix: synchronize package lock"

git push
```

GitLab creates another pipeline.

### Example: Test Failure

```text
$ npm test

AssertionError:
Expected: 300
Actual: 200

ERROR: Job failed
```

Possible cause:

Your application logic is incorrect or the test expectation is wrong.

Inspect the code and fix the issue.

### Debugging Checklist

| Problem | What to Check |
|---|---|
| Pipeline not starting | Rules, workflow configuration, event |
| Job Pending | Runner availability and tags |
| npm install failure | Lockfile and package configuration |
| Test failure | Test output and application logic |
| Build failure | Build scripts and environment |
| Missing file | Artifact paths and working directory |
| Variable missing | Variable scope and configuration |
| Permission denied | Runner permissions and credentials |
| YAML error | Indentation and syntax |

### Useful Debugging Commands

Inside a job, you can run:

```yaml
debug_environment:
  stage: test

  script:
    - node --version
    - npm --version
    - pwd
    - ls -la
    - printenv
```

**Security warning:** Avoid printing all environment variables in real pipelines because they may contain secrets.

Prefer inspecting only non-sensitive values:

```yaml
script:
  - echo "Node environment: $NODE_ENV"
  - node --version
```

### GitLab Pipeline Editor

You can validate your CI/CD configuration using GitLab's Pipeline Editor and CI Lint functionality.

This helps identify YAML and configuration problems before executing a pipeline.

---

# 21. Practical Project: Next.js CI Pipeline

Now let's create a realistic pipeline for a Next.js application.

Suppose your project contains:

```text
next-expense-tracker/
│
├── app/
├── components/
├── public/
│
├── package.json
├── package-lock.json
│
└── .gitlab-ci.yml
```

### Step 1: Check `package.json`

Example:

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint ."
  }
}
```

The exact scripts depend on your Next.js version and project configuration.

### Step 2: Create `.gitlab-ci.yml`

```yaml
image: node:22

stages:
  - install
  - quality
  - build

variables:
  NODE_ENV: "test"

cache:
  key:
    files:
      - package-lock.json

  paths:
    - .npm/

install_dependencies:
  stage: install

  script:
    - npm ci --cache .npm --prefer-offline

check_code:
  stage: quality

  script:
    - npm ci --cache .npm --prefer-offline
    - npm run lint

build_nextjs:
  stage: build

  script:
    - npm ci --cache .npm --prefer-offline
    - npm run build

  artifacts:
    paths:
      - .next/
    expire_in: 1 week
```

### Step 3: Push to GitLab

```bash
git add .

git commit -m "ci: add Next.js pipeline"

git push origin main
```

### Step 4: Check Pipeline

Navigate to:

```text
Build → Pipelines
```

Expected execution:

```text
Install
   |
   v
Quality
   |
   v
Build
```

### Important Next.js Considerations

- Some Next.js versions use ESLint differently, so verify the lint script.
- Production builds may require environment variables.
- Some applications require a database or external service during build.
- Do not put private environment variables directly into YAML.
- The `.next/` directory is a build output, but a production deployment may need additional files or a standalone output configuration.

This pipeline validates and builds the application. It does not deploy it.

---

# 22. Practical Project: Express.js CI Pipeline

Now let's build a pipeline for an Express.js backend.

### Project Structure

```text
expense-api/
│
├── src/
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   └── app.js
│
├── tests/
│
├── package.json
├── package-lock.json
│
└── .gitlab-ci.yml
```

### Step 1: Configure `package.json`

Example:

```json
{
  "scripts": {
    "start": "node src/server.js",
    "test": "node --test",
    "lint": "eslint src",
    "build": "node --check src/server.js"
  }
}
```

### Step 2: Create `.gitlab-ci.yml`

```yaml
image: node:22

stages:
  - quality
  - test
  - build

variables:
  NODE_ENV: "test"

cache:
  key:
    files:
      - package-lock.json

  paths:
    - .npm/

lint_application:
  stage: quality

  script:
    - npm ci --cache .npm --prefer-offline
    - npm run lint

unit_tests:
  stage: test

  script:
    - npm ci --cache .npm --prefer-offline
    - npm test

build_application:
  stage: build

  script:
    - npm ci --cache .npm --prefer-offline
    - npm run build
```

### Step 3: Push to GitLab

```bash
git add .

git commit -m "ci: add Express pipeline"

git push origin main
```

### Expected Workflow

```text
           Express.js CI Pipeline

                  Quality
                     |
                     v
                   Lint
                     |
                     v
                    Test
                     |
                     v
                  Unit Tests
                     |
                     v
                   Build
                     |
                     v
                Build Check
                     |
                     v
                  SUCCESS
```

### What Have We Achieved?

Your Express.js application is now automatically checked whenever a matching pipeline runs.

The pipeline can detect:

- Linting problems.
- Unit test failures.
- Basic build or syntax problems.

It does not yet deploy the backend.

---

# 23. Advanced Practical Exercise

Try implementing the following pipeline independently.

### Objective

Create a CI pipeline for your Expense Tracker application with these requirements:

**Stages:**

```text
quality
test
build
```

**Jobs:**

```text
lint_application
unit_tests
integration_tests
build_application
```

**Requirements:**

1. Use Node.js 22.
2. Use `npm ci`.
3. Cache npm download data.
4. Run ESLint.
5. Run unit tests.
6. Run integration tests.
7. Build the application.
8. Store build output as an artifact.
9. Run tests on feature branches and main.
10. Create a separate manual production deployment job for the main branch.

### Suggested Pipeline Structure

```text
             Pipeline
                 |
                 v
             Quality
                 |
                 v
                Lint
                 |
                 v
               Tests
              /     \
             v       v
           Unit   Integration
              \     /
               v   v
               Build
                 |
                 v
              Artifact
                 |
                 v
          Manual Deployment
```

Think about which jobs can run in parallel and which need dependencies.

---

# 24. GitLab CI/CD Best Practices

| Practice | Explanation |
|---|---|
| Use `npm ci` | Reproducible dependency installation |
| Cache package data | Reduce installation time |
| Separate jobs | Improve pipeline readability |
| Use meaningful job names | Make logs easier to understand |
| Run tests before deployment | Prevent defective releases |
| Use branch-specific rules | Control pipeline execution |
| Use MR pipelines | Validate proposed changes |
| Use artifacts | Preserve build outputs |
| Use manual deployment jobs | Control production releases |
| Secure variables | Protect credentials |
| Avoid unnecessary jobs | Reduce pipeline execution time |
| Validate YAML | Prevent configuration errors |
| Monitor failures | Identify problems early |
| Use supported image versions | Maintain predictable environments |

---

# 25. Interview Questions and Answers

### Q1. What is `.gitlab-ci.yml`?

It is the YAML configuration file used to define GitLab CI/CD pipelines.

### Q2. What is the purpose of the `image` keyword?

It defines the container image used by a job when running with a compatible container-based executor.

### Q3. What is the difference between global and job-level images?

A global image provides the default for jobs, while a job-level image overrides it for an individual job.

### Q4. What is the difference between `npm install` and `npm ci`?

`npm install` installs dependencies and may update the lockfile, while `npm ci` performs a clean installation based on the existing lockfile.

### Q5. Why is `npm ci` preferred in CI/CD?

It provides more reproducible dependency installations and is designed for automated environments.

### Q6. What is unit testing?

Unit testing verifies individual functions or components.

### Q7. What is integration testing?

Integration testing verifies whether multiple components work correctly together.

### Q8. What is the purpose of a build job?

It checks whether the application can be compiled or prepared for execution and deployment.

### Q9. What is `before_script`?

It defines commands that run before the main job script.

### Q10. What is `after_script`?

It defines commands that run after the main job script, commonly for cleanup and diagnostics.

### Q11. What is the difference between `before_script` and `after_script`?

`before_script` executes before the main commands, while `after_script` executes afterward.

### Q12. What are global variables?

Variables defined at the top level of `.gitlab-ci.yml` and made available to jobs by default.

### Q13. What are job-level variables?

Variables defined inside an individual job and available to that job.

### Q14. What happens when a job-level variable has the same name as a global variable?

The job-level variable overrides the global variable for that job.

### Q15. What is the purpose of `rules`?

It controls whether a job is included in a pipeline and can configure its behavior.

### Q16. What is `CI_COMMIT_BRANCH`?

It is a predefined GitLab variable containing the branch name for applicable branch pipelines.

### Q17. What is `CI_PIPELINE_SOURCE`?

It identifies the event or source that created the pipeline.

### Q18. What is a Merge Request pipeline?

A pipeline associated with a Merge Request that validates proposed code changes.

### Q19. What is a manual job?

A job that waits for a user to start it manually.

### Q20. How do you create a manual job?

Use:

```yaml
when: manual
```

### Q21. What is the purpose of `needs`?

It defines dependencies between jobs and enables DAG-style execution.

### Q22. What are artifacts?

Artifacts are files generated by jobs and stored by GitLab.

### Q23. What is the purpose of `expire_in`?

It configures how long artifacts are retained.

### Q24. What is the purpose of cache?

Cache improves pipeline performance by reusing files between jobs or pipeline runs.

### Q25. What is the difference between cache and artifacts?

Cache is primarily for performance optimization, while artifacts preserve job outputs.

### Q26. How do you debug a failed pipeline?

Inspect the failed job, read its logs, identify the failed command, and fix the underlying issue.

### Q27. Can jobs execute in parallel?

Yes. Jobs in the same stage can run in parallel when compatible Runners are available.

### Q28. What is the difference between a branch pipeline and a Merge Request pipeline?

A branch pipeline is associated with a branch push or related branch event, while a Merge Request pipeline is associated with a Merge Request event.

### Q29. Why should secrets not be stored directly in `.gitlab-ci.yml`?

Because the file is committed to the repository and may expose sensitive credentials to unauthorized users.

### Q30. How can you create a production deployment that requires manual execution?

Create a deployment job and configure:

```yaml
when: manual
```

Also configure appropriate environment protections and permissions where required.

---

# 26. Knowledge Check

Try answering these questions without referring to the notes.

1. What is `.gitlab-ci.yml`?
2. What is YAML?
3. What is the purpose of the `image` keyword?
4. What is the difference between global and job-level images?
5. Why is `npm ci` preferred in CI/CD?
6. What is unit testing?
7. What is integration testing?
8. What is the difference between unit and integration testing?
9. Why do we need a build job?
10. What is `before_script`?
11. What is `after_script`?
12. Explain the execution order of `before_script`, `script`, and `after_script`.
13. What are global variables?
14. What are job-level variables?
15. What happens when a job-level variable overrides a global variable?
16. What is the purpose of `rules`?
17. How can you run a job only on the main branch?
18. What is `CI_COMMIT_BRANCH`?
19. What is `CI_PIPELINE_SOURCE`?
20. What is a Merge Request pipeline?
21. What is a manual job?
22. What is the purpose of `needs`?
23. What are artifacts?
24. What is `expire_in`?
25. What is cache?
26. Explain the difference between cache and artifacts.
27. How do you debug a failed pipeline?
28. How can you restrict production deployment?
29. How would you configure a Next.js CI pipeline?
30. How would you configure an Express.js CI pipeline?

---

# 27. Final Revision

| Topic | Key Point |
|---|---|
| `.gitlab-ci.yml` | Defines pipeline configuration |
| YAML | Human-readable configuration format |
| `image` | Defines container image |
| `npm ci` | Clean dependency installation |
| Unit Testing | Tests individual components |
| Integration Testing | Tests component interactions |
| Build | Prepares application |
| `before_script` | Runs before main script |
| `script` | Main job commands |
| `after_script` | Runs after main script |
| Global Variables | Shared pipeline configuration |
| Job-Level Variables | Job-specific configuration |
| `rules` | Controls job inclusion and behavior |
| `CI_COMMIT_BRANCH` | Branch name in applicable branch pipelines |
| `CI_PIPELINE_SOURCE` | Pipeline creation source |
| Branch Pipeline | Pipeline associated with branch activity |
| MR Pipeline | Pipeline associated with Merge Requests |
| Manual Job | Requires user action to start |
| `needs` | Defines job dependencies |
| Artifacts | Preserves job outputs |
| `expire_in` | Configures artifact retention |
| Cache | Reuses files to improve performance |

---

# Phase 47 Completed

You now understand how to create practical GitLab CI/CD pipelines for Node.js, Express.js, and Next.js applications.

You have also learned:

- YAML configuration.
- Docker images.
- Dependency installation.
- Automated testing.
- Application builds.
- `before_script` and `after_script`.
- Global and job-level variables.
- Job rules.
- Branch-specific pipelines.
- Merge Request pipelines.
- Manual jobs.
- Job dependencies.
- Artifacts.
- Caching.
- Pipeline debugging.

## Next Phase: Phase 48 – GitLab Advanced CI/CD

In the next phase, we will explore advanced GitLab CI/CD concepts.

Topics:

1. Advanced pipeline architecture.
2. DAG pipelines.
3. `needs` in depth.
4. Parent-child pipelines.
5. Multi-project pipelines.
6. Downstream pipelines.
7. Pipeline triggers.
8. Dynamic child pipelines.
9. Reusable pipeline configuration.
10. YAML anchors.
11. `extends`.
12. `include`.
13. Hidden jobs.
14. Parallel jobs.
15. Matrix builds.
16. Conditional execution.
17. Advanced `rules`.
18. Environments.
19. Deployment strategies.
20. Review Apps.
21. Resource groups.
22. Interruptible jobs.
23. Retry and timeout.
24. Advanced artifact management.
25. Advanced caching.
26. Pipeline optimization.
27. Real-world enterprise CI/CD architecture.
28. Interview questions.

**Next: Phase 48 – GitLab Advanced CI/CD.**