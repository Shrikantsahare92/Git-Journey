Git Branching and Merging – Complete Guide

1. Introduction

Branching is one of the most powerful features of Git. It allows developers to work on different features, bug fixes, and experiments without directly changing the main project code.

Merging is the process of combining changes from different branches.

2. What Is a Branch?

Definition: A branch is an independent line of development in a Git repository.

Important points:

- Branches allow parallel development.
- They keep feature development separate.
- They help developers work safely.
- They make collaboration easier.
- They help organize project development.

Example:

git branch

This command displays the local branches.

3. Why Is Branching Important?

Branching is useful because:

1. Developers can work on different features.
2. The main code remains stable during development.
3. Multiple developers can work independently.
4. Bugs can be fixed separately.
5. New ideas can be tested safely.
6. Completed features can be merged into the main project.

4. Understanding Common Branches

Main Branch

The "main" branch generally represents the primary project development line.

Development Branch

The "development" branch is commonly used to integrate ongoing development work before release.

Feature Branch

A feature branch is created to develop a particular feature.

Example:

feature/login
feature/payment
feature/profile

Hotfix Branch

A hotfix branch is used to prepare an urgent fix for a released version.

5. List Branches

Display local branches:

git branch

Display remote branches:

git branch -r

Display all local and remote branches:

git branch -a

The asterisk "*" identifies the currently checked-out branch.

6. Create a New Branch

git branch

Definition: Creates a new branch without switching to it.

Syntax:

git branch branch-name

Example:

git branch development

7. Switch Between Branches

git switch

Definition: Changes the currently checked-out branch.

Syntax:

git switch branch-name

Example:

git switch development

The older command is:

git checkout development

For switching branches, "git switch" is generally clearer.

8. Create and Switch to a Branch

Use "-c" to create a new branch and switch to it.

git switch -c feature-login

This performs two operations:

1. Creates the branch.
2. Switches to the new branch.

9. Rename a Branch

Rename the current branch:

git branch -m new-name

Rename a different local branch:

git branch -m old-name new-name

Example:

git branch -m feature-login feature-authentication

10. Delete a Branch

Delete a branch that has been merged:

git branch -d branch-name

Force-delete a local branch:

git branch -D branch-name

Important: Force deletion can discard branch-only work. Check the branch before deleting it.

11. Understanding Git Merge

Definition: Git merge combines the changes of another branch into the currently checked-out branch.

Example:

git switch main
git merge development

Explanation:

1. Switch to the target branch.
2. Merge the source branch into it.
3. Git combines the changes when possible.

12. Types of Merge

A. Fast-Forward Merge

A fast-forward merge happens when the target branch has not moved forward since the feature branch was created.

Git moves the target branch pointer forward.

Example:

git switch main
git merge feature-login

Diagram:

Before:

A---B  main
     \
      C---D  feature-login

After:

A---B---C---D  main

B. Three-Way Merge

A three-way merge happens when both branches have new commits after they diverged.

Git uses:

- The common ancestor.
- The latest target branch commit.
- The latest source branch commit.

Diagram:

          C---D  feature-login
         /
A---B---E---F    main

Git combines the changes and may create a merge commit.

13. Understanding Merge Conflicts

Definition: A merge conflict occurs when Git cannot automatically combine changes from different branches.

Common causes:

- Two branches modify the same lines.
- One branch deletes a file while another modifies it.
- Different changes overlap in the same section.

Steps to Resolve a Merge Conflict

1. Run the merge command.
2. Check the conflicting files.
3. Open the files in VS Code.
4. Review the conflicting sections.
5. Choose or combine the correct changes.
6. Save the resolved files.
7. Stage the resolved files.
8. Complete the merge commit if Git requires it.

Useful commands:

git status
git diff
git add filename
git commit

14. Understanding Conflict Markers

Git may show conflict markers inside a file:

<<<<<<< HEAD
Current branch changes
=======
Incoming branch changes
>>>>>>> feature-login

Meaning:

- "<<<<<<< HEAD": Starts the current branch section.
- "=======": Separates the two versions.
- ">>>>>>> feature-login": Ends the incoming branch section.

Remove the markers after deciding which content should remain.

15. Abort a Merge

If a merge conflict occurs and you want to cancel the merge:

git merge --abort

This attempts to return the repository to its state before the merge started.

Check the repository status before proceeding.

16. Merge Options

Create a merge commit even when a fast-forward merge is possible:

git merge --no-ff feature-login

Use fast-forward only:

git merge --ff-only feature-login

These options help control how merge history is recorded.

17. Push a New Branch to GitHub

Create and switch to a branch:

git switch -c feature-login

Push it to GitHub:

git push -u origin feature-login

The "-u" option sets the upstream tracking relationship.

After this, you can usually use:

git push

18. Delete a Remote Branch

To delete a remote branch:

git push origin --delete feature-login

This deletes the branch from the remote repository. It does not automatically delete a local branch with the same name.

19. Practical Branching Workflow

A common feature development workflow:

git switch main
git pull origin main
git switch -c feature-login

# Create or modify project files

git status
git add .
git commit -m "Add login feature"
git push -u origin feature-login

After review and approval, the feature can be merged into the main branch through a Pull Request or a local merge.

20. Branching Workflow Diagram

             Main Branch
                  |
                  |
          Create Feature Branch
                  |
                  v
             Feature Branch
                  |
            Write New Code
                  |
             Test Changes
                  |
              Commit
                  |
           Push to GitHub
                  |
            Code Review
                  |
             Pull Request
                  |
                Merge
                  |
                  v
             Main Branch

21. Common Branching Mistakes

Mistake 1: Working on the wrong branch

Solution:

git branch
git switch main

Mistake 2: Creating a branch with an existing name

Solution: Check existing branches first.

git branch -a

Mistake 3: Merging without checking changes

Solution:

git status
git diff

Mistake 4: Deleting an unmerged branch

Solution: Review its commits before deleting it.

git log main..feature-login

Mistake 5: Forgetting to push a new branch

Solution:

git push -u origin feature-login

22. Best Practices

1. Keep the main branch stable.
2. Use meaningful branch names.
3. Create separate branches for features.
4. Commit changes regularly.
5. Test code before merging.
6. Review changes before merging.
7. Resolve conflicts carefully.
8. Delete unnecessary merged branches.
9. Keep branches updated with the target branch.
10. Write clear commit messages.

23. Practical Exercises

Complete these exercises in a separate practice repository:

1. Create a new Git repository.
2. Create a branch named "development".
3. Switch to the development branch.
4. Create a file and commit it.
5. Return to the main branch.
6. Merge the development branch.
7. Create a feature branch.
8. Make a change and commit it.
9. Push the feature branch to GitHub.
10. Open a Pull Request.
11. Practice resolving a merge conflict using sample files.
12. Delete a merged local branch.

24. Interview Questions

Q1. What is branching in Git?

Branching creates separate lines of development in a repository.

Q2. Why is branching important?

It allows developers to work on features independently without directly changing the main code.

Q3. What is the main branch?

It is the primary branch of a project.

Q4. What is a feature branch?

It is a separate branch used to develop a particular feature.

Q5. What is Git merge?

It combines changes from one branch into another.

Q6. What is a fast-forward merge?

It moves the target branch pointer forward when no separate target-branch commits need to be combined.

Q7. What is a three-way merge?

It combines changes using a common ancestor and the latest commits from both branches.

Q8. What is a merge conflict?

It occurs when Git cannot automatically combine changes.

Q9. How do you resolve a merge conflict?

Review conflicting files, choose the correct content, remove conflict markers, stage the resolved files, and complete the merge.

Q10. How do you delete a local branch?

Use "git branch -d branch-name" for a merged branch.

Q11. What is the difference between git switch and git branch?

"git switch" changes the current branch, while "git branch" is used to list, create, rename, or delete branches.

Q12. How do you push a new branch to GitHub?

Use "git push -u origin branch-name".

25. Summary

In this module, we learned Git branching, branch management, switching, merging, merge types, conflict resolution, remote branches, and branching best practices.

Branching and merging are essential for collaborative software development.

Next Module: Remote Repositories and GitHub Connection.

---

Learn. Practice. Build. Contribute.