# Phase 67: Conventional Commits – Complete Learning Guide

## 1. Introduction

In previous phases, you learned about:

- Git commits.
- Git branching strategies.
- Git workflow strategies.
- Semantic Versioning (SemVer).
- GitHub Pull Requests.
- GitLab Merge Requests.

Now let's learn how professional development teams write Git commit messages.

Consider these commit messages:

```text
changes
updated code
bug fixed
final changes
new code
```

Do these messages clearly explain what changed?

Not really.

Now consider:

```text
feat: add user authentication
fix: resolve login validation error
docs: update installation instructions
refactor: simplify expense calculation logic
test: add authentication unit tests
```

These messages are much more informative.

This is the idea behind **Conventional Commits**.

---

# PART 1: UNDERSTANDING CONVENTIONAL COMMITS

## 2. What Are Conventional Commits?

**Conventional Commits is a specification for writing structured and meaningful Git commit messages.**

It defines a standard format that helps developers understand the purpose and impact of each commit.

It is particularly useful for:

- Team collaboration.
- Code reviews.
- Project maintenance.
- Automated release generation.
- Semantic Versioning.
- Changelog generation.
- CI/CD automation.

### Example

```text
feat: add expense management API
```

Here:

| Component | Meaning |
|---|---|
| `feat` | Type of change |
| `:` | Separator |
| `add expense management API` | Commit description |

Instead of writing random commit messages, developers follow a consistent structure.

---

# 3. Conventional Commit Message Structure

The standard format is:

```text
<type>[optional scope][!]: <description>

[optional body]

[optional footer(s)]
```

Let's understand each component.

### Example

```text
feat(expenses): add expense creation API

Implement an API endpoint that allows authenticated
users to create new expenses.

BREAKING CHANGE: The previous expense creation
endpoint has been removed.
```

This commit contains:

1. Type: `feat`
2. Scope: `expenses`
3. Description: `add expense creation API`
4. Body: Explanation of the implementation.
5. Footer: Breaking change information.

Not every commit needs a scope, body, or footer.

A simple commit can be:

```text
fix: resolve login validation error
```

---

# PART 2: CONVENTIONAL COMMIT TYPES

## 4. Important Commit Types

Conventional Commits defines `feat` and `fix` as important standard types.

Other types are commonly used by development teams, although the specification does not require a fixed list of all allowed types.

Let's understand the types you will frequently encounter.

## 4.1 feat

`feat` represents a new feature.

Use it when adding new functionality.

Example:

```bash
git commit -m "feat: add user registration"
```

Other examples:

```text
feat: add expense filtering
feat: implement payment integration
feat: add dashboard analytics
feat: support dark mode
```

**SemVer impact:** Normally MINOR version increment.

Example:

```text
1.0.0 → 1.1.0
```

## 4.2 fix

`fix` represents a bug fix.

Use it when correcting existing functionality.

Example:

```bash
git commit -m "fix: resolve login authentication error"
```

Other examples:

```text
fix: correct expense calculation
fix: handle invalid email addresses
fix: resolve dashboard loading issue
fix: prevent duplicate form submission
```

**SemVer impact:** Normally PATCH version increment.

Example:

```text
1.0.0 → 1.0.1
```

## 4.3 docs

`docs` represents documentation-only changes.

Example:

```bash
git commit -m "docs: update API documentation"
```

Other examples:

```text
docs: add installation instructions
docs: update project README
docs: document authentication endpoints
```

Documentation changes generally do not affect the published software version.

## 4.4 style

`style` represents changes that do not affect the meaning of the code.

Examples:

- Formatting.
- Whitespace.
- Missing semicolons.
- Indentation.
- Code formatting.

Example:

```bash
git commit -m "style: format authentication controller"
```

Another example:

```text
style: fix inconsistent code indentation
```

**Important:** In Conventional Commits, `style` is commonly used for formatting changes. It is not intended for changing application functionality or visual UI features.

## 4.5 refactor

`refactor` represents code restructuring that does not introduce a new feature or fix a bug.

Example:

```bash
git commit -m "refactor: simplify expense controller"
```

Other examples:

```text
refactor: extract authentication service
refactor: improve database connection handling
refactor: remove duplicated validation logic
```

### Difference Between fix and refactor

Suppose you have:

```javascript
function calculateTotal(price, quantity) {
  return price * quantity + 10;
}
```

The correct calculation should be:

```javascript
function calculateTotal(price, quantity) {
  return price * quantity;
}
```

This fixes a bug:

```text
fix: correct expense total calculation
```

Now suppose the calculation is already correct, but you reorganize the implementation to make it cleaner.

That is refactoring:

```text
refactor: simplify expense calculation logic
```

## 4.6 test

`test` represents changes related to tests.

Examples:

```bash
git commit -m "test: add authentication unit tests"
```

Other examples:

```text
test: add expense API integration tests
test: improve login test coverage
test: add validation test cases
```

## 4.7 chore

`chore` represents maintenance tasks that do not directly change application functionality.

Examples:

```bash
git commit -m "chore: update project dependencies"
```

Other examples:

```text
chore: configure ESLint
chore: update development scripts
chore: add Husky configuration
chore: update package metadata
```

## 4.8 perf

`perf` represents performance improvements.

Example:

```bash
git commit -m "perf: optimize expense database query"
```

Other examples:

```text
perf: reduce dashboard rendering time
perf: optimize image loading
perf: improve API response time
```

## 4.9 ci

`ci` represents changes to continuous integration and deployment configuration.

Example:

```bash
git commit -m "ci: add GitHub Actions workflow"
```

Other examples:

```text
ci: configure automated testing
ci: add deployment pipeline
ci: update GitLab CI configuration
```

## 4.10 build

`build` represents changes to the build system or external dependencies.

Example:

```bash
git commit -m "build: update Next.js version"
```

Other examples:

```text
build: configure TypeScript compiler
build: update webpack configuration
build: add production build script
```

## 4.11 revert

`revert` represents reverting a previous commit.

Example:

```text
revert: revert user authentication changes
```

A revert commit commonly includes a reference to the commit being reverted.

Git can generate a revert message automatically:

```bash
git revert <commit-hash>
```

### Summary of Commit Types

| Type | Purpose | Example |
|---|---|---|
| `feat` | New feature | Add registration API |
| `fix` | Bug fix | Fix login validation |
| `docs` | Documentation | Update README |
| `style` | Formatting | Format controller |
| `refactor` | Code restructuring | Simplify service |
| `test` | Testing changes | Add unit tests |
| `chore` | Maintenance | Update dependencies |
| `perf` | Performance | Optimize database query |
| `ci` | CI/CD changes | Add GitHub Actions |
| `build` | Build system changes | Update build configuration |
| `revert` | Revert previous changes | Revert a commit |

---

# PART 3: UNDERSTANDING SCOPE

## 5. What Is Scope?

A scope identifies the part of the application affected by a commit.

It is optional.

Format:

```text
type(scope): description
```

### Example

```text
feat(auth): add Google login
```

Here:

- `feat` = New feature.
- `auth` = Authentication module.
- `add Google login` = Description.

Another example:

```text
fix(expenses): correct total calculation
```

The scope is:

```text
expenses
```

### Common Scopes in a Full-Stack Project

Suppose your project structure is:

```text
expense-tracker/
│
├── frontend/
│
├── backend/
│
├── database/
│
├── auth/
│
└── docs/
```

You can use:

```text
feat(frontend): add expense dashboard
fix(backend): resolve API validation error
refactor(database): optimize database queries
docs(api): update endpoint documentation
test(auth): add login unit tests
```

### Can We Use Multiple Scopes?

Conventional Commits does not prescribe a universal scope vocabulary.

Teams can establish their own conventions.

For example:

```text
feat(frontend-auth): add login page
```

However, keep scopes consistent and understandable.

---

# PART 4: COMMIT DESCRIPTION BEST PRACTICES

## 6. How to Write a Good Commit Description

The description explains what the commit does.

### Rule 1: Use Imperative Mood

Prefer:

```text
feat: add user authentication
```

Avoid:

```text
feat: added user authentication
```

The imperative form describes the action performed by the commit.

### Rule 2: Keep It Concise

Good:

```text
fix: prevent duplicate expense submissions
```

Poor:

```text
fix: I have made some changes to prevent the user from submitting the expense form multiple times
```

### Rule 3: Be Specific

Good:

```text
fix(auth): handle expired access tokens
```

Poor:

```text
fix: resolve issue
```

### Rule 4: Avoid Unnecessary Capitalization

A common convention is lowercase descriptions:

```text
feat: add user profile page
```

Consistency matters more than capitalization itself.

### Rule 5: Do Not End the Description With a Period

Common convention:

```text
feat: add payment integration
```

Rather than:

```text
feat: add payment integration.
```

### Rule 6: Describe One Logical Change

Prefer smaller commits that represent one logical change.

For example:

```text
feat(auth): add login endpoint
test(auth): add login API tests
docs(auth): document login endpoint
```

This is generally easier to review than one large commit containing unrelated changes.

---

# PART 5: COMMIT BODY AND FOOTERS

## 7. What Is a Commit Body?

The body provides additional details about the changes.

Use it when the commit description alone is insufficient.

Example:

```text
feat(auth): add password reset functionality

Allow users to request a password reset using their
registered email address.

Generate a secure, time-limited reset token and send
a password reset link.
```

The first line is the header.

The following paragraphs are the body.

### When Should You Use a Body?

Use it when you need to explain:

- Why the change was necessary.
- How the implementation works.
- Important technical decisions.
- Any limitations or considerations.

For a small bug fix, a body may not be necessary.

---

## 8. What Are Commit Footers?

Footers provide additional metadata at the end of a commit message.

They are commonly used for:

- Referencing issues.
- Breaking change information.
- Linking related tickets.
- Automation.

### Example 1: Referencing an Issue

```text
feat(expenses): add expense export

Allow users to export expense records as CSV.

Refs: #125
```

### Example 2: Closing an Issue

```text
fix(auth): resolve login validation error

Closes #42
```

GitHub can recognize keywords such as:

```text
Closes #42
Fixes #42
Resolves #42
```

When used in supported GitHub contexts, these can automatically close the referenced issue when the commit or Pull Request is merged into the repository's default branch.

### Example 3: Breaking Change Footer

```text
feat(api)!: change user response structure

BREAKING CHANGE: The user response now returns
fullName instead of name.
```

Let's understand breaking changes in detail.

---

# PART 6: BREAKING CHANGES

## 9. What Is a Breaking Change in Conventional Commits?

A breaking change is an incompatible change to the public interface or behavior of your application or library.

Conventional Commits provides two common ways to indicate it.

### Method 1: Exclamation Mark (`!`)

Place `!` after the type or scope.

Example:

```text
feat(api)!: change authentication response format
```

Another example:

```text
refactor(database)!: rename user collection fields
```

The `!` signals that the commit introduces a breaking change.

### Method 2: BREAKING CHANGE Footer

Example:

```text
feat(api): update user response format

BREAKING CHANGE: The API no longer returns the
username property. Clients must use fullName.
```

### Can We Use Both?

Yes.

Example:

```text
feat(api)!: update user response format

BREAKING CHANGE: Replace username with fullName.
```

Both methods communicate the breaking change.

### SemVer Relationship

| Commit Type | Typical SemVer Impact |
|---|---|
| `fix` | PATCH |
| `feat` | MINOR |
| Breaking change | MAJOR |
| `docs` | Usually no release |
| `test` | Usually no release |
| `chore` | Usually no release |

**Important:** These are common release automation conventions. The exact release behavior depends on your project's release configuration.

A breaking change can occur with different commit types, not only `feat`.

For example:

```text
refactor(api)!: remove deprecated endpoint
```

This is still a breaking change and generally warrants a MAJOR version increment.

---

# PART 7: CONVENTIONAL COMMITS WITH GIT

## 10. Writing Conventional Commits Using Git Commands

Let's practice.

Suppose you are developing an Expense Tracker using:

- Next.js
- Node.js
- Express
- MongoDB

### Step 1: Check Git Status

```bash
git status
```

### Step 2: Stage Changes

```bash
git add .
```

### Step 3: Create a Conventional Commit

```bash
git commit -m "feat(auth): add user registration API"
```

### Step 4: Add a Commit With a Body

You can use multiple `-m` options:

```bash
git commit \
  -m "fix(expenses): correct expense calculation" \
  -m "Previously, the calculation included an incorrect additional amount. Remove the extra amount to return the correct total."
```

### Step 5: Check Commit History

```bash
git log --oneline
```

Example output:

```text
a81d20f feat(auth): add user registration API
b72f40a fix(expenses): correct expense calculation
c93e61b docs: update README
```

### Step 6: Inspect a Commit

```bash
git show <commit-hash>
```

You can inspect its description, body, changed files, and patch.

---

# PART 8: AUTOMATING CONVENTIONAL COMMITS

## 11. Why Should We Automate Commit Message Validation?

Suppose a team has 10 developers.

Some developers write:

```text
feat: add login
```

Others write:

```text
Added login functionality
```

Others write:

```text
new changes
```

The commit history becomes inconsistent.

To prevent this, teams can use tools that validate commit messages automatically.

Two commonly used tools are:

1. Commitlint
2. Husky

Let's understand them.

---

## 12. What Is Commitlint?

Commitlint is a tool that checks whether commit messages follow configured rules.

For example, you can configure it to accept:

```text
feat: add login
fix: resolve API error
docs: update README
```

But reject:

```text
added login
new changes
updated code
```

Official documentation:

[Commitlint Documentation](https://commitlint.js.org/?utm_source=chatgpt.com)

### Step 1: Install Commitlint

Inside your Node.js project:

```bash
npm install --save-dev @commitlint/cli @commitlint/config-conventional
```

### Step 2: Create Configuration File

Create:

```text
commitlint.config.js
```

Add:

```javascript
module.exports = {
  extends: ['@commitlint/config-conventional']
};
```

This enables the conventional commit configuration.

### Step 3: Test Commitlint Manually

You can validate a message using:

```bash
echo "feat: add login API" | npx commitlint
```

A valid message should pass without an error.

Try an invalid message:

```bash
echo "added login API" | npx commitlint
```

Commitlint should report a validation error.

---

# PART 9: HUSKY INTEGRATION

## 13. What Is Husky?

Husky is a tool that makes it easier to manage Git Hooks in JavaScript projects.

You learned about Git Hooks in Phase 59.

Remember:

A Git Hook is a script that runs automatically when a particular Git event occurs.

For Conventional Commits, we commonly use:

```text
commit-msg
```

The `commit-msg` hook runs after the commit message has been prepared but before the commit is finalized.

We can use it to validate the commit message with Commitlint.

### Step 1: Install Husky

```bash
npm install --save-dev husky
```

### Step 2: Initialize Husky

```bash
npx husky init
```

This sets up Husky and creates a `.husky` directory.

### Step 3: Create a Commit Message Hook

Create:

```text
.husky/commit-msg
```

Add:

```sh
npx --no -- commitlint --edit "$1"
```

The hook passes the commit message file to Commitlint.

### Step 4: Test the Integration

Try a valid commit:

```bash
git add .

git commit -m "feat: add expense creation API"
```

It should pass if your configuration is correct.

Now try:

```bash
git commit -m "added expense API"
```

Commitlint should reject the message.

### Expected Behavior

```text
Valid message:
feat: add expense creation API

Result: Commit accepted
```

```text
Invalid message:
added expense API

Result: Commit rejected
```

**Important:** The hook is local to the developer's Git environment. Teams should also validate commit messages in CI when consistent enforcement across contributors is required.

---

# PART 10: AUTOMATING SEMANTIC VERSIONING

## 14. How Conventional Commits Help With Semantic Versioning

This is one of the most important reasons teams adopt Conventional Commits.

You learned Semantic Versioning in Phase 66.

Remember:

```text
MAJOR.MINOR.PATCH
```

Now consider these commit messages:

```text
fix: correct login validation
feat: add expense export
feat(api)!: change authentication response
```

A release automation tool can interpret them.

| Commit | Possible Version Impact |
|---|---|
| `fix: ...` | PATCH |
| `feat: ...` | MINOR |
| `feat(api)!: ...` | MAJOR |

### Example

Current version:

```text
1.2.0
```

New commits:

```text
fix: correct expense calculation
fix: resolve dashboard loading issue
feat: add monthly reports
```

The release should generally be:

```text
1.3.0
```

Why?

Because the new feature requires a MINOR increment, which takes precedence over PATCH increments.

Now suppose you have:

```text
feat(api)!: change response format
```

The next release should generally be:

```text
2.0.0
```

because of the breaking change.

### Important

A commit message alone does not automatically update your project's version.

You need a release automation tool or a manual release process.

---

# PART 11: SEMANTIC-RELEASE

## 15. What Is semantic-release?

`semantic-release` is a tool that automates the software release process using commit messages.

It can automate tasks such as:

- Determining the next version.
- Generating release notes.
- Updating release information.
- Creating Git tags.
- Publishing packages.
- Integrating with CI/CD.

Official documentation:

[semantic-release Documentation](https://semantic-release.gitbook.io/semantic-release/?utm_source=chatgpt.com)

### How Does It Work?

Imagine your repository contains these commits:

```text
fix: correct login validation
feat: add expense export
feat(api)!: change user response format
```

The release automation tool analyzes the commits.

Because a breaking change exists, the next release should be a MAJOR release.

If the current version is:

```text
1.5.2
```

The next version would generally be:

```text
2.0.0
```

### Typical Workflow

```text
Developer writes Conventional Commit
              |
              v
       Push to GitHub
              |
              v
       CI/CD Pipeline
              |
              v
       Analyze Commits
              |
              v
       Determine Version
              |
              v
       Generate Changelog
              |
              v
       Create Git Tag
              |
              v
       Publish Release
```

This is particularly useful for npm packages and projects with automated release pipelines.

---

# PART 12: PRACTICAL FULL-STACK EXAMPLE

## 16. Conventional Commits for an Expense Tracker

Let's apply everything you learned to a real project.

Project structure:

```text
expense-tracker/
│
├── frontend/
│   └── Next.js
│
├── backend/
│   └── Express
│
├── database/
│   └── MongoDB
│
├── tests/
│
├── docs/
│
├── package.json
│
└── README.md
```

Suppose you perform the following development tasks.

### Task 1: Add Login API

```text
feat(auth): add login API
```

### Task 2: Fix Token Validation

```text
fix(auth): handle expired JWT tokens
```

### Task 3: Add Dashboard

```text
feat(dashboard): add monthly expense summary
```

### Task 4: Improve Database Query

```text
perf(database): optimize expense aggregation query
```

### Task 5: Refactor Controller

```text
refactor(expenses): simplify expense controller
```

### Task 6: Add API Tests

```text
test(expenses): add expense creation API tests
```

### Task 7: Update README

```text
docs: update project installation instructions
```

### Task 8: Update Dependencies

```text
chore: update npm dependencies
```

### Task 9: Change API Response Incompatibly

```text
feat(api)!: replace username with fullName
```

### Final Commit History

```text
feat(auth): add login API
fix(auth): handle expired JWT tokens
feat(dashboard): add monthly expense summary
perf(database): optimize expense aggregation query
refactor(expenses): simplify expense controller
test(expenses): add expense creation API tests
docs: update project installation instructions
chore: update npm dependencies
feat(api)!: replace username with fullName
```

This history is easier to understand, review, maintain, and automate.

---

# PART 13: COMMON MISTAKES

## 17. Conventional Commit Mistakes to Avoid

### Mistake 1: Using Incorrect Types

Poor:

```text
update: add login API
```

Better:

```text
feat: add login API
```

### Mistake 2: Using Vague Descriptions

Poor:

```text
fix: resolve issue
```

Better:

```text
fix(auth): handle expired refresh tokens
```

### Mistake 3: Mixing Multiple Unrelated Changes

Poor:

```text
feat: add login and update README and fix dashboard
```

Better:

```text
feat(auth): add login functionality
docs: update README
fix(dashboard): correct chart rendering
```

### Mistake 4: Forgetting Breaking Change Indicators

Poor:

```text
feat(api): remove old authentication endpoint
```

Better:

```text
feat(api)!: remove old authentication endpoint
```

Or include a `BREAKING CHANGE:` footer.

### Mistake 5: Using `refactor` for Bug Fixes

If existing functionality is incorrect and you correct it, use:

```text
fix: correct expense calculation
```

If the functionality is already correct and you only improve the internal structure, use:

```text
refactor: simplify expense calculation
```

### Mistake 6: Assuming Every Commit Needs a Body

A small commit can simply be:

```text
fix: correct email validation
```

Add a body only when more explanation is useful.

---

# PART 14: INTERVIEW QUESTIONS

## 18. Important Interview Questions and Answers

### Q1. What are Conventional Commits?

Conventional Commits is a specification for writing structured Git commit messages using types, optional scopes, descriptions, bodies, and footers.

### Q2. What is the standard Conventional Commit format?

```text
<type>[optional scope][!]: <description>

[optional body]

[optional footer(s)]
```

### Q3. What is the purpose of `feat`?

It identifies a commit that introduces a new feature.

### Q4. What is the purpose of `fix`?

It identifies a commit that fixes a bug.

### Q5. What is a commit scope?

A scope identifies the part of the application affected by a commit.

Example:

```text
feat(auth): add login functionality
```

Here, `auth` is the scope.

### Q6. What is the difference between `fix` and `refactor`?

`fix` corrects incorrect behavior.

`refactor` restructures code without intending to change its external behavior.

### Q7. What is a breaking change?

A breaking change introduces an incompatible modification that may require existing consumers to update their code.

### Q8. How do you indicate a breaking change?

You can use:

```text
feat(api)!: change response structure
```

Or:

```text
BREAKING CHANGE: Replace username with fullName.
```

### Q9. What is Commitlint?

Commitlint is a tool that validates commit messages against configured rules.

### Q10. What is Husky?

Husky helps configure and manage Git Hooks in JavaScript projects.

### Q11. Which Git Hook is commonly used to validate commit messages?

The `commit-msg` hook.

### Q12. How do Conventional Commits help with Semantic Versioning?

Release automation tools can interpret commit types and breaking change indicators to determine whether a PATCH, MINOR, or MAJOR release is required.

### Q13. What is semantic-release?

It is a release automation tool that analyzes commits and automates versioning, release notes, tagging, and publishing.

### Q14. Is `feat` always a MINOR version increment?

Under common Conventional Commits release conventions, yes, unless the commit also introduces a breaking change, in which case it generally requires a MAJOR increment.

### Q15. Does Conventional Commits require every commit type to come from a fixed list?

No. The specification requires a type, but teams can define additional types according to their needs. `feat` and `fix` have specific conventional meanings.

---

# PART 15: KNOWLEDGE CHECK

## 19. Test Your Understanding

Try answering these questions without looking at the notes.

1. What are Conventional Commits?
2. What is the standard commit message format?
3. What is the purpose of `feat`?
4. What is the purpose of `fix`?
5. What is the difference between `fix` and `refactor`?
6. What does `docs` represent?
7. What does `chore` represent?
8. What is the purpose of `perf`?
9. What is a commit scope?
10. What is the purpose of a commit body?
11. What is a commit footer?
12. How do you indicate a breaking change?
13. What does `!` represent in a commit message?
14. What is Commitlint?
15. What is Husky?
16. Which Git Hook is used to validate commit messages?
17. How do Conventional Commits help with SemVer?
18. What is semantic-release?
19. What is the difference between `feat(api)!` and `feat(api)`?
20. Why should teams maintain consistent commit messages?

---

# 20. Final Revision Cheat Sheet

## Conventional Commit Format

```text
<type>[optional scope][!]: <description>

[optional body]

[optional footer(s)]
```

## Important Commit Types

| Type | Purpose |
|---|---|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation |
| `style` | Code formatting |
| `refactor` | Code restructuring |
| `test` | Testing |
| `chore` | Maintenance |
| `perf` | Performance |
| `ci` | CI/CD configuration |
| `build` | Build system |
| `revert` | Reverting a commit |

## Breaking Change Examples

```text
feat(api)!: change response format
```

Or:

```text
feat(api): change response format

BREAKING CHANGE: Replace username with fullName.
```

## Commitlint Commands

```bash
npm install --save-dev @commitlint/cli @commitlint/config-conventional

echo "feat: add login API" | npx commitlint
```

## Husky Commands

```bash
npm install --save-dev husky

npx husky init
```

## Versioning Relationship

| Commit | Typical SemVer Increment |
|---|---|
| `fix` | PATCH |
| `feat` | MINOR |
| Breaking change | MAJOR |

---

## Phase 67 Completed: What You Learned

You now understand:

- Conventional Commits.
- Commit message structure.
- Commit types.
- Commit scopes.
- Commit descriptions.
- Commit bodies and footers.
- Breaking change indicators.
- Professional commit message practices.
- Commitlint.
- Husky.
- Git Hooks integration.
- Semantic-release.
- Automating Semantic Versioning.

**Next Phase: Phase 68 – Code Review Best Practices**

We will cover:

- What is Code Review?
- Why code reviews are important.
- Pull Request review process.
- How to review someone else's code.
- How to write meaningful review comments.
- Approving and requesting changes.
- Code review checklists.
- Common code review mistakes.
- Professional GitHub and GitLab review workflows.