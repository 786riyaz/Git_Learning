# Phase 48: GitLab Advanced CI/CD – Complete Learning Guide

In Phase 47, we implemented practical GitLab CI/CD pipelines for Node.js, Express.js, and Next.js applications.

We learned:

- YAML configuration.
- Docker images.
- Dependency installation.
- Unit and integration testing.
- Application builds.
- Global and job-level variables.
- `before_script` and `after_script`.
- Branch-specific pipelines.
- Merge Request pipelines.
- Manual jobs.
- Job dependencies using `needs`.
- Artifacts and caching.
- Pipeline debugging.

Now we will explore **Advanced GitLab CI/CD**.

In professional projects, pipelines can become large and complicated. An enterprise application might contain multiple services, environments, teams, and deployment workflows.

Advanced GitLab CI/CD features help organize these workflows, reuse configurations, execute jobs efficiently, and manage complex deployments.

## Topics Covered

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

---

# 1. Understanding Advanced Pipeline Architecture

Let's first understand why advanced CI/CD is necessary.

Suppose you are developing a large application with the following architecture:

```text
                  Expense Tracker
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
          Frontend     Backend     Admin Panel
          Next.js      Express      Next.js
             |           |           |
             v           v           v
          Frontend     Backend     Admin Build
           Build        Build
             |           |
             v           v
           Tests        Tests
             |           |
             +-----+-----+
                   |
                   v
               Deployment
                   |
          +--------+--------+
          |        |        |
          v        v        v
        Dev      Staging  Production
```

A simple pipeline may work for a small application.

However, a large application needs additional capabilities:

- Independent service pipelines.
- Parallel execution.
- Reusable configuration.
- Conditional execution.
- Multiple deployment environments.
- Cross-project dependencies.
- Dynamic pipelines.
- Controlled production deployment.

GitLab provides advanced CI/CD features to handle these requirements.

### Simple vs Advanced Pipelines

| Simple Pipeline | Advanced Pipeline |
|---|---|
| Basic stages and jobs | Complex job dependencies |
| One application | Multiple services and projects |
| Mostly static configuration | Reusable and dynamic configuration |
| Basic testing and building | Advanced testing and deployment |
| Limited parallel execution | DAG and matrix execution |
| Simple deployment | Environment-aware deployment |

---

# 2. Understanding DAG Pipelines

DAG stands for **Directed Acyclic Graph**.

In GitLab CI/CD, DAG pipelines allow jobs to execute according to their dependencies instead of strictly waiting for entire stages to finish.

We previously introduced the `needs` keyword.

Now let's understand it in depth.

## 2.1 Traditional Stage-Based Pipeline

Suppose you have:

```yaml
stages:
  - build
  - test
  - deploy
```

Your jobs:

```yaml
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

test_backend:
  stage: test
  script:
    - echo "Testing backend"

deploy_application:
  stage: deploy
  script:
    - echo "Deploying application"
```

The execution looks like:

```text
             BUILD
           /       \
          v         v
      Frontend    Backend
          |         |
          +----+----+
               |
               v
              TEST
          /       \
         v         v
     Frontend    Backend
         |         |
         +----+----+
              |
              v
            DEPLOY
```

The test stage normally waits for all required build-stage jobs to complete.

## 2.2 DAG Pipeline Using `needs`

Now let's configure dependencies explicitly.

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

test_backend:
  stage: test
  needs:
    - build_backend
  script:
    - echo "Testing backend"

deploy_application:
  stage: deploy
  needs:
    - test_frontend
    - test_backend
  script:
    - echo "Deploying application"
```

### Execution

```text
          BUILD
         /     \
        v       v
   Frontend   Backend
        |       |
        v       v
   Frontend   Backend
      Test      Test
        \       /
         \     /
          v   v
         Deploy
```

Now each test job can start as soon as its own build dependency completes.

The deployment job waits for both test jobs.

### Why Use DAG Pipelines?

- Reduce pipeline execution time.
- Avoid unnecessary waiting.
- Improve parallelism.
- Support independent components.
- Make complex workflows easier to model.

### Important

A DAG pipeline is not necessarily a replacement for stages.

You can still use stages to organize jobs while using `needs` to define their actual execution dependencies.

---

# 3. Understanding `needs` in Depth

The `needs` keyword defines dependencies between jobs.

Basic syntax:

```yaml
job_name:
  needs:
    - another_job
```

### Example 1: Single Dependency

```yaml
build_app:
  stage: build
  script:
    - npm run build

test_app:
  stage: test
  needs:
    - build_app
  script:
    - npm test
```

`test_app` waits for `build_app`.

### Example 2: Multiple Dependencies

```yaml
deploy_app:
  stage: deploy

  needs:
    - build_frontend
    - build_backend
    - run_tests

  script:
    - echo "Deploying application"
```

The deployment job waits for all three dependencies.

### Example 3: Dependencies Across Stages

Jobs can use `needs` to start before all jobs in earlier stages finish.

```yaml
stages:
  - build
  - test

build_frontend:
  stage: build
  script:
    - echo "Build frontend"

build_backend:
  stage: build
  script:
    - echo "Build backend"

test_frontend:
  stage: test
  needs:
    - build_frontend
  script:
    - echo "Test frontend"
```

The frontend test does not need to wait for the backend build.

### Example 4: `needs: []`

An empty needs list means that the job has no job dependencies and can start as soon as the pipeline is created, without waiting for earlier stages.

```yaml
stages:
  - build
  - test

independent_check:
  stage: test
  needs: []
  script:
    - echo "Running independent check"

build_app:
  stage: build
  script:
    - echo "Building application"
```

Here, `independent_check` can start immediately.

### Example 5: Downloading Artifacts From Dependencies

By default, jobs using `needs` download artifacts from the jobs they depend on when artifact downloading is enabled.

You can control this behavior:

```yaml
build_app:
  stage: build
  script:
    - mkdir -p dist
    - echo "Build output" > dist/app.txt

  artifacts:
    paths:
      - dist/

test_app:
  stage: test

  needs:
    - job: build_app
      artifacts: true

  script:
    - cat dist/app.txt
```

Here:

- `build_app` generates an artifact.
- `test_app` depends on `build_app`.
- `artifacts: true` allows it to download that job's artifacts.

To disable artifact downloading from a particular dependency:

```yaml
needs:
  - job: build_app
    artifacts: false
```

### `needs` vs `dependencies`

These keywords are different.

| `needs` | `dependencies` |
|---|---|
| Defines job dependencies | Controls which previous-stage job artifacts are downloaded |
| Enables DAG execution | Does not enable DAG execution |
| Can allow jobs to start earlier | Does not change stage scheduling |
| Can control artifact downloading | Used primarily for artifact selection |

**Important:** Do not combine `needs` and `dependencies` in the same job. Use `needs` with its artifact options when you require DAG execution and artifact selection.

---

# 4. Understanding Parent-Child Pipelines

Parent-child pipelines allow one pipeline to start another pipeline within the same project.

This is useful when a large project contains multiple independent components.

### Example

Suppose your repository contains:

```text
expense-tracker/
│
├── frontend/
│
├── backend/
│
├── admin/
│
└── .gitlab-ci.yml
```

You could define:

- Parent pipeline.
- Frontend child pipeline.
- Backend child pipeline.
- Admin child pipeline.

### Architecture

```text
                  Parent Pipeline
                        |
           +------------+------------+
           |            |            |
           v            v            v
      Frontend       Backend        Admin
       Pipeline      Pipeline      Pipeline
           |            |            |
           v            v            v
        Build         Build         Build
           |            |            |
           v            v            v
        Tests         Tests         Tests
```

Each child pipeline can have its own stages and jobs.

## 4.1 Parent Pipeline Configuration

Create the root `.gitlab-ci.yml`:

```yaml
stages:
  - frontend
  - backend
  - admin

frontend_pipeline:
  stage: frontend

  trigger:
    include:
      - local: frontend/.gitlab-ci.yml

backend_pipeline:
  stage: backend

  trigger:
    include:
      - local: backend/.gitlab-ci.yml

admin_pipeline:
  stage: admin

  trigger:
    include:
      - local: admin/.gitlab-ci.yml
```

## 4.2 Frontend Child Pipeline

Create:

```text
frontend/.gitlab-ci.yml
```

```yaml
stages:
  - build
  - test

build_frontend:
  stage: build
  image: node:22
  script:
    - cd frontend
    - npm ci
    - npm run build

test_frontend:
  stage: test
  image: node:22
  script:
    - cd frontend
    - npm ci
    - npm test
```

**Note:** The `cd frontend` commands above assume the child pipeline executes with the repository root as its working directory. If your actual frontend project is located in that directory, this structure is appropriate.

## 4.3 Backend Child Pipeline

Create:

```text
backend/.gitlab-ci.yml
```

```yaml
stages:
  - build
  - test

build_backend:
  stage: build
  image: node:22
  script:
    - cd backend
    - npm ci
    - npm run build

test_backend:
  stage: test
  image: node:22
  script:
    - cd backend
    - npm ci
    - npm test
```

### Why Use Parent-Child Pipelines?

- Separate frontend and backend workflows.
- Organize large repositories.
- Reduce configuration complexity.
- Allow independent component pipelines.
- Make pipeline visualization easier.

### Important

A parent-child pipeline runs within the same project and is associated with the parent pipeline.

Child pipelines have their own pipeline IDs and execution graphs.

---

# 5. Understanding Multi-Project Pipelines

A multi-project pipeline allows one GitLab project to trigger a pipeline in another GitLab project.

This is useful when different services are maintained in separate repositories.

### Example

Suppose your organization has three repositories:

```text
expense-frontend
expense-backend
expense-admin
```

You want a deployment workflow that coordinates these projects.

### Architecture

```text
       Main Application Project
                  |
                  v
           Backend Project
                  |
                  v
          Frontend Project
                  |
                  v
           Admin Project
```

### Example: Trigger Another Project

```yaml
stages:
  - build
  - deploy

build_application:
  stage: build
  script:
    - echo "Building main application"

trigger_backend:
  stage: deploy

  trigger:
    project: company/expense-backend
    branch: main
```

This creates a downstream pipeline in the specified project.

### What Is the Difference Between Parent-Child and Multi-Project Pipelines?

| Parent-Child Pipeline | Multi-Project Pipeline |
|---|---|
| Same GitLab project | Different GitLab projects |
| Uses child configuration | Triggers another project |
| Useful for monorepos | Useful for multi-repository architectures |
| Child pipeline shares parent project context | Downstream project has its own project context |

### Real-World Example

Suppose your frontend and backend are maintained separately.

When a backend release is ready, its pipeline can trigger another project's deployment or integration pipeline.

### Important

The user or project responsible for triggering a downstream pipeline must have the required permissions in the target project.

---

# 6. Understanding Downstream Pipelines

A downstream pipeline is a pipeline triggered by another pipeline.

The pipeline that triggers it is called the upstream pipeline.

### Architecture

```text
             Upstream Pipeline
                    |
                    v
            Trigger Job
                    |
                    v
            Downstream Pipeline
                    |
                    v
              Execute Jobs
```

There are two important downstream pipeline patterns:

1. Parent-child pipelines.
2. Multi-project pipelines.

### Example

```yaml
trigger_deployment:
  stage: deploy

  trigger:
    project: company/deployment-project
    branch: main
```

The current pipeline triggers a downstream pipeline in another project.

### Waiting for Downstream Results

By default, the trigger job can complete after successfully creating the downstream pipeline.

You can configure it to wait for the downstream pipeline result:

```yaml
trigger_deployment:
  stage: deploy

  trigger:
    project: company/deployment-project
    branch: main
    strategy: mirror
```

With `strategy: mirror`, the trigger job mirrors the downstream pipeline's status.

This is useful when the upstream pipeline should reflect the downstream pipeline's outcome.

**Note:** `strategy: mirror` is supported in current GitLab versions; older configurations may use `strategy: depend`.

### Why Is This Useful?

Suppose your application pipeline triggers a deployment pipeline.

You want the main pipeline to report failure if deployment fails.

Mirroring the downstream pipeline status helps achieve that.

---

# 7. Understanding Pipeline Triggers

GitLab supports several ways to start pipelines.

Common methods include:

- Push events.
- Merge Request events.
- Scheduled pipelines.
- Manual pipeline execution.
- API requests.
- Pipeline trigger tokens.
- Downstream pipeline triggers.

### 7.1 Trigger Through Git Push

```bash
git push origin main
```

A matching push pipeline can start.

### 7.2 Trigger Through the GitLab UI

You can manually create a pipeline from the GitLab interface.

General navigation:

```text
Build → Pipelines → New pipeline
```

Select a branch or tag and provide any required variables.

### 7.3 Trigger Through API

External systems can start pipelines using GitLab's API.

For example, an external deployment system might trigger a pipeline after publishing a package.

### 7.4 Trigger Token

GitLab supports pipeline trigger tokens.

These can be used to trigger pipelines through a trigger API endpoint.

Example using a trigger token:

```bash
curl --request POST \
  --form token="$TRIGGER_TOKEN" \
  --form ref="main" \
  "https://gitlab.com/api/v4/projects/PROJECT_ID/trigger/pipeline"
```

Replace:

- `TRIGGER_TOKEN` with your securely stored trigger token.
- `PROJECT_ID` with your actual project ID.

Do not hardcode the token into scripts committed to Git.

### Trigger Token vs Personal Access Token

| Trigger Token | Personal Access Token |
|---|---|
| Designed to trigger pipelines | Provides broader API access according to scopes |
| More focused capability | Can access multiple permitted API operations |
| Useful for external automation | Useful for broader API integrations |

Use the narrowest credential appropriate for the task.

---

# 8. Understanding Dynamic Child Pipelines

A dynamic child pipeline is a child pipeline whose configuration is generated during an earlier job.

This is useful when the pipeline structure depends on generated information.

### Example Scenario

Suppose your repository contains 20 microservices.

You do not want to execute all service pipelines on every change.

Instead, a script identifies changed services and generates a pipeline configuration containing only the required jobs.

### Architecture

```text
             Parent Pipeline
                    |
                    v
          Generate Pipeline YAML
                    |
                    v
            Save Generated File
                    |
                    v
             Trigger Child
                    |
                    v
          Execute Generated Jobs
```

### Step 1: Generate Pipeline Configuration

Create:

```text
generate-pipeline.sh
```

Example:

```bash
#!/bin/bash

cat > generated-child.yml <<'EOF'
stages:
  - build

build_backend:
  stage: build
  image: node:22
  script:
    - cd backend
    - npm ci
    - npm run build
EOF
```

### Step 2: Configure Parent Pipeline

In `.gitlab-ci.yml`:

```yaml
stages:
  - generate
  - child

generate_config:
  stage: generate

  script:
    - bash generate-pipeline.sh

  artifacts:
    paths:
      - generated-child.yml

run_dynamic_child:
  stage: child

  trigger:
    include:
      - artifact: generated-child.yml
        job: generate_config
```

### What Happens?

1. The parent pipeline runs `generate_config`.
2. The script creates `generated-child.yml`.
3. GitLab stores the generated YAML as an artifact.
4. The trigger job reads that artifact.
5. GitLab creates the child pipeline from the generated configuration.

### Why Use Dynamic Child Pipelines?

- Microservice architectures.
- Large monorepos.
- Conditional build generation.
- Dynamic test environments.
- Automatically generated deployment workflows.

### Important

Generated pipeline YAML must still be valid GitLab CI/CD configuration.

Do not generate pipeline configurations from untrusted input without proper validation.

---

# 9. Understanding Reusable Pipeline Configuration

In large projects, many jobs share similar configurations.

For example:

```yaml
test_frontend:
  image: node:22
  script:
    - npm ci
    - npm test

test_backend:
  image: node:22
  script:
    - npm ci
    - npm test

test_admin:
  image: node:22
  script:
    - npm ci
    - npm test
```

There is unnecessary repetition.

GitLab supports several mechanisms for reusable configuration:

- YAML anchors.
- `extends`.
- `include`.
- Hidden jobs.

These help reduce duplication and make pipelines easier to maintain.

---

# 10. Understanding YAML Anchors

YAML anchors allow you to define reusable YAML structures.

You can reference them using aliases.

### Example

```yaml
.node_defaults: &node_defaults
  image: node:22
  before_script:
    - npm ci

test_frontend:
  <<: *node_defaults
  stage: test
  script:
    - npm test

test_backend:
  <<: *node_defaults
  stage: test
  script:
    - npm test
```

### Understanding the Syntax

**Define an anchor:**

```yaml
.node_defaults: &node_defaults
```

Here:

- `&node_defaults` defines an anchor.
- `.node_defaults` is a hidden job-style key used to hold the reusable configuration.

**Reuse the anchor:**

```yaml
<<: *node_defaults
```

Here:

- `*node_defaults` references the anchor.
- `<<` merges the referenced mapping into the current mapping.

### Benefits

- Reduce repeated configuration.
- Improve readability.
- Maintain consistent job settings.
- Simplify pipeline changes.

### Important

YAML anchors are a YAML feature.

They work within the YAML document where they are defined. They are not a general cross-file configuration mechanism.

For reusable configuration across files, use GitLab `include`.

---

# 11. Understanding `extends`

GitLab provides `extends` to reuse configuration from another job.

It is commonly used with hidden jobs.

### Example

```yaml
.node_template:
  image: node:22

  before_script:
    - npm ci

test_frontend:
  extends: .node_template

  stage: test

  script:
    - npm test

test_backend:
  extends: .node_template

  stage: test

  script:
    - npm test
```

### Understanding

```yaml
.node_template:
```

This is a hidden job because its name begins with a dot.

It acts as a reusable template.

```yaml
extends: .node_template
```

This tells GitLab to inherit configuration from the template.

### Multiple Parents

GitLab also supports extending multiple jobs.

```yaml
.base_template:
  image: node:22

.test_template:
  before_script:
    - npm ci

test_application:
  extends:
    - .base_template
    - .test_template

  stage: test

  script:
    - npm test
```

### Important

GitLab merges inherited configuration using its own rules.

Some values are merged, while others are replaced.

For example, arrays such as `script` and `before_script` should not be assumed to concatenate automatically when using `extends`.

Always inspect the resulting configuration when inheritance becomes complex.

---

# 12. Understanding `include`

The `include` keyword allows you to reuse CI/CD configuration from other files.

This is useful when your project has multiple pipeline configuration files.

### Example Project Structure

```text
expense-tracker/
│
├── .gitlab-ci.yml
│
└── ci/
    ├── build.yml
    ├── test.yml
    └── deploy.yml
```

### Main `.gitlab-ci.yml`

```yaml
include:
  - local: 'ci/build.yml'
  - local: 'ci/test.yml'
  - local: 'ci/deploy.yml'
```

Now the main pipeline includes configuration from three files.

### Example: `ci/build.yml`

```yaml
stages:
  - build

build_application:
  stage: build
  image: node:22
  script:
    - npm ci
    - npm run build
```

### Example: `ci/test.yml`

```yaml
stages:
  - test

run_tests:
  stage: test
  image: node:22
  script:
    - npm ci
    - npm test
```

### Example: `ci/deploy.yml`

```yaml
stages:
  - deploy

deploy_application:
  stage: deploy
  script:
    - echo "Deployment configuration"
```

**Important:** The main pipeline should define the complete intended stage order. For example, `stages: [build, test, deploy]`. The included configurations contribute jobs to those stages.

### Types of Includes

| Include Type | Purpose |
|---|---|
| `local` | Include a file from the same repository |
| `project` | Include configuration from another GitLab project |
| `remote` | Include configuration from an external URL |
| `template` | Include a GitLab-provided CI/CD template |
| `component` | Include a CI/CD component where supported |

### Example: Include From Another Project

```yaml
include:
  - project: 'company/ci-templates'
    ref: main
    file: '/templates/node.yml'
```

This imports configuration from another project.

### Why Use Includes?

- Share common pipeline configurations.
- Maintain reusable templates.
- Standardize CI/CD across teams.
- Reduce duplication.
- Separate pipeline responsibilities.

### Security Consideration

External and cross-project configuration should be reviewed and version-pinned where appropriate.

Using an unpinned branch such as `main` means the included configuration can change without a commit to your project.

---

# 13. Understanding Hidden Jobs

A hidden job is a job whose name starts with a dot.

Example:

```yaml
.test_template:
  image: node:22
  before_script:
    - npm ci
```

GitLab does not execute it as a normal job.

Instead, it can serve as a configuration template.

### Example

```yaml
stages:
  - test

.test_template:
  image: node:22

  before_script:
    - npm ci

unit_tests:
  extends: .test_template
  stage: test
  script:
    - npm run test:unit

integration_tests:
  extends: .test_template
  stage: test
  script:
    - npm run test:integration
```

### Why Use Hidden Jobs?

- Create templates.
- Share configuration.
- Avoid repeated settings.
- Standardize execution environments.

### Hidden Jobs vs Normal Jobs

| Hidden Job | Normal Job |
|---|---|
| Name starts with `.` | Name does not start with `.` |
| Not executed as a regular job | Executed when included in a pipeline |
| Often used as a template | Performs actual work |
| Commonly used with `extends` | Can extend hidden jobs |

---

# 14. Understanding Parallel Jobs

GitLab allows jobs to run in parallel.

We already saw that jobs in the same stage can run concurrently.

Now let's look at the `parallel` keyword.

### Example

```yaml
test_application:
  stage: test

  parallel: 3

  script:
    - echo "Running parallel job $CI_NODE_INDEX"
```

GitLab creates three parallel instances of the job.

They receive different values for:

```text
CI_NODE_INDEX
CI_NODE_TOTAL
```

Example:

```text
Job 1: CI_NODE_INDEX=1
Job 2: CI_NODE_INDEX=2
Job 3: CI_NODE_INDEX=3
```

All three jobs can execute independently.

### Why Use Parallel Jobs?

- Run tests faster.
- Divide large test suites.
- Perform independent checks simultaneously.
- Reduce overall pipeline duration.

### Important

Parallel jobs do not automatically split your test suite.

Your scripts must use the parallel-job variables or another sharding mechanism to divide the workload correctly.

---

# 15. Understanding Matrix Builds

A matrix build allows one job definition to execute with multiple combinations of variables.

This is useful when testing an application against multiple versions or configurations.

### Example

Suppose you want to test your application against Node.js 20 and Node.js 22.

Without a matrix:

```yaml
test_node_20:
  image: node:20
  script:
    - npm ci
    - npm test

test_node_22:
  image: node:22
  script:
    - npm ci
    - npm test
```

This duplicates configuration.

### Using `parallel:matrix`

```yaml
test_application:
  stage: test

  parallel:
    matrix:
      - NODE_VERSION:
          - "20"
          - "22"

  image: node:$NODE_VERSION

  script:
    - node --version
    - npm ci
    - npm test
```

GitLab creates separate job instances using the matrix values.

### Multiple Matrix Variables

```yaml
test_application:
  stage: test

  parallel:
    matrix:
      - NODE_VERSION:
          - "20"
          - "22"
        ENVIRONMENT:
          - "development"
          - "production"

  image: node:$NODE_VERSION

  script:
    - echo "Node version: $NODE_VERSION"
    - echo "Environment: $ENVIRONMENT"
    - npm ci
    - npm test
```

This creates four combinations:

| Job | Node Version | Environment |
|---|---|---|
| 1 | 20 | development |
| 2 | 20 | production |
| 3 | 22 | development |
| 4 | 22 | production |

### Why Use Matrix Builds?

- Test multiple Node.js versions.
- Test different operating systems with appropriate Runner configuration.
- Test multiple database versions.
- Validate multiple environment combinations.
- Reduce duplicated YAML.

---

# 16. Understanding Conditional Execution

Sometimes jobs should execute only under specific conditions.

Examples:

- Run tests only when application code changes.
- Deploy only from the main branch.
- Run documentation checks only when documentation changes.
- Execute security checks for release branches.

GitLab provides conditional execution features, especially `rules`.

### Example: Branch Condition

```yaml
deploy_production:
  stage: deploy

  script:
    - echo "Deploying production"

  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
```

### Example: Tag Condition

```yaml
release_application:
  stage: deploy

  script:
    - echo "Creating release"

  rules:
    - if: '$CI_COMMIT_TAG'
```

This job is included when the pipeline is associated with a Git tag.

### Example: File Changes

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

The job is included when matching frontend files change, subject to the pipeline type and GitLab's `rules:changes` comparison behavior.

### Why Use Conditional Execution?

- Avoid unnecessary jobs.
- Reduce pipeline time.
- Separate deployment workflows.
- Run relevant tests only.
- Improve resource utilization.

---

# 17. Understanding Advanced `rules`

The `rules` keyword is more powerful than simple branch conditions.

It supports:

- `if`
- `changes`
- `exists`
- `when`
- `allow_failure`
- `variables`

### Example 1: Branch and Manual Execution

```yaml
deploy_production:
  stage: deploy

  script:
    - echo "Deploying production"

  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual
      allow_failure: false
```

The job appears as a blocking manual action in a matching pipeline.

### Example 2: Run When Backend Changes

```yaml
backend_tests:
  stage: test

  script:
    - cd backend
    - npm ci
    - npm test

  rules:
    - changes:
        - backend/**/*
```

### Example 3: Run Only When a File Exists

```yaml
documentation_check:
  stage: test

  script:
    - echo "Checking documentation"

  rules:
    - exists:
        - README.md
```

### Example 4: Combine Conditions

```yaml
deploy_production:
  stage: deploy

  script:
    - echo "Production deployment"

  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      changes:
        - backend/**/*
      when: manual
```

The rule matches when the branch condition and file-change condition are both satisfied.

### Important: Rule Evaluation Order

GitLab evaluates rules from top to bottom.

The first matching rule determines the job's behavior.

Example:

```yaml
test_app:
  stage: test

  script:
    - npm test

  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: always

    - when: never
```

The second rule acts as a fallback when the first does not match.

### `rules` vs `only/except`

Modern GitLab configurations generally prefer `rules`.

| `rules` | `only/except` |
|---|---|
| Flexible conditional configuration | Older job-selection syntax |
| Supports multiple conditions | More limited |
| Supports `if`, `changes`, `exists` | Does not provide the same flexibility |
| Recommended for modern configurations | Legacy approach |

---

# 18. Understanding GitLab Environments

An environment represents a deployment target.

Examples:

```text
development
staging
production
```

Suppose your Expense Tracker application is deployed to three environments.

| Environment | Purpose |
|---|---|
| Development | Internal development and testing |
| Staging | Pre-production validation |
| Production | Live application |

GitLab allows you to associate deployment jobs with environments.

### Example

```yaml
deploy_staging:
  stage: deploy

  script:
    - echo "Deploying to staging"

  environment:
    name: staging
    url: https://staging.example.com
```

### Production Environment

```yaml
deploy_production:
  stage: deploy

  script:
    - echo "Deploying to production"

  environment:
    name: production
    url: https://example.com

  when: manual
```

### Why Use Environments?

- Track deployments.
- View deployment history.
- Separate application environments.
- Configure environment-specific variables.
- Support deployment approvals and protections where available.

### Environment vs CI/CD Variable

These are different concepts.

| Environment | CI/CD Variable |
|---|---|
| Represents a deployment target | Stores configuration values |
| Example: staging | Example: `DATABASE_URL` |
| Tracks deployment history | Provides values to jobs |
| Can have a URL | Can have environment scope |

### Environment-Scoped Variables

You can configure variables for particular environments.

Example:

| Variable | Environment Scope | Value |
|---|---|---|
| `API_URL` | development | Development API |
| `API_URL` | staging | Staging API |
| `API_URL` | production | Production API |

This helps keep environment configuration separate.

---

# 19. Understanding Deployment Strategies

A deployment strategy defines how a new application version is released.

Let's explore four common strategies.

## 19.1 Recreate Deployment

In a recreate deployment, the old application version is stopped before the new version is started.

```text
Old Version Running
        |
        v
Old Version Stopped
        |
        v
New Version Started
        |
        v
Application Available
```

**Advantages:**

- Simple to implement.
- Easy to understand.

**Disadvantages:**

- Can cause downtime.
- Not ideal for applications requiring continuous availability.

## 19.2 Rolling Deployment

In a rolling deployment, application instances are updated gradually.

```text
Instance 1 → New Version
Instance 2 → Old Version
Instance 3 → Old Version
```

Then:

```text
Instance 1 → New Version
Instance 2 → New Version
Instance 3 → Old Version
```

Finally:

```text
Instance 1 → New Version
Instance 2 → New Version
Instance 3 → New Version
```

**Advantages:**

- Reduces downtime.
- Updates instances gradually.
- Useful for distributed applications.

**Disadvantages:**

- Old and new versions may temporarily run together.
- Requires compatibility between versions.

## 19.3 Blue-Green Deployment

Blue-Green deployment maintains two environments.

- Blue = Current production version.
- Green = New version.

Example:

```text
             Traffic
                |
                v
          Load Balancer
                |
         +------+------+
         |             |
         v             v
       Blue           Green
    Old Version    New Version
```

Initially, traffic goes to Blue.

After validating Green, traffic switches to Green.

```text
Before:

Traffic → Blue

After:

Traffic → Green
```

**Advantages:**

- Fast traffic switching.
- Easier rollback.
- Can reduce downtime.

**Disadvantages:**

- Requires additional infrastructure.
- Database compatibility must be considered.

## 19.4 Canary Deployment

A canary deployment releases a new version to a small percentage of users first.

Example:

```text
95% Traffic → Old Version
 5% Traffic → New Version
```

If the new version performs well, traffic gradually increases.

```text
80% Old / 20% New
       |
       v
50% Old / 50% New
       |
       v
100% New
```

**Advantages:**

- Limits initial exposure.
- Helps identify production issues.
- Supports gradual rollout.

**Disadvantages:**

- Requires traffic management.
- Monitoring is essential.
- More complicated than a simple deployment.

### Deployment Strategy Comparison

| Strategy | Main Idea | Rollback |
|---|---|---|
| Recreate | Stop old, start new | Restart old version |
| Rolling | Gradually update instances | Roll back updated instances |
| Blue-Green | Switch between two environments | Switch traffic back |
| Canary | Gradually expose users to new version | Route traffic away from new version |

### Important

GitLab provides deployment orchestration and environment tracking, but the actual deployment strategy is implemented using your infrastructure, deployment tools, scripts, or platform.

---

# 20. Understanding Review Apps

A Review App is a temporary environment where developers and reviewers can test a feature before merging it.

Suppose a developer creates:

```text
feature/expense-filtering
```

You can automatically deploy this branch to a temporary URL.

Example:

```text
https://review-123.example.com
```

A reviewer can open the URL and test the feature.

### Architecture

```text
Developer Creates Branch
          |
          v
       Push Code
          |
          v
      GitLab Pipeline
          |
          v
      Build Application
          |
          v
    Deploy Review App
          |
          v
   Share Preview URL
          |
          v
       Code Review
```

### Example Configuration

```yaml
deploy_review:
  stage: deploy

  script:
    - echo "Deploying review application"

  environment:
    name: review/$CI_COMMIT_REF_SLUG
    url: https://review-$CI_COMMIT_REF_SLUG.example.com
    on_stop: stop_review
    auto_stop_in: 1 week

  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
```

### Stop Review App

```yaml
stop_review:
  stage: deploy

  script:
    - echo "Stopping review application"

  environment:
    name: review/$CI_COMMIT_REF_SLUG
    action: stop

  when: manual

  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
      when: manual
```

### Important

These commands demonstrate the GitLab environment lifecycle configuration.

A real Review App also requires:

- A deployment mechanism.
- A hosting environment.
- A unique URL or routing configuration.
- Cleanup logic.
- Appropriate access controls.

The `on_stop` setting connects the environment to its stop job. The stop job must use a matching environment name.

### Why Are Review Apps Useful?

- Test features before merging.
- Share previews with stakeholders.
- Validate UI changes.
- Reduce review misunderstandings.
- Test isolated feature environments.

---

# 21. Understanding Resource Groups

Suppose two developers trigger production deployment simultaneously.

Both deployment jobs attempt to update the same production environment.

This can create problems.

GitLab provides `resource_group` to control concurrent execution of jobs sharing the same resource group.

### Example

```yaml
deploy_production:
  stage: deploy

  script:
    - echo "Deploying to production"

  resource_group: production
```

All jobs using the same resource group are serialized.

### Example

```yaml
deploy_staging:
  stage: deploy
  resource_group: staging
  script:
    - echo "Deploying staging"

deploy_production:
  stage: deploy
  resource_group: production
  script:
    - echo "Deploying production"
```

These use separate resource groups.

They do not block one another merely because both are deployment jobs.

### Why Use Resource Groups?

- Prevent simultaneous deployments to the same environment.
- Protect shared infrastructure.
- Avoid conflicting database migrations.
- Control access to shared resources.

### Important

Resource groups coordinate jobs across pipelines in the same project that use the same resource group.

They do not automatically provide a global lock across unrelated GitLab projects.

---

# 22. Understanding Interruptible Jobs

Suppose a developer pushes five commits quickly.

GitLab starts a pipeline for each commit.

However, older pipelines may become unnecessary when newer commits are pushed.

GitLab supports `interruptible` to indicate whether a running job can be canceled when a newer pipeline makes the older pipeline redundant under applicable auto-cancel settings.

### Example

```yaml
test_application:
  stage: test

  interruptible: true

  script:
    - npm ci
    - npm test
```

### Non-Interruptible Job

```yaml
deploy_production:
  stage: deploy

  interruptible: false

  script:
    - echo "Production deployment"
```

### Why Use Interruptible Jobs?

- Avoid wasting Runner resources.
- Cancel obsolete testing jobs.
- Improve pipeline efficiency.
- Reduce unnecessary execution.

### Important

The `interruptible` keyword alone does not automatically cancel older pipelines.

It works together with applicable pipeline auto-cancel configuration.

Be careful with deployment and data-modification jobs. Canceling them halfway through can leave infrastructure in an inconsistent state.

---

# 23. Understanding Retry and Timeout

Sometimes jobs fail due to temporary problems.

Examples:

- Network issues.
- Temporary package registry problems.
- External service unavailability.
- Infrastructure instability.

GitLab provides `retry` to rerun failed jobs under configured conditions.

## 23.1 Retry

Example:

```yaml
install_dependencies:
  stage: install

  script:
    - npm ci

  retry: 2
```

This configures up to two retries after the initial attempt for retryable failures.

### Retry Only Certain Failure Types

```yaml
test_application:
  stage: test

  script:
    - npm test

  retry:
    max: 2
    when:
      - runner_system_failure
      - stuck_or_timeout_failure
```

This retries only the specified failure types.

### Important

Do not automatically retry every application test failure.

If the code contains a real bug, retrying the test will not fix it.

Use retries for failures that may be temporary or infrastructure-related.

## 23.2 Timeout

A timeout defines the maximum time a job is allowed to run.

Example:

```yaml
build_application:
  stage: build

  script:
    - npm run build

  timeout: 20 minutes
```

If the job exceeds the configured timeout, GitLab terminates it.

### Why Use Timeout?

- Prevent jobs from running indefinitely.
- Detect stuck processes.
- Control Runner usage.
- Improve pipeline predictability.

### Retry vs Timeout

| Retry | Timeout |
|---|---|
| Re-executes eligible failed jobs | Limits job execution duration |
| Handles selected failure conditions | Prevents excessive runtime |
| Can recover from temporary errors | Stops jobs exceeding allowed time |

---

# 24. Understanding Advanced Artifact Management

Artifacts are used to preserve and transfer job outputs.

Let's explore additional artifact options.

### 24.1 Artifact Paths

```yaml
build_application:
  stage: build

  script:
    - npm run build

  artifacts:
    paths:
      - dist/
```

Stores the `dist/` directory.

### 24.2 Artifact Expiration

```yaml
artifacts:
  paths:
    - dist/

  expire_in: 7 days
```

Retains artifacts for the configured duration, subject to GitLab settings.

### 24.3 Artifact Reports

GitLab can display supported reports in the user interface.

For example, JUnit test reports:

```yaml
run_tests:
  stage: test

  script:
    - npm test

  artifacts:
    when: always

    reports:
      junit: reports/junit.xml
```

The test command must actually generate:

```text
reports/junit.xml
```

Otherwise, GitLab will not have a valid report to display.

### 24.4 Artifact When

You can configure when artifacts are uploaded.

```yaml
artifacts:
  when: always
  paths:
    - test-results/
```

Common values include:

- `on_success`
- `on_failure`
- `always`

By default, ordinary artifacts are generally uploaded on successful jobs.

### 24.5 Passing Artifacts Between Jobs

```yaml
stages:
  - build
  - deploy

build_application:
  stage: build

  script:
    - mkdir -p dist
    - echo "Application build" > dist/app.txt

  artifacts:
    paths:
      - dist/

deploy_application:
  stage: deploy

  needs:
    - job: build_application
      artifacts: true

  script:
    - cat dist/app.txt
    - echo "Deploying application"
```

The deployment job receives the build artifact.

### Important

Artifacts and caches are different storage mechanisms.

Do not use cache as the only way to transfer required build output between jobs.

---

# 25. Understanding Advanced Caching

Caching helps improve pipeline execution time.

Let's look at more advanced caching strategies.

### 25.1 Cache Based on Lockfile

```yaml
cache:
  key:
    files:
      - package-lock.json

  paths:
    - .npm/
```

The cache key changes when the lockfile changes.

### 25.2 Different Cache Keys for Different Environments

```yaml
test_development:
  stage: test

  cache:
    key: "npm-development"
    paths:
      - .npm/

  script:
    - npm ci --cache .npm
    - npm test
```

### 25.3 Cache Policy

GitLab supports cache policies.

Common options:

| Policy | Meaning |
|---|---|
| `pull-push` | Download cache and upload updates |
| `pull` | Download cache only |
| `push` | Upload cache without downloading it first |

Example:

```yaml
install_dependencies:
  stage: install

  cache:
    key:
      files:
        - package-lock.json

    paths:
      - .npm/

    policy: pull-push

  script:
    - npm ci --cache .npm --prefer-offline
```

Another job can use:

```yaml
test_application:
  stage: test

  cache:
    key:
      files:
        - package-lock.json

    paths:
      - .npm/

    policy: pull

  script:
    - npm ci --cache .npm --prefer-offline
    - npm test
```

### Why Use `pull`?

The test job downloads the existing cache but does not upload an updated copy.

This can reduce unnecessary cache writes.

### Important

A cache can be unavailable or replaced.

Always ensure your pipeline remains correct even when no cache exists.

---

# 26. Understanding Pipeline Optimization

A slow pipeline reduces development productivity.

Let's understand practical optimization techniques.

### 26.1 Run Independent Jobs in Parallel

Instead of:

```text
Test Frontend → Test Backend → Lint
```

Use independent jobs in the same stage:

```text
          Test Stage
          /    |    \
         v     v     v
    Frontend Backend Lint
```

### 26.2 Use DAG Dependencies

Use `needs` to avoid unnecessary stage waiting.

### 26.3 Cache Dependencies

Reuse npm package data.

### 26.4 Use Appropriate Docker Images

Avoid unnecessarily large images.

For example:

```yaml
image: node:22
```

Use an image suitable for your project's requirements.

### 26.5 Run Jobs Only When Required

Use `rules:changes` for component-specific testing.

### 26.6 Avoid Repeated Installations

Where appropriate, share outputs through artifacts or structure jobs to avoid unnecessary work.

Remember that each job has its own execution environment.

### 26.7 Use Matrix Testing Carefully

Matrix testing can improve coverage, but too many combinations can increase Runner usage.

### 26.8 Cancel Obsolete Pipelines

Use appropriate auto-cancel configuration and interruptible jobs.

### 26.9 Set Timeouts

Prevent stuck jobs from consuming resources indefinitely.

### 26.10 Monitor Pipeline Duration

Track:

- Total pipeline duration.
- Individual job duration.
- Cache hit rates.
- Runner utilization.
- Failed jobs.
- Queue waiting time.

### Optimization Summary

| Technique | Benefit |
|---|---|
| Parallel jobs | Faster execution |
| DAG pipelines | Reduced unnecessary waiting |
| Cache | Faster dependency installation |
| Artifacts | Efficient output transfer |
| Conditional jobs | Avoid unnecessary work |
| Appropriate images | Reduce environment overhead |
| Interruptible jobs | Cancel obsolete work |
| Timeouts | Prevent stuck jobs |
| Matrix testing | Improve coverage |
| Pipeline monitoring | Identify bottlenecks |

---

# 27. Real-World Enterprise CI/CD Architecture

Now let's combine the concepts.

Suppose your organization develops a complete Expense Tracker platform.

The architecture contains:

```text
expense-platform/
│
├── frontend/
│   └── Next.js
│
├── backend/
│   └── Express.js
│
├── admin/
│   └── Next.js
│
├── shared/
│   └── Common utilities
│
└── infrastructure/
    └── Deployment configuration
```

You want a professional CI/CD workflow.

### Architecture

```text
                   Developer
                       |
                       v
                  GitLab Push
                       |
                       v
                Parent Pipeline
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Frontend      Backend       Admin
       Pipeline      Pipeline     Pipeline
          |            |            |
          v            v            v
        Lint          Lint         Lint
          |            |            |
          v            v            v
        Tests         Tests        Tests
          |            |            |
          v            v            v
        Build         Build        Build
          |            |            |
          +------------+------------+
                       |
                       v
                 Integration Tests
                       |
                       v
                  Deploy Staging
                       |
                       v
                 Review/Validation
                       |
                       v
               Manual Production Job
                       |
                       v
               Deploy Production
```

### Technologies Used

| Component | Technology |
|---|---|
| Frontend | Next.js |
| Backend | Express.js |
| Database | MongoDB |
| CI/CD | GitLab CI/CD |
| Execution | GitLab Runner |
| Containerization | Docker |
| Deployment | AWS EC2 or Kubernetes |
| Monitoring | Application monitoring tools |

### What Advanced Features Are Used?

| Feature | Purpose |
|---|---|
| Parent-child pipelines | Separate frontend, backend, and admin workflows |
| DAG | Improve execution speed |
| `needs` | Define dependencies |
| `include` | Reuse CI/CD configuration |
| `extends` | Reuse job templates |
| YAML anchors | Avoid repeated configuration |
| Matrix builds | Test multiple Node.js versions |
| Rules | Control job execution |
| Environments | Manage development, staging, production |
| Review Apps | Preview feature branches |
| Resource groups | Prevent concurrent production deployments |
| Interruptible jobs | Cancel obsolete testing jobs |
| Retry | Recover from eligible temporary failures |
| Timeout | Prevent stuck jobs |
| Artifacts | Preserve build outputs |
| Cache | Improve performance |

This is the type of architecture used to manage increasingly complex software delivery workflows.

---

# 28. Interview Questions and Answers

### Q1. What is a DAG pipeline?

A DAG pipeline uses explicit job dependencies to determine execution order instead of relying only on sequential stage completion.

### Q2. What is the purpose of `needs`?

It defines job dependencies and allows jobs to execute as soon as their required dependencies finish.

### Q3. What is a parent-child pipeline?

A parent-child pipeline allows a pipeline to trigger another pipeline within the same GitLab project.

### Q4. What is a multi-project pipeline?

It allows one GitLab project to trigger a pipeline in another GitLab project.

### Q5. What is a downstream pipeline?

A downstream pipeline is a pipeline triggered by another pipeline.

### Q6. What is the difference between parent-child and multi-project pipelines?

Parent-child pipelines execute within the same project, while multi-project pipelines trigger another project.

### Q7. What is a dynamic child pipeline?

A dynamic child pipeline uses configuration generated by an earlier job to create another pipeline.

### Q8. What is a pipeline trigger token?

It is a credential used to trigger GitLab pipelines through the trigger API.

### Q9. What are YAML anchors?

YAML anchors define reusable YAML structures that can be referenced elsewhere in the same YAML document.

### Q10. What is `extends`?

`extends` allows a job to inherit configuration from another job or template.

### Q11. What is `include`?

`include` allows GitLab to reuse CI/CD configuration from other files, projects, templates, URLs, or components.

### Q12. What is a hidden job?

A hidden job is a configuration entry whose name starts with a dot. It is commonly used as a reusable template.

### Q13. What is the difference between YAML anchors and `extends`?

YAML anchors are a YAML language feature, while `extends` is a GitLab CI/CD configuration feature.

### Q14. What is a parallel job?

A parallel job creates multiple instances of a job that can execute concurrently.

### Q15. What is a matrix build?

A matrix build creates multiple job instances using combinations of configured variables.

### Q16. What is the purpose of `rules`?

It controls when a job is included in a pipeline and can define conditions for execution.

### Q17. What is `rules:changes`?

It allows a job to be included when specified files change.

### Q18. What is a GitLab environment?

An environment represents a deployment target such as development, staging, or production.

### Q19. What is a Review App?

A Review App is a temporary application environment used to preview and test proposed changes.

### Q20. What is a deployment strategy?

A deployment strategy defines how a new application version is released.

### Q21. Explain Blue-Green deployment.

Blue-Green deployment maintains two environments and switches traffic from the old environment to the new one after validation.

### Q22. Explain Canary deployment.

Canary deployment gradually exposes a new version to a small percentage of users before increasing traffic.

### Q23. What is a resource group?

A resource group serializes jobs that share the same resource group in a project.

### Q24. What is an interruptible job?

An interruptible job can be canceled when a newer pipeline makes the older pipeline redundant, subject to auto-cancel configuration.

### Q25. What is the purpose of `retry`?

It configures automatic retries for eligible failed jobs.

### Q26. What is the purpose of `timeout`?

It defines the maximum execution time for a job.

### Q27. What is the difference between `needs` and `dependencies`?

`needs` defines job execution dependencies and can control artifact downloading, while `dependencies` controls artifact downloading from previous-stage jobs.

### Q28. What is the difference between artifacts and cache?

Artifacts preserve job outputs, while cache reuses files to improve performance.

### Q29. How can you prevent simultaneous production deployments?

Use a shared `resource_group` for production deployment jobs in the same project.

### Q30. How can you improve pipeline performance?

Use parallel jobs, DAG dependencies, caching, conditional execution, suitable images, and pipeline monitoring.

---

# 29. Knowledge Check

Try answering these questions without referring to the notes.

1. What is advanced GitLab CI/CD?
2. What is a DAG pipeline?
3. How does `needs` work?
4. What is the difference between `needs` and `dependencies`?
5. What is `needs: []`?
6. What is a parent-child pipeline?
7. What is a multi-project pipeline?
8. What is a downstream pipeline?
9. What is the difference between parent-child and multi-project pipelines?
10. What is a pipeline trigger token?
11. What is a dynamic child pipeline?
12. How can you generate a child pipeline dynamically?
13. What are YAML anchors?
14. What is the purpose of `extends`?
15. What is the purpose of `include`?
16. What are hidden jobs?
17. What is the difference between YAML anchors and `extends`?
18. What is a parallel job?
19. What is a matrix build?
20. How can you test multiple Node.js versions?
21. What is the purpose of `rules:changes`?
22. What is a GitLab environment?
23. What is a Review App?
24. Explain Recreate deployment.
25. Explain Rolling deployment.
26. Explain Blue-Green deployment.
27. Explain Canary deployment.
28. What is a resource group?
29. What is an interruptible job?
30. What is the purpose of `retry`?
31. What is the purpose of `timeout`?
32. How can you preserve build outputs?
33. How can you optimize dependency caching?
34. How can you prevent simultaneous production deployments?
35. Design an advanced CI/CD architecture for a Next.js frontend and Express.js backend.

---

# 30. Final Revision

| Concept | Key Point |
|---|---|
| Advanced Pipeline | Complex automated workflow |
| DAG | Dependency-based execution graph |
| `needs` | Defines job dependencies |
| Parent-Child Pipeline | Multiple pipelines within one project |
| Multi-Project Pipeline | Pipeline triggers another project |
| Downstream Pipeline | Pipeline triggered by another pipeline |
| Trigger Token | Credential for triggering pipelines |
| Dynamic Child Pipeline | Uses generated pipeline configuration |
| YAML Anchor | Reuses YAML structures |
| `extends` | Inherits job configuration |
| `include` | Imports external CI/CD configuration |
| Hidden Job | Reusable job template beginning with `.` |
| Parallel | Runs multiple job instances |
| Matrix | Runs combinations of variables |
| `rules` | Controls job inclusion |
| `rules:changes` | Executes based on file changes |
| Environment | Represents deployment target |
| Review App | Temporary preview environment |
| Recreate | Stops old version before starting new |
| Rolling | Updates instances gradually |
| Blue-Green | Switches between two environments |
| Canary | Gradually exposes new version |
| Resource Group | Serializes jobs sharing a resource |
| Interruptible | Allows obsolete jobs to be canceled |
| Retry | Re-executes eligible failed jobs |
| Timeout | Limits job execution duration |
| Artifacts | Preserves job outputs |
| Cache | Reuses files for performance |
| Pipeline Optimization | Improves execution efficiency |

---

# Phase 48 Completed

You now understand advanced GitLab CI/CD concepts, including:

- DAG pipelines.
- Advanced `needs`.
- Parent-child pipelines.
- Multi-project pipelines.
- Downstream pipelines.
- Pipeline triggers.
- Dynamic child pipelines.
- YAML anchors.
- `extends`.
- `include`.
- Hidden jobs.
- Parallel execution.
- Matrix builds.
- Advanced `rules`.
- GitLab environments.
- Deployment strategies.
- Review Apps.
- Resource groups.
- Interruptible jobs.
- Retry and timeout.
- Advanced artifacts.
- Advanced caching.
- Pipeline optimization.
- Enterprise CI/CD architecture.

## Next Phase: Phase 49 – GitLab Security

In the next phase, we will learn how to secure GitLab projects, repositories, pipelines, and deployments.

Topics:

1. Understanding GitLab Security.
2. Repository security.
3. Protected branches.
4. Protected tags.
5. Merge Request approval rules.
6. Code Owners.
7. GitLab security dashboard.
8. Dependency scanning.
9. Container scanning.
10. Secret detection.
11. Static Application Security Testing (SAST).
12. Dynamic Application Security Testing (DAST).
13. Infrastructure as Code scanning.
14. License compliance.
15. Vulnerability management.
16. Security policies.
17. CI/CD security.
18. Secure CI/CD variables.
19. Runner security.
20. Container security.
21. Access control and permissions.
22. Security best practices.
23. Practical security configuration.
24. Interview questions.

**Next: Phase 49 – GitLab Security.**