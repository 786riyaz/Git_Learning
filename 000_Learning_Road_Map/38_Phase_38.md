# Phase 38: GitHub Security – Complete Learning Guide

GitHub Security is an important part of professional software development.

When you develop applications using GitHub, you are not only responsible for writing code. You must also protect:

- Source code.
- User information.
- API keys.
- Database credentials.
- Dependencies.
- Application infrastructure.
- Production deployment workflows.

A repository can contain excellent code but still be vulnerable because of exposed credentials, insecure dependencies, or insufficient access controls.

In this phase, we will learn how to secure GitHub repositories using GitHub's built-in security features.

By the end, you will understand branch protection, repository rulesets, Dependabot, secret scanning, push protection, CodeQL, security advisories, and practical repository security configuration.

---

# 1. What Is GitHub Security?

GitHub Security refers to the tools and practices used to protect source code, repositories, dependencies, and development workflows.

GitHub provides multiple security features to identify and prevent vulnerabilities.

Some important features include:

| Feature | Purpose |
|---|---|
| Branch Protection | Protect important branches |
| Repository Rulesets | Enforce repository rules |
| Dependabot | Detect vulnerable dependencies |
| Secret Scanning | Detect exposed credentials |
| Push Protection | Prevent certain secrets from being pushed |
| Code Scanning | Identify security vulnerabilities in source code |
| CodeQL | Perform semantic code analysis |
| Security Advisories | Communicate and coordinate vulnerability fixes |
| CODEOWNERS | Define code review ownership |
| Security Policy | Explain how to report vulnerabilities |

### Example

Suppose you are developing an Expense Tracker application.

Your repository contains:

```text
expense-tracker/
│
├── src/
├── tests/
├── package.json
├── package-lock.json
├── .env
└── .github/
```

Imagine a developer accidentally commits:

```env
MONGODB_URI=mongodb+srv://admin:password123@cluster.example.mongodb.net
```

Anyone with access to the repository might be able to see this credential.

GitHub Security features help prevent and detect such problems.

---

# 2. Understanding Repository Security Settings

GitHub provides repository-level settings that control access, collaboration, and security.

Open your GitHub repository.

Navigate to:

```text
Repository → Settings
```

Important areas include:

| Setting | Purpose |
|---|---|
| General | Repository configuration |
| Collaborators and Teams | Access management |
| Branches | Branch protection |
| Rules | Repository rulesets |
| Environments | Deployment protection |
| Secrets and Variables | Sensitive configuration |
| Code Security | Security features |
| Actions | Workflow permissions and policies |

The exact settings available depend on your repository type, organization configuration, and GitHub plan.

### Why Are Repository Settings Important?

Suppose you have a production application.

You don't want every developer to:

- Delete the repository.
- Push directly to `main`.
- Change security settings.
- Modify deployment credentials.
- Merge unreviewed code.

Repository settings help control these operations.

---

# 3. Understanding Branch Protection Rules

One of the most important GitHub security features is **Branch Protection**.

Branch protection rules help prevent unauthorized or unsafe changes to important branches.

For example:

```text
main
production
release
```

Suppose your project has three developers.

Without protection, a developer with sufficient write access might push directly to `main`.

This can introduce unreviewed code into production.

Branch protection helps prevent this.

### Without Branch Protection

```text
Developer
    |
    v
Direct Push
    |
    v
main Branch
    |
    v
Production Code Changed
```

### With Branch Protection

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
Code Review
    |
    v
Required Checks
    |
    v
Approved
    |
    v
Merge into main
```

### Common Branch Protection Rules

| Rule | Purpose |
|---|---|
| Require Pull Request | Prevent direct changes through ordinary pushes |
| Required Approvals | Require code review approvals |
| Require Status Checks | Require CI checks to pass |
| Require Conversation Resolution | Resolve review conversations before merging |
| Require Linear History | Prevent certain merge commits |
| Restrict Pushes | Limit who can push |
| Require Signed Commits | Require verified commit signatures |
| Require Branch Up to Date | Require changes to be synchronized with the base branch |
| Block Force Pushes | Prevent force-push operations |
| Block Branch Deletion | Prevent deletion of protected branches |

---

# 4. Configuring Branch Protection Rules

Let's configure branch protection for a practical project.

### Objective

Protect the `main` branch so developers cannot directly push changes through normal Git operations.

Instead, changes must go through Pull Requests.

### Step 1: Open Repository Settings

Navigate to:

```text
Repository → Settings
```

### Step 2: Open Branch Protection

Depending on the GitHub interface, open:

```text
Branches → Branch protection rules
```

### Step 3: Create a Rule

Click:

```text
Add branch protection rule
```

Or use the repository's ruleset interface if GitHub directs you there.

### Step 4: Enter Branch Pattern

Enter:

```text
main
```

This targets the `main` branch.

### Step 5: Enable Important Rules

Configure the following options where available:

**Require a Pull Request Before Merging**

This requires changes to be submitted through a Pull Request.

**Require Approvals**

Require at least one approval before merging.

**Require Status Checks to Pass**

Require selected CI checks to succeed.

**Require Conversation Resolution**

Review conversations must be resolved before merging.

**Block Force Pushes**

Prevents force pushes to the protected branch.

**Block Deletions**

Prevents deletion of the protected branch.

### Step 6: Save the Rule

Save your configuration.

### Expected Result

When a developer attempts to push directly to a protected branch, GitHub can reject the push.

The developer must create a Pull Request instead.

### Important

Branch protection does not automatically make every repository operation impossible.

Its effectiveness depends on the exact rules, permissions, bypass settings, and administrator privileges configured.

---

# 5. Understanding Repository Rulesets

GitHub also provides **Repository Rulesets**.

Rulesets allow you to define and enforce rules for branches and tags.

They are a more flexible way to manage repository policies.

### Branch Protection vs Rulesets

| Feature | Branch Protection | Rulesets |
|---|---|---|
| Protect Branches | Yes | Yes |
| Protect Tags | Limited compared with rulesets | Yes |
| Require Pull Requests | Yes | Yes |
| Require Status Checks | Yes | Yes |
| Restrict Updates | Yes | Yes |
| Rules Across Multiple Repositories | Limited | Organization rulesets can apply across repositories |
| Bypass Permissions | Available through specific mechanisms | Configurable bypass lists |
| Policy Management | Individual rules | Centralized rule sets |

### Example

Suppose your organization has 20 repositories.

You want every repository's `main` branch to follow the same rules:

- Pull Requests required.
- Two approvals required.
- CI checks required.
- Force pushes blocked.
- Branch deletion blocked.

Instead of configuring each repository independently, organization-level rulesets can help enforce consistent policies across repositories.

### Creating a Ruleset

Navigate to:

```text
Repository → Settings → Rules → Rulesets
```

Then:

1. Create a new ruleset.
2. Give it a name.
3. Select the target branches or tags.
4. Configure enforcement status.
5. Configure rules.
6. Configure bypass permissions if needed.
7. Save the ruleset.

### Example Ruleset

```text
Name: Protect Main Branch

Target:
main

Rules:
- Require Pull Request
- Require 1 Approval
- Require Status Checks
- Block Force Pushes
- Block Branch Deletion
```

### Enforcement Modes

Rulesets can have different enforcement states, such as:

- Active: Rules are enforced.
- Evaluate: Evaluate the rules without enforcing them.
- Disabled: Rules are not enforced.

Availability and exact options depend on the ruleset type and account configuration.

---

# 6. Understanding Required Pull Request Reviews

Code review is an important security practice.

Before merging changes into an important branch, another developer should review them.

Suppose a developer modifies authentication logic:

```javascript
app.post("/login", async (req, res) => {
    // Authentication logic
});
```

A reviewer should check:

- Password handling.
- Authentication validation.
- Authorization logic.
- Input validation.
- Error handling.
- Security vulnerabilities.

### How Required Reviews Work

```text
Developer Creates PR
         |
         v
Reviewer Assigned
         |
         v
Code Reviewed
         |
         v
Approval Given
         |
         v
Required Checks Pass
         |
         v
PR Can Be Merged
```

### Number of Approvals

For example:

```text
Required Approvals: 2
```

The Pull Request must receive two qualifying approvals before merging.

### Dismiss Stale Approvals

Suppose a reviewer approves a Pull Request.

Afterward, the developer makes significant changes.

You may want previous approvals to become invalid.

A branch protection setting can dismiss stale approvals when new commits are pushed.

### Important

A Pull Request approval is not proof that the code is secure.

Reviewers should inspect the actual changes, understand the affected functionality, and pay special attention to authentication, authorization, input validation, and sensitive data handling.

---

# 7. Understanding Required Status Checks

A status check is a result reported by an automated process.

For example, GitHub Actions can execute:

- Unit tests.
- Integration tests.
- ESLint.
- TypeScript checks.
- Build validation.
- Security scans.

Suppose you have this workflow:

```yaml
name: CI

on:
  pull_request:
    branches:
      - main

jobs:
  test:
    name: Run Tests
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

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test
```

GitHub Actions reports the result of the workflow job.

You can configure branch protection to require that check before merging.

### Example

```text
Pull Request
     |
     v
GitHub Actions
     |
     v
Run Tests
     |
     v
Tests Passed
     |
     v
Required Check Successful
     |
     v
Merge Allowed
```

If tests fail:

```text
Tests Failed
     |
     v
Required Check Failed
     |
     v
Merge Blocked
```

### Why Is This Important?

It prevents changes from being merged when mandatory validation fails.

### Important Configuration Detail

When configuring required checks, select the correct check names reported by GitHub.

If a workflow or job is renamed, the required check configuration may need updating.

Also ensure that the required workflow actually runs for the Pull Request events covered by your repository rules.

---

# 8. Understanding CODEOWNERS

CODEOWNERS is a GitHub feature that allows you to assign code ownership.

You can define which people or teams should review changes to specific files or directories.

### Example

Suppose your project has:

```text
expense-tracker/
│
├── src/
│   ├── authentication/
│   ├── payments/
│   └── dashboard/
│
└── .github/
    └── CODEOWNERS
```

You want:

- Authentication changes reviewed by the security team.
- Payment changes reviewed by the payment team.
- Dashboard changes reviewed by frontend developers.

### Step 1: Create CODEOWNERS

Create:

```text
.github/CODEOWNERS
```

### Step 2: Add Rules

```text
# Default owners
* @project-maintainers

# Authentication module
/src/authentication/ @security-team

# Payment module
/src/payments/ @payment-team

# Dashboard module
/src/dashboard/ @frontend-team
```

### Understanding the Syntax

```text
* @project-maintainers
```

Assigns default ownership to project maintainers.

```text
/src/authentication/ @security-team
```

Assigns ownership of the authentication directory to the security team.

### Supported Locations

GitHub looks for CODEOWNERS in these locations, in this order:

1. `.github/CODEOWNERS`
2. Repository root
3. `docs/CODEOWNERS`

If multiple files exist, GitHub uses the first one found in that order.

### Important

CODEOWNERS helps identify the appropriate reviewers.

To require code-owner approval before merging, enable the corresponding branch protection or ruleset option.

---

# 9. Understanding Dependabot

Dependencies are external packages used by your application.

For example, your Node.js application may use:

```json
{
  "dependencies": {
    "express": "^5.0.0",
    "mongoose": "^8.0.0",
    "jsonwebtoken": "^9.0.0"
  }
}
```

These packages may contain security vulnerabilities.

Suppose an older version of a package has a known vulnerability.

Using that vulnerable version can expose your application to security risks.

GitHub provides **Dependabot** to help manage dependency security.

### What Is Dependabot?

Dependabot is GitHub's dependency management and security automation tool.

It can:

- Detect vulnerable dependencies.
- Generate security alerts.
- Suggest secure dependency updates.
- Create Pull Requests for dependency updates.
- Help keep dependency versions current.

### Example

Suppose your application uses:

```text
express 4.x
```

A newer secure version is available.

Dependabot can identify the update and create a Pull Request.

```text
Vulnerable Dependency
        |
        v
Dependabot Detects Issue
        |
        v
Security Alert
        |
        v
Dependency Update PR
        |
        v
Developer Reviews PR
        |
        v
Merge Updated Dependency
```

### Important

Dependabot does not guarantee that every dependency is secure.

It depends on available vulnerability information, supported ecosystems, and repository configuration.

---

# 10. Understanding Dependabot Alerts

Dependabot alerts notify repository maintainers when GitHub identifies a dependency vulnerability affecting their project.

### Example

Suppose your project has:

```json
{
  "dependencies": {
    "some-package": "1.0.0"
  }
}
```

A security vulnerability is reported for version `1.0.0`.

GitHub may generate an alert.

### Where Can You Find Alerts?

Navigate to:

```text
Repository → Security → Dependabot alerts
```

You may see information such as:

- Affected package.
- Installed version.
- Vulnerable version range.
- Severity.
- Vulnerability description.
- Available patched versions.
- Suggested remediation.

### Understanding Severity Levels

Security vulnerabilities are commonly classified using these severity levels:

| Severity | Meaning |
|---|---|
| Critical | Extremely serious vulnerability |
| High | Serious vulnerability |
| Moderate | Medium-level risk |
| Low | Lower-level risk |

### Example

Suppose an alert says:

```text
Package: example-package
Installed Version: 1.0.0
Fixed Version: 1.0.5
Severity: High
```

The recommended action is to update the dependency to a patched version, then test the application.

### Important

Do not blindly update every dependency in production.

Dependency updates can introduce breaking changes.

Review the proposed update, run tests, and validate application behavior.

---

# 11. Configuring Dependabot

You can configure Dependabot using a YAML file.

Create:

```text
.github/dependabot.yml
```

### Example Configuration for npm

```yaml
version: 2

updates:
  - package-ecosystem: npm

    directory: /

    schedule:
      interval: weekly
```

### Understanding the Configuration

```yaml
version: 2
```

Defines the Dependabot configuration format version.

```yaml
package-ecosystem: npm
```

Specifies npm as the package ecosystem.

```yaml
directory: /
```

Specifies the location of the dependency manifest and lockfile.

```yaml
schedule:
  interval: weekly
```

Requests weekly dependency update checks.

### More Advanced Example

```yaml
version: 2

updates:
  - package-ecosystem: npm
    directory: /
    schedule:
      interval: weekly

    open-pull-requests-limit: 5

    labels:
      - dependencies

    commit-message:
      prefix: chore

  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly

    labels:
      - github-actions
```

This configuration checks:

1. npm dependencies.
2. GitHub Actions dependencies.

It also configures update frequency and Pull Request metadata.

### Example Repository Structure

```text
expense-tracker/
│
├── package.json
├── package-lock.json
│
└── .github/
    ├── dependabot.yml
    └── workflows/
```

Official documentation: [Dependabot configuration options](https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/configuration-options-for-the-dependabot.yml-file?utm_source=chatgpt.com)

---

# 12. Understanding Dependency Security

Dependency security is an important part of application security.

Modern applications depend on many external packages.

For example:

```text
Your Application
      |
      v
    Express
      |
      v
   Mongoose
      |
      v
   MongoDB Driver
      |
      v
 Other Dependencies
```

A vulnerability in a transitive dependency can affect your application even if you never imported that package directly.

### Direct Dependencies

Packages explicitly listed in your `package.json`.

Example:

```json
{
  "dependencies": {
    "express": "^5.0.0"
  }
}
```

Here, Express is a direct dependency.

### Transitive Dependencies

Packages installed because another package depends on them.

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

Dependency A and Dependency B may be transitive dependencies.

### Why Is This Important?

Even if your direct dependency is secure, one of its transitive dependencies might contain a vulnerability.

### Useful npm Commands

Check installed dependency versions:

```bash
npm ls
```

Check outdated dependencies:

```bash
npm outdated
```

Audit dependencies:

```bash
npm audit
```

Attempt automatic remediation:

```bash
npm audit fix
```

View audit details:

```bash
npm audit --json
```

### Understanding `npm audit`

The command checks your dependency tree against known security advisories available to npm.

It can report:

- Vulnerable package names.
- Severity.
- Vulnerable version ranges.
- Suggested fixes.
- Dependency paths.

### Important

`npm audit fix` may update dependencies within allowed version ranges.

It does not guarantee that every vulnerability can be fixed automatically.

Review the changes and run tests after remediation.

Avoid using:

```bash
npm audit fix --force
```

without understanding its effects because it may introduce breaking dependency updates.

---

# 13. Understanding Security Advisories

A Security Advisory is a formal record describing a security vulnerability.

GitHub supports security advisories for repositories and the broader open-source ecosystem.

### What Information Does an Advisory Contain?

- Vulnerability title.
- Description.
- Affected versions.
- Patched versions.
- Severity.
- CVE identifier, when available.
- Remediation instructions.

### What Is CVE?

CVE stands for:

**Common Vulnerabilities and Exposures.**

It is a system for assigning identifiers to publicly known cybersecurity vulnerabilities.

Example format:

```text
CVE-2025-12345
```

This is an illustrative identifier.

### Why Are Security Advisories Important?

Suppose your open-source Node.js package has a vulnerability.

You discover that a specific version contains an authentication bypass.

You can create a security advisory to coordinate the fix and communicate affected versions.

### Security Advisory Lifecycle

```text
Vulnerability Discovered
          |
          v
Private Security Advisory
          |
          v
Investigate and Fix
          |
          v
Prepare Patched Version
          |
          v
Publish Advisory
          |
          v
Notify Users and Maintainers
```

---

# 14. Understanding Secret Scanning

Secret scanning helps detect sensitive information accidentally committed to a repository.

Examples of secrets include:

- API keys.
- Database passwords.
- AWS access keys.
- Private tokens.
- Authentication credentials.
- Cloud service credentials.

### Example

Suppose a developer commits:

```javascript
const API_KEY = "sk_example_secret_value";
```

This is dangerous because anyone with access to the source code may obtain the key.

Secret scanning can identify certain known secret patterns and report alerts.

### How Secret Scanning Works

```text
Developer Pushes Code
         |
         v
GitHub Scans Repository
         |
         v
Secret Pattern Detected
         |
         v
Security Alert Created
         |
         v
Developer Investigates
         |
         v
Credential Revoked or Rotated
```

### Where Can You Find Alerts?

Navigate to:

```text
Repository → Security → Secret scanning
```

Depending on repository configuration and feature availability, GitHub may show detected secrets and their locations.

### Important

Secret scanning is not a replacement for proper secrets management.

It cannot guarantee detection of every secret.

Never intentionally commit credentials.

---

# 15. Understanding Push Protection

Secret scanning detects certain exposed secrets.

Push protection goes a step further.

It can block a push when GitHub detects a supported secret.

### Example

Suppose a developer writes:

```javascript
const API_KEY = "detected_secret_value";
```

Then executes:

```bash
git add .

git commit -m "add API integration"

git push origin main
```

If push protection is enabled and the secret is detected, GitHub may reject the push.

### Execution Flow

```text
Developer Writes Code
         |
         v
Git Commit
         |
         v
Git Push
         |
         v
GitHub Secret Detection
         |
         v
Secret Detected?
      /       \
    Yes        No
     |          |
     v          v
 Push Blocked  Push Accepted
```

### How to Enable Push Protection

Navigate to:

```text
Repository → Settings → Code Security
```

Find the secret scanning and push protection settings available for your repository.

Enable push protection where supported.

### What If a Push Is Blocked?

1. Identify the detected secret.
2. Remove it from the code.
3. Move it into an appropriate secret manager.
4. If the credential was exposed, revoke or rotate it.
5. Commit the corrected code.
6. Push again.

### Important

Removing a secret from the latest commit does not necessarily remove it from Git history.

If a credential was pushed, assume it may be compromised and rotate it.

History rewriting may be needed to remove the secret from repository history, but rotation is the immediate security priority.

---

# 16. Understanding Code Scanning

Code scanning analyzes source code to identify potential security vulnerabilities and coding problems.

For example, it can help identify:

- SQL injection risks.
- Cross-site scripting risks.
- Unsafe deserialization.
- Command injection.
- Hardcoded credentials.
- Certain authentication and authorization issues.

### Example

Consider this Express.js code:

```javascript
app.get("/user", (req, res) => {
    const query = `SELECT * FROM users WHERE id = ${req.query.id}`;

    db.query(query, (err, result) => {
        res.json(result);
    });
});
```

This code constructs SQL using untrusted user input.

It may be vulnerable to SQL injection.

A secure approach is to use parameterized queries:

```javascript
app.get("/user", (req, res) => {
    const query = "SELECT * FROM users WHERE id = ?";

    db.query(query, [req.query.id], (err, result) => {
        if (err) {
            return res.status(500).json({
                message: "Database error"
            });
        }

        res.json(result);
    });
});
```

Code scanning can help identify certain vulnerability patterns.

However, automated analysis cannot detect every security problem.

---

# 17. Understanding CodeQL

CodeQL is GitHub's semantic code analysis engine.

It analyzes source code to identify security vulnerabilities and other coding problems.

### What Is CodeQL?

CodeQL treats code as data.

It builds a representation of the code and allows queries to identify patterns that may indicate vulnerabilities.

### Supported Languages

CodeQL supports several major programming languages, including:

- JavaScript.
- TypeScript.
- Python.
- Java.
- C#.
- C/C++.
- Go.
- Ruby.
- Swift.

Support and analysis capabilities depend on the language and configuration.

### Example

Suppose you have:

```javascript
app.get("/search", (req, res) => {
    const query = "SELECT * FROM products WHERE name = '" +
        req.query.name + "'";

    db.query(query, (err, result) => {
        res.json(result);
    });
});
```

CodeQL may identify the flow of untrusted input into a database query as a potential SQL injection vulnerability, depending on the query and framework support.

### Why Is CodeQL Useful?

It can identify vulnerabilities that are difficult to detect through simple text matching.

It analyzes relationships between different parts of the code.

### CodeQL vs Traditional Linting

| CodeQL | Traditional Linting |
|---|---|
| Semantic code analysis | Coding rule analysis |
| Detects certain security vulnerabilities | Detects coding mistakes and style issues |
| Uses queries to analyze code relationships | Uses configured rules |
| Security-focused queries are available | Primarily focuses on code quality, though security rules may exist |

---

# 18. Configuring Code Scanning Using CodeQL

Let's configure CodeQL for a Node.js application.

### Step 1: Open Repository

Navigate to:

```text
Repository → Security
```

### Step 2: Open Code Scanning

Look for:

```text
Code scanning
```

### Step 3: Set Up CodeQL

GitHub may offer a default setup or an advanced setup using a workflow file.

For learning purposes, we will use an advanced workflow.

### Step 4: Create Workflow File

Create:

```text
.github/workflows/codeql.yml
```

### Step 5: Add Configuration

```yaml
name: CodeQL Security Analysis

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

  schedule:
    - cron: '30 2 * * 1'

jobs:
  analyze:
    name: Analyze JavaScript and TypeScript
    runs-on: ubuntu-latest

    permissions:
      actions: read
      contents: read
      security-events: write

    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Initialize CodeQL
        uses: github/codeql-action/init@v4
        with:
          languages: javascript-typescript

      - name: Perform CodeQL Analysis
        uses: github/codeql-action/analyze@v4
```

### Understanding the Workflow

**Push Trigger**

```yaml
push:
  branches:
    - main
```

Runs analysis when code is pushed to `main`.

**Pull Request Trigger**

```yaml
pull_request:
  branches:
    - main
```

Runs analysis for Pull Requests targeting `main`.

**Schedule**

```yaml
schedule:
  - cron: '30 2 * * 1'
```

Schedules a weekly scan on Monday at 02:30 UTC.

**Permissions**

```yaml
permissions:
  actions: read
  contents: read
  security-events: write
```

These permissions allow the workflow to read the repository and publish security analysis results.

**Initialize CodeQL**

```yaml
uses: github/codeql-action/init@v4
```

Initializes CodeQL analysis.

**Analyze**

```yaml
uses: github/codeql-action/analyze@v4
```

Runs analysis and publishes the results.

### Step 6: Commit and Push

```bash
git add .

git commit -m "security: configure CodeQL scanning"

git push origin main
```

### Step 7: View Results

Navigate to:

```text
Repository → Security → Code scanning
```

You can inspect detected alerts.

**Important:** This example uses JavaScript/TypeScript analysis. If you use compiled languages or a project with a more complex build process, additional configuration may be required.

Official documentation: [GitHub CodeQL Documentation](https://docs.github.com/en/code-security/code-scanning/introduction-to-code-scanning/about-code-scanning-with-codeql?utm_source=chatgpt.com)

---

# 19. Understanding Security Policies

A security policy explains how people should report security vulnerabilities in your repository.

Suppose someone discovers a security vulnerability in your application.

They should know:

- Where to report it.
- How to contact maintainers.
- What information to provide.
- Whether public disclosure is permitted.
- How the maintainers handle vulnerability reports.

GitHub supports a special file:

```text
SECURITY.md
```

### Where Can You Place It?

Common location:

```text
.github/SECURITY.md
```

You can also place it in the repository root or `docs/` directory.

### Example SECURITY.md

```markdown
# Security Policy

## Supported Versions

The following versions are currently supported:

| Version | Supported |
|---------|-----------|
| 2.x     | Yes       |
| 1.x     | No        |

## Reporting a Vulnerability

If you discover a security vulnerability,
please report it privately.

Do not publish sensitive vulnerability details
in public issues.

Include:

- Vulnerability description
- Steps to reproduce
- Affected versions
- Potential impact

## Response

The maintainers will investigate the report
and coordinate a fix.
```

### Why Is This Important?

It gives security researchers a responsible way to report vulnerabilities.

It also helps prevent sensitive vulnerability details from being disclosed publicly before a fix is available.

---

# 20. Understanding Private Vulnerability Reporting

GitHub supports Private Vulnerability Reporting for eligible repositories.

This allows security researchers to report vulnerabilities privately to repository maintainers.

### Without Private Reporting

```text
Security Researcher
        |
        v
Public GitHub Issue
        |
        v
Vulnerability Details Exposed
```

This can create security risks.

### With Private Reporting

```text
Security Researcher
        |
        v
Private Vulnerability Report
        |
        v
Repository Maintainers
        |
        v
Investigate Vulnerability
        |
        v
Prepare Fix
        |
        v
Coordinate Disclosure
```

### Where Can You Enable It?

Navigate to:

```text
Repository → Settings → Code Security
```

Look for:

```text
Private vulnerability reporting
```

Enable it if available.

### Important

Private vulnerability reporting is different from ordinary GitHub Issues.

It is specifically intended for reporting security vulnerabilities privately.

---

# 21. Practical Project: Secure Your Expense Tracker Repository

Now let's apply what we learned.

Suppose you have a GitHub repository:

```text
expense-tracker/
```

You want to implement professional repository security.

### Step 1: Protect Main Branch

Configure:

```text
Branch: main

Rules:
- Require Pull Requests
- Require 1 Approval
- Require Status Checks
- Require Conversation Resolution
- Block Force Pushes
- Block Branch Deletion
```

### Step 2: Create CODEOWNERS

File:

```text
.github/CODEOWNERS
```

Content:

```text
* @project-maintainers

/src/authentication/ @security-team

/src/payments/ @payment-team
```

Replace these example GitHub usernames or teams with actual collaborators.

### Step 3: Configure Dependabot

File:

```text
.github/dependabot.yml
```

Content:

```yaml
version: 2

updates:
  - package-ecosystem: npm
    directory: /
    schedule:
      interval: weekly

  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
```

### Step 4: Configure CodeQL

File:

```text
.github/workflows/codeql.yml
```

Use the CodeQL workflow from Section 18.

### Step 5: Create Security Policy

File:

```text
.github/SECURITY.md
```

Add your vulnerability reporting process.

### Step 6: Enable Secret Scanning

Navigate to:

```text
Settings → Code Security
```

Enable available secret scanning options.

### Step 7: Enable Push Protection

Enable push protection where available.

### Step 8: Configure Required CI Checks

Make sure your CI workflow runs on Pull Requests.

For example:

```yaml
on:
  pull_request:
    branches:
      - main
```

Then configure the required status checks in your branch protection rule or ruleset.

### Step 9: Review Repository Permissions

Make sure:

- Developers have appropriate roles.
- Only trusted maintainers can change repository security settings.
- Deployment secrets are restricted.
- GitHub Actions permissions are minimized.

### Final Repository Structure

```text
expense-tracker/
│
├── src/
│   ├── authentication/
│   ├── payments/
│   └── dashboard/
│
├── tests/
│
├── package.json
├── package-lock.json
│
├── .github/
│   │
│   ├── CODEOWNERS
│   ├── SECURITY.md
│   ├── dependabot.yml
│   │
│   └── workflows/
│       │
│       ├── ci.yml
│       ├── codeql.yml
│       └── cicd.yml
│
└── README.md
```

### Expected Security Architecture

```text
             GitHub Repository
                     |
        +------------+------------+
        |            |            |
        v            v            v
  Branch Rules   Dependabot   Secret Scanning
        |            |            |
        v            v            v
   PR Reviews   Dependency    Push Protection
        |        Alerts
        |
        v
   Required CI Checks
        |
        v
     CodeQL
        |
        v
  Security Validation
        |
        v
   Controlled Merge
```

---

# 22. Important Security Best Practices

Follow these practices in real projects.

| Practice | Explanation |
|---|---|
| Never commit secrets | Prevent credential exposure |
| Use environment variables | Separate configuration from code |
| Use GitHub Secrets | Store sensitive workflow values |
| Enable secret scanning | Detect exposed credentials |
| Enable push protection | Block certain secret-containing pushes |
| Enable Dependabot | Identify dependency vulnerabilities |
| Use CodeQL | Perform semantic security analysis |
| Protect main branch | Prevent unsafe direct changes |
| Require Pull Request reviews | Review code before merging |
| Require CI checks | Validate changes before merging |
| Use CODEOWNERS | Assign appropriate reviewers |
| Follow least privilege | Give only necessary permissions |
| Maintain SECURITY.md | Explain vulnerability reporting |
| Rotate exposed credentials | Reduce damage from leaked secrets |
| Review third-party Actions | Reduce supply-chain risks |
| Keep dependencies updated | Reduce known vulnerabilities |

---

# 23. Interview Questions and Answers

### Q1. What is GitHub Security?

GitHub Security is a collection of tools and practices used to protect repositories, source code, dependencies, and development workflows.

### Q2. What is branch protection?

Branch protection enforces rules that help prevent unsafe changes to important branches.

### Q3. What is the purpose of a Pull Request requirement?

It ensures that changes are reviewed before they are merged into a protected branch.

### Q4. What are required status checks?

They are automated validation results that must pass before a Pull Request can be merged.

### Q5. What are repository rulesets?

Rulesets define and enforce repository policies for branches and tags.

### Q6. What is CODEOWNERS?

CODEOWNERS is a file that specifies which users or teams own particular files or directories.

### Q7. What is Dependabot?

Dependabot is GitHub's tool for detecting vulnerable dependencies and automating dependency updates.

### Q8. What are Dependabot alerts?

They notify repository maintainers about dependencies that GitHub identifies as vulnerable.

### Q9. What is a transitive dependency?

A transitive dependency is a package installed because another dependency requires it.

### Q10. What is `npm audit`?

It checks the project's dependency tree against known security advisories.

### Q11. What is a GitHub Security Advisory?

It is a formal record describing a security vulnerability and its affected and patched versions.

### Q12. What is CVE?

CVE stands for Common Vulnerabilities and Exposures. It provides identifiers for publicly known cybersecurity vulnerabilities.

### Q13. What is secret scanning?

Secret scanning detects certain exposed credentials in repositories.

### Q14. What is push protection?

Push protection can block a push when GitHub detects a supported secret.

### Q15. What is the difference between secret scanning and push protection?

Secret scanning detects exposed secrets. Push protection attempts to prevent supported secrets from being pushed.

### Q16. What is Code Scanning?

Code scanning analyzes source code to identify potential security vulnerabilities and coding problems.

### Q17. What is CodeQL?

CodeQL is GitHub's semantic code analysis engine used to identify security vulnerabilities.

### Q18. What is the difference between CodeQL and ESLint?

CodeQL performs semantic analysis and can identify certain security vulnerabilities. ESLint primarily detects JavaScript and TypeScript coding problems and style violations, although security-oriented ESLint plugins are also available.

### Q19. What is SECURITY.md?

It is a repository file that explains how to report security vulnerabilities.

### Q20. What is private vulnerability reporting?

It allows security researchers to submit vulnerability reports privately to repository maintainers.

### Q21. Why should you rotate exposed credentials?

Because deleting a credential from the latest source code does not invalidate the exposed credential.

### Q22. Why is dependency security important?

Applications depend on external packages, and vulnerabilities in direct or transitive dependencies can affect application security.

### Q23. What is the purpose of branch protection approvals?

They ensure that changes receive the required review before merging.

### Q24. Why should force pushes be blocked on main?

To reduce the risk of rewriting or removing important shared branch history.

### Q25. What is the principle of least privilege?

It means giving users, applications, and workflows only the permissions they need.

---

# 24. Knowledge Check

Try answering these questions without referring to the notes.

1. What is GitHub Security?
2. What is branch protection?
3. Why should the main branch be protected?
4. What is the difference between branch protection and repository rulesets?
5. What are required Pull Request reviews?
6. What are required status checks?
7. What is CODEOWNERS?
8. Where should the CODEOWNERS file be placed?
9. What is Dependabot?
10. What are Dependabot alerts?
11. What is the purpose of `.github/dependabot.yml`?
12. What is the difference between direct and transitive dependencies?
13. What does `npm audit` do?
14. What is a Security Advisory?
15. What does CVE stand for?
16. What is secret scanning?
17. What is push protection?
18. What happens when GitHub detects a supported secret during a protected push?
19. What is Code Scanning?
20. What is CodeQL?
21. What is the difference between CodeQL and ESLint?
22. What is SECURITY.md?
23. What is private vulnerability reporting?
24. Why should exposed credentials be rotated?
25. Why should GitHub Actions use least-privilege permissions?
26. How do you configure Dependabot for npm?
27. How do you protect a production branch?
28. How can you require code-owner reviews?
29. Why should dependency updates be tested?
30. Explain the complete security configuration created for the Expense Tracker repository.

---

# 25. Final Revision

| Topic | Key Point |
|---|---|
| GitHub Security | Protects repositories and development workflows |
| Branch Protection | Controls changes to important branches |
| Rulesets | Enforces repository policies |
| PR Reviews | Requires code review |
| Status Checks | Requires automated validation |
| CODEOWNERS | Defines code ownership |
| Dependabot | Detects and updates dependencies |
| Dependabot Alerts | Reports vulnerable dependencies |
| Direct Dependency | Explicitly declared dependency |
| Transitive Dependency | Dependency of another dependency |
| `npm audit` | Checks dependency vulnerabilities |
| Security Advisory | Formal vulnerability record |
| CVE | Common Vulnerabilities and Exposures |
| Secret Scanning | Detects exposed credentials |
| Push Protection | Blocks certain secret-containing pushes |
| Code Scanning | Analyzes code for vulnerabilities |
| CodeQL | Semantic code analysis |
| SECURITY.md | Security reporting instructions |
| Private Reporting | Confidential vulnerability reporting |
| Least Privilege | Minimum necessary permissions |
| Credential Rotation | Replaces potentially compromised credentials |

---

# Phase 38 Completed

You now understand:

- GitHub Security fundamentals.
- Repository security settings.
- Branch protection rules.
- Repository rulesets.
- Required Pull Request reviews.
- Required status checks.
- CODEOWNERS.
- Dependabot.
- Dependabot alerts.
- Dependency security.
- Security advisories.
- CVE identifiers.
- Secret scanning.
- Push protection.
- Code scanning.
- CodeQL.
- Security policies.
- Private vulnerability reporting.
- Practical repository security configuration.

---

## Useful Official Documentation

- [GitHub Code Security](https://docs.github.com/en/code-security?utm_source=chatgpt.com)
- [Branch Protection Rules](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches?utm_source=chatgpt.com)
- [Repository Rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets?utm_source=chatgpt.com)
- [Dependabot Documentation](https://docs.github.com/en/code-security/dependabot?utm_source=chatgpt.com)
- [Secret Scanning](https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning?utm_source=chatgpt.com)
- [CodeQL Documentation](https://codeql.github.com/docs/?utm_source=chatgpt.com)
- [About CODEOWNERS](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners?utm_source=chatgpt.com)

---

# Next Phase: Phase 39 – GitHub SSH and Authentication

Topics we will cover:

1. Understanding GitHub authentication.
2. HTTPS authentication.
3. SSH authentication.
4. What is SSH?
5. Understanding public and private keys.
6. Generating SSH keys.
7. Understanding `ssh-keygen`.
8. SSH key types: RSA and Ed25519.
9. Configuring SSH keys on Windows.
10. Adding SSH public keys to GitHub.
11. Testing SSH connections.
12. Understanding `~/.ssh/config`.
13. Using multiple GitHub accounts.
14. Switching repositories from HTTPS to SSH.
15. GitHub Personal Access Tokens (PAT).
16. Fine-grained vs classic tokens.
17. Git Credential Manager.
18. SSH Agent.
19. Troubleshooting authentication errors.
20. GitHub authentication best practices.
21. Interview questions.

**Next: Phase 39 – GitHub SSH and Authentication.**