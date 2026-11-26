# Phase 44: GitLab Merge Requests – Complete Learning Guide

In Phase 43, we learned about GitLab Groups, Subgroups, namespaces, permissions, inheritance, Group Access Tokens, Group-level CI/CD variables, and Runners.

Now we will study one of the most important GitLab features: **Merge Requests (MRs)**.

Merge Requests are central to professional software development because they provide a structured process for reviewing and integrating code changes.

Suppose you are developing a Next.js Expense Tracker application.

You create a feature branch, implement expense management, and want to integrate it into the `main` branch.

Instead of directly pushing your changes into `main`, you create a Merge Request.

Your teammates can review the code, suggest improvements, run automated tests, and approve the changes before merging.

## Topics Covered

1. Understanding Merge Requests in depth.
2. Merge Request vs Pull Request.
3. Creating a Merge Request.
4. Source branch and target branch.
5. Merge Request descriptions.
6. Assigning reviewers.
7. Assigning approvers.
8. Merge Request approvals.
9. Code review workflow.
10. Inline comments.
11. Suggestions.
12. Resolving discussions.
13. Merge conflicts in Merge Requests.
14. Merge strategies.
15. Squash commits.
16. Merge when pipeline succeeds.
17. Merge checks.
18. Draft Merge Requests.
19. Closing Merge Requests.
20. Linking Issues with Merge Requests.
21. Practical team collaboration workflow.
22. Interview questions.

---

# 1. Understanding GitLab Merge Requests

A **Merge Request** is a request to integrate changes from one Git branch into another.

It allows developers to propose changes, receive feedback, run automated checks, and merge approved code.

### Simple Example

Suppose your repository contains:

```text
main
```

You create a new branch:

```text
feature/expense-management
```

You implement the expense management functionality.

Now you want to integrate this feature into `main`.

You create a Merge Request:

```text
Source Branch:
feature/expense-management

Target Branch:
main
```

GitLab provides an interface where reviewers can inspect the proposed changes.

### Merge Request Workflow

```text
        main
         |
         A
         |
         B
         |
         |
    Feature Branch
         |
         C
         |
         D
         |
         v
    Merge Request
         |
         v
      Code Review
         |
         v
    Automated Checks
         |
         v
       Approval
         |
         v
        Merge
         |
         v
        main
```

### Why Do We Use Merge Requests?

Merge Requests help teams:

- Review code before integration.
- Identify bugs.
- Discuss implementation decisions.
- Maintain code quality.
- Run automated tests.
- Track development work.
- Prevent unauthorized direct changes.
- Maintain a clear development history.

### Important

Creating a Merge Request does not immediately merge the changes.

It creates a proposal that can be reviewed and merged later.

---

# 2. Merge Request vs Pull Request

GitHub and GitLab use different terminology for a similar concept.

| GitHub | GitLab |
|---|---|
| Pull Request | Merge Request |
| Create Pull Request | Create Merge Request |
| Review Pull Request | Review Merge Request |
| Approve Pull Request | Approve Merge Request |
| Merge Pull Request | Merge Merge Request |
| Draft Pull Request | Draft Merge Request |

### Are They Different Technically?

Their fundamental purpose is the same: propose integrating changes from one branch into another.

However, their interfaces, settings, review features, approval configurations, and automation capabilities differ.

### Simple Understanding

```text
GitHub = Pull Request

GitLab = Merge Request
```

Both support collaborative code integration.

---

# 3. Understanding Source Branch and Target Branch

This is one of the most important concepts in Merge Requests.

Every Merge Request has two important branches:

1. Source Branch.
2. Target Branch.

### What Is a Source Branch?

The source branch contains the changes you want to integrate.

Example:

```text
feature/expense-management
```

### What Is a Target Branch?

The target branch is the branch into which you want to merge those changes.

Example:

```text
main
```

### Example

Suppose your project contains:

```text
main
development
feature/authentication
feature/expense-management
feature/dashboard
```

You want to merge the expense management feature into `development`.

Your Merge Request should be:

```text
Source Branch:
feature/expense-management

Target Branch:
development
```

### Diagram

```text
Source Branch
      |
      v
feature/expense-management
      |
      | Proposed Changes
      |
      v
Target Branch
      |
      v
development
```

### Important

The source and target branches are not necessarily `feature` and `main`.

You can create a Merge Request between any compatible branches for which you have the required permissions.

### Example Branch Strategy

| Source Branch | Target Branch |
|---|---|
| feature/authentication | development |
| feature/dashboard | development |
| bugfix/login-error | development |
| development | main |
| hotfix/payment-error | main |

---

# 4. Creating a Merge Request

Let's create a practical Merge Request.

Suppose you have a GitLab project:

```text
expense-tracker
```

Your repository contains:

```text
main
```

You want to implement expense categories.

### Step 1: Clone Repository

```bash
git clone https://gitlab.com/username/expense-tracker.git
```

Move into the directory:

```bash
cd expense-tracker
```

### Step 2: Create Feature Branch

```bash
git switch -c feature/expense-categories
```

### Step 3: Create a Feature File

Create:

```text
src/categories.js
```

Add:

```javascript
const categories = [
    "Food",
    "Travel",
    "Shopping",
    "Bills",
    "Entertainment"
];

function getCategories() {
    return categories;
}

module.exports = {
    getCategories
};
```

### Step 4: Commit Changes

```bash
git add .

git commit -m "feat: add expense categories"
```

### Step 5: Push Feature Branch

```bash
git push -u origin feature/expense-categories
```

### Step 6: Open GitLab

Navigate to your project.

GitLab may display a notification suggesting that you create a Merge Request for the newly pushed branch.

You can also navigate to:

```text
Project → Merge Requests
```

Select:

```text
New merge request
```

### Step 7: Select Branches

Configure:

```text
Source Branch:
feature/expense-categories

Target Branch:
main
```

### Step 8: Compare Changes

GitLab displays the differences between the source and target branches.

Review the changed files.

### Step 9: Create Merge Request

Enter a title and description.

Select:

```text
Create merge request
```

Your Merge Request is now created.

---

# 5. Understanding Merge Request Descriptions

A Merge Request description explains what you changed and why.

A good description helps reviewers understand the implementation without having to investigate every detail themselves.

### Example

```text
Title:

feat: implement expense categories

Description:

## Overview

Implemented expense category functionality.

## Changes

- Added expense categories.
- Added category retrieval function.
- Added support for multiple categories.

## Testing

- Tested category retrieval.
- Verified returned category values.

## Related Issue

Closes #42
```

### Recommended Description Structure

| Section | Purpose |
|---|---|
| Overview | Explain the purpose |
| Changes | Describe modifications |
| Testing | Explain how you tested the code |
| Screenshots | Show UI changes when relevant |
| Related Issues | Connect related work |
| Breaking Changes | Explain compatibility problems |

### Why Are Descriptions Important?

They help reviewers understand:

- What problem is being solved?
- What changes were introduced?
- Why were these changes necessary?
- How were they tested?
- Are there any risks?

### Best Practice

Avoid descriptions like:

```text
Fixed some things.
```

Prefer:

```text
Fixed expense calculation when multiple categories
are selected and added unit tests for the calculation logic.
```

---

# 6. Understanding Reviewers and Assignees

GitLab allows you to assign users to a Merge Request.

Two important concepts are:

- Assignees.
- Reviewers.

### What Is an Assignee?

An assignee is the person responsible for handling the Merge Request.

For example, a developer may be responsible for implementing requested changes.

### What Is a Reviewer?

A reviewer is a person who examines the proposed code changes.

The reviewer checks:

- Code quality.
- Business logic.
- Security.
- Performance.
- Maintainability.
- Testing.

### Example

Suppose your team has:

| Person | Responsibility |
|---|---|
| Developer A | Implements expense categories |
| Developer B | Reviews backend code |
| Developer C | Reviews security |
| Project Manager | Tracks progress |

Your Merge Request could have:

```text
Assignee:
Developer A

Reviewers:
Developer B
Developer C
```

### Why Assign Reviewers?

Without assigned reviewers, a Merge Request might remain unnoticed.

Assigning reviewers makes responsibilities clearer.

### Important

The exact reviewer and assignee capabilities depend on GitLab configuration and version.

---

# 7. Understanding Merge Request Approvals

An approval means that a reviewer has examined the proposed changes and formally approved them.

Suppose your company requires at least two approvals before merging into `main`.

Your Merge Request needs:

```text
Required Approvals: 2
```

### Example Workflow

```text
Merge Request Created
         |
         v
    Reviewer A
         |
         v
       Approve
         |
         v
    Reviewer B
         |
         v
       Approve
         |
         v
 Required Approvals Met
         |
         v
       Merge
```

### Approval Rules

GitLab supports approval-related configuration.

Depending on the GitLab version and subscription, you may be able to configure:

- Required approval count.
- Specific eligible approvers.
- Group-based approval rules.
- Code-owner approval requirements.
- Approval reset behavior.

### Example

Suppose your repository contains sensitive authentication code.

You may require approval from the Security Team.

A developer cannot merge the changes until the required approval rules are satisfied.

### Why Are Approvals Important?

They help organizations enforce:

- Code review policies.
- Security review.
- Quality standards.
- Compliance requirements.
- Controlled production changes.

### Important

An approval is not the same as a successful pipeline.

A Merge Request may have approvals but still be blocked because tests failed.

Similarly, all tests may pass while required approvals are still missing.

---

# 8. Understanding the Code Review Workflow

Code review is the process of examining proposed changes before merging them.

It is one of the most important practices in software development.

### Example

A developer writes:

```javascript
function calculateTotal(expenses) {
    let total = 0;

    for (let i = 0; i < expenses.length; i++) {
        total += expenses[i].amount;
    }

    return total;
}
```

A reviewer examines the implementation.

They may suggest:

- Input validation.
- Better variable names.
- Error handling.
- Unit tests.
- Improved readability.

### Code Review Workflow

```text
Developer
    |
    v
Create Feature Branch
    |
    v
Write Code
    |
    v
Create Merge Request
    |
    v
Assign Reviewers
    |
    v
Reviewer Inspects Code
    |
    +----------------+
    |                |
    v                v
Approve         Request Changes
    |                |
    |                v
    |          Developer Updates
    |                |
    |                v
    |          Review Again
    |                |
    +----------------+
             |
             v
           Merge
```

### What Should Reviewers Check?

| Category | What to Check |
|---|---|
| Correctness | Does the code work? |
| Readability | Is the code understandable? |
| Performance | Is it efficient? |
| Security | Are there vulnerabilities? |
| Maintainability | Can future developers maintain it? |
| Testing | Are important cases covered? |
| Architecture | Does it follow the project's design? |

### Best Practice

Review the code, not the developer.

Code review should be constructive and professional.

---

# 9. Understanding Inline Comments

GitLab allows reviewers to comment on specific lines of changed code.

These are commonly called inline comments.

### Example

Suppose the developer writes:

```javascript
const total = price * quantity;
```

A reviewer can comment directly on this line:

```text
Please validate price and quantity before
performing this calculation.
```

### Why Are Inline Comments Useful?

They provide context.

Instead of saying:

```text
Please improve the calculation logic.
```

A reviewer can point to the exact line that needs improvement.

### General Workflow

1. Open the Merge Request.
2. Select the Changes or diff view.
3. Find the relevant line.
4. Add a comment or start a review thread.
5. Submit the comment or review.

### Inline Comments vs General Comments

| Inline Comment | General Comment |
|---|---|
| Attached to specific code changes | Attached to the Merge Request discussion |
| Provides line-level feedback | Provides overall feedback |
| Useful for specific implementation issues | Useful for broader discussions |

---

# 10. Understanding Suggestions in Merge Requests

Sometimes a reviewer does not just want to explain a problem.

They want to propose an exact code modification.

GitLab supports code suggestions in Merge Request discussions.

### Example

Original code:

```javascript
const total = price * quantity;
```

Reviewer suggests:

```suggestion
const total = Number(price) * Number(quantity);
```

The author can apply the suggestion through the GitLab interface.

### Why Are Suggestions Useful?

- Reduce repetitive editing.
- Provide exact corrections.
- Make review discussions more actionable.
- Speed up small code improvements.

### Suggestion vs Comment

| Suggestion | Comment |
|---|---|
| Proposes a specific code change | Explains feedback or concern |
| Can be applied directly where supported | Usually requires the author to edit code |
| Useful for small corrections | Useful for broader discussion |

### Important

Not every problem should be solved with a code suggestion.

Architecture, security, and business-logic discussions may require a more detailed conversation.

---

# 11. Understanding Discussions and Resolving Them

A discussion is a conversation related to a Merge Request or a specific code change.

Suppose a reviewer comments:

```text
This function does not handle empty expense arrays.
```

The developer replies:

```text
I have added validation and included a test for empty arrays.
```

The reviewer verifies the update.

The discussion can then be resolved.

### Discussion Workflow

```text
Reviewer Adds Comment
         |
         v
Developer Responds
         |
         v
Developer Updates Code
         |
         v
Reviewer Verifies Change
         |
         v
Discussion Resolved
```

### Why Is This Important?

It helps teams track whether review feedback has been addressed.

### Important

Resolving a discussion does not necessarily mean the reviewer approves the entire Merge Request.

It only indicates that the particular discussion has been marked as resolved.

Some GitLab configurations can require all applicable discussions to be resolved before merging.

---

# 12. Understanding Merge Conflicts in Merge Requests

A Merge Conflict occurs when Git cannot automatically combine changes from different branches.

Suppose:

`main` contains:

```javascript
const tax = 10;
```

Your feature branch contains:

```javascript
const tax = 15;
```

Both branches modified the same line differently.

Git may be unable to merge them automatically.

### What Does GitLab Show?

When a Merge Request has conflicts, GitLab may display a message indicating that conflicts must be resolved.

Depending on the conflict and GitLab configuration, some conflicts can be resolved in the web interface.

For more complex conflicts, resolve them locally.

### Resolving Conflicts Locally

Switch to your feature branch:

```bash
git switch feature/expense-management
```

Fetch the latest remote changes:

```bash
git fetch origin
```

Merge the target branch:

```bash
git merge origin/main
```

Git may display:

```text
CONFLICT (content): Merge conflict in src/app.js
```

Open the conflicted file.

You may see:

```javascript
<<<<<<< HEAD
const tax = 15;
=======
const tax = 10;
>>>>>>> origin/main
```

Resolve the code:

```javascript
const tax = 15;
```

Remove the conflict markers.

Stage the resolved file:

```bash
git add src/app.js
```

Complete the merge:

```bash
git commit -m "fix: resolve merge conflict"
```

Push the updated feature branch:

```bash
git push origin feature/expense-management
```

Your existing Merge Request updates automatically.

### Conflict Resolution Workflow

```text
Merge Request Created
         |
         v
Conflict Detected
         |
         v
Fetch Target Branch
         |
         v
Merge Target Into Feature
         |
         v
Resolve Conflicts
         |
         v
Run Tests
         |
         v
Commit Resolution
         |
         v
Push Feature Branch
         |
         v
Merge Request Updated
```

### Important

You can also rebase your feature branch onto the target branch instead of merging it.

However, avoid rebasing shared branches without coordinating with other developers.

---

# 13. Understanding Merge Strategies

GitLab provides different ways to integrate changes from a source branch into a target branch.

The available merge methods depend on project settings and repository history.

### 1. Merge Commit

A merge commit integrates the source branch into the target branch and preserves the branch topology.

Example:

```text
       A---B---C  feature
      /         \
main D---E-------M
```

Here, `M` is the merge commit.

### Advantages

- Preserves branch history.
- Shows when branches were integrated.
- Useful for tracking feature development.

### 2. Fast-Forward Merge

A fast-forward merge moves the target branch pointer forward when its history is a direct ancestor of the source branch.

Example:

Before:

```text
main
 |
 A
 |
 B

feature
 |
 C
 |
 D
```

After:

```text
main
 |
 A
 |
 B
 |
 C
 |
 D
```

No merge commit is required.

### Advantages

- Simple history.
- No extra merge commit.
- Useful for linear development workflows.

### 3. Squash and Merge

Squashing combines multiple commits into a single commit before integration.

Suppose your feature branch contains:

```text
commit 1: create expense model

commit 2: fix expense model

commit 3: improve validation

commit 4: update tests
```

With squash merging, these changes can be integrated as one commit:

```text
feat: implement expense management
```

### Advantages

- Cleaner target branch history.
- Fewer small commits.
- Easier high-level history inspection.

### Comparison

| Strategy | Result |
|---|---|
| Merge Commit | Preserves branch topology |
| Fast-Forward | Moves target branch pointer forward |
| Squash | Combines changes into one commit |
| Rebase-based integration | Replays commits onto target history, where configured |

### Important

GitLab's available merge methods and exact behavior depend on repository settings and the selected merge strategy.

---

# 14. Understanding Squash Commits

Squashing is particularly useful when a feature branch contains many small development commits.

### Example

Your feature branch contains:

```text
feat: add expense model

fix: correct expense model

style: improve formatting

test: add expense tests

fix: update validation
```

These commits may represent one logical feature.

You can squash them into:

```text
feat: implement expense management
```

### Why Squash?

- Cleaner main branch history.
- Easier commit review.
- One logical change per commit.
- Easier history navigation.

### GitLab Squash Options

GitLab can provide options to squash commits when merging a Merge Request, depending on the project's merge configuration.

You may also be able to configure whether squashing is:

- Optional.
- Encouraged or defaulted.
- Required.

### Important

Squashing changes the commit structure of the integrated history.

If other developers depend on the original feature-branch commits, coordinate before rewriting or deleting that branch.

---

# 15. Understanding Merge When Pipeline Succeeds

GitLab provides an option to merge a Merge Request after its pipeline succeeds, where supported and enabled.

Suppose your project requires:

- Automated tests.
- Code quality checks.
- Application build.

Instead of waiting and manually merging after the pipeline passes, you can request automatic merging once the required conditions are satisfied.

### Without Automatic Merge

```text
Merge Request
      |
      v
Pipeline Starts
      |
      v
Tests Execute
      |
      v
Build Executes
      |
      v
Pipeline Succeeds
      |
      v
Developer Manually Merges
```

### With Merge When Pipeline Succeeds

```text
Merge Request
      |
      v
Select Merge When Pipeline Succeeds
      |
      v
Pipeline Starts
      |
      v
Tests Execute
      |
      v
Build Executes
      |
      v
Pipeline Succeeds
      |
      v
Automatic Merge
```

### Important

The pipeline succeeding does not necessarily mean the Merge Request can be merged.

Other conditions may still need to be satisfied:

- Required approvals.
- No unresolved discussions.
- No merge conflicts.
- Branch protection requirements.
- Successful required external checks.

---

# 16. Understanding Merge Checks

Merge checks are conditions that must be satisfied before a Merge Request can be merged.

GitLab provides different controls for enforcing these conditions.

### Common Merge Requirements

| Requirement | Purpose |
|---|---|
| Successful pipeline | Ensure automated checks pass |
| Required approvals | Ensure code is reviewed |
| Resolved discussions | Ensure feedback is addressed |
| No merge conflicts | Ensure branches can be integrated |
| Protected branch rules | Restrict who can merge |
| External status checks | Validate additional systems where configured |

### Example

Suppose your company has the following policy:

```text
Target Branch:
main

Required Approvals:
2

Pipeline:
Must succeed

Discussions:
Must be resolved

Direct Push:
Restricted
```

A developer cannot merge the Merge Request until all applicable requirements are satisfied.

### Why Are Merge Checks Important?

They protect the main branch from incomplete or unreviewed changes.

### Important

Some advanced approval and security controls depend on GitLab subscription and configuration.

---

# 17. Understanding Draft Merge Requests

Sometimes a feature is not complete, but the developer wants early feedback.

GitLab supports Draft Merge Requests.

A Draft MR indicates that the proposed changes are still in progress.

### Example

You are developing a dashboard.

Completed:

- Dashboard layout.
- API integration.

Pending:

- Chart filtering.
- Responsive design.
- Error handling.

You can create a Draft Merge Request.

### Draft MR Workflow

```text
Developer Starts Feature
         |
         v
Creates Draft MR
         |
         v
Shares Work in Progress
         |
         v
Receives Early Feedback
         |
         v
Completes Development
         |
         v
Marks Ready for Review
         |
         v
Approval and Merge
```

### Creating a Draft Merge Request

You can create a Merge Request with a title beginning with:

```text
Draft:
```

For example:

```text
Draft: feat: implement expense dashboard
```

GitLab also provides Draft-related options in its Merge Request interface.

### Converting Draft to Ready

When the work is complete, use the option to mark the Merge Request as ready.

### Draft MR vs Normal MR

| Draft MR | Normal MR |
|---|---|
| Work in progress | Ready for review |
| Not normally mergeable | Can be merged if requirements pass |
| Useful for early feedback | Used for formal review |
| Can receive comments | Can receive comments and approvals |

---

# 18. Understanding Closing Merge Requests

Sometimes a Merge Request should be closed without merging.

For example:

- The feature is no longer required.
- The developer created a duplicate MR.
- The implementation was abandoned.
- Another solution was selected.
- The changes are no longer relevant.

### Example

You create:

```text
feature/old-dashboard
```

Later, the product team decides not to implement this feature.

You can close the Merge Request.

### Closing vs Merging

| Closing | Merging |
|---|---|
| Ends the Merge Request without integrating changes | Integrates source changes into target branch |
| Does not normally modify target branch | Updates target branch |
| Useful for abandoned proposals | Useful for approved changes |

### Important

Closing a Merge Request does not automatically delete its source branch.

Branch deletion is a separate operation.

---

# 19. Understanding Issue Linking With Merge Requests

GitLab allows Issues and Merge Requests to be connected.

This creates traceability between a task and its implementation.

### Example

Suppose you create an Issue:

```text
Issue #42

Title:
Expense calculation is incorrect.
```

A developer creates a branch:

```bash
git switch -c fix/expense-calculation
```

After fixing the problem, the developer creates a Merge Request.

Description:

```text
Fixed expense calculation for multiple categories.

Closes #42
```

When the Merge Request is merged into the project's default branch, GitLab can automatically close the referenced Issue.

### Common Closing Keywords

Examples include:

```text
Closes #42
Fixes #42
Resolves #42
```

### Workflow

```text
Issue #42
    |
    v
Developer Creates Branch
    |
    v
Implements Fix
    |
    v
Creates Merge Request
    |
    v
Adds "Closes #42"
    |
    v
Merge Request Approved
    |
    v
Merge
    |
    v
Issue Automatically Closed
```

### Why Is This Important?

It helps answer:

- Which code changes fixed this bug?
- Who implemented the solution?
- When was it merged?
- Which Issue was addressed?

---

# 20. Understanding the Complete GitLab Merge Request Workflow

Now let's combine everything.

Suppose your company is developing a Next.js Expense Tracker.

The project contains:

```text
main
development
feature/*
bugfix/*
hotfix/*
```

### Step 1: Create an Issue

Project manager creates:

```text
Issue #50

Implement Expense Categories
```

### Step 2: Assign Developer

The Issue is assigned to a backend developer.

### Step 3: Create Feature Branch

```bash
git switch development

git pull origin development

git switch -c feature/expense-categories
```

### Step 4: Implement Feature

Create the required code.

### Step 5: Commit Changes

```bash
git add .

git commit -m "feat: implement expense categories"
```

### Step 6: Push Branch

```bash
git push -u origin feature/expense-categories
```

### Step 7: Create Merge Request

Configure:

```text
Source:
feature/expense-categories

Target:
development
```

### Step 8: Add Description

```text
Implemented expense categories.

Changes:
- Added category model.
- Added category retrieval.
- Added category validation.

Closes #50
```

### Step 9: Assign Reviewers

Assign the backend lead and QA reviewer where appropriate.

### Step 10: Run Pipeline

GitLab CI/CD executes:

- Installation.
- Tests.
- Linting.
- Build.

### Step 11: Code Review

Reviewers inspect the changed files.

They may:

- Approve.
- Add comments.
- Suggest changes.
- Request modifications.

### Step 12: Resolve Discussions

The developer addresses feedback.

### Step 13: Merge

After all required conditions are satisfied, merge the Merge Request.

### Step 14: Update Local Development Branch

```bash
git switch development

git pull origin development
```

The feature is now integrated into `development`.

### Complete Workflow

```text
             Create Issue
                  |
                  v
           Assign Developer
                  |
                  v
           Create Feature Branch
                  |
                  v
             Write Code
                  |
                  v
             Commit Changes
                  |
                  v
              Push Branch
                  |
                  v
           Create Merge Request
                  |
                  v
            Assign Reviewers
                  |
                  v
            Run CI/CD Pipeline
                  |
                  v
              Code Review
                  |
                  v
           Resolve Discussions
                  |
                  v
             Get Approval
                  |
                  v
                 Merge
                  |
                  v
             Update Branch
```

---

# 21. GitLab Merge Request Best Practices

| Practice | Explanation |
|---|---|
| Use descriptive titles | Explain the purpose |
| Write detailed descriptions | Help reviewers understand changes |
| Keep MRs small | Make reviews easier |
| Link Issues | Maintain traceability |
| Assign reviewers | Ensure code is inspected |
| Use Draft MRs | Share incomplete work |
| Resolve discussions | Track feedback |
| Require CI checks | Validate changes |
| Protect important branches | Prevent unauthorized modifications |
| Use approval rules | Enforce review requirements |
| Test before merging | Reduce defects |
| Delete merged branches when appropriate | Keep branch lists clean |

---

# 22. Interview Questions and Answers

### Q1. What is a GitLab Merge Request?

A Merge Request is a request to integrate changes from a source branch into a target branch.

### Q2. What is the difference between a Merge Request and a Pull Request?

They are conceptually similar. GitLab uses Merge Request, while GitHub uses Pull Request.

### Q3. What is a source branch?

The source branch contains the proposed changes.

### Q4. What is a target branch?

The target branch is where the proposed changes will be integrated.

### Q5. How do you create a Merge Request?

Push a feature branch to GitLab, open the Merge Requests section, select the source and target branches, provide a description, and create the Merge Request.

### Q6. What is the purpose of a Merge Request description?

It explains the changes, purpose, testing, and related work.

### Q7. What is the difference between an assignee and a reviewer?

An assignee is responsible for handling the Merge Request, while a reviewer examines the proposed code changes.

### Q8. What is a Merge Request approval?

It is a formal indication that a reviewer has approved the proposed changes.

### Q9. What is a code review?

Code review is the process of examining proposed code changes for correctness, security, quality, and maintainability.

### Q10. What is an inline comment?

An inline comment is feedback attached to a specific line or section of changed code.

### Q11. What is a code suggestion?

A code suggestion proposes a specific modification that can be applied through the review interface.

### Q12. What is a resolved discussion?

It is a Merge Request conversation marked as addressed or completed.

### Q13. What is a Merge Conflict?

A Merge Conflict occurs when Git cannot automatically combine changes from different branches.

### Q14. How do you resolve Merge Request conflicts locally?

Fetch the target branch, merge or rebase it into the feature branch, resolve conflicts, commit the resolution, and push the updated branch.

### Q15. What is a merge commit?

A merge commit combines branch histories and records their integration.

### Q16. What is a fast-forward merge?

It moves the target branch pointer forward when its history is an ancestor of the source branch.

### Q17. What is squash merging?

Squash merging combines multiple commits into a single commit when integrating a feature.

### Q18. What is Merge When Pipeline Succeeds?

It allows a Merge Request to be merged automatically after the required pipeline succeeds and other merge conditions are satisfied.

### Q19. What are merge checks?

They are conditions that must be satisfied before a Merge Request can be merged.

### Q20. What is a Draft Merge Request?

It is a Merge Request that represents work in progress and is not yet ready for final review or merging.

### Q21. What is the difference between closing and merging a Merge Request?

Closing ends the proposal without integrating changes, while merging integrates the changes into the target branch.

### Q22. How do you link an Issue to a Merge Request?

Use closing keywords such as `Closes #42`, `Fixes #42`, or `Resolves #42`.

### Q23. What happens when a linked Merge Request is merged?

GitLab can automatically close the referenced Issue when the closing keyword applies to the project's default branch.

### Q24. Why should Merge Requests be small?

Smaller Merge Requests are easier to understand, review, test, and maintain.

### Q25. Explain the complete Merge Request workflow.

Create an Issue, create a feature branch, implement changes, push the branch, create a Merge Request, assign reviewers, run CI/CD checks, resolve feedback, obtain approval, and merge.

---

# 23. Knowledge Check

Try answering these questions without referring to the notes.

1. What is a GitLab Merge Request?
2. What is the difference between a Merge Request and a Pull Request?
3. What is a source branch?
4. What is a target branch?
5. How do you create a Merge Request?
6. Why is a Merge Request description important?
7. What is an assignee?
8. What is a reviewer?
9. What is a Merge Request approval?
10. What is the difference between an approval and a successful pipeline?
11. What is code review?
12. What should a reviewer check?
13. What is an inline comment?
14. What is a code suggestion?
15. What is a discussion?
16. What does resolving a discussion mean?
17. What is a Merge Conflict?
18. How do you resolve a conflict locally?
19. What is a merge commit?
20. What is a fast-forward merge?
21. What is squash merging?
22. What is Merge When Pipeline Succeeds?
23. What are merge checks?
24. What is a Draft Merge Request?
25. What happens when a Merge Request is closed?
26. How can you link an Issue with a Merge Request?
27. What happens when a Merge Request containing `Closes #42` is merged into the default branch?
28. Explain the complete professional Merge Request workflow.

---

# 24. Final Revision

| Topic | Key Point |
|---|---|
| Merge Request | Proposal to integrate branch changes |
| Pull Request | GitHub equivalent of Merge Request |
| Source Branch | Contains proposed changes |
| Target Branch | Receives proposed changes |
| MR Description | Explains the implementation |
| Assignee | Responsible for handling the MR |
| Reviewer | Examines code changes |
| Approval | Formal review acceptance |
| Code Review | Examines code quality and correctness |
| Inline Comment | Feedback on specific code |
| Suggestion | Proposed code modification |
| Discussion | Conversation about changes |
| Resolve Discussion | Marks feedback as addressed |
| Merge Conflict | Git cannot automatically combine changes |
| Merge Commit | Records branch integration |
| Fast-Forward | Moves branch pointer forward |
| Squash Merge | Combines multiple commits |
| Merge When Pipeline Succeeds | Automates merge after pipeline success |
| Merge Checks | Conditions required before merging |
| Draft MR | Work-in-progress Merge Request |
| Close MR | Ends proposal without merging |
| Issue Linking | Connects implementation to reported work |

---

# Phase 44 Completed

You now understand:

- GitLab Merge Requests.
- Merge Request vs Pull Request.
- Source and target branches.
- Creating Merge Requests.
- Writing descriptions.
- Reviewers and assignees.
- Approval rules.
- Code review.
- Inline comments.
- Suggestions.
- Discussions.
- Conflict resolution.
- Merge strategies.
- Squash commits.
- Merge When Pipeline Succeeds.
- Merge checks.
- Draft Merge Requests.
- Closing Merge Requests.
- Linking Issues.
- Professional Merge Request workflows.

## Next Phase: Phase 45 – GitLab Issues and Boards

Topics we will cover:

1. Understanding GitLab Issues in depth.
2. Creating Issues.
3. Issue descriptions.
4. Issue assignments.
5. Labels.
6. Milestones.
7. Due dates.
8. Issue relationships.
9. Issue discussions.
10. Issue templates.
11. Confidential Issues.
12. Issue weights.
13. Issue Boards.
14. Understanding Kanban boards.
15. Understanding Scrum boards.
16. Board lists and columns.
17. Moving Issues between columns.
18. Issue filtering.
19. Managing team workflows.
20. Linking Issues with Merge Requests.
21. Practical Expense Tracker task management.
22. Interview questions.

**Next: Phase 45 – GitLab Issues and Boards.**