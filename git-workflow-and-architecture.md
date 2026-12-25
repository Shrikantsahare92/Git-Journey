Git Workflow and Architecture – Complete Guide

1. Introduction

Git is a distributed version control system that helps developers track changes, manage project history, and collaborate with other developers.

Git architecture explains how files move through different areas during the development process.

Understanding Git workflow is important for using Git effectively.

2. Git Architecture

Git mainly works with three important areas:

1. Working Directory
2. Staging Area
3. Local Repository

A remote repository is commonly used to share project history with other developers.

Git Architecture Diagram

       Working Directory
               |
               | git add
               v
         Staging Area
               |
               | git commit
               v
        Local Repository
               |
               | git push
               v
       Remote Repository
               |
               | git fetch / pull
               v
        Local Repository

3. Working Directory

Definition: The working directory is the folder where project files are created, edited, and deleted.

Important points:

- It contains the project's working files.
- Developers make changes here.
- New files are initially untracked.
- Modified files are not automatically committed.

Example:

git status

This command displays the current working directory status.

4. Staging Area

Definition: The staging area is an intermediate area where changes are prepared before committing.

Important points:

- It contains selected changes.
- Developers can review changes before committing.
- It helps create organized commits.
- Changes are added using "git add".

Example:

git add filename.txt

Stage all changes:

git add -A

Review staged changes:

git diff --staged

5. Local Repository

Definition: The local repository stores committed project history on the developer's computer.

Important points:

- It stores commit information.
- It maintains project history.
- It supports branching and merging.
- Commits can be viewed using Git commands.

Example:

git commit -m "Add new feature"

View commit history:

git log --oneline

6. Remote Repository

Definition: A remote repository is a version of the project hosted on a server or online platform such as GitHub.

Important points:

- It allows developers to share code.
- It supports team collaboration.
- It stores shared project history.
- It allows developers to upload and download commits.

Example:

git remote -v

Upload commits:

git push origin main

Download and integrate updates:

git pull origin main

7. Git's Three Main File States

Git uses three important file states.

1. Modified

A tracked file has been changed but the changes are not yet staged.

2. Staged

The changes have been selected for the next commit.

3. Committed

The changes have been saved in the local repository.

State Diagram

Modified
   |
   | git add
   v
Staged
   |
   | git commit
   v
Committed

8. Understanding HEAD

Definition: HEAD is a reference that normally points to the currently checked-out commit or branch.

Important points:

- It identifies the current position in the repository history.
- It normally follows the current branch.
- It changes when switching branches or checking out commits.

Command:

git log --oneline

Show the current HEAD reference:

git show HEAD

9. Understanding the .git Directory

When a repository is initialized, Git creates a hidden ".git" directory.

It stores important internal repository information.

It includes:

- Commit objects.
- Branch references.
- Configuration.
- Repository metadata.
- Other information needed to manage project history.

Command to initialize a repository:

git init

To view hidden files in PowerShell:

Get-ChildItem -Force

Important: Do not manually delete or modify the ".git" directory unless you intentionally want to remove the repository's Git metadata.

10. Complete Git Workflow

A common Git workflow follows these steps:

Step 1: Create or open a project

mkdir demo-project
cd demo-project

Step 2: Initialize Git

git init

Step 3: Create a file

echo "Hello Git" > hello.txt

Step 4: Check repository status

git status

Step 5: Stage the file

git add hello.txt

Step 6: Review staged changes

git diff --staged

Step 7: Commit changes

git commit -m "Add hello file"

Step 8: View commit history

git log --oneline

These steps demonstrate the basic local Git workflow.

11. Difference Between Git and GitHub

Git| GitHub
Version control system| Online code hosting platform
Works locally| Provides remote hosting
Tracks file changes| Hosts Git repositories
Supports commits| Supports collaboration
Supports branching| Provides pull requests

12. Git Workflow Commands Reference

Command| Purpose
"git init"| Initialize repository
"git status"| Check repository status
"git add"| Stage changes
"git diff"| Compare unstaged changes
"git commit"| Save staged changes
"git log"| View commit history
"git show"| Display commit details
"git fetch"| Download remote updates
"git pull"| Download and integrate updates
"git push"| Upload local commits

13. Common Workflow Mistakes

Mistake 1: Forgetting to stage changes

Problem: Modified files are not included in the intended commit.

Solution:

git add filename.txt

Mistake 2: Committing without checking changes

Problem: Unwanted modifications may be included.

Solution:

git status
git diff --staged

Mistake 3: Confusing local and remote repositories

Problem: Developers may think that a local commit is automatically uploaded to GitHub.

Solution: Use "git push" to upload local commits.

Mistake 4: Deleting the .git directory

Problem: Git repository metadata and local history become unavailable in that directory.

Solution: Avoid deleting ".git" unless you intentionally want to remove Git tracking.

14. Practical Exercises

Complete these exercises in a separate practice repository:

1. Create a new project folder.
2. Initialize Git using "git init".
3. Create a text file.
4. Check its status.
5. Add the file to the staging area.
6. Review changes using "git diff --staged".
7. Commit the changes.
8. View the commit history.
9. Modify the file and repeat the workflow.
10. Explain the difference between Working Directory, Staging Area, and Local Repository.

15. Interview Questions

Q1. What is Git architecture?

Git architecture describes how Git manages changes through different areas of a repository.

Q2. What is a Working Directory?

It is the folder where developers create and modify project files.

Q3. What is a Staging Area?

It is an intermediate area where changes are prepared before committing.

Q4. What is a Local Repository?

It stores committed project history on the local computer.

Q5. What is a Remote Repository?

It is a repository hosted on a remote server or online platform.

Q6. What are the three main file states in Git?

Modified, Staged, and Committed.

Q7. What is HEAD in Git?

HEAD is a reference to the currently checked-out commit or branch.

Q8. What is the purpose of the .git directory?

It stores Git repository metadata and version history information.

Q9. What is the difference between git add and git commit?

Git add stages changes, while git commit saves staged changes in the repository history.

Q10. What is the purpose of git push?

It uploads local commits to a remote repository.

16. Summary

In this module, we learned Git architecture, the Working Directory, Staging Area, Local Repository, Remote Repository, file states, HEAD, and the complete Git workflow.

These concepts explain how Git tracks and manages project changes.

Next Module: Git Branching and Merging.

---

Learn. Practice. Build. Contribute.