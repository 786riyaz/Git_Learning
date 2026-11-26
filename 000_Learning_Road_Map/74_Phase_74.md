# Phase 74: Repository Maintenance – Complete Learning Guide

## 1. What Is Repository Maintenance?

**Repository maintenance** is the process of regularly managing, cleaning, optimizing, securing, and organizing a Git repository to keep it healthy and efficient.

As a project grows, its repository accumulates:

- Old branches.
- Unused tags.
- Large files and binary assets.
- Outdated dependencies.
- Unnecessary Git objects.
- Outdated documentation.
- Old collaborators and access permissions.
- Broken CI/CD workflows.

Without regular maintenance, a repository can become difficult to manage, slower to clone, harder to understand, and more vulnerable to security problems.

### Why Is Repository Maintenance Important?

| Benefit | Explanation |
|---|---|
| Better performance | Reduces unnecessary repository data and improves Git operations. |
| Smaller repository size | Helps control large files and unnecessary history. |
| Clean branches | Removes obsolete feature and bug-fix branches. |
| Better collaboration | Makes it easier for developers to understand the project. |
| Improved security | Removes unnecessary access and helps identify exposed credentials. |
| Reliable releases | Keeps release tags and documentation organized. |
| Easier onboarding | New developers can understand and set up the project more easily. |

---

# 2. Signs of an Unhealthy Repository

Consider a Next.js and Node.js Expense Tracker application.

After two years of development, the repository might contain:

```text
expense-tracker/
│
├── src/
├── frontend/
├── backend/
├── node_modules/
├── old-backup/
├── unused-assets/
├── documentation-old/
├── README.md
├── package.json
└── package-lock.json
```

The repository may also have:

- 50 old feature branches.
- 20 unused release tags.
- Several outdated dependencies.
- Large video files committed accidentally.
- Broken GitHub Actions workflows.
- Former developers who still have repository access.
- Missing setup instructions.

These are signs that the repository needs maintenance.

### Repository Health Checklist

| Area | What to Check |
|---|---|
| Branches | Remove obsolete branches. |
| Tags | Review release tags. |
| Git history | Check unnecessary large files. |
| Git objects | Check repository size and integrity. |
| Dependencies | Update outdated packages. |
| Documentation | Update README and contribution guides. |
| Security | Review access permissions and secrets. |
| CI/CD | Ensure workflows are working. |
| Backups | Maintain repository backups. |
| Releases | Keep release information organized. |

---

# 3. Branch Cleanup

Branches are one of the most common sources of repository clutter.

Suppose your project has these branches:

```text
main
develop
feature/login
feature/register
feature/expense-export
feature/dashboard
bugfix/login-error
bugfix/payment-error
old-feature-1
old-feature-2
```

Some branches may have already been merged into `main` and are no longer required.

Git provides commands to identify and remove them.

## 3.1 List Local Branches

```bash
git branch
```

Example:

```text
  bugfix/login-error
  develop
  feature/dashboard
  feature/expense-export
  feature/login
* main
```

The `*` indicates your current branch.

## 3.2 Identify Merged Branches

```bash
git branch --merged main
```

This displays local branches whose commits are reachable from `main`.

Example:

```text
  feature/login
  feature/dashboard
* main
```

These branches have been merged into `main` according to Git's commit history.

**Important:** This command can also display `main` itself. Do not blindly delete every branch in the output.

Also, a branch being merged does not necessarily mean it is safe to delete. Check whether it is protected, used for releases, or needed by your team.

## 3.3 Delete a Merged Local Branch

```bash
git branch -d feature/login
```

The `-d` option performs a safety check.

If Git determines that the branch contains unmerged work, it normally refuses to delete it.

Example:

```text
Deleted branch feature/login (was a1b2c3d).
```

## 3.4 Force Delete a Local Branch

```bash
git branch -D feature/login
```

Difference:

| Command | Meaning |
|---|---|
| `git branch -d` | Deletes a branch only when Git considers it safely merged. |
| `git branch -D` | Force deletes the branch, even if it contains unmerged commits. |

**Warning:** Use `-D` only when you are certain the branch's work is no longer needed.

## 3.5 Delete a Remote Branch

Suppose the remote repository contains:

```text
origin/feature/login
origin/feature/register
origin/feature/dashboard
```

To delete a remote branch:

```bash
git push origin --delete feature/login
```

This requests deletion of the actual branch on the remote repository.

You can inspect remote branches using:

```bash
git branch -r
```

## 3.6 Identify Merged Remote-Tracking Branches

```bash
git branch -r --merged origin/main
```

This identifies remote-tracking branches whose commits are reachable from `origin/main`.

Remember that remote-tracking branches are local references representing the last fetched remote state. They are not the remote branches themselves.

Before deleting an actual remote branch, verify the team's policy and check the branch on the hosting platform.

---

# 4. Pruning Stale Remote-Tracking Branches

This is an important repository maintenance concept.

Suppose a remote developer creates:

```text
feature/login
feature/register
feature/dashboard
```

Later, all three branches are deleted from GitHub.

However, your local Git repository might still show:

```text
origin/feature/login
origin/feature/register
origin/feature/dashboard
```

These are stale remote-tracking references.

Git provides the `--prune` option to remove them.

## 4.1 Fetch and Prune

```bash
git fetch --prune
```

This command:

1. Fetches updates from the remote.
2. Checks which remote-tracking branches no longer exist.
3. Removes their stale local references.

## 4.2 Prune a Specific Remote

```bash
git remote prune origin
```

This removes stale remote-tracking references associated with `origin`.

## 4.3 Configure Automatic Pruning

You can enable pruning globally:

```bash
git config --global fetch.prune true
```

Now regular fetch operations will prune stale remote-tracking references.

### Important Difference

| Command | What It Deletes |
|---|---|
| `git fetch --prune` | Stale local remote-tracking references. |
| `git remote prune origin` | Stale local remote-tracking references for `origin`. |
| `git push origin --delete branch` | The actual remote branch. |
| `git branch -d branch` | A local branch. |

**Remember:** Pruning does not delete actual branches from GitHub or GitLab.

---

# 5. Git Tag Maintenance

Tags are used to identify important points in Git history, particularly software releases.

Example:

```text
v1.0.0
v1.1.0
v1.2.0
v2.0.0
```

Over time, you may need to inspect or remove tags.

## 5.1 List All Tags

```bash
git tag
```

Example:

```text
v1.0.0
v1.1.0
v1.2.0
v2.0.0
```

## 5.2 Search Tags

```bash
git tag -l "v1.*"
```

Example:

```text
v1.0.0
v1.1.0
v1.2.0
```

## 5.3 Inspect a Tag

```bash
git show v1.0.0
```

This displays information about the tagged object.

For an annotated tag, you can see its tag message, tagger information, and target commit.

## 5.4 Delete a Local Tag

```bash
git tag -d v1.0.0
```

This removes the local tag reference.

It does not delete the associated commit.

## 5.5 Delete a Remote Tag

```bash
git push origin --delete v1.0.0
```

Alternative syntax:

```bash
git push origin :refs/tags/v1.0.0
```

This deletes the remote tag.

### Important: Be Careful With Release Tags

Suppose you published:

```text
v1.0.0
```

and users downloaded your application using that release.

Deleting or moving the tag can cause confusion because the same version may no longer refer to the same commit.

Professional practice:

- Avoid deleting published release tags.
- Avoid moving existing release tags.
- Create a new version for a new release.
- Keep release tags consistent with Semantic Versioning.

---

# 6. Inspect Repository Size

As a repository grows, it is important to understand how much storage it uses.

Git stores repository objects inside the `.git` directory.

You can inspect repository storage using Git commands.

## 6.1 Check Git Object Storage

```bash
git count-objects -vH
```

Example:

```text
count: 120
size: 480.00 KiB
in-pack: 1500
packs: 2
size-pack: 25.50 MiB
prune-packable: 10
garbage: 0
size-garbage: 0 bytes
```

Explanation:

| Field | Meaning |
|---|---|
| `count` | Number of loose objects. |
| `size` | Approximate size of loose objects. |
| `in-pack` | Number of objects stored in packfiles. |
| `packs` | Number of packfiles. |
| `size-pack` | Combined size of packfiles. |
| `prune-packable` | Objects that could potentially be pruned from loose storage after packing. |
| `garbage` | Number of invalid or temporary files found in object storage. |
| `size-garbage` | Approximate size of those garbage files. |

The `.git` directory also contains metadata, references, logs, configuration, and other files, so this output is not necessarily the exact total size of `.git`.

## 6.2 Find Objects Stored in Repository History

```bash
git rev-list --objects --all
```

This lists objects reachable from all refs, including their paths where available.

Example:

```text
a1b2c3d README.md
b2c3d4e package.json
c3d4e5f src/app.js
d4e5f6g public/demo-video.mp4
```

This is useful when investigating large files that have entered repository history.

## 6.3 Inspect File Sizes in the Current Commit

```bash
git ls-tree -r -l HEAD
```

Example:

```text
100644 blob a1b2c3d  1024 README.md
100644 blob b2c3d4e  2048 package.json
100644 blob c3d4e5f  5242880 public/demo.mp4
```

The command displays the file entries and sizes recorded in the current commit.

**Important:** This only examines the current commit, not every historical version of every file.

## 6.4 Find Large Historical Objects

On Git Bash or a compatible Unix-like shell:

```bash
git verify-pack -v .git/objects/pack/*.idx
```

This displays information about packed objects, including their sizes.

For a repository with several packfiles, the command can produce substantial output.

You can sort the results to investigate large objects, but remember that `verify-pack` output includes several object types and additional columns. Interpret the output carefully rather than assuming every large object is a file.

---

# 7. Git Garbage Collection

Git uses an internal storage mechanism to manage objects efficiently.

Over time, a repository can accumulate loose objects and obsolete internal data.

Git provides **Garbage Collection (GC)** to optimize repository storage.

## 7.1 What Is Git Garbage Collection?

Garbage collection is the process of:

- Packing loose objects.
- Compressing repository data.
- Optimizing packfiles.
- Removing eligible unreachable objects after appropriate expiration periods.
- Improving storage efficiency.

Git automatically performs maintenance in many situations, so you do not need to run GC after every commit.

## 7.2 Run Garbage Collection

```bash
git gc
```

Git performs repository maintenance.

## 7.3 Automatic Garbage Collection

```bash
git gc --auto
```

This asks Git to perform automatic maintenance when it considers it necessary.

## 7.4 Aggressive Garbage Collection

```bash
git gc --aggressive
```

This asks Git to spend more effort optimizing object storage.

However:

- It can take significantly longer.
- It can consume more CPU and memory.
- It is not necessary for routine maintenance.
- It does not guarantee a dramatic size reduction.

Use it only when there is a specific reason.

## 7.5 Git Repack

```bash
git repack -a -d
```

This repacks objects into more efficient packfiles and removes redundant packfiles where possible.

Git GC already performs repacking as part of its maintenance.

## 7.6 Git Prune

```bash
git prune
```

This removes unreachable objects that are eligible for pruning.

**Warning:** Avoid running low-level pruning commands casually.

Git normally protects recently unreachable objects through expiration and reflog-related safety mechanisms.

In particular, avoid:

```bash
git gc --prune=now
```

unless you understand the consequences and have a verified backup.

Running aggressive pruning while another Git process is operating on the repository can also be dangerous.

Never manually delete files from:

```text
.git/objects/
```

You can corrupt the repository.

## 7.7 Git Maintenance Commands

Modern Git versions also provide a maintenance command.

Check your Git version:

```bash
git --version
```

Start scheduled maintenance:

```bash
git maintenance start
```

Run maintenance manually:

```bash
git maintenance run
```

Stop scheduled maintenance:

```bash
git maintenance stop
```

Other useful commands:

```bash
git maintenance register
git maintenance unregister
```

These commands help manage Git's scheduled maintenance mechanism. Their behavior and available tasks can depend on the installed Git version and platform.

### Git GC vs Git Maintenance

| Feature | Git GC | Git Maintenance |
|---|---|---|
| Purpose | Repository cleanup and optimization | Ongoing repository optimization |
| Execution | Usually manual or automatic | Can be scheduled |
| Focus | Object packing and cleanup | Multiple maintenance tasks |
| Typical command | `git gc` | `git maintenance run` |

---

# 8. Repository Integrity Checking

Before performing significant maintenance, it can be useful to verify repository integrity.

Git provides:

```bash
git fsck --full
```

`fsck` stands for **File System Check**.

It checks the integrity and connectivity of Git objects.

It can identify:

- Missing objects.
- Corrupted objects.
- Invalid references.
- Dangling objects.
- Unreachable objects.

Example:

```text
Checking object directories: 100% (256/256), done.
Checking objects: 100% (1500/1500), done.
```

### Important Difference

| Command | Purpose |
|---|---|
| `git fsck --full` | Checks repository integrity. |
| `git gc` | Performs repository garbage collection. |
| `git count-objects -vH` | Reports object storage information. |
| `git repack` | Reorganizes objects into packfiles. |

**Remember:** `git fsck` is a diagnostic command, not a cleanup command.

If it reports dangling objects, do not immediately delete them. They may contain commits or files you still need to recover.

---

# 9. Managing Large Files

Large files can significantly increase repository size.

Consider an Expense Tracker project containing:

```text
expense-tracker/
│
├── src/
├── public/
│   ├── logo.png
│   ├── demo-video.mp4
│   ├── backup.zip
│   └── database-backup.sql
│
├── package.json
└── README.md
```

The video and backup files may be unnecessary in normal source-code history.

### Recommended Practices

1. Avoid committing unnecessary large binary files.
2. Store generated files outside the repository.
3. Use cloud storage for application uploads.
4. Use Git LFS for files that genuinely need version control.
5. Remove unnecessary files from future commits.
6. Review historical large files when repository size becomes a problem.

## 9.1 Check Git LFS Files

If your project uses Git LFS:

```bash
git lfs ls-files
```

This lists files tracked through Git LFS.

Other useful commands:

```bash
git lfs status
```

```bash
git lfs env
```

Remember that Git LFS stores large file contents separately from ordinary Git objects.

A Git repository backup may therefore need a separate backup of its LFS objects.

## 9.2 Remove a Large File From Current Tracking

Suppose you accidentally committed:

```text
backup.zip
```

To stop tracking it:

```bash
git rm --cached backup.zip
```

Add it to `.gitignore`:

```gitignore
backup.zip
```

Then commit:

```bash
git add .gitignore
git commit -m "chore: stop tracking backup archive"
```

**Important:** This removes the file from the current version of the repository, but it remains in earlier Git history.

## 9.3 Remove a Large File From Git History

If the file significantly increases repository size, you may need to rewrite history using `git-filter-repo`.

Example:

```bash
git filter-repo --path backup.zip --invert-paths
```

This removes the specified path from rewritten history.

However, history rewriting has significant consequences:

- Commit hashes change.
- Existing branches may become inconsistent.
- Other developers may need to re-clone or carefully resynchronize.
- Tags and references may need additional handling.
- Existing clones and backups may still contain the old file.
- A force push may be necessary.

Always create a backup and coordinate with the team before doing this.

---

# 10. Dependency Maintenance

Repository maintenance also includes keeping project dependencies healthy.

Consider a Node.js project:

```json
{
  "dependencies": {
    "express": "^4.18.0",
    "mongoose": "^7.0.0",
    "jsonwebtoken": "^9.0.0"
  }
}
```

Over time, these dependencies may become outdated or vulnerable.

## 10.1 Check Outdated Dependencies

```bash
npm outdated
```

This reports packages with newer versions available.

Example:

```text
Package      Current   Wanted   Latest
express      4.18.0    4.21.0   5.0.0
mongoose     7.0.0     7.8.0    9.0.0
```

The exact results depend on the package registry and the project's version ranges.

## 10.2 Check Dependency Vulnerabilities

```bash
npm audit
```

This checks the dependency tree for known security vulnerabilities.

## 10.3 Attempt Safe Compatible Fixes

```bash
npm audit fix
```

This attempts to resolve vulnerabilities using dependency updates compatible with the existing package version ranges.

Be careful with:

```bash
npm audit fix --force
```

This may introduce major-version upgrades or breaking changes.

Review the changes and run tests before merging them.

## 10.4 Install Dependencies From the Lockfile

```bash
npm ci
```

This installs dependencies using `package-lock.json`.

It is especially useful in CI/CD environments because it performs a clean installation based on the lockfile.

### Dependency Maintenance Workflow

```text
Check outdated packages
          |
          v
Run npm audit
          |
          v
Review dependency updates
          |
          v
Update package.json / lockfile
          |
          v
Run npm ci
          |
          v
Run tests and build
          |
          v
Review changes
          |
          v
Commit and merge
```

**Important:** Dependency maintenance is related to repository maintenance, but updating npm packages is not the same as cleaning Git history.

---

# 11. Documentation Maintenance

Documentation becomes outdated as a project evolves.

For professional repositories, maintain these files.

| File | Purpose |
|---|---|
| `README.md` | Project introduction, installation and usage. |
| `CONTRIBUTING.md` | Contribution instructions. |
| `SECURITY.md` | Security vulnerability reporting instructions. |
| `LICENSE` | Legal terms for using the project. |
| `CHANGELOG.md` | History of notable changes. |
| `CODE_OF_CONDUCT.md` | Community behavior guidelines. |
| `CODEOWNERS` | Defines code ownership and review responsibility. |

### Example README Structure

```text
# Expense Tracker

## Overview

## Features

## Tech Stack

## Project Structure

## Installation

## Environment Variables

## Running the Application

## API Documentation

## Testing

## Deployment

## Contributing

## License
```

### When Should You Update Documentation?

Update documentation when:

- A new feature is introduced.
- API endpoints change.
- Environment variables change.
- Installation steps change.
- Deployment configuration changes.
- A breaking change is introduced.
- A new release is published.

Good documentation reduces onboarding time and prevents repeated questions.

---

# 12. Contributor and Access Maintenance

Repository maintenance is not limited to files and branches.

You must also maintain repository access.

Suppose five developers worked on a project, but two developers have left the organization.

Their access should be reviewed.

### Recommended Practices

1. Remove access for former collaborators when no longer needed.
2. Give developers only the permissions required for their responsibilities.
3. Use teams and groups rather than managing every user individually when appropriate.
4. Review organization and repository access periodically.
5. Revoke unused personal access tokens.
6. Rotate credentials when exposure or compromise is suspected.
7. Protect important branches such as `main`.
8. Require code review and CI checks where appropriate.

### Principle of Least Privilege

The **Principle of Least Privilege** means giving each user or system only the minimum permissions necessary to perform its work.

Example:

| Role | Typical Responsibility |
|---|---|
| Developer | Work on feature branches and submit PRs. |
| Reviewer | Review proposed changes. |
| Maintainer | Manage repository and merge contributions. |
| Administrator | Manage repository settings and permissions. |

Actual permission names and capabilities vary between GitHub and GitLab.

---

# 13. Repository Backup

Backups are important because repositories can be accidentally deleted, corrupted, or compromised.

Git provides several ways to back up repository history.

## 13.1 Create a Mirror Clone

```bash
git clone --mirror https://github.com/username/expense-tracker.git
```

This creates:

```text
expense-tracker.git/
```

A mirror clone is designed to replicate the repository's Git references and objects.

Unlike a normal clone, it includes a broader set of refs and is suitable for repository mirroring.

## 13.2 Update the Mirror Backup

Move into the backup repository:

```bash
cd expense-tracker.git
```

Update it:

```bash
git remote update --prune
```

This fetches updates from the configured remote and prunes stale remote-tracking references.

## 13.3 Create a Git Bundle

Git Bundle allows you to package repository objects and references into a single file.

From your working repository:

```bash
git bundle create expense-tracker.bundle --all
```

This creates:

```text
expense-tracker.bundle
```

## 13.4 Verify the Bundle

```bash
git bundle verify expense-tracker.bundle
```

Git checks whether the bundle is valid and whether its prerequisites are available.

For a complete backup, the bundle should include the references and history you intend to preserve.

## 13.5 Clone From a Bundle

```bash
git clone expense-tracker.bundle expense-tracker-restored
```

You can then inspect the restored repository.

### Mirror Clone vs Git Bundle

| Feature | Mirror Clone | Git Bundle |
|---|---|---|
| Format | Repository directory | Single file |
| Contains Git objects | Yes | Yes, for included refs/history |
| Useful for synchronization | Yes | Less convenient |
| Easy to transfer | Requires directory transfer or archive | Yes |
| Can restore repository | Yes | Yes |
| Incremental updates | Fetch-based | Incremental bundle workflows are possible |

### Important Backup Limitation

A Git mirror or bundle is not necessarily a complete backup of a hosted project.

It may not include:

- GitHub Issues.
- Pull Requests and their review discussions.
- GitHub Actions settings and secrets.
- GitLab issues and merge request discussions.
- Repository permissions and organization settings.
- Package registries.
- External CI/CD configuration.
- Git LFS object contents.
- Other externally stored project assets.

For a complete organizational backup, you need a broader backup strategy that includes hosting-platform metadata and external storage.

---

# 14. Archiving Repositories

Sometimes a project is no longer actively maintained.

For example:

```text
expense-tracker-v1
expense-tracker-v2
expense-tracker-legacy
```

If `expense-tracker-v1` is no longer maintained, you may want to archive it.

## What Is Repository Archiving?

Archiving generally makes a repository read-only or otherwise marks it as inactive, depending on the hosting platform.

An archived repository is preserved for reference rather than active development.

### When Should You Archive a Repository?

- The project is discontinued.
- A newer version replaces the old project.
- Development has permanently stopped.
- The repository is retained for historical purposes.
- The project is no longer accepting contributions.

### Archive vs Delete

| Feature | Archive | Delete |
|---|---|---|
| Repository preserved | Yes | No |
| Historical reference | Available | Usually unavailable through normal repository access |
| Active development | Typically disabled | Not possible |
| Recovery | Depends on platform | Depends on platform and recovery window |
| Recommended for obsolete projects | Often | Only when deletion is justified |

**Professional recommendation:** Archive obsolete repositories when historical access is still useful. Delete repositories only when there is a clear reason and the required backups have been verified.

---

# 15. Repository Maintenance Schedule

Repository maintenance should be a continuous activity rather than something performed only when problems occur.

A practical schedule:

| Frequency | Maintenance Activity |
|---|---|
| Every PR | Review code, tests, documentation and dependency changes. |
| Weekly | Review stale branches and CI/CD failures. |
| Monthly | Review dependencies, security alerts and repository size. |
| Quarterly | Review contributors, access permissions and documentation. |
| Before a release | Verify tests, release notes, tags and backups. |
| After a major release | Review obsolete branches and old development resources. |

Not every project requires this exact schedule. Adapt it according to repository size, team size, release frequency and security requirements.

---

# 16. Practical Example: Expense Tracker Repository Maintenance

Suppose you maintain a full-stack Expense Tracker project.

Your stack:

```text
Frontend: Next.js
Backend: Node.js + Express
Database: MongoDB
Version Control: Git
Hosting: GitHub
CI/CD: GitHub Actions
```

Your repository contains several old branches and outdated dependencies.

Let's perform a maintenance routine.

## Step 1: Check Repository Status

```bash
git status
```

Make sure you do not have important uncommitted changes.

## Step 2: Fetch Latest Remote Changes

```bash
git fetch --all --prune
```

This fetches from all configured remotes and prunes stale remote-tracking references.

## Step 3: Inspect Branches

```bash
git branch -a
```

Identify branches that are no longer required.

## Step 4: Find Merged Local Branches

```bash
git branch --merged main
```

Review the results carefully.

Delete confirmed obsolete branches:

```bash
git branch -d feature/old-dashboard
```

## Step 5: Check Repository Size

```bash
git count-objects -vH
```

Inspect current committed file sizes:

```bash
git ls-tree -r -l HEAD
```

Investigate unusually large files and consider whether Git LFS or external storage is appropriate.

## Step 6: Check Dependencies

```bash
npm outdated
```

```bash
npm audit
```

Review and update dependencies on a dedicated branch.

## Step 7: Validate the Application

```bash
npm ci
npm run lint
npm test
npm run build
```

These commands assume the project defines the corresponding npm scripts.

## Step 8: Review Documentation

Check:

```text
README.md
CONTRIBUTING.md
SECURITY.md
CHANGELOG.md
```

Update outdated information.

## Step 9: Verify Repository Integrity

```bash
git fsck --full
```

Investigate any reported problems.

## Step 10: Run Git Maintenance

```bash
git gc
```

## Step 11: Create a Backup

```bash
git bundle create expense-tracker-backup.bundle --all
```

Verify it:

```bash
git bundle verify expense-tracker-backup.bundle
```

## Step 12: Review Access

Check that only authorized developers have access to the repository.

### Complete Maintenance Workflow

```text
        Repository Maintenance
                 |
                 v
        Check Working Directory
                 |
                 v
          Fetch Remote Updates
                 |
                 v
           Clean Old Branches
                 |
                 v
            Review Tags
                 |
                 v
          Inspect Repository Size
                 |
                 v
          Review Large Files
                 |
                 v
        Update Dependencies
                 |
                 v
        Update Documentation
                 |
                 v
        Review Security & Access
                 |
                 v
         Verify Repository Health
                 |
                 v
          Run Git Maintenance
                 |
                 v
          Create Repository Backup
                 |
                 v
          Repository Is Healthy
```

---

# 17. Common Repository Maintenance Mistakes

| Mistake | Why It Is Dangerous | Better Practice |
|---|---|---|
| Using `git branch -D` carelessly | Can discard unmerged branch work. | Check branch history first. |
| Assuming `git fetch --prune` deletes remote branches | It only removes stale local tracking references. | Use `git push origin --delete`. |
| Deleting published release tags | Can break release references and workflows. | Keep release tags stable. |
| Running `git gc --prune=now` without understanding it | Can remove recoverable unreachable objects. | Use normal Git maintenance. |
| Manually deleting `.git/objects` files | Can corrupt the repository. | Use Git's own maintenance commands. |
| Removing `.env` from the latest commit only | Old commits may still contain secrets. | Rotate credentials and clean history if needed. |
| Rewriting shared Git history without coordination | Can disrupt other developers. | Coordinate and provide recovery instructions. |
| Ignoring dependency vulnerabilities | Exposes the application to known security risks. | Review and resolve security advisories. |
| Not maintaining backups | Can result in permanent data loss. | Test backups regularly. |
| Archiving without checking dependencies | Other projects may still depend on the repository. | Check usage before archiving. |

---

# 18. Important Git Commands – Quick Revision

| Command | Purpose |
|---|---|
| `git branch --merged main` | List local branches merged into main. |
| `git branch -d branch` | Delete a safely merged local branch. |
| `git branch -D branch` | Force-delete a local branch. |
| `git push origin --delete branch` | Delete a remote branch. |
| `git fetch --prune` | Remove stale remote-tracking references. |
| `git remote prune origin` | Prune stale tracking references for origin. |
| `git tag -l` | List tags. |
| `git show v1.0.0` | Inspect a tag. |
| `git tag -d v1.0.0` | Delete a local tag. |
| `git push origin --delete v1.0.0` | Delete a remote tag. |
| `git count-objects -vH` | Inspect Git object storage. |
| `git rev-list --objects --all` | List objects reachable from refs. |
| `git ls-tree -r -l HEAD` | Inspect files and sizes in the current commit. |
| `git gc` | Perform garbage collection. |
| `git gc --auto` | Run automatic GC when appropriate. |
| `git repack -a -d` | Repack Git objects. |
| `git fsck --full` | Check repository integrity. |
| `git maintenance run` | Run Git maintenance tasks. |
| `git lfs ls-files` | List Git LFS-tracked files. |
| `npm outdated` | Check outdated npm dependencies. |
| `npm audit` | Check dependency vulnerabilities. |
| `git clone --mirror URL` | Create a mirror clone. |
| `git bundle create backup.bundle --all` | Create a Git bundle backup. |

---

# 19. Git Repository Maintenance – Interview Questions

### Q1. What is repository maintenance?

Repository maintenance is the process of cleaning, organizing, optimizing, securing and managing a Git repository to keep it healthy.

### Q2. What is a stale branch?

A stale branch is a branch that is no longer actively used or needed, often because its work has already been merged.

### Q3. What is the difference between `git branch -d` and `git branch -D`?

- `-d`: Performs a safety check before deleting a branch.
- `-D`: Force-deletes a branch, even if it contains unmerged work.

### Q4. What does `git fetch --prune` do?

It fetches remote updates and removes local remote-tracking references for branches that no longer exist on the remote.

It does not delete actual remote branches.

### Q5. What is Git garbage collection?

Git garbage collection optimizes repository storage by packing objects and removing eligible unreachable objects.

### Q6. What is the purpose of `git fsck`?

It checks the integrity and connectivity of Git objects.

### Q7. What is the difference between Git GC and Git FSCK?

- GC performs maintenance and optimization.
- FSCK checks repository integrity.

### Q8. How can you check repository size?

```bash
git count-objects -vH
```

### Q9. How can you remove a remote branch?

```bash
git push origin --delete branch-name
```

### Q10. What is Git Bundle?

Git Bundle packages Git objects and references into a single file that can be used to transfer or back up repository history.

### Q11. What is a mirror clone?

A mirror clone creates a bare repository intended to replicate the source repository's Git references and objects.

### Q12. Does deleting a file from the latest commit remove it from Git history?

No. Previous commits may still contain the file. Removing it from history requires rewriting history.

### Q13. Why should published Git tags generally remain unchanged?

Because release tags identify specific versions of software. Moving or deleting them can break references and create confusion.

### Q14. What is the difference between archiving and deleting a repository?

Archiving preserves the repository, typically in a read-only state. Deleting removes it from normal access and may make recovery difficult or impossible.

### Q15. Does a Git mirror backup include GitHub Issues and Pull Requests?

No. A Git mirror primarily backs up Git repository data. Hosting-platform metadata requires a separate backup strategy.

---

# 20. Knowledge Check

Try answering these questions without looking at the notes.

1. What is repository maintenance?
2. How do you identify branches already merged into `main`?
3. What is the difference between `git branch -d` and `git branch -D`?
4. How do you delete an actual remote branch?
5. What does `git fetch --prune` remove?
6. Does `git fetch --prune` delete remote branches?
7. How do you delete a local Git tag?
8. How do you inspect Git object storage?
9. What is the purpose of `git gc`?
10. What is the difference between `git gc` and `git fsck`?
11. How do you identify files in the current commit with their sizes?
12. Why is deleting a large file from the latest commit insufficient to reduce historical repository size?
13. What is Git Bundle?
14. Does `git clone --mirror` back up GitHub Issues and Pull Requests?
15. Why should you review repository access permissions periodically?

---

# 21. Final Revision

You have learned how to maintain a Git repository professionally.

The most important concepts from this phase are:

1. **Branch Cleanup:** Remove obsolete local and remote branches safely.
2. **Remote Pruning:** Remove stale remote-tracking references using `git fetch --prune`.
3. **Tag Management:** Inspect and manage tags carefully, especially published release tags.
4. **Repository Size:** Inspect Git object storage and identify large files.
5. **Garbage Collection:** Optimize repository storage using `git gc`.
6. **Integrity Checking:** Use `git fsck --full` to check repository integrity.
7. **Large File Management:** Use Git LFS or external storage when appropriate.
8. **Dependency Maintenance:** Regularly inspect and update dependencies.
9. **Documentation:** Keep README, contribution guides and security instructions current.
10. **Access Management:** Follow the principle of least privilege.
11. **Backup:** Use mirror clones and Git bundles for Git history backups.
12. **Archiving:** Preserve obsolete projects instead of deleting them unnecessarily.

### Phase 74 Complete

You have now completed the repository maintenance section of the Git, GitHub and GitLab roadmap.

**Next: Phase 75 – Project 1: Personal Git Repository**

In Phase 75, we will build and manage a complete personal Git repository from scratch, applying the concepts learned throughout the roadmap: repository initialization, commits, branches, merging, tags, `.gitignore`, README, remote repositories, GitHub publishing and professional repository organization.