# Phase 1: Introduction to Version Control

(Beginner Level) (Git Roadmap – Phase 1)

## 1\. What is Version Control?

**Version Control** is a system that tracks changes made to files over time.

It allows developers to\:

- Track changes in source code.
- See what changes were made.
- Know who made the changes.
- Restore previous versions of files.
- Compare different versions.
- Collaborate with multiple developers.
- Maintain the history of a project.

**Simple Example\:**

Suppose you are developing a Node.js application.

Initially, your project contains\:

```
my-app/
├── app.js
├── package.json
└── index.html
```



You write some code in `app.js`\.

After some time\:

- You modify `app.js`\.
- You add a new feature.
- You accidentally delete some code.
- Your application stops working.

Without Version Control, recovering your previous working code could be difficult.

With Version Control, you can track previous changes and restore an earlier version.

**In simple words\:**

Version Control is like a history system for your project that remembers how your code changes over time.

---

## 2\. Why Do We Need Version Control?

Imagine you are developing a large application without Version Control.

You might manually create folders like\:

```
my-project/
│
├── project-final/
├── project-final-new/
├── project-final-updated/
├── project-final-latest/
├── project-final-latest-2/
└── project-final-actually-final/
```



Problem\:

- Too many duplicate files.
- Difficult to identify the latest version.
- Difficult to compare changes.
- No proper change history.
- Difficult to recover deleted code.
- Difficult to collaborate with other developers.

Version Control solves these problems.

### Major reasons to use Version Control

**1\. Track Changes**

You can see exactly what changed in your source code.

**2\. Restore Previous Versions**

If your latest code breaks something, you can return to an earlier working version.

**3\. Collaboration**

Multiple developers can work on the same project.

**4\. Maintain History**

You can maintain a complete history of your project's development.

**5\. Experiment Safely**

You can develop new features without directly affecting your existing working code.

**6\. Identify Problems**

You can identify when a particular bug was introduced and which changes caused it.

**7\. Accountability**

You can identify who made particular changes and when.

---

## 3\. What is VCS (Version Control System)?

VCS stands for **Version Control System**\.

A Version Control System is software that manages and tracks changes made to files over time.

It provides mechanisms to\:

- Record file changes.
- Maintain versions.
- Compare versions.
- Restore previous versions.
- Manage collaboration.

### Examples of Version Control Systems

| VCS | Description |
|--------|--------|
| Git | Distributed Version Control System |
| SVN | Centralized Version Control System |
| Mercurial | Distributed Version Control System |
| Perforce | Centralized Version Control System |
| CVS | Centralized Version Control System |

**Important\:** Git is one of the most widely used Version Control Systems in modern software development.

---

## 4\. Types of Version Control Systems

There are three important categories to understand\:

1. Local Version Control System.
2. Centralized Version Control System (CVCS).
3. Distributed Version Control System (DVCS).

Let's understand each one.

## 5\. Local Version Control System (LVCS)

A Local Version Control System manages different versions of files on a single computer.

It stores file changes and version history locally.



### How does it work?

Suppose you are developing a project on your laptop.

1. You create a project.
2. You make some changes.
3. The Version Control System stores a version.
4. You make more changes.
5. It stores another version.
6. You can restore previous versions whenever required.

### Example

```
my-project/
│
├── app.js
│
└── versions/
    ├── version-1
    ├── version-2
    └── version-3
```



This represents the basic idea, not necessarily the actual storage structure of an LVCS.

### Advantages

- Simple to use.
- No internet connection required.
- Easy to maintain locally.
- Useful for individual developers.

### Disadvantages

- History is stored on one computer.
- Difficult to collaborate.
- If the computer or storage is damaged, history may be lost.
- No built-in centralized collaboration.

---

## 6\. Centralized Version Control System (CVCS)

A Centralized Version Control System uses a central server to maintain the project's version history.

Developers connect to this central server to access and manage the project.



### How does it work?

Suppose three developers are working on the same project.

- Developer A
- Developer B
- Developer C

There is one central server containing the project repository.

Workflow\:

1. Developer A connects to the central server.
2. Developer A downloads the required files.
3. Developer A modifies the code.
4. Developer A sends changes to the central server.
5. Developer B downloads the updated changes.
6. Developer C also downloads the updated changes.

The central server maintains the main version history.

### Examples

- SVN (Apache Subversion).
- CVS (Concurrent Versions System).
- Perforce Helix Core.

### Advantages

- Centralized management.
- Easier administration.
- Centralized access control.
- Developers share a common source of truth.

### Disadvantages

- Central server failure can interrupt collaboration.
- Network connectivity is generally required for repository operations.
- Developers usually have limited local version history.
- Central server availability becomes important.

---

## 7\. Distributed Version Control System (DVCS)

A Distributed Version Control System allows every developer to have a complete copy of the repository, including its version history.

This is the architecture used by Git.



### How does it work?

Suppose three developers are working on the same project.

- Developer A
- Developer B
- Developer C

Each developer has their own local repository.

Each local repository contains\:

- Project files.
- Commit history.
- Branches.
- Version information.

### Workflow

1. Developer A clones the remote repository.
2. Developer B clones the remote repository.
3. Developer C clones the remote repository.
4. Each developer works independently.
5. Each developer commits changes locally.
6. Developers push their changes to the remote repository.
7. Other developers fetch or pull the updated changes.

### Examples

- Git.
- Mercurial.

### Advantages

- Complete local version history.
- Most Git operations work offline.
- Faster local operations.
- Multiple developers can work independently.
- Easy branching and merging.
- Multiple copies of repository history provide additional resilience.

### Disadvantages

- More concepts to understand.
- Repository copies can consume storage.
- Collaboration requires coordination when integrating changes.
- Access and synchronization policies must be managed.

---

## 8\. Comparison: LVCS vs CVCS vs DVCS

| Feature | LVCS | CVCS | DVCS |
|--------|--------|--------|--------|
| Repository location | Local | Central server | Local + Remote |
| Complete local history | Depends on system | Usually no | Yes |
| Offline commits | Yes | Usually no | Yes |
| Collaboration | Limited | Yes | Yes |
| Central server required | No | Yes | No, for local work |
| Example | RCS | SVN | Git |

(Important for Interviews)

Git is a DVCS (Distributed Version Control System), not a Centralized Version Control System.

---

## 9\. Real-World Example: Understanding Git Architecture

Let's understand how Git works through a practical example.

Suppose you are developing a full-stack application using\:

- Next.js
- Node.js
- Express.js
- MongoDB

You initialize a Git repository.

Your project might look like this\:

```
my-fullstack-app/
│
├── frontend/
│   ├── app/
│   └── package.json
│
├── backend/
│   ├── controllers/
│   ├── routes/
│   └── package.json
│
└── README.md
```



You make your first version.

```
Version 1: Basic application created
```



Then you add authentication.

```
Version 2: Authentication added
```



Then you add payment functionality.

```
Version 3: Payment integration added
```



Then you introduce a bug.

```
Version 4: Payment functionality broken
```



With Git, you can inspect the previous versions and recover the required code.

You don't need to maintain manually created folders for every version.

This is the fundamental purpose of Version Control.

---

## 10\. Important Terminologies

Before moving to the next phase, understand these basic terms.

| Term | Meaning |
|--------|--------|
| Repository | A location where project files and version history are maintained |
| Version | A particular state of a project |
| Commit | A recorded snapshot of changes |
| Branch | An independent line of development |
| Merge | Combining changes from different branches |
| Remote | A repository hosted elsewhere |
| Local | Your computer's repository |
| Clone | Creating a local copy of a remote repository |
| Push | Sending local commits to a remote repository |
| Pull | Fetching and integrating remote changes |
| History | A record of project changes |

We will study all these concepts in detail in upcoming phases.

---

## 11\. Interview Questions

**Q1. What is Version Control?**

Version Control is a system that tracks changes made to files over time and allows developers to manage, compare, and restore different versions of their projects.

**Q2. What is VCS?**

VCS stands for Version Control System. It is software used to track and manage changes in source code and other files.

**Q3. What are the three types of Version Control Systems?**

- Local Version Control System.
- Centralized Version Control System.
- Distributed Version Control System.

**Q4. What is the difference between CVCS and DVCS?**

In CVCS, the central server maintains the main repository history. In DVCS, every developer has a complete local copy of the repository and its history.

**Q5. Is Git centralized or distributed?**

Git is a Distributed Version Control System.

**Q6. Can Git work without an internet connection?**

Yes. Most Git operations, such as initializing repositories, committing changes, creating branches, and viewing history, work offline.

**Q7. What happens if a centralized version control server fails?**

Developers may lose access to the central repository and may be unable to perform normal collaboration operations until the server is restored.

**Q8. Why is Version Control important in software development?**

It helps developers track changes, collaborate, maintain history, recover previous versions, and manage source code efficiently.

---

# Phase 1 – Practical Understanding

Before proceeding, make sure you can explain these concepts yourself.

**Knowledge Check** (/ completed)

## Phase 1 – Final Revision

You should now understand\:

- What Version Control is.
- Why developers need Version Control.
- What VCS means.
- Local Version Control System.
- Centralized Version Control System.
- Distributed Version Control System.
- Differences between LVCS, CVCS and DVCS.
- Why Git uses distributed architecture.
- Basic Version Control terminology.

**Next: Phase 2 – Introduction to Git**

We will cover Git's history, architecture, internal working, features, use cases, and the differences between Git, GitHub and GitLab.

When you're ready, simply say: **OK, Phase 2.**