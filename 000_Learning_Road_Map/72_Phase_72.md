# Phase 72: Secrets Management – Complete Learning Guide

## 1. What Is Secrets Management?

**Secrets management** is the process of securely storing, accessing, distributing, rotating, and protecting sensitive information used by applications and development environments.

In software development, applications frequently need credentials to communicate with external services.

For example, your Expense Tracker application might need:

- MongoDB connection strings.
- Database passwords.
- JWT signing secrets.
- AWS access keys.
- Cloudinary API secrets.
- Payment gateway credentials.
- Email service API keys.
- Third-party API tokens.

These values are called **secrets** because unauthorized access to them can compromise your application or infrastructure.

### Example

Suppose your Node.js backend connects to MongoDB.

An insecure implementation:

```javascript
const mongoose = require("mongoose");

mongoose.connect(
  "mongodb+srv://admin:password123@cluster.mongodb.net/expense_tracker"
);
```

What's wrong?

The database username and password are directly written in the source code.

Anyone who accesses this file can potentially access your database.

A better implementation:

```javascript
const mongoose = require("mongoose");

mongoose.connect(process.env.MONGODB_URI);
```

The actual database connection string is stored outside the source code.

This is one of the fundamental principles of secrets management.

---

# 2. Understanding Different Types of Secrets

Applications use different types of sensitive information.

| Secret Type | Example | Purpose |
|---|---|---|
| Database Credentials | MongoDB username/password | Database authentication |
| API Keys | OpenAI API key | Access external APIs |
| JWT Secret | JWT signing key | Sign and verify tokens |
| AWS Credentials | Access key and secret key | AWS authentication |
| Payment Credentials | Payment gateway secret | Process payments |
| SMTP Credentials | Email service password | Send emails |
| OAuth Client Secret | OAuth client secret | Authenticate applications |
| Private SSH Key | SSH private key | Secure authentication |
| Encryption Key | AES encryption key | Encrypt and decrypt data |
| Webhook Secret | Webhook signing secret | Verify incoming webhooks |

### Example: Full-Stack Application

Suppose you have:

```text
Expense Tracker
│
├── frontend/
│   └── Next.js
│
├── backend/
│   └── Node.js + Express
│
└── database/
    └── MongoDB
```

Your backend might require:

```env
PORT=5000

MONGODB_URI=mongodb://localhost:27017/expense_tracker

JWT_SECRET=your_jwt_secret

OPENAI_API_KEY=your_openai_api_key

CLOUDINARY_API_SECRET=your_cloudinary_secret
```

All these values should be protected.

---

# 3. Understanding Why Secrets Should Not Be Hardcoded

Hardcoding means directly writing sensitive values into application source code.

### Bad Example

```javascript
const config = {
  database: {
    username: "admin",
    password: "my-secret-password"
  },

  jwtSecret: "super-secret-key",

  apiKey: "real-api-key"
};
```

### Problems With Hardcoding

**1. Source Code Exposure**

Anyone who can access the repository may obtain the credentials.

**2. Git History Exposure**

Even if you remove the credentials in a later commit, the original commit may still contain them.

**3. Environment Dependency**

Development, testing, and production environments usually require different credentials.

**4. Difficult Rotation**

Changing a hardcoded credential may require modifying and redeploying source code.

**5. Accidental Public Exposure**

A developer may accidentally push a private repository or file to a public repository.

### Better Approach

```javascript
const config = {
  database: {
    uri: process.env.MONGODB_URI
  },

  jwtSecret: process.env.JWT_SECRET,

  apiKey: process.env.OPENAI_API_KEY
};
```

Now the application retrieves sensitive values from its environment.

---

# 4. Understanding Environment Variables

An **environment variable** is a named value provided to a running process by its environment.

For example:

```text
PORT=5000
NODE_ENV=production
JWT_SECRET=some-secret-value
```

Your application can access these variables at runtime.

### In Node.js

Node.js provides:

```javascript
process.env
```

Example:

```javascript
console.log(process.env.PORT);
```

If the environment variable exists:

```text
5000
```

If it does not exist, the result is generally:

```javascript
undefined
```

### Set Environment Variables in Windows PowerShell

For the current PowerShell session:

```powershell
$env:PORT = "5000"
```

Check the value:

```powershell
$env:PORT
```

Run your application:

```powershell
node app.js
```

### Set Environment Variables in Linux/macOS/Git Bash

```bash
export PORT=5000
```

Check:

```bash
echo $PORT
```

### Important Characteristics

Environment variables:

- Are provided to processes at runtime.
- Can vary between environments.
- Help separate configuration from source code.
- Are commonly used for secrets.
- Are not automatically encrypted merely because they are environment variables.

**Important:** Environment variables are a way to provide configuration, not a complete secrets-management system.

---

# 5. Understanding `.env` Files

A `.env` file stores environment variables in a simple text format.

It is commonly used during local development.

### Example Project Structure

```text
expense-tracker/
│
├── src/
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   └── app.js
│
├── .env
├── .env.example
├── .gitignore
├── package.json
└── package-lock.json
```

### Example `.env`

```env
PORT=5000

NODE_ENV=development

MONGODB_URI=mongodb://localhost:27017/expense_tracker

JWT_SECRET=your_actual_secret

OPENAI_API_KEY=your_actual_api_key
```

This file contains the actual local configuration.

### Important

The `.env` file should generally not be committed to Git.

Add it to `.gitignore`:

```gitignore
.env
.env.local
.env.development
.env.production
```

A broader pattern is also common:

```gitignore
.env.*
!.env.example
```

This ignores `.env` and environment-specific variants while allowing `.env.example` to be committed.

---

# 6. Understanding `.env.example`

A `.env.example` file documents which environment variables the application requires.

It contains placeholders instead of real credentials.

### Example

```env
PORT=5000

NODE_ENV=development

MONGODB_URI=

JWT_SECRET=

OPENAI_API_KEY=

CLOUDINARY_CLOUD_NAME=

CLOUDINARY_API_KEY=

CLOUDINARY_API_SECRET=
```

Unlike the real `.env` file, `.env.example` should generally be committed to Git.

### Why Is `.env.example` Important?

Imagine another developer clones your repository.

They see:

```text
.env.example
```

They can understand which configuration variables are required.

They can create their own `.env` file:

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Then they add their own credentials.

### `.env` vs `.env.example`

| Feature | `.env` | `.env.example` |
|---|---|---|
| Contains actual credentials | Usually yes | No |
| Contains placeholders | Not necessarily | Yes |
| Should be committed | Generally no | Generally yes |
| Used by local application | Yes | Usually no |
| Helps developers configure project | Yes | Yes |

**Best Practice:** Whenever you add a new environment variable, update `.env.example` and the project documentation.

---

# 7. Loading `.env` Files in Node.js

Node.js applications commonly use the `dotenv` package to load `.env` files.

### Step 1: Install dotenv

```bash
npm install dotenv
```

### Step 2: Create `.env`

```env
PORT=5000

MONGODB_URI=mongodb://localhost:27017/expense_tracker

JWT_SECRET=my-local-secret
```

### Step 3: Load Environment Variables

In your application entry point:

```javascript
require("dotenv").config();

console.log(process.env.PORT);
console.log(process.env.MONGODB_URI);
```

Expected output:

```text
5000
mongodb://localhost:27017/expense_tracker
```

### Step 4: Use Environment Variables

```javascript
require("dotenv").config();

const express = require("express");

const app = express();

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

### Important

Load environment variables before importing modules that depend on them.

For example:

```javascript
require("dotenv").config();

const database = require("./config/database");
```

If `database.js` reads `process.env.MONGODB_URI` during module initialization, loading dotenv afterward may be too late.

### Modern Node.js Alternative

Recent Node.js versions also support loading environment files directly:

```bash
node --env-file=.env app.js
```

This can eliminate the need for `dotenv` in some projects.

The exact availability depends on your Node.js version.

---

# 8. Understanding Environment Variables in Express.js

Let's build a practical Express configuration.

### Project Structure

```text
backend/
│
├── config/
│   └── database.js
│
├── controllers/
│
├── routes/
│
├── middleware/
│
├── .env
├── .env.example
├── .gitignore
├── app.js
└── package.json
```

### `.env`

```env
PORT=5000

NODE_ENV=development

MONGODB_URI=mongodb://localhost:27017/expense_tracker

JWT_SECRET=your_local_secret
```

### `config/database.js`

```javascript
const mongoose = require("mongoose");

async function connectDatabase() {
  try {
    await mongoose.connect(process.env.MONGODB_URI);

    console.log("MongoDB connected successfully");
  } catch (error) {
    console.error("MongoDB connection failed");

    process.exit(1);
  }
}

module.exports = connectDatabase;
```

### `app.js`

```javascript
require("dotenv").config();

const express = require("express");
const connectDatabase = require("./config/database");

const app = express();

app.use(express.json());

const PORT = process.env.PORT || 5000;

async function startServer() {
  await connectDatabase();

  app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
  });
}

startServer();
```

### Why Is This Better?

- Credentials are not hardcoded.
- Development and production can use different configurations.
- The same code can run in multiple environments.
- Developers can maintain separate local configuration.

---

# 9. Validate Required Environment Variables

One common mistake is starting an application when required environment variables are missing.

For example:

```javascript
mongoose.connect(process.env.MONGODB_URI);
```

If `MONGODB_URI` is undefined, the application may fail later with a confusing error.

A better approach is to validate configuration at startup.

### Example

Create:

```text
config/env.js
```

```javascript
const requiredVariables = [
  "PORT",
  "MONGODB_URI",
  "JWT_SECRET"
];

for (const variable of requiredVariables) {
  if (!process.env[variable]) {
    throw new Error(
      `Missing required environment variable: ${variable}`
    );
  }
}

module.exports = {
  port: Number(process.env.PORT),
  mongodbUri: process.env.MONGODB_URI,
  jwtSecret: process.env.JWT_SECRET
};
```

Now import the configuration:

```javascript
const config = require("./config/env");
```

Use it:

```javascript
console.log(config.port);
```

### Important Improvement

For production applications, validate types and formats as well.

For example:

- Port must be a valid integer.
- MongoDB URI must have an expected format.
- JWT secret must meet the application's cryptographic requirements.
- Required API keys must not be empty.

Libraries such as Zod and Joi can help with environment validation.

---

# 10. Understanding Environment Variables in Next.js

Next.js has its own environment variable conventions.

This is especially important because Next.js supports both server-side and client-side code.

### Common Environment Files

```text
.env
.env.local
.env.development
.env.production
.env.test
```

Next.js loads environment files according to its environment and documented precedence rules.

For local development, `.env.local` is commonly used.

### Example

```text
my-next-app/
│
├── app/
├── components/
├── public/
├── .env.local
├── .env.example
├── .gitignore
└── package.json
```

### `.env.local`

```env
DATABASE_URL=mongodb://localhost:27017/my_database

JWT_SECRET=my_secret

OPENAI_API_KEY=my_api_key
```

Next.js automatically loads supported environment files.

You generally do not need to install `dotenv` just to load standard Next.js environment files.

### Access Variables on the Server

```javascript
const databaseUrl = process.env.DATABASE_URL;
```

Example in a server-side route handler:

```typescript
export async function GET() {
  const databaseUrl = process.env.DATABASE_URL;

  // Use the connection string on the server.

  return Response.json({
    message: "Server environment accessed"
  });
}
```

The actual secret should never be returned in the response.

---

# 11. Understanding `NEXT_PUBLIC_`

This is one of the most important Next.js security concepts.

In Next.js, environment variables beginning with:

```text
NEXT_PUBLIC_
```

are exposed to client-side JavaScript when referenced by application code.

### Example

```env
NEXT_PUBLIC_API_URL=https://api.example.com
```

You can access it in a Client Component:

```tsx
"use client";

export default function Home() {
  return (
    <div>
      API URL: {process.env.NEXT_PUBLIC_API_URL}
    </div>
  );
}
```

This is appropriate because the API URL is not a secret.

### Dangerous Example

```env
NEXT_PUBLIC_DATABASE_PASSWORD=secret123
```

```javascript
const password = process.env.NEXT_PUBLIC_DATABASE_PASSWORD;
```

This is dangerous because the variable is exposed to browser-side code.

Anyone can inspect the browser's downloaded JavaScript or runtime behavior to discover it.

### Correct vs Incorrect

| Variable | Should Use `NEXT_PUBLIC_`? |
|---|---|
| Public API base URL | Yes, if intended to be public |
| Database password | No |
| JWT signing secret | No |
| OpenAI API key | No |
| Cloudinary public cloud name | Usually yes |
| Cloudinary API secret | No |
| Public analytics ID | Often yes |
| AWS secret access key | No |

### Important Rule

**Never use `NEXT_PUBLIC_` for sensitive credentials.**

Also remember that a variable without this prefix is not automatically safe in every situation.

If server-side code passes a secret to a Client Component, returns it through an API response, or embeds it in HTML, the secret can still be exposed.

---

# 12. Understanding Frontend vs Backend Secrets

This is a fundamental full-stack security concept.

Consider this architecture:

```text
             Browser
                |
                v
          Next.js Frontend
                |
                v
          Express Backend
                |
        +-------+-------+
        |               |
        v               v
     MongoDB        External API
```

The browser is controlled by the end user.

Therefore, you cannot reliably hide credentials inside frontend JavaScript.

### Frontend Environment Variables

Examples:

```env
NEXT_PUBLIC_API_URL=https://api.example.com

NEXT_PUBLIC_APP_NAME=Expense Tracker
```

These values are intended to be public.

### Backend Environment Variables

Examples:

```env
MONGODB_URI=mongodb+srv://...

JWT_SECRET=...

OPENAI_API_KEY=...

AWS_SECRET_ACCESS_KEY=...
```

These must remain on the server.

### Example: Calling OpenAI Securely

Incorrect approach:

```javascript
// Client-side code

const response = await fetch("https://api.openai.com/v1/...", {
  headers: {
    Authorization: `Bearer ${process.env.NEXT_PUBLIC_OPENAI_API_KEY}`
  }
});
```

The API key is exposed to the browser.

Better architecture:

```text
Browser
   |
   v
Your Backend API
   |
   v
OpenAI API
```

The frontend calls your backend:

```javascript
const response = await fetch("/api/ai");
```

The backend uses the secret:

```javascript
const apiKey = process.env.OPENAI_API_KEY;
```

The credential remains on the server, provided the backend does not expose it through responses or logs.

---

# 13. Understanding Environment-Specific Configuration

Applications typically run in multiple environments.

### Common Environments

| Environment | Purpose |
|---|---|
| Development | Local development |
| Testing | Automated testing |
| Staging | Pre-production testing |
| Production | Live application |

Each environment may require different credentials.

### Example

Development:

```env
NODE_ENV=development

MONGODB_URI=mongodb://localhost:27017/expense_tracker_dev
```

Staging:

```env
NODE_ENV=staging

MONGODB_URI=mongodb+srv://staging-cluster/expense_tracker
```

Production:

```env
NODE_ENV=production

MONGODB_URI=mongodb+srv://production-cluster/expense_tracker
```

### Why Separate Environments?

Suppose a developer accidentally runs a database migration.

If local development uses the production database, real customer data could be damaged.

Separate environments reduce this risk.

**Best Practice:** Use separate credentials, databases, and access permissions for development, staging, and production.

---

# 14. Managing Secrets in GitHub Actions

GitHub Actions supports secure storage of credentials used by automated workflows.

These are commonly called **GitHub Actions Secrets**.

Suppose you deploy your Node.js application through GitHub Actions.

The workflow needs:

```text
DEPLOY_SERVER
DEPLOY_USERNAME
DEPLOY_PRIVATE_KEY
```

You should not hardcode these values in the workflow file.

### Step 1: Open Repository Settings

Navigate to:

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

### Step 2: Create a Repository Secret

Example:

```text
Name: DEPLOY_PRIVATE_KEY

Value: Your private deployment key
```

Add the other required secrets.

### Step 3: Access Secrets in a Workflow

Example:

```yaml
name: Deployment

on:
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Deploy
        env:
          DEPLOY_SERVER: ${{ secrets.DEPLOY_SERVER }}
          DEPLOY_USERNAME: ${{ secrets.DEPLOY_USERNAME }}
        run: |
          echo "Deployment target: $DEPLOY_SERVER"
          echo "Deployment user: $DEPLOY_USERNAME"
```

This example only demonstrates accessing secrets. It does not perform an actual deployment.

### Important

GitHub Actions supports several secret scopes:

| Secret Type | Availability |
|---|---|
| Repository Secret | Available to permitted workflows in one repository |
| Environment Secret | Available to jobs referencing the configured environment |
| Organization Secret | Shared with selected repositories according to organization settings |

### Repository vs Environment Secrets

Suppose you have:

```text
Development
Staging
Production
```

You can create separate GitHub environments.

Each environment can have its own secrets and deployment protection rules.

Example:

```text
GitHub Repository
       |
       +------ Development
       |          |
       |          +-- DEV_DATABASE_URL
       |
       +------ Staging
       |          |
       |          +-- STAGING_DATABASE_URL
       |
       +------ Production
                  |
                  +-- PROD_DATABASE_URL
```

This prevents the same credentials from being reused everywhere.

### Important Security Practices

- Never print secrets using `echo`.
- Avoid passing secrets through command-line arguments where they may be exposed.
- Restrict which workflows can access production secrets.
- Use environment approval rules for sensitive deployments.
- Never expose secrets to untrusted fork pull requests.
- Use minimum workflow permissions.

Official documentation:

urlGitHub Actions Secretshttps://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions

---

# 15. Managing Secrets in GitLab CI/CD

GitLab also provides secure storage for CI/CD variables.

Suppose your deployment requires:

```text
MONGODB_URI
JWT_SECRET
DEPLOYMENT_TOKEN
```

You can store them in GitLab instead of writing them into `.gitlab-ci.yml`.

### Step 1: Open Project Settings

Navigate to:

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

### Step 2: Add a Variable

Example:

```text
Key: MONGODB_URI

Value: Your database connection string
```

Configure additional security options where appropriate.

GitLab variables can support settings such as:

- Masked.
- Hidden, where supported.
- Protected.
- Environment-scoped.

### Step 3: Access the Variable

Example `.gitlab-ci.yml`:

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

GitLab makes configured CI/CD variables available to eligible jobs as environment variables.

Your application can access them:

```javascript
const databaseUrl = process.env.MONGODB_URI;
```

### Important GitLab Variable Concepts

| Setting | Purpose |
|---|---|
| Masked | Attempts to hide variable values in job logs |
| Hidden | Prevents the value from being revealed through supported settings interfaces |
| Protected | Restricts availability to protected branches or tags |
| Environment Scope | Limits variable availability to selected environments |

Exact behavior depends on GitLab configuration and version.

### Important

Masking does not guarantee that a secret cannot leak.

A malicious or poorly written script can still transmit a secret elsewhere.

Official documentation:

urlGitLab CI/CD Variableshttps://docs.gitlab.com/ci/variables/

---

# 16. Understanding Cloud Secrets Management

As applications grow, managing secrets through local `.env` files and CI/CD variables may not be sufficient.

Cloud providers offer dedicated secrets-management services.

Examples:

| Provider | Service |
|---|---|
| AWS | AWS Secrets Manager |
| AWS | Systems Manager Parameter Store |
| Microsoft Azure | Azure Key Vault |
| Google Cloud | Secret Manager |
| HashiCorp | Vault |

These services provide centralized management of sensitive values.

### Why Use a Dedicated Secrets Manager?

A dedicated service can provide:

- Centralized secret storage.
- Access control.
- Encryption.
- Secret rotation support.
- Audit logging.
- Version management.
- Integration with cloud infrastructure.

### Example Architecture

```text
             AWS Application
                   |
                   v
             EC2 Instance
                   |
                   v
          IAM Role / Identity
                   |
                   v
          AWS Secrets Manager
                   |
                   v
          Retrieve Application Secret
                   |
                   v
             Connect to Database
```

The application retrieves secrets at runtime using an authorized cloud identity.

It does not need to contain long-lived AWS access keys in source code.

---

# 17. AWS Secrets Manager

AWS Secrets Manager is a service for storing, retrieving, managing, and rotating secrets.

Examples of secrets:

- Database passwords.
- API credentials.
- Third-party service tokens.
- Application credentials.

### Example

Suppose your Expense Tracker backend runs on AWS EC2.

It needs a MongoDB connection string.

Instead of placing the connection string in the application source code, store it in AWS Secrets Manager.

Example secret:

```json
{
  "MONGODB_URI": "mongodb+srv://user:password@cluster.example",
  "JWT_SECRET": "your-secret-value"
}
```

The application retrieves this secret through the AWS SDK.

### Step 1: Create a Secret

Open AWS Console.

Navigate to:

```text
AWS Console
   |
   v
Secrets Manager
   |
   v
Store a new secret
```

Choose the appropriate secret type.

Enter your secret values.

Give it a descriptive name:

```text
expense-tracker/production
```

Save it.

### Step 2: Give the EC2 Instance Permission

Instead of embedding AWS access keys in your code, assign an IAM role to the EC2 instance.

The role should have only the permissions required to retrieve the relevant secret.

For example, the application may need:

```text
secretsmanager:GetSecretValue
```

restricted to the appropriate secret resource.

### Step 3: Install AWS SDK

For a Node.js application:

```bash
npm install @aws-sdk/client-secrets-manager
```

### Step 4: Retrieve the Secret

```javascript
const {
  SecretsManagerClient,
  GetSecretValueCommand
} = require("@aws-sdk/client-secrets-manager");

const client = new SecretsManagerClient({
  region: "ap-south-1"
});

async function getSecret() {
  const command = new GetSecretValueCommand({
    SecretId: "expense-tracker/production"
  });

  const response = await client.send(command);

  return JSON.parse(response.SecretString);
}

module.exports = getSecret;
```

### Step 5: Use the Secret

```javascript
async function startApplication() {
  const secrets = await getSecret();

  const databaseUrl = secrets.MONGODB_URI;

  console.log("Application configuration loaded");

  // Connect to the database using databaseUrl.
}

startApplication();
```

Avoid printing the secret values.

### Important Security Notes

- Use IAM roles instead of hardcoded AWS credentials.
- Grant minimum required permissions.
- Do not log secret values.
- Handle retrieval failures safely.
- Consider caching secrets to avoid unnecessary API calls.
- Use rotation where supported and appropriate.

Official documentation:

urlAWS Secrets Managerhttps://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html

---

# 18. AWS Systems Manager Parameter Store

AWS Systems Manager Parameter Store is another AWS service for storing configuration values and sensitive parameters.

It supports different parameter types.

### Common Parameter Types

| Type | Purpose |
|---|---|
| String | Ordinary text configuration |
| StringList | Comma-separated values |
| SecureString | Sensitive values encrypted using AWS KMS |

### Example

Suppose your application requires:

```text
/expense-tracker/production/PORT

/expense-tracker/production/MONGODB_URI

/expense-tracker/production/JWT_SECRET
```

You can store these values as parameters.

For sensitive values, use `SecureString`.

### Retrieve a Secure Parameter

Install AWS SDK:

```bash
npm install @aws-sdk/client-ssm
```

Example:

```javascript
const {
  SSMClient,
  GetParameterCommand
} = require("@aws-sdk/client-ssm");

const client = new SSMClient({
  region: "ap-south-1"
});

async function getParameter(name) {
  const command = new GetParameterCommand({
    Name: name,
    WithDecryption: true
  });

  const response = await client.send(command);

  return response.Parameter.Value;
}
```

Use it:

```javascript
async function startApplication() {
  const databaseUrl = await getParameter(
    "/expense-tracker/production/MONGODB_URI"
  );

  // Connect to MongoDB using databaseUrl.
}

startApplication();
```

The application needs appropriate IAM permissions to retrieve and decrypt the parameter.

### Secrets Manager vs Parameter Store

| Feature | Secrets Manager | Parameter Store |
|---|---|---|
| Main purpose | Secret lifecycle management | Configuration and parameter management |
| Sensitive values | Yes | Yes, using SecureString |
| Encryption | Supported | Supported |
| Secret rotation | Built-in rotation capabilities for supported scenarios | Usually requires custom automation |
| Configuration values | Can store them | Common use case |
| Versioning | Yes | Yes |
| Best suited for | Credentials requiring secret lifecycle management | Application configuration and parameter storage |

Neither service is universally better.

Choose based on your application's requirements, rotation needs, access patterns, and cost considerations.

Official documentation:

- [AWS Systems Manager Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html?utm_source=chatgpt.com)
- [AWS Secrets Manager vs Parameter Store](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html?utm_source=chatgpt.com)

---

# 19. Understanding Secret Rotation

**Secret rotation** means periodically replacing an existing credential with a new credential.

Suppose your database password is:

```text
Old Password: password123
```

You replace it with:

```text
New Password: new-secure-password
```

This process is called rotation.

### Why Is Rotation Important?

1. Reduces the useful lifetime of exposed credentials.
2. Limits the impact of compromised credentials.
3. Supports security policies.
4. Helps respond to security incidents.
5. Prevents long-term use of outdated credentials.

### Basic Rotation Workflow

```text
Existing Secret
      |
      v
Generate New Credential
      |
      v
Update Database / External Service
      |
      v
Update Secret Store
      |
      v
Application Uses New Credential
      |
      v
Verify Connectivity
      |
      v
Revoke Old Credential
```

### Example: Database Password Rotation

Suppose your application connects to MongoDB.

1. Generate a new database password.
2. Update the database user's password.
3. Update the stored secret.
4. Ensure the application retrieves the new secret.
5. Test database connectivity.
6. Revoke the old credential once no longer needed.

### Important

Rotating a secret requires coordination.

If you revoke the old password before the application is using the new one, your application may lose database connectivity.

For systems that support it, overlapping credentials or staged rotation can reduce downtime.

---

# 20. Understanding Secret Versioning

Secrets-management services often support versions.

Suppose your application secret has these versions:

```text
Version 1: Old database password

Version 2: New database password

Version 3: Rotated database password
```

Versioning helps with:

- Tracking changes.
- Auditing.
- Rotation workflows.
- Controlled transitions.
- Recovery when a change fails.

However, reverting to an old secret version is not always safe.

For example, if an old password has already been revoked, restoring its value in the secret store will not make it valid again.

The underlying service and secret store must remain synchronized.

---

# 21. Understanding Secret Leakage

Secret leakage occurs when sensitive credentials become accessible to unauthorized people or systems.

### Common Causes

| Cause | Example |
|---|---|
| Git commit | Committing `.env` |
| Frontend exposure | Using `NEXT_PUBLIC_API_SECRET` |
| Application logs | Printing database passwords |
| CI/CD logs | Printing tokens |
| Screenshots | Sharing credentials in screenshots |
| Public repositories | Publishing API keys |
| Error responses | Returning internal configuration |
| Chat messages | Sharing real credentials in messages |

### Example of Dangerous Logging

```javascript
console.log(process.env.MONGODB_URI);
```

This may expose your database credentials in logs.

Better:

```javascript
console.log("Database configuration loaded");
```

### What Should You Do If a Secret Leaks?

Follow this order:

**Step 1: Revoke or Rotate the Secret**

Do this immediately.

**Step 2: Investigate the Exposure**

Determine:
- Which credential leaked?
- Where was it exposed?
- How long was it accessible?
- Was it accessed or misused?

**Step 3: Replace the Credential**

Update the relevant secret store and application configuration.

**Step 4: Review Logs and Access**

Check whether unauthorized activity occurred.

**Step 5: Clean Up the Exposure**

Remove the secret from source code, logs, or other exposed locations.

**Important:** Cleaning up the Git repository does not replace revoking the credential.

---

# 22. Removing Secrets From Git History

This is a very important Git security topic.

Suppose you accidentally commit:

```env
OPENAI_API_KEY=real-secret-key
```

Then you remove it in the next commit.

Your latest version no longer contains the key.

However, the earlier commit still contains it.

### Why?

Git stores historical snapshots.

```text
Commit 1: Secret Added
       |
       v
Commit 2: Feature Added
       |
       v
Commit 3: Secret Removed
```

The secret may still be present in the history.

### First: Rotate the Secret

Always revoke or rotate the exposed credential first.

History cleanup cannot guarantee that nobody copied the old secret.

### Method 1: Git Filter-Repo

`git-filter-repo` is a tool for rewriting Git history.

Official repository:

[git-filter-repo](https://github.com/newren/git-filter-repo?utm_source=chatgpt.com)

Suppose you need to remove `.env` from all commits.

First, make a backup of the repository.

Then use:

```bash
git filter-repo --path .env --invert-paths
```

This rewrites history without the specified path.

If the file existed at multiple paths, include all relevant paths.

### Method 2: Replace Sensitive Text

If a secret was committed inside multiple source files, you can use a replacement file.

Example replacement file:

```text
OLD_SECRET_VALUE==>***REMOVED***
```

Then:

```bash
git filter-repo --replace-text replacements.txt
```

Use the correct replacement-file syntax and carefully inspect the resulting history.

### Important Consequences

History rewriting changes commit hashes.

This means:

- Existing branches may need to be updated.
- Tags may need to be rewritten.
- Other contributors may need to resynchronize.
- Open Pull Requests may be affected.
- A coordinated force push may be required.

For example:

```bash
git push --force --all origin
```

And tags:

```bash
git push --force --tags origin
```

Use such commands only after coordinating with repository administrators and contributors.

Do not run them blindly.

### Method 3: BFG Repo-Cleaner

Another tool is BFG Repo-Cleaner.

Official repository:

[BFG Repo-Cleaner](https://github.com/rtyley/bfg-repo-cleaner?utm_source=chatgpt.com)

It can help remove sensitive files or replace exposed strings across Git history.

### Important Final Warning

Even after history rewriting, copies may remain in:

- Other developers' local clones.
- Forks.
- Cached references.
- CI logs.
- Release artifacts.
- Pull Request references.
- Backups.

Therefore, credential rotation is the most important first step.

---

# 23. Understanding Secrets Management in Docker

Applications frequently run inside Docker containers.

Secrets must be provided to containers carefully.

### Example Dockerfile

```dockerfile
FROM node:22

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

EXPOSE 5000

CMD ["node", "app.js"]
```

Notice that the Dockerfile does not contain database passwords.

### Development Using Docker Compose

A simplified example:

```yaml
services:
  backend:
    build: .
    ports:
      - "5000:5000"
    env_file:
      - .env
```

The `.env` file is supplied during local development.

Make sure the real `.env` file is not committed to Git or copied into the Docker image unintentionally.

A `.dockerignore` file can help:

```dockerignore
node_modules
.env
.env.*
!.env.example
.git
```

### Important Docker Security Note

Environment variables supplied to containers may be visible to users or processes with sufficient access to Docker or the host.

They are not automatically encrypted or hidden from privileged administrators.

For production, consider platform-specific secret mechanisms, such as Docker Swarm secrets or your container orchestration platform's secret-management facilities.

---

# 24. Understanding Secrets Management in Production

Let's design a professional architecture for your Expense Tracker.

### Application Architecture

```text
                  User
                   |
                   v
              Next.js Frontend
                   |
                   v
              Express Backend
                   |
          +--------+--------+
          |                 |
          v                 v
       MongoDB          External API
          |                 |
          +--------+--------+
                   |
                   v
             Secret Storage
                   |
          +--------+--------+
          |                 |
          v                 v
     AWS Secrets       IAM Role
      Manager
```

### Recommended Production Flow

1. Deploy the backend to AWS EC2.
2. Assign an IAM role to the EC2 instance.
3. Store database credentials in AWS Secrets Manager.
4. Give the EC2 role permission to retrieve only the required secret.
5. The application retrieves the secret at startup or through a suitable refresh mechanism.
6. The application connects to MongoDB.
7. The application uses the secret without printing it.
8. Secret rotation is performed through an approved process.

### Why Is This Better?

The application source code does not contain production credentials.

The AWS identity controls which secrets can be retrieved.

Secret management is centralized.

Access can be audited.

---

# 25. `.env` vs GitHub Secrets vs AWS Secrets Manager

These three approaches solve related but different problems.

| Feature | `.env` File | GitHub Actions Secrets | AWS Secrets Manager |
|---|---|---|---|
| Main purpose | Local application configuration | CI/CD credentials | Centralized application secrets |
| Typical use | Development | Automated workflows | Production applications |
| Stored in | Local filesystem | GitHub platform | AWS |
| Should be committed? | No, if it contains secrets | No | No |
| Access control | Filesystem permissions | Repository/organization/environment policies | IAM policies |
| Rotation | Usually manual | Usually manual or automated integration | Supported rotation workflows |
| Audit capabilities | Limited | Platform audit capabilities | AWS audit integration |
| Application runtime retrieval | Local process environment | Workflow environment | AWS SDK or supported integration |

### Which Should You Use?

**Local Development:**

Use `.env` or `.env.local`.

**GitHub Actions:**

Use GitHub Actions Secrets and Variables.

**GitLab CI/CD:**

Use GitLab CI/CD Variables.

**Production on AWS:**

Consider AWS Secrets Manager or Systems Manager Parameter Store.

These approaches can work together in the same project.

---

# 26. Practical Project: Implement Secrets Management in Your Expense Tracker

Let's implement a basic secure configuration structure.

### Project Structure

```text
expense-tracker/
│
├── backend/
│   │
│   ├── config/
│   │   ├── database.js
│   │   └── env.js
│   │
│   ├── controllers/
│   ├── routes/
│   ├── middleware/
│   │
│   ├── .env
│   ├── .env.example
│   ├── .gitignore
│   ├── app.js
│   └── package.json
│
└── frontend/
    │
    ├── app/
    ├── components/
    ├── .env.local
    └── package.json
```

## Step 1: Create Backend `.env`

```env
PORT=5000

NODE_ENV=development

MONGODB_URI=mongodb://localhost:27017/expense_tracker

JWT_SECRET=your_local_jwt_secret

OPENAI_API_KEY=your_local_api_key
```

## Step 2: Create Backend `.env.example`

```env
PORT=5000

NODE_ENV=development

MONGODB_URI=

JWT_SECRET=

OPENAI_API_KEY=
```

## Step 3: Configure `.gitignore`

```gitignore
node_modules/

.env
.env.*
!.env.example

dist/
build/
coverage/

*.log
```

## Step 4: Install Dependencies

```bash
npm install dotenv mongoose express
```

## Step 5: Create `config/env.js`

```javascript
require("dotenv").config();

const requiredVariables = [
  "MONGODB_URI",
  "JWT_SECRET"
];

for (const variable of requiredVariables) {
  if (!process.env[variable]) {
    throw new Error(
      `Missing environment variable: ${variable}`
    );
  }
}

module.exports = {
  port: Number(process.env.PORT || 5000),

  nodeEnv: process.env.NODE_ENV || "development",

  mongodbUri: process.env.MONGODB_URI,

  jwtSecret: process.env.JWT_SECRET,

  openaiApiKey: process.env.OPENAI_API_KEY
};
```

## Step 6: Create `config/database.js`

```javascript
const mongoose = require("mongoose");

const config = require("./env");

async function connectDatabase() {
  try {
    await mongoose.connect(config.mongodbUri);

    console.log("Database connected successfully");
  } catch (error) {
    console.error("Database connection failed");

    process.exit(1);
  }
}

module.exports = connectDatabase;
```

## Step 7: Create `app.js`

```javascript
const express = require("express");

const config = require("./config/env");

const connectDatabase = require("./config/database");

const app = express();

app.use(express.json());

app.get("/", (req, res) => {
  res.json({
    message: "Expense Tracker API is running"
  });
});

async function startServer() {
  await connectDatabase();

  app.listen(config.port, () => {
    console.log(
      `Server running on port ${config.port}`
    );
  });
}

startServer();
```

## Step 8: Test the Application

```bash
node app.js
```

Expected output:

```text
Database connected successfully
Server running on port 5000
```

## Step 9: Verify `.env` Is Not Tracked

```bash
git status
```

Check whether the file is tracked:

```bash
git ls-files .env
```

If this command produces no output, `.env` is not currently tracked.

## Step 10: Commit the Safe Configuration

```bash
git add .gitignore .env.example

git commit -m "chore(security): configure environment variables"
```

You have now implemented a basic environment-based secrets-management approach.

For production, replace manually managed local secrets with an appropriate managed secret store and access-control policy.

---

# 27. Common Secrets Management Mistakes

| Mistake | Risk | Recommended Solution |
|---|---|---|
| Committing `.env` | Credential exposure | Add it to `.gitignore` |
| Using `NEXT_PUBLIC_` for secrets | Browser exposure | Keep credentials server-side |
| Hardcoding API keys | Source code exposure | Use environment variables or secret stores |
| Printing secrets in logs | Log exposure | Log status, not secret values |
| Sharing credentials | Unauthorized access | Use individual identities |
| Reusing production secrets in development | Environment compromise | Use separate credentials |
| Never rotating secrets | Long-term exposure risk | Establish a rotation process |
| Using broad cloud permissions | Excessive access | Apply least privilege |
| Ignoring leaked credentials | Account or service compromise | Revoke or rotate immediately |
| Assuming Git deletion removes secrets | Historical exposure remains | Clean history after rotation |
| Putting secrets in Docker images | Image exposure | Supply secrets at runtime |
| Using the same JWT secret everywhere | Cross-environment risk | Separate signing secrets |

---

# 28. Important Secrets Management Interview Questions

### Q1. What is secrets management?

Secrets management is the process of securely storing, accessing, distributing, rotating, and protecting sensitive application credentials.

### Q2. What is an environment variable?

An environment variable is a named configuration value provided to a running process.

### Q3. What is the purpose of a `.env` file?

A `.env` file stores environment variables, commonly for local development.

### Q4. What is the difference between `.env` and `.env.example`?

`.env` contains actual local configuration, while `.env.example` documents required variables using placeholders.

### Q5. Why should `.env` not be committed to Git?

It may contain sensitive credentials that could be exposed to unauthorized users.

### Q6. What is `process.env` in Node.js?

It is an object that provides access to environment variables available to the Node.js process.

### Q7. What is dotenv?

`dotenv` is a Node.js package that loads variables from a `.env` file into `process.env`.

### Q8. What is `NEXT_PUBLIC_` in Next.js?

It is a prefix used for environment variables intended to be exposed to browser-side JavaScript.

### Q9. Can we store a database password in `NEXT_PUBLIC_DATABASE_PASSWORD`?

No. It can expose the password to client-side code.

### Q10. Where should API secrets be stored in a Next.js application?

On the server side, using environment variables or an appropriate secrets-management service.

### Q11. What are GitHub Actions Secrets?

They are securely managed credentials that GitHub Actions workflows can access according to configured permissions and scope.

### Q12. What are GitLab CI/CD Variables?

They are configuration values and credentials made available to GitLab CI/CD jobs.

### Q13. What is AWS Secrets Manager?

A managed AWS service for storing, retrieving, and managing application secrets.

### Q14. What is AWS Parameter Store?

An AWS Systems Manager capability for storing and retrieving configuration parameters, including encrypted SecureString values.

### Q15. What is secret rotation?

Replacing an existing credential with a new credential while ensuring applications continue to work.

### Q16. What should you do if an API key is accidentally committed?

Immediately revoke or rotate it, investigate potential misuse, update the secret store, and clean up exposed copies where appropriate.

### Q17. Does deleting a secret from Git remove it from history?

No. Previous commits may still contain the secret.

### Q18. What is the difference between AWS Secrets Manager and Parameter Store?

Secrets Manager focuses on secret lifecycle management and provides built-in rotation capabilities for supported scenarios. Parameter Store is commonly used for application configuration and also supports encrypted SecureString values.

### Q19. Why should development and production use different credentials?

To reduce the impact of accidental exposure and prevent development systems from accessing production resources.

### Q20. Why should secrets not be printed in application logs?

Logs may be accessible to more people or systems than the original secret store, creating another exposure path.

---

# 29. Knowledge Check

Try answering these questions without looking at the notes.

1. What is secrets management?
2. What is the difference between configuration and secrets?
3. Why is hardcoding a database password dangerous?
4. What is an environment variable?
5. What is the purpose of `.env`?
6. Why should `.env.example` be committed?
7. How does `process.env` work in Node.js?
8. What is the purpose of the `dotenv` package?
9. How do you validate required environment variables?
10. What is the purpose of `NEXT_PUBLIC_`?
11. Why should database credentials never use the `NEXT_PUBLIC_` prefix?
12. Where should an OpenAI API key be stored in a Next.js application?
13. What is the difference between development and production secrets?
14. What are GitHub Actions Secrets?
15. What are GitLab CI/CD Variables?
16. What is AWS Secrets Manager?
17. What is AWS Systems Manager Parameter Store?
18. What is secret rotation?
19. What should you do first when a credential leaks?
20. Why does deleting a secret in a new commit not remove it from Git history?
21. What is the purpose of `git-filter-repo`?
22. Why should Docker images not contain production secrets?
23. Why should applications avoid printing secrets?
24. What is the principle of Least Privilege in secrets management?

---

# 30. Final Revision

| Concept | Key Point |
|---|---|
| Secrets Management | Secure handling of sensitive credentials |
| Environment Variable | Runtime configuration value |
| `.env` | Local environment configuration |
| `.env.example` | Documents required environment variables |
| `process.env` | Accesses environment variables in Node.js |
| dotenv | Loads `.env` files |
| Environment Validation | Checks required configuration at startup |
| `NEXT_PUBLIC_` | Exposes Next.js variables to client-side code |
| Backend Secret | Credential that must remain server-side |
| GitHub Actions Secrets | Credentials for GitHub workflows |
| GitLab CI/CD Variables | Credentials for GitLab pipelines |
| AWS Secrets Manager | Managed secret storage and lifecycle management |
| AWS Parameter Store | Configuration and encrypted parameter storage |
| Secret Rotation | Replacing existing credentials |
| Secret Versioning | Tracking secret versions |
| Secret Leakage | Unauthorized exposure of credentials |
| Git History Cleanup | Removing exposed values from historical commits |
| Docker Secrets | Mechanisms for supplying sensitive values to containers |
| Least Privilege | Granting minimum necessary access |

## What You Learned in Phase 72

You now understand:

- What secrets management is.
- Different types of application secrets.
- Why hardcoding credentials is dangerous.
- Environment variables.
- `.env` and `.env.example`.
- Loading environment variables in Node.js.
- Validating configuration.
- Environment variables in Next.js.
- `NEXT_PUBLIC_` and frontend security.
- Frontend vs backend secrets.
- Environment-specific credentials.
- GitHub Actions Secrets.
- GitLab CI/CD Variables.
- AWS Secrets Manager.
- AWS Systems Manager Parameter Store.
- Secret rotation and versioning.
- Detecting and responding to leaked credentials.
- Removing secrets from Git history.
- Docker secrets management.
- Production secrets-management architecture.

---

## Next Phase: Phase 73 – Advanced Security

In the next phase, we will cover:

1. Understanding application security threats.
2. OWASP Top 10 overview.
3. SQL Injection.
4. Cross-Site Scripting (XSS).
5. Cross-Site Request Forgery (CSRF).
6. Server-Side Request Forgery (SSRF).
7. Command Injection.
8. Dependency vulnerability analysis.
9. Static Application Security Testing (SAST).
10. Dynamic Application Security Testing (DAST).
11. Software Composition Analysis (SCA).
12. GitHub CodeQL.
13. GitLab security scanning.
14. Security policies in repositories.
15. Security vulnerability reporting.
16. Secure CI/CD pipelines.
17. Advanced repository security practices.