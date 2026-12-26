# Collaboration and Pull Requests – Complete Guide

## 1. Introduction

Git collaboration allows multiple developers to work on the same project.

GitHub provides features such as repositories, branches, issues, pull requests, reviews, and discussions to support teamwork.

## 2. What Is Collaboration?

Collaboration means working together to develop, improve, and maintain a software project.

Developers can:
- Share code.
- Report bugs.
- Suggest improvements.
- Review changes.
- Work on separate features.
- Discuss project requirements.

## 3. Common Collaboration Tools

| Tool | Purpose |
|---|---|
| Git | Version control |
| GitHub | Code hosting and collaboration |
| Issues | Track bugs and tasks |
| Pull Requests | Propose and review changes |
| Discussions | Community conversations |
| Projects | Organize and track work |
| Actions | Automate workflows |

## 4. What Is Forking?

A fork is a personal copy of another user's repository on GitHub.

It allows contributors to make changes without directly modifying the original repository.

**Typical fork workflow:**

1. Open the original GitHub repository.
2. Click the Fork option.
3. Create your fork.
4. Clone your fork locally.
5. Create a feature branch.
6. Make changes and commit them.
7. Push the branch to your fork.
8. Open a pull request.

## 5. What Is Cloning?

Cloning creates a local copy of a remote Git repository.

```bash
git clone repository-url
```

Example:

```bash
git clone https://github.com/username/project.git
```

## 6. What Is an Issue?

An issue is used to report a bug, suggest a feature, ask a question, or track a task.

Common issue elements:
- Title.
- Description.
- Labels.
- Assignees.
- Milestones.
- Comments.

### Example Issue

**Title:** Fix navigation menu on mobile

**Description:** The navigation menu does not display correctly on smaller screens.

**Expected result:** The menu should be responsive and usable on mobile devices.

## 7. What Are Labels?

Labels categorize issues and pull requests.

Examples:

| Label | Purpose |
|---|---|
| bug | Reports an error |
| enhancement | Suggests an improvement |
| documentation | Documentation updates |
| good first issue | Beginner-friendly task |
| help wanted | Requests contributions |

## 8. What Is a Pull Request?

A Pull Request (PR) is a request to review and integrate changes from one branch into another.

On GitHub, contributors commonly use pull requests to propose changes to a repository.

A pull request supports:
- Code review.
- Discussion.
- Automated checks.
- Change comparison.
- Feedback.
- Merging.

## 9. Pull Request Workflow

```text
Original Repository
        |
        v
       Fork
        |
        v
      Clone
        |
        v
 Create Feature Branch
        |
        v
   Make Changes
        |
        v
      Commit
        |
        v
       Push
        |
        v
 Create Pull Request
        |
        v
   Code Review
        |
        v
   Approval / Checks
        |
        v
       Merge
```

## 10. Create a Feature Branch

Create and switch to a new branch:

```bash
git switch -c feature-update
```

Check the current branch:

```bash
git branch
```

## 11. Make Changes and Commit

After editing project files:

```bash
git status
```

Stage the required files:

```bash
git add .
```

Commit the changes:

```bash
git commit -m "Add new feature"
```

## 12. Push Changes to GitHub

Push the feature branch:

```bash
git push -u origin feature-update
```

This uploads the branch to the remote repository.

## 13. Create a Pull Request on GitHub

1. Open your repository on GitHub.
2. Navigate to the Pull Requests section.
3. Select New Pull Request, or use the prompt shown after pushing a branch.
4. Select the base repository and target branch.
5. Select the source repository and feature branch.
6. Review the changes.
7. Add a meaningful title and description.
8. Create the pull request.

Always verify the base and compare branches before submitting.

## 14. Base and Compare Branches

A pull request compares changes between two branches.

- **Base:** The branch that should receive the changes.
- **Compare:** The branch containing the proposed changes.

Example:

```text
Base: main
Compare: feature-update
```

This proposes changes from `feature-update` into `main`.

## 15. Pull Request Description

A good pull request description explains what changed and why.

Example:

**Title:** Add responsive navigation menu

**Description:**

### Changes
- Added a responsive navigation menu.
- Improved mobile layout.
- Updated navigation styles.

### Testing
- Checked desktop layout.
- Checked mobile layout.
- Verified navigation links.

Only mention tests that were actually performed.

## 16. Code Review

Code review is the process of examining proposed code changes before integration.

Reviewers may check:
- Code quality.
- Correctness.
- Security.
- Readability.
- Performance.
- Documentation.
- Testing.

Reviewers can leave comments and request changes.

## 17. Review a Pull Request

A contributor or maintainer can review a pull request.

Common review options include:

- Comment: Leave feedback.
- Approve: Approve the proposed changes.
- Request changes: Ask for modifications before merging.

Review requirements depend on repository settings and permissions.

## 18. Update a Pull Request

If changes are requested, make corrections in the same source branch.

```bash
git add .
git commit -m "Address review feedback"
git push
```

The existing pull request is automatically updated with the new commits.

## 19. Merge a Pull Request

After required reviews and checks are complete, an authorized user can merge the pull request.

Common merge methods:

### Merge Commit

Combines the branch history and creates a merge commit.

### Squash and Merge

Combines the pull request's commits into one commit.

### Rebase and Merge

Replays commits onto the target branch to create a linear history.

The available methods depend on repository settings.

## 20. Keep a Fork Updated

Add the original repository as an upstream remote:

```bash
git remote add upstream original-repository-url
```

Fetch updates:

```bash
git fetch upstream
```

Switch to the main branch:

```bash
git switch main
```

Integrate upstream changes:

```bash
git merge upstream/main
```

Push the updated main branch to your fork:

```bash
git push origin main
```

Review your local changes before integrating upstream updates.

## 21. Collaboration Best Practices

- Read the repository README.
- Follow CONTRIBUTING.md instructions.
- Check open issues before starting work.
- Use meaningful branch names.
- Keep commits small and focused.
- Write clear pull request descriptions.
- Review code carefully.
- Respond respectfully to feedback.
- Do not commit secrets or credentials.
- Test changes before submitting.
- Avoid unrelated changes in one pull request.

## 22. Common Collaboration Problems

### Problem 1: Merge Conflicts

Different changes cannot be combined automatically.

**Solution:** Review conflicting files, resolve the differences, stage the corrected files, and complete the merge.

### Problem 2: Pull Request Has No Changes

Possible reasons:
- Wrong base branch.
- Wrong compare branch.
- Changes were already merged.
- No commits were pushed.

**Solution:** Verify the source and target branches.

### Problem 3: Permission Denied

The contributor may not have permission to push to the original repository.

**Solution:** Fork the repository, push to your fork, and open a pull request.

### Problem 4: Pull Request Checks Fail

Possible reasons:
- Test failures.
- Build errors.
- Linting errors.
- Workflow configuration problems.

**Solution:** Review the failed check logs, correct the issue, and push an update.

## 23. Practical Exercises

1. Create a GitHub repository.
2. Add a README file.
3. Create an issue describing an improvement.
4. Fork a public practice repository.
5. Clone your fork.
6. Create a feature branch.
7. Make a small documentation improvement.
8. Commit the changes.
9. Push the feature branch.
10. Create a pull request.
11. Review the pull request changes.
12. Respond to review feedback.
13. Update the pull request.
14. Explore the merge options.
15. Read the repository contribution guidelines.

## 24. Interview Questions

**Q1. What is collaboration in Git?**

It is the process of working with others using version control and shared repositories.

**Q2. What is a fork?**

A personal copy of another repository on GitHub.

**Q3. What is a pull request?**

A request to review and integrate proposed changes into another branch.

**Q4. What is an issue?**

A tool for reporting bugs, suggesting features, and tracking tasks.

**Q5. What is code review?**

The process of examining proposed code changes.

**Q6. What is the base branch?**

The target branch that receives proposed changes.

**Q7. What is the compare branch?**

The source branch containing proposed changes.

**Q8. What is the purpose of labels?**

They help categorize and organize issues and pull requests.

**Q9. What is upstream?**

A remote that commonly refers to the original repository from which a fork was created.

**Q10. What is squash and merge?**

It combines multiple pull request commits into a single commit.

**Q11. Can a pull request be updated after creation?**

Yes. Pushing additional commits to its source branch updates the pull request.

**Q12. What is a code review?**

A review of code changes to identify issues and improve quality.

**Q13. What is CONTRIBUTING.md?**

A document describing how contributors should participate in a project.

**Q14. Why are issues useful?**

They help track bugs, tasks, questions, and feature requests.

**Q15. What is the difference between fork and clone?**

Fork creates a GitHub-side copy of a repository. Clone creates a local copy on a computer.

## 25. Conclusion

Collaboration and pull requests are essential parts of modern software development.

They help developers work together, review code, discuss improvements, and contribute to open-source projects.

Understanding issues, forks, branches, pull requests, and code reviews helps developers become effective team members.

**Next Module:** Advanced Git.

---

**Learn. Practice. Build. Contribute.**