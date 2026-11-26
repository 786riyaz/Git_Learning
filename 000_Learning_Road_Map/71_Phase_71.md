# Phase 71: Git Security Fundamentals – Complete Learning Guide

## 1. What Is Git Security?

**Git security** refers to the practices, tools, and configurations used to protect Git repositories, source code, credentials, and development workflows from unauthorized access, malicious modifications, and security vulnerabilities.

When developers collaborate through GitHub or GitLab, they exchange code and access shared repositories.

Without proper security, attackers or unauthorized users might:

- Access private source code.
- Modify application code.
- Push malicious commits.
- Steal authentication credentials.
- Expose API keys and database passwords.
- Introduce vulnerable dependencies.
- Compromise deployment pipelines.
- Gain unauthorized access to production systems.

### Example

Imagine your Expense Tracker project contains:

```text
expense-tracker/
│
├── frontend/
├── backend/
├── database/
├── .env
├── package.json
└── .git/
```

Suppose `.env` contains:

```env
MONGODB_URI=mongodb+srv://user:password@cluster.example
JWT_SECRET=my-secret-key
```

If you accidentally push this file to a public GitHub repository, anyone who can access it may obtain your database credentials and JWT secret.

This is a security incident.

Git security helps prevent such problems.

---

# 2. Why Is Git Security Important?

Consider a professional development environment:

```text
             Development Team
                    |
                    v
             GitHub Repository
                    |
          +---------+---------+
          |                   |
     Authentication       Authorization
          |                   |
          +---------+---------+
                    |
                    v
              Secure Access
                    |
                    v
             Code Verification
                    |
                    v
              CI/CD Pipeline
                    |
                    v
             Production System
```

Git security protects different stages of software development.

| Security Area | Purpose |
|---|---|
| Authentication | Verify user identity |
| Authorization | Control what users can do |
| SSH Security | Secure Git communication |
| Token Security | Protect access credentials |
| Commit Signing | Verify commit signatures |
| Branch Protection | Restrict unsafe changes |
| Dependency Security | Identify vulnerable packages |
| Supply-Chain Security | Protect the software development process |
| Repository Auditing | Identify suspicious activity |

---

# 3. Understanding Authentication vs Authorization

These are two fundamental security concepts.

Although they sound similar, they have different purposes.

## Authentication

Authentication answers:

**Who are you?**

It verifies the identity of a user or system.

Examples:

- Username and password.
- SSH key authentication.
- Personal Access Token.
- Two-factor authentication (2FA).
- Single sign-on (SSO).

Suppose you want to access a private GitHub repository.

GitHub must first verify your identity.

That process is authentication.

## Authorization

Authorization answers:

**What are you allowed to do?**

After identifying you, the platform determines your permissions.

For example:

| User | Permission |
|---|---|
| Developer A | Read repository |
| Developer B | Write code |
| Senior Developer | Review and merge |
| Repository Admin | Manage repository settings |

### Authentication vs Authorization

| Authentication | Authorization |
|---|---|
| Verifies identity | Checks permissions |
| Happens before access is granted | Determines permitted actions |
| Answers who you are | Answers what you can do |
| Uses passwords, SSH keys, tokens | Uses roles and access policies |

### Real-World Example

Suppose you log in to GitHub.

1. GitHub verifies your account using authentication.
2. GitHub checks whether you have access to a particular repository.
3. If you have read permission, you can view and clone it.
4. If you have write permission, you can push changes.

**Remember:** Authentication identifies you; authorization determines your access.

---

# 4. Understanding HTTPS vs SSH Authentication

Git supports two common transport methods for communicating with remote repositories:

1. HTTPS
2. SSH

Both can provide secure communication.

## A. HTTPS Authentication

Example repository URL:

```bash
https://github.com/username/project.git
```

When you push or pull, Git communicates with the remote server over HTTPS.

For authenticated Git operations, GitHub generally uses a credential manager, browser-based authentication, or a Personal Access Token rather than your ordinary account password.

### Clone Using HTTPS

```bash
git clone https://github.com/username/project.git
```

### Add an HTTPS Remote

```bash
git remote add origin https://github.com/username/project.git
```

### Advantages

- Easy to configure.
- Works in most network environments.
- Does not require manually generating SSH keys.
- Can use Git Credential Manager to store credentials securely.

### Disadvantages

- Authentication credentials must be managed.
- Repeated authentication can occur if credential storage is not configured.
- Tokens require appropriate permissions and lifecycle management.

---

## B. SSH Authentication

SSH stands for **Secure Shell**.

It provides encrypted communication between your computer and a remote server.

Example repository URL:

```bash
git@github.com:username/project.git
```

Instead of entering a password or token for each Git operation, you configure an SSH key pair.

An SSH key pair contains:

1. Private key.
2. Public key.

### How SSH Authentication Works

```text
          Your Computer
                |
          +-----+-----+
          |           |
      Private Key   Public Key
          |           |
          |           |
          |           v
          |      GitHub Account
          |           |
          +-----------+
                |
                v
        SSH Authentication
                |
                v
         Secure Git Access
```

The private key stays on your computer.

The public key is added to your GitHub or GitLab account.

During authentication, SSH uses cryptographic operations to prove that you possess the corresponding private key.

**Important:** Never share your private key.

### HTTPS vs SSH

| Feature | HTTPS | SSH |
|---|---|---|
| Protocol | HTTPS | SSH |
| Authentication | Credential manager, browser, token | SSH key pair |
| Initial setup | Usually simpler | Requires key configuration |
| Credential storage | Credential manager | Private key and SSH agent |
| Encrypted communication | Yes | Yes |
| Common usage | GitHub and GitLab | GitHub and GitLab |

Both are valid options. Choose based on your organization's policies and environment.

---

# 5. Generating SSH Keys

Let's understand how to configure SSH authentication on Windows.

You can use Git Bash or PowerShell.

### Step 1: Check Whether SSH Is Installed

```bash
ssh -V
```

Expected output resembles:

```text
OpenSSH_for_Windows_9.x
```

The exact version may differ.

### Step 2: Check Existing SSH Keys

```bash
ls -la ~/.ssh
```

You may see:

```text
id_ed25519
id_ed25519.pub
known_hosts
```

If you already have a suitable key, you may be able to reuse it.

Do not overwrite an existing private key without checking whether it is being used elsewhere.

### Step 3: Generate a New SSH Key

Recommended modern key type:

```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
```

You may see:

```text
Enter file in which to save the key:
```

Press Enter to use the default location, or specify a separate filename.

Then enter a passphrase.

A passphrase adds protection if someone obtains your private key file.

### Step 4: Understand Generated Files

Usually, two files are created:

```text
~/.ssh/
│
├── id_ed25519
└── id_ed25519.pub
```

| File | Purpose |
|---|---|
| `id_ed25519` | Private key |
| `id_ed25519.pub` | Public key |

**Never upload or share `id_ed25519`.**

Only the `.pub` file should be added to your Git hosting account.

### Step 5: Display Your Public Key

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the complete output.

### Step 6: Add the Public Key to GitHub

Open:

[GitHub SSH Key Settings](https://github.com/settings/keys?utm_source=chatgpt.com)

Then:

1. Select **New SSH key**.
2. Enter a descriptive title.
3. Select the appropriate key type.
4. Paste your public key.
5. Save it.

### Step 7: Test SSH Authentication

```bash
ssh -T git@github.com
```

On the first connection, SSH may ask you to verify the server's host key.

Verify the fingerprint against GitHub's published SSH key fingerprints before accepting it.

If authentication succeeds, you should receive a message indicating that GitHub has authenticated you.

### Step 8: Use SSH for Git Operations

Clone:

```bash
git clone git@github.com:username/project.git
```

Change an existing remote:

```bash
git remote set-url origin git@github.com:username/project.git
```

Verify:

```bash
git remote -v
```

---

# 6. Understanding the SSH Agent

The SSH agent is a program that manages private keys and performs authentication operations on your behalf.

It can keep decrypted keys available in memory so you do not need to enter the key passphrase repeatedly.

### Start SSH Agent in Git Bash

```bash
eval "$(ssh-agent -s)"
```

### Add Your SSH Key

```bash
ssh-add ~/.ssh/id_ed25519
```

List loaded keys:

```bash
ssh-add -l
```

Remove a key from the agent:

```bash
ssh-add -d ~/.ssh/id_ed25519
```

Remove all loaded identities:

```bash
ssh-add -D
```

### Why Is SSH Agent Useful?

Suppose your private key has a passphrase.

Without an agent, you may need to enter the passphrase repeatedly.

With an agent, the key can remain available in memory for authentication.

**Security note:** Only load keys you trust. Protect your operating system account and lock your computer when unattended.

---

# 7. Understanding SSH `known_hosts`

When your computer connects to a remote SSH server, it needs to verify the server's identity.

SSH maintains a file called:

```text
~/.ssh/known_hosts
```

This file stores trusted server host keys.

### Example

When you connect to GitHub:

```bash
ssh -T git@github.com
```

SSH checks the server's identity against its known host information.

If the server's key changes unexpectedly, SSH may display a warning.

Example:

```text
WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!
```

This warning should not be ignored automatically.

Possible reasons include:

- The server legitimately changed its host key.
- Your connection is going to a different server.
- A DNS or network configuration problem exists.
- A man-in-the-middle attack may be occurring.

Verify the new fingerprint through an authoritative source before accepting it.

### Important Files

| File | Purpose |
|---|---|
| `id_ed25519` | Private SSH key |
| `id_ed25519.pub` | Public SSH key |
| `known_hosts` | Trusted server host keys |
| `config` | SSH client configuration |

---

# 8. Understanding Personal Access Tokens (PAT)

A Personal Access Token is a credential that allows an application or Git client to authenticate to a Git hosting service.

GitHub and GitLab support Personal Access Tokens.

PATs are commonly used for HTTPS-based Git authentication and API access.

### Why Are Tokens Used?

For example, suppose you want to push code using HTTPS.

```bash
git push origin main
```

The hosting platform needs to authenticate you.

A Personal Access Token can be used instead of an account password where token authentication is supported.

### Types of GitHub Personal Access Tokens

GitHub provides two major token types:

**1. Fine-Grained Personal Access Tokens**

These allow more precise access control.

You can configure:

- Repository access.
- Repository permissions.
- Expiration.
- Organization access, subject to organization policies.

**2. Classic Personal Access Tokens**

These use broader predefined scopes.

They may provide access to multiple repositories or features depending on the selected scopes.

For new integrations, prefer fine-grained tokens when they support the required operation.

### Token Security Best Practices

1. Give tokens only the permissions they need.
2. Set an expiration date.
3. Never share tokens.
4. Never commit tokens to Git.
5. Store tokens in secure credential storage.
6. Revoke tokens that are no longer needed.
7. Rotate exposed tokens immediately.

### Example of an Insecure Token

```text
ghp_XXXXXXXXXXXXXXXXXXXXXXXX
```

Never place a real token in source code.

Bad example:

```javascript
const token = "ghp_real_personal_access_token";
```

Better approach:

```javascript
const token = process.env.GITHUB_TOKEN;
```

For GitHub Actions, use repository or organization secrets and the workflow's `secrets` context when appropriate.

### GitHub Token Settings

[GitHub Personal Access Tokens](https://github.com/settings/personal-access-tokens?utm_source=chatgpt.com)

---

# 9. Understanding Two-Factor Authentication (2FA)

Two-factor authentication adds another verification step to your account.

Instead of relying only on a password, it requires a second authentication factor.

### Common Authentication Factors

| Factor | Example |
|---|---|
| Something you know | Password |
| Something you have | Security key or authenticator device |
| Something you are | Fingerprint or face recognition |

### Example

When signing in to GitHub:

1. Enter your username and password.
2. Complete the second authentication step.
3. GitHub verifies your identity.
4. Access is granted if verification succeeds.

### Common 2FA Methods

- Authenticator applications.
- Security keys.
- Passkeys.
- Supported platform-specific verification methods.

### Why Is 2FA Important?

Even if someone steals your password, the additional authentication factor makes unauthorized access more difficult.

**Recommendation:** Enable 2FA on your GitHub and GitLab accounts, and keep recovery methods secure.

---

# 10. Understanding Signed Commits

A signed commit contains a cryptographic signature that can be verified against a trusted public key.

Signing helps establish that a commit was created using a particular signing key.

Git supports commit signing using:

- GPG.
- SSH keys.
- S/MIME certificates.

### Why Sign Commits?

Suppose a repository has multiple contributors.

A commit might look like:

```text
Author: Developer A
Commit: abc1234
Message: feat(auth): add login API
```

The author information is ordinary commit metadata.

It can be configured by the person creating the commit.

A signed commit adds cryptographic evidence that the corresponding signing key was used.

### Important Distinction

A signed commit does not automatically prove:

- That the code is secure.
- That the code is correct.
- That the author identity is legally verified.
- That the signing key was not compromised.

It verifies the signature against a public key. Trust depends on how that key is associated with the contributor.

---

# 11. Signing Commits Using SSH Keys

Git supports SSH-based commit signing.

You can use an SSH key for both authentication and signing, although using separate keys for different purposes can improve key management.

### Step 1: Check Git Version

```bash
git --version
```

SSH commit signing is supported by modern Git versions.

### Step 2: Configure Signing Format

```bash
git config --global gpg.format ssh
```

### Step 3: Configure Signing Key

Use your private SSH key:

```bash
git config --global user.signingkey ~/.ssh/id_ed25519
```

### Step 4: Enable Automatic Commit Signing

```bash
git config --global commit.gpgsign true
```

### Step 5: Create a Commit

```bash
git add .
git commit -m "feat(auth): add login API"
```

Git signs the commit using your configured SSH signing key.

### Step 6: Verify Commit Signature Locally

```bash
git log --show-signature -1
```

You can also inspect signature verification:

```bash
git verify-commit HEAD
```

For SSH signatures, verification requires the appropriate allowed-signers configuration.

### Step 7: Add Your Signing Public Key to GitHub

GitHub distinguishes between authentication keys and signing keys.

If you want GitHub to recognize your SSH-signed commits, add the public key as a **signing key** in your account settings.

Settings:

[GitHub SSH Keys](https://github.com/settings/keys?utm_source=chatgpt.com)

Select the appropriate key type when adding the key.

---

# 12. Understanding GPG Commit Signing

GPG is another widely used method for signing Git commits.

GPG stands for GNU Privacy Guard.

It uses public-key cryptography.

### GPG Key Pair

You have:

- Private key: Used to create signatures.
- Public key: Used to verify signatures.

### Generate a GPG Key

```bash
gpg --full-generate-key
```

Follow the prompts.

### List Available GPG Keys

```bash
gpg --list-secret-keys --keyid-format=long
```

Example:

```text
sec   rsa4096/ABCDEF1234567890
```

Here:

```text
ABCDEF1234567890
```

is an example key identifier.

### Configure Git to Use GPG

```bash
git config --global user.signingkey ABCDEF1234567890
```

Enable automatic signing:

```bash
git config --global commit.gpgsign true
```

### Create a Signed Commit

```bash
git commit -S -m "feat(auth): add login API"
```

The `-S` option explicitly requests a signed commit.

### Verify the Signature

```bash
git verify-commit HEAD
```

### GPG vs SSH Signing

| Feature | GPG Signing | SSH Signing |
|---|---|---|
| Key format | GPG key pair | SSH key pair |
| Setup | More involved | Often simpler if SSH is already configured |
| Git support | Yes | Yes |
| Signature verification | GPG | SSH allowed-signers configuration |
| GitHub support | Yes | Yes |

---

# 13. Understanding Signed Tags

Git tags are commonly used to identify releases.

You can also sign annotated tags.

### Create a Signed Tag

Using GPG:

```bash
git tag -s v1.0.0 -m "Release version 1.0.0"
```

Using SSH signing:

```bash
git tag -s v1.0.0 -m "Release version 1.0.0"
```

The signing backend is determined by your Git configuration.

### Verify a Tag

```bash
git tag -v v1.0.0
```

### Push the Tag

```bash
git push origin v1.0.0
```

### Why Sign Tags?

A signed release tag helps verify that the tag was created using a particular signing key.

This is useful for projects where release integrity is important.

---

# 14. Understanding Branch Protection

Branch protection prevents unauthorized or unsafe changes from being merged into important branches.

For example, suppose your project uses:

```text
main
develop
feature/*
```

You may want to protect `main`.

### Common Branch Protection Rules

1. Require Pull Requests before merging.
2. Require approvals.
3. Require status checks to pass.
4. Require conversations to be resolved.
5. Restrict direct pushes.
6. Restrict force pushes.
7. Prevent branch deletion.
8. Require signed commits, where supported and configured.

### Example

Without branch protection:

```text
Developer
    |
    v
Direct Push
    |
    v
main
```

With branch protection:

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
Code Review
    |
    v
CI Checks
    |
    v
Approval
    |
    v
main
```

### Configure Branch Protection on GitHub

Open your repository.

Navigate to:

```text
Settings
   |
   v
Branches
   |
   v
Branch protection rules
```

Create a rule for:

```text
main
```

Select the policies your team requires.

GitHub also provides repository rulesets, which offer a more flexible way to define rules.

Official documentation:

urlGitHub Protected Brancheshttps://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches

### GitLab Equivalent

GitLab supports protected branches.

Navigate to the repository's branch protection settings and configure:

- Allowed to merge.
- Allowed to push and merge.
- Force-push permissions.
- Approval requirements, depending on project features and configuration.

Official documentation:

urlGitLab Protected Brancheshttps://docs.gitlab.com/user/project/repository/branches/protected/

**Important:** Branch protection is a repository policy. It does not make the code itself secure.

---

# 15. Understanding Repository Access Control

A repository should not give every user administrative permissions.

Use the principle of **Least Privilege**.

### Example Team Structure

| Role | Access |
|---|---|
| Junior Developer | Write |
| Senior Developer | Write |
| Code Reviewer | Write or appropriate review permissions |
| Maintainer | Maintain |
| Repository Administrator | Admin |

The exact roles depend on the hosting platform and organization configuration.

### Security Best Practices

- Use individual accounts.
- Never share accounts.
- Give minimum necessary permissions.
- Review access periodically.
- Remove access when employees leave.
- Protect administrative accounts with 2FA.
- Use organization-level access policies where appropriate.

### Why Is This Important?

Suppose a junior developer only needs to push feature branches.

There is usually no reason to give that developer unrestricted administrative access to the repository.

Limiting permissions reduces the impact of compromised accounts and accidental changes.

---

# 16. Understanding Dependency Security

Modern applications depend on external libraries.

For example, a Node.js project may contain:

```json
{
  "dependencies": {
    "express": "^5.1.0",
    "mongoose": "^8.0.0",
    "jsonwebtoken": "^9.0.0"
  }
}
```

These dependencies are maintained by external developers.

Sometimes a package contains a security vulnerability.

If your application uses a vulnerable version, your application may also become vulnerable.

### Example

Suppose your application uses a library with a known vulnerability.

An attacker may exploit it through your application.

Potential consequences include:

- Unauthorized access.
- Remote code execution.
- Data exposure.
- Denial of service.
- Authentication bypass.

### Check Node.js Dependencies

```bash
npm audit
```

This checks installed dependency information against npm's vulnerability database.

### Fix Compatible Vulnerabilities

```bash
npm audit fix
```

This attempts to update dependencies within compatible version constraints.

### Inspect Outdated Packages

```bash
npm outdated
```

### Inspect Dependency Tree

```bash
npm ls
```

### Important

Do not blindly execute:

```bash
npm audit fix --force
```

The `--force` option may introduce breaking dependency upgrades.

Review the proposed changes, test the application, and understand the impact before applying them.

---

# 17. Understanding Software Supply-Chain Security

Software supply-chain security protects the entire process used to build and distribute software.

This includes:

- Source code.
- Developers.
- Git repositories.
- Dependencies.
- Build tools.
- CI/CD pipelines.
- Artifacts.
- Deployment infrastructure.

### Example Software Supply Chain

```text
Developer
    |
    v
Source Code
    |
    v
Git Repository
    |
    v
Dependencies
    |
    v
CI/CD Pipeline
    |
    v
Build Artifact
    |
    v
Deployment
    |
    v
Production Application
```

An attacker does not always need to attack your application directly.

They may target a dependency or build process instead.

### Common Supply-Chain Risks

| Risk | Example |
|---|---|
| Malicious dependency | Installing a package designed to steal credentials |
| Compromised maintainer account | Attacker publishes a malicious package update |
| Vulnerable dependency | Using a package with a known security flaw |
| Compromised CI pipeline | Unauthorized modification of build workflows |
| Exposed build credentials | Deployment token leaked in logs |
| Unverified artifacts | Deploying an artifact without validating its origin |

### Security Practices

1. Use trusted dependencies.
2. Review dependency changes.
3. Commit lockfiles.
4. Run dependency vulnerability checks.
5. Restrict CI/CD permissions.
6. Protect deployment secrets.
7. Review third-party GitHub Actions.
8. Verify release artifacts where appropriate.
9. Keep build tools updated.

---

# 18. Understanding Lockfiles and Their Security Importance

In Node.js projects, common lockfiles include:

```text
package-lock.json
yarn.lock
pnpm-lock.yaml
```

These files record resolved dependency versions.

### Example

Your `package.json` might contain:

```json
{
  "dependencies": {
    "express": "^5.1.0"
  }
}
```

The caret range allows compatible updates.

Different developers might otherwise resolve different package versions at different times.

A lockfile records the actual dependency resolution.

### Why Commit Lockfiles?

Lockfiles improve:

- Reproducibility.
- Consistency between developers.
- CI reliability.
- Dependency auditing.
- Supply-chain visibility.

### Recommended Commands

Install dependencies:

```bash
npm install
```

For a project with a committed `package-lock.json`, install the exact locked dependency tree:

```bash
npm ci
```

Update a dependency:

```bash
npm update
```

Inspect dependency versions:

```bash
npm ls
```

**Important:** A lockfile improves reproducibility, but it does not guarantee that dependencies are secure. Vulnerability scanning is still necessary.

---

# 19. Understanding Secret Scanning

Secret scanning identifies credentials and sensitive information accidentally committed to a repository.

Examples include:

```text
GitHub Personal Access Tokens
AWS Access Keys
Database Passwords
API Keys
Private Keys
JWT Secrets
Cloudinary Credentials
```

### Example of an Insecure Commit

```javascript
const AWS_ACCESS_KEY = "REAL_ACCESS_KEY";
const AWS_SECRET_KEY = "REAL_SECRET_KEY";
```

This is dangerous.

### Better Approach

Use environment variables:

```javascript
const AWS_ACCESS_KEY = process.env.AWS_ACCESS_KEY;
const AWS_SECRET_KEY = process.env.AWS_SECRET_KEY;
```

Store actual values outside the source code.

### Add `.env` to `.gitignore`

```gitignore
.env
.env.local
.env.production
.env.*
!.env.example
```

Example `.env.example`:

```env
PORT=
MONGODB_URI=
JWT_SECRET=
AWS_ACCESS_KEY=
AWS_SECRET_KEY=
```

The example file contains variable names without real credentials.

### GitHub Secret Scanning

GitHub provides secret scanning features that can identify certain exposed credentials.

Some features and availability depend on repository visibility, organization settings, and plan.

Official documentation:

urlGitHub Secret Scanninghttps://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning

**Critical:** Secret scanning is a detection mechanism, not a substitute for preventing secrets from entering Git history.

If a real secret is exposed, revoke or rotate it immediately.

We will study secrets management in detail in Phase 72.

---

# 20. Understanding Git Hooks as a Security Control

Git hooks can automatically execute scripts during Git operations.

You studied Git Hooks in Phase 59.

They can also help enforce security-related checks.

### Example: Prevent Committing `.env`

Create:

```text
.git/hooks/pre-commit
```

Example Git Bash script:

```bash
#!/bin/sh

if git diff --cached --name-only | grep -E '(^|/)\.env($|\.)'; then
    echo "Error: Environment files must not be committed."
    exit 1
fi

exit 0
```

Make it executable:

```bash
chmod +x .git/hooks/pre-commit
```

Now, if a staged filename matches the pattern, the commit is blocked.

### Important Limitation

Local Git hooks can be bypassed or may not be installed on every developer's computer.

For stronger enforcement, use:

- Server-side hooks.
- Branch protection.
- CI security checks.
- Secret scanning.
- Repository policies.

Local hooks are useful safeguards, not a complete security boundary.

---

# 21. Understanding GitHub Actions Security

GitHub Actions allows developers to automate workflows.

However, CI/CD workflows can also introduce security risks.

Consider:

```text
.github/
└── workflows/
    └── deploy.yml
```

Suppose this workflow has permission to deploy your production application.

If an attacker can modify the workflow or access its secrets, they may be able to compromise the deployment process.

### Common Risks

- Excessive workflow permissions.
- Exposed secrets.
- Untrusted third-party Actions.
- Running untrusted pull request code with privileged credentials.
- Unsafe use of untrusted input in shell commands.

### Recommended Practices

**1. Use Minimum Workflow Permissions**

Example:

```yaml
permissions:
  contents: read
```

Grant additional permissions only when required.

**2. Avoid Hardcoding Secrets**

Bad:

```yaml
env:
  API_KEY: "actual-secret-key"
```

Better:

```yaml
env:
  API_KEY: ${{ secrets.API_KEY }}
```

**3. Review Third-Party Actions**

Do not blindly trust every external GitHub Action.

Prefer trusted actions, review their source code, and pin actions to verified commit SHAs where appropriate.

**4. Be Careful With Pull Requests From Forks**

Untrusted pull request code should not automatically receive access to privileged secrets.

Use safe workflow triggers and carefully review permissions.

**5. Use Environment Protection Rules**

Production deployment environments can require approvals and restrict which branches are allowed to deploy.

Official documentation:

urlGitHub Actions Security Hardeninghttps://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions

---

# 22. Understanding Repository Security Auditing

Security auditing means inspecting a repository and its configuration to identify potential security problems.

### Useful Git Commands

**Check Repository Status**

```bash
git status
```

**Inspect Remotes**

```bash
git remote -v
```

Check whether your repository points to the expected hosting account.

**Inspect Recent Commits**

```bash
git log --oneline -20
```

**Inspect Commit Details**

```bash
git show HEAD
```

**Inspect Changed Files**

```bash
git diff --name-only
```

**Inspect Staged Changes**

```bash
git diff --cached
```

**Inspect Repository Configuration**

```bash
git config --list --show-origin
```

Be careful when sharing configuration output because it may reveal sensitive URLs or other configuration information.

### GitHub Security Features

Depending on repository and organization configuration, GitHub provides features such as:

| Feature | Purpose |
|---|---|
| Dependabot Alerts | Alerts about vulnerable dependencies |
| Dependabot Updates | Helps update vulnerable or outdated dependencies |
| Secret Scanning | Detects supported exposed credentials |
| Code Scanning | Identifies certain code vulnerabilities |
| Branch Protection | Restricts unsafe branch changes |
| Security Advisories | Coordinates vulnerability reporting |

Official security documentation:

urlGitHub Security Featureshttps://docs.github.com/en/code-security

---

# 23. Understanding Secure Git Configuration

Git configuration can also affect security.

### Check Credential Helper

```bash
git config --global credential.helper
```

Git Credential Manager is commonly used on Windows.

### Configure Credential Manager

```bash
git config --global credential.helper manager
```

This assumes Git Credential Manager is installed and available.

### Avoid Saving Credentials in Plain Text

Do not configure a plaintext credential store on a shared or untrusted computer.

### Check Signing Configuration

```bash
git config --global --get commit.gpgsign
```

### Check Signing Key

```bash
git config --global --get user.signingkey
```

### Check SSH Signing Format

```bash
git config --global --get gpg.format
```

### Inspect Configuration Origins

```bash
git config --list --show-origin
```

This helps you identify where Git settings are coming from.

---

# 24. Complete Git Security Checklist for a Professional Project

Use this checklist when working on a real development project.

### Account Security

- [ ] Enable two-factor authentication.
- [ ] Use strong account credentials.
- [ ] Use individual accounts.
- [ ] Secure recovery methods.
- [ ] Review active sessions and authorized applications.

### Git Authentication

- [ ] Use HTTPS or SSH according to team policy.
- [ ] Protect private SSH keys.
- [ ] Use a secure credential manager.
- [ ] Use tokens with minimum permissions.
- [ ] Set token expiration where possible.
- [ ] Revoke unused credentials.

### Repository Security

- [ ] Protect important branches.
- [ ] Require Pull Requests.
- [ ] Require appropriate approvals.
- [ ] Restrict force pushes.
- [ ] Review repository access.
- [ ] Use CODEOWNERS where appropriate.

### Code Security

- [ ] Never commit real credentials.
- [ ] Use `.gitignore`.
- [ ] Keep `.env.example` free of secrets.
- [ ] Review dependency changes.
- [ ] Run security scans.
- [ ] Validate user input.
- [ ] Review authentication and authorization logic.

### CI/CD Security

- [ ] Use minimum workflow permissions.
- [ ] Protect deployment secrets.
- [ ] Review third-party Actions.
- [ ] Restrict production deployment access.
- [ ] Avoid exposing secrets to untrusted pull requests.
- [ ] Protect workflow files.

### Commit Security

- [ ] Consider signed commits.
- [ ] Verify signed releases where appropriate.
- [ ] Review suspicious commits.
- [ ] Maintain a clear commit history.

---

# 25. Practical Project: Secure Your Expense Tracker Repository

Let's apply what you have learned.

Suppose your project is:

```text
expense-tracker/
│
├── frontend/
├── backend/
├── database/
│
├── .env
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

Your objective is to improve repository security.

### Task 1: Configure `.gitignore`

```gitignore
node_modules/
.env
.env.*
!.env.example

.next/
dist/
build/
coverage/

*.log
```

### Task 2: Verify `.env` Is Not Tracked

```bash
git ls-files .env
```

If the file is already tracked, remove it from Git's index:

```bash
git rm --cached .env
```

Commit the change:

```bash
git add .gitignore
git commit -m "chore(security): stop tracking environment file"
```

Remember that this does not erase the secret from previous commits.

### Task 3: Configure SSH Authentication

Generate a key if necessary:

```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
```

Add the public key to GitHub.

Test:

```bash
ssh -T git@github.com
```

### Task 4: Enable Commit Signing

For SSH signing:

```bash
git config --global gpg.format ssh

git config --global user.signingkey ~/.ssh/id_ed25519

git config --global commit.gpgsign true
```

Make sure the corresponding public key is registered as a signing key on GitHub.

### Task 5: Check Dependencies

```bash
npm audit
```

Review the reported vulnerabilities.

### Task 6: Protect Main

Configure branch protection or repository rulesets for `main`.

Require appropriate reviews and successful CI checks.

### Task 7: Review Repository Permissions

Make sure developers have only the permissions required for their responsibilities.

### Task 8: Review CI/CD Security

Inspect:

```text
.github/workflows/
```

Check for:
- Hardcoded secrets.
- Excessive permissions.
- Untrusted third-party actions.
- Unsafe pull request workflows.

You have now applied several fundamental Git security practices to a real-world project.

---

# 26. Common Git Security Mistakes

| Mistake | Risk | Better Practice |
|---|---|---|
| Sharing private SSH keys | Unauthorized repository access | Keep private keys private |
| Committing `.env` | Credential exposure | Use environment variables |
| Using broad PAT permissions | Excessive access | Use fine-grained permissions |
| Ignoring 2FA | Account compromise | Enable 2FA |
| Allowing direct pushes to main | Unreviewed changes | Protect main |
| Installing unknown packages | Malicious dependencies | Review packages |
| Ignoring dependency alerts | Vulnerability exposure | Update affected dependencies |
| Exposing CI secrets | Deployment compromise | Use protected secrets |
| Blindly trusting signed commits | False sense of security | Verify signing-key trust |
| Sharing Git accounts | Poor accountability | Individual accounts |
| Using `--force` carelessly | History destruction | Prefer coordinated updates and `--force-with-lease` |
| Ignoring SSH host-key warnings | Potential server impersonation | Verify fingerprints |

---

# 27. Git Security Interview Questions

### Q1. What is Git security?

Git security involves protecting repositories, source code, credentials, authentication, and development workflows from unauthorized access and malicious changes.

### Q2. What is authentication?

Authentication verifies the identity of a user or system.

### Q3. What is authorization?

Authorization determines which resources and operations an authenticated user can access.

### Q4. What is the difference between HTTPS and SSH?

HTTPS uses encrypted HTTPS communication and commonly authenticates through a credential manager, browser authentication, or token.

SSH uses encrypted SSH communication and commonly authenticates through an SSH key pair.

### Q5. What is an SSH key pair?

It consists of a private key and a public key.

The private key remains protected on your computer, while the public key can be registered with a remote service.

### Q6. What is an SSH agent?

An SSH agent manages private keys and performs authentication operations without repeatedly requiring the user to enter a key passphrase.

### Q7. What is a Personal Access Token?

A PAT is a credential used to authenticate Git or API operations with a hosting platform.

### Q8. Why is 2FA important?

It adds an additional verification factor, making account compromise more difficult if a password is stolen.

### Q9. What is a signed commit?

A commit containing a cryptographic signature that can be verified against a trusted public key.

### Q10. What is the difference between GPG and SSH signing?

GPG uses GPG keys, while SSH signing uses SSH keys.

Both can be used to sign Git commits and tags.

### Q11. What is branch protection?

Branch protection is a set of repository rules that restricts operations such as direct pushes, force pushes, and merging without required approvals or checks.

### Q12. What is dependency security?

Dependency security involves identifying and managing vulnerabilities in third-party libraries used by an application.

### Q13. What is software supply-chain security?

It protects the software development and delivery process, including source code, dependencies, build tools, pipelines, and artifacts.

### Q14. What is secret scanning?

Secret scanning detects supported credentials and sensitive values that may have been exposed in repositories.

### Q15. Does deleting a secret from the latest commit remove it from Git history?

No. Earlier commits may still contain the secret. Revoke or rotate the credential immediately and follow the appropriate history-cleanup process.

### Q16. Why are lockfiles important for security?

They record resolved dependency versions, improving reproducibility and making dependency auditing more reliable.

### Q17. Are signed commits always safe?

No. A signature helps verify that a particular key signed a commit. It does not guarantee that the code is correct or secure.

### Q18. Why should GitHub Actions use minimum permissions?

To reduce the impact of compromised workflows and prevent unnecessary access to repository resources.

---

# 28. Knowledge Check

Try answering these questions without looking at the notes.

1. What is Git security?
2. What is the difference between authentication and authorization?
3. What is the difference between HTTPS and SSH?
4. What is the purpose of an SSH private key?
5. Why should you never share your private SSH key?
6. What is the purpose of `known_hosts`?
7. What is an SSH agent?
8. What is a Personal Access Token?
9. Why should PATs have limited permissions?
10. What is two-factor authentication?
11. What is a signed commit?
12. What is the difference between GPG and SSH commit signing?
13. What is the purpose of branch protection?
14. What is dependency security?
15. What is software supply-chain security?
16. What is the purpose of `npm audit`?
17. Why should lockfiles be committed?
18. What is secret scanning?
19. Why should CI/CD workflows use minimum permissions?
20. Does deleting an exposed credential from the latest commit make it safe?

---

# 29. Final Revision

| Concept | Key Point |
|---|---|
| Git Security | Protecting source code and Git workflows |
| Authentication | Verifying identity |
| Authorization | Controlling permissions |
| HTTPS | Secure Git communication over HTTPS |
| SSH | Secure communication using SSH |
| SSH Private Key | Secret key that must be protected |
| SSH Public Key | Key registered with a remote service |
| SSH Agent | Manages private keys |
| known_hosts | Stores trusted SSH server identities |
| PAT | Personal Access Token |
| 2FA | Additional authentication factor |
| Signed Commit | Cryptographically signed Git commit |
| GPG | Public-key cryptographic signing system |
| SSH Signing | Git commit signing using SSH keys |
| Branch Protection | Rules restricting branch changes |
| Dependency Security | Managing vulnerable packages |
| Supply-Chain Security | Protecting software development and delivery |
| Secret Scanning | Detecting exposed credentials |
| Lockfile | Records resolved dependency versions |
| Least Privilege | Granting only necessary permissions |

## What You Learned in Phase 71

You now understand:

- Git security fundamentals.
- Authentication and authorization.
- HTTPS and SSH authentication.
- SSH key generation and management.
- SSH agents and `known_hosts`.
- Personal Access Tokens.
- Two-factor authentication.
- Signed commits and signed tags.
- GPG and SSH commit signing.
- Branch protection.
- Repository access control.
- Dependency security.
- Software supply-chain security.
- Lockfiles.
- Secret scanning.
- Git hooks as security controls.
- GitHub Actions security.
- Repository security auditing.
- Professional Git security practices.

---

## Next Phase: Phase 72 – Secrets Management

In the next phase, we will cover:

1. What are secrets in software development?
2. Types of secrets.
3. Environment variables.
4. `.env` files and `.env.example`.
5. Managing secrets in Node.js.
6. Managing secrets in Next.js.
7. Frontend vs backend environment variables.
8. Why frontend secrets cannot remain secret.
9. GitHub Actions Secrets.
10. GitLab CI/CD Variables.
11. Cloud secrets management.
12. AWS Secrets Manager.
13. AWS Systems Manager Parameter Store.
14. Secret rotation.
15. Detecting leaked credentials.
16. Removing secrets from Git history.
17. Production secrets management architecture.