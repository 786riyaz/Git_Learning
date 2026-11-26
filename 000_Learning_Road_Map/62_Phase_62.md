# Phase 62: Git Large File Storage (Git LFS) – Complete Learning Guide

## 1. What Is Git LFS?

**Git LFS (Large File Storage) is an extension of Git that allows you to manage large files without storing their complete contents directly in Git's normal object database.**

Git is designed to manage source code and version history efficiently.

However, projects sometimes contain large files such as:

- Videos.
- Audio files.
- High-resolution images.
- Photoshop files.
- Machine learning models.
- 3D models.
- Large datasets.
- Game assets.

Managing these files directly with normal Git can make repositories unnecessarily large.

Git LFS solves this problem by storing large file contents on a separate LFS storage server and keeping small pointer files inside the Git repository.

### Simple Definition

Git LFS is a Git extension that replaces large files in Git commits with small pointer files while storing the actual file contents on an LFS server.

### Example

Suppose your project contains:

```text
video-editor/
│
├── src/
│   └── app.js
│
├── assets/
│   ├── logo.png
│   ├── intro.mp4
│   └── background.wav
│
└── README.md
```

File sizes:

| File | Size |
|---|---:|
| `app.js` | 20 KB |
| `logo.png` | 2 MB |
| `intro.mp4` | 500 MB |
| `background.wav` | 100 MB |
| `README.md` | 5 KB |

Normal Git stores file contents as Git objects.

If you repeatedly modify large binary files, repository storage can grow significantly.

With Git LFS, the actual large files are stored separately, while Git tracks lightweight pointer files.

---

# 2. Why Do We Need Git LFS?

Let's understand the problem with normal Git.

### Scenario: Working with Videos

Suppose you have a video file:

```text
intro.mp4
```

Its size is:

```text
500 MB
```

You commit it:

```bash
git add intro.mp4

git commit -m "feat: add intro video"
```

Later, you modify the video slightly and commit again.

```bash
git add intro.mp4

git commit -m "fix: update intro video"
```

Even if you make a small change to the video, Git generally stores another complete version of the file as a new Blob object.

Git's packfiles can compress and delta-encode objects where possible, but large binary files often do not compress or delta efficiently.

As a result, repository storage can grow considerably.

### Problems with Large Files in Normal Git

| Problem | Explanation |
|---|---|
| Repository growth | Large binary files increase repository storage |
| Clone time | Developers may need to download large repository history |
| Fetch overhead | Large objects can increase transfer requirements |
| Binary diffs | Git cannot provide meaningful text-based diffs for most binary files |
| Storage efficiency | Repeated versions of large files can consume substantial space |

### How Git LFS Helps

Git LFS separates Git history from large file contents.

Instead of storing the complete file in the normal Git object database, Git stores a small pointer file.

The actual file is stored on the LFS server.

---

# 3. Understanding Git LFS Architecture

This is the most important concept in this phase.

Let's understand how Git LFS works internally.

### Without Git LFS

```text
Developer
    |
    v
Git Repository
    |
    v
Git Object Database
    |
    +---- app.js
    |
    +---- logo.png
    |
    +---- intro.mp4
    |
    +---- background.wav
```

All committed file contents are stored as Git objects.

### With Git LFS

```text
                 Developer
                     |
                     v
                 Git Commit
                     |
             -------------------
             |                 |
             v                 v
        Git Repository      LFS Server
             |                 |
             v                 v
       Pointer Files       Actual Files
             |                 |
             |                 |
             v                 v
         intro.mp4       intro.mp4
         pointer         500 MB file
```

The Git repository stores the pointer.

The LFS server stores the actual file.

### Important

Git LFS does not eliminate Git's normal version control system.

It changes how selected large files are stored and transferred.

You still use normal Git commands:

```bash
git add .
git commit
git push
git pull
```

Git LFS integrates with these operations through Git's filter and transfer mechanisms.

---

# 4. Understanding Git LFS Pointer Files

A pointer file is a small text file that represents a large file stored in LFS.

For example, suppose you track:

```text
intro.mp4
```

The actual file is 500 MB.

But Git stores a small pointer similar to:

```text
version https://git-lfs.github.com/spec/v1
oid sha256:8f1d2e3a4b5c6d7e8f9012345678901234567890123456789012345678901234
size 524288000
```

Let's understand each field.

| Field | Meaning |
|---|---|
| `version` | Identifies the Git LFS pointer specification |
| `oid sha256` | SHA-256 identifier of the actual file contents |
| `size` | Original file size in bytes |

### What Is OID?

OID means Object Identifier.

Git LFS uses SHA-256 to identify the actual file content.

For example:

```text
oid sha256:abc123...
```

This identifier helps Git LFS locate the corresponding file on the LFS server.

### Important Difference

Normal Git objects and Git LFS objects are different.

| Feature | Git Object | Git LFS Object |
|---|---|---|
| Storage | Git object database | LFS storage |
| Identification | Git repository object hash | SHA-256 OID |
| Purpose | Store Git-tracked content and metadata | Store large file content |
| Pointer | Not required | Represented in Git repository |

---

# 5. Installing Git LFS on Windows

Since you use Windows, let's understand the installation process.

Git LFS is an extension that works with Git.

### Step 1: Download Git LFS

Official website:

[Git LFS official website](https://git-lfs.com/?utm_source=chatgpt.com)

You can also find installation instructions in the official repository:

[Git LFS GitHub repository](https://github.com/git-lfs/git-lfs?utm_source=chatgpt.com)

Download and install Git LFS for Windows.

### Step 2: Verify Installation

Open Git Bash, PowerShell, or the VS Code terminal.

Execute:

```bash
git lfs version
```

Example output:

```text
git-lfs/3.x.x
```

The exact version depends on your installation.

### Step 3: Initialize Git LFS

Execute:

```bash
git lfs install
```

This configures Git LFS integration for your user account.

Typical output:

```text
Git LFS initialized.
```

### What Does `git lfs install` Do?

It configures Git's LFS filter and related settings so that Git LFS can process files during Git operations.

It does not automatically start tracking every large file.

You must explicitly configure which files should use Git LFS.

---

# 6. Tracking Large Files with Git LFS

Now let's learn how to track files using Git LFS.

Suppose your project contains:

```text
video-editor/
│
├── assets/
│   ├── intro.mp4
│   ├── background.wav
│   └── logo.png
│
├── src/
│   └── app.js
│
└── README.md
```

You want to track:

- `.mp4`
- `.wav`
- `.psd`

using Git LFS.

### Step 1: Initialize Git LFS

```bash
git lfs install
```

### Step 2: Track File Extensions

```bash
git lfs track "*.mp4"

git lfs track "*.wav"

git lfs track "*.psd"
```

### Step 3: Check `.gitattributes`

Git LFS automatically updates:

```text
.gitattributes
```

Example:

```gitattributes
*.mp4 filter=lfs diff=lfs merge=lfs -text
*.wav filter=lfs diff=lfs merge=lfs -text
*.psd filter=lfs diff=lfs merge=lfs -text
```

### Understanding These Attributes

| Attribute | Purpose |
|---|---|
| `filter=lfs` | Uses Git LFS filters |
| `diff=lfs` | Uses LFS-aware diff handling |
| `merge=lfs` | Uses LFS-aware merge handling |
| `-text` | Disables Git text normalization for these files |

### Step 4: Add Files

```bash
git add .gitattributes

git add assets/intro.mp4

git add assets/background.wav
```

### Step 5: Commit

```bash
git commit -m "feat: add media assets"
```

Now Git stores pointer files in its normal object database and uploads the actual LFS objects when pushing to a supported remote.

### Step 6: Push

```bash
git push origin main
```

Git and Git LFS coordinate the push.

The Git commit and the corresponding LFS objects must both be available on the remote for a complete checkout.

---

# 7. Understanding `.gitattributes` in Git LFS

You have already learned `.gitattributes` in Phase 61.

Now let's understand its relationship with Git LFS.

When you execute:

```bash
git lfs track "*.mp4"
```

Git LFS updates:

```text
.gitattributes
```

Example:

```gitattributes
*.mp4 filter=lfs diff=lfs merge=lfs -text
```

This tells Git how to process matching files.

### Why Is `.gitattributes` Important?

Suppose another developer clones your repository.

Git needs to know which files are managed through LFS.

The `.gitattributes` file provides that information.

Therefore, you should commit it.

```bash
git add .gitattributes

git commit -m "chore: configure git lfs"
```

### Important Difference

| File | Purpose |
|---|---|
| `.gitignore` | Defines files Git should ignore |
| `.gitattributes` | Defines how Git handles files |
| Git LFS pointer | Represents an actual file stored in LFS |

**Remember:** `.gitattributes` is part of the Git repository and should normally be shared with the team.

---

# 8. Understanding Git LFS Commands

Let's explore important Git LFS commands.

## A. Check Git LFS Version

```bash
git lfs version
```

Displays the installed Git LFS version.

## B. Initialize Git LFS

```bash
git lfs install
```

Configures Git LFS integration.

## C. Track File Types

```bash
git lfs track "*.mp4"
```

Starts tracking matching files through LFS.

## D. List Tracked Patterns

```bash
git lfs track
```

Displays patterns configured for Git LFS.

You can also inspect:

```bash
cat .gitattributes
```

## E. Check LFS Files

```bash
git lfs ls-files
```

Lists Git LFS files known to the current repository.

For example:

```text
abc123 * assets/intro.mp4
def456 * assets/background.wav
```

The exact output depends on the repository.

## F. Check LFS Environment

```bash
git lfs env
```

Displays Git LFS environment information, including relevant configuration and endpoint details.

## G. Check LFS Status

```bash
git lfs status
```

Displays the LFS-related state of files in the working tree and index.

## H. Fetch LFS Objects

```bash
git lfs fetch
```

Downloads LFS objects from the configured remote without necessarily checking them out into the working directory.

## I. Pull LFS Objects

```bash
git lfs pull
```

Fetches and checks out the LFS objects required by the current checkout.

## J. Prune Local LFS Objects

```bash
git lfs prune
```

Removes local LFS objects that Git LFS determines are no longer needed according to its retention rules.

**Important:** Do not use pruning as a way to delete remote LFS storage. It cleans local cached objects, not the remote repository's LFS storage.

---

# 9. Understanding Git LFS Push and Pull Workflow

Let's understand the complete workflow.

Suppose you are working on a project containing:

```text
assets/intro.mp4
```

You configure:

```bash
git lfs track "*.mp4"
```

Now:

```bash
git add .gitattributes

git add assets/intro.mp4

git commit -m "feat: add intro video"
```

Then:

```bash
git push origin main
```

### What Happens During Push?

Conceptually:

1. Git identifies the commit being pushed.
2. Git LFS identifies required LFS objects.
3. Git LFS uploads missing large objects to the LFS server.
4. Git pushes the normal Git commit and pointer file references.
5. The remote repository now has the Git history and corresponding LFS objects.

### What Happens During Clone?

Another developer executes:

```bash
git clone https://github.com/username/video-editor.git
```

Git downloads the repository.

Git LFS then downloads the actual large files during checkout when LFS smudging is enabled.

The developer receives:

```text
assets/
└── intro.mp4
```

with the actual file contents, not merely the pointer text.

### Clone Without Downloading LFS Files Immediately

You can use:

```bash
GIT_LFS_SKIP_SMUDGE=1 git clone https://github.com/username/video-editor.git
```

This prevents automatic downloading of LFS objects during checkout.

Later, download them using:

```bash
git lfs pull
```

This environment-variable example uses POSIX-style syntax, suitable for Git Bash.

---

# 10. Git LFS with GitHub

GitHub supports Git LFS.

You can store large files through Git LFS instead of placing their complete contents in normal Git objects.

Official documentation:

[GitHub Git LFS documentation](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-git-large-file-storage?utm_source=chatgpt.com)

### Example Workflow

Create a repository:

```bash
mkdir media-project

cd media-project

git init
```

Add GitHub remote:

```bash
git remote add origin https://github.com/username/media-project.git
```

Initialize LFS:

```bash
git lfs install
```

Track video files:

```bash
git lfs track "*.mp4"
```

Add files:

```bash
git add .

git commit -m "feat: add media files"
```

Push:

```bash
git push -u origin main
```

GitHub receives the Git objects and LFS objects through their respective mechanisms.

### Important GitHub Considerations

GitHub has LFS storage and bandwidth quotas depending on the applicable account and plan.

Large files and frequent downloads can consume these quotas.

Check the current limits before planning a project with significant media storage requirements.

---

# 11. Git LFS with GitLab

GitLab also supports Git LFS.

Official documentation:

[GitLab Git LFS documentation](https://docs.gitlab.com/topics/git/lfs/?utm_source=chatgpt.com)

### Example Workflow

Initialize:

```bash
git lfs install
```

Track files:

```bash
git lfs track "*.mp4"

git lfs track "*.zip"
```

Add and commit:

```bash
git add .gitattributes

git add .

git commit -m "feat: add large project assets"
```

Push:

```bash
git push origin main
```

GitLab handles Git repository data and LFS storage according to its configuration and applicable limits.

### Important

GitLab administrators can configure LFS behavior and storage policies for self-managed instances.

For GitLab.com, available storage and bandwidth depend on the applicable plan and policies.

---

# 12. Git LFS Storage and Bandwidth

Git LFS stores large file contents separately from normal Git repository objects.

However, this does not mean storage and bandwidth are unlimited.

Let's understand the two concepts.

## A. Storage

Storage is the amount of space occupied by LFS objects on the server.

Example:

| File | Size |
|---|---:|
| `intro.mp4` | 500 MB |
| `background.wav` | 100 MB |
| `model.bin` | 1 GB |

Total stored content:

```text
1.6 GB
```

Actual storage consumption can differ based on object deduplication and provider accounting policies.

## B. Bandwidth

Bandwidth measures the amount of data transferred.

Suppose:

- One developer downloads a 500 MB file.
- Ten developers download the same file.

The downloads can consume approximately:

```text
500 MB × 10 = 5 GB
```

Actual provider accounting may differ.

### Why Does This Matter?

A project containing large assets may consume significant bandwidth when:

- New developers clone the repository.
- CI/CD pipelines download LFS files.
- Developers switch branches requiring different large files.
- Files are downloaded repeatedly.

### Professional Recommendation

Use Git LFS for large files that genuinely need version control.

For very large media libraries or datasets, consider whether dedicated object storage is more appropriate.

---

# 13. Git LFS vs Normal Git

Let's compare them.

| Feature | Normal Git | Git LFS |
|---|---|---|
| Main purpose | Version control | Version control for large files through external storage |
| File contents | Stored as Git objects | Stored as LFS objects |
| Git history | Contains file contents | Contains pointer files |
| Large binary files | Can increase repository size significantly | Keeps large contents outside normal Git objects |
| Text files | Excellent | Usually unnecessary |
| Binary files | Supported | Better suited for large binary files |
| Storage | Git object database | Separate LFS storage |
| Commands | Standard Git | Git commands plus LFS extension |

### When Should You Use Normal Git?

Use normal Git for:

- JavaScript files.
- TypeScript files.
- HTML.
- CSS.
- JSON.
- Markdown.
- Configuration files.
- Small source assets.

### When Should You Use Git LFS?

Consider Git LFS for:

- Large videos.
- Large audio files.
- Large design files.
- Machine learning models.
- Large binary assets.
- 3D models.
- Game assets.

### Important

Git LFS is not automatically better for every binary file.

For small images and other small assets, normal Git may be perfectly adequate.

---

# 14. Migrating Existing Git History to Git LFS

Suppose you already committed large files using normal Git.

Later, you decide to migrate them to Git LFS.

Simply executing:

```bash
git lfs track "*.mp4"
```

does not migrate files that are already present in Git history.

It only configures future handling.

To migrate existing history, Git LFS provides:

```bash
git lfs migrate
```

### Step 1: Inspect Existing Files

```bash
git lfs migrate info
```

This helps identify files that may be suitable for migration.

### Step 2: Migrate Existing History

For example:

```bash
git lfs migrate import --include="*.mp4"
```

This rewrites history so matching files are represented using LFS pointers.

You can also specify multiple patterns:

```bash
git lfs migrate import --include="*.mp4,*.zip,*.psd"
```

### Step 3: Inspect the Result

```bash
git lfs ls-files
```

### Step 4: Push Rewritten History

History migration changes commit hashes.

If the affected branches already exist on a remote, you may need to force-push the rewritten history:

```bash
git push --force-with-lease origin main
```

You may also need to push other affected branches and tags, depending on the migration.

### Critical Warning

History rewriting affects everyone collaborating on the repository.

Before migration:

1. Create a backup.
2. Coordinate with the team.
3. Review all affected branches and tags.
4. Understand the consequences of rewriting shared history.
5. Plan how collaborators will update their local repositories.

Do not perform history migration casually on a shared production repository.

---

# 15. Removing Files from Git LFS Tracking

Suppose you previously configured:

```bash
git lfs track "*.mp4"
```

Now you want to stop tracking future `.mp4` files using Git LFS.

Execute:

```bash
git lfs untrack "*.mp4"
```

This updates `.gitattributes`.

Check:

```bash
git lfs track
```

### Important

`git lfs untrack` does not automatically convert existing LFS-managed files in Git history back into normal Git objects.

It changes the tracking pattern for future additions.

If you need to convert existing LFS content back to normal Git storage, you need a migration operation.

For example:

```bash
git lfs migrate export --include="*.mp4"
```

This rewrites matching history and should be treated with the same caution as LFS import migration.

---

# 16. Git LFS with Shallow Clones and CI/CD

Git LFS is also important in CI/CD pipelines.

Suppose your GitHub Actions workflow checks out a repository containing LFS-managed files.

The checkout action supports LFS.

Example:

```yaml
name: Build Project

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4
        with:
          lfs: true

      - name: Verify Files
        run: ls -la

      - name: Build Application
        run: npm run build
```

The `lfs: true` option tells the checkout action to retrieve Git LFS files.

### Important

If your build requires LFS-managed files, ensure your CI/CD checkout process downloads them.

Otherwise, the build may receive pointer files instead of the actual assets.

Also ensure that the CI/CD environment has the required permissions to access private LFS objects.

---

# 17. Common Git LFS Errors

| Error | Possible Reason | Solution |
|---|---|---|
| `git: 'lfs' is not a git command` | Git LFS not installed or not on PATH | Install Git LFS |
| LFS files appear as pointer text | LFS objects were not downloaded | Execute `git lfs pull` |
| Push rejected due to large file | File was committed using normal Git and exceeds remote limits | Migrate the file to LFS if supported |
| Authentication failed | Missing or invalid credentials | Configure remote authentication |
| LFS quota exceeded | Storage or bandwidth limit reached | Review provider quotas |
| LFS files missing after clone | LFS checkout did not complete | Execute `git lfs pull` |
| File not tracked by LFS | Pattern not configured | Execute `git lfs track` |
| Existing file still stored normally | It was committed before LFS tracking | Migrate existing history |

### Useful Troubleshooting Commands

```bash
git lfs version
```

```bash
git lfs env
```

```bash
git lfs track
```

```bash
git lfs ls-files
```

```bash
git lfs status
```

```bash
git lfs pull
```

```bash
git check-attr filter -- assets/intro.mp4
```

The final command helps you check which filter attribute Git applies to a particular file.

---

# 18. Practical Project – Configure Git LFS

Let's create a project that contains source code and large media files.

### Step 1: Create Project

```bash
mkdir media-library

cd media-library

git init
```

### Step 2: Initialize Git LFS

```bash
git lfs install
```

### Step 3: Create Project Structure

```text
media-library/
│
├── src/
│   └── app.js
│
├── assets/
│   ├── intro.mp4
│   ├── background.wav
│   └── logo.png
│
└── README.md
```

You can use actual media files or sample files for practice.

### Step 4: Track Large File Types

```bash
git lfs track "*.mp4"

git lfs track "*.wav"
```

### Step 5: Inspect `.gitattributes`

```bash
cat .gitattributes
```

Expected:

```gitattributes
*.mp4 filter=lfs diff=lfs merge=lfs -text
*.wav filter=lfs diff=lfs merge=lfs -text
```

### Step 6: Add Files

```bash
git add .gitattributes

git add .
```

### Step 7: Inspect LFS Files

```bash
git lfs ls-files
```

### Step 8: Commit

```bash
git commit -m "feat: add media assets"
```

### Step 9: Add Remote

```bash
git remote add origin https://github.com/username/media-library.git
```

Replace the URL with your actual repository URL.

### Step 10: Push

```bash
git push -u origin main
```

### Step 11: Verify

Check your remote repository and confirm that the Git LFS-managed files are available.

---

# 19. Important Git LFS Interview Questions

### Q1. What is Git LFS?

Git LFS is a Git extension that stores large file contents separately from normal Git objects while keeping pointer files in Git history.

### Q2. Why do we need Git LFS?

To manage large binary files without unnecessarily increasing the size of normal Git repository history.

### Q3. What is a Git LFS pointer file?

A small text file that identifies the actual LFS object using its SHA-256 OID and size.

### Q4. Where are actual Git LFS files stored?

On an LFS storage server associated with the remote Git hosting service or configured LFS endpoint.

### Q5. What is `.gitattributes`?

A configuration file that defines how Git handles specific files, including Git LFS filters.

### Q6. How do you install Git LFS?

Install Git LFS and execute:

```bash
git lfs install
```

### Q7. How do you track MP4 files?

```bash
git lfs track "*.mp4"
```

### Q8. How do you list tracked LFS files?

```bash
git lfs ls-files
```

### Q9. What is the difference between Git and Git LFS?

Normal Git stores file contents in its object database. Git LFS stores selected large file contents separately and tracks pointer files in Git.

### Q10. Does Git LFS replace Git?

No. Git LFS extends Git to manage large files.

### Q11. What does `git lfs pull` do?

It downloads and checks out the LFS objects needed by the current working tree.

### Q12. What does `git lfs fetch` do?

It downloads LFS objects from the remote without necessarily checking them out.

### Q13. What does `git lfs untrack` do?

It removes a tracking pattern from Git LFS configuration.

### Q14. Does `git lfs untrack` convert existing files back to normal Git objects?

No. Existing history requires an appropriate migration operation.

### Q15. What does `git lfs migrate import` do?

It rewrites Git history to replace matching file contents with Git LFS pointer files.

### Q16. What is the purpose of SHA-256 in Git LFS?

It identifies the content of an LFS object.

### Q17. Can GitHub and GitLab support Git LFS?

Yes. Both platforms support Git LFS, subject to their applicable configuration, storage, and bandwidth limits.

### Q18. Why should `.gitattributes` be committed?

It allows other developers and Git environments to identify which files should be processed through Git LFS.

### Q19. What happens if a developer clones a repository without downloading LFS objects?

They may see pointer files instead of the actual large file contents until the required LFS objects are downloaded.

### Q20. Is Git LFS suitable for every binary file?

No. It is most useful for large binary files that need version control. Small assets can generally remain in normal Git.

---

# 20. Knowledge Check

Try answering these questions before moving to the next phase.

1. What is Git LFS?
2. Why do we need Git LFS?
3. What problems can large binary files cause in normal Git?
4. How does Git LFS architecture work?
5. What is a pointer file?
6. What does OID mean?
7. Why does Git LFS use SHA-256?
8. Where are actual LFS objects stored?
9. How do you install Git LFS?
10. What does `git lfs install` do?
11. How do you track `.mp4` files?
12. What is `.gitattributes`?
13. What does `filter=lfs` mean?
14. What is the purpose of `git lfs ls-files`?
15. What does `git lfs fetch` do?
16. What does `git lfs pull` do?
17. What is the difference between `git lfs fetch` and `git lfs pull`?
18. What happens when you push LFS-managed files?
19. What happens when you clone a repository containing LFS files?
20. What is the difference between Git LFS and normal Git?
21. What are Git LFS storage and bandwidth?
22. How do you migrate existing Git history to LFS?
23. Why is history migration dangerous in shared repositories?
24. What does `git lfs untrack` do?
25. Does untracking a file remove its existing LFS history?
26. How do you check which LFS patterns are configured?
27. How do you troubleshoot missing LFS files?
28. How do you configure GitHub Actions to download LFS files?
29. Should JavaScript and TypeScript files be tracked using Git LFS?
30. When should you consider object storage instead of Git LFS?

---

# 21. Final Revision – Phase 62

| Concept | Command |
|---|---|
| Check Git LFS version | `git lfs version` |
| Initialize Git LFS | `git lfs install` |
| Track MP4 files | `git lfs track "*.mp4"` |
| Track ZIP files | `git lfs track "*.zip"` |
| Stop tracking a pattern | `git lfs untrack "*.mp4"` |
| List tracking patterns | `git lfs track` |
| List LFS files | `git lfs ls-files` |
| Check LFS status | `git lfs status` |
| Inspect LFS environment | `git lfs env` |
| Download LFS objects | `git lfs fetch` |
| Download and check out LFS objects | `git lfs pull` |
| Remove unnecessary local LFS objects | `git lfs prune` |
| Inspect matching file attributes | `git check-attr filter -- filename` |
| Inspect migration candidates | `git lfs migrate info` |
| Migrate files into LFS | `git lfs migrate import --include="*.mp4"` |
| Export files from LFS | `git lfs migrate export --include="*.mp4"` |

## Five Things You Must Remember

1. Git LFS is designed for managing large files in Git repositories.
2. Git stores small pointer files, while actual large files are stored separately on an LFS server.
3. `.gitattributes` defines which files should use Git LFS.
4. `git lfs track` configures future tracking; it does not automatically migrate existing Git history.
5. Git LFS has separate storage and bandwidth considerations.

---

## Next Phase

**Phase 63: Git Advanced Diff and Merge – Complete Learning Guide**

In the next phase, we will explore:

- Understanding Git Diff internally.
- Comparing working tree, staging area, and commits.
- Advanced `git diff` options.
- Comparing branches and commits.
- Word-level and color-based diffs.
- Diff algorithms.
- Custom diff tools.
- Understanding merge strategies.
- Three-way merge.
- Recursive and ort merge strategies.
- Merge drivers.
- Conflict resolution strategies.
- Advanced merge options.
- Practical examples and interview questions.