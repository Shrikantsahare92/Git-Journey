# Git Commands Reference – Complete Guide

## 1. Introduction

Git commands are instructions used to manage files, track changes, create commits, work with branches, and collaborate with other developers.

This guide explains commonly used Git commands with their syntax, examples, and practical use cases.

## 2. Initialize a Repository

### `git init`

**Definition:** Creates a new Git repository in the current directory.

**Syntax:**

```bash
git init
```

**Example:**

```bash
mkdir my-project
cd my-project
git init
```

**Use:** Start tracking a project with Git.

## 3. Check Repository Status

### `git status`

**Definition:** Displays the current state of the working directory and staging area.

**Syntax:**

```bash
git status
```

**Short status:**

```bash
git status --short
```

It helps identify:

- Modified files.
- New untracked files.
- Staged changes.
- Current branch information.

**Use:** Check which files have changed before committing.

## 4. Add Files to the Staging Area

### `git add`

**Definition:** Adds file changes to the staging area.

**Add one file:**

```bash
git add filename.txt
```

**Add multiple files:**

```bash
git add file1.txt file2.txt
```

**Add all changes in the current directory:**

```bash
git add .
```

**Stage all changes in the repository:**

```bash
git add -A
```

**Use:** Select changes that should be included in the next commit.

## 5. Save Changes with Commit

### `git commit`

**Definition:** Saves staged changes as a new commit in repository history.

**Syntax:**

```bash
git commit -m "Commit message"
```

**Example:**

```bash
git commit -m "Add project documentation"
```

**Open the commit message editor:**

```bash
git commit
```

A good commit message should clearly describe the changes.

**Use:** Save a meaningful checkpoint in project history.

## 6. View Commit History

### `git log`

**Definition:** Displays the commit history.

**Basic command:**

```bash
git log
```

**Short format:**

```bash
git log --oneline
```

**Show the latest five commits:**

```bash
git log -5
```

**Show commit statistics:**

```bash
git log --stat
```

**Show history as a graph:**

```bash
git log --oneline --graph --all
```

**Use:** Understand the development history of a project.

## 7. Compare Changes

### `git diff`

**Definition:** Displays differences between file versions.

**Show unstaged changes:**

```bash
git diff
```

**Show staged changes:**

```bash
git diff --staged
```

**Compare two branches:**

```bash
git diff main development
```

**Compare two commits:**

```bash
git diff commit1 commit2
```

**Use:** Review modifications before committing or merging.

## 8. Display Commit Information

### `git show`

**Definition:** Displays information about a commit, including its changes.

**Show the latest commit:**

```bash
git show
```

**Show a specific commit:**

```bash
git show commit-id
```

**Show only the commit summary:**

```bash
git show --stat
```

**Use:** Inspect the changes introduced by a commit.

## 9. Remove Files

### `git rm`

**Definition:** Removes a tracked file from the working directory and stages its deletion.

**Syntax:**

```bash
git rm filename.txt
```

**Remove a file only from Git tracking but keep it locally:**

```bash
git rm --cached filename.txt
```

**Use:** Remove tracked files or stop tracking a file.

**Note:** Check the command carefully before removing files.

## 10. Rename or Move Files

### `git mv`

**Definition:** Renames or moves a tracked file.

**Syntax:**

```bash
git mv old-name.txt new-name.txt
```

**Example:**

```bash
git mv notes.txt documentation.md
```

**Use:** Organize project files while tracking the changes.

## 11. Restore Files

### `git restore`

**Definition:** Restores file content or removes a file from the staging area.

**Discard unstaged changes in a file:**

```bash
git restore filename.txt
```

**Unstage a file while keeping its changes:**

```bash
git restore --staged filename.txt
```

**Restore a file from a specific commit:**

```bash
git restore --source=commit-id filename.txt
```

**Important:** Restoring a file can permanently discard uncommitted work. Review your changes before using this command.

## 12. Reset Changes

### `git reset`

**Definition:** Moves the current branch pointer and can also change the staging area and working directory.

**Unstage a file while keeping its working-directory changes:**

```bash
git reset filename.txt
```

**Move back one commit while keeping changes staged:**

```bash
git reset --soft HEAD~1
```

**Move back one commit and unstage changes:**

```bash
git reset --mixed HEAD~1
```

**Move back one commit and discard affected working-directory changes:**

```bash
git reset --hard HEAD~1
```

**Warning:** `--hard` can permanently discard uncommitted changes. Do not use it unless you understand the consequences and have checked your work.

## 13. Undo a Commit Safely

### `git revert`

**Definition:** Creates a new commit that reverses the changes introduced by an earlier commit.

**Syntax:**

```bash
git revert commit-id
```

**Example:**

```bash
git revert abc1234
```

**Use:** Undo an earlier commit without rewriting existing commit history.

**Note:** This is generally suitable for undoing changes that have already been shared with others.

## 14. Branch Commands

Branches allow developers to work on features independently.

**List local branches:**

```bash
git branch
```

**List all local and remote-tracking branches:**

```bash
git branch -a
```

**Create a branch:**

```bash
git branch feature-name
```

**Switch to an existing branch:**

```bash
git switch feature-name
```

**Create and switch to a new branch:**

```bash
git switch -c feature-name
```

**Rename the current branch:**

```bash
git branch -m new-branch-name
```

**Delete a merged local branch:**

```bash
git branch -d feature-name
```

**Use:** Develop features separately without directly changing the main branch.

## 15. Merge Branches

### `git merge`

**Definition:** Combines changes from another branch into the current branch.

**Example:**

```bash
git switch main
git merge feature-name
```

**Use:** Integrate completed work from another branch.

**If a merge conflict occurs:**

1. Check the conflicting files.
2. Open and resolve the conflicts.
3. Save the corrected files.
4. Stage the resolved files.
5. Complete the merge commit if Git requires it.

```bash
git status
git add filename.txt
git commit
```

## 16. Remote Repository Commands

Remote repositories allow developers to connect local projects with online repositories.

### `git remote`

**Display configured remotes:**

```bash
git remote
```

**Display remote URLs:**

```bash
git remote -v
```

**Add a remote:**

```bash
git remote add origin repository-url
```

**Change a remote URL:**

```bash
git remote set-url origin repository-url
```

### `git fetch`

**Definition:** Downloads remote updates without integrating them into the current local branch.

```bash
git fetch origin
```

### `git pull`

**Definition:** Fetches remote changes and integrates them into the current branch.

```bash
git pull origin main
```

### `git push`

**Definition:** Uploads local commits to a remote repository.

```bash
git push origin main
```

**Push a new local branch and set its upstream:**

```bash
git push -u origin feature-name
```

**Use:** Share local commits with a remote repository such as GitHub.

## 17. Clone a Repository

### `git clone`

**Definition:** Creates a local copy of an existing remote repository.

**Syntax:**

```bash
git clone repository-url
```

**Example:**

```bash
git clone https://github.com/username/project.git
```

**Clone into a custom folder:**

```bash
git clone repository-url my-folder
```

**Use:** Download an existing project to your computer.

## 18. Stash Temporary Changes

### `git stash`

**Definition:** Temporarily stores changes so you can work on something else without committing them.

**Save changes:**

```bash
git stash
```

**Save with a description:**

```bash
git stash push -m "Work in progress"
```

**View saved stashes:**

```bash
git stash list
```

**Apply the latest stash and keep it in the list:**

```bash
git stash apply
```

**Apply and remove the latest stash:**

```bash
git stash pop
```

**Delete a specific stash:**

```bash
git stash drop stash@{0}
```

**Use:** Temporarily set aside unfinished work.

## 19. Search in Git History

### `git grep`

**Definition:** Searches for text in files tracked by Git.

```bash
git grep "search-text"
```

**Search in a specific file:**

```bash
git grep "search-text" -- filename.txt
```

### `git blame`

**Definition:** Shows who last modified each line of a file.

```bash
git blame filename.txt
```

**Use:** Find code references and understand file history.

## 20. Git Configuration Commands

### `git config`

**Display configuration:**

```bash
git config --list
```

**Set global username:**

```bash
git config --global user.name "Your Name"
```

**Set global email:**

```bash
git config --global user.email "your-email@example.com"
```

**Set username for the current repository:**

```bash
git config user.name "Your Name"
```

**Set email for the current repository:**

```bash
git config user.email "your-email@example.com"
```

**View a specific setting:**

```bash
git config user.name
```

**Use:** Configure the identity and preferences used by Git.

## 21. Useful Git Commands

| Command | Purpose |
|---|---|
| `git --version` | Display Git version |
| `git help` | Open general Git help |
| `git help commit` | Open help for a command |
| `git status` | Check repository status |
| `git add` | Stage changes |
| `git commit` | Save staged changes |
| `git log` | View commit history |
| `git diff` | Compare changes |
| `git branch` | Manage branches |
| `git switch` | Switch branches |
| `git merge` | Merge branches |
| `git fetch` | Download remote updates |
| `git pull` | Fetch and integrate updates |
| `git push` | Upload commits |
| `git clone` | Copy a remote repository |
| `git stash` | Temporarily store changes |

## 22. Complete Basic Git Workflow

The following is a common workflow for updating a project and uploading changes to GitHub.

**Step 1: Check repository status**

```bash
git status
```

**Step 2: Stage changes**

```bash
git add .
```

**Step 3: Review staged changes**

```bash
git diff --staged
```

**Step 4: Create a commit**

```bash
git commit -m "Update project files"
```

**Step 5: Review commit history**

```bash
git log --oneline
```

**Step 6: Push commits to GitHub**

```bash
git push origin main
```

**Note:** Make sure you are on the intended branch and have reviewed the files before committing.

## 23. Common Git Mistakes and Solutions

### Mistake 1: Forgetting to stage files

**Problem:** Changes are not included in the commit.

**Solution:**

```bash
git status
git add filename.txt
```

### Mistake 2: Committing without a message

**Problem:** Git may open an editor or reject an empty commit message.

**Solution:**

```bash
git commit -m "Describe your changes"
```

### Mistake 3: Working on the wrong branch

**Problem:** Changes are made on an unintended branch.

**Solution:**

```bash
git branch
git switch main
```

### Mistake 4: Push rejected

**Problem:** The remote branch contains commits that are not present locally.

**Solution:** First inspect the remote updates and local status. If appropriate, integrate remote changes before pushing.

```bash
git fetch origin
git pull --rebase origin main
```

Resolve any conflicts before continuing.

### Mistake 5: Wrong remote URL

**Problem:** Git cannot find the intended remote repository.

**Solution:**

```bash
git remote -v
```

Check and correct the URL if necessary.

### Mistake 6: Accidentally staging unwanted files

**Problem:** Files that should not be committed are in the staging area.

**Solution:**

```bash
git restore --staged filename.txt
```

This unstages the file but keeps its working-directory changes.

## 24. Best Practices

- Check `git status` regularly.
- Write clear and meaningful commit messages.
- Make small, focused commits.
- Create separate branches for new features.
- Review changes before committing.
- Pull or fetch remote updates regularly.
- Avoid committing passwords, API keys, or private information.
- Use a `.gitignore` file for files that should not be tracked.
- Understand commands before using destructive options.
- Keep your repository organized and documentation updated.

## 25. Practical Exercises

Complete these exercises in a test repository.

1. Initialize a new Git repository.
2. Create two text files.
3. Check the repository status.
4. Stage one file.
5. Commit the staged file.
6. Modify the second file.
7. Compare changes using `git diff`.
8. Stage and commit the second file.
9. Create a new branch.
10. Switch between branches.
11. Make a change on the new branch.
12. Merge the branch into `main`.
13. View the commit history.
14. Clone a public practice repository.
15. Check the configured remote URL.

## 26. Git Interview Questions

**Q1. What does `git init` do?**

It initializes a new Git repository.

**Q2. What is the purpose of `git add`?**

It stages changes for the next commit.

**Q3. What does `git commit` do?**

It saves staged changes in repository history.

**Q4. What is the difference between `git fetch` and `git pull`?**

Fetch downloads remote updates without integrating them. Pull downloads and integrates remote changes.

**Q5. What is `git clone`?**

It creates a local copy of a remote repository.

**Q6. What is `git stash`?**

It temporarily stores uncommitted changes.

**Q7. What is `git revert`?**

It creates a new commit that reverses an earlier commit.

**Q8. What is `git reset`?**

It moves the current branch pointer and can change the staging area and working directory.

**Q9. What is `git diff`?**

It displays differences between file versions.

**Q10. What is `git log`?**

It displays commit history.

**Q11. What is the difference between `git restore` and `git reset`?**

Restore is mainly used to restore file content or unstage changes. Reset moves the current branch pointer and can also modify the staging area and working directory.

**Q12. What is `git merge`?**

It combines changes from another branch into the current branch.

**Q13. What is a staging area?**

It is the intermediate area where changes are prepared before committing.

**Q14. What is the purpose of `git remote -v`?**

It displays the configured remote repository URLs.

**Q15. What is the difference between `git branch` and `git switch`?**

Branch is used to list or manage branches. Switch is used to change the current branch.

## 27. Summary

In this module, we learned important Git commands for:

- Initializing repositories.
- Checking repository status.
- Staging and committing changes.
- Viewing and comparing commit history.
- Restoring and resetting changes.
- Managing branches and merges.
- Connecting remote repositories.
- Cloning, fetching, pulling, and pushing.
- Stashing temporary changes.
- Troubleshooting common Git mistakes.

Regular practice with these commands will help developers use Git confidently in real-world projects.

**Next Module:** Git Workflow and Architecture.

---

**Learn. Practice. Build. Contribute.**