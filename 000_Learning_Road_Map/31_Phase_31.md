# Phase 31: GitHub Issues – Complete Guide

## 1. What Are GitHub Issues?

**GitHub Issues** is a project management and task-tracking feature that helps developers track bugs, feature requests, improvements, questions, and other work related to a repository.

In professional software development, developers use Issues to organize work and communicate about problems.

### Example

Suppose you are developing an Expense Tracker application.

You discover the following problems:

1. Login API returns a 500 error.
2. Dashboard does not display monthly expenses.
3. Users cannot delete expenses.
4. Password validation is missing.

You can create separate GitHub Issues for each problem.

Example:

```text
Expense Tracker Repository
          |
          |
       Issues
          |
    +-----+-----+-----+
    |     |     |     |
   #1    #2    #3    #4
    |     |     |     |
  Login Dashboard Delete Validation
  Bug     Bug    Bug    Feature
```

Each Issue has its own number, title, description, status, and discussion.

### What Can You Track With GitHub Issues?

| Type | Example |
|---|---|
| Bug | Login API returns a 500 error |
| Feature | Add Google authentication |
| Improvement | Optimize database queries |
| Documentation | Update installation instructions |
| Task | Configure production database |
| Question | How should authentication work? |

**Important:** GitHub Issues are used to track work. They do not directly change your source code.

---

# 2. Why Are GitHub Issues Important?

Issues help development teams organize and manage project work.

### Benefits

| Benefit | Explanation |
|---|---|
| Bug Tracking | Record and track software defects |
| Task Management | Assign development tasks |
| Feature Planning | Organize upcoming features |
| Communication | Discuss problems and solutions |
| Accountability | Assign work to developers |
| Progress Tracking | Monitor task status |
| Documentation | Maintain a history of decisions |
| Collaboration | Allow multiple developers to discuss work |

### Real-World Example

Suppose a team is developing an e-commerce application.

The project manager creates these Issues:

```text
#1 Implement User Authentication
#2 Create Product Listing API
#3 Implement Shopping Cart
#4 Fix Payment Gateway Error
#5 Add Order History
```

Each Issue can be assigned to a developer.

This helps the team understand:

- What needs to be done?
- Who is responsible?
- Why is it needed?
- What is its current status?
- How will it be completed?

---

# 3. Creating Your First GitHub Issue

Let's create an Issue practically.

Suppose your Expense Tracker application has a login problem.

### Step 1: Open Your Repository

Open your GitHub repository:

```text
expense-tracker
```

### Step 2: Open Issues

Click the **Issues** tab.

### Step 3: Create a New Issue

Click:

```text
New issue
```

### Step 4: Enter the Title

Example:

```text
Login API returns 500 Internal Server Error
```

### Step 5: Enter the Description

Example:

```markdown
## Problem

The login API returns a 500 Internal Server Error
when a user enters valid credentials.

## Steps to Reproduce

1. Open the login page.
2. Enter a valid email address.
3. Enter the correct password.
4. Click Login.

## Expected Behavior

The user should successfully log in.

## Actual Behavior

The API returns a 500 Internal Server Error.

## Environment

- Node.js
- Express.js
- MongoDB
```

### Step 6: Create the Issue

Click:

```text
Submit new issue
```

GitHub creates the Issue.

Example:

```text
Issue #12

Login API returns 500 Internal Server Error
```

The Issue now has a unique number within the repository.

---

# 4. Understanding the GitHub Issue Interface



Let's understand the important sections.

| Section | Purpose |
|---|---|
| Title | Short description of the problem |
| Description | Detailed explanation |
| Assignees | Developers responsible for the Issue |
| Labels | Categorize the Issue |
| Milestone | Associate the Issue with a project milestone |
| Projects | Associate it with a GitHub Project |
| Comments | Discussion about the Issue |
| Development | Related Pull Requests and branches |
| Close Issue | Mark the Issue as completed or no longer active |

### Example

```text
Issue #12

Title:
Login API returns 500 Internal Server Error

Assignee:
Backend Developer

Labels:
bug
priority-high

Milestone:
Version 1.0
```

This information helps developers understand the task quickly.

---

# 5. Writing Good Issue Titles and Descriptions

A good Issue should clearly explain the problem or task.

## 5.1 Issue Title

A title should be short, descriptive, and specific.

### Bad Examples

```text
Error
Problem
Fix this
Login issue
Something is not working
```

### Good Examples

```text
Login API returns 500 error for valid credentials

Dashboard displays incorrect monthly expense totals

Users cannot delete existing expense records

Add password reset functionality
```

## 5.2 Issue Description

A useful description should explain the problem, expected behavior, and relevant details.

### Bug Report Template

```markdown
## Description

Explain the problem.

## Steps to Reproduce

1. Step one
2. Step two
3. Step three

## Expected Behavior

Explain what should happen.

## Actual Behavior

Explain what actually happens.

## Environment

- Operating System:
- Browser:
- Node.js Version:
- Application Version:

## Screenshots or Logs

Add relevant screenshots or error logs.
```

### Feature Request Template

```markdown
## Feature Description

Explain the feature you want to introduce.

## Problem It Solves

Explain why this feature is needed.

## Proposed Solution

Describe how the feature could work.

## Acceptance Criteria

- [ ] Requirement 1
- [ ] Requirement 2
- [ ] Requirement 3
```

**Best Practice:** Provide enough information for another developer to understand and reproduce the problem without repeatedly asking for clarification.

---

# 6. Assigning Issues to Developers

An Issue can be assigned to one or more developers.

Suppose your team has:

```text
Developer A → Frontend
Developer B → Backend
Developer C → Database
```

You create:

```text
Issue #15: Implement Login API
```

You assign it to Developer B.

### How to Assign an Issue

1. Open the Issue.
2. Find the **Assignees** section.
3. Click the assignment option.
4. Search for a GitHub username.
5. Select the developer.

Now the Issue displays the assigned developer.

### Example

```text
Issue #15

Title:
Implement Login API

Assignee:
Developer B

Status:
Open
```

### Why Are Assignees Useful?

They help answer:

- Who is working on this task?
- Who is responsible for fixing this bug?
- Who should provide updates?
- Who should be contacted about the implementation?

**Important:** Assigning an Issue does not automatically grant the assigned developer repository access.

---

# 7. Understanding GitHub Issue Labels

Labels help categorize and prioritize Issues.

You can create labels according to your team's requirements.

### Common Labels

| Label | Purpose |
|---|---|
| `bug` | Something is not working correctly |
| `feature` | New functionality |
| `enhancement` | Improvement to existing functionality |
| `documentation` | Documentation-related work |
| `question` | Question requiring discussion |
| `good first issue` | Suitable for beginners |
| `help wanted` | Additional help is welcome |
| `duplicate` | Issue already exists |
| `wontfix` | Issue will not be addressed |

### Example

Suppose you create:

```text
Issue #20: Dashboard displays incorrect totals
```

You assign:

```text
Labels:
bug
priority-high
```

Another Issue:

```text
Issue #21: Add dark mode
```

You assign:

```text
Labels:
feature
enhancement
```

### Creating Custom Labels

You can create custom labels for your project.

Example:

```text
priority-critical
priority-high
priority-medium
priority-low
frontend
backend
database
security
```

### How to Add Labels

1. Open the Issue.
2. Find the Labels section.
3. Click the label selector.
4. Select the required labels.

### Why Are Labels Important?

Suppose your repository contains 100 Issues.

Without labels, finding specific work becomes difficult.

With labels, you can filter Issues by:

- Bug.
- Feature.
- Priority.
- Component.
- Documentation.
- Security.

---

# 8. Understanding GitHub Milestones

A Milestone is used to group Issues and Pull Requests around a target or development goal.

For example, your Expense Tracker project has three releases:

```text
Version 1.0
Version 1.1
Version 2.0
```

You can create milestones for each release.

### Example

**Milestone: Version 1.0**

```text
Issues:

#1 User Registration
#2 User Login
#3 Expense Creation
#4 Expense Listing
#5 Database Setup
```

**Milestone: Version 1.1**

```text
Issues:

#6 Expense Editing
#7 Expense Deletion
#8 Monthly Reports
```

### Milestone Information

A milestone can contain:

| Field | Purpose |
|---|---|
| Title | Milestone name |
| Description | Goal of the milestone |
| Due Date | Target completion date |
| Open Issues | Issues not yet completed |
| Closed Issues | Completed Issues |
| Progress | Completion percentage |

### Example

```text
Milestone: Version 1.0

Total Issues: 10
Closed Issues: 7
Open Issues: 3

Progress: 70%
```

GitHub calculates milestone progress from its associated open and closed Issues and Pull Requests.

### Creating a Milestone

1. Open your repository.
2. Navigate to Issues.
3. Open Milestones.
4. Click **New milestone**.
5. Enter a title.
6. Add a description.
7. Optionally set a due date.
8. Create the milestone.

### Issue vs Milestone

| Issue | Milestone |
|---|---|
| Represents an individual task or problem | Groups related Issues and Pull Requests |
| Has its own description | Represents a broader goal |
| Can be assigned to developers | Helps track release or project progress |
| Can have labels | Tracks grouped work |

**Remember:** An Issue is a task; a Milestone is a group of related tasks toward a goal.

---

# 9. Issue Comments and Discussions

GitHub Issues provide a discussion area where developers can communicate.

Suppose an Issue says:

```text
Issue #25: Login API returns 500 error
```

A developer may ask:

```text
Does this happen with every account or only specific users?
```

Another developer may respond:

```text
The issue occurs only when the password contains special characters.
```

The team can discuss possible solutions directly inside the Issue.

### Benefits

- Keeps technical discussions in one place.
- Records decisions.
- Avoids scattered communication.
- Allows other developers to understand the problem.
- Provides context for future maintenance.

### Markdown in Comments

You can use Markdown in Issue comments.

Example:

```markdown
## Investigation

The issue appears to be related to password validation.

### Possible Solution

- Validate incoming credentials.
- Improve error handling.
- Add unit tests.

> We should avoid logging passwords.
```

GitHub renders the Markdown automatically.

---

# 10. Linking Issues With Pull Requests

This is one of the most important GitHub workflows.

Suppose you create:

```text
Issue #15: Implement Login API
```

A developer starts working on the Issue.

They create a branch:

```bash
git switch -c feature/login-api
```

After implementation, they commit:

```bash
git add .

git commit -m "feat: implement login API"
```

Push the branch:

```bash
git push -u origin feature/login-api
```

Now they create a Pull Request.

In the Pull Request description, they write:

```markdown
## Summary

Implemented the login API.

## Changes

- Added login endpoint.
- Added input validation.
- Added password verification.
- Added error handling.

Closes #15
```

When this Pull Request is merged into the repository's default branch, GitHub automatically closes Issue #15.

### Supported Closing Keywords

GitHub supports keywords such as:

```text
Closes #15
Fixes #15
Resolves #15
```

### Important

The automatic closing behavior works when the reference is recognized by GitHub and the associated Pull Request is merged into the repository's default branch.

If you merge a Pull Request into a different branch, the Issue may remain open.

---

# 11. Referencing Issues in Git Commits

You can reference an Issue number in a commit message.

Example:

```bash
git commit -m "feat: implement login API (#15)"
```

This creates a reference to Issue #15.

You can also write:

```bash
git commit -m "fix: resolve login validation bug"
```

Then include an Issue reference in the Pull Request description.

### Linking Issues Through Text

You can mention an Issue using:

```text
#15
```

For repositories in another account or organization, you can use:

```text
owner/repository#15
```

Example:

```text
company/expense-tracker#15
```

GitHub can recognize these references and create navigable links.

### Closing an Issue Through a Commit Message

You can use closing keywords in commit messages:

```bash
git commit -m "fix: resolve login bug, closes #15"
```

However, automatic closing behavior depends on where the commit reaches the repository's default branch.

For most team workflows, linking the Issue through the Pull Request description is easier to review and maintain.

---

# 12. Understanding GitHub Issue Templates

Issue Templates help standardize the information developers provide when creating Issues.

Without templates, developers may create incomplete bug reports.

Example:

```text
Title: Not working
Description: Login is broken.
```

This doesn't provide enough information to reproduce the problem.

An Issue Template can guide users to provide:

- Problem description.
- Steps to reproduce.
- Expected behavior.
- Actual behavior.
- Environment.
- Screenshots.
- Error logs.

### Types of Issue Templates

Common template categories include:

1. Bug Report.
2. Feature Request.
3. Documentation Improvement.
4. General Question.

### Example: Bug Report Template

A repository can contain:

```text
.github/
│
└── ISSUE_TEMPLATE/
    └── bug_report.md
```

Example `bug_report.md`:

```markdown
---
name: Bug Report
about: Report a problem in the application
title: "[BUG] "
labels: bug
assignees: ""
---

## Describe the Bug

Explain the problem.

## Steps to Reproduce

1.
2.
3.

## Expected Behavior

What should happen?

## Actual Behavior

What actually happens?

## Environment

- OS:
- Browser:
- Application Version:

## Screenshots

Add screenshots if available.
```

### What Does the YAML Front Matter Do?

The section between the `---` markers contains metadata.

Example:

```yaml
---
name: Bug Report
about: Report a problem
title: "[BUG] "
labels: bug
assignees: ""
---
```

It defines:
- Template name.
- Description.
- Default title.
- Default labels.
- Default assignees.

### Where Do Templates Go?

The conventional location is:

```text
.github/ISSUE_TEMPLATE/
```

For example:

```text
.github/
│
└── ISSUE_TEMPLATE/
    ├── bug_report.md
    ├── feature_request.md
    └── question.md
```

When users create Issues, GitHub can offer these templates.

---

# 13. Understanding GitHub Issue Forms

GitHub also supports Issue Forms.

Issue Forms provide a structured form-based interface for collecting information.

They use YAML configuration.

### Example: Bug Report Issue Form

File:

```text
.github/ISSUE_TEMPLATE/bug_report.yml
```

Example:

```yaml
name: Bug Report
description: Report a bug in the application
title: "[BUG] "
labels: ["bug"]

body:
  - type: markdown
    attributes:
      value: |
        Please provide enough information to reproduce the issue.

  - type: textarea
    id: description
    attributes:
      label: Bug Description
      description: Explain the problem.
      placeholder: Describe what happened.
    validations:
      required: true

  - type: textarea
    id: steps
    attributes:
      label: Steps to Reproduce
      description: Explain how to reproduce the bug.
    validations:
      required: true

  - type: textarea
    id: expected
    attributes:
      label: Expected Behavior
    validations:
      required: true

  - type: input
    id: version
    attributes:
      label: Application Version
      placeholder: 1.0.0
```

### Common Issue Form Field Types

| Field Type | Purpose |
|---|---|
| `markdown` | Display formatted information |
| `input` | Single-line text |
| `textarea` | Multiline text |
| `dropdown` | Select from options |
| `checkboxes` | Select one or more checkboxes |

### Issue Template vs Issue Form

| Feature | Markdown Issue Template | Issue Form |
|---|---|---|
| Format | Markdown | YAML |
| Interface | Pre-filled text editor | Structured form |
| Input fields | Mainly free-form text | Defined field types |
| Validation | Limited | Supports required-field validation |
| User experience | Flexible | More guided |

**Best Practice:** Use Issue Forms when you need structured and consistent information from contributors.

---

# 14. Managing Bugs and Feature Requests

Let's understand how professional teams use Issues.

Suppose your team is developing a Ludo game.

You discover these requirements:

```text
#1 Fix player movement bug
#2 Add sound effects
#3 Improve mobile responsiveness
#4 Fix incorrect winner detection
#5 Add game history
```

You can organize them with labels.

| Issue | Label | Priority |
|---|---|---|
| Fix player movement | bug | High |
| Add sound effects | feature | Medium |
| Improve responsiveness | enhancement | High |
| Fix winner detection | bug | Critical |
| Add game history | feature | Medium |

Now the project manager can assign work to developers.

### Bug Tracking Workflow

```text
Bug Discovered
      |
      v
Create GitHub Issue
      |
      v
Add Description
      |
      v
Assign Developer
      |
      v
Add Labels
      |
      v
Create Feature/Bugfix Branch
      |
      v
Fix the Bug
      |
      v
Create Pull Request
      |
      v
Code Review
      |
      v
Merge Pull Request
      |
      v
Issue Closed
```

### Feature Development Workflow

```text
Feature Requested
       |
       v
Create Issue
       |
       v
Discuss Requirements
       |
       v
Assign Developer
       |
       v
Implement Feature
       |
       v
Create Pull Request
       |
       v
Review and Test
       |
       v
Merge
       |
       v
Close Issue
```

---

# 15. GitHub Issues vs Pull Requests

These two features are related but have different purposes.

| Feature | GitHub Issues | Pull Requests |
|---|---|---|
| Main purpose | Track work | Propose code changes |
| Bug tracking | Yes | Not primarily |
| Feature planning | Yes | Not primarily |
| Code review | Not the primary function | Yes |
| Code changes | Not directly | Yes, through proposed branch changes |
| Discussion | Yes | Yes |
| Can be assigned | Yes | Yes |
| Can be linked | Yes | Yes |

### Example

You discover a bug.

First, create an Issue:

```text
Issue #20: Fix incorrect expense calculation
```

Then implement the fix and create a Pull Request:

```text
Pull Request #35: Correct expense calculation
```

The Pull Request references:

```text
Fixes #20
```

When merged into the default branch, Issue #20 can close automatically.

**Remember: Issue = What needs to be done? Pull Request = What code changes are being proposed?**

---

# 16. GitHub Issues vs GitHub Projects

GitHub Issues and GitHub Projects are related but different.

| Feature | Issues | Projects |
|---|---|---|
| Purpose | Track individual tasks | Organize and manage broader project work |
| Description | Detailed task or problem | Project-level organization |
| Assignees | Yes | Project items can have assignees |
| Labels | Yes | Can display and organize labels |
| Status tracking | Open or Closed | Custom workflows and statuses |
| Views | Issue lists | Table, board, roadmap, and other views |

### Example

Your Expense Tracker project has these Issues:

```text
#1 User Registration
#2 User Login
#3 Expense Creation
#4 Expense Editing
#5 Monthly Reports
```

You can organize them in a GitHub Project with statuses:

```text
Todo          In Progress          Done
------------------------------------------------
#5 Reports    #3 Creation          #1 Registration
#4 Editing                         #2 Login
```

We will explore GitHub Projects in Phase 32.

---

# 17. Practical Project: Create a Bug Tracking System

Let's create a practical Issue management workflow.

### Objective

Create and manage Issues for a Node.js Expense Tracker project.

### Step 1: Open Your Repository

Open your GitHub repository:

```text
github-learning
```

### Step 2: Create a Bug Issue

Title:

```text
[BUG] Expense total calculation is incorrect
```

Description:

```markdown
## Problem

The application calculates the total expense incorrectly.

## Steps to Reproduce

1. Add an expense of 100.
2. Add another expense of 200.
3. Open the dashboard.

## Expected Behavior

Total expense should be 300.

## Actual Behavior

Total expense displays 200.

## Environment

- Node.js
- JavaScript
```

Create the Issue.

### Step 3: Add Labels

Add:

```text
bug
priority-high
backend
```

### Step 4: Assign the Issue

Assign it to yourself or another developer.

### Step 5: Create a Milestone

Create:

```text
Version 1.0
```

Add your Issue to this milestone.

### Step 6: Create a Bug Fix Branch

Clone or open your local repository.

```bash
git switch main

git pull origin main

git switch -c bugfix/expense-total
```

### Step 7: Fix the Bug

Example:

```javascript
function calculateTotal(expenses) {
    return expenses.reduce((total, expense) => {
        return total + expense.amount;
    }, 0);
}

module.exports = calculateTotal;
```

### Step 8: Commit Changes

```bash
git add .

git commit -m "fix: correct expense total calculation"
```

### Step 9: Push Branch

```bash
git push -u origin bugfix/expense-total
```

### Step 10: Create Pull Request

Title:

```text
fix: correct expense total calculation
```

Description:

```markdown
## Summary

Fixed the expense total calculation.

## Changes

- Updated calculation logic.
- Added proper aggregation.
- Verified total with multiple expenses.

Fixes #1
```

Replace `#1` with the actual Issue number.

### Step 11: Merge Pull Request

After reviewing and merging the Pull Request into the default branch, verify that the linked Issue is closed automatically.

You have now completed a complete bug-tracking workflow.

---

# 18. Professional Issue Management Best Practices

Follow these practices when managing Issues.

1. Use descriptive titles.
2. Write clear problem descriptions.
3. Include steps to reproduce bugs.
4. Add screenshots and logs when useful.
5. Assign Issues to responsible developers.
6. Use meaningful labels.
7. Set priorities consistently.
8. Group related work into milestones.
9. Link related Pull Requests.
10. Close Issues when work is completed or no longer needed.
11. Avoid creating duplicate Issues.
12. Use templates for consistent reporting.
13. Keep discussions focused.
14. Update Issues when requirements change.
15. Review stale and outdated Issues periodically.

---

# 19. Common GitHub Issues Mistakes

| Mistake | Better Practice |
|---|---|
| Creating vague Issues | Use specific titles |
| Missing reproduction steps | Include clear steps |
| Assigning Issues to everyone | Assign clear responsibility |
| Using too many labels | Maintain a consistent label system |
| Forgetting milestones | Group release-related work |
| Duplicating Issues | Search existing Issues first |
| Leaving completed Issues open | Close completed work |
| Missing Pull Request references | Link relevant Issues and PRs |
| Exposing credentials in Issue logs | Redact sensitive information |
| Creating overly large Issues | Break complex work into smaller tasks |

---

# 20. Interview Questions and Answers

### Q1. What are GitHub Issues?

GitHub Issues are used to track bugs, feature requests, improvements, tasks, and discussions within a repository.

### Q2. Why are GitHub Issues used?

They help teams organize work, assign responsibilities, track progress, and maintain discussions about project requirements and problems.

### Q3. How do you create a GitHub Issue?

Open the repository, navigate to Issues, click New Issue, enter a title and description, and submit it.

### Q4. What is an Issue label?

A label is a category assigned to an Issue, such as `bug`, `feature`, `documentation`, or `priority-high`.

### Q5. What is a GitHub milestone?

A milestone groups related Issues and Pull Requests around a development goal or release.

### Q6. What is the difference between an Issue and a Milestone?

An Issue represents an individual task or problem. A Milestone groups related Issues and Pull Requests.

### Q7. What is an Issue assignee?

An assignee is the developer responsible for working on an Issue.

### Q8. What is an Issue template?

An Issue template provides a predefined structure that guides users when creating Issues.

### Q9. What is an Issue Form?

An Issue Form is a structured YAML-based form that collects information using fields such as text inputs, textareas, dropdowns, and checkboxes.

### Q10. What is the difference between an Issue template and an Issue Form?

An Issue template generally provides a pre-filled Markdown editor, while an Issue Form provides structured fields and validation.

### Q11. How can a Pull Request close an Issue automatically?

Use a supported keyword followed by the Issue reference, such as:

```text
Fixes #15
```

When the associated Pull Request is merged into the default branch, GitHub can close the Issue.

### Q12. Can we reference an Issue in a commit message?

Yes.

```bash
git commit -m "fix: resolve login bug (#15)"
```

### Q13. What is the difference between Issues and Pull Requests?

Issues track work and problems. Pull Requests propose code changes for review and merging.

### Q14. Can GitHub Issues be used for project management?

Yes. Issues can be assigned, labeled, organized into milestones, and integrated with GitHub Projects.

### Q15. What is the purpose of Issue comments?

Issue comments allow developers to discuss problems, share information, and document decisions.

---

# 21. Knowledge Check

Try answering these questions without referring to the notes.

1. What are GitHub Issues?
2. Why are Issues important in software development?
3. What types of work can be tracked using Issues?
4. How do you create a new Issue?
5. What information should a good bug report contain?
6. What is an Issue assignee?
7. What are GitHub labels?
8. Give five examples of commonly used Issue labels.
9. What is a GitHub milestone?
10. What is the difference between an Issue and a Milestone?
11. What is the purpose of Issue comments?
12. What is an Issue template?
13. Where should Issue templates be stored?
14. What is an Issue Form?
15. What is the difference between an Issue template and an Issue Form?
16. How can you link an Issue with a Pull Request?
17. What does `Closes #15` mean?
18. When does GitHub automatically close a linked Issue?
19. What is the difference between GitHub Issues and Pull Requests?
20. What is the difference between GitHub Issues and Projects?
21. How can you track a bug from discovery to resolution?
22. Why should Issues have descriptive titles?
23. Why should duplicate Issues be avoided?
24. Explain a professional Issue management workflow.

---

# 22. Final Revision

| Topic | Key Point |
|---|---|
| GitHub Issues | Track tasks, bugs, and feature requests |
| Issue Title | Short description |
| Issue Description | Detailed explanation |
| Assignee | Responsible developer |
| Labels | Categorize Issues |
| Milestone | Group related Issues and PRs |
| Comments | Discuss and document decisions |
| Issue Template | Predefined Markdown structure |
| Issue Form | Structured YAML-based form |
| Bug Report | Describes a software defect |
| Feature Request | Proposes new functionality |
| `#15` | References Issue number 15 |
| `Closes #15` | Can automatically close Issue 15 when its PR is merged into the default branch |
| Pull Request | Proposes code changes |
| GitHub Projects | Organizes and manages broader project work |

## Phase 31 Completed

You now understand:

- What GitHub Issues are.
- How to create and manage Issues.
- How to write professional bug reports.
- How to assign developers.
- How to use labels and milestones.
- How to use Issue comments.
- How to create Issue templates and Issue Forms.
- How to link Issues with Pull Requests.
- How to manage bugs and feature requests.

---

## Next Phase: Phase 32 – GitHub Projects

Topics we will cover:

1. What is GitHub Projects?
2. Why project management is needed.
3. GitHub Projects vs GitHub Issues.
4. Creating a GitHub Project.
5. Understanding Project views.
6. Table view.
7. Board view.
8. Roadmap view.
9. Managing project items.
10. Custom fields.
11. Status fields.
12. Priority fields.
13. Assignees and dates.
14. Filters and sorting.
15. Project workflows and automation.
16. Linking Issues and Pull Requests.
17. Creating a Kanban board.
18. Practical project management exercise.
19. Interview questions.

**Next: Phase 32 – GitHub Projects.**