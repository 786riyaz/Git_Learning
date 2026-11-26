# Phase 34: GitHub Releases and Tags – Complete Guide

## 1. What Are Git Tags?

A **Git Tag** is a reference that points to a specific commit in your Git repository.

Tags are commonly used to mark important points in a project's development history, especially software releases.

For example, suppose you are developing an Expense Tracker application.

Your Git history might look like this:

```text
Commit A → Initial project setup
Commit B → User registration
Commit C → User login
Commit D → Expense management
Commit E → Dashboard
Commit F → Bug fixes
```

After completing the first stable version, you can create a tag:

```text
v1.0.0
```

This tag points to a particular commit.

```text
A → B → C → D → E → F
                    |
                    v
                  v1.0.0
```

Now, whenever you need to identify the exact code used for version 1.0.0, you can refer to this tag.

### Why Are Git Tags Used?

| Purpose | Explanation |
|---|---|
| Version Management | Mark software versions |
| Release Management | Identify release commits |
| Deployment | Deploy a specific version |
| Rollback | Return to a known release |
| History Tracking | Identify important commits |
| Collaboration | Help developers identify stable versions |

### Example Tags

```text
v1.0.0
v1.1.0
v1.2.0
v2.0.0
```

These tags represent different software versions.

**Important:** A branch moves forward as new commits are added. A tag normally remains attached to the commit it originally identifies.

---

# 2. What Are GitHub Releases?

A **GitHub Release** is a GitHub feature used to publish and distribute a particular version of your software.

A release is generally associated with a Git tag.

It can contain:

- Version number.
- Release title.
- Release notes.
- Changelog.
- Downloadable files.
- Compiled application packages.
- Source code archives.
- Pre-release information.

### Example

Suppose you have developed a Node.js application.

You complete version 1.0.0 and want to publish it.

You create:

```text
Tag: v1.0.0

Release Title:
Expense Tracker v1.0.0

Release Notes:
- Added user authentication.
- Added expense management.
- Added monthly reports.
- Fixed dashboard calculation bugs.
```

Users can visit your GitHub repository's Releases section and download the release files.



### Why Are GitHub Releases Useful?

Imagine you have released five versions of an application.

```text
Expense Tracker

v1.0.0
v1.1.0
v1.2.0
v1.3.0
v2.0.0
```

Users can:

- Download a specific version.
- Read what changed.
- Identify bug fixes.
- Understand newly introduced features.
- Download application binaries.
- Compare releases.

**Remember: A Git tag identifies a commit. A GitHub Release publishes information and files associated with a version.**

---

# 3. Git Tags vs GitHub Releases

This is one of the most important concepts in this phase.

Although they are related, they are not the same.

| Feature | Git Tag | GitHub Release |
|---|---|---|
| Definition | Reference to a Git object, usually a commit | Published version information on GitHub |
| Created Using | Git commands | GitHub interface or GitHub API |
| Version Identification | Yes | Yes |
| Release Notes | No built-in release description | Yes |
| Downloadable Assets | No release asset management | Yes |
| Changelog | Not inherently | Can include one |
| GitHub Dependency | No | Yes, for GitHub-hosted Releases |
| Can Exist Without the Other? | Yes | A release is associated with a tag, which may be created during release creation |

### Example

You create a tag locally:

```bash
git tag v1.0.0
```

This creates a Git tag.

You push it to GitHub:

```bash
git push origin v1.0.0
```

Now the tag exists in the remote repository.

Next, you create a GitHub Release using that tag.

```text
Tag: v1.0.0

Release:
Expense Tracker Version 1.0.0

Description:
First stable release of the application.
```

### Important Difference

You can create Git tags without publishing GitHub Releases.

For example, a private development project may use tags internally without publishing any release notes or downloadable packages.

---

# 4. Understanding Types of Git Tags

Git supports two major types of tags:

1. Lightweight Tags
2. Annotated Tags

Let's understand both.

## 4.1 Lightweight Tags

A lightweight tag is a simple reference pointing to a specific Git object, usually a commit.

It does not create a separate tag object containing tag metadata.

### Creating a Lightweight Tag

```bash
git tag v1.0.0
```

This creates a tag named:

```text
v1.0.0
```

The tag points to the current commit.

### Creating a Tag for a Specific Commit

```bash
git tag v1.0.0 abc1234
```

Here:

- `v1.0.0` is the tag name.
- `abc1234` is the target commit hash.

### Listing Tags

```bash
git tag
```

Example output:

```text
v1.0.0
v1.1.0
v1.2.0
```

### When Should You Use Lightweight Tags?

Lightweight tags are useful for:

- Temporary references.
- Internal development checkpoints.
- Simple commit identification.
- Personal projects.

---

## 4.2 Annotated Tags

An annotated tag is a more complete Git object containing metadata.

It can include:

- Tag name.
- Tagger name.
- Tagger email.
- Tag creation date.
- Tag message.
- Target object reference.

Annotated tags are generally recommended for official software releases.

### Creating an Annotated Tag

```bash
git tag -a v1.0.0 -m "First stable release"
```

Explanation:

| Option | Meaning |
|---|---|
| `-a` | Create an annotated tag |
| `v1.0.0` | Tag name |
| `-m` | Tag message |

Example:

```bash
git tag -a v1.0.0 -m "Expense Tracker version 1.0.0"
```

### Viewing an Annotated Tag

```bash
git show v1.0.0
```

Example output:

```text
tag v1.0.0
Tagger: Developer <developer@example.com>

Expense Tracker version 1.0.0

commit abc123456789...

Initial stable release.
```

The exact output depends on the repository and commit.

### Lightweight vs Annotated Tags

| Feature | Lightweight | Annotated |
|---|---|---|
| Git Object | Simple reference | Separate tag object |
| Tag Message | No | Yes |
| Tagger Metadata | No separate tag object metadata | Yes |
| Tag Date | No separate tagger date | Yes |
| Suitable for Releases | Less preferred | Recommended |
| Command | `git tag v1.0.0` | `git tag -a v1.0.0 -m "Release"` |

**Professional Recommendation:** Use annotated tags for official software releases.

---

# 5. Understanding Signed Tags

Git also supports signed tags.

A signed tag includes a cryptographic signature that can be verified.

This helps establish that the tag was created by someone who controls the corresponding signing key.

### Creating a Signed Tag

```bash
git tag -s v1.0.0 -m "Signed release v1.0.0"
```

Here:

- `-s` creates a signed annotated tag.
- Git uses a configured signing mechanism, commonly GPG.

### Verifying a Signed Tag

```bash
git tag -v v1.0.0
```

Git attempts to verify the tag's signature.

### Why Are Signed Tags Useful?

- Verify release authenticity.
- Protect against unauthorized tag creation.
- Improve software supply-chain security.
- Help teams establish trusted release processes.

**Important:** A signed tag does not automatically guarantee that the source code is secure. It verifies the signature against a trusted key.

---

# 6. Creating Git Tags

Let's understand the important commands.

### 6.1 Create a Lightweight Tag

```bash
git tag v1.0.0
```

### 6.2 Create an Annotated Tag

```bash
git tag -a v1.0.0 -m "First stable release"
```

### 6.3 Create a Tag for a Specific Commit

```bash
git tag -a v1.0.0 abc1234 -m "Version 1.0.0"
```

### 6.4 Create a Tag for a Branch's Current Commit

```bash
git tag -a v1.0.0 main -m "Version 1.0.0"
```

This tags the commit currently referenced by `main`.

### 6.5 List All Tags

```bash
git tag
```

### 6.6 List Tags Matching a Pattern

```bash
git tag -l "v1.*"
```

Example:

```text
v1.0.0
v1.1.0
v1.2.0
```

### 6.7 Show Tag Details

```bash
git show v1.0.0
```

### 6.8 Show the Commit Referenced by a Tag

```bash
git rev-list -n 1 v1.0.0
```

This displays the commit hash associated with the tag.

### 6.9 Show Whether a Tag Is Annotated

```bash
git cat-file -t v1.0.0
```

Possible results:

For a lightweight tag:

```text
commit
```

For an annotated tag:

```text
tag
```

Why?

A lightweight tag directly references the target commit.

An annotated tag references a separate tag object.

---

# 7. Understanding Git Tag Naming Conventions

Tag names should be meaningful and consistent.

Common examples:

```text
v1.0.0
v1.1.0
v1.2.0
v2.0.0
```

Another possible naming style is:

```text
1.0.0
1.1.0
2.0.0
```

Both styles are used in real-world projects.

### Common Tag Naming Examples

| Tag | Meaning |
|---|---|
| `v1.0.0` | First stable release |
| `v1.1.0` | Minor feature release |
| `v1.1.1` | Bug-fix release |
| `v2.0.0` | Major release |
| `v2.0.0-beta.1` | Beta pre-release |
| `v2.0.0-rc.1` | First release candidate |

We will understand these version numbers in the Semantic Versioning section.

---

# 8. Deleting Git Tags

Sometimes you may create an incorrect tag.

Git allows you to delete tags.

## 8.1 Delete a Local Tag

```bash
git tag -d v1.0.0
```

Example output:

```text
Deleted tag 'v1.0.0'
```

This deletes the tag from your local repository.

**Important:** It does not delete the associated commit.

## 8.2 Delete a Remote Tag

Suppose you have already pushed a tag to GitHub.

To delete it from the remote:

```bash
git push origin --delete v1.0.0
```

Another syntax is:

```bash
git push origin :refs/tags/v1.0.0
```

Both delete the remote tag reference.

### Important Difference

| Command | Action |
|---|---|
| `git tag -d v1.0.0` | Deletes local tag |
| `git push origin --delete v1.0.0` | Deletes remote tag |

If you delete a remote tag, your local copy may still contain it.

Likewise, deleting a local tag does not automatically delete it from GitHub.

### Professional Caution

Avoid deleting or moving tags that have already been published and used by other developers or deployment systems.

If a release tag is incorrect, coordinate with your team before changing it.

---

# 9. Pushing Git Tags to GitHub

One important difference between Git branches and tags is how they are pushed.

When you push a branch, Git pushes that branch reference.

Tags are not necessarily pushed automatically with an ordinary branch push.

### 9.1 Push a Specific Tag

```bash
git push origin v1.0.0
```

This pushes the specific tag to the remote repository.

### 9.2 Push All Tags

```bash
git push origin --tags
```

This pushes all local tags that are not already present on the remote.

### 9.3 Push Annotated Tags Along With a Branch

```bash
git push origin main --follow-tags
```

`--follow-tags` pushes annotated tags that are reachable from the commits being pushed and are missing from the remote.

It does not push every local tag.

### Difference Between `--tags` and `--follow-tags`

| Command | Behavior |
|---|---|
| `git push origin v1.0.0` | Pushes one specific tag |
| `git push origin --tags` | Pushes all local tags |
| `git push origin main --follow-tags` | Pushes `main` and relevant missing annotated tags |

### Verify Remote Tags

```bash
git ls-remote --tags origin
```

This displays tags advertised by the remote repository.

You can also fetch tags:

```bash
git fetch origin --tags
```

This downloads remote tags into your local repository.

---

# 10. Understanding Semantic Versioning (SemVer)

Semantic Versioning is a version-numbering system used to communicate the nature of software changes.

It is commonly abbreviated as:

**SemVer**

The standard version format is:

```text
MAJOR.MINOR.PATCH
```

Example:

```text
2.5.3
```

Let's understand each part.

## 10.1 MAJOR Version

MAJOR increases when you introduce incompatible API changes.

Example:

```text
1.0.0 → 2.0.0
```

Suppose you have an API:

```javascript
GET /api/users
```

In version 1.0.0, it returns:

```json
{
  "id": 1,
  "name": "John"
}
```

In version 2.0.0, you change the response structure:

```json
{
  "user": {
    "id": 1,
    "fullName": "John"
  }
}
```

Existing clients expecting the old response may stop working.

This is a breaking change.

Therefore, you may increase the MAJOR version.

```text
1.0.0 → 2.0.0
```

### More Examples

```text
1.0.0 → 2.0.0
2.4.1 → 3.0.0
4.2.5 → 5.0.0
```

---

## 10.2 MINOR Version

MINOR increases when you introduce new functionality in a backward-compatible manner.

Example:

```text
1.0.0 → 1.1.0
```

Suppose your Expense Tracker API supports:

```text
POST /api/expenses
GET /api/expenses
```

You introduce a new endpoint:

```text
GET /api/expenses/monthly-report
```

Existing functionality continues to work.

This is generally a backward-compatible feature addition.

Therefore:

```text
1.0.0 → 1.1.0
```

### More Examples

```text
1.1.0 → 1.2.0
1.5.0 → 1.6.0
2.0.0 → 2.1.0
```

When MINOR increases, PATCH resets to zero.

Example:

```text
1.4.7 → 1.5.0
```

---

## 10.3 PATCH Version

PATCH increases when you introduce backward-compatible bug fixes.

Example:

```text
1.0.0 → 1.0.1
```

Suppose your login API contains a bug.

You fix the bug without changing the API contract.

This is a PATCH release.

### More Examples

```text
1.0.1 → 1.0.2
1.2.3 → 1.2.4
2.5.8 → 2.5.9
```

### Semantic Versioning Summary

| Version Component | When to Increase | Example |
|---|---|---|
| MAJOR | Breaking changes | `1.0.0 → 2.0.0` |
| MINOR | Backward-compatible new features | `1.0.0 → 1.1.0` |
| PATCH | Backward-compatible bug fixes | `1.0.0 → 1.0.1` |

### Easy Way to Remember

```text
MAJOR = Breaking Changes

MINOR = New Features

PATCH = Bug Fixes
```

---

# 11. Understanding Semantic Versioning Rules

Semantic Versioning has some additional rules.

### Rule 1: Start With 0.1.0 or 1.0.0 Depending on Project Maturity

Before a project reaches its first stable release, developers often use:

```text
0.1.0
0.2.0
0.3.0
```

Version `0.y.z` is considered initial development, where the public API should not necessarily be treated as stable.

Version `1.0.0` indicates the first stable public API release.

### Rule 2: MINOR Resets PATCH

Example:

```text
1.2.5 → 1.3.0
```

### Rule 3: MAJOR Resets MINOR and PATCH

Example:

```text
1.5.7 → 2.0.0
```

### Rule 4: PATCH Should Not Introduce Breaking Changes

Example:

```text
1.2.3 → 1.2.4
```

This should contain backward-compatible bug fixes.

### Rule 5: Version Numbers Are Compared Numerically

For example:

```text
1.10.0 > 1.9.0
```

Version numbers are not ordinary decimal numbers.

### Rule 6: Pre-release Versions

You can append identifiers such as:

```text
1.0.0-alpha
1.0.0-beta
1.0.0-rc.1
```

These identify versions that are not yet considered the final stable release.

---

# 12. Understanding Pre-release Versions

Before releasing stable software, developers often publish experimental versions.

These are called **pre-releases**.

Common pre-release identifiers include:

| Identifier | Meaning |
|---|---|
| alpha | Early development version |
| beta | More complete testing version |
| rc | Release Candidate |

### Example Development Sequence

```text
2.0.0-alpha.1
2.0.0-alpha.2
2.0.0-beta.1
2.0.0-beta.2
2.0.0-rc.1
2.0.0
```

Let's understand each stage.

### Alpha

An early version that may contain incomplete features or significant bugs.

Example:

```text
2.0.0-alpha.1
```

### Beta

A more complete version that is ready for broader testing.

Example:

```text
2.0.0-beta.1
```

### Release Candidate

A version that may become the final release if no critical problems are discovered.

Example:

```text
2.0.0-rc.1
```

### Stable Release

After testing and fixing important problems:

```text
2.0.0
```

### Example Workflow

```text
Development
    |
    v
Alpha
    |
    v
Beta
    |
    v
Release Candidate
    |
    v
Stable Release
```

**Important:** Pre-release identifiers are not just decorative text. Semantic Versioning defines how pre-release versions are compared with stable versions.

For example:

```text
2.0.0-rc.1 < 2.0.0
```

---

# 13. Creating GitHub Releases

Now let's understand how to create an actual release on GitHub.

Suppose your application is ready for its first stable release.

### Step 1: Complete Your Development

Make sure all required changes have been committed.

```bash
git status
```

Example:

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

### Step 2: Create an Annotated Tag

```bash
git tag -a v1.0.0 -m "Expense Tracker version 1.0.0"
```

### Step 3: Push the Tag

```bash
git push origin v1.0.0
```

### Step 4: Open Your GitHub Repository

Navigate to your repository.

### Step 5: Open Releases

Find the Releases section.

Click:

```text
Create a new release
```

### Step 6: Choose a Tag

Select:

```text
v1.0.0
```

If the tag does not already exist, GitHub can create it during release creation, subject to the selected target.

### Step 7: Enter Release Title

```text
Expense Tracker v1.0.0
```

### Step 8: Write Release Notes

Example:

```markdown
# Expense Tracker v1.0.0

First stable release of Expense Tracker.

## Features

- User Registration
- User Login
- Expense Creation
- Expense Listing
- Expense Editing
- Monthly Reports

## Technical Stack

- Next.js
- Node.js
- Express.js
- MongoDB

## Bug Fixes

- Fixed login validation.
- Fixed expense total calculation.
- Improved API error handling.
```

### Step 9: Publish Release

Click:

```text
Publish release
```

Your release is now published.



---

# 14. Understanding Release Notes

Release Notes describe the changes included in a particular software version.

They help users understand what has changed since the previous release.

### Example

Suppose you released:

```text
v1.0.0
```

Now you are publishing:

```text
v1.1.0
```

Your Release Notes might look like this:

```markdown
# Version 1.1.0

## New Features

- Added Google authentication.
- Added Excel export.
- Added expense category filtering.

## Improvements

- Improved dashboard performance.
- Optimized database queries.

## Bug Fixes

- Fixed login validation.
- Fixed incorrect monthly totals.
- Fixed expense deletion issue.

## Technical Changes

- Updated Express dependencies.
- Improved API error handling.
```

### What Should Good Release Notes Include?

| Section | Purpose |
|---|---|
| Version | Release version number |
| Release Date | Publication date |
| Features | New functionality |
| Improvements | Existing functionality enhancements |
| Bug Fixes | Fixed problems |
| Breaking Changes | Incompatible changes |
| Migration Instructions | Steps required to upgrade |

### Why Are Release Notes Important?

They help:

- Developers understand changes.
- Users decide whether to upgrade.
- Teams track software history.
- Support teams troubleshoot problems.
- Organizations maintain release documentation.

---

# 15. Understanding Draft Releases

A Draft Release is a release that has been prepared but not published.

Suppose your application version 2.0.0 is almost ready.

You want to prepare its release notes before making the release public.

You can create a Draft Release.

### Example

```text
Release:
v2.0.0

Status:
Draft

Release Notes:
- Added new dashboard.
- Added payment integration.
- Improved authentication.
```

The release is not publicly published as a normal release until you publish it.

### Why Use Draft Releases?

- Prepare release notes in advance.
- Coordinate with team members.
- Upload release files.
- Review changes before publication.
- Avoid publishing incomplete release information.

### Draft vs Published Release

| Draft Release | Published Release |
|---|---|
| Not yet published | Published on GitHub |
| Can be prepared privately for review | Available to users according to repository visibility |
| Release notes can be edited before publication | Release information can still be edited |
| Not presented as a normal published release | Appears in published Releases |

---

# 16. Understanding GitHub Pre-releases

GitHub allows you to mark a release as a **pre-release**.

This is useful when software is available for testing but is not considered stable.

### Example

Suppose you are preparing version 2.0.0.

You first publish:

```text
v2.0.0-beta.1
```

Then:

```text
v2.0.0-beta.2
```

Finally:

```text
v2.0.0
```

When creating a GitHub Release, you can select the pre-release option.

### Draft vs Pre-release

These are different concepts.

| Draft Release | Pre-release |
|---|---|
| Release has not been published | Release has been published as a pre-release |
| Used to prepare a release | Used to distribute an early version |
| Not yet publicly released | Available for testing according to repository visibility |
| Can later be published | Can later be followed by a stable release |

### Example

```text
v2.0.0-beta.1

Status:
Published Pre-release
```

Users can download and test this version before the stable release.

---

# 17. Understanding GitHub Release Assets

Release Assets are downloadable files attached to a GitHub Release.

For example, suppose you develop a desktop application.

You may want to distribute:

```text
ExpenseTracker-Setup.exe
ExpenseTracker-macOS.dmg
ExpenseTracker-Linux.AppImage
```

These files can be uploaded as release assets.

### Example Release

```text
Expense Tracker v1.0.0

Assets:

1. ExpenseTracker-Setup.exe
2. ExpenseTracker-macOS.dmg
3. ExpenseTracker-Linux.AppImage
4. checksums.txt
```

Users can download the appropriate file for their operating system.

### Other Possible Assets

| Asset | Purpose |
|---|---|
| `.exe` | Windows application |
| `.dmg` | macOS application |
| `.AppImage` | Linux application |
| `.zip` | Compressed package |
| `.tar.gz` | Compressed archive |
| `.jar` | Java application |
| `.apk` | Android application |
| `checksums.txt` | File integrity verification |

### Can We Upload Node.js Applications as Release Assets?

Yes.

For example:

```text
expense-tracker-v1.0.0.zip
```

You could provide a packaged version of your application.

However, ordinary source-code repositories do not always need manually uploaded assets.

---

# 18. Understanding GitHub Source Code Archives

GitHub automatically provides source-code archives for repository tags and releases.

Common formats include:

```text
Source code (zip)
Source code (tar.gz)
```

Suppose you create a release:

```text
v1.0.0
```

GitHub can provide downloadable source archives corresponding to that tag.

### Example

```text
expense-tracker/
    |
    |-- package.json
    |-- app.js
    |-- controllers/
    |-- routes/
    |-- models/
```

A user can download the source archive without using Git.

### Source Archive vs Release Asset

| Source Code Archive | Release Asset |
|---|---|
| Generated by GitHub from the tagged source | Uploaded or attached by the release publisher |
| Contains repository source files | Can contain binaries, installers, packages, or other files |
| Usually available as ZIP and TAR.GZ | Depends on uploaded files |
| Represents tagged source code | Represents distributed release artifacts |

**Important:** Downloading a source archive is not the same as cloning a Git repository. The archive does not contain the normal Git history and metadata.

---

# 19. Understanding GitHub Release Notes Generation

GitHub can generate release notes automatically.

When creating a release, you may see an option similar to:

```text
Generate release notes
```

GitHub can use information such as:

- Merged Pull Requests.
- Contributors.
- Changes since the previous release.
- Repository labels and configuration.

### Example

Suppose you are releasing:

```text
v1.2.0
```

Your merged Pull Requests include:

```text
PR #10: Add Excel Export
PR #11: Improve Dashboard
PR #12: Fix Login Validation
```

GitHub can generate a draft summary containing these changes.

You can then review and edit the generated notes before publishing.

### Why Is Automatic Release Note Generation Useful?

- Saves time.
- Collects merged changes.
- Helps identify contributors.
- Creates a consistent release summary.

### Important

Automatically generated notes may need editing.

For example, a technical Pull Request title may not be meaningful to end users.

You should review the notes before publishing.

---

# 20. Understanding the Complete Release Workflow

Let's understand how professional software teams manage releases.

Suppose your team is developing an Expense Tracker application.

You want to release version 1.0.0.

### Complete Workflow

```text
Development
    |
    v
Feature Implementation
    |
    v
Bug Fixes
    |
    v
Code Review
    |
    v
Pull Requests Merged
    |
    v
Testing
    |
    v
Release Preparation
    |
    v
Create Git Tag
    |
    v
Push Tag to GitHub
    |
    v
Create GitHub Release
    |
    v
Write Release Notes
    |
    v
Upload Release Assets
    |
    v
Publish Release
    |
    v
Deployment
```

### Example Version History

| Version | Changes |
|---|---|
| v1.0.0 | First stable release |
| v1.0.1 | Login bug fix |
| v1.1.0 | Added Excel export |
| v1.1.1 | Fixed report calculation |
| v2.0.0 | Introduced a new API structure |

### Production Deployment

Your deployment system can use Git tags to identify which version should be deployed.

For example:

```text
Deploy v1.1.0
```

A CI/CD workflow can be configured to trigger when a tag matching a pattern is pushed.

We will explore this kind of automation further in the GitHub Actions and CI/CD phases.

---

# 21. Practical Project: Create Your First GitHub Release

Now let's perform a complete practical exercise.

### Objective

Create version 1.0.0 of a Node.js Expense Tracker application.

## Step 1: Open Your Local Repository

```bash
cd expense-tracker
```

## Step 2: Check Current Branch

```bash
git branch
```

Make sure you are working on the intended release branch.

For example:

```text
* main
```

## Step 3: Synchronize With GitHub

```bash
git pull origin main
```

## Step 4: Check Working Directory

```bash
git status
```

Make sure your changes are committed.

## Step 5: Review Recent Commits

```bash
git log --oneline -5
```

Example:

```text
a12bc34 fix: improve login validation
b23cd45 feat: add monthly reports
c34de56 feat: add expense management
d45ef67 feat: implement user authentication
e56fa78 chore: initialize project
```

## Step 6: Create an Annotated Tag

```bash
git tag -a v1.0.0 -m "Expense Tracker first stable release"
```

## Step 7: Verify the Tag

```bash
git tag
```

Expected output:

```text
v1.0.0
```

Inspect it:

```bash
git show v1.0.0
```

## Step 8: Push the Tag

```bash
git push origin v1.0.0
```

## Step 9: Open GitHub

Open your repository.

Navigate to:

```text
Releases
```

## Step 10: Create a New Release

Select:

```text
Tag: v1.0.0
```

Title:

```text
Expense Tracker v1.0.0
```

Description:

```markdown
# Expense Tracker v1.0.0

First stable release.

## Features

- User Registration
- User Login
- Expense Creation
- Expense Listing
- Expense Editing
- Expense Deletion
- Monthly Reports

## Technical Stack

- Node.js
- Express.js
- MongoDB
- JavaScript

## Bug Fixes

- Fixed login validation.
- Fixed expense calculation.
- Improved API error handling.
```

## Step 11: Publish the Release

Click:

```text
Publish release
```

Congratulations!

You have created your first GitHub Release.

---

# 22. Important Git Tag and Release Commands

Here is a quick reference of the most important commands.

| Command | Purpose |
|---|---|
| `git tag` | List tags |
| `git tag v1.0.0` | Create lightweight tag |
| `git tag -a v1.0.0 -m "Release"` | Create annotated tag |
| `git tag -s v1.0.0 -m "Release"` | Create signed tag |
| `git tag -l "v1.*"` | List matching tags |
| `git show v1.0.0` | Show tag details |
| `git tag -d v1.0.0` | Delete local tag |
| `git push origin v1.0.0` | Push specific tag |
| `git push origin --tags` | Push all local tags |
| `git push origin main --follow-tags` | Push branch and relevant annotated tags |
| `git fetch origin --tags` | Fetch remote tags |
| `git ls-remote --tags origin` | List remote tags |
| `git push origin --delete v1.0.0` | Delete remote tag |
| `git tag -v v1.0.0` | Verify signed tag |

---

# 23. Common Git Tags and Releases Mistakes

| Mistake | Better Practice |
|---|---|
| Using inconsistent version numbers | Follow Semantic Versioning |
| Creating releases without testing | Test before releasing |
| Forgetting to push tags | Push tags explicitly |
| Using lightweight tags for official releases | Prefer annotated tags |
| Writing unclear release notes | Document features and fixes |
| Deleting published tags without coordination | Coordinate with the team |
| Publishing unstable code as stable | Use pre-release versions |
| Forgetting breaking changes | Clearly document them |
| Uploading incorrect assets | Verify files before publishing |
| Creating duplicate version tags | Follow a consistent versioning policy |

---

# 24. Interview Questions and Answers

### Q1. What is a Git Tag?

A Git Tag is a reference that points to a specific Git object, usually a commit. Tags are commonly used to mark software versions.

### Q2. What is a GitHub Release?

A GitHub Release is a publishing feature used to distribute a software version with release notes and downloadable assets.

### Q3. What is the difference between a Git Tag and a GitHub Release?

A Git Tag identifies a particular commit. A GitHub Release provides release information and downloadable files associated with a tag.

### Q4. What are the two main types of Git tags?

1. Lightweight Tags.
2. Annotated Tags.

### Q5. What is a Lightweight Tag?

A Lightweight Tag is a simple reference pointing directly to a Git object, usually a commit.

### Q6. What is an Annotated Tag?

An Annotated Tag is a separate Git object containing metadata such as tagger information, date, and message.

### Q7. Which type of tag is recommended for official releases?

Annotated tags are generally recommended because they contain release metadata.

### Q8. How do you create a Lightweight Tag?

```bash
git tag v1.0.0
```

### Q9. How do you create an Annotated Tag?

```bash
git tag -a v1.0.0 -m "First stable release"
```

### Q10. How do you push a tag to GitHub?

```bash
git push origin v1.0.0
```

### Q11. How do you push all local tags?

```bash
git push origin --tags
```

### Q12. How do you delete a local tag?

```bash
git tag -d v1.0.0
```

### Q13. How do you delete a remote tag?

```bash
git push origin --delete v1.0.0
```

### Q14. What is Semantic Versioning?

Semantic Versioning is a version-numbering system that uses:

```text
MAJOR.MINOR.PATCH
```

It communicates the nature of software changes.

### Q15. When should the MAJOR version increase?

When backward-incompatible changes are introduced.

### Q16. When should the MINOR version increase?

When backward-compatible new functionality is introduced.

### Q17. When should the PATCH version increase?

When backward-compatible bug fixes are introduced.

### Q18. What is a pre-release?

A pre-release is a version published before the final stable release, such as an alpha, beta, or release candidate.

### Q19. What is a Draft Release?

A Draft Release is a prepared release that has not yet been published.

### Q20. What is a Release Asset?

A Release Asset is a downloadable file attached to a GitHub Release, such as an installer, executable, or archive.

### Q21. What are GitHub Source Code Archives?

They are downloadable ZIP or TAR.GZ archives generated by GitHub from a repository's tagged source code.

### Q22. What is the purpose of Release Notes?

Release Notes explain what changed in a particular software version, including features, improvements, bug fixes, and breaking changes.

### Q23. Can GitHub Releases exist without Git tags?

A GitHub Release is associated with a tag. If the tag does not exist, GitHub can create it as part of the release creation process.

### Q24. Does `git push origin main` automatically push every local tag?

No. Ordinary branch pushes do not necessarily push tags. You can explicitly push a tag or use `--tags` or `--follow-tags`, depending on your requirements.

### Q25. What is the difference between Alpha, Beta, and Release Candidate?

- Alpha: Early development version.
- Beta: More complete version for broader testing.
- Release Candidate: Potential final version awaiting final validation.

---

# 25. Knowledge Check

Try answering these questions without referring to the notes.

1. What is a Git Tag?
2. Why do developers use Git Tags?
3. What is a GitHub Release?
4. What is the difference between a Git Tag and a GitHub Release?
5. What are Lightweight Tags?
6. What are Annotated Tags?
7. What is the difference between Lightweight and Annotated Tags?
8. Which tag type is generally recommended for official releases?
9. How do you create a Lightweight Tag?
10. How do you create an Annotated Tag?
11. How do you create a tag for a specific commit?
12. How do you list all tags?
13. How do you delete a local tag?
14. How do you delete a remote tag?
15. How do you push a specific tag to GitHub?
16. What is the difference between `git push --tags` and `git push --follow-tags`?
17. What is Semantic Versioning?
18. What does MAJOR represent?
19. What does MINOR represent?
20. What does PATCH represent?
21. What is a breaking change?
22. What is a pre-release?
23. What is the difference between Alpha and Beta?
24. What is a Release Candidate?
25. What is a Draft Release?
26. What are Release Assets?
27. What are GitHub Source Code Archives?
28. What information should good Release Notes contain?
29. Explain the complete workflow for publishing a GitHub Release.
30. How can Git tags be used in a production deployment workflow?

---

# 26. Final Revision

| Topic | Key Point |
|---|---|
| Git Tag | Reference to a Git object |
| Lightweight Tag | Simple reference |
| Annotated Tag | Separate object containing metadata |
| Signed Tag | Tag with a cryptographic signature |
| GitHub Release | Published software version |
| Release Notes | Description of version changes |
| Release Assets | Downloadable release files |
| Source Code Archive | ZIP or TAR.GZ generated from tagged source |
| Semantic Versioning | MAJOR.MINOR.PATCH |
| MAJOR | Breaking changes |
| MINOR | New backward-compatible features |
| PATCH | Backward-compatible bug fixes |
| Alpha | Early development |
| Beta | Broader testing |
| Release Candidate | Potential final release |
| Draft Release | Prepared but unpublished |
| Pre-release | Published non-stable version |
| `git tag` | List tags |
| `git tag -a` | Create annotated tag |
| `git push origin v1.0.0` | Push a specific tag |
| `git push origin --tags` | Push all local tags |
| `git tag -d` | Delete local tag |

---

## Phase 34 Completed

You now understand:

- Git Tags and their purpose.
- GitHub Releases.
- Tags vs Releases.
- Lightweight and Annotated Tags.
- Signed Tags.
- Creating, listing, and deleting tags.
- Pushing tags to GitHub.
- Semantic Versioning.
- MAJOR, MINOR, and PATCH versions.
- Alpha, Beta, and Release Candidates.
- Creating GitHub Releases.
- Release Notes.
- Draft Releases and Pre-releases.
- Release Assets.
- Source Code Archives.
- Professional software release workflows.

---

## Next Phase: Phase 35 – GitHub Actions Introduction

Topics we will cover:

1. What is GitHub Actions?
2. Why CI/CD automation is needed.
3. Introduction to Continuous Integration (CI).
4. Introduction to Continuous Delivery and Deployment (CD).
5. GitHub Actions architecture.
6. Workflows.
7. Events and triggers.
8. Jobs.
9. Steps.
10. Actions.
11. Runners.
12. GitHub-hosted vs self-hosted runners.
13. Workflow YAML files.
14. `.github/workflows/` directory.
15. Understanding `on`, `jobs`, `runs-on`, and `steps`.
16. Workflow execution lifecycle.
17. GitHub Actions marketplace.
18. Secrets and variables overview.
19. Practical first workflow.
20. Interview questions.

**Next: Phase 35 – GitHub Actions Introduction.**