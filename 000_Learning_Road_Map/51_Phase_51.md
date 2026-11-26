# Phase 51: Git Internal Architecture – Complete Learning Guide

In Phase 50, we learned GitLab Self-Managed, including GitLab architecture, Omnibus, PostgreSQL, Redis, Gitaly, Runner installation, backups, restoration, upgrades, and administration.

Now we are moving deeper into Git itself.

Until now, we have mostly used Git commands such as:

```bash
git add .
git commit -m "Initial commit"
git push origin main
git merge feature/login
git reset --hard HEAD~1
```

But have you ever wondered:

- How does Git actually store files?
- Does Git save a complete copy of the project after every commit?
- What happens internally when you execute `git add`?
- What happens internally when you execute `git commit`?
- How does Git identify objects?
- What is stored inside the `.git` directory?
- What are Blob, Tree, Commit, and Tag objects?
- What is a Packfile?
- How does Git know which commit is currently checked out?

These are the questions we will answer in this phase.

Understanding Git internals will make you much better at debugging, repository management, and advanced Git operations.

---

# Topics Covered

1. Understanding Git Internal Architecture.
2. Git's Object Database.
3. Understanding Git Objects.
4. Blob Objects.
5. Tree Objects.
6. Commit Objects.
7. Tag Objects.
8. SHA-1 and SHA-256 Object IDs.
9. Git Object Storage.
10. Understanding `.git/objects`.
11. Loose Objects.
12. Packfiles.
13. Git Index Internals.
14. Git References.
15. HEAD Internals.
16. How Git Stores File Changes.
17. How Git Creates Commits Internally.
18. How Git Resolves Object References.
19. Git Plumbing vs Porcelain Commands.
20. Inspecting Git Objects.
21. Practical Git Internals Exercises.
22. Interview Questions.

---

# 1. Understanding Git Internal Architecture

Git is a distributed version control system that stores project history using objects and references.

Unlike traditional systems that simply store a sequence of file differences, Git primarily uses a snapshot-based model.

### What Does Snapshot-Based Mean?

Suppose your project contains:

```text
expense-tracker/
│
├── app.js
├── package.json
└── database.js
```

You create your first commit:

```bash
git add .
git commit -m "Initial commit"
```

Then you modify `app.js` and create another commit:

```bash
git add .
git commit -m "Add authentication"
```

Git records the new project state.

Conceptually:

```text
Commit 1
   |
   +-- app.js
   +-- package.json
   +-- database.js

Commit 2
   |
   +-- app.js (updated)
   +-- package.json
   +-- database.js
```

But Git does not necessarily store two complete physical copies of every file.

If a file has not changed, Git can reuse its existing object.

This makes Git storage efficient.

### Git Internal Architecture

Git internally uses several important components:

```text
                  Git
                   |
       +-----------+-----------+
       |           |           |
       v           v           v
   Working      Index       Object
  Directory                 Database
                               |
                  +------------+------------+
                  |            |            |
                  v            v            v
                 Blob         Tree        Commit
                              Object       Object
```

Git also uses references to identify important commits.

For example:

```text
HEAD
main
development
feature/login
```

### Important Concept

Git internally stores objects and references.

The commands we normally use interact with these internal components.

---

# 2. Understanding Git's Object Database

The Git Object Database is the storage system where Git stores its fundamental objects.

It is located inside:

```text
.git/objects/
```

### What Is a Git Object?

A Git object is a data structure stored in the Git object database.

Git primarily uses four object types:

1. Blob
2. Tree
3. Commit
4. Tag

Let's understand them.

| Object | Purpose |
|---|---|
| Blob | Stores file content |
| Tree | Stores directory structure and references to files/subdirectories |
| Commit | Stores a snapshot reference and commit metadata |
| Tag | Stores annotated tag information |

### Example Project

Suppose your application looks like this:

```text
expense-tracker/
│
├── app.js
├── package.json
│
└── config/
    └── database.js
```

Git can represent this structure using:

```text
Commit Object
     |
     v
  Root Tree
     |
     +----------+-----------+
     |          |           |
     v          v           v
   app.js   package.json  config/
                            |
                            v
                         Tree Object
                            |
                            v
                       database.js
```

Notice that:

- File content is stored in Blob objects.
- Directory structures are represented by Tree objects.
- Commits reference Tree objects.
- Annotated tags can reference other Git objects.

### Where Are These Objects Stored?

Inside:

```text
.git/objects/
```

You can inspect this directory using:

```bash
ls .git/objects
```

You will see directories with hexadecimal names and possibly an `info` and `pack` directory.

We will explore this later.

---

# 3. Understanding Git Blob Objects

Blob stands for Binary Large Object.

A Blob object stores the content of a file.

It does not store the filename or directory path.

This is extremely important.

### Example

Suppose you have:

`app.js`

```javascript
console.log("Hello Git");
```

And:

`test.js`

```javascript
console.log("Hello Git");
```

Both files contain identical content.

Git can store their content using the same Blob object.

Why?

Because a Blob identifies file content, not its filename.

### Blob Object Structure

Conceptually, Git creates an object containing:

```text
blob <content-size>\0<file-content>
```

For example:

```text
blob 24\0console.log("Hello Git");
```

This is the logical data used to calculate the object's hash.

The actual stored object is compressed.

### Important Properties of Blob Objects

1. Store file content.
2. Do not store filenames.
3. Do not store directory paths.
4. Identical content can reuse the same Blob.
5. Different content normally produces a different Blob ID.

### Practical Example

Create a Git repository:

```bash
mkdir git-internals
cd git-internals
git init
```

Create a file:

```bash
echo "Hello Git Internals" > app.txt
```

Calculate the Blob ID:

```bash
git hash-object app.txt
```

Example output:

```text
a-placeholder-object-hash
```

The actual output will be a hexadecimal object ID.

### What Does `git hash-object` Do?

By default, it calculates the Git object ID for the file content.

However, it does not save the object into the Git object database unless you use `-w`.

Try:

```bash
git hash-object -w app.txt
```

The `-w` option tells Git to write the object into its object database.

Now inspect:

```bash
git cat-file -t OBJECT_ID
```

Expected output:

```text
blob
```

Here, replace `OBJECT_ID` with the actual hash returned by Git.

To inspect the content:

```bash
git cat-file -p OBJECT_ID
```

Expected output:

```text
Hello Git Internals
```

### Understanding the Commands

| Command | Purpose |
|---|---|
| `git hash-object file` | Calculate object ID |
| `git hash-object -w file` | Calculate and store object |
| `git cat-file -t HASH` | Display object type |
| `git cat-file -p HASH` | Display object content |
| `git cat-file -s HASH` | Display object size |

### Important

A Blob object is not a complete file record.

It only represents the file's content.

The filename and location are represented through Tree objects.

---

# 4. Understanding Git Tree Objects

A Tree object represents a directory structure.

It contains entries that identify:

- File names.
- File modes.
- Object types.
- Object IDs.

A Tree object references Blob objects and other Tree objects.

### Example Project

```text
expense-tracker/
│
├── app.js
├── package.json
│
└── config/
    └── database.js
```

Git can represent this structure as:

```text
             Root Tree
                 |
        +--------+--------+
        |        |        |
        v        v        v
      app.js  package.json config/
        |        |          |
        v        v          v
      Blob     Blob      Subtree
                             |
                             v
                       database.js
                             |
                             v
                           Blob
```

### What Does a Tree Object Store?

A Tree object contains directory entries.

Conceptually, an entry contains:

```text
<mode> <filename>\0<binary-object-id>
```

For example:

```text
100644 app.js
100644 package.json
040000 config
```

These modes describe the type and permissions of the entry.

Common Git tree entry modes include:

| Mode | Meaning |
|---|---|
| `100644` | Regular non-executable file |
| `100755` | Executable file |
| `120000` | Symbolic link |
| `040000` | Directory/tree |
| `160000` | Git submodule reference (gitlink) |

### Important

Tree objects do not store the actual contents of files.

They store references to the objects that represent those contents.

### Inspect a Tree Object

First create a file:

```bash
echo "Hello" > app.txt
```

Then:

```bash
git add app.txt
```

Now inspect the index:

```bash
git ls-files --stage
```

You will see information similar to:

```text
100644 OBJECT_ID 0 app.txt
```

The object ID identifies the staged Blob.

To create a Tree object from the current index:

```bash
git write-tree
```

Example output:

```text
TREE_OBJECT_ID
```

Inspect it:

```bash
git cat-file -t TREE_OBJECT_ID
```

Expected output:

```text
tree
```

Display its contents:

```bash
git cat-file -p TREE_OBJECT_ID
```

Example output:

```text
100644 blob OBJECT_ID app.txt
```

### Important

`git write-tree` creates a Tree object from the current index.

It does not create a Commit.

---

# 5. Understanding Git Commit Objects

A Commit object represents a committed project snapshot.

It connects a Tree object with metadata about the commit.

### What Does a Commit Object Contain?

A Commit object typically contains:

1. Tree reference.
2. Parent commit reference or references.
3. Author information.
4. Committer information.
5. Timestamp information.
6. Commit message.

### Example Commit Object

Conceptually:

```text
tree TREE_OBJECT_ID

parent PARENT_COMMIT_ID

author Developer <developer@example.com> 1234567890 +0530

committer Developer <developer@example.com> 1234567890 +0530

Add authentication
```

The exact values depend on the repository.

### Understanding Each Field

**Tree**

Identifies the project snapshot represented by the commit.

**Parent**

Identifies the previous commit or commits.

A normal commit usually has one parent.

A root commit has no parent.

A merge commit usually has two or more parents.

**Author**

Identifies the person credited with originally creating the change.

**Committer**

Identifies the person who created the commit object.

These may differ, for example, when commits are applied using cherry-pick or rebase.

**Commit Message**

Describes the purpose of the commit.

### Commit History

Suppose you create three commits:

```text
Commit A
   |
   v
Commit B
   |
   v
Commit C
```

Internally, the relationship is:

```text
Commit C
   |
   +---- Tree C
   |
   +---- Parent: Commit B

Commit B
   |
   +---- Tree B
   |
   +---- Parent: Commit A

Commit A
   |
   +---- Tree A
   |
   +---- No Parent
```

This is how Git represents commit history.

### Inspect a Commit Object

Create a commit:

```bash
git add .
git commit -m "Initial commit"
```

Get its hash:

```bash
git log -1 --format=%H
```

Store the hash in your terminal or replace it manually in the next command.

Inspect the object type:

```bash
git cat-file -t COMMIT_HASH
```

Expected output:

```text
commit
```

Display the object:

```bash
git cat-file -p COMMIT_HASH
```

You should see:

```text
tree ...
author ...
committer ...

Initial commit
```

### Important

A Commit object does not directly contain every file's content.

It references a Tree object, which references Blob and other Tree objects.

---

# 6. Understanding Git Tag Objects

Git supports two main types of tags:

1. Lightweight tags.
2. Annotated tags.

We discussed these in Phase 34, but now we will examine their internal representation.

### Lightweight Tag

A lightweight tag is essentially a reference to an existing Git object, usually a Commit.

Example:

```bash
git tag v1.0.0
```

It does not create a separate annotated Tag object.

### Annotated Tag

An annotated tag creates a Tag object.

Example:

```bash
git tag -a v1.0.0 -m "First release"
```

### What Does an Annotated Tag Object Contain?

It generally contains:

- Object ID of the tagged object.
- Object type.
- Tag name.
- Tagger information.
- Tag message.
- Optional signature.

Example conceptual structure:

```text
object COMMIT_OBJECT_ID

type commit

tag v1.0.0

tagger Developer <developer@example.com> 1234567890 +0530

First release
```

### Inspect Tag Object

Get the tag object hash:

```bash
git rev-parse v1.0.0
```

Inspect its type:

```bash
git cat-file -t v1.0.0
```

Expected output for an annotated tag:

```text
tag
```

Inspect its contents:

```bash
git cat-file -p v1.0.0
```

### Lightweight vs Annotated Tags

| Lightweight Tag | Annotated Tag |
|---|---|
| Reference to an object | Creates a Tag object |
| No separate tag metadata object | Stores tag metadata |
| No tagger message in a Tag object | Includes tagger and message |
| Suitable for simple local labels | Suitable for releases |

---

# 7. Understanding SHA-1 and SHA-256 Object IDs

Git uses cryptographic hash functions to identify objects.

Traditionally, Git repositories use SHA-1.

Git also supports SHA-256 repository formats.

### What Is a Hash?

A hash function takes input data and produces a fixed-length output.

Example:

```text
Input:
Hello World

Hash Function:
SHA-1

Output:
A fixed-length hexadecimal hash
```

### SHA-1

SHA-1 produces a 160-bit hash.

That is represented as:

```text
40 hexadecimal characters
```

Example format:

```text
a1b2c3d4e5f6789012345678901234567890abcd
```

This is an illustrative hash, not a real object ID.

### SHA-256

SHA-256 produces a 256-bit hash.

It is represented as:

```text
64 hexadecimal characters
```

### Why Does Git Use Hashes?

Git uses object IDs to:

- Identify objects.
- Detect content changes.
- Reference objects.
- Maintain repository integrity.
- Connect commit history.

### Important Concept: Object Hashing

Git does not simply hash the raw file content.

For a Blob, Git hashes a structured representation:

```text
blob <size>\0<content>
```

For example:

```text
blob 5\0hello
```

The object ID is calculated from this complete object representation.

Different object types have different headers.

### Hash Properties

A cryptographic hash function should provide:

- Deterministic output.
- Fixed-length output.
- Resistance to finding two inputs with the same hash.
- Resistance to recovering input from the hash.

SHA-1 has known collision weaknesses, so it should not be treated as collision-resistant for security-sensitive purposes.

Git's SHA-256 repository format provides an alternative.

### Check Repository Object Format

Run:

```bash
git rev-parse --show-object-format
```

A typical result is:

```text
sha1
```

Or, for a SHA-256 repository:

```text
sha256
```

### Important

Do not assume every Git repository uses 40-character SHA-1 object IDs.

The object format depends on the repository.

---

# 8. Understanding Git Object Storage

Git stores objects inside:

```text
.git/objects/
```

Let's understand how object storage works.

### Example

Suppose an object ID is:

```text
a1b2c3d4e5f6789012345678901234567890abcd
```

Git may store a loose object at:

```text
.git/objects/a1/b2c3d4e5f6789012345678901234567890abcd
```

The first two hexadecimal characters form the directory name.

The remaining characters form the filename.

### Object Storage Structure

```text
.git/
   |
   +-- objects/
   |      |
   |      +-- a1/
   |      |    |
   |      |    +-- b2c3d4e5f678...
   |      |
   |      +-- info/
   |
   +-- refs/
   |
   +-- HEAD
   |
   +-- config
   |
   +-- index
```

### Why Does Git Use This Structure?

It organizes objects based on their hash prefixes.

This makes object lookup and storage management practical.

### Important

You should not manually modify files inside `.git/objects`.

Git manages these objects itself.

---

# 9. Understanding Loose Objects

A loose object is an individual Git object stored as a separate compressed file.

When Git creates an object, it can initially store it as a loose object.

### Example

Suppose you execute:

```bash
git hash-object -w app.txt
```

Git creates a Blob object and stores it in:

```text
.git/objects/
```

The object is compressed.

### How Is a Loose Object Stored?

Conceptually:

```text
Object Content
      |
      v
Add Git Object Header
      |
      v
Calculate Object Hash
      |
      v
Compress Object
      |
      v
Store Under .git/objects/
```

### Inspect Object Storage

Run:

```bash
find .git/objects -type f
```

On Git Bash, this can list object files.

You may also inspect:

```bash
ls -R .git/objects
```

### Important

A loose object is not necessarily a permanent storage format.

Git can later pack multiple objects together to improve storage efficiency.

---

# 10. Understanding Packfiles

A Packfile is a storage format that allows Git to store multiple objects efficiently in a single file.

Instead of storing every object separately, Git can combine objects into packfiles.

### Why Does Git Need Packfiles?

Suppose your project has thousands of commits.

It may contain many Git objects.

Storing every object individually can be inefficient.

Packfiles help reduce storage and improve object transfer.

### Loose Objects vs Packfiles

| Loose Objects | Packfiles |
|---|---|
| Individual object files | Multiple objects stored together |
| Stored under `.git/objects/` | Stored under `.git/objects/pack/` |
| Compressed individually | Uses efficient packing and compression |
| Simple object storage | More efficient repository storage |
| Useful for newly written objects | Useful for compact storage |

### Packfile Structure

A typical packfile has:

```text
.git/objects/pack/
    |
    +-- pack-<hash>.pack
    |
    +-- pack-<hash>.idx
```

**`.pack` file**

Contains packed Git objects.

**`.idx` file**

Provides an index to locate objects inside the packfile.

### How Does Git Create Packfiles?

Git can create packfiles through operations such as:

- Garbage collection.
- Repacking.
- Fetching objects.
- Receiving objects from remote repositories.

### Useful Commands

Run:

```bash
git count-objects -v
```

This displays object storage statistics.

Example output may include:

```text
count: 10
size: 40
in-pack: 100
packs: 1
size-pack: 500
```

The values are illustrative.

Run:

```bash
git gc
```

Git performs garbage collection and may pack loose objects.

For more aggressive packing:

```bash
git gc --aggressive
```

Use aggressive garbage collection selectively; it can consume significantly more CPU and time.

### Important

Packfiles may use delta compression.

This means Git can store some objects as differences relative to other objects, reducing storage requirements.

Git still reconstructs the original object when needed.

---

# 11. Understanding Git Index Internals

The Git Index is also called the Staging Area.

We studied its functionality in Phase 6.

Now let's understand its internal representation.

### What Is the Git Index?

The Index is a data structure that stores information about the files staged for the next commit.

It is generally stored at:

```text
.git/index
```

### Example Workflow

Suppose you modify:

```text
app.js
```

Initially:

```text
Working Directory
       |
       v
Modified app.js
```

After:

```bash
git add app.js
```

Git updates the Index.

Conceptually:

```text
Working Directory
       |
       v
     app.js
       |
       v
    git add
       |
       v
   Git Index
       |
       v
  Staged Snapshot
```

### What Does the Index Store?

It stores information such as:

- File path.
- File mode.
- Blob object ID.
- File metadata.
- Index stage information.
- Other internal flags.

### Inspect the Index

Run:

```bash
git ls-files --stage
```

Example output:

```text
100644 OBJECT_ID 0 app.js
```

Let's understand the columns:

```text
100644 OBJECT_ID 0 app.js
```

| Value | Meaning |
|---|---|
| `100644` | File mode |
| `OBJECT_ID` | Staged Blob object ID |
| `0` | Index stage |
| `app.js` | File path |

### What Is Index Stage 0?

Stage 0 represents a normal resolved index entry.

During merge conflicts, Git may use:

| Stage | Meaning |
|---|---|
| 1 | Merge base |
| 2 | Ours |
| 3 | Theirs |
| 0 | Normal resolved entry |

We studied this in Phase 13.

### Important

The Index is not the same as the Working Directory.

The Working Directory contains your actual files.

The Index records the proposed snapshot for the next commit.

---

# 12. Understanding Git References

A Git reference, commonly called a ref, is a named pointer to a Git object.

Most branch references point to Commit objects.

### Example Branches

```text
main
development
feature/login
```

These are references.

They identify commits.

### Example

Suppose your repository has:

```text
A
|
B
|
C
```

The `main` branch may point to commit C.

Conceptually:

```text
main
  |
  v
  C
```

If you create another commit D:

```text
A
|
B
|
C
|
D
```

The branch reference moves forward:

```text
main
  |
  v
  D
```

### Where Are References Stored?

Commonly under:

```text
.git/refs/
```

For example:

```text
.git/refs/heads/main
```

This file may contain the commit hash referenced by the branch.

### Inspect References

Run:

```bash
git show-ref
```

Example:

```text
COMMIT_HASH refs/heads/main
COMMIT_HASH refs/remotes/origin/main
```

### Understanding Reference Types

| Reference | Purpose |
|---|---|
| `refs/heads/main` | Local branch |
| `refs/remotes/origin/main` | Remote-tracking branch |
| `refs/tags/v1.0.0` | Tag reference |

### Important

Not all references must be stored as individual loose files.

Git can also store references in a packed format.

You may see:

```text
.git/packed-refs
```

This file contains packed references.

---

# 13. Understanding HEAD Internals

HEAD identifies the current position in your repository.

In a normal branch checkout, HEAD is a symbolic reference to the current branch.

### Example

Suppose you are working on:

```text
main
```

HEAD conceptually points to:

```text
HEAD
 |
 v
refs/heads/main
 |
 v
Commit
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

This means HEAD points symbolically to the `main` branch.

### What Happens When You Switch Branches?

Run:

```bash
git switch development
```

Now HEAD typically contains:

```text
ref: refs/heads/development
```

### Detached HEAD

If you check out a specific commit:

```bash
git checkout COMMIT_HASH
```

HEAD may point directly to that commit instead of a branch reference.

This is called Detached HEAD.

Conceptually:

```text
HEAD
 |
 v
Commit Hash
```

### Why Is HEAD Important?

HEAD tells Git which commit or branch is currently checked out.

Commands such as:

```bash
git commit
git status
git diff HEAD
```

use HEAD as an important reference point.

### Important

HEAD does not always point to a branch.

In Detached HEAD state, it points directly to a commit.

We will explore HEAD and references in much greater detail in Phase 52.

---

# 14. How Git Stores File Changes

This is one of the most important concepts in Git internals.

Many beginners think Git stores a complete copy of the project after every commit.

That is not how Git's logical snapshot model works.

### Example

Your first commit contains:

```text
app.js
package.json
database.js
```

Commit 1:

```text
app.js        Blob A
package.json  Blob B
database.js   Blob C
```

Now you modify only `app.js`.

Commit 2:

```text
app.js        Blob D
package.json  Blob B
database.js   Blob C
```

Notice:

- `app.js` has changed.
- `package.json` has not changed.
- `database.js` has not changed.

Git can reuse Blob B and Blob C.

### Visual Representation

```text
              Commit 1
                  |
                  v
              Root Tree
                  |
        +---------+---------+
        |         |         |
        v         v         v
      Blob A    Blob B    Blob C
      app.js    package    database
                .json      .js


              Commit 2
                  |
                  v
              Root Tree
                  |
        +---------+---------+
        |         |         |
        v         v         v
      Blob D    Blob B    Blob C
      app.js    package    database
                .json      .js
```

### Why Is This Efficient?

Unchanged file content can reuse existing objects.

Git stores new objects when content changes.

Additionally, packfiles can use delta compression to reduce physical storage.

### Important

Git's snapshot model is logical.

Its physical object storage may use compression and delta representations internally.

---

# 15. How Git Creates Commits Internally

Now let's understand what happens when you execute:

```bash
git add .
git commit -m "Add authentication"
```

This is an important practical concept.

### Step 1: Modify a File

Suppose you modify:

```text
app.js
```

The Working Directory now contains the updated file.

### Step 2: Execute `git add`

```bash
git add app.js
```

Git:

1. Reads the file content.
2. Creates or identifies the corresponding Blob object.
3. Stores the object if necessary.
4. Updates the Index with the Blob ID and file information.

Conceptually:

```text
Working Directory
       |
       v
     app.js
       |
       v
    git add
       |
       v
   Create Blob
       |
       v
  Update Index
```

### Step 3: Execute `git commit`

```bash
git commit -m "Add authentication"
```

Git:

1. Reads the Index.
2. Creates a Tree object representing the staged directory structure.
3. Creates a Commit object referencing that Tree.
4. Records parent commit information.
5. Records author and committer information.
6. Stores the commit message.
7. Updates the current branch reference.

### Complete Workflow

```text
              Modify Files
                   |
                   v
                git add
                   |
                   v
             Create Blob
                   |
                   v
              Update Index
                   |
                   v
               git commit
                   |
                   v
              Create Tree
                   |
                   v
             Create Commit
                   |
                   v
          Update Branch Reference
                   |
                   v
              Commit Complete
```

### Important

The branch reference moves to the new commit after a successful commit.

The old commit remains part of history unless it becomes unreachable and is eventually pruned.

---

# 16. How Git Resolves Object References

Git commands often accept different ways of identifying an object.

For example:

```bash
git show HEAD
```

```bash
git show main
```

```bash
git show COMMIT_HASH
```

These expressions can resolve to Git objects.

### What Is Object Resolution?

Object resolution is the process of converting a reference or revision expression into a specific Git object.

### Examples

| Expression | Meaning |
|---|---|
| `HEAD` | Current HEAD commit or object |
| `main` | Object referenced by the main branch |
| `HEAD~1` | First-parent ancestor of HEAD |
| `HEAD~2` | Two first-parent steps behind HEAD |
| `HEAD^` | First parent of HEAD |
| `HEAD^2` | Second parent of HEAD |
| `v1.0.0` | Object referenced by the tag |
| `COMMIT_HASH` | Object identified by hash |

### Inspect Object Type

```bash
git cat-file -t HEAD
```

Expected output in an ordinary checkout:

```text
commit
```

### Inspect Object Content

```bash
git cat-file -p HEAD
```

This displays the content of the resolved object.

### Resolve HEAD to a Full Object ID

```bash
git rev-parse HEAD
```

### Important

Not every revision expression identifies a Commit object in every context.

For example, an annotated tag name initially identifies a Tag object, which in turn references another object.

Git can peel annotated tags to reach the tagged object.

We will explore advanced reference resolution in later phases.

---

# 17. Understanding Git Plumbing vs Porcelain Commands

Git provides two broad categories of commands:

1. Porcelain commands.
2. Plumbing commands.

### 17.1 Porcelain Commands

Porcelain commands are high-level commands designed for everyday Git usage.

Examples:

```bash
git add
git commit
git status
git push
git pull
git merge
git switch
```

They provide convenient interfaces for common operations.

### 17.2 Plumbing Commands

Plumbing commands are lower-level commands that expose Git's internal mechanisms.

Examples:

```bash
git hash-object
git cat-file
git write-tree
git commit-tree
git update-index
git update-ref
git rev-parse
```

They are useful for:

- Inspecting Git objects.
- Understanding repository internals.
- Automating low-level Git operations.
- Building advanced Git tools.

### Porcelain vs Plumbing

| Porcelain | Plumbing |
|---|---|
| High-level interface | Low-level interface |
| Designed for everyday usage | Designed for internal operations and advanced usage |
| Easier for beginners | Requires deeper Git knowledge |
| Example: `git commit` | Example: `git commit-tree` |
| Example: `git add` | Example: `git update-index` |

### Example

High-level command:

```bash
git add app.js
```

Low-level command:

```bash
git hash-object -w app.js
```

These are not equivalent.

`git hash-object -w` writes a Blob object but does not automatically stage the file.

This distinction is important.

### Another Example

High-level command:

```bash
git commit -m "Initial commit"
```

Low-level command:

```bash
git commit-tree TREE_HASH -m "Initial commit"
```

`git commit-tree` creates a Commit object from a Tree object.

It does not automatically update your current branch reference.

---

# 18. Inspecting Git Objects

Now let's practice the most useful Git internals commands.

### 18.1 `git cat-file`

This command displays information about Git objects.

Syntax:

```bash
git cat-file <option> <object>
```

Common options:

```bash
git cat-file -t HASH
```

Displays object type.

```bash
git cat-file -s HASH
```

Displays object size.

```bash
git cat-file -p HASH
```

Pretty-prints object content.

### 18.2 `git hash-object`

Calculates the object ID of content.

Example:

```bash
git hash-object app.js
```

Store the object:

```bash
git hash-object -w app.js
```

### 18.3 `git ls-tree`

Displays the contents of a Tree object.

Example:

```bash
git ls-tree HEAD
```

Displays entries in the root Tree of the current commit.

To inspect recursively:

```bash
git ls-tree -r HEAD
```

### 18.4 `git rev-parse`

Resolves revisions and references.

Example:

```bash
git rev-parse HEAD
```

### 18.5 `git show-ref`

Displays references.

```bash
git show-ref
```

### 18.6 `git count-objects`

Displays object storage statistics.

```bash
git count-objects -v
```

### 18.7 `git ls-files`

Lists files tracked by Git's Index.

```bash
git ls-files
```

Show detailed Index entries:

```bash
git ls-files --stage
```

### Quick Command Reference

| Command | Purpose |
|---|---|
| `git cat-file -t` | Display object type |
| `git cat-file -p` | Display object content |
| `git cat-file -s` | Display object size |
| `git hash-object` | Calculate object ID |
| `git hash-object -w` | Write object |
| `git write-tree` | Create Tree from Index |
| `git ls-tree` | Inspect Tree |
| `git rev-parse` | Resolve references |
| `git show-ref` | List references |
| `git count-objects -v` | Inspect object storage |
| `git ls-files --stage` | Inspect Index entries |

---

# 19. Practical Exercise: Explore Git Internals

Now we will create a small repository and inspect its internal objects.

Follow these steps in Git Bash or a compatible terminal.

## Step 1: Create a Repository

```bash
mkdir git-internals-practice

cd git-internals-practice

git init
```

## Step 2: Configure Git Identity

If you have not already configured Git globally:

```bash
git config user.name "Developer"

git config user.email "developer@example.com"
```

These settings apply locally to this repository.

## Step 3: Create Files

Create:

`app.js`

```javascript
console.log("Expense Tracker");
```

Create:

`database.js`

```javascript
console.log("Database Connected");
```

## Step 4: Calculate Blob IDs

```bash
git hash-object app.js
```

```bash
git hash-object database.js
```

Save the two object IDs.

## Step 5: Write Blob Objects

```bash
git hash-object -w app.js
```

```bash
git hash-object -w database.js
```

## Step 6: Inspect Object Types

Replace the example placeholders with your actual object IDs.

```bash
git cat-file -t OBJECT_ID
```

Expected:

```text
blob
```

## Step 7: Inspect Blob Content

```bash
git cat-file -p OBJECT_ID
```

Expected:

```text
console.log("Expense Tracker");
```

## Step 8: Stage Files

```bash
git add .
```

Inspect the Index:

```bash
git ls-files --stage
```

You should see entries for:

```text
app.js
database.js
```

## Step 9: Create a Tree Object

```bash
git write-tree
```

Save the returned Tree ID.

Inspect it:

```bash
git cat-file -t TREE_ID
```

Expected:

```text
tree
```

Display its contents:

```bash
git cat-file -p TREE_ID
```

## Step 10: Create a Commit

```bash
git commit -m "Initial commit"
```

Get the commit hash:

```bash
git rev-parse HEAD
```

Inspect the Commit object:

```bash
git cat-file -p HEAD
```

You should see:

```text
tree TREE_ID

author Developer <developer@example.com> ...

committer Developer <developer@example.com> ...

Initial commit
```

The actual output will contain your configured identity and timestamps.

## Step 11: Inspect the Commit Tree

```bash
git ls-tree HEAD
```

You should see the files and their Blob references.

## Step 12: Inspect References

```bash
git show-ref
```

You should see the local branch reference.

## Step 13: Inspect HEAD

```bash
cat .git/HEAD
```

Typical output:

```text
ref: refs/heads/main
```

Your default branch may have another name if configured differently.

## Step 14: Inspect Object Storage

```bash
ls -R .git/objects
```

You can now see the object storage structure.

## Step 15: Inspect Object Statistics

```bash
git count-objects -v
```

This displays information about loose objects and packed objects.

### Practical Exercise Completed

You have now manually inspected:

- Blob objects.
- Tree objects.
- Commit objects.
- Git Index.
- Git references.
- HEAD.
- Object storage.

This is the foundation of Git internal architecture.

---

# 20. Important Concept: Does Git Store Complete Project Copies?

Let's answer this question clearly because it is one of the most common Git interview questions.

Suppose your project contains:

```text
app.js
database.js
package.json
```

### Commit 1

```text
app.js        Blob A
database.js   Blob B
package.json  Blob C
```

### Commit 2

You modify only `app.js`.

```text
app.js        Blob D
database.js   Blob B
package.json  Blob C
```

Git reuses Blob B and Blob C because their content has not changed.

The new commit has a new Tree object referencing the appropriate Blobs.

### What About Packfiles?

When Git packs objects, it may use delta compression to store similar objects efficiently.

Therefore, two different logical Blob objects may be physically represented using compressed or delta-based storage.

### Final Answer

Git logically stores snapshots of project states.

It does not need to physically duplicate every unchanged file in every commit.

---

# 21. Interview Questions and Answers

### Q1. What is Git internal architecture?

It is the internal structure Git uses to store and manage objects, references, indexes, and commit history.

### Q2. What is the Git Object Database?

It is the storage system where Git stores Blob, Tree, Commit, and Tag objects.

### Q3. What are the four main Git object types?

- Blob.
- Tree.
- Commit.
- Tag.

### Q4. What is a Blob object?

A Blob object stores file content without storing the filename or directory path.

### Q5. What is a Tree object?

A Tree object represents a directory structure and references files and subdirectories.

### Q6. What is a Commit object?

A Commit object references a project snapshot and contains metadata such as parent commits, author, committer, and message.

### Q7. What is a Tag object?

An annotated Tag object stores information about a tagged Git object, including the tag name and tagger metadata.

### Q8. What is the difference between a Blob and a Tree?

A Blob stores file content, while a Tree stores directory entries and references to other Git objects.

### Q9. What does a Commit object reference?

It references a Tree object and usually one or more parent Commit objects.

### Q10. What is SHA-1?

SHA-1 is a cryptographic hash function that produces a 160-bit hash, normally represented by 40 hexadecimal characters.

### Q11. Does Git support SHA-256?

Yes. Git supports SHA-256 repository formats in addition to traditional SHA-1 repositories.

### Q12. Where are Git objects stored?

Generally under:

```text
.git/objects/
```

### Q13. What is a loose object?

A loose object is an individual compressed Git object stored separately in the object database.

### Q14. What is a Packfile?

A Packfile stores multiple Git objects efficiently in a combined storage format.

### Q15. What is delta compression?

Delta compression stores differences between related objects to reduce storage requirements.

### Q16. What is the Git Index?

The Index is the staging data structure that records the snapshot proposed for the next commit.

### Q17. Where is the Git Index stored?

Typically:

```text
.git/index
```

### Q18. What is a Git reference?

A reference is a named pointer to a Git object, usually a Commit for branches.

### Q19. What is HEAD?

HEAD identifies the currently checked-out commit or, in a normal branch checkout, points symbolically to the current branch.

### Q20. What is Detached HEAD?

Detached HEAD is a state where HEAD points directly to a commit rather than a branch reference.

### Q21. What is the difference between Porcelain and Plumbing commands?

Porcelain commands are high-level commands designed for everyday use. Plumbing commands provide lower-level access to Git's internal mechanisms.

### Q22. What does `git hash-object` do?

It calculates the object ID for content and can optionally write the object into the repository.

### Q23. What does `git cat-file` do?

It inspects Git objects by displaying their type, size, or content.

### Q24. What does `git write-tree` do?

It creates a Tree object from the current Git Index.

### Q25. What does `git ls-tree` do?

It displays entries contained in a Tree object.

### Q26. What does `git count-objects` do?

It reports statistics about Git object storage.

### Q27. Does Git store a complete project copy for every commit?

Logically, Git records snapshots, but it can reuse unchanged objects and use packfile compression to avoid unnecessary duplication.

### Q28. What happens internally when `git add` runs?

Git creates or identifies Blob objects for file content and updates the Index.

### Q29. What happens internally when `git commit` runs?

Git creates a Tree object from the Index, creates a Commit object, and updates the current branch reference.

### Q30. Why is understanding Git internals useful?

It helps with advanced Git operations, repository troubleshooting, storage optimization, history inspection, and understanding how Git works.

---

# 22. Knowledge Check

Try answering these questions without referring to the notes.

1. What is Git internal architecture?
2. What is the Git Object Database?
3. What are the four primary Git object types?
4. What is a Blob object?
5. Does a Blob store a filename?
6. What is a Tree object?
7. What is the difference between a Blob and a Tree?
8. What does a Commit object contain?
9. What is a parent commit?
10. What is a root commit?
11. What is an annotated Tag object?
12. What is SHA-1?
13. How many hexadecimal characters does a SHA-1 hash normally contain?
14. How many hexadecimal characters does SHA-256 contain?
15. Does Git support SHA-256 repositories?
16. Where are Git objects stored?
17. What is a loose object?
18. What is a Packfile?
19. What is delta compression?
20. What is the Git Index?
21. Where is the Index stored?
22. What does `git ls-files --stage` display?
23. What is a Git reference?
24. What is HEAD?
25. What is Detached HEAD?
26. What is the difference between Porcelain and Plumbing commands?
27. What does `git hash-object -w` do?
28. What does `git cat-file -p` do?
29. What does `git write-tree` do?
30. What happens internally when `git add` runs?
31. What happens internally when `git commit` runs?
32. Does Git physically store a complete copy of every unchanged file in each commit?
33. How does Git reuse unchanged file content?
34. What is the purpose of `.git/objects/pack/`?
35. How can you inspect Git object storage statistics?

---

# 23. Final Revision

| Concept | Key Point |
|---|---|
| Git Internal Architecture | How Git stores and manages repository data |
| Object Database | Stores Git objects |
| Blob | Stores file content |
| Tree | Represents directory structure |
| Commit | Represents a committed snapshot and metadata |
| Tag | Stores annotated tag information |
| SHA-1 | 160-bit hash |
| SHA-256 | 256-bit hash |
| `.git/objects` | Object storage directory |
| Loose Object | Individual compressed object |
| Packfile | Stores multiple objects efficiently |
| Delta Compression | Stores differences to reduce storage |
| Index | Staging data structure |
| `.git/index` | Index storage file |
| Reference | Named pointer to a Git object |
| HEAD | Identifies current checkout position |
| Porcelain | High-level Git commands |
| Plumbing | Low-level Git commands |
| `git hash-object` | Calculates object IDs |
| `git cat-file` | Inspects objects |
| `git write-tree` | Creates Tree from Index |
| `git ls-tree` | Inspects Tree entries |
| `git rev-parse` | Resolves references |
| `git count-objects` | Displays object storage statistics |

---

# Phase 51 Completed

You now understand the fundamental internal architecture of Git.

You have learned:

- Git's Object Database.
- Blob Objects.
- Tree Objects.
- Commit Objects.
- Tag Objects.
- SHA-1 and SHA-256.
- Git Object Storage.
- Loose Objects.
- Packfiles.
- Delta Compression.
- Git Index Internals.
- Git References.
- HEAD Internals.
- How Git Stores File Changes.
- How Git Creates Commits.
- Object Resolution.
- Plumbing vs Porcelain Commands.
- Git Object Inspection.

## Next Phase: Phase 52 – Git References and HEAD

In the next phase, we will explore Git references and HEAD in much greater depth.

Topics:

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

**Next: Phase 52 – Git References and HEAD.**