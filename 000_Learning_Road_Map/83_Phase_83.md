# Phase 83: Git Automation (Bash, PowerShell, Node.js & Git Workflows)

In this phase, we will learn how to automate repetitive Git operations using scripting languages and automation tools.

Until now, you have performed Git operations manually:

```bash
git status
git add .
git commit -m "Add feature"
git push origin main
git fetch origin
git branch -d feature/old-feature
```

But professional developers often automate repetitive tasks to save time, reduce human errors, and maintain consistent development workflows.

For example, imagine you work on five different projects.

Every day, you need to:

- Check repository status.
- Fetch remote updates.
- Identify stale branches.
- Validate commit messages.
- Run tests before committing.
- Generate release information.
- Perform repository maintenance.

Instead of performing every operation manually, you can write scripts to automate them.

By the end of this phase, you will understand how to automate Git using:

1. Bash scripting.
2. PowerShell scripting.
3. Node.js.
4. Git Hooks.
5. GitHub Actions.
6. GitLab CI/CD.
7. Scheduled automation.

---

# 1. What Is Git Automation?

Git automation means using scripts, tools, and workflows to execute Git operations automatically.

For example:

Without automation:

```text
Developer
    |
    v
Check Git Status
    |
    v
Fetch Updates
    |
    v
Check Branches
    |
    v
Run Tests
    |
    v
Commit Changes
    |
    v
Push Changes
```

With automation:

```text
Developer
    |
    v
Run Automation Script
    |
    v
Script Executes Git Operations
    |
    v
Checks Repository
    |
    v
Runs Tests
    |
    v
Displays Results
```

### Benefits of Git Automation

| Benefit | Explanation |
|---|---|
| Time Saving | Reduces repetitive manual operations |
| Consistency | Executes operations using predefined rules |
| Error Reduction | Prevents certain human mistakes |
| Productivity | Allows developers to focus on development |
| Standardization | Keeps team workflows consistent |
| Scalability | Automates tasks across multiple repositories |
| Reliability | Repeatable scripts produce predictable results |

### Common Git Automation Tasks

- Automatic branch creation.
- Commit message validation.
- Automatic code formatting.
- Running tests before commits.
- Detecting uncommitted changes.
- Removing merged branches.
- Repository maintenance.
- Generating changelogs.
- Creating release tags.
- Automating Git backups.
- Synchronizing branches.

---

# 2. Understand Different Git Automation Approaches

Git automation can be implemented using several technologies.

| Technology | Purpose |
|---|---|
| Bash | Automating Git operations in Linux, macOS, and Git Bash |
| PowerShell | Automating Git operations in Windows |
| Node.js | Building advanced Git automation scripts |
| Git Hooks | Running scripts on Git events |
| GitHub Actions | Automating repository workflows |
| GitLab CI/CD | Automating repository workflows |
| Scheduled Tasks | Running automation periodically |

Let's understand each approach.

---

# 3. Automating Git with Bash

Bash is a command-line shell commonly used on Linux and macOS.

You can also use Bash through **Git Bash on Windows**.

Bash is useful for:

- Repository maintenance.
- Branch management.
- Git backups.
- Automated commits.
- Running Git commands.
- Development environment setup.

## 3.1 Create Your First Git Automation Script

Create a file:

```text
git-status.sh
```

Add:

```bash
#!/bin/bash

echo "=========================="
echo "Git Repository Status"
echo "=========================="

git status

echo ""
echo "Current Branch:"

git branch --show-current

echo ""
echo "Latest Commit:"

git log -1 --oneline

echo ""
echo "Automation Completed"
```

### Execute the Script

In Git Bash:

```bash
chmod +x git-status.sh
```

Run:

```bash
./git-status.sh
```

Expected output:

```text
==========================
Git Repository Status
==========================

On branch main
nothing to commit, working tree clean

Current Branch:
main

Latest Commit:
abc1234 Initial project setup

Automation Completed
```

You have automated three Git commands using one script.

---

# 4. Bash Automation: Repository Health Check

Now let's create a more useful script.

Suppose you want to check:

1. Whether the current directory is a Git repository.
2. Current branch.
3. Working-tree status.
4. Latest commit.
5. Remote configuration.
6. Whether local changes exist.

Create:

```text
repository-check.sh
```

Add:

```bash
#!/bin/bash

echo "================================"
echo "       Repository Health"
echo "================================"

# Check whether current directory is a Git repository

if ! git rev-parse --is-inside-work-tree >/dev/null 2>&1
then
    echo "Error: Not inside a Git repository."
    exit 1
fi

# Current branch

BRANCH=$(git branch --show-current)

echo ""
echo "Current Branch: $BRANCH"

# Latest commit

echo ""
echo "Latest Commit:"

git log -1 --oneline

# Remote information

echo ""
echo "Configured Remotes:"

git remote -v

# Working tree status

echo ""
echo "Working Tree Status:"

if git diff --quiet &&
   git diff --cached --quiet &&
   [ -z "$(git ls-files --others --exclude-standard)" ]
then
    echo "Working tree is clean."
else
    echo "Uncommitted changes detected."
    git status --short
fi

echo ""
echo "Repository check completed."
```

### Execute

```bash
./repository-check.sh
```

### Important Bash Concepts

| Syntax | Meaning |
|---|---|
| `#!/bin/bash` | Specifies Bash interpreter |
| `echo` | Prints text |
| `if` | Conditional execution |
| `then` | Begins conditional block |
| `fi` | Ends conditional block |
| `$VARIABLE` | Reads variable value |
| `$(command)` | Executes command and captures output |
| `exit 1` | Exits with failure status |
| `>/dev/null` | Redirects standard output |
| `2>&1` | Redirects standard error to standard output |

### Why Is Exit Code Important?

In automation, commands communicate success or failure through exit codes.

Generally:

```text
0     = Success
Non-0 = Failure
```

For example:

```bash
git status
echo $?
```

The `$?` variable contains the exit code of the previous command.

This is extremely important when writing reliable automation scripts.

---

# 5. Bash Automation: Create a Feature Branch

Suppose developers frequently create feature branches.

Instead of manually executing:

```bash
git switch main
git pull origin main
git switch -c feature/add-expense
```

We can automate the process.

Create:

```text
create-feature.sh
```

Add:

```bash
#!/bin/bash

set -e

# Check Git repository

git rev-parse --is-inside-work-tree >/dev/null

# Read feature name

if [ -z "$1" ]; then
    echo "Usage: ./create-feature.sh <feature-name>"
    exit 1
fi

FEATURE_NAME="$1"

BRANCH_NAME="feature/$FEATURE_NAME"

# Check whether branch already exists locally

if git show-ref --verify --quiet "refs/heads/$BRANCH_NAME"; then
    echo "Error: Branch already exists."
    exit 1
fi

# Update main branch

git switch main

git pull --ff-only origin main

# Create feature branch

git switch -c "$BRANCH_NAME"

echo ""
echo "Feature branch created successfully:"
echo "$BRANCH_NAME"
```

### Execute

```bash
./create-feature.sh add-expense
```

Result:

```text
Switched to branch 'main'
Already up to date.

Switched to a new branch 'feature/add-expense'

Feature branch created successfully:
feature/add-expense
```

### Understanding `set -e`

```bash
set -e
```

It tells Bash to exit when certain commands fail.

This helps prevent later operations from executing after an unexpected failure.

However, `set -e` has exceptions and context-dependent behavior. For critical scripts, explicitly check the exit status of important commands rather than relying on it alone.

---

# 6. Bash Automation: Delete Merged Branches

Professional repositories often accumulate old feature branches.

For example:

```text
main
feature/add-expense
feature/login
feature/dashboard
feature/report
```

Some feature branches may already have been merged.

We can identify them automatically.

### Find Merged Branches

```bash
git branch --merged main
```

Example:

```text
  feature/add-expense
  feature/login
* main
```

### Delete a Specific Merged Branch

```bash
git branch -d feature/add-expense
```

### Automate Branch Cleanup

Create:

```text
cleanup-branches.sh
```

Add:

```bash
#!/bin/bash

set -e

BASE_BRANCH="main"

echo "Checking merged branches..."

git switch "$BASE_BRANCH"

git fetch --prune origin

echo ""
echo "Merged local branches:"

git branch --merged "$BASE_BRANCH"

echo ""
echo "Dry run completed."
echo "No branches were deleted."
```

This script only identifies branches. It does not delete anything.

### Why Start with Dry Run?

Deleting branches is a potentially destructive operation.

A professional automation script should first show what it intends to delete.

Once you have reviewed the output, you can add an explicit deletion step.

For example:

```bash
git branch --merged main |
sed 's/^[* ]*//' |
grep '^feature/' |
while IFS= read -r branch
do
    echo "Deleting merged branch: $branch"
    git branch -d "$branch"
done
```

This deletes merged local branches matching `feature/`.

**Important:**

- It does not delete remote branches.
- It should only run after confirming the correct base branch.
- Do not replace `-d` with `-D` casually.
- Review branch names before running destructive cleanup.

---

# 7. Automating Git with PowerShell

Since you use Windows, PowerShell is particularly useful.

PowerShell can execute Git commands and automate repository operations.

### 7.1 Create Your First PowerShell Script

Create:

```text
git-status.ps1
```

Add:

```powershell
Write-Host "=========================="
Write-Host "Git Repository Status"
Write-Host "=========================="

git status

Write-Host ""

Write-Host "Current Branch:"

git branch --show-current

Write-Host ""

Write-Host "Latest Commit:"

git log -1 --oneline

Write-Host ""

Write-Host "Automation Completed"
```

Execute:

```powershell
.\git-status.ps1
```

If PowerShell blocks the script due to execution policy, use an appropriate user-approved policy or run the script through a permitted session. Do not change system-wide security settings unnecessarily.

---

# 8. PowerShell Automation: Repository Health Check

Create:

```text
repository-check.ps1
```

Add:

```powershell
Write-Host "================================"
Write-Host "       Repository Health"
Write-Host "================================"

# Check whether current directory is a Git repository

git rev-parse --is-inside-work-tree

if ($LASTEXITCODE -ne 0) {
    Write-Host "Error: Not inside a Git repository."
    exit 1
}

# Current branch

$branch = git branch --show-current

Write-Host ""
Write-Host "Current Branch: $branch"

# Latest commit

Write-Host ""
Write-Host "Latest Commit:"

git log -1 --oneline

# Remote information

Write-Host ""
Write-Host "Configured Remotes:"

git remote -v

# Working tree status

Write-Host ""
Write-Host "Working Tree Status:"

git status --short

Write-Host ""
Write-Host "Repository check completed."
```

### Important PowerShell Concept

PowerShell uses:

```powershell
$LASTEXITCODE
```

to access the exit code of the last native executable.

For example:

```powershell
git status

if ($LASTEXITCODE -eq 0) {
    Write-Host "Git command successful."
}
else {
    Write-Host "Git command failed."
}
```

This is useful when automating Git commands.

---

# 9. PowerShell Automation: Create Feature Branch

Create:

```text
create-feature.ps1
```

Add:

```powershell
param(
    [Parameter(Mandatory = $true)]
    [string]$FeatureName
)

# Check repository

git rev-parse --is-inside-work-tree

if ($LASTEXITCODE -ne 0) {
    Write-Host "Not inside a Git repository."
    exit 1
}

$BranchName = "feature/$FeatureName"

# Check branch existence

git show-ref --verify --quiet "refs/heads/$BranchName"

if ($LASTEXITCODE -eq 0) {
    Write-Host "Branch already exists: $BranchName"
    exit 1
}

# Switch to main

git switch main

if ($LASTEXITCODE -ne 0) {
    exit 1
}

# Fetch latest changes

git fetch origin

if ($LASTEXITCODE -ne 0) {
    exit 1
}

# Update main using fast-forward only

git pull --ff-only origin main

if ($LASTEXITCODE -ne 0) {
    exit 1
}

# Create feature branch

git switch -c $BranchName

if ($LASTEXITCODE -ne 0) {
    exit 1
}

Write-Host ""
Write-Host "Feature branch created successfully:"
Write-Host $BranchName
```

### Execute

```powershell
.\create-feature.ps1 -FeatureName add-expense
```

Expected branch:

```text
feature/add-expense
```

### Why Is This Useful?

You can create a standardized branch creation process across your team.

---

# 10. Automating Git with Node.js

Now let's move to something particularly useful for JavaScript and Node.js developers.

Node.js allows you to automate Git operations programmatically.

You can use:

- `child_process`
- `execFileSync`
- `spawnSync`
- `fs`
- `path`
- Third-party Git libraries.

The built-in `child_process` module allows Node.js to execute external commands such as Git.

### Example

```javascript
const { execFileSync } = require("node:child_process");

const output = execFileSync(
  "git",
  ["status", "--short"],
  {
    encoding: "utf8"
  }
);

console.log(output);
```

### Explanation

```javascript
execFileSync("git", ["status", "--short"]);
```

This executes:

```bash
git status --short
```

The arguments are passed separately rather than being interpreted as one shell command.

This is generally safer than building shell command strings with user input.

### Important Methods

| Method | Description |
|---|---|
| `execSync()` | Executes a command synchronously through a shell |
| `execFileSync()` | Executes a program synchronously without a shell by default |
| `spawnSync()` | Executes a process synchronously with more control |
| `exec()` | Executes a command asynchronously through a shell |
| `execFile()` | Executes a program asynchronously without a shell by default |
| `spawn()` | Starts a process with streaming input/output |

**Professional recommendation:** Prefer `execFile` or `spawn` with separate arguments when executing Git commands with dynamic values.

---

# 11. Node.js Project: Git Automation Tool

Now let's build a small Git automation tool.

### Project Name

```text
git-automation-tool
```

### Project Structure

```text
git-automation-tool/
│
├── src/
│   ├── git.js
│   ├── status.js
│   ├── branches.js
│   └── index.js
│
├── package.json
└── README.md
```

Initialize:

```bash
mkdir git-automation-tool
cd git-automation-tool
npm init -y
```

We will use Node.js built-in modules, so no external dependency is required.

---

# 12. Create a Git Utility Module

Create:

```text
src/git.js
```

Add:

```javascript
const { execFileSync } = require("node:child_process");

function runGit(args, options = {}) {
  try {
    const output = execFileSync("git", args, {
      encoding: "utf8",
      stdio: ["ignore", "pipe", "pipe"],
      ...options
    });

    return output.trim();
  } catch (error) {
    const message =
      error.stderr?.toString().trim() ||
      error.message;

    throw new Error(`Git command failed: ${message}`);
  }
}

function isGitRepository() {
  try {
    runGit(["rev-parse", "--is-inside-work-tree"]);
    return true;
  } catch {
    return false;
  }
}

module.exports = {
  runGit,
  isGitRepository
};
```

### Explanation

We created two reusable functions.

**`runGit()`**

Executes Git commands.

Example:

```javascript
runGit(["status", "--short"]);
```

**`isGitRepository()`**

Checks whether the current working directory is inside a Git repository.

Example:

```javascript
isGitRepository();
```

### Why Create a Utility Module?

Instead of writing `execFileSync()` repeatedly, we centralize Git command execution.

This improves:

- Code reuse.
- Error handling.
- Maintainability.
- Consistency.

---

# 13. Automate Repository Status Using Node.js

Create:

```text
src/status.js
```

Add:

```javascript
const { runGit, isGitRepository } = require("./git");

function showRepositoryStatus() {
  if (!isGitRepository()) {
    console.error("Error: Not inside a Git repository.");
    process.exitCode = 1;
    return;
  }

  console.log("================================");
  console.log("       Repository Status");
  console.log("================================");

  const branch = runGit([
    "branch",
    "--show-current"
  ]);

  const latestCommit = runGit([
    "log",
    "-1",
    "--oneline"
  ]);

  const status = runGit([
    "status",
    "--short"
  ]);

  console.log("\nCurrent Branch:");
  console.log(branch || "(detached HEAD)");

  console.log("\nLatest Commit:");
  console.log(latestCommit);

  console.log("\nWorking Tree:");

  console.log(
    status || "Working tree is clean."
  );
}

module.exports = {
  showRepositoryStatus
};
```

### Explanation

This script:

1. Checks whether the current directory is a Git repository.
2. Reads the current branch.
3. Reads the latest commit.
4. Checks uncommitted changes.
5. Displays the result.

---

# 14. Automate Branch Management Using Node.js

Create:

```text
src/branches.js
```

Add:

```javascript
const { runGit, isGitRepository } = require("./git");

function listBranches() {
  if (!isGitRepository()) {
    throw new Error("Not inside a Git repository.");
  }

  const output = runGit([
    "branch",
    "--format=%(refname:short)"
  ]);

  return output
    ? output.split(/\r?\n/)
    : [];
}

function listMergedBranches(baseBranch = "main") {
  if (!isGitRepository()) {
    throw new Error("Not inside a Git repository.");
  }

  const output = runGit([
    "branch",
    "--merged",
    baseBranch,
    "--format=%(refname:short)"
  ]);

  return output
    ? output.split(/\r?\n/)
    : [];
}

module.exports = {
  listBranches,
  listMergedBranches
};
```

### Explanation

`listBranches()` returns local branch names.

Example:

```javascript
[
  "main",
  "develop",
  "feature/add-expense"
]
```

`listMergedBranches()` returns branches already merged into the selected base branch.

### Why Is This Useful?

You can build a branch-management utility around these functions.

For example:

```text
Git Automation Tool

1. List Branches
2. Show Merged Branches
3. Check Repository Status
4. Exit
```

---

# 15. Create a CLI Application

Now connect the modules.

Create:

```text
src/index.js
```

Add:

```javascript
const {
  showRepositoryStatus
} = require("./status");

const {
  listBranches,
  listMergedBranches
} = require("./branches");

const command = process.argv[2];

try {
  switch (command) {
    case "status":
      showRepositoryStatus();
      break;

    case "branches":
      console.log("Local Branches:");

      listBranches().forEach(branch => {
        console.log(`- ${branch}`);
      });

      break;

    case "merged":
      console.log("Branches merged into main:");

      listMergedBranches("main").forEach(branch => {
        console.log(`- ${branch}`);
      });

      break;

    default:
      console.log(`
Git Automation Tool

Commands:

  node src/index.js status
  node src/index.js branches
  node src/index.js merged
      `);
  }
} catch (error) {
  console.error(error.message);
  process.exitCode = 1;
}
```

### Execute

Repository status:

```bash
node src/index.js status
```

List branches:

```bash
node src/index.js branches
```

List merged branches:

```bash
node src/index.js merged
```

Display help:

```bash
node src/index.js
```

You have now built a basic Git automation CLI using Node.js.

---

# 16. Automate Git Commit Message Validation

Professional teams often follow Conventional Commits.

Examples:

```text
feat(auth): add login API
fix(expense): correct total calculation
docs(readme): update installation instructions
```

We can automate commit message validation.

### Validation Rules

Our example will accept:

```text
feat: add login
fix(auth): resolve login error
docs(readme): update documentation
refactor(api): simplify controller
test(expense): add unit tests
chore(deps): update dependencies
```

It will reject:

```text
Added login
Fix bug
changes
Update code
```

### Create Validator

Create:

```text
src/validate-commit.js
```

Add:

```javascript
const validTypes = [
  "feat",
  "fix",
  "docs",
  "style",
  "refactor",
  "test",
  "chore",
  "perf",
  "ci",
  "build",
  "revert"
];

function validateCommitMessage(message) {
  const pattern =
    /^([a-z]+)(\([a-z0-9._/-]+\))?!?: .+$/;

  const match = message.trim().match(pattern);

  if (!match) {
    return false;
  }

  return validTypes.includes(match[1]);
}

const message = process.argv.slice(2).join(" ");

if (!message) {
  console.error("Commit message is required.");
  process.exit(1);
}

if (!validateCommitMessage(message)) {
  console.error("Invalid commit message.");

  console.error(
    "Expected: type(scope): description"
  );

  process.exit(1);
}

console.log("Commit message is valid.");
```

### Test Valid Message

```bash
node src/validate-commit.js "feat(auth): add login API"
```

Output:

```text
Commit message is valid.
```

### Test Invalid Message

```bash
node src/validate-commit.js "Added login"
```

Output:

```text
Invalid commit message.
Expected: type(scope): description
```

This is a simplified Conventional Commit validator. A production implementation should also account for the complete Conventional Commits specification, including body and footer handling.

---

# 17. Automate Commit Validation Using Git Hooks

We learned Git Hooks in Phase 59.

Now let's connect Git Hooks with Node.js automation.

Suppose you want every commit message to be validated automatically.

Instead of manually running:

```bash
node src/validate-commit.js "feat(auth): add login API"
```

You can create a `commit-msg` hook.

### Step 1: Create the Hook

Inside your Git repository:

```text
.git/hooks/commit-msg
```

### Step 2: Add Script

```sh
#!/bin/sh

MESSAGE_FILE="$1"

MESSAGE=$(cat "$MESSAGE_FILE")

node scripts/validate-commit.js "$MESSAGE"

if [ $? -ne 0 ]; then
    echo "Commit rejected."
    exit 1
fi
```

### Step 3: Make It Executable

In Git Bash:

```bash
chmod +x .git/hooks/commit-msg
```

### Step 4: Try an Invalid Commit

```bash
git commit -m "Added login"
```

Expected:

```text
Invalid commit message.
Commit rejected.
```

### Step 5: Try a Valid Commit

```bash
git commit -m "feat(auth): add login API"
```

Expected:

```text
Commit message is valid.
```

### Important

Local Git Hooks are not automatically included when someone clones a repository.

For a team, use tools such as Husky or enforce commit validation in CI.

Also remember that local hooks can be bypassed in certain situations, so server-side or CI validation is important for enforcement.

---

# 18. Automate Testing Before Git Push

Suppose you want to run tests before pushing code.

You can use a `pre-push` hook.

Create:

```text
.git/hooks/pre-push
```

Add:

```sh
#!/bin/sh

echo "Running tests before push..."

npm test

if [ $? -ne 0 ]; then
    echo "Tests failed. Push rejected."
    exit 1
fi

echo "Tests passed. Continuing push."
```

Make it executable:

```bash
chmod +x .git/hooks/pre-push
```

Now execute:

```bash
git push origin feature/add-expense
```

Before pushing, Git runs the hook.

If tests fail, the push is rejected.

### Why Is This Useful?

It prevents developers from accidentally pushing code that fails local tests.

However, CI must still run tests because:

- Developers can bypass local hooks.
- Local environments can differ.
- Another developer may push changes without running the same checks.

---

# 19. Automate Git Operations Using npm Scripts

Node.js projects commonly use `package.json` scripts.

We can connect our automation tool to npm.

Update:

```text
package.json
```

Example:

```json
{
  "scripts": {
    "git:status": "node src/index.js status",
    "git:branches": "node src/index.js branches",
    "git:merged": "node src/index.js merged",
    "git:validate-commit": "node src/validate-commit.js"
  }
}
```

Execute:

```bash
npm run git:status
```

List branches:

```bash
npm run git:branches
```

Show merged branches:

```bash
npm run git:merged
```

Validate a commit message:

```bash
npm run git:validate-commit -- "feat(auth): add login API"
```

### Why Use npm Scripts?

They provide consistent command names for your development team.

Instead of remembering long Node.js commands, developers can use standardized npm commands.

---

# 20. Automate Git Repository Backups

Git repositories should be backed up regularly.

One approach is a Git mirror clone.

### Create a Mirror Backup

```bash
git clone --mirror <repository-url> expense-tracker-backup.git
```

A mirror clone copies repository references and Git data.

### Update Existing Mirror Backup

Enter the backup directory:

```bash
cd expense-tracker-backup.git
```

Run:

```bash
git remote update --prune
```

This updates references and objects from the configured remotes.

### Create a Git Bundle

You can also create a Git bundle:

```bash
git bundle create expense-tracker.bundle --all
```

Verify:

```bash
git bundle verify expense-tracker.bundle
```

### Restore from Bundle

```bash
git clone expense-tracker.bundle expense-tracker-restored
```

### Important Backup Limitations

A Git mirror or bundle does not automatically back up every aspect of a hosted project.

Depending on your backup requirements, you may also need to back up:

- Git LFS object contents.
- Issues.
- Pull Requests or Merge Requests.
- Repository settings.
- CI/CD variables and configuration.
- Wikis.
- Release assets.
- External deployment configuration.

A professional backup strategy should test restoration, not just backup creation.

---

# 21. Automate Git Maintenance

Git repositories may accumulate loose objects and other maintenance overhead.

We can automate Git maintenance.

Example:

```bash
git maintenance run
```

Or enable scheduled maintenance where supported:

```bash
git maintenance start
```

You can create a simple Bash maintenance script.

Create:

```text
git-maintenance.sh
```

Add:

```bash
#!/bin/bash

set -e

echo "Starting Git maintenance..."

# Check repository

git rev-parse --is-inside-work-tree >/dev/null

# Fetch remote updates

git fetch --prune

# Display repository size

echo ""
echo "Repository storage before maintenance:"

git count-objects -vH

# Run maintenance

git maintenance run

# Display repository size again

echo ""
echo "Repository storage after maintenance:"

git count-objects -vH

echo ""
echo "Git maintenance completed."
```

### Execute

```bash
chmod +x git-maintenance.sh
```

```bash
./git-maintenance.sh
```

This automates routine repository maintenance.

---

# 22. Automate Git with GitHub Actions

So far, we have automated Git operations locally.

But what if you want automation to run on a remote server whenever someone pushes code?

This is where GitHub Actions becomes useful.

### Example: Automatically Run Tests

Create:

```text
.github/workflows/git-automation.yml
```

Add:

```yaml
name: Git Automation

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

permissions:
  contents: read

jobs:
  validate:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install Dependencies
        run: npm ci

      - name: Run Tests
        run: npm test

      - name: Validate Commit Message
        run: |
          echo "Commit: $GITHUB_SHA"
          echo "Branch: $GITHUB_REF_NAME"
```

This workflow:

1. Checks out the repository.
2. Sets up Node.js.
3. Installs dependencies.
4. Runs tests.
5. Displays commit information.

### Important

This is remote automation.

It runs on a GitHub Actions runner, not on your local machine.

---

# 23. Schedule Git Automation

Sometimes you want automation to run at a specific time.

For example:

- Every day at midnight.
- Every Monday.
- Every month.
- Every six hours.

GitHub Actions supports scheduled workflows using cron expressions.

Example:

```yaml
name: Daily Repository Maintenance

on:
  schedule:
    - cron: "0 0 * * *"

  workflow_dispatch:

permissions:
  contents: read

jobs:
  maintenance:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Repository Information
        run: |
          git status
          git branch -a
          git count-objects -vH
```

### Understanding Cron

Structure:

```text
* * * * *
| | | | |
| | | | |
| | | | Day of week
| | | Month
| | Day of month
| Hour
Minute
```

Examples:

| Cron | Meaning |
|---|---|
| `0 0 * * *` | Every day at midnight UTC |
| `0 9 * * 1` | Every Monday at 9 AM UTC |
| `0 */6 * * *` | Every six hours |
| `30 8 * * 1-5` | Weekdays at 8:30 AM UTC |
| `0 0 1 * *` | First day of every month |

**Important:** GitHub Actions schedules use UTC. Scheduled execution is not guaranteed at the exact minute, especially during periods of high platform load. Scheduled workflows may also be subject to repository activity and platform policies.

---

# 24. Automate Git with GitLab CI/CD

GitLab CI/CD can perform similar automation.

Create:

```text
.gitlab-ci.yml
```

Example:

```yaml
image: node:22

stages:
  - validate
  - test
  - maintenance

validate_repository:
  stage: validate

  script:
    - git status
    - git branch --show-current
    - git log -1 --oneline

run_tests:
  stage: test

  script:
    - npm ci
    - npm test

repository_maintenance:
  stage: maintenance

  script:
    - git count-objects -vH
    - git maintenance run

  rules:
    - if: '$CI_PIPELINE_SOURCE == "schedule"'
```

Here:

- Repository validation runs in the validation stage.
- Tests run in the test stage.
- Maintenance runs only in scheduled pipelines.

### Schedule the Pipeline

In GitLab:

1. Open your project.
2. Navigate to Build or CI/CD.
3. Open Pipeline Schedules.
4. Create a schedule.
5. Configure the cron expression.
6. Select the target branch.
7. Save the schedule.

The exact navigation may vary by GitLab version.

---

# 25. Automate Git Release Creation

Another useful automation task is release preparation.

Suppose you want to create a release after merging a feature.

A basic release process might be:

```text
Main Branch Updated
       |
       v
Run Tests
       |
       v
Build Application
       |
       v
Determine Version
       |
       v
Create Git Tag
       |
       v
Generate Release Notes
       |
       v
Publish Release
```

### Create a Release Tag Using Git

```bash
git tag -a v1.2.0 -m "Release version 1.2.0"
```

Push:

```bash
git push origin v1.2.0
```

### Automate Version Updates with npm

```bash
npm version patch
```

This normally:

- Updates the package version.
- Updates the lockfile where applicable.
- Creates a Git commit.
- Creates a Git tag.

Example:

```text
1.2.0 → 1.2.1
```

For a minor update:

```bash
npm version minor
```

Example:

```text
1.2.0 → 1.3.0
```

For a major update:

```bash
npm version major
```

Example:

```text
1.2.0 → 2.0.0
```

### Important

Automated releases should follow a defined release policy.

Do not let multiple pipelines independently create the same version tag.

For more advanced release automation, tools such as `semantic-release` can analyze Conventional Commits and automate versioning, changelog generation, tagging, and publishing.

---

# 26. Build a Complete Git Automation Script

Now let's combine several concepts into one practical tool.

### Project Structure

```text
expense-tracker/
│
├── scripts/
│   ├── repository-check.js
│   ├── git-maintenance.js
│   ├── branch-report.js
│   └── validate-commit.js
│
├── package.json
└── README.md
```

### Example: Repository Check Script

Create:

```text
scripts/repository-check.js
```

Add:

```javascript
const { execFileSync } = require("node:child_process");

function runGit(args) {
  return execFileSync("git", args, {
    encoding: "utf8",
    stdio: ["ignore", "pipe", "pipe"]
  }).trim();
}

function checkRepository() {
  try {
    const isRepo = runGit([
      "rev-parse",
      "--is-inside-work-tree"
    ]);

    if (isRepo !== "true") {
      throw new Error("Invalid repository.");
    }

    const branch = runGit([
      "branch",
      "--show-current"
    ]);

    const commit = runGit([
      "log",
      "-1",
      "--oneline"
    ]);

    const status = runGit([
      "status",
      "--short"
    ]);

    const remote = runGit([
      "remote",
      "-v"
    ]);

    console.log("\nRepository Health Report");

    console.log("------------------------");

    console.log("Branch:", branch || "Detached HEAD");

    console.log("Latest Commit:", commit);

    console.log(
      "Working Tree:",
      status || "Clean"
    );

    console.log("\nRemotes:");

    console.log(remote || "No remotes configured.");

  } catch (error) {
    console.error("Repository check failed:");
    console.error(error.message);

    process.exitCode = 1;
  }
}

checkRepository();
```

### Add npm Scripts

```json
{
  "scripts": {
    "git:check": "node scripts/repository-check.js",
    "git:maintenance": "node scripts/git-maintenance.js",
    "git:branches": "node scripts/branch-report.js"
  }
}
```

Execute:

```bash
npm run git:check
```

This is a basic foundation for a reusable Git automation tool.

---

# 27. Automation Best Practices

When building Git automation, follow these practices.

### 1. Validate Inputs

Do not blindly accept branch names, commit messages, or file paths.

### 2. Check Exit Codes

Always verify whether important Git commands succeeded.

### 3. Use Safe Command Execution

Prefer:

```javascript
execFileSync("git", ["status"]);
```

Instead of building shell commands from user input:

```javascript
execSync(`git ${userInput}`);
```

The second approach can introduce command-injection vulnerabilities.

### 4. Use Dry Runs for Destructive Operations

Before deleting branches or changing repository history, display what the script intends to do.

### 5. Log Important Operations

For example:

```text
[INFO] Checking repository
[INFO] Current branch: main
[INFO] Fetching remote updates
[SUCCESS] Repository check completed
```

### 6. Handle Errors

Do not allow scripts to silently continue after important failures.

### 7. Avoid Hardcoded Credentials

Use secure credential management.

### 8. Make Scripts Reusable

Use functions and configuration rather than duplicating commands.

### 9. Keep Automation Idempotent

An idempotent operation can be repeated without causing unintended additional changes.

For example, checking whether a branch exists before creating it makes a branch-creation script safer.

### 10. Test Automation Before Production Use

Test scripts in a separate repository before running them against important projects.

---

# 28. Git Automation Tools and Technologies

Here are some useful tools used in professional development environments.

| Tool | Purpose |
|---|---|
| Bash | Shell scripting |
| PowerShell | Windows automation |
| Node.js | JavaScript automation |
| Husky | Git Hooks management |
| Commitlint | Commit message validation |
| lint-staged | Run tools on staged files |
| semantic-release | Automated versioning and releases |
| GitHub Actions | GitHub workflow automation |
| GitLab CI/CD | GitLab workflow automation |
| Renovate | Dependency update automation |
| Dependabot | Dependency update automation |
| pre-commit | Framework for managing Git hooks |
| simple-git | Node.js library for Git operations |

### simple-git

`simple-git` is a Node.js library that provides a JavaScript API for executing Git operations.

Official repository:

[simple-git GitHub Repository](https://github.com/steveukx/git-js?utm_source=chatgpt.com)

Install:

```bash
npm install simple-git
```

Example:

```javascript
const simpleGit = require("simple-git");

const git = simpleGit();

async function showStatus() {
  try {
    const status = await git.status();

    console.log("Current Branch:", status.current);

    console.log("Modified Files:", status.modified);

    console.log("Untracked Files:", status.not_added);

    console.log("Is Clean:", status.isClean());

  } catch (error) {
    console.error("Git operation failed:", error.message);
  }
}

showStatus();
```

### Why Use a Git Library?

Instead of manually executing Git commands, you can interact with Git through JavaScript methods.

This is particularly useful when developing:

- Developer tools.
- Repository management dashboards.
- Git automation applications.
- Desktop applications.
- Developer productivity tools.

---

# 29. Practical Assignment

## Project: Git Automation Toolkit

Build your own Git automation utility using Node.js.

### Project Requirements

Create:

```text
git-automation-tool/
│
├── scripts/
│   ├── status.js
│   ├── branches.js
│   ├── create-branch.js
│   ├── validate-commit.js
│   ├── maintenance.js
│   └── backup.js
│
├── package.json
└── README.md
```

### Task 1: Repository Status

Create a script that displays:

- Current branch.
- Latest commit.
- Modified files.
- Untracked files.
- Remote repositories.

### Task 2: Branch Management

Create scripts to:

- List branches.
- Identify merged branches.
- Create feature branches.
- Validate branch names.

### Task 3: Commit Validation

Validate Conventional Commit messages.

Accept:

```text
feat(auth): add login API
fix(expense): correct total calculation
docs(readme): update documentation
```

Reject:

```text
Added login
Fix bug
Update code
```

### Task 4: Git Hooks

Configure:

- `commit-msg` hook for commit validation.
- `pre-push` hook for running tests.

### Task 5: Repository Maintenance

Create a script that:

- Fetches remote updates.
- Prunes stale remote-tracking references.
- Displays repository storage.
- Runs Git maintenance.

### Task 6: Backup

Create a script that generates a Git bundle.

### Task 7: GitHub Actions

Create a workflow that automatically runs:

- Tests.
- Lint.
- Build.

### Task 8: Scheduled Automation

Configure a scheduled workflow that generates a repository health report.

### Task 9: Documentation

Document:

- How to install the toolkit.
- Available commands.
- How to configure Git Hooks.
- How to run maintenance.
- How to create backups.

---

# 30. Git Automation Interview Questions

### Beginner Level

**1. What is Git automation?**

Git automation means using scripts and tools to execute repetitive Git operations automatically.

**2. Why do developers automate Git operations?**

To save time, reduce errors, standardize workflows, and improve productivity.

**3. What is Bash scripting?**

Bash scripting is writing shell scripts to automate commands and system operations.

**4. What is PowerShell?**

PowerShell is a command-line shell and scripting language commonly used in Windows environments.

**5. How can Node.js execute Git commands?**

Using Node.js modules such as `child_process`.

### Intermediate Level

**6. What is `execFileSync()`?**

It executes an external program synchronously and returns its output.

**7. What is the difference between `execSync()` and `execFileSync()`?**

`execSync()` executes a command through a shell, whereas `execFileSync()` executes a specified program directly by default.

**8. What is a Git Hook?**

A Git Hook is a script automatically executed when a specific Git event occurs.

**9. What is the purpose of a `commit-msg` hook?**

It validates or modifies a commit message before the commit is finalized.

**10. What is the purpose of a `pre-push` hook?**

It runs before Git pushes references to a remote repository and can reject the push if checks fail.

**11. What is Conventional Commit validation?**

It checks whether commit messages follow a predefined structure and naming convention.

**12. What is an idempotent automation script?**

It is a script designed so that repeating the operation does not create unintended additional effects.

### Advanced Level

**13. How can Node.js automate Git branch management?**

By executing Git commands through `child_process` or using a library such as `simple-git`.

**14. Why should `execFile` be preferred over shell command construction for dynamic inputs?**

It passes arguments separately and reduces the risk of shell command injection.

**15. What is the purpose of GitHub Actions scheduled workflows?**

They run automated tasks according to a configured schedule.

**16. What is the purpose of a Git bundle?**

It packages Git objects and references into a portable file that can be used for backup or transfer.

**17. What is the difference between Git Hooks and GitHub Actions?**

Git Hooks run locally or on a Git server in response to Git events. GitHub Actions runs automated workflows on GitHub-hosted or self-hosted runners.

**18. Why should destructive automation scripts support dry-run mode?**

Dry-run mode allows developers to inspect intended changes before executing operations that may delete or modify important data.

---

# 31. Knowledge Check

Try answering these questions without looking at the notes.

1. What is Git automation?
2. What are the advantages of automating Git?
3. What is the difference between Bash and PowerShell?
4. How can Node.js execute Git commands?
5. What is the purpose of `child_process`?
6. What is the difference between `execSync()` and `execFileSync()`?
7. How can you automate branch creation?
8. How can you identify merged branches?
9. What is a Git Hook?
10. What is the purpose of the `commit-msg` hook?
11. What is the purpose of the `pre-push` hook?
12. How can you validate Conventional Commits?
13. What is an idempotent script?
14. Why should destructive scripts have a dry-run mode?
15. How can you create a Git backup using a bundle?
16. What is the purpose of GitHub Actions?
17. How can you schedule Git automation?
18. What is the difference between Git Hooks and CI/CD?
19. Why should you avoid constructing shell commands using untrusted input?
20. What is `simple-git`?

---

# 32. Phase 83 Revision Notes

| Concept | Important Point |
|---|---|
| Git Automation | Automates repetitive Git operations |
| Bash | Shell scripting |
| PowerShell | Windows automation |
| Node.js | JavaScript-based Git automation |
| `child_process` | Executes external commands |
| `execFileSync` | Executes a program synchronously |
| `simple-git` | JavaScript Git library |
| Git Hooks | Event-based Git automation |
| `commit-msg` | Validates commit messages |
| `pre-push` | Runs checks before pushing |
| Conventional Commits | Standardized commit messages |
| npm Scripts | Standardized project commands |
| Git Bundle | Portable Git backup |
| Git Maintenance | Automated repository maintenance |
| GitHub Actions | Remote GitHub automation |
| GitLab CI/CD | Remote GitLab automation |
| Cron | Scheduled automation |
| Idempotency | Safe repeatability |
| Dry Run | Preview before execution |

---

## Phase 83 Completed

You have now learned:

- Git automation fundamentals.
- Bash scripting.
- PowerShell scripting.
- Node.js Git automation.
- Git branch automation.
- Repository health checks.
- Commit message validation.
- Git Hooks automation.
- Pre-push testing.
- npm scripts.
- Git repository backups.
- Git maintenance automation.
- GitHub Actions automation.
- GitLab CI/CD automation.
- Scheduled workflows.
- Git release automation.
- `simple-git`.
- Automation security and best practices.

### Next: Phase 84 – GitHub Advanced Ecosystem

We will explore the advanced GitHub ecosystem, including:

- GitHub CLI.
- GitHub API.
- GitHub Apps.
- GitHub Webhooks.
- GitHub Packages.
- GitHub Codespaces.
- GitHub Copilot integration.
- GitHub Advanced Security concepts.
- Repository automation.
- Advanced GitHub project management.

This phase will help you move beyond basic repository management and understand how GitHub operates as a complete software development platform.