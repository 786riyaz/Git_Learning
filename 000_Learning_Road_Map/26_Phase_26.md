# Phase 26: GitHub Repository Management

## 1. What Is GitHub Repository Management?

A GitHub repository is a location where your project files, source code, documentation, and Git history are stored.

**GitHub Repository Management** means creating, configuring, organizing, maintaining, and controlling access to repositories.

As a developer, you should know how to:

- Create repositories.
- Configure repository settings.
- Manage files and folders.
- Upload and edit files.
- Manage branches.
- Add collaborators.
- Configure permissions.
- Protect important branches.
- Archive or delete repositories.

Let's understand each concept practically.

---

# 2. Creating a GitHub Repository

You can create a repository in two ways:

1. Through the GitHub website.
2. Through Git commands and GitHub CLI/API workflows.

For now, let's use the GitHub website.

### Step 1: Open GitHub

Visit:

[GitHub](https://github.com?utm_source=chatgpt.com)

Log in to your account.

### Step 2: Create a Repository

1. Click the `+` icon in the top-right corner.
2. Select **New repository**.
3. Enter repository details.

Example:

| Field | Value |
|---|---|
| Repository name | expense-tracker |
| Description | Full-stack expense tracking application |
| Visibility | Private |
| Add README | Checked |
| Add .gitignore | Node |
| Choose a license | MIT (optional) |

Click **Create repository**.

Your repository will look something like this:

```text
expense-tracker/
│
├── .gitignore
└── README.md
```

### Step 3: Understand the Repository URL

Your repository URL will look like:

```text
https://github.com/username/expense-tracker
```

Its HTTPS clone URL will look like:

```text
https://github.com/username/expense-tracker.git
```

You can use this URL to clone the repository.

```bash
git clone https://github.com/username/expense-tracker.git
```

**Important:** The repository page URL and the Git clone URL are related but serve different purposes. The `.git` suffix is commonly used for Git remote URLs.

---

# 3. Repository Naming Conventions

Choosing meaningful repository names is important, especially when managing multiple projects.

### Recommended Naming Rules

1. Use descriptive names.
2. Prefer lowercase letters.
3. Use hyphens to separate words.
4. Avoid unnecessary special characters.
5. Avoid generic names such as `project1` or `test`.

### Good Examples

```text
expense-tracker
ludo-game
portfolio-website
resume-parser
chat-application
ecommerce-backend
```

### Bad Examples

```text
Project123
myproject
newproject-final
test1
abc
```

### Professional Naming Examples

| Project | Repository Name |
|---|---|
| Expense Tracker | expense-tracker |
| Resume Parser | ai-resume-parser |
| Chat Application | real-time-chat-app |
| E-commerce Website | ecommerce-platform |
| Portfolio Website | developer-portfolio |

**Recommendation:** Repository names should communicate the purpose of the project without requiring someone to inspect its source code.

---

# 4. Repository Description and Visibility

When creating a repository, GitHub allows you to configure its description and visibility.

You can also change these settings later.

## 4.1 Repository Description

A description briefly explains what the project does.

Example:

```text
A full-stack expense tracking application built with Next.js,
Node.js, Express, and MongoDB.
```

A good description should answer:

- What is this project?
- What problem does it solve?
- Which technologies does it use?

## 4.2 Repository Visibility

There are two main visibility options.

**Public:**
- Anyone can view the repository.
- Anyone can clone it.
- Suitable for portfolios and open-source projects.

**Private:**
- Only authorized users can access it.
- Suitable for confidential and unpublished projects.

### Changing Repository Visibility

Follow these steps:

1. Open your repository.
2. Click **Settings**.
3. Open the **General** section.
4. Scroll to the **Danger Zone**.
5. Find **Change repository visibility**.
6. Select the desired visibility.
7. Confirm the change.

Be careful when changing a private repository to public. Its source code and Git history may become visible.

---

# 5. Repository Initialization

When creating a repository, GitHub provides several initialization options.

Let's understand them.

## 5.1 Add a README File

A README file explains your project.

Usually named:

```text
README.md
```

GitHub automatically displays it on the repository homepage.

Example:

```markdown
# Expense Tracker

A full-stack application for managing personal expenses.

## Technologies

- Next.js
- Node.js
- Express
- MongoDB

## Features

- User authentication
- Add expenses
- Update expenses
- Delete expenses
- View expense reports
```

We will study README files in detail in Phase 27.

## 5.2 Add .gitignore

A `.gitignore` file specifies intentionally untracked files that Git should ignore.

For a Node.js project, GitHub provides a Node template.

Example:

```gitignore
node_modules/
.env
.env.local
dist/
coverage/
```

This prevents matching untracked files from being added through ordinary `git add` operations.

**Important:** `.gitignore` does not automatically stop tracking files that have already been committed.

If a file is already tracked, adding it to `.gitignore` will not remove it from Git tracking.

To stop tracking a file while keeping it on your computer:

```bash
git rm --cached .env
```

Then commit the change:

```bash
git add .gitignore
git commit -m "chore: ignore environment file"
```

If the file contained credentials, you must also rotate those credentials. Removing a file from the latest commit does not erase it from earlier Git history.

## 5.3 Add a License

A license defines how other people may use, modify, and distribute your software.

Common licenses include:

| License | General Characteristics |
|---|---|
| MIT | Permissive and simple |
| Apache 2.0 | Permissive with explicit patent provisions |
| GPL 3.0 | Copyleft license |
| BSD 3-Clause | Permissive with certain restrictions |

### Example: MIT License

The MIT License generally allows people to:

- Use the software.
- Modify the software.
- Distribute copies.
- Use it commercially.

They must preserve the required copyright and license notice.

**Important:** Without an applicable license, you should not assume that others have permission to reuse your copyrighted code.

---

# 6. Managing Repository Files Through GitHub

GitHub provides a web interface for managing files without using Git commands.

You can:

- Create files.
- Upload files.
- Edit files.
- Delete files.
- Rename files.
- Browse folders.
- View file history.

Let's understand these operations.

## 6.1 Creating a New File

Suppose your repository contains:

```text
expense-tracker/
│
├── README.md
└── .gitignore
```

You want to create:

```text
app.js
```

Steps:

1. Open the repository.
2. Click **Add file**.
3. Select **Create new file**.
4. Enter:

```text
app.js
```

5. Add the following code:

```javascript
function calculateTotal(expenses) {
    return expenses.reduce((total, expense) => {
        return total + expense.amount;
    }, 0);
}

const expenses = [
    { amount: 100 },
    { amount: 200 },
    { amount: 300 }
];

console.log(calculateTotal(expenses));
```

6. Scroll to the commit section.
7. Enter a commit message:

```text
feat: add expense calculation
```

8. Commit the new file.

GitHub creates a commit containing your new file.

## 6.2 Uploading Files

You can upload existing files directly from your computer.

Steps:

1. Open your repository.
2. Click **Add file**.
3. Select **Upload files**.
4. Select files from your computer or drag and drop them.
5. Enter a commit message.
6. Commit the changes.

For example, you can upload:

```text
app.js
package.json
README.md
```

**Important:** Be careful when uploading complete projects. Do not upload:

- `node_modules`
- `.env`
- Private keys
- Build artifacts that do not belong in the repository
- Large generated files unnecessarily

## 6.3 Editing Files

Suppose you want to modify `app.js`.

Steps:

1. Open `app.js`.
2. Click the pencil icon (**Edit this file**).
3. Modify the code.
4. Enter a commit message.
5. Commit the changes.

GitHub creates a new commit containing your modification.

## 6.4 Deleting Files

To delete a file:

1. Open the file.
2. Open the file options menu.
3. Select **Delete file**.
4. Enter a commit message.
5. Commit the deletion.

GitHub records the deletion in Git history.

**Important:** Deleting a file through GitHub does not erase it from previous commits.

## 6.5 Renaming Files

GitHub's web interface supports moving or renaming files through its editing interface.

For example:

```text
old-name.js
```

Rename it to:

```text
expense-calculator.js
```

Git records the resulting changes. Git does not store file renames as a separate object type; rename detection is inferred from changes between snapshots.

---

# 7. Managing Files Using Git Commands

Although GitHub provides a web interface, professional developers generally perform most project file operations locally.

Let's compare the workflows.

| Operation | GitHub Interface | Git Command |
|---|---|---|
| Create file | Add file → Create new file | Create file locally |
| Upload file | Add file → Upload files | `git add` |
| Commit | Commit changes | `git commit` |
| Delete file | Delete file | `git rm` |
| Rename file | Edit/move file | `git mv` |
| Publish changes | Commit through website | `git push` |

### Example: Complete Local Workflow

Create a file:

```text
app.js
```

Add code:

```javascript
console.log("Expense Tracker Application");
```

Check status:

```bash
git status
```

Stage the file:

```bash
git add app.js
```

Commit:

```bash
git commit -m "feat: add application entry point"
```

Push:

```bash
git push
```

Your changes will appear on GitHub.

---

# 8. Managing Repository Branches

Branches allow developers to work on different features without directly modifying the main development branch.

Suppose your repository contains:

```text
expense-tracker/
```

You have the following branches:

```text
main
development
feature/login
feature/expenses
feature/reports
```

### 8.1 Creating a Branch Through GitHub

Steps:

1. Open your repository.
2. Click the branch selector.
3. Enter a new branch name:

```text
feature/login
```

4. Select **Create branch**.

GitHub creates the new branch from the currently selected branch.

### 8.2 Switching Between Branches

Use the branch selector to select another branch.

For example:

```text
main
development
feature/login
```

Selecting a branch changes the repository view to that branch.

### 8.3 Creating Branches Through Git

You can also create branches locally.

```bash
git switch -c feature/login
```

Make changes and commit:

```bash
git add .
git commit -m "feat: implement login page"
```

Push the branch:

```bash
git push -u origin feature/login
```

Now the branch is available on GitHub.

### 8.4 Deleting a Branch

You can delete branches through the GitHub interface or Git commands.

Delete a local branch:

```bash
git branch -d feature/login
```

Delete a remote branch:

```bash
git push origin --delete feature/login
```

**Important:** Do not casually delete important branches such as `main` or long-running release branches.

---

# 9. Understanding Repository Settings

Every GitHub repository has a Settings section.

Repository settings control its configuration, access, integrations, and security.

Important settings include:

| Setting | Purpose |
|---|---|
| General | Repository name, description, visibility |
| Collaborators and teams | Access management |
| Branches | Branch protection and rulesets |
| Tags | Tag-related rules where supported |
| Actions | Workflow permissions and settings |
| Webhooks | External event notifications |
| Deploy keys | SSH access for automation or deployment |
| Secrets and variables | Store values used by workflows |
| Pages | Configure GitHub Pages |
| Security | Security-related repository settings |

Some settings and capabilities depend on your account plan and permissions.

---

# 10. Collaborator Management

GitHub allows you to give other developers access to your repository.

A developer who receives access can be called a collaborator.

### Example

Suppose you have a repository:

```text
expense-tracker
```

You want another developer to help you implement the backend.

You can invite that developer to your repository.

### Adding a Collaborator

1. Open your repository.
2. Click **Settings**.
3. Select **Collaborators** or the relevant access-management section.
4. Click **Add people**.
5. Search for the GitHub username.
6. Select the user.
7. Send the invitation.

The invited user must accept the invitation where required.

### Repository Roles and Permissions

GitHub provides different repository roles.

| Role | General Access |
|---|---|
| Read | View and clone the repository |
| Triage | Manage Issues and Pull Requests without write access to code |
| Write | Contribute code and manage repository content |
| Maintain | Manage the repository without some sensitive administrative permissions |
| Admin | Full repository administration |

The exact capabilities of each role are defined by GitHub's permission model.

### Example

```text
expense-tracker
       |
       +------------------+
       |                  |
    Owner              Collaborators
       |                  |
       |          +-------+-------+
       |          |       |       |
       |        Dev A   Dev B   Dev C
       |          |       |       |
       |       Write   Write   Read
```

The repository owner controls access and permissions.

---

# 11. Branch Protection Rules

Branch protection helps prevent accidental or unauthorized changes to important branches.

For example, your company may want to protect:

```text
main
```

You don't want developers to push unreviewed code directly into production.

Branch protection rules can enforce requirements such as:

- Require Pull Requests before merging.
- Require approvals.
- Require status checks to pass.
- Restrict force pushes.
- Restrict branch deletion.
- Require conversation resolution before merging.

### Example: Protecting the Main Branch

Suppose you have:

```text
main
development
feature/login
```

You want every change to `main` to go through a Pull Request.

A typical workflow is:

```text
Developer
    |
    v
feature/login
    |
    v
Create Pull Request
    |
    v
Code Review
    |
    v
Required Checks Pass
    |
    v
Merge into main
```

### Configuring Branch Protection

Depending on your repository configuration:

1. Open repository Settings.
2. Navigate to **Branches** or **Rulesets**.
3. Create a branch protection rule or ruleset.
4. Specify the target branch, such as `main`.
5. Enable the required protections.
6. Save the configuration.

### Important: Branch Protection vs Rulesets

GitHub provides branch protection rules and repository rulesets.

They overlap in purpose but are not identical.

- Branch protection rules configure protections for matching branches.
- Rulesets provide a broader rule-management mechanism for branches and tags, with additional controls depending on the available features.

We will study collaboration and Pull Request workflows in more detail later.

---

# 12. Archiving a Repository

Sometimes a project is completed and no longer actively maintained.

Instead of deleting it, you can archive it.

An archived repository becomes read-only for normal development activities.

### Why Archive a Repository?

- The project is no longer maintained.
- Development has been discontinued.
- The project is obsolete.
- You want to preserve its history.
- You want to prevent accidental modifications.

### Example

Suppose you have:

```text
old-expense-tracker
```

The project has been replaced by a newer application.

You can archive the old repository instead of deleting it.

### How to Archive

1. Open the repository.
2. Go to Settings.
3. Open General.
4. Scroll to Danger Zone.
5. Select **Archive this repository**.
6. Confirm the operation.

**Important:** Archiving preserves the repository. It does not delete the code or Git history.

---

# 13. Deleting a Repository

Deleting a repository permanently removes that repository from its normal GitHub location.

### When Should You Delete a Repository?

- It was created accidentally.
- It is an unnecessary test repository.
- It contains duplicated work.
- You no longer need it and have confirmed that deletion is appropriate.

### How to Delete

1. Open the repository.
2. Go to Settings.
3. Open General.
4. Scroll to Danger Zone.
5. Select **Delete this repository**.
6. Read the confirmation instructions.
7. Confirm deletion.

### Archive vs Delete

| Feature | Archive | Delete |
|---|---|---|
| Preserves repository | Yes | No, not at its normal location |
| Normal code editing | Disabled | Not applicable |
| Git history retained | Yes | Removed from normal repository access |
| Reversible | Generally, by unarchiving | Recovery may be possible only under GitHub's recovery conditions and time limits |
| Recommended for completed projects | Yes | Only when genuinely unnecessary |

**Recommendation:** Archive a completed project when you may need its code or history later.

Do not treat repository deletion as a secure method of removing secrets. Sensitive information may remain in clones, forks, cached copies, or other locations.

---

# 14. Repository Management Using GitHub CLI

GitHub also provides a command-line tool called GitHub CLI (`gh`).

It allows you to interact with GitHub directly from your terminal.

Official documentation:

[GitHub CLI Documentation](https://cli.github.com/manual/?utm_source=chatgpt.com)

### 14.1 Check Installation

```bash
gh --version
```

### 14.2 Authenticate

```bash
gh auth login
```

Follow the authentication instructions.

### 14.3 Create a Repository

```bash
gh repo create expense-tracker
```

For an interactive setup:

```bash
gh repo create
```

You can also specify options:

```bash
gh repo create expense-tracker --public --source=. --remote=origin --push
```

This command creates a public repository from the current directory, configures the remote, and pushes the local repository.

The current directory should already contain an appropriate Git repository and commit.

### 14.4 View Your Repositories

```bash
gh repo list
```

### 14.5 View Repository Details

```bash
gh repo view
```

### 14.6 Clone a Repository

```bash
gh repo clone OWNER/REPOSITORY
```

Example:

```bash
gh repo clone facebook/react
```

### 14.7 Delete a Repository

```bash
gh repo delete OWNER/REPOSITORY
```

This is a destructive operation. Use it carefully and follow any confirmation prompts.

**Note:** GitHub CLI is optional. You can manage repositories through the GitHub website and ordinary Git commands without installing it.

---

# 15. Practical Project: Manage an Expense Tracker Repository

Let's combine the concepts.

### Objective

Create and configure a repository for a Node.js Expense Tracker project.

### Step 1: Create Repository

Repository name:

```text
expense-tracker
```

Description:

```text
A Node.js application for managing personal expenses.
```

Select:

- Private repository.
- Add README.
- Add Node `.gitignore`.

### Step 2: Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/expense-tracker.git
```

```bash
cd expense-tracker
```

### Step 3: Create Project Structure

```text
expense-tracker/
│
├── config/
│   └── database.js
│
├── controllers/
│   └── expenseController.js
│
├── models/
│   └── expenseModel.js
│
├── routes/
│   └── expenseRoutes.js
│
├── app.js
├── package.json
├── .gitignore
└── README.md
```

### Step 4: Initialize Node.js

```bash
npm init -y
```

### Step 5: Create app.js

```javascript
const http = require("http");

const server = http.createServer((req, res) => {
    res.writeHead(200, {
        "Content-Type": "text/plain"
    });

    res.end("Expense Tracker API");
});

server.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

### Step 6: Commit Changes

```bash
git add .

git commit -m "feat: initialize expense tracker project"
```

### Step 7: Push Changes

```bash
git push
```

### Step 8: Create a Feature Branch

```bash
git switch -c feature/expense-management
```

### Step 9: Make Changes and Push

After implementing your feature:

```bash
git add .

git commit -m "feat: add expense management structure"

git push -u origin feature/expense-management
```

### Step 10: Configure Repository Access

Invite a collaborator through repository Settings.

Give the collaborator an appropriate permission level.

### Step 11: Protect Main

Configure a rule requiring Pull Requests before merging changes into `main`.

Your repository is now configured with a basic professional development workflow.

---

# 16. Common Repository Management Mistakes

| Mistake | Correct Practice |
|---|---|
| Using unclear repository names | Use descriptive names |
| Uploading `node_modules` | Exclude generated dependencies |
| Committing `.env` files | Keep credentials outside Git |
| Giving everyone Admin access | Apply least-privilege permissions |
| Allowing unrestricted changes to `main` | Use branch protection |
| Deleting completed projects | Archive when preservation is useful |
| Creating unnecessary repositories | Organize related work sensibly |
| Ignoring README documentation | Maintain useful project documentation |
| Forgetting to review repository visibility | Verify visibility before publishing |

---

# 17. Interview Questions and Answers

### Q1. What is a GitHub repository?

A GitHub repository is an online Git repository that stores source code, project files, commits, branches, and other project information.

### Q2. How do you create a GitHub repository?

You can create one through the GitHub website using the New Repository option, or use GitHub CLI.

### Q3. What is the purpose of a README file?

A README file provides information about the project, such as its purpose, installation, features, technologies, and usage instructions.

### Q4. What is the purpose of `.gitignore`?

It specifies files and directories that Git should ignore when they are not already tracked.

### Q5. Does `.gitignore` remove files that are already tracked?

No. You must remove the files from Git's index, for example:

```bash
git rm --cached filename
```

### Q6. What is a repository license?

A repository license specifies the permissions and restrictions governing how others may use, modify, and distribute the project's code.

### Q7. What is a GitHub collaborator?

A collaborator is a user who has been granted access to a repository.

### Q8. What are repository permissions?

Repository permissions determine what actions a user can perform, such as reading code, managing Issues, contributing code, or administering repository settings.

### Q9. What is branch protection?

Branch protection is a mechanism for enforcing rules on important branches to prevent unsafe or unauthorized changes.

### Q10. What is the difference between archiving and deleting a repository?

Archiving preserves the repository in a read-only state, whereas deleting removes it from its normal GitHub location.

### Q11. Can we create files directly on GitHub?

Yes. GitHub provides options to create, edit, upload, and delete repository files through its web interface.

### Q12. What is GitHub CLI?

GitHub CLI is a command-line tool that allows developers to interact with GitHub from a terminal.

### Q13. Why should we protect the main branch?

Branch protection helps ensure that changes are reviewed and required checks pass before they are merged into an important branch.

### Q14. What is the difference between Git and GitHub CLI?

Git is a version control system. GitHub CLI is a command-line tool for interacting with GitHub services.

---

# 18. Knowledge Check

Try answering these questions yourself.

1. What is GitHub Repository Management?
2. How do you create a new GitHub repository?
3. What are good repository naming conventions?
4. What is the purpose of a repository description?
5. What is the purpose of a README file?
6. What is the purpose of `.gitignore`?
7. Does `.gitignore` automatically stop tracking an already committed file?
8. What is the purpose of a repository license?
9. How can you create a new file directly on GitHub?
10. How can you upload files to a repository?
11. How can you rename or delete a repository file?
12. How can you create a branch through GitHub?
13. What is a GitHub collaborator?
14. Explain the five main repository permission roles.
15. What is branch protection?
16. What is the difference between branch protection rules and rulesets?
17. What happens when you archive a repository?
18. What is the difference between archiving and deleting?
19. What is GitHub CLI?
20. How can you create a repository using GitHub CLI?

---

# 19. Final Revision

| Topic | Key Point |
|---|---|
| Repository Creation | Create repositories through GitHub or CLI |
| Naming Convention | Use descriptive, readable names |
| Description | Briefly explains project purpose |
| Visibility | Public or Private |
| README | Project documentation |
| `.gitignore` | Excludes matching untracked files |
| License | Defines usage and distribution permissions |
| File Management | Create, upload, edit, rename, delete |
| Branch Management | Create and manage development branches |
| Collaborators | Grant repository access to developers |
| Permissions | Read, Triage, Write, Maintain, Admin |
| Branch Protection | Protect important branches |
| Rulesets | Manage repository rules |
| Archive | Preserve repository in read-only form |
| Delete | Remove repository from normal GitHub access |
| GitHub CLI | Manage GitHub through the terminal |

## Phase 26 Completed

You have learned how to create, configure, organize, maintain, and manage GitHub repositories.

## Next Phase: Phase 27 – GitHub README

Topics:

1. What is a README file?
2. Why README is important.
3. Introduction to Markdown.
4. Markdown headings.
5. Text formatting.
6. Lists and nested lists.
7. Links and images.
8. Tables.
9. Code blocks and syntax highlighting.
10. Adding badges.
11. Adding screenshots.
12. Writing installation instructions.
13. Writing API documentation.
14. Creating a professional README for a Node.js project.
15. README best practices.

**Next: Phase 27 – GitHub README.**