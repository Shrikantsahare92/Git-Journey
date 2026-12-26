# GitHub Fundamentals

## 1. Introduction to GitHub

GitHub is an online platform for hosting Git repositories and collaborating on software development projects.

It helps developers store code, track changes, review contributions, and work with other developers.

### Main Features of GitHub

- Repository hosting
- Version control with Git
- Team collaboration
- Pull requests and code reviews
- Issue tracking
- Project management
- GitHub Actions
- GitHub Pages
- Open-source contributions

## 2. Git vs GitHub

Git and GitHub are related, but they are not the same.

| Git | GitHub |
|---|---|
| Version control system | Online development platform |
| Works locally | Mainly cloud-based |
| Tracks file changes | Hosts Git repositories |
| Uses commands | Provides a graphical interface and Git integration |
| Developed by Linus Torvalds | Launched by GitHub, Inc. |

## 3. Creating a GitHub Account

Follow these steps:

1. Visit https://github.com/
2. Click Sign Up.
3. Enter your email address.
4. Create a secure password.
5. Choose a username.
6. Complete the verification process.
7. Sign in to your account.

## 4. GitHub Profile

A GitHub profile introduces you to other developers.

### Important Profile Elements

- Profile picture
- Display name
- Bio
- Location (optional)
- Website or portfolio
- Social links
- Pinned repositories
- Contribution graph
- Profile README

### Profile README

A profile README is displayed on your GitHub profile.

To create one:

1. Create a repository with exactly the same name as your GitHub username.
2. Make the repository public.
3. Add a README.md file.
4. Write your introduction and skills.
5. Commit and push your changes.

## 5. GitHub Repositories

A repository is a storage space for project files and their version history.

### Types of Repositories

| Public Repository | Private Repository |
|---|---|
| Visible to everyone | Access is restricted |
| Anyone can view its contents | Only authorized users can access it |
| Useful for open-source projects | Useful for private projects |

### Creating a Repository

1. Sign in to GitHub.
2. Click the New repository option.
3. Enter a repository name.
4. Add an optional description.
5. Choose Public or Private.
6. Select Initialize with a README if required.
7. Click Create repository.

## 6. README.md

README.md is the main documentation file of a repository.

It explains what a project does and how to use it.

### Common README Sections

- Project title
- Project description
- Features
- Technologies used
- Installation instructions
- Usage instructions
- Screenshots (optional)
- Contribution guidelines
- License
- Author information

### Example README

```markdown
# My First Project

A beginner-friendly project created to learn Git and GitHub.

## Features

- Simple interface
- Easy to understand
- Beginner-friendly

## Technologies

- HTML
- CSS
- JavaScript
```

## 7. Markdown Basics

Markdown is a lightweight markup language used for formatting documentation.

### Common Markdown Syntax

| Formatting | Markdown Syntax |
|---|---|
| Heading 1 | `# Heading` |
| Heading 2 | `## Heading` |
| Bold | `**Bold Text**` |
| Italic | `*Italic Text*` |
| Bullet list | `- Item` |
| Numbered list | `1. Item` |
| Link | `[Title](URL)` |
| Image | `![Alt](image-url)` |
| Inline code | `` `code` `` |

### Example

```markdown
# My Project

## Introduction

This is a **GitHub project**.

- Feature one
- Feature two

[Visit GitHub](https://github.com/)
```

## 8. .gitignore

The `.gitignore` file tells Git which untracked files and directories to ignore.

It helps prevent unnecessary files from being added to a repository.

### Example .gitignore

```gitignore
# Dependencies
node_modules/

# Environment variables
.env

# Python cache
__pycache__/
*.pyc

# Build output
dist/
build/

# Editor settings
.vscode/
```

**Important:** `.gitignore` does not automatically stop tracking files that Git is already tracking.

Never commit passwords, API keys, or other secrets.

## 9. Forking a Repository

A fork is a personal copy of another user's repository.

Forking is commonly used when contributing to open-source projects.

### Steps to Fork

1. Open a public repository.
2. Click the Fork button.
3. Choose your account.
4. Create the fork.
5. Clone your fork if you want to work locally.

### Fork vs Clone

| Fork | Clone |
|---|---|
| Creates a copy on GitHub | Creates a local copy |
| Associated with your GitHub account | Stored on your computer |
| Useful for open-source contributions | Useful for local development |

## 10. Stars and Watch

GitHub provides features to follow repositories.

### Star

- Shows appreciation for a repository.
- Helps bookmark projects.
- Makes it easier to find interesting repositories.

### Watch

- Subscribes you to repository notifications.
- Helps you follow discussions and activity.
- Notification settings can be customized.

## 11. GitHub Issues

Issues help developers track and discuss project-related work.

### Common Uses

- Report bugs
- Request new features
- Discuss improvements
- Track tasks
- Ask project-related questions

### Example Issue

**Title:** Fix navigation menu bug

**Description:** The navigation menu does not work correctly on smaller screens.

**Expected Result:** The navigation menu should work on supported screen sizes.

## 12. GitHub Discussions

GitHub Discussions provides a place for community conversations.

It can be used for:

- Asking questions
- Sharing ideas
- Announcing updates
- Discussing features
- Helping other contributors

Issues are generally used for actionable work, while Discussions support broader conversations.

## 13. Pull Requests

A Pull Request (PR) proposes changes from one branch to another.

It allows contributors to request reviews before changes are merged.

### Pull Request Workflow

1. Fork a repository if required.
2. Clone your fork.
3. Create a new branch.
4. Make changes.
5. Commit your changes.
6. Push the branch.
7. Open a Pull Request.
8. Wait for review.
9. Address feedback.
10. Merge the changes when approved.

### Important Pull Request Terms

| Term | Meaning |
|---|---|
| Base branch | Branch that receives the changes |
| Compare branch | Branch containing proposed changes |
| Reviewer | Person reviewing the changes |
| Merge | Integrate changes into the target branch |

## 14. Git Tags and Releases

### Git Tags

A tag identifies a specific commit.

Tags are commonly used to mark project versions.

Example:

```bash
git tag v1.0.0
git push origin v1.0.0
```

### GitHub Releases

GitHub Releases provide a way to publish project versions.

A release can include:

- Version number
- Release notes
- Downloadable assets
- Important changes
- Bug fixes

## 15. GitHub Pages

GitHub Pages is a hosting service for static websites.

It can host websites made with:

- HTML
- CSS
- JavaScript

### Steps to Publish a Website

1. Open your repository.
2. Go to Settings.
3. Select Pages.
4. Choose the deployment source.
5. Select the branch and folder.
6. Save the configuration.
7. Wait for deployment.
8. Open the published website URL.

## 16. Repository Settings and Permissions

Repository settings help owners control access and configure repository features.

### Common Permission Levels

| Permission | General Access |
|---|---|
| Read | View and download repository content |
| Triage | Manage issues and pull requests without writing code |
| Write | Contribute code and manage certain repository activities |
| Maintain | Manage repository tasks without full administrative access |
| Admin | Manage repository settings and access |

Give users only the permissions they need.

## 17. GitHub Actions

GitHub Actions is a platform for automating software development workflows.

### Common Uses

- Running tests
- Building applications
- Checking code quality
- Automating deployments
- Running scheduled tasks

Workflows are generally stored inside:

```text
.github/workflows/
```

Example workflow file:

```text
.github/workflows/ci.yml
```

### Simple GitHub Actions Workflow

```yaml
name: Basic CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  check:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Display message
        run: echo "GitHub Actions is working!"
```

## 18. GitHub Codespaces

GitHub Codespaces provides a cloud-based development environment.

Developers can work on repositories without setting up the complete development environment on their local computers.

### Features

- Cloud-based coding environment
- Browser-based development
- VS Code integration
- Preconfigured development environments
- Access to repository files

## 19. GitHub Security Features

GitHub provides security features that help protect repositories and projects.

### Important Security Features

- Dependabot alerts
- Secret scanning
- Code scanning
- Branch protection rules
- Security policies

### Good Security Practices

1. Never commit passwords or API keys.
2. Use `.gitignore` appropriately.
3. Review repository permissions.
4. Keep dependencies updated.
5. Enable suitable security features.
6. Use secure authentication methods.
7. Protect important branches.

## 20. GitHub Contribution Graph

The contribution graph displays a user's contribution activity over time.

### Activities May Include

- Commits
- Pull requests
- Issues
- Certain other contributions

Not every activity automatically appears in the graph. Contributions must meet GitHub's eligibility and display rules.

Focus on meaningful work and consistent learning rather than increasing contribution counts artificially.

## 21. Basic GitHub Workflow

A typical GitHub development workflow:

```text
Create Repository
       |
       v
Clone Repository
       |
       v
Create or Edit Files
       |
       v
Stage Changes
       |
       v
Commit Changes
       |
       v
Push to GitHub
       |
       v
Review Repository
       |
       v
Collaborate Through Pull Requests
```

### Common Git Commands Used in This Workflow

```bash
git clone <repository-url>

git status

git add .

git commit -m "Add project files"

git push origin main

git pull origin main
```

## 22. Important GitHub Terms

| Term | Meaning |
|---|---|
| Repository | Project storage space |
| Fork | Personal copy of another repository |
| Star | Bookmark or appreciation for a repository |
| Watch | Receive repository notifications |
| Issue | Track a bug, task, or discussion item |
| Pull Request | Propose changes for review and merging |
| Release | Publish a version of a project |
| Tag | Mark a specific commit |
| README | Project introduction and documentation |
| GitHub Pages | Host a static website |
| Actions | Automate development workflows |
| Codespaces | Cloud development environment |

## 23. GitHub Best Practices

- Write clear repository names.
- Create meaningful README files.
- Use descriptive commit messages.
- Keep repositories organized.
- Add an appropriate `.gitignore`.
- Protect sensitive information.
- Review pull requests carefully.
- Keep dependencies updated.
- Document installation and usage.
- Follow contribution guidelines.

## 24. Common GitHub Mistakes

| Mistake | Better Practice |
|---|---|
| Unclear repository name | Use a descriptive name |
| Missing README | Add project documentation |
| Committing secrets | Use secure secret management |
| Large unnecessary files | Avoid uploading unwanted files |
| Unclear commits | Write meaningful commit messages |
| Direct changes to important branches | Use feature branches and pull requests |
| Ignoring issues | Review and manage project issues |

## 25. Practice Exercises

Complete these exercises to improve your GitHub skills.

1. Create a GitHub account.
2. Customize your GitHub profile.
3. Create a public repository.
4. Add a README file.
5. Create and configure a `.gitignore` file.
6. Fork an existing public repository.
7. Star and watch a repository.
8. Explore GitHub Issues and Discussions.
9. Create a Git tag.
10. Explore GitHub Pages.
11. Review repository settings.
12. Explore GitHub Actions.
13. Create a feature branch.
14. Open a sample Pull Request in your own practice repository.

## 26. GitHub Interview Questions

### Q1. What is GitHub?

GitHub is an online platform for hosting Git repositories and collaborating on software projects.

### Q2. What is a repository?

A repository stores project files and their version history.

### Q3. What is a fork?

A fork is a personal copy of another repository.

### Q4. What is a Pull Request?

A Pull Request proposes changes from one branch to another for review and merging.

### Q5. What is README.md?

It is a documentation file that explains a project.

### Q6. What is `.gitignore`?

It tells Git which untracked files and directories to ignore.

### Q7. What is GitHub Pages?

It is a service for hosting static websites from GitHub repositories.

### Q8. What is GitHub Actions?

It automates software development workflows.

### Q9. What is the difference between a Star and a Watch?

A Star bookmarks or appreciates a project, while a Watch subscribes to repository notifications.

### Q10. What is a GitHub Release?

A Release publishes a particular version of a project.

### Q11. What is GitHub Codespaces?

It provides a cloud-based development environment.

### Q12. What are GitHub Issues?

Issues help track bugs, tasks, feature requests, and project discussions.

### Q13. What is the purpose of branch protection?

It helps prevent unreviewed or unauthorized changes to important branches.

### Q14. What is Dependabot?

Dependabot helps identify dependency vulnerabilities and can suggest dependency updates.

### Q15. What is the purpose of GitHub Discussions?

It provides a space for community conversations and questions.

## 27. Conclusion

GitHub is an important platform for modern software development.

It helps developers:

- Manage repositories
- Collaborate with teams
- Contribute to open-source projects
- Review and merge code
- Automate development workflows
- Publish static websites

Learning GitHub fundamentals builds a strong foundation for professional software development and collaborative programming.

---

**Keep Learning. Keep Building. Keep Contributing!**