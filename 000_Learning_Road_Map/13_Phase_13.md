# Phase 13: Merge Conflicts (Advanced)

(Intermediate → Advanced) (Git Branching) (Phase 13 of 100)

**Goal\:** Understand why merge conflicts occur, how Git detects conflicting changes, how to resolve conflicts manually and through VS Code, and how to complete or abort a conflicted merge safely.

Merge conflicts are a normal part of professional software development. When multiple developers work on the same project, conflicts can happen even when everyone follows a good Git workflow.

By the end of this phase, you should be able to identify, understand, resolve, and troubleshoot common Git merge conflicts.

# 1\. What is a merge conflict?

A merge conflict occurs when Git cannot automatically combine changes from different branches.

Git attempts to integrate changes intelligently, but sometimes it cannot determine which version should be kept.

In such cases, Git asks the developer to resolve the conflict manually.

### Example

Suppose your Node.js application contains\:

`app.js`

```
const port = 3000;

console.log("Server started");
```



You create two branches\:

```
main
feature/config
```



On `main`, you change\:

```
const port = 5000;
```



On `feature/config`, you change the same line\:

```
const port = 4000;
```



Now both branches have modified the same line differently.

When you merge these branches, Git cannot automatically decide whether the correct port should be `4000` or `5000`\.

Therefore, a merge conflict occurs.

**Conflict scenario**

**main**

# 5000

Current branch's value

**feature/config**

# 4000

Incoming branch's value

(Merge conflict)

**Git needs your decision**

Which value should the final application use?

**Important\:** A conflict does not mean your repository is corrupted. It means Git needs human input to complete the integration.

# 2\. Why do merge conflicts happen?

There are several common reasons.

### Reason 1: Both branches modify the same line

`main`\:

```
const username = "John";
```



`feature/profile`\:

```
const username = "David";
```



Git cannot automatically choose the correct value.

### Reason 2: Both branches modify overlapping code

`main`\:

```
function login() {
    console.log("Login started");
}
```



`feature/login`\:

```
function login() {
    console.log("User authentication started");
}
```



Both branches changed the same function.

### Reason 3: One branch deletes a file while another modifies it

Suppose\:

- `main` deletes `app.js`\.
- `feature/update` modifies `app.js`\.

Git cannot automatically determine whether the file should remain deleted or be restored with the incoming modifications.

### Reason 4: Both branches rename a file differently

Suppose\:

- `main` renames `user.js` to `profile.js`\.
- `feature/profile` renames `user.js` to `account.js`\.

Git may be unable to determine the intended final filename.

### Reason 5: One branch renames a file while another modifies it

For example\:

- `main` renames `user.js` to `profile.js`\.
- `feature/update` modifies `user.js`\.

Git may detect a rename/delete or rename/modify conflict depending on the changes.

### Summary

| Scenario | Possible conflict |
|--------|--------|
| Same line modified differently | Content conflict |
| Overlapping code changes | Content conflict |
| File deleted and modified | Modify/delete conflict |
| File renamed differently | Rename/rename conflict |
| File renamed and modified | Rename/modify conflict |

Not every change to the same file causes a conflict. Git can often combine changes made to different, non-overlapping parts of a file.

# 3\. Understanding conflict markers

When Git encounters a content conflict, it may insert special markers into the affected file.

Let's understand the structure.

Suppose you run\:

```
git merge feature/config
```



Git reports\:

```
Auto-merging app.js
CONFLICT (content): Merge conflict in app.js
Automatic merge failed; fix conflicts and then commit the result.
```



Now open `app.js`\.

You may see\:

```
<<<<<<< HEAD
const port = 5000;
=======
const port = 4000;
>>>>>>> feature/config

console.log("Server started");
```



These are called conflict markers.

### Understanding each marker

| Marker | Meaning |
|--------|--------|
| `<<<<<<< HEAD` | Beginning of the current side's conflicting content |
| `=======` | Separator between the two versions |
| `>>>>>>> feature/config` | End of the incoming side's conflicting content |

Let's understand the sections\:

```
<<<<<<< HEAD
const port = 5000;
```



This represents the current branch's conflicting version.

```
=======
```



This separates the two versions.

```
const port = 4000;
>>>>>>> feature/config
```



This represents the incoming branch's conflicting version.

**Important\:** `HEAD` refers to the current branch in this merge context. It does not necessarily mean the `main` branch.

# 4\. How to resolve a merge conflict manually

Suppose the final application should use port `4000`\.

You need to remove the conflict markers and keep the correct code.

Before resolution\:

```
<<<<<<< HEAD
const port = 5000;
=======
const port = 4000;
>>>>>>> feature/config

console.log("Server started");
```



After resolution\:

```
const port = 4000;

console.log("Server started");
```



You have now resolved the conflict in the file.

But there is one more important step: tell Git that the conflict has been resolved.

### Step 1: Stage the resolved file

```
git add app.js
```



### Step 2: Check the status

```
git status
```



You should no longer see `app.js` under unmerged paths.

### Step 3: Complete the merge

```
git commit
```



Git will normally open your configured editor with a prepared merge commit message.

Alternatively, provide a message\:

```
git commit -m "Resolve merge conflict in app.js"
```



The merge is now complete.

**Conflict resolution workflow**

1. Run the merge command.
2. Identify conflicting files using `git status`\.
3. Open and inspect each conflicting file.
4. Choose or combine the correct changes.
5. Remove all conflict markers.
6. Stage resolved files using `git add`\.
7. Complete the merge using `git commit`\.

# 5\. Understanding ours and theirs

During conflict resolution, you will frequently encounter two terms\:

- Ours
- Theirs

These terms describe the two sides of the current merge operation.

### Ours

The version from the branch you currently have checked out.

For example\:

```
git switch main
git merge feature/login
```



Here, `main` is ours.

### Theirs

The version coming from the branch being merged.

In the same example, `feature/login` is theirs.

**Example: merging feature/login into main**

(Ours)

**main**

```
const port = 5000;
```



(Theirs)

**feature/login**

```
const port = 4000;
```



These labels are relative to the current merge operation, not permanent branch properties.

**Very important\:** If you reverse the merge direction, the meanings of ours and theirs reverse too.

For example\:

```
git switch feature/login
git merge main
```



Now\:

- Ours = `feature/login`
- Theirs = `main`

# 6\. Resolving conflicts using VS Code

VS Code provides a graphical interface for resolving Git conflicts.



Suppose you encounter a conflict in `app.js`\.

Open your repository in VS Code\:

```
code .
```



Open the conflicting file.

VS Code usually displays action buttons near the conflicting sections.

### Available options

| Option | Meaning |
|--------|--------|
| Accept Current Change | Keep the current branch's version |
| Accept Incoming Change | Keep the incoming branch's version |
| Accept Both Changes | Include both versions |
| Compare Changes | Inspect differences between the versions |

### Option 1: Accept Current Change

Keeps the content from the current branch.

Example\:

```
const port = 5000;
```



### Option 2: Accept Incoming Change

Keeps the content from the incoming branch.

```
const port = 4000;
```



### Option 3: Accept Both Changes

Includes both versions.

For example\:

```
const primaryPort = 5000;
const fallbackPort = 4000;
```



You may need to edit the result to make the code logically correct.

### Option 4: Resolve manually

Sometimes neither version is correct independently.

You can write your own final implementation.

For example\:

```
const port = process.env.PORT || 4000;
```



This may be a better solution than simply accepting one side.

**Important\:** VS Code's conflict buttons are convenience tools. You are still responsible for ensuring the final code is correct.

# 7\. Understanding Git's merge stages in the index

This is an advanced and important concept.

When Git encounters a content conflict, it temporarily stores multiple versions of the conflicting file in the index.

These are called merge stages.

| Stage | Name | Meaning |
|--------|--------|--------|
| Stage 1 | Base | Common ancestor's version |
| Stage 2 | Ours | Current branch's version |
| Stage 3 | Theirs | Incoming branch's version |
| Stage 0 | Normal stage | Resolved file ready for commit |

For a normal conflicted file, stages 1, 2, and 3 can be inspected before resolution.

### Inspect unmerged files

```
git ls-files -u
```



Example\:

```
100644 abc123 1 app.js
100644 def456 2 app.js
100644 ghi789 3 app.js
```



This output represents\:

- Stage 1: Base version.
- Stage 2: Current branch version.
- Stage 3: Incoming branch version.

The hashes shown are illustrative.

### Extract individual versions

Get the base version\:

```
git show :1:app.js
```



Get the current branch's version\:

```
git show :2:app.js
```



Get the incoming branch's version\:

```
git show :3:app.js
```



These commands are especially useful when you need to inspect the original versions before resolving a conflict.

After you resolve the file and stage it\:

```
git add app.js
```



Git records the resolved file at stage 0, and the unmerged stages for that path are removed.

**Note\:** Not every conflict has all three stages. For example, a modify/delete conflict may not have a stage 2 or stage 3 entry for the deleted side.

# 8\. Understanding `git diff` during conflict resolution

Git provides specialized diff commands for examining conflicts.

### View unresolved differences

```
git diff
```



During an unresolved merge, this commonly shows conflict-related changes in the working tree.

### Compare base with ours

```
git diff --base app.js
```



### Compare base with theirs

```
git diff --theirs app.js
```



### Compare ours with theirs

```
git diff --ours app.js
```



These are useful during conflict resolution.

You can also use\:

```
git diff --cc
```



This displays a combined diff for unresolved merge conflicts.

### Important distinction

In a merge conflict\:

- `--ours` refers to the current side.
- `--theirs` refers to the incoming side.
- `--base` refers to the common ancestor.

These options have different meanings from the normal staged/unstaged comparisons you learned in Phase 8.

# 9\. Understanding `git checkout --ours` and `--theirs`

You can resolve a conflicting file by choosing one entire side.

### Keep the current branch's version

```
git checkout --ours app.js
```



### Keep the incoming branch's version

```
git checkout --theirs app.js
```



Then stage the selected version\:

```
git add app.js
```



Modern Git also provides `git restore` syntax\:

```
git restore --ours -- app.js
```



Or\:

```
git restore --theirs -- app.js
```



Then\:

```
git add app.js
```



**Warning\:** These commands replace the conflicted working-tree file with one side's version. Any useful changes from the other side will be lost from that file unless you preserve or reintroduce them.

Do not use them blindly.

# 10\. Understanding `git merge --continue`

When a merge is in progress and all conflicts have been resolved and staged, you can complete it with\:

```
git merge --continue
```



This is an explicit way of telling Git to continue the merge operation.

For example\:

```
git merge feature/login
```



A conflict occurs.

You resolve the file\:

```
git add app.js
```



Then\:

```
git merge --continue
```



Git completes the merge, normally by creating a merge commit if one is required.

You can also complete the merge using\:

```
git commit
```



Both are commonly used ways to finish a conflicted merge after resolution.

# 11\. Understanding `git merge --abort`

Sometimes you start a merge and decide you do not want to proceed.

Use\:

```
git merge --abort
```



Example\:

```
git switch main
git merge feature/login
```



A conflict occurs.

You decide to cancel the merge\:

```
git merge --abort
```



Git attempts to restore the state from before the merge began.

### Difference between abort and continue

| Command | Purpose |
|--------|--------|
| `git merge --abort` | Cancel the current merge |
| `git merge --continue` | Complete the current merge after resolution |

Do not confuse these commands.

**Important\:** Avoid starting a merge with unrelated uncommitted changes. Git may not always be able to restore those changes exactly after an abort.

# 12\. Understanding modify/delete conflicts

A modify/delete conflict occurs when one branch modifies a file while another branch deletes it.

Example\:

Initial file\:

`config.js`

```
const port = 3000;
```



On `main`, the file is deleted\:

```
git rm config.js
git commit -m "Remove old configuration"
```



On `feature/config`, the file is modified\:

```
const port = 5000;
```



Commit the modification\:

```
git add config.js
git commit -m "Update configuration"
```



Now merge the feature branch into `main`\:

```
git switch main
git merge feature/config
```



Git cannot decide whether `config.js` should remain deleted or be restored with the modified content.

### Resolution A: Keep the file

If the file is still needed\:

```
git add config.js
git merge --continue
```



### Resolution B: Keep the deletion

If the file should remain deleted\:

```
git rm config.js
git merge --continue
```



You must make the decision based on the application's requirements.

# 13\. Understanding rename conflicts

Rename conflicts can occur when branches rename the same file differently.

Initial file\:

```
user.js
```



On `main`\:

```
user.js → profile.js
```



On `feature/account`\:

```
user.js → account.js
```



When the branches are merged, Git may detect that both branches renamed the same original file differently.

You need to determine the correct final filename.

For example, you might decide that the final filename should be\:

```
account.js
```



Then ensure the repository contains the intended final file, stage the resolution, and complete the merge.

```
git add -A
git merge --continue
```



Always inspect the resulting files carefully before completing the merge.

# 14\. Understanding merge conflict resolution strategy

When resolving conflicts in a professional application, do not simply choose the current or incoming version without understanding the code.

Use this process\:

1. Identify the conflicting file.
2. Understand what each developer was trying to change.
3. Inspect the base version.
4. Compare both branch versions.
5. Combine the changes logically.
6. Remove all conflict markers.
7. Run relevant tests.
8. Stage the resolved files.
9. Complete the merge.
10. Inspect the final commit.

### Example: Authentication conflict

Current branch\:

```
function authenticateUser(email, password) {
    console.log("Checking credentials");
}
```



Incoming branch\:

```
function authenticateUser(email, password) {
    console.log("Validating user input");
}
```



Instead of blindly accepting either version, combine the intended behavior\:

```
function authenticateUser(email, password) {
    console.log("Validating user input");

    if (!email || !password) {
        throw new Error("Email and password are required");
    }

    console.log("Checking credentials");
}
```



This is an example of a logical resolution.

The correct resolution should preserve the intended functionality of both branches.

# 15\. Practical exercise 1: Resolve a simple content conflict

(Hands-on exercise)

Let's create a conflict deliberately.

### Step 1: Create a repository

```
mkdir git-conflict-practice
cd git-conflict-practice

git init
```



Create `app.js`\:

```
const port = 3000;

console.log("Application started");
```



Commit\:

```
git add .
git commit -m "Initial application setup"
```



### Step 2: Modify the file on main

Make sure you are on `main`\.

```
git switch main
```



Change `app.js`\:

```
const port = 5000;

console.log("Application started");
```



Commit\:

```
git add .
git commit -m "Update server port to 5000"
```



### Step 3: Create another branch from the initial commit

First identify the initial commit\:

```
git log --oneline
```



Copy the initial commit hash.

Create the feature branch from that commit\:

```
git switch -c feature/config <initial-commit-hash>
```



Now modify `app.js`\:

```
const port = 4000;

console.log("Application started");
```



Commit\:

```
git add .
git commit -m "Configure server port to 4000"
```



### Step 4: Merge into main

```
git switch main
git merge feature/config
```



(Expected result: Conflict)

Git should report a content conflict because both branches modified the same line differently.

### Step 5: Inspect the conflict

```
git status
```



Open `app.js`\.

You should see something similar to\:

```
<<<<<<< HEAD
const port = 5000;
=======
const port = 4000;
>>>>>>> feature/config

console.log("Application started");
```



### Step 6: Resolve the conflict

Choose the desired port, for example\:

```
const port = 4000;

console.log("Application started");
```



### Step 7: Complete the merge

```
git add app.js
git merge --continue
```



### Step 8: Verify the history

```
git log --graph --oneline --decorate --all
```



You should see the merge commit connecting the two branch histories.

# 16\. Practical exercise 2: Resolve conflicts in VS Code

Repeat the first exercise or create another repository.

After the merge conflict occurs\:

1. Open the repository in VS Code.
2. Open the conflicting file.
3. Find the highlighted conflict section.
4. Review Current Change and Incoming Change.
5. Select the appropriate option or edit the code manually.
6. Save the file.
7. Open the Source Control panel.
8. Stage the resolved file.
9. Complete the merge commit.

You can also verify from the terminal\:

```
git status
git diff --check
git diff --cached
```



`git diff --check` helps detect whitespace errors, including conflict markers that remain in the staged changes in common cases.

Then complete the merge\:

```
git merge --continue
```



# 17\. Useful commands — Merge conflict reference

| Command | Purpose |
|--------|--------|
| `git status` | Identify conflicted files |
| `git diff` | Inspect unresolved changes |
| `git diff --cc` | View combined conflict diff |
| `git ls-files -u` | Inspect unmerged index entries |
| `git show :1:file` | Show base version |
| `git show :2:file` | Show current version |
| `git show :3:file` | Show incoming version |
| `git diff --ours file` | Compare current side with working tree |
| `git diff --theirs file` | Compare incoming side with working tree |
| `git checkout --ours file` | Replace working file with current side |
| `git checkout --theirs file` | Replace working file with incoming side |
| `git restore --ours -- file` | Restore current side |
| `git restore --theirs -- file` | Restore incoming side |
| `git add file` | Mark resolved file as staged |
| `git merge --continue` | Complete the merge |
| `git merge --abort` | Abort the merge |

# 18\. Common merge conflict mistakes

| Mistake | Why it is a problem |
|--------|--------|
| Keeping conflict markers in the final file | They are not valid Git resolution markers anymore and may break code |
| Accepting incoming changes blindly | Important current-branch logic may be lost |
| Accepting current changes blindly | Important feature changes may be lost |
| Forgetting to stage resolved files | Git still considers the paths unmerged |
| Not running tests | A conflict-free merge can still introduce application bugs |
| Using `--ours` or `--theirs` without checking | The entire file may be replaced |
| Aborting without understanding the state | Uncommitted changes may be affected |
| Confusing ours with main permanently | Ours depends on the current merge direction |

---

# 19\. Merge conflict interview questions

**Q1. What is a merge conflict?**

A merge conflict occurs when Git cannot automatically reconcile changes from different branches.

**Q2. What are conflict markers?**

They are special markers inserted into conflicting files\:

```
<<<<<<<
=======
>>>>>>>
```



They identify the conflicting versions.

**Q3. What does `HEAD` mean in a conflict?**

It represents the current checked-out commit, usually through the current branch.

**Q4. What is the difference between ours and theirs?**

- Ours: Current branch's version.
- Theirs: Incoming branch's version.

Their meanings depend on merge direction.

**Q5. How do you resolve a conflict manually?**

Edit the affected file, remove conflict markers, keep the correct code, stage the resolved file, and complete the merge.

**Q6. How do you resolve a conflict using VS Code?**

Use its conflict editor to accept current changes, incoming changes, both changes, or manually edit the final result.

**Q7. What does `git checkout --ours app.js` do during a merge conflict?**

It replaces the working-tree version of `app.js` with the current side's version.

**Q8. What does `git checkout --theirs app.js` do?**

It replaces the working-tree version with the incoming side's version.

**Q9. What are the three unmerged index stages?**

- Stage 1: Base.
- Stage 2: Ours.
- Stage 3: Theirs.

**Q10. What does `git ls-files -u` do?**

It lists unmerged index entries, including their stages and object IDs.

**Q11. How do you continue a merge after resolving conflicts?**

```
git add .
git merge --continue
```



**Q12. How do you cancel an in-progress merge?**

```
git merge --abort
```



**Q13. Does every merge conflict involve the same line?**

No. Conflicts can also involve file deletion, renaming, and other structural changes.

**Q14. Can Git automatically merge changes in the same file?**

Yes. If changes are in non-overlapping regions, Git can often combine them automatically.

**Q15. What is a modify/delete conflict?**

It occurs when one branch modifies a file while another branch deletes that file.

**Q16. Why should you run tests after resolving conflicts?**

Because a technically successful merge does not guarantee that the combined application logic is correct.

# 20\. Knowledge check

**Phase 13 quiz** / answered

[Submit answers] [Reset]

# 21\. Phase 13 final revision

| Topic | Important point |
|--------|--------|
| Merge conflict | Git cannot automatically combine changes |
| Conflict markers | `<<<<<<<`, `=======`, `>>>>>>>` |
| Ours | Current branch's version |
| Theirs | Incoming branch's version |
| Base | Common ancestor's version |
| Stage 1 | Base |
| Stage 2 | Ours |
| Stage 3 | Theirs |
| Stage 0 | Resolved index entry |
| `git ls-files -u` | Inspect unresolved index entries |
| `git merge --continue` | Complete merge |
| `git merge --abort` | Cancel merge |
| `git checkout --ours` | Choose current side |
| `git checkout --theirs` | Choose incoming side |
| `git add` | Mark resolved file as staged |

---

**Phase 13 complete — Merge Conflicts (Advanced)**

### Roadmap progress

**Completed phases**

# 13 / 100

13% of your complete Git, GitHub, and GitLab roadmap.

### Next: Phase 14 — Git Reset

In Phase 14, we will cover\:

1. What is `git reset`?
2. Understanding `--soft`, `--mixed`, and `--hard`\.
3. Understanding HEAD movement.
4. Resetting commits.
5. Resetting the staging area.
6. Resetting files to previous versions.
7. Understanding `HEAD~1`, `HEAD~2`, and commit references.
8. Recovering from accidental resets.
9. Real-world reset scenarios.
10. Important warnings about rewriting Git history.

[Continue to Phase 14]