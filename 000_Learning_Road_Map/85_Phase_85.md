# Phase 85: GitLab Advanced Ecosystem (Complete Guide)

In this phase, we will explore the advanced GitLab ecosystem and understand how GitLab works as a complete DevSecOps platform.

You have already learned:

- Git fundamentals.
- GitLab repositories and projects.
- Groups and subgroups.
- Merge Requests.
- Issues and Boards.
- GitLab CI/CD.
- GitLab security.
- GitLab Self-Managed.

Now we will explore the advanced tools and integrations that GitLab provides.

By the end of this phase, you will understand:

1. GitLab CLI.
2. GitLab REST API.
3. GitLab GraphQL API.
4. GitLab Webhooks.
5. GitLab Runners.
6. GitLab Container Registry.
7. GitLab Package Registry.
8. GitLab Environments.
9. GitLab Pages.
10. GitLab Security Dashboard.
11. GitLab Advanced Integrations.
12. GitLab Merge Request Automation.
13. Building a GitLab integration using Node.js.

---

# 1. Understanding the GitLab Ecosystem

GitLab is a DevSecOps platform that provides tools for the complete software development lifecycle.

DevSecOps means integrating development, security, and operations practices throughout software delivery.

GitLab combines many capabilities into one platform.

### GitLab Ecosystem Architecture

```text
                       GitLab
                          |
        +-----------------+-----------------+
        |                 |                 |
     Planning          Development       Operations
        |                 |                 |
      Issues           Repositories       CI/CD
      Boards           Branches           Runners
      Epics             Commits           Deployments
      Milestones        Merge Requests    Environments
        |                 |                 |
        +-----------------+-----------------+
                          |
                       Security
                          |
                +---------+---------+
                |         |         |
              SAST      DAST      SCA
                |         |         |
                +---------+---------+
                          |
                     Integrations
                          |
                +---------+---------+
                |         |         |
              APIs     Webhooks   Registries
```

### Major GitLab Components

| Component | Purpose |
|---|---|
| GitLab Repository | Store source code |
| GitLab CLI | Interact with GitLab from terminal |
| GitLab REST API | Programmatically access GitLab |
| GitLab GraphQL API | Query GitLab data |
| GitLab Webhooks | Receive event notifications |
| GitLab Runners | Execute CI/CD jobs |
| Container Registry | Store Docker images |
| Package Registry | Store software packages |
| Environments | Manage deployment targets |
| GitLab Pages | Host static websites |
| Security Dashboard | View security findings |
| Integrations | Connect external applications |

---

# 2. GitLab CLI

GitLab CLI is a command-line tool that allows you to interact with GitLab directly from your terminal.

One commonly used GitLab CLI tool is **glab**.

Official documentation: [GitLab CLI Documentation](https://docs.gitlab.com/cli/?utm_source=chatgpt.com)

## 2.1 Install GitLab CLI on Windows

You can install it using Windows Package Manager:

```powershell
winget install --id GLab.GLab
```

Alternatively, use the installation instructions on the official GitLab CLI website.

Verify installation:

```bash
glab --version
```

Example:

```text
glab version 1.x.x
```

The exact version depends on the installed release.

## 2.2 Authenticate with GitLab

Run:

```bash
glab auth login
```

You will configure:

- GitLab instance.
- Authentication method.
- Access token or supported authentication flow.

For GitLab.com, the host is:

```text
gitlab.com
```

Check authentication:

```bash
glab auth status
```

GitLab CLI can also be configured for self-managed GitLab instances.

## 2.3 View Project Information

Navigate to your local GitLab project:

```bash
cd expense-tracker
```

Run:

```bash
glab repo view
```

This displays information about the current GitLab project.

You can also specify a project:

```bash
glab repo view GROUP/PROJECT
```

## 2.4 Clone a GitLab Project

```bash
glab repo clone GROUP/PROJECT
```

Example:

```bash
glab repo clone my-company/expense-tracker
```

## 2.5 Create a GitLab Project

```bash
glab repo create expense-tracker
```

You can configure visibility and other project options through the interactive prompts or supported command flags.

## 2.6 Create an Issue

```bash
glab issue create
```

You can also provide details:

```bash
glab issue create \
  --title "Add CSV export feature" \
  --description "Implement CSV export functionality."
```

List issues:

```bash
glab issue list
```

View an issue:

```bash
glab issue view 42
```

## 2.7 Create a Merge Request

After creating a feature branch and pushing it:

```bash
git switch -c feature/csv-export
```

Implement your changes:

```bash
git add .
git commit -m "feat(expense): add CSV export"
git push -u origin feature/csv-export
```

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
glab mr view 15
```

Check out a Merge Request locally:

```bash
glab mr checkout 15
```

Merge a Merge Request:

```bash
glab mr merge 15
```

The operation is subject to your permissions and project merge rules.

## 2.8 GitLab CI/CD Commands

List pipelines:

```bash
glab pipeline list
```

View a pipeline:

```bash
glab pipeline view
```

List jobs:

```bash
glab job list
```

View project information:

```bash
glab repo view
```

### Important GitLab CLI Commands

| Command | Purpose |
|---|---|
| `glab auth login` | Authenticate |
| `glab auth status` | Check authentication |
| `glab repo create` | Create a project |
| `glab repo clone` | Clone a project |
| `glab repo view` | View project details |
| `glab issue create` | Create issue |
| `glab issue list` | List issues |
| `glab mr create` | Create Merge Request |
| `glab mr list` | List Merge Requests |
| `glab mr checkout` | Check out MR branch |
| `glab mr merge` | Merge MR |
| `glab pipeline list` | List pipelines |
| `glab job list` | List jobs |

**Important:** GitLab CLI commands and flags can vary between versions. Use `glab <command> --help` to inspect the syntax supported by your installed version.

---

# 3. GitLab REST API

GitLab provides a REST API that allows external applications to interact with GitLab programmatically.

Suppose you are building a developer dashboard using Next.js.

You want to display:

- Project information.
- Issues.
- Merge Requests.
- Contributors.
- Branches.
- Pipelines.
- Deployment information.

You can retrieve this information using the GitLab REST API.

Official documentation: [GitLab REST API Documentation](https://docs.gitlab.com/api/rest/?utm_source=chatgpt.com)

## 3.1 What Is the GitLab REST API?

The GitLab REST API is an HTTP-based interface.

Your application sends HTTP requests to GitLab and receives responses, usually in JSON format.

### Architecture

```text
       Next.js Application
                |
                |
                v
          HTTP Request
                |
                v
           GitLab API
                |
                |
                v
          JSON Response
                |
                v
        Next.js Application
```

## 3.2 GitLab API Base URL

For GitLab.com:

```text
https://gitlab.com/api/v4
```

For example:

```http
GET https://gitlab.com/api/v4/projects
```

This endpoint retrieves projects accessible to the authenticated user, subject to the endpoint's parameters and permissions.

## 3.3 Understanding HTTP Methods

GitLab REST API uses standard HTTP methods.

| Method | Purpose |
|---|---|
| GET | Retrieve data |
| POST | Create resources |
| PUT | Replace or update resources |
| PATCH | Partially update resources |
| DELETE | Delete resources |

Examples:

Retrieve project information:

```http
GET /projects/:id
```

Retrieve project issues:

```http
GET /projects/:id/issues
```

Create an issue:

```http
POST /projects/:id/issues
```

Retrieve Merge Requests:

```http
GET /projects/:id/merge_requests
```

Create a Merge Request:

```http
POST /projects/:id/merge_requests
```

## 3.4 Understanding Project ID

GitLab APIs frequently use project IDs.

For example:

```http
GET /projects/12345
```

Here, `12345` is the project ID.

You can also use a URL-encoded project path.

Suppose your project is:

```text
my-company/expense-tracker
```

The encoded path is:

```text
my-company%2Fexpense-tracker
```

Example:

```http
GET /projects/my-company%2Fexpense-tracker
```

This is useful when you don't want to look up the numeric project ID first.

## 3.5 Make Your First API Request

Using cURL:

```bash
curl "https://gitlab.com/api/v4/projects"
```

For public projects, some API endpoints can be accessed without authentication.

For private project information, authentication is generally required.

Example authenticated request:

```bash
curl \
  --header "PRIVATE-TOKEN: $GITLAB_TOKEN" \
  "https://gitlab.com/api/v4/projects"
```

Store the token in an environment variable rather than hardcoding it.

## 3.6 Retrieve Project Information

Example:

```bash
curl \
  --header "PRIVATE-TOKEN: $GITLAB_TOKEN" \
  "https://gitlab.com/api/v4/projects/12345"
```

Example response:

```json
{
  "id": 12345,
  "name": "Expense Tracker",
  "path": "expense-tracker",
  "path_with_namespace": "my-company/expense-tracker",
  "description": "Expense management application",
  "visibility": "private",
  "default_branch": "main"
}
```

The actual response includes many additional fields.

## 3.7 Retrieve Issues

Endpoint:

```http
GET /projects/:id/issues
```

Example:

```bash
curl \
  --header "PRIVATE-TOKEN: $GITLAB_TOKEN" \
  "https://gitlab.com/api/v4/projects/12345/issues?state=opened"
```

This retrieves open issues.

## 3.8 Create an Issue

Endpoint:

```http
POST /projects/:id/issues
```

Example:

```bash
curl --request POST \
  --header "PRIVATE-TOKEN: $GITLAB_TOKEN" \
  --data-urlencode "title=Add CSV export" \
  --data-urlencode "description=Implement CSV export functionality." \
  "https://gitlab.com/api/v4/projects/12345/issues"
```

Your token must have appropriate permissions to create issues.

## 3.9 Retrieve Merge Requests

Endpoint:

```http
GET /projects/:id/merge_requests
```

Example:

```bash
curl \
  --header "PRIVATE-TOKEN: $GITLAB_TOKEN" \
  "https://gitlab.com/api/v4/projects/12345/merge_requests?state=opened"
```

## 3.10 Create a Merge Request

Endpoint:

```http
POST /projects/:id/merge_requests
```

Example:

```bash
curl --request POST \
  --header "PRIVATE-TOKEN: $GITLAB_TOKEN" \
  --data-urlencode "source_branch=feature/csv-export" \
  --data-urlencode "target_branch=main" \
  --data-urlencode "title=Add CSV export" \
  "https://gitlab.com/api/v4/projects/12345/merge_requests"
```

This creates a Merge Request from `feature/csv-export` into `main`, assuming the branches exist and the token has the required permissions.

## 3.11 API Pagination

GitLab APIs commonly use page-based pagination.

Example:

```http
GET /projects/12345/issues?per_page=100&page=1
```

Next page:

```http
GET /projects/12345/issues?per_page=100&page=2
```

Important parameters:

| Parameter | Purpose |
|---|---|
| `page` | Page number |
| `per_page` | Number of records |
| `state` | Filter state |
| `order_by` | Sort field |
| `sort` | Sort direction |

GitLab may provide pagination information in response headers such as:

```text
X-Page
X-Per-Page
X-Next-Page
X-Total
X-Total-Pages
```

Your application should handle pagination rather than assuming all results arrive in one response.

---

# 4. GitLab API Authentication

GitLab supports multiple authentication mechanisms.

Common options include:

- Personal Access Tokens.
- Project Access Tokens.
- Group Access Tokens.
- OAuth 2.0 tokens.
- CI/CD job tokens.
- Deploy tokens, for supported use cases.

## 4.1 Personal Access Token

A Personal Access Token is associated with a GitLab user.

It allows API access based on its configured scopes and the user's permissions.

Example:

```bash
curl \
  --header "PRIVATE-TOKEN: $GITLAB_TOKEN" \
  "https://gitlab.com/api/v4/user"
```

## 4.2 Token Scopes

Common scopes include:

| Scope | Purpose |
|---|---|
| `read_api` | Read API data |
| `api` | Broad API access, including write operations |
| `read_repository` | Read repository data |
| `write_repository` | Write repository data through supported Git operations |
| `read_user` | Read permitted user information |

The exact requirements depend on the API endpoint and authentication method.

Use the smallest required scope.

## 4.3 Project Access Token

A Project Access Token is associated with a particular project.

It is useful when an automation process only needs access to one project.

Example:

```text
Expense Tracker Project
          |
          v
Project Access Token
          |
          v
Automation Application
```

This avoids using a personal account token when a project-specific credential is more appropriate.

## 4.4 Group Access Token

A Group Access Token is associated with a GitLab group.

It is useful when automation needs access across multiple projects within a group.

### Comparison

| Token | Scope of Association |
|---|---|
| Personal Access Token | User |
| Project Access Token | Project |
| Group Access Token | Group |
| CI/CD Job Token | Current CI/CD job and permitted resources |
| Deploy Token | Repository or registry access for supported operations |

### Security Best Practices

1. Never commit tokens to Git.
2. Use environment variables or secure secret stores.
3. Set expiration dates.
4. Select minimal scopes.
5. Rotate credentials periodically.
6. Revoke unused tokens.
7. Avoid logging token values.

---

# 5. GitLab GraphQL API

GitLab also provides a GraphQL API.

Official documentation: [GitLab GraphQL API Documentation](https://docs.gitlab.com/api/graphql/?utm_source=chatgpt.com)

GraphQL allows you to request specific fields from related resources.

## 5.1 GraphQL Endpoint

For GitLab.com:

```text
https://gitlab.com/api/graphql
```

For a self-managed instance, the endpoint uses that instance's domain.

## 5.2 Example GraphQL Query

Suppose you want project information.

```graphql
query {
  project(
    fullPath: "my-company/expense-tracker"
  ) {
    name
    description
    webUrl

    issues(
      first: 5
    ) {
      nodes {
        title
        state
      }
    }
  }
}
```

This query requests:

- Project name.
- Project description.
- Project URL.
- Five issues.
- Issue titles.
- Issue states.

The exact fields available depend on the GitLab GraphQL schema.

## 5.3 GraphQL Request Using cURL

```bash
curl \
  --request POST \
  --header "Content-Type: application/json" \
  --header "Authorization: Bearer $GITLAB_TOKEN" \
  --data '{"query":"query { currentUser { username name } }"}' \
  "https://gitlab.com/api/graphql"
```

Example response:

```json
{
  "data": {
    "currentUser": {
      "username": "developer",
      "name": "Developer"
    }
  }
}
```

The returned values depend on the authenticated account.

## 5.4 REST vs GraphQL

| Feature | REST API | GraphQL API |
|---|---|---|
| Endpoint | Multiple resource endpoints | Usually one GraphQL endpoint |
| Data Selection | Defined by endpoint | Selected by query |
| Operations | HTTP methods | Queries and mutations |
| Related Data | May require multiple requests | Can request related fields together |
| Pagination | Commonly page-based | Cursor-based connections |
| Best Use | Simple resource operations | Complex data queries |

### When Should You Use GraphQL?

Use GraphQL when your application needs multiple related fields and you want precise control over the requested data.

Use REST when you need straightforward resource operations.

---

# 6. GitLab Webhooks

GitLab Webhooks allow GitLab to send HTTP requests to external applications when configured events occur.

Official documentation: [GitLab Webhooks Documentation](https://docs.gitlab.com/user/project/integrations/webhooks/?utm_source=chatgpt.com)

## 6.1 What Is a GitLab Webhook?

A webhook is an event-driven HTTP notification.

Suppose a developer pushes code to GitLab.

GitLab can send an HTTP POST request to your Node.js server.

### Architecture

```text
       Developer Pushes Code
                 |
                 v
          GitLab Repository
                 |
                 v
             Push Event
                 |
                 v
           GitLab Webhook
                 |
                 v
           HTTP POST
                 |
                 v
        Your Express Server
                 |
                 v
         Process the Event
```

## 6.2 Common GitLab Webhook Events

| Event | Trigger |
|---|---|
| Push Events | Code is pushed |
| Tag Push Events | Tag is pushed |
| Issue Events | Issue activity |
| Merge Request Events | MR activity |
| Pipeline Events | Pipeline status changes |
| Job Events | Job activity |
| Release Events | Release activity |
| Deployment Events | Deployment activity |
| Wiki Events | Wiki changes |
| Note Events | Comments are created |

You configure which events should trigger the webhook.

## 6.3 Create a GitLab Webhook

Inside your GitLab project:

1. Open Settings.
2. Navigate to Webhooks.
3. Enter your webhook URL.
4. Configure a secret token.
5. Select the events.
6. Save the webhook.
7. Test the webhook.

The exact interface can vary by GitLab version.

## 6.4 Build a Webhook Server Using Express

Create a project:

```bash
mkdir gitlab-webhook-demo
cd gitlab-webhook-demo

npm init -y

npm install express
```

Create:

```text
server.js
```

Add:

```javascript
const express = require("express");

const app = express();

app.use(express.json());

app.post("/gitlab-webhook", (req, res) => {
  const event = req.header("X-Gitlab-Event");

  const payload = req.body;

  console.log("GitLab Event:", event);

  if (event === "Push Hook") {
    console.log("Push event received.");

    console.log(
      "Project:",
      payload.project.name
    );

    console.log(
      "Branch:",
      payload.ref
    );
  }

  if (event === "Merge Request Hook") {
    console.log("Merge Request event received.");

    console.log(
      "Action:",
      payload.object_attributes.action
    );

    console.log(
      "MR Title:",
      payload.object_attributes.title
    );
  }

  res.status(200).send("Webhook received.");
});

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

Run:

```bash
node server.js
```

Endpoint:

```text
http://localhost:3000/gitlab-webhook
```

For GitLab.com to reach your local server, expose the endpoint through a secure tunnel or deploy it publicly.

## 6.5 Verify GitLab Webhook Secret Token

GitLab supports a webhook secret token.

GitLab sends the configured token in the:

```text
X-Gitlab-Token
```

header.

Your application should compare it with the configured secret.

Example:

```javascript
const express = require("express");

const app = express();

app.use(express.json());

const WEBHOOK_SECRET =
  process.env.GITLAB_WEBHOOK_SECRET;

app.post("/gitlab-webhook", (req, res) => {
  const receivedToken = req.header(
    "X-Gitlab-Token"
  );

  if (!receivedToken || !WEBHOOK_SECRET) {
    return res.sendStatus(401);
  }

  const received = Buffer.from(receivedToken);

  const expected = Buffer.from(WEBHOOK_SECRET);

  const crypto = require("node:crypto");

  if (
    received.length !== expected.length ||
    !crypto.timingSafeEqual(received, expected)
  ) {
    return res.sendStatus(401);
  }

  const event = req.header("X-Gitlab-Event");

  console.log("Verified GitLab Event:", event);

  return res.sendStatus(200);
});

app.listen(3000, () => {
  console.log("Webhook server running");
});
```

### Important Security Practices

- Use HTTPS.
- Verify the secret token.
- Keep the secret outside source code.
- Validate event payloads.
- Prevent duplicate event processing.
- Avoid logging sensitive information.
- Return an appropriate HTTP response.
- Process expensive tasks asynchronously.

**Important distinction:** GitLab's `X-Gitlab-Token` secret-token mechanism is different from GitHub's `X-Hub-Signature-256` HMAC signature mechanism.

---

# 7. GitLab Runners

GitLab Runner is an application that executes CI/CD jobs.

You have already learned GitLab CI/CD.

Now we will understand the Runner architecture in greater detail.

Official documentation: [GitLab Runner Documentation](https://docs.gitlab.com/runner/?utm_source=chatgpt.com)

## 7.1 What Is GitLab Runner?

GitLab Runner is responsible for executing jobs defined in `.gitlab-ci.yml`.

For example:

```yaml
test:
  stage: test

  script:
    - npm install
    - npm test
```

GitLab creates a job, and an available Runner executes its commands.

### Architecture

```text
       Developer Pushes Code
                 |
                 v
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

## 7.2 Types of GitLab Runners

GitLab supports different Runner scopes.

| Runner Type | Scope |
|---|---|
| Instance Runner | Available across an instance, subject to configuration |
| Group Runner | Available to projects in a group and its eligible subgroups |
| Project Runner | Associated with a particular project |

Availability and configuration depend on your GitLab instance and permissions.

## 7.3 Runner Executors

An executor determines how a Runner executes jobs.

Common executors include:

| Executor | Purpose |
|---|---|
| Shell | Runs commands directly on the Runner host |
| Docker | Runs jobs in Docker containers |
| Docker Autoscaler | Creates or manages Docker-based execution capacity |
| Kubernetes | Runs jobs using Kubernetes |
| Instance | Uses cloud or virtual machine instances through supported configurations |

The executor you choose affects isolation, maintenance, and infrastructure requirements.

## 7.4 Shell Executor

The Shell executor runs job scripts directly on the Runner machine.

Example:

```yaml
test:
  stage: test

  script:
    - node --version
    - npm ci
    - npm test
```

The commands run in the Runner's configured shell environment.

Advantages:

- Simple setup.
- Direct access to host tools.
- Useful for controlled environments.

Disadvantages:

- Less isolation than container-based execution.
- Jobs may share the same machine environment.
- Requires careful host maintenance.

## 7.5 Docker Executor

The Docker executor runs jobs inside Docker containers.

Example:

```yaml
test:
  stage: test

  image: node:22

  script:
    - npm ci
    - npm test
```

Here:

```yaml
image: node:22
```

specifies the container image for the job.

Advantages:

- More consistent environments.
- Better isolation than ordinary shell execution.
- Easier dependency management.
- Different jobs can use different images.

## 7.6 Registering a GitLab Runner

The exact setup depends on your operating system and GitLab Runner version.

A typical process is:

1. Install GitLab Runner.
2. Create or obtain a Runner authentication token from GitLab.
3. Register the Runner.
4. Select an executor.
5. Configure tags if needed.
6. Start the Runner service.
7. Verify that it is online.

Modern GitLab Runner registration uses Runner authentication tokens rather than the older registration-token workflow.

Example command structure:

```bash
gitlab-runner register
```

The interactive process asks for details such as:

- GitLab URL.
- Runner authentication token.
- Description.
- Tags.
- Executor.

Check Runner status:

```bash
gitlab-runner status
```

Check version:

```bash
gitlab-runner --version
```

## 7.7 Runner Tags

You can assign tags to Runners.

Example Runner tags:

```text
node
docker
linux
production
```

Then select a Runner in `.gitlab-ci.yml`:

```yaml
build:
  stage: build

  tags:
    - docker
    - linux

  script:
    - npm ci
    - npm run build
```

GitLab schedules the job on an eligible Runner matching the required tags and other scheduling constraints.

## 7.8 Shared vs Specific Runners

A shared or instance-level Runner can serve multiple eligible projects.

A project-specific Runner is associated with one project.

Group Runners can serve eligible projects within a group.

Choose Runner scope based on:

- Security.
- Infrastructure.
- Team ownership.
- Workload.
- Required software.
- Deployment permissions.

### Important Security Consideration

Do not run untrusted code on a privileged Runner that has access to production secrets or sensitive infrastructure.

---

# 8. GitLab Container Registry

GitLab Container Registry allows you to store Docker and OCI-compatible container images.

Official documentation: [GitLab Container Registry Documentation](https://docs.gitlab.com/user/packages/container_registry/?utm_source=chatgpt.com)

## 8.1 What Is a Container Registry?

A container registry stores container images.

For example, you create an application using Node.js.

You build a Docker image:

```bash
docker build -t expense-tracker:latest .
```

You need a place to store this image so your deployment server can download it.

A container registry solves this problem.

### Architecture

```text
       Node.js Application
                |
                v
          Docker Build
                |
                v
         Docker Image
                |
                v
     GitLab Container Registry
                |
                v
       Deployment Server
                |
                v
         Run Container
```

## 8.2 GitLab Registry Address

GitLab Container Registry commonly uses:

```text
registry.gitlab.com
```

The image path generally follows:

```text
registry.gitlab.com/GROUP/PROJECT/IMAGE:TAG
```

Example:

```text
registry.gitlab.com/my-company/expense-tracker/backend:latest
```

The exact path is shown in the project's Container Registry section.

## 8.3 Build Docker Image

```bash
docker build -t expense-tracker:latest .
```

## 8.4 Tag Image

```bash
docker tag \
  expense-tracker:latest \
  registry.gitlab.com/my-company/expense-tracker/backend:latest
```

## 8.5 Authenticate

For local development, use a GitLab token with suitable registry permissions.

```bash
echo "$GITLAB_TOKEN" | docker login \
  registry.gitlab.com \
  -u USERNAME \
  --password-stdin
```

## 8.6 Push Image

```bash
docker push \
  registry.gitlab.com/my-company/expense-tracker/backend:latest
```

## 8.7 Pull Image

```bash
docker pull \
  registry.gitlab.com/my-company/expense-tracker/backend:latest
```

Now the deployment server can pull the image.

### Why Is This Useful?

You can:

- Store Docker images.
- Maintain image versions.
- Share images between environments.
- Integrate image building into GitLab CI/CD.
- Deploy the same image to staging and production.

---

# 9. GitLab Package Registry

GitLab Package Registry allows you to publish and manage software packages.

Official documentation: [GitLab Package Registry Documentation](https://docs.gitlab.com/user/packages/package_registry/?utm_source=chatgpt.com)

Supported package formats include:

- npm.
- Maven.
- NuGet.
- PyPI.
- Composer.
- Conan.
- Generic packages.
- Helm.

Availability and support can depend on GitLab version and configuration.

## 9.1 What Is a Package Registry?

Suppose you build a reusable JavaScript authentication library.

You want multiple projects to install it.

Instead of copying source files between repositories, you can publish the library to a package registry.

### Architecture

```text
     Authentication Library
                |
                v
          Build Package
                |
                v
       GitLab Package Registry
                |
          +-----+-----+
          |           |
          v           v
      Next.js      Express
      Project      Project
```

## 9.2 GitLab npm Package Registry

GitLab supports publishing npm packages.

The registry endpoint for a project commonly follows:

```text
https://gitlab.com/api/v4/projects/PROJECT_ID/packages/npm/
```

For a group-level registry, the endpoint uses the group path.

## 9.3 Configure `.npmrc`

For a project-level registry, an illustrative `.npmrc` might look like:

```ini
@my-company:registry=https://gitlab.com/api/v4/projects/12345/packages/npm/

//gitlab.com/api/v4/projects/12345/packages/npm/:_authToken=${NPM_TOKEN}
```

Here:

- `@my-company` is the npm scope.
- `12345` is the GitLab project ID.
- `NPM_TOKEN` is provided through an environment variable.

Do not commit a real token.

## 9.4 Configure package.json

Example:

```json
{
  "name": "@my-company/auth-library",
  "version": "1.0.0",
  "description": "Reusable authentication library"
}
```

The package name should match the intended registry scope and publishing configuration.

## 9.5 Publish Package

```bash
npm publish
```

Your authentication token must have the required package publishing permissions.

## 9.6 Install Package

In another project:

```bash
npm install @my-company/auth-library
```

Your `.npmrc` and authentication configuration must allow access to the package.

### Package Registry vs Container Registry

| Package Registry | Container Registry |
|---|---|
| Stores software packages | Stores container images |
| npm, Maven, PyPI, etc. | Docker/OCI images |
| Used by package managers | Used by container tools |
| Example: npm install | Example: docker pull |

---

# 10. GitLab Environments

GitLab Environments allow you to represent deployment targets.

For example:

```text
Development
Staging
Production
```

Official documentation: [GitLab Environments Documentation](https://docs.gitlab.com/ci/environments/?utm_source=chatgpt.com)

## 10.1 What Is an Environment?

An environment represents a place where your application is deployed.

Examples:

- Development server.
- Testing server.
- Staging server.
- Production server.

You can use environments to track deployments and configure deployment-related workflows.

## 10.2 Environment in `.gitlab-ci.yml`

Example:

```yaml
deploy_staging:
  stage: deploy

  script:
    - echo "Deploying to staging..."

  environment:
    name: staging
    url: https://staging.example.com
```

This job is associated with the `staging` environment.

## 10.3 Production Environment

```yaml
deploy_production:
  stage: deploy

  script:
    - echo "Deploying to production..."

  environment:
    name: production
    url: https://example.com

  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual
```

This configures a manual deployment job for the `main` branch.

The deployment only proceeds when the job is manually triggered and other pipeline and environment requirements are satisfied.

## 10.4 Deployment Flow

```text
        Developer Push
              |
              v
        GitLab Pipeline
              |
              v
           Testing
              |
              v
           Build
              |
              v
           Staging
              |
              v
       Manual Approval/Trigger
              |
              v
          Production
```

### Why Are Environments Useful?

They help you:

- Track deployments.
- Separate staging and production.
- Control production releases.
- Monitor deployment history.
- Associate deployments with commits.

---

# 11. GitLab Pages

GitLab Pages allows you to host static websites directly from a GitLab repository using CI/CD.

Official documentation: [GitLab Pages Documentation](https://docs.gitlab.com/user/project/pages/?utm_source=chatgpt.com)

## 11.1 What Is GitLab Pages?

It is a static website hosting service.

You can use it to host:

- HTML websites.
- CSS websites.
- JavaScript websites.
- Documentation.
- Static site generator output.

Example:

```text
GitLab Repository
       |
       v
HTML/CSS/JS Files
       |
       v
GitLab CI/CD
       |
       v
GitLab Pages
       |
       v
Published Website
```

## 11.2 Example Project

Create:

```text
my-website/
│
├── public/
│   └── index.html
│
└── .gitlab-ci.yml
```

Create `public/index.html`:

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">

  <title>My GitLab Website</title>
</head>

<body>

  <h1>Hello from GitLab Pages!</h1>

  <p>My website is hosted using GitLab Pages.</p>

</body>

</html>
```

## 11.3 Configure `.gitlab-ci.yml`

A simple Pages pipeline:

```yaml
stages:
  - deploy

deploy-pages:
  stage: deploy

  script:
    - echo "Publishing static website"

  pages:
    publish: public

  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
```

This uses the current `pages` job configuration to publish the `public` directory.

## 11.4 What Happens?

1. You push the code.
2. GitLab starts the pipeline.
3. The Pages job executes.
4. GitLab publishes the static files.
5. The website becomes available at its configured Pages URL.

The exact URL depends on your GitLab instance, project, and Pages domain configuration.

### GitLab Pages vs Render vs Vercel

| GitLab Pages | Render | Vercel |
|---|---|---|
| Static website hosting | Static and application hosting | Frontend and supported backend hosting |
| Integrated with GitLab CI/CD | Integrated deployment platform | Integrated deployment platform |
| Best suited to static content | Supports full applications | Particularly strong frontend framework integration |
| Does not run arbitrary server-side Node.js applications as a normal app service | Can run Node.js services | Supports supported serverless and other deployment models |

**Important:** A standard Next.js application with server-side rendering needs an appropriate hosting model. Static export can be hosted on GitLab Pages if the application is compatible with static output.

---

# 12. GitLab Security Dashboard

GitLab provides security capabilities to identify and manage vulnerabilities.

Official documentation: [GitLab Security Dashboard Documentation](https://docs.gitlab.com/user/application_security/security_dashboard/?utm_source=chatgpt.com)

## 12.1 What Is a Security Dashboard?

A Security Dashboard provides visibility into security findings.

It helps teams understand vulnerabilities detected by configured security scanners.

### Common Security Scanning Categories

| Scanner | Purpose |
|---|---|
| SAST | Analyze source code |
| DAST | Test a running application |
| Dependency Scanning | Detect vulnerable dependencies |
| Secret Detection | Detect exposed secrets |
| Container Scanning | Identify container image vulnerabilities |
| IaC Scanning | Detect insecure infrastructure configuration |

You have already learned these security concepts in Phase 73.

Now we will understand how they integrate with GitLab.

## 12.2 SAST

SAST stands for Static Application Security Testing.

It analyzes source code without needing to execute the application.

Example problems:

- SQL injection patterns.
- Insecure coding patterns.
- Hardcoded credentials.
- Potential unsafe operations.

## 12.3 DAST

DAST stands for Dynamic Application Security Testing.

It tests an application while it is running.

Example:

```text
Running Expense Tracker
          |
          v
      DAST Scanner
          |
          v
    HTTP Requests
          |
          v
   Application Responses
          |
          v
   Security Findings
```

It can identify certain runtime vulnerabilities that static analysis may not detect.

## 12.4 Dependency Scanning

Suppose your project has:

```json
{
  "dependencies": {
    "express": "4.18.0",
    "mongoose": "7.0.0"
  }
}
```

A dependency scanner checks whether your dependencies contain known vulnerabilities.

This is important because vulnerabilities may exist in third-party libraries.

## 12.5 Secret Detection

Secret detection helps identify exposed credentials in repository content.

Examples:

- API keys.
- Access tokens.
- Cloud credentials.
- Database passwords.

If a credential is exposed, rotate or revoke it immediately.

## 12.6 Container Scanning

Suppose you publish:

```text
expense-tracker:latest
```

A container scanner can inspect the image and its components for known vulnerabilities.

## 12.7 Enable Security Scanning

GitLab provides security scanning templates and CI/CD integration mechanisms.

An illustrative configuration:

```yaml
include:
  - template: Jobs/SAST.gitlab-ci.yml

  - template: Jobs/Dependency-Scanning.gitlab-ci.yml

  - template: Jobs/Secret-Detection.gitlab-ci.yml
```

The exact available templates, stages, and configuration depend on your GitLab version and security product entitlements.

Some security features require particular GitLab tiers or configurations.

---

# 13. GitLab Integrations

GitLab can integrate with external applications and services.

Official documentation: [GitLab Integrations Documentation](https://docs.gitlab.com/user/project/integrations/?utm_source=chatgpt.com)

Examples include:

- Slack.
- Jira.
- Jenkins.
- Kubernetes.
- External monitoring systems.
- Security tools.
- Deployment services.

## 13.1 Slack Integration

Imagine your team wants to receive notifications whenever:

- A Merge Request is created.
- A pipeline fails.
- An issue is opened.
- A deployment succeeds.

GitLab can integrate with Slack using supported integration mechanisms.

Architecture:

```text
      GitLab Project
             |
             v
         GitLab Event
             |
             v
         Integration
             |
             v
       Slack Channel
             |
             v
        Team Members
```

## 13.2 Jira Integration

Jira is used for project and issue tracking.

GitLab can integrate with Jira so development work and project tracking are connected.

Example:

```text
Jira Issue
    |
    v
Developer Creates Branch
    |
    v
GitLab Commit
    |
    v
Merge Request
    |
    v
Jira Issue Updated
```

The exact behavior depends on integration configuration.

## 13.3 Jenkins Integration

Jenkins is a CI/CD automation server.

You can connect GitLab and Jenkins using webhooks and supported integration mechanisms.

Example:

```text
Developer Push
      |
      v
GitLab Webhook
      |
      v
Jenkins Server
      |
      v
Build and Test
      |
      v
Deployment
```

### GitLab Integrations vs GitLab CI/CD

| Integrations | GitLab CI/CD |
|---|---|
| Connect external services | Automates development workflows |
| Exchange information with other tools | Executes pipeline jobs |
| Example: Slack notifications | Example: npm test |
| Example: Jira synchronization | Example: Docker build |

---

# 14. GitLab Merge Request Automation

GitLab Merge Requests can be integrated with automated workflows.

Suppose you want:

1. Every Merge Request to trigger tests.
2. Linting to run automatically.
3. Security scanning to execute.
4. Build to run.
5. Merge to be blocked when required checks fail.

This can be implemented using GitLab CI/CD and project settings.

## 14.1 Example Pipeline

Create:

```text
.gitlab-ci.yml
```

Add:

```yaml
stages:
  - validate
  - test
  - build

default:
  image: node:22

validate:
  stage: validate

  script:
    - npm ci
    - npm run lint

test:
  stage: test

  script:
    - npm ci
    - npm test

build:
  stage: build

  script:
    - npm ci
    - npm run build
```

This example assumes the project defines the relevant npm scripts and includes a committed lockfile.

## 14.2 Run Pipeline for Merge Requests

You can configure rules to run jobs only for Merge Request pipelines.

Example:

```yaml
test:
  stage: test

  script:
    - npm ci
    - npm test

  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
```

This runs the job for Merge Request pipeline events.

## 14.3 Merge Checks

GitLab provides project settings and branch protection mechanisms that help control when changes can be merged.

Depending on your project configuration, you can require:

- Successful pipelines.
- Approvals.
- Resolved discussions.
- Other merge conditions.

### Important

A pipeline merely running does not automatically mean GitLab blocks a merge. Configure the relevant merge checks and permissions.

---

# 15. GitLab Variables and Secrets

GitLab CI/CD variables allow you to configure values used during pipeline execution.

Suppose your Expense Tracker requires:

```text
DATABASE_URL
JWT_SECRET
RENDER_DEPLOY_HOOK
```

These values should not be committed to Git.

Official documentation: [GitLab CI/CD Variables Documentation](https://docs.gitlab.com/ci/variables/?utm_source=chatgpt.com)

## 15.1 Configure Variables

Inside your GitLab project:

1. Open Settings.
2. Navigate to CI/CD.
3. Find Variables.
4. Add a variable.
5. Configure its type and protection options where appropriate.

Example:

```text
DATABASE_URL = ...
JWT_SECRET = ...
```

## 15.2 Use Variables in `.gitlab-ci.yml`

```yaml
deploy:
  stage: deploy

  script:
    - echo "Deploying application..."
    - ./deploy.sh
```

Inside the shell script:

```bash
echo "Deployment started"
```

You can access variables through the process environment:

```bash
echo "$DATABASE_URL"
```

However, do not print secret values in real pipelines.

### Example: Render Deployment

```yaml
deploy:
  stage: deploy

  script:
    - |
      curl --fail --silent --show-error \
        -X POST "$RENDER_DEPLOY_HOOK"

  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
```

Store `RENDER_DEPLOY_HOOK` as a protected and masked variable where supported.

### Important Security Practices

- Protect production variables.
- Restrict their environment scope.
- Avoid exposing variables to untrusted pipelines.
- Use least privilege.
- Rotate credentials.
- Never print secret values.

---

# 16. GitLab Releases and Tags

GitLab supports releases associated with Git tags.

Official documentation: [GitLab Releases Documentation](https://docs.gitlab.com/user/project/releases/?utm_source=chatgpt.com)

You have already learned Semantic Versioning in Phase 66.

Now let's connect it with GitLab releases.

## 16.1 Create a Git Tag

```bash
git tag -a v1.0.0 -m "Release version 1.0.0"
```

Push the tag:

```bash
git push origin v1.0.0
```

## 16.2 Create a Release

You can create a release through the GitLab interface or API.

A release generally includes:

- Tag.
- Release name.
- Description.
- Release notes.
- Optional assets or links.

### Release Workflow

```text
Developer Completes Features
           |
           v
       Tests Pass
           |
           v
      Create Git Tag
           |
           v
       Push Tag
           |
           v
     Create Release
           |
           v
    Deploy Application
```

### Release vs Tag

| Tag | Release |
|---|---|
| Git reference to an object | Hosted release record |
| Identifies a version or point in history | Provides release information and assets |
| Created using Git commands | Managed through GitLab |
| Example: `v1.0.0` | Example: Expense Tracker 1.0.0 Release |

---

# 17. GitLab Pages vs GitLab Package Registry vs Container Registry

These three features serve different purposes.

| Feature | Purpose | Example |
|---|---|---|
| GitLab Pages | Host static websites | Portfolio website |
| Package Registry | Host software packages | npm library |
| Container Registry | Host container images | Docker image |

### Example

Suppose you develop a company application.

You might use:

```text
GitLab Pages
    |
    +-- Host Documentation Website

Package Registry
    |
    +-- Store Authentication npm Package

Container Registry
    |
    +-- Store Expense Tracker Docker Image
```

These services solve different distribution and hosting problems.

---

# 18. GitLab Advanced Ecosystem: Practical Project

Now let's combine the concepts.

## Project: GitLab DevOps Dashboard

Build an application that retrieves project information from GitLab.

### Requirements

Your application should display:

1. Project name.
2. Project description.
3. Project visibility.
4. Default branch.
5. Open issues.
6. Open Merge Requests.
7. Latest pipeline status.

### Project Structure

```text
gitlab-dashboard/
│
├── src/
│   ├── gitlab-api.js
│   ├── project.js
│   └── index.js
│
├── .env
├── .gitignore
└── package.json
```

## Step 1: Initialize Project

```bash
mkdir gitlab-dashboard
cd gitlab-dashboard

npm init -y

npm install dotenv
```

## Step 2: Configure Environment

Create `.env`:

```env
GITLAB_TOKEN=your_token_here
GITLAB_PROJECT_ID=12345
```

Create `.gitignore`:

```gitignore
node_modules/
.env
```

Never commit your actual token.

## Step 3: Create API Module

Create:

```text
src/gitlab-api.js
```

Add:

```javascript
require("dotenv").config();

const BASE_URL = "https://gitlab.com/api/v4";

async function gitlabRequest(endpoint) {
  const response = await fetch(
    `${BASE_URL}${endpoint}`,
    {
      headers: {
        "PRIVATE-TOKEN": process.env.GITLAB_TOKEN
      }
    }
  );

  if (!response.ok) {
    throw new Error(
      `GitLab API Error: ${response.status}`
    );
  }

  return response.json();
}

module.exports = {
  gitlabRequest
};
```

## Step 4: Create Project Module

Create:

```text
src/project.js
```

Add:

```javascript
const {
  gitlabRequest
} = require("./gitlab-api");

async function getProject(projectId) {
  const data = await gitlabRequest(
    `/projects/${projectId}`
  );

  return {
    id: data.id,

    name: data.name,

    description: data.description,

    visibility: data.visibility,

    defaultBranch: data.default_branch,

    webUrl: data.web_url
  };
}

module.exports = {
  getProject
};
```

## Step 5: Create Entry Point

Create:

```text
src/index.js
```

Add:

```javascript
require("dotenv").config();

const {
  getProject
} = require("./project");

async function main() {
  try {
    const project = await getProject(
      process.env.GITLAB_PROJECT_ID
    );

    console.log("\nGitLab Project Dashboard");

    console.log("------------------------");

    console.log("ID:", project.id);

    console.log("Name:", project.name);

    console.log(
      "Description:",
      project.description
    );

    console.log(
      "Visibility:",
      project.visibility
    );

    console.log(
      "Default Branch:",
      project.defaultBranch
    );

    console.log("URL:", project.webUrl);

  } catch (error) {
    console.error(error.message);
  }
}

main();
```

## Step 6: Run Application

```bash
node src/index.js
```

You now have a basic GitLab API integration.

## Step 7: Extend the Project

Try adding:

- Issue listing.
- Merge Request listing.
- Pipeline listing.
- Branch listing.
- Commit history.
- Project members.
- Pagination.
- GraphQL queries.

This will give you practical experience integrating GitLab into a Node.js application.

---

# 19. GitHub vs GitLab: Advanced Ecosystem Comparison

You have now studied both platforms in detail.

Let's compare their major capabilities.

| Feature | GitHub | GitLab |
|---|---|---|
| Repository Hosting | GitHub Repositories | GitLab Projects |
| CLI | `gh` | `glab` |
| REST API | GitHub REST API | GitLab REST API |
| GraphQL API | Supported | Supported |
| Event Notifications | Webhooks | Webhooks |
| CI/CD | GitHub Actions | GitLab CI/CD |
| CI/CD Execution | GitHub-hosted/self-hosted runners | GitLab Runners |
| Container Registry | GitHub Container Registry | GitLab Container Registry |
| Package Registry | GitHub Packages | GitLab Package Registry |
| Cloud Development | Codespaces | Web IDE and other development environment integrations |
| Static Hosting | GitHub Pages | GitLab Pages |
| AI Development | GitHub Copilot | GitLab Duo |
| Security Analysis | GitHub security features | GitLab application security features |
| Project Management | GitHub Projects | GitLab Issues, Boards, Epics and related planning tools |
| Release Management | GitHub Releases | GitLab Releases |

### Important Difference

GitHub and GitLab overlap significantly, but their platform architecture, feature packaging, configuration, and pricing models differ.

GitLab is particularly known for integrating source control, CI/CD, security, and deployment workflows into a single DevSecOps platform.

GitHub has a broad ecosystem of repositories, collaboration tools, GitHub Actions, integrations, and third-party applications.

Neither platform is universally better. The right choice depends on team requirements, existing infrastructure, security needs, integrations, and operating model.

---

# 20. Common GitLab Advanced Ecosystem Mistakes

| Mistake | Correct Approach |
|---|---|
| Committing GitLab tokens | Store tokens in secure variables |
| Using broad token scopes | Use minimum required permissions |
| Running untrusted code on privileged Runners | Isolate untrusted workloads |
| Ignoring Runner tags | Configure suitable tags |
| Assuming every project has a Runner available | Verify Runner availability |
| Publishing Docker images without versioning | Use meaningful tags |
| Exposing production variables to all jobs | Protect and scope variables |
| Assuming a pipeline automatically blocks merging | Configure merge checks |
| Trusting webhook payloads without verification | Validate webhook secret tokens |
| Ignoring API pagination | Retrieve all required pages |
| Using GitLab Pages for dynamic Node.js applications | Use an appropriate application hosting platform |
| Ignoring dependency vulnerabilities | Enable suitable dependency scanning |

---

# 21. GitLab Advanced Ecosystem Interview Questions

## Beginner Level

**1. What is GitLab CLI?**

GitLab CLI (`glab`) is a command-line tool for interacting with GitLab projects, issues, Merge Requests, and pipelines.

**2. What is GitLab REST API?**

It is an HTTP-based interface for interacting programmatically with GitLab resources.

**3. What is GitLab GraphQL API?**

It is an API that allows applications to query GitLab data using GraphQL.

**4. What is a GitLab Webhook?**

A webhook sends an HTTP notification to an external server when a configured GitLab event occurs.

**5. What is GitLab Runner?**

GitLab Runner is an application that executes CI/CD jobs.

**6. What is GitLab Container Registry?**

It is a service for storing and managing container images.

**7. What is GitLab Package Registry?**

It is a service for publishing and managing software packages.

**8. What is GitLab Pages?**

It is a static website hosting service integrated with GitLab CI/CD.

## Intermediate Level

**9. What is the difference between Project Access Token and Personal Access Token?**

A Personal Access Token is associated with a user. A Project Access Token is associated with a specific project.

**10. What is a Group Access Token?**

It is a token associated with a group and can be used for authorized operations within its permitted scope.

**11. What are GitLab Runner executors?**

Executors define how GitLab Runner executes jobs, such as Shell, Docker, or Kubernetes.

**12. What is the difference between Shell and Docker executors?**

Shell executes commands directly on the Runner host. Docker executes commands inside containers.

**13. What is the purpose of Runner tags?**

Tags help GitLab select eligible Runners for specific jobs.

**14. What is a GitLab Environment?**

An environment represents a deployment target such as staging or production.

**15. What is the difference between GitLab Pages and Container Registry?**

Pages hosts static websites, while Container Registry stores container images.

## Advanced Level

**16. How would you build an application that integrates with GitLab?**

Use GitLab APIs, appropriate authentication, pagination, error handling, and optionally webhooks for event notifications.

**17. How do GitLab Webhooks work?**

GitLab sends an HTTP POST request to a configured endpoint when a selected event occurs.

**18. Why should webhook secret tokens be verified?**

To help ensure the incoming request contains the expected configured secret.

**19. How would you publish a Docker image using GitLab CI/CD?**

Build an image, authenticate to GitLab Container Registry, tag it, and push it using a properly configured pipeline.

**20. What is GitLab Security Dashboard?**

It provides visibility into security findings from configured security scanning capabilities.

**21. What is SAST?**

Static Application Security Testing analyzes source code for potential vulnerabilities.

**22. What is DAST?**

Dynamic Application Security Testing analyzes a running application.

**23. What is Dependency Scanning?**

It checks project dependencies for known vulnerabilities.

**24. What is Secret Detection?**

It identifies potentially exposed credentials in repository content.

**25. What is the difference between GitLab Integrations and GitLab CI/CD?**

Integrations connect GitLab with external tools. CI/CD automates software validation, building, and deployment workflows.

---

# 22. Knowledge Check

Try answering these questions without looking at the notes.

1. What is the GitLab ecosystem?
2. What is GitLab CLI?
3. How do you authenticate using `glab`?
4. What is GitLab REST API?
5. What is the GitLab API base URL?
6. What is the difference between a numeric project ID and an encoded project path?
7. What are the common HTTP methods used by GitLab REST API?
8. What is a Personal Access Token?
9. What is a Project Access Token?
10. What is a Group Access Token?
11. What is GitLab GraphQL API?
12. What is the difference between REST and GraphQL?
13. What is a GitLab Webhook?
14. What is the `X-Gitlab-Token` header?
15. What is GitLab Runner?
16. What are the different Runner scopes?
17. What is a Shell executor?
18. What is a Docker executor?
19. What is the purpose of Runner tags?
20. What is GitLab Container Registry?
21. What is GitLab Package Registry?
22. What is the difference between Package Registry and Container Registry?
23. What is a GitLab Environment?
24. What is GitLab Pages?
25. What is SAST?
26. What is DAST?
27. What is Dependency Scanning?
28. What is GitLab Security Dashboard?
29. How can GitLab integrate with Slack and Jira?
30. How would you build a GitLab dashboard using Node.js?

---

# 23. Phase 85 Revision Notes

| Concept | Important Point |
|---|---|
| GitLab CLI | Interact with GitLab from terminal |
| `glab` | GitLab command-line tool |
| REST API | HTTP-based integration |
| GraphQL API | Query specific related data |
| Personal Access Token | User-associated authentication |
| Project Access Token | Project-associated authentication |
| Group Access Token | Group-associated authentication |
| Webhooks | Event-driven notifications |
| `X-Gitlab-Token` | Webhook secret-token header |
| GitLab Runner | Executes CI/CD jobs |
| Shell Executor | Runs commands on Runner host |
| Docker Executor | Runs commands inside containers |
| Runner Tags | Help select eligible Runners |
| Container Registry | Stores container images |
| Package Registry | Stores software packages |
| Environments | Represent deployment targets |
| GitLab Pages | Hosts static websites |
| SAST | Static code security analysis |
| DAST | Runtime application security testing |
| Dependency Scanning | Identifies vulnerable dependencies |
| Secret Detection | Detects exposed credentials |
| Security Dashboard | Displays security findings |
| Integrations | Connects external applications |
| GitLab Releases | Manages software release information |

---

# Phase 85 Completed

You have now learned:

- GitLab CLI installation and commands.
- GitLab REST API.
- GitLab GraphQL API.
- API authentication.
- Personal, Project, and Group Access Tokens.
- API pagination.
- GitLab Webhooks.
- Webhook secret-token verification.
- GitLab Runners.
- Runner scopes and executors.
- Runner tags.
- GitLab Container Registry.
- GitLab Package Registry.
- GitLab Environments.
- GitLab Pages.
- GitLab Security Dashboard.
- SAST, DAST, and Dependency Scanning.
- GitLab integrations.
- Merge Request automation.
- CI/CD variables and secrets.
- GitLab releases and tags.
- Building a GitLab integration using Node.js.

## Next: Phase 86 – GitHub vs GitLab: Advanced Comparison

In the next phase, we will compare GitHub and GitLab in depth, including:

1. Architecture and platform design.
2. Repository management.
3. Branch protection.
4. Pull Requests vs Merge Requests.
5. GitHub Actions vs GitLab CI/CD.
6. Runners and execution environments.
7. Security capabilities.
8. Package and Container Registries.
9. APIs and webhooks.
10. Pricing and deployment models.
11. Enterprise capabilities.
12. Which platform to choose for different software development scenarios.