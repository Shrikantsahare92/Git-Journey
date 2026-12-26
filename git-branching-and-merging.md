# Git Branching and Merging – Complete Guide

## 1. Introduction

Branching and merging are important features of Git.

Branching allows developers to work on different features independently without directly modifying the main branch.

Merging combines changes from different branches.

## 2. What Is a Git Branch?

A branch is a movable reference to a commit.

The default branch is commonly named `main`.

Developers create branches to:
- Develop new features.
- Fix bugs.
- Test changes.
- Experiment with ideas.
- Work independently.

## 3. Why Is Branching Important?

- Supports parallel development.
- Keeps the main branch organized.
- Makes collaboration easier.
- Helps isolate new features.
- Allows developers to experiment safely.

## 4. List Branches

Display local branches:

```bash
git branch
```

Display all branches:

```bash
git branch -a
```

Display remote branches:

```bash
git branch -r
```

## 5. Create a Branch

Use `git branch` to create a new branch.

```bash
git branch feature-login
```

This creates the branch but does not switch to it.

## 6. Switch Between Branches

Use `git switch` to change the current branch.

```bash
git switch feature-login
```

Older alternative:

```bash
git checkout feature-login
```

## 7. Create and Switch to a Branch

Use:

```bash
git switch -c feature-login
```

This creates a new branch and switches to it.

Older alternative:

```bash
git checkout -b feature-login
```

## 8. Rename a Branch

Rename the current branch:

```bash
git branch -m new-branch-name
```

Rename another local branch:

```bash
git branch -m old-name new-name
```

## 9. Delete a Branch

Delete a merged local branch:

```bash
git branch -d feature-login
```

Force-delete a local branch:

```bash
git branch -D feature-login
```

**Warning:** Force deletion can discard branch commits that have not been merged. Check the branch before using `-D`.

## 10. Understanding Branch Workflow

Example:

```text
             main
              |
           Commit A
              |
           Commit B
              |
        Create Branch
              |
        feature-login
              |
           Commit C
              |
           Commit D
```

The feature branch can receive commits independently of `main`.

## 11. What Is Git Merge?

Merging combines changes from one branch into another.

The branch currently checked out receives the changes.

Example:

```bash
git switch main
git merge feature-login
```

This merges `feature-login` into `main`.

## 12. Types of Merge

### Fast-Forward Merge

A fast-forward merge happens when the target branch can simply move forward because it has no separate new commits.

```bash
git switch main
git merge feature-login
```

### Three-Way Merge

A three-way merge combines branch histories using a common ancestor and the latest commits from both branches.

It may create a merge commit.

```bash
git switch main
git merge feature-login
```

### No-Fast-Forward Merge

This option creates a merge commit even when a fast-forward merge is possible.

```bash
git merge --no-ff feature-login
```

## 13. Merge Conflict

A merge conflict occurs when Git cannot automatically combine changes.

Common reasons:
- Two branches modify the same lines.
- One branch deletes a file that another branch modifies.
- Different changes affect overlapping sections.

## 14. How to Resolve Merge Conflicts

1. Run `git status`.
2. Identify conflicting files.
3. Open the files in an editor.
4. Review both versions.
5. Decide which content should remain.
6. Remove conflict markers.
7. Save the corrected files.
8. Stage resolved files.
9. Complete the merge if required.

Example conflict markers:

```text
<<<<<<< HEAD
Content from the current branch
=======
Content from the incoming branch
>>>>>>> feature-login
```

After resolving:

```bash
git add filename.txt
git status
git commit
```

If Git requires a merge commit, the final command completes it.

## 15. Abort a Merge

If a merge is in progress and you want to return to the state before the merge:

```bash
git merge --abort
```

Use this before completing the merge.

## 16. View Branch History

Display a compact graph:

```bash
git log --oneline --graph --all
```

Display branch information:

```bash
git branch -vv
```

Compare two branches:

```bash
git diff main feature-login
```

## 17. Push a New Branch to GitHub

Upload a local branch:

```bash
git push -u origin feature-login
```

The `-u` option sets the upstream branch for future push and pull commands.

Later, you can use:

```bash
git push
```

## 18. Delete a Remote Branch

Delete a remote branch:

```bash
git push origin --delete feature-login
```

**Warning:** This removes the branch from the remote repository. Confirm that the branch is no longer needed before deleting it.

## 19. Git Branching Best Practices

- Keep the main branch stable.
- Use meaningful branch names.
- Create separate branches for features and bug fixes.
- Commit changes regularly.
- Review changes before merging.
- Resolve conflicts carefully.
- Delete unnecessary branches after confirming they are no longer needed.
- Avoid force-deleting branches without checking their commits.

### Example Branch Names

```text
feature-login
feature-dashboard
bugfix-navbar
docs-update
hotfix-payment
```

## 20. Practical Example

Create a practice repository:

```bash
mkdir branching-practice
cd branching-practice
git init
```

Create a file named `README.md`, add some content, then run:

```bash
git add README.md
git commit -m "Add initial README"
```

Create a feature branch:

```bash
git switch -c feature-about
```

Modify the README file and save it.

Commit the changes:

```bash
git add README.md
git commit -m "Add about section"
```

Return to main:

```bash
git switch main
```

Merge the feature branch:

```bash
git merge feature-about
```

View the history:

```bash
git log --oneline --graph --all
```

## 21. Common Branching Mistakes

### Mistake 1: Creating a branch but forgetting to switch

Check the current branch:

```bash
git branch
```

Switch to the required branch:

```bash
git switch feature-login
```

### Mistake 2: Merging into the wrong branch

Check the current branch before merging:

```bash
git branch --show-current
```

### Mistake 3: Deleting an unmerged branch

Review its commits before deletion:

```bash
git log main..feature-login
```

### Mistake 4: Merge conflict

Check the conflicting files:

```bash
git status
```

Resolve them before completing the merge.

## 22. Interview Questions

**Q1. What is a branch in Git?**

A branch is a movable reference to a commit.

**Q2. What is the default Git branch commonly called?**

`main`.

**Q3. Which command creates a branch?**

`git branch branch-name`.

**Q4. Which command switches branches?**

`git switch branch-name`.

**Q5. How do you create and switch to a branch?**

`git switch -c branch-name`.

**Q6. What is merging?**

Merging combines changes from different branches.

**Q7. What is a fast-forward merge?**

It moves the target branch forward when its history allows it without creating a merge commit.

**Q8. What is a merge conflict?**

A situation where Git cannot automatically combine changes.

**Q9. How do you abort a merge?**

`git merge --abort`.

**Q10. How do you delete a local branch?**

`git branch -d branch-name`.

**Q11. How do you delete a remote branch?**

`git push origin --delete branch-name`.

**Q12. What is a three-way merge?**

A merge that uses a common ancestor and the two branch tips to combine changes.

**Q13. What does `git branch -a` display?**

Local branches and remote-tracking branches.

**Q14. How do you push a new branch to GitHub?**

`git push -u origin branch-name`.

**Q15. Why is branching useful?**

It allows independent development without directly changing the main branch.

## 23. Conclusion

Git branching and merging help developers manage parallel development and combine work efficiently.

Understanding branch creation, switching, merging, conflict resolution, and branch deletion is essential for collaborative software development.

**Next Module:** Git Remote Repositories.

---

**Learn. Practice. Build. Contribute.**