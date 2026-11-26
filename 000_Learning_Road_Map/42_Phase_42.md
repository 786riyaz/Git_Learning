# Phase 42: GitLab Projects – Complete Learning Guide

In Phase 41, we learned the fundamentals of GitLab, its architecture, features, CI/CD, Runners, Groups, Subgroups, and how GitLab compares with GitHub.

Now we will study **GitLab Projects in detail**.

A GitLab Project is the central workspace where you manage your application's source code, branches, commits, Merge Requests, Issues, pipelines, and other development resources.

For example, if you are developing a Next.js Expense Tracker application, you can create a GitLab Project named `expense-tracker` and manage the complete development workflow inside it.

## Topics Covered

1. Understanding GitLab Projects.
2. Creating a blank project.
3. Creating a project from a template.
4. Importing existing repositories.
5. Project visibility settings.
6. Project initialization.
7. README management.
8. `.gitignore` configuration.
9. Project description and topics.
10. Project settings.
11. Project members and permissions.
12. Project access tokens.
13. Project cloning.
14. HTTPS and SSH repository URLs.
15. Managing project branches.
16. Managing project tags.
17. Project activity.
18. Project analytics.
19. Archiving and deleting projects.
20. Practical Expense Tracker project.

---

# 1. Understanding GitLab Projects

A GitLab Project is a workspace that contains a Git repository and additional resources for managing software development.

A project can contain:

- Source code.
- Git branches.
- Commits.
- Tags.
- Merge Requests.
- Issues.
- CI/CD pipelines.
- Wiki.
- Project members.
- Releases.
- Packages.
- Container images.

### Example

Suppose you are developing an Expense Tracker application.

You create a project:

```text
expense-tracker
```

Its structure can look like this:

```text
expense-tracker/
│
├── Repository
│   ├── Source Code
│   ├── Branches
│   ├── Commits
│   └── Tags
│
├── Issues
│
├── Merge Requests
│
├── CI/CD Pipelines
│
├── Wiki
│
├── Releases
│
├── Members
│
└── Project Settings
```

### Project vs Repository

These two terms are related, but they are not identical in GitLab.

| Project | Repository |
|---|---|
| Complete project workspace | Git version-controlled source code |
| Contains repository and other resources | Contains files and commit history |
| Provides Issues and Merge Requests | Provides branches, commits, and tags |
| Contains CI/CD configuration and pipeline information | Stores `.gitlab-ci.yml` as a tracked file |

**Important:** A GitLab Project normally contains one Git repository, but it also provides many features beyond Git version control.

---

# 2. Creating a Blank GitLab Project

Let's create your first GitLab Project.

Open:

[GitLab](https://gitlab.com/?utm_source=chatgpt.com)

### Step 1: Log In

Sign in to your GitLab account.

### Step 2: Create a New Project

From the GitLab interface, select:

```text
New project
```

### Step 3: Select Project Type

GitLab provides different project creation options.

Common options include:

- Create blank project.
- Create from template.
- Import project.

Select:

```text
Create blank project
```

### Step 4: Enter Project Information

Suppose you are creating an Expense Tracker application.

Enter:

| Field | Example |
|---|---|
| Project name | Expense Tracker |
| Project slug | expense-tracker |
| Project URL | Your GitLab namespace |
| Visibility | Private |
| Description | Expense Tracker built using Next.js and Node.js |

### What Is a Project Slug?

A project slug is the URL-friendly identifier generated from the project name.

For example:

```text
Project Name: Expense Tracker

Project Slug: expense-tracker
```

The project URL may look like:

```text
https://gitlab.com/username/expense-tracker
```

### Step 5: Configure Project Initialization

GitLab may provide an option:

```text
Initialize repository with a README
```

If enabled, GitLab creates an initial README and initializes the repository.

For this exercise, enable it.

### Step 6: Create Project

Click:

```text
Create project
```

Your GitLab Project is ready.

---

# 3. Creating a Project From a Template

Sometimes you don't want to start a project from scratch.

You can use an existing template.

A template provides a predefined project structure or starter configuration.

### Example

Suppose you want to create a Node.js application.

Instead of creating every file manually, you can start from an appropriate template when one is available.

### Common Template Categories

Depending on the GitLab version and available templates, you may encounter templates for:

- Node.js.
- Ruby on Rails.
- Spring Boot.
- Python.
- Docker.
- GitLab CI/CD.
- Other application frameworks.

### Template Workflow

```text
New Project
    |
    v
Create from Template
    |
    v
Select Template
    |
    v
Configure Project
    |
    v
Create Project
    |
    v
Customize Source Code
```

### Important

A template is a starting point, not a complete production application.

You may still need to:

- Configure environment variables.
- Install dependencies.
- Configure databases.
- Add authentication.
- Write tests.
- Configure deployment.

---

# 4. Importing Existing Repositories

Suppose you already have a project hosted on GitHub.

Now you want to move it to GitLab.

You can import an existing repository.

GitLab provides different import methods depending on the source and available integrations.

Common sources include:

- GitHub.
- Bitbucket.
- Another Git repository.
- Repository URLs.
- Supported external project sources.

### Example

Suppose your GitHub repository is:

```text
https://github.com/username/expense-tracker.git
```

You want to import it into GitLab.

### General Import Workflow

```text
Existing GitHub Repository
          |
          v
     GitLab Import
          |
          v
    New GitLab Project
          |
          v
   Imported Repository
```

### Alternative: Manual Git Migration

You can also migrate Git history using Git commands.

Clone the existing repository:

```bash
git clone https://github.com/username/expense-tracker.git
```

Move into the directory:

```bash
cd expense-tracker
```

Add GitLab as another remote:

```bash
git remote add gitlab https://gitlab.com/username/expense-tracker.git
```

Push all branches:

```bash
git push gitlab --all
```

Push all tags:

```bash
git push gitlab --tags
```

### Important Difference

| GitLab Import | Manual Git Migration |
|---|---|
| Uses GitLab's import functionality | Uses Git commands |
| May migrate supported project metadata | Primarily transfers Git history and refs |
| Depends on supported source integrations | Works with Git-compatible repositories |
| May require source authentication | Requires access to both repositories |

**Important:** A Git push does not migrate all GitHub or GitLab project metadata, such as Issues, Pull Requests, or settings. Those require separate migration support or manual recreation.

---

# 5. Understanding Project Visibility Settings

GitLab allows you to control who can access your project.

There are three commonly used visibility levels.

### 1. Private

A private project is accessible only to authorized users.

Example:

```text
expense-tracker
Visibility: Private
```

Only users with appropriate access can view the project.

Use private projects for:

- Company applications.
- Internal tools.
- Personal projects.
- Confidential source code.

### 2. Internal

An internal project is generally accessible to authenticated users on a GitLab instance, subject to the instance's configuration.

This visibility option is especially relevant to self-managed environments.

### 3. Public

A public project can be accessed by anyone.

Example:

```text
open-source-calculator
Visibility: Public
```

Anyone can view its publicly available repository content.

### Comparison

| Visibility | Access |
|---|---|
| Private | Authorized users |
| Internal | Authenticated users, subject to configuration |
| Public | Anyone |

### Important

Visibility controls project-level access, but other security settings, protected branches, and resource permissions can impose additional restrictions.

Never assume that making a project public is appropriate for confidential code.

---

# 6. Understanding Project Initialization

When creating a GitLab Project, you may have the option to initialize the repository.

Initialization means creating the initial repository content.

For example:

```text
expense-tracker/
│
└── README.md
```

GitLab creates an initial commit containing the README.

### What Happens Internally?

When you initialize a project with a README:

1. GitLab creates the repository.
2. It adds the README file.
3. It creates an initial commit.
4. It establishes the default branch.

You can then clone the repository and continue development.

### Clone Initialized Project

```bash
git clone https://gitlab.com/username/expense-tracker.git
```

Move into the project:

```bash
cd expense-tracker
```

Check status:

```bash
git status
```

View commit history:

```bash
git log --oneline
```

You should see the initial commit.

### Important: Empty Project vs Initialized Project

| Empty Project | Initialized Project |
|---|---|
| Starts without an initial file commit | Starts with an initial commit |
| May have no default branch yet | Usually has a default branch |
| You can push your existing repository | You need to integrate with the existing initial history |

If you already have a local project, initializing the GitLab repository with a README can sometimes create unrelated histories.

For a beginner, the simplest approach is to clone the initialized GitLab repository and then add your application files.

---

# 7. Understanding README Management

A README file explains what your project does and how to use it.

The standard filename is:

```text
README.md
```

It uses Markdown syntax.

We studied Markdown and professional README writing in Phase 27.

### Example README

```markdown
# Expense Tracker

A full-stack expense tracking application.

## Features

- User authentication
- Add expenses
- Edit expenses
- Delete expenses
- Expense categories
- Monthly reports

## Tech Stack

- Next.js
- Node.js
- Express
- MongoDB

## Installation

Clone the repository:

git clone https://gitlab.com/username/expense-tracker.git

Install dependencies:

npm install

Start development server:

npm run dev
```

### Why Is README Important?

It helps developers understand:

- What the project does.
- Which technologies it uses.
- How to install it.
- How to run it.
- How to configure it.
- How to contribute.

### GitLab README Display

GitLab generally displays the README on the project's overview page when it is located in the repository's root directory.

### Best Practices

1. Use a descriptive project title.
2. Explain the project's purpose.
3. Include installation instructions.
4. Document environment variables without exposing secrets.
5. Provide usage examples.
6. Mention prerequisites.
7. Keep documentation updated.

---

# 8. Understanding `.gitignore` Configuration

`.gitignore` tells Git which untracked files and directories it should ignore.

For a Node.js project, you generally should not commit:

- `node_modules/`
- `.env`
- Build output.
- Temporary files.
- Local logs.

### Example `.gitignore`

Create:

```text
.gitignore
```

Add:

```gitignore
# Dependencies
node_modules/

# Environment variables
.env
.env.local
.env.production

# Build output
.next/
dist/
build/

# Logs
*.log
npm-debug.log*

# Operating system
.DS_Store
Thumbs.db

# Editor
.vscode/
```

### Why Is `.gitignore` Important?

Suppose your project contains:

```text
expense-tracker/
│
├── node_modules/
├── .env
├── .next/
├── src/
├── package.json
└── package-lock.json
```

You generally want Git to track:

```text
src/
package.json
package-lock.json
```

But ignore:

```text
node_modules/
.env
.next/
```

### Important

`.gitignore` does not automatically stop tracking files that are already tracked by Git.

If `.env` was already committed, adding it to `.gitignore` does not remove it from repository history.

To stop tracking it while keeping the local file:

```bash
git rm --cached .env
```

Then commit the change:

```bash
git add .gitignore

git commit -m "chore: ignore environment files"
```

If a secret was committed, revoke or rotate it. Removing the file from the latest commit alone does not remove it from Git history.

---

# 9. Understanding Project Description and Topics

GitLab allows you to provide project metadata.

Two useful examples are:

- Project description.
- Project topics.

### Project Description

A description briefly explains the purpose of the project.

Example:

```text
A full-stack expense tracking application built using
Next.js, Node.js, Express, and MongoDB.
```

A good description should be:

- Short.
- Clear.
- Relevant.
- Easy to understand.

### Project Topics

Topics help categorize a project.

For example:

```text
nextjs
nodejs
express
mongodb
typescript
expense-tracker
```

### Why Are Topics Useful?

They help users understand the technologies and purpose of your project.

They can also improve project discoverability where GitLab's interface supports topic-based browsing or filtering.

### Example

```text
Project: Expense Tracker

Description:
Full-stack personal expense management application.

Topics:
nextjs, nodejs, mongodb, typescript
```

---

# 10. Understanding GitLab Project Settings

GitLab provides project settings to control repository behavior and collaboration.

You can generally access them through:

```text
Project → Settings
```

The exact sections and available options depend on your GitLab version and subscription.

### Important Settings Areas

| Setting | Purpose |
|---|---|
| General | Project name, description, visibility |
| Members | Manage project access |
| Repository | Configure repository-related behavior |
| CI/CD | Configure pipeline-related settings |
| Merge Requests | Configure merge request behavior |
| Integrations | Connect external services |
| Webhooks | Send project events to external systems |
| Access Tokens | Manage project-scoped credentials |
| Pages | Configure GitLab Pages where available |

### Repository Settings

Repository settings may include:

- Default branch.
- Protected branches.
- Push rules.
- Merge request-related options.
- Repository visibility and access behavior.

### CI/CD Settings

CI/CD settings can include:

- Variables.
- Runners.
- Pipeline configuration.
- Job token permissions.
- Pipeline execution controls.

### Why Are Project Settings Important?

They help administrators control how developers interact with the repository and how automated workflows execute.

---

# 11. Understanding Project Members and Permissions

In GitLab, project members are users who have access to a project.

You can invite developers, reviewers, testers, and administrators.

### Common GitLab Project Roles

| Role | General Responsibilities |
|---|---|
| Guest | Limited project access |
| Planner | Planning and work-management capabilities where available |
| Reporter | View project information and contribute to some work-management activities |
| Developer | Contribute code and work with development resources |
| Maintainer | Manage many project-level operations |
| Owner | Full ownership authority, generally at group level rather than an ordinary project membership role |

The exact capabilities depend on the GitLab version, subscription, and project configuration.

### Example Team

Suppose your company is developing an Expense Tracker.

| Team Member | Role |
|---|---|
| Project Manager | Maintainer |
| Backend Developer | Developer |
| Frontend Developer | Developer |
| QA Engineer | Reporter |
| External Viewer | Guest |

### Inviting Members

General workflow:

1. Open your GitLab project.
2. Navigate to the Members section.
3. Select Invite members.
4. Enter the username or email address.
5. Select an appropriate role.
6. Configure access duration if required.
7. Send the invitation.

### Why Are Roles Important?

Roles determine what users can do.

For example:

- A Developer can contribute code.
- A Maintainer can manage many project settings and operations.
- A Reporter generally has more visibility than a Guest.

### Best Practice

Give users the minimum permissions necessary for their responsibilities.

This is called the **principle of least privilege**.

---

# 12. Understanding Project Access Tokens

A Project Access Token is a credential associated with a particular GitLab project.

It allows applications, scripts, or automation systems to authenticate with GitLab using the token's configured permissions.

### Example

Suppose you have an automated deployment script.

It needs to access a specific project.

Instead of using your personal account credentials, you can create a project-scoped token with the necessary permissions.

### Token Characteristics

A project access token can have:

- A token name.
- An expiration date.
- Selected scopes.
- An associated bot identity, depending on the configuration.

### Common Scopes

| Scope | General Purpose |
|---|---|
| `read_repository` | Read repository data |
| `write_repository` | Read and write repository data through supported Git operations |
| `read_api` | Read API resources |
| `api` | Broad API access within the token's permitted context |

Use the narrowest scope required.

### Example Use Case

Suppose a deployment automation script needs to clone a private repository.

A token with suitable repository read access may be used.

Example:

```bash
git clone https://oauth2:TOKEN@gitlab.com/group/project.git
```

**Security warning:** Do not write actual tokens directly into scripts, command histories, or source files. Use a secure credential manager or protected CI/CD variables.

### Project Access Token vs Personal Access Token

| Project Access Token | Personal Access Token |
|---|---|
| Associated with a project | Associated with a user |
| Project-scoped access | User-based access |
| Useful for project automation | Useful for personal integrations and automation |
| Does not rely on sharing a user's password | Does not require sharing a user's password |

---

# 13. Understanding Project Cloning

Cloning means creating a local copy of a Git repository.

GitLab supports cloning through HTTPS and SSH.

### HTTPS Clone

Example:

```bash
git clone https://gitlab.com/username/expense-tracker.git
```

### SSH Clone

Example:

```bash
git clone git@gitlab.com:username/expense-tracker.git
```

### What Happens During Cloning?

When you execute:

```bash
git clone <repository-url>
```

Git:

1. Creates a local project directory.
2. Downloads the repository's Git objects and required history.
3. Creates the `.git` directory.
4. Configures the remote.
5. Creates remote-tracking references.
6. Checks out the selected default branch.

### Verify the Remote

```bash
git remote -v
```

Example:

```text
origin  https://gitlab.com/username/expense-tracker.git (fetch)
origin  https://gitlab.com/username/expense-tracker.git (push)
```

### Clone Into a Custom Directory

```bash
git clone https://gitlab.com/username/expense-tracker.git my-expense-app
```

This creates the local directory:

```text
my-expense-app/
```

### Important

Cloning a project does not automatically give you permission to push changes.

You need the appropriate repository permissions and authentication.

---

# 14. Understanding HTTPS and SSH Repository URLs

GitLab supports two common ways to authenticate Git operations.

## A. HTTPS

Example:

```text
https://gitlab.com/username/expense-tracker.git
```

You can authenticate using supported credential mechanisms, such as a Personal Access Token or Git Credential Manager.

### Advantages

- Easy to configure.
- Works through standard HTTPS connections.
- Useful in many corporate environments.

## B. SSH

Example:

```text
git@gitlab.com:username/expense-tracker.git
```

SSH uses a public/private key pair.

You configure your public SSH key in GitLab and keep your private key on your computer.

### Advantages

- Convenient after initial setup.
- Avoids repeated token entry when configured correctly.
- Suitable for regular development.

### Comparison

| HTTPS | SSH |
|---|---|
| Uses HTTPS URL | Uses SSH URL |
| Uses supported credential authentication | Uses SSH keys |
| Can use Personal Access Tokens | Uses public/private key authentication |
| Often simpler for beginners | Requires initial SSH configuration |

### Important

GitHub SSH configuration does not automatically configure GitLab authentication.

You may reuse an SSH key if appropriate, or generate a separate key pair and register it with GitLab.

---

# 15. Understanding Project Branch Management

GitLab provides a graphical interface for managing repository branches.

You can also use ordinary Git commands.

### Creating a Branch Through Git

```bash
git switch -c feature/authentication
```

Push it:

```bash
git push -u origin feature/authentication
```

### Viewing Branches

```bash
git branch
```

View remote branches:

```bash
git branch -r
```

View all branches:

```bash
git branch -a
```

### Deleting a Local Branch

```bash
git branch -d feature/authentication
```

### Deleting a Remote Branch

```bash
git push origin --delete feature/authentication
```

### GitLab Branch Interface

Inside the repository's branch section, you can generally:

- View branches.
- Search branches.
- Create branches.
- View the latest commit.
- Delete branches when permitted.
- Compare branch changes.

### Protected Branches

A protected branch restricts certain operations.

For example:

```text
main
```

You can configure GitLab to:

- Restrict direct pushes.
- Allow merging only to selected roles.
- Require Merge Requests.
- Require approvals where supported.

This helps protect important branches.

---

# 16. Understanding Project Tags

A Git tag is a reference to a specific Git object, usually a commit.

Tags are commonly used to mark releases.

Suppose you release your Expense Tracker application.

You can create:

```text
v1.0.0
```

### Create a Lightweight Tag

```bash
git tag v1.0.0
```

### Create an Annotated Tag

```bash
git tag -a v1.0.0 -m "First stable release"
```

### View Tags

```bash
git tag
```

### Push a Specific Tag

```bash
git push origin v1.0.0
```

### Push All Tags

```bash
git push origin --tags
```

### View a Tag

```bash
git show v1.0.0
```

### GitLab Tags Interface

GitLab provides a repository tags section where you can view:

- Tag names.
- Associated commits.
- Creation information.
- Release-related details, where configured.

### Tag vs Branch

| Branch | Tag |
|---|---|
| Movable reference | Normally treated as a fixed release reference |
| Used for ongoing development | Used to mark specific versions |
| Advances when new commits are added | Does not normally advance automatically |
| Can be merged and updated | Usually not used as a development line |

We studied tags and semantic versioning in Phase 34.

---

# 17. Understanding Project Activity

GitLab provides project activity information.

It helps you understand what is happening inside a project.

Depending on the project interface, you may be able to see activities such as:

- New commits.
- Branch creation.
- Merge Requests.
- Issue updates.
- Comments.
- Member activities.
- Releases.

### Example

Suppose your Expense Tracker project has three developers.

You may see activity like:

```text
Developer A pushed 3 commits.

Developer B created a Merge Request.

Developer C opened Issue #25.

Developer A merged Merge Request !18.
```

### Why Is Project Activity Useful?

It helps teams:

- Monitor development progress.
- Track recent changes.
- Understand project collaboration.
- Identify important updates.

---

# 18. Understanding Project Analytics

GitLab provides analytics features to help teams understand project activity and development performance.

The exact analytics available depend on the GitLab offering, subscription, permissions, and project configuration.

### Examples of Analytics

You may encounter:

- Repository analytics.
- Commit statistics.
- Contributor activity.
- Merge Request analytics.
- Issue analytics.
- CI/CD pipeline information.
- Value Stream Analytics.

### Example

Suppose your project receives 50 Merge Requests in one month.

You want to understand:

- How many Merge Requests were merged?
- How long do reviews take?
- How many pipelines failed?
- How frequently does the team release changes?

GitLab's analytics and reporting capabilities can help answer some of these questions.

### Why Are Analytics Useful?

They help organizations:

- Understand development activity.
- Identify bottlenecks.
- Improve review processes.
- Monitor delivery performance.
- Improve engineering workflows.

### Important

Analytics are not a direct measure of developer productivity.

For example, a high commit count does not necessarily mean better software development.

---

# 19. Understanding Archiving and Deleting Projects

Sometimes a project is no longer actively maintained.

GitLab provides options to archive or delete projects.

These operations are different.

## A. Archiving a Project

Archiving makes a project read-only for normal development activities, subject to the platform's behavior and permissions.

Example:

```text
old-expense-tracker
```

You want to preserve it but stop active development.

You can archive it.

### Why Archive?

- Preserve project history.
- Prevent normal development changes.
- Keep old project information.
- Retain access to historical resources.

## B. Deleting a Project

Deleting a project removes it from the active GitLab environment.

Depending on the GitLab configuration, deletion may involve a delayed or recoverable deletion period.

Eventually, the project and associated resources may be permanently removed.

### Archive vs Delete

| Archive | Delete |
|---|---|
| Preserves the project | Removes the project |
| Intended for inactive projects | Intended for projects no longer needed |
| Usually prevents normal modifications | Removes active access |
| Can generally be unarchived by an authorized user | Recovery depends on deletion policy and retention |

### Important

Before deleting a project, verify that:

- You have backups if needed.
- Important repository data is preserved.
- Required project resources have been migrated.
- No deployment or integration depends on it.

---

# 20. Practical Project: Create an Expense Tracker Project in GitLab

Now let's combine everything.

Our objective is to create a GitLab Project and connect it with a local Next.js or Node.js application.

## Step 1: Create a GitLab Project

Create:

```text
expense-tracker
```

Choose:

```text
Visibility: Private
```

Initialize with a README.

## Step 2: Clone the Repository

```bash
git clone https://gitlab.com/username/expense-tracker.git
```

Move into the project:

```bash
cd expense-tracker
```

## Step 3: Create Project Structure

```text
expense-tracker/
│
├── src/
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   └── utils/
│
├── tests/
│
├── .gitignore
├── README.md
├── package.json
└── .gitlab-ci.yml
```

## Step 4: Create `.gitignore`

```gitignore
node_modules/
.env
.env.local
.next/
dist/
build/
*.log
```

## Step 5: Create `package.json`

```json
{
  "name": "expense-tracker",
  "version": "1.0.0",
  "description": "Expense Tracker Application",
  "scripts": {
    "test": "node --test"
  }
}
```

## Step 6: Create a Simple Application File

Create:

```text
src/app.js
```

Add:

```javascript
function calculateTotal(expenses) {
    return expenses.reduce((total, expense) => {
        return total + expense.amount;
    }, 0);
}

module.exports = {
    calculateTotal
};
```

## Step 7: Commit Your Changes

```bash
git add .

git commit -m "feat: initialize expense tracker project"
```

## Step 8: Push to GitLab

```bash
git push origin main
```

## Step 9: Create a Feature Branch

```bash
git switch -c feature/expense-management
```

## Step 10: Create an Issue

On GitLab, create:

```text
Title:
Implement expense management
```

## Step 11: Push Your Feature Branch

After making changes:

```bash
git add .

git commit -m "feat: add expense management"

git push -u origin feature/expense-management
```

## Step 12: Create a Merge Request

On GitLab:

```text
Source Branch:
feature/expense-management

Target Branch:
main
```

Add a description and request a review.

You have now practiced the basic GitLab Project workflow.

---

# 21. Important GitLab Project Best Practices

| Practice | Explanation |
|---|---|
| Use meaningful project names | Make projects easy to identify |
| Add a README | Explain the project |
| Configure `.gitignore` | Prevent unnecessary files from being committed |
| Use private visibility when appropriate | Protect confidential code |
| Use appropriate member roles | Control access |
| Protect important branches | Prevent unauthorized changes |
| Use Merge Requests | Review code before integration |
| Use project access tokens carefully | Limit automation permissions |
| Use tags for releases | Identify software versions |
| Archive inactive projects | Preserve historical projects |
| Back up important data | Reduce data-loss risk |
| Configure CI/CD securely | Protect deployment workflows |

---

# 22. Interview Questions and Answers

### Q1. What is a GitLab Project?

A GitLab Project is a workspace containing a Git repository and related resources such as Issues, Merge Requests, pipelines, and settings.

### Q2. What is the difference between a GitLab Project and a Git repository?

A repository stores source code and Git history, while a project includes the repository and additional collaboration and DevOps features.

### Q3. How do you create a GitLab Project?

Navigate to GitLab, select New Project, choose a creation method, configure project details, and create it.

### Q4. What is a project slug?

A project slug is a URL-friendly identifier used in the project's web address.

### Q5. What are GitLab project visibility levels?

Private, Internal, and Public, subject to the capabilities of the GitLab deployment.

### Q6. What happens when you initialize a project with a README?

GitLab creates a README file and an initial commit, typically establishing the default branch.

### Q7. How can you import an existing GitHub repository into GitLab?

Use GitLab's supported import functionality or migrate the Git repository using Git commands.

### Q8. What is the purpose of `.gitignore`?

It tells Git which untracked files and directories to ignore.

### Q9. Does `.gitignore` remove already tracked files?

No. You must untrack them separately, for example using `git rm --cached`.

### Q10. What is a Project Access Token?

It is a project-associated credential used by automation or integrations with configured permissions.

### Q11. What is the difference between a Project Access Token and a Personal Access Token?

A Project Access Token is associated with a project, whereas a Personal Access Token is associated with a user.

### Q12. What is the difference between HTTPS and SSH cloning?

HTTPS uses HTTPS-based authentication, while SSH uses SSH key authentication.

### Q13. What is a protected branch?

A protected branch has restrictions on operations such as pushing, merging, or deleting.

### Q14. What is a Git tag?

A Git tag is a reference to a Git object, usually used to mark a specific commit or software release.

### Q15. What is the difference between archiving and deleting a project?

Archiving preserves the project while restricting normal development activity. Deleting removes it from the active GitLab environment.

### Q16. What is GitLab Project Activity?

It displays project-related events such as commits, Issues, Merge Requests, and other activities.

### Q17. What is GitLab Project Analytics?

It provides information about development activity and project performance.

### Q18. Why are project members and roles important?

They control which users can access and manage project resources.

### Q19. Can multiple developers work on one GitLab Project?

Yes. Developers can work on separate branches and integrate their changes through Merge Requests.

### Q20. Can GitLab host a Next.js project?

Yes. GitLab can host the Git repository for a Next.js application and automate its testing, building, and deployment using CI/CD.

---

# 23. Knowledge Check

Try answering these questions without looking at the notes.

1. What is a GitLab Project?
2. What is the difference between a Project and a Repository?
3. How do you create a blank project?
4. What is a project slug?
5. What is the difference between a blank project and a template-based project?
6. How can you import a GitHub repository into GitLab?
7. What happens when you initialize a project with a README?
8. What are the three common project visibility levels?
9. What is the purpose of a README file?
10. What is `.gitignore`?
11. Does `.gitignore` remove already tracked files?
12. What is a project description?
13. What are project topics?
14. Where can you find project settings?
15. What are GitLab project member roles?
16. What is the principle of least privilege?
17. What is a Project Access Token?
18. What is the difference between a Project Access Token and a Personal Access Token?
19. What is the difference between HTTPS and SSH cloning?
20. How do you clone a GitLab project?
21. What are protected branches?
22. What is a Git tag?
23. What is the difference between a branch and a tag?
24. What is GitLab Project Activity?
25. What is GitLab Project Analytics?
26. What is the difference between archiving and deleting a project?
27. How do you migrate all Git branches and tags to another remote?
28. How can multiple developers collaborate on one GitLab Project?

---

# 24. Final Revision

| Topic | Key Point |
|---|---|
| GitLab Project | Workspace for software development |
| Repository | Stores Git history and source code |
| Blank Project | Creates a project from scratch |
| Template Project | Starts from a predefined template |
| Import | Brings an existing project into GitLab |
| Visibility | Private, Internal, Public |
| Initialization | Creates initial repository content |
| README | Documents the project |
| `.gitignore` | Ignores specified untracked files |
| Project Description | Explains project purpose |
| Project Topics | Categorize project technologies and purpose |
| Project Settings | Control project behavior |
| Members | Users with project access |
| Project Access Token | Project-associated authentication credential |
| HTTPS | HTTPS-based Git authentication |
| SSH | SSH key-based Git authentication |
| Branches | Independent development lines |
| Tags | References used to mark specific versions |
| Activity | Displays project events |
| Analytics | Provides project activity insights |
| Archive | Preserves an inactive project |
| Delete | Removes a project |

---

# Phase 42 Completed

You now understand GitLab Projects, including creation, configuration, permissions, cloning, branches, tags, activity, analytics, and project lifecycle management.

## Next Phase: Phase 43 – GitLab Groups and Subgroups

Topics we will cover:

1. Understanding GitLab Groups in depth.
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

**Next: Phase 43 – GitLab Groups and Subgroups.**