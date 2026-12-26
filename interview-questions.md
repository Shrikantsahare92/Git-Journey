# Git and GitHub Interview Questions

## 1. Introduction

This document contains important Git and GitHub interview questions with simple answers.

It is useful for beginners, students, and developers preparing for technical interviews.

## 2. Basic Git Questions

### Q1. What is Git?

Git is a distributed version control system used to track changes in source code.

### Q2. Who created Git?

Linus Torvalds created Git in 2005.

### Q3. What is Version Control?

Version Control is a system that records changes made to files over time.

### Q4. What are the advantages of Git?

- Tracks code changes.
- Supports collaboration.
- Maintains project history.
- Supports branching and merging.
- Helps recover previous versions.

### Q5. What is a Git Repository?

A Git Repository is a location where Git stores project files and their version history.

### Q6. What is the difference between Git and GitHub?

Git is a version control system, while GitHub is an online platform for hosting and collaborating on Git repositories.

### Q7. What is a Commit?

A commit is a recorded snapshot of changes in a Git repository.

### Q8. What is a Branch?

A branch is an independent line of development in a Git repository.

### Q9. What is HEAD in Git?

HEAD is a reference that normally points to the currently checked-out commit or branch.

### Q10. What is the .git folder?

The `.git` folder stores repository metadata, configuration, objects, references, and history.

## 3. Git Commands Questions

### Q11. What is git init?

It initializes a new Git repository.

```bash
git init
```

### Q12. What is git clone?

It creates a local copy of an existing repository.

```bash
git clone <repository-url>
```

### Q13. What is git status?

It displays the current repository status.

```bash
git status
```

### Q14. What is git add?

It stages changes for the next commit.

```bash
git add .
```

### Q15. What is git commit?

It records staged changes in repository history.

```bash
git commit -m "Add new feature"
```

### Q16. What is git push?

It uploads local commits to a remote repository.

```bash
git push origin main
```

### Q17. What is git pull?

It fetches and integrates changes from a remote repository.

```bash
git pull origin main
```

### Q18. What is git fetch?

It downloads remote updates without integrating them into the current branch.

```bash
git fetch origin
```

### Q19. What is git log?

It displays commit history.

```bash
git log
```

### Q20. What is git diff?

It displays differences between versions of files or repository states.

```bash
git diff
```

## 4. Branching and Merging Questions

### Q21. Why do we use branches?

Branches allow developers to work on features independently without directly changing the main branch.

### Q22. How do you create a branch?

```bash
git branch feature
```

### Q23. How do you switch branches?

```bash
git switch feature
```

### Q24. How do you create and switch to a branch together?

```bash
git switch -c feature
```

### Q25. What is merging?

Merging combines changes from different branches.

```bash
git merge feature
```

### Q26. What is a Merge Conflict?

A merge conflict occurs when Git cannot automatically combine changes.

### Q27. How do you delete a local branch?

```bash
git branch -d feature
```

### Q28. What is the difference between Merge and Rebase?

Merge combines branch histories, while Rebase reapplies commits on top of another base commit.

## 5. GitHub Questions

### Q29. What is GitHub?

GitHub is a platform for hosting Git repositories and collaborating on software projects.

### Q30. What is a Remote Repository?

A remote repository is a version of a project hosted on another system or server.

### Q31. What is origin?

`origin` is the commonly used default name for a remote repository.

### Q32. What is a Pull Request?

A Pull Request is a request to review and merge proposed changes into another branch.

### Q33. What is Forking?

Forking creates a personal copy of another user's repository.

### Q34. What is GitHub Pages?

GitHub Pages is a service for hosting static websites from GitHub repositories.

### Q35. What is a README file?

A README file explains a project's purpose, features, installation, and usage.

### Q36. What is GitHub Actions?

GitHub Actions is used to automate software development workflows.

### Q37. What is GitHub Issues?

GitHub Issues helps track bugs, tasks, feature requests, and project discussions.

### Q38. What is GitHub Codespaces?

GitHub Codespaces provides a cloud-based development environment.

## 6. Advanced Git Questions

### Q39. What is Git Stash?

Git Stash temporarily saves uncommitted changes.

```bash
git stash
```

### Q40. What is Git Cherry-Pick?

Cherry-Pick applies a specific commit to the current branch.

```bash
git cherry-pick <commit-hash>
```

### Q41. What is Git Reset?

Git Reset moves the current branch pointer to a specified commit.

### Q42. What is Git Revert?

Git Revert creates a new commit that reverses the changes introduced by an earlier commit.

### Q43. What is Git Reflog?

Git Reflog records recent movements of HEAD and branch references.

### Q44. What is Git Tag?

A Git Tag marks an important commit, often representing a software release.

### Q45. What is Git Bisect?

Git Bisect uses binary search to identify the commit that introduced a bug.

### Q46. What is Git Blame?

Git Blame shows who last modified each line of a file.

### Q47. What is Interactive Rebase?

Interactive Rebase allows developers to edit, reorder, combine, or remove commits.

### Q48. What is Git Worktree?

Git Worktree allows multiple working directories connected to the same repository.

## 7. Git Security Questions

### Q49. What is .gitignore?

`.gitignore` specifies untracked files and directories that Git should ignore.

### Q50. Why should we not upload API keys to GitHub?

Exposed API keys can be misused by unauthorized people.

### Q51. What is Two-Factor Authentication?

It adds another verification step to protect an account.

### Q52. What is SSH Authentication?

SSH Authentication uses SSH keys to authenticate securely with remote services.

### Q53. What is a Personal Access Token?

It is a token used to authenticate with supported GitHub services.

### Q54. What is Dependabot?

Dependabot helps identify vulnerable dependencies and update project packages.

### Q55. What is Secret Scanning?

Secret Scanning helps detect exposed credentials in repositories.

## 8. Git Workflow Questions

### Q56. Explain the basic Git workflow.

The basic Git workflow is:

1. Modify files.
2. Check repository status.
3. Stage changes.
4. Commit changes.
5. Push commits to a remote repository.

### Q57. What are the three main areas of Git?

1. Working Directory.
2. Staging Area.
3. Repository.

### Q58. What is the difference between git fetch and git pull?

Fetch downloads remote updates, while Pull downloads and integrates them into the current branch.

### Q59. What is a Distributed Version Control System?

It is a version control system where each developer has a local copy of the repository and its history.

### Q60. What is a Detached HEAD?

Detached HEAD means HEAD points directly to a commit instead of a branch.

## 9. Scenario-Based Questions

### Q61. What would you do if you committed changes to the wrong branch?

Create or switch to the correct branch and carefully move the changes using appropriate Git commands. Avoid rewriting shared history without coordination.

### Q62. What would you do if a merge conflict occurs?

1. Open the conflicting files.
2. Review both changes.
3. Decide the correct final content.
4. Remove conflict markers.
5. Test the changes.
6. Stage the resolved files.
7. Complete the merge.

### Q63. What would you do if you accidentally deleted a local branch?

Check `git reflog` to locate the previous commit and recreate the branch if the commit is available.

### Q64. What would you do if you exposed an API key?

Immediately revoke or rotate the key, investigate possible misuse, and remove the exposed value from the project.

### Q65. What would you do if your push was rejected?

Check the error message, fetch remote changes, integrate them safely, resolve conflicts if needed, and push again.

### Q66. How would you contribute to an open-source project?

1. Find a suitable repository.
2. Read contribution guidelines.
3. Select an issue.
4. Fork the repository.
5. Create a feature branch.
6. Make and test changes.
7. Push changes.
8. Open a Pull Request.

### Q67. How would you maintain a clean commit history?

Use meaningful commit messages, make focused commits, review changes, and coordinate history rewriting with collaborators.

### Q68. How would you protect the main branch?

Use branch protection rules, pull request reviews, and required status checks.

### Q69. How would you undo a published commit safely?

Use `git revert` to create a new commit that reverses the earlier changes.

### Q70. How would you manage large files in Git?

Use Git LFS for supported large files and avoid committing unnecessary generated files.

## 10. Important Git Commands Revision

| Command | Purpose |
|---|---|
| `git init` | Initialize repository |
| `git clone` | Clone repository |
| `git status` | Check status |
| `git add` | Stage changes |
| `git commit` | Save changes |
| `git push` | Upload commits |
| `git pull` | Fetch and integrate changes |
| `git fetch` | Download remote updates |
| `git branch` | Manage branches |
| `git switch` | Switch branches |
| `git merge` | Merge branches |
| `git rebase` | Reapply commits |
| `git stash` | Temporarily save changes |
| `git log` | View commit history |
| `git diff` | Compare changes |
| `git revert` | Reverse a commit |
| `git reset` | Move branch pointer |
| `git reflog` | View reference history |
| `git tag` | Create tags |
| `git cherry-pick` | Apply a specific commit |

## 11. Interview Preparation Tips

1. Understand concepts instead of memorizing answers.
2. Practice Git commands in a test repository.
3. Learn branching and merging.
4. Understand GitHub collaboration.
5. Practice resolving merge conflicts.
6. Learn common troubleshooting techniques.
7. Explain practical examples clearly.
8. Review Git security practices.

## 12. Conclusion

Git and GitHub are essential tools in modern software development.

Understanding their commands, workflows, collaboration features, and security practices helps developers manage projects effectively.

Regular practical practice is the best way to prepare for Git and GitHub interviews.