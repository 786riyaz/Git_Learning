# Phase 96: Production Git Workflow
**Level:** Advanced to Professional  
**Domain:** Git, GitHub, GitLab, CI/CD, Release Management, Production Deployment

## 1. What Is a Production Git Workflow?

A **Production Git Workflow** is a structured process that development teams follow to manage source code safely from development to production.

It defines how developers:

1. Create new features.
2. Fix bugs.
3. Create and manage branches.
4. Commit code.
5. Review changes.
6. Run automated tests.
7. Merge approved changes.
8. Create releases.
9. Deploy applications.
10. Handle production issues and rollbacks.

The main objective is to make sure that only reviewed, tested, and approved code reaches production.

### Why Is a Production Git Workflow Important?

Imagine you are working on an Expense Tracker application with:

- Next.js frontend
- Node.js and Express backend
- MongoDB database
- GitHub for source control
- GitHub Actions for CI/CD
- AWS or Render for deployment

Your team has three developers:

| Developer | Responsibility |
|---|---|
| Developer A | Expense management features |
| Developer B | Authentication |
| Developer C | Dashboard and reports |

All three developers are working on the same application.

Without a proper workflow, developers might:

- Accidentally overwrite each other's changes.
- Push incomplete code to production.
- Introduce bugs into the main branch.
- Deploy untested code.
- Lose important production changes.
- Expose sensitive information.

A production Git workflow helps prevent these problems.

---

# 2. Production Branch Architecture

A production repository usually contains a few important types of branches.

A common branching structure looks like this:

```text
main
│
├── feature/expense-filter
├── feature/user-authentication
├── feature/dashboard
│
├── release/1.4.0
│
└── hotfix/payment-error
```

Let's understand each branch.

## 2.1 Main Branch

The `main` branch represents the stable codebase.

It should contain code that is ready for production or has already been released.

Example:

```bash
git switch main
git pull origin main
```

Typical rules:

- No direct developer pushes.
- Changes must come through Pull Requests or Merge Requests.
- Required CI checks must pass.
- Reviews must be completed.
- Production releases should be traceable to specific commits or tags.

**Important:** Some teams deploy every successful merge into `main`. Other teams deploy only when a release is explicitly approved.

Both approaches are valid.

## 2.2 Feature Branch

Feature branches are used to develop new functionality.

Examples:

```text
feature/user-authentication
feature/expense-filter
feature/export-to-excel
feature/dashboard-analytics
```

Create a feature branch:

```bash
git switch main

git pull origin main

git switch -c feature/expense-filter
```

Develop and commit your changes:

```bash
git add .

git commit -m "feat(expenses): add category filter"
```

Push the branch:

```bash
git push -u origin feature/expense-filter
```

After development, create a Pull Request.

Feature branches should generally be short-lived.

Long-running branches create integration problems because they become increasingly different from `main`.

## 2.3 Release Branch

A release branch is created when a team needs a separate stabilization period before releasing a version.

Example:

```bash
git switch main

git pull origin main

git switch -c release/1.4.0
```

The release branch may contain:

- Bug fixes.
- Version updates.
- Release-specific configuration changes.
- Final testing fixes.

New features generally should not be added during release stabilization.

Example:

```text
main
  |
  |---- feature/expense-filter
  |
  |---- release/1.4.0
             |
             |---- bug fix
             |
             |---- final testing
```

Once the release is ready, it is merged or otherwise integrated according to the team's release strategy.

**When should you use release branches?**

Use them when:

- Your application has scheduled releases.
- Different versions must be maintained.
- QA requires a stabilization period.
- Multiple versions are supported simultaneously.

For continuous deployment, release branches may be unnecessary.

## 2.4 Hotfix Branch

A hotfix branch is created to fix an urgent production issue.

Example:

Your production Expense Tracker application has a critical authentication bug.

You cannot wait for the next scheduled release.

Create a hotfix branch:

```bash
git switch main

git pull origin main

git switch -c hotfix/authentication-error
```

Fix the issue:

```bash
git add .

git commit -m "fix(auth): resolve production login error"
```

Push it:

```bash
git push -u origin hotfix/authentication-error
```

Create a Pull Request, run tests, obtain the required approval, and deploy through the emergency release process.

If you maintain separate release branches, ensure the fix is also incorporated into the relevant ongoing branches.

---

# 3. Complete Feature Branch Lifecycle

Let's understand how a professional developer implements a new feature.

Suppose you receive this task:

**Task:** Add an expense category filter to the Expense Tracker application.

### Step 1: Create an Issue

Create an issue in GitHub or GitLab.

Example:

```text
Issue #123

Title:
Add expense category filter

Description:
Users should be able to filter expenses
based on their categories.

Acceptance Criteria:
1. Display available categories.
2. Allow users to select a category.
3. Display matching expenses.
4. Support clearing the filter.
5. Add automated tests.
```

The issue defines what needs to be implemented.

### Step 2: Update Your Local Main Branch

```bash
git switch main

git pull origin main
```

Why?

Because you should start your feature from the latest stable code.

### Step 3: Create a Feature Branch

```bash
git switch -c feature/123-expense-category-filter
```

Including the issue number makes the branch easier to trace.

### Step 4: Implement the Feature

For example:

```text
src/
  components/
    ExpenseFilter.tsx

  app/
    expenses/
      page.tsx

  services/
    expenseService.ts
```

Implement the feature and write tests.

### Step 5: Review Your Changes Locally

Check modified files:

```bash
git status
```

Inspect the changes:

```bash
git diff
```

Check staged changes:

```bash
git diff --cached
```

Check the commit history:

```bash
git log --oneline -5
```

### Step 6: Commit Your Changes

```bash
git add .

git commit -m "feat(expenses): add category filter"
```

### Step 7: Push Your Branch

```bash
git push -u origin feature/123-expense-category-filter
```

### Step 8: Create a Pull Request

Create a PR from:

```text
feature/123-expense-category-filter
                 |
                 v
                main
```

### Step 9: Automated CI Checks

The CI pipeline should execute relevant checks:

```text
Pull Request
     |
     v
Install Dependencies
     |
     v
Lint
     |
     v
Type Checking
     |
     v
Unit Tests
     |
     v
Integration Tests
     |
     v
Build
     |
     v
All Checks Passed?
     |
     v
Ready for Review
```

If any required check fails, the PR should not be merged.

### Step 10: Code Review

Another developer reviews the implementation.

They might check:

- Is the code readable?
- Is the implementation correct?
- Are edge cases handled?
- Are tests sufficient?
- Are there security issues?
- Is the implementation unnecessarily complicated?

The reviewer can approve the PR or request changes.

### Step 11: Merge the Pull Request

After approval and successful checks, merge the PR.

For example, using GitHub's interface.

Or through GitHub CLI:

```bash
gh pr merge 123 --squash
```

### Step 12: Delete the Feature Branch

After merging:

```bash
git branch -d feature/123-expense-category-filter
```

Delete the remote branch:

```bash
git push origin --delete feature/123-expense-category-filter
```

The branch is no longer needed because the feature has been integrated.

---

# 4. Production Commit Standards

Professional teams follow commit conventions to keep Git history understandable.

A good commit should:

- Describe one logical change.
- Be understandable without opening the source code.
- Avoid unrelated modifications.
- Follow the team's commit message convention.

## 4.1 Conventional Commits

A popular convention is Conventional Commits.

General syntax:

```text
<type>(<scope>): <description>
```

Example:

```bash
git commit -m "feat(auth): add Google authentication"
```

Common types:

| Type | Meaning | Example |
|---|---|---|
| feat | New feature | `feat(expenses): add filtering` |
| fix | Bug fix | `fix(auth): resolve login issue` |
| docs | Documentation | `docs(readme): update setup guide` |
| style | Formatting changes | `style(ui): format components` |
| refactor | Code restructuring | `refactor(api): simplify controllers` |
| test | Test-related changes | `test(auth): add login tests` |
| perf | Performance improvement | `perf(api): optimize expense query` |
| build | Build system changes | `build: update dependencies` |
| ci | CI/CD changes | `ci: add deployment workflow` |
| chore | Maintenance | `chore: update project scripts` |

### Breaking Changes

When a commit introduces a breaking API or behavior change, Conventional Commits supports the `!` marker.

Example:

```text
feat(api)!: replace old expense response format
```

You can also describe it using a footer:

```text
BREAKING CHANGE: The expense API response structure has changed.
```

Breaking changes generally indicate a major version increment under Semantic Versioning.

## 4.2 Atomic Commits

An atomic commit represents one logical unit of work.

Bad example:

```text
update everything
```

This commit includes:

- Login changes.
- Dashboard changes.
- Database changes.
- CSS changes.
- README changes.

Better approach:

```text
feat(auth): add login validation

feat(dashboard): add monthly summary

fix(expenses): correct total calculation

docs(readme): update installation instructions
```

Why are atomic commits useful?

1. Easier code reviews.
2. Easier debugging.
3. Easier cherry-picking.
4. Easier reverting.
5. More understandable Git history.

---

# 5. Branch Protection and Repository Rules

A production repository should not allow developers to push arbitrary changes directly to `main`.

This is where branch protection comes in.

Branch protection allows repository administrators to enforce rules.

For example:

```text
Branch: main

Rules:
1. Require Pull Requests.
2. Require 1 or 2 approvals.
3. Require CI checks to pass.
4. Require resolved review conversations.
5. Restrict force pushes.
6. Restrict branch deletion.
7. Require up-to-date branches, if appropriate.
```

### Why Restrict Direct Pushes?

Imagine a developer executes:

```bash
git push origin main
```

If direct pushes are prohibited, the remote repository rejects the operation.

The developer must instead:

1. Create a feature branch.
2. Implement changes.
3. Push the feature branch.
4. Create a PR.
5. Pass checks.
6. Obtain approval.
7. Merge.

This creates an auditable process.

### GitHub

GitHub provides:

- Branch protection rules.
- Repository rulesets.
- Required status checks.
- Required reviews.
- CODEOWNERS support.

### GitLab

GitLab provides:

- Protected branches.
- Merge request approval rules.
- Pipeline requirements.
- Code owner approval options, depending on configuration and plan.

**Important:** Branch protection is a server-side repository setting. A local Git command cannot enforce it by itself.

---

# 6. Professional Pull Request Standards

A Pull Request should clearly explain what is changing and why.

A good PR description contains:

```markdown
## Summary

Added category-based expense filtering.

## Changes

- Added ExpenseFilter component.
- Updated expense API filtering.
- Added category selection.
- Added clear-filter functionality.

## Testing

- Unit tests passed.
- Integration tests passed.
- Build completed successfully.

## Related Issue

Closes #123

## Screenshots

Attach relevant UI screenshots.
```

### PR Review Checklist

Before approving a PR, review:

| Category | Questions |
|---|---|
| Functionality | Does the feature work correctly? |
| Code Quality | Is the code readable and maintainable? |
| Security | Are authentication and authorization handled correctly? |
| Performance | Does the change introduce unnecessary queries? |
| Testing | Are important cases covered? |
| Compatibility | Does the change break existing functionality? |
| Documentation | Does documentation need updating? |

## 6.1 CODEOWNERS

CODEOWNERS is a repository file used to identify people or teams responsible for reviewing particular files.

Example:

Create:

```text
.github/CODEOWNERS
```

Add:

```text
# Default code owners
* @backend-team

# Frontend
/frontend/ @frontend-team

# Backend
/backend/ @backend-team

# Database migrations
/database/migrations/ @database-team

# CI/CD
.github/workflows/ @devops-team
```

When files in these paths change, GitHub can automatically request reviews from the relevant owners.

**Important:** CODEOWNERS identifies reviewers. To make their approval mandatory, configure the relevant branch protection or repository ruleset requirements.

---

# 7. Choosing the Right Merge Strategy

There are three commonly used merge approaches.

## 7.1 Merge Commit

Command:

```bash
git merge --no-ff feature/expense-filter
```

This preserves the feature branch's individual commits and creates a merge commit.

Example:

```text
main
  |
  A
  |
  B
  |\
  | C
  | |
  | D
  |/
  E
```

Advantages:

- Preserves branch history.
- Clearly records when a feature was merged.
- Retains individual commits.

Disadvantages:

- Can create a more complex history.

Use it when preserving the complete feature branch history is important.

## 7.2 Squash Merge

A squash merge combines all commits from a feature branch into one commit on the target branch.

Example:

Feature branch commits:

```text
Add filter component
Fix filter bug
Update filter styling
Fix tests
```

After squash:

```text
feat(expenses): add category filter
```

Advantages:

- Clean main branch history.
- Easy to understand.
- Easier to revert an entire feature in one commit.

Disadvantages:

- Individual feature branch commits are not preserved as separate commits on the target branch.

Useful for teams that prefer a clean, linear history.

## 7.3 Rebase and Fast-Forward

Rebase moves feature commits onto the latest target branch history.

Example:

```bash
git switch feature/expense-filter

git fetch origin

git rebase origin/main
```

After resolving conflicts, if any:

```bash
git push --force-with-lease
```

This updates the remote feature branch after rewriting its history.

Then the branch can be integrated using a fast-forward merge when the repository and team policy permit it.

**Important:** Rebase rewrites commit identities. Avoid rebasing shared branches without coordinating with other developers.

### Comparison

| Strategy | History | Best For |
|---|---|---|
| Merge commit | Preserves branch history | Teams wanting complete merge history |
| Squash merge | One commit per PR | Clean main history |
| Rebase | Linear history | Teams preferring linear commits |

There is no universally best strategy. Choose one policy and apply it consistently.

---

# 8. Production Release Management

A release represents a specific version of your application.

For example:

```text
Expense Tracker v1.0.0
Expense Tracker v1.1.0
Expense Tracker v1.2.0
Expense Tracker v2.0.0
```

Professional teams commonly use Semantic Versioning.

## 8.1 Semantic Versioning

Format:

```text
MAJOR.MINOR.PATCH
```

Example:

```text
2.4.3
```

| Component | Meaning |
|---|---|
| 2 | Major version |
| 4 | Minor version |
| 3 | Patch version |

### Major Version

Increment when you introduce incompatible changes.

Example:

```text
1.5.0 → 2.0.0
```

### Minor Version

Increment when you add backward-compatible functionality.

Example:

```text
1.5.0 → 1.6.0
```

### Patch Version

Increment when you introduce backward-compatible bug fixes.

Example:

```text
1.5.0 → 1.5.1
```

## 8.2 Git Tags

Tags identify specific commits.

For a production release, annotated tags are generally preferred.

Example:

```bash
git tag -a v1.4.0 -m "Release v1.4.0"
```

Push the tag:

```bash
git push origin v1.4.0
```

View tags:

```bash
git tag
```

Inspect a tag:

```bash
git show v1.4.0
```

Why are tags important?

Because they provide a stable reference to a particular release commit.

For example:

```text
v1.0.0 → commit A
v1.1.0 → commit B
v1.2.0 → commit C
v1.3.0 → commit D
```

You can identify exactly which commit was used for each release.

**Production convention:** Treat published release tags as immutable. If a release needs correction, create a new version rather than moving an existing tag.

## 8.3 Tag vs GitHub/GitLab Release

These are related but different concepts.

| Git Tag | GitHub/GitLab Release |
|---|---|
| Identifies a Git commit | Provides release information |
| Exists in Git history | Provides release notes and metadata |
| Can be created locally | Usually managed through hosting platform |
| Can be pushed to remote | Can include binaries and downloadable assets |

Example:

```text
Git tag:
v1.4.0

GitHub Release:
Expense Tracker v1.4.0

Release Notes:
- Added expense filters.
- Improved dashboard performance.
- Fixed authentication issues.
```

A Git tag can exist without a formal GitHub or GitLab release.

---

# 9. Release Branch vs Trunk-Based Development

Two common production approaches are worth understanding.

## Approach A: Release Branch Workflow

Example:

```text
main
 |
 |---- feature A
 |
 |---- feature B
 |
 v
release/1.4.0
 |
 |---- QA testing
 |
 |---- Bug fixes
 |
 v
Production Release
```

This approach is useful when:

- Releases happen on a fixed schedule.
- QA needs a separate stabilization period.
- Multiple product versions are supported.
- Release management is complex.

## Approach B: Trunk-Based Development

In trunk-based development, developers integrate small changes into the main branch frequently.

Example:

```text
main
 |
 |---- small feature branch
 |          |
 |          v
 |       Pull Request
 |          |
 |          v
 |        Merge
 |
 |---- small bug fix branch
 |          |
 |          v
 |       Pull Request
 |          |
 |          v
 |        Merge
```

Features that are not ready for users can be hidden behind feature flags.

Advantages:

- Less branch divergence.
- Faster integration.
- Easier continuous delivery.
- Smaller changes are easier to review.

### Which One Should You Use?

| Situation | Recommended Approach |
|---|---|
| Small team with frequent deployments | Trunk-based |
| SaaS application | Trunk-based |
| Scheduled enterprise releases | Release branches |
| Multiple maintained versions | Release branches |
| Continuous deployment | Usually trunk-based |

---

# 10. Production Hotfix Workflow

A hotfix is an urgent fix for a production problem.

Let's understand a realistic scenario.

Your Expense Tracker production application has a critical bug:

**Problem:** Users cannot log in after a recent deployment.

Your normal development branch contains several unfinished features.

You should not deploy all unfinished features just to fix the login issue.

Instead, use a hotfix workflow.

### Step 1: Identify the Production Version

Suppose the current production version is:

```text
v1.4.0
```

### Step 2: Create a Hotfix Branch

If production is represented by `main` and the latest production release is at its tip:

```bash
git switch main

git pull origin main

git switch -c hotfix/login-error
```

If production is represented by an older release tag or maintained release branch, create the hotfix from the exact deployed commit instead.

For example:

```bash
git switch -c hotfix/login-error v1.4.0
```

### Step 3: Fix the Issue

```bash
git add .

git commit -m "fix(auth): resolve production login error"
```

### Step 4: Push the Branch

```bash
git push -u origin hotfix/login-error
```

### Step 5: Create a Pull Request

The target branch depends on your branching strategy.

Run:

- Relevant automated tests.
- Security checks.
- Build checks.
- Required reviews.

Emergency procedures may allow expedited review, but should still preserve auditability and minimum safety checks.

### Step 6: Deploy the Fix

After approval and successful CI, deploy the hotfix.

### Step 7: Create a New Release

For example:

```text
v1.4.0 → v1.4.1
```

Create an annotated tag on the exact release commit:

```bash
git tag -a v1.4.1 -m "Hotfix release v1.4.1"

git push origin v1.4.1
```

### Step 8: Integrate the Fix Into Ongoing Development

If you have a separate development or release branch, make sure it also receives the hotfix.

You can merge the hotfix branch or cherry-pick the relevant commit when appropriate:

```bash
git switch main

git cherry-pick <hotfix-commit>
```

Do not blindly cherry-pick if the fix is already present. Check the history and branch relationships first.

**Important:** The exact hotfix integration process depends on whether your team uses trunk-based development, release branches, or multiple supported production versions.

---

# 11. Production Deployment Workflow

Git manages source code, while CI/CD systems build, test, and deploy applications.

A professional production pipeline should connect these processes.

Consider this architecture:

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
CI Pipeline
    |
    v
Merge to Main
    |
    v
Build Application
    |
    v
Create Immutable Artifact
    |
    v
Deploy to Staging
    |
    v
Smoke Tests
    |
    v
Production Approval
    |
    v
Deploy to Production
    |
    v
Health Monitoring
```

## 11.1 Build Once, Deploy Many

This is an important production principle.

Suppose your Node.js application produces a Docker image:

```text
expense-tracker:1.4.0
```

The image should be built once and promoted across environments.

```text
                  Build
                    |
                    v
       expense-tracker:1.4.0
                    |
           +--------+--------+
           |                 |
           v                 v
        Staging           Production
```

Do not independently rebuild different versions for staging and production if you want to guarantee that production receives exactly what was tested.

An immutable artifact can be identified by:

- A versioned tag.
- A Git commit SHA.
- A container image digest.

A container image digest is particularly useful because tags can be moved, whereas a digest identifies the exact image content.

## 11.2 Environment Separation

Production applications usually have multiple environments.

| Environment | Purpose |
|---|---|
| Development | Local development |
| Testing | Automated testing |
| Staging | Production-like validation |
| Production | Real users |

Each environment should have its own configuration and credentials.

Example:

```text
Development:
http://localhost:3000

Staging:
https://staging.example.com

Production:
https://example.com
```

Do not commit real production environment variables into Git.

---

# 12. Database Migration Safety

Git workflows also need to account for database changes.

Suppose you want to rename this MongoDB field:

```json
{
  "userName": "John"
}
```

To:

```json
{
  "fullName": "John"
}
```

If you immediately remove `userName`, older application versions may stop working during a rolling deployment.

A safer approach is the **expand-and-contract migration strategy**.

### Step 1: Expand

Add support for the new field without immediately removing the old field.

```json
{
  "userName": "John",
  "fullName": "John"
}
```

Update the application to support both fields.

### Step 2: Migrate Data

Backfill existing records so the new field is populated.

### Step 3: Switch Application Usage

Update the application to read and write the new field.

Monitor whether older code still depends on the old field.

### Step 4: Contract

Once all deployed application versions and consumers no longer depend on the old field, remove it.

```json
{
  "fullName": "John"
}
```

### Why Is This Important?

Consider a rolling deployment:

```text
Old Application Version
          |
          v
       Database
          ^
          |
New Application Version
```

During deployment, both versions may temporarily interact with the same database.

Therefore, database changes should remain compatible with both versions during the transition.

**Important:** MongoDB schema changes and migrations also need planning. MongoDB's flexible schema does not automatically make breaking data changes safe.

---

# 13. Production Rollback Strategy

Sometimes a deployment introduces a critical issue.

Example:

```text
Version 1.4.0 → Working
Version 1.4.1 → Bug introduced
```

You may need to return to the previous working version.

There are two important concepts:

1. Git history rollback.
2. Application deployment rollback.

They are related, but not identical.

## 13.1 Application Rollback

If you use Docker, redeploy the previous known-good image.

Example:

```text
Current:
expense-tracker:1.4.1

Previous:
expense-tracker:1.4.0
```

Rollback by deploying:

```text
expense-tracker:1.4.0
```

In a mature pipeline, use the exact previously validated image digest.

This is generally faster and safer than rebuilding old source code during an incident.

## 13.2 Git Revert

Suppose a bad commit has already been merged into `main`.

You can create a new commit that reverses its changes.

```bash
git revert <commit-hash>
```

Then push the new commit through your normal PR process.

Example:

```text
A → B → C → D
        |
        |
        v
     Bad Change

After Revert:

A → B → C → D → E
                  |
                  v
             Reverses D
```

The original history remains intact.

## 13.3 Git Reset

`git reset` moves a branch reference and may also change the index and working tree.

Example:

```bash
git reset --hard HEAD~1
```

This can remove the latest local commit and discard associated uncommitted changes.

Use it carefully.

**Never use reset to rewrite shared production history as an ordinary rollback procedure.**

For shared branches, `git revert` is generally the safer approach.

### Git Rollback vs Deployment Rollback

| Operation | What It Changes |
|---|---|
| `git revert` | Creates a commit reversing earlier changes |
| `git reset` | Moves a local branch reference and may alter files |
| Deployment rollback | Changes the running application version |
| Database rollback | Attempts to reverse database changes |

A Git revert does not automatically redeploy the application or reverse a database migration.

You must plan each operation separately.

---

# 14. Production Git Security

Production repositories require strong security controls.

## 14.1 Never Commit Secrets

Never commit:

```text
.env
.env.production
database passwords
API keys
private SSH keys
access tokens
```

Add sensitive files to `.gitignore`.

Example:

```gitignore
.env
.env.*
!.env.example

node_modules/
.next/
dist/
coverage/
```

Create a safe example file:

```text
.env.example
```

Example contents:

```env
PORT=5000
MONGODB_URI=
JWT_SECRET=
OPENAI_API_KEY=
```

The example file documents the required variables without exposing their actual values.

**Important:** `.gitignore` does not remove files that Git already tracks. If a secret was committed, remove it from tracking and rotate the exposed credential. History rewriting may also be necessary, but rotating the secret is the first priority.

## 14.2 Use Secret Management

Store deployment credentials in:

- GitHub Actions Secrets.
- GitLab CI/CD Variables.
- AWS Secrets Manager.
- AWS Systems Manager Parameter Store.
- Other approved secret-management services.

Use least-privilege permissions.

## 14.3 Signed Commits and Tags

Git supports cryptographic signing of commits and tags.

For example:

```bash
git tag -s v1.4.0 -m "Release v1.4.0"
```

Verify:

```bash
git tag -v v1.4.0
```

Signing helps establish authenticity and integrity when signing keys and verification policies are properly managed.

## 14.4 Avoid Force Pushing to Production Branches

Never casually run:

```bash
git push --force origin main
```

Force pushing rewrites remote branch history.

It can remove commits that other developers depend on.

For shared feature branches, when history rewriting is necessary and coordinated, prefer:

```bash
git push --force-with-lease
```

This is safer than plain force because it checks whether the remote branch has changed unexpectedly.

However, it is not a substitute for coordination or repository protection.

---

# 15. Handling Production Incidents

A production incident is an event that negatively affects a live application.

Example:

Your Expense Tracker application suddenly starts returning:

```text
HTTP 500 Internal Server Error
```

A professional incident workflow should be followed.

### Step 1: Identify the Problem

Check:

- Application logs.
- Server logs.
- Database connectivity.
- Recent deployments.
- Monitoring alerts.

### Step 2: Identify the Last Deployment

Find the currently deployed version:

```text
v1.4.1
```

Compare it with the previous working version:

```text
v1.4.0
```

### Step 3: Identify the Responsible Commit

```bash
git log --oneline --decorate -10
```

Inspect the suspected commit:

```bash
git show <commit-hash>
```

### Step 4: Decide Between Rollback and Hotfix

If the issue is critical and the previous release is known to work, rolling back may be the fastest mitigation.

If rollback is unsafe or the issue requires a targeted correction, prepare a hotfix.

### Step 5: Execute the Fix

Follow your emergency deployment procedure.

Preserve:

- Review records where possible.
- CI results.
- Deployment logs.
- Commit references.
- Incident notes.

### Step 6: Verify Production

Check:

- Application health.
- API responses.
- Database connectivity.
- Authentication.
- Error rates.
- User-facing functionality.

### Step 7: Document the Incident

Prepare a short incident report:

```text
Incident:
Production login failure

Affected Version:
v1.4.1

Root Cause:
Incorrect token validation logic

Resolution:
Deployed hotfix v1.4.2

Prevention:
Added authentication regression tests
```

The objective is not only to fix the problem but also to prevent its recurrence.

---

# 16. Production Repository Hygiene

A professional repository should remain organized and maintainable.

Recommended structure:

```text
expense-tracker/
│
├── frontend/
│
├── backend/
│
├── database/
│   └── migrations/
│
├── tests/
│
├── docs/
│
├── .github/
│   ├── workflows/
│   ├── ISSUE_TEMPLATE/
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── CODEOWNERS
│
├── .gitignore
├── .env.example
├── README.md
├── CONTRIBUTING.md
├── CHANGELOG.md
└── package.json
```

### Important Repository Files

| File | Purpose |
|---|---|
| `.gitignore` | Excludes unwanted files |
| `.env.example` | Documents required environment variables |
| `README.md` | Explains the project |
| `CONTRIBUTING.md` | Explains contribution guidelines |
| `CHANGELOG.md` | Records important changes |
| `CODEOWNERS` | Defines code ownership |
| `PULL_REQUEST_TEMPLATE.md` | Standardizes PR descriptions |

### Branch Cleanup

After merging a feature:

```bash
git branch -d feature/expense-filter
```

Delete the remote branch:

```bash
git push origin --delete feature/expense-filter
```

List local branches:

```bash
git branch
```

List remote-tracking branches:

```bash
git branch -r
```

Prune deleted remote-tracking references:

```bash
git fetch --prune
```

Regular cleanup reduces repository clutter.

---

# 17. Complete Professional Git Workflow: Practical Example

Now let's combine everything into one realistic workflow.

### Project

Expense Tracker

### Technology Stack

| Component | Technology |
|---|---|
| Frontend | Next.js |
| Backend | Node.js + Express |
| Database | MongoDB |
| Version Control | Git |
| Repository | GitHub |
| CI/CD | GitHub Actions |
| Containerization | Docker |
| Hosting | AWS / Render |

### Scenario

You need to add an Excel export feature.

## Step 1: Start From Main

```bash
git switch main

git pull origin main
```

## Step 2: Create Feature Branch

```bash
git switch -c feature/145-export-expenses
```

## Step 3: Develop the Feature

Implement:

```text
frontend/
  components/
    ExportButton.tsx

backend/
  controllers/
    expenseController.js

backend/
  services/
    exportService.js
```

## Step 4: Run Local Checks

```bash
npm install

npm run lint

npm test

npm run build
```

For a monorepo, run the relevant commands in the appropriate workspace or package.

## Step 5: Review Changes

```bash
git status

git diff

git diff --check
```

## Step 6: Commit

```bash
git add .

git commit -m "feat(expenses): add Excel export"
```

## Step 7: Push

```bash
git push -u origin feature/145-export-expenses
```

## Step 8: Open Pull Request

```text
feature/145-export-expenses
              |
              v
             main
```

PR description:

```markdown
## Summary

Added Excel export functionality.

## Changes

- Added export button.
- Added backend export endpoint.
- Added Excel generation service.
- Added automated tests.

## Testing

- Lint passed.
- Unit tests passed.
- Build passed.

## Related Issue

Closes #145
```

## Step 9: CI Pipeline

The pipeline validates the code.

```text
Pull Request
     |
     v
Install Dependencies
     |
     v
Lint
     |
     v
Type Checking
     |
     v
Unit Tests
     |
     v
Integration Tests
     |
     v
Build Frontend
     |
     v
Build Backend
     |
     v
All Checks Passed
```

## Step 10: Code Review

The reviewer checks:

- Export functionality.
- API authorization.
- Excel file generation.
- Error handling.
- Test coverage.
- Performance.

After approval, the PR is merged.

## Step 11: Build Production Artifact

The CI/CD pipeline creates an immutable artifact.

For example:

```text
expense-tracker-frontend:1.5.0
expense-tracker-backend:1.5.0
```

In a real pipeline, these should be associated with the exact source commit and preferably deployed using immutable image digests.

## Step 12: Deploy to Staging

Deploy the artifacts to staging.

Perform:

- Smoke tests.
- API testing.
- Authentication testing.
- Excel export testing.
- Database compatibility testing.

## Step 13: Create Release

After release validation, create a release tag pointing to the approved release commit:

```bash
git tag -a v1.5.0 -m "Release v1.5.0"

git push origin v1.5.0
```

The release pipeline can use that tag to identify the release.

## Step 14: Deploy to Production

Promote the same validated artifacts to production.

Use required approvals and deployment protections.

## Step 15: Monitor Production

Monitor:

- HTTP errors.
- API response times.
- Database performance.
- Application logs.
- CPU and memory usage.
- User-facing functionality.

## Step 16: Rollback If Necessary

If the release causes a critical issue, redeploy the previous known-good artifact.

For example:

```text
Current:
v1.5.0

Previous:
v1.4.1
```

After stabilizing production, investigate the cause and prepare a fix.

### Complete Workflow Diagram

```text
             ISSUE #145
                 |
                 v
          FEATURE BRANCH
                 |
                 v
           CODE CHANGES
                 |
                 v
              COMMIT
                 |
                 v
               PUSH
                 |
                 v
           PULL REQUEST
                 |
                 v
            CI PIPELINE
                 |
                 v
            CODE REVIEW
                 |
                 v
           APPROVED PR
                 |
                 v
           MERGE TO MAIN
                 |
                 v
          BUILD ARTIFACT
                 |
                 v
           STAGING DEPLOY
                 |
                 v
            SMOKE TESTS
                 |
                 v
          RELEASE APPROVAL
                 |
                 v
            RELEASE TAG
                 |
                 v
          PRODUCTION DEPLOY
                 |
                 v
             MONITORING
                 |
                 v
          SUCCESS / ROLLBACK
```

---

# 18. Common Production Git Workflow Mistakes

| Mistake | Problem | Correct Approach |
|---|---|---|
| Direct push to main | Bypasses review | Use protected branches |
| Large feature branches | Creates merge conflicts | Keep branches short-lived |
| Poor commit messages | Difficult history analysis | Follow commit conventions |
| No automated tests | Bugs reach production | Require CI checks |
| Committing `.env` | Exposes secrets | Use secret management |
| Force pushing shared branches | Rewrites shared history | Coordinate and use safer policies |
| No release tags | Difficult version tracking | Use annotated release tags |
| No rollback plan | Longer production outages | Keep previous artifacts available |
| Rebuilding different artifacts | Environment inconsistencies | Build once and promote |
| Breaking database migrations | Old application versions fail | Use expand-and-contract |
| No PR review | Bugs and security issues go unnoticed | Require appropriate reviews |
| Keeping old branches forever | Repository clutter | Delete merged branches |
| Deploying untested code | Production instability | Validate in staging |
| Moving an existing release tag | Breaks release traceability | Create a new version |

---

# 19. Production Git Interview Questions

### Q1. What is a production Git workflow?

A structured process for developing, reviewing, testing, releasing, and deploying source code safely.

### Q2. Why should developers avoid direct pushes to main?

Because direct pushes bypass the review and validation process. Protected branches help ensure that only approved changes reach the main branch.

### Q3. What is the difference between a feature branch and a hotfix branch?

A feature branch develops new functionality. A hotfix branch addresses an urgent issue affecting production.

### Q4. What is a release branch?

A branch used to stabilize a specific version before release, often when a team has scheduled releases or maintains multiple versions.

### Q5. What is a production tag?

A Git tag identifying the exact commit associated with a production release.

### Q6. Why are annotated tags preferred for releases?

They contain metadata such as the tagger, date, message, and optional cryptographic signature.

### Q7. What is the difference between Git revert and deployment rollback?

`git revert` creates a new commit reversing source changes. Deployment rollback restores a previously deployed application artifact.

### Q8. What is CODEOWNERS?

A file that defines code ownership and helps automatically request reviews from the responsible people or teams.

### Q9. What is an immutable artifact?

A built artifact whose contents are not modified after creation. The same artifact can be promoted across staging and production.

### Q10. Why is build-once-deploy-many important?

It ensures the artifact tested in staging is the same artifact deployed to production.

### Q11. What is expand-and-contract migration?

A database migration approach that introduces backward-compatible changes first and removes old structures only after consumers have migrated.

### Q12. What is trunk-based development?

A development approach where developers integrate small changes into a shared main branch frequently.

### Q13. When would you use a release branch?

When a team needs to stabilize a release independently, support multiple versions, or follow scheduled release cycles.

### Q14. Why should release tags be treated as immutable?

Moving a published tag can break traceability and cause different systems to associate the same version with different commits.

### Q15. Why is `git push --force-with-lease` safer than `git push --force`?

It checks whether the remote branch still matches the expected state before updating it, reducing the risk of overwriting someone else's changes.

---

# 20. Practical Assignments

Complete these assignments to strengthen your understanding.

### Assignment 1: Feature Branch Workflow

1. Create a repository.
2. Create a `main` branch.
3. Create `feature/user-profile`.
4. Add a profile feature.
5. Commit your changes.
6. Push the branch.
7. Create a Pull Request.
8. Merge it.
9. Delete the feature branch.

### Assignment 2: Conventional Commits

Create at least five commits using:

```text
feat:
fix:
docs:
refactor:
test:
```

### Assignment 3: Release Management

1. Create a Git tag `v1.0.0`.
2. Push it to GitHub.
3. Create a GitHub Release.
4. Add release notes.
5. Create a new patch release `v1.0.1`.

### Assignment 4: Hotfix Workflow

1. Create a production release tag.
2. Introduce a simulated bug in a later development commit.
3. Create a hotfix branch from the production version.
4. Fix the bug.
5. Test the changes.
6. Create a hotfix release.
7. Integrate the fix into ongoing development.

### Assignment 5: Repository Protection

Configure a test repository with:

- Protected `main` branch.
- Required PR reviews.
- Required CI checks.
- Force-push restrictions.
- CODEOWNERS.

### Assignment 6: Production Rollback

1. Create two application versions.
2. Tag each version.
3. Simulate a bad release.
4. Redeploy the previous version.
5. Revert the problematic Git commit.
6. Verify that the source and deployed application are consistent.

### Assignment 7: Complete Production Workflow

Use your Expense Tracker project.

Implement:

```text
Issue
  ↓
Feature Branch
  ↓
Conventional Commits
  ↓
Pull Request
  ↓
Automated CI
  ↓
Code Review
  ↓
Merge
  ↓
Build Artifact
  ↓
Staging
  ↓
Release Tag
  ↓
Production
  ↓
Monitoring
```

---

# 21. Final Revision Sheet

| Topic | Key Concept |
|---|---|
| Production Git Workflow | Structured development-to-production process |
| Main Branch | Stable integration branch |
| Feature Branch | New feature development |
| Release Branch | Release stabilization |
| Hotfix Branch | Urgent production fix |
| Conventional Commits | Standardized commit messages |
| Atomic Commit | One logical change per commit |
| Branch Protection | Prevents unsafe direct changes |
| Pull Request | Review and integration mechanism |
| CODEOWNERS | Defines code ownership |
| Merge Commit | Preserves branch history |
| Squash Merge | Combines changes into one commit |
| Rebase | Rewrites commits onto a new base |
| Semantic Versioning | MAJOR.MINOR.PATCH |
| Git Tag | Identifies a specific commit |
| GitHub Release | Release metadata and distribution |
| Trunk-Based Development | Frequent integration into main |
| Build Once, Deploy Many | Promote the same artifact |
| Expand-and-Contract | Safe database migration strategy |
| Git Revert | Safely reverses shared history |
| Deployment Rollback | Restores a previous application version |
| Git Security | Protects code, credentials, and history |
| Incident Management | Structured production issue resolution |

## Phase 96 Completion

You have covered the professional Git workflow, including:

- Production branch architecture.
- Feature development lifecycle.
- Commit standards.
- Branch protection.
- Pull Request reviews.
- Merge strategies.
- Release management.
- Semantic versioning and tags.
- Hotfix workflows.
- Production deployments.
- Database migration safety.
- Rollbacks.
- Repository security.
- Production incident handling.
- Complete end-to-end workflow.

**Phase 96: Production Git Workflow — Completed.**

**Next: Phase 97 – Git Troubleshooting**

In the next phase, we will cover real-world Git errors, repository problems, authentication failures, merge conflicts, corrupted repositories, lost commits, detached HEAD recovery, and advanced debugging techniques.