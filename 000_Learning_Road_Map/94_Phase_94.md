# Phase 94: GitLab Mastery – Complete Guide

In Phase 93, we covered GitHub in depth, including repositories, Pull Requests, GitHub Actions, CI/CD, APIs, security, and professional collaboration workflows.

Now we will focus on **GitLab**, a complete DevSecOps platform that provides Git repository management, code collaboration, CI/CD automation, security scanning, deployment management, container registries, and project management.

GitLab is particularly important because it integrates many software development and delivery capabilities into one platform.

# Learning Objectives

By the end of this phase, you should understand:

1. GitLab architecture.
2. GitLab projects and groups.
3. Repository management.
4. Merge Requests.
5. GitLab CI/CD architecture.
6. `.gitlab-ci.yml` configuration.
7. GitLab Runners and Executors.
8. Pipeline stages and jobs.
9. Pipeline optimization.
10. Variables and secrets.
11. Environments and deployments.
12. Container Registry.
13. GitLab security and DevSecOps.
14. GitLab API.
15. GitLab CLI.
16. GitLab Self-Managed.
17. Enterprise GitLab workflows.
18. Complete practical project.

---

# Section 1: Introduction to GitLab

## Q1. What is GitLab?

GitLab is a DevSecOps platform that provides tools for managing the complete software development lifecycle.

It provides capabilities for:

- Git repository hosting.
- Version control.
- Code collaboration.
- Merge Requests.
- Issue tracking.
- Project management.
- CI/CD automation.
- Security scanning.
- Container registry.
- Application deployment.
- Monitoring and observability.

### What is DevSecOps?

DevSecOps combines:

- Dev: Development.
- Sec: Security.
- Ops: Operations.

Traditional development workflows often treat security as a separate activity.

DevSecOps integrates security checks throughout the development and delivery process.

Example:

```text
Developer Writes Code
        |
        v
   Git Repository
        |
        v
    Code Review
        |
        v
   Automated Tests
        |
        v
  Security Scanning
        |
        v
    Build Process
        |
        v
     Deployment
        |
        v
     Monitoring
```

The goal is to identify problems earlier and deliver software more reliably.

---

## Q2. What is the difference between Git and GitLab?

| Git | GitLab |
|---|---|
| Version control system | DevSecOps platform |
| Tracks source code history | Hosts Git repositories |
| Runs locally | Cloud-hosted or self-managed |
| Provides branching and merging | Provides Merge Requests and collaboration |
| Does not provide a built-in CI/CD platform | Provides integrated GitLab CI/CD |
| Works without a hosting service | Provides repository hosting and integrations |

GitLab uses Git as its underlying version control system.

---

## Q3. What is GitLab SaaS?

GitLab SaaS is the cloud-hosted version of GitLab.

You do not need to install or maintain the GitLab application infrastructure yourself.

You can create an account and use GitLab's hosted services.

Official website:

[GitLab](https://about.gitlab.com/?utm_source=chatgpt.com)

---

## Q4. What is GitLab Self-Managed?

GitLab Self-Managed allows organizations to install and operate GitLab on their own infrastructure.

Example:

```text
Company Infrastructure
        |
        v
   Linux Server
        |
        v
   GitLab Server
        |
        ├── Git Repositories
        ├── CI/CD
        ├── Users
        ├── Projects
        └── Security
```

Organizations can control:

- Server infrastructure.
- Network configuration.
- Data storage.
- Authentication integrations.
- Backup policies.
- Security policies.
- Software upgrades.

### GitLab SaaS vs Self-Managed

| GitLab SaaS | GitLab Self-Managed |
|---|---|
| Hosted by GitLab | Hosted by your organization |
| Less infrastructure management | Requires infrastructure administration |
| Faster initial setup | More deployment flexibility |
| Platform maintenance handled by GitLab | Organization manages maintenance |
| Depends on GitLab-hosted services | Can be integrated into controlled infrastructure |

---

# Section 2: GitLab Architecture

## Q5. What is a GitLab Project?

A GitLab Project is a workspace containing a repository and associated development tools.

Example:

```text
expense-tracker/
│
├── Repository
├── Issues
├── Merge Requests
├── CI/CD Pipelines
├── Wiki
├── Releases
├── Packages
└── Security Reports
```

A project can contain:

- Source code.
- Git history.
- Branches.
- Tags.
- Merge Requests.
- Issues.
- Pipelines.
- Deployment environments.
- Container images.

---

## Q6. What is a GitLab Group?

A GitLab Group organizes multiple projects and members.

Example:

```text
Company
│
├── Frontend Group
│   ├── Admin Dashboard
│   └── Customer Portal
│
├── Backend Group
│   ├── Authentication API
│   └── Payment API
│
└── DevOps Group
    ├── Infrastructure
    └── Deployment Automation
```

Groups are useful for managing related projects and permissions.

---

## Q7. What is a GitLab Subgroup?

A subgroup is a group nested inside another group.

Example:

```text
Company
│
├── Engineering
│   │
│   ├── Frontend
│   │   ├── Dashboard
│   │   └── Website
│   │
│   └── Backend
│       ├── User API
│       └── Payment API
│
└── DevOps
    └── Infrastructure
```

Subgroups help organize large organizations.

---

## Q8. What is the difference between a Project, Group, and Subgroup?

| Component | Purpose |
|---|---|
| Project | Contains a repository and project-related resources |
| Group | Organizes projects and members |
| Subgroup | Organizes projects and groups hierarchically |

Example:

```text
Company                 → Group
Engineering             → Subgroup
Expense Tracker         → Project
```

---

# Section 3: GitLab Repository Management

## Q9. How do you create a GitLab Project?

General steps:

1. Sign in to GitLab.
2. Select New Project.
3. Choose Create blank project or another available creation method.
4. Enter project name.
5. Configure project URL.
6. Select visibility.
7. Optionally initialize with a README.
8. Create the project.

You can then connect your local repository.

```bash
git remote add origin https://gitlab.com/username/expense-tracker.git
```

Push your code:

```bash
git push -u origin main
```

---

## Q10. What are GitLab Project Visibility Levels?

GitLab commonly provides these visibility levels:

| Visibility | Meaning |
|---|---|
| Private | Accessible only to authorized users |
| Internal | Accessible to authenticated users on eligible GitLab installations |
| Public | Accessible publicly |

**Important:** Internal visibility is not available in every GitLab context. Its availability depends on the installation and account configuration.

---

## Q11. How do you clone a GitLab Repository?

HTTPS:

```bash
git clone https://gitlab.com/username/expense-tracker.git
```

SSH:

```bash
git clone git@gitlab.com:username/expense-tracker.git
```

Move into the repository:

```bash
cd expense-tracker
```

Check the remote:

```bash
git remote -v
```

---

## Q12. What is a GitLab Wiki?

GitLab Wiki is a documentation feature associated with a project.

It can contain:

- Installation instructions.
- Architecture documentation.
- API documentation.
- Development guidelines.
- Troubleshooting guides.
- Deployment procedures.

Example:

```text
Expense Tracker Wiki
│
├── Installation
├── Architecture
├── Database Schema
├── API Documentation
├── Development Setup
└── Deployment Guide
```

---

## Q13. What is a GitLab Snippet?

GitLab Snippets allow users to store and share code snippets.

Example:

You have a reusable MongoDB connection function.

Instead of creating a complete repository, you can store it as a snippet.

Snippets are useful for:

- Small code examples.
- Configuration samples.
- Reusable scripts.
- Technical notes.

---

# Section 4: GitLab Merge Request Mastery

## Q14. What is a Merge Request?

A Merge Request (MR) is a GitLab collaboration feature used to propose changes from one branch into another.

Example:

```text
feature/authentication → main
```

It is conceptually similar to a GitHub Pull Request.

### Merge Request Workflow

```text
Developer
    |
    v
Create Feature Branch
    |
    v
Make Code Changes
    |
    v
Push to GitLab
    |
    v
Create Merge Request
    |
    v
Code Review
    |
    v
Pipeline Execution
    |
    v
Approval
    |
    v
Merge into Main
```

---

## Q15. What is the difference between a GitLab Merge Request and GitHub Pull Request?

| GitLab | GitHub |
|---|---|
| Merge Request | Pull Request |
| Uses GitLab CI/CD | Uses GitHub Actions |
| `.gitlab-ci.yml` | `.github/workflows/*.yml` |
| GitLab Runners | GitHub-hosted or self-hosted runners |
| GitLab Environments | GitHub Environments |
| Integrated DevSecOps capabilities | GitHub security and automation ecosystem |

Both serve a similar code-review and integration purpose.

---

## Q16. What are Merge Request Approvals?

Merge Request approvals require authorized reviewers to approve proposed changes before merging.

Example:

```text
Merge Request: Add Authentication

Required Approvals: 2

Reviewer A: Approved
Reviewer B: Pending

Merge Status: Waiting for Approval
```

Approval rules can be configured based on project and group capabilities.

---

## Q17. What is a Draft Merge Request?

A Draft Merge Request indicates that the proposed changes are not yet ready for final review or merging.

Example:

```text
Draft: Add Payment Integration
```

You can use it to:

- Get early feedback.
- Discuss architecture.
- Identify implementation issues.
- Share work in progress.

Once ready, mark it as ready for review.

---

## Q18. What is Merge Request Squashing?

Squashing combines multiple commits from a Merge Request into a single commit when merging.

Example:

Before:

```text
main:
A ---- B

feature:
       \
        C ---- D ---- E
```

After squash:

```text
A ---- B ---- S
```

This can keep the target branch history cleaner.

---

## Q19. What are Merge Trains?

Merge Trains help coordinate multiple Merge Requests targeting the same branch.

Suppose three MRs are waiting to merge into `main`.

```text
MR 1
MR 2
MR 3
```

If each MR is tested independently against the same old version of main, integration problems may still occur when they are combined.

Merge Trains arrange and test changes in sequence using the expected combined target-branch state.

This helps reduce integration failures.

**Note:** Availability depends on GitLab tier and configuration.

---

## Q20. What is a GitLab Merge Conflict?

A Merge Conflict occurs when Git cannot automatically combine changes from different branches.

Example:

`main`:

```javascript
const price = 100;
```

`feature/payment`:

```javascript
const price = 200;
```

Git may produce:

```javascript
<<<<<<< HEAD
const price = 100;
=======
const price = 200;
>>>>>>> feature/payment
```

Resolve the conflict manually:

```javascript
const price = 200;
```

Then:

```bash
git add .
git commit
```

Depending on how the merge is being performed, Git may also require a continuation command.

You can also resolve supported conflicts through GitLab's web interface.

---

# Section 5: GitLab CI/CD Architecture

This is one of the most important sections of GitLab.

## Q21. What is GitLab CI/CD?

GitLab CI/CD is an integrated automation platform for building, testing, securing, and deploying applications.

CI/CD means:

- CI: Continuous Integration.
- CD: Continuous Delivery or Continuous Deployment.

### Continuous Integration

Developers frequently integrate their changes into a shared repository.

Automated checks run to identify problems early.

Example:

```text
Code Push
   |
   v
Install Dependencies
   |
   v
Run Tests
   |
   v
Check Code Quality
   |
   v
Build Application
```

### Continuous Delivery

Code is automatically prepared for deployment, but production deployment may require approval.

### Continuous Deployment

Every change that passes the required checks can be automatically deployed to production.

---

## Q22. What is `.gitlab-ci.yml`?

`.gitlab-ci.yml` is the configuration file used to define GitLab CI/CD pipelines.

It is generally located in the repository root.

Example:

```text
expense-tracker/
│
├── frontend/
├── backend/
├── package.json
└── .gitlab-ci.yml
```

GitLab reads this file to configure pipeline execution.

---

## Q23. What is a Pipeline?

A pipeline represents the complete CI/CD process for a particular execution.

Example:

```text
Pipeline
│
├── Build Stage
│
├── Test Stage
│
├── Security Stage
│
└── Deploy Stage
```

A pipeline consists of jobs organized into stages and dependencies.

---

## Q24. What is a Stage?

A stage represents a logical phase of a pipeline.

Example:

```yaml
stages:
  - build
  - test
  - deploy
```

By default, stages execute sequentially.

Jobs within the same stage can run in parallel, subject to runner availability and dependencies.

---

## Q25. What is a Job?

A job is an individual unit of work in a pipeline.

Example:

```yaml
stages:
  - test

unit_tests:
  stage: test
  script:
    - echo "Running unit tests"
```

Here:

- `unit_tests` is the job name.
- `stage` identifies the stage.
- `script` contains commands to execute.

---

## Q26. What is a Runner?

A GitLab Runner is an application that executes CI/CD jobs.

GitLab schedules jobs, and eligible runners pick them up for execution.

Common runner configurations include:

- GitLab-hosted runners, where available.
- Self-managed runners.

A runner can execute jobs using different executors.

---

# Section 6: GitLab Runner and Executors

## Q27. What is GitLab Runner?

GitLab Runner is the software responsible for executing CI/CD jobs.

Example:

```text
GitLab Server
     |
     v
Pipeline Created
     |
     v
Job Scheduled
     |
     v
GitLab Runner
     |
     v
Execute Script
     |
     v
Return Job Status
```

A runner can be configured to serve:

- A particular project.
- A group.
- Multiple projects, depending on its scope and configuration.

---

## Q28. What is an Executor?

An executor defines the environment in which a GitLab Runner executes a job.

Common executor types include:

| Executor | Description |
|---|---|
| Shell | Runs commands directly in the runner host environment |
| Docker | Runs jobs in Docker containers |
| Docker Autoscaler | Dynamically provisions Docker execution capacity |
| Kubernetes | Runs jobs in Kubernetes |
| SSH | Executes jobs over SSH |
| Instance | Uses configured cloud instances through the relevant executor infrastructure |

The available executors and configuration requirements depend on the GitLab Runner version.

---

## Q29. What is the difference between Shell and Docker Executors?

### Shell Executor

Jobs execute directly in the runner machine's shell environment.

Example:

```yaml
test:
  script:
    - node --version
    - npm test
```

Advantages:

- Simple setup.
- Direct access to installed software.
- No container image required.

Disadvantages:

- Jobs share the host environment.
- Dependency isolation is limited.
- Cleanup and security require careful management.

### Docker Executor

Jobs run inside Docker containers.

Example:

```yaml
test:
  image: node:22
  script:
    - node --version
    - npm ci
    - npm test
```

Advantages:

- Isolated job environments.
- Reproducible dependency setup.
- Easier version control of execution environments.

Disadvantages:

- Requires container infrastructure.
- Images must be downloaded or available.
- Additional configuration may be needed.

---

## Q30. How do you install GitLab Runner?

Installation depends on the operating system and executor.

For example, on supported Linux distributions, GitLab provides package-based installation instructions.

Official documentation:

[GitLab Runner Installation](https://docs.gitlab.com/runner/install/?utm_source=chatgpt.com)

After installing the runner, you register it using the appropriate GitLab registration workflow and authentication token.

**Security note:** Use runner authentication tokens according to current GitLab registration guidance. Do not publish runner tokens or store them in source code.

---

# Section 7: Build Your First GitLab CI/CD Pipeline

Let's build a practical CI pipeline for a Node.js application.

## Step 1: Create a Node.js Project

Example:

```text
expense-tracker/
│
├── src/
├── tests/
├── package.json
├── package-lock.json
└── .gitlab-ci.yml
```

## Step 2: Create `.gitlab-ci.yml`

```yaml
stages:
  - install
  - test
  - build

install_dependencies:
  stage: install
  image: node:22
  script:
    - npm ci

run_tests:
  stage: test
  image: node:22
  script:
    - npm ci
    - npm test

build_application:
  stage: build
  image: node:22
  script:
    - npm ci
    - npm run build
```

This assumes the project has:

- `package-lock.json`.
- A valid `test` script.
- A valid `build` script.

### Pipeline Execution

```text
Install Stage
      |
      v
Test Stage
      |
      v
Build Stage
```

The jobs execute in stage order.

**Important:** Each job may run in a separate environment. Installing dependencies in one job does not automatically make `node_modules` available to another job.

We will address this with caching and artifacts later.

## Step 3: Push to GitLab

```bash
git add .
git commit -m "ci: add GitLab pipeline"
git push origin main
```

## Step 4: Check Pipeline

Open your GitLab project.

Navigate to:

```text
Build → Pipelines
```

You should see your pipeline execution.

---

# Section 8: Advanced GitLab CI/CD Configuration

## Q31. What is `before_script`?

`before_script` defines commands that execute before a job's main script.

Example:

```yaml
before_script:
  - echo "Preparing environment"

test:
  stage: test
  script:
    - npm test
```

It can be defined globally or at job level.

---

## Q32. What is `after_script`?

`after_script` defines commands executed after the job's main script.

Example:

```yaml
test:
  script:
    - npm test

  after_script:
    - echo "Test job finished"
```

It is useful for cleanup and diagnostic tasks.

**Important:** `after_script` runs in a separate shell context. Do not assume shell state or working-directory changes from `script` will automatically carry over.

---

## Q33. What is `image` in GitLab CI/CD?

`image` defines the container image used by a job when using a compatible executor, such as Docker.

Example:

```yaml
test:
  image: node:22

  script:
    - node --version
    - npm test
```

Other examples:

```yaml
image: python:3.13
```

```yaml
image: golang:1.25
```

The image determines the execution environment.

---

## Q34. What is `services` in GitLab CI/CD?

Services allow a job to use additional containers, often for databases or supporting infrastructure.

Example:

```yaml
test:
  image: node:22

  services:
    - name: mongo:8
      alias: mongodb

  script:
    - npm ci
    - npm test
```

Your application can connect to the service using its configured network alias, such as:

```text
mongodb:27017
```

This is useful for integration tests.

**Important:** The example assumes a compatible runner executor and appropriate application test configuration.

---

## Q35. What is `cache`?

Cache stores reusable data between pipeline jobs or executions.

Example:

```yaml
default:
  image: node:22

  cache:
    key:
      files:
        - package-lock.json
    paths:
      - .npm/

test:
  stage: test
  script:
    - npm ci --cache .npm --prefer-offline
    - npm test
```

Benefits:

- Reduces dependency download time.
- Speeds up pipelines.
- Reduces repeated work.

### Cache Best Practices

- Use dependency lockfiles in cache keys.
- Avoid caching unnecessary files.
- Keep cache contents independent of sensitive information.
- Do not depend on a cache for correctness.

---

## Q36. What are Artifacts?

Artifacts are files generated by jobs that GitLab stores for later use.

Example:

```yaml
build:
  stage: build
  image: node:22

  script:
    - npm ci
    - npm run build

  artifacts:
    paths:
      - dist/
    expire_in: 7 days
```

The `dist/` directory becomes an artifact.

Artifacts can be downloaded or passed to later jobs according to configuration.

### Cache vs Artifacts

| Cache | Artifacts |
|---|---|
| Stores reusable data | Stores job output |
| Optimizes performance | Preserves generated files |
| Can be reused across pipeline executions | Commonly used to pass results between jobs |
| Not guaranteed to exist | Governed by artifact retention and configuration |

---

## Q37. What is `needs`?

`needs` allows jobs to depend on specific other jobs rather than waiting for all jobs in earlier stages.

Example:

```yaml
stages:
  - test
  - build
  - deploy

unit_tests:
  stage: test
  script:
    - echo "Running tests"

build_app:
  stage: build
  needs:
    - unit_tests
  script:
    - echo "Building app"

deploy_app:
  stage: deploy
  needs:
    - build_app
  script:
    - echo "Deploying app"
```

This creates explicit job dependencies.

It can help pipelines execute more efficiently.

---

## Q38. What is `rules`?

`rules` determine whether a job should be included in a pipeline.

Example:

```yaml
deploy_production:
  stage: deploy

  script:
    - echo "Deploying production"

  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
```

This job is included when the pipeline runs for the `main` branch.

You can also use:

- `when`.
- `changes`.
- `exists`.
- `allow_failure`.
- Other supported rule conditions.

Example using file changes:

```yaml
frontend_tests:
  stage: test

  script:
    - cd frontend
    - npm ci
    - npm test

  rules:
    - changes:
        - frontend/**/*
```

This is useful in monorepositories where different components should run only when their files change.

---

## Q39. What is `workflow: rules`?

`workflow: rules` controls whether the entire pipeline is created.

Example:

```yaml
workflow:
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'

    - if: '$CI_COMMIT_BRANCH == "main"'
```

This can restrict pipeline creation to Merge Request pipelines and pipelines on main.

### Difference Between `rules` and `workflow: rules`

| `rules` | `workflow: rules` |
|---|---|
| Controls individual jobs | Controls pipeline creation |
| Decides whether a job is included | Decides whether a pipeline is created |
| Configured under a job | Configured under `workflow` |

---

## Q40. What is `parallel`?

`parallel` allows a job to run multiple instances.

Example:

```yaml
test:
  stage: test

  parallel: 3

  script:
    - echo "Running parallel job"
```

GitLab creates multiple job instances.

This is useful when tests or workloads can be divided into independent parts.

For more advanced use cases, `parallel:matrix` supports multiple configuration combinations.

---

# Section 9: GitLab Variables and Secrets

## Q41. What are GitLab CI/CD Variables?

Variables allow you to pass configuration values into pipeline jobs.

Example:

```yaml
test:
  script:
    - echo "Environment: $APP_ENV"
```

You can define variables:

```yaml
variables:
  APP_ENV: "testing"
```

GitLab also provides predefined CI/CD variables.

Examples:

```text
CI_PROJECT_NAME
CI_PROJECT_PATH
CI_COMMIT_BRANCH
CI_COMMIT_SHA
CI_PIPELINE_ID
CI_JOB_ID
```

These provide information about the current pipeline and job.

---

## Q42. What are GitLab CI/CD Secrets?

Sensitive information should be stored as protected CI/CD variables or through supported external secret-management integrations.

Examples:

```text
DATABASE_URL
JWT_SECRET
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
OPENAI_API_KEY
```

Configure project variables under:

```text
Settings
   → CI/CD
      → Variables
```

Example:

```yaml
deploy:
  stage: deploy

  script:
    - ./deploy.sh

  variables:
    APP_ENV: production
```

Sensitive values should not be hardcoded in `.gitlab-ci.yml`.

Use the configured CI/CD variables inside scripts when required.

### Important Security Settings

Depending on the variable and your GitLab configuration, consider:

- Masked variables.
- Protected variables.
- Hidden variables.
- Environment scopes.
- File-type variables.

Never assume that masking alone makes a secret safe. A malicious job can still attempt to transmit sensitive data.

---

# Section 10: GitLab Environments and Deployments

## Q43. What is a GitLab Environment?

An Environment represents a deployment target.

Examples:

```text
Development
Staging
Production
```

GitLab uses environments to track deployments and their status.

Example:

```yaml
deploy_staging:
  stage: deploy

  script:
    - echo "Deploying to staging"

  environment:
    name: staging
```

This job declares a deployment to the `staging` environment.

---

## Q44. What is a GitLab Deployment?

A deployment is a record of an application being deployed to an environment.

Example:

```text
Pipeline
   |
   v
Build
   |
   v
Test
   |
   v
Deploy to Staging
   |
   v
Deployment Record
```

GitLab can display deployment history for configured environments.

---

## Q45. What is a Manual Job?

A manual job requires a user to trigger execution.

Example:

```yaml
deploy_production:
  stage: deploy

  script:
    - echo "Deploying to production"

  when: manual
```

This is useful when production deployments require an explicit action.

For stronger controls, combine manual jobs with protected environments and deployment approval policies where available.

---

## Q46. What is an Environment URL?

An environment URL identifies the deployed application.

Example:

```yaml
deploy_staging:
  stage: deploy

  script:
    - echo "Deploying application"

  environment:
    name: staging
    url: https://staging.example.com
```

GitLab can display the environment URL in the project interface.

---

# Section 11: GitLab Container Registry

## Q47. What is GitLab Container Registry?

GitLab Container Registry is a service for storing and managing container images associated with GitLab projects.

Example:

```text
registry.gitlab.com/group/project/backend:latest
```

It is useful for storing:

- Node.js application images.
- Backend service images.
- Frontend images.
- Microservice images.
- Deployment images.

---

## Q48. How do you build and push a Docker image using GitLab CI/CD?

Example:

```yaml
stages:
  - build

build_image:
  stage: build

  image: docker:cli

  services:
    - name: docker:dind
      alias: docker

  variables:
    DOCKER_HOST: tcp://docker:2376
    DOCKER_TLS_CERTDIR: "/certs"

  script:
    - echo "$CI_REGISTRY_PASSWORD" | docker login "$CI_REGISTRY" -u "$CI_REGISTRY_USER" --password-stdin

    - docker build -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" .

    - docker push "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
```

This is an illustrative Docker-in-Docker configuration. It requires a compatible runner and correctly configured Docker service, TLS, and permissions.

GitLab provides predefined registry variables, including:

```text
CI_REGISTRY
CI_REGISTRY_IMAGE
CI_REGISTRY_USER
CI_REGISTRY_PASSWORD
```

Do not assume Docker-in-Docker works on every runner configuration.

---

# Section 12: GitLab Security and DevSecOps

## Q49. What is GitLab SAST?

SAST means Static Application Security Testing.

It analyzes source code without executing the application to identify potential vulnerabilities.

Examples:

- SQL injection patterns.
- Insecure data handling.
- Cross-site scripting risks.
- Unsafe coding practices.

---

## Q50. What is DAST?

DAST means Dynamic Application Security Testing.

It tests an application while it is running.

Example:

```text
Running Web Application
          |
          v
    Security Scanner
          |
          v
    HTTP Requests
          |
          v
    Analyze Responses
          |
          v
  Identify Vulnerabilities
```

It can help identify issues such as:

- Insecure endpoints.
- Authentication weaknesses.
- Server configuration issues.
- Runtime vulnerabilities.

---

## Q51. What is Dependency Scanning?

Dependency Scanning identifies known vulnerabilities in application dependencies.

Example:

```text
package.json
     |
     v
Dependency Scanner
     |
     v
Check Package Versions
     |
     v
Compare Vulnerability Data
     |
     v
Generate Security Findings
```

This is particularly useful for Node.js applications with many npm dependencies.

---

## Q52. What is Secret Detection?

Secret Detection identifies credentials or sensitive values committed to a repository.

Examples:

- API keys.
- Passwords.
- Access tokens.
- Private keys.

If a secret is exposed:

1. Revoke or rotate it.
2. Investigate potential misuse.
3. Remove it from the current source.
4. Review repository history.
5. Update secure configuration.

Removing an exposed key from the latest commit does not invalidate the old key.

---

## Q53. What is Container Scanning?

Container Scanning checks container images for known vulnerabilities.

Example:

```text
Docker Image
     |
     v
Container Scanner
     |
     v
Inspect OS Packages
     |
     v
Inspect Dependencies
     |
     v
Report Vulnerabilities
```

This helps identify vulnerabilities in:

- Base images.
- Operating-system packages.
- Installed libraries.
- Application dependencies.

---

## Q54. What is GitLab DevSecOps Pipeline?

A DevSecOps pipeline integrates security into the development process.

Example:

```text
Code Commit
     |
     v
Build
     |
     v
Unit Tests
     |
     v
SAST
     |
     v
Dependency Scanning
     |
     v
Container Scanning
     |
     v
DAST
     |
     v
Deployment
```

Not every project needs every scanner on every pipeline. The appropriate checks depend on application architecture, risk, GitLab tier, and available integrations.

---

# Section 13: GitLab API Mastery

## Q55. What is GitLab REST API?

GitLab REST API allows applications to interact programmatically with GitLab.

You can:

- Create projects.
- Retrieve project information.
- Create issues.
- Manage Merge Requests.
- Access pipeline information.
- Manage supported repository resources.
- Retrieve job information.

Official documentation:

[GitLab REST API Documentation](https://docs.gitlab.com/api/?utm_source=chatgpt.com)

---

## Q56. How do you retrieve GitLab Project Information?

Example:

```http
GET https://gitlab.com/api/v4/projects/PROJECT_ID
```

The response contains project information.

Example structure:

```json
{
  "id": 123,
  "name": "expense-tracker",
  "path": "expense-tracker",
  "visibility": "private",
  "default_branch": "main"
}
```

The values are illustrative.

---

## Q57. How do you call GitLab API using Node.js?

```javascript
const response = await fetch(
    "https://gitlab.com/api/v4/projects/PROJECT_ID",
    {
        headers: {
            "PRIVATE-TOKEN": process.env.GITLAB_TOKEN
        }
    }
);

if (!response.ok) {
    throw new Error(`GitLab API error: ${response.status}`);
}

const project = await response.json();

console.log({
    name: project.name,
    visibility: project.visibility,
    defaultBranch: project.default_branch
});
```

For production applications, use the authentication method and token type appropriate for the operation. Avoid exposing tokens in frontend code.

---

## Q58. What is GitLab API Authentication?

GitLab supports different authentication approaches, including:

- Personal Access Tokens.
- Project Access Tokens.
- Group Access Tokens.
- OAuth tokens.
- CI job tokens, for supported operations.

The correct choice depends on the integration and required permissions.

### Token Comparison

| Token | Typical Use |
|---|---|
| Personal Access Token | Access associated with a user |
| Project Access Token | Automation scoped to a project |
| Group Access Token | Automation scoped to a group |
| CI Job Token | Authentication from CI jobs for supported operations |
| OAuth Token | Application access authorized by a user |

Use the narrowest practical permissions and rotate credentials when necessary.

---

# Section 14: GitLab CLI

## Q59. What is GitLab CLI?

GitLab CLI (`glab`) is a command-line tool for interacting with GitLab.

Official repository:

[GitLab CLI – glab](https://gitlab.com/gitlab-org/cli?utm_source=chatgpt.com)

It supports operations involving:

- Projects.
- Merge Requests.
- Issues.
- CI/CD pipelines.
- Releases.
- Repository information.

### Check Installation

```bash
glab --version
```

Authenticate:

```bash
glab auth login
```

Check authentication:

```bash
glab auth status
```

---

## Q60. How do you manage Merge Requests using GitLab CLI?

Create a Merge Request:

```bash
glab mr create
```

List Merge Requests:

```bash
glab mr list
```

View a Merge Request:

```bash
glab mr view
```

Approve a Merge Request:

```bash
glab mr approve
```

Merge a Merge Request:

```bash
glab mr merge
```

Exact command options can vary by CLI version. Use `glab mr --help` to inspect supported arguments.

---

## Q61. How do you manage GitLab Issues using CLI?

Create an issue:

```bash
glab issue create
```

List issues:

```bash
glab issue list
```

View an issue:

```bash
glab issue view
```

Close an issue:

```bash
glab issue close
```

---

## Q62. How do you inspect GitLab Pipelines using CLI?

List pipelines:

```bash
glab pipeline list
```

View a pipeline:

```bash
glab pipeline view
```

Retry a pipeline:

```bash
glab pipeline retry
```

Cancel a pipeline:

```bash
glab pipeline cancel
```

Check job logs:

```bash
glab ci trace JOB_ID
```

---

# Section 15: GitLab Self-Managed Architecture

## Q63. What is GitLab Self-Managed Architecture?

GitLab Self-Managed can be deployed on infrastructure controlled by your organization.

A typical architecture may include:

```text
             Users
               |
               v
         Load Balancer
               |
               v
          GitLab Server
               |
       -------------------
       |        |        |
       v        v        v
   Database  Storage  Background
                        Jobs
               |
               v
          GitLab Runners
               |
               v
        Build and Deploy
```

Larger installations may separate application components, databases, object storage, and runners.

---

## Q64. What is GitLab Omnibus?

GitLab Omnibus is a distribution that packages GitLab components and their configuration into a simplified installation and management system.

It helps administrators install and maintain GitLab without manually assembling every component.

Official installation documentation:

[GitLab Installation Documentation](https://docs.gitlab.com/install/?utm_source=chatgpt.com)

---

## Q65. What is GitLab Backup?

A GitLab backup protects important GitLab data against failures or accidental deletion.

Depending on installation type and architecture, backup planning may include:

- Git repositories.
- Database.
- Uploads.
- Artifacts.
- LFS objects.
- Container Registry data.
- Configuration and secrets.

**Important:** A backup is useful only if it can be restored successfully.

Organizations should regularly test restoration procedures and maintain backups separately from the primary infrastructure.

---

## Q66. What is GitLab Upgrade Management?

GitLab upgrades involve updating the installed GitLab version.

Important considerations:

1. Review supported upgrade paths.
2. Read release notes.
3. Verify system requirements.
4. Back up important data.
5. Follow required intermediate upgrade steps.
6. Perform the upgrade.
7. Verify application health.
8. Test repository and CI/CD operations.

Do not assume every version can be upgraded directly to every newer version.

---

# Section 16: GitLab vs GitHub – Advanced Comparison

| Feature | GitLab | GitHub |
|---|---|---|
| Version Control | Git | Git |
| Repository Hosting | Yes | Yes |
| Code Review | Merge Requests | Pull Requests |
| CI/CD | GitLab CI/CD | GitHub Actions |
| Pipeline Configuration | `.gitlab-ci.yml` | YAML workflow files |
| Runner | GitLab Runner | GitHub-hosted or self-hosted runners |
| Issue Tracking | Yes | Yes |
| Project Management | GitLab planning features | GitHub Projects |
| Container Registry | Integrated | GitHub Container Registry |
| Security | Integrated DevSecOps capabilities | GitHub security ecosystem |
| Self-Managed | Yes | GitHub Enterprise Server |
| API | REST and GraphQL | REST and GraphQL |
| CLI | `glab` | `gh` |

### Which One Should You Choose?

**GitLab can be particularly attractive when:**

- You want an integrated CI/CD platform.
- Your organization values a unified DevSecOps workflow.
- You need self-managed deployment.
- You want tightly integrated repository, pipeline, and security workflows.

**GitHub can be particularly attractive when:**

- You work extensively with open-source projects.
- Your development ecosystem is centered around GitHub.
- You use GitHub Actions and related integrations.
- You want to leverage GitHub's developer collaboration ecosystem.

Both platforms are capable of supporting professional software development.

---

# Section 17: Complete Practical GitLab Project

Now let's design a complete CI/CD workflow for a full-stack Expense Tracker.

### Technology Stack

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
GitLab

CI/CD:
GitLab CI/CD

Containerization:
Docker
```

## Step 1: Create the Repository

Create:

```text
expense-tracker
```

## Step 2: Project Structure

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
│   ├── package.json
│   └── package-lock.json
│
├── docker-compose.yml
├── .gitlab-ci.yml
├── .gitignore
└── README.md
```

## Step 3: Create a Branching Strategy

```text
main
 |
 ├── feature/authentication
 |
 ├── feature/expense-management
 |
 ├── feature/dashboard
 |
 └── bugfix/expense-calculation
```

Developers create Merge Requests for integration.

## Step 4: Configure CI/CD Pipeline

Create `.gitlab-ci.yml`:

```yaml
stages:
  - test
  - build

default:
  image: node:22

frontend_test:
  stage: test

  script:
    - cd frontend
    - npm ci
    - npm test

backend_test:
  stage: test

  script:
    - cd backend
    - npm ci
    - npm test

frontend_build:
  stage: build

  script:
    - cd frontend
    - npm ci
    - npm run build

  needs:
    - frontend_test

backend_build:
  stage: build

  script:
    - cd backend
    - npm ci
    - npm run build

  needs:
    - backend_test
```

This example assumes that both applications have working test scripts and build scripts.

If your backend does not require a build step, replace that job with an appropriate validation step.

## Step 5: Configure Variables

Add variables through:

```text
Settings
  → CI/CD
    → Variables
```

Example:

```text
MONGODB_URI
JWT_SECRET
DEPLOYMENT_TOKEN
```

Use protected and environment-scoped settings where appropriate.

## Step 6: Configure Environments

Create:

```text
Development
Staging
Production
```

## Step 7: Configure Production Deployment

Example:

```yaml
deploy_production:
  stage: deploy

  script:
    - echo "Deploying Expense Tracker"

  environment:
    name: production
    url: https://example.com

  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual
```

This is a deployment placeholder. A real deployment job must invoke your hosting provider's deployment process and securely authenticate.

## Step 8: Configure Merge Request Approvals

Configure project-level Merge Request policies according to your team's requirements.

For example:

- Require one or two approvals.
- Require successful pipelines.
- Restrict direct pushes to main.
- Require resolved discussions.

Availability of particular approval and governance features depends on your GitLab plan.

## Step 9: Configure Security

Enable the relevant security capabilities for your project:

- SAST.
- Dependency Scanning.
- Secret Detection.
- Container Scanning.
- DAST, where applicable.

## Step 10: Monitor the Pipeline

Navigate to:

```text
Build
  → Pipelines
```

Inspect:

- Pipeline status.
- Job logs.
- Failed commands.
- Execution time.
- Artifacts.
- Deployment status.

---

# Section 18: GitLab Troubleshooting

These are common issues you should know how to diagnose.

| Problem | Possible Cause | Solution |
|---|---|---|
| Pipeline stuck | No eligible runner | Check runner availability and tags |
| Job pending | Runner tags do not match | Correct job or runner tags |
| Docker image pull failure | Invalid image or registry access | Verify image name and authentication |
| `npm ci` failure | Lockfile mismatch or invalid dependencies | Check package-lock.json |
| Pipeline fails at test | Test failure | Inspect job logs |
| Permission denied | Incorrect file permissions or credentials | Verify execution permissions and access |
| Artifact not found | Incorrect artifact path or dependency configuration | Verify artifact paths and job dependencies |
| Deployment failure | Invalid deployment credentials or configuration | Check deployment logs and variables |
| Pipeline not created | Workflow or rules configuration | Inspect `workflow: rules` |
| Secret unavailable | Protected variable or environment scope mismatch | Verify branch and environment protection |

### Useful Debugging Commands

Check GitLab Runner version:

```bash
gitlab-runner --version
```

Check runner status on a Linux system using systemd:

```bash
sudo gitlab-runner status
```

Check runner logs:

```bash
sudo journalctl -u gitlab-runner -f
```

Validate pipeline configuration using GitLab's CI/CD configuration validation tools.

---

# Section 19: Important GitLab Interview Questions

### Basic Questions

1. What is GitLab?
2. What is DevSecOps?
3. What is a GitLab Project?
4. What is a GitLab Group?
5. What is a Subgroup?
6. What is GitLab SaaS?
7. What is GitLab Self-Managed?
8. What is a Merge Request?
9. What is a GitLab Wiki?
10. What is a GitLab Snippet?

### Intermediate Questions

11. What is GitLab CI/CD?
12. What is `.gitlab-ci.yml`?
13. What is a pipeline?
14. What is a stage?
15. What is a job?
16. What is a runner?
17. What is an executor?
18. What is the difference between Shell and Docker executors?
19. What is `before_script`?
20. What is `after_script`?

### Advanced CI/CD Questions

21. What is `needs`?
22. What is `rules`?
23. What is `workflow: rules`?
24. What is `parallel`?
25. What is the difference between cache and artifacts?
26. What are predefined CI/CD variables?
27. What are protected variables?
28. What is a manual job?
29. What is a GitLab Environment?
30. What are Merge Trains?

### Security and DevSecOps Questions

31. What is SAST?
32. What is DAST?
33. What is Dependency Scanning?
34. What is Secret Detection?
35. What is Container Scanning?
36. What is GitLab DevSecOps?
37. How do you protect secrets in GitLab CI/CD?
38. What is a Container Registry?
39. How do you integrate security scanning into a pipeline?
40. How do you troubleshoot a failing GitLab pipeline?

---

# Section 20: Practical Assignments

Complete these exercises to strengthen your understanding.

| No. | Assignment | Objective |
|---|---|---|
| 1 | Create a GitLab account | Platform fundamentals |
| 2 | Create a public project | Repository management |
| 3 | Create a private project | Visibility |
| 4 | Create a GitLab Group | Group management |
| 5 | Create a Subgroup | Organization structure |
| 6 | Add project members | Access management |
| 7 | Create feature branches | Branch management |
| 8 | Create a Merge Request | Collaboration |
| 9 | Review a Merge Request | Code review |
| 10 | Configure MR approvals | Governance |
| 11 | Create `.gitlab-ci.yml` | CI/CD fundamentals |
| 12 | Build a Node.js pipeline | Pipeline implementation |
| 13 | Configure Docker executor | Runner management |
| 14 | Configure cache | Optimization |
| 15 | Upload artifacts | Artifact management |
| 16 | Use pipeline variables | Configuration |
| 17 | Configure protected variables | Security |
| 18 | Create staging environment | Deployment management |
| 19 | Create manual production deployment | Release control |
| 20 | Build and push Docker image | Container Registry |
| 21 | Configure SAST | Security scanning |
| 22 | Configure dependency scanning | Dependency security |
| 23 | Configure Secret Detection | Credential protection |
| 24 | Use GitLab REST API | API integration |
| 25 | Use GitLab CLI | Command-line management |

---

# Phase 94: Final Revision

| Concept | Meaning |
|---|---|
| GitLab | DevSecOps platform |
| Project | Repository and development workspace |
| Group | Organizes projects and members |
| Subgroup | Nested group |
| Merge Request | Proposal to integrate code changes |
| Pipeline | Complete CI/CD execution |
| Stage | Logical pipeline phase |
| Job | Individual unit of pipeline work |
| Runner | Executes CI/CD jobs |
| Executor | Defines job execution environment |
| `.gitlab-ci.yml` | Pipeline configuration |
| `script` | Commands executed by a job |
| `before_script` | Commands executed before the main script |
| `after_script` | Commands executed after the main script |
| `needs` | Defines job dependencies |
| `rules` | Controls job inclusion |
| `workflow: rules` | Controls pipeline creation |
| Cache | Reusable data for optimization |
| Artifacts | Stored job outputs |
| Variables | Pipeline configuration values |
| Protected Variables | Variables restricted by protection rules |
| Environment | Deployment target |
| Manual Job | Job requiring manual execution |
| Container Registry | Stores container images |
| SAST | Static code security analysis |
| DAST | Runtime application security testing |
| Dependency Scanning | Identifies vulnerable dependencies |
| Secret Detection | Identifies exposed credentials |
| GitLab API | Programmatic GitLab interface |
| GitLab CLI | Command-line GitLab interface |
| Self-Managed | GitLab hosted on organization infrastructure |

---

# Phase 94 Completed

You have now studied GitLab from repository management to advanced CI/CD, runners, security scanning, APIs, and self-managed architecture.

You should now understand how a professional team can use GitLab to manage the complete software development and deployment lifecycle.

## Next: Phase 95 – CI/CD Mastery

We will cover:

1. CI/CD Fundamentals from Beginner to Advanced.
2. Continuous Integration vs Continuous Delivery vs Continuous Deployment.
3. CI/CD Architecture.
4. Build Automation.
5. Automated Testing.
6. GitHub Actions vs GitLab CI/CD.
7. Docker-Based CI/CD.
8. CI/CD with Node.js and Next.js.
9. CI/CD with AWS.
10. CI/CD with Vercel and Render.
11. Deployment Strategies.
12. Blue-Green Deployment.
13. Canary Deployment.
14. Rollback Strategies.
15. Pipeline Security.
16. Pipeline Optimization.
17. Production-Grade CI/CD Architecture.
18. Complete End-to-End CI/CD Project.