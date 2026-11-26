# Phase 58: Git Subtree – Complete Learning Guide

## 1. What Is Git Subtree?

**Git Subtree is a Git technique that allows you to integrate another Git repository into a subdirectory of your existing repository.**

Unlike Git Submodules, Git Subtree integrates the external repository's files directly into the parent repository's history.

Suppose you are developing an Expense Tracker application.

You have two repositories:

**Repository 1: Expense Tracker**

```text
expense-tracker/
│
├── src/
├── app.js
└── package.json
```

**Repository 2: Authentication Library**

```text
authentication-library/
│
├── auth.js
├── middleware.js
└── package.json
```

You want to include the authentication library inside Expense Tracker.

Using Git Subtree, you can organize your project like this:

```text
expense-tracker/
│
├── src/
│
├── authentication-library/
│   ├── auth.js
│   ├── middleware.js
│   └── package.json
│
├── app.js
└── package.json
```

The important difference is that the authentication library's files become part of the parent repository's normal tracked files.

### Simple Definition

Git Subtree allows you to merge another repository into a subdirectory of your repository while preserving its history.

---

# 2. Why Do We Need Git Subtree?

Imagine a company has several applications:

```text
Company/
│
├── ecommerce-app/
├── admin-dashboard/
├── mobile-api/
└── shared-authentication/
```

All three applications require the same authentication code.

You want to reuse the authentication repository without copying and maintaining multiple independent versions.

Git Subtree provides a way to integrate the shared repository into each application.

### Benefits

| Benefit | Explanation |
|---|---|
| Code reuse | Reuse external repository code |
| Integrated repository | External files become part of the parent repository |
| History preservation | Imported commit history can be preserved |
| Easier cloning | Developers normally clone one repository |
| No submodule initialization | No separate submodule checkout step |
| Independent development | The source repository can still be maintained separately |
| Selective synchronization | Pull updates from or push changes to the source repository |

---

# 3. Understanding Git Subtree Architecture

Let's compare the repository structures.

### Before Adding Subtree

You have two independent repositories:

```text
Repository A: Expense Tracker

expense-tracker/
│
├── src/
├── app.js
└── package.json


Repository B: Authentication Library

authentication-library/
│
├── auth.js
├── middleware.js
└── package.json
```

### After Adding Subtree

You integrate the authentication repository into Expense Tracker.

```text
expense-tracker/
│
├── src/
│
├── authentication-library/
│   ├── auth.js
│   ├── middleware.js
│   └── package.json
│
├── app.js
└── package.json
```

Now Git tracks the authentication files as part of the Expense Tracker repository.

### Important Concept

Unlike a submodule, a subtree does not require the parent repository to track a special gitlink pointing to an external commit.

Instead, the imported files are represented in the parent repository's Git tree.

For example:

```text
Expense Tracker Repository
          |
          v
       Commit A
          |
          v
    Project Files
          |
          v
 authentication-library/
          |
          v
    Normal Git Files
```

The external repository's imported history can also be retained through the subtree merge history.

---

# 4. Git Subtree vs Git Submodule

This is one of the most important concepts in this phase.

Both techniques allow you to include another Git repository inside your project.

However, their internal implementations are different.

### Git Submodule

A submodule references a specific commit of another repository.

```text
expense-tracker/
│
├── src/
│
└── authentication-library/
       |
       v
 Separate Git Repository
```

The parent repository tracks a gitlink pointing to the submodule commit.

### Git Subtree

A subtree integrates another repository's files into the parent repository.

```text
expense-tracker/
│
├── src/
│
└── authentication-library/
    ├── auth.js
    ├── middleware.js
    └── package.json
```

The authentication files are tracked as ordinary files in the parent repository.

### Comparison Table

| Feature | Git Submodule | Git Subtree |
|---|---|---|
| External repository | Separate repository | Integrated into parent |
| Parent tracks | Specific commit reference | Actual files |
| Separate Git history | Yes | Can preserve imported history |
| Clone experience | Requires initialization | Usually simpler |
| `.gitmodules` required | Yes | No |
| Special gitlink | Yes | No |
| Independent development | Yes | Yes |
| External updates | Submodule update | Subtree pull |
| Push changes back | Push from submodule | Subtree push |
| Complexity | Requires submodule management | Requires understanding subtree operations |

### When Should You Use Git Subtree?

Use Git Subtree when:

- You want external code directly inside your repository.
- You want developers to clone only one repository.
- You want to preserve imported history.
- You want to synchronize changes with an external repository.
- You don't want submodule initialization.

### When Should You Use Git Submodule?

Use Git Submodule when:

- You want to keep the dependency as an independent repository checkout.
- You want the parent repository to reference a specific external commit.
- You want independent repository management.
- You don't want to integrate the dependency's files into the parent repository's ordinary tree.

---

# 5. Understanding Git Subtree Commands

Git Subtree is commonly used through these commands:

| Command | Purpose |
|---|---|
| `git subtree add` | Add another repository into a subdirectory |
| `git subtree pull` | Pull changes from the external repository |
| `git subtree push` | Push subtree changes to the external repository |
| `git subtree split` | Create a branch containing only subtree history |

These commands are provided by Git's subtree command extension. Availability depends on your Git installation.

Check availability:

```bash
git subtree
```

If the command is unavailable, you need to install or enable Git Subtree support for your Git distribution.

On Windows, Git for Windows installations commonly include it.

---

# 6. Git Subtree Add

The most important command is:

```bash
git subtree add
```

It integrates another repository into a subdirectory of your current repository.

### Syntax

```bash
git subtree add --prefix=<directory> <repository> <branch>
```

Let's understand the arguments.

| Argument | Meaning |
|---|---|
| `add` | Add a subtree |
| `--prefix` | Destination directory |
| `<repository>` | Source repository URL or remote |
| `<branch>` | Branch to import |

### Example

Suppose you have an Expense Tracker repository.

You want to integrate this authentication repository:

```text
https://github.com/example/authentication-library.git
```

Inside:

```text
authentication-library/
```

Execute:

```bash
git subtree add --prefix=authentication-library https://github.com/example/authentication-library.git main --squash
```

This imports the contents of the source repository's `main` branch into the specified directory.

### What Does `--squash` Mean?

The `--squash` option combines the imported changes into a squashed commit rather than bringing the complete individual source commit history into the parent history.

This makes the parent repository's history simpler.

Without `--squash`, the imported repository history is preserved through the subtree merge.

### Important

The destination directory should not already contain conflicting tracked content.

Also, the parent repository should have a commit before adding a subtree.

---

# 7. Understanding Git Subtree Add Internally

Suppose the source repository contains:

```text
A --- B --- C
```

Your parent repository contains:

```text
X --- Y
```

You execute:

```bash
git subtree add --prefix=authentication-library <repository> main
```

Git integrates the source repository's history into the parent repository.

Conceptually:

```text
Source Repository:

A --- B --- C


Parent Repository:

X --- Y
       \
        M
       /
A --- B --- C
```

The actual history structure can vary depending on the options and merge strategy.

The important point is that the source repository's files are integrated into the parent repository under the specified directory.

### With `--squash`

Instead of importing all source commits individually into the parent history, Git creates a squashed representation of the imported changes.

This can make the parent's history easier to read.

---

# 8. Git Subtree Add with a Remote

Instead of specifying the repository URL every time, you can add it as a remote.

### Step 1: Add a Remote

```bash
git remote add auth-library https://github.com/example/authentication-library.git
```

Here:

- `auth-library` is the remote name.
- The URL points to the external repository.

### Step 2: Fetch Remote Changes

```bash
git fetch auth-library
```

### Step 3: Add Subtree

```bash
git subtree add --prefix=authentication-library auth-library main --squash
```

Now the authentication repository is integrated into your project.

### Step 4: Verify

```bash
git status
```

Check the files:

```bash
ls authentication-library
```

Check Git history:

```bash
git log --oneline --graph --all
```

### Why Use a Remote?

Because you can use the same remote for future updates.

For example:

```bash
git subtree pull --prefix=authentication-library auth-library main --squash
```

You don't need to repeatedly write the full repository URL.

---

# 9. Git Subtree Pull

Suppose your authentication library receives new updates.

Original source history:

```text
A --- B --- C
```

Your Expense Tracker currently contains the changes from commit `C`.

Later, the authentication repository receives:

```text
A --- B --- C --- D --- E
```

You want to integrate commits `D` and `E` into your Expense Tracker.

This is where `git subtree pull` is useful.

### Syntax

```bash
git subtree pull --prefix=<directory> <repository> <branch>
```

### Example

```bash
git subtree pull --prefix=authentication-library auth-library main --squash
```

This fetches and integrates the latest changes from the source repository's `main` branch into the specified directory.

### Complete Workflow

**Step 1: Fetch the Latest Remote Changes**

```bash
git fetch auth-library
```

**Step 2: Pull Subtree Updates**

```bash
git subtree pull --prefix=authentication-library auth-library main --squash
```

**Step 3: Verify the Changes**

```bash
git status
```

**Step 4: Inspect the Updated Files**

```bash
ls authentication-library
```

Now your Expense Tracker contains the updated authentication code.

### Important

When you use `--squash` consistently, Git creates a squashed update commit for each synchronization.

Without `--squash`, Git integrates the source history more directly.

For a given subtree, choose a synchronization strategy and use it consistently.

---

# 10. Git Subtree Push

Suppose you have modified the authentication code inside your Expense Tracker project.

For example:

```text
expense-tracker/
│
├── authentication-library/
│   ├── auth.js
│   └── middleware.js
│
└── app.js
```

You changed:

```javascript
function login(username, password) {
    return username && password;
}
```

To:

```javascript
function login(username, password) {
    if (!username || !password) {
        throw new Error("Invalid credentials");
    }

    return true;
}
```

Now you want to push these changes back to the original authentication repository.

This is where `git subtree push` is useful.

### Syntax

```bash
git subtree push --prefix=<directory> <repository> <branch>
```

### Example

```bash
git subtree push --prefix=authentication-library auth-library main
```

Git extracts the relevant subtree history and pushes it to the specified remote branch.

### Complete Workflow

**Step 1: Modify Subtree Files**

Edit:

```text
authentication-library/auth.js
```

**Step 2: Commit the Changes in the Parent Repository**

```bash
git add authentication-library

git commit -m "feat: improve authentication validation"
```

**Step 3: Push Subtree Changes**

```bash
git subtree push --prefix=authentication-library auth-library main
```

The subtree changes are pushed to the external repository.

### Important

`git subtree push` does not push your entire parent repository to the external repository.

It pushes the history and content associated with the specified subtree.

Also, the external repository must allow you to push to the target branch.

If you do not have permission, the push will be rejected.

---

# 11. Git Subtree Split

This is an advanced and important command.

`git subtree split` extracts the history of a particular directory into a separate branch.

Suppose your repository looks like this:

```text
expense-tracker/
│
├── src/
├── app.js
│
└── authentication-library/
    ├── auth.js
    └── middleware.js
```

You want to extract only:

```text
authentication-library/
```

And create a branch containing its independent history.

Use:

```bash
git subtree split --prefix=authentication-library
```

Git generates a commit representing the subtree's history.

### Create a Branch from Split History

```bash
git subtree split --prefix=authentication-library -b auth-library-branch
```

This creates a branch containing the extracted subtree history.

### Why Is This Useful?

- Extract a shared library from a monolithic project.
- Separate a component into its own repository.
- Publish a directory as an independent project.
- Migrate a folder into a standalone repository.

### Example

Original repository:

```text
A --- B --- C --- D
       \
        E --- F
```

Suppose only commits affecting `authentication-library/` are relevant.

A subtree split creates a separate history containing the relevant changes to that directory.

The resulting branch can be pushed to another repository.

---

# 12. Git Subtree Split with Push

Suppose you want to extract your authentication library into a separate Git repository.

You can execute:

```bash
git subtree split --prefix=authentication-library -b auth-library-branch
```

Then push the extracted branch:

```bash
git push auth-library auth-library-branch:main
```

Here:

- `auth-library` is the remote.
- `auth-library-branch` is the extracted local branch.
- `main` is the destination branch on the remote.

This is an alternative to using `git subtree push` when you want to inspect or manage the extracted branch separately.

---

# 13. Understanding Git Subtree with --squash

The `--squash` option is especially important.

Let's understand it carefully.

Suppose the external repository contains:

```text
A --- B --- C --- D --- E
```

Without `--squash`, Git can bring the source commit history into the parent repository.

With `--squash`, Git combines the imported changes into a squashed commit representation.

### Comparison

| Feature | Without `--squash` | With `--squash` |
|---|---|---|
| Imported source history | Preserved in parent history | Individual source commits are not all imported as normal parent history |
| Parent history | More detailed | Simpler |
| Synchronization | Uses source ancestry | Uses squashed subtree synchronization metadata |
| History inspection | Shows imported commits | Shows summarized imports |
| Typical use | Full history integration | Simpler dependency history |

### Example Without Squash

```bash
git subtree add --prefix=authentication-library auth-library main
```

### Example With Squash

```bash
git subtree add --prefix=authentication-library auth-library main --squash
```

**Important:** The `--squash` option does not mean the source repository itself is permanently squashed or modified. It affects how its changes are represented in the parent repository.

---

# 14. Git Subtree and Merge Conflicts

Subtree operations can also produce merge conflicts.

Suppose your parent project has modified:

```text
authentication-library/auth.js
```

At the same time, the external authentication repository modifies the same file.

When you execute:

```bash
git subtree pull --prefix=authentication-library auth-library main
```

Git may report a conflict.

### Example Conflict

```javascript
<<<<<<< HEAD
function login(username, password) {
    return username && password;
}
=======
function login(username, password) {
    if (!username || !password) {
        throw new Error("Invalid credentials");
    }

    return true;
}
>>>>>>> auth-library/main
```

### How to Resolve?

**Step 1: Check Status**

```bash
git status
```

**Step 2: Open the Conflicting File**

Resolve the conflict manually.

For example:

```javascript
function login(username, password) {
    if (!username || !password) {
        throw new Error("Invalid credentials");
    }

    return true;
}
```

**Step 3: Stage the Resolved File**

```bash
git add authentication-library/auth.js
```

**Step 4: Complete the Merge**

```bash
git commit
```

The subtree integration is now complete.

### Important

Do not blindly choose the local or incoming version.

Understand both changes before resolving the conflict.

---

# 15. Git Subtree with Node.js Projects

Let's understand a practical architecture.

Suppose you have a company building several Node.js applications.

```text
Company/
│
├── expense-tracker/
├── inventory-management/
├── employee-management/
└── shared-authentication/
```

All applications need common authentication functionality.

You can integrate the shared authentication repository into each project using Git Subtree.

### Expense Tracker

```text
expense-tracker/
│
├── src/
│   ├── controllers/
│   ├── routes/
│   └── models/
│
├── shared/
│   └── authentication/
│       ├── auth.js
│       └── middleware.js
│
└── package.json
```

### Inventory Management

```text
inventory-management/
│
├── src/
│
├── shared/
│   └── authentication/
│       ├── auth.js
│       └── middleware.js
│
└── package.json
```

Both projects contain integrated copies of the shared authentication code.

When the shared repository is updated, you can synchronize the changes into each application using:

```bash
git subtree pull --prefix=shared/authentication auth-library main --squash
```

This provides centralized source maintenance while keeping each application independently cloneable.

**Note:** If your goal is ordinary JavaScript dependency reuse, publishing an npm package may be more appropriate than using Git Subtree.

---

# 16. Git Subtree and Git Remote

You can manage multiple external repositories through Git remotes.

Example:

```bash
git remote add auth-library https://github.com/example/authentication-library.git
```

Another remote:

```bash
git remote add ui-components https://github.com/example/ui-components.git
```

Check remotes:

```bash
git remote -v
```

Example output:

```text
auth-library   https://github.com/example/authentication-library.git
ui-components  https://github.com/example/ui-components.git
origin         https://github.com/example/expense-tracker.git
```

Now you can integrate both repositories.

Authentication:

```bash
git subtree add --prefix=authentication auth-library main --squash
```

UI components:

```bash
git subtree add --prefix=ui-components ui-components main --squash
```

Your project becomes:

```text
expense-tracker/
│
├── authentication/
│
├── ui-components/
│
├── src/
│
└── package.json
```

Each external repository is integrated into a different directory.

---

# 17. Git Subtree vs Git Worktree

These concepts have similar names but completely different purposes.

| Feature | Git Subtree | Git Worktree |
|---|---|---|
| Purpose | Integrate another repository into a directory | Create multiple working directories |
| Works with | Multiple repositories | Multiple branches of one repository |
| Shares Git object database | Integrates source history into parent | Shares repository object database |
| Creates another working directory | No | Yes |
| External repository integration | Yes | No |
| Main use case | Reusing external source code | Working on multiple branches simultaneously |

### Remember

- **Subtree:** Includes another repository's files inside your project.
- **Worktree:** Creates another working directory for the same repository.

---

# 18. Git Subtree Best Practices

Follow these practices when using Git Subtree professionally.

1. Use clear directory names for imported repositories.
2. Add external repositories as named remotes.
3. Choose whether to use `--squash` based on your history requirements.
4. Use a consistent synchronization strategy.
5. Commit subtree updates in the parent repository.
6. Resolve subtree conflicts carefully.
7. Document external repository URLs and update commands.
8. Verify the source branch before pulling updates.
9. Check permissions before pushing subtree changes.
10. Use `git subtree split` when extracting a directory into a separate repository.
11. Avoid integrating the same source repository multiple times without a clear strategy.
12. Consider npm packages when ordinary dependency management is more appropriate.

---

# 19. Important Git Subtree Commands

| Command | Purpose |
|---|---|
| `git subtree add --prefix=<dir> <repo> <branch>` | Add an external repository |
| `git subtree add --prefix=<dir> <repo> <branch> --squash` | Add using squashed history |
| `git subtree pull --prefix=<dir> <repo> <branch>` | Pull external changes |
| `git subtree pull --prefix=<dir> <repo> <branch> --squash` | Pull changes using squashed integration |
| `git subtree push --prefix=<dir> <repo> <branch>` | Push subtree changes |
| `git subtree split --prefix=<dir>` | Extract subtree history |
| `git subtree split --prefix=<dir> -b <branch>` | Extract history into a branch |
| `git remote add <name> <url>` | Add an external repository as a remote |
| `git fetch <remote>` | Fetch external repository changes |
| `git remote -v` | Display configured remotes |

---

# 20. Practical Project: Expense Tracker with Git Subtree

Let's perform a complete exercise.

### Step 1: Create Parent Repository

```bash
mkdir expense-tracker

cd expense-tracker

git init
```

Create `app.js`:

```javascript
console.log("Expense Tracker Application");
```

Commit:

```bash
git add .

git commit -m "chore: initialize expense tracker"
```

### Step 2: Add External Authentication Repository

Use an accessible Git repository that you own or have permission to use.

Add it as a remote:

```bash
git remote add auth-library https://github.com/example/authentication-library.git
```

Fetch:

```bash
git fetch auth-library
```

### Step 3: Add Subtree

```bash
git subtree add --prefix=authentication-library auth-library main --squash
```

### Step 4: Verify Project Structure

```text
expense-tracker/
│
├── .git/
├── authentication-library/
├── app.js
└── .gitmodules (not required for subtree)
```

### Step 5: Modify Authentication Code

Edit:

```text
authentication-library/auth.js
```

### Step 6: Commit Changes

```bash
git add authentication-library

git commit -m "feat: improve authentication"
```

### Step 7: Push Changes to Parent Repository

```bash
git push origin main
```

### Step 8: Push Changes to External Repository

If you are authorized to update the external repository:

```bash
git subtree push --prefix=authentication-library auth-library main
```

### Step 9: Update from External Repository

When the external repository receives new commits:

```bash
git fetch auth-library

git subtree pull --prefix=authentication-library auth-library main --squash
```

You have now practiced the basic subtree lifecycle.

---

# 21. Common Git Subtree Problems

| Problem | Reason | Solution |
|---|---|---|
| `git subtree` command not found | Git Subtree extension unavailable | Install or enable Git Subtree |
| Destination directory already exists | Target path contains conflicting files | Choose an appropriate empty directory |
| Push rejected | Insufficient permissions or remote history divergence | Check permissions and integrate remote changes |
| Merge conflict during pull | Both repositories changed overlapping files | Resolve conflicts manually |
| Incorrect directory imported | Wrong `--prefix` specified | Verify prefix before running |
| Unexpected history | Inconsistent use of squash and non-squash workflows | Choose and document a consistent strategy |
| Remote not found | Remote name is not configured | Check `git remote -v` |
| Wrong source branch | Incorrect branch specified | Verify source repository branch |

---

# 22. Important Git Subtree Interview Questions

### Q1. What is Git Subtree?

Git Subtree integrates another Git repository into a subdirectory of the parent repository.

### Q2. Why do we use Git Subtree?

To reuse external repository code while keeping it integrated into the parent repository.

### Q3. What is the difference between Git Subtree and Git Submodule?

A submodule references a specific commit of another repository, whereas a subtree integrates the external files into the parent repository.

### Q4. Does Git Subtree preserve history?

Yes. Without `--squash`, the source repository's commit history can be integrated into the parent history.

### Q5. What does `--squash` do?

It combines imported changes into a squashed commit representation rather than importing every source commit individually into the parent history.

### Q6. What is `git subtree add`?

It adds an external repository into a specified subdirectory.

### Q7. What is `git subtree pull`?

It fetches and integrates updates from the external repository into the specified subdirectory.

### Q8. What is `git subtree push`?

It pushes changes associated with a subtree back to an external repository.

### Q9. What is `git subtree split`?

It extracts a subdirectory's history into a separate branch.

### Q10. Does Git Subtree require `.gitmodules`?

No. `.gitmodules` is used for Git Submodules, not Git Subtree.

### Q11. Does Git Subtree require a separate initialization command after cloning?

No. Its files are part of the parent repository, so ordinary cloning retrieves them.

### Q12. Can we update a subtree independently?

Yes. You can pull changes from its source repository using `git subtree pull`.

### Q13. Can we push subtree changes back to the source repository?

Yes. Use `git subtree push`, provided you have permission.

### Q14. What is the difference between Git Subtree and Git Worktree?

Subtree integrates another repository's files into a project. Worktree creates multiple working directories for one repository.

### Q15. When should we use Git Subtree instead of an npm package?

Use Git Subtree when you need source-level repository integration and Git history synchronization. Use npm packages for standard JavaScript dependency management.

---

# 23. Knowledge Check

Try answering these questions before moving to the next phase.

1. What is Git Subtree?
2. Why do we need Git Subtree?
3. How does Git Subtree differ from Git Submodule?
4. Does Git Subtree use a gitlink?
5. Does Git Subtree require `.gitmodules`?
6. What is the purpose of `git subtree add`?
7. What is the purpose of `--prefix`?
8. What does `--squash` do?
9. What is the purpose of `git subtree pull`?
10. What is the purpose of `git subtree push`?
11. What does `git subtree split` do?
12. Can Git Subtree preserve external commit history?
13. What happens when you use `--squash`?
14. Can you push subtree changes back to the original repository?
15. How do you add an external repository as a remote?
16. How do you update an existing subtree?
17. Can subtree operations produce merge conflicts?
18. What is the difference between Git Subtree and Git Worktree?
19. Why is Git Subtree useful for shared libraries?
20. When would an npm package be a better choice than Git Subtree?

---

# 24. Final Revision – Phase 58

| Concept | Command |
|---|---|
| Add subtree | `git subtree add --prefix=lib remote main` |
| Add subtree with squash | `git subtree add --prefix=lib remote main --squash` |
| Pull subtree updates | `git subtree pull --prefix=lib remote main` |
| Pull with squash | `git subtree pull --prefix=lib remote main --squash` |
| Push subtree changes | `git subtree push --prefix=lib remote main` |
| Split subtree history | `git subtree split --prefix=lib` |
| Split into a branch | `git subtree split --prefix=lib -b lib-branch` |
| Add remote | `git remote add name URL` |
| Fetch remote | `git fetch name` |
| List remotes | `git remote -v` |

### Five Things You Must Remember

1. Git Subtree integrates another repository into a subdirectory of your parent repository.
2. Unlike a submodule, a subtree's files are tracked as ordinary files in the parent repository.
3. `git subtree add` integrates an external repository.
4. `git subtree pull` and `git subtree push` synchronize changes.
5. `git subtree split` extracts a subdirectory's history into a separate branch.

---

## Next Phase

**Phase 59: Git Hooks – Complete Learning Guide**

In the next phase, we will learn how to automatically execute scripts when specific Git events occur.

Topics include:

- What are Git Hooks?
- Client-side vs Server-side Hooks.
- Understanding the `.git/hooks/` directory.
- `pre-commit`.
- `prepare-commit-msg`.
- `commit-msg`.
- `post-commit`.
- `pre-push`.
- `post-checkout`.
- `post-merge`.
- Server-side hooks.
- Husky in Node.js projects.
- Automated linting and testing.
- Practical Git Hooks implementation.