# Phase 89: Git Advanced Interview Questions (Complete Guide)

In Phase 87, we covered Git fundamentals and basic interview questions.

In Phase 88, we covered intermediate concepts such as Reset, Rebase, Stash, Cherry-Pick, Reflog, Bisect, Worktree, and Git Hooks.

Now we will move to **advanced Git concepts commonly discussed in senior developer, technical lead, and DevOps interviews.**

At this level, you should understand Git's internal architecture, object storage, references, advanced history manipulation, repository optimization, security, and production troubleshooting.

## Topics Covered

1. Git Internal Architecture.
2. Git Objects: Blob, Tree, Commit, and Tag.
3. Git Plumbing vs Porcelain Commands.
4. Git Object Storage and Packfiles.
5. Git References and Symbolic References.
6. Advanced Git Rebase.
7. Advanced Git Merge.
8. Git Repository Optimization.
9. Partial Clone and Sparse Checkout.
10. Submodules vs Subtrees.
11. Git Security.
12. Repository Corruption and Recovery.
13. Advanced Git Debugging.
14. Production Git Scenarios.
15. Advanced Interview Questions.

---

# Section 1: Git Internal Architecture

## Q1. Explain the internal architecture of Git.

**Answer:**

Git is a distributed version control system that stores project history as a collection of objects.

Its architecture primarily consists of:

1. Working Directory.
2. Index (Staging Area).
3. Local Repository.
4. References.

### 1. Working Directory

The Working Directory contains the actual project files.

Example:

```text
expense-tracker/
│
├── src/
│   ├── app.js
│   ├── server.js
│   └── database.js
│
├── package.json
└── README.md
```

When you modify `app.js`, Git detects that the file has changed.

### 2. Index (Staging Area)

The Index stores the content and metadata prepared for the next commit.

Command:

```bash
git add src/app.js
```

This stages the file.

### 3. Local Repository

The local repository stores Git objects, references, configuration, and other repository metadata.

It is primarily located inside:

```text
.git/
```

### 4. References

References are names that point to commits or other Git objects.

Examples:

```text
refs/heads/main
refs/heads/feature/login
refs/tags/v1.0.0
```

### Architecture Diagram

```text
             Working Directory
                    |
                    |
                 git add
                    |
                    v
              Staging Area
                    |
                    |
                git commit
                    |
                    v
              Local Repository
                    |
                    |
                 git push
                    |
                    v
             Remote Repository
```

**Interview Tip:** Git does not simply store differences between files. Its commit model records snapshots of the staged project state, using objects that can be shared between commits.

---

## Q2. What is the `.git` directory?

**Answer:**

The `.git` directory contains the internal data and configuration required for Git to manage a repository.

Example:

```text
.git/
│
├── HEAD
├── config
├── description
├── index
│
├── objects/
│
├── refs/
│
├── logs/
│
├── hooks/
│
└── info/
```

Important components:

| Component | Purpose |
|---|---|
| `HEAD` | Identifies the current checkout |
| `config` | Repository-specific configuration |
| `index` | Staging area |
| `objects/` | Stores Git objects |
| `refs/` | Stores reference information |
| `logs/` | Stores reference movement history |
| `hooks/` | Stores Git hook scripts |
| `info/` | Contains repository-specific information |

Inspect the Git directory:

```bash
git rev-parse --git-dir
```

Inspect repository metadata:

```bash
git status
```

**Important:** The internal layout can vary. For example, linked worktrees use a `.git` file pointing to a common Git directory rather than a separate `.git` directory.

---

# Section 2: Git Objects

## Q3. What are the four types of Git Objects?

**Answer:**

Git has four primary object types:

1. Blob.
2. Tree.
3. Commit.
4. Tag.

These objects form the foundation of Git's internal storage system.

### 1. Blob Object

Blob stands for Binary Large Object.

A Blob stores file content.

For example:

```javascript
const message = "Hello Git";
console.log(message);
```

Git stores the file content as a Blob object.

A Blob does not store the filename or directory structure.

### 2. Tree Object

A Tree represents a directory.

It stores entries containing:

- File modes.
- Filenames.
- Object references.

A Tree can reference Blob objects and other Tree objects.

Example:

```text
src/
│
├── app.js
├── server.js
└── database.js
```

The Tree represents this directory structure and points to the relevant Blob objects.

### 3. Commit Object

A Commit represents a snapshot of the project.

It contains:

- Reference to a root Tree.
- Parent commit references.
- Author information.
- Committer information.
- Commit message.
- Timestamps.

Example:

```text
commit a123456
tree b234567
parent c345678
author Developer
committer Developer

Add authentication
```

### 4. Tag Object

An annotated Tag object stores:

- Target object reference.
- Target object type.
- Tag name.
- Tagger information.
- Tag message.
- Optional signature.

### Comparison

| Object | Stores |
|---|---|
| Blob | File content |
| Tree | Directory structure |
| Commit | Project snapshot and commit metadata |
| Tag | Annotated tag metadata and target reference |

---

## Q4. How does Git identify an object?

**Answer:**

Git identifies objects using a hash generated from the object's type, size, and content.

Conceptually, Git hashes:

```text
<object-type> <size>\0<object-content>
```

For example:

```text
blob 11\0Hello World
```

The exact object ID depends on the complete object representation and the repository's hash algorithm.

Git traditionally uses SHA-1 and also supports SHA-256 repositories.

Check the hash format:

```bash
git rev-parse --show-object-format
```

Find a file's Git object hash:

```bash
git hash-object app.js
```

Write an object into the object database:

```bash
git hash-object -w app.js
```

The `-w` option tells Git to write the object into its object database.

---

## Q5. What is Content-Addressable Storage in Git?

**Answer:**

Content-addressable storage means Git identifies objects based on their content-derived hashes.

Instead of storing objects using arbitrary filenames, Git uses object IDs.

For example:

```text
.git/objects/ab/cdef123456...
```

The object ID determines where the object is stored in the traditional loose-object layout.

### Advantages

1. Object integrity can be checked using its hash.
2. Identical content can be shared.
3. Duplicate storage can be reduced.
4. Git can efficiently reference objects.
5. Changes to content result in different object IDs, barring a hash collision.

**Interview Tip:** Git's object model is one reason it can maintain a reliable and efficient history of project snapshots.

---

# Section 3: Git Plumbing vs Porcelain Commands

## Q6. What is the difference between Git Plumbing and Porcelain Commands?

**Answer:**

Git commands are commonly classified into two categories.

### 1. Porcelain Commands

Porcelain commands are high-level commands intended for everyday Git users.

Examples:

```bash
git add
git commit
git status
git log
git branch
git merge
git rebase
```

They provide convenient interfaces for common version-control operations.

### 2. Plumbing Commands

Plumbing commands are lower-level commands used to interact with Git's internal data structures and mechanisms.

Examples:

```bash
git cat-file
git hash-object
git update-ref
git rev-parse
git ls-tree
git write-tree
git commit-tree
```

### Comparison

| Porcelain | Plumbing |
|---|---|
| High-level commands | Low-level commands |
| Designed for everyday workflows | Designed for internal operations and scripting |
| Easier to use | Requires deeper Git knowledge |
| Example: `git commit` | Example: `git commit-tree` |

---

## Q7. What does `git cat-file` do?

**Answer:**

`git cat-file` allows you to inspect Git objects.

Check the object type:

```bash
git cat-file -t HEAD
```

Example output:

```text
commit
```

Display object size:

```bash
git cat-file -s HEAD
```

Display object content:

```bash
git cat-file -p HEAD
```

For example:

```bash
git cat-file -p HEAD
```

Possible output:

```text
tree 123456...
parent 789012...
author Developer <dev@example.com> ...
committer Developer <dev@example.com> ...

Add authentication
```

This helps you understand how Git stores commits internally.

---

## Q8. What is `git rev-parse`?

**Answer:**

`git rev-parse` is a plumbing command used to resolve revision names and inspect repository information.

Examples:

Get the current commit hash:

```bash
git rev-parse HEAD
```

Get the repository root:

```bash
git rev-parse --show-toplevel
```

Get the Git directory:

```bash
git rev-parse --git-dir
```

Get the object format:

```bash
git rev-parse --show-object-format
```

Check a previous commit:

```bash
git rev-parse HEAD~2
```

It is especially useful in shell scripts.

---

## Q9. What is `git write-tree`?

**Answer:**

`git write-tree` creates a Tree object from the current Git Index.

Command:

```bash
git write-tree
```

It returns the Tree object's hash.

The command does not create a commit.

It writes the current staged directory snapshot into the object database.

---

## Q10. What is `git commit-tree`?

**Answer:**

`git commit-tree` is a low-level command that creates a commit object from a Tree object.

Example:

```bash
tree_hash=$(git write-tree)
```

Then:

```bash
echo "Manual commit" | git commit-tree "$tree_hash"
```

This creates a commit object and returns its hash.

Unlike `git commit`, this plumbing command does not automatically move the current branch reference.

It is mainly useful for advanced scripting and understanding Git internals.

---

# Section 4: Git Object Storage and Packfiles

## Q11. What are Git Packfiles?

**Answer:**

A Packfile is a storage format Git uses to efficiently store multiple objects together.

Instead of keeping every object as a separate loose object, Git can combine objects into packfiles.

They are commonly located inside:

```text
.git/objects/pack/
```

Example:

```text
objects/pack/
│
├── pack-abc123.pack
├── pack-abc123.idx
└── pack-abc123.rev
```

- `.pack`: Contains packed objects.
- `.idx`: Helps Git locate objects inside the packfile.
- `.rev`: Optional reverse index for mapping pack positions to object IDs.

---

## Q12. What is Delta Compression in Git?

**Answer:**

Delta compression stores the differences between related objects instead of storing every object in full.

Suppose you have:

Version 1:

```javascript
function calculateTax() {
    return 5;
}
```

Version 2:

```javascript
function calculateTax() {
    return 10;
}
```

The files are mostly identical.

Git may represent one object using a delta against another object.

This can reduce storage requirements.

### Important

Git's object model remains content-addressed even when objects are packed and delta-compressed.

Git reconstructs the original object content when needed.

---

## Q13. What is the difference between Loose Objects and Packed Objects?

| Loose Objects | Packed Objects |
|---|---|
| Stored individually | Stored together in packfiles |
| Easier to inspect individually | More compact storage |
| Can consume more disk space | Can reduce disk usage |
| Common for newly created objects | Common after packing and maintenance |

Git may automatically pack objects through maintenance and garbage collection.

---

## Q14. What is Git Garbage Collection?

**Answer:**

Git Garbage Collection optimizes repository storage.

Command:

```bash
git gc
```

It can:

- Pack loose objects.
- Optimize object storage.
- Clean up eligible unreachable objects.
- Update repository metadata.

More aggressive optimization:

```bash
git gc --aggressive
```

This can be more expensive and is not something you should run routinely without a reason.

Inspect repository statistics:

```bash
git count-objects -vH
```

Example output:

```text
count: 10
size: 40.00 KiB
in-pack: 500
packs: 1
size-pack: 2.00 MiB
```

---

# Section 5: Git References and Symbolic References

## Q15. What is a Git Reference?

**Answer:**

A Git Reference, or ref, is a named pointer to a Git object, commonly a commit.

Examples:

```text
refs/heads/main
refs/heads/feature/login
refs/tags/v1.0.0
refs/remotes/origin/main
```

Instead of remembering long commit hashes, you can use references.

For example:

```bash
git log main
```

Here, `main` identifies a reference.

---

## Q16. What is HEAD in Git?

**Answer:**

HEAD identifies the current checkout.

In a normal branch checkout, HEAD is usually a symbolic reference to the current branch.

For example:

```text
HEAD -> refs/heads/main
```

The `main` branch then points to a commit.

Conceptually:

```text
HEAD
 |
 v
main
 |
 v
Commit A
```

Inspect HEAD:

```bash
cat .git/HEAD
```

Example:

```text
ref: refs/heads/main
```

---

## Q17. What is a Detached HEAD State?

**Answer:**

Detached HEAD means HEAD points directly to a commit rather than following a branch reference.

Example:

```bash
git checkout a123456
```

Or:

```bash
git switch --detach a123456
```

Now:

```text
HEAD
 |
 v
Commit A
```

You are no longer working on a named branch.

You can inspect the project at that commit.

### Is Detached HEAD Dangerous?

Not necessarily.

You can inspect files, run tests, and even create commits.

However, if you create commits and then move away without creating a branch, those commits may eventually become unreachable and be removed by garbage collection.

To preserve work, create a branch:

```bash
git switch -c recovery-branch
```

---

## Q18. What is a Symbolic Reference?

**Answer:**

A symbolic reference is a reference that points to another reference rather than directly to a Git object.

For example:

```text
HEAD -> refs/heads/main
```

HEAD is a symbolic reference in a normal branch checkout.

Inspect:

```bash
git symbolic-ref HEAD
```

Possible output:

```text
refs/heads/main
```

A detached HEAD is different because HEAD directly identifies a commit.

---

## Q19. What is the difference between Branch and Tag?

**Answer:**

Both are references, but they serve different purposes.

| Branch | Tag |
|---|---|
| Represents a line of development | Marks a specific point in history |
| Usually moves as new commits are added | Conventionally treated as fixed |
| Commonly used for development | Commonly used for releases |
| Example: `feature/login` | Example: `v1.0.0` |

---

# Section 6: Advanced Git Rebase

## Q20. What is the difference between Normal Rebase and Interactive Rebase?

**Answer:**

Normal rebase moves a series of commits onto another base.

```bash
git rebase main
```

Interactive rebase allows you to edit the commits being replayed.

```bash
git rebase -i HEAD~5
```

With interactive rebase, you can:

- Reorder commits.
- Squash commits.
- Fix commit messages.
- Remove commits.
- Edit individual commits.
- Execute commands between commits.

---

## Q21. What is `git rebase --onto`?

**Answer:**

`--onto` provides precise control over the new base and the commit range to replay.

Syntax:

```bash
git rebase --onto <new-base> <upstream> <branch>
```

Example:

```bash
git rebase --onto main feature-old feature-new
```

Git replays commits reachable from `feature-new` but not from `feature-old` onto `main`.

### Practical Scenario

Suppose:

```text
main:
A ---- B ---- C

feature-old:
       \
        D ---- E

feature-new:
                    \
                     F ---- G
```

Suppose `feature-new` was created from `feature-old`, but you now want F and G directly on main without D and E.

You can use:

```bash
git rebase --onto main feature-old feature-new
```

The resulting history is conceptually:

```text
A ---- B ---- C ---- F' ---- G'
```

---

## Q22. What is `git rebase --rebase-merges`?

**Answer:**

By default, rebase generally recreates a linear sequence of commits rather than preserving merge commits in the original topology.

`--rebase-merges` attempts to recreate merge commits while rebasing.

Example:

```bash
git rebase --rebase-merges main
```

It is useful when the branch contains meaningful internal merge structure that you want to preserve.

However, the recreated merge commits have new identities.

---

## Q23. What is `git rerere`?

**Answer:**

`rerere` stands for Reuse Recorded Resolution.

It allows Git to remember how you resolved a conflict and reuse that resolution when it encounters the same conflict again.

Enable it:

```bash
git config --global rerere.enabled true
```

Inspect rerere status:

```bash
git rerere status
```

It is useful when the same conflicts repeatedly appear during rebasing or merging long-running branches.

**Example:**

You resolve a conflict between `main` and `feature/payment`.

Later, another rebase produces the same conflict.

Git may automatically reuse the previously recorded resolution.

Always review the result and run tests. Reused resolutions are not guaranteed to be correct in every new context.

---

## Q24. What is the difference between `git push --force` and `git push --force-with-lease`?

**Answer:**

Both can overwrite remote branch history.

### Force Push

```bash
git push --force origin feature/login
```

This can replace the remote branch reference without checking whether someone else has updated it since your last fetch.

### Force With Lease

```bash
git push --force-with-lease origin feature/login
```

This normally checks that the remote branch is still at the expected commit before replacing it.

| Force | Force With Lease |
|---|---|
| Can overwrite remote updates without checking the expected old value | Checks the expected remote value |
| Higher risk of overwriting others' work | Safer for coordinated history rewrites |
| Avoid on shared branches | Still requires care and coordination |

**Interview Tip:** `--force-with-lease` is safer, but it is not a substitute for team coordination or branch protection.

---

# Section 7: Advanced Git Merge

## Q25. What is the difference between `-s ours` and `-X ours`?

**Answer:**

This is a common advanced Git interview question.

### `-s ours`

Selects the `ours` merge strategy.

```bash
git merge -s ours feature
```

It creates a merge commit whose tree matches the current branch's tree.

It effectively ignores the incoming branch's file changes while recording its history as merged.

### `-X ours`

Uses the selected merge strategy but prefers the current branch's side for conflicting hunks.

```bash
git merge -X ours feature
```

It still incorporates non-conflicting changes from the incoming branch.

### Comparison

| `-s ours` | `-X ours` |
|---|---|
| Entire merge tree comes from current branch | Only conflicting hunks prefer current branch |
| Incoming file changes are ignored | Non-conflicting incoming changes are retained |
| Selects a merge strategy | Supplies a strategy option |

---

## Q26. What is Git's `ort` Merge Strategy?

**Answer:**

`ort` is the default strategy for ordinary two-branch merges in modern Git.

It handles:

- Three-way merges.
- Rename detection.
- File modifications.
- Conflict detection.
- Directory/file conflicts.

Example:

```bash
git merge feature
```

Git normally uses `ort` for this type of merge.

---

## Q27. What is a Three-Way Merge?

**Answer:**

A three-way merge uses three versions of the project:

1. Common ancestor.
2. Current branch version.
3. Incoming branch version.

Example:

```text
         Common Ancestor
                |
          -------------
          |           |
       main        feature
```

Git compares both branch versions against their common ancestor.

It uses these comparisons to determine how to combine the changes.

If both branches modify the same area incompatibly, Git may report a conflict.

---

## Q28. What are Conflict Stages in Git's Index?

**Answer:**

During a merge conflict, Git can store multiple versions of a conflicting file in its Index.

These are known as stages:

| Stage | Meaning |
|---|---|
| 1 | Common ancestor (base) |
| 2 | Current branch version (ours) |
| 3 | Incoming branch version (theirs) |

Inspect unmerged entries:

```bash
git ls-files -u
```

Inspect a specific version:

```bash
git show :1:app.js
```

```bash
git show :2:app.js
```

```bash
git show :3:app.js
```

This is useful when you need to inspect conflicting versions without relying only on conflict markers.

---

# Section 8: Git Repository Optimization

## Q29. How do you optimize a large Git repository?

**Answer:**

Large repositories can become slow because of:

- Large binary files.
- Excessive history.
- Too many loose objects.
- Large packfiles.
- Inefficient checkout operations.
- Large working trees.

Useful optimization techniques include:

### 1. Garbage Collection

```bash
git gc
```

### 2. Inspect Repository Size

```bash
git count-objects -vH
```

### 3. Use Git LFS

```bash
git lfs track "*.mp4"
```

### 4. Use Shallow Clones

```bash
git clone --depth 1 REPOSITORY_URL
```

A shallow clone limits the amount of commit history fetched.

### 5. Use Partial Clone

```bash
git clone --filter=blob:none REPOSITORY_URL
```

### 6. Use Sparse Checkout

```bash
git sparse-checkout init --cone
```

Then:

```bash
git sparse-checkout set src/api
```

### 7. Avoid Committing Unnecessary Files

Use `.gitignore` to exclude:

```gitignore
node_modules/
.next/
dist/
build/
.env
```

**Best Practice:** Do not rewrite or delete repository history just to reduce its size without first understanding the impact on every developer and automation system using that history.

---

## Q30. What is a Shallow Clone?

**Answer:**

A shallow clone downloads limited commit history instead of the complete repository history.

Example:

```bash
git clone --depth 1 REPOSITORY_URL
```

This downloads the latest history depth of one commit for the selected branch.

### Advantages

- Faster initial clone.
- Less data transferred.
- Reduced storage requirements.

### Disadvantages

- Limited historical information.
- Some history-based operations may require more commits.
- Some workflows involving merge bases or tags may require additional fetching.

Fetch more history:

```bash
git fetch --deepen=50
```

Fetch complete history:

```bash
git fetch --unshallow
```

---

# Section 9: Partial Clone and Sparse Checkout

## Q31. What is Partial Clone?

**Answer:**

Partial Clone allows Git to clone a repository while omitting certain objects initially.

Those objects can be fetched later when needed.

Example:

```bash
git clone --filter=blob:none REPOSITORY_URL
```

This initially omits file-content Blob objects where possible.

Git can fetch missing Blobs when they are needed.

### Common Filters

| Filter | Meaning |
|---|---|
| `blob:none` | Omit file-content Blobs initially |
| `blob:limit=<size>` | Omit Blobs larger than a specified size |
| `tree:0` | Omit Trees initially, using a more aggressive filtering approach |
| `blob:limit=1m` | Omit Blobs larger than approximately 1 MiB |

Partial Clone is useful for large repositories where downloading every object immediately would be expensive.

---

## Q32. What is Sparse Checkout?

**Answer:**

Sparse Checkout allows you to check out only selected parts of a repository into the working directory.

Example:

```bash
git sparse-checkout init --cone
```

Select directories:

```bash
git sparse-checkout set src/api
```

Now Git limits the working tree to the selected paths and required repository files.

### Practical Example

Suppose your monorepo contains:

```text
company-project/
│
├── frontend/
├── backend/
├── mobile/
├── admin/
├── documentation/
└── infrastructure/
```

You are working only on the backend.

You can use:

```bash
git sparse-checkout set backend
```

This avoids checking out all project directories.

---

## Q33. What is the difference between Partial Clone and Sparse Checkout?

**Answer:**

They solve different problems.

| Partial Clone | Sparse Checkout |
|---|---|
| Controls which Git objects are downloaded | Controls which paths appear in the working tree |
| Can reduce network transfer | Can reduce working-tree size |
| Uses filters | Uses selected directory/file patterns |
| Can defer downloading file content | Can limit checked-out files |
| Example: `--filter=blob:none` | Example: `git sparse-checkout set backend` |

They can also be used together.

---

# Section 10: Git Submodules vs Subtrees

## Q34. What is the difference between Git Submodules and Git Subtrees?

**Answer:**

Both allow you to include another Git repository inside your project.

However, their implementation and workflows are different.

### Git Submodule

A Submodule references another repository at a specific commit.

Example:

```bash
git submodule add REPOSITORY_URL packages/auth
```

The parent repository records the submodule's commit reference.

Clone with submodules:

```bash
git clone --recurse-submodules REPOSITORY_URL
```

### Git Subtree

A Subtree integrates another repository's files into a subdirectory of the parent repository.

Example:

```bash
git subtree add --prefix=packages/auth REPOSITORY_URL main --squash
```

### Comparison

| Submodule | Subtree |
|---|---|
| References another repository's commit | Integrates files into parent repository |
| Separate repository checkout | Files become part of parent working tree |
| Requires submodule initialization/update | No submodule initialization required |
| Parent stores a gitlink | Parent tracks integrated files |
| Useful for independently managed dependencies | Useful for simpler repository integration |

---

# Section 11: Git Security

## Q35. What are the major Git security risks?

**Answer:**

Common Git security risks include:

1. Accidentally committing API keys.
2. Committing database passwords.
3. Exposing private configuration files.
4. Using compromised dependencies.
5. Accepting malicious code changes.
6. Allowing unauthorized repository access.
7. Exposing sensitive information in Git history.

### Example

Suppose you accidentally commit:

```javascript
const API_KEY = "sk-example-secret";
```

Even if you later delete the line, the secret may remain in earlier Git commits.

Deleting the file from the latest commit does not remove the secret from historical commits.

### Prevention

Use environment variables:

```javascript
const API_KEY = process.env.API_KEY;
```

Add secrets to `.gitignore`:

```gitignore
.env
.env.local
```

Use secret scanning and push protection where available.

Rotate exposed credentials immediately.

---

## Q36. What is Git History Rewriting?

**Answer:**

History rewriting changes existing commit history.

Common commands include:

```bash
git commit --amend
```

```bash
git rebase -i HEAD~5
```

```bash
git reset --hard HEAD~1
```

These operations can produce a different commit graph or move references.

### Why Is History Rewriting Risky?

Because commit hashes depend on commit content and metadata, rewriting commits produces new commit identities.

If other developers already have the old history, their local branches may diverge from the rewritten branch.

### When Should You Rewrite History?

- Cleaning up private feature branches.
- Removing accidentally committed sensitive files.
- Correcting local commit messages.
- Squashing commits before a pull request.

For shared branches, coordinate with everyone affected.

---

## Q37. How do you remove a secret from Git history?

**Answer:**

First, rotate or revoke the exposed credential.

Then remove it from the repository's history using a history-rewriting tool such as `git filter-repo`.

Example:

```bash
git filter-repo --path .env --invert-paths
```

This removes the specified path from rewritten history.

However, removing one file does not automatically remove every possible occurrence of a secret.

You may need to replace specific text across history instead.

After rewriting:

- Coordinate with all contributors.
- Push rewritten references using an agreed procedure.
- Check branches and tags.
- Check forks and other clones.
- Revoke exposed credentials.
- Verify that CI/CD logs and artifacts do not still expose the secret.

**Important:** Git history cleanup is not a substitute for credential rotation.

---

## Q38. What is Signed Commit Verification?

**Answer:**

Git supports signing commits and tags using cryptographic keys.

Signing provides a way to verify that a commit or tag was signed using a particular key.

For example, Git can use GPG or SSH-based signing.

Configure GPG signing:

```bash
git config --global commit.gpgsign true
```

Create a signed commit:

```bash
git commit -S -m "Add authentication"
```

Verify a commit:

```bash
git verify-commit HEAD
```

Create a signed annotated tag:

```bash
git tag -s v1.0.0 -m "Release 1.0.0"
```

Verify the tag:

```bash
git tag -v v1.0.0
```

**Important:** A valid signature verifies the signature against a key. It does not automatically prove that the code is safe or that the signer is trustworthy.

---

# Section 12: Repository Corruption and Recovery

## Q39. How do you detect Git Repository Corruption?

**Answer:**

Git provides a repository integrity-checking command:

```bash
git fsck
```

For more detailed checking:

```bash
git fsck --full
```

It checks object connectivity and validity.

Possible issues include:

- Missing objects.
- Corrupt objects.
- Dangling objects.
- Unreachable objects.

### What are Dangling Objects?

Dangling objects are objects that are not referenced by another object in the expected way.

They are not necessarily corrupted.

For example, after resetting a branch, a previous commit may become unreachable from the current branch but still exist in the object database.

---

## Q40. How do you recover an unreachable commit?

**Answer:**

First, inspect:

```bash
git fsck --full --no-reflogs --unreachable
```

Look for unreachable commit objects.

Inspect a candidate:

```bash
git show <commit-hash>
```

Create a recovery branch:

```bash
git branch recovery <commit-hash>
```

This works if the object still exists and is valid.

---

## Q41. What should you do if your `.git` directory is corrupted?

**Answer:**

Do not immediately delete the `.git` directory.

Follow a recovery process:

1. Stop making changes to the repository.
2. Create a copy of the repository directory.
3. Inspect Git errors.
4. Run integrity checks if possible.
5. Check whether a remote repository contains the missing history.
6. Inspect reflogs and unreachable objects if the object database is accessible.
7. Restore from a valid backup if necessary.

If your remote repository contains the complete required history, you can clone it again:

```bash
git clone REPOSITORY_URL
```

Then copy any uncommitted files from your backup into the new working tree.

**Important:** A Git remote is not necessarily a complete backup of your local repository. Unpushed commits, local branches, stashes, and untracked files may exist only on your machine.

---

# Section 13: Advanced Git Debugging

## Q42. How do you find which commit modified a particular line?

**Answer:**

Use:

```bash
git blame app.js
```

This displays line-level commit information.

For more context:

```bash
git blame -L 10,30 app.js
```

This inspects lines 10 through 30.

To inspect the corresponding commit:

```bash
git show <commit-hash>
```

---

## Q43. How do you compare two branches?

**Answer:**

Compare their file differences:

```bash
git diff main feature/login
```

Compare commit histories:

```bash
git log main..feature/login
```

Show commits reachable from either side but not both:

```bash
git log --left-right main...feature/login
```

Compare the common ancestor with one branch:

```bash
git diff main...feature/login
```

**Important distinction:**

- `A..B` in `git log` shows commits reachable from B but not A.
- `A...B` in `git log` shows commits reachable from either side but not both.
- `A...B` in `git diff` compares the merge base of A and B against B.

---

## Q44. How do you identify large files in Git history?

**Answer:**

Git does not provide one simple built-in command that gives a complete historical large-file report.

You can inspect object statistics:

```bash
git count-objects -vH
```

You can inspect pack contents:

```bash
git verify-pack -v .git/objects/pack/*.idx
```

You can also use tools such as `git filter-repo` or dedicated repository-analysis utilities to identify large historical objects.

The key point is that deleting a large file from the latest commit does not remove its historical copies.

---

## Q45. What is the difference between Git Diff and Git Show?

**Answer:**

`git diff` compares file content between working states, commits, or branches.

Examples:

```bash
git diff
```

```bash
git diff main feature
```

`git show` displays information about a specific Git object, commonly a commit.

Example:

```bash
git show HEAD
```

It generally displays the commit metadata and the changes introduced by that commit.

---

# Section 14: Production Git Scenarios

These are particularly important for experienced full-stack developers and DevOps engineers.

## Q46. Your production deployment used the wrong commit. How will you identify the deployed version?

**Answer:**

A professional deployment process should record the exact Git commit hash used for each deployment.

Inspect the commit:

```bash
git rev-parse HEAD
```

Create a release tag:

```bash
git tag -a v1.2.0 -m "Production release 1.2.0"
```

In CI/CD, record the commit SHA as deployment metadata.

For GitHub Actions, for example, the workflow can use:

```yaml
- name: Show deployed commit
  run: echo "Deploying commit $GITHUB_SHA"
```

This helps identify exactly which source revision was deployed.

---

## Q47. A developer accidentally force-pushed over another developer's commits. What will you do?

**Answer:**

First, stop additional pushes to the affected branch.

Then:

1. Inspect the current remote branch.
2. Ask affected developers to preserve their local commits.
3. Inspect available local reflogs.
4. Identify the overwritten commit history.
5. Create recovery references for the missing commits.
6. Coordinate a recovery push.

Possible recovery command:

```bash
git branch recovery <missing-commit-hash>
```

Then, after agreement:

```bash
git push origin recovery
```

Once the correct branch history is reconstructed, update the shared branch using an agreed procedure.

**Best Practice:** Protect important branches against force pushes and require pull requests for integration.

---

## Q48. Your repository has become extremely large. What will you do?

**Answer:**

I would investigate before rewriting history.

Step 1: Inspect repository storage.

```bash
git count-objects -vH
```

Step 2: Identify large files and historical objects.

Step 3: Check whether large binaries should be managed using Git LFS.

Step 4: Use partial clone or sparse checkout if the problem is excessive download or checkout size.

Step 5: Run repository maintenance where appropriate.

```bash
git maintenance run
```

Step 6: If historical cleanup is necessary, plan a coordinated history rewrite.

History rewriting can affect every contributor and automation process using the repository.

---

## Q49. You need to release a hotfix while development is continuing. What is your Git workflow?

**Answer:**

A common approach is to create a hotfix branch from the production release branch.

```bash
git switch release/1.0
```

Create the hotfix branch:

```bash
git switch -c hotfix/payment-error
```

Fix the issue.

Commit:

```bash
git add .
git commit -m "fix: resolve payment error"
```

Push:

```bash
git push -u origin hotfix/payment-error
```

Open a pull request or merge request.

After approval and testing, merge into the release branch.

If the same fix is needed on the main development branch, integrate it there as well, using a merge or cherry-pick according to the team's workflow.

---

## Q50. How would you manage Git in a large development team?

**Answer:**

I would establish a consistent repository workflow.

### Branching Strategy

For example:

```text
main
develop
feature/*
release/*
hotfix/*
```

### Code Review

Require pull requests or merge requests for important branches.

### Commit Standards

Use Conventional Commits:

```text
feat: add expense export
fix: resolve login issue
docs: update installation guide
refactor: simplify authentication service
```

### Branch Protection

Configure:

- Required reviews.
- Required status checks.
- Restricted direct pushes.
- Restrictions on force pushes.
- Appropriate merge policies.

### CI/CD

Automate:

- Linting.
- Unit tests.
- Integration tests.
- Build checks.
- Security scans.
- Deployment.

### Security

Use:

- Least-privilege access.
- Secret scanning.
- Signed commits where appropriate.
- Dependency scanning.
- Credential rotation.

### Maintenance

Periodically review:

- Stale branches.
- Repository size.
- Dependencies.
- Access permissions.
- CI/CD configurations.

---

# Section 15: Advanced Interview Questions – Quick Answers

| No. | Question | Short Answer |
|---|---|---|
| 51 | What is a Git Blob? | Stores file content. |
| 52 | What is a Git Tree? | Represents directory structure. |
| 53 | What is a Commit Object? | References a project snapshot and commit metadata. |
| 54 | What is a Tag Object? | Stores annotated tag information. |
| 55 | What is a Packfile? | Stores multiple Git objects efficiently. |
| 56 | What is Delta Compression? | Stores differences between related objects to save space. |
| 57 | What is Content-Addressable Storage? | Objects are identified by hashes derived from their content. |
| 58 | What is Git Plumbing? | Low-level Git commands. |
| 59 | What is Git Porcelain? | High-level Git commands. |
| 60 | What is HEAD? | Identifies the current checkout. |
| 61 | What is a Detached HEAD? | HEAD points directly to a commit instead of a branch. |
| 62 | What is a Symbolic Reference? | A reference pointing to another reference. |
| 63 | What is Git Rerere? | Reuses recorded conflict resolutions. |
| 64 | What is Partial Clone? | Downloads selected objects and fetches omitted objects when needed. |
| 65 | What is Sparse Checkout? | Limits which repository paths are checked out. |
| 66 | What is a Shallow Clone? | A clone with limited commit history. |
| 67 | What is Git LFS? | Manages large files outside ordinary Git object storage. |
| 68 | What is Git GC? | Optimizes Git object storage. |
| 69 | What is Git FSCK? | Checks repository object integrity and connectivity. |
| 70 | What is Git Filter-Repo? | A tool for rewriting repository history. |

---

# Section 16: Important Advanced Commands Revision

These commands should be familiar to an advanced Git user.

| Command | Purpose |
|---|---|
| `git cat-file -p HEAD` | Inspect a Git object |
| `git hash-object app.js` | Calculate an object's hash |
| `git rev-parse HEAD` | Resolve a revision |
| `git write-tree` | Create a Tree object from the Index |
| `git commit-tree` | Create a Commit object |
| `git update-ref` | Update a Git reference |
| `git symbolic-ref HEAD` | Inspect a symbolic reference |
| `git ls-tree HEAD` | Inspect a Tree object |
| `git ls-files -u` | Inspect unmerged Index entries |
| `git count-objects -vH` | Inspect object storage statistics |
| `git verify-pack -v` | Inspect packfile contents |
| `git gc` | Optimize object storage |
| `git fsck --full` | Check repository integrity |
| `git maintenance run` | Run repository maintenance |
| `git rebase --onto` | Replay a selected commit range onto a new base |
| `git rebase --rebase-merges` | Recreate merge structure during rebase |
| `git config rerere.enabled true` | Enable recorded conflict resolution |
| `git clone --depth 1` | Create a shallow clone |
| `git clone --filter=blob:none` | Create a partial clone |
| `git sparse-checkout set backend` | Check out selected paths |

---

# Section 17: Advanced Knowledge Assessment

Try answering these questions independently.

### Part A: Internal Architecture

1. Explain Git's internal architecture.
2. What is stored inside `.git`?
3. What are the four Git object types?
4. What is Content-Addressable Storage?
5. How does Git generate object IDs?
6. What is the difference between Blob and Tree?
7. What information does a Commit object contain?
8. What is an annotated Tag object?

### Part B: Plumbing and Storage

9. What is the difference between Plumbing and Porcelain commands?
10. What does `git cat-file` do?
11. What is `git rev-parse`?
12. What does `git write-tree` do?
13. What does `git commit-tree` do?
14. What are Packfiles?
15. What is Delta Compression?
16. What is the difference between Loose and Packed Objects?

### Part C: References and History

17. What is a Git Reference?
18. What is HEAD?
19. What is a Detached HEAD?
20. What is a Symbolic Reference?
21. What is the difference between a Branch and a Tag?
22. What is Interactive Rebase?
23. What is `git rebase --onto`?
24. What is `git rerere`?
25. Why is `--force-with-lease` safer than `--force`?

### Part D: Performance and Security

26. What is a Shallow Clone?
27. What is Partial Clone?
28. What is Sparse Checkout?
29. What is the difference between Partial Clone and Sparse Checkout?
30. How do you optimize a large repository?
31. What are the major Git security risks?
32. How do you remove a secret from Git history?
33. What are signed commits?
34. What is Git FSCK?
35. What are unreachable objects?

### Part E: Production Scenarios

36. How do you recover a commit after a force push?
37. How do you identify the exact commit deployed to production?
38. How do you identify large files in Git history?
39. How do you fix a corrupted repository?
40. How would you establish a professional Git workflow for a large team?

---

# Phase 89: Final Revision

The most important advanced concepts from this phase:

| Concept | Remember |
|---|---|
| Git Architecture | Working Tree, Index, Object Database, References |
| Blob | File content |
| Tree | Directory structure |
| Commit | Snapshot reference and metadata |
| Tag | Named reference or annotated tag object |
| Plumbing | Low-level Git commands |
| Porcelain | High-level Git commands |
| Packfile | Efficient object storage |
| Delta Compression | Stores object differences |
| HEAD | Current checkout reference |
| Detached HEAD | HEAD directly references a commit |
| Rerere | Reuses conflict resolutions |
| Partial Clone | Defers downloading selected objects |
| Sparse Checkout | Limits checked-out paths |
| Shallow Clone | Limits downloaded history |
| Git FSCK | Checks object integrity |
| Git Filter-Repo | Rewrites repository history |

---

# Phase 89 Completed

You have now covered advanced Git concepts relevant to senior-level interviews and professional repository management.

**Next: Phase 90 – GitHub and GitLab Interview Questions**

We will cover:

1. GitHub Architecture and Repository Management.
2. GitHub Pull Requests and Branch Protection.
3. GitHub Actions and Advanced CI/CD.
4. GitHub Apps, API, Webhooks, and Authentication.
5. GitHub Security and Dependabot.
6. GitLab Architecture and Projects.
7. GitLab Merge Requests and Branch Protection.
8. GitLab CI/CD and Runners.
9. GitLab DevSecOps.
10. GitHub vs GitLab Advanced Interview Questions.
11. Real-World Collaboration Scenarios.
12. Senior-Level GitHub and GitLab Interview Questions.