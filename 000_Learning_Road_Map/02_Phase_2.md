# Phase 2: Introduction to Git

(Beginner Level) (Git Roadmap – Phase 2)

In Phase 1, we learned about Version Control Systems (VCS), including Local, Centralized, and Distributed Version Control Systems.

Now we will understand **Git in detail**\: what it is, why it was created, how it works internally, and how it differs from GitHub and GitLab.

# 1\. What is Git?

**Git is a free, open-source, distributed version control system used to track changes in files and manage source code.**

It helps developers\:

- Track changes in source code.
- Maintain project history.
- Restore previous versions.
- Work on multiple features independently.
- Collaborate with other developers.
- Manage different versions of software.
- Merge code changes from multiple developers.

### Simple Example

Suppose you are developing a Node.js application.

Initially, your application has\:

```
my-app/
├── app.js
├── package.json
└── README.md
```



You write some code and save it.

After that, you add authentication functionality.

Later, you add payment functionality.

Then you accidentally break the application.

Git allows you to track these changes and inspect or restore earlier versions.

Instead of manually creating folders such as\:

```
project-v1/
project-v2/
project-v3/
project-final/
```



Git maintains the project's version history for you.

**Important\:** Git does not simply store copies of files with different names. It maintains a repository containing objects, references, and snapshots that represent the project's history.

---

# 2\. Why Was Git Created?

Before Git existed, developers used other version control systems, including BitKeeper.

Git was created in 2005 by **Linus Torvalds**, the creator of the Linux kernel.

### Background

The Linux kernel is a large, open-source software project.

Thousands of developers contribute to its development.

The project needed a version control system that could handle\:

- A very large codebase.
- Thousands of contributors.
- Distributed development.
- Fast operations.
- Reliable merging.
- Efficient branch management.

At that time, the Linux kernel development community was using BitKeeper.

However, the relationship with BitKeeper ended in 2005.

As a result, Linus Torvalds created Git to address the project's version control requirements.

### Git History

1. **Before 2005**
   
   Linux kernel development used BitKeeper.
2. **April 2005**
   
   Git development started.
3. **April 2005**
   
   Git's first public announcement and early development.
4. **2005 onwards**
   
   Git evolved into a widely adopted distributed version control system.

**Important\:** Git was originally designed to manage Linux kernel development, but today it is used across almost every area of software development.

---

# 3\. Features of Git

Let's understand the major features of Git.

### 3.1 Distributed Architecture

Every developer can have a complete local copy of the repository, including its history.

This means developers can work independently without constantly communicating with a central server.

### 3.2 Speed

Git performs most operations locally.

For example\:

- Creating commits.
- Viewing history.
- Comparing changes.
- Creating branches.
- Switching branches.

These operations generally do not require network communication.

### 3.3 Branching

Git allows developers to create independent development branches.

Example\:

```
main
 │
 ├── feature-login
 │
 ├── feature-payment
 │
 └── bug-fix
```



You can work on different features without directly modifying the main branch.

### 3.4 Merging

Git allows you to combine changes from different branches.

For example\:

```
main
  |
  |
  └── feature-login
          |
          | Develop login
          |
          └── Merge into main
```



### 3.5 Data Integrity

Git uses cryptographic hashes to identify and verify stored objects.

Traditionally, Git repositories use SHA-1 object identifiers, while Git also supports SHA-256 repository formats.

This helps detect unintended changes to repository objects.

### 3.6 Offline Working

You can perform most Git operations without an internet connection.

For example\:

```
git init
git add .
git commit -m "Initial commit"
git log
git branch
```



You only need network connectivity for operations involving remote repositories, such as pushing and fetching.

### 3.7 Open Source

Git is free and open-source software.

Developers can use it without paying licensing fees.

---

# 4\. Git Architecture

Now let's understand how Git is organized.

Git has four important conceptual areas\:



1. Working Directory.
2. Staging Area.
3. Local Repository.
4. Remote Repository.

Let's understand each one.

### 4.1 Working Directory

The Working Directory is the folder where you create, modify, and delete project files.

Example\:

```
my-project/
├── app.js
├── package.json
└── README.md
```



When you modify `app.js`, the changes initially exist in your Working Directory.

### 4.2 Staging Area

The Staging Area is where you prepare changes that you want to include in your next commit.

Command\:

```
git add app.js
```



This stages the changes in `app.js`\.

### 4.3 Local Repository

The Local Repository stores committed project history.

Command\:

```
git commit -m "Add application setup"
```



After committing, Git records the staged changes in the repository.

### 4.4 Remote Repository

A Remote Repository is a repository hosted somewhere outside your local working environment.

Examples\:

- GitHub.
- GitLab.
- Bitbucket.

Command\:

```
git push origin main
```



This pushes your local commits to the remote repository, assuming the remote and branch are configured correctly.

### Complete Git Workflow

**Working Directory**

Create, edit and delete files

**Staging Area**

git add

**Local Repository**

git commit

**Remote Repository**

git push

We will study this architecture practically in Phase 4, 5 and 6.

---

# 5\. How Git Works Internally

This is an important topic because understanding Git's internal working will help you become an advanced Git user.

Git internally uses three major object types\:

1. Blob.
2. Tree.
3. Commit.

It also has Tag objects, which we will study later.



### 5.1 Blob Object

Blob stands for Binary Large Object.

In Git, a Blob object stores the content of a file.

For example\:

```
// app.js

console.log("Hello World");
```



Git can store this file's content as a Blob object.

Important\:

- Blob stores file content.
- Blob does not store the original filename.
- The filename is maintained through Tree objects.

### 5.2 Tree Object

A Tree object represents a directory structure.

It contains references to\:

- Blob objects.
- Other Tree objects.

For example\:

```
my-project/
│
├── app.js
├── package.json
│
└── src/
    └── index.js
```



Git uses Tree objects to represent the directory and file structure.

### 5.3 Commit Object

A Commit object represents a recorded snapshot of the project.

It contains references to\:

- A Tree object.
- Parent commit(s), if applicable.
- Author information.
- Committer information.
- Commit message.
- Timestamp information.

Example\:

```
Commit
  |
  ├── Tree
  |
  ├── Parent Commit
  |
  ├── Author
  |
  ├── Committer
  |
  └── Commit Message
```



### How They Work Together

**Commit Object**

Project snapshot reference

**Tree Object**

Directory and file structure

**Blob**

app.js content

**Blob**

package.json content

**Remember\:**

- Blob = File content.
- Tree = Directory structure.
- Commit = Project snapshot and metadata.

We will explore these objects in depth in Phase 51.

---

# 6\. Git vs Other Version Control Systems

Git is not the only Version Control System.

Let's compare it with SVN and Mercurial.

| Feature | Git | SVN | Mercurial |
|--------|--------|--------|--------|
| Architecture | Distributed | Centralized | Distributed |
| Offline commits | Yes | No, generally | Yes |
| Branching | Lightweight | More centralized | Lightweight |
| Performance | Fast | Depends on operation | Fast |
| Open Source | Yes | Yes | Yes |
| Popularity | Very high | Lower today | Lower today |

### Git vs SVN

Git\:

- Distributed architecture.
- Complete local history.
- Powerful branching.
- Local commits.

SVN\:

- Centralized architecture.
- Central server maintains repository history.
- Developers generally commit to the central repository.

### Git vs Mercurial

Both Git and Mercurial are distributed version control systems.

They provide\:

- Local repositories.
- Version history.
- Branching.
- Merging.
- Offline operations.

Their commands, internal implementations, and ecosystem integrations differ.

---

# 7\. Git vs GitHub vs GitLab



**Git**

Version Control System



**GitHub**

Code hosting and collaboration platform



**GitLab**

DevSecOps and code collaboration platform

This is one of the most important distinctions in the entire roadmap.

### Git

Git is a software tool that manages version control.

You install Git on your computer and use commands such as\:

```
git init
git add .
git commit
git push
```



Git works locally without requiring GitHub or GitLab.

### GitHub

GitHub is a web-based platform that hosts Git repositories and provides collaboration tools.

Its features include\:

- Repository hosting.
- Pull Requests.
- Issues.
- Code Reviews.
- GitHub Actions.
- Project Management.
- Security tools.

### GitLab

GitLab is a platform that provides Git repository hosting along with integrated DevSecOps capabilities.

Its features include\:

- Repository hosting.
- Merge Requests.
- Issues.
- GitLab CI/CD.
- GitLab Runners.
- Security scanning.
- Deployment environments.
- Project management.

### Practical Example

Suppose you create a Next.js application.

You use\:

| Tool | Purpose |
|--------|--------|
| Git | Track changes in your Next.js code |
| GitHub | Host your Git repository online |
| GitLab | Alternative platform to host and manage your Git repository |

**Important\:** GitHub and GitLab do not replace Git. Both use Git for version control.

---

# 8\. Real-World Use Cases of Git

Let's understand where professional developers use Git.

### 8.1 Individual Development

A developer working independently uses Git to\:

- Track changes.
- Maintain history.
- Experiment with features.
- Restore previous versions.

### 8.2 Team Development

Suppose five developers are developing an application.

Each developer works on a different feature.

```
                 main
                  |
        ---------------------
        |        |          |
      Login    Payment    Dashboard
      Branch   Branch     Branch
        |        |          |
        ---------------------
                  |
                 Merge
                  |
                 main
```



Git helps manage their independent changes.

### 8.3 Open Source Development

Developers around the world contribute to the same project.

Git makes it possible to\:

- Download project repositories.
- Create changes locally.
- Submit contributions.
- Review changes.
- Integrate approved changes.

### 8.4 Production Software Development

Companies use Git for\:

- Feature development.
- Bug fixes.
- Release management.
- Hotfixes.
- Code reviews.
- Automated testing.
- Deployment pipelines.

---

# 9\. Important Git Concepts to Remember

| Concept | Explanation |
|--------|--------|
| Repository | Project and its version history |
| Commit | Recorded snapshot |
| Branch | Independent line of development |
| Merge | Integrating changes |
| Clone | Copying a remote repository locally |
| Push | Sending local commits to remote |
| Pull | Fetching and integrating remote changes |
| Fetch | Downloading remote updates without integrating them |
| HEAD | Reference to the currently checked-out commit |
| Blob | Stores file content |
| Tree | Stores directory structure |
| Remote | Reference to another repository |

We will cover all these concepts in upcoming phases.

---

# 10\. Interview Questions

### Basic Questions

**Q1. What is Git?**

Git is a free, open-source, distributed version control system used to track changes in source code and manage project history.

**Q2. Who created Git?**

Linus Torvalds created Git in 2005.

**Q3. Why was Git created?**

Git was created to support the development requirements of the Linux kernel, including distributed development, speed, scalability, and reliable branching and merging.

**Q4. Is Git centralized or distributed?**

Git is a Distributed Version Control System (DVCS).

**Q5. Does Git require an internet connection?**

No. Most Git operations work locally without internet access.

### Intermediate Questions

**Q6. What is the difference between Git and GitHub?**

Git is a version control tool, whereas GitHub is a platform for hosting Git repositories and collaborating with developers.

**Q7. What is the difference between GitHub and GitLab?**

Both are Git repository hosting and collaboration platforms. GitHub is known for its repository ecosystem and community, while GitLab provides an integrated DevSecOps platform with built-in CI/CD capabilities.

**Q8. What is a Blob in Git?**

A Blob is a Git object that stores file content without storing its filename.

**Q9. What is a Tree object?**

A Tree object stores directory information and references to Blob and other Tree objects.

**Q10. What is a Commit object?**

A Commit object records a project snapshot reference along with metadata such as author, parent commit, and commit message.

### Advanced Questions

**Q11. How does Git maintain data integrity?**

Git uses cryptographic hashes to identify repository objects and verify their contents.

**Q12. What is the difference between Git and SVN?**

Git is distributed, while SVN is centralized.

**Q13. What is the difference between Blob and Tree?**

Blob stores file content, whereas Tree stores directory structure and references to files and subdirectories.

**Q14. Does Git store complete copies of every file in every commit?**

Git uses a snapshot-based model conceptually. Its internal object storage and packing mechanisms optimize how data is stored; it does not simply create a complete duplicate folder for every commit.

---

# Phase 2 – Knowledge Check

Try answering these questions yourself before revealing the answers.

**Test your understanding** (/ completed)

---

## Phase 2 – Final Revision

After completing this phase, you should understand\:

- What Git is.
- Why Git was created.
- History of Git.
- Who created Git.
- Features of Git.
- Git architecture.
- Working Directory, Staging Area, Local Repository and Remote Repository.
- Git's internal object model.
- Blob, Tree and Commit objects.
- Git vs SVN vs Mercurial.
- Git vs GitHub vs GitLab.
- Real-world Git use cases.

**Next: Phase 3 – Git Installation and Configuration**

We will install Git on Windows, understand Git Bash and Git GUI, configure username and email, explore configuration levels, and understand Git configuration files.

When ready, say **OK, Phase 3**\.