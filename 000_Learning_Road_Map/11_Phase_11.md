# Phase 11: Git Merge

(Beginner → Intermediate) (Git Fundamentals) (Phase 11 of 100)

**Goal\:** Understand how Git combines changes from different branches using merging.

In Phase 9, we learned how branches allow developers to work independently. In Phase 10, we learned how to manage those branches.

Now we will learn how to bring the work from different branches together.

By the end of this phase, you will understand fast-forward merges, three-way merges, merge commits, merge conflicts, and practical branch integration.

## 1\. What is Git merge?

Git merge is an operation that combines the changes from one branch into another branch.

Imagine you are developing a Node.js application.

Your project has two branches\:

- `main`\: Contains the stable application.
- `feature/login`\: Contains the new login functionality.

You developed the login functionality separately and now want to add it to `main`\.

You can use Git merge.

```
git switch main
git merge feature/login
```



This combines the changes from `feature/login` into `main`\.

**Important\:** The branch you are currently on is generally the branch that receives the changes.

For example\:

```
git switch main
git merge feature/login
```



Here\:

- Target branch: `main`
- Source branch: `feature/login`

The changes from `feature/login` are integrated into `main`\.

## 2\. Why do we need Git merge?

Consider a team developing an e-commerce application.

Three developers are working on different features\:

| Developer | Branch | Responsibility |
|--------|--------|--------|
| Developer A | `feature/login` | User authentication |
| Developer B | `feature/payment` | Payment integration |
| Developer C | `feature/products` | Product management |

Each developer works independently.

After completing their work, the team needs to combine the features into the main application.

Git merge helps integrate these independent development efforts.

### Benefits of merging

1. Combines work from different branches.
2. Supports parallel development.
3. Preserves commit history.
4. Helps integrate feature branches.
5. Allows teams to work independently.
6. Makes collaboration easier.

## 3\. Understanding merge visually

Suppose your repository initially has three commits\:

```
A → B → C
        ↑
       main
```



You create a feature branch\:

```
A → B → C
        ↑
       main
       feature/login
```



Now you make two commits on `feature/login`\:

```
A → B → C → D → E
        ↑         ↑
       main      feature/login
```



Your feature is complete.

You switch to `main`\:

```
git switch main
```



Then merge\:

```
git merge feature/login
```



If `main` has not received any new commits since the branch was created, Git can perform a fast-forward merge.

```
A → B → C → D → E
                  ↑
                 main
                 feature/login
```



Notice that both branches now point to the same commit.

We will understand fast-forward merging in detail below.

## 4\. Understanding the basic merge command

### Syntax

```
git merge <branch-name>
```



### Example

```
git switch main
git merge feature/login
```



This merges `feature/login` into the currently checked-out branch, `main`\.

### Another example

Suppose you have\:

```
main
feature/payment
```



You want to merge the payment functionality into `main`\.

```
git switch main
git merge feature/payment
```



**Remember\:** Always check your current branch before executing a merge.

```
git branch --show-current
```



## 5\. Types of Git merge

There are two important merge strategies to understand at this stage\:

1. Fast-forward merge.
2. Three-way merge.

Let's understand both.

## 6\. Fast-forward merge

A fast-forward merge happens when the target branch has not advanced beyond the commit from which the source branch was created.

In this situation, Git can simply move the target branch pointer forward.

### Example

Initially\:

```
A → B → C
        ↑
       main
       feature/login
```



You create two commits on `feature/login`\:

```
A → B → C → D → E
        ↑         ↑
       main      feature/login
```



Now execute\:

```
git switch main
git merge feature/login
```



Git moves `main` forward\:

```
A → B → C → D → E
                  ↑
                 main
                 feature/login
```



No additional merge commit is required.

## Fast-forward merge

(No merge commit required)

Git advances the target branch pointer because its previous tip is an ancestor of the source branch tip.

### Command

```
git switch main
git merge feature/login
```



### Force a fast-forward merge

You can explicitly require a fast-forward merge\:

```
git merge --ff-only feature/login
```



If a fast-forward is not possible, Git refuses to merge.

### When is fast-forward useful?

- Simple feature branches.
- Linear commit history.
- Small changes.
- Teams that prefer avoiding merge commits.

## 7\. Three-way merge

A three-way merge occurs when both branches have developed independently after their common ancestor.

Let's understand this carefully.

Initially\:

```
A → B → C
        ↑
       main
       feature/login
```



Now make two commits on the feature branch\:

```
A → B → C → D → E
        ↑
       main
```



Meanwhile, someone makes a different commit on `main`\:

```
           D → E  feature/login
          /
A → B → C
        \
         F  main
```



Now both branches have different commits.

Git cannot simply move `main` forward to `E` because `main` has its own commit `F`\.

It needs to combine the changes.

This is where a three-way merge is used.

### What are the three inputs?

Git uses three versions as the basis of the merge\:

1. **Common ancestor\:** The latest common commit from which the two branch histories diverged.
2. **Ours\:** The current branch's version.
3. **Theirs\:** The branch being merged into the current branch.

Example\:

```
             D → E  feature/login
            /
A → B → C
        \
         F  main
```



The three relevant commits are\:

- Common ancestor: `C`
- Ours: `F`
- Theirs: `E`

Git compares these changes and combines them.

If the changes can be combined automatically, Git creates a merge commit.

## Three-way merge

(Merge commit created)

```svg
<svg viewBox="0 0 330 185" width="100%" xmlns="http://www.w3.org/2000/svg"><path d="M25 30 L90 30 L155 30 L220 30 L285 30" fill="none" stroke="#64748b" stroke-width="2.5" /><path d="M90 30 L155 30 L220 30" fill="none" stroke="#64748b" stroke-width="2.5" /><path d="M155 30 L220 100 L285 65" fill="none" stroke="#16a34a" stroke-width="2.5" /><path d="M155 30 L220 30 L285 65" fill="none" stroke="#64748b" stroke-width="2.5" /><circle cx="25" cy="30" r="6" fill="#64748b" /><circle cx="90" cy="30" r="6" fill="#64748b" /><circle cx="155" cy="30" r="6" fill="#64748b" /><circle cx="220" cy="30" r="6" fill="#64748b" /><circle cx="220" cy="100" r="6" fill="#16a34a" /><circle cx="285" cy="65" r="8" fill="#16a34a" /><text x="25" y="17" font-size="10" fill="currentColor">A</text><text x="90" y="17" font-size="10" fill="currentColor">B</text><text x="155" y="17" font-size="10" fill="currentColor">C</text><text x="220" y="17" font-size="10" fill="currentColor">D</text><text x="220" y="119" font-size="10" fill="currentColor">F</text><text x="285" y="49" font-size="10" text-anchor="middle" fill="#16a34a">M</text><text x="285" y="85" font-size="10" text-anchor="middle" fill="currentColor">Merge commit</text><text x="155" y="153" text-anchor="middle" font-size="10" fill="currentColor">C = common ancestor</text></svg>
```

Simplified illustration: the merge commit has two parents, one from each branch. The source branch's commits are part of the history.

### Command

```
git switch main
git merge feature/login
```



If Git can merge the changes automatically, it creates a merge commit.

Example output\:

```
Merge made by the 'ort' strategy.
```



The `ort` strategy is Git's modern default merge strategy for ordinary two-branch merges.

## 8\. Understanding merge commits

A merge commit is a special commit created to record the integration of two or more histories.

Unlike a normal commit, which generally has one parent, a merge commit normally has two parents in a standard two-branch merge.

Example\:

```
A → B → C → F → M
        \       /
         D → E
```



Here\:

- `M` is the merge commit.
- `F` is the previous `main` commit.
- `E` is the latest `feature/login` commit.
- `M` has two parents: `F` and `E`\.

You can inspect a merge commit\:

```
git show --no-patch --pretty=raw HEAD
```



Example output\:

```
commit abc123...
tree ...
parent f12345...
parent e67890...
author John <john@example.com>
committer John <john@example.com>

    Merge branch 'feature/login'
```



Notice the two `parent` lines.

### Why are merge commits useful?

They preserve the history of how independent branches were integrated.

This can be valuable when investigating\:

- Which feature was merged.
- When it was merged.
- Which branch was integrated.
- How development progressed.

## 9\. Using `--no-ff` to create a merge commit

Sometimes a fast-forward merge is possible, but your team wants to preserve a separate merge commit for the feature branch.

Use\:

```
git merge --no-ff feature/login
```



This tells Git to create a merge commit instead of fast-forwarding, when the merge can be completed.

Example\:

Before\:

```
A → B → C → D → E
        ↑         ↑
       main      feature/login
```



After a normal merge\:

```
A → B → C → D → E
                  ↑
                 main
```



After `--no-ff`\:

```
A → B → C ───────── M
        \           /
         D → E ────
```



The merge commit records the integration event even though fast-forwarding was possible.

**Important\:** `--no-ff` is a merge policy choice, not a different way to combine file contents.

## 10\. Understanding merge messages

When you execute\:

```
git merge feature/login
```



Git may open an editor to request a merge commit message.

Example\:

```
Merge branch 'feature/login'
```



You can also supply the message yourself\:

```
git merge feature/login -m "Merge login feature"
```



This is particularly useful in scripts or when you want a specific merge message.

## 11\. What happens when Git cannot merge automatically?

Sometimes two branches modify the same part of the same file.

Git may not know which version you want.

This situation is called a **merge conflict**\.

Example\:

Your `main` branch contains\:

```
const port = 3000;
```



Your `feature/config` branch changes it to\:

```
const port = 4000;
```



Meanwhile, `main` changes it to\:

```
const port = 5000;
```



Now both branches have changed the same line differently.

Git cannot safely choose one version automatically.

It reports a merge conflict.

We will cover merge conflicts in depth in Phase 13.

## 12\. Understanding conflict markers

When a merge conflict occurs, Git may insert conflict markers into the affected file.

Example\:

```
<<<<<<< HEAD
const port = 5000;
=======
const port = 4000;
>>>>>>> feature/config
```



Meaning\:

| Marker | Meaning |
|--------|--------|
| `<<<<<<< HEAD` | Beginning of the current branch's conflicting content |
| `=======` | Separates the two versions |
| `>>>>>>> feature/config` | End of the incoming branch's conflicting content |

You must edit the file to keep the correct content and remove the conflict markers.

For example\:

```
const port = 4000;
```



Then stage the resolved file\:

```
git add app.js
```



Complete the merge\:

```
git commit
```



In many cases, Git opens an editor with a prepared merge commit message.

**Note\:** This is an introductory overview. Advanced conflict resolution, conflict tools, and merge aborting will be covered in Phase 13.

## 13\. Checking merge status

When a merge is in progress, you can inspect the repository\:

```
git status
```



Example\:

```
On branch main
You have unmerged paths.
  (fix conflicts and run "git commit")

Unmerged paths:
  both modified: app.js
```



To see unresolved files\:

```
git diff --name-only --diff-filter=U
```



To inspect the merge changes\:

```
git diff
```



These commands help identify the current merge state.

## 14\. Aborting a merge

Suppose you start a merge and realize that you do not want to continue.

If the merge is still in progress, you can generally cancel it using\:

```
git merge --abort
```



This attempts to return the repository to the state before the merge began.

Example\:

```
git merge feature/login
```



A conflict occurs.

You decide not to proceed\:

```
git merge --abort
```



**Important\:** Git's ability to restore your exact previous state depends on the state of your working tree when the merge began. Avoid starting merges with unrelated uncommitted changes.

## 15\. Understanding merge strategy options

Here are some useful merge options.

| Option | Purpose |
|--------|--------|
| `--ff` | Allow fast-forward when possible |
| `--no-ff` | Create a merge commit rather than fast-forwarding |
| `--ff-only` | Allow only fast-forward merges |
| `--squash` | Prepare combined changes without creating a merge commit |
| `--abort` | Abort an in-progress merge |
| `-m` | Specify a merge commit message |

### Understanding squash merge

A squash merge combines the changes from another branch into the current branch's index and working tree as a single combined change.

Example\:

```
git switch main
git merge --squash feature/login
```



Then\:

```
git commit -m "Add login feature"
```



This creates one ordinary commit on `main` containing the combined changes.

**Important\:** A squash merge does not create a normal merge commit and does not record the source branch as a parent. It also does not automatically delete the source branch.

It is useful when a feature branch has many small development commits but the team wants one clean commit in the target branch.

## 16\. Comparing merge and rebase

You will study rebase in Phase 53, but you should know the basic difference now.

| Git Merge | Git Rebase |
|--------|--------|
| Combines branch histories | Replays commits onto another base |
| Can create a merge commit | Normally creates rewritten commits |
| Preserves existing commit identities | Replayed commits get new identities |
| Preserves the original branch topology | Produces a more linear history |
| Generally safe for shared branches | Requires care with shared history |

Example\:

Merge\:

```
git switch main
git merge feature/login
```



Rebase\:

```
git switch feature/login
git rebase main
```



**Key point\:** Merge integrates histories without rewriting the existing commits. Rebase creates new commits based on another starting point.

## 17\. Practical exercise: Merge two branches in a Node.js project

(Recommended hands-on project)

Let's create a simple application and merge two independent features.

### Step 1 — Create a repository

```
mkdir git-merge-practice
cd git-merge-practice

git init
```



Create `app.js`\:

```
console.log("Node.js application started");
```



Commit\:

```
git add .
git commit -m "Initial application setup"
```



### Step 2 — Create the login branch

```
git switch -c feature/login
```



Update `app.js`\:

```
console.log("Node.js application started");
console.log("Login feature added");
```



Commit\:

```
git add .
git commit -m "Add login feature"
```



### Step 3 — Create a payment branch from main

```
git switch main
git switch -c feature/payment
```



Create `payment.js`\:

```
function processPayment() {
    console.log("Payment successful");
}

module.exports = processPayment;
```



Commit\:

```
git add .
git commit -m "Add payment functionality"
```



### Step 4 — Inspect branch history

```
git log --graph --oneline --decorate --all
```



You should see two branches diverging from the initial commit.

### Step 5 — Merge login into main

```
git switch main
git merge feature/login
```



Since `main` has not advanced beyond the common starting commit, this should be a fast-forward merge.

### Step 6 — Merge payment into main

```
git merge --no-ff feature/payment
```



This should create a merge commit because `main` and `feature/payment` have diverged.

### Step 7 — Inspect the final history

```
git log --graph --oneline --decorate --all
```



Your history should show\:

- Initial application setup.
- Login feature commit.
- Payment functionality commit.
- A merge commit integrating payment.

### Step 8 — Inspect the final project

```
git status
```



Your project should contain\:

```
git-merge-practice/
│
├── app.js
└── payment.js
```



You have now practiced both fast-forward and three-way merging.

## 18\. Common Git merge mistakes

| Mistake | Correct approach |
|--------|--------|
| Merging while on the wrong branch | Check `git branch --show-current` first |
| Assuming every merge creates a merge commit | Fast-forward merges do not |
| Assuming merge always succeeds automatically | Conflicts can occur |
| Deleting a branch before checking its work | Inspect and confirm integration first |
| Confusing source and target branches | Current branch is normally the target |
| Thinking squash merge creates a merge commit | It creates staged changes for a normal commit |
| Using rebase and merge interchangeably | They have different history behavior |

## 19\. Git merge interview questions

**Q1. What is Git merge?**

Git merge is an operation that integrates changes from one branch into another branch.

**Q2. What is a fast-forward merge?**

A fast-forward merge moves the target branch pointer forward when the target branch is an ancestor of the source branch tip.

**Q3. What is a three-way merge?**

A three-way merge combines changes using a common ancestor, the current branch tip, and the incoming branch tip.

**Q4. What is a merge commit?**

A merge commit is a commit that records the integration of two or more branch histories. A normal two-branch merge commit has two parents.

**Q5. What is the difference between fast-forward and three-way merging?**

Fast-forward moves a branch pointer without creating a merge commit. Three-way merging combines independently developed histories and normally creates a merge commit.

**Q6. What does `--no-ff` do?**

It prevents fast-forwarding and creates a merge commit when the merge can otherwise be completed.

**Q7. What does `--ff-only` do?**

It allows a merge only if Git can perform a fast-forward. Otherwise, it refuses.

**Q8. What is a merge conflict?**

A merge conflict occurs when Git cannot automatically reconcile competing changes.

**Q9. How do you abort an in-progress merge?**

```
git merge --abort
```



**Q10. What is the difference between merge and rebase?**

Merge combines branch histories and preserves existing commits. Rebase replays commits onto a new base, creating new commit identities.

**Q11. What does `git merge --squash` do?**

It prepares the combined changes from another branch as one staged change without creating a merge commit.

**Q12. How do you see merge commits in Git history?**

```
git log --graph --oneline --decorate --all
```



**Q13. Can a fast-forward merge happen if both branches have new commits after diverging?**

No. If the target branch has advanced independently, it is no longer an ancestor of the source branch tip.

## 20\. Knowledge check

**Phase 11 quiz** / answered

[Submit answers] [Reset]

## 21\. Phase 11 final revision

| Concept | Remember |
|--------|--------|
| Git merge | Integrates changes from another branch |
| Target branch | Currently checked-out branch |
| Source branch | Branch specified in `git merge` |
| Fast-forward | Moves branch pointer forward |
| Three-way merge | Combines independently developed histories |
| Common ancestor | Shared base commit |
| Merge commit | Records integration of branch histories |
| `--no-ff` | Forces a merge commit when possible |
| `--ff-only` | Refuses non-fast-forward merges |
| `--squash` | Prepares combined changes for one ordinary commit |
| Merge conflict | Git cannot automatically reconcile competing changes |
| `git merge --abort` | Aborts an in-progress merge |

---

**Phase 11 complete — Git Merge**

### Roadmap progress

**Completed phases**

# 11 / 100

11% of your complete Git, GitHub, and GitLab learning roadmap.

### Next: Phase 12 — Advanced Branching

In Phase 12, we will explore\:

1. Working with multiple feature branches.
2. Branch divergence in depth.
3. Branch ancestry.
4. Understanding `HEAD`, branch pointers, and commit references.
5. Creating branches from different commits.
6. Managing parallel development.
7. Practical multi-branch workflows.
8. Advanced branch inspection commands.

[Continue to Phase 12]