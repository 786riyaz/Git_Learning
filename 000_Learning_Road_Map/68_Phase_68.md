# Phase 68: Code Review Best Practices – Complete Learning Guide

## 1. Introduction

In professional software development, writing code is only one part of the development process.

Before code becomes part of the main application, other developers should review it.

This process is called **Code Review**.

Imagine you are developing an Expense Tracker application with a team.

You implement a login API:

```javascript
app.post("/login", async (req, res) => {
  const user = await User.findOne({
    email: req.body.email
  });

  if (user.password === req.body.password) {
    res.json({
      message: "Login successful"
    });
  }
});
```

The code might appear to work, but another developer reviewing it could identify several problems:

- Passwords are being compared directly.
- Passwords might be stored in plain text.
- There is no validation.
- There is no error handling.
- There is no response for invalid credentials.
- There is no protection against unexpected input.

A code review helps identify these problems before they reach production.

In this phase, we will learn how professional development teams review code using Git, GitHub, and GitLab.

---

# PART 1: UNDERSTANDING CODE REVIEW

## 2. What Is Code Review?

**Code Review is the process of examining source code written by another developer to identify bugs, security vulnerabilities, performance problems, maintainability issues, and opportunities for improvement.**

It is usually performed before merging a feature branch into an important branch such as `main`.

### Example

Suppose a developer creates:

```text
feature/user-authentication
```

After implementing authentication, the developer creates a Pull Request:

```text
feature/user-authentication → main
```

Another developer reviews the changes.

The reviewer checks:

- Is the implementation correct?
- Is the code secure?
- Is the code readable?
- Are edge cases handled?
- Are tests included?
- Does the implementation follow project standards?

If everything is satisfactory, the reviewer approves the Pull Request.

### Code Review Workflow

```text
Developer
    |
    v
Write Code
    |
    v
Create Feature Branch
    |
    v
Commit Changes
    |
    v
Push to Remote
    |
    v
Create Pull Request
    |
    v
Code Review
    |
    +----------------------+
    |                      |
    v                      v
Approved              Changes Requested
    |                      |
    v                      v
Merge PR              Developer Updates Code
                           |
                           v
                       New Review
                           |
                           v
                         Merge
```

---

## 3. Why Is Code Review Important?

Code review provides several benefits.

### A. Bug Detection

Reviewers can identify problems before code reaches production.

Example:

```javascript
function calculateTotal(price, quantity) {
  return price + quantity;
}
```

The intended calculation might be:

```javascript
function calculateTotal(price, quantity) {
  return price * quantity;
}
```

A reviewer can catch this logical error.

### B. Security Improvement

Reviewers can identify security vulnerabilities such as:

- Hardcoded credentials.
- SQL injection.
- Cross-Site Scripting (XSS).
- Insecure authentication.
- Missing authorization checks.
- Improper input validation.

### C. Better Code Quality

Code reviews encourage:

- Consistent naming.
- Proper folder structure.
- Reusable functions.
- Better error handling.
- Reduced code duplication.

### D. Knowledge Sharing

Suppose one developer understands MongoDB aggregation very well, while another is more experienced with Express.js.

Code reviews allow developers to learn from one another.

### E. Maintainability

Readable and well-structured code is easier to maintain in the future.

### F. Team Collaboration

Code review creates opportunities for technical discussion and shared ownership of the codebase.

---

# PART 2: TYPES OF CODE REVIEW

## 4. Different Types of Code Review

There are several ways to perform code reviews.

### 4.1 Formal Code Review

A structured review process involving assigned reviewers, documented feedback, and approval requirements.

Common in:

- Enterprise software.
- Financial applications.
- Security-sensitive systems.
- Large engineering teams.

### 4.2 Pull Request Review

The most common approach in GitHub-based development.

A developer creates a Pull Request, and other developers review the proposed changes.

### 4.3 Pair Programming

Two developers work together on the same task.

Usually:

- One developer writes the code.
- Another developer reviews the implementation in real time.

They may switch roles periodically.

### 4.4 Automated Code Review

Automated tools inspect code for predefined problems.

Examples include:

| Tool | Purpose |
|---|---|
| ESLint | JavaScript/TypeScript code quality |
| Prettier | Code formatting |
| SonarQube | Code quality and security analysis |
| CodeQL | Security analysis |
| Semgrep | Static code analysis |
| TypeScript Compiler | Type checking |
| Jest | Automated testing |

**Important:** Automated tools complement human code reviews. They do not replace human judgment.

---

# PART 3: UNDERSTANDING THE PULL REQUEST REVIEW PROCESS

## 5. What Is a Pull Request?

A Pull Request is a request to integrate changes from one branch into another.

Example:

```text
feature/expense-api → main
```

The developer is asking the team to review and merge the changes.

### Step 1: Create a Feature Branch

```bash
git switch main

git pull origin main

git switch -c feature/expense-api
```

### Step 2: Implement the Feature

Suppose you create:

```text
backend/
└── controllers/
    └── expenseController.js
```

### Step 3: Commit Changes

```bash
git add .

git commit -m "feat(expenses): add expense creation API"
```

### Step 4: Push the Branch

```bash
git push -u origin feature/expense-api
```

### Step 5: Create a Pull Request

On GitHub, create:

```text
feature/expense-api → main
```

Include:

- A descriptive title.
- A summary of changes.
- Testing details.
- Related issue references.

### Step 6: Assign Reviewers

Assign one or more team members to review the changes.

### Step 7: Review the Code

Reviewers inspect the changes and leave comments where necessary.

### Step 8: Request Changes or Approve

If problems exist, the reviewer requests changes.

If everything is satisfactory, the reviewer approves the Pull Request.

### Step 9: Merge

After all required approvals and checks are complete, merge the Pull Request.

---

# PART 4: HOW TO REVIEW CODE

## 6. What Should a Reviewer Check?

This is the most important part of code review.

A reviewer should not simply check whether the code looks correct.

They should evaluate multiple aspects of the implementation.

Let's understand them.

### 6.1 Correctness and Business Logic

First, check whether the code performs the intended functionality.

Example:

```javascript
function calculateDiscount(price, discount) {
  return price - discount;
}
```

Is `discount` an absolute amount or a percentage?

If it represents a percentage, the implementation is incorrect.

A better implementation might be:

```javascript
function calculateDiscount(price, discountPercentage) {
  return price - (price * discountPercentage / 100);
}
```

The reviewer should understand the business requirement before judging the implementation.

### 6.2 Code Readability

Check whether the code is easy to understand.

Poor:

```javascript
function x(a, b) {
  return a * b;
}
```

Better:

```javascript
function calculateTotal(price, quantity) {
  return price * quantity;
}
```

Meaningful names improve maintainability.

### 6.3 Code Structure

Check whether responsibilities are separated properly.

For example, an Express application might use:

```text
backend/
│
├── controllers/
├── services/
├── routes/
├── models/
├── middleware/
└── utils/
```

A controller should generally handle HTTP request and response responsibilities.

Business logic can be placed in services when appropriate.

Avoid putting the entire application inside one controller.

### 6.4 Error Handling

Check whether the developer handles expected failures.

Poor:

```javascript
app.get("/users", async (req, res) => {
  const users = await User.find();

  res.json(users);
});
```

If the database operation fails, the application may produce an unhandled error.

Better:

```javascript
app.get("/users", async (req, res, next) => {
  try {
    const users = await User.find();

    res.json(users);
  } catch (error) {
    next(error);
  }
});
```

The application should also have appropriate centralized error-handling middleware.

### 6.5 Security

Check for security problems.

For example:

```javascript
const query = `SELECT * FROM users WHERE email = '${email}'`;
```

This is vulnerable to SQL injection if `email` contains malicious input.

A parameterized query is safer:

```javascript
const [users] = await db.execute(
  "SELECT * FROM users WHERE email = ?",
  [email]
);
```

Other security checks include:

- Password hashing.
- Authentication.
- Authorization.
- Input validation.
- Output encoding.
- Rate limiting.
- Secret management.
- Secure session handling.

### 6.6 Performance

Check whether the implementation introduces unnecessary performance problems.

Example:

```javascript
const users = await User.find();

const activeUsers = users.filter(user => user.active);
```

For a very large dataset, retrieving every user and filtering in application memory may be inefficient.

A database-level query may be better:

```javascript
const activeUsers = await User.find({
  active: true
});
```

The best solution depends on the database, indexing, query plan, and application requirements.

### 6.7 Testing

Check whether appropriate tests are included.

For an expense creation API, tests might cover:

- Valid expense creation.
- Missing amount.
- Invalid amount.
- Unauthenticated requests.
- Unauthorized access.
- Database errors.
- Duplicate submissions, where relevant.

### 6.8 Documentation

Check whether the changes require documentation updates.

For example, adding an API endpoint may require updating:

- API documentation.
- README.
- Environment variable documentation.
- Deployment instructions.

### 6.9 Backward Compatibility

Check whether the changes break existing functionality.

For example, changing:

```json
{
  "userName": "John"
}
```

to:

```json
{
  "fullName": "John"
}
```

could break existing frontend applications or external API consumers.

This should be handled through a deliberate compatibility or versioning strategy.

### 6.10 Dependencies

Check whether new dependencies are necessary and trustworthy.

Questions to consider:

- Is the dependency maintained?
- Is it necessary?
- Does it introduce known vulnerabilities?
- Is its license compatible with the project?
- Is the version appropriate?

---

# PART 5: REVIEWING CODE DIFFS

## 7. How to Inspect Code Changes

During a Pull Request review, you primarily examine the differences between the source and target branches.

Suppose:

```text
main
feature/expense-api
```

You can inspect differences locally.

### Compare Two Branches

```bash
git diff main feature/expense-api
```

### Compare Changed File Names

```bash
git diff --name-only main feature/expense-api
```

### Compare Change Statistics

```bash
git diff --stat main feature/expense-api
```

### Inspect the Commit History

```bash
git log --oneline main..feature/expense-api
```

### Inspect the Full Pull Request Changes

```bash
git diff main...feature/expense-api
```

The three-dot comparison shows changes introduced by the feature branch since its merge base with `main`.

This is often useful when reviewing feature branches.

### What Should You Look for in a Diff?

- Unnecessary files.
- Debugging statements.
- Hardcoded credentials.
- Unexpected deletions.
- Unrelated modifications.
- Incorrect business logic.
- Missing tests.
- Changes to configuration files.
- Accidental formatting changes across large files.

---

# PART 6: WRITING PROFESSIONAL REVIEW COMMENTS

## 8. How to Write Good Code Review Comments

A code review is not only about finding problems.

It is also about communicating feedback effectively.

A reviewer should explain:

1. What is wrong?
2. Why is it a problem?
3. What improvement is recommended?

### Example 1: Poor Comment

```text
This code is bad.
```

This does not explain anything.

### Better Comment

```text
Could we move this database query into the service layer?

Keeping database operations separate from the controller
would make the implementation easier to test and maintain.
```

### Example 2: Security Problem

Poor:

```text
Wrong password handling.
```

Better:

```text
This compares passwords directly.

Please use a password hashing library such as bcrypt
to verify the stored password hash instead.
```

### Example 3: Performance Problem

Better:

```text
This query retrieves all users before filtering active users.

Could we apply the active filter directly in the database query
to avoid loading unnecessary records?
```

### Example 4: Missing Error Handling

```text
Could we handle the database failure here?

Currently, a rejected database operation may result
in an unhandled error.
```

### Example 5: Missing Validation

```text
Could we validate the amount before creating the expense?

The endpoint should reject missing, negative, or invalid amounts
according to the application's business rules.
```

---

## 9. Review Comment Tone

Code reviews should remain professional and constructive.

Prefer:

- "Could we consider..."
- "Would it be possible to..."
- "I suggest..."
- "This may cause..."
- "Could you clarify..."
- "What do you think about..."

Avoid:

- "You don't know how to code."
- "This is terrible."
- "Why did you write it this way?"
- "This makes no sense."

**Remember:** Review the code, not the person who wrote it.

---

# PART 7: REVIEW PRIORITIES

## 10. Classifying Review Comments

Not every issue has the same importance.

Teams often classify review comments by severity.

For example:

| Priority | Meaning | Example |
|---|---|---|
| P0 / Blocker | Critical issue | Exposed production credentials |
| P1 / High | Serious issue | Authentication bypass |
| P2 / Medium | Important improvement | Missing validation |
| P3 / Low | Minor improvement | Naming inconsistency |
| Nit | Optional suggestion | Formatting preference |

These labels are conventions, not a universal GitHub or GitLab standard.

### Example

Suppose a developer creates an API that allows users to access another user's private expenses.

This is a serious authorization vulnerability.

It should be treated as a blocking issue.

On the other hand, a minor variable naming preference may not need to block the Pull Request.

### Important Principle

Do not block a Pull Request over personal style preferences when the project already has established conventions or automated formatting rules.

---

# PART 8: APPROVAL AND CHANGE REQUESTS

## 11. What Are the Different Review Actions?

On GitHub, reviewers commonly have three main review actions.

### A. Comment

The reviewer leaves feedback without explicitly approving or requesting changes.

Use it when:

- Asking a question.
- Suggesting an optional improvement.
- Discussing an implementation decision.

### B. Approve

The reviewer approves the proposed changes.

Use it when:

- The implementation is satisfactory.
- Important concerns are resolved.
- Required checks have passed.

### C. Request Changes

The reviewer requests changes before the Pull Request should be merged.

Use it when:

- A significant bug exists.
- Security is compromised.
- Required functionality is missing.
- Tests are insufficient.
- An important requirement is not met.

### Example Workflow

```text
Developer creates PR
        |
        v
Reviewer examines code
        |
        v
Issues found?
    /       \
  Yes        No
   |          |
   v          v
Request     Approve
Changes       |
   |          |
   v          |
Developer     |
Fixes issues  |
   |          |
   v          |
Updates PR    |
   |          |
   +----------+
        |
        v
   Final Review
        |
        v
      Merge
```

**Important:** An approval does not necessarily mean that GitHub will allow the Pull Request to merge. Required approvals, status checks, permissions, and branch rules must also be satisfied.

---

# PART 9: HANDLING REVIEW FEEDBACK

## 12. What Should a Developer Do After Receiving Review Comments?

Suppose a reviewer identifies a problem in your Pull Request.

You should not immediately reject the feedback.

Instead, follow a structured process.

### Step 1: Understand the Feedback

Read the comment carefully.

Example:

```text
Could you add validation for the expense amount?
```

Understand why validation is necessary.

### Step 2: Discuss If Necessary

If you disagree or need clarification, discuss the requirement professionally.

### Step 3: Make the Changes

Update the code.

Example:

```javascript
function validateExpenseAmount(amount) {
  if (
    typeof amount !== "number" ||
    !Number.isFinite(amount) ||
    amount <= 0
  ) {
    throw new Error("Invalid expense amount");
  }

  return true;
}
```

### Step 4: Run Tests

```bash
npm test
```

Also run relevant linting and build commands.

### Step 5: Commit the Changes

```bash
git add .

git commit -m "fix(expenses): validate expense amount"
```

### Step 6: Push the Changes

```bash
git push origin feature/expense-api
```

The Pull Request updates automatically because it tracks the same branch.

### Step 7: Respond to the Reviewer

Example:

```text
Updated the expense validation logic.

The API now rejects invalid, non-finite, zero, and negative amounts.
```

### Step 8: Resolve Review Conversations

After the issue has been addressed and verified, resolve the relevant review conversation according to team policy.

---

# PART 10: CODE REVIEW CHECKLIST

## 13. Professional Code Review Checklist

A checklist helps reviewers avoid overlooking important areas.

### A. Functionality

- [ ] Does the implementation satisfy the requirement?
- [ ] Is the business logic correct?
- [ ] Are edge cases handled?
- [ ] Does it preserve existing functionality?

### B. Code Quality

- [ ] Are variable and function names meaningful?
- [ ] Is the code readable?
- [ ] Are responsibilities separated properly?
- [ ] Is unnecessary duplication avoided?
- [ ] Are functions reasonably focused?

### C. Error Handling

- [ ] Are errors handled correctly?
- [ ] Are appropriate HTTP status codes returned?
- [ ] Are error messages useful?
- [ ] Are unexpected failures handled safely?

### D. Security

- [ ] Are secrets excluded from the repository?
- [ ] Is authentication implemented correctly?
- [ ] Are authorization checks present?
- [ ] Is input validated?
- [ ] Are database queries safe?
- [ ] Is sensitive information protected?

### E. Performance

- [ ] Are unnecessary database queries avoided?
- [ ] Are expensive operations justified?
- [ ] Are appropriate indexes used?
- [ ] Is unnecessary data retrieval avoided?

### F. Testing

- [ ] Are unit tests included where appropriate?
- [ ] Are integration tests included where appropriate?
- [ ] Are edge cases tested?
- [ ] Do existing tests pass?

### G. Documentation

- [ ] Is documentation updated?
- [ ] Are API changes documented?
- [ ] Are environment variables documented?
- [ ] Are setup instructions still correct?

### H. Deployment

- [ ] Does the build pass?
- [ ] Are required environment variables available?
- [ ] Are database migrations handled safely?
- [ ] Are deployment changes reviewed?

---

# PART 11: AUTOMATED CODE REVIEW

## 14. What Is Automated Code Review?

Automated Code Review uses tools to inspect source code without requiring a human to manually examine every line.

These tools can identify:

- Syntax errors.
- Formatting problems.
- Code quality issues.
- Security vulnerabilities.
- Type errors.
- Test failures.
- Dependency vulnerabilities.

### Common Tools

| Tool | Purpose |
|---|---|
| ESLint | JavaScript/TypeScript linting |
| Prettier | Code formatting |
| SonarQube | Code quality analysis |
| CodeQL | Security analysis |
| Semgrep | Static analysis |
| TypeScript | Static type checking |
| npm audit | Dependency vulnerability checks |
| Jest | Automated tests |

### Example: ESLint

Install ESLint:

```bash
npm install --save-dev eslint
```

Run:

```bash
npx eslint .
```

### Example: Prettier

Install:

```bash
npm install --save-dev prettier
```

Format files:

```bash
npx prettier --write .
```

### Example: npm Audit

```bash
npm audit
```

This checks installed dependencies against known security advisories.

Review the results carefully before applying automated fixes.

### Important

Automated tools can detect many technical issues, but they cannot reliably understand every business requirement.

For example, a tool may not know whether an expense refund should be included in a particular financial report.

Human review is still necessary.

---

# PART 12: CODE REVIEW WITH GITHUB ACTIONS

## 15. Automating Checks During Pull Requests

You can configure GitHub Actions to run tests whenever someone creates or updates a Pull Request.

Example workflow:

Create:

```text
.github/workflows/pull-request.yml
```

Add:

```yaml
name: Pull Request Checks

on:
  pull_request:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install dependencies
        run: npm ci

      - name: Run lint
        run: npm run lint

      - name: Run tests
        run: npm test

      - name: Build application
        run: npm run build
```

### How Does This Work?

Suppose a developer opens:

```text
feature/expense-api → main
```

GitHub Actions automatically runs:

1. Checkout repository.
2. Setup Node.js.
3. Install dependencies.
4. Run lint.
5. Run tests.
6. Build application.

If a required check fails, the Pull Request can be prevented from merging through branch protection rules.

**Important:** This example assumes the repository has the corresponding npm scripts and a root `package-lock.json`. A monorepo may require separate working directories or multiple jobs.

---

# PART 13: CODE REVIEW IN GITHUB AND GITLAB

## 16. GitHub Code Review

GitHub provides Pull Request review functionality.

Common features include:

- Reviewing changed files.
- Adding inline comments.
- Approving Pull Requests.
- Requesting changes.
- Assigning reviewers.
- Viewing review conversations.
- Re-requesting reviews.
- Enforcing branch protection rules.

Typical workflow:

```text
Repository
    |
    v
Pull Requests
    |
    v
Select Pull Request
    |
    v
Files Changed
    |
    v
Review Code
    |
    v
Submit Review
    |
    +-------------------+
    |         |         |
    v         v         v
 Comment   Approve   Request Changes
```

## 17. GitLab Code Review

GitLab provides similar functionality through Merge Requests.

Common features include:

- Reviewing changed files.
- Inline discussions.
- Approvals.
- Merge request pipelines.
- Reviewer assignment.
- Discussion resolution.
- Merge checks.

Typical workflow:

```text
Repository
    |
    v
Merge Requests
    |
    v
Select Merge Request
    |
    v
Review Changes
    |
    v
Add Discussions
    |
    v
Approve or Request Changes
    |
    v
Merge
```

### GitHub vs GitLab Code Review

| Feature | GitHub | GitLab |
|---|---|---|
| Review request | Pull Request | Merge Request |
| Inline comments | Yes | Yes |
| Approval | Yes | Yes |
| Request changes | Yes | Yes |
| Automated checks | GitHub Actions | GitLab CI/CD |
| Branch protection | Repository rules | Protected branches and related rules |
| Review discussions | Yes | Yes |

Both platforms support professional code review workflows.

---

# PART 14: COMMON CODE REVIEW MISTAKES

## 18. Mistakes Reviewers Should Avoid

### Mistake 1: Reviewing Too Many Changes at Once

Large Pull Requests are difficult to understand.

**Better approach:** Keep Pull Requests focused and reasonably small.

### Mistake 2: Focusing Only on Formatting

A reviewer should not spend all their time discussing spaces and indentation.

Automate formatting with Prettier or another formatter.

Focus on:

- Business logic.
- Security.
- Correctness.
- Performance.
- Maintainability.

### Mistake 3: Making Personal Preferences Mandatory

Example:

```text
I personally prefer another variable name.
```

This is not necessarily a reason to block a Pull Request.

Review comments should focus on meaningful improvements and established project conventions.

### Mistake 4: Ignoring Security

A feature may work correctly but still introduce a security vulnerability.

Always consider security implications.

### Mistake 5: Reviewing Without Understanding Requirements

Before reviewing code, understand what the developer is trying to implement.

Otherwise, you may reject a valid implementation.

### Mistake 6: Delaying Reviews

Long review delays block development and increase integration problems.

Teams should establish reasonable review response expectations.

### Mistake 7: Being Disrespectful

Reviewers should provide constructive technical feedback.

The purpose is to improve the code, not criticize the developer.

---

# PART 15: PRACTICAL EXERCISE

## 19. Review an Expense Creation API

Consider the following implementation.

```javascript
app.post("/expenses", async (req, res) => {
  const expense = await Expense.create({
    title: req.body.title,
    amount: req.body.amount,
    userId: req.body.userId
  });

  res.json(expense);
});
```

Imagine you are reviewing this Pull Request.

### Your Task

Identify possible problems.

Think about:

1. Is the request validated?
2. Is the amount checked?
3. Is the user authenticated?
4. Can users create expenses for other users?
5. Is error handling present?
6. Is the HTTP response appropriate?
7. Is the implementation tested?

### Example Improved Implementation

```javascript
app.post("/expenses", authenticateUser, async (req, res, next) => {
  try {
    const { title, amount } = req.body;

    if (
      typeof title !== "string" ||
      title.trim().length === 0
    ) {
      return res.status(400).json({
        message: "A valid expense title is required"
      });
    }

    if (
      typeof amount !== "number" ||
      !Number.isFinite(amount) ||
      amount <= 0
    ) {
      return res.status(400).json({
        message: "A valid positive expense amount is required"
      });
    }

    const expense = await Expense.create({
      title: title.trim(),
      amount,
      userId: req.user.id
    });

    return res.status(201).json({
      message: "Expense created successfully",
      data: expense
    });
  } catch (error) {
    next(error);
  }
});
```

This example assumes authentication middleware populates `req.user` and centralized error handling is configured.

### What Improved?

| Area | Original Code | Improved Code |
|---|---|---|
| Authentication | Not shown | Authentication middleware |
| User identity | Taken from request body | Taken from authenticated user |
| Title validation | Missing | Added |
| Amount validation | Missing | Added |
| Error handling | Missing | Added |
| HTTP status | Default success | `201 Created` |
| Response | Raw document | Structured response |

The improved version is still only an example. Production code should also consider schema validation, authorization requirements, rate limiting, database constraints, and sensitive response fields.

---

# PART 16: INTERVIEW QUESTIONS

## 20. Important Interview Questions and Answers

### Q1. What is Code Review?

Code Review is the process of examining code changes to identify bugs, security issues, performance problems, and maintainability concerns before integration.

### Q2. Why is Code Review important?

It improves code quality, catches defects early, strengthens security, encourages knowledge sharing, and reduces production risks.

### Q3. What is a Pull Request?

A Pull Request is a request to merge changes from one branch into another, usually after review.

### Q4. What is the difference between Pull Request and Merge Request?

They serve essentially the same purpose.

GitHub uses Pull Request, while GitLab uses Merge Request.

### Q5. What should a reviewer check?

A reviewer should examine:

- Correctness.
- Code readability.
- Security.
- Performance.
- Error handling.
- Testing.
- Documentation.
- Backward compatibility.

### Q6. What is an inline review comment?

An inline review comment is feedback attached to a specific line or section of changed code.

### Q7. What does Request Changes mean?

It indicates that the reviewer believes modifications are required before the Pull Request should be merged.

### Q8. What does Approve mean?

It indicates that the reviewer considers the proposed changes satisfactory.

### Q9. What is automated code review?

It uses automated tools to identify issues such as lint errors, security vulnerabilities, formatting problems, and failed tests.

### Q10. What is SonarQube?

SonarQube is a code quality and security analysis platform that helps detect bugs, vulnerabilities, and maintainability issues.

### Q11. What is Static Code Analysis?

Static Code Analysis examines source code without executing the application.

### Q12. What is the purpose of ESLint?

ESLint identifies potential JavaScript and TypeScript code quality problems and enforces configured coding rules.

### Q13. What is the difference between human and automated code review?

Automated review detects predefined technical issues. Human review evaluates business logic, architectural decisions, and context-dependent problems.

### Q14. Why should Pull Requests be small?

Smaller Pull Requests are easier to understand, review, test, and merge.

### Q15. Can a Pull Request be merged without approval?

It depends on repository permissions and branch protection rules. A repository may allow it, but professional teams commonly require approvals for important branches.

---

# PART 17: KNOWLEDGE CHECK

## 21. Test Your Understanding

Try answering these questions without looking at the notes.

1. What is Code Review?
2. Why is Code Review important?
3. What is a Pull Request?
4. What is the difference between a Pull Request and a Merge Request?
5. What should a reviewer check before approving code?
6. Why is input validation important?
7. What is the purpose of inline comments?
8. What does Request Changes mean?
9. What does Approve mean?
10. What is automated code review?
11. What is static code analysis?
12. What is the purpose of ESLint?
13. What is SonarQube?
14. Why should Pull Requests be small?
15. What is the difference between a blocker and a minor review comment?
16. Why should reviewers avoid personal criticism?
17. How does GitHub Actions help with code reviews?
18. Why is backward compatibility important?
19. What is the principle of least privilege?
20. What should a developer do after receiving review feedback?

---

# 22. Final Revision Cheat Sheet

### Code Review Process

```text
Create Feature Branch
        |
        v
Implement Changes
        |
        v
Commit and Push
        |
        v
Create Pull Request
        |
        v
Automated Checks
        |
        v
Human Code Review
        |
        v
Approval or Changes Requested
        |
        v
Merge
```

### What to Review

| Category | Check |
|---|---|
| Functionality | Business logic |
| Code Quality | Readability and structure |
| Security | Authentication and authorization |
| Performance | Queries and resource usage |
| Error Handling | Expected and unexpected failures |
| Testing | Unit and integration tests |
| Documentation | Updated instructions |
| Compatibility | Existing functionality |

### Important Tools

| Tool | Purpose |
|---|---|
| ESLint | Code quality |
| Prettier | Formatting |
| SonarQube | Code analysis |
| CodeQL | Security analysis |
| Semgrep | Static analysis |
| Jest | Testing |
| GitHub Actions | CI automation |
| GitLab CI/CD | CI automation |

---

## Phase 68 Completed: What You Learned

You now understand:

- Code Review fundamentals.
- Why code reviews are important.
- Different types of code reviews.
- Pull Request review workflows.
- How to inspect code diffs.
- What reviewers should check.
- How to write professional review comments.
- Review priorities and severity.
- Approvals and change requests.
- Handling review feedback.
- Code review checklists.
- Automated code review.
- GitHub and GitLab review processes.
- Practical code review of an Express API.

**Next Phase: Phase 69 – Team Collaboration**

We will cover:

- How multiple developers collaborate using Git.
- Managing shared repositories.
- Remote branch synchronization.
- Handling merge conflicts in teams.
- Collaboration through Pull Requests.
- Code ownership.
- CODEOWNERS files.
- Team permissions.
- Coordinating parallel development.
- Professional team collaboration workflows.