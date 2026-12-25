Git Commands Reference – Complete Guide

1. Introduction

Git commands are instructions used to manage files, track changes, create commits, work with branches, and collaborate with other developers.

This guide covers the most important Git commands with practical examples.

2. Git Initialization

git init

Definition: Creates a new Git repository in the current directory.

Syntax:

git init

Example:

mkdir my-project
cd my-project
git init

Expected output:

Initialized empty Git repository

Use: Start tracking a project with Git.

3. Check Repository Status

git status

Definition: Displays the current state of the working directory and staging area.

Syntax:

git status

It helps identify:

- Modified files.
- New untracked files.
- Staged changes.
- Uncommitted changes.
- Current branch information.

4. Add Files to the Staging Area

git add

Definition: Adds file changes to the staging area.

Add one file:

git add filename.txt

Add multiple files:

git add file1.txt file2.txt

Add all changes:

git add .

Stage all changes, including deletions:

git add -A

Use: Select changes that should be included in the next commit.

5. Save Changes with Commit

git commit

Definition: Saves staged changes as a new commit in the repository history.

Syntax:

git commit -m "Commit message"

Example:

git commit -m "Add project documentation"

A good commit message should explain what changed.

6. View Commit History

git log

Definition: Displays the history of commits.

Basic command:

git log

Short format:

git log --oneline

Show the latest five commits:

git log -5

Show commits with file changes:

git log --stat

Use: Understand the development history of a project.

7. Compare Changes

git diff

Definition: Shows differences between versions of files.

Show unstaged changes:

git diff

Show staged changes:

git diff --staged

Compare two branches:

git diff main development

Use: Review modifications before committing.

8. Display Commit Information

git show

Definition: Displays information about a particular commit.

Syntax:

git show

Show a specific commit:

git show commit-id

Use: Inspect the changes introduced by a commit.

9. Remove Files

git rm

Definition: Removes a tracked file from the working directory and stages its deletion.

Syntax:

git rm filename.txt

Use: Remove files from a repository.

10. Rename or Move Files

git mv

Definition: Renames or moves a tracked file.

Syntax:

git mv old-name.txt new-name.txt

Example:

git mv notes.txt documentation.md

Use: Organize project files while tracking the change.

11. Restore Files

git restore

Definition: Restores file content to a previous state.

Discard unstaged changes in a file:

git restore filename.txt

Unstage a file without deleting its changes:

git restore --staged filename.txt

Important: Restoring a file can permanently discard uncommitted work. Review your changes before using this command.

12. Reset Changes

git reset

Definition: Moves the current branch pointer to another commit and can change the staging area.

Unstage a file while keeping its working-directory changes:

git reset filename.txt

Move the current branch back by one commit while keeping changes staged:

git reset --soft HEAD~1

Move back one commit and unstage changes:

git reset --mixed HEAD~1

Discard changes in the working directory as well:

git reset --hard HEAD~1

Warning: "--hard" can permanently discard uncommitted changes. Use it only when you understand the consequences.

13. Undo a Commit Safely

git revert

Definition: Creates a new commit that reverses the changes introduced by an earlier commit.

Syntax:

git revert commit-id

Use: Undo an earlier commit without rewriting the existing commit history.

14. Branch Commands

List branches:

git branch

Create a branch:

git branch feature-name

Switch branches:

git switch feature-name

Create and switch to a new branch:

git switch -c feature-name

Delete a merged local branch:

git branch -d feature-name

Use: Develop features separately without directly changing the main branch.

15. Merge Branches

git merge

Definition: Combines changes from another branch into the current branch.

Example:

git switch main
git merge development

Use: Integrate completed work from another branch.

16. Remote Repository Commands

git remote

Display configured remote repositories:

git remote -v

Add a remote:

git remote add origin repository-url

Change a remote URL:

git remote set-url origin repository-url

git fetch

Downloads remote updates without merging them into the current branch.

git fetch origin

git pull

Fetches and integrates changes from a remote branch.

git pull origin main

git push

Uploads local commits to a remote repository.

git push origin main

17. Clone a Repository

git clone

Definition: Creates a local copy of an existing remote repository.

Syntax:

git clone repository-url

Example:

git clone https://github.com/username/project.git

Use: Download an existing project to your computer.

18. Stash Temporary Changes

git stash

Definition: Temporarily stores uncommitted changes so you can work on something else.

Save changes:

git stash

View saved stashes:

git stash list

Apply the latest stash and keep it in the stash list:

git stash apply

Apply and remove the latest stash:

git stash pop

Use: Temporarily set aside unfinished work.

19. Search in Git History

git grep

Search for text in tracked files:

git grep "search-text"

git blame

Show who last modified each line of a file:

git blame filename.txt

Use: Find code references and understand file history.

20. Git Configuration Commands

Display configuration:

git config --list

Set username:

git config --global user.name "Your Name"

Set email:

git config --global user.email "your-email@example.com"

21. Complete Basic Git Workflow

The following commands represent a common workflow for updating a project.

git status
git add .
git status
git commit -m "Update project files"
git log --oneline
git push origin main

Explanation:

1. Check the repository status.
2. Stage the required changes.
3. Verify the staged changes.
4. Create a commit.
5. Review commit history.
6. Push commits to GitHub.

22. Common Git Mistakes

Mistake 1: Forgetting to add files

Problem: Changes are not included in the commit.

Solution:

git add .

Mistake 2: Committing without a message

Problem: Git may reject a commit if no message is provided.

Solution:

git commit -m "Describe your changes"

Mistake 3: Wrong branch

Problem: Changes are committed to an unintended branch.

Solution:

git branch
git switch main

Mistake 4: Push rejected

Problem: The remote branch contains commits that are not present locally.

Solution: Inspect the situation, then integrate the remote changes safely before pushing.

git fetch origin
git pull --rebase origin main

Resolve any conflicts before continuing.

Mistake 5: Wrong remote URL

Problem: Git cannot find the intended remote repository.

Solution:

git remote -v

Check and correct the URL if necessary.

23. Practical Exercises

Complete these exercises in a test repository:

1. Initialize a new Git repository.
2. Create two text files.
3. Check the repository status.
4. Stage one file.
5. Commit the staged file.
6. Modify the second file.
7. Compare changes using "git diff".
8. Create a new branch.
9. Switch between branches.
10. Merge a branch into main.
11. View the commit history.
12. Clone a public practice repository.

24. Interview Questions

Q1. What does git init do?

It initializes a new Git repository.

Q2. What is the purpose of git add?

It stages changes for the next commit.

Q3. What does git commit do?

It saves staged changes in the repository history.

Q4. What is the difference between git fetch and git pull?

Fetch downloads remote updates. Pull downloads and integrates remote changes.

Q5. What is git clone?

It creates a local copy of a remote repository.

Q6. What is git stash?

It temporarily stores uncommitted changes.

Q7. What is git revert?

It creates a new commit that reverses an earlier commit.

Q8. What is git reset?

It moves the current branch pointer and can change the staging area and working directory.

Q9. What is git diff?

It displays differences between file versions.

Q10. What is git log?

It displays commit history.

Q11. What is the difference between git restore and git reset?

Restore is mainly used to restore file content or unstage changes. Reset moves the current branch pointer and can also modify the staging area and working directory.

Q12. What is git merge?

It combines changes from different branches.

25. Summary

In this module, we learned important Git commands for repository initialization, staging, committing, history, comparison, branching, merging, remote repositories, and undoing changes.

These commands are essential for everyday software development.

Next Module: Git Workflow and Architecture.

---

Learn. Practice. Build. Contribute.