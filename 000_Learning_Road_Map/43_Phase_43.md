# Phase 43: GitLab Groups and Subgroups – Complete Learning Guide

In Phase 42, we learned how to create and manage GitLab Projects, configure project settings, manage members, clone repositories, and work with branches and tags.

Now we will learn **GitLab Groups and Subgroups**.

Groups and Subgroups are important when working with multiple projects and large development teams.

For example, imagine a company developing several applications:

- Expense Tracker
- E-Commerce Platform
- CRM Application
- Chat Application
- Authentication Service

Instead of managing every project independently, GitLab allows you to organize related projects inside Groups and Subgroups.

## Topics Covered

1. Understanding GitLab Groups.
2. Creating a Group.
3. Group namespaces.
4. Group URLs and paths.
5. Group visibility.
6. Group members.
7. Group access roles.
8. Group permissions.
9. Managing multiple projects inside a Group.
10. Understanding Subgroups.
11. Creating Subgroups.
12. Nested Group structures.
13. Group inheritance.
14. Group-level access tokens.
15. Group-level CI/CD variables.
16. Group-level runners.
17. Group sharing.
18. Managing large organizations.
19. Group vs Project permissions.
20. Practical organization structure.

---

# 1. Understanding GitLab Groups

A **GitLab Group** is a container used to organize multiple related projects and manage their access.

Instead of managing permissions separately for every project, you can manage users and permissions at the group level.

### Example

Suppose you have a software development company:

```text
Tech Solutions
```

The company develops multiple applications.

You can create a GitLab Group:

```text
tech-solutions
```

Inside this Group, you can create multiple projects.

```text
Tech Solutions
      |
      +---- Expense Tracker
      |
      +---- E-Commerce
      |
      +---- CRM Application
      |
      +---- Chat Application
      |
      +---- Authentication Service
```

All these projects belong to the same Group.

### Why Are Groups Important?

Groups help organizations:

- Organize multiple projects.
- Manage team members.
- Control permissions.
- Share CI/CD resources.
- Manage common settings.
- Organize development teams.
- Apply consistent security policies.

### Simple Definition

A GitLab Group is an organizational container that holds projects and subgroups and provides centralized access management.

---

# 2. Creating a GitLab Group

Let's create a Group.

Open:

[GitLab](https://gitlab.com/?utm_source=chatgpt.com)

### Step 1: Log In

Sign in to your GitLab account.

### Step 2: Navigate to Groups

Open the Groups section.

Select:

```text
New group
```

### Step 3: Select Group Type

GitLab may provide options such as:

- Create group.
- Create subgroup.

Select:

```text
Create group
```

### Step 4: Enter Group Information

Example:

| Field | Value |
|---|---|
| Group name | Tech Solutions |
| Group URL | tech-solutions |
| Visibility | Private |
| Description | Software development organization |

### Step 5: Create Group

Click:

```text
Create group
```

Your Group is ready.

### Expected Structure

```text
GitLab
  |
  +---- Tech Solutions
            |
            +---- Projects
            |
            +---- Subgroups
            |
            +---- Members
            |
            +---- Settings
```

---

# 3. Understanding Group Namespaces

A **namespace** is a name or path under which GitLab organizes users, groups, and projects.

It helps identify where a project belongs.

Consider this project URL:

```text
https://gitlab.com/tech-solutions/expense-tracker
```

Here:

```text
tech-solutions
```

is the Group namespace.

And:

```text
expense-tracker
```

is the Project path.

### Another Example

```text
https://gitlab.com/tech-solutions/backend/auth-service
```

The namespace hierarchy is:

```text
tech-solutions
      |
      +---- backend
                |
                +---- auth-service
```

Here:

- `tech-solutions` is the parent Group.
- `backend` is a Subgroup.
- `auth-service` is the Project.

### Why Are Namespaces Important?

Namespaces help:

- Organize projects.
- Create readable project URLs.
- Establish project ownership.
- Build hierarchical structures.
- Manage access through groups.

### Important

A GitLab namespace is not simply another word for a Group.

Namespaces are the broader naming and organizational mechanism used for users and groups.

---

# 4. Understanding Group URLs and Paths

Every GitLab Group has a URL path.

Example:

```text
Group Name:
Tech Solutions
```

Group path:

```text
tech-solutions
```

Group URL:

```text
https://gitlab.com/tech-solutions
```

A project inside this group may have:

```text
https://gitlab.com/tech-solutions/expense-tracker
```

### Group Path vs Group Name

| Group Name | Group Path |
|---|---|
| Tech Solutions | tech-solutions |
| Development Team | development-team |
| My Company | my-company |

The Group name is the display name.

The Group path is the URL-friendly identifier.

### Can You Change a Group Path?

Yes, if you have the required permissions and the GitLab instance allows the change.

However, changing a Group path can affect:

- Project URLs.
- Clone URLs.
- CI/CD configuration.
- Integrations.
- Webhooks.
- External scripts.

Always check the impact before changing a production Group path.

---

# 5. Understanding Group Visibility

GitLab Groups support visibility settings.

Common visibility levels include:

1. Private
2. Internal
3. Public

### 1. Private Group

Only authorized users can access the Group.

Example:

```text
Tech Solutions
Visibility: Private
```

Useful for:

- Company projects.
- Internal applications.
- Private development teams.
- Confidential source code.

### 2. Internal Group

Generally accessible to authenticated users on the GitLab instance, subject to instance configuration.

This is particularly relevant to self-managed GitLab environments.

### 3. Public Group

A public Group can be viewed by anyone.

Useful for:

- Open-source projects.
- Public developer communities.
- Public project collections.

### Comparison

| Visibility | Access |
|---|---|
| Private | Authorized users |
| Internal | Authenticated users, subject to configuration |
| Public | Anyone |

### Important

Group visibility and project visibility are related but separate settings.

A project can have its own visibility configuration, subject to the restrictions imposed by its namespace and the GitLab instance.

Do not assume a private Group automatically makes every project private under all configurations.

---

# 6. Understanding Group Members

A Group can have multiple members.

Instead of inviting users separately into every project, you can grant them Group-level access.

### Example

Suppose your company has:

```text
Tech Solutions
```

And these employees:

| Employee | Responsibility |
|---|---|
| Developer A | Backend |
| Developer B | Frontend |
| Developer C | Testing |
| Developer D | DevOps |
| Manager | Project Management |

You can add them as Group members.

### Group Members Workflow

```text
Tech Solutions Group
         |
         v
    Add Members
         |
         +---- Developer A
         |
         +---- Developer B
         |
         +---- Developer C
         |
         +---- Developer D
         |
         +---- Manager
```

### How to Add Group Members

General workflow:

1. Open your Group.
2. Navigate to the Members section.
3. Select Invite members.
4. Enter usernames or email addresses.
5. Select an appropriate role.
6. Set an optional access expiration date.
7. Send the invitation.

### Why Use Group Membership?

Suppose your company has 20 projects.

Without Group membership, you might need to invite the same developer to 20 different projects.

With Group membership, you can grant access at the Group level, subject to the Group's permission inheritance rules.

This reduces administrative work.

---

# 7. Understanding Group Access Roles

GitLab provides roles that determine what a user can do.

Common roles include:

| Role | General Responsibility |
|---|---|
| Guest | Limited access |
| Planner | Work planning capabilities where available |
| Reporter | Read project information and access certain work-management features |
| Developer | Contribute code and development work |
| Maintainer | Manage many project and group operations |
| Owner | Full control over a Group |

### 1. Guest

A Guest has limited access.

Depending on the project configuration and resource, a Guest may be able to participate in certain work-management activities.

### 2. Planner

Planner is a role focused on planning and work-management activities where supported.

Its availability and capabilities can depend on the GitLab version and subscription.

### 3. Reporter

A Reporter generally has read-oriented access.

For example, they may inspect repository files, Issues, and Merge Requests according to the applicable permissions.

### 4. Developer

Developers can contribute code.

Typical responsibilities include:

- Creating branches.
- Pushing code where permitted.
- Creating Merge Requests.
- Participating in development.

### 5. Maintainer

Maintainers can manage many project-level and group-level operations.

They may manage:

- Project settings.
- Members within their permitted scope.
- Repository configuration.
- Merge Request settings.

### 6. Owner

An Owner has full administrative control over a Group.

Owners can manage important Group settings and membership.

**Important:** Owner is a Group-level role, not an ordinary project membership role. Project-level roles include Guest, Planner, Reporter, Developer, and Maintainer where supported.

---

# 8. Understanding Group Permissions

Permissions determine what a member can do inside GitLab.

Suppose you have:

```text
Tech Solutions
```

You can assign roles to different employees.

Example:

| Employee | Role |
|---|---|
| Company Owner | Owner |
| Project Manager | Maintainer |
| Backend Developer | Developer |
| Frontend Developer | Developer |
| QA Engineer | Reporter |

### Permission Inheritance

One important feature of GitLab Groups is permission inheritance.

Suppose you have:

```text
Tech Solutions
       |
       +---- Backend
       |
       +---- Frontend
```

A user added to the parent Group may receive access to projects and subgroups below it, depending on membership and permission configuration.

### Example

Suppose:

```text
Tech Solutions
```

contains:

```text
Backend
   |
   +---- Expense API
   |
   +---- Authentication API
```

A Developer added to the parent Group can inherit applicable access to the Backend subgroup and its projects.

### Why Is Inheritance Useful?

Without inheritance, administrators might need to assign the same user separately to multiple projects.

Inheritance reduces repetitive permission management.

### Important

A user's effective permissions depend on all applicable access grants, including inherited membership, direct membership, shared access, and other configured policies.

GitLab generally applies the highest applicable role when multiple memberships grant access to the same resource.

Do not assume that removing one membership removes access if another membership still grants it.

---

# 9. Managing Multiple Projects Inside a Group

A Group can contain multiple projects.

Let's understand this with a real-world example.

Suppose your company develops several products.

```text
Tech Solutions
       |
       +---- Expense Tracker
       |
       +---- E-Commerce
       |
       +---- CRM
       |
       +---- Chat Application
       |
       +---- Authentication Service
```

All projects are organized under one Group.

### Advantages

**1. Centralized Management**

Manage projects from one organizational location.

**2. Shared Membership**

Give users access at the Group level.

**3. Better Organization**

Keep related projects together.

**4. Easier Administration**

Manage Group-level settings and resources.

**5. Better Collaboration**

Developers can work across related projects with appropriate permissions.

### Example

Suppose the Backend Team works on:

- Expense API.
- Authentication API.
- Payment API.

You can create a Backend subgroup and place all three projects inside it.

This creates a logical organizational structure.

---

# 10. Understanding GitLab Subgroups

A **Subgroup** is a Group created inside another Group.

It allows you to create hierarchical organizational structures.

### Simple Example

```text
Tech Solutions
       |
       +---- Engineering
       |
       +---- Quality Assurance
       |
       +---- DevOps
```

Here:

- Tech Solutions is the parent Group.
- Engineering is a Subgroup.
- Quality Assurance is a Subgroup.
- DevOps is a Subgroup.

### More Detailed Example

```text
Tech Solutions
       |
       +---- Engineering
       |        |
       |        +---- Backend
       |        |       |
       |        |       +---- Expense API
       |        |       +---- Authentication API
       |        |
       |        +---- Frontend
       |                |
       |                +---- Expense Dashboard
       |                +---- Admin Panel
       |
       +---- Quality Assurance
       |        |
       |        +---- Automated Testing
       |        +---- Manual Testing
       |
       +---- DevOps
                |
                +---- Infrastructure
                +---- Deployment
```

### Why Are Subgroups Useful?

They help organizations:

- Organize departments.
- Separate teams.
- Manage related projects.
- Apply permissions at different levels.
- Establish ownership boundaries.

---

# 11. Creating a Subgroup

Let's create a Subgroup.

Suppose you already have:

```text
Tech Solutions
```

Now you want to create:

```text
Backend
```

### Step 1: Open Parent Group

Navigate to:

```text
Tech Solutions
```

### Step 2: Create Subgroup

Select the option to create a new Subgroup.

### Step 3: Enter Details

Example:

| Field | Value |
|---|---|
| Name | Backend |
| Path | backend |
| Visibility | Private |
| Parent Group | Tech Solutions |

### Step 4: Create Subgroup

Click:

```text
Create subgroup
```

Your Subgroup is ready.

### Expected Structure

```text
Tech Solutions
       |
       +---- Backend
```

### Step 5: Create Projects Inside the Subgroup

Inside Backend, create:

```text
expense-api
authentication-api
payment-api
```

Result:

```text
Tech Solutions
       |
       +---- Backend
                |
                +---- expense-api
                |
                +---- authentication-api
                |
                +---- payment-api
```

---

# 12. Understanding Nested Group Structures

GitLab supports nested Groups.

A nested Group is a Group that exists several levels below a parent Group.

### Example

```text
Company
   |
   +---- Engineering
            |
            +---- Backend
                     |
                     +---- Authentication
                              |
                              +---- auth-service
```

Here:

- Company = Top-level Group.
- Engineering = First-level Subgroup.
- Backend = Second-level Subgroup.
- Authentication = Third-level Subgroup.
- auth-service = Project.

### Why Use Nested Groups?

Suppose a large company has:

- Multiple departments.
- Multiple teams per department.
- Multiple projects per team.

Nested Groups help organize them logically.

### Example Company Structure

| Level | Name |
|---|---|
| Parent Group | Tech Solutions |
| Subgroup | Engineering |
| Nested Subgroup | Backend |
| Nested Subgroup | Frontend |
| Project | Expense API |
| Project | Expense Dashboard |

### Important

GitLab imposes limits on subgroup nesting depth. The exact limit depends on the GitLab version and platform configuration.

Avoid unnecessary nesting. A structure should be easy to understand and maintain.

---

# 13. Understanding Group Inheritance

Group inheritance means that access granted at a higher organizational level can apply to lower levels.

Consider this structure:

```text
Tech Solutions
       |
       +---- Engineering
       |        |
       |        +---- Backend
       |        |       |
       |        |       +---- Expense API
       |        |
       |        +---- Frontend
       |
       +---- DevOps
```

Suppose you add a user to:

```text
Tech Solutions
```

with the Developer role.

The user may receive inherited Developer access to eligible descendant resources.

### Example

```text
Parent Group:
Tech Solutions

Member:
Developer A

Role:
Developer
```

Applicable access may flow down to:

```text
Engineering
Backend
Expense API
Frontend
DevOps
```

subject to GitLab's membership and permission rules.

### Why Is This Useful?

You can manage access centrally.

For example, when a developer joins the company, you may add them to the Engineering Group rather than individually adding them to every engineering project.

### Direct Membership vs Inherited Membership

| Direct Membership | Inherited Membership |
|---|---|
| User is added directly to a Group or Project | Access is inherited from a parent Group |
| Permission applies at that specific level | Permission applies to eligible descendants |
| Managed directly | Controlled through the parent hierarchy |

### Important

If a user has direct Developer access to one project and inherited Reporter access from a parent Group, GitLab's effective permissions reflect the highest applicable role.

This is important when troubleshooting unexpected access.

---

# 14. Understanding Group Access Tokens

In Phase 42, we learned about Project Access Tokens.

Now let's understand Group Access Tokens.

A **Group Access Token** is a credential associated with a Group.

It can be used by automation, scripts, and integrations to interact with GitLab within its configured scope.

### Example

Suppose your organization has:

```text
Tech Solutions
```

Inside this Group, there are 20 projects.

You want an automation script to perform certain operations across the Group's projects.

A Group Access Token may be appropriate if its configured permissions and scope cover the required operations.

### Common Token Information

A Group Access Token can include:

- Token name.
- Expiration date.
- Selected scopes.
- Associated bot identity, depending on the configuration.

### Common Scopes

| Scope | Purpose |
|---|---|
| `read_api` | Read API resources |
| `api` | API access within the token's allowed context |
| `read_repository` | Read repository data |
| `write_repository` | Read and write repository data through supported Git operations |

### Example Use Case

Suppose an automation script needs to access multiple projects within a Group.

A suitably scoped Group Access Token may be used.

### Group Access Token vs Project Access Token

| Group Access Token | Project Access Token |
|---|---|
| Associated with a Group | Associated with a Project |
| Can support automation across applicable Group resources | Scoped to the associated project |
| Useful for Group-level automation | Useful for project-specific automation |
| Requires careful scope management | Usually narrower in organizational scope |

### Security Best Practices

1. Use the minimum required scopes.
2. Set an expiration date.
3. Store tokens securely.
4. Never commit tokens to Git.
5. Rotate tokens periodically.
6. Revoke unused tokens.
7. Use CI/CD variables for pipeline credentials.

---

# 15. Understanding Group-Level CI/CD Variables

In Phase 41, we learned that GitLab CI/CD uses `.gitlab-ci.yml`.

Now let's understand where CI/CD variables can be configured.

GitLab supports variables at different levels.

Common levels include:

- Project-level variables.
- Group-level variables.
- Instance-level variables.

### What Is a CI/CD Variable?

A CI/CD variable is a value made available to pipeline jobs.

Examples:

```text
DATABASE_URL
API_KEY
DEPLOYMENT_HOST
AWS_ACCESS_KEY_ID
```

### Example

Suppose your organization has five projects:

```text
Tech Solutions
       |
       +---- Expense API
       |
       +---- Chat Application
       |
       +---- E-Commerce
       |
       +---- CRM
       |
       +---- Authentication API
```

All five projects use the same staging server.

Instead of configuring the same deployment host separately in every project, you may configure a suitable Group-level variable.

Example:

```text
STAGING_HOST=staging.example.com
```

Eligible descendant projects can inherit or access that variable according to the variable's scope and configuration.

### Group-Level Variable vs Project-Level Variable

| Group Variable | Project Variable |
|---|---|
| Configured at Group level | Configured at Project level |
| Can be available to eligible descendant projects | Applies to a particular project |
| Useful for shared configuration | Useful for project-specific configuration |

### Example `.gitlab-ci.yml`

```yaml
deploy_staging:
  script:
    - echo "Deploying to $STAGING_HOST"
```

The job can use the variable if it is available to the pipeline.

### Important Security Settings

GitLab CI/CD variables can support settings such as:

- Masked.
- Protected.
- Hidden, where supported.
- Environment scope.

Use protected variables for sensitive deployment credentials and ensure only appropriate pipelines can access them.

**Important:** Masking is not a complete security boundary. Malicious pipeline code may still attempt to exfiltrate secrets. Protect your CI/CD configuration and restrict who can modify trusted pipelines.

---

# 16. Understanding Group-Level Runners

In Phase 41, we learned that a GitLab Runner executes CI/CD jobs.

Now let's understand Group Runners.

A Group Runner is associated with a Group and can be made available to eligible projects within that Group.

### Example

Suppose your organization has:

```text
Tech Solutions
       |
       +---- Expense API
       |
       +---- Chat Application
       |
       +---- E-Commerce
```

All three projects need to run CI/CD pipelines.

Instead of configuring separate runners for every project, you can use an appropriately configured Group Runner.

### Architecture

```text
             GitLab Group
                   |
                   v
              Group Runner
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Expense   Chat    E-Commerce
         API      App
          |        |        |
          +--------+--------+
                   |
                   v
              CI/CD Jobs
```

### Benefits

- Shared execution infrastructure.
- Centralized runner management.
- Less repetitive configuration.
- Consistent CI/CD execution.

### Important

A Group Runner is not automatically available to every project in every situation.

Its availability depends on runner configuration, permissions, project settings, and applicable restrictions.

---

# 17. Understanding Group Sharing

GitLab allows Groups and Projects to share access with other Groups in supported configurations.

This is useful when two teams need to collaborate without moving their projects into the same Group.

### Example

Suppose you have:

```text
Engineering Group
```

and:

```text
QA Group
```

Engineering owns the application.

QA needs access to review and test it.

Instead of moving the application project, you can use supported Group sharing or project-sharing capabilities.

### Example Structure

```text
Engineering
     |
     +---- Expense Tracker
                |
                |
             Shared Access
                |
                v
               QA
```

### Why Is Group Sharing Useful?

- Supports cross-team collaboration.
- Reduces unnecessary duplication.
- Avoids reorganizing project ownership.
- Allows controlled external team access.

### Important

The exact sharing options and restrictions depend on the GitLab version, subscription, namespace configuration, and administrative policies.

Always review the effective permissions after sharing.

---

# 18. Managing Large Organizations With Groups

Let's understand how a real organization can structure GitLab.

Suppose a software company has 100 developers.

It develops:

- Web applications.
- Mobile applications.
- APIs.
- Internal tools.
- Infrastructure services.

Managing all projects in one flat Group can become difficult.

A hierarchical structure is more useful.

### Example Organization Structure

```text
Tech Solutions
       |
       +---- Engineering
       |        |
       |        +---- Backend
       |        |       |
       |        |       +---- Expense API
       |        |       +---- Payment API
       |        |       +---- Auth API
       |        |
       |        +---- Frontend
       |        |       |
       |        |       +---- Admin Dashboard
       |        |       +---- Customer Portal
       |        |
       |        +---- Mobile
       |                |
       |                +---- Android App
       |                +---- iOS App
       |
       +---- Quality Assurance
       |        |
       |        +---- Automation Testing
       |        +---- Manual Testing
       |
       +---- DevOps
       |        |
       |        +---- Infrastructure
       |        +---- Deployment
       |
       +---- Security
                |
                +---- Application Security
                +---- Security Testing
```

### Why Is This Structure Effective?

**1. Clear Ownership**

Each department has its own organizational area.

**2. Better Access Control**

Permissions can be assigned at appropriate levels.

**3. Shared Resources**

Teams can use applicable Group-level variables and runners.

**4. Easier Administration**

Administrators can manage membership centrally.

**5. Scalability**

New teams and projects can be added without reorganizing the entire organization.

---

# 19. Understanding Group Permissions vs Project Permissions

This is an important concept.

GitLab provides access control at multiple levels.

### Group-Level Permissions

These permissions apply to a Group and may be inherited by eligible subgroups and projects.

Example:

```text
Tech Solutions
```

A Developer added to this Group may receive applicable access to its projects.

### Project-Level Permissions

These permissions are granted directly to an individual project.

Example:

```text
Expense Tracker
```

A user can receive access to this project without being added to the parent Group.

### Comparison

| Group Permissions | Project Permissions |
|---|---|
| Managed at Group level | Managed at Project level |
| Can apply to descendant resources | Apply to a particular project |
| Useful for organization-wide access | Useful for project-specific access |
| Can be inherited | Direct membership |
| Easier to manage large teams | Useful for individual exceptions |

### Example

Suppose:

```text
Tech Solutions
       |
       +---- Backend
       |       |
       |       +---- Expense API
       |
       +---- Frontend
               |
               +---- Expense Dashboard
```

Developer A is added to the parent Group as Developer.

Developer B is added directly to the Expense API project as Reporter.

Their access is different.

Developer A may inherit Developer access to eligible projects in both subgroups.

Developer B has direct Reporter access to the Expense API project only, unless they have other access grants.

### Important

Always check effective permissions rather than looking at only one membership entry.

---

# 20. Practical Project: Design a GitLab Organization

Now let's build a realistic organizational structure.

### Objective

Create a company Group with multiple Subgroups and Projects.

Suppose your company is:

```text
Tech Solutions
```

### Step 1: Create Parent Group

Create:

```text
tech-solutions
```

Visibility:

```text
Private
```

### Step 2: Create Engineering Subgroup

Inside Tech Solutions, create:

```text
engineering
```

### Step 3: Create Backend Subgroup

Inside Engineering, create:

```text
backend
```

### Step 4: Create Frontend Subgroup

Inside Engineering, create:

```text
frontend
```

### Step 5: Create DevOps Subgroup

Inside Tech Solutions, create:

```text
devops
```

### Step 6: Create Projects

Inside Backend:

```text
expense-api
authentication-api
payment-api
```

Inside Frontend:

```text
expense-dashboard
admin-panel
```

Inside DevOps:

```text
deployment-scripts
infrastructure
```

### Final Structure

```text
Tech Solutions
       |
       +---- Engineering
       |        |
       |        +---- Backend
       |        |       |
       |        |       +---- Expense API
       |        |       +---- Authentication API
       |        |       +---- Payment API
       |        |
       |        +---- Frontend
       |                |
       |                +---- Expense Dashboard
       |                +---- Admin Panel
       |
       +---- DevOps
       |        |
       |        +---- Deployment Scripts
       |        +---- Infrastructure
       |
       +---- Quality Assurance
                |
                +---- Automation Testing
```

### Step 7: Add Members

Example:

| Team Member | Group | Role |
|---|---|---|
| Company Administrator | Tech Solutions | Owner |
| Backend Lead | Backend | Maintainer |
| Backend Developer | Backend | Developer |
| Frontend Lead | Frontend | Maintainer |
| Frontend Developer | Frontend | Developer |
| DevOps Engineer | DevOps | Developer |
| QA Engineer | Quality Assurance | Reporter |

### Step 8: Configure Group Variables

Example:

```text
STAGING_HOST
NODE_ENV
```

Configure sensitive credentials separately using suitable protected and masked settings.

### Step 9: Configure Runners

Set up a Group Runner for eligible CI/CD jobs.

### Expected Result

You now have an organized GitLab structure similar to what a software development company might use.

---

# 21. Important Group Management Best Practices

| Practice | Explanation |
|---|---|
| Use meaningful Group names | Improve organization |
| Use Subgroups logically | Avoid flat project structures |
| Apply least privilege | Give minimum required access |
| Use inherited permissions carefully | Understand effective access |
| Review Group members | Remove unnecessary access |
| Use Group Access Tokens carefully | Limit automation permissions |
| Use Group-level CI/CD variables | Share appropriate configuration |
| Protect sensitive variables | Secure credentials |
| Use Group Runners appropriately | Share CI/CD infrastructure |
| Avoid excessive nesting | Keep navigation manageable |
| Review sharing settings | Prevent unintended access |
| Document organization structure | Help new developers understand it |

---

# 22. Interview Questions and Answers

### Q1. What is a GitLab Group?

A GitLab Group is an organizational container used to manage related projects, subgroups, and members.

### Q2. Why do we use GitLab Groups?

Groups help organize projects, manage permissions, share resources, and simplify administration.

### Q3. What is a GitLab namespace?

A namespace is the organizational naming and path structure used to identify users, Groups, and projects.

### Q4. What is the difference between a Group name and a Group path?

The Group name is the display name, while the Group path is the URL-friendly identifier.

### Q5. What are GitLab Group visibility levels?

Private, Internal, and Public, subject to the GitLab deployment configuration.

### Q6. What is a Group member?

A Group member is a user who has been granted access to a Group.

### Q7. What are the common GitLab access roles?

Guest, Planner, Reporter, Developer, Maintainer, and Owner, with Owner being a Group-level role.

### Q8. What is permission inheritance?

Permission inheritance allows applicable access granted at a parent Group level to flow down to eligible subgroups and projects.

### Q9. What is a Subgroup?

A Subgroup is a Group created inside another Group.

### Q10. Why do organizations use Subgroups?

They help organize departments, teams, and projects hierarchically.

### Q11. What is a nested Group?

A nested Group is a Group that exists multiple levels below a parent Group.

### Q12. What is the difference between direct and inherited membership?

Direct membership is assigned at a particular Group or Project, while inherited membership comes from an ancestor Group.

### Q13. What is a Group Access Token?

It is a Group-associated credential used by automation and integrations within its configured permissions.

### Q14. What is the difference between Group Access Token and Project Access Token?

A Group Access Token is associated with a Group, while a Project Access Token is associated with an individual project.

### Q15. What are Group-level CI/CD variables?

They are pipeline variables configured at the Group level for use by eligible descendant projects.

### Q16. What is a Group Runner?

A Group Runner is a GitLab Runner associated with a Group and made available to eligible projects.

### Q17. What is Group sharing?

It allows supported Groups or Projects to share access with other teams or Groups.

### Q18. What is the difference between Group and Project permissions?

Group permissions are managed at the organizational level and can be inherited, while Project permissions are granted directly to individual projects.

### Q19. Can a user have different roles in different GitLab projects?

Yes. A user's effective access can differ depending on direct membership, inherited membership, and other access grants.

### Q20. Why should organizations avoid excessive Group nesting?

Excessive nesting makes the organizational structure harder to understand and maintain.

### Q21. What is the principle of least privilege?

It means granting only the permissions required to perform a particular responsibility.

### Q22. Can multiple projects use the same Group Runner?

Yes, when the Runner is configured and available to those projects.

### Q23. What happens if a user has multiple access grants?

GitLab evaluates applicable access grants, and the effective role generally reflects the highest applicable permission.

### Q24. How would you organize a large software development company in GitLab?

I would create a parent Group for the company, Subgroups for departments, nested Subgroups for specialized teams, and Projects inside the relevant teams.

---

# 23. Knowledge Check

Try answering these questions without looking at the notes.

1. What is a GitLab Group?
2. Why do organizations use Groups?
3. How do you create a Group?
4. What is a namespace?
5. What is the difference between a Group name and a Group path?
6. What are Group visibility levels?
7. What is a Group member?
8. What are the common GitLab access roles?
9. What is the difference between Maintainer and Owner?
10. What is permission inheritance?
11. What is a Subgroup?
12. How do you create a Subgroup?
13. What is a nested Group?
14. Why are nested Groups useful?
15. What is the difference between direct and inherited membership?
16. What is a Group Access Token?
17. How is it different from a Project Access Token?
18. What are Group-level CI/CD variables?
19. What is a Group Runner?
20. Can multiple projects use a Group Runner?
21. What is Group sharing?
22. What is the difference between Group and Project permissions?
23. How does GitLab help large organizations manage access?
24. Why is least privilege important?
25. Design a GitLab Group structure for a company with Backend, Frontend, QA, and DevOps teams.

---

# 24. Final Revision

| Topic | Key Point |
|---|---|
| Group | Organizes related projects and subgroups |
| Namespace | Organizational naming and path structure |
| Group Path | URL-friendly Group identifier |
| Group Visibility | Private, Internal, Public |
| Group Members | Users with Group access |
| Guest | Limited access |
| Planner | Planning-oriented access where available |
| Reporter | Read-oriented access |
| Developer | Development access |
| Maintainer | Management and maintenance access |
| Owner | Full Group administration |
| Permission Inheritance | Parent Group access can flow down |
| Subgroup | Group inside another Group |
| Nested Group | Group at a deeper hierarchy level |
| Group Access Token | Group-associated automation credential |
| Group Variables | Shared CI/CD configuration |
| Group Runner | Runner associated with a Group |
| Group Sharing | Controlled access sharing |
| Direct Membership | Access assigned directly |
| Inherited Membership | Access received from parent Group |
| Least Privilege | Minimum required permissions |

---

# Phase 43 Completed

You now understand:

- GitLab Groups.
- Group creation.
- Namespaces.
- Group URLs and paths.
- Group visibility.
- Group members.
- Group roles and permissions.
- Permission inheritance.
- Multiple projects inside Groups.
- Subgroups.
- Nested Group structures.
- Group Access Tokens.
- Group-level CI/CD variables.
- Group Runners.
- Group sharing.
- Enterprise GitLab organization structures.
- Group vs Project permissions.

## Next Phase: Phase 44 – GitLab Merge Requests

Topics we will cover:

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

**Next: Phase 44 – GitLab Merge Requests.**