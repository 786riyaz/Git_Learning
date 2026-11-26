# Phase 32: GitHub Projects – Complete Guide

## 1. What Is GitHub Projects?

**GitHub Projects** is a project management tool integrated into GitHub that helps developers plan, organize, track, and manage their development work.

It allows you to organize:
- Tasks
- Bugs
- Feature requests
- Pull Requests
- Development milestones
- Team activities

You can visualize your work using different views, such as:

1. Table View
2. Board View
3. Roadmap View

GitHub Projects is particularly useful when multiple developers are working on the same application.

### Example

Suppose you are developing an Expense Tracker application.

Your project has the following tasks:

```text
1. User Registration
2. User Login
3. Expense Creation
4. Expense Listing
5. Expense Editing
6. Expense Deletion
7. Monthly Reports
8. Dashboard
```

You can organize these tasks in GitHub Projects.

For example:

| Task | Status |
|---|---|
| User Registration | Done |
| User Login | Done |
| Expense Creation | In Progress |
| Expense Listing | Todo |
| Expense Editing | Todo |
| Expense Deletion | Todo |
| Monthly Reports | Todo |
| Dashboard | Todo |

This gives you a visual overview of the project's progress.

---

# 2. Why Do We Need GitHub Projects?

Imagine you are developing an application with four developers.

Without project management, you might face these problems:

- Developers don't know which task to work on.
- Multiple developers work on the same task.
- Important tasks are forgotten.
- You cannot easily track development progress.
- Project deadlines are missed.
- Managers cannot understand the current project status.

GitHub Projects helps solve these problems.

### Main Benefits

| Benefit | Explanation |
|---|---|
| Task Management | Organize project tasks |
| Progress Tracking | Monitor task status |
| Team Collaboration | Coordinate developers |
| Work Prioritization | Identify important tasks |
| Visualization | View work through boards and tables |
| Automation | Automate certain project updates |
| Planning | Organize upcoming development work |
| Reporting | Understand project progress |

### Real-World Example

Suppose your team is developing an e-commerce application.

Your project manager creates a GitHub Project:

```text
E-Commerce Application
│
├── Authentication
│   ├── User Registration
│   ├── User Login
│   └── Password Reset
│
├── Products
│   ├── Product Listing
│   ├── Product Details
│   └── Product Search
│
├── Shopping Cart
│   ├── Add to Cart
│   ├── Remove from Cart
│   └── Update Quantity
│
└── Orders
    ├── Create Order
    ├── Payment Integration
    └── Order History
```

The team can track every task through GitHub Projects.

---

# 3. GitHub Projects vs GitHub Issues

This is an important distinction.

Both features are used for project management, but they have different purposes.

| Feature | GitHub Issues | GitHub Projects |
|---|---|---|
| Main Purpose | Track individual work items | Organize and manage overall work |
| Bug Tracking | Yes | Can organize bug Issues |
| Feature Requests | Yes | Can organize feature Issues |
| Task Management | Yes | Yes |
| Assignees | Yes | Can display and manage assignees |
| Labels | Yes | Can display and filter by labels |
| Custom Fields | No general Issue custom fields | Yes |
| Table View | Issue list interface | Yes |
| Board View | No equivalent built-in Issue board | Yes |
| Roadmap View | No | Yes |
| Automation | Issue-specific workflows and rules | Project workflows and automation |

### Understand With an Example

First, create Issues:

```text
Issue #1: Implement User Login
Issue #2: Implement User Registration
Issue #3: Add Password Reset
Issue #4: Create Dashboard
```

These Issues describe individual pieces of work.

Now create a GitHub Project:

```text
Project: Expense Tracker Development
```

Add all four Issues to the Project.

Now you can manage them using statuses:

```text
Todo
In Progress
In Review
Done
```

**Remember: Issues describe individual work. Projects organize and manage that work.**

---

# 4. Creating Your First GitHub Project

Let's create a project practically.

### Step 1: Open GitHub

Visit your GitHub account.

### Step 2: Navigate to Projects

You can access Projects from your profile or organization.

Alternatively, open a repository and navigate to its Projects section if available.

### Step 3: Create a New Project

Click:

```text
New project
```

### Step 4: Choose a Template

GitHub may provide templates such as:

- Team Planning
- Feature Planning
- Kanban
- Roadmap
- Blank Project

For learning purposes, select:

```text
Board
```

You can also start with a blank project and configure it yourself.

### Step 5: Enter Project Name

Example:

```text
Expense Tracker Development
```

### Step 6: Create Project

Your GitHub Project is now ready.



*Note: GitHub's interface and available templates may change over time.*

---

# 5. Understanding GitHub Project Views

A Project View determines how your project information is displayed.

GitHub Projects supports three major view types.

1. Table View
2. Board View
3. Roadmap View

Let's understand each.

## 5.1 Table View

Table View displays project items in rows and columns.

It looks similar to a spreadsheet.

### Example

| Task | Status | Priority | Assignee | Due Date |
|---|---|---|---|---|
| User Registration | Done | High | Developer A | Nov 20 |
| User Login | In Progress | High | Developer B | Nov 27 |
| Expense Creation | Todo | Medium | Developer C | Nov 29 |
| Dashboard | Todo | Low | Developer A | Dec 5 |

### Why Use Table View?

It is useful when you want to:

- See all tasks together.
- Compare task priorities.
- Identify responsible developers.
- Track deadlines.
- Sort and filter tasks.
- Manage large projects.

### Practical Example

Suppose your project contains 100 tasks.

A table allows you to quickly filter:

```text
Status = Todo
```

Now you can see only tasks that have not started.

You can also filter:

```text
Priority = High
```

Now you can see high-priority tasks.

**Table View is useful for detailed task management.**

---

## 5.2 Board View

Board View displays tasks as cards organized into columns.

It is commonly used for Kanban-style project management.

### Example

```text
          EXPENSE TRACKER PROJECT

+-------------+-------------+-------------+-------------+
| TODO        | IN PROGRESS | IN REVIEW   | DONE        |
+-------------+-------------+-------------+-------------+
| Dashboard   | Login API   | Signup API  | Database    |
| Reports     | Expense API |             | Setup       |
| Dark Mode   |             |             |             |
+-------------+-------------+-------------+-------------+
```

Each card represents a project item.

You can move cards between columns as work progresses.

### Example Workflow

Initially:

```text
Todo
 |
 | User Login
 |
 v
```

When a developer starts working:

```text
In Progress
 |
 | User Login
 |
 v
```

When development is completed:

```text
In Review
 |
 | User Login
 |
 v
```

After approval:

```text
Done
 |
 | User Login
 |
 v
```

### Why Use Board View?

- Visual task management.
- Easy progress tracking.
- Easy status updates.
- Useful for Agile and Kanban workflows.
- Helps identify work that is blocked or waiting.

**Board View is useful for monitoring development progress visually.**

---

## 5.3 Roadmap View

Roadmap View displays work along a timeline.

It helps teams plan tasks, features, and milestones according to dates.

### Example

Suppose you are developing an application over three months.

```text
              NOVEMBER          DECEMBER          JANUARY
              |                 |                 |
Authentication|=================|
Products      |        |=================|
Shopping Cart |                 |=================|
Payments      |                          |=================|
```

A roadmap can show:

- Start dates.
- Target dates.
- Project timelines.
- Milestones.
- Dependencies and scheduling information where configured.

### Why Use Roadmap View?

It is useful for:

- Release planning.
- Long-term development.
- Sprint planning.
- Feature scheduling.
- Deadline management.

**Roadmap View is useful for understanding when work is planned to happen.**

### Comparison of Views

| View | Main Purpose | Best Use Case |
|---|---|---|
| Table | Display data in rows and columns | Detailed task management |
| Board | Display tasks as cards in columns | Daily development tracking |
| Roadmap | Display work on a timeline | Release and schedule planning |

You can create multiple views for the same GitHub Project.

The underlying project items remain the same; only their presentation changes.

---

# 6. Understanding Project Items

A Project Item is an entry inside a GitHub Project.

Items can represent different types of work.

Common types include:

1. Issues
2. Pull Requests
3. Draft Issues

### Example

Your Project contains:

```text
Expense Tracker Project
│
├── Issue #1: User Registration
├── Issue #2: User Login
├── Issue #3: Expense Creation
├── PR #10: Fix Login Validation
└── Draft: Implement Dark Mode
```

These are all project items.

### Types of Project Items

| Type | Explanation |
|---|---|
| Issue | A task, bug, or feature request |
| Pull Request | Proposed code changes |
| Draft Issue | A project item that has not yet been converted into a repository Issue |

### Important: Draft Issues

Sometimes you want to plan a task before creating an actual GitHub Issue.

For example:

```text
Add Two-Factor Authentication
```

You can create it as a Draft Issue in your Project.

Later, you can convert it into a proper GitHub Issue.

This is useful during early project planning.

---

# 7. Adding Issues to GitHub Projects

You can add existing Issues to a Project.

Suppose your repository contains:

```text
Issue #1: User Registration
Issue #2: User Login
Issue #3: Expense Creation
```

You want to manage all three using a Project.

### Method 1: Add From the Project

1. Open your GitHub Project.
2. Click Add Item.
3. Search for the Issue.
4. Select the required Issue.
5. Add it to the Project.

### Method 2: Add From an Issue

1. Open the Issue.
2. Find the Projects section.
3. Select the required Project.

The Issue will now appear inside the Project.

### Important

An Issue can be associated with multiple Projects, depending on repository and organization configuration.

Adding an Issue to a Project does not move or copy its code. It simply adds the Issue as a managed project item.

---

# 8. Understanding Custom Fields

Custom Fields allow you to store additional information about project items.

GitHub Projects provides built-in fields and allows you to create custom fields.

### Example

Suppose you are managing an Expense Tracker project.

You want to track:

- Priority
- Estimated effort
- Development team
- Start date
- Due date
- Release version

You can create custom fields for these requirements.

### Common Field Types

| Field Type | Purpose | Example |
|---|---|---|
| Text | Store text | Backend Development |
| Number | Store numeric values | 5 |
| Date | Store dates | 2026-12-10 |
| Single Select | Select one option | High |
| Iteration | Organize work into time periods | Sprint 1 |
| Labels | Use GitHub labels | bug, enhancement |
| Repository | Associate a repository | expense-tracker |
| Milestone | Associate a milestone | Version 1.0 |
| Assignees | Identify responsible people | Developer A |
| Linked Pull Requests | Display associated PRs | PR #25 |

Some fields are built-in, while others can be configured as custom fields.

### Example Project Table

| Task | Priority | Estimated Days | Team |
|---|---|---:|---|
| Login API | High | 3 | Backend |
| Dashboard | Medium | 5 | Frontend |
| Database Setup | High | 2 | Database |
| Dark Mode | Low | 4 | Frontend |

This provides more information than a simple Issue list.

---

# 9. Understanding Status Fields

Status fields help track the current state of work.

A typical workflow contains:

```text
Todo
In Progress
In Review
Done
```

### Example

| Task | Status |
|---|---|
| User Registration | Done |
| User Login | In Progress |
| Expense Creation | Todo |
| Dashboard | In Review |

### Can We Create Custom Statuses?

Yes.

You can configure your Status field with values such as:

```text
Backlog
Todo
In Progress
Blocked
In Review
Testing
Done
```

### Important Difference

GitHub Issues have their own Open or Closed state.

GitHub Projects can have a separate custom Status field.

For example:

```text
Issue State: Open
Project Status: In Review
```

This means the Issue is still open, but the team considers its work to be under review.

When an Issue is closed, its Project Status does not necessarily have to change automatically unless you configure a suitable workflow.

---

# 10. Understanding Priority Fields

Priority helps determine which tasks should be handled first.

You can create a Single Select field called:

```text
Priority
```

Example options:

```text
Critical
High
Medium
Low
```

### Example

| Task | Priority |
|---|---|
| Payment API Security Bug | Critical |
| Login API Error | High |
| Dashboard Improvement | Medium |
| Dark Mode | Low |

### Why Is Priority Important?

Suppose your team has 20 open tasks.

Without priorities, developers may work on less important tasks first.

Priority helps the team identify work that needs immediate attention.

**Note:** GitHub does not automatically decide the priority of an Issue. Your team defines and manages the priority values.

---

# 11. Understanding Assignees and Dates

Project fields can help you manage responsibility and scheduling.

### Assignees

An assignee identifies the person responsible for a task.

Example:

```text
Task: Implement Login API

Assignee: Developer A
```

### Start Date

The date when work is planned to begin.

Example:

```text
Start Date: 2026-11-26
```

### Target Date

The date by which work is expected to finish.

Example:

```text
Target Date: 2026-12-02
```

### Example

| Task | Assignee | Start Date | Target Date |
|---|---|---|---|
| Login API | Developer A | Nov 26 | Nov 29 |
| Dashboard | Developer B | Nov 27 | Dec 3 |
| Reports | Developer C | Dec 1 | Dec 8 |

These fields help teams understand ownership and scheduling.

---

# 12. Understanding Filters and Sorting

When a Project contains many items, finding specific tasks becomes difficult.

GitHub Projects provides filtering and sorting capabilities.

## 12.1 Filtering

Filtering displays only items that match particular conditions.

Example:

```text
Status = Todo
```

This displays tasks that have not started.

Another example:

```text
Priority = High
```

This displays high-priority tasks.

You can combine conditions.

For example:

```text
Status = In Progress
Priority = High
```

This helps identify high-priority tasks currently being worked on.

## 12.2 Sorting

Sorting changes the order in which items are displayed.

You can sort by fields such as:

- Priority
- Due Date
- Created Date
- Title
- Assignee

### Example

Suppose you have:

| Task | Priority |
|---|---|
| Dashboard | Low |
| Login API | High |
| Payment API | Critical |
| Expense API | Medium |

Sort by Priority to organize tasks according to your team's priority order.

### Filtering vs Sorting

| Filtering | Sorting |
|---|---|
| Displays selected items | Changes item order |
| Hides items that don't match | Keeps items visible |
| Example: show only bugs | Example: order by due date |

---

# 13. Understanding GitHub Project Automation

GitHub Projects supports workflows that automate certain project-management activities.

Automation reduces repetitive manual work.

### Example 1: Automatically Add New Issues

Suppose someone creates a new Issue in your repository.

You can configure a workflow to automatically add matching Issues to your Project.

Conceptually:

```text
New Issue Created
        |
        v
GitHub Workflow
        |
        v
Add Issue to Project
```

### Example 2: Update Status When an Issue Is Closed

You can configure a workflow so that when an Issue is closed, its Project Status changes to:

```text
Done
```

Conceptually:

```text
Issue Closed
     |
     v
Project Automation
     |
     v
Status = Done
```

### Example 3: Automatically Set Status When an Item Is Added

When a new item is added to a Project, a workflow can set its Status to:

```text
Todo
```

### Common Automation Possibilities

| Event | Possible Action |
|---|---|
| Issue added to Project | Set Status to Todo |
| Issue closed | Set Status to Done |
| Pull Request merged | Update project item status |
| Item added | Assign default field values |
| New repository Issue | Add it to a Project |

The available built-in workflows and configuration options can vary. More advanced automation can also be implemented through GitHub Actions and the GitHub API.

---

# 14. Understanding Kanban Boards

Kanban is a project management method that visualizes work as cards moving through workflow stages.

GitHub Projects Board View supports this approach.

### Example

Suppose your team follows this workflow:

```text
BACKLOG
   |
   v
TODO
   |
   v
IN PROGRESS
   |
   v
IN REVIEW
   |
   v
TESTING
   |
   v
DONE
```

Each card represents an individual task.

### Example Board

| Backlog | Todo | In Progress | In Review | Done |
|---|---|---|---|---|
| Add Analytics | Expense Editing | Login API | Signup API | Database |
| Dark Mode | PDF Export | Dashboard | | Registration |

### How Does It Work?

1. New tasks enter Backlog.
2. Approved tasks move to Todo.
3. Developers start working and move cards to In Progress.
4. Completed development moves to In Review.
5. Reviewed changes move to Testing.
6. Successfully completed tasks move to Done.

### What Is Work in Progress (WIP)?

WIP means **Work in Progress**.

It represents tasks currently being worked on.

For example:

```text
In Progress:
- Login API
- Dashboard
- Expense API
- Reports
```

If developers take on too many tasks simultaneously, productivity can decrease.

Kanban teams often use WIP limits to control how much work is active at once.

GitHub Projects can display and organize these items; teams can also establish WIP rules as part of their working process.

---

# 15. Linking Issues and Pull Requests With Projects

One of the biggest advantages of GitHub Projects is that it can organize Issues and Pull Requests together.

Suppose you have:

```text
Issue #10: Implement User Login

Pull Request #25: Add Login API
```

The Pull Request is linked to Issue #10.

You can add both items to the same Project.

### Example

```text
Expense Tracker Project
          |
          |
    +-----+------+
    |            |
  Issue #10    PR #25
    |            |
 Login Task    Login Code
```

This helps project managers track both planned work and implementation progress.

### Professional Workflow

```text
Create Issue
     |
     v
Add Issue to Project
     |
     v
Assign Developer
     |
     v
Set Priority and Status
     |
     v
Developer Creates Branch
     |
     v
Implement Changes
     |
     v
Create Pull Request
     |
     v
Link PR With Issue
     |
     v
Review and Merge
     |
     v
Update Project Status
```

---

# 16. Understanding Iterations and Sprints

GitHub Projects supports an Iteration field.

An iteration represents a time period used to organize work.

It is useful for teams following Agile development.

### What Is a Sprint?

A Sprint is a fixed development period during which a team works on selected tasks.

For example:

```text
Sprint 1: November 26 – December 2
Sprint 2: December 3 – December 9
Sprint 3: December 10 – December 16
```

### Example

| Task | Iteration |
|---|---|
| User Registration | Sprint 1 |
| User Login | Sprint 1 |
| Expense Creation | Sprint 2 |
| Expense Editing | Sprint 2 |
| Monthly Reports | Sprint 3 |

### Why Use Iterations?

- Organize tasks into time periods.
- Plan sprint work.
- Track development progress.
- Review completed work.
- Plan upcoming development.

### Sprint Workflow

```text
Sprint Planning
      |
      v
Select Issues
      |
      v
Assign Developers
      |
      v
Development
      |
      v
Testing and Review
      |
      v
Sprint Review
      |
      v
Next Sprint
```

**Important:** An iteration field helps organize work into periods. It does not automatically implement a complete Agile Scrum process.

---

# 17. GitHub Projects vs Jira vs Trello

These are project management tools with overlapping capabilities.

| Feature | GitHub Projects | Jira | Trello |
|---|---|---|---|
| GitHub Integration | Native | Available through integrations | Available through integrations |
| Issue Tracking | Yes | Yes | Via cards and integrations |
| Kanban Boards | Yes | Yes | Yes |
| Roadmaps | Yes | Yes | Available through views/features |
| Sprint Management | Iteration-based planning | Advanced Scrum support | Less specialized |
| Software Development Workflow | Strong GitHub integration | Strong | General-purpose |
| Custom Fields | Yes | Yes | Available with varying capabilities |
| CI/CD Integration | GitHub Actions ecosystem | Integrations | Integrations |

### When Should You Use GitHub Projects?

GitHub Projects is useful when:

- Your code is hosted on GitHub.
- Your team already uses GitHub Issues.
- You want task tracking close to your repository.
- You need boards, tables, and roadmaps.
- You want to avoid managing separate tools for basic project tracking.

Jira may be more suitable for teams requiring extensive enterprise planning and advanced Scrum workflows.

Trello is useful for straightforward visual task management.

---

# 18. Practical Project: Build an Expense Tracker Management Board

Now let's apply everything.

### Objective

Create a complete project management board for an Expense Tracker application.

## Step 1: Create a Project

Project name:

```text
Expense Tracker Development
```

## Step 2: Create Project Fields

Configure these fields:

| Field | Type |
|---|---|
| Status | Single Select |
| Priority | Single Select |
| Assignee | Assignees |
| Start Date | Date |
| Target Date | Date |
| Estimated Days | Number |
| Iteration | Iteration |

Configure Status values:

```text
Backlog
Todo
In Progress
In Review
Testing
Done
```

Configure Priority values:

```text
Critical
High
Medium
Low
```

## Step 3: Create Issues

Create the following Issues in your repository:

```text
#1 User Registration API
#2 User Login API
#3 Expense Creation API
#4 Expense Listing API
#5 Expense Editing API
#6 Expense Deletion API
#7 Monthly Expense Reports
#8 Dashboard UI
#9 Password Reset
#10 Database Optimization
```

## Step 4: Add Issues to the Project

Add all ten Issues to your Project.

## Step 5: Assign Developers

Example:

| Task | Assignee |
|---|---|
| Registration API | Developer A |
| Login API | Developer A |
| Expense Creation | Developer B |
| Expense Listing | Developer B |
| Expense Editing | Developer B |
| Expense Deletion | Developer B |
| Monthly Reports | Developer C |
| Dashboard UI | Developer D |
| Password Reset | Developer A |
| Database Optimization | Developer C |

## Step 6: Set Priorities

| Task | Priority |
|---|---|
| Registration API | High |
| Login API | Critical |
| Expense Creation | High |
| Expense Listing | Medium |
| Expense Editing | Medium |
| Expense Deletion | Medium |
| Monthly Reports | Low |
| Dashboard UI | High |
| Password Reset | Medium |
| Database Optimization | High |

## Step 7: Create Iterations

Create:

```text
Sprint 1
Sprint 2
Sprint 3
```

Assign the Issues to the appropriate iterations.

## Step 8: Create Different Views

Create three views:

**View 1: All Tasks**

Layout:

```text
Table
```

**View 2: Development Board**

Layout:

```text
Board
```

Group by:

```text
Status
```

**View 3: Project Timeline**

Layout:

```text
Roadmap
```

Use your Start Date and Target Date fields.

## Step 9: Move Tasks Through the Board

As developers work, update the status:

```text
Todo
  |
  v
In Progress
  |
  v
In Review
  |
  v
Testing
  |
  v
Done
```

## Step 10: Review Project Progress

At the end of the sprint, review:

- Completed tasks.
- Pending tasks.
- Blocked tasks.
- High-priority tasks.
- Upcoming deadlines.
- Developer workload.

You have now created a basic software project management system using GitHub Projects.

---

# 19. Common GitHub Projects Mistakes

| Mistake | Better Practice |
|---|---|
| Creating too many fields | Keep only useful fields |
| Not updating statuses | Update task status regularly |
| Assigning too many tasks to one developer | Distribute workload |
| Ignoring priorities | Prioritize important work |
| Not setting deadlines | Use target dates where appropriate |
| Creating too many views | Create views for specific purposes |
| Not linking Issues | Connect project items to actual repository work |
| Not reviewing progress | Conduct regular project reviews |
| Mixing unrelated work | Organize projects around clear goals |
| Keeping completed tasks in progress | Update status when work is completed |

---

# 20. Interview Questions and Answers

### Q1. What is GitHub Projects?

GitHub Projects is a project management tool that helps teams organize, plan, and track work using tables, boards, roadmaps, and custom fields.

### Q2. What are the main views available in GitHub Projects?

The main views are:

- Table View
- Board View
- Roadmap View

### Q3. What is the difference between GitHub Issues and Projects?

Issues track individual tasks, bugs, and feature requests. Projects organize and manage multiple work items.

### Q4. What is Board View?

Board View displays project items as cards organized into columns according to a field, commonly Status.

### Q5. What is Table View?

Table View displays project items in rows and columns, similar to a spreadsheet.

### Q6. What is Roadmap View?

Roadmap View displays work along a timeline and helps teams plan schedules and releases.

### Q7. What are Custom Fields?

Custom Fields store additional information about project items, such as priority, effort, team, or dates.

### Q8. What is a Status Field?

A Status Field represents the current workflow stage of a project item.

For example:

```text
Todo
In Progress
In Review
Done
```

### Q9. What is a Priority Field?

A Priority Field indicates the importance of a task.

For example:

```text
Critical
High
Medium
Low
```

### Q10. What is a Draft Issue?

A Draft Issue is a project item that can be created directly inside a Project without initially creating a repository Issue.

### Q11. What is Kanban?

Kanban is a workflow management method that visualizes work as cards moving through different stages.

### Q12. What is WIP?

WIP stands for Work in Progress. It represents tasks currently being worked on.

### Q13. What is an Iteration Field?

An Iteration Field organizes work into defined time periods, such as development sprints.

### Q14. Can we add Pull Requests to GitHub Projects?

Yes. Pull Requests can be added to GitHub Projects and managed alongside Issues.

### Q15. Can GitHub Projects automate task updates?

Yes. GitHub Projects supports built-in workflows, and more advanced automation can be implemented through GitHub Actions and APIs.

### Q16. What is the difference between filtering and sorting?

Filtering displays only matching items, whereas sorting changes the order in which items are displayed.

### Q17. Can one Issue be added to multiple Projects?

Yes, an Issue can be associated with multiple Projects.

### Q18. What is the purpose of a Roadmap?

A Roadmap helps teams visualize planned work over time, including schedules and target dates.

---

# 21. Knowledge Check

Try answering these questions without looking at the notes.

1. What is GitHub Projects?
2. Why do software development teams use GitHub Projects?
3. What is the difference between GitHub Issues and GitHub Projects?
4. What are the three main Project views?
5. What is Table View?
6. What is Board View?
7. What is Roadmap View?
8. What is a Project Item?
9. What is a Draft Issue?
10. How can you add an existing Issue to a Project?
11. What are Custom Fields?
12. Name five useful Project field types.
13. What is a Status Field?
14. What is a Priority Field?
15. What is the difference between an Issue's Open/Closed state and a Project's Status field?
16. What is filtering?
17. What is sorting?
18. What is Kanban?
19. What does WIP mean?
20. What is an Iteration Field?
21. What is a Sprint?
22. How can you organize Pull Requests and Issues together?
23. What is GitHub Project automation?
24. How would you create a Kanban board for an Expense Tracker application?
25. Explain how GitHub Projects helps manage a software development team.

---

# 22. Final Revision

| Topic | Key Point |
|---|---|
| GitHub Projects | Project and task management tool |
| Project Item | Issue, Pull Request, or Draft Issue |
| Table View | Rows and columns |
| Board View | Cards organized into columns |
| Roadmap View | Timeline-based planning |
| Custom Fields | Additional project information |
| Status | Current work stage |
| Priority | Task importance |
| Assignee | Responsible developer |
| Filtering | Display matching items |
| Sorting | Change item order |
| Automation | Automate repetitive project updates |
| Kanban | Visual workflow management |
| WIP | Work in Progress |
| Iteration | Defined work period |
| Sprint | Fixed development period |
| Draft Issue | Planning item not yet converted into a repository Issue |

---

## Phase 32 Completed

You now understand:

- GitHub Projects and its purpose.
- Projects vs Issues.
- Creating a Project.
- Table, Board, and Roadmap views.
- Project Items and Draft Issues.
- Custom Fields.
- Status and Priority management.
- Filtering and Sorting.
- Project Automation.
- Kanban boards and WIP.
- Iterations and Sprints.
- Linking Issues and Pull Requests.
- Practical project management workflows.

---

## Next Phase: Phase 33 – GitHub Discussions

Topics we will cover:

1. What are GitHub Discussions?
2. Why Discussions are needed.
3. Discussions vs Issues.
4. Enabling GitHub Discussions.
5. Creating Discussions.
6. Discussion categories.
7. Announcements.
8. Questions and Answers.
9. Polls.
10. Discussion comments and replies.
11. Marking answers as accepted.
12. Discussion labels.
13. Discussion moderation.
14. Converting Discussions into Issues.
15. Community management.
16. Practical Discussion workflow.
17. Interview questions.

**Next: Phase 33 – GitHub Discussions.**