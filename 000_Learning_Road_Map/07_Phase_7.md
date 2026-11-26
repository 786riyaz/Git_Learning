# Phase 7: Git Commits

(Beginner to Intermediate) (Git Roadmap – Phase 7)

In Phase 6, we learned about the Staging Area, how to stage files, unstage files, and understand staged versus unstaged changes.

Now we will study **Git Commits** in depth.

Commits are one of the most fundamental concepts in Git. Almost everything you do with Git revolves around creating, inspecting, comparing, and managing commits.

# 1\. What is a Git Commit?

A **Git Commit is a recorded snapshot of your project at a particular point in time.**

It records the changes that are currently staged in your Git repository.

A commit contains information such as\:

- Project snapshot reference.
- Commit hash.
- Author information.
- Committer information.
- Commit timestamp.
- Commit message.
- Parent commit reference(s), if applicable.

### Simple Example

Suppose you are developing a Node.js application.

Initially\:

```
my-project/
├── app.js
└── package.json
```



You create your first commit\:

```
git add .
git commit -m "Initial project setup"
```



Later, you add authentication\:

```
git add .
git commit -m "Add authentication functionality"
```



Then you add payment functionality\:

```
git add .
git commit -m "Add payment integration"
```



Your Git history now contains three commits.

**Project Commit History**

1. **Commit 1 – Initial project setup**
   
   Create basic application structure
2. **Commit 2 – Add authentication functionality**
   
   Implement login and registration
3. **Commit 3 – Add payment integration**
   
   Integrate payment processing

You can inspect these commits and compare different versions of your application.

**Remember\:** A commit records staged changes, not necessarily every change present in your Working Directory.

---

# 2\. Why Do We Need Git Commits?

Imagine you are developing a large application without creating commits.

You continuously modify files, add features, and fix bugs.

After several weeks, you may not know\:

- When a particular feature was added.
- Who modified a particular section.
- Which changes introduced a bug.
- What the previous working version contained.
- Which changes belong to a particular feature.

Git commits solve these problems.

### Major Benefits

**1\. Maintain Project History**

Every commit records a particular state of your project.

**2\. Track Changes**

You can inspect which files and lines changed.

**3\. Identify Bugs**

You can investigate which commit introduced a bug.

**4\. Collaborate with Developers**

Developers can review commits created by other team members.

**5\. Restore Previous Versions**

You can return to earlier project states using Git's recovery and history-management commands.

**6\. Organize Development**

You can create separate commits for different features, bug fixes, and improvements.

---

# 3\. How to Create a Git Commit?

The basic Git commit workflow has two major steps.

### Step 1: Stage Changes

```
git add .
```



This prepares changes for the next commit.

### Step 2: Create Commit

```
git commit -m "Add initial project setup"
```



This records the staged changes in your local repository.

### Complete Example

Suppose your `app.js` contains\:

```
console.log("Hello Git");
```



Stage it\:

```
git add app.js
```



Commit it\:

```
git commit -m "Add initial application file"
```



Example output\:

```
[main (root-commit) a1b2c3d] Add initial application file
 1 file changed, 1 insertion(+)
 create mode 100644 app.js
```



The hash above is illustrative.

### Understanding the Output

| Output | Meaning |
|--------|--------|
| `main` | Current branch |
| `root-commit` | First commit |
| `a1b2c3d` | Abbreviated commit hash |
| `1 file changed` | One file was changed |
| `1 insertion(+)` | One line was added |

---

# 4\. Understanding Commit Snapshots

Git uses a snapshot-based model.

This means a commit represents the state of your tracked project files at the time of that commit.

Consider the following example.

**Commit 1**

Project files

```
app.js
package.json
```



**Commit 2**

Project files

```
app.js       (modified)
package.json (unchanged)
auth.js      (new)
```



**Commit 3**

Project files

```
app.js       (modified)
package.json (unchanged)
auth.js      (unchanged)
payment.js   (new)
```



Git represents each commit using a Tree object and references to file content.

It efficiently reuses existing objects for unchanged content instead of storing a completely independent duplicate folder for every commit.

We will explore this internal mechanism in Phase 51.

---

# 5\. What is a Commit Hash?

Every Git commit has a unique identifier called a **Commit Hash** or **Commit ID**\.

Example\:

```
a1b2c3d4e5f678901234567890abcdef12345678
```



Git traditionally uses SHA-1 to generate 40-character object IDs.

Git also supports SHA-256 repository formats.

### Why Do We Need Commit Hashes?

Commit hashes allow Git to identify specific commits.

For example\:

```
git show a1b2c3d
```



This displays information about the commit.

You can also compare two commits\:

```
git diff a1b2c3d 7f8e9a1
```



### Important Properties

- Each commit has an object ID.
- Commit IDs identify commit objects.
- The ID is derived from the commit object's content.
- A change in commit metadata or referenced tree can produce a different commit ID.
- Git commonly accepts abbreviated hashes when they uniquely identify an object.

**Important\:** A commit hash is not simply a hash of the source code. It identifies the entire commit object, including its metadata and referenced tree.

---

# 6\. What is a Commit Message?

A Commit Message is a description of the changes included in a commit.

Example\:

```
git commit -m "Add user authentication"
```



Here\:

```
Add user authentication
```



is the commit message.

Commit messages help developers understand the purpose of each commit.

### Why Are Commit Messages Important?

Suppose you have 100 commits in your repository.

Compare these messages\:

Poor commit messages

```
update
changes
fix
final
new code
```



---

Good commit messages

```
Add user authentication
Fix login validation error
Update dashboard layout
Add payment gateway integration
Remove unused API endpoint
```



Good commit messages make project history easier to understand.

---

# 7\. Professional Commit Message Convention

Professional developers commonly follow structured commit message conventions.

One popular convention is **Conventional Commits**\.

Basic structure\:

```
type(scope): description
```



Example\:

```
feat(auth): add user login functionality
```



Let's understand the components.

| Component | Meaning |
|--------|--------|
| `feat` | New feature |
| `auth` | Scope or affected module |
| `add user login functionality` | Description |

### Common Commit Types

| Type | Purpose | Example |
|--------|--------|--------|
| `feat` | New feature | `feat: add login` |
| `fix` | Bug fix | `fix: resolve login error` |
| `docs` | Documentation | `docs: update README` |
| `style` | Formatting changes | `style: format CSS` |
| `refactor` | Code restructuring | `refactor: simplify auth logic` |
| `test` | Tests | `test: add login tests` |
| `chore` | Maintenance | `chore: update dependencies` |
| `perf` | Performance improvements | `perf: optimize database query` |
| `build` | Build system changes | `build: update webpack config` |
| `ci` | CI/CD changes | `ci: add GitHub Actions workflow` |

We will study Conventional Commits in detail in Phase 67.

### Best Practices

1. Use clear and meaningful descriptions.
2. Prefer imperative mood, such as "Add login" instead of "Added login".
3. Keep the subject concise.
4. Avoid vague messages.
5. Keep unrelated changes in separate commits.
6. Follow your team's commit convention.

---

# 8\. Understanding Parent Commits

A commit can reference one or more parent commits.

A normal commit created on a branch usually has one parent.

The first commit in a repository has no parent. It is called a root commit.

### Example

Suppose you create three commits\:

```
Commit A
   |
   v
Commit B
   |
   v
Commit C
```



The relationships are\:

| Commit | Parent |
|--------|--------|
| A | None |
| B | A |
| C | B |

This forms a commit history.

### Visual Representation

**Commit A**

Root commit

**Commit B**

Parent: Commit A

**Commit C**

Parent: Commit B

### What About Merge Commits?

A merge commit can have two or more parents.

For example\:

```
       A --- B
      /       \
     C         M
      \       /
       D --- E
```



Here, merge commit `M` has two parents.

We will study merge commits in detail in Phase 11.

---

# 9\. What is Author vs Committer?

This is an important Git concept.

Git stores two separate identities in commit metadata\:

1. Author.
2. Committer.

### Author

The Author is the person who originally wrote the changes.

### Committer

The Committer is the person who created the commit object.

Usually, the author and committer are the same person.

However, they can be different.

### Example

Suppose Developer A writes some code and sends a patch to Developer B.

Developer B applies the patch and creates a commit.

In this situation\:

```
Author: Developer A
Committer: Developer B
```



### Comparison

| Author | Committer |
|--------|--------|
| Originally wrote the changes | Created the commit |
| Identifies the original contributor | Identifies who recorded the commit |
| Can differ from committer | Can differ from author |

### How to View Author and Committer?

Execute\:

```
git show --format=fuller
```



Example output\:

```
commit a1b2c3d...

Author:     Developer A
AuthorDate: Thu Nov 26 08:00:00 2026

Commit:     Developer B
CommitDate: Thu Nov 26 09:00:00 2026

    Add authentication functionality
```



---

# 10\. What is `git commit --amend`?

Sometimes you create a commit and then realize\:

- You made a typo in the commit message.
- You forgot to include a file.
- You want to correct the latest commit.

For these situations, Git provides\:

```
git commit --amend
```



It modifies the latest commit rather than creating an additional commit.

### Example 1: Change Commit Message

Suppose you created\:

```
git commit -m "Add login"
```



But you want\:

```
feat(auth): add user login functionality
```



Execute\:

```
git commit --amend -m "feat(auth): add user login functionality"
```



Now the latest commit has the new message.

### Example 2: Add a Forgotten File

Suppose you committed\:

```
git add app.js
git commit -m "Add application setup"
```



Then you realize you forgot `config.js`\.

Execute\:

```
git add config.js
git commit --amend --no-edit
```



This adds the staged file to the latest commit without changing its message.

### Important Warning

`git commit --amend` creates a replacement commit with a different commit hash.

Avoid amending commits that have already been shared with other developers unless you understand the implications of rewriting shared history.

---

# 11\. What is an Empty Commit?

An Empty Commit is a commit that does not introduce changes to the project's tracked file snapshot.

You can create one using\:

```
git commit --allow-empty -m "Trigger deployment"
```



### Why Do We Need Empty Commits?

Common use cases\:

- Triggering CI/CD workflows.
- Testing deployment pipelines.
- Recording certain workflow events.
- Creating a marker in project history.

### Example

Suppose you have a GitHub Actions workflow configured to run on every push.

You want to trigger the workflow without modifying application files.

You can create an empty commit\:

```
git commit --allow-empty -m "Trigger CI pipeline"
```



Then push it\:

```
git push
```



The new commit can trigger the configured workflow.

**Important\:** An empty commit still creates a new commit object and normally has a parent commit. It is not the same as having no commit history.

---

# 12\. What is an Atomic Commit?

An **Atomic Commit** is a commit that contains one logically independent unit of work.

It should represent one meaningful change.

### Example

Suppose you are working on three features\:

- Login functionality.
- Dashboard UI.
- Payment integration.

A poor approach\:

```
git commit -m "Add login dashboard and payment"
```



This combines unrelated changes.

A better approach\:

```
git commit -m "Add user login functionality"
```



Then\:

```
git commit -m "Implement dashboard layout"
```



Then\:

```
git commit -m "Integrate payment gateway"
```



### Benefits of Atomic Commits

1. Easier code reviews.
2. Easier debugging.
3. Easier rollback.
4. Clear project history.
5. Easier collaboration.
6. Better release management.

**Professional Tip\:** Keep each commit focused on one logical change, even if that change modifies multiple files.

---

# 13\. Useful Git Commit Commands

| Command | Purpose |
|--------|--------|
| `git commit -m "message"` | Create a commit with a message |
| `git commit` | Create a commit using configured editor |
| `git commit --amend` | Modify latest commit |
| `git commit --amend -m "message"` | Replace latest commit message |
| `git commit --amend --no-edit` | Amend latest commit without changing message |
| `git commit --allow-empty -m "message"` | Create an empty commit |
| `git commit -a -m "message"` | Automatically stage modifications and deletions of tracked files, then commit |
| `git show --format=fuller` | Show detailed author and committer information |
| `git log --oneline` | Display compact commit history |

### Important: Understanding `git commit -a`

This command\:

```
git commit -a -m "Update application"
```



Automatically stages modifications and deletions of already tracked files before committing.

It does not include new untracked files.

For new files, you must use `git add` first.

---

# 14\. Complete Practical Exercise

Let's create a project and practice commits.

### Step 1: Create a Project

```
mkdir commit-practice
cd commit-practice
git init
```



### Step 2: Create an Application File

Create `app.js`\:

```
console.log("Application started");
```



### Step 3: Stage the File

```
git add app.js
```



### Step 4: Create Your First Commit

```
git commit -m "feat: initialize application"
```



### Step 5: Add Authentication

Modify `app.js`\:

```
console.log("Application started");

function login() {
    console.log("User logged in");
}
```



Stage and commit\:

```
git add app.js

git commit -m "feat(auth): add login functionality"
```



### Step 6: Add Dashboard

Create `dashboard.js`\:

```
function dashboard() {
    console.log("Dashboard loaded");
}
```



Stage and commit\:

```
git add dashboard.js

git commit -m "feat(dashboard): add dashboard module"
```



### Step 7: View Commit History

```
git log --oneline
```



Expected output (illustrative)\:

```
c3d4e5f feat(dashboard): add dashboard module
b2c3d4e feat(auth): add login functionality
a1b2c3d feat: initialize application
```



### Step 8: Inspect a Specific Commit

```
git show HEAD
```



### Step 9: Change the Latest Commit Message

```
git commit --amend -m "feat(dashboard): create dashboard module"
```



### Step 10: View Detailed Commit Information

```
git show --format=fuller
```



You have now practiced creating, inspecting, and modifying commits.

---

# 15\. Interview Questions

### Basic Questions

**Q1. What is a Git Commit?**

A Git Commit is a recorded snapshot of the project representing the staged changes at a particular point in time.

**Q2. What information does a commit contain?**

A commit contains a Tree reference, parent commit references, author, committer, timestamps, and commit message.

**Q3. What is a Commit Hash?**

A Commit Hash is the unique object identifier used to identify a commit.

**Q4. What is a Root Commit?**

The first commit in a repository's history, which has no parent commit.

**Q5. Why are commit messages important?**

They describe the purpose of changes and make project history easier to understand.

### Intermediate Questions

**Q6. What is the difference between Author and Committer?**

Author is the person who originally wrote the changes, while Committer is the person who created the commit.

**Q7. What does `git commit --amend` do?**

It replaces the latest commit with an updated commit, often to correct its message or include additional staged changes.

**Q8. What is an Empty Commit?**

A commit that does not introduce changes to the project's tracked file snapshot.

**Q9. What is an Atomic Commit?**

A focused commit that represents one logically independent unit of work.

**Q10. Can two commits have the same commit hash?**

Yes. Identical commit objects in the same hash format produce the same object ID. Git identifies objects by content, not by an automatically assigned sequential number.

### Advanced Questions

**Q11. What happens when you amend a commit?**

Git creates a replacement commit object with updated content or metadata and updates the relevant branch reference.

**Q12. Can a commit have multiple parents?**

Yes. Merge commits can have two or more parent commits.

**Q13. Does Git store a full duplicate of every project file in each commit?**

No. Git uses snapshots and object reuse, along with storage optimizations.

**Q14. What does `git commit -a` do?**

It automatically stages modifications and deletions of already tracked files before committing. It does not include new untracked files.

**Q15. Why should you avoid amending published commits?**

Because amending changes the commit hash and rewrites history, potentially causing synchronization problems for collaborators.

---

# 16\. Phase 7 – Knowledge Check

Test your understanding.

**Phase 7 Test** (/ completed)

---

## Phase 7 – Final Revision

You should now understand\:

- What is a Git Commit?
- Why commits are important.
- Creating commits.
- Commit snapshots.
- Commit hashes.
- Commit messages.
- Conventional Commit basics.
- Parent commits.
- Root commits.
- Author vs Committer.
- `git commit --amend`\.
- Empty commits.
- Atomic commits.
- Commit best practices.

## Next: Phase 8 – Git Log and History

In the next phase, we will go deeper into Git's commit history and learn\:

1. `git log` in detail.
2. `git log --oneline`\.
3. `git log --graph`\.
4. `git log --all`\.
5. `git log --stat`\.
6. `git log -p`\.
7. `git show`\.
8. `git diff`\.
9. Filtering commit history.
10. Searching commit messages.
11. Understanding commit history visualization.

We will learn how professional developers investigate project history and identify changes in large repositories.

**When ready, say: OK, Phase 8.**