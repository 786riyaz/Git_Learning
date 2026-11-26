# Phase 29: GitHub Fork – Complete Guide

## 1. What Is Forking in GitHub?

A **Fork** is a personal copy of another user's repository on GitHub.

It allows you to work on someone else's project without directly modifying their original repository.

Forking is commonly used in open-source development.

### Example

Suppose a developer owns this repository:

```text
Original Repository:
github.com/facebook/react
```

You want to contribute to this project.

However, you don't have permission to push changes directly to the original repository.

You can create a fork:

```text
Your Fork:
github.com/YOUR_USERNAME/react
```

Now you have your own GitHub repository containing a copy of the original project.

You can:
- Modify the source code.
- Create branches.
- Commit changes.
- Push changes to your fork.
- Submit a Pull Request to the original repository.

### Visual Representation

```text
              Original Repository
               github.com/owner/project
                         |
                         |
                       FORK
                         |
                         v
                  Your Repository
               github.com/username/project
                         |
                         |
                    Clone Locally
                         |
                         v
                  Your Computer
                         |
                         |
                   Make Changes
                         |
                         v
                   Push to Fork
                         |
                         |
                  Create Pull Request
                         |
                         v
              Original Repository Owner
                         |
                         |
                    Code Review
                         |
                         v
                       Merge
```

**Important:** A fork is a GitHub-side repository copy. It is not the same as cloning a repository onto your computer.

---

# 2. Why Is Forking Used?

Forking is especially useful when contributing to open-source projects.

Imagine you discover an open-source Node.js project.

You want to:
- Fix a bug.
- Add a feature.
- Improve documentation.
- Optimize performance.
- Update dependencies.

You cannot necessarily push directly to the original repository.

Instead, you fork it and work independently.

### Benefits of Forking

| Benefit | Explanation |
|---|---|
| Independent Development | Work without modifying the original repository |
| Open-Source Contribution | Contribute changes through Pull Requests |
| Safe Experimentation | Experiment in your own repository |
| Code Customization | Maintain your own version of a project |
| Collaboration | Propose changes to the original project |
| No Direct Permission Required | You can fork public repositories without being a collaborator, subject to repository policies |

### Real-World Example

Suppose an open-source project has a bug:

```text
Project: Expense Tracker
Bug: Monthly report calculation is incorrect
```

You can:

1. Fork the repository.
2. Clone your fork.
3. Fix the calculation.
4. Push your changes.
5. Create a Pull Request to the original repository.
6. Wait for the maintainer's review.

If accepted, your changes become part of the original project.

---

# 3. Fork vs Clone

This is one of the most important GitHub concepts.

Both Fork and Clone create copies of repositories, but they operate at different levels.

| Feature | Fork | Clone |
|---|---|---|
| Operation | Creates a GitHub-side repository copy | Creates a local repository copy |
| Location | GitHub account | Local computer |
| Purpose | Independent development and contribution | Local development |
| Requires Git installation | No, for the web-based fork operation | Yes |
| Creates a new GitHub repository | Yes | No |
| Preserves Git history | Normally yes, for the copied history | Yes, subject to clone options |
| Common use | Open-source contribution | Local development |

### Example

Original repository:

```text
github.com/owner/project
```

You fork it:

```text
github.com/your-username/project
```

Now you have a fork on GitHub.

Next, you clone your fork:

```bash
git clone https://github.com/your-username/project.git
```

Now you have a local copy on your computer.

### Remember

**Fork = GitHub to GitHub copy.**

**Clone = Remote repository to local computer copy.**

A common open-source workflow uses both.

---

# 4. Understanding Original Repository, Fork, Origin and Upstream

These four terms are extremely important.

Let's understand them carefully.

Suppose a developer owns an original repository:

```text
github.com/original-owner/expense-tracker
```

You fork it:

```text
github.com/your-username/expense-tracker
```

Then you clone your fork:

```bash
git clone https://github.com/your-username/expense-tracker.git
```

Your local repository now has a remote named:

```text
origin
```

By default, `origin` points to your fork.

### Understanding Origin

`origin` is the conventional remote name created by `git clone`.

In this example:

```text
origin
  |
  v
github.com/your-username/expense-tracker
```

You push your changes to `origin`.

```bash
git push origin feature/new-feature
```

### Understanding Upstream

`upstream` is a commonly used remote name for the original repository from which you forked.

In this example:

```text
upstream
    |
    v
github.com/original-owner/expense-tracker
```

You fetch changes from `upstream` to keep your fork synchronized with the original project.

### Complete Architecture

```text
       Original Repository
       original-owner/project
                 |
                 |
               FORK
                 |
                 v
          Your GitHub Fork
          your-username/project
                 |
                 |
               CLONE
                 |
                 v
          Your Local Repository
                 |
          +------+------+
          |             |
        origin        upstream
          |             |
          v             v
      Your Fork    Original Repo
```

### Important Difference

| Term | Meaning |
|---|---|
| Original Repository | The source repository |
| Fork | Your GitHub-side copy |
| Origin | Usually the remote pointing to your fork |
| Upstream | Usually the remote pointing to the original repository |

**Important:** `origin` and `upstream` are just remote names. Git does not assign special behavior to the word `upstream`. You can use other names, but these conventions make collaboration easier.

---

# 5. How to Fork a GitHub Repository

Let's perform the process.

Suppose you want to contribute to an open-source repository.

### Step 1: Open the Original Repository

Visit the repository you want to contribute to.

For example:

```text
https://github.com/owner/project
```

### Step 2: Click Fork

On the repository page, click the **Fork** button.

GitHub opens a page where you can configure the fork.

### Step 3: Select Repository Owner

Choose your personal account or an organization where you have permission to create repositories.

### Step 4: Configure Repository Name

You can generally keep the original repository name or choose another name where supported.

Example:

```text
project
```

### Step 5: Create Fork

Click **Create fork**.

GitHub creates a repository under your account.

Example:

```text
https://github.com/your-username/project
```

You now have your own fork.

### What Gets Copied?

A normal fork generally includes:

- Repository files.
- Git commit history.
- Branches included in the fork.
- Tags and other Git references as applicable.

However, not every repository setting or piece of metadata is necessarily copied.

For example, Issues, Pull Requests, permissions, and repository configuration do not simply become an identical independent copy of the original project's entire collaboration environment.

---

# 6. Cloning Your Fork

After creating a fork, you need to download it to your computer.

Open your fork on GitHub.

Click:

```text
Code → HTTPS
```

Copy the clone URL.

Example:

```text
https://github.com/your-username/project.git
```

Now execute:

```bash
git clone https://github.com/your-username/project.git
```

Navigate into the directory:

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

At this point, your local repository knows about your fork through `origin`.

---

# 7. Configuring the Upstream Remote

This is an important step in professional open-source contribution.

You need to connect your local repository to the original repository.

### Step 1: Identify the Original Repository URL

Example:

```text
https://github.com/original-owner/project.git
```

### Step 2: Add Upstream

Execute:

```bash
git remote add upstream https://github.com/original-owner/project.git
```

This adds another remote to your local repository.

### Step 3: Verify Remotes

```bash
git remote -v
```

Expected output:

```text
origin    https://github.com/your-username/project.git (fetch)
origin    https://github.com/your-username/project.git (push)

upstream  https://github.com/original-owner/project.git (fetch)
upstream  https://github.com/original-owner/project.git (push)
```

Now you have two remotes.

| Remote | Points To | Purpose |
|---|---|---|
| origin | Your fork | Push your contributions |
| upstream | Original repository | Fetch original project updates |

### Important

Normally, you fetch from `upstream` and push to `origin`.

You generally do not need push access to the original repository.

---

# 8. Understanding the Complete Fork Workflow

Let's understand how a developer contributes to an open-source project.

Suppose the original project has:

```text
main
```

You want to add a new feature.

### Step 1: Fork the Repository

Create your fork on GitHub.

### Step 2: Clone Your Fork

```bash
git clone https://github.com/your-username/project.git
```

### Step 3: Navigate Into the Project

```bash
cd project
```

### Step 4: Add Upstream

```bash
git remote add upstream https://github.com/original-owner/project.git
```

### Step 5: Fetch Latest Changes

```bash
git fetch upstream
```

### Step 6: Create a Feature Branch

First, switch to your local main branch:

```bash
git switch main
```

Update it from upstream:

```bash
git merge upstream/main
```

Now create a feature branch:

```bash
git switch -c feature/new-feature
```

### Step 7: Make Changes

Modify the project files.

For example:

```text
src/
├── app.js
└── calculator.js
```

### Step 8: Commit Changes

```bash
git add .

git commit -m "feat: add new calculator feature"
```

### Step 9: Push to Your Fork

```bash
git push -u origin feature/new-feature
```

### Step 10: Create a Pull Request

Open your fork on GitHub.

GitHub may show a **Compare & pull request** button.

Create a Pull Request with:

```text
Base repository: original-owner/project
Base branch: main

Head repository: your-username/project
Compare branch: feature/new-feature
```

### Step 11: Review and Merge

The original repository maintainer reviews your changes.

They may:

- Approve the changes.
- Request modifications.
- Ask questions.
- Reject the contribution.
- Merge the Pull Request.

If accepted, your changes become part of the original project.

---

# 9. Synchronizing Your Fork With the Original Repository

This is one of the most important practical concepts.

Suppose you forked a project three weeks ago.

Meanwhile, the original repository has received many new commits.

Your fork is now behind the original repository.

You should synchronize it.

### Example

Original repository:

```text
main
  |
  +-- Commit A
  |
  +-- Commit B
  |
  +-- Commit C
```

Your fork:

```text
main
  |
  +-- Commit A
  |
  +-- Commit B
```

Your fork is missing Commit C.

### Step 1: Fetch Upstream Changes

```bash
git fetch upstream
```

This downloads the original repository's latest changes and updates remote-tracking references.

It does not automatically modify your local `main` branch.

### Step 2: Switch to Main

```bash
git switch main
```

### Step 3: Merge Upstream Main

```bash
git merge upstream/main
```

Now your local main branch contains the integrated upstream changes.

### Step 4: Push Changes to Your Fork

```bash
git push origin main
```

Now your GitHub fork is synchronized with the original repository's main branch.

### Complete Commands

```bash
git fetch upstream

git switch main

git merge upstream/main

git push origin main
```

### Alternative: Rebase

If your team prefers a linear history, you can use:

```bash
git fetch upstream

git switch main

git rebase upstream/main

git push origin main
```

Rebase rewrites local commits. It is appropriate when your local branch has commits that you are prepared to replay on top of the upstream branch.

If you have already pushed divergent commits to your fork, understand the implications before rewriting its history.

### Important Distinction

- `git fetch upstream`: Downloads updates from the original repository.
- `git merge upstream/main`: Integrates upstream changes into your local main.
- `git push origin main`: Publishes the updated main branch to your fork.

---

# 10. Synchronizing Your Fork Using GitHub Website

You can also synchronize a fork through GitHub's web interface.

Steps:

1. Open your fork on GitHub.
2. Select the branch you want to update, usually `main`.
3. Look for **Sync fork**.
4. Click **Update branch** if GitHub indicates that your branch is behind.
5. Review and confirm the update.

GitHub may be unable to perform a simple synchronization when there are conflicts or other branch-history complications.

In such cases, use Git locally to inspect and resolve the changes.

---

# 11. Working With Multiple Branches in a Fork

A fork can contain multiple branches just like an ordinary Git repository.

Example:

```text
your-username/project
│
├── main
├── feature/login
├── feature/dashboard
└── bugfix/calculation
```

You can create a new branch:

```bash
git switch -c feature/login
```

Make changes:

```bash
git add .

git commit -m "feat: implement login"
```

Push it to your fork:

```bash
git push -u origin feature/login
```

The branch will appear in your GitHub fork.

You can then create a Pull Request targeting the original repository.

### Why Use Feature Branches?

Suppose you are contributing two different improvements:

1. Fix a calculation bug.
2. Add a dashboard feature.

Instead of mixing both changes in one branch, create separate branches:

```text
main
  |
  +-- bugfix/calculation
  |
  +-- feature/dashboard
```

This makes review and integration easier.

---

# 12. Fork vs Branch vs Clone

These concepts are often confused.

Let's compare them carefully.

| Feature | Fork | Branch | Clone |
|---|---|---|---|
| What is it? | Copy of a repository | Separate development line | Local copy of repository |
| Where does it exist? | GitHub | Inside a Git repository | Local computer |
| Creates a new GitHub repository? | Yes | No | No |
| Independent repository ownership? | Yes | No | No |
| Main purpose | Independent contribution | Isolated development | Local development |
| Can be used together? | Yes | Yes | Yes |

### Example

Original repository:

```text
github.com/company/project
```

Fork:

```text
github.com/your-username/project
```

Clone:

```bash
git clone https://github.com/your-username/project.git
```

Branch:

```bash
git switch -c feature/login
```

These operations can all be part of one contribution workflow.

**Remember:**

- Fork creates your own GitHub repository.
- Clone downloads a repository locally.
- Branch creates an independent line of development inside a repository.

---

# 13. Common Fork-Related Problems

| Problem | Cause | Solution |
|---|---|---|
| Upstream not configured | Original remote was not added | Run `git remote add upstream <URL>` |
| Fork is outdated | Original repository has new commits | Fetch and merge upstream changes |
| Push rejected | Your fork's branch has new commits | Fetch and integrate remote changes |
| Wrong Pull Request target | Incorrect base repository or branch selected | Verify base and compare repositories |
| Merge conflict | Conflicting changes between branches | Resolve conflicts locally |
| Authentication failed | Invalid or expired credentials | Reauthenticate |
| Branch not found | Incorrect branch name or missing fetch | Run `git fetch --all` and verify branches |
| Accidentally pushed to original | Incorrect remote or push destination | Check `git remote -v` before pushing |

### Important: Verify Your Remotes

Before pushing:

```bash
git remote -v
```

Make sure:

```text
origin → your fork
upstream → original repository
```

This simple check can prevent mistakes.

---

# 14. Practical Project: Contribute to an Open-Source Repository

Let's simulate a real open-source contribution.

For this exercise, use a repository you are comfortable exploring. You can also use a small practice repository that you own through a second GitHub account.

### Step 1: Fork the Repository

Open a public repository.

Click:

```text
Fork
```

Create your fork.

### Step 2: Clone Your Fork

```bash
git clone https://github.com/YOUR_USERNAME/project.git
```

### Step 3: Enter the Project

```bash
cd project
```

### Step 4: Add the Original Repository

```bash
git remote add upstream https://github.com/ORIGINAL_OWNER/project.git
```

### Step 5: Check Remotes

```bash
git remote -v
```

Verify that both remotes are correct.

### Step 6: Fetch Upstream

```bash
git fetch upstream
```

### Step 7: Create a Feature Branch

```bash
git switch -c docs/improve-readme
```

### Step 8: Modify README

Improve a documentation section.

For example:
- Correct a spelling mistake.
- Improve installation instructions.
- Add a missing configuration step.
- Fix a broken documentation link.

### Step 9: Commit Changes

```bash
git add README.md

git commit -m "docs: improve installation instructions"
```

### Step 10: Push to Your Fork

```bash
git push -u origin docs/improve-readme
```

### Step 11: Create Pull Request

Open your fork on GitHub.

Click **Compare & pull request**.

Check:

```text
Base repository: ORIGINAL_OWNER/project
Base branch: main

Head repository: YOUR_USERNAME/project
Compare branch: docs/improve-readme
```

Write a useful title and description.

Example:

```text
Title:
docs: improve installation instructions

Description:
Updated the installation section to make project setup
easier for new contributors.
```

Submit the Pull Request.

### Step 12: Wait for Review

The maintainer may review your changes and request modifications.

If changes are requested, make them in the same feature branch.

Then run:

```bash
git add .

git commit -m "docs: address review feedback"

git push
```

Your existing Pull Request will automatically update with the new commit.

---

# 15. Important Concepts: Fork Synchronization vs Pull Request

These two workflows serve different purposes.

### Fork Synchronization

You want to update your fork with changes from the original repository.

```text
Original Repository
        |
        | Fetch / Merge
        v
     Your Fork
```

Typical commands:

```bash
git fetch upstream

git switch main

git merge upstream/main

git push origin main
```

### Pull Request

You want to send your changes from your fork to the original repository.

```text
Your Fork
    |
    | Pull Request
    v
Original Repository
```

Typical commands:

```bash
git push origin feature/new-feature
```

Then create a Pull Request through GitHub.

**Remember:**

- Synchronization brings changes from the original repository into your fork.
- A Pull Request proposes your changes to the original repository.

---

# 16. Interview Questions and Answers

### Q1. What is Forking in GitHub?

Forking creates a personal copy of another user's repository under your GitHub account.

### Q2. Why do developers fork repositories?

Developers fork repositories to independently modify projects and contribute changes without requiring direct write access to the original repository.

### Q3. What is the difference between Fork and Clone?

Fork creates a repository copy on GitHub, whereas Clone creates a local copy on your computer.

### Q4. What is the upstream remote?

Upstream is a commonly used remote name that points to the original repository from which a fork was created.

### Q5. What is the origin remote?

Origin is the conventional remote name created by `git clone`. In a fork-based workflow, it usually points to your fork.

### Q6. Why do we configure upstream?

We configure upstream to fetch updates from the original repository and keep our fork synchronized.

### Q7. How do you add an upstream remote?

```bash
git remote add upstream https://github.com/owner/project.git
```

### Q8. How do you check configured remotes?

```bash
git remote -v
```

### Q9. How do you fetch upstream changes?

```bash
git fetch upstream
```

### Q10. How do you synchronize your fork?

```bash
git fetch upstream

git switch main

git merge upstream/main

git push origin main
```

### Q11. Where should you push your contributions?

Normally, you push your contributions to your fork using the `origin` remote.

### Q12. How do you contribute to the original repository?

Fork it, clone your fork, create a feature branch, make changes, push the branch to your fork, and create a Pull Request targeting the original repository.

### Q13. Can you fork a private repository?

Forking private repositories depends on repository permissions, organization policies, and GitHub settings. You cannot assume that every private repository can be forked.

### Q14. Does forking automatically synchronize with the original repository?

No. A fork does not automatically receive every new commit from the original repository. You must synchronize it when needed.

### Q15. Can a fork contain multiple branches?

Yes. A fork is a Git repository and can contain multiple branches.

---

# 17. Knowledge Check

Try answering these questions without looking at the notes.

1. What is Forking in GitHub?
2. Why is forking commonly used in open-source development?
3. What is the difference between Fork and Clone?
4. What is the original repository?
5. What is the purpose of the `origin` remote?
6. What is the purpose of the `upstream` remote?
7. How do you create a fork?
8. How do you clone your fork?
9. How do you configure the upstream remote?
10. How do you verify configured remotes?
11. Why should you fetch upstream changes?
12. How do you synchronize your fork with the original repository?
13. Why should you create a feature branch before making changes?
14. Where should you push your contributions?
15. How do you create a Pull Request to the original repository?
16. What is the difference between fork synchronization and a Pull Request?
17. Does a fork automatically receive upstream changes?
18. Can a fork contain multiple branches?
19. What happens when the original repository receives new commits?
20. Explain the complete open-source contribution workflow.

---

# 18. Final Revision

| Topic | Key Point |
|---|---|
| Fork | GitHub-side copy of another repository |
| Original Repository | Source repository |
| Clone | Local copy of a repository |
| Branch | Separate line of development |
| Origin | Usually points to your fork |
| Upstream | Usually points to the original repository |
| `git remote -v` | Displays configured remotes |
| `git remote add upstream` | Adds the original repository |
| `git fetch upstream` | Downloads original repository updates |
| `git merge upstream/main` | Integrates upstream main into local main |
| `git push origin main` | Updates your fork |
| Feature Branch | Isolated development branch |
| Pull Request | Proposes your changes to the original repository |
| Fork Synchronization | Updates your fork from the original |
| Open-Source Contribution | Contributing changes to public projects |

## Phase 29 Completed

You now understand:

- What GitHub Forking is.
- Why developers use forks.
- Fork vs Clone vs Branch.
- Original repository, origin, and upstream.
- How to fork and clone repositories.
- How to configure upstream.
- How to synchronize your fork.
- How to contribute to open-source projects.
- How to create Pull Requests from forks.

---

## Next Phase: Phase 30 – GitHub Pull Requests

Topics we will cover:

1. What is a Pull Request?
2. Why Pull Requests are used.
3. Pull Request vs Merge.
4. Understanding Base and Compare branches.
5. Creating Pull Requests.
6. Pull Request titles and descriptions.
7. Reviewing code changes.
8. Adding reviewers.
9. Requesting changes.
10. Approving Pull Requests.
11. Merging Pull Requests.
12. Squash and Merge.
13. Rebase and Merge.
14. Merge commits.
15. Closing Pull Requests.
16. Draft Pull Requests.
17. Pull Request conflicts.
18. Practical Pull Request workflow.
19. Common mistakes.
20. Interview questions.

**Next: Phase 30 – GitHub Pull Requests.**