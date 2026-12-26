Module 13: Git and GitHub Interview Questions & Revision

1. Introduction

Git and GitHub are important tools used in modern software development.

This module provides interview questions, answers, multiple-choice questions, practical tasks, and revision notes.

It is useful for:

- Beginners
- College students
- Software developers
- Internship applicants
- Placement preparation

---

PART 1: Git Fundamentals

2. Basic Interview Questions

Q1. What is Git?

Git is a distributed version control system used to track changes in files and source code.

Q2. What is Version Control?

Version control is a system that records changes to files over time.

Q3. Why do developers use Git?

Developers use Git to track changes, manage versions, collaborate, and maintain project history.

Q4. What is a repository?

A repository is a location where project files and their version history are stored.

Q5. What is a distributed version control system?

It is a version control system in which developers have a local copy of the repository and its history.

Q6. What is GitHub?

GitHub is an online platform for hosting Git repositories and collaborating on projects.

Q7. What is the difference between Git and GitHub?

Git is a version control tool, while GitHub is a platform that hosts Git repositories and provides collaboration features.

Q8. What is a commit?

A commit is a recorded snapshot of changes in a Git repository.

Q9. What is a branch?

A branch is an independent line of development.

Q10. What is HEAD in Git?

HEAD is a reference that identifies the currently checked-out commit or branch position.

---

PART 2: Git Installation and Configuration

3. Configuration Questions

Q11. How do you check the Git version?

git --version

Q12. How do you configure your username?

git config --global user.name "Your Name"

Q13. How do you configure your email?

git config --global user.email "your-email@example.com"

Q14. How do you view Git configuration?

git config --list

Q15. What is the purpose of "--global"?

It applies the configuration to all repositories for the current user.

Q16. What is local Git configuration?

It applies only to the current repository.

---

PART 3: Important Git Commands

4. Command-Based Questions

Q17. Which command initializes a Git repository?

git init

Q18. Which command checks repository status?

git status

Q19. Which command stages a file?

git add filename

Q20. Which command commits changes?

git commit -m "message"

Q21. Which command displays commit history?

git log

Q22. Which command displays a short commit history?

git log --oneline

Q23. Which command displays unstaged changes?

git diff

Q24. Which command displays staged changes?

git diff --staged

Q25. Which command shows the current branches?

git branch

Q26. Which command creates a branch?

git branch branch-name

Q27. Which command switches branches?

git switch branch-name

Q28. Which command merges another branch?

git merge branch-name

Q29. Which command downloads a repository?

git clone REPOSITORY_URL

Q30. Which command uploads commits to a remote repository?

git push

---

PART 4: Git Workflow and Architecture

5. Workflow Questions

Q31. What are the three main areas in Git?

1. Working Directory
2. Staging Area
3. Repository

Q32. What is the Working Directory?

It is the directory where developers create and modify project files.

Q33. What is the Staging Area?

It is the area where changes are prepared before committing.

Q34. What is the Local Repository?

It stores committed project history on the developer's computer.

Q35. What is the Remote Repository?

It is a repository hosted on a remote server or platform such as GitHub.

Q36. What is the ".git" folder?

It contains Git's internal repository data and configuration.

Q37. What is the basic Git workflow?

Modify files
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

---

PART 5: Branching and Merging

6. Branching Questions

Q38. Why are branches used?

Branches allow developers to work on different features independently.

Q39. What is the main branch?

It is the primary branch of a repository, commonly named "main".

Q40. What is a feature branch?

It is a branch created to develop a particular feature.

Q41. What is a merge conflict?

A merge conflict occurs when Git cannot automatically combine changes.

Q42. What is a fast-forward merge?

It moves the target branch reference forward when its history can be advanced directly.

Q43. What is a three-way merge?

It combines changes using the common ancestor and the two branch tips.

Q44. How do you delete a local branch?

git branch -d branch-name

Q45. How do you rename a branch?

git branch -m new-name

---

PART 6: Remote Repositories

7. Remote Repository Questions

Q46. What is a remote repository?

A remote repository is a version-controlled repository hosted elsewhere.

Q47. What is "origin"?

It is the conventional default name for the remote repository created when cloning.

Q48. How do you view remote URLs?

git remote -v

Q49. How do you add a remote?

git remote add origin REPOSITORY_URL

Q50. What is "git fetch"?

It downloads remote updates without integrating them into the current branch.

Q51. What is "git pull"?

It fetches remote changes and integrates them into the current branch.

Q52. What is "git push"?

It sends local commits to a remote repository.

Q53. What is the difference between fetch and pull?

Fetch downloads remote information. Pull also integrates the downloaded changes.

---

PART 7: GitHub Fundamentals

8. GitHub Questions

Q54. What is a GitHub repository?

It is a Git repository hosted on GitHub.

Q55. What is a README file?

A README explains the purpose, features, setup, and usage of a project.

Q56. What is a fork?

A fork is a personal copy of another GitHub repository.

Q57. What is an issue?

An issue is used to report bugs, suggest features, or discuss project tasks.

Q58. What is a pull request?

A pull request proposes changes from one branch to another for review.

Q59. What is GitHub Pages?

It is a service for hosting static websites from GitHub repositories.

Q60. What is GitHub Actions?

It is a platform for automating development workflows.

---

PART 8: Collaboration and Pull Requests

9. Collaboration Questions

Q61. What is collaboration in GitHub?

It means multiple developers work together on a project.

Q62. What is code review?

Code review is the process of checking code changes before they are merged.

Q63. What is an upstream repository?

It is the original repository from which a fork was created.

Q64. Why are pull requests important?

They allow code review, discussion, and controlled integration of changes.

Q65. What is an open-source project?

It is a project whose source code is available under an open-source license.

Q66. What is a fork-and-pull workflow?

A contributor forks a repository, makes changes in their fork, and submits a pull request to the original repository.

---

PART 9: Advanced Git

10. Advanced Questions

Q67. What is "git reset"?

It moves the current branch reference and can change the staging area or working directory depending on the selected mode.

Q68. What is "git revert"?

It creates a new commit that reverses the changes introduced by an earlier commit.

Q69. What is "git rebase"?

It reapplies commits on top of another base commit.

Q70. What is "git cherry-pick"?

It applies the changes introduced by a selected commit to the current branch.

Q71. What is "git stash"?

It temporarily stores uncommitted changes so the working directory can be cleaned.

Q72. What is "git reflog"?

It records updates to local references, helping locate previous positions of HEAD and branches.

Q73. What is detached HEAD?

It means HEAD points directly to a commit rather than a local branch.

Q74. What is "git bisect"?

It uses binary search to help identify the commit that introduced a problem.

Q75. What is "git worktree"?

It allows multiple working directories to be associated with one Git repository.

---

PART 10: Advanced GitHub

11. GitHub Advanced Questions

Q76. What is CI/CD?

CI/CD automates integration, testing, delivery, and deployment processes.

Q77. What is a GitHub Actions workflow?

It is an automated process defined in a YAML file.

Q78. What is a GitHub Actions runner?

It is a machine that executes workflow jobs.

Q79. What is Dependabot?

It helps identify vulnerable dependencies and create dependency update pull requests.

Q80. What are GitHub Secrets?

They are securely stored sensitive values that can be used by supported GitHub workflows.

Q81. What are branch protection rules?

They help enforce rules for important branches.

Q82. What is GitHub Codespaces?

It provides cloud-based development environments.

Q83. What is GitHub Packages?

It is a service for hosting and managing software packages.

Q84. What are GitHub Webhooks?

They send event notifications from GitHub to external applications.

Q85. What is the GitHub API?

It allows applications to interact with GitHub programmatically.

---

PART 11: Git and GitHub Security

12. Security Questions

Q86. What is SSH?

SSH is a secure protocol used for authentication and communication.

Q87. What is a Personal Access Token?

A PAT is a token used to authenticate with GitHub.

Q88. Why should API keys not be committed?

Because unauthorized users could use exposed credentials to access services.

Q89. What is secret scanning?

It helps identify exposed credentials in repositories.

Q90. What is commit signing?

It helps verify the authenticity of a commit.

Q91. What is two-factor authentication?

It adds another verification step during account login.

Q92. What is the principle of least privilege?

It means giving users and applications only the permissions they need.

---

PART 12: Scenario-Based Questions

13. Real-World Interview Scenarios

Q93. You modified a file but do not want to commit it. What will you do?

I will keep the changes in the working directory and avoid staging them.

Q94. You committed a change with the wrong message. What can you do?

If it is the latest commit and has not been shared, I can use:

git commit --amend -m "Correct commit message"

If the commit is already shared, I should coordinate with collaborators before rewriting history.

Q95. You accidentally committed a sensitive API key. What will you do?

I will immediately revoke or rotate the exposed key, investigate where it was used, and remove the secret from repository history when necessary.

Q96. Your team wants to develop two features simultaneously. What will you do?

I will create separate feature branches for each feature.

Q97. You have a merge conflict. What will you do?

I will inspect the conflicting files, resolve the changes carefully, test the result, stage the resolved files, and complete the merge.

Q98. You want to download remote changes without merging them. Which command will you use?

git fetch origin

Q99. You want to undo a published commit safely. Which command can you use?

git revert COMMIT_ID

Q100. Your local branch is behind the remote branch. What will you do?

I will fetch the remote changes and integrate them after checking the current branch status.

---

PART 13: Multiple Choice Questions (MCQs)

14. Practice MCQs

Q1. Which command initializes Git?

A. "git start"

B. "git init"

C. "git create"

D. "git open"

Answer: B. "git init"

Q2. Which command stages files?

A. "git save"

B. "git commit"

C. "git add"

D. "git push"

Answer: C. "git add"

Q3. Which command displays repository status?

A. "git status"

B. "git check"

C. "git info"

D. "git show-status"

Answer: A. "git status"

Q4. Which command creates a commit?

A. "git add"

B. "git commit"

C. "git push"

D. "git branch"

Answer: B. "git commit"

Q5. Which platform hosts Git repositories online?

A. Git

B. GitHub

C. HTML

D. CSS

Answer: B. GitHub

Q6. Which command downloads a repository?

A. "git clone"

B. "git copy"

C. "git download"

D. "git fetch-all"

Answer: A. "git clone"

Q7. Which file provides project documentation?

A. index.html

B. README.md

C. style.css

D. script.js

Answer: B. README.md

Q8. Which command creates a new branch?

A. "git branch feature"

B. "git create feature"

C. "git add feature"

D. "git push feature"

Answer: A. "git branch feature"

Q9. Which command uploads commits?

A. "git pull"

B. "git fetch"

C. "git push"

D. "git status"

Answer: C. "git push"

Q10. Which file ignores specified untracked files?

A. README.md

B. .gitignore

C. .git

D. index.html

Answer: B. ".gitignore"

Q11. Which command creates a new commit that reverses an earlier commit?

A. "git reset"

B. "git revert"

C. "git stash"

D. "git clone"

Answer: B. "git revert"

Q12. Which GitHub feature automates workflows?

A. GitHub Issues

B. GitHub Actions

C. GitHub Stars

D. GitHub Discussions

Answer: B. GitHub Actions

Q13. What is a pull request used for?

A. Deleting a repository

B. Proposing and reviewing changes

C. Installing Git

D. Creating a password

Answer: B. Proposing and reviewing changes

Q14. Which command temporarily stores uncommitted changes?

A. "git stash"

B. "git push"

C. "git clone"

D. "git init"

Answer: A. "git stash"

Q15. Which practice helps protect API keys?

A. Publishing them

B. Writing them in README

C. Using secure environment variables or secrets

D. Sharing them with everyone

Answer: C. Using secure environment variables or secrets

---

PART 14: Practical Interview Tasks

15. Hands-On Tasks

Task 1: Repository Creation

- Create a project folder.
- Initialize Git.
- Create README.md.
- Stage and commit changes.

Task 2: GitHub Upload

- Create a GitHub repository.
- Connect the local repository.
- Push your commits.

Task 3: Branch Management

- Create a feature branch.
- Make a change.
- Commit the change.
- Merge the branch.

Task 4: Remote Repository

- Clone a repository.
- Check remote URLs.
- Fetch remote changes.
- Push a new commit.

Task 5: Conflict Resolution

- Understand how conflicts occur.
- Inspect conflict markers.
- Resolve the conflict.
- Complete the merge.

Task 6: GitHub Collaboration

- Fork a repository.
- Create a feature branch.
- Open a pull request.
- Review changes.

Task 7: Automation

- Create a GitHub Actions workflow.
- Push the workflow file.
- Check the Actions tab.

Task 8: Security

- Create a ".gitignore" file.
- Explore GitHub Secrets.
- Review repository permissions.
- Understand secret scanning.

---

PART 15: Quick Revision Cheat Sheet

16. Important Commands

Command| Purpose
"git init"| Initialize repository
"git clone URL"| Clone repository
"git status"| Check status
"git add ."| Stage changes
"git commit -m "message""| Commit changes
"git log --oneline"| View commit history
"git diff"| View unstaged changes
"git diff --staged"| View staged changes
"git branch"| List branches
"git switch branch"| Switch branches
"git merge branch"| Merge branches
"git fetch"| Fetch remote changes
"git pull"| Fetch and integrate changes
"git push"| Push commits
"git stash"| Temporarily store changes
"git revert ID"| Reverse a commit
"git reset"| Move branch reference
"git rebase"| Reapply commits
"git cherry-pick ID"| Apply a selected commit
"git reflog"| View reference history

---

PART 16: Final Revision Checklist

17. Knowledge Checklist

- [ ] I understand what Git is.
- [ ] I understand what GitHub is.
- [ ] I can initialize a repository.
- [ ] I can configure Git.
- [ ] I can stage and commit changes.
- [ ] I understand branches and merging.
- [ ] I can resolve basic merge conflicts.
- [ ] I understand remote repositories.
- [ ] I can clone, pull, fetch, and push.
- [ ] I understand forks and pull requests.
- [ ] I can use advanced Git commands.
- [ ] I understand GitHub Actions.
- [ ] I understand CI/CD.
- [ ] I understand GitHub security features.
- [ ] I can create and document a project.
- [ ] I can deploy a static website using GitHub Pages.

---

18. Final Conclusion

Git and GitHub are essential tools for modern software development.

By completing these modules, developers can understand version control, repository management, branching, merging, collaboration, automation, security, and deployment.

The best way to improve is to practise Git commands regularly and contribute to real projects.

Module 13 completed: Git and GitHub Interview Questions and Revision.

Congratulations! You have completed the 13-module Git and GitHub learning documentation.