# Phase 59: Git Hooks – Complete Learning Guide

## 1. What Are Git Hooks?

**Git Hooks are scripts that Git automatically executes when specific Git events occur.**

They allow you to automate tasks during Git operations such as:

- Committing changes.
- Pushing code.
- Merging branches.
- Checking out branches.
- Receiving commits on a server.

For example, suppose you are developing a Node.js application.

Before allowing a developer to create a commit, you want Git to automatically:

1. Check JavaScript formatting.
2. Run ESLint.
3. Execute unit tests.
4. Validate the commit message.

You can automate these operations using Git Hooks.

### Simple Definition

Git Hooks are executable scripts that run automatically before or after specific Git events.

### Real-World Example

Suppose a developer executes:

```bash
git commit -m "feat: add authentication"
```

Before Git creates the commit, a `pre-commit` hook can execute:

```bash
npm run lint
```

If linting succeeds, Git continues the commit.

If linting fails, Git prevents the commit.

This helps maintain code quality across a development team.

---

# 2. Why Do We Need Git Hooks?

Without Git Hooks, developers must remember to perform quality checks manually.

For example:

```bash
npm run lint

npm test

git add .

git commit -m "feat: add login"
```

A developer might forget to run the tests.

Git Hooks help automate these checks.

### Benefits

| Benefit | Explanation |
|---|---|
| Automation | Automatically execute scripts during Git operations |
| Code quality | Prevent commits containing certain code-quality problems |
| Testing | Run tests before committing or pushing |
| Security | Detect accidentally committed secrets |
| Consistency | Enforce team development conventions |
| Productivity | Reduce repetitive manual work |
| Standardization | Validate commit messages and code formatting |

### Common Use Cases

- Run ESLint before commits.
- Format code using Prettier.
- Validate commit messages.
- Run unit tests before pushing.
- Prevent commits containing secrets.
- Generate documentation.
- Trigger deployment-related checks.

---

# 3. Understanding Git Hooks Architecture

Git Hooks are stored inside the Git repository's hooks directory.

Normally:

```text
.git/hooks/
```

Let's understand the structure.

```text
expense-tracker/
│
├── .git/
│   │
│   ├── hooks/
│   │   │
│   │   ├── pre-commit
│   │   ├── prepare-commit-msg
│   │   ├── commit-msg
│   │   ├── post-commit
│   │   ├── pre-push
│   │   ├── post-checkout
│   │   └── post-merge
│   │
│   ├── objects/
│   ├── refs/
│   └── config
│
├── src/
├── package.json
└── app.js
```

### Important

When you initialize a repository:

```bash
git init
```

Git usually creates a hooks directory containing sample hook files ending in `.sample`.

For example:

```text
.git/hooks/
│
├── pre-commit.sample
├── commit-msg.sample
├── pre-push.sample
└── post-commit.sample
```

These sample files are not automatically active hooks.

To activate one, remove the `.sample` extension and make the file executable where required.

### Example

Rename:

```text
pre-commit.sample
```

To:

```text
pre-commit
```

Now Git can execute it when the corresponding event occurs.

---

# 4. Types of Git Hooks

Git Hooks are broadly divided into two categories.

1. Client-side Hooks.
2. Server-side Hooks.

## A. Client-Side Hooks

Client-side hooks execute on the developer's local machine.

Examples:

- `pre-commit`
- `prepare-commit-msg`
- `commit-msg`
- `post-commit`
- `pre-push`
- `post-checkout`
- `post-merge`

These hooks help developers validate their changes before sharing them.

## B. Server-Side Hooks

Server-side hooks execute on the Git server when operations such as receiving pushes occur.

Examples:

- `pre-receive`
- `update`
- `post-receive`

They can enforce repository-level rules.

### Comparison

| Feature | Client-Side Hooks | Server-Side Hooks |
|---|---|---|
| Execution location | Developer's machine | Git server |
| Main purpose | Local validation and automation | Central repository enforcement |
| Example | `pre-commit` | `pre-receive` |
| Controlled by | Local repository configuration | Server administrator |
| Can prevent local commit | Yes, with appropriate hooks | Not applicable |
| Can reject a push on server | No | Yes |

**Important:** Client-side hooks are not automatically shared when someone clones a repository. Server-side enforcement or CI checks are necessary when a rule must apply to everyone.

---

# 5. Important Git Hooks

Let's understand the most commonly used hooks.

| Hook | When It Runs | Can It Prevent the Operation? |
|---|---|---|
| `pre-commit` | Before a commit is created | Yes |
| `prepare-commit-msg` | Before the commit message editor is opened | Yes |
| `commit-msg` | After the commit message is prepared, before the commit is created | Yes |
| `post-commit` | After a commit is created | No |
| `pre-push` | Before pushing objects to a remote | Yes |
| `post-checkout` | After checkout or switch | No |
| `post-merge` | After a merge completes | No |
| `pre-rebase` | Before a rebase begins | Yes |
| `post-rewrite` | After history rewriting operations such as amend or rebase | No |
| `pre-receive` | Before a server processes received references | Yes |
| `update` | Before an individual reference is updated on the server | Yes |
| `post-receive` | After received references are updated | No |

Let's explore the important hooks individually.

---

# 6. Pre-Commit Hook

The `pre-commit` hook runs before Git creates a commit.

It is commonly used for:

- Linting.
- Code formatting.
- Unit testing.
- Static analysis.
- Secret detection.

### Example Scenario

You want to prevent developers from committing code containing linting errors.

Your workflow:

```text
Developer executes git commit
             |
             v
       pre-commit Hook
             |
             v
         Run ESLint
             |
       --------------
       |            |
     Pass          Fail
       |            |
       v            v
   Continue       Reject
    Commit        Commit
```

### Step 1: Open the Hooks Directory

From your project:

```bash
cd expense-tracker
```

Check:

```bash
git rev-parse --git-path hooks
```

This command returns the hooks directory used by Git.

### Step 2: Create a Hook

Inside the hooks directory, create a file named:

```text
pre-commit
```

On Windows, you can use Git Bash or VS Code to create and edit this file.

### Step 3: Add Script

```bash
#!/bin/sh

echo "Running pre-commit checks..."

npm run lint

if [ $? -ne 0 ]; then
    echo "Linting failed. Commit rejected."
    exit 1
fi

echo "All checks passed."
exit 0
```

### Explanation

| Code | Meaning |
|---|---|
| `#!/bin/sh` | Specifies the shell |
| `echo` | Displays a message |
| `npm run lint` | Executes the lint command |
| `$?` | Exit code of the previous command |
| `exit 1` | Indicates failure |
| `exit 0` | Indicates success |

### Step 4: Make It Executable

In Git Bash:

```bash
chmod +x .git/hooks/pre-commit
```

### Step 5: Test the Hook

Execute:

```bash
git add .
```

Then:

```bash
git commit -m "feat: add authentication"
```

Git automatically executes your pre-commit script.

If linting fails, the commit is rejected.

**Important:** A failing `pre-commit` hook prevents the commit from being created, but your staged changes remain available.

---

# 7. Prepare-Commit-Msg Hook

The `prepare-commit-msg` hook runs after Git prepares a commit message but before the commit message editor is opened.

It is useful when you want to automatically modify or generate commit messages.

### Example

Suppose you are working on:

```text
feature/authentication
```

You want Git to automatically add the branch name to the commit message.

You can create:

```text
prepare-commit-msg
```

Script:

```bash
#!/bin/sh

COMMIT_MSG_FILE=$1
BRANCH_NAME=$(git branch --show-current)

if [ -n "$BRANCH_NAME" ]; then
    sed -i "1s/^/[$BRANCH_NAME] /" "$COMMIT_MSG_FILE"
fi
```

Now when you execute:

```bash
git commit
```

Git can automatically add the branch name to the prepared message.

For example:

Original:

```text
Add authentication
```

Modified:

```text
[feature/authentication] Add authentication
```

### Important

The `prepare-commit-msg` hook is not normally bypassed by `git commit --no-verify`.

It also receives arguments identifying the commit message file and, depending on the commit operation, the message source and related information.

---

# 8. Commit-Msg Hook

The `commit-msg` hook runs after the commit message has been prepared but before Git creates the commit.

It is commonly used to validate commit message formats.

For example, you want every commit message to follow Conventional Commits.

Valid examples:

```text
feat: add authentication
fix: resolve login bug
docs: update README
refactor: simplify API logic
```

Invalid examples:

```text
added login
updated code
bug fixed
```

### Step 1: Create the Hook

File:

```text
commit-msg
```

### Step 2: Add Script

```bash
#!/bin/sh

COMMIT_MSG_FILE=$1
COMMIT_MSG=$(cat "$COMMIT_MSG_FILE")

PATTERN='^(feat|fix|docs|style|refactor|test|chore|perf|build|ci)(\([a-zA-Z0-9._-]+\))?!?: .+'

if ! printf '%s\n' "$COMMIT_MSG" | grep -Eq "$PATTERN"; then
    echo "Invalid commit message."
    echo "Use Conventional Commit format."
    echo "Example: feat: add authentication"
    exit 1
fi

echo "Commit message validated."
exit 0
```

### Step 3: Test

Valid:

```bash
git commit -m "feat: add authentication"
```

Invalid:

```bash
git commit -m "added authentication"
```

The invalid commit message is rejected.

### Important

The hook receives the path to the commit message file as its first argument.

This is why we use:

```bash
COMMIT_MSG_FILE=$1
```

---

# 9. Post-Commit Hook

The `post-commit` hook executes after Git successfully creates a commit.

Unlike `pre-commit` and `commit-msg`, it cannot prevent the commit.

### Common Uses

- Send notifications.
- Trigger local scripts.
- Log commit information.
- Update local development tools.

### Example

Create:

```text
post-commit
```

Script:

```bash
#!/bin/sh

echo "Commit successfully created."

git log -1 --oneline
```

Now execute:

```bash
git commit -m "feat: add dashboard"
```

After the commit is created, the hook executes.

Example output:

```text
Commit successfully created.
abc1234 feat: add dashboard
```

**Important:** If this hook fails, the commit remains created. Git does not roll it back.

---

# 10. Pre-Push Hook

The `pre-push` hook executes before Git pushes objects to a remote repository.

It is useful for:

- Running unit tests.
- Checking build status.
- Running security checks.
- Preventing pushes containing known problems.

### Example

Suppose you want to run tests before every push.

Create:

```text
pre-push
```

Script:

```bash
#!/bin/sh

echo "Running tests before push..."

npm test

if [ $? -ne 0 ]; then
    echo "Tests failed. Push rejected."
    exit 1
fi

echo "Tests passed. Continuing push."
exit 0
```

Now execute:

```bash
git push origin main
```

Git runs the `pre-push` hook before sending the push.

If the tests fail, Git aborts the push.

### Important

The pre-push hook receives the remote name and URL as arguments.

It also receives information about the references being pushed through standard input.

For advanced automation, you can inspect those references inside the hook.

---

# 11. Post-Checkout Hook

The `post-checkout` hook runs after a checkout or branch switch.

For example:

```bash
git switch feature/dashboard
```

Git executes the `post-checkout` hook after switching.

### Example Use Cases

- Display a branch-specific message.
- Prepare local development environments.
- Check whether dependencies need updating.
- Configure branch-specific tools.

Example script:

```bash
#!/bin/sh

BRANCH_NAME=$(git branch --show-current)

echo "Switched to branch: $BRANCH_NAME"
```

**Important:** `post-checkout` is an informational hook. It cannot prevent the checkout because it executes afterward.

It also runs for certain path checkouts, so its arguments should be examined when you need to distinguish between branch switching and path checkout.

---

# 12. Post-Merge Hook

The `post-merge` hook executes after a successful merge.

It is commonly used for tasks such as:

- Installing dependencies.
- Updating generated files.
- Running local setup scripts.
- Displaying merge notifications.

### Example

Create:

```text
post-merge
```

Script:

```bash
#!/bin/sh

echo "Merge completed."

npm install
```

Now when you execute:

```bash
git merge feature/login
```

The hook runs after the merge succeeds.

**Important:** If `npm install` fails, Git does not undo the completed merge.

Also, `post-merge` does not run after every possible integration operation. For example, a rebase is a different Git operation.

---

# 13. Pre-Rebase Hook

The `pre-rebase` hook runs before a rebase begins.

You can use it to prevent rebasing certain branches.

For example, you may want to protect your production branch.

Script:

```bash
#!/bin/sh

BRANCH_NAME=$(git branch --show-current)

if [ "$BRANCH_NAME" = "main" ]; then
    echo "Rebasing main is not allowed."
    exit 1
fi

exit 0
```

Now Git can reject an attempt to rebase while `main` is checked out.

This is useful for local workflow protection.

Remember that a local hook is not a security boundary because users can modify or bypass their own hooks.

---

# 14. Server-Side Git Hooks

So far, we have discussed client-side hooks.

Now let's understand server-side hooks.

Server-side hooks execute on the Git server when developers push changes.

They are useful for enforcing rules centrally.

The three important server-side hooks are:

1. `pre-receive`
2. `update`
3. `post-receive`

### A. Pre-Receive Hook

The `pre-receive` hook executes once when the server receives a push, before updating any references.

It can inspect all proposed reference updates.

Example use cases:

- Reject pushes containing prohibited content.
- Enforce repository-wide policies.
- Validate branch naming conventions.
- Reject commits that violate server rules.

If the hook exits with a nonzero status, the push is rejected.

### B. Update Hook

The `update` hook executes separately for each reference being updated.

For example, a push may update:

```text
refs/heads/main
refs/heads/development
refs/heads/feature/login
```

The update hook can inspect each reference update independently.

It can reject an individual reference update.

### C. Post-Receive Hook

The `post-receive` hook executes after references have been updated successfully.

Common use cases:

- Send notifications.
- Trigger deployments.
- Update external systems.
- Start CI/CD workflows.

It cannot reject the already completed push.

### Comparison

| Hook | When It Runs | Can Reject Push? |
|---|---|---|
| `pre-receive` | Before processing received reference updates | Yes |
| `update` | Before each individual reference update | Yes |
| `post-receive` | After successful reference updates | No |

---

# 15. Understanding Git Hook Exit Codes

Git Hooks communicate success or failure through exit codes.

| Exit Code | Meaning |
|---|---|
| `0` | Success |
| Nonzero | Failure |

Example:

```bash
exit 0
```

Git continues the operation.

Example:

```bash
exit 1
```

Git rejects an operation when the hook is one that can block it.

### Important Difference

| Hook | Can Block Operation? |
|---|---|
| `pre-commit` | Yes |
| `prepare-commit-msg` | Yes |
| `commit-msg` | Yes |
| `post-commit` | No |
| `pre-push` | Yes |
| `post-checkout` | No |
| `post-merge` | No |
| `pre-rebase` | Yes |
| `post-rewrite` | No |
| `pre-receive` | Yes |
| `update` | Yes |
| `post-receive` | No |

---

# 16. Skipping Git Hooks

Sometimes you may need to bypass a client-side hook.

Git provides:

```bash
git commit --no-verify
```

This skips the `pre-commit` and `commit-msg` hooks.

Similarly:

```bash
git push --no-verify
```

This skips the `pre-push` hook.

### Important Distinction

`--no-verify` does not skip every hook.

For example:

- `prepare-commit-msg` is not bypassed by `git commit --no-verify`.
- `post-commit` is not a validation hook.
- Server-side hooks cannot be bypassed by a client's `--no-verify` option.

### Should You Use It?

Only when necessary.

For example, if a hook is failing because of an unrelated environment problem, you might temporarily bypass it.

However, bypassing checks repeatedly defeats their purpose.

---

# 17. Git Hooks with Windows

Since you use Windows, let's understand how to create Git Hooks in your environment.

You can use:

- Git Bash.
- VS Code.
- PowerShell for editing and invoking Git commands.

Git for Windows generally executes shell-based hooks through its bundled shell environment.

### Step 1: Find Hooks Directory

```bash
git rev-parse --git-path hooks
```

### Step 2: Open the Directory

In Git Bash:

```bash
cd "$(git rev-parse --git-path hooks)"
```

### Step 3: Create a Hook

For example:

```bash
touch pre-commit
```

### Step 4: Edit in VS Code

```bash
code pre-commit
```

### Step 5: Add Script

```bash
#!/bin/sh

echo "Pre-commit hook executed successfully."

exit 0
```

### Step 6: Make Executable

```bash
chmod +x pre-commit
```

### Step 7: Return to Your Project

```bash
cd -
```

Now create a commit:

```bash
git add .

git commit -m "test: verify git hook"
```

Your hook should execute automatically.

**Windows note:** If you use PowerShell to create hook files, ensure they have the correct filename without an unwanted `.txt` extension. Shell-based hooks should use Unix-compatible line endings when possible.

---

# 18. Git Hooks with Node.js

Now let's understand how Git Hooks can help in a professional Node.js project.

Suppose your project has:

```text
expense-tracker/
│
├── src/
│
├── tests/
│
├── package.json
│
└── .git/
```

You want to execute these checks before every commit:

1. ESLint.
2. Prettier.
3. Unit tests.

### Step 1: Install Dependencies

```bash
npm install --save-dev eslint prettier
```

### Step 2: Add Scripts to package.json

```json
{
  "scripts": {
    "lint": "eslint .",
    "format:check": "prettier --check .",
    "test": "node --test"
  }
}
```

### Step 3: Create a Pre-Commit Hook

Inside:

```text
.git/hooks/pre-commit
```

Add:

```bash
#!/bin/sh

echo "Running ESLint..."

npm run lint || exit 1

echo "Checking formatting..."

npm run format:check || exit 1

echo "Running tests..."

npm test || exit 1

echo "All checks passed."

exit 0
```

### Step 4: Test

```bash
git add .

git commit -m "feat: add expense management"
```

Git executes all checks before creating the commit.

If any check fails, the commit is blocked.

### Important Consideration

Running the entire test suite before every commit may be slow in large projects.

A better approach is often to run fast checks during commits and run the complete test suite in CI/CD.

---

# 19. Husky – Git Hooks for Node.js Projects

Manually creating Git Hooks inside `.git/hooks/` has a limitation.

**The `.git/hooks/` directory is not normally tracked by Git.**

This means that when another developer clones your project, your manually created hooks are not automatically installed.

This creates a collaboration problem.

A popular solution in JavaScript projects is **Husky**.

Husky is a tool that helps manage Git Hooks in Node.js projects.

Official documentation: [Husky documentation](https://typicode.github.io/husky/?utm_source=chatgpt.com)

### Why Use Husky?

- Easier hook management.
- Hook configuration can be committed to Git.
- Easier team setup.
- Works with Node.js tooling.
- Integrates with ESLint, Prettier, and other tools.

### Step 1: Install Husky

```bash
npm install --save-dev husky
```

### Step 2: Initialize Husky

For current Husky versions:

```bash
npx husky init
```

This sets up Husky and creates a `.husky/` directory.

It also configures the `prepare` script in `package.json`.

### Step 3: Check Project Structure

```text
expense-tracker/
│
├── .husky/
│   └── pre-commit
│
├── src/
├── tests/
├── package.json
└── package-lock.json
```

### Step 4: Configure Pre-Commit

Edit:

```text
.husky/pre-commit
```

Add:

```sh
npm run lint
npm test
```

### Step 5: Commit

```bash
git add .

git commit -m "feat: add authentication"
```

Husky executes the configured hook.

### Important

The `.husky/` directory is committed to Git.

When another developer installs project dependencies, the configured `prepare` script can initialize Husky hooks.

This makes sharing hook configuration easier.

---

# 20. Husky with Conventional Commits

You can combine Husky with a commit message validation tool.

One popular option is:

Commitlint.

Official documentation: [Commitlint documentation](https://commitlint.js.org/?utm_source=chatgpt.com)

### Step 1: Install Packages

```bash
npm install --save-dev @commitlint/cli @commitlint/config-conventional
```

### Step 2: Create Configuration

Create:

```text
commitlint.config.js
```

Add:

```javascript
module.exports = {
    extends: ["@commitlint/config-conventional"]
};
```

### Step 3: Create Commit Message Hook

Create:

```text
.husky/commit-msg
```

Add:

```sh
npx commitlint --edit "$1"
```

### Step 4: Test

Valid:

```bash
git commit -m "feat: add authentication"
```

Invalid:

```bash
git commit -m "added authentication"
```

Commitlint validates the commit message.

The invalid message is rejected.

---

# 21. Git Hooks with lint-staged

Another useful tool is:

lint-staged.

Official documentation: [lint-staged documentation](https://github.com/lint-staged/lint-staged?utm_source=chatgpt.com)

### What Is lint-staged?

It runs configured commands only on files staged for commit.

For example, suppose your project contains 500 JavaScript files.

You modify only:

```text
src/auth.js
src/login.js
```

Instead of linting every file, lint-staged can run ESLint only on those staged files.

### Step 1: Install

```bash
npm install --save-dev lint-staged
```

### Step 2: Configure package.json

```json
{
  "lint-staged": {
    "*.{js,jsx,ts,tsx}": [
      "eslint --fix",
      "prettier --write"
    ]
  }
}
```

### Step 3: Configure Husky Pre-Commit

Inside:

```text
.husky/pre-commit
```

Add:

```sh
npx lint-staged
```

Now Git processes only the matching staged files.

### Why Is This Better?

| Without lint-staged | With lint-staged |
|---|---|
| May lint the entire project | Processes matching staged files |
| Can be slower | Usually faster |
| More unnecessary checks | Focused checks |
| Less efficient in large projects | More efficient for staged changes |

**Important:** Formatting staged files can modify the working tree. Tools such as lint-staged handle staged changes carefully, but you should still review the final staged diff.

---

# 22. Git Hooks vs GitHub Actions vs GitLab CI/CD

These technologies are related, but they solve different problems.

| Feature | Git Hooks | GitHub Actions | GitLab CI/CD |
|---|---|---|---|
| Main purpose | Automate local/server Git events | Automate GitHub workflows | Automate GitLab workflows |
| Execution location | Local machine or Git server | Hosted or self-hosted runner | GitLab Runner |
| Trigger | Git operation | GitHub event | GitLab pipeline event |
| Example | Run lint before commit | Run tests on pull request | Run tests on merge request |
| Configuration | Hook scripts | YAML workflows | `.gitlab-ci.yml` |
| Team enforcement | Local hooks are bypassable | Central workflow checks | Central pipeline checks |
| Deployment support | Possible through scripts | Yes | Yes |

### Professional Workflow

A good development workflow can combine all three.

```text
Developer writes code
        |
        v
Git Pre-Commit Hook
        |
        v
Local linting and formatting
        |
        v
Git Commit
        |
        v
Git Pre-Push Hook
        |
        v
Push to GitHub/GitLab
        |
        v
CI/CD Pipeline
        |
        v
Tests + Build + Security Checks
        |
        v
Pull Request / Merge Request
        |
        v
Code Review
        |
        v
Merge and Deployment
```

**Important:** Local hooks improve developer feedback, but central CI/CD checks are necessary when the team must enforce policies consistently.

---

# 23. Git Hooks Security Considerations

Git Hooks can execute arbitrary scripts.

Therefore, you should be careful when working with repositories from unknown sources.

### Important Security Rules

1. Review hook scripts before executing them.
2. Do not execute scripts from untrusted repositories blindly.
3. Avoid storing passwords or API keys inside hook scripts.
4. Use environment variables or secret-management tools.
5. Do not rely only on local hooks for security enforcement.
6. Validate important rules on the server or in CI/CD.
7. Keep hook dependencies updated.
8. Avoid unnecessarily expensive operations during every commit.
9. Handle script failures clearly.
10. Ensure hooks work consistently across supported operating systems.

### Important Concept

Git does not automatically install or execute arbitrary hooks from a newly cloned repository.

This is an important security design consideration.

A project may contain hook configuration files, but developers generally need to install or configure the hooks locally.

---

# 24. Common Git Hooks Mistakes

| Mistake | Explanation | Solution |
|---|---|---|
| Hook does not execute | Incorrect filename or permissions | Verify hook path and executable permission |
| Hook file ends with `.sample` | Sample hooks are not active | Remove `.sample` |
| Windows hook fails | Incorrect line endings or shell syntax | Use compatible shell scripts and line endings |
| Hook blocks all commits | Script returns nonzero incorrectly | Check exit codes |
| Hook is not shared with team | `.git/hooks/` is not tracked | Use Husky or another hook manager |
| Hook runs too slowly | Too many checks before every commit | Use lint-staged and CI |
| Developers bypass hooks | Local hooks are not centrally enforced | Add CI/server-side validation |
| Post-commit hook attempts rollback | Post hooks execute after the operation | Use an appropriate pre-operation hook |

---

# 25. Important Git Hooks Interview Questions

### Q1. What are Git Hooks?

Git Hooks are scripts that execute automatically during specific Git events.

### Q2. Why do we use Git Hooks?

To automate tasks such as linting, testing, commit message validation, and deployment-related actions.

### Q3. What is the difference between client-side and server-side hooks?

Client-side hooks execute on the developer's machine, while server-side hooks execute on the Git server.

### Q4. Where are Git Hooks stored?

Normally inside:

```text
.git/hooks/
```

### Q5. What is a pre-commit hook?

It executes before a commit is created and can prevent the commit if validation fails.

### Q6. What is a commit-msg hook?

It validates the commit message before Git creates the commit.

### Q7. What is a post-commit hook?

It executes after a commit is successfully created.

### Q8. Can a post-commit hook prevent a commit?

No. The commit has already been created.

### Q9. What is a pre-push hook?

It executes before Git pushes objects to a remote repository.

### Q10. What is a pre-receive hook?

It is a server-side hook that executes before received references are updated and can reject the push.

### Q11. What is the difference between pre-receive and post-receive?

Pre-receive runs before reference updates and can reject them. Post-receive runs after successful updates.

### Q12. What is Husky?

Husky is a tool that helps manage and share Git Hooks configuration in JavaScript projects.

### Q13. What is lint-staged?

It runs configured commands against staged files rather than necessarily processing the entire project.

### Q14. What is Commitlint?

Commitlint validates commit messages against defined conventions.

### Q15. What does `git commit --no-verify` do?

It bypasses the `pre-commit` and `commit-msg` hooks.

### Q16. Are Git Hooks automatically shared when cloning a repository?

No. The `.git/hooks/` directory is not normally tracked by Git.

### Q17. Can Git Hooks execute shell scripts?

Yes. Git Hooks can execute scripts and programs supported by the environment.

### Q18. Can Git Hooks trigger CI/CD?

Yes. Hooks can invoke external scripts or services, although platform-native CI/CD triggers are generally more suitable for team-wide pipelines.

---

# 26. Knowledge Check

Try answering these questions before moving to the next phase.

1. What are Git Hooks?
2. Why do we need Git Hooks?
3. Where are Git Hooks stored?
4. What is the difference between client-side and server-side hooks?
5. What is a pre-commit hook?
6. What is a prepare-commit-msg hook?
7. What is a commit-msg hook?
8. What is a post-commit hook?
9. What is a pre-push hook?
10. What is a post-checkout hook?
11. What is a post-merge hook?
12. What is a pre-rebase hook?
13. What is the difference between pre-receive and post-receive?
14. Can a post-commit hook prevent a commit?
15. What does exit code `0` mean?
16. What does a nonzero exit code mean?
17. What does `git commit --no-verify` do?
18. Why are hooks inside `.git/hooks/` not automatically shared?
19. What is Husky?
20. What is Commitlint?
21. What is lint-staged?
22. How can you run ESLint before every commit?
23. What is the difference between Git Hooks and GitHub Actions?
24. Why should important rules also be enforced through CI/CD?

---

# 27. Final Revision – Phase 59

| Concept | Hook / Command |
|---|---|
| Before commit | `pre-commit` |
| Prepare commit message | `prepare-commit-msg` |
| Validate commit message | `commit-msg` |
| After commit | `post-commit` |
| Before push | `pre-push` |
| After checkout | `post-checkout` |
| After merge | `post-merge` |
| Before rebase | `pre-rebase` |
| After history rewrite | `post-rewrite` |
| Before server reference updates | `pre-receive` |
| Before individual server reference update | `update` |
| After server reference updates | `post-receive` |
| Find hooks directory | `git rev-parse --git-path hooks` |
| Skip pre-commit and commit-msg | `git commit --no-verify` |
| Skip pre-push | `git push --no-verify` |
| Install Husky | `npm install --save-dev husky` |
| Initialize Husky | `npx husky init` |
| Install lint-staged | `npm install --save-dev lint-staged` |

### Five Things You Must Remember

1. Git Hooks automate actions during Git operations.
2. Client-side hooks execute on developers' machines; server-side hooks execute on Git servers.
3. `pre-commit`, `commit-msg`, and `pre-push` are commonly used for validation.
4. Husky helps manage and share Git Hooks configuration in Node.js projects.
5. Local hooks are not a substitute for centralized CI/CD security and quality checks.

---

## Next Phase

**Phase 60: Git Configuration Advanced – Complete Learning Guide**

In the next phase, we will explore advanced Git configuration.

Topics include:

- Understanding Git configuration hierarchy.
- System, Global, Local, and Worktree configuration.
- Git aliases.
- Conditional configuration.
- Core editor configuration.
- Default branch configuration.
- Pull and merge behavior.
- Push configuration.
- Credential management.
- Environment variables.
- Advanced `.gitconfig` examples.
- Practical professional Git configuration.