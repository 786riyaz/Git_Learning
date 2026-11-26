# Phase 3: Git Installation and Configuration

(Beginner Level) (Git Roadmap – Phase 3)

In Phase 1, we learned Version Control fundamentals.

In Phase 2, we learned what Git is, its architecture, features, and internal working.

Now we will install Git on Windows and configure it properly so that we can start working with Git commands.

# 1\. Installing Git on Windows

Git is available for Windows, Linux, and macOS.

Since we are working with Windows, let's understand the Windows installation process.

### Step 1: Download Git

Visit the official Git website\:

[Download Git for Windows](https://git-scm.com/downloads/win)



Download the appropriate installer for your Windows system.

For most modern Windows laptops, the 64-bit installer is appropriate.

### Step 2: Run the Installer

Open the downloaded `.exe` file.

You will see several installation screens.



Important installation options\:

| Option | Recommendation |
|--------|--------|
| Components | Keep default selections |
| Default editor | Visual Studio Code (if installed) |
| Initial branch name | main |
| PATH environment | Git from command line and third-party software |
| SSH executable | Use bundled OpenSSH |
| HTTPS transport | Use OpenSSL library |
| Line endings | Checkout Windows-style, commit Unix-style |
| Terminal emulator | MinTTY or Windows default console |
| Default behavior of `git pull` | Default (fast-forward or merge) |

You can generally keep the recommended defaults.

Click Install and finish the installation.

---

# 2\. What is Git Bash?


**Git Bash is a command-line application for Windows that provides a Bash-like shell environment along with Git commands.**

It allows you to execute Git commands and many common Unix-style commands on Windows.

For example\:

```
git --version
git init
git status
git add .
git commit
```



Git Bash also supports commands such as\:

```
pwd
ls
cd
mkdir
touch
cat
clear
```



### Important Features

- Execute Git commands.
- Work with repositories.
- Execute Bash commands.
- Navigate directories.
- Run shell scripts.
- Work with SSH commands.

### What does MINGW64 mean?

You may see something like this in Git Bash\:

```
user@DESKTOP MINGW64 ~/my-project (main)
$
```



Let's understand it\:

| Part | Meaning |
|--------|--------|
| user | Current Windows user |
| DESKTOP | Computer hostname |
| MINGW64 | MinGW 64-bit environment |
| \~/my-project | Current directory |
| main | Current Git branch |
| `$` | Shell prompt |

---

# 3\. What is Git GUI?


Git GUI is a graphical interface for performing Git operations.

Instead of typing commands, you can use buttons, menus, and visual controls.

For example, you can\:

- Create repositories.
- Stage changes.
- Commit changes.
- View history.
- Compare changes.
- Manage branches.

### Git CLI vs Git GUI

| Feature | Git CLI | Git GUI |
|--------|--------|--------|
| Interface | Command line | Graphical interface |
| Usage | Commands | Buttons and menus |
| Automation | Excellent | More limited |
| Advanced operations | Full flexibility | Depends on application |
| Learning Git internals | Helpful | Less direct |

**My recommendation\:** Learn Git CLI first.

Professional developers commonly use command-line Git even when they also use graphical tools.

---

# 4\. What is Git CLI?

CLI stands for **Command Line Interface**\.

Git CLI allows you to interact with Git through commands.

Example\:

```
git init
```



This initializes a new Git repository in the current directory.

Another example\:

```
git status
```



This displays the current state of your repository.

### Where can you use Git CLI?

You can use Git commands in\:

- Git Bash.
- Windows Command Prompt.
- Windows PowerShell.
- Visual Studio Code Terminal.
- Windows Terminal.

As long as Git is correctly installed and available in PATH, you can execute Git commands.

### CLI vs GUI vs Git Bash

These are not exactly the same categories\:

- CLI is a way of interacting with software through commands.
- Git Bash is a terminal and shell environment.
- Git GUI is a graphical application.

Git Bash provides Git CLI access, but Git CLI can also be used through PowerShell and other terminals.

---

# 5\. Checking Git Version

After installation, we should verify that Git is working correctly.

Open Git Bash or PowerShell.

Execute\:

```
git --version
```



Example output\:

```
git version 2.x.x
```



The exact version depends on the installed release.

This confirms that Git is installed and accessible.

### Understanding the command

```
git --version
```



| Part | Meaning |
|--------|--------|
| git | Executes Git |
| \--version | Displays installed Git version |

**Important\:** If you get an error such as `'git' is not recognized`, Git may not be installed correctly or its installation directory may not be configured in PATH.

---

# 6\. What is Git Configuration?

Git configuration means setting preferences and identity information that Git uses while performing operations.

For example, before creating commits, you should configure\:

- Username.
- Email address.
- Default branch name.
- Preferred editor.
- Other Git preferences.

Git uses configuration settings to determine how certain operations behave.

### Why do we need Git configuration?

Suppose you create a commit.

Git stores information about the person who authored the changes.

For example\:

```
Author: Riyaz Khan <riyaz@example.com>
Date:   Thu Nov 26 2026

Add login functionality
```



The author name and email come from Git's configured identity, unless overridden for a particular commit.

---

# 7\. Understanding `git config`

`git config` is the Git command used to read and modify Git configuration settings.

Basic syntax\:

```
git config [options] <key> <value>
```



Example\:

```
git config --global user.name "Riyaz Khan"
```



This sets your global Git username.

Another example\:

```
git config --global user.email "riyaz@example.com"
```



This sets your global Git email.

Use your own preferred name and email when configuring your computer.

---

# 8\. Configuring Git Username

Execute\:

```
git config --global user.name "Your Name"
```



Example\:

```
git config --global user.name "Riyaz Khan"
```



This configures the username Git will use for commits in repositories that do not have a more specific local configuration.

### Verify Username

```
git config --global user.name
```



Output\:

```
Riyaz Khan
```



---

# 9\. Configuring Git Email

Execute\:

```
git config --global user.email "your-email@example.com"
```



Example\:

```
git config --global user.email "riyaz@example.com"
```



### Verify Email

```
git config --global user.email
```



Output\:

```
riyaz@example.com
```



### Important: Git Email vs GitHub Account

Your Git commit email and GitHub account email are related but not automatically the same thing.

If you want GitHub to associate your commits with your GitHub profile, use an email address verified on GitHub or the GitHub-provided private noreply email.

You can find your GitHub email settings here\:

[GitHub Email Settings](https://github.com/settings/emails)

**Remember\:** Git username and email identify the author metadata of commits. They are not authentication credentials.

---

# 10\. Understanding Git Configuration Levels

This is a very important topic.

Git supports three main configuration levels\:

1. System.
2. Global.
3. Local.

Each level controls where a configuration applies.

**System Configuration**

(Entire computer)

Applies to all users and repositories on the system.

**Global Configuration**

(Current user)

Applies to all repositories belonging to the current user.

**Local Configuration**

(Current repository)

Applies only to the specific Git repository.

## 10.1 System Configuration

System configuration applies to all users and repositories on a computer.

Command\:

```
git config --system user.name "Admin"
```



This typically requires administrator privileges.

Configuration file\:

```
C:/Program Files/Git/etc/gitconfig
```



The exact location can vary depending on installation.

## 10.2 Global Configuration

Global configuration applies to all Git repositories belonging to the current user.

Command\:

```
git config --global user.name "Riyaz Khan"
```



Typical configuration file\:

```
C:/Users/YourUsername/.gitconfig
```



This is the configuration level most individual developers use.

## 10.3 Local Configuration

Local configuration applies only to the current Git repository.

First, navigate to a Git repository.

Then execute\:

```
git config --local user.name "Work Account"
```



Typical configuration file\:

```
my-project/
└── .git/
    └── config
```



For example, you might use your personal identity globally and your company identity for a particular repository.

---

# 11\. Configuration Priority

What happens if the same configuration setting has different values at different levels?

Git follows this precedence\:

(Highest Priority)

1. Local
2. Global
3. System

Example\:

| Configuration | Username |
|--------|--------|
| System | Admin |
| Global | Riyaz Khan |
| Local | Work Account |

When working inside that repository, Git uses\:

```
Work Account
```



Because local configuration overrides global and system configuration.

Outside that repository, the global username applies unless another configuration overrides it.

**Important\:** Git also supports additional configuration sources, such as command-line `-c` settings and worktree-specific configuration. We will cover advanced configuration later.

---

# 12\. Viewing Git Configuration

There are several ways to inspect Git configuration.

### View all configurations

```
git config --list
```



This displays the effective configuration values.

### View global configurations

```
git config --global --list
```



### View system configurations

```
git config --system --list
```



### View local configurations

```
git config --local --list
```



### Find where a configuration comes from

```
git config --show-origin --list
```



This is particularly useful when troubleshooting conflicting settings.

---

# 13\. Git Configuration Files

Git stores configuration settings in files.

The three primary configuration files are\:

| Level | Configuration File |
|--------|--------|
| System | Installation-level `gitconfig` |
| Global | `~/.gitconfig` |
| Local | `.git/config` |

### Example: Global `.gitconfig`

A configuration file might look like this\:

```
[user]
    name = Riyaz Khan
    email = riyaz@example.com

[init]
    defaultBranch = main

[core]
    editor = code --wait
```



This is an example of Git configuration file syntax.

### Understanding the structure

```
[user]
```



This section contains user identity settings.

```
name = Riyaz Khan
```



This specifies the configured username.

```
email = riyaz@example.com
```



This specifies the configured email.

```
[init]
defaultBranch = main
```



This configures the default branch name for newly initialized repositories.

---

# 14\. Setting the Default Branch Name

Historically, Git commonly used `master` as the initial branch name.

Modern Git installations commonly use `main`\.

You can configure Git to use `main` by default.

Command\:

```
git config --global init.defaultBranch main
```



Now, when you initialize a new repository using\:

```
git init
```



Git will use `main` as its initial branch name.

**Important\:** This setting affects newly initialized repositories. It does not automatically rename branches in existing repositories.

---

# 15\. Configuring Default Editor

Git sometimes needs a text editor for operations such as writing commit messages or editing interactive rebase instructions.

You can configure Visual Studio Code as your default editor.

Command\:

```
git config --global core.editor "code --wait"
```



### Why `--wait`?

The `--wait` option tells Git to wait until you close the VS Code editing window before continuing.

Without it, Git may proceed before you finish editing.

Other possible editors include\:

- Vim.
- Nano.
- Notepad.
- Visual Studio Code.

---

# 16\. Git Configuration Commands Cheat Sheet

| Command | Purpose |
|--------|--------|
| `git config --list` | Show effective configuration |
| `git config --global --list` | Show global configuration |
| `git config --system --list` | Show system configuration |
| `git config --local --list` | Show local configuration |
| `git config user.name` | Read effective username |
| `git config user.email` | Read effective email |
| `git config --global user.name "Name"` | Set global username |
| `git config --global user.email "Email"` | Set global email |
| `git config --global init.defaultBranch main` | Set default branch |
| `git config --show-origin --list` | Show configuration sources |
| `git config --unset user.name` | Remove a setting at the selected scope |

---

# 17\. Practical Exercise – Configure Git on Your Laptop

Now let's apply what we learned.

Open Git Bash and execute the following commands.

**Step 1: Check Git installation**

```
git --version
```



**Step 2: Configure username**

```
git config --global user.name "Your Name"
```



**Step 3: Configure email**

```
git config --global user.email "your-email@example.com"
```



**Step 4: Set default branch**

```
git config --global init.defaultBranch main
```



**Step 5: Set VS Code as editor (optional)**

```
git config --global core.editor "code --wait"
```



**Step 6: Verify configuration**

```
git config --global --list
```



Expected output (example)\:

```
user.name=Your Name
user.email=your-email@example.com
init.defaultbranch=main
core.editor=code --wait
```



---

# 18\. Interview Questions

**Q1. How do you check the installed Git version?**

```
git --version
```



**Q2. What is Git Bash?**

Git Bash is a Windows terminal application that provides a Bash-like shell environment and access to Git commands.

**Q3. What is Git CLI?**

Git CLI is the command-line interface used to interact with Git through commands.

**Q4. What is `git config`?**

It is a command used to read and modify Git configuration settings.

**Q5. What are the three main Git configuration levels?**

System, Global, and Local.

**Q6. What is the difference between Global and Local configuration?**

Global configuration applies to all repositories belonging to the current user, while Local configuration applies only to one specific repository.

**Q7. Which configuration level has the highest priority among the three main levels?**

Local configuration.

**Q8. What is the purpose of `init.defaultBranch`?**

It specifies the default initial branch name for newly initialized Git repositories.

**Q9. Does Git username authenticate you to GitHub?**

No. Git username is commit author metadata, not an authentication mechanism.

**Q10. Where is the local Git configuration stored?**

Inside the repository's `.git/config` file.

---

# Phase 3 – Knowledge Check

Test your understanding before moving to Phase 4.

**Phase 3 Test** (/ completed)

---

## Phase 3 – Final Revision

You should now understand\:

- Installing Git on Windows.
- Git Bash.
- Git GUI.
- Git CLI.
- Checking Git version.
- What Git configuration means.
- `git config` command.
- Configuring username and email.
- System, Global and Local configurations.
- Configuration priority.
- Git configuration files.
- Default branch configuration.
- Configuring VS Code as Git editor.

**Next: Phase 4 – Understanding Git Repository**

In Phase 4, we will deeply study\:

1. What is a Repository?
2. What is a Git Repository?
3. Working Directory.
4. Staging Area.
5. Local Repository.
6. Remote Repository.
7. Git Workflow.
8. Understanding the `.git` directory.
9. Initializing a repository using `git init`\.

We will also create our first actual Git repository on your Windows laptop.

**When ready, say: OK, Phase 4.**