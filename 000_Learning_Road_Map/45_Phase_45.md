# Phase 45: GitLab Issues and Boards – Complete Learning Guide

In Phase 44, we learned GitLab Merge Requests, code reviews, approvals, inline comments, suggestions, merge conflicts, merge strategies, and professional code integration workflows.

Now we will learn **GitLab Issues and Boards**.

These features help development teams plan, organize, assign, and track their work.

Suppose you are developing a Next.js Expense Tracker application.

Your team needs to manage tasks such as:

- Implement user authentication.
- Fix expense calculation bugs.
- Create an expense dashboard.
- Add monthly reports.
- Improve API performance.
- Write unit tests.

GitLab Issues and Boards help you manage these tasks systematically.

## Topics Covered

1. Understanding GitLab Issues.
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

---

# 1. Understanding GitLab Issues

A **GitLab Issue** is a work item used to track tasks, bugs, feature requests, improvements, and other development activities.

Issues help teams organize work and track its progress.

### Simple Definition

A GitLab Issue represents a specific task, problem, or requirement that needs attention.

### Example

Suppose a user reports a problem in your Expense Tracker application.

```text
Issue #42

Title:
Expense calculation is incorrect.

Description:
The total expense amount is incorrect
when multiple categories are selected.
```

You can create an Issue for this problem and assign it to a developer.

### What Can GitLab Issues Track?

| Issue Type | Example |
|---|---|
| Bug | Login functionality is not working |
| Feature | Add expense categories |
| Enhancement | Improve dashboard performance |
| Task | Write API documentation |
| Refactoring | Refactor authentication service |
| Testing | Add unit tests for expense calculation |

### Why Are Issues Important?

Issues help teams:

- Track bugs.
- Plan features.
- Assign responsibilities.
- Discuss technical problems.
- Prioritize tasks.
- Monitor development progress.
- Maintain project history.

### Issue Workflow

```text
        Issue Created
              |
              v
       Assign Developer
              |
              v
       Developer Starts
              |
              v
        Implements Fix
              |
              v
       Creates Merge Request
              |
              v
        Code Review
              |
              v
            Merge
              |
              v
        Issue Closed
```

---

# 2. Creating a GitLab Issue

Let's create an Issue for your Expense Tracker application.

### Step 1: Open Your GitLab Project

Navigate to:

```text
expense-tracker
```

### Step 2: Open Issues

Select:

```text
Plan → Issues
```

The exact navigation label may vary across GitLab versions.

### Step 3: Create a New Issue

Select:

```text
New issue
```

### Step 4: Enter Issue Details

Example:

| Field | Value |
|---|---|
| Title | Implement expense categories |
| Description | Add support for expense categories |
| Assignee | Backend Developer |
| Labels | feature, backend |
| Milestone | Version 1.0 |
| Due Date | 2026-12-05 |

### Step 5: Create Issue

Click:

```text
Create issue
```

GitLab creates the Issue and assigns it a unique identifier.

Example:

```text
Issue #42
```

### Important

An Issue number identifies the Issue within its project.

You can reference it in comments, commits, and Merge Requests.

---

# 3. Understanding Issue Descriptions

An Issue description explains the problem or task.

A good description helps developers understand exactly what needs to be done.

### Example: Bug Report

```markdown
# Bug: Expense Calculation Is Incorrect

## Problem

The total expense amount is incorrect
when multiple categories are selected.

## Steps to Reproduce

1. Open Expense Dashboard.
2. Select multiple categories.
3. Apply the filter.
4. Check the total amount.

## Expected Result

The application should calculate the
correct total expense amount.

## Actual Result

The displayed total is incorrect.

## Environment

- Browser: Chrome
- Application: Expense Tracker
```

### Example: Feature Request

```markdown
# Feature: Expense Categories

## Objective

Allow users to organize expenses by category.

## Requirements

- Add expense category.
- Edit expense category.
- Delete expense category.
- Filter expenses by category.

## Acceptance Criteria

- Users can create categories.
- Users can assign categories to expenses.
- Categories appear in the expense dashboard.
```

### What Are Acceptance Criteria?

Acceptance criteria are conditions that must be satisfied for a task to be considered complete.

Example:

```text
1. User can add an expense.
2. User can select a category.
3. Expense is saved successfully.
4. Expense appears in the expense list.
```

### Why Are Acceptance Criteria Important?

They remove ambiguity.

Without acceptance criteria, developers may implement a feature differently from what the product team expects.

---

# 4. Understanding Issue Assignments

GitLab allows you to assign Issues to users.

An assignee is the person responsible for working on an Issue.

### Example

Your Expense Tracker team has:

| Developer | Responsibility |
|---|---|
| Developer A | Backend |
| Developer B | Frontend |
| Developer C | Testing |
| Developer D | DevOps |

Suppose you create:

```text
Issue #50

Implement Expense API
```

You assign it to Developer A.

Developer A becomes responsible for implementing the task.

### Assignment Workflow

```text
Issue Created
      |
      v
Select Assignee
      |
      v
Developer Receives Notification
      |
      v
Developer Works on Issue
      |
      v
Issue Progress Updated
```

### Multiple Assignees

GitLab supports multiple assignees in applicable configurations.

This is useful when multiple people share responsibility for a task.

### Why Are Assignments Important?

- Clarify responsibility.
- Prevent duplicate work.
- Improve accountability.
- Help project managers track workload.

### Important

An Issue assignee is not necessarily the same as a Merge Request reviewer.

An assignee is responsible for the Issue, while a reviewer examines proposed code changes.

---

# 5. Understanding GitLab Labels

Labels help categorize and organize Issues and Merge Requests.

A label is a tag associated with a work item.

### Example Labels

```text
bug
feature
enhancement
documentation
backend
frontend
high-priority
low-priority
security
testing
```

### Why Use Labels?

Suppose your project has 100 Issues.

Without labels, it may be difficult to identify which Issues are bugs, features, or backend tasks.

Labels make filtering and organization easier.

### Example

| Issue | Labels |
|---|---|
| Fix login error | bug, backend |
| Add dashboard | feature, frontend |
| Improve API speed | enhancement, backend |
| Update README | documentation |
| Fix password validation | bug, security |

### Creating Labels

General workflow:

1. Open your GitLab project.
2. Navigate to the label management section.
3. Select New label.
4. Enter the label name.
5. Choose a color if available.
6. Save the label.

### Applying Labels

Open an Issue.

Select the appropriate labels.

Example:

```text
Issue #42

Labels:
bug
backend
high-priority
```

### Scoped Labels

GitLab supports scoped labels.

A scoped label uses a naming convention:

```text
scope::value
```

Example:

```text
priority::high
priority::medium
priority::low
```

Another example:

```text
team::backend
team::frontend
```

Scoped labels help maintain consistent categories.

### Regular vs Scoped Labels

| Regular Label | Scoped Label |
|---|---|
| `bug` | `priority::high` |
| `backend` | `team::backend` |
| `documentation` | `status::in-progress` |

Scoped labels can help manage mutually exclusive categories because applying another label with the same scope can replace the existing one.

---

# 6. Understanding GitLab Milestones

A milestone is used to group related Issues and Merge Requests around a target goal or release.

For example, suppose you are preparing Expense Tracker version 1.0.

You need to complete:

- User authentication.
- Expense management.
- Dashboard.
- Reports.
- Testing.

You can create a milestone:

```text
Version 1.0
```

Then associate the relevant Issues and Merge Requests with it.

### Milestone Structure

```text
Version 1.0
     |
     +---- Authentication
     |
     +---- Expense Management
     |
     +---- Dashboard
     |
     +---- Reports
     |
     +---- Testing
```

### Creating a Milestone

General workflow:

1. Open your project or Group.
2. Navigate to Milestones.
3. Select New milestone.
4. Enter the milestone title.
5. Add a description.
6. Configure start and due dates if available.
7. Save.

### Example

| Field | Value |
|---|---|
| Title | Version 1.0 |
| Description | First stable release |
| Start Date | 2026-11-26 |
| Due Date | 2026-12-20 |

### Why Are Milestones Useful?

They help teams:

- Organize release work.
- Track completion.
- Monitor deadlines.
- Group related tasks.
- Plan project delivery.

### Milestone vs Issue

| Milestone | Issue |
|---|---|
| Groups related work items | Represents an individual task |
| Often associated with a release or goal | Represents a bug, feature, or task |
| Tracks overall progress | Tracks specific work |

---

# 7. Understanding Issue Due Dates

A due date represents the expected completion date of an Issue.

Example:

```text
Issue #42

Title:
Implement expense filtering

Due Date:
2026-12-05
```

The developer should aim to complete the task by that date.

### Why Use Due Dates?

- Track deadlines.
- Plan work.
- Identify overdue tasks.
- Coordinate releases.
- Manage dependencies.

### Example

Suppose your project contains:

| Issue | Due Date |
|---|---|
| Authentication API | December 1 |
| Expense API | December 5 |
| Dashboard | December 10 |
| Reports | December 15 |

This helps the project manager coordinate development.

### Important

A due date does not automatically mean that an Issue will be closed when that date arrives.

It is a planning and tracking mechanism.

---

# 8. Understanding Issue Relationships

Sometimes Issues are related to one another.

For example, you cannot implement the Expense Dashboard until the Expense API is ready.

GitLab provides Issue relationship features.

Depending on the GitLab version and configuration, relationships can include:

- Blocks.
- Is blocked by.
- Relates to.

### Example

Suppose:

```text
Issue #10:
Create Expense API
```

And:

```text
Issue #11:
Create Expense Dashboard
```

The dashboard depends on the API.

You can establish:

```text
Issue #10
    |
    | Blocks
    v
Issue #11
```

### Common Relationships

| Relationship | Meaning |
|---|---|
| Blocks | This Issue prevents another Issue from progressing |
| Is blocked by | Another Issue must be completed first |
| Relates to | The Issues are connected |

### Why Are Relationships Useful?

They help teams understand dependencies.

For example:

- Backend API must be completed before frontend integration.
- Database migration must finish before deployment.
- Authentication must be implemented before protected dashboard development.

### Important

Issue relationships communicate dependencies, but they do not automatically implement or enforce the dependency in your application.

---

# 9. Understanding Issue Discussions

GitLab Issues provide a discussion area.

Team members can communicate about the task directly inside the Issue.

### Example

Issue:

```text
Implement expense filtering.
```

Developer A:

```text
Should filtering support date ranges?
```

Product Manager:

```text
Yes. Users should be able to select a start
date and an end date.
```

Developer B:

```text
I will include category filtering as well.
```

### Why Are Discussions Useful?

- Keep communication connected to the task.
- Preserve decisions.
- Avoid losing information in external chats.
- Allow multiple developers to collaborate.
- Provide project history.

### Best Practices

1. Keep discussions relevant.
2. Explain technical decisions.
3. Avoid unnecessary comments.
4. Summarize important decisions.
5. Update the Issue description when requirements change.

---

# 10. Understanding GitLab Issue Templates

Issue templates provide predefined structures for creating Issues.

They help standardize bug reports and feature requests.

Suppose different developers create Issues.

Without templates, everyone may write descriptions differently.

One developer may include reproduction steps, while another may forget them.

Templates solve this problem.

### Example: Bug Report Template

GitLab supports project Issue templates stored in:

```text
.gitlab/issue_templates/
```

Create:

```text
.gitlab/issue_templates/Bug Report.md
```

Add:

```markdown
# Bug Report

## Description

Describe the problem.

## Steps to Reproduce

1.
2.
3.

## Expected Result

What should happen?

## Actual Result

What actually happens?

## Environment

- Browser:
- Operating System:
- Application Version:

## Screenshots

Add screenshots if necessary.
```

### Example: Feature Request Template

Create:

```text
.gitlab/issue_templates/Feature Request.md
```

Add:

```markdown
# Feature Request

## Objective

Describe the feature.

## Problem

What problem does this feature solve?

## Proposed Solution

Explain the expected implementation.

## Acceptance Criteria

- [ ] Requirement 1
- [ ] Requirement 2
- [ ] Requirement 3

## Additional Information

Add relevant details.
```

### How Do Templates Help?

- Standardize Issues.
- Improve reporting quality.
- Save time.
- Reduce missing information.
- Help developers understand requirements.

### Important

Issue templates are different from Merge Request templates.

Merge Request templates use a separate directory:

```text
.gitlab/merge_request_templates/
```

---

# 11. Understanding Confidential Issues

GitLab supports confidential Issues.

A confidential Issue is visible only to users who have the appropriate access.

### Example

Suppose a developer discovers a security vulnerability.

Creating an ordinary public Issue might expose sensitive information.

Instead, the team can use a confidential Issue where supported and permitted.

### Confidential Issue Use Cases

- Security vulnerabilities.
- Sensitive bugs.
- Private customer information.
- Internal incidents.
- Confidential business requirements.

### Confidential vs Normal Issue

| Normal Issue | Confidential Issue |
|---|---|
| Visibility follows normal project access rules | Access is restricted to eligible users |
| Suitable for ordinary project tasks | Suitable for sensitive discussions |
| Can be visible to broader project audiences | Limited visibility |

### Important

Confidential Issues are not a replacement for a secure vulnerability reporting process.

Avoid placing passwords, API keys, private keys, or unnecessary personal data in Issue descriptions.

---

# 12. Understanding Issue Weights

Issue weights help estimate the relative effort required to complete a task.

For example:

| Issue | Weight |
|---|---:|
| Fix button styling | 1 |
| Add expense filtering | 3 |
| Implement authentication | 5 |
| Build reporting module | 8 |

A higher weight generally represents greater estimated effort.

### Why Use Weights?

- Estimate workload.
- Compare task complexity.
- Support sprint planning.
- Monitor team capacity.

### Example

Suppose your team has:

```text
Developer A:
Total Assigned Weight = 12

Developer B:
Total Assigned Weight = 8

Developer C:
Total Assigned Weight = 15
```

The project manager can use this information to review workload distribution.

### Important

Issue weights are not exact time estimates.

A weight of 5 does not automatically mean five hours or five days.

It represents relative effort according to the team's estimation system.

Availability of Issue weights can depend on GitLab subscription and configuration.

---

# 13. Understanding GitLab Issue Boards

Now let's move to one of the most important concepts in this phase.

An **Issue Board** is a visual interface for managing Issues.

It allows teams to see work items as cards organized into columns or lists.

### Simple Definition

An Issue Board is a visual representation of project tasks and their workflow status.

### Example

Suppose your Expense Tracker project has these tasks:

- Implement authentication.
- Create expense API.
- Build dashboard.
- Fix login bug.
- Write unit tests.

Instead of viewing these Issues as a simple list, you can organize them into a board.

```text
+-------------+-------------+-------------+-------------+
|   To Do     | In Progress |  Review     |    Done     |
+-------------+-------------+-------------+-------------+
| Auth API    | Dashboard   | Expense API | Login Fix   |
| Unit Tests  |             |             |             |
+-------------+-------------+-------------+-------------+
```

Each card represents an Issue.

### Why Use Issue Boards?

- Visualize project progress.
- Track task status.
- Identify bottlenecks.
- Organize team work.
- Support Agile development.

---

# 14. Understanding Kanban Boards

Kanban is a workflow management method that visualizes work as it moves through stages.

A Kanban board commonly contains columns such as:

```text
Backlog
   |
   v
To Do
   |
   v
In Progress
   |
   v
Review
   |
   v
Done
```

### Example

Your Expense Tracker team uses:

| Backlog | To Do | In Progress | Review | Done |
|---|---|---|---|---|
| Export PDF | Auth API | Dashboard | Expense API | Login Fix |
| Dark Mode | Reports | | | |

### How Kanban Works

1. Add tasks to the board.
2. Prioritize tasks.
3. Move tasks into To Do.
4. Developers start working.
5. Move tasks into In Progress.
6. Submit work for review.
7. Move completed work into Done.

### What Is WIP?

WIP stands for **Work in Progress**.

It refers to tasks that have started but are not yet completed.

Kanban teams often use WIP limits to prevent too many tasks from being worked on simultaneously.

### Example

Suppose your team sets:

```text
In Progress WIP Limit = 3
```

This means the team aims to have no more than three tasks actively in progress.

### Why Are WIP Limits Useful?

They help:

- Reduce multitasking.
- Improve focus.
- Identify bottlenecks.
- Encourage task completion.
- Improve workflow predictability.

### Important

A Kanban board focuses on continuous flow rather than requiring fixed-length sprints.

---

# 15. Understanding Scrum Boards

Scrum is an Agile framework that organizes work into fixed-length iterations called Sprints.

A Scrum team typically plans work for a defined period.

For example:

```text
Sprint Duration: 2 Weeks
```

The team selects Issues for the Sprint and works toward a Sprint Goal.

### Example Sprint

```text
Sprint 1

Goal:
Complete Expense Management

Tasks:
- Expense API
- Expense Model
- Expense Form
- Expense Validation
- Expense Tests
```

### Scrum Workflow

```text
Product Backlog
       |
       v
Sprint Planning
       |
       v
Sprint Backlog
       |
       v
Development
       |
       v
Daily Scrum
       |
       v
Sprint Review
       |
       v
Sprint Retrospective
       |
       v
Next Sprint
```

### Important Scrum Events

| Event | Purpose |
|---|---|
| Sprint Planning | Select work and define the Sprint Goal |
| Daily Scrum | Inspect progress and adapt the plan |
| Sprint Review | Inspect the Sprint outcome |
| Sprint Retrospective | Identify improvements for the next Sprint |

### GitLab Support

GitLab provides planning and work-management features that can support Scrum workflows.

Depending on your GitLab configuration, you can use:

- Issues.
- Milestones.
- Iterations.
- Issue Boards.
- Epics, where available.

### Kanban vs Scrum

| Kanban | Scrum |
|---|---|
| Continuous workflow | Fixed-length Sprints |
| No required Sprint structure | Work organized into Sprints |
| Focuses on flow | Focuses on Sprint Goals |
| WIP limits commonly used | Sprint capacity and commitment commonly used |
| Work can enter continuously | Work is planned for each Sprint |

**Important:** An Issue Board is not automatically a Scrum Board. The board is a visualization tool; Scrum is a broader framework involving roles, events, and artifacts.

---

# 16. Understanding Board Lists and Columns

An Issue Board contains lists or columns that represent different categories or workflow stages.

For example:

```text
Open
To Do
In Progress
Review
Closed
```

### Example Board

```text
+-------------+-------------+-------------+-------------+
|   To Do     | In Progress |   Review    |    Closed   |
+-------------+-------------+-------------+-------------+
| Issue #10   | Issue #12   | Issue #15   | Issue #8    |
| Issue #11   | Issue #13   |             | Issue #9    |
| Issue #14   |             |             |             |
+-------------+-------------+-------------+-------------+
```

### How Are Lists Created?

GitLab Issue Boards can organize Issues using supported list types, including:

- Open and closed state lists.
- Label-based lists.
- Assignee-based lists.
- Milestone-based lists, where supported.

The exact board list capabilities depend on the GitLab version and subscription.

### Example Label-Based Workflow

Create labels:

```text
status::todo
status::in-progress
status::review
```

Then create corresponding board lists using those labels.

### Why Use Label-Based Lists?

They allow teams to represent custom workflows.

For example:

```text
status::todo
status::in-progress
status::review
status::done
```

---

# 17. Moving Issues Between Columns

One of the most useful features of Issue Boards is moving cards between lists.

Suppose your Issue Board looks like this:

```text
To Do          In Progress       Review        Done

Expense API    Dashboard         Auth API      Login Fix
```

A developer starts working on Expense API.

You move its card from:

```text
To Do
```

to:

```text
In Progress
```

After implementation, the Issue moves to:

```text
Review
```

After successful review and completion, it moves to:

```text
Done
```

### Workflow

```text
To Do
  |
  v
In Progress
  |
  v
Review
  |
  v
Done
```

### What Happens Internally?

When moving an Issue between label-based lists, GitLab can update the Issue's labels accordingly.

For example:

Before:

```text
status::todo
```

After:

```text
status::in-progress
```

### Important

Moving an Issue to a board's Done column does not necessarily mean the Issue is closed.

For example, a label-based `status::done` column can contain an Issue that is still technically open.

The Issue's open/closed state and its workflow label are separate concepts.

---

# 18. Understanding Issue Filtering

As projects grow, the number of Issues increases.

GitLab provides filters to find relevant Issues.

### Common Filtering Options

You can filter by:

- Assignee.
- Author.
- Labels.
- Milestone.
- State.
- Confidentiality.
- Search terms.
- Other available project attributes.

### Example

Suppose you want to find all backend bugs assigned to Developer A.

You can filter using:

```text
Assignee: Developer A

Label: backend

Label: bug

State: Open
```

### Why Is Filtering Useful?

It helps developers:

- Find assigned tasks.
- Identify high-priority bugs.
- Track incomplete work.
- Prepare Sprint planning.
- Monitor project progress.

### Example Use Cases

**Use Case 1: Find My Tasks**

Filter:

```text
Assignee: Me
State: Open
```

**Use Case 2: Find High-Priority Bugs**

Filter:

```text
Label: bug
Label: priority::high
State: Open
```

**Use Case 3: Find Backend Tasks**

Filter:

```text
Label: team::backend
```

---

# 19. Understanding Team Workflows

Now let's combine Issues, Labels, Milestones, and Boards.

Suppose your Expense Tracker team follows this process.

### Step 1: Product Manager Creates Issues

```text
Issue #1: Implement Authentication

Issue #2: Create Expense API

Issue #3: Build Dashboard

Issue #4: Add Monthly Reports

Issue #5: Write Unit Tests
```

### Step 2: Apply Labels

```text
Issue #1:
feature, backend, priority::high

Issue #2:
feature, backend

Issue #3:
feature, frontend

Issue #4:
feature, frontend

Issue #5:
testing
```

### Step 3: Assign Developers

| Issue | Assignee |
|---|---|
| Authentication | Developer A |
| Expense API | Developer A |
| Dashboard | Developer B |
| Reports | Developer B |
| Unit Tests | Developer C |

### Step 4: Create Milestone

```text
Version 1.0
```

Assign all relevant Issues to it.

### Step 5: Add Issues to Board

```text
To Do
   |
   +---- Authentication
   +---- Expense API
   +---- Dashboard
   +---- Reports
   +---- Unit Tests
```

### Step 6: Developers Start Working

As development progresses, Issues move through the board.

### Step 7: Create Merge Requests

Each developer creates Merge Requests for completed work.

### Step 8: Close Issues

Once the corresponding work is merged and completed, Issues are closed.

### Complete Workflow

```text
         Product Planning
                |
                v
          Create Issues
                |
                v
          Add Labels
                |
                v
         Assign Developers
                |
                v
        Create Milestone
                |
                v
          Issue Board
                |
                v
          Development
                |
                v
         Merge Requests
                |
                v
           Code Review
                |
                v
              Merge
                |
                v
          Close Issues
```

---

# 20. Linking Issues With Merge Requests

This is an important concept because it connects project planning with actual code changes.

Suppose you have:

```text
Issue #42

Implement expense filtering.
```

A developer creates:

```text
feature/expense-filtering
```

After implementation, they create a Merge Request.

Description:

```text
Implemented expense filtering.

Features:
- Filter by category.
- Filter by date.
- Filter by amount.

Closes #42
```

When the Merge Request is merged into the project's default branch, GitLab can automatically close Issue #42.

### Benefits

- Connects tasks to code.
- Improves traceability.
- Reduces manual Issue management.
- Helps track completed work.
- Preserves development history.

### Important

The closing keyword must be used in a context where GitLab recognizes it for automatic Issue closure.

---

# 21. Practical Project: Build an Expense Tracker Issue Board

Now let's perform a practical exercise.

### Objective

Create a complete task management workflow for your Expense Tracker application.

## Step 1: Create Issues

Create these five Issues:

| Issue | Title |
|---|---|
| #1 | Implement Authentication |
| #2 | Create Expense API |
| #3 | Build Expense Dashboard |
| #4 | Implement Monthly Reports |
| #5 | Write Unit Tests |

## Step 2: Create Labels

Create:

```text
bug
feature
backend
frontend
testing
priority::high
priority::medium
status::todo
status::in-progress
status::review
status::done
```

## Step 3: Assign Labels

| Issue | Labels |
|---|---|
| Authentication | feature, backend, priority::high |
| Expense API | feature, backend |
| Dashboard | feature, frontend |
| Monthly Reports | feature, frontend |
| Unit Tests | testing |

## Step 4: Assign Developers

| Issue | Assignee |
|---|---|
| Authentication | Backend Developer |
| Expense API | Backend Developer |
| Dashboard | Frontend Developer |
| Monthly Reports | Frontend Developer |
| Unit Tests | QA Engineer |

## Step 5: Create Milestone

Create:

```text
Version 1.0
```

Assign all five Issues to the milestone.

## Step 6: Create Issue Board

Create board lists:

```text
To Do
In Progress
Review
Done
```

Use the appropriate labels to represent the workflow.

## Step 7: Move Issues

Initially:

```text
To Do:
- Authentication
- Expense API
- Dashboard
- Monthly Reports
- Unit Tests
```

After development starts:

```text
In Progress:
- Authentication
- Expense API
```

After implementation:

```text
Review:
- Authentication
```

After approval and completion:

```text
Done:
- Authentication
```

## Step 8: Create Merge Requests

For completed tasks:

1. Create feature branches.
2. Implement the functionality.
3. Commit changes.
4. Push branches.
5. Create Merge Requests.
6. Link the corresponding Issues.
7. Get reviews.
8. Merge the changes.

### Expected Result

You have created a basic project management workflow using GitLab Issues, Labels, Milestones, and Issue Boards.

---

# 22. GitLab Issues and Boards Best Practices

| Practice | Explanation |
|---|---|
| Write clear Issue titles | Make tasks understandable |
| Include acceptance criteria | Define completion requirements |
| Assign responsibility | Avoid unclear ownership |
| Use meaningful labels | Categorize work |
| Use milestones | Organize release work |
| Set realistic due dates | Manage deadlines |
| Define Issue relationships | Track dependencies |
| Use Issue templates | Standardize reporting |
| Use confidential Issues appropriately | Protect sensitive information |
| Use Issue weights carefully | Estimate relative effort |
| Maintain Issue Boards | Visualize project progress |
| Use WIP limits | Reduce excessive multitasking |
| Link Issues with MRs | Maintain traceability |
| Close completed Issues | Keep work tracking accurate |

---

# 23. Interview Questions and Answers

### Q1. What is a GitLab Issue?

A GitLab Issue is a work item used to track bugs, features, tasks, improvements, and other project activities.

### Q2. Why do we use GitLab Issues?

They help organize work, assign responsibilities, discuss requirements, and track progress.

### Q3. What is an Issue description?

It explains the problem, task, requirements, and expected outcome.

### Q4. What are acceptance criteria?

Acceptance criteria are conditions that must be satisfied for a task to be considered complete.

### Q5. What is an Issue assignee?

An assignee is the person responsible for working on an Issue.

### Q6. What are GitLab labels?

Labels are tags used to categorize and organize Issues and Merge Requests.

### Q7. What are scoped labels?

Scoped labels use a `scope::value` naming convention to organize mutually exclusive categories.

### Q8. What is a milestone?

A milestone groups related Issues and Merge Requests around a target goal or release.

### Q9. What is an Issue due date?

A due date represents the expected completion date of an Issue.

### Q10. What are Issue relationships?

They describe connections and dependencies between Issues, such as Blocks, Is blocked by, and Relates to.

### Q11. What are Issue discussions?

They are conversations between team members inside an Issue.

### Q12. What are Issue templates?

Issue templates provide predefined structures for creating consistent Issues.

### Q13. Where are GitLab Issue templates stored?

In the project repository's:

```text
.gitlab/issue_templates/
```

directory.

### Q14. What is a confidential Issue?

A confidential Issue is visible only to users with the appropriate access.

### Q15. What are Issue weights?

Issue weights estimate the relative effort required to complete tasks.

### Q16. What is a GitLab Issue Board?

An Issue Board is a visual interface for organizing Issues into lists or columns.

### Q17. What is Kanban?

Kanban is a workflow management method that visualizes work and emphasizes continuous flow.

### Q18. What is WIP?

WIP stands for Work in Progress. It represents work that has started but is not completed.

### Q19. What is a Scrum board?

A Scrum board is a visual representation of work organized around a Scrum workflow, usually involving Sprints and a Sprint Backlog.

### Q20. What is the difference between Kanban and Scrum?

Kanban emphasizes continuous flow, while Scrum organizes work into fixed-length Sprints.

### Q21. What are Issue Board lists?

They are columns used to organize Issues according to their state, labels, or other supported attributes.

### Q22. What happens when an Issue moves between label-based lists?

Its labels can be updated to reflect the new workflow category.

### Q23. Does moving an Issue to a Done column automatically close it?

Not necessarily. A label-based Done column can contain an Issue that is still open.

### Q24. How do you filter Issues?

You can filter by assignee, author, labels, milestones, state, and other supported attributes.

### Q25. How do you link an Issue with a Merge Request?

Use closing keywords such as `Closes #42`, `Fixes #42`, or `Resolves #42`.

### Q26. What happens when a linked Merge Request is merged?

GitLab can automatically close the referenced Issue when the closing keyword applies to the default branch.

### Q27. What is the difference between an Issue and a Milestone?

An Issue represents an individual work item, while a Milestone groups related work toward a target goal.

### Q28. What is the difference between an Issue Board and an Issue List?

An Issue List displays work items in a list format, while an Issue Board visualizes them as cards organized into columns.

---

# 24. Knowledge Check

Try answering these questions without referring to the notes.

1. What is a GitLab Issue?
2. What types of work can Issues track?
3. How do you create a GitLab Issue?
4. What information should a good Issue description contain?
5. What are acceptance criteria?
6. What is an Issue assignee?
7. What is the difference between an assignee and a reviewer?
8. What are GitLab labels?
9. What are scoped labels?
10. What is a milestone?
11. What is the difference between an Issue and a Milestone?
12. What is an Issue due date?
13. What are Issue relationships?
14. Explain Blocks, Is blocked by, and Relates to.
15. What are Issue discussions?
16. What are Issue templates?
17. Where are Issue templates stored?
18. What is a confidential Issue?
19. What are Issue weights?
20. What is an Issue Board?
21. What is Kanban?
22. What is Scrum?
23. What is the difference between Kanban and Scrum?
24. What does WIP mean?
25. What are board lists?
26. How can labels be used to create workflow columns?
27. Does moving an Issue to a Done column automatically close it?
28. How do you filter Issues?
29. How do you link an Issue to a Merge Request?
30. Explain a complete GitLab Issue management workflow.

---

# 25. Final Revision

| Topic | Key Point |
|---|---|
| Issue | Tracks a task, bug, or feature |
| Issue Description | Explains requirements and problems |
| Acceptance Criteria | Defines completion conditions |
| Assignee | Person responsible for the Issue |
| Label | Categorizes work |
| Scoped Label | Label using `scope::value` |
| Milestone | Groups related work toward a goal |
| Due Date | Expected completion date |
| Issue Relationship | Defines dependencies between Issues |
| Discussion | Conversation inside an Issue |
| Issue Template | Predefined Issue structure |
| Confidential Issue | Restricted-visibility Issue |
| Issue Weight | Relative effort estimate |
| Issue Board | Visual Issue management |
| Kanban | Continuous workflow management |
| Scrum | Agile framework using fixed-length Sprints |
| WIP | Work in Progress |
| Board List | Column for organizing Issues |
| Issue Filtering | Finds relevant work items |
| Issue Linking | Connects Issues with Merge Requests |

---

# Phase 45 Completed

You now understand:

- GitLab Issues.
- Creating Issues.
- Issue descriptions.
- Acceptance criteria.
- Issue assignments.
- Labels and scoped labels.
- Milestones.
- Due dates.
- Issue relationships.
- Issue discussions.
- Issue templates.
- Confidential Issues.
- Issue weights.
- Issue Boards.
- Kanban.
- Scrum.
- Board lists and columns.
- Moving Issues between columns.
- Issue filtering.
- Team workflows.
- Linking Issues with Merge Requests.

## Next Phase: Phase 46 – GitLab CI/CD Introduction

This is a major phase because CI/CD is an essential part of professional software development and DevOps.

Topics we will cover:

1. What is CI/CD?
2. Continuous Integration.
3. Continuous Delivery.
4. Continuous Deployment.
5. GitLab CI/CD architecture.
6. Understanding `.gitlab-ci.yml`.
7. Understanding pipelines.
8. Understanding stages.
9. Understanding jobs.
10. Understanding scripts.
11. Understanding GitLab Runners.
12. GitLab-hosted vs self-managed Runners.
13. Pipeline execution flow.
14. Pipeline triggers.
15. Pipeline stages and dependencies.
16. Pipeline status.
17. Job status.
18. Pipeline visualization.
19. CI/CD variables introduction.
20. Artifacts and caches introduction.
21. Real-world Node.js CI/CD example.
22. Interview questions.

**Next: Phase 46 – GitLab CI/CD Introduction.**