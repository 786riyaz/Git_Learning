# Phase 55: Git Bisect – Complete Learning Guide

## 1. What Is Git Bisect?

**Git Bisect is a Git debugging tool that helps you identify the exact commit that introduced a bug by using binary search.**

Suppose your application was working correctly last week, but today you discover that the login functionality is broken.

You have 100 commits between the last known working version and the current version.

Checking every commit manually would take a lot of time.

Git Bisect solves this problem by automatically narrowing down the possible range of commits.

### Simple Definition

Git Bisect performs a binary search through commit history to identify the commit that introduced a problem.

### Real-World Example

Imagine your Expense Tracker application has the following history:

```text
A --- B --- C --- D --- E --- F --- G --- H
```

You know:

- Commit `A` was working correctly.
- Commit `H` contains a bug.
- Somewhere between `A` and `H`, a developer introduced the bug.

Instead of checking all eight commits manually, Git Bisect selects commits in the middle and asks you to test them.

It continues narrowing the range until it identifies the first bad commit.

---

## 2. Why Do We Need Git Bisect?

Consider a real development scenario.

You are working on a Next.js application.

Everything was working correctly yesterday.

Today, you discover:

- Login functionality is broken.
- The dashboard is not loading.
- API requests are failing.
- A database query returns incorrect results.

You know that the problem was introduced by a recent code change.

However, your repository contains hundreds of commits.

You could inspect every commit using:

```bash
git log --oneline
```

But identifying the problematic commit manually is time-consuming.

Git Bisect helps you find it efficiently.

### Common Use Cases

| Situation | How Git Bisect Helps |
|---|---|
| Login functionality stopped working | Finds the commit that broke login |
| API response changed unexpectedly | Identifies the problematic code change |
| Performance became slower | Finds when the performance regression started |
| Tests started failing | Identifies the first commit that introduced the failure |
| UI stopped rendering correctly | Finds the commit responsible |
| Database queries started returning incorrect results | Helps identify the change responsible |

---

# 3. Understanding Binary Search

Before learning Git Bisect, you should understand binary search.

Binary search is an algorithm that repeatedly divides a sorted search range into two halves.

It eliminates half of the remaining possibilities at each step.

### Example

Suppose you have 100 commits.

You know:

- Commit 1 is good.
- Commit 100 is bad.

You need to find the first bad commit.

Instead of testing every commit, binary search works like this:

**Step 1:** Check the middle commit.

```text
1 ---------------- 50 ---------------- 100
                   TEST
```

Suppose commit 50 is bad.

Now the possible range is:

```text
1 ---------------- 50
```

**Step 2:** Check the middle of the remaining range.

```text
1 -------- 25 -------- 50
             TEST
```

Suppose commit 25 is good.

Now:

```text
25 -------- 50
```

**Step 3:** Continue dividing the range.

```text
25 --- 37 --- 50
        TEST
```

Eventually, Git identifies the first bad commit.

### Linear Search vs Binary Search

| Feature | Linear Search | Binary Search |
|---|---|---|
| Search method | Checks one by one | Divides range into halves |
| Time complexity | O(n) | O(log n) |
| 100 commits | Up to 100 checks | Approximately 7 checks |
| 1,000 commits | Up to 1,000 checks | Approximately 10 checks |
| Efficiency | Slower | Much faster |

**Important:** Binary search requires a meaningful good-to-bad ordering. Git Bisect assumes the bug was introduced somewhere between the known good and bad commits and that the test can classify intermediate commits reliably.

---

# 4. Understanding Git Bisect Workflow

Git Bisect uses three important commands:

```bash
git bisect start
git bisect good
git bisect bad
```

Let's understand them.

| Command | Purpose |
|---|---|
| `git bisect start` | Starts a bisect session |
| `git bisect good` | Marks a commit as working correctly |
| `git bisect bad` | Marks a commit as containing the bug |
| `git bisect reset` | Ends the bisect session |

### Basic Workflow

```text
Start Bisect
     |
     v
Mark Known Good Commit
     |
     v
Mark Known Bad Commit
     |
     v
Git Selects Middle Commit
     |
     v
Test Application
     |
     v
Mark Good or Bad
     |
     v
Git Selects Another Commit
     |
     v
Repeat Until First Bad Commit Is Found
```

---

# 5. Basic Git Bisect Commands

Let's understand the commands individually.

### 1. Start Bisect

```bash
git bisect start
```

This starts a bisect session.

### 2. Mark Current Commit as Bad

```bash
git bisect bad
```

This tells Git that the current commit contains the bug.

You can also provide a commit hash:

```bash
git bisect bad <commit-hash>
```

### 3. Mark a Known Working Commit as Good

```bash
git bisect good <commit-hash>
```

This tells Git that the specified commit does not contain the bug.

### 4. Reset Bisect

```bash
git bisect reset
```

This ends the bisect session and returns you to the branch position from which the session started.

---

# 6. Practical Example: Finding a Bug

Let's perform a complete Git Bisect exercise.

Suppose you have an Expense Tracker application with this commit history:

```text
A --- B --- C --- D --- E --- F --- G --- H
```

You know:

- Commit `A` works correctly.
- Commit `H` contains a bug.
- The bug was introduced somewhere between them.

### Step 1: Open Your Project

```bash
cd expense-tracker
```

Check the current branch:

```bash
git branch --show-current
```

Check commit history:

```bash
git log --oneline
```

### Step 2: Start Bisect

```bash
git bisect start
```

### Step 3: Mark Current Commit as Bad

```bash
git bisect bad
```

This marks the current commit as containing the bug.

### Step 4: Mark the Known Good Commit

Suppose commit `A` has this hash:

```text
a123456
```

Execute:

```bash
git bisect good a123456
```

Git now knows the search boundaries.

### Step 5: Git Checks Out a Middle Commit

Git automatically checks out a commit in the middle of the range.

You may see output similar to:

```text
Bisecting: 3 revisions left to test after this
[def5678] update dashboard functionality
```

The exact commit depends on your repository history.

### Step 6: Test the Application

Run your application:

```bash
npm install
```

```bash
npm run dev
```

Now test the functionality that was broken.

Suppose the application works correctly.

Mark the current commit as good:

```bash
git bisect good
```

Git narrows the search range and checks out another commit.

### Step 7: Test Again

Suppose the application is now broken.

Mark the commit as bad:

```bash
git bisect bad
```

Continue testing the commits selected by Git.

### Step 8: Identify the First Bad Commit

Eventually, Git reports something similar to:

```text
abc1234 is the first bad commit

commit abc1234
Author: Developer
Date: ...

    fix: update authentication logic
```

Congratulations!

You have identified the commit that introduced the bug.

### Step 9: End Bisect

```bash
git bisect reset
```

Your repository returns to the branch position from which you started the bisect session.

---

# 7. Understanding Git Bisect Output

During a bisect session, Git may display:

```text
Bisecting: 5 revisions left to test after this
[abc1234] update authentication
```

Let's understand this output.

| Part | Meaning |
|---|---|
| `Bisecting` | Git is performing binary search |
| `5 revisions left` | Remaining candidate revisions to investigate |
| `abc1234` | Selected commit hash |
| `update authentication` | Commit message |

Git automatically checks out the selected commit.

You don't need to manually switch branches during the normal bisect workflow.

**Important:** During Bisect, HEAD is typically detached because Git checks out individual commits for testing.

Do not create ordinary development commits during this investigation unless you have a specific reason and understand the implications.

---

# 8. Git Bisect with Commit Hashes

You do not always need to mark the current commit.

You can provide commit hashes directly.

Example:

```bash
git bisect start
```

Mark the latest commit as bad:

```bash
git bisect bad abc1234
```

Mark an older commit as good:

```bash
git bisect good def5678
```

Git begins searching between these commits.

### Complete Example

```bash
git bisect start

git bisect bad HEAD

git bisect good HEAD~20
```

Here:

- `HEAD` represents the current commit.
- `HEAD~20` represents the twentieth first-parent ancestor of HEAD.

Git searches the relevant commit history between these boundaries.

This is particularly useful when you know the latest commit is broken and an older commit was working.

---

# 9. Git Bisect Good vs Bad vs Skip

Sometimes, a selected commit cannot be classified.

For example:

- The application does not build.
- Required dependencies are unavailable.
- A commit is unrelated to the feature being tested.
- The selected commit has a different environment requirement.

In such situations, Git provides:

```bash
git bisect skip
```

### Understanding the Commands

| Command | Meaning |
|---|---|
| `git bisect good` | This commit does not contain the bug |
| `git bisect bad` | This commit contains the bug |
| `git bisect skip` | This commit cannot be classified |

### Example

```bash
git bisect start

git bisect bad HEAD

git bisect good HEAD~15
```

Git checks out a commit.

Suppose that commit cannot be tested because the application does not build.

Execute:

```bash
git bisect skip
```

Git continues the search using the remaining available commits.

**Important:** Skipping commits can make the final result less precise. Git may identify a range of possible first bad commits instead of one exact commit.

---

# 10. Git Bisect with Multiple Skipped Commits

You can skip multiple commits.

Example:

```bash
git bisect skip HEAD~5
```

You can also skip a range:

```bash
git bisect skip HEAD~10..HEAD~5
```

This marks the selected range as untestable.

You can also provide multiple commit references:

```bash
git bisect skip HEAD~5 HEAD~4 HEAD~3
```

This is useful when several commits cannot be tested.

However, avoid skipping large portions of history because Git may not be able to determine the exact first bad commit.

---

# 11. Git Bisect with a Specific Branch or Range

You can start a bisect session with specific good and bad commits.

For example:

```bash
git bisect start HEAD v1.0.0
```

Here:

- `HEAD` is treated as the bad endpoint.
- `v1.0.0` is treated as the good endpoint.

You can also explicitly specify:

```bash
git bisect start
git bisect bad HEAD
git bisect good v1.0.0
```

This is useful when investigating bugs introduced after a particular software release.

### Example: Debugging Between Releases

Suppose:

```text
v1.0.0 --- A --- B --- C --- D --- v2.0.0
```

Version `v1.0.0` worked correctly.

Version `v2.0.0` contains a bug.

You can search between the two tags:

```bash
git bisect start v2.0.0 v1.0.0
```

Git treats the first argument as bad and the second as good.

---

# 12. Automated Git Bisect

So far, we have tested each selected commit manually.

But Git also supports automated testing.

This is one of its most powerful features.

The command is:

```bash
git bisect run <command>
```

Git executes the specified command against each selected commit.

The command's exit code determines whether the commit is good, bad, or untestable.

### Exit Code Rules

| Exit Code | Meaning |
|---|---|
| `0` | Good |
| `1–127`, except `125` | Bad |
| `125` | Skip this commit |
| `128` or higher | Abort the bisect run |

For automated testing, your script must use exit codes consistently.

### Example

Suppose your application has an automated test:

```bash
npm test
```

You can execute:

```bash
git bisect start

git bisect bad HEAD

git bisect good HEAD~20

git bisect run npm test
```

Git will:

1. Select a commit.
2. Run `npm test`.
3. Check the exit code.
4. Mark the commit good or bad.
5. Select another commit.
6. Repeat until it identifies the first bad commit or reaches an ambiguity.

**Important:** This assumes the test command reliably detects the specific regression and can run at each selected commit.

---

# 13. Automated Git Bisect with a Shell Script

In professional projects, you may want to execute multiple commands for each commit.

For example:

1. Install dependencies.
2. Build the project.
3. Run tests.
4. Return the correct exit code.

You can create a script.

### Example: `test-bisect.sh`

```bash
#!/bin/sh

npm install

npm test
```

Make it executable in Git Bash:

```bash
chmod +x test-bisect.sh
```

Run:

```bash
git bisect run ./test-bisect.sh
```

Git executes the script at every selected commit.

### Improved Example

Suppose you want to check whether an authentication test passes.

```bash
#!/bin/sh

npm install || exit 125

npm test -- --runInBand
```

Here:

- If dependency installation fails, the script returns `125`, so Git skips the commit.
- Otherwise, the test result determines whether the commit is good or bad.

The exact test command depends on your testing framework.

**Important:** Use `125` only when the commit cannot be meaningfully classified. Do not automatically treat every installation or infrastructure failure as a bad commit.

---

# 14. Git Bisect with Node.js

Let's use a practical Node.js example.

Suppose your Expense Tracker application contains:

```text
expense-tracker/
│
├── src/
│   ├── calculator.js
│   └── app.js
│
├── tests/
│   └── calculator.test.js
│
└── package.json
```

Your `calculator.js` contains:

```javascript
function calculateTotal(expenses) {
    return expenses.reduce((total, expense) => {
        return total + expense.amount;
    }, 0);
}

module.exports = calculateTotal;
```

Your test:

```javascript
const calculateTotal = require("../src/calculator");

const expenses = [
    { amount: 100 },
    { amount: 200 },
    { amount: 300 }
];

const result = calculateTotal(expenses);

if (result !== 600) {
    process.exit(1);
}

console.log("Test passed");
```

Suppose a developer accidentally changes the calculation logic:

```javascript
function calculateTotal(expenses) {
    return expenses.reduce((total, expense) => {
        return total - expense.amount;
    }, 0);
}

module.exports = calculateTotal;
```

Now the test fails.

You want to identify the commit that introduced this problem.

### Step 1: Create a Test Script

Create:

```text
test-bisect.js
```

Code:

```javascript
const calculateTotal = require("./src/calculator");

const expenses = [
    { amount: 100 },
    { amount: 200 },
    { amount: 300 }
];

const result = calculateTotal(expenses);

if (result !== 600) {
    console.error("Test failed");
    process.exit(1);
}

console.log("Test passed");
process.exit(0);
```

### Step 2: Run Git Bisect

```bash
git bisect start

git bisect bad HEAD

git bisect good HEAD~10
```

### Step 3: Automate the Test

```bash
git bisect run node test-bisect.js
```

Git executes the test at each selected commit.

Eventually, it identifies the first commit where the test fails.

### Important Consideration

The test script must exist and work at every commit being tested.

If the test file was introduced after the known-good commit, older commits may not contain it.

In that case, use an external script or a test command that is available across the entire search range.

---

# 15. Git Bisect Log

During a bisect session, Git remembers the good, bad, and skipped commits.

You can inspect these decisions using:

```bash
git bisect log
```

Example output:

```text
git bisect start
git bisect bad abc1234
git bisect good def5678
git bisect good ghi9012
git bisect bad jkl3456
```

This is useful because it shows the decisions made during the search.

### Why Is It Useful?

- Review your debugging process.
- Understand which commits were classified.
- Reproduce the investigation.
- Share the investigation steps with another developer.

---

# 16. Git Bisect Replay

Git can replay a previous bisect session.

Suppose you saved the output of:

```bash
git bisect log
```

You can use that information later.

### Step 1: Save the Bisect Log

```bash
git bisect log > bisect-log.txt
```

### Step 2: Reset the Current Session

```bash
git bisect reset
```

### Step 3: Replay the Session

```bash
git bisect replay bisect-log.txt
```

Git replays the recorded good, bad, and skipped decisions.

This is useful when you want to reproduce a debugging investigation.

---

# 17. Git Bisect Reset

After completing the investigation, always end the bisect session.

Command:

```bash
git bisect reset
```

This restores the checkout to the branch position from which the bisect session started.

Example:

```bash
git bisect start

git bisect bad HEAD

git bisect good HEAD~10

# Perform investigation.

git bisect reset
```

### Important

Do not confuse:

```bash
git bisect reset
```

with:

```bash
git reset --hard
```

They perform different operations.

| Command | Purpose |
|---|---|
| `git bisect reset` | Ends a bisect session |
| `git reset --hard` | Moves HEAD and resets the index and tracked working directory |

---

# 18. Git Bisect with First-Parent History

Sometimes, your project contains many merge commits.

For example:

```text
A --- B --- C -------- M --- E
       \              /
        D --- F ------
```

You may want to investigate only the mainline development history.

Git provides:

```bash
git bisect start --first-parent
```

This restricts the search to the first-parent history.

### What Is First-Parent History?

A merge commit may have multiple parents.

The first parent generally represents the branch that was checked out when the merge was created.

Using `--first-parent` makes Git follow that mainline ancestry when selecting commits.

### When Is It Useful?

- Investigating regressions introduced through merged feature branches.
- Searching release history.
- Focusing on the main development timeline.

It is important to understand that this can skip commits inside merged branches, so it may not be appropriate for every investigation.

---

# 19. Git Bisect vs Git Log

Both commands help you investigate Git history, but their purposes are different.

| Feature | Git Log | Git Bisect |
|---|---|---|
| Main purpose | Display commit history | Find the commit that introduced a problem |
| Search method | Displays commits and filters | Binary search |
| Testing commits | Manual | Manual or automated |
| Identifies first bad commit | Not automatically | Yes, when classifications are reliable |
| Useful for debugging | Yes | Especially useful |
| Automated testing | No built-in bisect workflow | Supports `git bisect run` |

### Example

Git Log:

```bash
git log --oneline
```

Shows commit history.

Git Bisect:

```bash
git bisect start
```

Starts a search for the problematic commit.

---

# 20. Common Git Bisect Mistakes

| Mistake | Explanation | Solution |
|---|---|---|
| Marking the wrong commit as good | Produces incorrect search results | Verify the known working version |
| Marking the wrong commit as bad | Misidentifies the search boundary | Reproduce the bug first |
| Forgetting `git bisect reset` | Leaves repository in a bisect checkout | Reset after investigation |
| Testing unrelated functionality | Produces misleading classifications | Test the specific regression |
| Using unreliable automated tests | Incorrect exit codes produce incorrect results | Verify test reliability |
| Skipping too many commits | May prevent exact identification | Skip only genuinely untestable commits |
| Ignoring environment differences | Older commits may behave differently due to dependencies or configuration | Reproduce compatible environments |

---

# 21. Important Git Bisect Interview Questions

### Q1. What is Git Bisect?

Git Bisect is a debugging tool that uses binary search to identify the commit that introduced a bug.

### Q2. What algorithm does Git Bisect use?

Binary search.

### Q3. What is the purpose of `git bisect start`?

It starts a bisect session.

### Q4. What does `git bisect good` mean?

It marks a commit as one where the bug is not present.

### Q5. What does `git bisect bad` mean?

It marks a commit as one where the bug is present.

### Q6. What does `git bisect skip` do?

It skips a commit that cannot be reliably tested or classified.

### Q7. What is `git bisect run`?

It automatically executes a test command or script against selected commits.

### Q8. What exit code represents a good commit during `git bisect run`?

Exit code `0`.

### Q9. What exit code represents a skipped commit?

Exit code `125`.

### Q10. What happens when a test script returns exit code `1`?

Git treats the selected commit as bad.

### Q11. What does `git bisect reset` do?

It ends the bisect session and returns to the original checkout position.

### Q12. What is the difference between Git Bisect and Git Log?

Git Log displays history, whereas Git Bisect searches history to identify a problematic commit.

### Q13. Can Git Bisect work with automated tests?

Yes. Use `git bisect run`.

### Q14. Can Git Bisect identify performance regressions?

Yes, provided you have a reliable way to measure and classify performance at each tested commit.

### Q15. What is `--first-parent` used for?

It restricts the search to the first-parent history, which is useful when investigating mainline development history.

---

# 22. Knowledge Check

Try answering these questions before moving to the next phase.

1. What is Git Bisect?
2. Why do developers use Git Bisect?
3. Which algorithm does Git Bisect use?
4. What is binary search?
5. What does `git bisect start` do?
6. What does `git bisect good` mean?
7. What does `git bisect bad` mean?
8. How do you start a bisect session between two commit hashes?
9. How does Git select the next commit during Bisect?
10. What does `git bisect skip` do?
11. What is `git bisect run`?
12. Which exit code indicates a good commit?
13. Which exit code indicates a bad commit?
14. Which exit code skips an untestable commit?
15. What does `git bisect log` display?
16. What does `git bisect replay` do?
17. Why should you execute `git bisect reset`?
18. What is the purpose of `--first-parent`?
19. What is the difference between Git Bisect and Git Log?
20. Can Git Bisect identify a commit responsible for a performance regression?

---

# 23. Final Revision – Phase 55

| Concept | Command |
|---|---|
| Start bisect | `git bisect start` |
| Mark current commit bad | `git bisect bad` |
| Mark current commit good | `git bisect good` |
| Mark specific commit bad | `git bisect bad <hash>` |
| Mark specific commit good | `git bisect good <hash>` |
| Skip current commit | `git bisect skip` |
| Skip specific commit | `git bisect skip <hash>` |
| Automate testing | `git bisect run <command>` |
| View bisect decisions | `git bisect log` |
| Save bisect log | `git bisect log > bisect-log.txt` |
| Replay previous session | `git bisect replay bisect-log.txt` |
| Search first-parent history | `git bisect start --first-parent` |
| End bisect session | `git bisect reset` |

### Five Things You Must Remember

1. Git Bisect uses binary search to identify problematic commits.
2. `git bisect good` marks a working commit.
3. `git bisect bad` marks a commit containing the bug.
4. `git bisect run` automates the testing process.
5. `git bisect reset` ends the investigation and restores your original checkout position.

---

## Next Phase

**Phase 56: Git Worktree – Complete Learning Guide**

In the next phase, we will learn how to work with multiple branches simultaneously without repeatedly switching branches in a single working directory.

Topics include:

- What is Git Worktree?
- Understanding multiple working directories.
- `git worktree add`.
- `git worktree list`.
- `git worktree remove`.
- `git worktree prune`.
- Working on multiple features simultaneously.
- Git Worktree vs Git Clone.
- Practical full-stack development examples.