# Phase 49: GitLab Security – Complete Learning Guide

In Phase 48, we learned Advanced GitLab CI/CD, including DAG pipelines, parent-child pipelines, multi-project pipelines, dynamic pipelines, matrix builds, deployment strategies, Review Apps, and pipeline optimization.

Now we will learn **GitLab Security**.

Security is one of the most important aspects of professional software development.

Suppose you are developing an Expense Tracker application using:

- Next.js
- Node.js
- Express.js
- MongoDB
- GitLab CI/CD
- Docker
- AWS

Your application may contain security vulnerabilities such as:

- Exposed database passwords.
- Leaked API keys.
- SQL or NoSQL injection.
- Vulnerable npm dependencies.
- Insecure authentication.
- Unauthorized repository access.
- Vulnerable Docker images.
- Insecure deployment configurations.

GitLab provides security capabilities that help identify, manage, and reduce these risks.

## Topics Covered

1. Understanding GitLab Security.
2. Repository security.
3. Protected branches.
4. Protected tags.
5. Merge Request approval rules.
6. Code Owners.
7. GitLab Security Dashboard.
8. Dependency Scanning.
9. Container Scanning.
10. Secret Detection.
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

---

# 1. Understanding GitLab Security

GitLab Security refers to the tools and practices used to protect GitLab repositories, source code, pipelines, dependencies, and deployments.

### Simple Definition

GitLab Security helps development teams identify vulnerabilities, protect sensitive information, control access, and maintain secure software delivery workflows.

### Why Is Security Important?

Suppose your Expense Tracker application contains this code:

```javascript
const DB_PASSWORD = "admin123";
const API_KEY = "my-secret-api-key";
```

If you commit this code to a GitLab repository, these credentials may become accessible to unauthorized people who can read the repository.

Another example:

Your project uses an outdated npm package containing a known security vulnerability.

An attacker may exploit that vulnerability to compromise your application.

Security practices help prevent or reduce these risks.

### Common Security Risks

| Security Risk | Example |
|---|---|
| Credential Exposure | Database password committed to Git |
| Dependency Vulnerability | Outdated vulnerable npm package |
| SQL Injection | Unsafe SQL query construction |
| NoSQL Injection | Unsafe MongoDB query construction |
| Unauthorized Access | Untrusted developer modifying production code |
| Container Vulnerability | Docker image containing vulnerable packages |
| Insecure Deployment | Exposed production credentials |
| Infrastructure Misconfiguration | Publicly accessible database |
| Pipeline Security | Untrusted code accessing deployment secrets |

### GitLab Security Layers

```text
                 GitLab Security
                       |
       +---------------+---------------+
       |               |               |
       v               v               v
  Repository       Application       Pipeline
   Security          Security         Security
       |               |               |
       v               v               v
 Protected         SAST/DAST         Secure CI/CD
 Branches          Scanning          Variables
       |               |               |
       v               v               v
 Access Control    Dependency        Runner Security
                   Scanning
                       |
                       v
                Vulnerability Management
```

### Important

Security is not a single tool or feature.

It is a combination of access control, secure coding, automated scanning, vulnerability management, and operational practices.

---

# 2. Understanding Repository Security

Repository security protects your source code and Git repository from unauthorized access and modifications.

Suppose your Expense Tracker project contains:

```text
expense-tracker/
│
├── src/
├── tests/
├── config/
├── package.json
├── package-lock.json
├── .gitignore
└── README.md
```

You need to protect:

- Source code.
- Configuration files.
- Authentication logic.
- Database connection information.
- Deployment scripts.
- Application secrets.

### Common Repository Security Practices

1. Keep production repositories private when appropriate.
2. Use appropriate project permissions.
3. Protect important branches.
4. Protect release tags.
5. Require Merge Request reviews.
6. Use CODEOWNERS.
7. Prevent credential exposure.
8. Review dependencies.
9. Audit repository access.
10. Remove access when team members leave.

### Public vs Private Repository

| Public Repository | Private Repository |
|---|---|
| Source code is publicly accessible | Access is restricted |
| Suitable for open-source projects | Suitable for private projects |
| Anyone can generally view the code | Authorized users can view the code |
| Requires careful secret management | Still requires careful secret management |

**Important:** A private repository does not automatically make its contents secure. Authorized users, compromised accounts, and leaked credentials can still expose information.

---

# 3. Understanding Protected Branches

Protected branches prevent unauthorized users from modifying important branches.

Suppose your project has:

```text
main
development
feature/login
feature/expense
```

The `main` branch contains production-ready code.

You do not want every developer to push directly to it.

Instead, you want developers to create Merge Requests.

### Without Protected Branches

```text
Developer
    |
    v
Push Directly to main
    |
    v
Production Code Changes
```

This can be risky.

### With Protected Branches

```text
Developer
    |
    v
Create Feature Branch
    |
    v
Push Feature Branch
    |
    v
Create Merge Request
    |
    v
Code Review
    |
    v
Approval
    |
    v
Merge into main
```

### What Can Protected Branches Control?

Depending on GitLab version and configuration, protected branch settings can control:

- Who can push.
- Who can merge.
- Whether force pushes are allowed.
- Whether deletion is allowed.
- Which users or roles can modify important branches.

### Example

Suppose your branch protection policy is:

| Branch | Direct Push | Merge |
|---|---|---|
| main | Maintainers only or nobody | Maintainers |
| development | Developers or Maintainers | Developers or Maintainers |
| feature/* | Developers | Developers |

The exact roles should be chosen according to your team's workflow.

### How to Protect a Branch

General navigation:

```text
Project
   |
   v
Settings
   |
   v
Repository
   |
   v
Branch Rules / Protected Branches
```

The exact interface can vary across GitLab versions.

Configure:

```text
Branch:
main

Allowed to push:
No one

Allowed to merge:
Maintainers

Force push:
Disabled
```

This is an example policy, not a universal recommendation.

### Why Disable Force Push?

Force pushing can rewrite branch history.

For a shared production branch, rewriting history can cause:

- Lost commits.
- Confusing history.
- Collaboration problems.
- Unexpected repository states.

### Important

Protecting a branch does not automatically require code review or successful CI checks.

You must configure the relevant Merge Request approval and pipeline requirements separately.

---

# 4. Understanding Protected Tags

Git tags identify important points in repository history.

For example:

```text
v1.0.0
v1.1.0
v2.0.0
```

You may use tags to identify production releases.

Protected tags restrict who can create matching tags.

### Why Are Protected Tags Important?

Suppose an unauthorized developer creates:

```text
v2.0.0
```

Your deployment pipeline might interpret that tag as a production release.

Protected tags help prevent unauthorized users from creating release tags.

### Example

Suppose your release tags follow:

```text
v*
```

You can configure a protected tag rule for:

```text
v*
```

Then assign permission to authorized release managers.

### Creating a Tag

Using Git:

```bash
git tag -a v1.0.0 -m "Release version 1.0.0"

git push origin v1.0.0
```

### Protected Tags vs Protected Branches

| Protected Branches | Protected Tags |
|---|---|
| Protect branch references | Protect tag references |
| Control branch updates | Control tag creation |
| Useful for `main` and `development` | Useful for release tags |
| Prevent unauthorized branch changes | Prevent unauthorized release tagging |

### Important

Protected tag rules should match your release naming convention carefully.

For example, protecting `v*` is useful if all production release tags start with `v`.

---

# 5. Understanding Merge Request Approval Rules

Merge Request approval rules determine who must review and approve code before it can be merged.

Suppose a developer creates:

```text
feature/payment-integration
```

They create a Merge Request targeting:

```text
main
```

You want the code to be reviewed before merging.

### Without Approval Rules

A developer may merge code without sufficient review, depending on project permissions and branch configuration.

### With Approval Rules

```text
Developer Creates MR
        |
        v
   Code Review
        |
        v
   Required Approval
        |
        v
   Pipeline Success
        |
        v
      Merge
```

### Example Approval Policy

Suppose your Expense Tracker team has:

| Role | Approval Responsibility |
|---|---|
| Backend Lead | Backend code |
| Frontend Lead | Frontend code |
| Security Engineer | Security-sensitive changes |
| QA Engineer | Testing-related changes |

You can configure approval requirements according to these responsibilities.

### Example

```text
Merge Request:
Add Payment Integration

Required Approvals:
- 1 Backend Lead
- 1 Security Reviewer
```

### Why Are Approval Rules Useful?

- Prevent unreviewed code changes.
- Improve code quality.
- Encourage collaboration.
- Protect production branches.
- Ensure security-sensitive changes receive review.

### Approval Rule vs Reviewer

| Approval Rule | Reviewer |
|---|---|
| Defines approval requirements | Identifies people requested to review |
| Can enforce required approvals | Reviewer can inspect code |
| Used as a merge condition when configured | Assignment alone does not necessarily block merging |

### Important

Approval rules and advanced approval controls vary by GitLab tier and version.

Also, approval requirements alone are not sufficient if users can bypass the workflow through permissions or configuration. Combine them with protected branches and appropriate merge checks.

---

# 6. Understanding CODEOWNERS

CODEOWNERS is a file that identifies people responsible for reviewing specific files or directories.

Suppose your project contains:

```text
expense-tracker/
│
├── frontend/
├── backend/
├── security/
├── database/
└── .gitlab/
```

Different developers own different parts.

Example:

| Directory | Owner |
|---|---|
| frontend/ | Frontend Team |
| backend/ | Backend Team |
| security/ | Security Team |
| database/ | Database Team |

CODEOWNERS helps GitLab identify the responsible reviewers.

### Example CODEOWNERS File

Create:

```text
.gitlab/CODEOWNERS
```

Add:

```text
# Frontend ownership
/frontend/ @company/frontend-team

# Backend ownership
/backend/ @company/backend-team

# Security ownership
/security/ @company/security-team

# Database ownership
/database/ @company/database-team
```

### How Does It Work?

Suppose a developer modifies:

```text
backend/controllers/authController.js
```

GitLab can identify the backend team as the responsible code owners.

When a Merge Request modifies owned files, GitLab can request reviews from the corresponding owners.

### Another Example

```text
# Root configuration
/* @company/maintainers

# Authentication
/backend/auth/ @company/security-team

# Database
/backend/database/ @company/database-team
```

### Why Is CODEOWNERS Useful?

- Defines file ownership.
- Improves review accountability.
- Helps route Merge Requests.
- Ensures specialist review.
- Supports secure code review.

### Important

CODEOWNERS-based review enforcement requires appropriate project configuration and supported GitLab features.

Simply adding a CODEOWNERS file does not guarantee that code-owner approval is mandatory.

---

# 7. Understanding GitLab Security Dashboard

GitLab Security Dashboard provides a centralized view of security findings.

Instead of manually checking every security report, teams can review vulnerabilities from supported scanning tools in one place.

### Example

Your Expense Tracker application uses:

```text
Express.js
MongoDB
jsonwebtoken
bcrypt
Docker
AWS
```

Security scanning detects:

```text
1. Vulnerable npm dependency.
2. Hardcoded API key.
3. Insecure application code.
4. Vulnerable Docker package.
5. Insecure infrastructure configuration.
```

These findings can be presented through GitLab security reporting and dashboard features.

### Security Dashboard Can Help With

- Viewing vulnerabilities.
- Tracking security findings.
- Prioritizing remediation.
- Monitoring vulnerability trends.
- Understanding project security posture.

### Security Dashboard Workflow

```text
              CI/CD Pipeline
                    |
          +---------+---------+
          |         |         |
          v         v         v
         SAST   Dependency   Secret
                Scanning    Detection
          |         |         |
          +---------+---------+
                    |
                    v
             Security Reports
                    |
                    v
            Vulnerability List
                    |
                    v
            Security Dashboard
```

### Important

Dashboard availability and supported security reports depend on the GitLab offering, enabled scanners, and configuration.

A dashboard cannot discover vulnerabilities that your scanning tools never test for.

---

# 8. Understanding Dependency Scanning

Dependency Scanning identifies known security vulnerabilities in third-party libraries used by your application.

This is especially important for Node.js applications.

Suppose your `package.json` contains:

```json
{
  "dependencies": {
    "express": "^4.18.0",
    "jsonwebtoken": "^8.5.0",
    "mongoose": "^6.0.0"
  }
}
```

Some versions may contain known vulnerabilities.

An attacker may exploit these vulnerabilities.

### What Is a Dependency?

A dependency is an external package or library that your application uses.

Example:

```javascript
const express = require("express");
const mongoose = require("mongoose");
```

Your application depends on Express and Mongoose.

### Direct vs Transitive Dependencies

**Direct dependency:**

A package explicitly included in your `package.json`.

Example:

```json
{
  "dependencies": {
    "express": "^4.18.0"
  }
}
```

**Transitive dependency:**

A package required by another dependency.

Example:

```text
Your Application
      |
      v
    Express
      |
      v
  Dependency A
      |
      v
  Dependency B
```

Your application may be vulnerable because of a transitive dependency even if you never imported it directly.

### How Does Dependency Scanning Work?

1. GitLab examines dependency information.
2. It identifies package versions.
3. It compares them against vulnerability information.
4. It produces security findings.
5. Developers investigate and update vulnerable dependencies.

### Manual npm Security Checks

Before automating scanning, you can use:

```bash
npm audit
```

To display dependency vulnerabilities.

You can also run:

```bash
npm outdated
```

To identify outdated packages.

To apply compatible security updates:

```bash
npm audit fix
```

Be careful with:

```bash
npm audit fix --force
```

It can introduce breaking dependency upgrades.

### GitLab Dependency Scanning

GitLab provides dependency scanning capabilities that can be integrated into CI/CD pipelines.

A commonly used template reference in GitLab configurations is:

```yaml
include:
  - template: Jobs/Dependency-Scanning.gitlab-ci.yml
```

**Important:** The exact template availability and recommended configuration depend on the GitLab version and subscription. Check the CI/CD templates supported by your GitLab instance.

### Why Is Dependency Scanning Important?

- Identifies vulnerable npm packages.
- Finds risks in transitive dependencies.
- Helps maintain secure dependencies.
- Supports vulnerability tracking.
- Reduces supply-chain security risks.

---

# 9. Understanding Container Scanning

Container Scanning identifies vulnerabilities in container images.

Suppose your application uses this Dockerfile:

```dockerfile
FROM node:22

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

CMD ["npm", "start"]
```

This image contains:

- Operating system packages.
- Node.js runtime.
- npm packages.
- Application code.

Any of these components could contain vulnerabilities.

### Example

Suppose your Docker image contains an outdated operating system library.

A vulnerability scanner identifies a known security issue.

### Container Scanning Workflow

```text
Dockerfile
    |
    v
Build Docker Image
    |
    v
Container Scanner
    |
    v
Analyze Image Packages
    |
    v
Identify Vulnerabilities
    |
    v
Generate Security Report
```

### GitLab Container Scanning

A commonly used GitLab template reference is:

```yaml
include:
  - template: Jobs/Container-Scanning.gitlab-ci.yml
```

The scanning configuration generally needs to know which image should be analyzed.

For example, a pipeline might build:

```text
registry.example.com/expense-tracker:latest
```

The scanner must be configured to inspect the appropriate image.

### Common Container Security Risks

| Risk | Example |
|---|---|
| Vulnerable Base Image | Outdated Node.js image |
| Vulnerable OS Packages | Outdated system libraries |
| Vulnerable npm Packages | Insecure dependencies |
| Running as Root | Container has unnecessary privileges |
| Exposed Secrets | Credentials copied into image |
| Large Attack Surface | Unnecessary packages installed |

### Best Practices

1. Use trusted base images.
2. Keep base images updated.
3. Use supported runtime versions.
4. Avoid unnecessary packages.
5. Do not copy secrets into Docker images.
6. Scan container images.
7. Use non-root users where appropriate.
8. Pin image versions or digests for reproducible builds.

---

# 10. Understanding Secret Detection

Secret Detection identifies sensitive credentials accidentally committed to a repository.

Examples:

```text
API Keys
Database Passwords
Access Tokens
Private Keys
Cloud Credentials
Authentication Secrets
```

### Example: Exposed Credentials

Suppose your developer writes:

```javascript
const API_KEY = "sk-example-secret-key";

const DB_PASSWORD = "my-database-password";
```

Then commits:

```bash
git add .
git commit -m "feat: add database configuration"
git push
```

These credentials are now part of Git history.

Even if the file is deleted later, the secret may remain in earlier commits.

### Why Is This Dangerous?

An attacker who obtains the credentials may:

- Access your database.
- Use your cloud account.
- Access external APIs.
- Modify application data.
- Deploy unauthorized software.

### GitLab Secret Detection

GitLab provides Secret Detection capabilities that scan repository content for supported secret patterns.

A commonly used template reference is:

```yaml
include:
  - template: Jobs/Secret-Detection.gitlab-ci.yml
```

The precise template and scanning behavior depend on GitLab version and configuration.

### Example: Safer Environment Configuration

Instead of:

```javascript
const DB_PASSWORD = "my-database-password";
```

Use:

```javascript
const DB_PASSWORD = process.env.DB_PASSWORD;
```

Store the value in an appropriate secure configuration system.

### What If a Secret Is Already Exposed?

Follow these steps:

**Step 1: Revoke or rotate the credential.**

Do this immediately.

**Step 2: Check for unauthorized usage.**

Inspect relevant access logs and account activity.

**Step 3: Remove the secret from the application code.**

Use environment variables or a secret manager.

**Step 4: Investigate Git history.**

Removing the secret from the latest commit does not remove it from earlier commits.

**Step 5: Consider history rewriting.**

For sensitive exposed data, coordinate a history rewrite if necessary.

**Step 6: Notify affected team members.**

Ensure everyone understands the remediation.

### Important

Deleting a secret from Git history is not a substitute for rotating it.

Once a credential has been exposed, assume it may have been copied.

---

# 11. Understanding Static Application Security Testing (SAST)

SAST stands for **Static Application Security Testing**.

It analyzes source code to identify potential security vulnerabilities without executing the application.

### Simple Definition

SAST examines application source code to detect insecure coding patterns.

### Example

Consider this SQL query:

```javascript
const query = `SELECT * FROM users WHERE email = '${email}'`;
```

This can create an SQL injection vulnerability if untrusted input is inserted into the query.

An attacker might provide malicious input that changes the SQL statement's meaning.

### Safer Approach

Use parameterized queries:

```javascript
const query = "SELECT * FROM users WHERE email = ?";

connection.query(query, [email], (error, results) => {
    if (error) {
        throw error;
    }

    console.log(results);
});
```

### What Can SAST Detect?

Depending on the analyzer and language support:

- SQL injection patterns.
- Insecure deserialization.
- Hardcoded credentials.
- Unsafe input handling.
- Weak cryptographic practices.
- Potential command injection.
- Other insecure coding patterns.

### SAST Workflow

```text
Developer Writes Code
        |
        v
    Git Push
        |
        v
   GitLab Pipeline
        |
        v
     SAST Scanner
        |
        v
   Analyze Source Code
        |
        v
 Identify Vulnerabilities
        |
        v
 Generate Security Report
```

### GitLab SAST

A commonly used template reference is:

```yaml
include:
  - template: Jobs/SAST.gitlab-ci.yml
```

GitLab selects supported analyzers according to its configuration and available language support.

### Advantages of SAST

- Finds potential vulnerabilities early.
- Does not require a running application.
- Supports automated security checks.
- Helps developers identify insecure code.
- Can run during Merge Request validation.

### Limitations

SAST may produce false positives.

It may also miss vulnerabilities that depend on runtime behavior, configuration, or external services.

Therefore, SAST should be combined with other testing methods.

---

# 12. Understanding Dynamic Application Security Testing (DAST)

DAST stands for **Dynamic Application Security Testing**.

It tests a running application from the outside to identify potential vulnerabilities.

### Simple Definition

DAST examines an application while it is running, often by sending HTTP requests and analyzing responses.

### Example

Suppose your Expense Tracker is running at:

```text
https://staging.example.com
```

A DAST scanner can inspect:

- HTTP endpoints.
- Forms.
- Input fields.
- Authentication flows.
- Response headers.
- Potential injection vulnerabilities.
- Common web application security weaknesses.

### DAST Workflow

```text
Build Application
       |
       v
Deploy to Staging
       |
       v
Application Running
       |
       v
     DAST Scanner
       |
       v
 Send HTTP Requests
       |
       v
 Analyze Responses
       |
       v
 Generate Security Findings
```

### GitLab DAST

A commonly used template reference is:

```yaml
include:
  - template: Jobs/DAST.gitlab-ci.yml
```

DAST requires a reachable running target application and suitable scanner configuration.

For example, the target URL may be provided through an environment variable:

```text
DAST_WEBSITE=https://staging.example.com
```

The exact variable and configuration requirements depend on the scanner and GitLab version.

### SAST vs DAST

| SAST | DAST |
|---|---|
| Static Application Security Testing | Dynamic Application Security Testing |
| Analyzes source code | Tests running application |
| Does not require application execution | Requires accessible running application |
| Finds insecure coding patterns | Finds runtime-exposed weaknesses |
| Often runs during build or test | Often runs against staging or test environments |

### Important

Never run active security scans against production or third-party systems without authorization.

Use controlled test environments and safe test accounts.

---

# 13. Understanding Infrastructure as Code (IaC) Scanning

Infrastructure as Code allows infrastructure to be defined through configuration files.

Examples:

- Terraform.
- Kubernetes YAML.
- CloudFormation.
- Other infrastructure configuration formats.

Suppose you use Terraform to create AWS infrastructure.

Example:

```hcl
resource "aws_s3_bucket" "expense_data" {
  bucket = "expense-tracker-data"
}
```

A misconfigured infrastructure definition could expose sensitive data.

### Example Security Problem

Suppose an S3 bucket is configured with public access unintentionally.

This could expose customer information.

### What Can IaC Scanning Detect?

Depending on the scanner:

- Public storage buckets.
- Insecure security groups.
- Overly permissive access policies.
- Missing encryption settings.
- Insecure Kubernetes configurations.
- Misconfigured infrastructure resources.

### Example Kubernetes Configuration

Potentially insecure configuration:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: expense-api

spec:
  containers:
    - name: api
      image: expense-api:latest

      securityContext:
        privileged: true
```

Running a container in privileged mode can provide unnecessary access to host resources.

A security scanner may flag this configuration.

### GitLab IaC Scanning

A commonly used template reference is:

```yaml
include:
  - template: Jobs/SAST-IaC.gitlab-ci.yml
```

Template names and analyzer support should be checked against the GitLab version you use.

### Why Is IaC Scanning Important?

Infrastructure mistakes can expose entire systems even when application code is secure.

IaC scanning helps identify these mistakes before infrastructure is deployed.

---

# 14. Understanding License Compliance

Applications frequently use third-party open-source packages.

Each package may have a license that defines how it can be used, modified, and distributed.

Examples:

- MIT.
- Apache 2.0.
- GPL.
- BSD.
- MPL.

### Why Are Licenses Important?

Suppose your application uses a package with a license that imposes obligations you have not reviewed.

This may create legal or distribution problems.

### Example

Your project contains:

```text
Express
Mongoose
React
Next.js
Other npm Packages
```

Each package has its own license information.

License compliance tools help identify licenses and review them against your organization's policies.

### Example License Comparison

| License | General Characteristics |
|---|---|
| MIT | Permissive open-source license |
| Apache 2.0 | Permissive license with explicit patent provisions |
| BSD | Permissive family of licenses |
| GPL | Copyleft license with distribution obligations |
| MPL | File-level copyleft characteristics |

This is a simplified overview, not legal advice.

### GitLab License Compliance

GitLab provides license-related dependency reporting and policy capabilities in supported configurations.

Teams can review:

- Detected package licenses.
- License policy violations.
- Dependency license information.
- Packages requiring approval.

### Important

A license scanner identifies license information; it does not replace legal review.

The exact obligations depend on the license text, how the package is used, and how the application is distributed.

---

# 15. Understanding Vulnerability Management

Security scanning is useful only when identified vulnerabilities are properly managed.

A vulnerability is a weakness that could potentially be exploited.

Suppose GitLab detects:

```text
Vulnerability:
Outdated npm package

Severity:
High

Affected Package:
example-package

Installed Version:
1.2.0

Fixed Version:
1.2.5
```

Your team must investigate and resolve it.

### Common Vulnerability Severity Levels

| Severity | Meaning |
|---|---|
| Critical | Extremely serious security risk |
| High | Significant security risk |
| Medium | Moderate security risk |
| Low | Limited security risk |
| Info | Informational finding |

### Understanding CVE

CVE stands for **Common Vulnerabilities and Exposures**.

It is a system for identifying publicly known cybersecurity vulnerabilities.

Example:

```text
CVE-2024-XXXX
```

This represents a vulnerability identifier in the CVE system.

### Understanding CVSS

CVSS stands for **Common Vulnerability Scoring System**.

It provides a standardized way to assess vulnerability severity.

A higher CVSS score generally indicates greater severity.

### Vulnerability Management Workflow

```text
Security Scanner
       |
       v
Detect Vulnerability
       |
       v
Create Finding
       |
       v
Review Severity
       |
       v
Assign Responsible Developer
       |
       v
Investigate
       |
       v
Fix Vulnerability
       |
       v
Run Security Scan Again
       |
       v
Verify Resolution
```

### Example Remediation

Suppose a dependency is vulnerable.

Check:

```bash
npm audit
```

Inspect the affected package.

Update it:

```bash
npm update example-package
```

Or install a specific safe version when appropriate:

```bash
npm install example-package@1.2.5
```

Then:

```bash
npm test
```

Commit the updated dependency files.

### False Positives

Sometimes a scanner identifies something as vulnerable when it is not exploitable in your application's context.

Such findings require investigation.

Do not automatically ignore every inconvenient finding.

Use appropriate vulnerability dismissal or exception processes with documented justification.

### Important

GitLab vulnerability management features, security dashboards, vulnerability reports, and remediation workflows vary by subscription and version.

---

# 16. Understanding GitLab Security Policies

Security policies define rules that projects must follow.

For example, your organization may require:

- SAST scanning.
- Dependency scanning.
- Secret detection.
- Mandatory Merge Request approval.
- Successful security jobs before production deployment.

### Example Organizational Policy

```text
Security Policy:

1. Every production Merge Request must pass required CI checks.

2. Security-sensitive code requires security review.

3. High-severity vulnerabilities must be investigated.

4. Production deployment requires authorization.

5. Secrets must never be committed to Git.
```

### GitLab Security Policy Capabilities

Depending on GitLab subscription and configuration, GitLab supports policy mechanisms such as:

- Scan execution policies.
- Pipeline execution policies.
- Approval policies.
- Other security and compliance policies.

### Example: Scan Execution Policy

A scan execution policy can require security scanning for projects covered by the policy.

This is useful in organizations where individual teams should not be able to silently remove required security scans.

### Why Are Security Policies Useful?

- Standardize security requirements.
- Enforce organizational controls.
- Reduce configuration inconsistency.
- Improve compliance.
- Protect important projects.

### Important

A policy is only effective if its scope, enforcement behavior, exceptions, and permissions are correctly configured.

---

# 17. Understanding CI/CD Security

CI/CD pipelines execute code.

That means they can become a security risk if they are not configured carefully.

Suppose your pipeline contains:

```yaml
deploy_production:
  stage: deploy

  script:
    - ./deploy.sh
```

The deployment job may have access to production credentials.

If untrusted code can modify the deployment script or access the job's variables, an attacker could potentially misuse those credentials.

### Common CI/CD Security Risks

| Risk | Example |
|---|---|
| Secret Exposure | Printing deployment tokens |
| Pipeline Injection | Untrusted input passed into shell commands |
| Unsafe Dependencies | Downloading malicious packages |
| Runner Compromise | Malicious code executing on a Runner |
| Unauthorized Deployment | Untrusted user deploying to production |
| Untrusted Merge Requests | External contributions accessing sensitive resources |

### Security Best Practices

1. Use protected branches.
2. Protect production environments.
3. Restrict deployment permissions.
4. Store credentials securely.
5. Use least-privilege tokens.
6. Review external CI/CD configuration.
7. Avoid running untrusted code with privileged credentials.
8. Keep Runners updated.
9. Restrict network access where appropriate.
10. Monitor pipeline activity.

### Pipeline Injection Example

Dangerous:

```yaml
script:
  - eval "$USER_INPUT"
```

If `USER_INPUT` contains untrusted content, it may execute arbitrary shell commands.

Safer approaches include:

- Avoiding `eval`.
- Validating inputs.
- Using fixed command arguments.
- Quoting variables correctly.
- Avoiding direct execution of untrusted values.

---

# 18. Understanding Secure CI/CD Variables

CI/CD variables often contain sensitive values.

Examples:

```text
DATABASE_URL
DATABASE_PASSWORD
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
DEPLOY_TOKEN
JWT_SECRET
```

These values should not be committed to source code.

### Incorrect Approach

```yaml
deploy_production:
  stage: deploy

  script:
    - echo "Deploying"

  variables:
    DATABASE_PASSWORD: "my-secret-password"
```

This exposes the secret in the repository configuration.

### Correct Approach

Configure sensitive variables in GitLab:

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

Then use them inside the job:

```yaml
deploy_production:
  stage: deploy

  script:
    - ./deploy.sh
```

Your deployment script reads the required environment variables.

### Important Variable Settings

| Setting | Purpose |
|---|---|
| Masked | Attempts to hide the value in job logs |
| Hidden | Prevents displaying the value in supported interfaces after creation |
| Protected | Restricts availability to protected refs |
| Environment Scope | Limits variable availability to matching environments |
| File Type | Provides the value through a temporary file path |

The exact settings available depend on GitLab version and variable type.

### Protected Variables

Suppose you configure:

```text
DEPLOY_TOKEN
```

as a protected variable.

It should only be made available to pipelines running on eligible protected branches or tags.

This helps prevent feature-branch jobs from accessing production credentials.

### File-Type Variables

Some credentials are better supplied as files.

For example, a private deployment key.

A file-type variable exposes a temporary file path to the job rather than placing the entire content directly into an environment variable.

### Best Practices

- Use separate credentials for development and production.
- Prefer short-lived credentials where possible.
- Restrict variable access.
- Protect production variables.
- Avoid printing secrets.
- Rotate exposed credentials.
- Use external secret managers for suitable workloads.

---

# 19. Understanding Runner Security

GitLab Runners execute CI/CD jobs.

This means they must be secured carefully.

Suppose you install GitLab Runner on your AWS EC2 production server.

A pipeline executes untrusted code.

That code may attempt to access:

- Files on the server.
- Environment variables.
- Network services.
- Cloud credentials.
- Other workloads.

This can compromise the infrastructure.

### Common Runner Security Risks

| Risk | Explanation |
|---|---|
| Untrusted Code | Malicious scripts execute in jobs |
| Privileged Containers | Containers receive excessive permissions |
| Shared Runner Exposure | Jobs may interact with shared resources |
| Secret Leakage | Job scripts expose credentials |
| Persistent Workspace | Data may remain between jobs |
| Host Access | Jobs may access host resources |

### Runner Security Best Practices

1. Use isolated execution environments.
2. Avoid unnecessary privileged Docker mode.
3. Restrict Runner access to trusted projects.
4. Separate sensitive production Runners.
5. Keep Runner software updated.
6. Restrict network access.
7. Avoid running untrusted jobs on privileged infrastructure.
8. Use dedicated deployment credentials.
9. Monitor Runner activity.
10. Remove unused Runners.

### Example Runner Architecture

```text
                 GitLab
                    |
          +---------+---------+
          |                   |
          v                   v
    General Runner       Production Runner
          |                   |
          v                   v
    Test / Build Jobs     Deployment Jobs
          |                   |
          v                   v
    Isolated Environment Protected Environment
```

### Important

Do not use a production server as a general-purpose Runner for arbitrary project jobs.

A dedicated, restricted deployment mechanism is usually safer.

---

# 20. Understanding Container Security

Container security protects Docker images and containers from vulnerabilities and unauthorized access.

Suppose your Dockerfile contains:

```dockerfile
FROM node:22

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

CMD ["npm", "start"]
```

This is a basic Dockerfile, but you should consider additional security controls.

### 20.1 Avoid Running as Root

By default, some container configurations run processes with elevated privileges.

You can create and use a non-root user.

Example:

```dockerfile
FROM node:22

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY . .

RUN chown -R node:node /app

USER node

CMD ["npm", "start"]
```

This example is illustrative; production Dockerfiles often use a multi-stage build so development dependencies and build tools are not included in the final image.

### 20.2 Use `.dockerignore`

Create:

```text
.dockerignore
```

Example:

```text
node_modules
.git
.env
.env.local
coverage
npm-debug.log
```

This prevents unnecessary files from being sent to the Docker build context.

### 20.3 Do Not Copy Secrets Into Images

Incorrect:

```dockerfile
COPY .env .
```

Better:

Provide runtime configuration through an appropriate secret management mechanism.

### 20.4 Scan Docker Images

Use container scanning to identify vulnerable packages.

### 20.5 Use Trusted Images

Prefer trusted and maintained base images.

For stronger reproducibility, pin images to a specific version or digest.

### Important

Container security involves more than scanning.

You should also consider image provenance, runtime permissions, network restrictions, and secret management.

---

# 21. Understanding Access Control and Permissions

Access control determines who can perform actions in GitLab.

GitLab provides different project roles.

Common roles include:

| Role | General Permission |
|---|---|
| Guest | Limited project access |
| Planner | Planning-oriented permissions where available |
| Reporter | View and report on project information |
| Developer | Contribute code and development work |
| Maintainer | Manage many project settings and workflows |
| Owner | Highest Group-level role in applicable contexts |

Exact permissions vary by role, project context, and GitLab version.

### Example Team

Suppose your Expense Tracker team contains:

| Person | Role |
|---|---|
| Project Manager | Maintainer |
| Backend Developer | Developer |
| Frontend Developer | Developer |
| QA Engineer | Developer or Reporter, depending on responsibilities |
| Security Reviewer | Appropriate review role |

### Principle of Least Privilege

The principle of least privilege means:

**Give users only the permissions they need to perform their responsibilities.**

For example:

A frontend developer generally does not need permission to modify production infrastructure.

A QA reviewer may need to inspect code and pipelines without needing Maintainer access.

### Why Is Least Privilege Important?

- Reduces unauthorized changes.
- Limits the impact of compromised accounts.
- Protects production resources.
- Improves accountability.
- Reduces accidental mistakes.

### Access Control Best Practices

1. Avoid giving everyone Maintainer access.
2. Review Group and Project membership regularly.
3. Remove inactive users.
4. Use appropriate access tokens.
5. Protect production branches.
6. Restrict deployment permissions.
7. Use separate credentials for automation.
8. Enable appropriate authentication controls.

---

# 22. Understanding GitLab Security Best Practices

Let's summarize the most important security practices.

| Area | Best Practice |
|---|---|
| Repository | Restrict access appropriately |
| Branches | Protect production branches |
| Tags | Protect release tags |
| Merge Requests | Require appropriate reviews |
| CODEOWNERS | Define code ownership |
| Dependencies | Scan and update vulnerable packages |
| Secrets | Use secure variables and secret managers |
| Source Code | Run SAST |
| Running Application | Run DAST in controlled environments |
| Containers | Scan images and use secure configurations |
| Infrastructure | Scan IaC files |
| License | Review dependency licenses |
| Pipelines | Protect deployment workflows |
| Runners | Use isolated and restricted execution |
| Access Control | Follow least privilege |
| Vulnerabilities | Investigate and remediate findings |

---

# 23. Practical Project: Secure Your Expense Tracker Repository

Now let's implement a basic security configuration for your Expense Tracker application.

### Project Structure

```text
expense-tracker/
│
├── src/
│
├── tests/
│
├── .gitlab/
│   └── CODEOWNERS
│
├── .gitignore
├── .dockerignore
├── Dockerfile
├── package.json
├── package-lock.json
└── .gitlab-ci.yml
```

## Step 1: Configure `.gitignore`

Create:

```text
.gitignore
```

Add:

```text
node_modules/
.env
.env.local
.env.production
coverage/
dist/
.next/
```

This prevents common sensitive and generated files from being added to Git.

**Important:** `.gitignore` does not remove files that are already tracked.

If `.env` is already tracked:

```bash
git rm --cached .env
```

Then commit the change.

If it contains real credentials, rotate them immediately.

## Step 2: Configure Environment Variables

Instead of:

```javascript
const DATABASE_URL = "mongodb://admin:password123@localhost:27017";
```

Use:

```javascript
const DATABASE_URL = process.env.DATABASE_URL;
```

Configure `DATABASE_URL` securely in GitLab CI/CD variables or your deployment secret manager.

## Step 3: Protect the Main Branch

General navigation:

```text
Settings
   |
   v
Repository
   |
   v
Branch Rules / Protected Branches
```

Protect:

```text
main
```

Restrict direct pushes and allow only authorized users to merge.

## Step 4: Configure CODEOWNERS

Create:

```text
.gitlab/CODEOWNERS
```

Add:

```text
/backend/ @company/backend-team

/frontend/ @company/frontend-team

/security/ @company/security-team

/* @company/maintainers
```

Replace these example team names with actual GitLab users or groups.

## Step 5: Configure Secret Detection and SAST

A simplified example:

```yaml
include:
  - template: Jobs/Secret-Detection.gitlab-ci.yml
  - template: Jobs/SAST.gitlab-ci.yml
```

The exact templates and scanning support depend on your GitLab version and subscription.

## Step 6: Add Dependency Scanning

Where supported, include:

```yaml
include:
  - template: Jobs/Dependency-Scanning.gitlab-ci.yml
```

Review the generated security reports.

## Step 7: Configure Container Scanning

If your pipeline builds a Docker image, configure container scanning for that image.

A commonly used template is:

```yaml
include:
  - template: Jobs/Container-Scanning.gitlab-ci.yml
```

Make sure the scanning job is configured to analyze the image generated by your build process.

## Step 8: Protect Production Credentials

Navigate to:

```text
Settings
   |
   v
CI/CD
   |
   v
Variables
```

Create variables such as:

```text
DATABASE_URL
DEPLOY_TOKEN
JWT_SECRET
```

For production credentials:

- Enable protection where appropriate.
- Use masking and hidden settings where supported.
- Configure the appropriate environment scope.
- Restrict access to production deployment jobs.

## Step 9: Configure Merge Request Approval

Create an approval policy such as:

```text
Required approvals: 1

Security-sensitive changes:
Require security team review.
```

Combine this with protected branches and the required CI checks.

## Step 10: Review Security Findings

Navigate to the available security reporting area in your GitLab project.

Review:

- SAST findings.
- Dependency vulnerabilities.
- Secret Detection findings.
- Container vulnerabilities.
- Other supported security reports.

Investigate each important finding.

### Expected Result

Your Expense Tracker repository now has a basic security workflow involving:

```text
           Developer Push
                  |
                  v
             GitLab CI/CD
                  |
       +----------+----------+
       |          |          |
       v          v          v
      SAST    Dependency   Secret
              Scanning    Detection
       |          |          |
       +----------+----------+
                  |
                  v
          Security Findings
                  |
                  v
            Code Review
                  |
                  v
          Required Approval
                  |
                  v
                Merge
```

**Important:** This practical example demonstrates how to connect security checks. Some scanners require additional configuration, specific GitLab tiers, or dedicated infrastructure. Merely adding an `include` statement does not guarantee that every scanner will work automatically.

---

# 24. Interview Questions and Answers

### Q1. What is GitLab Security?

GitLab Security refers to features and practices used to protect source code, repositories, pipelines, dependencies, and deployments.

### Q2. What are protected branches?

Protected branches restrict who can push, merge, or modify important branches.

### Q3. Why do we protect the main branch?

To prevent unauthorized or unreviewed changes from entering production-ready code.

### Q4. What are protected tags?

Protected tags restrict who can create or modify matching release tags.

### Q5. What are Merge Request approval rules?

They define the required reviewers and approvals before a Merge Request can be merged.

### Q6. What is CODEOWNERS?

CODEOWNERS is a file that identifies responsible users or teams for specific files and directories.

### Q7. Where can GitLab CODEOWNERS be stored?

Common supported locations include:

```text
.gitlab/CODEOWNERS
CODEOWNERS
docs/CODEOWNERS
```

The exact discovery and precedence rules depend on GitLab's configuration.

### Q8. What is the GitLab Security Dashboard?

It provides a centralized view of security findings from supported scanning tools.

### Q9. What is Dependency Scanning?

Dependency Scanning identifies known vulnerabilities in third-party libraries used by an application.

### Q10. What is a direct dependency?

A package explicitly declared in your application's dependency configuration.

### Q11. What is a transitive dependency?

A package required by another dependency.

### Q12. What is Container Scanning?

Container Scanning identifies vulnerabilities in container images and their components.

### Q13. What is Secret Detection?

Secret Detection identifies sensitive credentials accidentally committed to repositories.

### Q14. What should you do if an API key is exposed?

Immediately revoke or rotate it, investigate possible misuse, remove it from active code, and address the exposed Git history.

### Q15. What is SAST?

Static Application Security Testing analyzes source code for potential security vulnerabilities without executing the application.

### Q16. What is DAST?

Dynamic Application Security Testing examines a running application to identify potential security weaknesses.

### Q17. What is the difference between SAST and DAST?

SAST analyzes source code, while DAST tests the running application.

### Q18. What is IaC scanning?

Infrastructure as Code scanning identifies security misconfigurations in infrastructure configuration files.

### Q19. What is License Compliance?

It involves identifying and reviewing software licenses to ensure dependencies comply with organizational and legal requirements.

### Q20. What is CVE?

CVE stands for Common Vulnerabilities and Exposures. It identifies publicly known cybersecurity vulnerabilities.

### Q21. What is CVSS?

CVSS stands for Common Vulnerability Scoring System. It provides a standardized way to assess vulnerability severity.

### Q22. What is vulnerability management?

It is the process of identifying, prioritizing, investigating, fixing, and verifying security vulnerabilities.

### Q23. What are GitLab Security Policies?

They are policy mechanisms used to enforce security and compliance requirements across projects.

### Q24. Why is CI/CD security important?

CI/CD pipelines execute code and may access sensitive credentials or infrastructure. Poor configuration can expose these resources.

### Q25. Why should secrets not be hardcoded in `.gitlab-ci.yml`?

Because the YAML file is stored in the repository and may expose credentials to unauthorized users.

### Q26. What are protected CI/CD variables?

They are variables restricted to eligible protected branches or tags.

### Q27. What is Runner Security?

Runner Security involves protecting the infrastructure that executes CI/CD jobs.

### Q28. Why should production Runners be isolated?

Isolation reduces the risk that untrusted jobs can compromise production infrastructure or credentials.

### Q29. What is the principle of least privilege?

It means granting users and processes only the permissions necessary to perform their tasks.

### Q30. How can you improve GitLab repository security?

Use protected branches, protected tags, approval rules, CODEOWNERS, dependency scanning, secret detection, secure variables, and appropriate access controls.

---

# 25. Knowledge Check

Try answering these questions without referring to the notes.

1. What is GitLab Security?
2. What are the common security risks in software development?
3. What is repository security?
4. What are protected branches?
5. Why should the main branch be protected?
6. What are protected tags?
7. Why are release tags important?
8. What are Merge Request approval rules?
9. What is CODEOWNERS?
10. Why do we use CODEOWNERS?
11. What is GitLab Security Dashboard?
12. What is Dependency Scanning?
13. What is the difference between direct and transitive dependencies?
14. What is Container Scanning?
15. What is Secret Detection?
16. What should you do when an API key is exposed?
17. What is SAST?
18. What is DAST?
19. What is the difference between SAST and DAST?
20. What is IaC scanning?
21. What is License Compliance?
22. What is CVE?
23. What is CVSS?
24. What is vulnerability management?
25. What are GitLab Security Policies?
26. Why is CI/CD security important?
27. Why should secrets not be stored in `.gitlab-ci.yml`?
28. What are protected CI/CD variables?
29. What is Runner Security?
30. What is the principle of least privilege?
31. Why should production Runners be isolated?
32. How can you prevent accidental credential exposure?
33. How can you secure a Docker image?
34. How can you secure a GitLab production deployment?
35. Design a security workflow for a Next.js frontend and Express.js backend.

---

# 26. Final Revision

| Topic | Key Point |
|---|---|
| GitLab Security | Protects repositories, applications, and pipelines |
| Repository Security | Protects source code and repository access |
| Protected Branches | Restrict branch modifications |
| Protected Tags | Restrict release tag creation |
| MR Approval Rules | Define required approvals |
| CODEOWNERS | Defines file and directory ownership |
| Security Dashboard | Centralized security findings |
| Dependency Scanning | Identifies vulnerable dependencies |
| Container Scanning | Identifies container image vulnerabilities |
| Secret Detection | Identifies exposed credentials |
| SAST | Analyzes source code |
| DAST | Tests running applications |
| IaC Scanning | Finds infrastructure misconfigurations |
| License Compliance | Reviews dependency licenses |
| CVE | Vulnerability identification system |
| CVSS | Vulnerability severity scoring system |
| Vulnerability Management | Tracks and fixes vulnerabilities |
| Security Policies | Enforce organizational security requirements |
| CI/CD Security | Protects automated workflows |
| Protected Variables | Restricts sensitive variable access |
| Runner Security | Protects job execution infrastructure |
| Container Security | Protects container images and runtime |
| Access Control | Controls user permissions |
| Least Privilege | Grants only necessary permissions |

---

# Phase 49 Completed

You now understand GitLab Security, including:

- Repository security.
- Protected branches.
- Protected tags.
- Merge Request approval rules.
- CODEOWNERS.
- GitLab Security Dashboard.
- Dependency Scanning.
- Container Scanning.
- Secret Detection.
- SAST.
- DAST.
- Infrastructure as Code scanning.
- License compliance.
- CVE and CVSS.
- Vulnerability management.
- Security policies.
- CI/CD security.
- Secure CI/CD variables.
- Runner security.
- Container security.
- Access control.
- Security best practices.

## Next Phase: Phase 50 – GitLab Self-Managed

In the next phase, we will learn how to install, configure, administer, and maintain your own GitLab instance.

Topics:

1. Understanding GitLab Self-Managed.
2. GitLab.com vs GitLab Self-Managed.
3. GitLab architecture.
4. GitLab server requirements.
5. GitLab installation options.
6. Installing GitLab on Ubuntu.
7. Understanding GitLab Omnibus.
8. GitLab configuration.
9. GitLab URL configuration.
10. GitLab Nginx configuration.
11. GitLab PostgreSQL.
12. GitLab Redis.
13. GitLab background jobs.
14. GitLab Runner installation.
15. GitLab backup.
16. GitLab restore.
17. GitLab upgrades.
18. GitLab SSL configuration.
19. GitLab SMTP configuration.
20. GitLab monitoring.
21. GitLab logs.
22. GitLab troubleshooting.
23. GitLab administration.
24. Self-managed GitLab security.
25. Practical GitLab server deployment.
26. Interview questions.

**Next: Phase 50 – GitLab Self-Managed.**