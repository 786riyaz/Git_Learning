# Phase 30: GitHub Pull Requests – Complete Guide

## 1. What Is a Pull Request?

A **Pull Request (PR)** is a GitHub feature that allows developers to propose changes from one branch into another branch.

It gives other developers an opportunity to review, discuss, test, and approve code changes before merging them.

### Example

Suppose your project has two branches:

```text
main
feature/login
```

You have implemented login functionality in `feature/login`.

Now you want to integrate those changes into `main`.

You create a Pull Request:

```text
feature/login → main
```

The Pull Request allows other developers to inspect your changes before they become part of the main branch.

### Visual Representation

```text
             GitHub Repository
                    |
             +------+------+
             |             |
            main       feature/login
             |             |
             |        Login Development
             |             |
             |        Commit Changes
             |             |
             |        Push Branch
             |             |
             |             |
             +------<------+
                    |
              Pull Request
                    |
                Code Review
                    |
                Approval
                    |
                  Merge
                    |
                    v
                   main
```

**Important:** A Pull Request is a proposal to integrate changes. Creating a Pull Request does not automatically merge the branches.

---

# 2. Why Are Pull Requests Used?

Pull Requests are important in professional software development because they provide a controlled process for integrating code.

### Benefits

| Benefit | Explanation |
|---|---|
| Code Review | Other developers can inspect your changes |
| Bug Detection | Problems can be identified before merging |
| Collaboration | Team members can discuss implementations |
| Quality Control | Changes can be checked against coding standards |
| Automated Testing | CI/CD workflows can run automatically |
| Documentation | Discussions and decisions are recorded |
| Accountability | Changes are associated with contributors |

### Real-World Example

Imagine your team is developing an Expense Tracker.

A backend developer implements an expense API.

Instead of directly pushing changes into `main`, they create a Pull Request.

Another developer reviews:

- API structure.
- Input validation.
- Error handling.
- Database queries.
- Security.
- Test coverage.

After approval, the changes are merged into `main`.

This reduces the possibility of introducing bugs into the main development branch.

---

# 3. Pull Request vs Merge

These two terms are related but not identical.

| Feature | Pull Request | Merge |
|---|---|---|
| Meaning | Proposal to integrate changes | Actual integration of changes |
| Purpose | Review and discuss changes | Combine branch histories |
| GitHub feature | Yes | Git operation and GitHub action |
| Code review | Supports it | Not inherently required by Git |
| Approval | Can be required by repository rules | Not required by Git itself |
| Result | May eventually lead to a merge | Integrates changes |

### Example

You create:

```text
feature/login → main
```

This creates a Pull Request.

After reviewing the changes, someone clicks **Merge pull request**.

Now the changes are integrated into `main`.

### Remember

**Pull Request = Request to merge changes.**

**Merge = Integration of changes.**

---

# 4. Understanding Base and Compare Branches

When creating a Pull Request, GitHub asks you to select:

1. Base
2. Compare (Head)

Understanding these is essential.

### Base Branch

The base branch is the branch that should receive the proposed changes.

### Compare Branch

The compare branch is the branch containing the changes you want to propose.

### Example

Suppose you have:

```text
main
feature/login
```

You want to merge the login functionality into main.

Your Pull Request configuration is:

```text
Base:     main
Compare:  feature/login
```

Visual representation:

```text
feature/login
      |
      | Proposed Changes
      |
      v
    main
```

### Another Example: Bug Fix

Suppose you are fixing a bug in the development branch.

```text
Base:     development
Compare:  bugfix/calculation
```

The Pull Request proposes changes from `bugfix/calculation` into `development`.

### Important

Base and compare are not always `main` and `feature`.

They depend on your team's branching strategy.

---

# 5. Creating Your First Pull Request

Let's understand the complete process.

Suppose you have a repository:

```text
expense-tracker
```

You want to add a login feature.

### Step 1: Clone the Repository

```bash
git clone https://github.com/username/expense-tracker.git
```

Navigate into it:

```bash
cd expense-tracker
```

### Step 2: Create a Feature Branch

```bash
git switch -c feature/login
```

### Step 3: Implement the Feature

Create:

```text
login.js
```

Add:

```javascript
function login(username, password) {
    if (!username || !password) {
        throw new Error("Username and password are required");
    }

    return {
        success: true,
        message: "Login successful"
    };
}

module.exports = login;
```

### Step 4: Stage and Commit

```bash
git add .

git commit -m "feat: implement login functionality"
```

### Step 5: Push the Branch

```bash
git push -u origin feature/login
```

Now the branch exists on GitHub.

### Step 6: Open GitHub

Visit your repository.

GitHub may display a notification:

```text
feature/login had recent pushes.

Compare & pull request
```

Click **Compare & pull request**.

Alternatively:

1. Open the repository.
2. Click the Pull Requests tab.
3. Click **New pull request**.
4. Select the base and compare branches.

### Step 7: Verify Branch Selection

Select:

```text
Base:     main
Compare:  feature/login
```

GitHub displays the proposed changes.

### Step 8: Create Pull Request

Click **Create pull request**.

Your Pull Request is now created.

---

# 6. Understanding the Pull Request Interface

A GitHub Pull Request contains several important sections.



Let's understand them.

| Section | Purpose |
|---|---|
| Conversation | Discussion about the Pull Request |
| Commits | Displays commits included in the PR |
| Checks | Displays automated workflow results |
| Files changed | Displays modified files and code differences |
| Reviewers | Shows assigned reviewers |
| Assignees | Shows responsible developers |
| Labels | Categorizes the Pull Request |
| Milestone | Associates the PR with a project milestone |
| Development | Shows linked Issues and related development work |

### 6.1 Conversation

The Conversation tab contains:

- Pull Request description.
- General comments.
- Review discussions.
- Approval information.
- Merge activity.

### 6.2 Commits

Displays the commits included in the Pull Request's comparison.

Example:

```text
feat: implement login functionality
test: add login validation tests
docs: document login endpoint
```

### 6.3 Files Changed

Displays the actual code changes.

For example:

```diff
function login(username, password) {
+   if (!username || !password) {
+       throw new Error("Credentials required");
+   }

    return "Login successful";
}
```

The `+` symbol represents added lines.

The `-` symbol represents removed lines.

### 6.4 Checks

Displays automated checks associated with the Pull Request.

Examples:

- Unit tests.
- Build verification.
- Linting.
- Security scans.
- CI workflows.

### 6.5 Reviewers

Displays developers requested to review the Pull Request.

We will explore reviewing in detail later in this phase.

---

# 7. Writing Pull Request Titles and Descriptions

A good Pull Request should clearly explain what changed and why.

### Bad Pull Request Title

```text
Changes
```

### Better Pull Request Title

```text
feat: implement user authentication API
```

### Recommended Pull Request Description Structure

```markdown
## Summary

Implemented user authentication functionality.

## Changes Made

- Added login endpoint.
- Added input validation.
- Added password verification.
- Added error handling.

## Testing

- Tested valid login credentials.
- Tested invalid credentials.
- Tested missing input fields.

## Related Issues

Closes #12
```

### Why Is This Important?

A reviewer should understand the purpose of the Pull Request without examining every line of code first.

### Example

Suppose you are submitting a bug fix.

Title:

```text
fix: correct monthly expense calculation
```

Description:

```markdown
## Problem

Monthly expense totals were calculated incorrectly.

## Solution

Updated the aggregation logic to calculate totals
for the selected month.

## Testing

Verified calculations with multiple expense records.
```

**Best Practice:** Keep Pull Requests focused. Avoid mixing unrelated features and bug fixes into one large Pull Request.

---

# 8. Understanding Files Changed and Code Diff

The Files changed tab is one of the most important parts of a Pull Request.

It shows what changed between the base and compare branches.

Suppose the original code is:

```javascript
function calculateTotal(expenses) {
    return 0;
}
```

You modify it:

```javascript
function calculateTotal(expenses) {
    return expenses.reduce((total, expense) => {
        return total + expense.amount;
    }, 0);
}
```

GitHub displays a diff similar to:

```diff
 function calculateTotal(expenses) {
-    return 0;
+    return expenses.reduce((total, expense) => {
+        return total + expense.amount;
+    }, 0);
 }
```

### Diff Symbols

| Symbol | Meaning |
|---|---|
| `+` | Added line |
| `-` | Removed line |
| No prefix | Unchanged context line |

### Reviewing Changes

A reviewer can:

- Read modified code.
- Add comments to specific lines.
- Suggest improvements.
- Identify bugs.
- Request modifications.

This makes code review more precise.

---

# 9. Adding Reviewers to a Pull Request

A Pull Request can be assigned to one or more reviewers.

### How to Add Reviewers

1. Open the Pull Request.
2. Find the Reviewers section in the sidebar.
3. Click the reviewer selection option.
4. Select the required developers.

Example:

```text
Pull Request: Implement Login API

Reviewers:
- Backend Lead
- Security Engineer
```

The selected reviewers can inspect the proposed changes and submit reviews.

### Types of Reviews

GitHub supports three primary review outcomes:

| Review Type | Meaning |
|---|---|
| Comment | Provides feedback without explicitly approving or requesting changes |
| Approve | Approves the proposed changes |
| Request changes | Requests modifications before approval |

**Important:** An approval is a review result. Whether it is required before merging depends on the repository's rules and permissions.

---

# 10. Understanding Pull Request Reviews

Let's understand each review outcome.

## 10.1 Comment

A reviewer can leave comments without approving or rejecting the Pull Request.

Example:

```text
The function works, but consider using a more descriptive variable name.
```

This provides feedback.

## 10.2 Approve

If the reviewer is satisfied, they can approve the Pull Request.

Example:

```text
Approved: The implementation looks good.
```

Approval indicates that the reviewer accepts the proposed changes.

However, approval alone does not necessarily merge the Pull Request.

## 10.3 Request Changes

If the reviewer identifies important problems, they can request changes.

Example:

```text
Please add input validation before processing the request.
```

The author must address the requested modifications according to the team's review process.

---

# 11. Making Changes After Review

Suppose you created a Pull Request.

A reviewer requests:

```text
Please add validation for empty credentials.
```

You do not normally need to create a new Pull Request.

Instead, modify the same feature branch.

### Step 1: Modify the Code

```javascript
function login(username, password) {
    if (!username || !password) {
        throw new Error("Credentials are required");
    }

    return "Login successful";
}
```

### Step 2: Commit Changes

```bash
git add .

git commit -m "fix: add login input validation"
```

### Step 3: Push Changes

```bash
git push
```

Because the branch is already connected to its upstream branch, Git normally knows where to push.

### Step 4: Pull Request Updates Automatically

GitHub automatically updates the existing Pull Request with the new commit.

The reviewer can now inspect the updated code.

**Important:** You generally do not need to close the existing Pull Request and create another one for ordinary review corrections.

---

# 12. Understanding Pull Request Approvals and Branch Protection

In professional projects, companies often configure rules requiring approvals before merging.

For example:

```text
main branch protection:

- Require Pull Request before merging.
- Require 1 approval.
- Require successful CI checks.
- Restrict force pushes.
- Restrict branch deletion.
```

Now suppose a developer creates a Pull Request.

The Pull Request cannot be merged until the required conditions are satisfied.

### Example Workflow

```text
Developer Creates PR
        |
        v
   Code Review
        |
        v
  Approval Required
        |
        v
   CI Checks Run
        |
        v
  All Checks Pass
        |
        v
    Merge Allowed
```

The exact requirements depend on repository rules and user permissions.

---

# 13. Merging Pull Requests

After the Pull Request is reviewed and satisfies the required conditions, it can be merged.

GitHub provides three main merge methods:

1. Create a merge commit.
2. Squash and merge.
3. Rebase and merge.

Let's understand each.

## 13.1 Create a Merge Commit

This method combines the source branch into the base branch by creating a merge commit.

Example:

Before merge:

```text
          A---B---C  main
               \
                D---E  feature/login
```

After merge:

```text
          A---B---C------M  main
               \        /
                D------E
```

`M` is the merge commit.

It has two parents in this example.

### Advantages

- Preserves the original branch history.
- Retains individual feature commits.
- Clearly records the integration point.

### Command-Line Equivalent

```bash
git switch main

git merge --no-ff feature/login
```

This is conceptually similar to creating a merge commit through GitHub, assuming the relevant branch histories and merge conditions match.

## 13.2 Squash and Merge

Squash and Merge combines all commits from the Pull Request into one new commit on the base branch.

Before:

```text
main:       A---B

feature:        C---D---E
```

After:

```text
main:       A---B---S
```

`S` represents one new commit containing the combined changes.

### Example

Your Pull Request contains:

```text
Commit 1: add login form
Commit 2: fix login form styling
Commit 3: correct validation
Commit 4: fix typo
```

After squash and merge, the base branch receives one commit:

```text
feat: implement login functionality
```

### Advantages

- Cleaner main branch history.
- Avoids unnecessary intermediate commits.
- Useful when feature branches contain many small commits.

### Disadvantages

- Individual feature-branch commits are not preserved as separate commits in the base branch history.

## 13.3 Rebase and Merge

Rebase and Merge replays the Pull Request commits onto the latest base branch without creating a merge commit.

Before:

```text
main:       A---B---C

feature:        D---E
```

After:

```text
main:       A---B---C---D'---E'
```

The apostrophes indicate rewritten commits with new identities.

### Advantages

- Creates a linear history.
- Avoids merge commits.
- Preserves individual commits as separate commits.

### Important

Rebase and Merge creates new commit hashes for the rebased commits because their parent relationships and commit identities change.

---

# 14. Comparing the Three Merge Methods

| Feature | Merge Commit | Squash and Merge | Rebase and Merge |
|---|---|---|---|
| Creates merge commit | Yes | No | No |
| Preserves individual PR commits on base | Yes | No, combines them | Yes, as rewritten commits |
| Linear history | Not necessarily | Usually | Yes |
| Preserves branch structure in history | Yes | No | No merge topology |
| Best suited for | Full branch history | Clean, compact history | Linear commit history |

### When Should You Use Each?

**Merge Commit:**

Use when preserving the complete feature branch history and integration point is important.

**Squash and Merge:**

Use when you want one logical commit per Pull Request.

**Rebase and Merge:**

Use when you want a linear history while preserving individual commits.

The correct choice depends on your team's repository policy.

---

# 15. Closing a Pull Request Without Merging

Sometimes a Pull Request is no longer needed.

For example:

- The feature was abandoned.
- The proposed approach was rejected.
- The work was duplicated elsewhere.
- The issue was resolved differently.

In such cases, you can close the Pull Request without merging.

### How to Close

1. Open the Pull Request.
2. Scroll to the bottom of the Conversation tab.
3. Click **Close pull request**.

### Important

Closing a Pull Request does not automatically delete its source branch.

You can delete the branch separately if it is no longer needed and doing so is appropriate.

---

# 16. Draft Pull Requests

A Draft Pull Request is a Pull Request that is not yet ready for final review or merging.

Developers use Draft PRs when:

- Work is incomplete.
- They want early feedback.
- They want to share implementation progress.
- They need architectural discussion.
- They want to run automated checks before requesting final review.

### Example

Suppose you are implementing a large authentication feature.

You have completed only 40% of the work.

Instead of waiting until everything is finished, you can create a Draft Pull Request.

```text
Draft: Implement user authentication
```

Team members can inspect the work and provide early feedback.

### Creating a Draft PR

When creating a Pull Request, select:

```text
Create draft pull request
```

You can later convert it into a normal Pull Request using:

```text
Ready for review
```

### Draft vs Normal Pull Request

| Feature | Draft PR | Normal PR |
|---|---|---|
| Purpose | Work in progress | Ready for review |
| Final review requested | Not by default | Yes |
| Merge readiness | Not mergeable until marked ready | Can be merged if other conditions pass |
| Early feedback | Yes | Yes |

---

# 17. Understanding Pull Request Conflicts

Sometimes a Pull Request cannot be merged automatically because its changes conflict with the base branch.

### Example

Original code in `main`:

```javascript
function getTotal() {
    return 100;
}
```

Your feature branch changes it to:

```javascript
function getTotal() {
    return 200;
}
```

Another developer changes the same line in `main`:

```javascript
function getTotal() {
    return 300;
}
```

GitHub may report:

```text
This branch has conflicts that must be resolved.
```

### Resolving Locally

First, switch to your feature branch:

```bash
git switch feature/login
```

Fetch latest changes:

```bash
git fetch origin
```

Merge the base branch:

```bash
git merge origin/main
```

If conflicts occur, inspect the affected files.

Example:

```javascript
function getTotal() {
<<<<<<< HEAD
    return 200;
=======
    return 300;
>>>>>>> origin/main
}
```

Resolve the conflict manually:

```javascript
function getTotal() {
    return 300;
}
```

Stage the resolved file:

```bash
git add app.js
```

Complete the merge:

```bash
git commit
```

Push the updated feature branch:

```bash
git push
```

GitHub updates the existing Pull Request.

**Important:** In this example, choosing `300` is only illustrative. You must determine which implementation is logically correct.

---

# 18. Linking Pull Requests With Issues

GitHub allows you to connect Pull Requests with Issues.

Suppose you have:

```text
Issue #15: Login API returns incorrect error response
```

You create a Pull Request to fix it.

In the Pull Request description, write:

```markdown
## Summary

Fixed the login API error response.

## Changes

- Improved input validation.
- Added proper error handling.
- Updated response messages.

## Related Issue

Fixes #15
```

When the Pull Request is merged into the repository's default branch, GitHub can automatically close Issue #15.

Supported keywords include:

- `Closes #15`
- `Fixes #15`
- `Resolves #15`

This connects development work with project management.

---

# 19. Pull Request Best Practices

Follow these practices in professional development.

### 1. Keep Pull Requests Small

Avoid submitting thousands of unrelated lines in one Pull Request.

### 2. Use Meaningful Titles

Bad:

```text
Updated files
```

Better:

```text
feat: implement expense creation API
```

### 3. Write Clear Descriptions

Explain:
- What changed.
- Why it changed.
- How it was tested.
- Which Issues are related.

### 4. Review Your Own Changes

Before creating a Pull Request, inspect:

```bash
git diff main...HEAD
```

This helps you identify accidental changes.

### 5. Run Tests

Execute the relevant tests before requesting review.

### 6. Respond to Review Comments

Address reviewer feedback professionally.

### 7. Avoid Unrelated Changes

Keep each Pull Request focused on a specific feature or bug fix.

### 8. Link Related Issues

Use supported Issue references.

### 9. Wait for Required Checks

Do not bypass required CI checks or review requirements.

### 10. Delete Merged Feature Branches When Appropriate

After merging, remove branches that are no longer needed.

---

# 20. Complete Practical Exercise: Pull Request Workflow

Let's perform a complete Pull Request workflow.

### Objective

Create a feature branch, implement a feature, push it, and create a Pull Request.

### Step 1: Clone Your Repository

```bash
git clone https://github.com/YOUR_USERNAME/github-learning.git
```

```bash
cd github-learning
```

### Step 2: Update Main

```bash
git switch main

git pull origin main
```

### Step 3: Create Feature Branch

```bash
git switch -c feature/calculator
```

### Step 4: Create calculator.js

```javascript
function add(a, b) {
    return a + b;
}

function subtract(a, b) {
    return a - b;
}

function multiply(a, b) {
    return a * b;
}

function divide(a, b) {
    if (b === 0) {
        throw new Error("Cannot divide by zero");
    }

    return a / b;
}

module.exports = {
    add,
    subtract,
    multiply,
    divide
};
```

### Step 5: Commit Changes

```bash
git add calculator.js

git commit -m "feat: add calculator operations"
```

### Step 6: Push Feature Branch

```bash
git push -u origin feature/calculator
```

### Step 7: Create Pull Request

Open your GitHub repository.

Go to:

```text
Pull Requests → New pull request
```

Select:

```text
Base: main
Compare: feature/calculator
```

### Step 8: Write PR Details

Title:

```text
feat: add calculator operations
```

Description:

```markdown
## Summary

Added basic calculator operations.

## Changes

- Addition
- Subtraction
- Multiplication
- Division
- Division by zero validation

## Testing

Tested all four operations.
```

### Step 9: Create Pull Request

Click:

```text
Create pull request
```

### Step 10: Review Changes

Open the Files changed tab.

Verify that the implementation is correct.

### Step 11: Merge

For this practice repository, choose a merge method and merge the Pull Request.

### Step 12: Update Local Main

```bash
git switch main

git pull origin main
```

Now your local main branch contains the calculator feature.

---

# 21. Common Pull Request Problems

| Problem | Cause | Solution |
|---|---|---|
| No changes to compare | Branches have no different commits | Verify branch selection and commits |
| Pull Request cannot merge | Merge conflicts | Resolve conflicts |
| Review requested changes | Reviewer identified problems | Update code and push again |
| Required checks failing | Tests or workflows failed | Inspect logs and fix errors |
| Approval missing | Required reviewer has not approved | Request review |
| Wrong base branch | Incorrect target branch selected | Change the base branch |
| Pull Request is outdated | Base branch has advanced | Update the feature branch |
| Accidental unrelated files | Poor staging or branch management | Review the diff and remove unrelated changes |

---

# 22. Interview Questions and Answers

### Q1. What is a Pull Request?

A Pull Request is a GitHub feature that allows developers to propose changes from one branch into another for discussion, review, and eventual merging.

### Q2. Why are Pull Requests important?

They enable code review, collaboration, automated testing, and controlled integration of code changes.

### Q3. What is the difference between a Pull Request and a Merge?

A Pull Request proposes changes for integration. A merge actually integrates those changes into the target branch.

### Q4. What are Base and Compare branches?

The Base branch receives the proposed changes, while the Compare branch contains the changes being proposed.

### Q5. What is the Files changed tab?

It displays the differences between the base and compare branches.

### Q6. What are the three types of Pull Request reviews?

- Comment
- Approve
- Request changes

### Q7. What happens after a reviewer requests changes?

The author updates the feature branch, commits the changes, and pushes them. The existing Pull Request automatically updates.

### Q8. What is Squash and Merge?

It combines the Pull Request's commits into one new commit on the base branch.

### Q9. What is Rebase and Merge?

It replays Pull Request commits onto the latest base branch, creating a linear history without a merge commit.

### Q10. What is a Merge Commit?

A merge commit records the integration of two branch histories and normally has two parents when merging two branches.

### Q11. What is a Draft Pull Request?

A Draft Pull Request indicates that the work is still in progress and is not yet ready for final review or merging.

### Q12. Can a Pull Request be closed without merging?

Yes. You can close a Pull Request without integrating its changes.

### Q13. Does closing a Pull Request delete its branch?

No. Closing a Pull Request does not automatically delete its source branch.

### Q14. How do you resolve a Pull Request conflict?

Fetch the latest base branch, merge or rebase it into the feature branch, resolve conflicts, commit the resolution if needed, and push the updated branch.

### Q15. How can a Pull Request automatically close an Issue?

Include a supported keyword such as `Closes #15` in the Pull Request description. The Issue can close when the Pull Request is merged into the default branch.

---

# 23. Knowledge Check

Try answering these questions without looking at the notes.

1. What is a Pull Request?
2. Why do professional teams use Pull Requests?
3. What is the difference between Pull Request and Merge?
4. What is a Base branch?
5. What is a Compare branch?
6. How do you create a Pull Request?
7. What is the purpose of the Conversation tab?
8. What information is available in the Files changed tab?
9. What do `+` and `-` represent in a GitHub diff?
10. How do you assign reviewers?
11. What are the three review outcomes?
12. What happens when a reviewer requests changes?
13. What is a Merge Commit?
14. What is Squash and Merge?
15. What is Rebase and Merge?
16. What is the difference between the three merge methods?
17. What is a Draft Pull Request?
18. Can you close a Pull Request without merging?
19. Does closing a Pull Request delete its branch?
20. How do you resolve Pull Request conflicts?
21. How can a Pull Request close an Issue automatically?
22. Why should Pull Requests be small and focused?
23. What are required status checks?
24. Explain a complete professional Pull Request workflow.

---

# 24. Final Revision

| Topic | Key Point |
|---|---|
| Pull Request | Proposal to integrate branch changes |
| Base Branch | Receives the changes |
| Compare Branch | Contains proposed changes |
| Conversation | PR discussion |
| Commits | Commits included in the PR comparison |
| Files Changed | Displays code differences |
| Checks | Displays automated test and workflow results |
| Reviewers | Developers who review changes |
| Comment | Feedback without explicit approval |
| Approve | Approves proposed changes |
| Request Changes | Requests modifications |
| Merge Commit | Integrates branch histories using a merge commit |
| Squash and Merge | Combines PR commits into one new commit |
| Rebase and Merge | Replays commits onto the base branch |
| Draft PR | Work in progress |
| Close PR | Closes without necessarily merging |
| Conflict Resolution | Manually resolves incompatible changes |
| Issue Linking | Connects development changes with tasks |

## Phase 30 Completed

You now understand:

- What Pull Requests are.
- Why professional developers use them.
- Base and Compare branches.
- Creating Pull Requests.
- Reviewing code changes.
- Adding reviewers.
- Approving and requesting changes.
- Merge Commit, Squash and Merge, and Rebase and Merge.
- Draft Pull Requests.
- Resolving Pull Request conflicts.
- Linking Pull Requests with Issues.

---

## Next Phase: Phase 31 – GitHub Issues

Topics we will cover:

1. What are GitHub Issues?
2. Why Issues are used.
3. Creating Issues.
4. Writing Issue titles and descriptions.
5. Issue templates.
6. Assigning Issues.
7. Issue labels.
8. Milestones.
9. Issue comments and discussions.
10. Linking Issues with Pull Requests.
11. Closing Issues automatically.
12. Issue references.
13. Managing bugs and feature requests.
14. GitHub Issue forms.
15. Practical bug-tracking workflow.
16. Professional Issue management.
17. Interview questions.

**Next: Phase 31 – GitHub Issues.**