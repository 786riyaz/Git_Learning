# Phase 81: Git Performance Optimization (Advanced)

In this phase, we will learn how to optimize Git repositories for better performance, especially when working with large projects, monorepos, and repositories containing thousands of commits and files.

You have already learned Git's internal architecture, packfiles, garbage collection, Git LFS, sparse checkout, and partial clone. Now we will combine those concepts to understand how Git performance can be improved.

By the end of this phase, you should understand:

- How Git stores objects efficiently.
- Why repositories become slow.
- How packfiles and delta compression work.
- How Git garbage collection improves storage efficiency.
- How to optimize Git operations.
- How to work efficiently with large repositories.
- How to diagnose Git performance problems.

---

# 1. What Is Git Performance Optimization?

Git performance optimization means improving the speed and resource efficiency of Git operations.

For example:

Imagine you have a project with:

```text
Repository: expense-tracker

Files:             50,000
Commits:           20,000
Branches:          150
Repository Size:   5 GB
```

Some operations may become slower:

```bash
git status
git log
git clone
git fetch
git push
git checkout
```

Git performance optimization helps reduce:

- Command execution time.
- Disk usage.
- Network transfer.
- Memory consumption.
- CPU usage.
- Repository maintenance overhead.

### Why Does Git Become Slow?

Common reasons include:

| Problem | Possible Impact |
|---|---|
| Large repository history | Slower cloning and history operations |
| Huge binary files | Increased storage and transfer |
| Too many loose objects | Less efficient object access |
| Large working tree | Slower filesystem scanning |
| Too many untracked files | Slower `git status` |
| Large index | Increased index processing |
| Excessive file changes | Slower diff and checkout |
| Inefficient network transfer | Slower fetch and clone |
| Large number of refs | Increased reference management overhead |

---

# 2. Understand Git Object Storage

Before optimizing Git, let's revise its object storage architecture.

Git stores repository data in its object database.

The main object types are:

1. Blob
2. Tree
3. Commit
4. Tag

Objects are stored under:

```text
.git/objects/
```

Example:

```text
.git/
│
└── objects/
    │
    ├── 1a/
    │   └── 2b3c4d...
    │
    ├── 7f/
    │   └── 8a9b0c...
    │
    └── pack/
        ├── pack-abc123.pack
        └── pack-abc123.idx
```

### What Is the Problem with Loose Objects?

A loose object is an individual Git object stored in its own compressed file.

For example, when you create commits and add files, Git may initially store objects as loose objects.

If your repository contains thousands of loose objects, it can become less efficient to manage.

Git can combine objects into packfiles.

---

# 3. Understanding Git Packfiles

A **packfile** is a storage format that combines multiple Git objects into a single file.

Instead of storing thousands of individual objects, Git can store them together.

Example:

Before packing:

```text
.git/objects/
│
├── 1a/object1
├── 2b/object2
├── 3c/object3
├── 4d/object4
├── 5e/object5
└── 6f/object6
```

After packing:

```text
.git/objects/
│
└── pack/
    ├── pack-abc123.pack
    └── pack-abc123.idx
```

### Why Are Packfiles Useful?

Packfiles provide:

- Reduced storage usage.
- Efficient object transfer.
- Delta compression.
- Better object organization.
- Faster access to packed objects in many operations.

### What Is Delta Compression?

Delta compression stores differences between related objects instead of storing every version independently.

Suppose a file contains:

**Version 1**

```javascript
function calculateTotal() {
  return 100;
}
```

**Version 2**

```javascript
function calculateTotal() {
  return 200;
}
```

The two versions are almost identical.

Instead of storing both complete contents, Git may store one version and a compact representation of the changes needed to reconstruct the other.

Conceptually:

```text
Original Object
      |
      v
function calculateTotal() {
  return 100;
}

Delta
      |
      v
Change 100 to 200

Reconstructed Object
      |
      v
function calculateTotal() {
  return 200;
}
```

This is especially useful for text files that change gradually.

**Important:** Git does not simply store every new version as a delta against the immediately previous version. It searches for suitable delta bases according to its packing strategy.

---

# 4. Inspect Repository Storage

Git provides several commands to inspect repository storage.

### 4.1 `git count-objects`

Run:

```bash
git count-objects -v
```

Example output:

```text
count: 250
size: 1200
in-pack: 15000
packs: 2
size-pack: 8500
prune-packable: 100
garbage: 0
```

Explanation:

| Field | Meaning |
|---|---|
| `count` | Number of loose objects |
| `size` | Approximate loose-object storage in KiB |
| `in-pack` | Number of packed objects |
| `packs` | Number of packfiles |
| `size-pack` | Approximate packfile storage in KiB |
| `prune-packable` | Loose objects also present in packs |
| `garbage` | Invalid or temporary files detected |

Use human-readable output:

```bash
git count-objects -vH
```

Example:

```text
count: 250
size: 1.17 MiB
in-pack: 15000
packs: 2
size-pack: 8.30 MiB
```

### 4.2 Find Repository Size

In Git Bash:

```bash
du -sh .git
```

On Windows PowerShell:

```powershell
(Get-ChildItem .git -Recurse -File |
    Measure-Object -Property Length -Sum).Sum / 1MB
```

This calculates the approximate size of files under `.git`.

### 4.3 Find Large Git Objects

Run:

```bash
git rev-list --objects --all
```

This lists objects reachable from the specified references and their associated paths where available.

To inspect object sizes, you can use:

```bash
git cat-file --batch-check="%(objectname) %(objecttype) %(objectsize) %(rest)"
```

A useful pipeline in Git Bash is:

```bash
git rev-list --objects --all |
git cat-file --batch-check="%(objectname) %(objecttype) %(objectsize) %(rest)" |
sort -k3 -n
```

This sorts objects by their reported uncompressed size.

To inspect the largest objects, reverse the order:

```bash
git rev-list --objects --all |
git cat-file --batch-check="%(objectname) %(objecttype) %(objectsize) %(rest)" |
sort -k3 -n |
tail -20
```

**Note:** This reports objects reachable from the selected references. It is not a complete search of every unreachable object in the repository.

---

# 5. Git Garbage Collection

Git stores objects over time.

Some objects may become unreachable after operations such as:

- Reset.
- Rebase.
- Amend.
- Branch deletion.
- History rewriting.

These objects may eventually be removed through Git maintenance and garbage collection.

This process is called **Garbage Collection (GC)**.

### What Does `git gc` Do?

Run:

```bash
git gc
```

Git performs repository maintenance tasks such as:

- Packing loose objects.
- Repacking objects when appropriate.
- Removing eligible unnecessary objects.
- Updating certain repository metadata.

### Example

Before GC:

```text
Loose Objects: 10,000
Packfiles:     3
Repository:    500 MB
```

After GC, the repository might look like:

```text
Loose Objects: 50
Packfiles:     1
Repository:    320 MB
```

These are illustrative numbers, not guaranteed results.

### Inspect Before and After

Before:

```bash
git count-objects -vH
```

Run:

```bash
git gc
```

After:

```bash
git count-objects -vH
```

Compare the results.

### Automatic Garbage Collection

Git can automatically perform maintenance when certain conditions are met.

Check configuration:

```bash
git config --get gc.auto
```

The default automatic GC threshold is commonly based on the number of loose objects, but configuration and Git version matter.

### Important Warning

Avoid casually running:

```bash
git gc --prune=now
```

It can immediately prune eligible unreachable objects.

If another Git process is writing objects concurrently, aggressive pruning can create risks.

Use normal maintenance unless you have a specific reason to change pruning behavior.

---

# 6. Understanding Git Repack

`git repack` reorganizes objects into packfiles.

Example:

```bash
git repack -a -d
```

Explanation:

| Option | Meaning |
|---|---|
| `-a` | Include all objects reachable from references and pack them |
| `-d` | Remove redundant packs after successful repacking |

Another example:

```bash
git repack -d
```

This repacks loose objects and removes redundant packfiles where appropriate.

### Why Is Repacking Useful?

Suppose a repository has many packfiles:

```text
pack-001.pack
pack-002.pack
pack-003.pack
pack-004.pack
pack-005.pack
```

Repacking can reorganize objects into fewer packfiles.

This can improve storage organization and reduce overhead.

### Important

You generally do not need to run `git repack` manually.

Normal Git maintenance and garbage collection handle many repacking tasks automatically.

---

# 7. Git Maintenance Commands

Git provides a maintenance subsystem.

Instead of manually running several maintenance commands, you can use:

```bash
git maintenance
```

### Important Commands

**Start maintenance:**

```bash
git maintenance start
```

This enables scheduled background maintenance where supported by your operating system and Git configuration.

**Run maintenance immediately:**

```bash
git maintenance run
```

**Stop scheduled maintenance:**

```bash
git maintenance stop
```

**Register a repository:**

```bash
git maintenance register
```

**Unregister a repository:**

```bash
git maintenance unregister
```

### What Tasks Can Maintenance Perform?

Git maintenance includes tasks such as:

| Task | Purpose |
|---|---|
| `commit-graph` | Builds or updates commit graph data |
| `prefetch` | Fetches remote references and objects into a prefetch namespace |
| `loose-objects` | Packs loose objects |
| `incremental-repack` | Reorganizes packed objects |
| `pack-refs` | Packs references |
| `gc` | Runs garbage collection |

Inspect available tasks and configuration:

```bash
git maintenance run --help
```

**Important:** The exact tasks executed depend on configuration and Git version.

---

# 8. Understanding the Commit-Graph

The commit-graph is an optimization that helps Git traverse commit history more efficiently.

Normally, Git may need to inspect commit objects and their parent relationships to answer history-related queries.

For large repositories, this can become expensive.

A commit-graph file stores useful information about commits and their relationships.

It is stored under:

```text
.git/objects/info/commit-graph
```

Or in a commit-graph chain structure under:

```text
.git/objects/info/commit-graphs/
```

### Build Commit-Graph

Run:

```bash
git commit-graph write
```

To include commits reachable from all references:

```bash
git commit-graph write --reachable
```

### Verify Commit-Graph

```bash
git commit-graph verify
```

### Why Is It Useful?

It can improve operations involving:

- Commit history traversal.
- Revision walking.
- Commit ancestry.
- Certain log operations.

Example:

```bash
git log --oneline --all
```

On a very large repository, commit-graph data may help improve the performance of history traversal.

### Commit-Graph vs Commit Object

| Commit Object | Commit-Graph |
|---|---|
| Stores actual commit information | Stores optimized graph metadata |
| Part of the object database | Auxiliary performance data |
| Contains tree, parent, author, message | Helps traverse commit relationships |
| Essential repository data | Can be regenerated |

The commit-graph does not replace commit objects.

---

# 9. Understanding the Multi-Pack Index

A repository may contain several packfiles.

Example:

```text
.git/objects/pack/
│
├── pack-001.pack
├── pack-001.idx
│
├── pack-002.pack
├── pack-002.idx
│
└── pack-003.pack
    pack-003.idx
```

Git needs to locate objects inside these packfiles.

A **Multi-Pack Index (MIDX)** helps Git find objects across multiple packfiles efficiently.

### Write Multi-Pack Index

```bash
git multi-pack-index write
```

### Verify Multi-Pack Index

```bash
git multi-pack-index verify
```

### Why Is It Useful?

Without an MIDX, Git may need to consult multiple pack indexes when looking for objects.

A multi-pack index provides a consolidated lookup structure.

This is particularly useful for large repositories with many packfiles.

### Important

An MIDX does not combine all packfiles into one physical file.

It provides an index across them.

---

# 10. Optimize Git Status Performance

One of the most frequently used commands is:

```bash
git status
```

It checks the state of the working tree and staging area.

For a large project containing thousands of files, this can take time.

### Common Reasons

- Large number of files.
- Large number of untracked files.
- Slow filesystem.
- Antivirus scanning.
- Network-mounted working directory.
- Inefficient filesystem metadata handling.

### Optimization 1: Enable Untracked Cache

Run:

```bash
git update-index --test-untracked-cache
```

If supported, enable it:

```bash
git config core.untrackedCache true
```

The untracked cache can reduce repeated filesystem scanning for untracked files.

### Optimization 2: Enable Filesystem Monitor

Git can use a filesystem monitor to learn which files have changed.

On supported systems:

```bash
git config core.fsmonitor true
```

Availability and behavior depend on Git version and operating system.

Git may use its built-in filesystem monitor daemon where supported.

You can also inspect:

```bash
git config --get core.fsmonitor
```

### Optimization 3: Improve `.gitignore`

For Node.js and Next.js projects, ignore generated files.

Example:

```gitignore
node_modules/
.next/
out/
dist/
build/
coverage/
.env
.env.*
!.env.example
*.log
```

This prevents generated and unnecessary files from appearing as untracked files.

**Important:** `.gitignore` does not make tracked files disappear from Git. It primarily affects untracked files.

### Optimization 4: Avoid Huge Generated Directories

Do not place unnecessary build output, dependency directories, or temporary files inside the repository.

For example:

```text
node_modules/
.next/
coverage/
```

These should generally not be tracked.

---

# 11. Git Index Optimization

The Git Index is also known as the staging area.

It is stored in:

```text
.git/index
```

The index tracks information about files prepared for the next commit.

In very large repositories, index operations can become expensive.

### What Is Sparse Index?

Sparse Index is an optimization designed to work with Sparse Checkout.

Instead of storing individual index entries for every file in excluded directories, Git can represent excluded directories more compactly.

Example:

```bash
git sparse-checkout init --cone --sparse-index
```

Select directories:

```bash
git sparse-checkout set frontend backend
```

Now your working tree focuses on the selected directories.

### Why Is This Useful?

Imagine a monorepo:

```text
company-project/
│
├── frontend/
├── backend/
├── mobile/
├── admin/
├── analytics/
├── infrastructure/
└── documentation/
```

If you work only on the frontend, you may not need every directory populated in your working tree.

Sparse Checkout and Sparse Index can reduce working-tree and index overhead.

---

# 12. Partial Clone Optimization

Partial Clone allows Git to avoid downloading certain objects immediately.

This is especially useful for very large repositories.

### Normal Clone

```bash
git clone https://github.com/company/project.git
```

Git downloads the repository's required history and objects.

### Partial Clone

```bash
git clone --filter=blob:none https://github.com/company/project.git
```

Here:

```text
--filter=blob:none
```

means Git initially omits file-content Blob objects where possible.

When required, Git can fetch missing objects from the promisor remote.

### Other Filters

**Limit large blobs:**

```bash
git clone --filter=blob:limit=1m <repository-url>
```

This initially omits blobs larger than the specified limit.

**Tree filter:**

```bash
git clone --filter=tree:0 <repository-url>
```

This is an advanced filter that initially omits tree objects and relies on lazy fetching.

### Combine with Sparse Checkout

```bash
git clone --filter=blob:none --sparse <repository-url>
```

Then:

```bash
cd project
```

```bash
git sparse-checkout set frontend
```

Now you have a working tree focused on the frontend while avoiding some unnecessary object downloads.

### Important Difference

| Feature | Purpose |
|---|---|
| Sparse Checkout | Limits files populated in the working tree |
| Partial Clone | Limits objects downloaded initially |
| Shallow Clone | Limits commit history depth |
| Sparse Index | Reduces index representation for sparse working trees |

These techniques can be combined.

---

# 13. Shallow Clone Optimization

A shallow clone downloads only a limited portion of repository history.

Example:

```bash
git clone --depth=1 <repository-url>
```

This downloads a shallow history, typically including the latest commit on the selected branch.

### Why Is It Useful?

In CI/CD, you may not need the complete Git history.

For example:

```text
Repository History:

Commit A
   |
Commit B
   |
Commit C
   |
Commit D
   |
Commit E
   |
Commit F  <-- Latest
```

A shallow clone with depth 1 generally retrieves only the latest commit history.

This can reduce:

- Clone time.
- Network transfer.
- Local repository storage.

### Fetch More History

```bash
git fetch --deepen=10
```

This deepens the shallow history by ten commits.

### Convert to Full History

```bash
git fetch --unshallow
```

This converts a shallow repository into a full-history repository when the remote provides the required history.

### Important Limitation

Shallow clones may affect:

- `git log` history.
- Merge-base calculations.
- Release automation.
- Version calculation.
- Some history-based CI operations.

Do not use shallow clones blindly when your build depends on historical commits or tags.

---

# 14. Optimize Git Clone and Fetch

Cloning and fetching are important operations in large repositories.

### Normal Clone

```bash
git clone <repository-url>
```

### Shallow Clone

```bash
git clone --depth=1 <repository-url>
```

### Single Branch Clone

```bash
git clone --single-branch --branch main <repository-url>
```

This focuses the clone on a specific branch.

### Partial Clone

```bash
git clone --filter=blob:none <repository-url>
```

### Combined Optimization

```bash
git clone \
  --depth=1 \
  --single-branch \
  --branch main \
  <repository-url>
```

This creates a shallow clone focused on one branch.

For very large repositories, you can combine partial clone and sparse checkout as well.

### Optimize Fetch

```bash
git fetch --prune
```

This fetches updates and removes stale remote-tracking references.

Remember:

`--prune` does not delete the actual branches from the remote server.

---

# 15. Optimize Git History and Logs

Large commit histories can make certain history operations more expensive.

Git provides several options to limit the work.

### Show Only Recent Commits

```bash
git log -n 20
```

### Show Compact History

```bash
git log --oneline
```

### Show a Specific Branch

```bash
git log main
```

### Show Graph

```bash
git log --oneline --graph --all
```

### Show Commits Within a Time Range

```bash
git log --since="30 days ago"
```

### Show Changes Between Two Commits

```bash
git diff HEAD~10 HEAD
```

### Why Are These Useful?

Instead of examining the entire history, you can restrict the data being inspected.

This is especially helpful when troubleshooting large repositories.

---

# 16. Git LFS and Large Binary Files

Large binary files are one of the major reasons repositories become large.

Examples:

```text
video.mp4
design.psd
backup.zip
database.dump
model.bin
```

Git's normal object compression does not always reduce the size of binary files effectively.

Git LFS provides an alternative storage mechanism.

### Track Large Files

```bash
git lfs install
```

```bash
git lfs track "*.mp4"
```

```bash
git lfs track "*.psd"
```

Commit the generated `.gitattributes`:

```bash
git add .gitattributes
git commit -m "chore: configure Git LFS"
```

Now matching files are stored using Git LFS.

### Why Does This Improve Performance?

Instead of storing large binary contents directly in the normal Git object database, Git stores small pointer files.

The actual file contents are stored in the LFS storage system.

This can reduce the size of ordinary Git fetches and clones, depending on the LFS configuration and checkout behavior.

### Important

Git LFS does not eliminate storage costs.

It moves large file content into separate LFS storage, which may have its own storage and bandwidth limits.

---

# 17. Optimize Large Monorepositories

A monorepo contains multiple applications or packages in a single repository.

Example:

```text
company-platform/
│
├── apps/
│   ├── web/
│   ├── mobile/
│   └── admin/
│
├── packages/
│   ├── ui/
│   ├── auth/
│   └── database/
│
├── infrastructure/
│
└── documentation/
```

Monorepos can contain thousands of files and a large amount of history.

### Common Problems

- Slow checkout.
- Slow status checks.
- Large clone size.
- Expensive CI pipelines.
- Unnecessary builds.
- Large dependency installations.

### Optimization Strategies

**1. Sparse Checkout**

Only populate the directories you need.

**2. Partial Clone**

Avoid downloading unnecessary file contents initially.

**3. Shallow Clone**

Limit history when complete history is not required.

**4. CI Change Detection**

Build and test only the affected packages where safe.

**5. Dependency Caching**

Cache package-manager downloads.

**6. Git LFS**

Use for large binary assets.

**7. Avoid Generated Files**

Do not track unnecessary build output or dependencies.

### Example

Suppose a developer changes only:

```text
apps/web/
```

There may be no reason to rebuild an unrelated mobile application if the dependency graph confirms it is unaffected.

However, if a shared package changes:

```text
packages/ui/
```

Both the web and admin applications may need rebuilding.

The CI system must understand package dependencies before skipping work.

---

# 18. Git Performance Configuration

Git provides several configuration options that can influence performance.

### 1. Untracked Cache

```bash
git config core.untrackedCache true
```

Can reduce repeated scanning for untracked files on supported filesystems.

### 2. Filesystem Monitor

```bash
git config core.fsmonitor true
```

Can improve working-tree change detection where supported.

### 3. Commit-Graph

```bash
git config fetch.writeCommitGraph true
```

Can ask Git to write commit-graph data during fetches.

### 4. Automatic Maintenance

```bash
git config maintenance.auto true
```

Controls automatic maintenance behavior where applicable.

### 5. Inspect Configuration

```bash
git config --list --show-origin
```

Check a particular setting:

```bash
git config --get core.untrackedCache
```

**Important:** Performance settings should be tested against your Git version, operating system, filesystem, and repository size. A setting that helps one environment may not provide measurable improvement in another.

---

# 19. Git Performance Benchmarking

You should measure performance before and after optimization.

Do not assume that a configuration change has improved performance.

### Benchmark `git status`

In Git Bash:

```bash
time git status
```

Run it multiple times.

Compare the first and subsequent runs.

### Benchmark Git Log

```bash
time git log --oneline --all
```

### Benchmark Git Clone

```bash
time git clone <repository-url>
```

### Benchmark Git Fetch

```bash
time git fetch origin
```

### Windows PowerShell Alternative

Use:

```powershell
Measure-Command {
    git status
}
```

For example:

```powershell
Measure-Command {
    git log --oneline --all
}
```

### Compare Results

| Operation | Before | After |
|---|---:|---:|
| Git Status | 5 seconds | 2 seconds |
| Git Log | 8 seconds | 3 seconds |
| Git Clone | 120 seconds | 45 seconds |
| Git Fetch | 30 seconds | 12 seconds |

These are hypothetical values to illustrate benchmarking.

Actual results depend on repository size, hardware, filesystem, network, and Git configuration.

### Professional Benchmarking Rules

1. Use the same repository.
2. Use the same machine.
3. Use similar network conditions.
4. Run commands multiple times.
5. Compare cold and warm runs separately.
6. Record Git version.
7. Change one optimization at a time.

---

# 20. Advanced: Git Trace Performance

Git includes tracing capabilities that help investigate slow commands.

### Enable General Trace

In Git Bash:

```bash
GIT_TRACE=1 git status
```

### Trace Performance

```bash
GIT_TRACE_PERFORMANCE=1 git status
```

This provides timing information for Git operations.

### Trace Setup

```bash
GIT_TRACE_SETUP=1 git status
```

This helps inspect repository and working-tree setup.

### Trace Packfile Operations

```bash
GIT_TRACE_PACK_ACCESS=1 git log --all
```

This can provide information about packfile access.

### Windows PowerShell

Set an environment variable:

```powershell
$env:GIT_TRACE_PERFORMANCE = "1"

git status
```

Remove it afterward:

```powershell
Remove-Item Env:GIT_TRACE_PERFORMANCE
```

### Why Is Tracing Useful?

Suppose:

```bash
git status
```

takes 20 seconds.

Tracing may help identify whether the time is being spent in:

- Repository setup.
- Index refresh.
- Filesystem scanning.
- Object access.
- Other internal operations.

This helps you choose the correct optimization instead of changing random Git settings.

---

# 21. Advanced: Git Repository Maintenance Strategy

A professional team should periodically maintain its repository.

Here is a practical maintenance checklist.

| Activity | Frequency |
|---|---|
| Remove merged feature branches | Regularly |
| Check repository size | Monthly |
| Inspect large objects | When repository grows unexpectedly |
| Run Git maintenance | Automatic or scheduled |
| Review Git LFS usage | Periodically |
| Review dependencies | Regularly |
| Check stale references | Periodically |
| Review repository permissions | Periodically |
| Verify backups | According to backup policy |
| Monitor CI performance | Continuously |

### Suggested Maintenance Commands

Inspect storage:

```bash
git count-objects -vH
```

Check repository integrity:

```bash
git fsck --full
```

Inspect branches:

```bash
git branch -a
```

Prune stale remote-tracking branches:

```bash
git fetch --prune
```

Run maintenance:

```bash
git maintenance run
```

Inspect tags:

```bash
git tag
```

Inspect LFS files:

```bash
git lfs ls-files
```

---

# 22. Important Performance Optimization Comparison

| Technique | Main Purpose | Best Use Case |
|---|---|---|
| Packfiles | Store objects efficiently | General repositories |
| Delta Compression | Reduce repeated object data | Similar file versions |
| Garbage Collection | Clean and reorganize object storage | Repository maintenance |
| Repack | Reorganize packed objects | Many packfiles |
| Commit-Graph | Speed up commit traversal | Large histories |
| Multi-Pack Index | Efficient object lookup across packs | Many packfiles |
| Untracked Cache | Reduce untracked-file scanning | Large working trees |
| FSMonitor | Improve change detection | Large working trees |
| Sparse Checkout | Limit working-tree files | Monorepos |
| Sparse Index | Reduce index overhead | Sparse repositories |
| Partial Clone | Reduce initial object downloads | Large repositories |
| Shallow Clone | Reduce history downloaded | CI/CD |
| Git LFS | Store large binary contents separately | Media and binary assets |

---

# 23. Common Git Performance Problems and Solutions

| Problem | Recommended Investigation or Solution |
|---|---|
| `git status` is slow | Inspect untracked files, filesystem, FSMonitor, and untracked cache |
| Clone takes too long | Consider shallow clone, partial clone, or network improvements |
| Repository is too large | Inspect large objects and consider Git LFS |
| Git log is slow | Inspect commit-graph and history size |
| Too many loose objects | Run normal maintenance |
| Many packfiles | Inspect repack and MIDX |
| Monorepo checkout is slow | Consider sparse checkout and sparse index |
| CI takes too long | Use appropriate shallow clone, caching, and affected-package testing |
| Fetch transfers too much data | Consider partial clone and appropriate refspecs |
| Disk usage keeps growing | Inspect LFS, history, unreachable objects, and packfiles |

---

# 24. Practical Assignment

## Project: Optimize Expense Tracker Repository

We will use your Expense Tracker project.

### Task 1: Inspect Repository Size

Run:

```bash
git count-objects -vH
```

Record the output.

### Task 2: Inspect Git Objects

Run:

```bash
git rev-list --objects --all
```

Identify some large objects.

### Task 3: Inspect Packfiles

Run:

```bash
git count-objects -vH
```

Check:

- Number of loose objects.
- Number of packed objects.
- Number of packfiles.
- Total pack size.

### Task 4: Run Garbage Collection

```bash
git gc
```

Inspect repository storage again.

Compare the results.

### Task 5: Inspect Commit-Graph

```bash
git commit-graph write --reachable
```

Verify:

```bash
git commit-graph verify
```

### Task 6: Enable Untracked Cache

```bash
git update-index --test-untracked-cache
```

If supported:

```bash
git config core.untrackedCache true
```

### Task 7: Benchmark Git Status

Before optimization:

```powershell
Measure-Command {
    git status
}
```

After optimization:

```powershell
Measure-Command {
    git status
}
```

Compare the execution time.

### Task 8: Test Shallow Clone

```bash
git clone --depth=1 <repository-url> expense-tracker-shallow
```

Compare the size with a normal clone.

### Task 9: Test Sparse Checkout

Clone using:

```bash
git clone --filter=blob:none --sparse <repository-url> expense-tracker-sparse
```

Then:

```bash
cd expense-tracker-sparse
```

```bash
git sparse-checkout set frontend
```

Inspect the working tree.

### Task 10: Document Your Results

Create:

```text
docs/git-performance-report.md
```

Document:

- Initial repository size.
- Number of loose objects.
- Number of packfiles.
- Largest objects.
- Maintenance performed.
- Performance before optimization.
- Performance after optimization.
- Techniques that produced measurable improvements.

---

# 25. Git Performance Interview Questions

### Beginner Level

**1. What is Git performance optimization?**

It is the process of improving Git operations by reducing execution time, storage usage, and resource consumption.

**2. What is a Git packfile?**

A packfile stores multiple Git objects together in a compact format.

**3. What is delta compression?**

Delta compression stores differences between related objects instead of storing every object independently.

**4. What is Git garbage collection?**

Git garbage collection performs maintenance tasks such as packing loose objects and removing eligible unnecessary objects.

**5. What is the purpose of `git count-objects`?**

It displays information about loose objects, packed objects, and repository storage.

### Intermediate Level

**6. What is the difference between a packfile and a loose object?**

A loose object is stored individually, while a packfile stores multiple objects together.

**7. What is a commit-graph?**

It is auxiliary metadata that helps Git traverse commit history more efficiently.

**8. What is a Multi-Pack Index?**

It is an index that allows efficient object lookup across multiple packfiles.

**9. What is Sparse Checkout?**

Sparse Checkout limits which tracked files are populated in the working tree.

**10. What is Partial Clone?**

Partial Clone initially omits selected objects and fetches them when needed.

**11. What is a Shallow Clone?**

A shallow clone limits the amount of commit history downloaded.

### Advanced Level

**12. What is the difference between Sparse Checkout and Partial Clone?**

Sparse Checkout controls working-tree contents. Partial Clone controls which Git objects are downloaded initially.

**13. How can you improve `git status` performance?**

Investigate large working trees and untracked files, and consider FSMonitor and untracked cache where supported.

**14. What is the purpose of `git repack`?**

It reorganizes Git objects into packfiles.

**15. Why is Git LFS useful?**

It stores large file contents outside the normal Git object database and tracks them through pointer files.

**16. How do you investigate a slow Git command?**

Use Git tracing options such as `GIT_TRACE_PERFORMANCE` and benchmark the operation.

**17. Why should shallow clones be used carefully?**

They omit history, which can affect merge-base calculations, release automation, and history-dependent operations.

**18. What is the difference between `git gc` and `git maintenance`?**

`git gc` performs garbage collection. `git maintenance` provides a broader maintenance framework that can run multiple optimization tasks.

---

# 26. Phase 81 Revision Notes

| Concept | Important Point |
|---|---|
| Git Performance | Improves speed and resource efficiency |
| Loose Object | Individually stored Git object |
| Packfile | Collection of compressed Git objects |
| Delta Compression | Stores differences between related objects |
| Garbage Collection | Repository maintenance and cleanup |
| Repack | Reorganizes objects into packfiles |
| Commit-Graph | Optimizes commit traversal |
| Multi-Pack Index | Indexes objects across multiple packs |
| Untracked Cache | Reduces repeated untracked-file scanning |
| FSMonitor | Helps identify working-tree changes |
| Sparse Checkout | Limits populated working-tree files |
| Sparse Index | Reduces index overhead for sparse repositories |
| Partial Clone | Downloads selected objects lazily |
| Shallow Clone | Downloads limited commit history |
| Git LFS | Handles large binary files |
| Git Trace | Helps diagnose slow Git operations |
| Benchmarking | Measures actual performance improvements |

---

## Phase 81 Completed

You have now learned how to:

- Understand Git object storage performance.
- Inspect repository size.
- Analyze loose and packed objects.
- Understand packfiles and delta compression.
- Run Git garbage collection.
- Use Git repack.
- Use Git maintenance.
- Optimize commit history traversal.
- Understand Multi-Pack Index.
- Improve `git status` performance.
- Optimize large working trees.
- Use Sparse Checkout and Sparse Index.
- Use Partial Clone and Shallow Clone.
- Optimize Git LFS usage.
- Benchmark Git operations.
- Troubleshoot slow Git commands.

**Next: Phase 82 – Advanced Git Plumbing Commands**

We will explore low-level Git commands that interact directly with Git's internal object database, index, references, and repository structures.