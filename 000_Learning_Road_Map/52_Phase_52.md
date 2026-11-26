# Phase 52: Git References and HEAD – Complete Learning Guide

In Phase 51, we learned Git Internal Architecture, including Blob, Tree, Commit, and Tag objects, SHA-1 and SHA-256, Object Storage, Packfiles, the Git Index, and Plumbing vs Porcelain commands.

Now we will explore two very important concepts:

1. **Git References (Refs)**
2. **HEAD**

These concepts explain how Git tracks branches, commits, tags, and your current working position.

You already use commands such as:

```bash
git switch main
git switch development
git checkout HEAD~1
git reset HEAD~1
git merge feature/login
```

But how does Git know what `main`, `development`, or `HEAD` represents?

That's what we will understand in this phase.

---

# Topics Covered

1. Understanding Git References.
2. Understanding Branch References.
3. Understanding HEAD.
4. Symbolic References.
5. Direct References.
6. Detached HEAD.
7. Local Branch References.
8. Remote-Tracking References.
9. Tag References.
10. `.git/refs` Directory.
11. `packed-refs`.
12. `HEAD` File Internals.
13. `ORIG_HEAD`.
14. `FETCH_HEAD`.
15. `MERGE_HEAD`.
16. `CHERRY_PICK_HEAD`.
17. `REBASE_HEAD`.
18. Understanding Reference Updates.
19. `git symbolic-ref`.
20. `git update-ref`.
21. `git rev-parse`.
22. Practical Reference Inspection.
23. Interview Questions.

---

# 1. Understanding Git References

A Git reference, commonly called a **ref**, is a named pointer to a Git object.

Most importantly, branch references point to Commit objects.

### Simple Definition

A Git reference is a human-readable name that identifies a Git object, usually a commit.

Instead of remembering a long commit hash, you can use a meaningful name.

For example:

```text
main
development
feature/login
v1.0.0
```

These names can identify important objects in your repository.

### Example

Suppose your Git history looks like this:

```text
A ---- B ---- C ---- D
```

Each letter represents a Commit object.

Your `main` branch points to commit D.

Conceptually:

```text
main
  |
  v
  D
```

Instead of executing:

```bash
git show d4e5f6a...
```

You can execute:

```bash
git show main
```

Git resolves `main` to its referenced object.

### Why Does Git Use References?

References make Git easier to use.

Without references, you would frequently need to work with commit hashes.

For example:

```bash
git switch main
git merge development
git log main
```

These commands use references to identify the required commits.

### Common Types of References

| Reference | Purpose |
|---|---|
| `refs/heads/main` | Local branch |
| `refs/heads/development` | Local branch |
| `refs/remotes/origin/main` | Remote-tracking branch |
| `refs/tags/v1.0.0` | Tag reference |

### Important

A branch is not a complete copy of your project.

A branch is a reference that moves as new commits are created on that branch.

---

# 2. Understanding Branch References

A Git branch is essentially a reference to a commit.

Let's understand this with an example.

Suppose you have:

```text
A ---- B ---- C
```

Your `main` branch points to C.

```text
main
  |
  v
  C
```

Now create a new branch:

```bash
git branch development
```

Git creates another reference pointing to the same commit.

```text
main
  |
  v
  C
  ^
  |
development
```

Notice something important:

**Creating a branch does not create a new commit.**

It creates a new reference.

### Now Switch to Development

```bash
git switch development
```

Make a change and commit:

```bash
git add .
git commit -m "Add development feature"
```

Now the history becomes:

```text
A ---- B ---- C
              |
              +------ D
                       ^
                       |
                  development

main ----------------- C
```

More accurately:

```text
A ---- B ---- C ---- D
              ^
              |
             main
```

The `main` reference remains at C, while `development` moves to D.

### Where Are Local Branch References Stored?

Usually:

```text
.git/refs/heads/
```

For example:

```text
.git/refs/heads/main
.git/refs/heads/development
```

Each loose branch reference contains the object ID of its latest commit.

### Inspect Branch References

Run:

```bash
git show-ref
```

Example:

```text
COMMIT_HASH_1 refs/heads/main
COMMIT_HASH_2 refs/heads/development
```

You can also use:

```bash
git branch -v
```

This displays local branches and their latest commits.

### Important

A branch reference normally points directly to a Commit object.

It moves when you create commits on that branch or perform operations that update its history.

---

# 3. Understanding HEAD

HEAD is one of the most important concepts in Git.

### Simple Definition

HEAD identifies the current position in your repository.

In a normal branch checkout, HEAD is a symbolic reference to the currently checked-out branch.

### Example

Suppose you have:

```text
main
development
feature/login
```

You execute:

```bash
git switch main
```

Now HEAD points to the `main` branch.

Conceptually:

```text
HEAD
 |
 v
refs/heads/main
 |
 v
Commit D
```

### What Happens When You Switch Branches?

Execute:

```bash
git switch development
```

Now HEAD points to:

```text
refs/heads/development
```

Conceptually:

```text
HEAD
 |
 v
refs/heads/development
 |
 v
Commit E
```

### Inspect HEAD

Run:

```bash
cat .git/HEAD
```

Typical output:

```text
ref: refs/heads/main
```

If you switch to `development`, the output becomes:

```text
ref: refs/heads/development
```

### Why Is HEAD Important?

HEAD tells Git which branch or commit is currently checked out.

Commands that rely on HEAD include:

```bash
git status
git commit
git diff HEAD
git reset HEAD~1
git log HEAD
```

### Important

HEAD normally points symbolically to a branch, but it can also point directly to a commit.

That direct-commit state is called Detached HEAD.

We will explore it shortly.

---

# 4. Understanding Symbolic References

A symbolic reference is a reference that points to another reference instead of directly identifying an object by its object ID.

### Example: HEAD

When you are on `main`, the HEAD file usually contains:

```text
ref: refs/heads/main
```

This means:

```text
HEAD
 |
 v
refs/heads/main
 |
 v
Commit Object
```

HEAD does not directly contain the commit hash in this situation.

It points to the branch reference, which identifies the commit.

### Why Are Symbolic References Useful?

They allow Git to maintain relationships between references.

For example:

- HEAD points to the current branch.
- The current branch points to a commit.

### Another Example: Remote Default Branch

A remote-tracking symbolic reference may identify the default branch of a remote.

For example:

```text
refs/remotes/origin/HEAD
```

It may point symbolically to:

```text
refs/remotes/origin/main
```

### Inspect Symbolic HEAD

Run:

```bash
git symbolic-ref HEAD
```

Typical output:

```text
refs/heads/main
```

### Inspect Remote Symbolic HEAD

If configured:

```bash
git symbolic-ref refs/remotes/origin/HEAD
```

Example:

```text
refs/remotes/origin/main
```

### Important

A symbolic reference points to another reference.

A direct reference points to an object ID.

---

# 5. Understanding Direct References

A direct reference contains an object ID.

For example, a branch reference may contain:

```text
a1b2c3d4e5f6789012345678901234567890abcd
```

This identifies a Commit object in a traditional SHA-1 repository.

### Example

Suppose:

```text
.git/refs/heads/main
```

Contains:

```text
a1b2c3d4e5f6789012345678901234567890abcd
```

Then:

```text
refs/heads/main
```

directly identifies that Commit object.

### Direct vs Symbolic References

| Direct Reference | Symbolic Reference |
|---|---|
| Contains an object ID | Contains another reference name |
| Identifies an object directly | Identifies another reference |
| Example: `refs/heads/main` | Example: `HEAD` |
| Branch refs are commonly direct refs | HEAD is commonly symbolic |

### Important

A reference does not need to be stored as a loose file.

Git can store references in packed form, which we will discuss later.

---

# 6. Understanding Detached HEAD

Detached HEAD is a state in which HEAD points directly to a commit instead of pointing symbolically to a branch.

### Normal HEAD State

Normally:

```text
HEAD
 |
 v
main
 |
 v
Commit D
```

### Detached HEAD State

Suppose you execute:

```bash
git checkout HEAD~1
```

Git checks out the previous commit.

Now:

```text
HEAD
 |
 v
Commit C
```

HEAD no longer points to the `main` branch.

This is called Detached HEAD.

### How to Check Detached HEAD?

Run:

```bash
git status
```

You may see:

```text
HEAD detached at a1b2c3d
```

### Why Does Detached HEAD Happen?

Common reasons:

1. Checking out a commit hash.
2. Checking out a tag.
3. Checking out a remote-tracking branch directly in certain ways.
4. Running commands that explicitly detach HEAD.

### Can You Make Changes in Detached HEAD?

Yes.

You can modify files and create commits.

Example:

```bash
git checkout HEAD~1
```

Modify:

```javascript
console.log("Testing old commit");
```

Then:

```bash
git add .
git commit -m "Temporary experiment"
```

Git creates a commit.

However, no normal local branch automatically points to this new commit.

### What Happens If You Leave Detached HEAD?

If you switch branches without saving a reference to your new commit, the commit may eventually become unreachable and can later be removed by Git's garbage collection.

### How to Save Work from Detached HEAD

Create a branch:

```bash
git switch -c experiment-branch
```

Or, if you already created a commit:

```bash
git branch saved-experiment
```

This creates a branch reference pointing to the current commit.

### Important

Detached HEAD is not an error.

It is a valid Git state.

It is useful for inspecting older commits, testing historical versions, and temporary experiments.

---

# 7. Understanding Local Branch References

Local branch references represent branches stored in your local repository.

Examples:

```text
main
development
feature/login
feature/payment
```

Their full reference names are:

```text
refs/heads/main
refs/heads/development
refs/heads/feature/login
refs/heads/feature/payment
```

### Example Directory

```text
.git/
   |
   +-- refs/
          |
          +-- heads/
                 |
                 +-- main
                 |
                 +-- development
                 |
                 +-- feature/
                        |
                        +-- login
                        |
                        +-- payment
```

### Inspect Local Branch References

```bash
git show-ref --heads
```

Example output:

```text
HASH_1 refs/heads/main
HASH_2 refs/heads/development
HASH_3 refs/heads/feature/login
```

### Create a Branch

```bash
git branch feature/dashboard
```

Git creates a reference for the branch.

### Delete a Branch

```bash
git branch -d feature/dashboard
```

Git deletes the local branch reference if the safety checks permit it.

The commit objects are not necessarily deleted immediately.

### Important

Deleting a branch reference does not mean Git immediately deletes all commits that were reachable only through that branch.

Git garbage collection handles unreachable objects later.

---

# 8. Understanding Remote-Tracking References

A remote-tracking reference represents the last known state of a branch on a remote repository.

Suppose your remote is named:

```text
origin
```

And it contains:

```text
main
development
feature/login
```

Your local repository may have these references:

```text
origin/main
origin/development
origin/feature/login
```

Their full reference names are:

```text
refs/remotes/origin/main

refs/remotes/origin/development

refs/remotes/origin/feature/login
```

### Important Concept

Remote-tracking branches are local references.

They are not live connections to the remote server.

They represent the last remote state fetched by your local repository.

### Example

Initially:

```text
Remote origin/main: A -- B -- C

Local origin/main:  A -- B -- C
```

Another developer pushes commit D.

Now:

```text
Remote origin/main: A -- B -- C -- D

Local origin/main:  A -- B -- C
```

Your local remote-tracking reference is outdated.

Run:

```bash
git fetch origin
```

Now:

```text
Remote origin/main: A -- B -- C -- D

Local origin/main:  A -- B -- C -- D
```

### Inspect Remote-Tracking References

```bash
git branch -r
```

Or:

```bash
git show-ref --remotes
```

### Local Branch vs Remote-Tracking Branch

| Local Branch | Remote-Tracking Branch |
|---|---|
| `main` | `origin/main` |
| Represents your local branch | Represents last fetched remote state |
| Moves when local branch history changes | Updated through fetch or other remote-ref updates |
| Usually checked out directly | Usually not checked out directly |

### Important

`git fetch` updates remote-tracking references without automatically merging those changes into your current local branch.

---

# 9. Understanding Tag References

Tags are references used to identify important points in repository history.

Example:

```text
v1.0.0
v1.1.0
v2.0.0
```

Their full reference names are:

```text
refs/tags/v1.0.0
refs/tags/v1.1.0
refs/tags/v2.0.0
```

### Create a Lightweight Tag

```bash
git tag v1.0.0
```

### Create an Annotated Tag

```bash
git tag -a v1.0.0 -m "Release 1.0.0"
```

### Inspect Tag References

```bash
git show-ref --tags
```

### Important Difference

A lightweight tag is a reference to an object, usually a commit.

An annotated tag reference points to a Tag object, which itself references the tagged object.

Conceptually:

```text
Lightweight Tag:

refs/tags/v1.0.0
        |
        v
      Commit
```

```text
Annotated Tag:

refs/tags/v1.0.0
        |
        v
     Tag Object
        |
        v
      Commit
```

### Important

Tags are generally intended to be stable labels, particularly for releases.

Avoid casually moving published release tags.

---

# 10. Understanding the `.git/refs` Directory

The `.git/refs` directory contains loose references.

A typical structure looks like:

```text
.git/
   |
   +-- refs/
          |
          +-- heads/
          |     |
          |     +-- main
          |     |
          |     +-- development
          |
          +-- remotes/
          |     |
          |     +-- origin/
          |            |
          |            +-- main
          |
          +-- tags/
                |
                +-- v1.0.0
```

### What Does Each Directory Contain?

| Directory | Purpose |
|---|---|
| `refs/heads/` | Local branch references |
| `refs/remotes/` | Remote-tracking references |
| `refs/tags/` | Tag references |

### Inspect the Directory

Run:

```bash
ls -R .git/refs
```

You can inspect an individual loose branch reference:

```bash
cat .git/refs/heads/main
```

If it is stored as a loose ref, you will see its object ID.

### Important

Git can store references in `.git/packed-refs` instead of individual files.

Therefore, a reference may exist even if you cannot find its corresponding loose file.

---

# 11. Understanding `packed-refs`

Git can store multiple references in one file called:

```text
.git/packed-refs
```

This is an alternative to storing every reference as an individual loose file.

### Why Does Git Use Packed References?

As a repository grows, it may contain many references.

Git can consolidate references into a packed format.

### Example

A packed reference file might contain:

```text
# pack-refs with: peeled fully-peeled sorted
a1b2c3d4... refs/heads/main
d4e5f6a7... refs/tags/v1.0.0
```

These are illustrative values.

### What About Annotated Tags?

Packed references can also contain peeled tag information.

A peeled line starts with:

```text
^
```

It identifies the object referenced by an annotated tag after peeling.

For example:

```text
TAG_OBJECT_ID refs/tags/v1.0.0
^COMMIT_OBJECT_ID
```

The first line identifies the Tag object.

The second line identifies the underlying tagged object.

### Inspect Packed References

Run:

```bash
cat .git/packed-refs
```

The file may not exist if references have not been packed.

### Important

Do not manually edit `.git/packed-refs`.

Use Git commands to manage references.

---

# 12. Understanding the HEAD File Internals

Let's explore HEAD in more detail.

HEAD is normally stored at:

```text
.git/HEAD
```

### Normal Branch Checkout

Suppose you are on `main`.

The file contains:

```text
ref: refs/heads/main
```

This is a symbolic reference.

### Detached HEAD

Suppose you check out a specific commit.

The file may contain:

```text
a1b2c3d4e5f6789012345678901234567890abcd
```

This is a direct object ID.

### Inspect HEAD

```bash
cat .git/HEAD
```

### Get the Commit Identified by HEAD

```bash
git rev-parse HEAD
```

### Get the Branch Name

```bash
git branch --show-current
```

If you are in Detached HEAD state, this command generally prints nothing.

### Inspect Symbolic HEAD

```bash
git symbolic-ref HEAD
```

This works when HEAD is symbolic.

In Detached HEAD state, it exits with an error because HEAD is not symbolic.

### Important

HEAD is not a branch itself.

It is a reference that identifies your current checkout position.

---

# 13. Understanding ORIG_HEAD

`ORIG_HEAD` is a special reference Git uses to remember a previous important position in certain operations.

For example, Git may set ORIG_HEAD before operations that move the current branch in ways that could be useful to undo.

Common examples include:

- Merge operations.
- Reset operations.
- Certain pull and rebase workflows.

### Example

Suppose your current branch points to:

```text
A -- B -- C
```

You execute:

```bash
git reset --hard HEAD~1
```

Now your branch points to B.

Git may preserve the previous tip in:

```text
ORIG_HEAD
```

Conceptually:

```text
Before:

A -- B -- C
          ^
          |
         main


After:

A -- B -- C
     ^
     |
    main

ORIG_HEAD
    |
    v
    C
```

### Inspect ORIG_HEAD

```bash
git rev-parse ORIG_HEAD
```

You can also inspect it:

```bash
git show ORIG_HEAD
```

### Recover the Previous Position

If the reference is still available:

```bash
git reset --hard ORIG_HEAD
```

**Warning:** This command changes the current branch and working directory. It can discard uncommitted changes. Inspect the state first.

### Important

ORIG_HEAD is a useful recovery reference, but it is not a permanent backup.

It can be overwritten by later operations.

For broader recovery, Git reflog is often more useful. We will study that in Phase 54.

---

# 14. Understanding FETCH_HEAD

`FETCH_HEAD` is a special file that records information about objects fetched from a remote repository.

It is commonly used during fetch and pull operations.

### Example

Run:

```bash
git fetch origin
```

Git downloads remote information and records fetched references in:

```text
.git/FETCH_HEAD
```

### Inspect FETCH_HEAD

```bash
cat .git/FETCH_HEAD
```

Example output may look like:

```text
COMMIT_HASH branch 'main' of https://gitlab.com/company/project
```

The exact output depends on the fetch operation.

### What Is FETCH_HEAD Used For?

It helps Git identify the fetched commit or commits during subsequent integration operations.

For example, `git pull` performs fetching and then integrates the fetched result.

### Important

FETCH_HEAD is not the same as a remote-tracking branch.

| FETCH_HEAD | Remote-Tracking Branch |
|---|---|
| Records fetched information | Represents a remote branch state |
| Stored in `.git/FETCH_HEAD` | Usually under `refs/remotes/` or packed refs |
| Updated by fetch operations | Updated by fetch operations |
| Can contain information about multiple fetched refs | Each reference identifies a particular remote-tracking ref |

---

# 15. Understanding MERGE_HEAD

`MERGE_HEAD` is a special reference used during an ongoing merge operation.

It identifies the commit or commits being merged into the current branch.

### Example

Suppose:

```text
main:       A -- B -- C

feature:         B -- D
```

You switch to main:

```bash
git switch main
```

Then merge:

```bash
git merge feature
```

During a merge that requires a merge commit, Git records the other side's commit in:

```text
.git/MERGE_HEAD
```

### Inspect MERGE_HEAD

During an active merge:

```bash
cat .git/MERGE_HEAD
```

You can inspect the referenced commit:

```bash
git show MERGE_HEAD
```

### Why Is MERGE_HEAD Important?

It helps Git understand which commit is being merged.

During merge completion, Git uses this information when constructing the merge commit.

### Important

`MERGE_HEAD` is generally present only while a merge operation is in progress.

After the merge completes or is aborted, it is normally removed.

---

# 16. Understanding CHERRY_PICK_HEAD

`CHERRY_PICK_HEAD` is a special reference used during an ongoing cherry-pick operation.

It identifies the commit currently being cherry-picked.

### Example

Suppose you execute:

```bash
git cherry-pick COMMIT_HASH
```

If a conflict occurs, Git pauses the operation.

It records the source commit in:

```text
.git/CHERRY_PICK_HEAD
```

### Inspect It

During an active cherry-pick:

```bash
cat .git/CHERRY_PICK_HEAD
```

You can inspect the original commit:

```bash
git show CHERRY_PICK_HEAD
```

### Continue the Cherry-Pick

Resolve conflicts:

```bash
git add .
```

Then:

```bash
git cherry-pick --continue
```

### Abort

```bash
git cherry-pick --abort
```

### Important

CHERRY_PICK_HEAD is generally available only while a cherry-pick operation is in progress.

---

# 17. Understanding REBASE_HEAD

`REBASE_HEAD` identifies a commit currently being applied or processed during a rebase operation.

It is especially useful when a rebase stops because of a conflict.

### Example

Suppose you execute:

```bash
git rebase main
```

During the rebase, Git attempts to replay commits.

If a conflict occurs, Git pauses.

The currently problematic commit may be identified by:

```text
REBASE_HEAD
```

### Inspect It

```bash
git show REBASE_HEAD
```

You can also inspect:

```bash
git rev-parse REBASE_HEAD
```

### Continue Rebase

After resolving the conflict:

```bash
git add .
git rebase --continue
```

### Abort Rebase

```bash
git rebase --abort
```

### Important

REBASE_HEAD is associated with an active rebase operation and may not exist outside that context.

---

# 18. Understanding Reference Updates

Git references are updated when certain operations change the repository's history or state.

Let's understand the most common examples.

### 18.1 Creating a Branch

```bash
git branch development
```

Git creates:

```text
refs/heads/development
```

The reference initially points to the current commit.

### 18.2 Creating a Commit

```bash
git commit -m "Add feature"
```

Git creates a Commit object and updates the current branch reference.

### 18.3 Switching Branches

```bash
git switch development
```

Git updates HEAD to point to the development branch.

### 18.4 Fetching

```bash
git fetch origin
```

Git updates relevant remote-tracking references based on the fetched information.

### 18.5 Creating a Tag

```bash
git tag v1.0.0
```

Git creates a tag reference.

For an annotated tag, it also creates a Tag object.

### 18.6 Resetting

```bash
git reset --hard HEAD~1
```

Git moves the current branch reference to the selected commit and updates the Index and working tree according to the reset mode.

### Reference Update Summary

| Operation | Reference Change |
|---|---|
| `git branch new` | Creates local branch ref |
| `git commit` | Moves current branch ref |
| `git switch` | Updates HEAD |
| `git fetch` | Updates remote-tracking refs |
| `git tag` | Creates tag ref |
| `git reset` | Moves current branch ref |
| `git merge` | May update current branch ref after successful integration |
| `git cherry-pick` | Updates current branch after successful commit creation |

---

# 19. Understanding `git symbolic-ref`

`git symbolic-ref` reads or modifies symbolic references.

### Display Current Symbolic HEAD

```bash
git symbolic-ref HEAD
```

Example:

```text
refs/heads/main
```

### Get Short Branch Name

```bash
git symbolic-ref --short HEAD
```

Example:

```text
main
```

### Create or Update a Symbolic Reference

For example:

```bash
git symbolic-ref refs/remotes/origin/HEAD refs/remotes/origin/main
```

This sets the remote's symbolic HEAD to point to its local `main` remote-tracking reference.

### Important

Use symbolic reference operations carefully.

Changing HEAD manually can put your repository into an unexpected state.

For normal branch switching, prefer:

```bash
git switch main
```

---

# 20. Understanding `git update-ref`

`git update-ref` is a low-level command used to create, update, or delete references.

### Example: Create a Branch Reference

```bash
git update-ref refs/heads/backup HEAD
```

This creates or updates the `backup` branch reference to point to the object identified by HEAD.

Equivalent high-level operation:

```bash
git branch backup
```

### Example: Update a Reference

```bash
git update-ref refs/heads/main COMMIT_HASH
```

This moves `main` to the specified commit.

**Warning:** This directly changes branch history and can cause commits to become unreachable.

### Example: Delete a Reference

```bash
git update-ref -d refs/heads/backup
```

This deletes the specified reference.

Equivalent high-level operation:

```bash
git branch -d backup
```

However, unlike the high-level branch deletion command, the low-level operation does not provide the same merged-branch safety checks.

### Why Is `git update-ref` Useful?

It is useful for:

- Advanced scripting.
- Git internals exploration.
- Reference management.
- Repository maintenance.

### Important

Avoid manually changing references unless you understand the consequences.

---

# 21. Understanding `git rev-parse`

`git rev-parse` is a powerful command used to resolve Git references and revision expressions.

### 21.1 Get Current Commit Hash

```bash
git rev-parse HEAD
```

### 21.2 Get Branch Reference

```bash
git rev-parse main
```

### 21.3 Resolve Previous Commit

```bash
git rev-parse HEAD~1
```

### 21.4 Resolve Full Object ID

```bash
git rev-parse --verify HEAD
```

### 21.5 Get Repository Root

```bash
git rev-parse --show-toplevel
```

### 21.6 Get Git Directory

```bash
git rev-parse --git-dir
```

### 21.7 Check Object Format

```bash
git rev-parse --show-object-format
```

### 21.8 Resolve a Branch Reference

```bash
git rev-parse refs/heads/main
```

### Why Is `git rev-parse` Important?

It allows scripts and advanced commands to convert human-readable references into object IDs.

For example, a deployment script may need the exact commit hash being deployed.

### Important

`git rev-parse` can resolve more than simple branch names.

It supports revision expressions and repository path information.

---

# 22. Practical Exercise: Explore Git References and HEAD

Now let's explore references using a real repository.

Use Git Bash or another compatible terminal.

## Step 1: Create a Repository

```bash
mkdir git-reference-practice

cd git-reference-practice

git init
```

## Step 2: Configure Git Identity

```bash
git config user.name "Developer"

git config user.email "developer@example.com"
```

## Step 3: Create a File

Create `app.js`:

```javascript
console.log("Git References");
```

Stage and commit:

```bash
git add .

git commit -m "Initial commit"
```

## Step 4: Inspect HEAD

```bash
cat .git/HEAD
```

Expected output will look similar to:

```text
ref: refs/heads/main
```

Your default branch name may differ.

## Step 5: Inspect Current Branch

```bash
git branch --show-current
```

## Step 6: Inspect Symbolic HEAD

```bash
git symbolic-ref HEAD
```

## Step 7: Inspect Commit Hash

```bash
git rev-parse HEAD
```

## Step 8: Create Another Branch

```bash
git branch development
```

Inspect:

```bash
git show-ref --heads
```

You should see both local branches.

## Step 9: Switch Branch

```bash
git switch development
```

Inspect:

```bash
cat .git/HEAD
```

Expected:

```text
ref: refs/heads/development
```

## Step 10: Create a New Commit

Modify `app.js`:

```javascript
console.log("Development Branch");
```

Then:

```bash
git add .

git commit -m "Update development branch"
```

Inspect branch references:

```bash
git show-ref --heads
```

Notice that the `development` reference has moved to the new commit.

The `main` reference remains at its previous commit.

## Step 11: Create a Tag

```bash
git tag -a v1.0.0 -m "Version 1.0.0"
```

Inspect:

```bash
git show-ref --tags
```

## Step 12: Inspect Packed References

```bash
cat .git/packed-refs
```

It may not exist yet.

You can ask Git to pack eligible references:

```bash
git pack-refs --all
```

Then inspect again:

```bash
cat .git/packed-refs
```

Depending on repository state and Git behavior, some references may remain loose.

## Step 13: Inspect Detached HEAD

```bash
git checkout HEAD~1
```

Now run:

```bash
git status
```

You should see a Detached HEAD message.

Inspect:

```bash
cat .git/HEAD
```

You should see an object ID rather than a symbolic reference.

## Step 14: Return to a Branch

```bash
git switch main
```

Now:

```bash
cat .git/HEAD
```

HEAD should point to the main branch again.

## Step 15: Inspect All References

```bash
git show-ref
```

You can now inspect:

- Local branch references.
- Tag references.
- Other available references.

### Practical Exercise Completed

You have explored:

- HEAD.
- Symbolic references.
- Direct references.
- Local branches.
- Tags.
- Packed references.
- Detached HEAD.
- Reference updates.

---

# 23. Important Comparison: HEAD vs Branch vs Commit

These three concepts are related, but they are not the same.

| Concept | Meaning |
|---|---|
| Commit | An object representing a committed snapshot and metadata |
| Branch | A reference that normally points to a commit |
| HEAD | Identifies the current checkout position |

### Example

```text
HEAD
 |
 v
main
 |
 v
Commit C
```

Here:

- Commit C is a Commit object.
- `main` is a branch reference.
- HEAD is a symbolic reference to `main`.

### In Detached HEAD

```text
HEAD
 |
 v
Commit C
```

Here:

- Commit C is still a Commit object.
- HEAD points directly to the commit.
- No local branch is necessarily checked out.

---

# 24. Important Comparison: FETCH_HEAD vs ORIG_HEAD vs MERGE_HEAD

These special references have different responsibilities.

| Reference | Purpose |
|---|---|
| `HEAD` | Current checkout position |
| `ORIG_HEAD` | Remembers a previous important position during certain operations |
| `FETCH_HEAD` | Records information about fetched commits |
| `MERGE_HEAD` | Identifies commits being merged during an active merge |
| `CHERRY_PICK_HEAD` | Identifies the commit currently being cherry-picked |
| `REBASE_HEAD` | Identifies the commit being processed during a rebase |

### Remember

These are not all ordinary branches.

They are special references or pseudo-references used by Git to manage operations.

---

# 25. Interview Questions and Answers

### Q1. What is a Git reference?

A Git reference is a named pointer to a Git object, usually a commit.

### Q2. What is HEAD?

HEAD identifies the current checkout position. Normally, it points symbolically to the current branch.

### Q3. Is HEAD a branch?

No. HEAD is a reference that identifies the current checkout position.

### Q4. What is a symbolic reference?

A symbolic reference points to another reference instead of directly containing an object ID.

### Q5. What is a direct reference?

A direct reference contains an object ID.

### Q6. What is Detached HEAD?

Detached HEAD is a state in which HEAD points directly to a commit instead of a branch.

### Q7. What happens when you switch branches?

Git updates HEAD to point symbolically to the selected branch and updates the working tree and Index as necessary.

### Q8. Where are local branch references stored?

Typically under:

```text
.git/refs/heads/
```

They may also be stored in packed references.

### Q9. Where are remote-tracking references stored?

Typically under:

```text
.git/refs/remotes/
```

They may also be stored in packed references.

### Q10. What is the difference between a local branch and a remote-tracking branch?

A local branch represents your local branch history, while a remote-tracking branch represents the last fetched state of a remote branch.

### Q11. What is `packed-refs`?

It is a file used to store multiple Git references in a packed format.

### Q12. What is `ORIG_HEAD`?

It is a special reference used by Git to remember a previous important position during certain operations.

### Q13. What is `FETCH_HEAD`?

It records information about commits and references fetched from a remote repository.

### Q14. What is `MERGE_HEAD`?

It identifies the commit or commits being merged during an active merge operation.

### Q15. What is `CHERRY_PICK_HEAD`?

It identifies the commit currently being cherry-picked during an active cherry-pick operation.

### Q16. What is `REBASE_HEAD`?

It identifies a commit being processed during a rebase operation, particularly when the rebase pauses.

### Q17. What does `git symbolic-ref HEAD` do?

It displays the symbolic reference currently used by HEAD.

### Q18. What does `git update-ref` do?

It creates, updates, or deletes Git references.

### Q19. What does `git rev-parse` do?

It resolves Git references and revision expressions into object IDs or repository-related information.

### Q20. What does `git show-ref` do?

It displays references available in the repository.

### Q21. What happens when you create a branch?

Git creates a branch reference pointing to the current commit.

### Q22. What happens when you create a commit?

Git creates a new Commit object and moves the current branch reference to that commit.

### Q23. What happens when you delete a branch?

Git deletes the branch reference. Commits that become unreachable may eventually be removed through garbage collection.

### Q24. Can HEAD point directly to a commit?

Yes. This happens in Detached HEAD state.

### Q25. What is the difference between HEAD and ORIG_HEAD?

HEAD identifies the current checkout position, while ORIG_HEAD remembers a previous important position during certain operations.

---

# 26. Knowledge Check

Try answering these questions without referring to the notes.

1. What is a Git reference?
2. What is a branch reference?
3. What is HEAD?
4. Is HEAD a branch?
5. What is a symbolic reference?
6. What is a direct reference?
7. What is Detached HEAD?
8. How can you identify Detached HEAD?
9. What happens when you switch branches?
10. Where are local branch references stored?
11. Where are remote-tracking references stored?
12. What is the difference between `main` and `origin/main`?
13. What is a tag reference?
14. What is the difference between lightweight and annotated tags?
15. What is the `.git/refs` directory?
16. What is `packed-refs`?
17. Why does Git pack references?
18. What does `.git/HEAD` contain?
19. What is ORIG_HEAD?
20. What is FETCH_HEAD?
21. What is MERGE_HEAD?
22. What is CHERRY_PICK_HEAD?
23. What is REBASE_HEAD?
24. What does `git symbolic-ref` do?
25. What does `git update-ref` do?
26. What does `git rev-parse` do?
27. What does `git show-ref` do?
28. What happens to branch references when you create a commit?
29. What happens when you delete a branch reference?
30. How can you recover work created in Detached HEAD?

---

# 27. Final Revision

| Topic | Key Point |
|---|---|
| Git Reference | Named pointer to a Git object |
| Branch Reference | Normally points to a Commit |
| HEAD | Identifies current checkout position |
| Symbolic Reference | Points to another reference |
| Direct Reference | Contains an object ID |
| Detached HEAD | HEAD points directly to a commit |
| Local Branch | Stored under `refs/heads/` |
| Remote-Tracking Branch | Stored under `refs/remotes/` |
| Tag Reference | Stored under `refs/tags/` |
| `.git/refs` | Contains loose references |
| `packed-refs` | Stores packed references |
| ORIG_HEAD | Previous important position |
| FETCH_HEAD | Information about fetched commits |
| MERGE_HEAD | Commit being merged |
| CHERRY_PICK_HEAD | Commit being cherry-picked |
| REBASE_HEAD | Commit being processed during rebase |
| `git symbolic-ref` | Inspects or changes symbolic refs |
| `git update-ref` | Creates, updates, or deletes refs |
| `git rev-parse` | Resolves references and revisions |
| `git show-ref` | Lists references |

---

# Phase 52 Completed

You now understand Git References and HEAD in detail.

You have learned:

- Git References.
- Branch References.
- HEAD.
- Symbolic References.
- Direct References.
- Detached HEAD.
- Local Branch References.
- Remote-Tracking References.
- Tag References.
- `.git/refs`.
- `packed-refs`.
- HEAD File Internals.
- ORIG_HEAD.
- FETCH_HEAD.
- MERGE_HEAD.
- CHERRY_PICK_HEAD.
- REBASE_HEAD.
- Reference Updates.
- `git symbolic-ref`.
- `git update-ref`.
- `git rev-parse`.
- Practical Reference Inspection.

## Next Phase: Phase 53 – Git Rebase

In the next phase, we will learn Git Rebase in depth.

Topics:

1. Understanding Git Rebase.
2. Why Rebase Is Used.
3. Git Merge vs Rebase.
4. Basic Rebase.
5. Rebase Workflow.
6. Understanding Commit Rewriting.
7. How Rebase Works Internally.
8. Rebase onto Another Branch.
9. Interactive Rebase.
10. Reordering Commits.
11. Squashing Commits.
12. Editing Commit Messages.
13. Dropping Commits.
14. Splitting Commits.
15. Rebase Conflicts.
16. `git rebase --continue`.
17. `git rebase --abort`.
18. `git rebase --skip`.
19. `git rebase --onto`.
20. `git pull --rebase`.
21. Rebase and Shared Branches.
22. Reflog and Rebase Recovery.
23. Practical Rebase Exercises.
24. Interview Questions.

**Next: Phase 53 – Git Rebase.**