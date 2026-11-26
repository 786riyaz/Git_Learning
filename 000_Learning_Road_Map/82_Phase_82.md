# Phase 82: Advanced Git Plumbing Commands (Deep Internal Architecture)

In this phase, we will explore Git's low-level commands, commonly known as **Git Plumbing Commands**.

Until now, you have mostly worked with Git commands such as:

```bash
git add
git commit
git push
git pull
git merge
git rebase
git checkout
```

These are generally called **Porcelain Commands** because they provide user-friendly interfaces for common Git operations.

But internally, Git uses lower-level commands to manipulate:

- Git objects.
- Blob objects.
- Tree objects.
- Commit objects.
- References.
- HEAD.
- Index.
- Object database.
- Repository metadata.

These lower-level commands are called **Plumbing Commands**.

By the end of this phase, you should understand how Git works internally and how to perform basic Git operations using its plumbing commands.

---

# 1. What Are Git Plumbing Commands?

Git commands are commonly divided into two categories.

1. Porcelain Commands.
2. Plumbing Commands.

## 1.1 Porcelain Commands

Porcelain commands are high-level commands designed for everyday Git usage.

Examples:

```bash
git add .
git commit -m "Initial commit"
git push origin main
git pull origin main
git merge feature
git status
git log
```

These commands perform multiple internal operations.

For example:

```bash
git commit -m "Add login feature"
```

Internally, Git may:

1. Read the index.
2. Create a Tree object.
3. Create a Commit object.
4. Update the current branch reference.
5. Update relevant repository metadata.

You don't need to execute each operation manually.

## 1.2 Plumbing Commands

Plumbing commands are lower-level commands that expose Git's internal operations.

Examples:

```bash
git hash-object
git cat-file
git ls-tree
git write-tree
git commit-tree
git update-ref
git rev-parse
git read-tree
git update-index
```

These commands provide more direct control over Git's internal data structures.

### Porcelain vs Plumbing

| Porcelain | Plumbing |
|---|---|
| High-level commands | Low-level commands |
| Designed for everyday usage | Designed for internal operations and scripting |
| Easier to use | Requires understanding Git internals |
| Performs multiple operations | Performs more specific operations |
| Example: `git commit` | Example: `git commit-tree` |
| Example: `git status` | Example: `git ls-files` |

**Important:** Plumbing commands are not necessarily hidden or unsupported. Many are documented interfaces, but their lower-level behavior requires more care.

---

# 2. Understand Git Object Database

Before learning individual plumbing commands, revise the Git object database.

Git stores four primary object types:

| Object | Purpose |
|---|---|
| Blob | Stores file content |
| Tree | Stores directory structure |
| Commit | Stores a project snapshot reference and commit metadata |
| Tag | Stores annotated tag information |

Objects are stored inside:

```text
.git/objects/
```

Example:

```text
.git/
│
├── HEAD
│
├── config
│
├── index
│
├── refs/
│   ├── heads/
│   ├── remotes/
│   └── tags/
│
└── objects/
    ├── 1a/
    ├── 2b/
    ├── 3c/
    └── pack/
```

Every Git object has an object ID (OID).

Depending on the repository's object format, the ID is commonly:

- 40 hexadecimal characters for SHA-1.
- 64 hexadecimal characters for SHA-256.

Check your repository's object format:

```bash
git rev-parse --show-object-format
```

Example output:

```text
sha1
```

---

# 3. `git hash-object`

`git hash-object` calculates the object ID for content.

It can also write the object into Git's object database.

### Basic Syntax

```bash
git hash-object <file>
```

Example:

Create a file:

```bash
echo "Hello Git" > hello.txt
```

Run:

```bash
git hash-object hello.txt
```

Example output:

```text
ce013625030ba8dba906f756967f9e9ca394464a
```

The output is the calculated object ID.

### Important

By default, this command calculates the object ID without necessarily storing the object in the repository.

### Store the Object

Use:

```bash
git hash-object -w hello.txt
```

Here:

```text
-w
```

means write the object into the object database.

### Inspect the Object

Copy the generated hash:

```bash
git cat-file -t ce013625030ba8dba906f756967f9e9ca394464a
```

Output:

```text
blob
```

This confirms that Git stored the content as a Blob object.

### Understand the Internal Hash

Git does not hash only the raw file content.

Conceptually, for a Blob, Git calculates the hash of:

```text
blob <content-size>\0<content>
```

For example:

```text
blob 10\0Hello Git\n
```

The header is included in the hash calculation.

### Useful Options

| Option | Purpose |
|---|---|
| `-w` | Write object to object database |
| `--stdin` | Read content from standard input |
| `-t` | Specify object type |
| `--literally` | Allow storing objects without normal object-content validation |

Example:

```bash
echo "Testing Git" | git hash-object --stdin
```

Store content from standard input:

```bash
echo "Testing Git" | git hash-object -w --stdin
```

### Practical Use Case

You can use `git hash-object` to calculate content identifiers and understand how Git stores file contents.

---

# 4. `git cat-file`

`git cat-file` allows you to inspect Git objects.

It is one of the most important plumbing commands.

### 4.1 Check Object Type

```bash
git cat-file -t <object-id>
```

Example:

```bash
git cat-file -t HEAD
```

Output:

```text
commit
```

### 4.2 Display Object Content

```bash
git cat-file -p HEAD
```

Example output:

```text
tree 8a7b6c...
parent 7d8e9f...
author Developer <developer@example.com> ...
committer Developer <developer@example.com> ...

Initial commit
```

This displays the content of the Commit object.

### 4.3 Check Object Size

```bash
git cat-file -s HEAD
```

This displays the uncompressed size of the object content.

### 4.4 Read a Blob

First, find a file's Blob object ID:

```bash
git ls-tree HEAD
```

Example:

```text
100644 blob abc123...    README.md
```

Now inspect it:

```bash
git cat-file -p abc123
```

Output:

```text
# Expense Tracker

A full-stack expense management application.
```

### Important Options

| Option | Meaning |
|---|---|
| `-t` | Display object type |
| `-p` | Pretty-print object content |
| `-s` | Display object size |
| `--batch` | Process multiple object IDs |
| `--batch-check` | Display metadata for multiple objects |

### Batch Example

```bash
git cat-file --batch-check
```

You can provide object IDs through standard input.

For example:

```bash
echo HEAD | git cat-file --batch-check
```

Output resembles:

```text
<commit-id> commit <size>
```

### Practical Use Case

Use `git cat-file` when investigating Git's internal objects or debugging repository problems.

---

# 5. `git ls-tree`

`git ls-tree` displays the contents of a Tree object.

Remember:

A Tree object represents a directory structure.

### Basic Command

```bash
git ls-tree HEAD
```

Example output:

```text
100644 blob abc123...    README.md
100644 blob def456...    package.json
040000 tree 789abc...    backend
040000 tree 123def...    frontend
```

### Understanding the Output

```text
100644 blob abc123... README.md
```

| Part | Meaning |
|---|---|
| `100644` | File mode |
| `blob` | Object type |
| `abc123...` | Object ID |
| `README.md` | File name |

### File Modes

| Mode | Meaning |
|---|---|
| `100644` | Normal non-executable file |
| `100755` | Executable file |
| `120000` | Symbolic link |
| `040000` | Directory represented by a Tree |
| `160000` | Git submodule gitlink |

### List All Files Recursively

```bash
git ls-tree -r HEAD
```

Here:

```text
-r
```

means recursive.

### Display Object IDs and Paths

```bash
git ls-tree -r HEAD
```

### Display Full Object IDs

```bash
git ls-tree -r --full-tree HEAD
```

### Inspect a Specific Directory

```bash
git ls-tree HEAD:frontend
```

This displays the contents of the `frontend` directory at the specified commit.

### Practical Use Case

You can use `git ls-tree` to understand how Git represents directories and files internally.

---

# 6. `git write-tree`

`git write-tree` creates a Tree object from the current Git index.

Remember:

The Git index is the staging area.

When you execute:

```bash
git add .
```

Git updates the index.

Then:

```bash
git write-tree
```

writes the current index as a Tree object into the object database.

### Example

Create a file:

```bash
echo "Expense Tracker" > README.md
```

Stage it:

```bash
git add README.md
```

Now execute:

```bash
git write-tree
```

Example output:

```text
8a7b6c1234567890abcdef1234567890abcdef12
```

This is the Tree object ID.

### Inspect the Tree

```bash
git cat-file -p 8a7b6c1234567890abcdef1234567890abcdef12
```

You may see:

```text
100644 blob abc123...    README.md
```

### Important

`git write-tree`:

- Reads the current index.
- Creates the corresponding Tree object.
- Returns its object ID.
- Does not create a Commit object.
- Does not update the current branch.

This is important because creating a Tree and creating a Commit are separate operations.

---

# 7. `git commit-tree`

`git commit-tree` creates a Commit object from a Tree object.

Normally, you use:

```bash
git commit
```

But internally, Git has a lower-level command:

```bash
git commit-tree
```

### Basic Syntax

```bash
git commit-tree <tree-object-id> -m "Commit message"
```

### Example

First, create a Tree:

```bash
git write-tree
```

Suppose it returns:

```text
TREE_HASH
```

Create a Commit:

```bash
git commit-tree TREE_HASH -m "Initial commit"
```

Example output:

```text
COMMIT_HASH
```

This creates a Commit object.

### Inspect the Commit

```bash
git cat-file -p COMMIT_HASH
```

Output resembles:

```text
tree TREE_HASH
author Developer <developer@example.com> ...
committer Developer <developer@example.com> ...

Initial commit
```

### Add a Parent Commit

A Commit object can reference a parent Commit.

Syntax:

```bash
git commit-tree <tree-id> -p <parent-commit-id> -m "Message"
```

Example:

```bash
git commit-tree TREE_HASH -p HEAD -m "Add expense feature"
```

This creates a new Commit whose parent is the current `HEAD`.

### Multiple Parents

Merge commits can have multiple parents.

For example:

```bash
git commit-tree TREE_HASH -p MAIN_COMMIT -p FEATURE_COMMIT -m "Merge feature"
```

This creates a Commit object with two parent references.

### Important

`git commit-tree` creates the Commit object but does not automatically move the current branch.

To update a branch, you need a reference operation.

That brings us to the next command.

---

# 8. `git update-ref`

`git update-ref` creates, updates, or deletes Git references.

A reference is a named pointer to a Git object.

Examples:

```text
refs/heads/main
refs/heads/feature/add-expense
refs/tags/v1.0.0
```

### Read a Reference

You can inspect a branch:

```bash
git show-ref
```

Or:

```bash
git rev-parse main
```

### Update a Branch Reference

Suppose you created a Commit object manually:

```bash
git commit-tree TREE_HASH -m "Manual commit"
```

It returns:

```text
NEW_COMMIT_HASH
```

You can update a branch reference:

```bash
git update-ref refs/heads/main NEW_COMMIT_HASH
```

Now the `main` reference points to the new Commit.

### Verify

```bash
git rev-parse main
```

### Delete a Reference

```bash
git update-ref -d refs/heads/old-feature
```

This deletes the reference.

It does not necessarily delete the underlying Commit objects.

### Safe Reference Updates

You can supply the expected old object ID:

```bash
git update-ref refs/heads/main NEW_HASH OLD_HASH
```

Git updates the reference only if its current value matches `OLD_HASH`.

This provides a compare-and-swap style safety check.

### Why Is This Useful?

Git uses reference updates to move branch pointers after operations such as:

- Commits.
- Resets.
- Merges.
- Rebases.
- Branch creation.

**Warning:** Updating a branch reference manually can change your branch history. Use this command carefully.

---

# 9. `git rev-parse`

`git rev-parse` resolves Git references and revisions.

It is useful for scripts and automation.

### 9.1 Get Current Commit ID

```bash
git rev-parse HEAD
```

Example:

```text
abc1234567890abcdef1234567890abcdef123456
```

### 9.2 Get Current Branch Name

```bash
git rev-parse --abbrev-ref HEAD
```

Output:

```text
main
```

In newer Git versions, you can also use:

```bash
git branch --show-current
```

### 9.3 Get Repository Root

```bash
git rev-parse --show-toplevel
```

Example:

```text
C:/Projects/expense-tracker
```

### 9.4 Get Git Directory

```bash
git rev-parse --git-dir
```

Example:

```text
.git
```

The result may differ for worktrees or other repository layouts.

### 9.5 Get Short Commit Hash

```bash
git rev-parse --short HEAD
```

Example:

```text
abc1234
```

### 9.6 Resolve a Previous Commit

```bash
git rev-parse HEAD~1
```

This resolves the first parent of HEAD.

### Important Options

| Option | Purpose |
|---|---|
| `--short` | Show abbreviated object ID |
| `--verify` | Verify that a revision resolves |
| `--abbrev-ref` | Show abbreviated reference name |
| `--show-toplevel` | Show working-tree root |
| `--git-dir` | Show Git directory |
| `--show-object-format` | Show object hash format |

### Practical Use Case

Git automation scripts frequently use `git rev-parse` to identify the current commit, branch, and repository location.

---

# 10. `git read-tree`

`git read-tree` reads Tree objects into the Git index.

Remember:

The index is the staging area.

A Tree object represents a snapshot of files.

The `git read-tree` command helps transfer information from a Tree object into the index.

### Basic Syntax

```bash
git read-tree <tree-id>
```

Example:

```bash
git read-tree HEAD
```

This reads the Tree associated with `HEAD` into the index.

### Read a Specific Tree

```bash
git read-tree <tree-object-id>
```

### Read a Tree from a Commit

```bash
git read-tree HEAD^{tree}
```

This resolves the Tree object referenced by `HEAD`.

### Important Options

| Option | Purpose |
|---|---|
| `-m` | Perform a merge of trees |
| `-u` | Update the working tree |
| `--reset` | Reset index entries to the specified tree |
| `-i` | Only update the index, without updating the working tree |

### Read-Tree vs Write-Tree

| `git read-tree` | `git write-tree` |
|---|---|
| Reads Tree data into index | Creates Tree from index |
| Tree → Index | Index → Tree |
| Used in lower-level checkout and merge operations | Used to create snapshots |

---

# 11. `git update-index`

`git update-index` directly modifies the Git index.

Normally, you use:

```bash
git add file.txt
```

Internally, Git uses index operations to prepare file entries for commits.

### Display Index Entries

```bash
git ls-files --stage
```

Example:

```text
100644 abc123... 0 README.md
100644 def456... 0 package.json
```

### Add a File to the Index

A lower-level approach can use:

```bash
git update-index --add --cacheinfo 100644,OBJECT_ID,README.md
```

Replace `OBJECT_ID` with the actual Blob object ID.

This creates an index entry pointing to that Blob.

### Important Options

| Option | Purpose |
|---|---|
| `--add` | Add an index entry |
| `--remove` | Remove an index entry |
| `--cacheinfo` | Add entry using mode, object ID, and path |
| `--force-remove` | Force removal of an entry |
| `--refresh` | Refresh index information |
| `--index-info` | Read index information from standard input |

### Example: Remove a File from Index

```bash
git update-index --remove README.md
```

This removes the index entry.

It does not automatically delete the working-tree file.

### Important

`git update-index` is a low-level command.

For everyday staging, prefer:

```bash
git add
git restore --staged
git rm --cached
```

---

# 12. `git ls-files`

`git ls-files` displays information about files known to the index.

It is a plumbing-oriented command useful for examining staged and tracked files.

### List Tracked Files

```bash
git ls-files
```

Example:

```text
README.md
backend/package.json
frontend/package.json
```

### Show Staging Information

```bash
git ls-files --stage
```

Example:

```text
100644 abc123... 0 README.md
```

### Show Unmerged Files

```bash
git ls-files --unmerged
```

This is useful during merge conflicts.

During a conflict, an index may contain multiple entries for one path:

| Stage | Meaning |
|---|---|
| 1 | Merge base |
| 2 | Ours |
| 3 | Theirs |

### Show Deleted Files

```bash
git ls-files --deleted
```

This identifies tracked files that are missing from the working tree.

### Show Modified Files

```bash
git ls-files --modified
```

This identifies tracked files that differ from the index.

### Practical Use Case

Use `git ls-files` to inspect what Git currently tracks in its index.

---

# 13. `git for-each-ref`

`git for-each-ref` displays references in a customizable format.

It is particularly useful for Git automation.

### List All References

```bash
git for-each-ref
```

### List Branches

```bash
git for-each-ref refs/heads/
```

### Display Branch Names and Commit IDs

```bash
git for-each-ref --format='%(refname) %(objectname)' refs/heads/
```

Example:

```text
refs/heads/main abc123...
refs/heads/develop def456...
refs/heads/feature/login 789abc...
```

### Display Commit Messages

```bash
git for-each-ref --format='%(refname:short) %(subject)' refs/heads/
```

Example:

```text
main Initial project setup
develop Add dashboard
feature/login Add authentication
```

### Useful Placeholders

| Placeholder | Meaning |
|---|---|
| `%(refname)` | Full reference name |
| `%(refname:short)` | Short reference name |
| `%(objectname)` | Object ID |
| `%(objecttype)` | Object type |
| `%(subject)` | Commit subject |
| `%(authorname)` | Author name |
| `%(committerdate)` | Committer date |

### Practical Use Case

You can use this command to generate branch reports or automate repository maintenance.

---

# 14. `git show-ref`

`git show-ref` displays references available in the repository.

Example:

```bash
git show-ref
```

Output:

```text
abc123... refs/heads/main
def456... refs/heads/develop
789abc... refs/tags/v1.0.0
```

### Show Only Branches

```bash
git show-ref --heads
```

### Show Only Tags

```bash
git show-ref --tags
```

### Verify a Reference

```bash
git show-ref --verify refs/heads/main
```

This checks whether the specified reference exists.

### Difference Between `show-ref` and `for-each-ref`

| `git show-ref` | `git for-each-ref` |
|---|---|
| Lists references | Lists references |
| Simple output | Customizable output |
| Useful for quick inspection | Useful for scripting and reports |
| Limited formatting | Rich formatting placeholders |

---

# 15. `git symbolic-ref`

`git symbolic-ref` reads or updates symbolic references.

The most common example is `HEAD`.

In a normal branch checkout, HEAD points symbolically to the current branch.

Example:

```text
ref: refs/heads/main
```

### Display Current HEAD Reference

```bash
git symbolic-ref HEAD
```

Output:

```text
refs/heads/main
```

### Display Short Branch Name

```bash
git symbolic-ref --short HEAD
```

Output:

```text
main
```

### Check Whether HEAD Is Symbolic

```bash
git symbolic-ref -q HEAD
```

In detached HEAD state, this command does not resolve HEAD as a symbolic reference.

### Important

`git symbolic-ref` is different from `git rev-parse`.

- `git symbolic-ref HEAD` returns the symbolic reference.
- `git rev-parse HEAD` returns the commit object ID.

---

# 16. `git mktree`

`git mktree` creates a Tree object from entries provided through standard input.

Normally, Git creates Tree objects from the index using:

```bash
git write-tree
```

But `git mktree` allows lower-level Tree construction.

### Basic Syntax

```bash
git mktree
```

You provide entries through standard input.

Each entry follows a format similar to:

```text
<mode> <type> <object-id><TAB><name>
```

Example input:

```text
100644 blob OBJECT_ID    README.md
```

Then Git creates a Tree object.

### Practical Example

First create a Blob:

```bash
echo "Hello Git" > hello.txt
```

```bash
git hash-object -w hello.txt
```

Suppose the returned ID is:

```text
BLOB_HASH
```

Now provide that Blob to `git mktree`.

In Git Bash:

```bash
printf '100644 blob BLOB_HASH\thello.txt\n' | git mktree
```

Replace `BLOB_HASH` with the actual ID.

Git returns a Tree object ID.

Inspect it:

```bash
git cat-file -p TREE_HASH
```

You should see:

```text
100644 blob BLOB_HASH    hello.txt
```

### Important

The object ID must exist and the supplied mode and type must be valid for the Tree entry.

For advanced use, `git mktree` is useful for building Git Trees without using the regular staging workflow.

---

# 17. `git mktag`

`git mktag` creates an annotated Tag object from tag-object content provided through standard input.

An annotated Tag object contains information such as:

- Target object.
- Target object type.
- Tag name.
- Tagger identity.
- Tag message.

### Example Tag Object Structure

```text
object COMMIT_HASH
type commit
tag v1.0.0
tagger Developer <developer@example.com> TIMESTAMP +0530

Release version 1.0.0
```

You can provide this content to:

```bash
git mktag
```

Git validates the tag object and returns its object ID.

### Important

`git mktag` creates the Tag object itself.

It does not necessarily create the normal tag reference:

```text
refs/tags/v1.0.0
```

A reference can be created separately using `git update-ref`.

### Difference: `git tag` vs `git mktag`

| `git tag` | `git mktag` |
|---|---|
| User-friendly tag command | Low-level Tag object creation |
| Can create lightweight tags | Creates annotated Tag objects |
| Can create tag references | Creates the Tag object |
| Common everyday usage | Advanced plumbing usage |

---

# 18. `git merge-base`

`git merge-base` finds a best common ancestor between commits.

It is an important command for understanding merges and rebases.

### Example

Suppose your history looks like:

```text
        A
        |
        B
       / \
      C   D
      |   |
      E   F
```

Branches:

```text
main:     A → B → C → E
feature:  A → B → D → F
```

The common ancestor is:

```text
B
```

Run:

```bash
git merge-base main feature
```

Output:

```text
COMMIT_B_HASH
```

### Why Is It Useful?

Git uses merge-base information when calculating changes for:

- Three-way merges.
- Rebase operations.
- Three-dot diffs.
- Branch comparisons.

### Find All Best Merge Bases

```bash
git merge-base --all main feature
```

This is useful when histories have complex criss-cross merges and multiple best merge bases exist.

---

# 19. `git diff-tree`

`git diff-tree` compares the contents of Tree objects or commit changes.

### Basic Example

```bash
git diff-tree HEAD
```

To compare a commit against its parent:

```bash
git diff-tree HEAD^ HEAD
```

### Show Changed File Names

```bash
git diff-tree --name-only HEAD^ HEAD
```

### Show Change Status

```bash
git diff-tree --name-status HEAD^ HEAD
```

Example:

```text
M README.md
A backend/expense.js
D old-file.js
```

Here:

| Symbol | Meaning |
|---|---|
| `M` | Modified |
| `A` | Added |
| `D` | Deleted |

### Show Full Patch

```bash
git diff-tree -p HEAD^ HEAD
```

### Recursive Comparison

```bash
git diff-tree -r HEAD^ HEAD
```

This recursively examines directory contents.

---

# 20. `git rev-list`

`git rev-list` lists commit objects reachable from specified references.

It is commonly used in Git scripts and internal operations.

### List All Commits

```bash
git rev-list HEAD
```

### Count Commits

```bash
git rev-list --count HEAD
```

Example:

```text
125
```

This means 125 commits are reachable from HEAD under the selected revision traversal.

### List Commits Between References

```bash
git rev-list main..feature
```

This lists commits reachable from `feature` but not from `main`.

### List All Reachable Commits

```bash
git rev-list --all
```

### Limit Commit Count

```bash
git rev-list -n 10 HEAD
```

### Find Commits Affecting a Specific Path

```bash
git rev-list HEAD -- README.md
```

### Practical Use Case

`git rev-list` is useful for:

- Release automation.
- Commit counting.
- History analysis.
- Finding objects reachable from references.
- Git scripting.

---

# 21. `git check-ref-format`

Git references must follow specific naming rules.

For example, branch names cannot contain certain invalid characters.

Use:

```bash
git check-ref-format refs/heads/feature/login
```

If valid, the command exits successfully without printing anything.

### Check Branch Name Format

```bash
git check-ref-format --branch feature/login
```

Output:

```text
feature/login
```

Invalid branch names are rejected.

For example, a branch name containing invalid ref characters will fail validation.

### Why Is It Useful?

You can validate dynamically generated branch names before creating references.

For example, a script may generate:

```text
feature/expense-report
```

It can validate that name before creating the branch.

---

# 22. How Porcelain Commands Use Plumbing Commands

Now let's connect everything.

When you execute:

```bash
git add README.md
```

Git updates the index and writes or reuses the appropriate Blob object.

When you execute:

```bash
git commit -m "Add documentation"
```

Git performs operations conceptually similar to:

```text
Read Index
    |
    v
Create Tree
    |
    v
Create Commit Object
    |
    v
Update Current Branch Reference
```

The corresponding low-level operations include:

```bash
git write-tree
git commit-tree
git update-ref
```

This is a conceptual model of the internal operations, not a guarantee that every Git version executes precisely this sequence of command-line plumbing programs.

### Comparison

| Porcelain Operation | Related Plumbing Commands |
|---|---|
| `git add` | `git hash-object`, `git update-index` |
| `git commit` | `git write-tree`, `git commit-tree`, reference updates |
| `git status` | `git ls-files` and other internal index/worktree operations |
| `git log` | `git rev-list`, object inspection |
| `git branch` | Reference operations |
| `git ls-tree` | Direct Tree inspection |
| `git show-ref` | Reference inspection |

Understanding this relationship helps explain how Git works internally.

---

# 23. Complete Practical Project: Create a Commit Using Plumbing Commands

Now let's perform a practical exercise.

We will create a Git commit without using the normal `git add` and `git commit` commands.

This is one of the best exercises for understanding Git's internal architecture.

**Important:** Perform this exercise in a new test repository, not in your production project.

## Step 1: Create a Test Repository

```bash
mkdir git-plumbing-demo
cd git-plumbing-demo
git init
```

## Step 2: Configure Git Identity

```bash
git config user.name "Developer"
git config user.email "developer@example.com"
```

## Step 3: Create a File

```bash
echo "Learning Git Plumbing" > README.md
```

## Step 4: Create a Blob Object

```bash
git hash-object -w README.md
```

Example output:

```text
BLOB_HASH
```

Copy the actual object ID.

## Step 5: Add Blob to Index

Use:

```bash
git update-index --add --cacheinfo 100644,BLOB_HASH,README.md
```

Replace `BLOB_HASH` with your actual Blob ID.

Verify:

```bash
git ls-files --stage
```

You should see the README entry.

## Step 6: Create Tree Object

```bash
git write-tree
```

Example:

```text
TREE_HASH
```

Copy the actual Tree ID.

## Step 7: Create Commit Object

```bash
git commit-tree TREE_HASH -m "Initial plumbing commit"
```

Example:

```text
COMMIT_HASH
```

Copy the actual Commit ID.

## Step 8: Create Main Branch Reference

```bash
git update-ref refs/heads/main COMMIT_HASH
```

Replace `COMMIT_HASH` with your actual Commit ID.

## Step 9: Verify HEAD

Check:

```bash
git symbolic-ref HEAD
```

Expected:

```text
refs/heads/main
```

Check current commit:

```bash
git rev-parse HEAD
```

It should return the Commit ID you created.

## Step 10: Inspect the Commit

```bash
git cat-file -p HEAD
```

Expected structure:

```text
tree TREE_HASH
author Developer <developer@example.com> ...
committer Developer <developer@example.com> ...

Initial plumbing commit
```

## Step 11: Inspect the Tree

```bash
git ls-tree HEAD
```

Expected:

```text
100644 blob BLOB_HASH    README.md
```

## Step 12: Check Repository Status

```bash
git status
```

The working tree should be clean because the file content and index match the commit snapshot.

### What Did We Just Do?

We created a complete Git commit using low-level commands.

```text
README.md
    |
    v
git hash-object -w
    |
    v
Blob Object
    |
    v
git update-index
    |
    v
Git Index
    |
    v
git write-tree
    |
    v
Tree Object
    |
    v
git commit-tree
    |
    v
Commit Object
    |
    v
git update-ref
    |
    v
Main Branch
```

This demonstrates the relationship between Git's object database, index, commits, and references.

---

# 24. Important Git Plumbing Commands – Quick Reference

| Command | Purpose |
|---|---|
| `git hash-object` | Calculate or store object |
| `git cat-file` | Inspect Git objects |
| `git ls-tree` | Display Tree contents |
| `git write-tree` | Create Tree from index |
| `git commit-tree` | Create Commit object |
| `git update-ref` | Update references |
| `git rev-parse` | Resolve revisions and repository paths |
| `git read-tree` | Read Tree into index |
| `git update-index` | Modify Git index |
| `git ls-files` | Display index files |
| `git for-each-ref` | List references with custom formatting |
| `git show-ref` | Display references |
| `git symbolic-ref` | Read or update symbolic references |
| `git mktree` | Create Tree from input entries |
| `git mktag` | Create annotated Tag object |
| `git merge-base` | Find common ancestor |
| `git diff-tree` | Compare Tree objects or commit changes |
| `git rev-list` | List reachable commits |
| `git check-ref-format` | Validate reference names |

---

# 25. Common Mistakes When Using Plumbing Commands

| Mistake | Explanation |
|---|---|
| Confusing Blob and Tree | Blob stores file content; Tree stores directory entries |
| Thinking `hash-object` always stores objects | It needs `-w` to write the object |
| Assuming `write-tree` creates a commit | It only creates a Tree object |
| Assuming `commit-tree` updates main | It creates a Commit object but does not move the branch |
| Updating references carelessly | Can move branches to unexpected commits |
| Confusing HEAD with a branch | HEAD usually symbolically points to a branch, but can be detached |
| Editing `.git` manually | Can corrupt repository metadata |
| Using plumbing commands for everyday work | Porcelain commands are generally safer and easier |

### Professional Recommendation

Use porcelain commands for normal development.

Use plumbing commands when:

- Building Git automation.
- Inspecting repository internals.
- Debugging Git behavior.
- Developing Git tools.
- Learning Git's internal architecture.

---

# 26. Git Plumbing Interview Questions

### Beginner Level

**1. What are Git plumbing commands?**

They are low-level Git commands used to manipulate and inspect Git's internal structures.

**2. What are Git porcelain commands?**

They are high-level, user-friendly commands designed for everyday Git operations.

**3. What is `git hash-object`?**

It calculates the object ID of content and can store the object in the repository.

**4. What is `git cat-file`?**

It displays information and content of Git objects.

**5. What is `git ls-tree`?**

It displays the contents of a Git Tree object.

### Intermediate Level

**6. What does `git write-tree` do?**

It creates a Tree object from the current Git index.

**7. What does `git commit-tree` do?**

It creates a Commit object from a Tree object and optional parent commits.

**8. Does `git commit-tree` update the current branch?**

No. It creates a Commit object. A reference must be updated separately.

**9. What is `git update-ref`?**

It creates, updates, or deletes Git references.

**10. What is `git rev-parse`?**

It resolves Git revisions and references and provides repository-related information.

**11. What does `git read-tree` do?**

It reads a Tree object into the Git index.

**12. What is the purpose of `git update-index`?**

It directly modifies the Git index.

### Advanced Level

**13. What is the difference between `git write-tree` and `git mktree`?**

`git write-tree` creates a Tree from the index, whereas `git mktree` creates a Tree from entries supplied through standard input.

**14. What is the purpose of `git mktag`?**

It creates an annotated Tag object from structured input.

**15. What does `git merge-base` do?**

It identifies the best common ancestor between commits.

**16. What is the purpose of `git rev-list`?**

It lists commits reachable from specified references.

**17. How does Git create a commit internally?**

Conceptually, Git creates or reuses Blob objects, creates Tree objects from the index, creates a Commit object referencing the Tree and parent commits, and updates the relevant branch reference.

**18. Why are plumbing commands useful?**

They help developers understand Git internals, automate repository operations, and inspect low-level Git data structures.

---

# 27. Knowledge Check

Try answering these questions without looking at the notes.

1. What is the difference between porcelain and plumbing commands?
2. What does `git hash-object -w` do?
3. How can you inspect the type of a Git object?
4. What is the purpose of `git cat-file -p`?
5. What information does `git ls-tree` display?
6. What is the relationship between the index and `git write-tree`?
7. Does `git commit-tree` automatically update a branch?
8. What is the purpose of `git update-ref`?
9. What does `git rev-parse HEAD` return?
10. What is the difference between `git read-tree` and `git write-tree`?
11. What does `git update-index` modify?
12. What is the purpose of `git for-each-ref`?
13. What is the difference between `git mktree` and `git write-tree`?
14. What does `git merge-base` identify?
15. How can you manually create a Git commit using plumbing commands?

---

# 28. Phase 82 Revision Notes

Remember this fundamental sequence:

```text
File Content
    |
    v
Blob Object
    |
    v
Index
    |
    v
Tree Object
    |
    v
Commit Object
    |
    v
Branch Reference
```

| Git Structure | Related Plumbing Command |
|---|---|
| Blob | `git hash-object` |
| Object inspection | `git cat-file` |
| Tree inspection | `git ls-tree` |
| Index → Tree | `git write-tree` |
| Tree → Commit | `git commit-tree` |
| Commit → Branch reference | `git update-ref` |
| Tree → Index | `git read-tree` |
| Index modification | `git update-index` |
| Reference resolution | `git rev-parse` |
| Reference listing | `git show-ref` |
| Symbolic references | `git symbolic-ref` |
| Commit ancestry | `git merge-base` |
| Commit traversal | `git rev-list` |

---

## Phase 82 Completed

You have now learned:

- Porcelain vs Plumbing commands.
- Git object database.
- `git hash-object`.
- `git cat-file`.
- `git ls-tree`.
- `git write-tree`.
- `git commit-tree`.
- `git update-ref`.
- `git rev-parse`.
- `git read-tree`.
- `git update-index`.
- `git ls-files`.
- `git for-each-ref`.
- `git show-ref`.
- `git symbolic-ref`.
- `git mktree`.
- `git mktag`.
- `git merge-base`.
- `git diff-tree`.
- `git rev-list`.
- `git check-ref-format`.
- Manual creation of a Git commit using plumbing commands.

**Next: Phase 83 – Git Automation**

We will learn how to automate Git operations using Bash scripts, PowerShell, Git hooks, Node.js, and scheduled automation. We will build practical scripts for branch management, commit validation, repository maintenance, and automated workflows.