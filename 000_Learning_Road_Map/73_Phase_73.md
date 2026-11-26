# Phase 73: Advanced Security – Complete Learning Guide

In this phase, we will move beyond basic Git security and learn how to identify, prevent, and manage application security vulnerabilities in professional software projects.

We will use practical examples from your familiar technology stack:

- JavaScript
- TypeScript
- Node.js
- Express.js
- React
- Next.js
- MongoDB
- GitHub
- GitLab
- GitHub Actions
- CI/CD

---

# 1. What Is Application Security?

**Application Security (AppSec)** refers to the practices, technologies, and processes used to protect software applications against security vulnerabilities and attacks.

Every application has potential security weaknesses.

For example, consider an Expense Tracker application:

```text
                 User
                  |
                  v
             Next.js Frontend
                  |
                  v
             Express Backend
                  |
          +-------+-------+
          |       |       |
          v       v       v
       MongoDB  OpenAI  Cloudinary
```

An attacker might attempt to:

- Access another user's expenses.
- Steal authentication tokens.
- Inject malicious JavaScript.
- Manipulate database queries.
- Exploit vulnerable npm packages.
- Access internal server resources.
- Execute unauthorized commands.
- Extract sensitive information.

Application security focuses on preventing these attacks.

## Application Security vs Git Security

| Git Security | Application Security |
|---|---|
| Protects repositories | Protects running applications |
| Protects Git credentials | Protects application credentials |
| Controls repository access | Controls application access |
| Uses branch protection | Uses authentication and authorization |
| Uses signed commits | Uses secure application protocols |
| Scans repositories | Scans source code and running applications |

Both are important in professional software development.

---

# 2. Understanding OWASP

OWASP stands for **Open Worldwide Application Security Project**.

It is a nonprofit organization that provides resources, standards, tools, and educational materials related to application security.

One of its most recognized projects is the OWASP Top 10.

The latest released version is **OWASP Top 10:2025**. [OWASP Foundation](https://owasp.org/projects/top-ten?lang=en\&utm_source=chatgpt.com)

Official resource:

[OWASP Top 10:2025](https://owasp.org/Top10/2025/?utm_source=chatgpt.com)

## 3. OWASP Top 10:2025

The OWASP Top 10 identifies major categories of web application security risks.

| ID | Category | Meaning |
|---|---|---|
| A01 | Broken Access Control | Users access resources they should not access |
| A02 | Security Misconfiguration | Incorrect or insecure application configuration |
| A03 | Software Supply Chain Failures | Risks involving dependencies, build systems, and software delivery |
| A04 | Cryptographic Failures | Improper protection of sensitive information |
| A05 | Injection | Untrusted input changes the meaning of commands or queries |
| A06 | Insecure Design | Security weaknesses introduced during system design |
| A07 | Authentication Failures | Weaknesses in identity verification |
| A08 | Software or Data Integrity Failures | Failure to verify the integrity of code, software, or data |
| A09 | Security Logging & Alerting Failures | Insufficient security logging and alerting |
| A10 | Mishandling of Exceptional Conditions | Incorrect handling of unexpected situations and errors |

These are the official 2025 categories. [OWASP Top 10](https://top10.owasp.org/2025/0x00_2025-Introduction/?utm_source=chatgpt.com)

Let's understand the most important concepts with practical examples.

---

# 4. Broken Access Control

Broken Access Control occurs when users can access resources or perform operations beyond their authorized permissions.

### Example

Suppose your Expense Tracker has two users:

```text
User A: ID = 101
User B: ID = 102
```

User A owns:

```json
{
  "id": 1,
  "userId": 101,
  "amount": 500
}
```

User B owns:

```json
{
  "id": 2,
  "userId": 102,
  "amount": 1000
}
```

Your API endpoint:

```text
GET /api/expenses/2
```

If User A can retrieve User B's expense by changing the ID, you have an access-control vulnerability.

This is an example of **Insecure Direct Object Reference (IDOR)**.

### Vulnerable Express Code

```javascript
app.get("/api/expenses/:id", async (req, res) => {
  const expense = await Expense.findById(req.params.id);

  res.json(expense);
});
```

Problem:

The application retrieves the expense without checking its owner.

### Improved Implementation

Assume authentication middleware has already populated `req.user.id`.

```javascript
app.get("/api/expenses/:id", async (req, res) => {
  try {
    const expense = await Expense.findOne({
      _id: req.params.id,
      userId: req.user.id
    });

    if (!expense) {
      return res.status(404).json({
        message: "Expense not found"
      });
    }

    res.json(expense);

  } catch (error) {
    res.status(500).json({
      message: "Internal server error"
    });
  }
});
```

Now the database query checks both:

- Expense ID.
- Authenticated user's ID.

### Prevention

1. Verify authorization on the server.
2. Never trust user IDs supplied by the frontend.
3. Check ownership of every protected resource.
4. Apply role-based access control where necessary.
5. Test unauthorized access scenarios.
6. Deny access by default.

**Important:** Authentication and authorization are different. A logged-in user is not automatically authorized to access every resource.

---

# 5. Security Misconfiguration

Security misconfiguration occurs when an application, server, database, or infrastructure is configured insecurely.

### Examples

- Debug mode enabled in production.
- Default administrator credentials.
- Unnecessary open ports.
- Exposed database services.
- Overly permissive CORS configuration.
- Detailed stack traces returned to users.
- Public access to private storage.
- Unnecessary server permissions.

### Example: Insecure Express Configuration

```javascript
app.use(cors({
  origin: "*"
}));
```

This allows browser requests from any origin, subject to the browser's CORS rules.

It may be inappropriate for an application that should only accept requests from its own frontend.

### Better Configuration

```javascript
const cors = require("cors");

app.use(cors({
  origin: ["https://app.example.com"],
  methods: ["GET", "POST", "PUT", "DELETE"],
  credentials: true
}));
```

This restricts allowed origins.

Remember that CORS is a browser security mechanism, not an authentication or authorization system.

### Other Important Practices

**Development:**

```env
NODE_ENV=development
```

**Production:**

```env
NODE_ENV=production
```

Do not expose development debugging information to production users.

For Express:

```javascript
app.use(express.json({
  limit: "100kb"
}));
```

A request body size limit can help reduce resource-exhaustion risks.

---

# 6. Understanding Injection Attacks

Injection occurs when untrusted input is interpreted as part of a command, query, or expression.

Examples include:

- SQL Injection.
- NoSQL Injection.
- Command Injection.
- LDAP Injection.
- Expression Language Injection.

Injection is an important OWASP category.

Let's understand the major types.

---

# 7. SQL Injection (SQLi)

SQL Injection occurs when untrusted input changes the structure or meaning of a SQL query.

### Example

Suppose you have a login system.

A vulnerable query might be:

```javascript
const query = `
  SELECT * FROM users
  WHERE email = '${email}'
`;
```

The problem is that user input is directly inserted into SQL.

An attacker may provide specially crafted input that changes the query's meaning.

### Why Is This Dangerous?

An attacker may potentially:

- Bypass authentication.
- Read unauthorized records.
- Modify database records.
- Delete data.
- Access sensitive information.

The exact impact depends on database permissions and application design.

### Prevention: Parameterized Queries

Use parameterized queries instead of constructing SQL using string concatenation.

Example with `mysql2`:

```javascript
const [rows] = await connection.execute(
  "SELECT * FROM users WHERE email = ?",
  [email]
);
```

Here:

- SQL structure is defined separately.
- User input is supplied as a parameter.
- The database treats the input as data rather than SQL syntax.

### Using Sequelize

You can also use ORM methods:

```javascript
const user = await User.findOne({
  where: {
    email: email
  }
});
```

### Important Security Practices

1. Use parameterized queries.
2. Avoid SQL string concatenation.
3. Use ORM query methods correctly.
4. Validate input.
5. Use database accounts with minimum permissions.
6. Avoid exposing database errors to clients.

**Remember:** Input validation is useful, but it does not replace parameterized queries.

---

# 8. NoSQL Injection

NoSQL Injection occurs when untrusted input changes the structure or behavior of a NoSQL database query.

This is particularly relevant to MongoDB applications.

### Vulnerable Example

```javascript
app.post("/login", async (req, res) => {
  const user = await User.findOne({
    email: req.body.email,
    password: req.body.password
  });

  res.json(user);
});
```

The problem is that the application accepts arbitrary JSON values.

A malicious client might send objects instead of ordinary strings, potentially introducing query operators.

### Better Approach

Validate input types:

```javascript
app.post("/login", async (req, res) => {
  const { email, password } = req.body;

  if (
    typeof email !== "string" ||
    typeof password !== "string"
  ) {
    return res.status(400).json({
      message: "Invalid input"
    });
  }

  // Continue with secure authentication logic.
});
```

Also use schema validation libraries such as Zod or Joi.

### Additional Practices

- Never pass arbitrary user-controlled objects directly into database queries.
- Allowlist accepted fields.
- Validate data types.
- Use appropriate MongoDB query operators.
- Hash passwords rather than storing plaintext passwords.
- Use least-privilege database credentials.

---

# 9. Cross-Site Scripting (XSS)

XSS stands for **Cross-Site Scripting**.

It occurs when an application allows attacker-controlled content to execute as JavaScript in another user's browser.

### Example

Suppose a comment system accepts:

```html
<script>
  alert("XSS");
</script>
```

If the application inserts this content into the page as executable HTML, the browser may execute the script.

### Why Is XSS Dangerous?

Depending on the application, XSS may allow attackers to:

- Perform actions as the victim.
- Read information accessible to page scripts.
- Modify page content.
- Capture information entered into the page.
- Abuse authenticated browser sessions.

### Types of XSS

| Type | Meaning |
|---|---|
| Stored XSS | Malicious content is saved and later displayed |
| Reflected XSS | Malicious input is immediately reflected in a response |
| DOM-Based XSS | Client-side JavaScript creates an unsafe DOM update |

### Vulnerable React Example

```jsx
function Comment({ message }) {
  return (
    <div
      dangerouslySetInnerHTML={{
        __html: message
      }}
    />
  );
}
```

This is dangerous when `message` contains untrusted HTML.

### Safer React Example

```jsx
function Comment({ message }) {
  return <div>{message}</div>;
}
```

React escapes text content when rendering it normally.

For HTML that must be accepted, use a well-maintained HTML sanitization library and a carefully designed allowlist.

### XSS Prevention

1. Prefer framework-provided output escaping.
2. Avoid unsafe HTML insertion.
3. Sanitize user-generated HTML when necessary.
4. Validate and encode data for its output context.
5. Use Content Security Policy (CSP).
6. Avoid unsafe DOM APIs.
7. Protect sensitive browser data.

### Content Security Policy Example

An HTTP response header may include:

```http
Content-Security-Policy: default-src 'self'; object-src 'none'; base-uri 'self';
```

This is a restrictive starting point, not a complete production CSP.

A real policy must account for scripts, styles, images, API connections, fonts, and any required third-party resources.

---

# 10. Cross-Site Request Forgery (CSRF)

CSRF stands for **Cross-Site Request Forgery**.

It occurs when an attacker tricks a user's browser into sending an unwanted request to a website where the user is already authenticated.

### Example

Suppose your banking application uses a session cookie.

The user is logged in.

An attacker creates a malicious webpage that attempts to submit a money-transfer request to the banking application.

If the browser automatically includes the authentication cookie and the application does not properly validate the request, the operation might succeed.

### Why Is CSRF Possible?

Browsers automatically attach certain cookies to requests according to their cookie settings.

The attacker may exploit this behavior.

### Prevention

**1. CSRF Tokens**

Generate an unpredictable token and validate it on state-changing requests.

**2. SameSite Cookies**

Configure authentication cookies:

```http
Set-Cookie: sessionId=abc123; HttpOnly; Secure; SameSite=Lax
```

Cookie attributes:

| Attribute | Purpose |
|---|---|
| HttpOnly | Prevents JavaScript from reading the cookie |
| Secure | Sends the cookie over secure HTTPS connections |
| SameSite | Controls cross-site cookie sending behavior |

**3. Validate Origin and Referer Where Appropriate**

Check request origins for sensitive operations.

**4. Avoid State-Changing GET Requests**

GET requests should not perform actions such as deleting records or transferring money.

### Important Distinction

CSRF is especially relevant to applications that use browser-managed authentication cookies.

A typical API that exclusively uses an explicitly supplied bearer token may have a different CSRF exposure profile, but it still needs protection against other attacks.

---

# 11. Server-Side Request Forgery (SSRF)

SSRF stands for **Server-Side Request Forgery**.

It occurs when an attacker manipulates an application into making requests to unintended destinations.

### Example

Suppose your application provides an image-import feature.

The user submits an image URL:

```text
https://example.com/image.jpg
```

Your backend fetches that URL:

```javascript
const response = await fetch(userProvidedUrl);
```

The problem is that the application trusts the supplied URL.

An attacker may attempt to make the backend contact:

- Internal services.
- Private network addresses.
- Cloud metadata endpoints.
- Other restricted resources.

### Why Is SSRF Dangerous?

The server may have access to resources that ordinary external users cannot reach.

An SSRF vulnerability can abuse the server's network privileges.

### Prevention

1. Allowlist trusted destination hosts.
2. Restrict allowed URL schemes to HTTP/HTTPS where required.
3. Block private and loopback IP ranges.
4. Validate DNS resolution.
5. Revalidate destinations after redirects.
6. Restrict outbound network access.
7. Apply timeouts and response-size limits.
8. Avoid fetching arbitrary user-provided URLs.

### Example: Basic Host Allowlisting

```javascript
const allowedHosts = [
  "images.example.com",
  "cdn.example.com"
];

function isAllowedHost(urlString) {
  try {
    const url = new URL(urlString);

    return (
      ["https:"].includes(url.protocol) &&
      allowedHosts.includes(url.hostname)
    );
  } catch {
    return false;
  }
}
```

This is only a basic validation step.

Production SSRF defenses must also account for DNS resolution, IP ranges, redirects, proxies, and network-level restrictions.

---

# 12. Command Injection

Command Injection occurs when untrusted input is incorporated into an operating-system command in an unsafe way.

### Vulnerable Node.js Example

```javascript
const { exec } = require("child_process");

app.get("/convert", (req, res) => {
  const filename = req.query.filename;

  exec(`ffmpeg -i ${filename} output.mp4`);
});
```

Problem:

User input is inserted directly into a shell command.

An attacker may provide shell metacharacters that alter command execution.

### Better Approach: Avoid the Shell

Use `execFile` with a fixed executable and separate arguments.

```javascript
const { execFile } = require("child_process");

execFile(
  "ffmpeg",
  [
    "-i",
    inputFilePath,
    outputFilePath
  ],
  (error, stdout, stderr) => {
    if (error) {
      console.error("Conversion failed");

      return;
    }

    console.log("Conversion completed");
  }
);
```

However, this is not automatically safe if `inputFilePath` can reference arbitrary files.

Also:

- Validate file paths.
- Restrict access to approved directories.
- Avoid user-controlled executable paths.
- Use least-privilege operating-system accounts.
- Apply timeouts and resource limits.

---

# 13. Understanding Insecure Design

Insecure design occurs when an application is designed without adequate security controls.

Unlike an implementation bug, the problem may exist in the original architecture or business logic.

### Example

Suppose an Expense Tracker has this requirement:

```text
Users can export their monthly expenses.
```

A poorly designed system might allow:

```text
GET /api/export?userId=101
```

If users can change the `userId` parameter, they may export other users' data.

The problem is not just a missing line of code.

The application was designed around an unsafe trust assumption.

### Secure Design

Instead:

1. Authenticate the user.
2. Derive the user identity from the authenticated session or token.
3. Authorize access to the requested data.
4. Export only records belonging to that user.
5. Audit sensitive export operations.

### Important Secure Design Principles

- Least privilege.
- Defense in depth.
- Secure defaults.
- Fail securely.
- Separation of duties.
- Explicit trust boundaries.
- Threat modeling.
- Data minimization.

---

# 14. Understanding Authentication Failures

Authentication failures occur when an application does not correctly verify user identities or protect authentication mechanisms.

### Common Problems

- Weak passwords.
- Missing rate limiting.
- Poor session management.
- Predictable tokens.
- Insecure password storage.
- Missing multi-factor authentication.
- Incorrect JWT validation.
- Long-lived tokens without proper controls.

### Insecure Password Storage

Bad:

```javascript
const user = {
  email: "user@example.com",
  password: "mypassword123"
};
```

Passwords should never be stored in plaintext.

### Better Approach: Password Hashing

Use a password-hashing algorithm such as bcrypt or Argon2id.

Example using bcrypt:

```bash
npm install bcrypt
```

Hash a password:

```javascript
const bcrypt = require("bcrypt");

const password = "user-password";

const hashedPassword = await bcrypt.hash(
  password,
  12
);
```

Verify:

```javascript
const isValid = await bcrypt.compare(
  enteredPassword,
  hashedPassword
);
```

A password hash is not encryption.

It is designed to be computationally expensive to reverse through guessing attacks.

### Additional Practices

- Use secure authentication libraries.
- Implement rate limiting.
- Validate JWT signatures and claims.
- Use secure cookie attributes.
- Set appropriate token expiration.
- Implement password reset securely.
- Use MFA for sensitive accounts.

---

# 15. Understanding Software or Data Integrity Failures

This category concerns failures to ensure that software, code, and data remain trustworthy.

### Examples

- Downloading and executing unverified software.
- Accepting unsigned deployment artifacts.
- Trusting unverified webhook requests.
- Allowing unauthorized modification of build workflows.
- Using compromised dependencies.
- Failing to verify software update integrity.

### Example: Webhook Signature Verification

Suppose a payment provider sends a webhook to your application.

You should verify that the request genuinely came from the expected provider.

A common approach is HMAC signature verification.

Conceptual example:

```javascript
const crypto = require("crypto");

function verifySignature(payload, receivedSignature, secret) {
  const expectedSignature = crypto
    .createHmac("sha256", secret)
    .update(payload)
    .digest("hex");

  const received = Buffer.from(receivedSignature, "hex");
  const expected = Buffer.from(expectedSignature, "hex");

  if (received.length !== expected.length) {
    return false;
  }

  return crypto.timingSafeEqual(received, expected);
}
```

In production, follow the provider's exact signing format.

Also verify timestamps or replay-protection mechanisms where supported.

---

# 16. Understanding Security Logging and Alerting Failures

Applications should record security-relevant events.

Without appropriate logs, it can be difficult to identify attacks or investigate incidents.

### Important Events to Log

- Failed login attempts.
- Repeated authentication failures.
- Permission-denied events.
- Password changes.
- Account lockouts.
- Administrative actions.
- Suspicious API activity.
- Unexpected application errors.
- Security configuration changes.

### Example

```javascript
console.warn({
  event: "AUTHENTICATION_FAILURE",
  userId: user?.id,
  timestamp: new Date().toISOString()
});
```

### What Should Not Be Logged?

Never log:

- Passwords.
- Access tokens.
- API keys.
- Database connection strings.
- Private SSH keys.
- Sensitive personal information unless strictly required and protected.

### Logging vs Alerting

| Logging | Alerting |
|---|---|
| Records events | Notifies someone about important events |
| Supports investigations | Supports immediate response |
| Provides historical information | Helps detect active incidents |

For example:

```text
10 failed logins from one account
              |
              v
        Security Alert
              |
              v
       Investigation
```

OWASP 2025 explicitly emphasizes alerting as part of its logging and alerting category. [OWASP Top 10](https://top10.owasp.org/2025/0x00_2025-Introduction/?utm_source=chatgpt.com)

---

# 17. Understanding Mishandling of Exceptional Conditions

This is a new category in OWASP Top 10:2025.

It concerns improper handling of unexpected conditions, errors, and abnormal execution paths.

### Example

Suppose a payment API performs these operations:

1. Deduct money.
2. Save transaction.
3. Send confirmation.

What happens if the database operation fails after money has been deducted?

An improperly designed system may leave the application in an inconsistent state.

### Other Examples

- Returning success when an operation failed.
- Failing open when authorization checks fail.
- Ignoring transaction failures.
- Exposing sensitive stack traces.
- Leaving partially completed operations.
- Incorrectly handling timeouts.

### Bad Error Handling

```javascript
app.post("/payment", async (req, res) => {
  try {
    await processPayment(req.body);

    res.json({
      success: true
    });

  } catch (error) {
    res.json({
      success: true
    });
  }
});
```

Problem:

The API returns success even when the payment operation fails.

### Better Implementation

```javascript
app.post("/payment", async (req, res) => {
  try {
    await processPayment(req.body);

    res.status(200).json({
      success: true
    });

  } catch (error) {
    console.error("Payment processing failed");

    res.status(500).json({
      success: false,
      message: "Payment could not be processed"
    });
  }
});
```

For real financial systems, also use appropriate transaction handling, idempotency, reconciliation, and payment-provider verification.

### Best Practices

- Fail securely.
- Use appropriate HTTP status codes.
- Handle database transaction failures.
- Avoid exposing internal stack traces.
- Implement timeouts.
- Use retry logic carefully.
- Design idempotent operations where necessary.

---

# 18. Understanding Security Testing

Security testing identifies vulnerabilities before they reach production.

There are several important testing approaches.

| Testing Type | Full Form | What It Does |
|---|---|---|
| SAST | Static Application Security Testing | Analyzes source code |
| DAST | Dynamic Application Security Testing | Tests a running application |
| SCA | Software Composition Analysis | Analyzes third-party dependencies |
| IAST | Interactive Application Security Testing | Analyzes application behavior during execution |
| Fuzz Testing | Input-based robustness testing | Sends unexpected or malformed inputs |
| Penetration Testing | Security assessment | Simulates authorized attacks |

Let's understand the three most important techniques.

---

# 19. Static Application Security Testing (SAST)

SAST analyzes application source code without requiring the application to be running.

It can identify patterns associated with vulnerabilities.

### Example

Consider:

```javascript
const query = `SELECT * FROM users WHERE email = '${email}'`;
```

A SAST tool may identify this as a potential SQL Injection vulnerability.

### What Can SAST Detect?

- SQL Injection patterns.
- Hardcoded credentials.
- Unsafe input handling.
- Insecure cryptographic functions.
- Dangerous API usage.
- Some authentication weaknesses.
- Potential XSS vulnerabilities.

### Common SAST Tools

| Tool | Purpose |
|---|---|
| GitHub CodeQL | Semantic code analysis |
| Semgrep | Rule-based static analysis |
| SonarQube | Code quality and security analysis |
| ESLint Security Plugins | JavaScript security-related linting |
| GitLab SAST | Security scanning integrated into GitLab |

### Advantages

- Finds problems early.
- Can run automatically in CI/CD.
- Does not require a deployed application.
- Can identify vulnerable code paths.

### Limitations

- May generate false positives.
- May miss runtime-only problems.
- Cannot prove that an application is secure.
- May require manual investigation.

---

# 20. Dynamic Application Security Testing (DAST)

DAST tests an application while it is running.

Instead of primarily examining source code, it interacts with the application through HTTP requests and responses.

### Example

Suppose your Expense Tracker runs at:

```text
https://staging.example.com
```

A DAST tool can test:

- Login behavior.
- Input validation.
- HTTP security headers.
- Common injection patterns.
- Authentication weaknesses.
- Error handling.
- Exposed endpoints.

### Common DAST Tools

- OWASP ZAP.
- Burp Suite.
- GitLab DAST.

### Example Using OWASP ZAP

OWASP ZAP is an open-source web application security testing tool.

Official website:

[OWASP ZAP](https://www.zaproxy.org/?utm_source=chatgpt.com)

A typical authorized testing workflow:

```text
Deploy Staging Application
          |
          v
Configure ZAP
          |
          v
Discover Application Pages
          |
          v
Perform Security Tests
          |
          v
Generate Report
          |
          v
Review Findings
          |
          v
Fix Vulnerabilities
```

### Advantages

- Tests actual runtime behavior.
- Can discover problems missed by source analysis.
- Examines real HTTP responses.
- Helps identify deployment-related issues.

### Limitations

- Requires a running application.
- May not reach every code path.
- Can generate false positives.
- Requires careful scope configuration.
- Active scanning can modify data or affect availability.

**Important:** Run active security scans only against systems you own or have explicit authorization to test. Use staging environments and test data.

---

# 21. Software Composition Analysis (SCA)

SCA analyzes third-party dependencies used by your application.

Suppose your Node.js project contains:

```json
{
  "dependencies": {
    "express": "^5.1.0",
    "mongoose": "^8.0.0",
    "jsonwebtoken": "^9.0.0"
  }
}
```

These packages may contain known security vulnerabilities.

SCA tools inspect dependencies and compare their versions against vulnerability information.

### What Can SCA Detect?

- Vulnerable npm packages.
- Outdated dependencies.
- Known CVEs.
- Transitive dependency vulnerabilities.
- Risky dependency versions.
- License-related issues, depending on the tool.

### Common SCA Tools

| Tool | Purpose |
|---|---|
| npm audit | Checks npm dependency vulnerabilities |
| Dependabot | Detects vulnerable dependencies and proposes updates |
| Snyk | Dependency and application security analysis |
| GitLab Dependency Scanning | Detects vulnerable dependencies |
| OWASP Dependency-Check | Identifies vulnerable third-party components |

### Run npm Audit

```bash
npm audit
```

Try compatible updates:

```bash
npm audit fix
```

Review available updates:

```bash
npm outdated
```

### Important

A dependency being outdated does not automatically mean it is vulnerable.

Likewise, a dependency with no reported vulnerabilities is not automatically secure.

SCA results require evaluation.

---

# 22. SAST vs DAST vs SCA

This comparison is particularly important for interviews.

| Feature | SAST | DAST | SCA |
|---|---|---|---|
| Full Form | Static Application Security Testing | Dynamic Application Security Testing | Software Composition Analysis |
| Analyzes | Source code | Running application | Dependencies |
| Requires running application | No | Yes | No |
| Detects | Vulnerable code patterns | Runtime vulnerabilities | Known dependency vulnerabilities |
| Example | SQL Injection pattern | Runtime injection behavior | Vulnerable npm package |
| Typical Stage | Development and CI | Staging/testing | Development and CI |

### Simple Memory Trick

- **SAST:** Examines your code.
- **DAST:** Tests your running application.
- **SCA:** Examines your dependencies.

Professional security programs often combine all three.

---

# 23. Understanding GitHub CodeQL

CodeQL is a code analysis engine developed by GitHub.

It analyzes source code to identify security vulnerabilities and coding errors.

CodeQL works by representing code in a queryable database and executing analysis queries against that representation.

Official documentation:

[GitHub CodeQL Documentation](https://codeql.github.com/docs/?utm_source=chatgpt.com### How CodeQL Works```text       Source Code            |            v       CodeQL Analysis            |            v     Code Representation            |            v       Security Queries            |            v      Vulnerability Findings            |            v       GitHub Alerts```### What Can CodeQL Detect?Depending on the language and query suite:- SQL Injection.- XSS vulnerabilities.- Path traversal.- Unsafe deserialization patterns.- Command injection.- Insecure data flow.- Other security weaknesses.### Example: Enable Code ScanningCreate:```text.github/workflows/codeql.yml```Example:```yamlname: CodeQL Security Analysison:  push:    branches:      - main  pull_request:    branches:      - main  schedule:    - cron: "30 2 * * 1"jobs:  analyze:    name: Analyze Code    runs-on: ubuntu-latest    permissions:      security-events: write      contents: read      actions: read    strategy:      fail-fast: false      matrix:        language:          - javascript-typescript    steps:      - name: Checkout Repository        uses: actions/checkout@v4      - name: Initialize CodeQL        uses: github/codeql-action/init@v3        with:          languages: ${{ matrix.language }}      - name: Autobuild        uses: github/codeql-action/autobuild@v3      - name: Perform CodeQL Analysis        uses: github/codeql-action/analyze@v3```This is an illustrative workflow. For production, review GitHub's current CodeQL setup guidance, pin actions to verified commit SHAs where appropriate, and configure languages and build modes according to your project.### Where Do Results Appear?In a supported GitHub repository:```textRepository    |    vSecurity    |    vCode Scanning    |    vSecurity Alerts```Code scanning can also integrate findings into Pull Requests.Availability depends on repository type, organization configuration, and product entitlement. cite)

---

# 24. Understanding GitLab Security Scanning

GitLab provides integrated application security scanning capabilities.

Depending on the GitLab offering and configuration, these can include:

- SAST.
- DAST.
- Dependency Scanning.
- Secret Detection.
- Container Scanning.
- Infrastructure as Code Scanning.
- API Security Testing.

Official documentation:

[GitLab Application Security](https://docs.gitlab.com/user/application_security/?utm_source=chatgpt.com)

### Example GitLab CI Configuration

A simplified example:

```yaml
stages:
  - build
  - test

include:
  - template: Jobs/SAST.gitlab-ci.yml
  - template: Jobs/Dependency-Scanning.v2.gitlab-ci.yml

```

This demonstrates including GitLab's SAST and dependency-scanning templates.

The exact supported template version, tier requirements, and configuration should be checked against your GitLab installation.

### How Does It Work?

```text
        GitLab Repository
                |
                v
          CI/CD Pipeline
                |
        +-------+-------+
        |               |
        v               v
       SAST             SCA
        |               |
        v               v
   Source Code      Dependencies
        |               |
        +-------+-------+
                |
                v
        Security Findings
                |
                v
       Vulnerability Report
```

GitLab also supports runtime-oriented scanning such as DAST. [GitLab Docs](https://docs.gitlab.com/user/application_security/detect/?utm_source=chatgpt.com)

---

# 25. Understanding Security Policies in Repositories

A professional repository should define security expectations.

Common security-related files include:

```text
project/
│
├── .github/
│   ├── workflows/
│   └── CODEOWNERS
│
├── SECURITY.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── LICENSE
└── README.md
```

### 1. SECURITY.md

This file explains how security vulnerabilities should be reported.

Example:

```markdown
# Security Policy

## Reporting a Vulnerability

Please do not report security vulnerabilities
through public GitHub issues.

Use the repository's private vulnerability
reporting mechanism or contact the security team.

## Supported Versions

| Version | Supported |
|---------|-----------|
| 2.x     | Yes       |
| 1.x     | No        |
```

### 2. CODEOWNERS

Defines code ownership and review responsibilities.

### 3. Branch Protection

Defines which changes can be merged into important branches.

### 4. CI Security Checks

Automatically checks source code and dependencies.

### 5. Access Control

Defines who can read, write, review, and administer the repository.

These controls work together to improve security.

---

# 26. Understanding Vulnerability Reporting

When you discover a security vulnerability in an open-source project, do not automatically publish the technical details in a public issue.

Public disclosure before a fix exists may expose users to attacks.

### Recommended Reporting Process

```text
Discover Vulnerability
         |
         v
Review Security Policy
         |
         v
Use Private Reporting Channel
         |
         v
Maintainer Investigates
         |
         v
Develop Fix
         |
         v
Test Security Fix
         |
         v
Coordinate Disclosure
         |
         v
Publish Security Advisory
```

### Important Security Concepts

**Responsible Disclosure**

Report vulnerabilities privately and allow maintainers an opportunity to investigate and address them.

**Security Advisory**

A formal notice describing a security vulnerability and its remediation.

**CVE**

CVE stands for Common Vulnerabilities and Exposures.

It provides identifiers for publicly disclosed vulnerabilities.

Example format:

```text
CVE-2025-12345
```

This is an illustrative identifier format, not a claim about a particular vulnerability.

**CVSS**

Common Vulnerability Scoring System.

It provides a standardized way to assess vulnerability severity.

Typical severity categories:

| Severity | General Meaning |
|---|---|
| None | No meaningful impact |
| Low | Limited impact |
| Medium | Moderate impact |
| High | Serious impact |
| Critical | Extremely serious impact |

CVSS scores should be interpreted in the context of the actual application and environment.

---

# 27. Understanding Secure CI/CD Pipelines

CI/CD pipelines automatically build, test, and deploy applications.

However, pipelines must also be secured.

### Insecure Pipeline Example

```text
Developer Push
      |
      v
GitHub Actions
      |
      v
Build Application
      |
      v
Deploy Production
```

If the pipeline has excessive permissions or exposes secrets, an attacker may compromise production.

### Secure Pipeline Architecture

```text
             Developer
                 |
                 v
          Feature Branch
                 |
                 v
           Pull Request
                 |
        +--------+--------+
        |        |        |
        v        v        v
       SAST     SCA      Tests
        |        |        |
        +--------+--------+
                 |
                 v
            Code Review
                 |
                 v
              Approval
                 |
                 v
            Merge to Main
                 |
                 v
          Production Build
                 |
                 v
         Deployment Approval
                 |
                 v
         Secure Deployment
```

### Important Security Controls

1. Use minimum workflow permissions.
2. Protect production secrets.
3. Restrict deployment environments.
4. Review third-party Actions.
5. Pin dependencies and actions appropriately.
6. Avoid exposing secrets to untrusted pull requests.
7. Run security scans.
8. Require successful CI checks.
9. Audit workflow changes.
10. Protect deployment credentials.

### Example: Restrict GitHub Actions Permissions

```yaml
permissions:
  contents: read
```

This grants read access to repository contents.

If your workflow needs to publish security findings, create the appropriate narrowly scoped permission.

Avoid granting:

```yaml
permissions: write-all
```

unless there is a specific, justified requirement.

---

# 28. Understanding Security in a Node.js Application

Let's combine the concepts.

Suppose your Expense Tracker has these endpoints:

```text
POST   /api/auth/register
POST   /api/auth/login

GET    /api/expenses
POST   /api/expenses
PUT    /api/expenses/:id
DELETE /api/expenses/:id

GET    /api/reports
```

A secure implementation should address several risks.

| Area | Security Requirement |
|---|---|
| Registration | Validate input and hash passwords |
| Login | Secure password verification and rate limiting |
| JWT | Verify signatures, expiration, and required claims |
| Expenses | Enforce user ownership |
| Database | Use safe queries |
| Input | Validate and normalize data |
| Errors | Avoid exposing stack traces |
| CORS | Allow only intended origins |
| API | Apply rate limiting where appropriate |
| Dependencies | Scan vulnerable packages |
| Secrets | Keep credentials server-side |
| Logging | Avoid logging sensitive values |

### Example: Express Security Middleware

Install packages:

```bash
npm install helmet express-rate-limit cors
```

Configure:

```javascript
const express = require("express");

const helmet = require("helmet");

const cors = require("cors");

const rateLimit = require("express-rate-limit");

const app = express();

app.use(helmet());

app.use(cors({
  origin: ["https://app.example.com"]
}));

app.use(express.json({
  limit: "100kb"
}));

const apiLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 100,
  standardHeaders: "draft-8",
  legacyHeaders: false
});

app.use("/api", apiLimiter);
```

### What Does Each Package Do?

| Package | Purpose |
|---|---|
| Helmet | Sets various HTTP security headers |
| CORS | Controls browser cross-origin access |
| Express Rate Limit | Limits repeated requests |

These are useful security controls, but they do not automatically make an application secure.

You still need proper authentication, authorization, validation, and application-specific security logic.

---

# 29. Practical Project: Add Security Scanning to Expense Tracker

Now let's create a practical security workflow.

### Project Structure

```text
expense-tracker/
│
├── frontend/
├── backend/
│
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── codeql.yml
│
├── .gitignore
├── package.json
├── package-lock.json
├── SECURITY.md
└── README.md
```

## Task 1: Dependency Security

Run:

```bash
npm audit
```

Review the output.

Update vulnerable packages where appropriate.

## Task 2: Add Security Headers

Install:

```bash
npm install helmet
```

Configure Helmet in Express.

## Task 3: Add Rate Limiting

Install:

```bash
npm install express-rate-limit
```

Apply stricter rate limits to sensitive endpoints such as login and password reset.

## Task 4: Validate Input

Use a schema validation library.

Example with Zod:

```bash
npm install zod
```

Define:

```javascript
const { z } = require("zod");

const expenseSchema = z.object({
  title: z.string().min(1).max(100),

  amount: z.number().positive(),

  category: z.string().min(1).max(50)
});
```

Validate incoming data:

```javascript
const result = expenseSchema.safeParse(req.body);

if (!result.success) {
  return res.status(400).json({
    message: "Invalid expense data"
  });
}
```

## Task 5: Enable CodeQL

Create:

```text
.github/workflows/codeql.yml
```

Use the CodeQL workflow discussed earlier.

## Task 6: Configure Repository Protection

Protect:

```text
main
```

Require appropriate reviews and CI checks.

## Task 7: Add SECURITY.md

Document how vulnerabilities should be reported.

## Task 8: Review GitHub Security Alerts

Navigate to:

```text
Repository
    |
    v
Security
    |
    v
Code Scanning / Dependabot / Secret Scanning
```

Review available findings and resolve genuine issues.

---

# 30. SAST vs DAST vs SCA vs Penetration Testing

This is a common interview topic.

| Feature | SAST | DAST | SCA | Penetration Testing |
|---|---|---|---|---|
| Focus | Source code | Running application | Third-party components | Overall security |
| Requires source code | Usually | No | Dependency manifests or artifacts | Not necessarily |
| Requires running app | No | Yes | No | Usually |
| Automation | High | High | High | Can be manual and automated |
| Example | CodeQL | OWASP ZAP | npm audit | Authorized security assessment |
| Finds | Unsafe code patterns | Runtime weaknesses | Known dependency vulnerabilities | Exploitable security weaknesses |

### Which Should a Professional Team Use?

Ideally, a mature security program combines multiple testing techniques.

No single scanner can detect every vulnerability.

---

# 31. Common Advanced Security Mistakes

| Mistake | Risk | Prevention |
|---|---|---|
| Trusting frontend validation | Attackers can bypass it | Validate on backend |
| Missing ownership checks | Unauthorized data access | Enforce authorization |
| Unsafe SQL queries | SQL Injection | Parameterized queries |
| Unsafe HTML rendering | XSS | Escape or sanitize output |
| Cookie-based authentication without CSRF controls | CSRF | CSRF tokens and cookie controls |
| Fetching arbitrary URLs | SSRF | Destination allowlisting and network restrictions |
| Shell commands using raw input | Command Injection | Avoid shell interpolation |
| Exposing detailed errors | Information disclosure | Safe error responses |
| Ignoring dependency alerts | Vulnerable packages | SCA and updates |
| Running privileged CI workflows on untrusted code | Pipeline compromise | Restrict permissions and secrets |
| Logging authentication tokens | Credential exposure | Redact sensitive information |
| Assuming SAST proves security | False sense of security | Combine testing methods |

---

# 32. Important Advanced Security Interview Questions

### Q1. What is application security?

Application security involves protecting software applications from vulnerabilities and attacks throughout their development and operation.

### Q2. What is OWASP?

OWASP is an organization that provides application security standards, educational resources, and tools.

### Q3. What is the latest OWASP Top 10 version?

OWASP Top 10:2025.

### Q4. What is Broken Access Control?

It occurs when users can access resources or perform actions outside their authorized permissions.

### Q5. What is SQL Injection?

It occurs when untrusted input changes the meaning or structure of a SQL query.

### Q6. How do you prevent SQL Injection?

Use parameterized queries, safe ORM methods, input validation, and least-privilege database accounts.

### Q7. What is XSS?

Cross-Site Scripting is a vulnerability where attacker-controlled content executes as JavaScript in another user's browser.

### Q8. What is the difference between Stored XSS and Reflected XSS?

Stored XSS persists malicious content and serves it to users later.

Reflected XSS immediately includes malicious input in a response.

### Q9. What is CSRF?

CSRF tricks an authenticated user's browser into sending an unwanted request to a website.

### Q10. What is SSRF?

SSRF occurs when an attacker manipulates a server into making unintended network requests.

### Q11. What is Command Injection?

It occurs when untrusted input alters an operating-system command executed by an application.

### Q12. What is SAST?

Static Application Security Testing analyzes source code to identify potential vulnerabilities.

### Q13. What is DAST?

Dynamic Application Security Testing tests a running application for vulnerabilities.

### Q14. What is SCA?

Software Composition Analysis identifies security and other risks in third-party dependencies.

### Q15. What is CodeQL?

CodeQL is GitHub's semantic code analysis engine used to identify security vulnerabilities and coding errors.

### Q16. What is a false positive?

A false positive is a security finding reported by a tool that is not actually a vulnerability in the specific context.

### Q17. What is a false negative?

A false negative occurs when a real vulnerability is not detected by a security tool.

### Q18. What is CVE?

Common Vulnerabilities and Exposures is a system for identifying publicly disclosed vulnerabilities.

### Q19. What is CVSS?

Common Vulnerability Scoring System is a framework for assessing vulnerability severity.

### Q20. What is the difference between SAST and DAST?

SAST analyzes source code without requiring a running application. DAST tests the behavior of a running application.

### Q21. Why is security scanning integrated into CI/CD?

It helps identify vulnerabilities early and prevents known security problems from being introduced into important branches or releases.

### Q22. What is responsible disclosure?

It is the process of privately reporting a vulnerability to the appropriate maintainers and coordinating remediation before public disclosure.

---

# 33. Knowledge Check

Try answering these questions without looking at the notes.

1. What is application security?
2. What is OWASP?
3. List the ten OWASP Top 10:2025 categories.
4. What is Broken Access Control?
5. What is IDOR?
6. What is Security Misconfiguration?
7. What is SQL Injection?
8. How do parameterized queries prevent SQL Injection?
9. What is NoSQL Injection?
10. What is XSS?
11. Explain Stored XSS, Reflected XSS, and DOM-Based XSS.
12. What is CSRF?
13. What is the purpose of SameSite cookies?
14. What is SSRF?
15. What is Command Injection?
16. Why should user input never be directly inserted into shell commands?
17. What is SAST?
18. What is DAST?
19. What is SCA?
20. What is the difference between SAST, DAST, and SCA?
21. What is CodeQL?
22. What is OWASP ZAP?
23. What is GitLab SAST?
24. What is a CVE?
25. What is CVSS?
26. What is responsible disclosure?
27. Why should security checks run in CI/CD?
28. What is a false positive?
29. What is a false negative?
30. Why should security logs never contain passwords or access tokens?

---

# 34. Final Revision

| Concept | Key Point |
|---|---|
| Application Security | Protecting software against security vulnerabilities |
| OWASP | Application security organization |
| OWASP Top 10:2025 | List of major web application security risks |
| Broken Access Control | Unauthorized access to resources |
| Security Misconfiguration | Insecure application or infrastructure settings |
| SQL Injection | Manipulation of SQL queries |
| NoSQL Injection | Manipulation of NoSQL queries |
| XSS | Attacker-controlled JavaScript execution in browsers |
| CSRF | Unauthorized requests made through an authenticated browser |
| SSRF | Server manipulated into making unintended requests |
| Command Injection | Untrusted input changes operating-system commands |
| Insecure Design | Security weaknesses in system architecture |
| SAST | Static source-code analysis |
| DAST | Runtime application security testing |
| SCA | Dependency security analysis |
| CodeQL | GitHub semantic code analysis engine |
| OWASP ZAP | Web application security testing tool |
| CVE | Vulnerability identifier system |
| CVSS | Vulnerability severity scoring framework |
| Responsible Disclosure | Coordinated private vulnerability reporting |
| Secure CI/CD | Automated security checks in development pipelines |

## What You Learned in Phase 73

You now understand:

- Application security fundamentals.
- OWASP and OWASP Top 10:2025.
- Broken Access Control.
- Security Misconfiguration.
- SQL Injection.
- NoSQL Injection.
- Cross-Site Scripting.
- Cross-Site Request Forgery.
- Server-Side Request Forgery.
- Command Injection.
- Insecure Design.
- Authentication Failures.
- Software and Data Integrity Failures.
- Security Logging and Alerting.
- Mishandling of Exceptional Conditions.
- SAST, DAST, and SCA.
- GitHub CodeQL.
- GitLab Security Scanning.
- Security policies and vulnerability reporting.
- Secure CI/CD pipelines.
- Security practices for Node.js and Express applications.

---

## Next Phase: Phase 74 – Repository Maintenance

In the next phase, we will cover:

1. What is repository maintenance?
2. Why repositories need regular maintenance.
3. Cleaning up merged branches.
4. Deleting stale branches.
5. Removing obsolete remote branches.
6. Managing Git tags.
7. Maintaining repository history.
8. Identifying large files.
9. Git garbage collection.
10. Git maintenance commands.
11. Repository health checks.
12. Managing outdated dependencies.
13. Updating README and documentation.
14. Managing contributors and permissions.
15. Archiving repositories.
16. Repository backup strategies.
17. Maintaining GitHub and GitLab repositories professionally.