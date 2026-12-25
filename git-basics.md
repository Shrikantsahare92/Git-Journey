Git Basics – Installation, Configuration and Essential Commands

1. What is Git?

Git is a Distributed Version Control System used to track changes in files and manage software development projects.

2. Installing Git

Git can be installed on Windows, macOS and Linux.

Official website: https://git-scm.com/

After installation, verify Git using:

git --version

This command displays the installed Git version.

3. Initial Git Configuration

Set Username

git config --global user.name "Your Name"

Set Email

git config --global user.email "your-email@example.com"

Check Username

git config user.name

Check Email

git config user.email

Display All Configuration

git config --list

The "--global" option applies settings to all repositories for the current user.

4. Creating a Git Repository

Initialize Git

git init

Initializes a new Git repository in the current directory.

Check Repository Status

git status

Shows modified, untracked and staged files.

5. Adding Files to Staging

Add One File

git add filename

Add Multiple Files

git add file1 file2

Add All Changes

git add .

Adds new and modified files from the current directory and its subdirectories.

6. Creating Commits

Create a Commit

git commit -m "Your commit message"

A commit saves the staged changes in the local repository history.

View Commit History

git log

Compact Commit History

git log --oneline

View Recent Commits

git log -5 --oneline

7. Checking Changes

Show Unstaged Changes

git diff

Show Staged Changes

git diff --staged

Show a Specific Commit

git show commit-id

8. Working with Files

Check Files

git status

Remove a Tracked File

git rm filename

Rename a Tracked File

git mv old-name new-name

9. Understanding the Three Main Areas

1. Working Directory – Where files are created and modified.
2. Staging Area – Where selected changes are prepared for a commit.
3. Repository – Where commits and project history are stored.

10. Basic Git Workflow

git init
git status
git add .
git commit -m "Initial commit"
git log --oneline

11. Useful Git Commands Reference

Command| Purpose
git --version| Check Git version
git init| Initialize repository
git status| Check status
git add| Stage changes
git commit| Save changes
git log| View history
git diff| Compare changes
git show| View commit details
git config| Manage configuration
git rm| Remove tracked file
git mv| Rename or move tracked file

12. Important Notes

- Always check "git status" before committing.
- Write meaningful commit messages.
- Review changes before staging them.
- Do not commit passwords or secret keys.
- Use ".gitignore" to exclude unnecessary files.
- Remember that a commit is initially stored locally, not automatically uploaded to GitHub.

13. Summary

Git Basics introduces the essential commands required to create repositories, configure Git, track changes, stage files and save commits.

These commands form the foundation of everyday Git usage.

---

Next Topic: Git Workflow and Git Architecture.