# Phase 77: Project 3 – Open Source Contribution (Complete Practical Project)

In this phase, you will learn how to contribute to an existing open-source project using Git and GitHub.

In previous projects, you created your own repository and collaborated with simulated team members.

Now we will work from the perspective of an external developer contributing to a repository that belongs to someone else.

This is an important skill for professional developers because many companies value experience with open-source collaboration.

---

# 1. Project Overview

### What Are We Building?

We will simulate contributing to an existing open-source project.

Our example project will be:

**Developer Utility Toolkit**

Imagine an existing GitHub repository containing JavaScript utility functions.

Its structure:

```text
developer-utility-toolkit/
│
├── README.md
├── package.json
├── src/
│   ├── index.js
│   ├── stringUtils.js
│   ├── numberUtils.js
│   └── arrayUtils.js
│
├── tests/
│   ├── stringUtils.test.js
│   ├── numberUtils.test.js
│   └── arrayUtils.test.js
│
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
└── LICENSE
```

Suppose the project has an issue:

```text
Issue #42

Title: Add capitalizeFirstLetter utility function

Description:

The project currently does not have a utility function
to capitalize the first letter of a string.

Please add a function that:

1. Accepts a string.
2. Capitalizes its first character.
3. Preserves the remaining characters.
4. Handles empty strings.
5. Includes unit tests.
```

You will contribute this functionality.

**Important:** This is a simulated project. We will create it locally to understand the contribution workflow. Later, you can apply the same process to a real open-source repository.

### What You Will Learn

1. Understand open-source projects.
2. Find repositories to contribute to.
3. Identify beginner-friendly issues.
4. Understand contribution guidelines.
5. Fork repositories.
6. Clone your fork.
7. Configure upstream remotes.
8. Synchronize your fork.
9. Create contribution branches.
10. Implement changes.
11. Run tests.
12. Push changes.
13. Create Pull Requests.
14. Respond to maintainer feedback.
15. Update your contribution branch.
16. Understand licenses and contribution policies.

---

# 2. Understand Open Source

**Open-source software** is software whose source code is made available under a license that permits specified forms of use, modification and distribution.

Examples of popular open-source projects include:

- React
- Node.js
- Next.js
- Express
- MongoDB

Developers around the world contribute to these projects.

### Why Do Developers Contribute to Open Source?

| Benefit | Explanation |
|---|---|
| Practical experience | Work with real production codebases. |
| Git experience | Learn professional Git workflows. |
| Code review | Receive feedback from experienced developers. |
| Collaboration | Work with developers worldwide. |
| Portfolio | Build publicly visible contributions. |
| Learning | Understand large codebases and architecture. |
| Networking | Connect with other developers. |

### Types of Contributions

Open-source contributions are not limited to writing code.

You can contribute through:

1. Bug fixes.
2. New features.
3. Documentation improvements.
4. Unit tests.
5. Performance improvements.
6. Accessibility improvements.
7. Translation.
8. Issue investigation.
9. Typo corrections.
10. Security vulnerability reports through private disclosure channels.

---

# 3. Step 1 – Find an Open-Source Project

You need to find a repository that accepts contributions.

Start with:

- [GitHub Explore](https://github.com/explore?utm_source=chatgpt.com)
- [GitHub Issues](https://github.com/issues?utm_source=chatgpt.com)
- [GitHub Topics](https://github.com/topics?utm_source=chatgpt.com)

You can also search GitHub using labels such as:

```text
good first issue
help wanted
beginner friendly
documentation
bug
```

### What Does `good first issue` Mean?

It is a label maintainers commonly use to identify issues suitable for newcomers.

Example:

```text
Issue #101

Title: Fix typo in README

Labels:
- good first issue
- documentation
```

Another example:

```text
Issue #102

Title: Add missing array utility function

Labels:
- good first issue
- enhancement
```

### How Should You Choose Your First Contribution?

For your first contribution, prefer:

- Small documentation improvements.
- Simple bug fixes.
- Missing unit tests.
- Small utility functions.
- Clearly defined tasks.

Avoid starting with:

- Large architectural changes.
- Complex database migrations.
- Major framework upgrades.
- Security-sensitive code.
- Issues with unclear requirements.

**Important:** Always check whether an issue is still open and whether another developer is already working on it.

---

# 4. Step 2 – Understand the Repository Before Contributing

Suppose you find an open-source repository.

Do not immediately fork it and start modifying files.

First, understand the project.

Look for these files:

| File | Purpose |
|---|---|
| `README.md` | Understand the project. |
| `CONTRIBUTING.md` | Learn contribution rules. |
| `CODE_OF_CONDUCT.md` | Understand community behavior expectations. |
| `LICENSE` | Understand permitted usage and contribution licensing. |
| `SECURITY.md` | Learn how to report security issues. |
| `package.json` | Understand Node.js dependencies and scripts. |
| `.github/` | Inspect issue templates, PR templates and workflows. |

### Example README

```markdown
# Developer Utility Toolkit

A collection of reusable JavaScript utility functions.

## Features

- String utilities
- Number utilities
- Array utilities

## Installation

npm install

## Testing

npm test

## Contribution

Contributions are welcome.

Please read CONTRIBUTING.md before submitting a Pull Request.
```

### Why Read CONTRIBUTING.md?

Different projects may have different requirements.

For example:

```markdown
# Contributing Guidelines

1. Create an issue before implementing major features.
2. Create a separate branch for every contribution.
3. Follow the existing code style.
4. Write unit tests.
5. Use Conventional Commits.
6. Run tests before submitting a Pull Request.
7. Explain your changes in the Pull Request description.
```

You should follow the project's rules rather than imposing your own preferred workflow.

---

# 5. Step 3 – Understand the Forking Workflow

When contributing to someone else's GitHub repository, you usually do not have direct write access.

You therefore create a **fork**.

### What Is a Fork?

A fork is your own GitHub-hosted copy of another user's repository.

Suppose the original repository is:

```text
original-owner/developer-utility-toolkit
```

You fork it.

Your copy becomes:

```text
your-username/developer-utility-toolkit
```

Now you have two repositories:

| Repository | Purpose |
|---|---|
| Original repository | Maintainer's official project. |
| Forked repository | Your personal copy where you develop changes. |

### Fork Workflow

```text
Original Repository
        |
        v
       Fork
        |
        v
Your GitHub Repository
        |
        v
      Clone
        |
        v
Create Feature Branch
        |
        v
    Make Changes
        |
        v
     Commit
        |
        v
Push to Your Fork
        |
        v
Create Pull Request
        |
        v
Original Repository
```

This is the standard fork-based contribution workflow.

---

# 6. Step 4 – Create a GitHub Repository for Simulation

For practical learning, create your own repository first.

Open:

[GitHub](https://github.com?utm_source=chatgpt.com)

Create a new repository:

```text
developer-utility-toolkit
```

Select:

```text
Visibility: Public
```

Initialize it with a README.

This repository will simulate the original open-source project.

You can use a second GitHub account to simulate the contributor, or simply follow the same fork workflow using your account if GitHub allows you to fork the repository.

---

# 7. Step 5 – Create the Original Project

Clone the original repository:

```bash
git clone https://github.com/ORIGINAL_OWNER/developer-utility-toolkit.git
```

Navigate inside:

```bash
cd developer-utility-toolkit
```

Create the project structure:

```bash
mkdir src
mkdir tests
```

Create:

```text
developer-utility-toolkit/
│
├── README.md
├── package.json
├── src/
│   ├── index.js
│   ├── stringUtils.js
│   ├── numberUtils.js
│   └── arrayUtils.js
│
├── tests/
│   ├── stringUtils.test.js
│   ├── numberUtils.test.js
│   └── arrayUtils.test.js
│
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
└── LICENSE
```

For the simulated original repository, add the following `package.json`:

```json
{
  "name": "developer-utility-toolkit",
  "version": "1.0.0",
  "description": "Reusable JavaScript utility functions",
  "main": "src/index.js",
  "scripts": {
    "test": "node --test"
  }
}
```

Create `src/stringUtils.js`:

```javascript
export function reverseString(str) {
  return str.split("").reverse().join("");
}
```

Create `src/numberUtils.js`:

```javascript
export function isEven(number) {
  return number % 2 === 0;
}
```

Create `src/arrayUtils.js`:

```javascript
export function getUniqueValues(array) {
  return [...new Set(array)];
}
```

Create `src/index.js`:

```javascript
export { reverseString } from "./stringUtils.js";

export { isEven } from "./numberUtils.js";

export { getUniqueValues } from "./arrayUtils.js";
```

Add `"type": "module"` to `package.json` so Node.js treats `.js` files as ES modules:

```json
{
  "name": "developer-utility-toolkit",
  "version": "1.0.0",
  "type": "module",
  "description": "Reusable JavaScript utility functions",
  "main": "src/index.js",
  "scripts": {
    "test": "node --test"
  }
}
```

Create `tests/stringUtils.test.js`:

```javascript
import test from "node:test";
import assert from "node:assert/strict";

import { reverseString } from "../src/stringUtils.js";

test("reverseString reverses a string", () => {
  assert.equal(reverseString("hello"), "olleh");
});
```

Create `tests/numberUtils.test.js`:

```javascript
import test from "node:test";
import assert from "node:assert/strict";

import { isEven } from "../src/numberUtils.js";

test("isEven returns true for even numbers", () => {
  assert.equal(isEven(4), true);
});

test("isEven returns false for odd numbers", () => {
  assert.equal(isEven(5), false);
});
```

Create `tests/arrayUtils.test.js`:

```javascript
import test from "node:test";
import assert from "node:assert/strict";

import { getUniqueValues } from "../src/arrayUtils.js";

test("getUniqueValues removes duplicate values", () => {
  assert.deepEqual(
    getUniqueValues([1, 2, 2, 3]),
    [1, 2, 3]
  );
});
```

Create `CONTRIBUTING.md`:

```markdown
# Contributing Guidelines

Thank you for considering contributing.

## Contribution Process

1. Check existing issues.
2. Discuss major changes before implementation.
3. Fork the repository.
4. Create a feature branch.
5. Implement your changes.
6. Add or update tests.
7. Run npm test.
8. Commit your changes.
9. Push your branch.
10. Open a Pull Request.

## Commit Convention

Use Conventional Commits.

Examples:

- feat: add new utility
- fix: correct string utility
- test: add unit tests
- docs: update documentation

## Code Quality

- Use meaningful function names.
- Keep functions focused.
- Add tests for new functionality.
- Avoid unnecessary dependencies.
```

Add a suitable open-source license if you intend to publish this simulated project for actual public reuse. Do not copy a license file without understanding its terms.

For this exercise, you can use an MIT license after reviewing its requirements.

---

# 8. Step 6 – Commit the Original Project

Check status:

```bash
git status
```

Stage:

```bash
git add .
```

Commit:

```bash
git commit -m "feat: initialize utility toolkit"
```

Push:

```bash
git push origin main
```

Your simulated original project is now available on GitHub.

---

# 9. Step 7 – Fork the Repository

Now act as an external contributor.

Open the original repository on GitHub.

Click:

```text
Fork
```

Choose your GitHub account.

GitHub creates a fork:

```text
YOUR_USERNAME/developer-utility-toolkit
```

You now have:

```text
Original:
ORIGINAL_OWNER/developer-utility-toolkit

Fork:
YOUR_USERNAME/developer-utility-toolkit
```

### Important Difference: Fork vs Clone

| Feature | Fork | Clone |
|---|---|---|
| What it creates | GitHub-hosted repository copy | Local repository copy |
| Where it exists | GitHub | Your computer |
| Typical purpose | Contributing to another project | Working locally |
| Creates a new GitHub repository | Yes | No |
| Requires a local copy | No | Yes |

**Remember:**

Fork = Create your own GitHub copy.

Clone = Download a repository to your computer.

---

# 10. Step 8 – Clone Your Fork

Now clone your fork, not the original repository.

```bash
git clone https://github.com/YOUR_USERNAME/developer-utility-toolkit.git
```

Navigate:

```bash
cd developer-utility-toolkit
```

Check remote:

```bash
git remote -v
```

Expected:

```text
origin  https://github.com/YOUR_USERNAME/developer-utility-toolkit.git (fetch)
origin  https://github.com/YOUR_USERNAME/developer-utility-toolkit.git (push)
```

At this point, `origin` points to your fork.

---

# 11. Step 9 – Configure the Upstream Remote

This is one of the most important concepts in open-source contribution.

Your fork is not the original repository.

You need to configure a second remote pointing to the original project.

Add upstream:

```bash
git remote add upstream https://github.com/ORIGINAL_OWNER/developer-utility-toolkit.git
```

Check:

```bash
git remote -v
```

Expected:

```text
origin    https://github.com/YOUR_USERNAME/developer-utility-toolkit.git (fetch)
origin    https://github.com/YOUR_USERNAME/developer-utility-toolkit.git (push)

upstream  https://github.com/ORIGINAL_OWNER/developer-utility-toolkit.git (fetch)
upstream  https://github.com/ORIGINAL_OWNER/developer-utility-toolkit.git (push)
```

### Understanding Origin vs Upstream

| Remote | Meaning |
|---|---|
| `origin` | Your fork. |
| `upstream` | Original repository. |

Typical workflow:

- Fetch updates from `upstream`.
- Push your contribution branch to `origin`.
- Create a Pull Request from your fork to the original repository.

### Visual Explanation

```text
       Original Repository
               |
               |
            upstream
               |
               v
          Local Clone
               |
               |
             origin
               |
               v
           Your Fork
```

This is the standard fork-based workflow.

---

# 12. Step 10 – Synchronize Your Fork With Upstream

Suppose the original maintainer updates the project after you fork it.

Your fork may now be behind the original repository.

You need to synchronize it.

Fetch upstream:

```bash
git fetch upstream
```

Switch to main:

```bash
git switch main
```

Update your local main:

```bash
git merge --ff-only upstream/main
```

Now push the updated main to your fork:

```bash
git push origin main
```

Your fork and local main are now synchronized with the original repository's `main` branch.

### Alternative: GitHub's Sync Fork Feature

GitHub also provides a synchronization option on forked repositories.

You can use the interface to update your fork when available.

However, understanding the Git commands is important because they provide more control.

---

# 13. Step 11 – Understand the Open-Source Issue

Return to the simulated original repository.

Create an issue:

**Title:**

```text
Add capitalizeFirstLetter utility function
```

**Description:**

```markdown
## Problem

The utility toolkit does not currently provide a function
to capitalize the first letter of a string.

## Expected Behavior

Add a function named capitalizeFirstLetter.

Requirements:

1. Accept a string.
2. Capitalize the first character.
3. Preserve the remaining characters.
4. Return an empty string for empty input.
5. Include unit tests.

## Example

capitalizeFirstLetter("hello")

Expected output:

"Hello"
```

Suppose the maintainer labels it:

```text
good first issue
enhancement
```

You can now work on this issue.

### Why Should You Understand the Issue First?

Before implementing a contribution, understand:

- What problem needs to be solved?
- What output is expected?
- Which files may need modification?
- Are tests required?
- Are there special coding conventions?
- Has someone already submitted a solution?

Do not assume your preferred implementation is the one maintainers want.

---

# 14. Step 12 – Create a Contribution Branch

In your local fork clone, ensure you are on the latest main branch:

```bash
git switch main
git pull --ff-only origin main
```

Fetch the original repository:

```bash
git fetch upstream
```

Check whether upstream has newer changes:

```bash
git log --oneline main..upstream/main
```

If there are newer upstream commits, synchronize:

```bash
git merge --ff-only upstream/main
```

Then update your fork:

```bash
git push origin main
```

Now create your contribution branch:

```bash
git switch -c feature/capitalize-first-letter
```

Verify:

```bash
git branch
```

Expected:

```text
* feature/capitalize-first-letter
  main
```

---

# 15. Step 13 – Implement the Feature

Open:

```text
src/stringUtils.js
```

Existing code:

```javascript
export function reverseString(str) {
  return str.split("").reverse().join("");
}
```

Add:

```javascript
export function capitalizeFirstLetter(str) {
  if (typeof str !== "string") {
    throw new TypeError("Expected a string");
  }

  if (str.length === 0) {
    return "";
  }

  return str.charAt(0).toUpperCase() + str.slice(1);
}
```

### Understanding the Implementation

Consider:

```javascript
capitalizeFirstLetter("hello");
```

Step by step:

**Step 1:**

```javascript
str.charAt(0)
```

Returns:

```text
h
```

**Step 2:**

```javascript
str.charAt(0).toUpperCase()
```

Returns:

```text
H
```

**Step 3:**

```javascript
str.slice(1)
```

Returns:

```text
ello
```

**Step 4:**

```javascript
"H" + "ello"
```

Final output:

```text
Hello
```

The function also handles empty strings and rejects non-string values.

Note that this implementation operates on UTF-16 code units. Some Unicode characters, such as emoji or certain supplementary characters, require more careful Unicode-aware handling. Follow the target project's requirements for international text.

---

# 16. Step 14 – Add Unit Tests

Open:

```text
tests/stringUtils.test.js
```

Existing test:

```javascript
import test from "node:test";
import assert from "node:assert/strict";

import { reverseString } from "../src/stringUtils.js";

test("reverseString reverses a string", () => {
  assert.equal(reverseString("hello"), "olleh");
});
```

Add tests:

```javascript
import {
  reverseString,
  capitalizeFirstLetter
} from "../src/stringUtils.js";

test("capitalizeFirstLetter capitalizes first character", () => {
  assert.equal(
    capitalizeFirstLetter("hello"),
    "Hello"
  );
});

test("capitalizeFirstLetter handles empty strings", () => {
  assert.equal(
    capitalizeFirstLetter(""),
    ""
  );
});

test("capitalizeFirstLetter preserves remaining characters", () => {
  assert.equal(
    capitalizeFirstLetter("hELLO"),
    "HELLO"
  );
});

test("capitalizeFirstLetter throws for non-string input", () => {
  assert.throws(
    () => capitalizeFirstLetter(123),
    TypeError
  );
});
```

**Note:** The import in this updated test replaces the original import. Do not keep both import declarations for the same module.

---

# 17. Step 15 – Export the New Function

Open:

```text
src/index.js
```

Existing:

```javascript
export { reverseString } from "./stringUtils.js";

export { isEven } from "./numberUtils.js";

export { getUniqueValues } from "./arrayUtils.js";
```

Update:

```javascript
export {
  reverseString,
  capitalizeFirstLetter
} from "./stringUtils.js";

export { isEven } from "./numberUtils.js";

export { getUniqueValues } from "./arrayUtils.js";
```

This makes the new utility available through the main package entry point.

---

# 18. Step 16 – Run Tests

Execute:

```bash
npm test
```

The project uses Node.js's built-in test runner.

Expected output will be similar to:

```text
✔ reverseString reverses a string
✔ capitalizeFirstLetter capitalizes first character
✔ capitalizeFirstLetter handles empty strings
✔ capitalizeFirstLetter preserves remaining characters
✔ capitalizeFirstLetter throws for non-string input

tests 5
pass 5
fail 0
```

If tests fail:

1. Read the error.
2. Identify the failing test.
3. Inspect the implementation.
4. Fix the problem.
5. Run tests again.

### Why Are Tests Important in Open Source?

Maintainers need confidence that your change:

- Solves the reported issue.
- Works as expected.
- Does not break existing functionality.
- Handles relevant edge cases.

---

# 19. Step 17 – Review Your Changes

Before committing, inspect your changes.

Check status:

```bash
git status
```

Inspect the diff:

```bash
git diff
```

Expected modified files:

```text
src/stringUtils.js
src/index.js
tests/stringUtils.test.js
```

Check the summary:

```bash
git diff --stat
```

Inspect staged changes after staging:

```bash
git diff --staged
```

This is important because maintainers expect focused contributions.

Do not accidentally include:

- `node_modules/`
- `.env`
- Debug files.
- Unrelated documentation changes.
- Temporary files.

---

# 20. Step 18 – Create a Conventional Commit

Stage the files:

```bash
git add src/stringUtils.js
git add src/index.js
git add tests/stringUtils.test.js
```

Commit:

```bash
git commit -m "feat: add capitalize first letter utility"
```

Alternatively, if the repository requires an issue number or a particular commit format, follow its contribution guidelines.

For example:

```bash
git commit -m "feat: add capitalize first letter utility (#42)"
```

Not all projects use the same commit convention.

---

# 21. Step 19 – Push Your Contribution to Your Fork

Push the feature branch:

```bash
git push -u origin feature/capitalize-first-letter
```

Your contribution is now available in your GitHub fork.

Remember:

```text
origin   → Your fork
upstream → Original repository
```

You push to `origin`, not directly to `upstream`, unless you have been granted direct access and the project specifically uses that workflow.

---

# 22. Step 20 – Create a Pull Request to the Original Repository

Open your fork on GitHub.

You should see an option to compare and create a Pull Request.

Select:

```text
Base repository:
ORIGINAL_OWNER/developer-utility-toolkit

Base branch:
main

Head repository:
YOUR_USERNAME/developer-utility-toolkit

Compare branch:
feature/capitalize-first-letter
```

This is an important distinction.

You are proposing changes:

**From your fork → To the original repository.**

### Pull Request Title

```text
feat: add capitalizeFirstLetter utility
```

### Pull Request Description

```markdown
## Summary

Added a capitalizeFirstLetter utility function.

## Related Issue

Closes #42

## Changes

- Added capitalizeFirstLetter function.
- Exported the function from the package entry point.
- Added unit tests.

## Testing

- [x] Existing tests pass.
- [x] New unit tests pass.
- [x] Empty string handling tested.
- [x] Non-string input tested.

## Additional Notes

The implementation preserves the remaining characters
and capitalizes only the first character.
```

Click:

```text
Create Pull Request
```

Your contribution has now been submitted.

---

# 23. Step 21 – Understand What Happens After Submitting a PR

Once your Pull Request is submitted, the project maintainer reviews it.

Possible outcomes:

| Outcome | Meaning |
|---|---|
| Approved | Maintainer approves your changes. |
| Changes requested | Maintainer wants modifications. |
| Commented | Maintainer provides feedback. |
| CI failed | Automated checks found a problem. |
| Merged | Your contribution is integrated. |
| Closed | PR is closed without merging. |

### Important

Creating a Pull Request does not guarantee that it will be merged.

Maintainers decide whether the contribution meets project requirements.

They may ask you to:

- Change function naming.
- Improve implementation.
- Add more tests.
- Update documentation.
- Follow a different coding convention.
- Split a large contribution into smaller PRs.

---

# 24. Step 22 – Respond to Maintainer Feedback

Suppose the maintainer leaves this comment:

```text
The function implementation looks good.

Please add a test for whitespace-only strings.
```

You need to update your existing contribution branch.

Open:

```text
tests/stringUtils.test.js
```

Add:

```javascript
test("capitalizeFirstLetter handles whitespace-only strings", () => {
  assert.equal(
    capitalizeFirstLetter(" "),
    " "
  );
});
```

Run tests:

```bash
npm test
```

Stage and commit:

```bash
git add tests/stringUtils.test.js
git commit -m "test: cover whitespace-only strings"
```

Push:

```bash
git push
```

GitHub automatically updates your existing Pull Request.

**You do not need to create another Pull Request.**

This is an important point in open-source collaboration.

---

# 25. Step 23 – Keep Your Fork Updated

Suppose the maintainer merges several other Pull Requests while you are working.

Your fork may become outdated.

Update your local repository.

First fetch upstream:

```bash
git fetch upstream
```

Switch to main:

```bash
git switch main
```

Integrate upstream changes:

```bash
git merge --ff-only upstream/main
```

Push the updated main to your fork:

```bash
git push origin main
```

Now your local main and fork are synchronized with the original repository.

### What If Your Feature Branch Is Also Behind?

Switch to your feature branch:

```bash
git switch feature/capitalize-first-letter
```

You can rebase it:

```bash
git rebase main
```

Resolve any conflicts if necessary.

Then push:

```bash
git push --force-with-lease
```

Use `--force-with-lease` only if you understand that your branch history has been rewritten and you are coordinating with anyone else using that branch.

For a branch used only by you, this is often appropriate after a rebase.

If the project discourages history rewriting or the branch is shared, coordinate and follow its policy.

---

# 26. Step 24 – Understand Open-Source Licenses

Before contributing to an open-source project, understand its license.

A license specifies the terms under which software can be used, modified and distributed.

Common open-source licenses include:

| License | General Characteristics |
|---|---|
| MIT | Permissive license with relatively simple conditions. |
| Apache 2.0 | Permissive license with explicit patent provisions. |
| GPL-2.0 | Copyleft license with distribution requirements. |
| GPL-3.0 | Copyleft license with additional provisions, including patent-related terms. |
| BSD | Permissive family of licenses with varying conditions. |

### Why Is Licensing Important?

Suppose you find code on GitHub.

You cannot automatically assume that all publicly visible code is free to reuse under any conditions.

You should check:

```text
LICENSE
```

Also check the project's contribution terms.

Some projects require:

- Contributor License Agreements (CLAs).
- Developer Certificate of Origin (DCO) sign-offs.
- Specific copyright notices.
- Additional contribution permissions.

Follow the repository's stated requirements.

---

# 27. Step 25 – Understand DCO and CLA

Some open-source projects require additional contributor agreements.

### Developer Certificate of Origin (DCO)

DCO is a certification that you have the right to submit your contribution under the project's terms.

Some projects require a sign-off on commits:

```bash
git commit -s -m "feat: add capitalize first letter utility"
```

This adds a `Signed-off-by` line to the commit message.

Example:

```text
feat: add capitalize first letter utility

Signed-off-by: Developer <developer@example.com>
```

The exact meaning and legal implications should be understood before signing.

### Contributor License Agreement (CLA)

A CLA is an agreement between the contributor and the project owner or organization concerning rights associated with contributions.

Some projects require signing a CLA before accepting a Pull Request.

### DCO vs CLA

| Feature | DCO | CLA |
|---|---|---|
| Format | Certification, often through commit sign-off | Contributor agreement |
| Typical workflow | `git commit -s` | Sign through project process |
| Purpose | Confirms contribution rights and origin | Defines rights and permissions relating to contributions |
| Requirement | Project-dependent | Project-dependent |

---

# 28. Step 26 – Security Rules for Open-Source Contributions

Open-source contribution requires security awareness.

Never:

- Commit API keys.
- Upload `.env` files.
- Include private credentials.
- Publish private user information.
- Add suspicious dependencies without review.
- Copy code without checking licensing.
- Execute untrusted scripts without inspection.

If you discover a security vulnerability in an open-source project, do not automatically create a public issue with exploit details.

Check:

```text
SECURITY.md
```

Follow the project's private vulnerability reporting process.

---

# 29. Step 27 – Complete Open-Source Contribution Workflow

Let's summarize the entire process.

```text
Find Open-Source Project
          |
          v
Read README and Guidelines
          |
          v
Find a Suitable Issue
          |
          v
Discuss the Issue if Required
          |
          v
Fork Repository
          |
          v
Clone Your Fork
          |
          v
Add Upstream Remote
          |
          v
Synchronize Your Fork
          |
          v
Create Feature Branch
          |
          v
Implement Changes
          |
          v
Write Unit Tests
          |
          v
Run Tests and Review Diff
          |
          v
Create Commit
          |
          v
Push to Your Fork
          |
          v
Create Pull Request
          |
          v
Maintainer Review
          |
          v
Address Feedback
          |
          v
Update Pull Request
          |
          v
Approval and Merge
          |
          v
Contribution Completed
```

---

# 30. Important Git Commands – Quick Revision

| Command | Purpose |
|---|---|
| `git clone URL` | Clone a repository. |
| `git remote -v` | View configured remotes. |
| `git remote add upstream URL` | Add original repository as upstream. |
| `git fetch upstream` | Fetch changes from original repository. |
| `git switch main` | Switch to main branch. |
| `git merge --ff-only upstream/main` | Fast-forward local main to upstream main. |
| `git push origin main` | Push local main to your fork. |
| `git switch -c feature/name` | Create a contribution branch. |
| `git add .` | Stage changes. |
| `git diff` | Inspect unstaged changes. |
| `git diff --staged` | Inspect staged changes. |
| `git commit -m "message"` | Create a commit. |
| `git commit -s -m "message"` | Create a sign-off commit. |
| `git push -u origin branch` | Push and configure upstream tracking. |
| `git rebase main` | Replay feature commits onto main. |
| `git rebase --abort` | Abort an active rebase. |
| `git push --force-with-lease` | Safely update a remote branch after history rewriting, subject to coordination. |

---

# 31. Common Open-Source Contribution Mistakes

| Mistake | Why It Is a Problem | Better Practice |
|---|---|---|
| Not reading CONTRIBUTING.md | Contribution may violate project rules. | Read guidelines first. |
| Working directly on main | Makes contribution management difficult. | Use feature branches. |
| Forgetting upstream remote | Difficult to synchronize with original project. | Configure upstream after cloning. |
| Creating duplicate issues | Wastes maintainer time. | Search existing issues first. |
| Submitting huge PRs | Hard to review and maintain. | Submit focused changes. |
| Not adding tests | Reduces confidence in changes. | Test new functionality. |
| Ignoring maintainer feedback | Delays or blocks contribution. | Respond constructively. |
| Pushing to the wrong repository | Changes may go to the wrong destination. | Verify origin and upstream. |
| Committing secrets | Creates security exposure. | Review staged files. |
| Assuming every PR will be merged | Maintainers control acceptance. | Respect project decisions. |
| Force-pushing shared branches | Can overwrite others' work. | Coordinate history rewrites. |

---

# 32. Interview Questions – Open Source Contribution

### Q1. What is open-source software?

Software distributed under a license that grants users specified rights to inspect, use, modify and distribute its source code.

### Q2. What is a fork?

A fork is a GitHub-hosted copy of another repository under your own account or organization.

### Q3. What is the difference between fork and clone?

A fork creates a hosted repository copy. A clone downloads a repository to your local machine.

### Q4. What is upstream?

Upstream is the remote conventionally used to refer to the original repository from which your fork was created.

### Q5. Why do we use origin and upstream?

`origin` usually points to your fork, while `upstream` points to the original repository.

### Q6. How do you synchronize your fork?

```bash
git fetch upstream
git switch main
git merge --ff-only upstream/main
git push origin main
```

### Q7. What is a good first issue?

It is a label used to identify an issue that is relatively approachable for newcomers.

### Q8. Why should you read CONTRIBUTING.md?

It explains the project's contribution process, coding standards, testing requirements and Pull Request expectations.

### Q9. Can you modify an open-source project without permission?

The license determines what rights you have to use and modify the code. However, submitting changes to the original repository requires acceptance through its contribution process or appropriate repository permissions.

### Q10. What is a Pull Request in open source?

It is a proposal to integrate changes from your fork or branch into the original repository.

### Q11. What happens if a maintainer requests changes?

You update your existing contribution branch, commit the modifications and push them. The existing Pull Request is updated.

### Q12. What is a CLA?

A Contributor License Agreement is an agreement defining rights and permissions relating to submitted contributions.

### Q13. What is DCO?

Developer Certificate of Origin is a certification process used by some projects to confirm that contributors have the right to submit their work.

### Q14. Why should you not publish security vulnerabilities in public issues?

Public disclosure may expose users to exploitation before a fix is available. Follow the project's private vulnerability disclosure process.

### Q15. Does submitting a Pull Request guarantee acceptance?

No. Maintainers decide whether the contribution meets project requirements.

---

# 33. Knowledge Check

Try answering these questions without looking at the notes.

1. What is open-source software?
2. What is the purpose of a GitHub fork?
3. What is the difference between fork and clone?
4. What is the difference between origin and upstream?
5. Why should you read CONTRIBUTING.md?
6. What does `git remote add upstream` do?
7. How do you synchronize your fork with the original repository?
8. Why should you create a feature branch for your contribution?
9. Why should you add unit tests?
10. How do you submit a Pull Request from your fork to the original repository?
11. What happens when a maintainer requests changes?
12. What is the purpose of DCO?
13. What is a CLA?
14. Why should you check a repository's LICENSE file?
15. What should you do if you discover a security vulnerability?

---

# 34. Final Revision

You have learned the complete fork-based open-source contribution workflow.

The most important concepts are:

1. **Open Source:** Software distributed under a license that permits specified forms of use and contribution.
2. **Fork:** Creates your own hosted copy of an existing repository.
3. **Clone:** Downloads a repository to your computer.
4. **Origin:** Your fork.
5. **Upstream:** The original repository.
6. **Issue:** Describes a bug, feature request or other task.
7. **Contribution Branch:** Isolates your proposed changes.
8. **Unit Tests:** Verify that your changes work correctly.
9. **Pull Request:** Proposes your changes to the original repository.
10. **Maintainer Review:** Checks the quality and suitability of your contribution.
11. **DCO and CLA:** Additional contribution requirements used by some projects.
12. **License:** Defines the legal terms for using and distributing software.

## Phase 77 Complete – Project 3

You have now covered three major practical Git projects:

| Phase | Project | Main Learning |
|---|---|---|
| 75 | Personal Git Repository | Individual repository management. |
| 76 | Team Collaboration | Working with developers through shared repositories. |
| 77 | Open Source Contribution | Contributing to external repositories. |

### Next: Phase 78 – Project 4: GitHub Actions CI/CD

In the next project, we will build a practical CI/CD pipeline using GitHub Actions.

You will learn to:

- Create GitHub Actions workflows.
- Understand workflow YAML.
- Configure triggers and events.
- Run automated tests.
- Build a Next.js application.
- Configure environment variables and secrets.
- Use GitHub Actions artifacts and caching.
- Deploy an application automatically.

We will connect Git, GitHub and CI/CD into a professional development workflow.