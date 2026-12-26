# Git Workflow and Architecture – Complete Guide

## 1. Introduction

Git is a distributed version control system used to track changes in files and manage software development.

Git architecture explains how Git stores data, tracks changes, manages commits, and connects local repositories with remote repositories.

Understanding Git workflow and architecture helps developers work efficiently and manage projects safely.

## 2. What Is Git Workflow?

Git workflow is a sequence of steps followed by developers to manage project changes.

A basic Git workflow includes:

1. Create or clone a repository.
2. Modify project files.
3. Check the changes.
4. Stage the required changes.
5. Commit the changes.
6. Push commits to a remote repository.

### Basic Workflow Diagram

```text
        Create / Clone Repository
                  |
                  v
          Working Directory
                  |
                  v
             git add
                  |
                  v
           Staging Area
                  |
                  v
            git commit
                  |
                  v
          Local Repository
                  |
                  v
             git push
                  |
                  v
         Remote Repository
```

## 3. Three Main Areas of Git

Git mainly works with three areas:

### 3.1 Working Directory

The working directory contains the project files that developers can view and modify.

Examples:
- Creating a new file.
- Editing an existing file.
- Deleting a file.

### 3.2 Staging Area

The staging area stores changes selected for the next commit.

The `git add` command moves changes from the working directory to the staging area.

Example:

```bash
git add index.html
```

### 3.3 Git Repository

The Git repository stores committed project history and related Git objects.

The `git commit` command saves staged changes as a commit.

Example:

```bash
git commit -m "Add homepage"
```

## 4. Git's Three Main States

Files in Git can be in different states.

### 4.1 Modified

A tracked file has been changed, but the changes have not been staged.

### 4.2 Staged

The changes have been added to the staging area and are ready for a commit.

### 4.3 Committed

The changes have been saved in the local repository as a commit.

### State Transition Diagram

```text
       Modified
           |
           | git add
           v
         Staged
           |
           | git commit
           v
        Committed
```

## 5. Git Architecture

Git uses a distributed architecture.

Every developer can have a complete local copy of the repository, including its commit history.

### Main Components

1. Working Directory
2. Staging Area (Index)
3. Local Repository
4. Remote Repository

### Architecture Diagram

```text
+---------------------------+
|      Working Directory    |
|                           |
|       Project Files       |
+---------------------------+
              |
              | git add
              v
+---------------------------+
|       Staging Area        |
|          Index            |
+---------------------------+
              |
              | git commit
              v
+---------------------------+
|      Local Repository     |
|                           |
|    Commits and History    |
+---------------------------+
              |
              | git push
              v
+---------------------------+
|      Remote Repository    |
|                           |
|       Shared History      |
+---------------------------+
```

## 6. Git vs GitHub

Git and GitHub are related but different.

| Git | GitHub |
|---|---|
| Version control system | Online code hosting platform |
| Works locally | Provides remote repository hosting |
| Tracks file changes | Hosts and manages Git repositories |
| Supports commits and branches | Supports pull requests and issues |
| Open-source software | Microsoft-owned platform |

Git can be used without GitHub. GitHub uses Git to provide collaboration features.

## 7. Git Internal Structure

A Git repository contains a hidden `.git` directory.

This directory stores the information Git needs to manage repository history and configuration.

To view hidden files in PowerShell:

```powershell
Get-ChildItem -Force
```

To list the `.git` directory contents:

```powershell
Get-ChildItem .git
```

**Important:** Do not manually delete or modify internal Git files unless you understand their purpose.

## 8. Important Git Objects

Git stores repository information using four main object types.

### 8.1 Blob Object

A Blob stores the contents of a file.

It does not store the filename or directory structure.

### 8.2 Tree Object

A Tree stores directory information and connects filenames with their corresponding Git objects.

It represents the structure of files and directories.

### 8.3 Commit Object

A Commit represents a snapshot of the project history.

It contains information such as:

- A reference to a tree.
- Parent commit information, when applicable.
- Author information.
- Committer information.
- Commit message.

### 8.4 Tag Object

An annotated Tag object stores information about a tagged Git object, commonly a commit.

Tags are useful for marking releases and important project versions.

### Git Object Relationship

```text
           Commit Object
                 |
                 v
             Tree Object
              /      \
             v        v
         Blob       Tree
          |           |
        File       Directory
                      |
                      v
                    Blob
```

## 9. What Is HEAD in Git?

HEAD is a reference that identifies the current checkout position.

Normally, HEAD points to the current branch, which in turn points to the latest commit on that branch.

Example:

```bash
git status
```

To view the current HEAD reference:

```bash
git symbolic-ref HEAD
```

To view the commit identified by HEAD:

```bash
git rev-parse HEAD
```

**Detached HEAD:** A state in which HEAD points directly to a commit instead of a branch.

## 10. What Is the Git Index?

The Git Index is another name for the staging area.

It stores information about the content prepared for the next commit.

The `git add` command updates the index.

Example:

```bash
git add .
```

To inspect staged changes:

```bash
git diff --staged
```

## 11. Understanding the .git Directory

The `.git` directory contains Git's internal repository data.

Some important entries include:

| Entry | Purpose |
|---|---|
| `HEAD` | Identifies the current checkout position |
| `config` | Stores repository-specific configuration |
| `objects/` | Stores Git objects |
| `refs/` | Stores references such as branches and tags |
| `index` | Stores staging area information |
| `logs/` | Stores reference update history |

The exact internal layout may vary depending on the repository and Git version.

## 12. Local and Remote Repositories

### Local Repository

A repository stored on the developer's computer.

Developers can create commits and branches locally.

### Remote Repository

A repository hosted on another computer or service, such as GitHub.

It allows developers to share project history and collaborate.

### Common Remote Commands

**Display remote repositories:**

```bash
git remote -v
```

**Download remote updates:**

```bash
git fetch origin
```

**Download and integrate updates:**

```bash
git pull origin main
```

**Upload local commits:**

```bash
git push origin main
```

## 13. Distributed Version Control System

Git is a Distributed Version Control System (DVCS).

In a distributed system:

- Each developer has a local repository.
- Developers can work without a continuous internet connection.
- Local commits can be created independently.
- Changes can be shared through remote repositories.
- Repository history is available locally.

## 14. Git Workflow in a Real Project

Consider a developer working on a website.

### Step 1: Create a Project Folder

```bash
mkdir website-project
cd website-project
```

### Step 2: Initialize Git

```bash
git init
```

### Step 3: Create a File

Create an `index.html` file in the project folder.

### Step 4: Check Status

```bash
git status
```

### Step 5: Stage the File

```bash
git add index.html
```

### Step 6: Commit the File

```bash
git commit -m "Add initial homepage"
```

### Step 7: Create a Branch

```bash
git switch -c feature-about
```

### Step 8: Make Changes

Edit the project files and save them.

### Step 9: Stage and Commit

```bash
git add .
git commit -m "Add about section"
```

### Step 10: Connect to a Remote Repository

Create an empty repository on GitHub, then connect it:

```bash
git remote add origin repository-url
```

### Step 11: Push the Branch

```bash
git push -u origin feature-about
```

This uploads the branch to the remote repository.

## 15. Git Branching Workflow

Branching allows developers to work on different features independently.

Example:

```text
             main
              |
              v
           Commit A
              |
              v
           Commit B
              |
              +----------------+
              |                |
              v                v
         feature-login    feature-about
              |                |
              v                v
         Login Work       About Work
              |                |
              +-------+--------+
                      |
                      v
                    Merge
                      |
                      v
                     main
```

Useful commands:

```bash
git branch
git switch -c feature-name
git switch main
git merge feature-name
```

## 16. Git Merge and Merge Conflicts

A merge combines changes from different branches.

Example:

```bash
git switch main
git merge feature-name
```

A merge conflict occurs when Git cannot automatically combine certain changes.

### Steps to Resolve a Conflict

1. Check the repository status.
2. Open the conflicting files.
3. Review the conflicting sections.
4. Decide which changes should remain.
5. Remove the conflict markers.
6. Save the corrected files.
7. Stage the resolved files.
8. Complete the merge if required.

```bash
git status
git add filename.txt
git commit
```

## 17. Git Fetch vs Git Pull

| Git Fetch | Git Pull |
|---|---|
| Downloads remote updates | Downloads and integrates remote updates |
| Does not update the current branch with those changes by itself | Integrates changes into the current branch |
| Useful for reviewing remote updates first | Useful for updating the current branch |

Examples:

```bash
git fetch origin
```

```bash
git pull origin main
```

## 18. Git Workflow Best Practices

- Check `git status` before important operations.
- Make small and meaningful commits.
- Use descriptive commit messages.
- Create branches for new features.
- Review changes before committing.
- Fetch remote changes regularly.
- Avoid committing sensitive information.
- Keep documentation updated.
- Understand destructive commands before using them.
- Resolve merge conflicts carefully.

## 19. Common Git Workflow Problems

### Problem 1: Changes Are Not Staged

**Reason:** Files were modified but not added to the staging area.

**Solution:**

```bash
git status
git add filename.txt
```

### Problem 2: Push Is Rejected

**Reason:** The remote branch may contain commits missing from the local branch.

**Solution:** Fetch and inspect the remote updates. Integrate them appropriately before pushing.

```bash
git fetch origin
git pull --rebase origin main
```

Resolve any conflicts before continuing.

### Problem 3: Wrong Branch Selected

**Solution:**

```bash
git branch
git switch main
```

### Problem 4: Merge Conflict

**Solution:** Review the conflicting files, resolve the changes, stage the corrected files, and complete the merge.

## 20. Practical Exercises

Complete these exercises using a test repository.

1. Create a new Git repository.
2. Create three text files.
3. Check the working directory status.
4. Stage one file.
5. Inspect staged changes.
6. Create your first commit.
7. Modify an existing file.
8. Compare changes using `git diff`.
9. Create a new branch.
10. Make a commit on the new branch.
11. Merge the new branch into the main branch.
12. View the commit history.
13. Inspect the HEAD reference.
14. Connect a remote repository.
15. Push your commits to GitHub.

## 21. Git Workflow and Architecture Interview Questions

**Q1. What is Git?**

Git is a distributed version control system used to track changes in files.

**Q2. What are the three main areas of Git?**

Working Directory, Staging Area, and Git Repository.

**Q3. What is a working directory?**

It is the directory containing project files that developers can modify.

**Q4. What is the staging area?**

It is the intermediate area where changes are prepared for the next commit.

**Q5. What is a commit?**

A commit records a snapshot of the project at a particular point in its history.

**Q6. What is HEAD?**

HEAD identifies the current checkout position in the repository.

**Q7. What is a Blob object?**

A Blob stores file content in Git.

**Q8. What is a Tree object?**

A Tree represents directory structure and references files and subdirectories.

**Q9. What is a Commit object?**

A Commit records a project snapshot and related history information.

**Q10. What is a Tag object?**

An annotated Tag object stores information about a tagged Git object.

**Q11. What is the Git Index?**

The Git Index is the staging area used to prepare changes for a commit.

**Q12. What is the .git directory?**

It is the hidden directory that stores Git repository data and configuration.

**Q13. Why is Git called a distributed version control system?**

Because each developer can maintain a complete local repository with project history.

**Q14. What is the difference between Git and GitHub?**

Git is a version control system, while GitHub is an online platform for hosting Git repositories and collaboration.

**Q15. What is a merge conflict?**

A merge conflict occurs when Git cannot automatically combine certain changes.

## 22. Conclusion

Git workflow and architecture explain how Git manages files, staging, commits, branches, and repository history.

Understanding the Working Directory, Staging Area, Git Objects, HEAD, and Remote Repository helps developers use Git effectively.

Regular practice makes it easier to manage real-world software projects.

**Next Module:** Git Branching and Merging.

---

**Learn. Practice. Build. Contribute.**