# Phase 41: Introduction to GitLab – Complete Learning Guide

In the previous 40 phases, we covered Git fundamentals, GitHub, advanced collaboration, GitHub Actions, CI/CD, security, and professional Git workflows.

Now we are moving to **GitLab**.

GitLab is another popular platform for Git repository hosting, team collaboration, DevOps, and CI/CD automation.

Many organizations use GitLab to manage their complete software development lifecycle, from planning and coding to testing, security, and deployment.

By the end of this phase, you will understand:

1. What is GitLab?
2. GitLab vs GitHub.
3. Understanding GitLab architecture.
4. GitLab features.
5. GitLab account creation.
6. GitLab dashboard.
7. Understanding GitLab projects.
8. GitLab repositories.
9. GitLab branches.
10. GitLab commits.
11. GitLab merge requests.
12. GitLab Issues.
13. GitLab CI/CD overview.
14. GitLab Runners.
15. GitLab Pipelines.
16. GitLab Groups.
17. GitLab Subgroups.
18. GitLab Packages.
19. GitLab Container Registry.
20. GitLab deployment capabilities.
21. GitLab use cases.
22. Interview questions.

---

# 1. What Is GitLab?



**GitLab** is a web-based DevOps platform that provides Git repository hosting, source code management, collaboration, CI/CD automation, security scanning, and deployment capabilities.

It helps development teams manage software projects throughout their lifecycle.

GitLab uses Git internally for version control.

### Simple Definition

GitLab is a platform that allows developers to:

- Store Git repositories.
- Manage source code.
- Create branches.
- Commit changes.
- Collaborate with other developers.
- Review code through Merge Requests.
- Track bugs using Issues.
- Automate testing and deployment.
- Manage application security.
- Deploy applications.

### Example

Suppose you are developing a Next.js Expense Tracker application.

You can use GitLab to:

1. Store your Next.js source code.
2. Create feature branches.
3. Collaborate with other developers.
4. Create Merge Requests.
5. Review code.
6. Run automated tests.
7. Build the application.
8. Deploy it to a server.

All these activities can be managed through GitLab.

---

# 2. What Is the Difference Between Git and GitLab?

This is an important interview question.

Git and GitLab are related, but they are not the same thing.

### Git

Git is a distributed version control system.

It tracks changes in source code and manages project history.

Git runs locally on your computer.

Example:

```bash
git init

git add .

git commit -m "Initial commit"

git branch
```

These are Git commands.

### GitLab

GitLab is a platform that hosts Git repositories and provides additional development and DevOps features.

For example:

- Repository hosting.
- Merge Requests.
- Issues.
- CI/CD pipelines.
- Security scanning.
- Package Registry.
- Container Registry.

### Comparison

| Git | GitLab |
|---|---|
| Version control system | DevOps platform |
| Developed as an open-source project | Developed by GitLab Inc. |
| Runs locally | Primarily accessed through web or APIs |
| Tracks source code changes | Hosts Git repositories |
| Supports branches and commits | Provides repository management |
| Does not provide a built-in hosted PR interface | Provides Merge Requests |
| Does not provide a built-in CI/CD platform | Provides GitLab CI/CD |

### Simple Understanding

```text
Git = Version Control System

GitLab = Git Hosting + Collaboration + DevOps + CI/CD
```

**Important:** GitLab does not replace Git. It uses Git to provide repository management and collaboration features.

---

# 3. GitLab vs GitHub

Both GitLab and GitHub are popular platforms for hosting Git repositories.

However, they have different product philosophies and ecosystems.



### Comparison Table

| Feature | GitLab | GitHub |
|---|---|---|
| Version Control | Git | Git |
| Repository Hosting | Yes | Yes |
| Code Review | Merge Requests | Pull Requests |
| Issue Tracking | Yes | Yes |
| CI/CD | GitLab CI/CD | GitHub Actions |
| Pipeline Configuration | `.gitlab-ci.yml` | `.github/workflows/*.yml` |
| Automation | GitLab CI/CD and other features | GitHub Actions |
| Container Registry | Built-in feature | GitHub Container Registry |
| Package Registry | Yes | GitHub Packages |
| Security Scanning | GitLab security features | GitHub security features |
| Self-Managed Hosting | Yes | GitHub Enterprise Server |
| DevOps Integration | Broad integrated platform | Broad ecosystem and integrations |

### Important Terminology Differences

| GitHub | GitLab |
|---|---|
| Repository | Project |
| Pull Request | Merge Request |
| GitHub Actions | GitLab CI/CD |
| GitHub Actions Runner | GitLab Runner |
| Organization | Group |
| GitHub Packages | GitLab Package Registry |
| GitHub Container Registry | GitLab Container Registry |

### Pull Request vs Merge Request

GitHub uses the term:

```text
Pull Request
```

GitLab uses:

```text
Merge Request
```

Both serve a similar purpose.

They allow developers to propose changes from one branch and request that those changes be integrated into another branch.

### Which One Should You Learn?

Both are valuable.

GitHub is widely used for open-source collaboration and has a large developer ecosystem.

GitLab is particularly useful to understand when working with organizations that use integrated DevOps and GitLab CI/CD workflows.

As a full-stack developer, understanding both platforms will make you more flexible.

---

# 4. Understanding GitLab Architecture

Let's understand how GitLab works conceptually.

GitLab contains several components that work together.

```text
                  GitLab Platform
                         |
       +-----------------+-----------------+
       |                 |                 |
       v                 v                 v
  Repository         Collaboration       CI/CD
       |                 |                 |
       v                 v                 v
     Git              Issues          Pipelines
   Branches        Merge Requests      Runners
   Commits         Code Reviews        Jobs
       |                 |                 |
       +-----------------+-----------------+
                         |
                         v
                  Security Features
                         |
                         v
                  Package Registry
                         |
                         v
                  Container Registry
                         |
                         v
                     Deployment
```

### Main Components

**1. Git Repository**

Stores source code and version history.

**2. Project Management**

Provides Issues, milestones, boards, and planning features.

**3. Merge Requests**

Supports code review and branch integration.

**4. CI/CD**

Automates building, testing, and deployment.

**5. GitLab Runners**

Execute CI/CD jobs.

**6. Package Registry**

Stores software packages.

**7. Container Registry**

Stores Docker and other OCI-compatible container images.

**8. Security Features**

Help identify vulnerabilities and other security risks.

### GitLab Deployment Models

GitLab can be used in two broad ways.

**GitLab.com**

GitLab hosts and manages the platform for you.

You access it through your browser.

**Self-Managed GitLab**

An organization installs and manages GitLab on its own infrastructure.

For example, a company can run GitLab on its own Linux server.

This provides more control over infrastructure, configuration, and data management.

---

# 5. GitLab Features

Let's understand the major features available in GitLab.

### 1. Source Code Management

GitLab provides Git repository hosting.

You can:

- Create repositories.
- Push code.
- Pull code.
- Create branches.
- Manage commits.
- View file history.

### 2. Merge Requests

Merge Requests allow developers to propose code changes.

They support:

- Code reviews.
- Reviewer assignments.
- Discussions.
- Approval rules.
- Merge checks.

### 3. Issue Tracking

GitLab Issues help track:

- Bugs.
- Features.
- Tasks.
- Improvements.
- Technical discussions.

### 4. CI/CD

GitLab CI/CD automates:

- Testing.
- Building.
- Code quality checks.
- Deployment.

### 5. Security

GitLab offers security-related capabilities such as:

- SAST.
- DAST.
- Dependency Scanning.
- Secret Detection.
- Container Scanning.

Availability and configuration of particular security capabilities can depend on the GitLab offering and subscription.

### 6. Package Registry

Stores and distributes software packages.

Examples include:

- npm packages.
- Maven packages.
- PyPI packages.
- NuGet packages.

### 7. Container Registry

Stores container images used for application deployment.

### 8. Project Management

GitLab provides:

- Issues.
- Milestones.
- Labels.
- Issue Boards.
- Epics, where supported.

### 9. Monitoring and Operations

GitLab also integrates with deployment and monitoring workflows to help teams manage applications after release.

---

# 6. Creating a GitLab Account

Let's create a GitLab account.

Official website:

[GitLab](https://gitlab.com/?utm_source=chatgpt.com)

### Step 1: Open GitLab

Visit:

```text
https://gitlab.com
```

### Step 2: Sign Up

Click:

```text
Register
```

### Step 3: Enter Account Details

Provide the required information.

For example:

- Name.
- Email.
- Username.
- Password.

### Step 4: Verify Your Account

Complete the verification process if requested.

### Step 5: Log In

After registration, sign in to GitLab.

You should reach your GitLab dashboard.

---

# 7. Understanding the GitLab Dashboard



The GitLab dashboard is the main interface from which you manage projects and collaboration.

Common navigation areas include:

| Section | Purpose |
|---|---|
| Projects | Access your projects |
| Groups | Manage related projects and members |
| Issues | Track tasks and bugs |
| Merge Requests | Review proposed code changes |
| CI/CD | Manage pipelines and jobs |
| Repository | Browse source code |
| Security | View security-related information |
| Deployments | Manage deployment-related resources |

The exact navigation layout may vary depending on GitLab's interface version, project configuration, and subscription.

### Important

The dashboard is not the repository itself.

It is the interface through which you access your projects, groups, and other GitLab features.

---

# 8. Understanding GitLab Projects

In GitHub, we commonly use the term Repository.

In GitLab, the primary concept is called a **Project**.

A GitLab Project can contain:

- Git repository.
- Issues.
- Merge Requests.
- CI/CD pipelines.
- Wiki.
- Project settings.
- Members.
- Releases.
- Packages and other project resources.

### Example

Suppose you are creating an Expense Tracker application.

You create a GitLab project:

```text
expense-tracker
```

Inside the project, you can manage:

```text
expense-tracker
       |
       +---- Repository
       |
       +---- Issues
       |
       +---- Merge Requests
       |
       +---- CI/CD Pipelines
       |
       +---- Wiki
       |
       +---- Members
       |
       +---- Releases
```

### Project Visibility

GitLab supports different project visibility levels.

| Visibility | Meaning |
|---|---|
| Private | Access is restricted to authorized users |
| Internal | Accessible to authenticated users where the setting is available |
| Public | Accessible publicly |

**Important:** Internal visibility is subject to the GitLab deployment and account configuration. Do not assume it behaves identically across every GitLab installation.

### Creating a Project

1. Log in to GitLab.
2. Select **New project**.
3. Choose **Create blank project**.
4. Enter the project name.
5. Select visibility.
6. Configure repository initialization if required.
7. Click **Create project**.

You now have a GitLab project.

---

# 9. Understanding GitLab Repositories

A GitLab project generally contains a Git repository.

Git manages the source code history.

You can use familiar Git commands to interact with GitLab.

### Clone a GitLab Repository

Suppose your project URL is:

```text
https://gitlab.com/username/expense-tracker.git
```

Clone it:

```bash
git clone https://gitlab.com/username/expense-tracker.git
```

Move into the directory:

```bash
cd expense-tracker
```

Check the remote:

```bash
git remote -v
```

Example output:

```text
origin  https://gitlab.com/username/expense-tracker.git (fetch)
origin  https://gitlab.com/username/expense-tracker.git (push)
```

### Add Files

Create:

```text
app.js
```

Add:

```javascript
console.log("Expense Tracker Application");
```

Stage the file:

```bash
git add .
```

Commit:

```bash
git commit -m "Initial commit"
```

Push:

```bash
git push -u origin main
```

The code is now available in your GitLab repository, assuming you have the necessary permissions and authentication.

### Important

GitLab does not require you to learn a new version control system.

The Git commands you learned in earlier phases continue to work.

---

# 10. Understanding GitLab Branches

GitLab supports Git branches.

A branch allows developers to work on different features independently.

Suppose your Expense Tracker project has:

```text
main
development
feature/authentication
feature/expenses
feature/dashboard
```

### Create a Feature Branch

```bash
git switch -c feature/authentication
```

Make changes.

Commit:

```bash
git add .

git commit -m "feat: implement authentication"
```

Push:

```bash
git push -u origin feature/authentication
```

You can now create a Merge Request from this branch.

### GitLab Branch Interface

Inside a project, navigate to the repository's branch section.

You can:

- View branches.
- Create branches.
- Delete branches.
- Compare branches.
- View the latest commit.

### Default Branch

The default branch is the primary branch selected for the repository.

It is commonly named:

```text
main
```

However, repositories may use other names.

### Protected Branches

GitLab supports protected branches.

For example, you can protect `main` to restrict direct pushes and require changes to go through Merge Requests.

This helps prevent unauthorized modifications to important branches.

---

# 11. Understanding GitLab Commits

A commit represents a recorded change in the Git repository.

GitLab provides a graphical interface for viewing commit history.

### Example Commit

```text
feat: implement expense categories
```

A commit includes information such as:

- Commit message.
- Author.
- Committer.
- Timestamp.
- Commit hash.
- Changed files.

### Useful Git Commands

```bash
git log --oneline
```

View recent commits.

```bash
git show HEAD
```

View the latest commit.

```bash
git diff
```

View unstaged changes.

```bash
git status
```

Check repository status.

### GitLab Commit Interface

You can inspect:

- Commit history.
- Commit details.
- Changed files.
- File-level differences.
- Commit references.

### Important

Commits are created by Git, not by GitLab itself.

GitLab provides a web interface for viewing and managing the repository's commit history.

---

# 12. Understanding GitLab Merge Requests

This is one of the most important GitLab concepts.

GitHub has Pull Requests.

GitLab has Merge Requests.

A **Merge Request (MR)** is a request to integrate changes from one branch into another.

### Example

Suppose you have:

```text
main
```

You create:

```text
feature/authentication
```

After completing the feature, you want to merge it into `main`.

You create a Merge Request.

```text
Source Branch:
feature/authentication

Target Branch:
main
```

### Merge Request Workflow

```text
Create Feature Branch
         |
         v
Implement Changes
         |
         v
Create Commit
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
CI/CD Pipeline
         |
         v
Approval
         |
         v
Merge into Main
```

### What Can You Do Inside a Merge Request?

You can:

- Write a description.
- Assign reviewers.
- Assign labels.
- Link Issues.
- Review code differences.
- Leave comments.
- Request changes.
- Approve changes.
- Check pipeline results.
- Merge the branch.

### GitLab vs GitHub Terminology

| GitHub | GitLab |
|---|---|
| Pull Request | Merge Request |
| Create Pull Request | Create Merge Request |
| Review Pull Request | Review Merge Request |
| Merge Pull Request | Merge Merge Request |

### Important

The basic concept is the same.

Both platforms provide a structured process for reviewing and integrating code changes.

---

# 13. Understanding GitLab Issues

GitLab Issues are used to track work.

They can represent:

- Bugs.
- Feature requests.
- Improvements.
- Technical tasks.
- Documentation work.

### Example

Suppose a user reports:

```text
Issue #25

Title:
Expense calculation is incorrect.

Description:
The total expense amount is incorrect
when multiple categories are selected.
```

A developer can be assigned to this Issue.

### Issue Features

GitLab Issues support:

- Titles.
- Descriptions.
- Assignees.
- Labels.
- Milestones.
- Comments.
- Due dates.
- Related Merge Requests.

### Example Labels

```text
bug
feature
enhancement
documentation
priority-high
backend
frontend
```

### Issue Workflow

```text
Issue Created
      |
      v
Assigned to Developer
      |
      v
Developer Investigates
      |
      v
Creates Feature Branch
      |
      v
Implements Fix
      |
      v
Creates Merge Request
      |
      v
Merge Request Merged
      |
      v
Issue Closed
```

### Linking Issues to Merge Requests

GitLab supports references and closing patterns to associate Merge Requests with Issues.

For example, a Merge Request description may contain:

```text
Closes #25
```

When the Merge Request is merged into the project's default branch, the referenced Issue can be automatically closed.

---

# 14. Introduction to GitLab CI/CD

This is one of GitLab's major features.

GitLab CI/CD is an automation system that helps teams build, test, and deploy applications.

CI/CD stands for:

- Continuous Integration.
- Continuous Delivery.
- Continuous Deployment.

We studied these concepts in Phase 37.

Let's understand how GitLab implements them.

### Continuous Integration

Developers frequently integrate their changes into a shared repository.

Automated tests and builds validate the changes.

### Continuous Delivery

The application is automatically prepared for release.

Production deployment may require manual approval.

### Continuous Deployment

Qualifying changes are automatically deployed to production after passing the required stages.

### GitLab CI/CD Workflow

```text
Developer Pushes Code
         |
         v
GitLab Detects Changes
         |
         v
CI/CD Pipeline Starts
         |
         v
      Build Job
         |
         v
       Test Job
         |
         v
     Security Checks
         |
         v
    Deployment Job
         |
         v
     Application Live
```

### How Do You Configure GitLab CI/CD?

GitLab uses a YAML configuration file:

```text
.gitlab-ci.yml
```

This file is generally placed in the root directory of your repository.

Example:

```text
expense-tracker/
│
├── src/
├── package.json
├── package-lock.json
└── .gitlab-ci.yml
```

### Basic GitLab CI/CD Configuration

Create:

```text
.gitlab-ci.yml
```

Add:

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

### Explanation

**stages**

Defines the pipeline stages.

```yaml
stages:
  - install
  - test
  - build
```

The stages execute in the specified order.

**install_dependencies**

```yaml
install_dependencies:
  stage: install
  script:
    - npm ci
```

This job installs dependencies.

**run_tests**

```yaml
run_tests:
  stage: test
  script:
    - npm test
```

This job executes tests.

**build_application**

```yaml
build_application:
  stage: build
  script:
    - npm run build
```

This job builds the application.

### Important

Each command must be supported by your project's configuration.

For example, your `package.json` must contain the required scripts:

```json
{
  "scripts": {
    "test": "node --test",
    "build": "next build"
  }
}
```

Also, `npm ci` requires a compatible lockfile, such as `package-lock.json`.

We will study `.gitlab-ci.yml` in detail in upcoming phases.

---

# 15. Understanding GitLab Runners

GitLab CI/CD needs a system to execute pipeline jobs.

That system is called a **GitLab Runner**.

A GitLab Runner is an application that picks up CI/CD jobs and executes them.

### Simple Definition

GitLab Runner is an execution agent responsible for running GitLab CI/CD jobs.

### Example

Suppose your pipeline contains:

```yaml
test:
  script:
    - npm test
```

GitLab creates the job.

A GitLab Runner picks up the job and executes:

```bash
npm test
```

### Runner Architecture

```text
             GitLab Server
                   |
                   v
             CI/CD Pipeline
                   |
                   v
                Job Created
                   |
                   v
             GitLab Runner
                   |
                   v
              Execute Script
                   |
                   v
             Return Job Result
                   |
                   v
             GitLab Server
```

### Types of GitLab Runners

**1. Instance Runners**

Available to eligible projects across a GitLab instance, depending on configuration.

**2. Group Runners**

Available to projects within a particular group and its applicable hierarchy.

**3. Project Runners**

Associated with a particular project.

### Runner Executors

Runners can use different executors to run jobs.

Common examples include:

| Executor | Explanation |
|---|---|
| Shell | Runs jobs directly in a shell environment |
| Docker | Runs jobs inside Docker containers |
| Kubernetes | Runs jobs using Kubernetes |
| SSH | Executes jobs through an SSH connection |

### Example

A Docker executor can run your Node.js application build inside a container.

This helps provide a more consistent execution environment.

### Important Difference

| GitLab | GitLab Runner |
|---|---|
| Platform | Job execution application |
| Manages projects and pipelines | Executes CI/CD jobs |
| Stores pipeline configuration | Runs scripts defined in jobs |

---

# 16. Understanding GitLab Pipelines

A pipeline is a collection of jobs organized into stages.

For example:

```text
Pipeline
   |
   +---- Install Stage
   |
   +---- Test Stage
   |
   +---- Build Stage
   |
   +---- Deploy Stage
```

### Pipeline Example

```yaml
stages:
  - install
  - test
  - build
  - deploy

install:
  stage: install
  script:
    - npm ci

test:
  stage: test
  script:
    - npm test

build:
  stage: build
  script:
    - npm run build

deploy:
  stage: deploy
  script:
    - echo "Deploying application"
```

### Important Pipeline Concepts

| Concept | Meaning |
|---|---|
| Pipeline | Collection of jobs |
| Stage | Logical phase of execution |
| Job | Unit of work executed by a Runner |
| Script | Commands executed by a job |
| Runner | Executes the job |
| Artifact | Output saved by a job |
| Cache | Reusable files that speed up jobs |

### Execution Order

By default, jobs in the same stage can run in parallel, subject to available runners and dependencies.

Stages normally execute sequentially.

For example:

```text
Install
  |
  v
Test
  |
  v
Build
  |
  v
Deploy
```

A failed stage normally prevents later stages from running unless the configuration specifies different behavior.

### Pipeline Triggers

Pipelines can be started by different events, including:

- Push events.
- Merge Request events.
- Scheduled pipelines.
- Manual execution.
- API requests.
- Parent or downstream pipeline triggers.

We will cover these in later phases.

---

# 17. Understanding GitLab Groups

GitLab Groups help organize multiple related projects.

Suppose you work for a company called:

```text
Tech Solutions
```

The company develops multiple applications.

You can create a GitLab Group:

```text
tech-solutions
```

Inside the group, you can create multiple projects.

```text
Tech Solutions Group
        |
        +---- Expense Tracker
        |
        +---- Chat Application
        |
        +---- E-Commerce
        |
        +---- CRM Application
```

### Why Are Groups Useful?

Groups help organizations:

- Organize projects.
- Manage team members.
- Control permissions.
- Share resources.
- Apply common settings.

### Group vs Project

| Group | Project |
|---|---|
| Organizes related projects | Contains an individual project and its resources |
| Can contain multiple projects | Contains a Git repository |
| Can contain subgroups | Can contain branches and commits |
| Manages group-level membership | Manages project-level membership |

---

# 18. Understanding GitLab Subgroups

A subgroup is a group created inside another group.

It provides another organizational level.

### Example

Suppose your company has:

```text
Tech Solutions
```

You can organize it as:

```text
Tech Solutions
       |
       +---- Engineering
       |        |
       |        +---- Backend
       |        |
       |        +---- Frontend
       |
       +---- Quality Assurance
       |
       +---- DevOps
```

Here:

- Tech Solutions is the parent group.
- Engineering is a subgroup.
- Backend and Frontend are nested subgroups.
- Projects can exist inside these groups.

### Why Are Subgroups Useful?

They are useful for large organizations where different departments manage different projects.

### Example Projects

```text
Engineering
    |
    +---- Backend
    |        |
    |        +---- Expense API
    |        +---- Authentication API
    |
    +---- Frontend
             |
             +---- Expense Dashboard
             +---- Admin Panel
```

### Important

Group and subgroup permissions can be inherited by lower levels, depending on the permission model and configuration.

This helps organizations manage access centrally.

---

# 19. Understanding GitLab Package Registry

GitLab Package Registry is used to store and distribute software packages.

Suppose you develop a reusable Node.js library.

For example:

```text
expense-utils
```

You want multiple applications to use this library.

Instead of copying the source code into every project, you can publish the package to a package registry.

Other applications can install it.

### Supported Package Formats

GitLab supports package formats such as:

- npm.
- Maven.
- PyPI.
- NuGet.
- Composer.
- Generic packages.

Support and configuration details can depend on the GitLab version and deployment.

### Example: npm Package

Suppose you have a package:

```text
expense-utils
```

You can publish it to a GitLab npm registry.

Other Node.js applications can configure the registry and install the package.

Example installation command:

```bash
npm install @my-group/expense-utils
```

The exact package name, registry URL, and authentication configuration must match your GitLab project or group setup.

### Why Is Package Registry Useful?

- Share reusable libraries.
- Store private packages.
- Manage package versions.
- Centralize dependencies.
- Support internal development.

---

# 20. Understanding GitLab Container Registry

GitLab Container Registry stores container images.

First, understand what a container image is.

A container image is a packaged application environment containing the application and its required dependencies.

For example, you can build a Docker image for a Node.js application.

### Example Dockerfile

```dockerfile
FROM node:22

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

Build the image:

```bash
docker build -t expense-tracker .
```

GitLab Container Registry can store this image.

### Example Workflow

```text
Node.js Application
        |
        v
    Dockerfile
        |
        v
    Docker Build
        |
        v
   Container Image
        |
        v
GitLab Container Registry
        |
        v
    Deployment Server
```

### Why Is Container Registry Useful?

- Store Docker images.
- Share images with team members.
- Manage image versions.
- Support deployment pipelines.
- Keep container artifacts associated with projects.

### Important

GitLab Container Registry is different from GitLab Package Registry.

| Package Registry | Container Registry |
|---|---|
| Stores software packages | Stores container images |
| npm, Maven, PyPI, etc. | Docker and OCI-compatible images |
| Used to distribute libraries | Used to distribute containerized applications |

---

# 21. Understanding GitLab Deployment Capabilities

GitLab can automate application deployment through CI/CD.

Suppose you have a Next.js application.

You want to deploy it whenever changes are merged into `main`.

GitLab can execute a deployment job after the build and test stages.

### Deployment Workflow

```text
Developer Pushes Code
         |
         v
     GitLab Pipeline
         |
         v
       Install
         |
         v
         Test
         |
         v
         Build
         |
         v
       Deploy
         |
         v
    Production Server
```

### Common Deployment Targets

GitLab CI/CD can be used to deploy applications to:

- AWS.
- Microsoft Azure.
- Google Cloud.
- Kubernetes.
- Virtual Private Servers.
- Linux servers.
- Container platforms.
- Other deployment environments.

### Example Deployment Job

```yaml
stages:
  - build
  - deploy

build:
  stage: build
  script:
    - npm ci
    - npm run build

deploy:
  stage: deploy
  script:
    - echo "Deploying application"
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
```

This example demonstrates a deployment-stage job.

The `echo` command is only a placeholder. It does not actually deploy an application.

A real deployment job would use appropriate credentials, deployment tools, and commands.

### Important Security Consideration

Never hardcode production credentials inside `.gitlab-ci.yml`.

Use GitLab CI/CD variables and appropriate protected or masked settings.

We will study these topics in the GitLab CI/CD phases.

---

# 22. Real-World GitLab Use Cases

Let's understand how organizations use GitLab.

### Use Case 1: Full-Stack Application Development

A team develops a Next.js and Node.js application.

GitLab manages:

- Source code.
- Branches.
- Merge Requests.
- Issues.
- CI/CD.
- Deployment.

### Use Case 2: Open-Source Development

Developers contribute to open-source projects.

They:

- Fork repositories.
- Clone projects.
- Create branches.
- Submit Merge Requests.
- Review code.

### Use Case 3: Enterprise DevOps

An enterprise uses GitLab to manage multiple applications.

It can organize projects using groups and subgroups and establish shared CI/CD practices.

### Use Case 4: Automated Testing

A team configures GitLab CI/CD to run:

- Unit tests.
- Integration tests.
- Linting.
- Build validation.

### Use Case 5: Application Deployment

A company uses GitLab pipelines to deploy applications to AWS, Kubernetes, or its own servers.

### Use Case 6: Internal Package Management

A company develops reusable internal libraries and publishes them to GitLab Package Registry.

---

# 23. GitLab Important Terminology

Learn these terms carefully.

| Term | Meaning |
|---|---|
| GitLab | DevOps platform |
| Project | Main project workspace |
| Repository | Git source code repository |
| Branch | Independent line of development |
| Commit | Recorded Git change |
| Merge Request | Proposal to merge branch changes |
| Issue | Work item or bug |
| Group | Collection of related projects |
| Subgroup | Group inside another group |
| Pipeline | Collection of CI/CD jobs |
| Stage | Logical pipeline phase |
| Job | Individual automation task |
| Runner | Executes CI/CD jobs |
| Artifact | Output produced by a job |
| Package Registry | Stores software packages |
| Container Registry | Stores container images |
| CI/CD Variables | Configuration values and secrets for pipelines |
| Protected Branch | Branch with restricted operations |

---

# 24. GitLab vs GitHub: Important Interview Comparison

| Concept | GitHub | GitLab |
|---|---|---|
| Platform | GitHub | GitLab |
| Repository Workspace | Repository | Project |
| Code Integration Request | Pull Request | Merge Request |
| CI/CD | GitHub Actions | GitLab CI/CD |
| Automation Execution | GitHub-hosted or self-hosted runners | GitLab Runners |
| Workflow Configuration | `.github/workflows/` | `.gitlab-ci.yml` |
| Organization Structure | Organizations | Groups |
| Nested Organization Structure | Teams and organizations | Groups and subgroups |
| Issue Tracking | GitHub Issues | GitLab Issues |
| Package Management | GitHub Packages | GitLab Package Registry |
| Container Images | GitHub Container Registry | GitLab Container Registry |

---

# 25. Interview Questions and Answers

### Q1. What is GitLab?

GitLab is a DevOps platform that provides Git repository hosting, code collaboration, CI/CD automation, security, and deployment capabilities.

### Q2. Is GitLab a version control system?

No. Git is the version control system. GitLab is a platform that uses Git.

### Q3. What is the difference between Git and GitLab?

Git tracks source code changes, while GitLab hosts Git repositories and provides collaboration and DevOps features.

### Q4. What is the difference between GitHub and GitLab?

Both provide Git repository hosting and collaboration. GitHub uses Pull Requests and GitHub Actions, while GitLab uses Merge Requests and GitLab CI/CD.

### Q5. What is a GitLab Project?

A GitLab Project is a workspace containing a Git repository and associated resources such as Issues, Merge Requests, and CI/CD pipelines.

### Q6. What is a GitLab Merge Request?

A Merge Request is a request to integrate changes from one branch into another.

### Q7. What is the difference between a Pull Request and a Merge Request?

They are similar concepts. GitHub calls it a Pull Request, while GitLab calls it a Merge Request.

### Q8. What is GitLab CI/CD?

GitLab CI/CD is an automation system used to build, test, and deploy applications.

### Q9. What is `.gitlab-ci.yml`?

It is the YAML configuration file used to define GitLab CI/CD pipelines, stages, jobs, and execution rules.

### Q10. What is a GitLab Runner?

A GitLab Runner is an application that executes CI/CD jobs.

### Q11. What is a GitLab Pipeline?

A pipeline is a collection of jobs organized into stages.

### Q12. What is the difference between a stage and a job?

A stage represents a logical phase of the pipeline. A job is an individual task executed within a stage.

### Q13. What are GitLab Groups?

Groups organize related projects and help manage membership and permissions.

### Q14. What are GitLab Subgroups?

Subgroups are groups created inside parent groups to provide hierarchical organization.

### Q15. What is GitLab Package Registry?

It is a feature used to store and distribute software packages.

### Q16. What is GitLab Container Registry?

It stores container images used in container-based application workflows.

### Q17. What is the difference between Package Registry and Container Registry?

Package Registry stores software packages, while Container Registry stores container images.

### Q18. Can GitLab deploy applications?

Yes. GitLab CI/CD can automate deployments to cloud platforms, servers, and container environments.

### Q19. What is a protected branch?

A protected branch has restrictions on operations such as pushing, merging, or deleting.

### Q20. What is GitLab Self-Managed?

It is a GitLab deployment hosted and administered on an organization's own infrastructure.

---

# 26. Knowledge Check

Try answering these questions without looking at the notes.

1. What is GitLab?
2. Is GitLab a version control system?
3. What is the difference between Git and GitLab?
4. What are the major features of GitLab?
5. What is the difference between GitHub and GitLab?
6. What is a GitLab Project?
7. What is the difference between a Project and a Repository?
8. What are GitLab's visibility levels?
9. How do you clone a GitLab repository?
10. Does GitLab use Git branches?
11. What is a protected branch?
12. What is a GitLab Merge Request?
13. What is the difference between a Pull Request and a Merge Request?
14. What are GitLab Issues?
15. What is GitLab CI/CD?
16. What is `.gitlab-ci.yml`?
17. What is a GitLab Runner?
18. What is the difference between GitLab and GitLab Runner?
19. What is a GitLab Pipeline?
20. What is the difference between a stage and a job?
21. What are GitLab Groups?
22. What are GitLab Subgroups?
23. What is GitLab Package Registry?
24. What is GitLab Container Registry?
25. What is the difference between Package Registry and Container Registry?
26. Can GitLab deploy applications to AWS?
27. What is GitLab Self-Managed?
28. How can GitLab help a full-stack development team?

---

# 27. Final Revision

| Topic | Key Point |
|---|---|
| GitLab | DevOps platform |
| Git | Distributed version control system |
| GitLab Project | Workspace for project resources |
| Repository | Stores Git source code and history |
| Merge Request | Proposes branch integration |
| Issue | Tracks bugs and tasks |
| CI/CD | Automates software delivery |
| `.gitlab-ci.yml` | Pipeline configuration file |
| Runner | Executes CI/CD jobs |
| Pipeline | Collection of jobs |
| Stage | Logical phase of pipeline |
| Job | Individual automation task |
| Group | Organizes related projects |
| Subgroup | Nested group |
| Package Registry | Stores software packages |
| Container Registry | Stores container images |
| Deployment | Releases applications into environments |
| Self-Managed | GitLab hosted on your infrastructure |

---

# Phase 41 Completed

You now understand the fundamentals of GitLab and how it differs from GitHub.

The next important step is learning how to create and manage GitLab projects in detail.

## Next Phase: Phase 42 – GitLab Projects

Topics we will cover:

1. Understanding GitLab Projects in depth.
2. Creating a blank project.
3. Creating a project from a template.
4. Importing existing repositories.
5. Project visibility settings.
6. Project initialization.
7. README management.
8. `.gitignore` configuration.
9. Project description and topics.
10. Project settings.
11. Project members and permissions.
12. Project access tokens.
13. Project cloning.
14. HTTPS and SSH repository URLs.
15. Managing project branches.
16. Managing project tags.
17. Project activity.
18. Project analytics.
19. Archiving and deleting projects.
20. Practical Expense Tracker project.

**Next: Phase 42 – GitLab Projects.**