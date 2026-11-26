# Phase 46: GitLab CI/CD Introduction – Complete Learning Guide

In Phase 45, we learned GitLab Issues and Boards, including task management, labels, milestones, Kanban, Scrum, and team workflows.

Now we will learn **GitLab CI/CD**, one of the most important concepts in modern software development and DevOps.

GitLab CI/CD helps developers automatically build, test, and deploy applications whenever code changes are pushed to a GitLab repository.

Let's understand it step by step.

## Topics Covered

1. What is CI/CD?
2. Continuous Integration.
3. Continuous Delivery.
4. Continuous Deployment.
5. GitLab CI/CD architecture.
6. Understanding `.gitlab-ci.yml`.
7. Understanding pipelines.
8. Understanding stages.
9. Understanding jobs.
10. Understanding scripts.
11. Understanding GitLab Runners.
12. GitLab-hosted vs self-managed Runners.
13. Pipeline execution flow.
14. Pipeline triggers.
15. Pipeline stages and dependencies.
16. Pipeline status.
17. Job status.
18. Pipeline visualization.
19. CI/CD variables introduction.
20. Artifacts and caches introduction.
21. Real-world Node.js CI/CD example.
22. Interview questions.

---

# 1. What Is CI/CD?

CI/CD stands for:

- CI = Continuous Integration
- CD = Continuous Delivery or Continuous Deployment

CI/CD is a software development practice that automates the process of integrating, building, testing, and delivering software.

### Without CI/CD

Suppose you are developing an Expense Tracker application using:

- Next.js
- Node.js
- Express
- MongoDB

Whenever you make changes, you manually perform several operations.

```text
Developer Writes Code
        |
        v
Developer Commits Code
        |
        v
Developer Pushes Code
        |
        v
Manually Install Dependencies
        |
        v
Manually Run Tests
        |
        v
Manually Build Application
        |
        v
Manually Deploy Application
```

This process can be time-consuming and error-prone.

### With CI/CD

The process becomes automated.

```text
Developer Writes Code
        |
        v
Developer Commits Code
        |
        v
Developer Pushes Code
        |
        v
GitLab Detects Changes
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
Deploy Application
```

The important difference is that GitLab automatically executes the configured workflow.

### Why Is CI/CD Important?

1. Reduces manual work.
2. Detects bugs early.
3. Improves software quality.
4. Automates testing.
5. Makes deployments consistent.
6. Reduces human errors.
7. Speeds up software delivery.
8. Improves team collaboration.

---

# 2. Understanding Continuous Integration (CI)

**Continuous Integration is the practice of frequently integrating code changes into a shared repository and automatically validating those changes.**

Suppose you have three developers working on an Expense Tracker.

```text
Developer A → Authentication
Developer B → Expense API
Developer C → Dashboard
```

Each developer works on a separate feature branch.

They regularly push their changes to GitLab.

Whenever code is pushed or a Merge Request is created, GitLab can automatically:

- Install dependencies.
- Run linting.
- Execute unit tests.
- Execute integration tests.
- Build the application.

### CI Workflow

```text
Developer A ──┐
              |
Developer B ──┼──> GitLab Repository
              |          |
Developer C ──┘          v
                   CI Pipeline
                        |
                        v
                  Install Packages
                        |
                        v
                    Run Tests
                        |
                        v
                   Build Project
                        |
                        v
                   Show Results
```

### Example

Suppose Developer A accidentally introduces this bug:

```javascript
function calculateTotal(expenses) {
    return expenses.map(expense => expense.amount);
}
```

The function returns an array instead of the expected total.

A test might detect the problem:

```javascript
import { test } from "node:test";
import assert from "node:assert/strict";

function calculateTotal(expenses) {
    return expenses.map(expense => expense.amount);
}

test("should calculate total expenses", () => {
    const expenses = [
        { amount: 100 },
        { amount: 200 }
    ];

    assert.equal(calculateTotal(expenses), 300);
});
```

The test fails because the function returns:

```text
[100, 200]
```

Instead of:

```text
300
```

GitLab reports the failed job.

The developer can fix the issue before merging the code.

### Benefits of Continuous Integration

| Benefit | Explanation |
|---|---|
| Early bug detection | Finds problems soon after code changes |
| Automated testing | Runs tests without manual intervention |
| Faster feedback | Developers quickly know whether changes work |
| Better collaboration | Helps integrate work from multiple developers |
| Improved quality | Prevents many defective changes from progressing |

### Important

Continuous Integration does not simply mean pushing code frequently.

It also involves automatically validating integrated code through processes such as testing and building.

---

# 3. Understanding Continuous Delivery

**Continuous Delivery is the practice of automatically preparing software for release so that it can be deployed to production whenever the organization chooses.**

In Continuous Delivery, the application passes through an automated pipeline.

However, production deployment may require manual approval.

### Example

Suppose your Expense Tracker application follows this workflow:

```text
Code Push
    |
    v
Build Application
    |
    v
Run Tests
    |
    v
Deploy to Staging
    |
    v
Manual Approval
    |
    v
Deploy to Production
```

Everything before production deployment can be automated.

A developer or authorized team member approves the production release.

### Real-World Example

Suppose you deploy your Next.js application to a staging environment.

The QA team tests:

- Login.
- Registration.
- Expense creation.
- Expense deletion.
- Dashboard calculations.
- Reports.

After successful testing, the team approves production deployment.

### Benefits

- Reliable releases.
- Automated testing.
- Controlled production deployments.
- Reduced deployment risks.
- Better release management.

### Important

Continuous Delivery means the software is always kept in a deployable state.

It does not necessarily mean every successful change is automatically deployed to production.

---

# 4. Understanding Continuous Deployment

**Continuous Deployment is the practice of automatically deploying every qualifying change to production after it successfully passes the required pipeline checks.**

Unlike Continuous Delivery, it does not require a manual production approval for every deployment.

### Example

```text
Developer Pushes Code
         |
         v
    GitLab Pipeline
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
    Deploy to Staging
         |
         v
   Automated Validation
         |
         v
 Deploy to Production
```

If all required checks pass, deployment happens automatically.

### Example Scenario

Suppose you fix a small bug in your Expense Tracker.

You push the code to the main branch.

GitLab automatically:

1. Installs dependencies.
2. Runs tests.
3. Builds the application.
4. Deploys it to production.

No one needs to manually click a deployment approval button.

### Continuous Delivery vs Continuous Deployment

| Continuous Delivery | Continuous Deployment |
|---|---|
| Automatically prepares software for release | Automatically deploys qualifying changes |
| Production deployment may require manual approval | Production deployment happens automatically |
| Human approval can be part of the workflow | No routine manual approval is required |
| Provides controlled release decisions | Provides frequent automated releases |

### CI/CD Comparison

| Concept | Main Purpose |
|---|---|
| Continuous Integration | Automatically integrate and validate code changes |
| Continuous Delivery | Keep software ready for release |
| Continuous Deployment | Automatically deploy qualifying changes to production |

**Remember:**

CI = Integrate and validate.

Continuous Delivery = Keep ready to deploy.

Continuous Deployment = Automatically deploy.

---

# 5. Understanding GitLab CI/CD Architecture

Now let's understand how GitLab CI/CD actually works.

GitLab CI/CD consists of several important components.

The main components are:

1. GitLab Repository.
2. `.gitlab-ci.yml`.
3. Pipeline.
4. Stages.
5. Jobs.
6. GitLab Runner.
7. Artifacts.
8. Cache.
9. CI/CD Variables.

Let's understand each one.

### Architecture Overview

```text
             Developer
                 |
                 v
          GitLab Repository
                 |
                 v
           .gitlab-ci.yml
                 |
                 v
             Pipeline
                 |
        +--------+--------+
        |        |        |
        v        v        v
      Build    Test    Deploy
        |        |        |
        +--------+--------+
                 |
                 v
          GitLab Runner
                 |
                 v
         Execute Commands
                 |
                 v
           Pipeline Result
```

### 5.1 GitLab Repository

Your project repository contains application code and the CI/CD configuration file.

Example:

```text
expense-tracker/
│
├── src/
├── public/
├── package.json
├── package-lock.json
├── .gitignore
└── .gitlab-ci.yml
```

### 5.2 `.gitlab-ci.yml`

This is the configuration file used to define GitLab CI/CD pipelines.

It tells GitLab:

- Which jobs should execute.
- Which stages should run.
- Which commands should execute.
- Which dependencies are required.
- Which artifacts should be stored.
- When jobs should run.

Example:

```yaml
stages:
  - build
  - test

build_app:
  stage: build
  script:
    - npm ci
    - npm run build

test_app:
  stage: test
  script:
    - npm test
```

### 5.3 Pipeline

A pipeline is the complete automated workflow triggered by an event.

For example:

```text
Pipeline #125

Build Stage
    |
    v
Test Stage
    |
    v
Deploy Stage
```

### 5.4 Stages

Stages define the major phases of a pipeline.

Example:

```text
build
test
deploy
```

### 5.5 Jobs

A job is an individual unit of work inside a pipeline.

Example:

```yaml
build_app:
  stage: build
  script:
    - npm run build
```

Here:

- `build_app` is the job name.
- `stage: build` defines its stage.
- `script` contains the commands to execute.

### 5.6 GitLab Runner

A Runner is an agent that executes CI/CD jobs.

GitLab coordinates pipelines, but a Runner performs the actual job execution.

We will explore Runners in detail later.

### 5.7 Artifacts

Artifacts are files produced by jobs that GitLab can store and make available to later jobs or users.

Example:

```text
dist/
build/
test-results.xml
coverage/
```

### 5.8 Cache

A cache stores reusable files between jobs or pipeline runs to improve performance.

Example:

```text
node_modules/
```

In practice, Node.js pipelines commonly cache package-manager download data rather than blindly caching `node_modules`.

### 5.9 CI/CD Variables

Variables store configuration values used by pipelines.

Example:

```text
DATABASE_URL
NODE_ENV
API_URL
DEPLOY_TOKEN
```

Sensitive values should be stored as protected/masked or hidden CI/CD variables where appropriate, rather than directly in the YAML file.

---

# 6. Understanding `.gitlab-ci.yml`

This is one of the most important files in GitLab CI/CD.

GitLab looks for a file named:

```text
.gitlab-ci.yml
```

in the root of your repository by default.

It defines the pipeline configuration.

### Example Project Structure

```text
expense-tracker/
│
├── src/
│   ├── controllers/
│   ├── models/
│   └── routes/
│
├── tests/
│
├── package.json
├── package-lock.json
│
└── .gitlab-ci.yml
```

### Basic `.gitlab-ci.yml`

```yaml
stages:
  - build
  - test

build_job:
  stage: build
  script:
    - npm ci
    - npm run build

test_job:
  stage: test
  script:
    - npm test
```

Let's understand every part.

### 6.1 `stages`

```yaml
stages:
  - build
  - test
```

This defines the stages in the pipeline.

The order matters.

Here:

1. Build runs first.
2. Test runs after Build succeeds.

### 6.2 Job Name

```yaml
build_job:
```

This defines a job named `build_job`.

You can choose meaningful job names.

Examples:

```yaml
install_dependencies:
run_unit_tests:
build_application:
deploy_production:
```

### 6.3 `stage`

```yaml
stage: build
```

This associates the job with a stage.

### 6.4 `script`

```yaml
script:
  - npm ci
  - npm run build
```

This defines the shell commands that the Runner executes.

Commands run sequentially within a job.

If a command fails, the job normally fails and subsequent commands in that script are not executed.

### 6.5 YAML Indentation

YAML uses indentation to define structure.

Correct:

```yaml
build_job:
  stage: build
  script:
    - npm ci
    - npm run build
```

Incorrect:

```yaml
build_job:
stage: build
script:
- npm ci
```

Always maintain proper indentation.

---

# 7. Understanding Pipelines

A pipeline is a collection of jobs organized into stages.

It represents the complete execution of your CI/CD workflow.

### Example

Suppose you define:

```yaml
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

The pipeline looks like this:

```text
              Pipeline
                  |
                  v
           Install Stage
                  |
                  v
           Test Stage
                  |
                  v
           Build Stage
                  |
                  v
              Success
```

### Pipeline Execution Rules

By default:

1. Jobs belonging to the same stage can execute in parallel.
2. The next stage waits for the previous stage to complete successfully.
3. If a required job fails, later stages are normally skipped.
4. Jobs can have additional execution conditions.
5. Dependencies and DAG-style execution can modify the default stage-based flow.

### Example: Multiple Jobs in One Stage

```yaml
stages:
  - test
  - build

unit_tests:
  stage: test
  script:
    - npm run test:unit

integration_tests:
  stage: test
  script:
    - npm run test:integration

build_app:
  stage: build
  script:
    - npm run build
```

Execution:

```text
             Test Stage
            /          \
           v            v
      Unit Tests   Integration Tests
           \            /
            \          /
             v        v
              Build
```

The two test jobs can execute simultaneously if suitable Runners are available.

The build stage waits for both required test jobs to finish successfully.

---

# 8. Understanding Stages

A stage represents a major phase of the pipeline.

Examples:

```text
install
build
test
security
deploy
```

### Example Pipeline Stages

```yaml
stages:
  - install
  - build
  - test
  - deploy
```

### Stage Execution

```text
+----------------------+
|     Install Stage    |
+----------------------+
           |
           v
+----------------------+
|      Build Stage     |
+----------------------+
           |
           v
+----------------------+
|       Test Stage     |
+----------------------+
           |
           v
+----------------------+
|      Deploy Stage    |
+----------------------+
```

### Important Stage Rules

- Stages execute in the order declared in the `stages` keyword.
- Jobs in the same stage can run in parallel.
- A later stage normally waits for earlier stages to complete successfully.
- Jobs can be excluded or allowed to fail under specific configuration rules.
- Jobs using `needs` can start earlier when their required dependencies are complete.

### Example

```yaml
stages:
  - test
  - build
  - deploy

test_job:
  stage: test
  script:
    - npm test

build_job:
  stage: build
  script:
    - npm run build

deploy_job:
  stage: deploy
  script:
    - echo "Deploying application"
```

Here, testing happens before building, and deployment happens after building.

---

# 9. Understanding Jobs

A job is an individual task that GitLab Runner executes.

For example:

- Install dependencies.
- Run unit tests.
- Build frontend.
- Build backend.
- Run security checks.
- Deploy application.

### Example

```yaml
run_tests:
  stage: test
  script:
    - npm test
```

Here:

| Property | Value |
|---|---|
| Job Name | run_tests |
| Stage | test |
| Command | npm test |

### Multiple Jobs

```yaml
stages:
  - test

unit_tests:
  stage: test
  script:
    - npm run test:unit

integration_tests:
  stage: test
  script:
    - npm run test:integration

lint_checks:
  stage: test
  script:
    - npm run lint
```

All three jobs belong to the same stage.

They can execute in parallel.

### Important Job Keywords

| Keyword | Purpose |
|---|---|
| `stage` | Assigns job to a stage |
| `script` | Commands executed by the job |
| `before_script` | Commands executed before the main script |
| `after_script` | Commands executed after the main script |
| `image` | Container image used by Docker-based execution |
| `tags` | Selects compatible Runners |
| `artifacts` | Stores job output files |
| `cache` | Reuses files between jobs or pipelines |
| `variables` | Defines job-level variables |
| `needs` | Defines job dependencies |
| `rules` | Controls when a job is included |
| `when` | Controls job execution timing |

We will study these keywords in detail in upcoming phases.

---

# 10. Understanding Scripts

The `script` keyword contains commands that a Runner executes.

Example:

```yaml
install_dependencies:
  stage: install
  script:
    - npm ci
    - node --version
    - npm --version
```

The Runner executes these commands sequentially.

### Multiple Commands

```yaml
build_app:
  stage: build
  script:
    - echo "Installing dependencies"
    - npm ci
    - echo "Building application"
    - npm run build
    - echo "Build completed"
```

### Multiline Scripts

You can also write:

```yaml
deploy_app:
  stage: deploy
  script:
    - |
      echo "Starting deployment"
      npm run build
      echo "Deployment preparation completed"
```

### Before Script

`before_script` contains commands that run before the main script.

Example:

```yaml
test_app:
  stage: test

  before_script:
    - echo "Preparing test environment"

  script:
    - npm test
```

### After Script

`after_script` runs after the main script, including when the main script fails in normal job execution.

Example:

```yaml
test_app:
  stage: test

  script:
    - npm test

  after_script:
    - echo "Test job finished"
```

**Important:** `after_script` runs in a separate shell context. Changes to shell variables or the current directory in the main script should not be assumed to persist into it.

---

# 11. Understanding GitLab Runners

A GitLab Runner is an application that executes CI/CD jobs.

GitLab does not directly execute your `npm test` or `npm run build` commands on the GitLab website.

Instead, GitLab schedules jobs and assigns them to available compatible Runners.

### Simple Definition

A GitLab Runner is an execution agent that picks up CI/CD jobs and runs the commands defined in `.gitlab-ci.yml`.

### Architecture

```text
        GitLab Project
              |
              v
          Pipeline
              |
              v
           Job Queue
              |
              v
        GitLab Runner
              |
              v
       Execute Commands
              |
              v
        Return Job Status
```

### Example

Your pipeline contains:

```yaml
test_app:
  stage: test
  script:
    - npm ci
    - npm test
```

GitLab schedules the job.

A compatible Runner receives it and executes:

```bash
npm ci
npm test
```

After execution, the Runner sends the result and logs back to GitLab.

### Why Are Runners Needed?

- Execute shell commands.
- Build applications.
- Run automated tests.
- Create artifacts.
- Deploy applications.
- Execute security scans.

---

# 12. GitLab-Hosted vs Self-Managed Runners

There are different ways to obtain GitLab Runner execution capacity.

Two important categories are:

1. GitLab-hosted Runner capacity.
2. Self-managed Runners.

### 12.1 GitLab-Hosted Runners

These are Runners provided and managed by GitLab for eligible GitLab.com usage.

You generally do not need to install or maintain the Runner infrastructure yourself.

Example:

```yaml
test_app:
  image: node:22
  script:
    - npm ci
    - npm test
```

GitLab assigns the job to an eligible hosted Runner.

**Note:** Availability, compute limits, and usage quotas depend on the GitLab offering and subscription.

### 12.2 Self-Managed Runners

These are Runners that you install and manage on your own infrastructure.

You can install a Runner on:

- Windows Server.
- Linux server.
- AWS EC2.
- Virtual machines.
- Docker hosts.
- Kubernetes infrastructure.

### Example

Suppose you have an AWS EC2 instance.

You install GitLab Runner on that machine.

The Runner can execute jobs for your GitLab project.

```text
             GitLab
                |
                v
          CI/CD Pipeline
                |
                v
        Self-Managed Runner
                |
                v
             AWS EC2
                |
                v
          Execute Job
```

### GitLab-Hosted vs Self-Managed

| Feature | GitLab-Hosted | Self-Managed |
|---|---|---|
| Infrastructure | Provided by GitLab | Provided by your organization |
| Installation | Generally not required | Required |
| Maintenance | Managed by provider | Your responsibility |
| Customization | Limited to supported environments | Greater control |
| Infrastructure cost | Depends on subscription and usage | Your infrastructure costs |
| Security control | Provider-managed infrastructure | You control infrastructure configuration |

### Important

Self-managed Runners require security and maintenance planning.

A poorly secured Runner can expose your infrastructure, particularly when executing untrusted code.

---

# 13. Understanding Pipeline Execution Flow

Let's understand what happens when you push code to GitLab.

Suppose you modify:

```text
src/expenses.js
```

Then execute:

```bash
git add .
git commit -m "feat: add expense filtering"
git push origin main
```

GitLab receives the push event.

If your CI/CD configuration matches the event, GitLab creates a pipeline.

### Complete Execution Flow

```text
Developer
    |
    v
Writes Code
    |
    v
Git Commit
    |
    v
Git Push
    |
    v
GitLab Receives Push Event
    |
    v
Reads .gitlab-ci.yml
    |
    v
Creates Pipeline
    |
    v
Creates Jobs
    |
    v
Schedules Jobs
    |
    v
Assigns Jobs to Runners
    |
    v
Runner Executes Scripts
    |
    v
Returns Job Results
    |
    v
Pipeline Status Updated
```

### Important Concepts

GitLab performs orchestration and scheduling.

GitLab Runner performs execution.

These are different responsibilities.

---

# 14. Understanding Pipeline Triggers

A pipeline trigger is an event or condition that causes a pipeline to run.

Common pipeline triggers include:

| Trigger | Example |
|---|---|
| Push | Developer pushes code |
| Merge Request | Developer creates or updates an MR |
| Schedule | Pipeline runs at a scheduled time |
| Manual | User starts a pipeline manually |
| API | External system triggers a pipeline |
| Parent pipeline | Another pipeline triggers a downstream pipeline |

### Example: Run Pipeline on Push

```yaml
stages:
  - test

test_app:
  stage: test
  script:
    - npm test
```

By default, a normal job without restrictive rules can be included in push pipelines.

### Example: Run Only on Main Branch

```yaml
test_main:
  stage: test

  script:
    - npm test

  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
```

Here:

```text
CI_COMMIT_BRANCH
```

is a predefined GitLab CI/CD variable.

The job runs only when the branch name is `main`, subject to the pipeline type and other configuration.

### Example: Run on Merge Request Pipelines

```yaml
test_mr:
  stage: test

  script:
    - npm test

  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
```

This rule selects Merge Request pipelines.

### Example: Manual Pipeline Job

```yaml
deploy_production:
  stage: deploy

  script:
    - echo "Deploying to production"

  when: manual
```

This creates a manual job that an authorized user can start from the GitLab interface, subject to project and pipeline configuration.

### Important

Pipeline triggers and job rules are related but different concepts.

A trigger starts or creates a pipeline.

Rules determine whether a particular job is included in that pipeline.

---

# 15. Understanding Pipeline Stages and Dependencies

We have already learned that stages execute in order.

Now let's understand dependencies between jobs.

Suppose you have:

```yaml
stages:
  - build
  - test
  - deploy
```

By default:

```text
Build → Test → Deploy
```

However, sometimes you want a job to depend on a specific job rather than waiting for every job in an earlier stage.

GitLab provides the `needs` keyword for this.

### Example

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

### How Does It Work?

`test_frontend` needs only `build_frontend`.

It does not need to wait for `build_backend` to finish.

```text
           Build Stage
           /         \
          v           v
   Build Frontend  Build Backend
          |
          v
     Test Frontend
```

This can improve pipeline performance.

### Important

The `needs` keyword supports Directed Acyclic Graph (DAG) pipeline execution.

It allows jobs to start as soon as their declared dependencies are satisfied.

---

# 16. Understanding Pipeline Status

After a pipeline runs, GitLab displays its status.

Common statuses include:

| Status | Meaning |
|---|---|
| Created | Pipeline has been created |
| Pending | Waiting for a Runner |
| Running | Pipeline is executing |
| Success | Required jobs completed successfully |
| Failed | One or more required jobs failed |
| Canceled | Pipeline was canceled |
| Skipped | Pipeline or relevant jobs were skipped |
| Manual | Waiting for manual action in relevant job contexts |
| Scheduled | Pipeline is scheduled for future execution |

The exact status shown can depend on the pipeline lifecycle and GitLab version.

### Example: Successful Pipeline

```text
Pipeline #101

Build    ✓ Success
Test     ✓ Success
Deploy   ✓ Success

Pipeline Status: PASSED
```

### Example: Failed Pipeline

```text
Pipeline #102

Build    ✓ Success
Test     ✗ Failed
Deploy   - Skipped

Pipeline Status: FAILED
```

### What Happens When a Job Fails?

Suppose your test command returns a non-zero exit code.

```bash
npm test
```

GitLab marks the job as failed.

Later dependent jobs or stages are generally prevented from running unless their configuration explicitly allows them to run.

### Why Are Pipeline Statuses Important?

They help teams determine whether the code is ready for integration or deployment.

---

# 17. Understanding Job Status

A pipeline contains multiple jobs.

Each job has its own status.

Common job statuses include:

| Status | Meaning |
|---|---|
| Created | Job has been created |
| Pending | Waiting for a Runner |
| Running | Runner is executing the job |
| Success | Job completed successfully |
| Failed | Job execution failed |
| Canceled | Job was canceled |
| Skipped | Job was not executed |
| Manual | Waiting for manual execution |

### Example

```text
Pipeline #120

+---------------------------+
| install_dependencies      |
| Status: Success           |
+---------------------------+

+---------------------------+
| run_unit_tests            |
| Status: Success           |
+---------------------------+

+---------------------------+
| run_integration_tests     |
| Status: Failed            |
+---------------------------+

+---------------------------+
| deploy_application        |
| Status: Skipped           |
+---------------------------+
```

### Pipeline Status vs Job Status

| Pipeline Status | Job Status |
|---|---|
| Represents the overall pipeline | Represents one individual job |
| Can contain multiple jobs | Belongs to one job |
| Summarizes pipeline execution | Shows the result of a specific task |

---

# 18. Understanding Pipeline Visualization

GitLab provides a visual representation of pipelines.

You can view:

- Stages.
- Jobs.
- Job status.
- Execution order.
- Job dependencies.
- Pipeline duration.

### Example

```text
                 PIPELINE #125

+----------------+----------------+----------------+
|     BUILD      |      TEST      |     DEPLOY     |
+----------------+----------------+----------------+
|                |                |                |
| Build Frontend | Unit Tests     | Deploy Staging |
|    SUCCESS     |    SUCCESS     |    SUCCESS     |
|                |                |                |
| Build Backend  | API Tests      | Deploy Prod    |
|    SUCCESS     |    SUCCESS     |    MANUAL      |
|                |                |                |
+----------------+----------------+----------------+
```

### Where Can You View Pipelines?

Open your GitLab project and navigate to:

```text
Build → Pipelines
```

The navigation can vary by GitLab version.

From the pipeline list, you can open a specific pipeline and inspect individual jobs.

### Viewing Job Logs

Select a job to view its execution logs.

Example:

```text
Running with gitlab-runner ...

$ npm ci

added 245 packages

$ npm test

Tests passed: 25
Tests failed: 0

Job succeeded
```

These logs are extremely useful for debugging CI/CD failures.

---

# 19. Understanding CI/CD Variables

CI/CD variables allow you to store and use configuration values in pipelines.

For example:

```text
NODE_ENV
DATABASE_URL
API_URL
DEPLOY_HOST
DEPLOY_TOKEN
```

### Example Without Variables

```yaml
deploy_app:
  stage: deploy

  script:
    - echo "Deploying to production server"
```

Now suppose the deployment command requires a token.

You should not hardcode sensitive information inside the YAML file.

### Example Using Variables

```yaml
deploy_app:
  stage: deploy

  script:
    - echo "Starting deployment"
    - ./deploy.sh
```

Your deployment script can read environment variables provided by GitLab.

For example, in a shell script:

```bash
echo "Deployment environment: $NODE_ENV"
```

### Where Do You Configure Variables?

General navigation:

```text
Project
   |
   v
Settings
   |
   v
CI/CD
   |
   v
Variables
```

You can configure:

- Variable key.
- Variable value.
- Environment scope.
- Protected status.
- Masked or hidden status, where supported.
- Variable type.

### Example

| Key | Value |
|---|---|
| NODE_ENV | production |
| API_URL | https://api.example.com |
| DATABASE_URL | Stored securely |
| DEPLOY_TOKEN | Stored securely |

### Using Variables in YAML

You can also define non-sensitive variables directly in YAML.

```yaml
variables:
  NODE_ENV: "test"

test_app:
  stage: test

  script:
    - echo "$NODE_ENV"
    - npm test
```

### Predefined Variables

GitLab provides predefined variables.

Examples:

| Variable | Purpose |
|---|---|
| `CI` | Indicates execution in a CI environment |
| `CI_COMMIT_BRANCH` | Branch name for applicable branch pipelines |
| `CI_COMMIT_SHA` | Commit SHA |
| `CI_COMMIT_SHORT_SHA` | Short commit SHA |
| `CI_PROJECT_NAME` | Project name |
| `CI_PROJECT_PATH` | Project path |
| `CI_PIPELINE_ID` | Pipeline ID |
| `CI_PIPELINE_SOURCE` | Pipeline source |
| `CI_JOB_ID` | Job ID |
| `CI_JOB_STAGE` | Current job stage |

### Security Best Practices

1. Never hardcode passwords.
2. Never commit `.env` files containing secrets.
3. Store sensitive values in GitLab CI/CD variables.
4. Use protected variables for protected branches and tags.
5. Use masked or hidden variables where supported.
6. Avoid printing secrets in logs.
7. Use least-privilege credentials.
8. Rotate exposed credentials immediately.

---

# 20. Understanding Artifacts and Cache

Artifacts and caches are important concepts in GitLab CI/CD.

Both can store files generated or downloaded during pipeline execution, but their purposes are different.

## 20.1 Artifacts

Artifacts are files produced by a job that you want to preserve and make available after that job completes.

Example:

```text
build/
dist/
coverage/
test-results.xml
```

### Example

```yaml
build_app:
  stage: build

  script:
    - mkdir -p dist
    - echo "Application build output" > dist/app.txt

  artifacts:
    paths:
      - dist/
```

After the job completes, GitLab stores the specified files as artifacts, subject to artifact settings and storage limits.

### Why Use Artifacts?

- Preserve build output.
- Share files between jobs.
- Download test reports.
- Transfer packaged applications.
- Retain pipeline outputs.

## 20.2 Cache

A cache stores reusable files to reduce repeated work.

For example, downloading dependencies every time can make pipelines slower.

Caching package-manager data can improve performance.

### Example

```yaml
cache:
  key:
    files:
      - package-lock.json
  paths:
    - .npm/
```

A job can use this cache with npm:

```yaml
install_dependencies:
  stage: build

  script:
    - npm ci --cache .npm --prefer-offline
```

This example caches npm's package download data.

### Artifacts vs Cache

| Artifacts | Cache |
|---|---|
| Preserve job outputs | Reuse downloaded or generated files |
| Often passed between jobs | Used to improve execution speed |
| Useful for build files and test reports | Useful for package-manager data |
| Have retention settings | Can be replaced or unavailable |
| Intended as pipeline output | Intended as a performance optimization |

**Remember:**

Artifacts = Preserve and share outputs.

Cache = Reuse files to save time.

---

# 21. Practical: Create Your First Node.js CI Pipeline

Now let's create a basic GitLab CI/CD pipeline for a Node.js application.

### Objective

Automatically:

1. Install dependencies.
2. Run tests.
3. Build the application.

### Step 1: Create a Node.js Project

Create a directory:

```bash
mkdir gitlab-ci-demo
cd gitlab-ci-demo
```

Initialize Node.js:

```bash
npm init -y
```

### Step 2: Create `app.js`

```javascript
function calculateTotal(expenses) {
    return expenses.reduce((total, expense) => {
        return total + expense.amount;
    }, 0);
}

module.exports = calculateTotal;
```

### Step 3: Create `app.test.js`

```javascript
const calculateTotal = require("./app");

const expenses = [
    { amount: 100 },
    { amount: 200 },
    { amount: 300 }
];

const result = calculateTotal(expenses);

if (result !== 600) {
    throw new Error("Expense calculation failed");
}

console.log("All tests passed");
```

### Step 4: Update `package.json`

Add these scripts:

```json
{
  "scripts": {
    "test": "node app.test.js",
    "build": "node --check app.js"
  }
}
```

Keep the other fields generated by `npm init -y`.

### Step 5: Create `.gitlab-ci.yml`

In the root directory, create:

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

**Important:** `npm ci` requires a `package-lock.json`. Generate it locally using:

```bash
npm install
```

Commit both `package.json` and `package-lock.json`.

### Step 6: Push the Project to GitLab

Create an empty GitLab project.

Then execute:

```bash
git init

git add .

git commit -m "feat: add initial Node.js application"

git branch -M main

git remote add origin https://gitlab.com/username/gitlab-ci-demo.git

git push -u origin main
```

Replace the repository URL with your actual GitLab project URL.

### Step 7: Open GitLab Pipelines

Navigate to:

```text
Build → Pipelines
```

You should see a pipeline created for your push.

### Expected Pipeline

```text
Pipeline #1

Install Stage
    |
    v
install_dependencies
    |
    v
Test Stage
    |
    v
run_tests
    |
    v
Build Stage
    |
    v
build_application
```

If all jobs succeed:

```text
Pipeline Status: SUCCESS
```

### Important Runner Requirement

A compatible GitLab Runner must be available.

If your pipeline remains Pending, check whether:

- A Runner is available.
- The Runner is active.
- The Runner is allowed to run jobs for your project.
- Your job's tags match the Runner's tags.
- Hosted Runner usage is available for your project.

---

# 22. Common GitLab CI/CD Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Pipeline does not start | Incorrect pipeline configuration or rules | Validate `.gitlab-ci.yml` |
| Job remains Pending | No compatible Runner | Check Runner availability |
| Job fails at `npm ci` | Missing or inconsistent lockfile | Commit `package-lock.json` |
| Tests fail | Application bug or incorrect test | Inspect logs and fix tests |
| Build fails | Incorrect build configuration | Check `package.json` scripts |
| Permission denied | Insufficient permissions | Check Runner and deployment permissions |
| Variable is empty | Incorrect variable configuration or scope | Verify variable settings |
| Artifact not found | Incorrect artifact path or missing output | Check paths and job logs |
| YAML error | Invalid syntax or indentation | Validate YAML configuration |

### GitLab CI/CD Configuration Validation

GitLab provides a CI/CD configuration validation feature.

You can generally access it through:

```text
Build → Pipeline editor
```

The editor can help validate pipeline configuration and visualize its structure.

---

# 23. GitLab CI/CD Best Practices

| Best Practice | Explanation |
|---|---|
| Keep pipelines simple | Easier to understand and maintain |
| Use meaningful job names | Improves readability |
| Separate stages logically | Organizes execution |
| Automate tests | Detects bugs early |
| Use `npm ci` | Provides reproducible dependency installation |
| Use caching carefully | Improves pipeline performance |
| Store build outputs as artifacts | Preserves useful outputs |
| Secure CI/CD variables | Protects credentials |
| Use appropriate Runners | Ensures reliable execution |
| Use job dependencies | Avoids unnecessary waiting |
| Monitor pipeline failures | Improves software quality |
| Avoid unnecessary deployment | Prevents accidental releases |

---

# 24. Interview Questions and Answers

### Q1. What is CI/CD?

CI/CD is a software development practice that automates code integration, validation, delivery, and deployment.

### Q2. What is Continuous Integration?

Continuous Integration is the practice of frequently integrating code changes and automatically validating them.

### Q3. What is Continuous Delivery?

Continuous Delivery automatically prepares software for release while keeping production deployment under controlled approval.

### Q4. What is Continuous Deployment?

Continuous Deployment automatically deploys qualifying code changes to production after successful validation.

### Q5. What is the difference between Continuous Delivery and Continuous Deployment?

Continuous Delivery may require manual production approval, while Continuous Deployment automatically deploys qualifying changes.

### Q6. What is GitLab CI/CD?

GitLab CI/CD is GitLab's integrated automation system for building, testing, and deploying applications.

### Q7. What is `.gitlab-ci.yml`?

It is the YAML configuration file used to define GitLab CI/CD pipelines.

### Q8. Where is `.gitlab-ci.yml` stored?

By default, it is stored in the root directory of the GitLab repository.

### Q9. What is a pipeline?

A pipeline is a collection of jobs organized into stages that execute an automated workflow.

### Q10. What is a stage?

A stage represents a major phase of a pipeline, such as build, test, or deploy.

### Q11. What is a job?

A job is an individual task executed by a GitLab Runner.

### Q12. What is the purpose of the `script` keyword?

It defines the shell commands that a Runner executes for a job.

### Q13. What is a GitLab Runner?

A GitLab Runner is an execution agent that picks up and executes CI/CD jobs.

### Q14. What is the difference between GitLab and GitLab Runner?

GitLab manages and schedules CI/CD pipelines, while GitLab Runner executes the jobs.

### Q15. What are GitLab-hosted Runners?

They are Runners provided and managed by GitLab for eligible hosted usage.

### Q16. What are self-managed Runners?

They are Runners installed and maintained on infrastructure controlled by an organization or user.

### Q17. Can multiple jobs run in parallel?

Yes. By default, jobs in the same stage can run in parallel if compatible Runners are available.

### Q18. What happens when a job fails?

The job is marked as failed, and dependent jobs or later stages are generally prevented from running unless configuration allows otherwise.

### Q19. What is the `needs` keyword?

It defines job dependencies and enables DAG-style execution.

### Q20. What are CI/CD variables?

They are configuration values used by pipeline jobs.

### Q21. What are predefined variables?

They are variables automatically provided by GitLab, such as `CI_COMMIT_SHA` and `CI_PIPELINE_ID`.

### Q22. What are artifacts?

Artifacts are files generated by jobs and stored by GitLab for later access or use.

### Q23. What is a cache?

A cache stores reusable files to improve pipeline execution performance.

### Q24. What is the difference between artifacts and cache?

Artifacts preserve and share job outputs, while caches reuse files to reduce repeated work.

### Q25. What is a pipeline trigger?

A pipeline trigger is an event or action that causes a pipeline to start.

### Q26. What is the difference between a pipeline trigger and a job rule?

A trigger starts a pipeline, while a rule determines whether a job is included in that pipeline.

### Q27. How do you execute a job manually?

You can use:

```yaml
when: manual
```

### Q28. How do you restrict a job to the main branch?

You can use `rules` with `CI_COMMIT_BRANCH`.

### Q29. Where can you view pipeline logs?

Open the pipeline, select the relevant job, and inspect its logs.

### Q30. Why is CI/CD important in professional development?

It reduces manual work, detects problems early, improves consistency, and enables reliable software delivery.

---

# 25. Knowledge Check

Try answering these questions without looking at the notes.

1. What is CI/CD?
2. What is Continuous Integration?
3. What is Continuous Delivery?
4. What is Continuous Deployment?
5. What is the difference between Continuous Delivery and Continuous Deployment?
6. What is GitLab CI/CD?
7. What is `.gitlab-ci.yml`?
8. Where is `.gitlab-ci.yml` stored?
9. What is a pipeline?
10. What is a stage?
11. What is a job?
12. What is the purpose of `script`?
13. What is a GitLab Runner?
14. What is the difference between GitLab and GitLab Runner?
15. What are GitLab-hosted Runners?
16. What are self-managed Runners?
17. Can multiple jobs execute simultaneously?
18. What happens when a required job fails?
19. What is the purpose of `needs`?
20. What is a pipeline trigger?
21. What are CI/CD variables?
22. What are predefined CI/CD variables?
23. What is `CI_COMMIT_SHA`?
24. What are artifacts?
25. What is a cache?
26. What is the difference between artifacts and cache?
27. How can you run a job manually?
28. How do you restrict a job to the main branch?
29. Where can you inspect pipeline execution logs?
30. Explain the complete execution flow of a GitLab CI/CD pipeline.

---

# 26. Final Revision

| Concept | Meaning |
|---|---|
| CI | Continuous Integration |
| CD | Continuous Delivery / Deployment |
| Continuous Integration | Automatically integrate and validate changes |
| Continuous Delivery | Keep software ready for release |
| Continuous Deployment | Automatically deploy qualifying changes |
| `.gitlab-ci.yml` | Pipeline configuration file |
| Pipeline | Complete automated workflow |
| Stage | Major pipeline phase |
| Job | Individual execution task |
| Script | Commands executed by a job |
| GitLab Runner | Executes CI/CD jobs |
| GitLab-hosted Runner | Runner capacity provided by GitLab |
| Self-managed Runner | Runner maintained on your infrastructure |
| Trigger | Event or action that starts a pipeline |
| `rules` | Controls when a job is included |
| `needs` | Defines job dependencies |
| Pipeline Status | Overall pipeline result |
| Job Status | Individual job result |
| CI/CD Variables | Configuration values for pipelines |
| Artifacts | Stored job outputs |
| Cache | Reusable files for performance |

---

# Phase 46 Completed

You now understand the fundamentals of GitLab CI/CD, including its architecture, pipelines, stages, jobs, Runners, triggers, variables, artifacts, and caching.

## Next Phase: Phase 47 – GitLab CI/CD Practical

In Phase 47, we will implement more realistic CI/CD pipelines.

Topics:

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

**Next: Phase 47 – GitLab CI/CD Practical.**