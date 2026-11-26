# Phase 70: Open Source Contribution – Complete Learning Guide

## 1. What Is Open-Source Software?

**Open-source software** is software whose source code is publicly available under a license that allows people to use, inspect, modify, and redistribute it under specified conditions.

Developers around the world can contribute to open-source projects.

Examples of popular open-source projects include:

| Project | Purpose | Technology |
|---|---|---|
| React | Building user interfaces | JavaScript |
| Next.js | Full-stack React applications | JavaScript, TypeScript |
| Node.js | JavaScript runtime | C++, JavaScript |
| MongoDB | Document database | C++, JavaScript |
| VS Code | Code editor | TypeScript |
| Git | Version control | C |

Official project websites:

- [React](https://react.dev/?utm_source=chatgpt.com)
- [Next.js](https://nextjs.org/?utm_source=chatgpt.com)
- [Node.js](https://nodejs.org/?utm_source=chatgpt.com)
- [MongoDB](https://www.mongodb.com/?utm_source=chatgpt.com)
- [VS Code](https://code.visualstudio.com/?utm_source=chatgpt.com)

### Example

Suppose you discover a bug in a React application.

You can:

1. Find the project's source code.
2. Understand the problem.
3. Modify the code.
4. Test your changes.
5. Submit a Pull Request.
6. Allow project maintainers to review your contribution.

If your contribution is accepted, it can become part of the official project.

---

# 2. Why Should Developers Contribute to Open Source?

Open-source contribution provides several benefits.

### 1. Real-World Experience

You work with production-level code written by experienced developers.

### 2. Improve Programming Skills

You learn:

- Code architecture.
- Debugging.
- Testing.
- Git workflows.
- Code reviews.
- Documentation.
- Software design patterns.

### 3. Learn Team Collaboration

You interact with developers from different countries and technical backgrounds.

### 4. Build Your Developer Profile

Your accepted contributions become part of your public development history.

### 5. Understand Professional Development

You experience how real software projects are maintained.

### 6. Networking

You can connect with maintainers and other developers.

**Important:** Open-source contribution is valuable, but the quality and substance of your contributions matter more than the number of contributions.

---

# 3. Understanding Open-Source Licenses

Before contributing to an open-source project, understand its license.

A license defines the legal permissions and restrictions associated with using, modifying, and distributing software.

### Common Open-Source Licenses

| License | Main Characteristics |
|---|---|
| MIT | Permissive; allows broad use, modification, and distribution with required notices |
| Apache 2.0 | Permissive; includes explicit patent-related provisions |
| GPL 3.0 | Strong copyleft; distribution of covered derivative works has source-sharing requirements |
| LGPL | Weaker copyleft than GPL; commonly used for libraries |
| BSD | Permissive license with conditions that vary by version |
| Mozilla Public License 2.0 | File-level copyleft approach |

### MIT License Example

A simplified representation of the MIT license:

```text
MIT License

Copyright (c) 2026 Example Developer

Permission is hereby granted, free of charge,
to any person obtaining a copy of this software
to use, copy, modify, merge, publish, distribute,
sublicense, and/or sell copies of the software.

The copyright notice and permission notice
must be included in substantial portions
of the software.
```

### Important License Concepts

**Permissive License**

Allows broad use and redistribution, subject to its conditions.

Examples:
- MIT
- Apache 2.0
- BSD

**Copyleft License**

Requires certain redistributed derivative works to remain under the same or compatible license terms.

Examples:
- GPL
- LGPL (with different, more limited obligations)

### Where Can You Find a Project's License?

Usually in the repository root:

```text
project/
│
├── LICENSE
├── README.md
├── package.json
└── src/
```

**Important:** Never assume that publicly visible code is automatically open source. Check the license before using or redistributing it.

---

# 4. Understanding How Open-Source Projects Work

Most open-source projects have maintainers and contributors.

### Project Roles

| Role | Responsibility |
|---|---|
| Project Owner | Owns or leads the project |
| Maintainer | Reviews and manages contributions |
| Contributor | Submits code, documentation, or other improvements |
| Reviewer | Reviews proposed changes |
| Community Member | Reports bugs, asks questions, and participates in discussions |

### Typical Contribution Workflow

```text
Find Open-Source Project
          |
          v
Read Documentation
          |
          v
Find an Issue
          |
          v
Fork Repository
          |
          v
Clone Your Fork
          |
          v
Create Feature Branch
          |
          v
Make Changes
          |
          v
Test Changes
          |
          v
Push to Your Fork
          |
          v
Create Pull Request
          |
          v
Maintainer Reviews
          |
          v
Address Feedback
          |
          v
Contribution Merged
```

This is the workflow we will learn in detail.

---

# 5. Finding Open-Source Projects

The first step is finding a project that matches your skills.

Since you are learning JavaScript, React, Next.js, Node.js, TypeScript, and MongoDB, you can start with projects using these technologies.

### GitHub Explore

Visit:

[GitHub Explore](https://github.com/explore?utm_source=chatgpt.com)

You can discover repositories based on programming languages, topics, and popularity.

### GitHub Search

Visit:

[GitHub Repository Search](https://github.com/search?utm_source=chatgpt.com)

Try searching for:

```text
language:javascript
```

```text
language:typescript
```

```text
topic:react
```

```text
topic:nodejs
```

```text
topic:nextjs
```

### GitHub Topics

You can also explore:

- [React repositories](https://github.com/topics/react?utm_source=chatgpt.com)
- [Next.js repositories](https://github.com/topics/nextjs?utm_source=chatgpt.com)
- [Node.js repositories](https://github.com/topics/nodejs?utm_source=chatgpt.com)
- [TypeScript repositories](https://github.com/topics/typescript?utm_source=chatgpt.com)

### What Should You Look For?

Prefer projects that have:

1. A clear README.
2. An active community.
3. Recent commits.
4. Open issues.
5. Contribution guidelines.
6. Automated tests.
7. A clear development setup.

Avoid choosing a project only because it has thousands of stars.

A smaller, well-maintained project can be a better starting point.

---

# 6. Understanding Good First Issues

You do not need to understand an entire large project before making your first contribution.

Many projects label beginner-friendly tasks.

Common labels include:

| Label | Meaning |
|---|---|
| `good first issue` | Suitable for new contributors |
| `beginner-friendly` | Requires relatively little project knowledge |
| `help wanted` | Maintainers are looking for contributors |
| `documentation` | Documentation improvements |
| `bug` | Something is not working correctly |
| `enhancement` | New functionality or improvement |
| `tests` | Missing or improved test coverage |

### Finding Good First Issues

You can search GitHub using:

```text
is:issue is:open label:"good first issue"
```

For JavaScript projects:

```text
is:issue is:open label:"good first issue" language:javascript
```

For TypeScript projects:

```text
is:issue is:open label:"good first issue" language:typescript
```

### What Makes a Good First Issue?

Consider an issue like:

```text
Title: Fix incorrect button spacing on mobile devices

Description:
The submit button overlaps the form on screens
smaller than 480px.

Expected:
The button should remain inside the form
with appropriate spacing.
```

This is a reasonable beginner task because:

- The problem is clearly described.
- The expected behavior is understandable.
- The scope is relatively small.
- You can test it locally.

### Before Starting an Issue

Read the issue carefully.

Check:
- Whether someone is already working on it.
- Whether the maintainer has assigned it.
- Whether the problem still exists.
- Whether additional context is available.
- Whether the issue is suitable for your experience.

If the project requires contributors to claim issues, comment before starting.

---

# 7. What Is Forking?

Forking means creating your own GitHub copy of another user's repository.

Suppose the original repository is:

```text
https://github.com/company/project.git
```

Your fork might be:

```text
https://github.com/your-username/project.git
```

You now have your own repository where you can push changes.

### Original Repository vs Fork

| Original Repository | Fork |
|---|---|
| Maintained by project owners | Owned by you |
| Official project source | Your personal copy |
| Usually restricted write access | You can push your changes |
| Receives accepted contributions | Used to prepare contributions |

### How to Fork a Repository

1. Open the original GitHub repository.
2. Click the **Fork** button.
3. Select your GitHub account.
4. Create the fork.

GitHub creates a copy under your account.

**Important:** A fork is not simply another local branch. It is a separate repository on GitHub.

---

# 8. Cloning Your Fork

After forking, you need a local copy on your computer.

Suppose:

Original repository:

```text
https://github.com/company/project.git
```

Your fork:

```text
https://github.com/your-username/project.git
```

Clone your fork:

```bash
git clone https://github.com/your-username/project.git
```

Navigate into the repository:

```bash
cd project
```

Check the remote:

```bash
git remote -v
```

Expected output:

```text
origin  https://github.com/your-username/project.git (fetch)
origin  https://github.com/your-username/project.git (push)
```

Notice that `origin` points to your fork, not the original repository.

This is important.

You generally push your contribution to your fork and then create a Pull Request against the original repository.

---

# 9. Understanding the Upstream Remote

In open-source contribution, you commonly work with two remotes.

### Origin

Your personal fork.

### Upstream

The original repository maintained by the project owners.

Example:

```text
Original Repository:
https://github.com/company/project.git

Your Fork:
https://github.com/your-username/project.git
```

Configure the original repository as `upstream`:

```bash
git remote add upstream https://github.com/company/project.git
```

Check remotes:

```bash
git remote -v
```

Expected output:

```text
origin    https://github.com/your-username/project.git (fetch)
origin    https://github.com/your-username/project.git (push)

upstream  https://github.com/company/project.git (fetch)
upstream  https://github.com/company/project.git (push)
```

### Why Do We Need Two Remotes?

Because your fork and the original repository can become different over time.

For example:

- The original project receives new commits.
- Your fork remains unchanged.
- You need to synchronize your fork with the original repository.

The `upstream` remote allows you to retrieve those changes.

### Fetch Original Repository Changes

```bash
git fetch upstream
```

This downloads changes from the original repository.

It does not automatically update your local `main`.

### Update Your Local Main Branch

Assuming the original default branch is `main`:

```bash
git switch main
git merge upstream/main
```

Alternatively, if your team or project prefers a linear history:

```bash
git switch main
git rebase upstream/main
```

Then push the updated branch to your fork:

```bash
git push origin main
```

Now your fork's `main` contains the latest changes from the original repository.

**Note:** Check the actual default branch name. Some repositories use `master` or another branch name.

---

# 10. Creating a Contribution Branch

Never make your contribution directly on your local `main` branch.

Create a separate branch.

First:

```bash
git switch main
```

Update it:

```bash
git fetch upstream
git merge upstream/main
```

Create a branch:

```bash
git switch -c fix/mobile-button-spacing
```

Check your current branch:

```bash
git branch --show-current
```

Output:

```text
fix/mobile-button-spacing
```

Now you can safely work on your contribution.

### Why Use a Separate Branch?

Suppose you are working on three different issues.

```text
main
 |
 +---- fix/mobile-button-spacing
 |
 +---- feature/dark-mode
 |
 +---- docs/update-installation-guide
```

Each contribution remains isolated.

This makes it easier to submit separate Pull Requests.

---

# 11. Understanding the Project Before Making Changes

Before editing code, understand how the project works.

Do not immediately start modifying files.

### Step 1: Read README.md

The README usually explains:

- Project purpose.
- Installation instructions.
- Features.
- Technology stack.
- Usage.
- Configuration.

### Step 2: Read CONTRIBUTING.md

This file explains how contributors should work with the project.

Example:

```text
CONTRIBUTING.md
```

It may specify:

- Branch naming conventions.
- Commit message format.
- Coding standards.
- Testing requirements.
- Pull Request guidelines.

### Step 3: Read Package Configuration

For a Node.js project:

```bash
cat package.json
```

Look for:

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "lint": "eslint .",
    "test": "jest"
  }
}
```

This helps you understand how to run and test the project.

### Step 4: Understand Project Structure

Example:

```text
project/
│
├── src/
│   ├── components/
│   ├── hooks/
│   ├── services/
│   └── utils/
│
├── tests/
│
├── public/
│
├── package.json
├── README.md
└── CONTRIBUTING.md
```

### Step 5: Run the Project Locally

Install dependencies:

```bash
npm ci
```

Start development:

```bash
npm run dev
```

Run tests:

```bash
npm test
```

Run linting:

```bash
npm run lint
```

The actual commands depend on the project.

---

# 12. Making Your First Contribution

Let's understand a practical example.

Suppose an open-source React project has a bug:

**Issue:** The submit button does not have enough spacing on mobile screens.

You have forked and cloned the repository.

### Step 1: Create a Branch

```bash
git switch -c fix/mobile-button-spacing
```

### Step 2: Find the Relevant Component

Example:

```text
src/components/SubmitButton.jsx
```

Existing code:

```jsx
function SubmitButton() {
  return (
    <button className="submit-button">
      Submit
    </button>
  );
}

export default SubmitButton;
```

### Step 3: Fix the Issue

Suppose the project uses CSS:

```css
.submit-button {
  width: 100%;
  padding: 12px 20px;
}

@media (max-width: 480px) {
  .submit-button {
    margin-top: 16px;
  }
}
```

### Step 4: Test Your Changes

Run the project:

```bash
npm run dev
```

Test the component on different screen sizes.

Run linting:

```bash
npm run lint
```

Run tests:

```bash
npm test
```

### Step 5: Inspect Changes

```bash
git status
```

```bash
git diff
```

### Step 6: Stage Changes

```bash
git add src/components/SubmitButton.jsx
```

### Step 7: Commit Changes

Use Conventional Commits:

```bash
git commit -m "fix(ui): improve mobile submit button spacing"
```

### Step 8: Push Your Branch

```bash
git push -u origin fix/mobile-button-spacing
```

Your contribution is now available in your fork.

---

# 13. Creating Your First Open-Source Pull Request

After pushing your branch, visit your fork on GitHub.

GitHub may display a message:

```text
Compare & pull request
```

Click it.

### Configure the Pull Request

Make sure the branches are correct.

| Setting | Value |
|---|---|
| Base repository | Original project |
| Base branch | `main` |
| Head repository | Your fork |
| Compare branch | `fix/mobile-button-spacing` |

The direction should be:

```text
Your Fork
   |
   v
Your Feature Branch
   |
   v
Original Repository
   |
   v
Main Branch
```

### Example Pull Request

Title:

```text
fix(ui): improve mobile submit button spacing
```

Description:

```markdown
## Description

Fixed the submit button spacing on mobile screens.

## Changes

- Added responsive spacing for screens below 480px.
- Improved button layout on mobile devices.

## Testing

- Tested on desktop screens.
- Tested on mobile viewport sizes.
- Verified existing functionality.

## Related Issue

Closes #123
```

Click **Create Pull Request**.

Congratulations! You have submitted your first open-source contribution.

---

# 14. Understanding Pull Request Reviews

After submitting a PR, project maintainers review your changes.

They may:

1. Approve your changes.
2. Request changes.
3. Leave comments.
4. Ask questions.
5. Suggest alternative implementations.

### Example Review Comment

```text
The margin value should be defined
using the project's spacing variables.

Please avoid introducing a new arbitrary value.
```

You should understand the feedback and update your code.

### Updating Your Pull Request

Make the requested changes locally:

```bash
git add .
git commit -m "fix(ui): use project spacing variable"
```

Push again:

```bash
git push
```

Your existing PR automatically receives the new commit.

You do not need to create another Pull Request.

### Important Review Etiquette

- Do not take technical feedback personally.
- Ask questions when suggestions are unclear.
- Explain your implementation when necessary.
- Avoid arguing without technical reasoning.
- Respond respectfully.
- Make requested changes when appropriate.
- Explain when you disagree and provide evidence.

---

# 15. Understanding Contribution Guidelines

Many open-source projects have a `CONTRIBUTING.md` file.

Example:

```markdown
# Contributing Guidelines

## 1. Fork the Repository

Create your own copy of the project.

## 2. Create a Branch

Use descriptive branch names.

Example:
feature/add-dark-mode

## 3. Follow Coding Standards

Use ESLint and Prettier.

## 4. Write Tests

Add tests for new functionality.

## 5. Follow Commit Conventions

Use Conventional Commits.

## 6. Create a Pull Request

Provide a clear description of your changes.
```

Some projects also provide:

- `CODE_OF_CONDUCT.md`
- `SECURITY.md`
- `SUPPORT.md`
- Issue templates.
- Pull Request templates.

Read these documents before contributing.

They define how the community expects contributors to behave.

---

# 16. Handling Conflicts During Open-Source Contributions

Suppose you created a feature branch yesterday.

Today, the original repository receives new changes.

Your branch may now be behind upstream.

### Step 1: Fetch Upstream

```bash
git fetch upstream
```

### Step 2: Switch to Your Contribution Branch

```bash
git switch fix/mobile-button-spacing
```

### Step 3: Rebase on Latest Upstream Main

```bash
git rebase upstream/main
```

If conflicts occur:

```bash
git status
```

Open conflicting files and resolve the conflicts.

Then:

```bash
git add .
git rebase --continue
```

If you want to cancel:

```bash
git rebase --abort
```

### Step 4: Push Updated Branch

If the branch is already published and rebase changed its history:

```bash
git push --force-with-lease
```

Use this only when you control the contribution branch and understand the history rewrite.

**Important:** If the project has a different contribution workflow, follow its instructions.

---

# 17. Keeping Your Fork Updated

This is a particularly important skill.

Suppose the original repository receives 50 new commits.

Your fork's `main` is now outdated.

You should synchronize it periodically.

### Complete Synchronization Workflow

Check remotes:

```bash
git remote -v
```

Fetch original changes:

```bash
git fetch upstream
```

Switch to local main:

```bash
git switch main
```

Merge original main:

```bash
git merge upstream/main
```

Push updated main to your fork:

```bash
git push origin main
```

Your fork is now synchronized.

### Important Difference

```bash
git fetch upstream
```

Downloads changes from the original repository.

```bash
git merge upstream/main
```

Integrates those changes into your current branch.

```bash
git push origin main
```

Uploads the updated local branch to your fork.

---

# 18. Types of Open-Source Contributions

Open-source contribution does not always mean writing application code.

You can contribute in many ways.

| Contribution Type | Example |
|---|---|
| Bug Fix | Fix an incorrect calculation |
| New Feature | Add dark mode |
| Documentation | Improve installation instructions |
| Tests | Add missing unit tests |
| Performance | Optimize expensive operations |
| Accessibility | Improve keyboard navigation |
| Translation | Translate documentation |
| Refactoring | Improve code structure |
| Typings | Add TypeScript definitions |
| Security | Fix a verified security vulnerability |

### Recommended Starting Order

For someone building experience with JavaScript and full-stack development:

1. Documentation corrections.
2. Small UI fixes.
3. Small bug fixes.
4. Unit tests.
5. Small React or Node.js features.
6. Larger architectural changes.

This progression helps you become familiar with a project before tackling complex changes.

---

# 19. Understanding Open-Source Etiquette

Open-source projects are communities.

Professional communication is important.

### Good Practices

**1. Search Before Creating an Issue**

Avoid reporting a problem that has already been reported.

**2. Be Specific**

Instead of:

```text
The application is broken.
```

Provide:

```text
The login API returns HTTP 500
when the password field is empty.

Expected:
HTTP 400 with a validation error.
```

**3. Do Not Submit Unrelated Changes**

If your issue concerns button spacing, avoid modifying unrelated database code in the same PR.

**4. Do Not Demand Immediate Reviews**

Maintainers may be volunteers with limited time.

**5. Follow Project Standards**

Different repositories may have different coding and testing conventions.

**6. Respect Decisions**

Maintainers are responsible for the project's direction and final integration decisions.

**7. Never Submit Unverified Changes**

Always test your contribution to the extent possible.

---

# 20. Open-Source Contribution Security

Open-source development also requires security awareness.

### Important Security Rules

1. Never expose personal access tokens.
2. Never commit `.env` files.
3. Never include production database credentials.
4. Do not execute unknown scripts without reviewing them.
5. Do not blindly install untrusted dependencies.
6. Review changes before running commands.
7. Follow the project's security reporting process.

### Example: Accidentally Committing a Secret

Suppose you accidentally commit:

```env
JWT_SECRET=super-secret-value
```

Deleting the file in a later commit does not remove the secret from Git history.

You should:

1. Rotate or revoke the exposed secret immediately.
2. Notify the appropriate project maintainers.
3. Follow the project's security response procedure.
4. Remove the secret from history if required and coordinate the rewrite.

**Remember:** Removing a secret from Git history does not make an already exposed credential safe again.

---

# 21. Advanced: Understanding `origin`, `upstream`, and Fork Workflows

Let's summarize the complete architecture.

Suppose:

```text
Original Repository:
github.com/company/project

Your Fork:
github.com/your-username/project
```

Your local repository contains:

```text
Local Repository
      |
      |
      +------ origin
      |         |
      |         v
      |     Your Fork
      |
      +------ upstream
                |
                v
          Original Repository
```

### Important Commands

| Command | Meaning |
|---|---|
| `git remote add upstream URL` | Add original repository |
| `git remote -v` | List remotes |
| `git fetch upstream` | Download original changes |
| `git fetch origin` | Download fork changes |
| `git merge upstream/main` | Integrate original main |
| `git push origin main` | Update your fork |
| `git push origin feature/branch` | Push contribution branch |

### Remember

- `origin` usually points to your fork.
- `upstream` usually points to the original repository.
- You generally fetch from upstream.
- You generally push your contribution to origin.
- Your Pull Request goes from your fork to the original repository.

---

# 22. Practical Project: Make Your First Open-Source Contribution

Now let's put everything together.

### Objective

Find an open-source JavaScript or TypeScript project and submit a small contribution.

### Step 1: Find a Repository

Visit:

[GitHub Good First Issues](https://github.com/topics/good-first-issue?utm_source=chatgpt.com)

Choose a JavaScript or TypeScript project.

### Step 2: Understand the Repository

Read:

```text
README.md
CONTRIBUTING.md
LICENSE
CODE_OF_CONDUCT.md
```

### Step 3: Find an Issue

Choose an issue that:
- Is still open.
- Has a clear description.
- Is suitable for your skills.
- Is not already being handled by someone else.

### Step 4: Fork the Repository

Create your own GitHub fork.

### Step 5: Clone Your Fork

```bash
git clone https://github.com/your-username/project.git
```

### Step 6: Configure Upstream

```bash
cd project

git remote add upstream https://github.com/original-owner/project.git
```

### Step 7: Create a Branch

```bash
git switch -c fix/issue-description
```

### Step 8: Install Dependencies

```bash
npm ci
```

### Step 9: Make Your Changes

Modify the relevant files.

### Step 10: Test Your Changes

```bash
npm test
npm run lint
```

Use the actual scripts defined by the project.

### Step 11: Commit

```bash
git add .
git commit -m "fix(ui): correct responsive layout"
```

### Step 12: Push

```bash
git push -u origin fix/issue-description
```

### Step 13: Create Pull Request

Submit a PR against the original repository.

### Step 14: Respond to Feedback

Make additional changes if requested and push them to the same branch.

### Step 15: Wait for Maintainer Review

The maintainer may merge, request more changes, or close the PR with an explanation.

---

# 23. Common Open-Source Contribution Problems

| Problem | Cause | Solution |
|---|---|---|
| Permission denied while pushing | Trying to push to original repository | Push to your fork |
| Fork is outdated | Original repository has new commits | Fetch and integrate upstream |
| Wrong PR target | Incorrect base repository or branch | Verify base and compare branches |
| Merge conflict | Different changes affect overlapping code | Resolve conflicts and test |
| CI failure | Tests, linting, or build failed | Inspect logs and fix the issue |
| PR rejected | Contribution does not match project requirements | Review guidelines and feedback |
| Duplicate contribution | Someone already submitted the same change | Check existing issues and PRs |
| Secret exposed | Credential committed accidentally | Rotate credential immediately |
| Missing dependencies | Incomplete local setup | Follow repository setup instructions |

---

# 24. Important Git Commands for Open-Source Contribution

| Command | Purpose |
|---|---|
| `git clone <url>` | Clone your fork |
| `git remote add upstream <url>` | Add original repository |
| `git remote -v` | Check configured remotes |
| `git fetch upstream` | Fetch original repository changes |
| `git fetch origin` | Fetch your fork's changes |
| `git switch main` | Switch to main |
| `git switch -c <branch>` | Create contribution branch |
| `git merge upstream/main` | Merge upstream main |
| `git rebase upstream/main` | Rebase onto upstream main |
| `git status` | Check repository status |
| `git diff` | Review modifications |
| `git add .` | Stage changes |
| `git commit -m "message"` | Create a commit |
| `git push -u origin <branch>` | Push contribution branch |
| `git push origin main` | Update your fork's main |
| `git log --oneline --graph --all` | Inspect repository history |

---

# 25. Open-Source Contribution Interview Questions

### Q1. What is open-source software?

Software whose source code is available under a license that permits specified forms of use, modification, and distribution.

### Q2. What is forking?

Forking creates your own GitHub copy of another repository under your account.

### Q3. What is the difference between fork and clone?

- Fork creates a separate repository on a hosting platform.
- Clone downloads a repository to your local computer.

### Q4. What is the difference between origin and upstream?

- `origin` generally points to your fork.
- `upstream` generally points to the original repository.

### Q5. Why do developers use upstream?

To retrieve changes from the original repository and keep their forks synchronized.

### Q6. What is a good first issue?

A beginner-friendly issue that has a clear description and a relatively limited scope.

### Q7. What is CONTRIBUTING.md?

A document explaining how developers should contribute to a project.

### Q8. What happens after creating a Pull Request?

Maintainers review the changes, run checks, provide feedback, and may approve and merge the contribution.

### Q9. Can you update a Pull Request after submitting it?

Yes. Push additional commits to the same source branch, and the existing PR updates automatically.

### Q10. Why should you check a project's license?

Because the license defines the permissions and restrictions for using, modifying, and distributing the project's code.

### Q11. Does deleting a secret from the latest commit make it safe?

No. It may still exist in Git history or elsewhere. The exposed credential must be rotated or revoked.

### Q12. Can you contribute without writing code?

Yes. Documentation, testing, translations, accessibility improvements, and issue reporting are also valuable contributions.

---

# 26. Knowledge Check

Try answering these questions without looking at the notes.

1. What is open-source software?
2. What is the purpose of an open-source license?
3. What is the difference between MIT and GPL?
4. What is forking?
5. What is cloning?
6. What is the difference between `origin` and `upstream`?
7. Why do developers create contribution branches?
8. What is a good first issue?
9. What is the purpose of `CONTRIBUTING.md`?
10. How do you add the original repository as an upstream remote?
11. How do you download updates from upstream?
12. How do you synchronize your fork with the original repository?
13. What happens when a maintainer requests changes?
14. How do you update an existing Pull Request?
15. Why should you never commit real credentials?
16. Can documentation improvements count as open-source contributions?
17. What should you do before starting an issue that someone else may already be working on?
18. Why should you read the project's README before modifying code?

---

# 27. Final Revision

| Concept | Key Point |
|---|---|
| Open Source | Software distributed under a license allowing specified forms of access and contribution |
| License | Defines permissions and restrictions |
| Maintainer | Manages the project and reviews contributions |
| Contributor | Submits improvements |
| Fork | Creates your own hosted repository copy |
| Clone | Downloads a repository locally |
| Origin | Usually your fork |
| Upstream | Usually the original repository |
| Good First Issue | Beginner-friendly contribution task |
| Contribution Branch | Separate branch for your work |
| Pull Request | Request to integrate your changes |
| CONTRIBUTING.md | Project contribution instructions |
| Code Review | Maintainer examines proposed changes |
| Upstream Sync | Updates your local work from original repository |
| Open-Source Etiquette | Respectful and professional community participation |

## What You Learned in Phase 70

You now understand:

- What open-source software is.
- Why developers contribute to open source.
- How open-source licenses work.
- How to find repositories and beginner-friendly issues.
- How to fork and clone repositories.
- How `origin` and `upstream` work.
- How to create contribution branches.
- How to understand unfamiliar codebases.
- How to make and test changes.
- How to create Pull Requests.
- How to respond to maintainer feedback.
- How to resolve conflicts.
- How to synchronize your fork.
- How to contribute documentation, tests, bug fixes, and features.
- How to follow professional open-source security and communication practices.

---

## Next Phase: Phase 71 – Git Security Fundamentals

In the next phase, we will cover:

1. Git security fundamentals.
2. Understanding repository security risks.
3. Git authentication and authorization.
4. HTTPS vs SSH authentication.
5. SSH keys and key management.
6. Personal Access Tokens.
7. Secure repository access.
8. Signed commits.
9. GPG and SSH commit signing.
10. Branch protection and rulesets.
11. Preventing unauthorized changes.
12. Dependency security.
13. Supply-chain security.
14. Security auditing.
15. Professional Git security practices.