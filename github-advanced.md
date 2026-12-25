Module 10: Advanced GitHub

1. Introduction

GitHub provides advanced tools that help developers automate tasks, manage projects, secure repositories, and collaborate efficiently.

In this module, we will learn:

- GitHub Actions and CI/CD
- Workflows and YAML
- GitHub Projects
- GitHub Packages
- GitHub Security
- Dependabot
- Branch Protection Rules
- GitHub Environments
- GitHub Codespaces
- GitHub API
- GitHub Webhooks
- Automation and Deployment

---

2. GitHub Actions

GitHub Actions is an automation platform that allows developers to automate software development workflows.

Uses

- Automatically test code.
- Build applications.
- Deploy websites.
- Run scripts.
- Automate repetitive tasks.

Important Terms

Term| Meaning
Workflow| Automated process
Event| Activity that starts a workflow
Job| Group of steps
Step| Individual task
Runner| Machine that runs a job
Action| Reusable automation component

Workflow Location

GitHub Actions workflow files are stored inside:

.github/workflows/

Example:

.github/
└── workflows/
    └── main.yml

---

3. Understanding YAML

YAML is a human-readable format used to configure GitHub Actions workflows.

Example:

name: My First Workflow

on:
  push:
    branches:
      - main

jobs:
  first-job:
    runs-on: ubuntu-latest

    steps:
      - name: Print message
        run: echo "Hello GitHub Actions!"

Explanation

- "name": Workflow name.
- "on": Event that triggers the workflow.
- "push": Runs when code is pushed.
- "branches": Specifies the branch.
- "jobs": Defines workflow jobs.
- "runs-on": Specifies the runner.
- "steps": Contains individual tasks.
- "run": Executes a command.

---

4. CI/CD

CI/CD stands for Continuous Integration and Continuous Delivery or Deployment.

Continuous Integration (CI)

CI automatically checks code changes by running builds and tests.

Benefits:

- Finds errors early.
- Improves code quality.
- Reduces manual testing.
- Helps developers work together.

Continuous Delivery

Code is automatically prepared for release, but deployment may require approval.

Continuous Deployment

Successfully tested changes are automatically deployed to production.

Basic CI/CD Process

Developer writes code
        |
        v
Push code to GitHub
        |
        v
GitHub Actions starts
        |
        v
Build and test
        |
        v
Check results
        |
        v
Deploy application

---

5. Example: Node.js GitHub Actions Workflow

For a Node.js project containing a "package.json" file, create:

".github/workflows/node-ci.yml"

name: Node.js CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

Important: This example assumes that the project has a valid "package.json", lock file, and test script. It will not work unchanged for every project.

---

6. GitHub Actions Security

Follow these practices:

1. Never write passwords or API tokens directly in workflow files.
2. Store sensitive values in GitHub Secrets.
3. Give workflows only the permissions they need.
4. Review third-party actions before using them.
5. Prefer pinning important third-party actions to verified full commit SHAs.
6. Be careful when running workflows for pull requests from outside contributors.

GitHub Secrets

Secrets are used to store sensitive information securely.

Example:

env:
  API_KEY: ${{ secrets.API_KEY }}

Create repository secrets from:

Repository → Settings → Secrets and variables → Actions

Never share your secret values publicly.

---

7. GitHub Projects

GitHub Projects helps developers organize and track work.

Features

- Project boards
- Table views
- Roadmaps
- Custom fields
- Task tracking
- Automation
- Issue and pull request integration

Example Project Board

Todo| In Progress| Done
Create README| Build website| Create repository
Add documentation| Write tests| Configure Git

Uses

- Manage development tasks.
- Track project progress.
- Organize team activities.
- Plan releases.

---

8. GitHub Packages

GitHub Packages is a package hosting service integrated with GitHub.

It allows developers to publish and manage software packages.

Supported Registries

- npm
- Docker / Container Registry
- Maven
- NuGet
- RubyGems

Benefits

- Centralized package management.
- Integration with GitHub Actions.
- Version management.
- Access control.

---

9. GitHub Security

GitHub provides tools to identify and manage security risks.

Important Security Features

1. Dependabot Alerts

Identifies dependencies with known security vulnerabilities.

2. Secret Scanning

Helps identify exposed credentials and secrets in repositories.

3. Code Scanning

Finds potential security problems in source code.

4. Dependency Graph

Shows the dependencies used by a project.

5. Security Policy

A "SECURITY.md" file explains how users can report security vulnerabilities.

Security Best Practices

- Use strong, unique passwords.
- Enable two-factor authentication.
- Never commit API keys or passwords.
- Keep dependencies updated.
- Review repository permissions.
- Use ".gitignore" for files that should not be committed.

---

10. Dependabot

Dependabot helps keep project dependencies updated and secure.

Main Features

- Dependency alerts
- Security updates
- Version updates
- Pull requests for dependency updates

Configuration File

Create:

".github/dependabot.yml"

Example:

version: 2

updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"

This example checks npm dependencies weekly.

---

11. Branch Protection Rules

Branch protection rules help protect important branches such as "main".

Common Rules

- Require pull requests before merging.
- Require approvals.
- Require status checks to pass.
- Restrict force pushes.
- Prevent branch deletion.

Benefits

- Protects important code.
- Reduces accidental changes.
- Improves code review.
- Maintains code quality.

GitHub also provides repository rulesets for managing rules across branches and tags.

---

12. GitHub Environments

GitHub Environments help manage deployment targets.

Examples:

- Development
- Testing
- Staging
- Production

Features

- Environment-specific secrets.
- Deployment protection rules.
- Required reviewers where supported.
- Deployment history.

Example:

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production

    steps:
      - name: Deploy application
        run: echo "Deployment step goes here"

This is only a placeholder deployment step. A real deployment requires a suitable deployment command or action.

---

13. GitHub Codespaces

GitHub Codespaces provides a cloud-based development environment.

Features

- Browser-based coding.
- VS Code integration.
- Preconfigured development environments.
- Cloud development.
- Team collaboration.

Benefits

- No need to configure every computer manually.
- Consistent development environment.
- Useful for remote development.

---

14. GitHub API Basics

GitHub provides APIs that allow developers to interact with GitHub programmatically.

Uses

- Get repository information.
- Access issue information.
- Manage pull requests.
- Automate repository operations.
- Build applications using GitHub data.

Example: Get Repository Information

curl https://api.github.com/repos/Shrikantsahare92/Git-Journey

This request retrieves public information about the repository.

Important Terms

- API: Application Programming Interface.
- REST API: An API that uses HTTP methods.
- GET: Retrieve information.
- POST: Create information.
- PATCH: Update information.
- DELETE: Remove information.

For authenticated requests, use a securely stored token with the minimum permissions required. Never paste a real token into public code.

---

15. GitHub Webhooks

Webhooks allow GitHub to send notifications to an external application when specific events happen.

Example Events

- Push
- Pull request
- Issue creation
- Release publication

Working Process

Event happens on GitHub
        |
        v
GitHub sends HTTP request
        |
        v
External application receives data
        |
        v
Application performs an action

Uses

- Send notifications.
- Trigger external automation.
- Connect GitHub with other applications.
- Automate development workflows.

Webhook receivers should verify GitHub's signature and protect their endpoint.

---

16. Automation and Deployment

GitHub can automate many software development activities.

Examples

- Run tests after every push.
- Check code during pull requests.
- Publish releases.
- Deploy websites.
- Update dependencies.
- Generate project documentation.

GitHub Pages Deployment

GitHub Pages can host static websites.

A deployment workflow can build a website and publish its output to GitHub Pages.

Benefits:

- Free hosting for eligible use cases.
- Easy GitHub integration.
- Automatic deployment.
- Custom domain support.

---

17. Important GitHub Commands

Command| Purpose
"git clone URL"| Clone a repository
"git remote -v"| View remote repositories
"git push origin main"| Push changes
"git pull origin main"| Pull changes
"git fetch origin"| Fetch remote updates
"git branch -a"| View local and remote branches
"git log --oneline"| View commit history

---

18. Best Practices

1. Write clear commit messages.
2. Keep README files updated.
3. Use meaningful branch names.
4. Create pull requests for collaboration.
5. Review code before merging.
6. Automate testing with GitHub Actions.
7. Protect important branches.
8. Keep dependencies updated.
9. Never expose credentials.
10. Use GitHub Issues and Projects to organize work.
11. Apply least-privilege permissions to workflows.
12. Review deployment settings before publishing.

---

19. Practical Exercises

Exercise 1: GitHub Actions

Create a basic GitHub Actions workflow that runs whenever code is pushed to "main".

Exercise 2: GitHub Projects

Create a project board with Todo, In Progress, and Done columns.

Exercise 3: Dependabot

Create a Dependabot configuration file for an npm project.

Exercise 4: Branch Protection

Explore branch protection rules and understand how pull request reviews protect the "main" branch.

Exercise 5: GitHub API

Use the public GitHub API to retrieve your repository information.

Exercise 6: GitHub Security

Explore the Security section of a repository and understand its available features.

---

20. Interview Questions and Answers

Q1. What is GitHub Actions?

GitHub Actions is an automation platform used to automate software development workflows.

Q2. What is CI/CD?

CI/CD is a development practice that automates code integration, testing, delivery, and deployment.

Q3. What is a workflow?

A workflow is an automated process defined using a YAML file.

Q4. What is a runner?

A runner is a machine that executes GitHub Actions jobs.

Q5. What is Dependabot?

Dependabot helps identify vulnerable dependencies and create update pull requests.

Q6. What are GitHub Secrets?

GitHub Secrets securely store sensitive information used by workflows.

Q7. What is branch protection?

Branch protection helps prevent unsafe changes to important branches.

Q8. What is GitHub Projects?

GitHub Projects is a tool for organizing and tracking development work.

Q9. What is GitHub Packages?

GitHub Packages is a service for hosting and managing software packages.

Q10. What are GitHub Webhooks?

Webhooks send event notifications from GitHub to external applications.

Q11. What is GitHub Codespaces?

Codespaces provides a cloud-based development environment.

Q12. What is the GitHub REST API?

It allows applications to interact with GitHub through HTTP requests.

---

21. Conclusion

GitHub provides powerful features beyond basic repository hosting.

By learning GitHub Actions, CI/CD, Projects, Packages, Security, Dependabot, APIs, and Webhooks, developers can improve collaboration, automate development tasks, and manage projects more efficiently.

Module 10 completed: Advanced GitHub.

Next Module: Git and GitHub Security.