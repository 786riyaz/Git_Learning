# Phase 66: Semantic Versioning (SemVer) – Complete Learning Guide

## 1. Introduction

When developing software, you frequently see version numbers such as:

```text
1.0.0
1.2.0
2.0.0
3.5.7
```

You might have seen these versions in:

- Node.js packages.
- React applications.
- Next.js applications.
- Express.js libraries.
- MongoDB drivers.
- npm dependencies.
- GitHub releases.

But what do these numbers actually mean?

Why does a software version sometimes change from `1.0.0` to `1.1.0`, while another release changes from `1.0.0` to `2.0.0`?

The answer is **Semantic Versioning (SemVer)**.

Semantic Versioning is a standard for assigning version numbers to software releases based on the nature of changes introduced.

It helps developers understand whether a new version introduces:

- Breaking changes.
- New functionality.
- Bug fixes.

---

# PART 1: UNDERSTANDING SEMANTIC VERSIONING

## 2. What Is Semantic Versioning?

**Semantic Versioning is a versioning system that uses three numbers in the following format:**

```text
MAJOR.MINOR.PATCH
```

Example:

```text
2.5.3
```

Here:

| Component | Value | Meaning |
|---|---:|---|
| MAJOR | 2 | Breaking changes |
| MINOR | 5 | New backward-compatible functionality |
| PATCH | 3 | Backward-compatible bug fixes |

Let's understand each component.

---

## 3. MAJOR Version

The MAJOR version increases when you introduce incompatible API changes.

Example:

```text
1.0.0 → 2.0.0
```

This means the new version introduces breaking changes.

### What Is a Breaking Change?

A breaking change is a change that can cause existing code using your software to stop working correctly.

### Example: Node.js Library

Suppose you developed an npm package that provides a function:

**Version 1.0.0**

```javascript
function getUser(id) {
  return {
    id: id,
    name: "John"
  };
}

module.exports = getUser;
```

A developer uses it:

```javascript
const getUser = require("my-user-library");

const user = getUser(10);

console.log(user.name);
```

Now suppose you release version `2.0.0` and change the function:

```javascript
function getUser(options) {
  return {
    userId: options.id,
    fullName: "John"
  };
}

module.exports = getUser;
```

The old implementation:

```javascript
getUser(10);
```

No longer works as expected because the function now requires an object.

Also, the property changed:

```javascript
user.name
```

to:

```javascript
user.fullName
```

These are breaking changes.

Therefore:

```text
1.0.0 → 2.0.0
```

### Other Examples of Breaking Changes

- Removing an existing API endpoint.
- Renaming a public function.
- Changing required function parameters.
- Changing the response structure of an API.
- Removing a configuration option.
- Changing a database interface in an incompatible way.

**Important:** A breaking change does not necessarily mean the software is broken. It means existing consumers may need to modify their code to use the new version.

---

## 4. MINOR Version

The MINOR version increases when you add new functionality without breaking existing functionality.

Example:

```text
1.0.0 → 1.1.0
```

### Example

Suppose you have a library:

```javascript
function getUser(id) {
  return {
    id,
    name: "John"
  };
}

module.exports = {
  getUser
};
```

Now you add a new function:

```javascript
function getUser(id) {
  return {
    id,
    name: "John"
  };
}

function getUserEmail(id) {
  return "john@example.com";
}

module.exports = {
  getUser,
  getUserEmail
};
```

The existing `getUser()` function still works.

You have simply added new functionality.

Therefore:

```text
1.0.0 → 1.1.0
```

### Other Examples

- Adding a new API endpoint.
- Adding a new public function.
- Adding a new optional configuration parameter.
- Adding a new feature.
- Supporting an additional file format.

**Remember:** MINOR version increases when you introduce backward-compatible functionality.

---

## 5. PATCH Version

The PATCH version increases when you introduce backward-compatible bug fixes.

Example:

```text
1.0.0 → 1.0.1
```

### Example

Suppose you have this function:

```javascript
function calculateTotal(price, quantity) {
  return price * quantity + 10;
}
```

The function incorrectly adds an extra 10.

You fix it:

```javascript
function calculateTotal(price, quantity) {
  return price * quantity;
}
```

The intended API remains the same. You have corrected a bug.

Therefore:

```text
1.0.0 → 1.0.1
```

### Other Examples

- Fixing a calculation error.
- Fixing an incorrect validation condition.
- Fixing a memory leak without changing the public API.
- Fixing a UI alignment bug in a library.
- Fixing an incorrect error message.

**Remember:** PATCH is for backward-compatible bug fixes.

---

# PART 2: UNDERSTANDING VERSION NUMBER CHANGES

## 6. Version Number Examples

Suppose your current version is:

```text
1.2.3
```

Let's understand how it changes.

| Change | New Version | Reason |
|---|---|---|
| Bug fix | `1.2.4` | PATCH increased |
| Another bug fix | `1.2.5` | PATCH increased |
| New feature | `1.3.0` | MINOR increased, PATCH reset |
| Another feature | `1.4.0` | MINOR increased |
| Breaking change | `2.0.0` | MAJOR increased, MINOR and PATCH reset |

### Important Rule

When the MAJOR version increases:

```text
1.5.8 → 2.0.0
```

When the MINOR version increases:

```text
1.5.8 → 1.6.0
```

When the PATCH version increases:

```text
1.5.8 → 1.5.9
```

The lower-order components reset to zero when a higher-order component increases.

---

# PART 3: VERSIONING RULES

## 7. Semantic Versioning Rules

The formal SemVer specification defines important rules.

### Rule 1: Version Format

A standard release uses:

```text
MAJOR.MINOR.PATCH
```

Example:

```text
2.4.6
```

### Rule 2: Version Components Must Be Non-Negative Integers

Valid examples:

```text
0.1.0
1.0.0
2.5.3
10.20.30
```

Invalid examples:

```text
-1.0.0
1.-2.0
1.2.-3
```

### Rule 3: Leading Zeroes Are Not Allowed

Valid:

```text
1.2.3
```

Invalid:

```text
01.2.3
1.02.3
1.2.03
```

### Rule 4: Version Numbers Are Immutable

Once you publish a particular version, you should not change the contents associated with that version.

For example, if you publish:

```text
1.0.0
```

You should not modify the published release and publish different code under the same version.

Instead, release:

```text
1.0.1
```

if you make a backward-compatible bug fix.

This ensures that developers using version `1.0.0` can rely on it remaining the same release.

### Rule 5: Version `0.x.x` Indicates Initial Development

Example:

```text
0.1.0
0.2.0
0.5.3
```

Version `0.y.z` indicates initial development, where anything may change.

The public API should not necessarily be considered stable.

Once your API is stable, you can release:

```text
1.0.0
```

This signals that you are declaring a stable public API.

---

# PART 4: PRE-RELEASE VERSIONS

## 8. What Is a Pre-Release Version?

Sometimes developers want to publish a version before the official stable release.

These versions are called pre-release versions.

Example:

```text
1.0.0-alpha
1.0.0-beta
1.0.0-rc.1
```

They are useful for testing software before the final release.

Let's understand common pre-release identifiers.

### A. Alpha

Alpha versions are usually early development releases.

Example:

```text
1.0.0-alpha
```

Possible characteristics:

- Incomplete features.
- Experimental functionality.
- Frequent changes.
- Internal testing.

### B. Beta

Beta versions are generally more mature than alpha versions.

Example:

```text
1.0.0-beta
```

Possible characteristics:

- Most planned features are implemented.
- External testing may begin.
- Some bugs may remain.
- APIs may still change.

### C. Release Candidate (RC)

A Release Candidate is a version that may become the final release if no critical problems are discovered.

Example:

```text
1.0.0-rc.1
```

If everything is satisfactory, the final release can be:

```text
1.0.0
```

### Pre-Release Progression

```text
1.0.0-alpha
       |
       v
1.0.0-beta
       |
       v
1.0.0-rc.1
       |
       v
1.0.0
```

This is a common progression, not a mandatory release process.

---

## 9. Pre-Release Version Comparison

SemVer defines precedence rules for comparing versions.

For example:

```text
1.0.0-alpha
1.0.0-alpha.1
1.0.0-alpha.beta
1.0.0-beta
1.0.0-beta.2
1.0.0-beta.11
1.0.0-rc.1
1.0.0
```

These versions are ordered from lower to higher precedence.

**Important:** A pre-release version has lower precedence than the corresponding normal release.

For example:

```text
1.0.0-rc.1 < 1.0.0
```

Also, numeric identifiers are compared numerically:

```text
1.0.0-beta.2 < 1.0.0-beta.11
```

---

# PART 5: BUILD METADATA

## 10. What Is Build Metadata?

SemVer also supports build metadata.

It is added using the `+` symbol.

Example:

```text
1.0.0+build.123
```

Another example:

```text
2.1.0+20261126
```

Build metadata can contain information about the build.

For example:

- Build number.
- CI pipeline identifier.
- Build environment identifier.
- Internal build information.

### Example

```text
1.0.0-beta.1+build.45
```

Here:

| Component | Meaning |
|---|---|
| `1` | MAJOR |
| `0` | MINOR |
| `0` | PATCH |
| `beta.1` | Pre-release identifier |
| `build.45` | Build metadata |

### Important Rule

Build metadata does not affect version precedence.

For example:

```text
1.0.0+build.1
1.0.0+build.2
```

These versions have equal SemVer precedence.

---

# PART 6: SEMANTIC VERSIONING IN NODE.JS

## 11. Where Do We Use SemVer in Node.js?

Semantic Versioning is particularly important in the npm ecosystem.

Whenever you install a package, its version is usually specified in `package.json`.

Example:

```json
{
  "name": "expense-tracker",
  "version": "1.0.0",
  "dependencies": {
    "express": "5.1.0",
    "mongoose": "8.0.0"
  }
}
```

Here:

```json
"version": "1.0.0"
```

represents your own project's version.

Meanwhile:

```json
"express": "5.1.0"
```

represents the version of the Express dependency requested by your project.

These are two separate versioning concerns.

---

## 12. Understanding Version Ranges in package.json

This is one of the most important topics for Node.js developers.

You may see:

```json
{
  "dependencies": {
    "express": "^5.1.0",
    "mongoose": "~8.0.0",
    "cors": "2.8.5"
  }
}
```

Why do some dependencies have `^`, others have `~`, and some have no symbol?

These symbols define version ranges.

Let's understand them.

### A. Exact Version

```json
{
  "express": "5.1.0"
}
```

This specifies exactly version `5.1.0`.

The dependency declaration does not allow npm to select a different version under the normal semver range resolution.

### B. Caret (`^`)

Example:

```json
{
  "express": "^5.1.0"
}
```

Caret allows compatible updates according to SemVer.

For a normal non-zero major version, this means:

```text
>=5.1.0 <6.0.0
```

Possible matching versions include:

```text
5.1.0
5.1.1
5.2.0
5.9.0
```

But not:

```text
6.0.0
```

because that introduces a new major version.

**Important:** Caret behavior has special rules for `0.x` versions.

For example:

```text
^0.2.3
```

means:

```text
>=0.2.3 <0.3.0
```

And:

```text
^0.0.3
```

means:

```text
>=0.0.3 <0.0.4
```

### C. Tilde (`~`)

Example:

```json
{
  "express": "~5.1.0"
}
```

This allows PATCH-level updates within the specified MINOR version.

It means:

```text
>=5.1.0 <5.2.0
```

Possible matching versions:

```text
5.1.0
5.1.1
5.1.2
5.1.9
```

But not:

```text
5.2.0
```

### D. Greater Than or Equal To (`>=`)

Example:

```json
{
  "express": ">=5.1.0"
}
```

This allows version `5.1.0` and any higher version satisfying the package's other constraints.

There is no upper limit in this range.

### E. Less Than (`<`)

Example:

```json
{
  "express": "<6.0.0"
}
```

This allows versions lower than `6.0.0`.

### F. Range Combination

You can combine conditions.

Example:

```json
{
  "express": ">=5.1.0 <6.0.0"
}
```

This allows versions:

```text
5.1.0
5.2.0
5.9.0
```

But not:

```text
5.0.0
6.0.0
```

### G. Wildcard (`*`)

Example:

```json
{
  "express": "*"
}
```

This allows any version that satisfies npm's package resolution rules.

**Recommendation:** Avoid using `*` for important production dependencies because it provides very little version control.

---

## 13. Version Range Comparison

| Symbol | Example | Meaning |
|---|---|---|
| No symbol | `5.1.0` | Exact version |
| `^` | `^5.1.0` | Compatible updates below next major |
| `~` | `~5.1.0` | Compatible patch updates below next minor |
| `>=` | `>=5.1.0` | Greater than or equal to |
| `>` | `>5.1.0` | Greater than |
| `<` | `<6.0.0` | Less than |
| `<=` | `<=5.1.0` | Less than or equal to |
| `*` | `*` | Any version |
| `||` | `^5.0.0 || ^6.0.0` | Either range |

### Practical Example

Suppose your dependency is:

```json
{
  "dependencies": {
    "express": "^5.1.0",
    "mongoose": "~8.0.0",
    "cors": "2.8.5"
  }
}
```

The meaning is:

- Express: compatible updates within major version 5.
- Mongoose: patch updates within minor version 8.0.
- CORS: exact version 2.8.5.

---

# PART 7: PACKAGE-LOCK.JSON AND VERSIONING

## 14. What Is package-lock.json?

When you install npm dependencies, npm generally creates a file named:

```text
package-lock.json
```

This file records the resolved dependency tree, including specific package versions and other installation information.

Consider:

**package.json**

```json
{
  "dependencies": {
    "express": "^5.1.0"
  }
}
```

This allows compatible versions within the specified range.

Suppose npm resolves the dependency to:

```text
express@5.1.2
```

The lock file records that resolved version.

### Why Is This Important?

Imagine three developers work on the same project.

Without a shared lock file, different installations may resolve different compatible versions depending on when the dependencies are installed.

With a committed `package-lock.json`, npm can reproduce the recorded dependency tree more consistently.

### Important Commands

Install dependencies:

```bash
npm install
```

Install dependencies according to the lock file:

```bash
npm ci
```

Update dependencies within allowed ranges:

```bash
npm update
```

Check outdated dependencies:

```bash
npm outdated
```

**Important:** `npm ci` removes the existing `node_modules` directory before installing dependencies. It is commonly used in CI/CD pipelines.

---

# PART 8: SEMVER IN GIT AND GITHUB

## 15. How Does Git Use Semantic Versioning?

Git itself does not automatically enforce Semantic Versioning.

However, Git tags are commonly used to mark software releases.

For example:

```text
v1.0.0
v1.1.0
v1.1.1
v2.0.0
```

These tags identify specific commits representing released versions.

### Step 1: Complete Your Development

```bash
git add .

git commit -m "feat: add expense reports"
```

### Step 2: Create an Annotated Tag

```bash
git tag -a v1.1.0 -m "Release version 1.1.0"
```

### Step 3: Push the Tag

```bash
git push origin v1.1.0
```

### Step 4: Verify Tags

```bash
git tag
```

Example output:

```text
v1.0.0
v1.1.0
```

### Step 5: Inspect a Tag

```bash
git show v1.1.0
```

You can use GitHub Releases or GitLab Releases to publish release notes associated with your tags.

---

# PART 9: PRACTICAL VERSIONING SCENARIO

## 16. Versioning a Real-World Expense Tracker

Suppose you are developing an Expense Tracker application.

Your first stable release is:

```text
1.0.0
```

Now let's see how its version changes over time.

| Release | Change | Version |
|---|---|---|
| Initial stable release | First production version | `1.0.0` |
| Fix login validation | Bug fix | `1.0.1` |
| Fix expense calculation | Bug fix | `1.0.2` |
| Add expense categories | New feature | `1.1.0` |
| Add monthly reports | New feature | `1.2.0` |
| Fix report calculation | Bug fix | `1.2.1` |
| Change authentication API incompatibly | Breaking change | `2.0.0` |
| Add budget management | New feature | `2.1.0` |
| Fix dashboard rendering | Bug fix | `2.1.1` |

### Visual Version History

```text
1.0.0
  |
  ├── 1.0.1
  |
  ├── 1.0.2
  |
  └── 1.1.0
        |
        └── 1.2.0
              |
              └── 1.2.1
                    |
                    └── 2.0.0
                          |
                          └── 2.1.0
                                |
                                └── 2.1.1
```

This makes it easier for developers and users to understand the evolution of your application.

---

# PART 10: AUTOMATING SEMANTIC VERSIONING

## 17. How Can We Automate Version Updates?

In real-world projects, developers often automate version updates instead of manually editing version numbers.

Some commonly used tools include:

- npm's built-in `npm version` command.
- Changesets.
- semantic-release.
- release-please.

Let's understand the basic npm commands.

### A. Patch Version

```bash
npm version patch
```

Example:

```text
1.0.0 → 1.0.1
```

### B. Minor Version

```bash
npm version minor
```

Example:

```text
1.0.0 → 1.1.0
```

### C. Major Version

```bash
npm version major
```

Example:

```text
1.0.0 → 2.0.0
```

### D. Check the Version

```bash
npm version
```

Or inspect:

```bash
npm pkg get version
```

### Important

`npm version` can update the project's version metadata and create a Git commit and tag by default when run in a Git repository.

For example:

```bash
npm version patch
```

May perform the equivalent of:

1. Updating the version in `package.json`.
2. Updating the root package's lock-file version.
3. Creating a Git commit.
4. Creating a Git tag.

The exact behavior depends on configuration and repository state.

---

# PART 11: COMMON MISTAKES

## 18. Semantic Versioning Mistakes to Avoid

### Mistake 1: Increasing PATCH for a New Feature

Incorrect:

```text
1.0.0 → 1.0.1
```

when you add a new backward-compatible API.

Correct:

```text
1.0.0 → 1.1.0
```

### Mistake 2: Increasing MINOR for a Breaking Change

Incorrect:

```text
1.0.0 → 1.1.0
```

when you remove an existing public API.

Correct:

```text
1.0.0 → 2.0.0
```

### Mistake 3: Reusing an Existing Version

Do not publish different package contents under the same version.

Release a new version instead.

### Mistake 4: Confusing Package Version and Dependency Version

In:

```json
{
  "name": "expense-tracker",
  "version": "2.0.0",
  "dependencies": {
    "express": "^5.1.0"
  }
}
```

- `2.0.0` is the version of your project.
- `^5.1.0` is the version range for Express.

### Mistake 5: Assuming Caret Means Only Patch Updates

Incorrect understanding:

```text
^5.1.0 = only 5.1.x
```

Correct:

```text
^5.1.0 = >=5.1.0 <6.0.0
```

For normal non-zero major versions, it permits both MINOR and PATCH updates.

---

# PART 12: INTERVIEW QUESTIONS

## 19. Important Interview Questions and Answers

### Q1. What is Semantic Versioning?

Semantic Versioning is a versioning standard that uses MAJOR.MINOR.PATCH to communicate the nature of changes in software releases.

### Q2. What are the three components of SemVer?

- MAJOR: Breaking changes.
- MINOR: Backward-compatible new functionality.
- PATCH: Backward-compatible bug fixes.

### Q3. When should you increase the MAJOR version?

When introducing incompatible changes to the public API.

### Q4. When should you increase the MINOR version?

When adding new backward-compatible functionality.

### Q5. When should you increase the PATCH version?

When fixing bugs without introducing backward-incompatible changes.

### Q6. What is a breaking change?

A change that can cause existing consumers of the software to stop working correctly without modification.

### Q7. What is a pre-release version?

A version published before the corresponding stable release, such as alpha, beta, or release candidate.

### Q8. What is build metadata?

Additional information appended to a version using `+`. It does not affect version precedence.

### Q9. What is the difference between `^` and `~` in package.json?

For example:

- `^5.1.0` allows compatible versions below `6.0.0`.
- `~5.1.0` allows versions below `5.2.0`, starting from `5.1.0`.

### Q10. What is package-lock.json?

It records the resolved dependency tree, including specific package versions, helping reproduce installations consistently.

### Q11. What does `npm version patch` do?

It increments the PATCH component of the project's version.

### Q12. Does Git automatically follow Semantic Versioning?

No. Git provides tags and commits, but developers or release automation tools decide the versioning rules.

### Q13. What does version `0.1.0` indicate?

It generally indicates initial development, where the public API is not necessarily stable.

### Q14. What is the difference between `1.0.0-beta.1` and `1.0.0`?

The beta version is a pre-release and has lower precedence than the final stable version.

### Q15. Why is Semantic Versioning important?

It communicates compatibility expectations, helps manage dependencies, and makes software releases more predictable.

---

# PART 13: KNOWLEDGE CHECK

## 20. Test Your Understanding

Try answering these questions without looking at the notes.

1. What is Semantic Versioning?
2. What does MAJOR represent?
3. What does MINOR represent?
4. What does PATCH represent?
5. What is a breaking change?
6. What is the difference between `1.0.0` and `2.0.0`?
7. What version should be released after a backward-compatible bug fix in `2.1.4`?
8. What version should be released after adding a backward-compatible feature to `2.1.4`?
9. What version should be released after a breaking change in `2.1.4`?
10. What is an alpha release?
11. What is a beta release?
12. What is a Release Candidate?
13. What does `+build.123` represent?
14. Does build metadata affect version precedence?
15. What does `^5.1.0` mean?
16. What does `~5.1.0` mean?
17. What is the purpose of package-lock.json?
18. What does `npm version patch` do?
19. How do Git tags help with software versioning?
20. Why should published version numbers be immutable?

---

# 21. Final Revision Cheat Sheet

### SemVer Format

```text
MAJOR.MINOR.PATCH
```

### Version Change Rules

| Change Type | Example |
|---|---|
| Breaking change | `1.0.0 → 2.0.0` |
| New feature | `1.0.0 → 1.1.0` |
| Bug fix | `1.0.0 → 1.0.1` |

### Pre-Release Examples

```text
1.0.0-alpha
1.0.0-beta
1.0.0-rc.1
1.0.0
```

### Build Metadata

```text
1.0.0+build.123
```

### npm Version Commands

```bash
npm version patch

npm version minor

npm version major

npm pkg get version
```

### Dependency Version Symbols

| Symbol | Meaning |
|---|---|
| `^` | Compatible updates below the next major, subject to SemVer rules |
| `~` | Patch updates within the specified minor version |
| `>=` | Greater than or equal to |
| `<=` | Less than or equal to |
| `<` | Less than |
| `>` | Greater than |
| `*` | Any version |

---

## Phase 66 Completed: What You Learned

You now understand:

- Semantic Versioning.
- MAJOR, MINOR, and PATCH.
- Breaking changes.
- Version increment rules.
- Pre-release versions.
- Alpha, Beta, and Release Candidates.
- Build metadata.
- Semantic Versioning in Node.js.
- npm dependency version ranges.
- Caret (`^`) and Tilde (`~`).
- package-lock.json.
- Git tags and software releases.
- Automated version management.

**Next Phase: Phase 67 – Conventional Commits**

We will cover:

- What are Conventional Commits?
- Commit message structure.
- `feat`, `fix`, `docs`, `style`, `refactor`, `test`, and `chore`.
- Breaking change indicators.
- Writing professional commit messages.
- Conventional Commits with Git.
- Commitlint and Husky.
- Automating Semantic Versioning using commit messages.