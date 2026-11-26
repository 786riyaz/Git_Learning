# Phase 60: Git Configuration Advanced – Complete Learning Guide

## 1. Introduction to Git Configuration

Git provides a configuration system that allows you to customize how Git behaves.

You can configure:

- Your name and email.
- Default branch names.
- Default text editor.
- Merge and pull behavior.
- Push behavior.
- Git aliases.
- Credential management.
- Line-ending behavior.
- Diff and merge tools.
- Repository-specific settings.

For example, whenever you create a commit, Git needs to know who created it.

You can configure your identity using:

```bash
git config --global user.name "Your Name"

git config --global user.email "you@example.com"
```

Git stores these settings in configuration files.

Understanding these configuration files is important when working with multiple projects, different Git accounts, and professional development environments.

---

# 2. Understanding Git Configuration Levels

Git supports multiple configuration levels.

The four important levels are:

1. System
2. Global
3. Local
4. Worktree

Each level has a different scope.

## A. System Configuration

System configuration applies to all users and repositories on a computer.

Example:

```bash
git config --system user.name "Developer"
```

Configuration file locations vary by operating system and Git installation.

On Windows, the system configuration is commonly associated with the Git installation directory.

To inspect its location:

```bash
git config --system --list --show-origin
```

### When Should You Use It?

Use system configuration when you want to apply a setting across all users of a machine.

For example:

- Set a default editor.
- Configure system-wide Git behavior.
- Configure a shared development machine.

You may need administrator privileges to modify system configuration.

## B. Global Configuration

Global configuration applies to all repositories belonging to your operating-system user account.

Command:

```bash
git config --global user.name "Your Name"

git config --global user.email "you@example.com"
```

Git normally stores global configuration in:

```text
~/.gitconfig
```

On Windows, this is generally located in your user profile directory.

Example:

```text
C:\Users\YourUsername\.gitconfig
```

### When Should You Use It?

Use global configuration for settings you want across your personal repositories.

For example:

- Your Git username.
- Your Git email.
- Your preferred editor.
- Common Git aliases.
- Default branch name.

## C. Local Configuration

Local configuration applies only to the current repository.

You must execute the command from inside that repository.

Example:

```bash
git config --local user.name "Work Account"

git config --local user.email "work@example.com"
```

Git stores local configuration in:

```text
.git/config
```

Example:

```text
expense-tracker/
│
├── .git/
│   └── config
│
├── src/
└── package.json
```

### When Should You Use It?

Suppose you have two repositories:

```text
projects/
│
├── personal-project/
│
└── company-project/
```

You want to use different Git identities.

For your personal project:

```bash
cd personal-project

git config user.name "Personal Name"

git config user.email "personal@example.com"
```

For your company project:

```bash
cd company-project

git config user.name "Work Name"

git config user.email "work@example.com"
```

Now commits created in each repository will use the corresponding identity.

**Important:** Local configuration overrides global configuration for the same setting.

## D. Worktree Configuration

Git Worktree allows you to have multiple working directories connected to the same repository.

Worktree-specific configuration allows certain settings to differ between those working directories.

First, enable the extension:

```bash
git config extensions.worktreeConfig true
```

Then configure a setting for the current worktree:

```bash
git config --worktree user.name "Temporary Developer"
```

Worktree configuration is useful when different working directories need different settings.

For example:

```text
project/
│
├── main-worktree/
│
└── bugfix-worktree/
```

You might want a different editor or other supported configuration in one worktree.

**Important:** Worktree configuration must be enabled before using `--worktree`. Also, not every Git setting is suitable for worktree-specific configuration.

---

# 3. Git Configuration Priority

Now let's understand what happens when the same setting is defined at multiple levels.

Suppose you configure:

**System:**

```bash
git config --system user.name "System User"
```

**Global:**

```bash
git config --global user.name "Global User"
```

**Local:**

```bash
git config --local user.name "Local User"
```

Which name will Git use?

The normal priority is:

```text
System
   |
   v
Global
   |
   v
Local
   |
   v
Worktree (when applicable)
```

For the standard scopes, higher-precedence configuration overrides lower-precedence configuration.

The effective value will be:

```text
Local User
```

because local configuration has higher precedence than global and system configuration.

Worktree configuration has higher precedence than local configuration when enabled.

### Configuration Priority Table

| Configuration | Scope | Priority |
|---|---|---|
| System | Entire machine | Lowest |
| Global | Current OS user | Higher |
| Local | Current repository | Higher |
| Worktree | Current working tree | Highest |

There are additional configuration sources and precedence rules, including command-line configuration and environment-based overrides.

For ordinary configuration management, remember the four main scopes above.

### Check Effective Configuration

```bash
git config user.name
```

This returns the effective value.

To see where each configuration value comes from:

```bash
git config --list --show-origin
```

To include configuration scope information:

```bash
git config --list --show-origin --show-scope
```

This is extremely useful when you don't understand why Git is using a particular setting.

---

# 4. Understanding Git Configuration Files

Let's understand the important configuration files.

| File | Purpose |
|---|---|
| `/etc/gitconfig` | Common system configuration location on Unix-like systems |
| `~/.gitconfig` | Global configuration |
| `.git/config` | Local repository configuration |
| Worktree-specific config | Configuration for an individual worktree |

On Windows, system and global configuration locations can differ from these Unix-like paths.

### Example `.gitconfig`

```ini
[user]
    name = Your Name
    email = you@example.com

[init]
    defaultBranch = main

[core]
    editor = code --wait
    autocrlf = true

[alias]
    st = status
    co = checkout
    br = branch
    lg = log --oneline --graph --all

[pull]
    rebase = false
```

This file contains multiple Git configuration sections.

Let's understand them.

---

# 5. Understanding git config Commands

The `git config` command is used to read, write, and remove Git configuration settings.

### A. Set Configuration

```bash
git config --global user.name "Your Name"
```

### B. Read Configuration

```bash
git config --global user.name
```

Output:

```text
Your Name
```

### C. List All Configurations

```bash
git config --list
```

### D. List Global Configuration

```bash
git config --global --list
```

### E. List Local Configuration

```bash
git config --local --list
```

### F. List System Configuration

```bash
git config --system --list
```

### G. Remove Configuration

```bash
git config --global --unset user.name
```

This removes the global `user.name` setting.

### H. Remove All Values of a Setting

Some settings can have multiple values.

For example:

```bash
git config --global --unset-all user.email
```

### I. Replace All Existing Values

```bash
git config --global --replace-all user.email "new@example.com"
```

### J. Edit Configuration File

Edit global configuration:

```bash
git config --global --edit
```

Edit local configuration:

```bash
git config --local --edit
```

These commands open the configuration file in the configured editor.

---

# 6. Git User Identity Configuration

Git stores author and committer information in commits.

The two important settings are:

```bash
git config --global user.name "Your Name"

git config --global user.email "you@example.com"
```

### What Is user.name?

It defines the name associated with your Git commits.

### What Is user.email?

It defines the email address associated with your Git commits.

### Example

Execute:

```bash
git config --global user.name "Riyaz Khan"

git config --global user.email "riyaz@example.com"
```

Now create a commit:

```bash
git add .

git commit -m "feat: add login"
```

You can inspect the commit:

```bash
git log -1 --format=fuller
```

Example output:

```text
commit abc123...
Author:     Riyaz Khan <riyaz@example.com>
AuthorDate: ...
Commit:     Riyaz Khan <riyaz@example.com>
CommitDate: ...
```

### Author vs Committer

These are two different concepts.

**Author:**

The person who originally created the change.

**Committer:**

The person who created the current commit object.

They are often the same person, but they can differ.

For example, if someone applies another developer's patch and commits it, the author and committer can be different.

You can inspect both:

```bash
git show --format=fuller HEAD
```

### Important

Changing your Git configuration does not modify previously created commits.

It only affects future commits.

---

# 7. Git Default Branch Configuration

When you initialize a new repository:

```bash
git init
```

Git needs a default branch name.

You can configure it using:

```bash
git config --global init.defaultBranch main
```

Now newly initialized repositories will normally start with:

```text
main
```

instead of:

```text
master
```

### Example

```bash
git init my-project

cd my-project

git branch
```

The initial branch should be:

```text
main
```

### Important

This setting affects newly initialized repositories.

It does not rename the default branch in existing repositories.

To rename an existing branch:

```bash
git branch -m old-name new-name
```

---

# 8. Git Editor Configuration

Some Git commands open a text editor.

For example:

```bash
git commit
```

Without the `-m` option, Git opens an editor where you can write the commit message.

You can configure your preferred editor.

### A. VS Code

```bash
git config --global core.editor "code --wait"
```

The `--wait` option tells VS Code to keep the command running until you close the file.

This allows Git to wait for you to finish editing the commit message.

### B. Notepad

```bash
git config --global core.editor "notepad"
```

### C. Vim

```bash
git config --global core.editor "vim"
```

### Check Current Editor

```bash
git config --global core.editor
```

### Practical Example

Execute:

```bash
git commit
```

Git opens your configured editor.

Write:

```text
feat: add authentication
```

Save and close the editor.

Git then creates the commit.

---

# 9. Git Aliases

Git aliases allow you to create shortcuts for frequently used Git commands.

Suppose you frequently execute:

```bash
git status
```

You can create an alias:

```bash
git config --global alias.st status
```

Now execute:

```bash
git st
```

Both commands perform the same operation.

### Common Git Aliases

```bash
git config --global alias.st status

git config --global alias.co checkout

git config --global alias.br branch

git config --global alias.cm commit

git config --global alias.last "log -1 HEAD"

git config --global alias.unstage "restore --staged"

git config --global alias.lg "log --oneline --graph --all"
```

### Examples

Instead of:

```bash
git status
```

Use:

```bash
git st
```

Instead of:

```bash
git branch
```

Use:

```bash
git br
```

Instead of:

```bash
git log --oneline --graph --all
```

Use:

```bash
git lg
```

### Function-Based Aliases

Git also supports aliases that execute shell commands.

Example:

```bash
git config --global alias.current "!git branch --show-current"
```

Now:

```bash
git current
```

Displays the current branch.

**Important:** A leading `!` tells Git to execute the alias as a shell command.

### Check Existing Aliases

```bash
git config --global --get-regexp '^alias\.'
```

### Remove an Alias

```bash
git config --global --unset alias.st
```

### Professional Recommendation

Useful aliases can save time, but avoid creating too many unusual shortcuts.

Your team should be able to understand your commands without needing to memorize dozens of custom aliases.

---

# 10. Git Pull Configuration

Let's understand advanced pull behavior.

When you execute:

```bash
git pull
```

Git generally performs two operations:

1. Fetch changes from the remote repository.
2. Integrate those changes into your current branch.

The integration strategy can be configured.

Three important approaches are:

1. Merge.
2. Rebase.
3. Fast-forward only.

## A. Pull Using Merge

Configure:

```bash
git config --global pull.rebase false
```

Now:

```bash
git pull
```

Git fetches remote changes and integrates them using merge behavior.

A merge commit may be created when necessary.

## B. Pull Using Rebase

Configure:

```bash
git config --global pull.rebase true
```

Now:

```bash
git pull
```

Git fetches remote changes and rebases your local commits onto the updated remote branch.

This generally produces a linear history when possible.

## C. Fast-Forward Only

Configure:

```bash
git config --global pull.ff only
```

Git only allows a fast-forward integration.

If a fast-forward is impossible, the pull fails instead of creating a merge commit or rebasing.

### Comparison

| Configuration | Behavior |
|---|---|
| `pull.rebase false` | Uses merge |
| `pull.rebase true` | Uses rebase |
| `pull.ff only` | Allows only fast-forward integration |

### Which One Should You Use?

It depends on your team's workflow.

- Use merge when your team wants to preserve merge-based integration.
- Use rebase when your team prefers linear history and understands its implications.
- Use fast-forward only when you want Git to reject divergent histories rather than automatically integrating them.

**Important:** Pull configuration can interact with other settings. For example, `pull.ff` and `pull.rebase` can influence the final behavior. Avoid configuring contradictory preferences without understanding their precedence.

---

# 11. Git Push Configuration

Git provides several configuration options for controlling push behavior.

### A. Default Push Behavior

```bash
git config --global push.default simple
```

The `simple` mode is a common and safe default.

It generally pushes the current branch to its corresponding upstream branch and checks that the branch names match.

### B. Automatic Upstream Configuration

```bash
git config --global push.autoSetupRemote true
```

This allows Git to automatically configure upstream tracking when pushing a new branch without an existing upstream, where the push mode supports it.

For example:

```bash
git switch -c feature/dashboard

git push
```

Git can automatically set the upstream branch.

### C. Push All Branches

```bash
git push --all origin
```

This pushes all local branches to the remote.

Be careful when using this in professional repositories because you may unintentionally publish branches that were not intended for sharing.

### D. Push Tags

```bash
git push --tags
```

Pushes local tags to the remote.

### Check Push Configuration

```bash
git config --global --get push.default
```

---

# 12. Git Line Ending Configuration

This is particularly important when working across Windows, Linux, and macOS.

Different operating systems historically use different line-ending conventions.

### Windows

Windows commonly uses:

```text
CRLF
```

CRLF means Carriage Return + Line Feed.

### Linux and macOS

Unix-style systems commonly use:

```text
LF
```

LF means Line Feed.

### Why Does This Matter?

Suppose you are working on a team.

One developer uses Windows, and another uses Linux.

A file may appear modified simply because its line endings changed.

This can create unnecessary Git differences.

### Configure on Windows

```bash
git config --global core.autocrlf true
```

This commonly means:

- Convert LF to CRLF when checking out text files.
- Convert CRLF to LF when adding text files to the index.

### Configure on Linux/macOS

```bash
git config --global core.autocrlf input
```

This converts CRLF to LF when adding files, without converting LF to CRLF on checkout.

### Disable Automatic Conversion

```bash
git config --global core.autocrlf false
```

### Comparison

| Setting | Behavior |
|---|---|
| `true` | Normalize CRLF to LF when adding; use CRLF on checkout |
| `input` | Normalize CRLF to LF when adding; preserve LF on checkout |
| `false` | No automatic line-ending conversion by this setting |

### Professional Recommendation

For team projects, use a `.gitattributes` file to define consistent line-ending behavior.

Example:

```text
* text=auto
```

You can explicitly configure common files:

```text
*.js text eol=lf
*.ts text eol=lf
*.json text eol=lf
*.css text eol=lf
*.html text eol=lf
*.md text eol=lf
```

This helps maintain consistent line endings across different operating systems.

**Important:** Changing line-ending configuration in an existing repository can cause files to appear modified. Review the resulting diff carefully.

---

# 13. Git Credential Management

When you communicate with a remote repository, Git may need authentication.

For example:

```bash
git push origin main
```

Git needs permission to push changes.

You can use different authentication mechanisms:

- HTTPS with a supported credential.
- SSH keys.
- Credential helpers.

### What Is a Credential Helper?

A credential helper is a program that helps Git retrieve or store authentication credentials.

For example:

```bash
git config --global credential.helper manager
```

This configures Git Credential Manager when it is installed and available.

On Git for Windows, Git Credential Manager is commonly included.

### Check Current Credential Helper

```bash
git config --global credential.helper
```

### Remove Credential Helper Configuration

```bash
git config --global --unset credential.helper
```

Only do this if you understand the effect on your authentication setup.

### Important Security Note

Avoid storing access tokens directly inside Git remote URLs or configuration files.

Use a credential manager or SSH authentication instead.

---

# 14. Git Diff Configuration

Git allows you to customize how differences are displayed.

For example:

```bash
git diff
```

Displays differences between your working tree and the index.

### A. Configure External Diff Tool

You can configure a diff tool.

For example, VS Code:

```bash
git config --global diff.tool vscode
```

Configure its command:

```bash
git config --global difftool.vscode.cmd "code --wait --diff \"$LOCAL\" \"$REMOTE\""
```

Now execute:

```bash
git difftool
```

Git can open the differences in VS Code.

### B. Configure Diff Algorithm

Git supports different diff algorithms.

Example:

```bash
git config --global diff.algorithm histogram
```

Common algorithms include:

| Algorithm | Description |
|---|---|
| `myers` | Default general-purpose algorithm |
| `minimal` | Attempts to produce the smallest possible diff |
| `patience` | Can produce more readable results for certain changes |
| `histogram` | An improved patience-style algorithm for some diff situations |

Example:

```bash
git diff
```

The configured algorithm is used where applicable.

---

# 15. Git Merge Tool Configuration

When merge conflicts occur, Git can use an external merge tool.

Example:

```bash
git config --global merge.tool vscode
```

Configure the command:

```bash
git config --global mergetool.vscode.cmd "code --wait \"$MERGED\""
```

Then:

```bash
git mergetool
```

Git launches the configured tool for resolving conflicts.

### Important

Different merge tools have different configuration requirements.

The command above is a basic illustration. For a complete VS Code conflict-resolution experience, using VS Code's built-in Git integration is often more convenient.

You can also inspect available tools:

```bash
git mergetool --tool-help
```

---

# 16. Conditional Git Configuration

This is an advanced and very useful feature.

Suppose you have:

- Personal Git repositories.
- Company Git repositories.

You want Git to automatically use different identities based on repository location.

Instead of manually configuring every repository, you can use conditional configuration.

Git supports:

```ini
[includeIf]
```

### Example Folder Structure

```text
C:/Projects/
│
├── Personal/
│   ├── portfolio/
│   └── expense-tracker/
│
└── Work/
    ├── company-dashboard/
    └── employee-management/
```

You want:

Personal identity:

```text
Name: Personal Developer
Email: personal@example.com
```

Work identity:

```text
Name: Work Developer
Email: work@example.com
```

### Step 1: Create Personal Configuration

Create:

```text
~/.gitconfig-personal
```

Add:

```ini
[user]
    name = Personal Developer
    email = personal@example.com
```

### Step 2: Create Work Configuration

Create:

```text
~/.gitconfig-work
```

Add:

```ini
[user]
    name = Work Developer
    email = work@example.com
```

### Step 3: Edit Main Global Configuration

Open:

```bash
git config --global --edit
```

Add:

```ini
[includeIf "gitdir/i:C:/Projects/Personal/"]
    path = ~/.gitconfig-personal

[includeIf "gitdir/i:C:/Projects/Work/"]
    path = ~/.gitconfig-work
```

### How Does It Work?

When Git operates inside:

```text
C:/Projects/Personal/expense-tracker/
```

Git loads the personal configuration.

When Git operates inside:

```text
C:/Projects/Work/company-dashboard/
```

Git loads the work configuration.

The `i` in `gitdir/i:` makes the path matching case-insensitive.

### Important

Ensure your paths match your actual directory structure.

Also, conditional configuration is evaluated based on the Git directory location, so linked worktrees and repositories with unusual Git directory layouts may require additional consideration.

---

# 17. Git Environment Variables

Git supports environment variables that can temporarily influence its behavior.

Environment variables are useful for:

- Automation.
- Scripts.
- CI/CD pipelines.
- Temporary configuration.
- Debugging.

Some important Git environment variables include:

| Variable | Purpose |
|---|---|
| `GIT_DIR` | Specifies the Git repository directory |
| `GIT_WORK_TREE` | Specifies the working tree directory |
| `GIT_INDEX_FILE` | Specifies an alternative index file |
| `GIT_EDITOR` | Overrides the configured Git editor |
| `GIT_AUTHOR_NAME` | Overrides author name |
| `GIT_AUTHOR_EMAIL` | Overrides author email |
| `GIT_COMMITTER_NAME` | Overrides committer name |
| `GIT_COMMITTER_EMAIL` | Overrides committer email |
| `GIT_TRACE` | Enables Git tracing output |

### Example: Temporary Editor

In Git Bash:

```bash
GIT_EDITOR="notepad" git commit
```

This uses Notepad for that command without permanently changing your global editor setting.

### Example: Temporary Author Name

```bash
GIT_AUTHOR_NAME="Temporary User" git commit -m "test: check identity"
```

### Important

Environment variables can override configuration values for particular operations.

This is why the effective configuration may sometimes differ from what you see in `.gitconfig`.

---

# 18. Advanced Configuration Inspection

Git provides useful commands for investigating configuration.

### A. Show All Configuration

```bash
git config --list
```

### B. Show Configuration Origins

```bash
git config --list --show-origin
```

This tells you which file contains each setting.

### C. Show Configuration Scope

```bash
git config --list --show-origin --show-scope
```

Example output:

```text
global  file:C:/Users/User/.gitconfig  user.name=Personal Developer

local   file:.git/config               user.email=work@example.com

local   file:.git/config               core.repositoryformatversion=0
```

### D. Find a Specific Setting

```bash
git config --get user.name
```

### E. Find Multiple Values

```bash
git config --get-all user.email
```

### F. Check Whether a Setting Exists

```bash
git config --get-regexp '^user\.'
```

### G. Find Configuration File Locations

```bash
git config --global --show-origin --list
```

These commands are extremely useful when debugging Git configuration problems.

---

# 19. Practical Project – Configure Git Professionally

Now let's configure Git for a professional development environment.

Assume you work on Node.js, React, and Next.js projects.

We will configure:

1. User identity.
2. Default branch.
3. Editor.
4. Git aliases.
5. Line endings.
6. Pull behavior.
7. Push behavior.
8. Credential helper.

### Step 1: Configure Identity

```bash
git config --global user.name "Your Name"

git config --global user.email "you@example.com"
```

### Step 2: Configure Default Branch

```bash
git config --global init.defaultBranch main
```

### Step 3: Configure VS Code

```bash
git config --global core.editor "code --wait"
```

### Step 4: Configure Line Endings

For a typical Windows development environment:

```bash
git config --global core.autocrlf true
```

For cross-platform repositories, also use `.gitattributes` to define repository-level rules.

### Step 5: Configure Pull Behavior

For a merge-based workflow:

```bash
git config --global pull.rebase false
```

If your team prefers rebasing instead, use:

```bash
git config --global pull.rebase true
```

Choose one according to your workflow.

### Step 6: Configure Push Behavior

```bash
git config --global push.default simple

git config --global push.autoSetupRemote true
```

### Step 7: Configure Credential Manager

If Git Credential Manager is installed:

```bash
git config --global credential.helper manager
```

### Step 8: Create Aliases

```bash
git config --global alias.st status

git config --global alias.br branch

git config --global alias.co checkout

git config --global alias.lg "log --oneline --graph --all"
```

### Step 9: Inspect Everything

```bash
git config --global --list
```

You now have a useful professional Git configuration.

---

# 20. Common Git Configuration Mistakes

| Mistake | Explanation | Solution |
|---|---|---|
| Wrong commit author | Incorrect name or email | Check `user.name` and `user.email` |
| Global setting not applied | Local configuration overrides it | Inspect local configuration |
| Unexpected editor opens | Incorrect `core.editor` configuration | Configure the preferred editor |
| Wrong initial branch | Default branch not configured | Set `init.defaultBranch` |
| Pull creates unexpected merge commit | Pull strategy not understood | Configure pull behavior |
| Too many file changes | Line-ending mismatch | Configure `.gitattributes` and line endings |
| Credentials repeatedly requested | Credential helper not configured | Configure Git Credential Manager |
| Alias does not work | Incorrect alias syntax | Inspect the alias configuration |
| Wrong identity in work repository | Global identity is being used | Configure local or conditional identity |

---

# 21. Important Git Configuration Interview Questions

### Q1. What is Git configuration?

Git configuration controls Git's behavior, including user identity, editor, branch defaults, aliases, and merge behavior.

### Q2. What are the four main Git configuration levels?

- System
- Global
- Local
- Worktree

### Q3. What is the difference between global and local configuration?

Global configuration applies to repositories belonging to the current operating-system user. Local configuration applies only to one repository.

### Q4. Which configuration has higher priority: global or local?

Local configuration has higher precedence than global configuration.

### Q5. Where is global Git configuration stored?

Commonly in:

```text
~/.gitconfig
```

### Q6. Where is local Git configuration stored?

Inside:

```text
.git/config
```

### Q7. How do you display all Git configuration?

```bash
git config --list
```

### Q8. How do you identify the source of a configuration setting?

```bash
git config --list --show-origin
```

### Q9. What are Git aliases?

Aliases are shortcuts for frequently used Git commands.

### Q10. How do you create a Git alias?

```bash
git config --global alias.st status
```

### Q11. What does `init.defaultBranch` do?

It defines the default initial branch name for newly initialized repositories.

### Q12. What is `core.editor`?

It specifies the editor Git should use for operations requiring text editing.

### Q13. What is `core.autocrlf`?

It controls automatic line-ending conversion when adding and checking out text files.

### Q14. What is `pull.rebase`?

It controls whether `git pull` integrates fetched changes through rebase rather than merge, subject to other pull settings.

### Q15. What is `push.default`?

It controls which references Git pushes by default when no explicit refspec is provided.

### Q16. What is conditional Git configuration?

It allows Git to load additional configuration files based on conditions, such as repository directory paths.

### Q17. What is Git Credential Manager?

It is a credential helper that helps Git securely manage authentication credentials.

### Q18. Does changing Git configuration modify previous commits?

No. It generally affects future operations and commits.

### Q19. What is the purpose of `GIT_EDITOR`?

It temporarily overrides the editor used by Git.

### Q20. How can you remove a global configuration setting?

```bash
git config --global --unset setting.name
```

---

# 22. Knowledge Check

Try answering these questions before moving to the next phase.

1. What is Git configuration?
2. What are the four main configuration levels?
3. What is the difference between system and global configuration?
4. What is the difference between global and local configuration?
5. Where is global configuration normally stored?
6. Where is local configuration stored?
7. Which configuration has higher precedence: global or local?
8. How do you inspect all Git configuration?
9. How do you find the source of a configuration setting?
10. What is `user.name`?
11. What is `user.email`?
12. What is the difference between author and committer?
13. What does `init.defaultBranch` do?
14. What is `core.editor`?
15. Why do we use `code --wait`?
16. What are Git aliases?
17. How do you create a `git st` alias?
18. What does `pull.rebase` control?
19. What is the difference between merge and rebase during pull?
20. What does `push.default simple` do?
21. What is `core.autocrlf`?
22. What is `.gitattributes`?
23. What is Git Credential Manager?
24. What is conditional Git configuration?
25. What are Git environment variables?

---

# 23. Final Revision – Phase 60

| Concept | Command / Configuration |
|---|---|
| Configure global username | `git config --global user.name "Name"` |
| Configure global email | `git config --global user.email "email"` |
| Configure local username | `git config --local user.name "Name"` |
| Set default branch | `git config --global init.defaultBranch main` |
| Configure editor | `git config --global core.editor "code --wait"` |
| Create alias | `git config --global alias.st status` |
| List all configurations | `git config --list` |
| Show configuration origins | `git config --list --show-origin` |
| Show configuration scopes | `git config --list --show-scope` |
| Edit global configuration | `git config --global --edit` |
| Remove configuration | `git config --global --unset user.name` |
| Configure pull merge | `git config --global pull.rebase false` |
| Configure pull rebase | `git config --global pull.rebase true` |
| Configure fast-forward only | `git config --global pull.ff only` |
| Configure push behavior | `git config --global push.default simple` |
| Configure line endings | `git config --global core.autocrlf true` |
| Configure credential helper | `git config --global credential.helper manager` |
| Configure conditional settings | `[includeIf]` |
| Configure worktree settings | `git config --worktree` |

## Five Things You Must Remember

1. Git configuration controls how Git behaves.
2. Global configuration applies across your repositories, while local configuration applies to one repository.
3. Local configuration overrides global configuration for the same setting.
4. Git aliases help simplify frequently used commands.
5. Conditional configuration is particularly useful when managing personal and company repositories with different identities.

---

## Next Phase

**Phase 61: Git Ignore – Complete Learning Guide**

In the next phase, we will explore:

- What is `.gitignore`?
- Why do we need `.gitignore`?
- How Git tracks files.
- Ignore patterns and wildcards.
- Ignoring files and directories.
- Negation patterns.
- Global Git Ignore.
- `.git/info/exclude`.
- Ignoring already tracked files.
- Removing files from Git tracking without deleting them.
- Debugging ignore rules.
- Node.js and Next.js `.gitignore` examples.
- Common `.gitignore` mistakes.
- Practical exercises and interview questions.