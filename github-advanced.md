# GitHub Advanced

## 1. Introduction

GitHub Advanced covers powerful GitHub features used for project management, automation, security, collaboration, and software development.

These features help developers manage professional projects efficiently.

## 2. GitHub Actions

GitHub Actions is a CI/CD and automation platform that allows developers to automate software development workflows.

### Features

- Automate testing.
- Build applications.
- Deploy websites.
- Run scheduled tasks.
- Automate repository activities.

### Important Terms

| Term | Meaning |
|---|---|
| Workflow | Automated process |
| Event | Activity that triggers a workflow |
| Job | Group of steps |
| Step | Individual task |
| Runner | Machine that executes jobs |
| Action | Reusable unit of automation |

### Workflow Location

GitHub Actions workflow files are stored inside:

```text
.github/workflows/
```

Example workflow:

```yaml
name: Basic Workflow

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Display message
        run: echo "GitHub Actions is working!"
```

## 3. GitHub Pages

GitHub Pages is a hosting service that publishes websites directly from a GitHub repository.

### Features

- Free static website hosting.
- Supports HTML, CSS, and JavaScript.
- Supports custom domains.
- Integrates with GitHub repositories.

### Steps to Publish a Website

1. Create a GitHub repository.
2. Upload website files.
3. Open repository Settings.
4. Select Pages.
5. Choose a deployment source.
6. Select the branch and folder.
7. Save the settings.
8. Open the published website URL.

## 4. GitHub Codespaces

GitHub Codespaces provides a cloud-based development environment.

### Features

- Browser-based coding.
- VS Code-based editor.
- Preconfigured development environments.
- Access from different devices.
- Integration with GitHub repositories.

### Benefits

Developers can work on projects without configuring the complete development environment locally.

## 5. GitHub Copilot

GitHub Copilot is an AI-powered coding assistant.

### Features

- Code suggestions.
- Code completion.
- Code explanations.
- Assistance with debugging.
- Help with writing tests.

It helps developers write and understand code more efficiently. Availability and features depend on the selected plan.

## 6. GitHub Security

GitHub provides security features to help protect repositories and applications.

### Important Security Features

- Dependabot alerts.
- Secret scanning.
- Code scanning.
- Security advisories.
- Branch protection rules.

### Security Best Practices

1. Never upload passwords or API keys.
2. Use environment variables for secrets.
3. Enable two-factor authentication.
4. Review repository permissions.
5. Keep dependencies updated.
6. Review security alerts regularly.

## 7. Dependabot

Dependabot helps keep project dependencies updated and secure.

### Features

- Detects outdated dependencies.
- Identifies vulnerable dependencies.
- Creates dependency update pull requests.
- Helps maintain project security.

## 8. Secret Scanning

Secret scanning helps identify exposed credentials in repositories.

Examples of sensitive information include:

- API keys.
- Access tokens.
- Passwords.
- Private credentials.

Never intentionally publish sensitive information in a public repository.

## 9. Code Scanning

Code scanning helps identify potential security vulnerabilities and coding errors.

It can integrate with GitHub Actions and supported analysis tools.

## 10. Branch Protection Rules

Branch protection rules help prevent accidental or unauthorized changes to important branches.

### Common Rules

- Require pull request reviews.
- Require status checks.
- Restrict direct pushes.
- Require conversation resolution.
- Require signed commits when configured.

These rules help maintain code quality and project stability.

## 11. GitHub Projects

GitHub Projects helps teams plan and track their work.

### Features

- Project boards.
- Tables.
- Roadmaps.
- Custom fields.
- Filters.
- Issue and pull request tracking.

### Common Views

| View | Purpose |
|---|---|
| Board | Visual task management |
| Table | Organize project data |
| Roadmap | Track work over time |

## 12. GitHub Discussions

GitHub Discussions provides a place for community conversations.

### Uses

- Ask questions.
- Share ideas.
- Discuss features.
- Help other developers.
- Share announcements.

Discussions are useful for conversations that do not require a code change.

## 13. GitHub Releases

GitHub Releases allows developers to publish important versions of their software.

### Features

- Version information.
- Release notes.
- Downloadable assets.
- Release history.

### Create a Release

1. Open the repository.
2. Navigate to Releases.
3. Select Draft a new release.
4. Choose or create a tag.
5. Add a release title.
6. Write release notes.
7. Publish the release.

## 14. GitHub Packages

GitHub Packages is a package hosting service integrated with GitHub.

It supports package registries such as:

- npm.
- Maven.
- NuGet.
- RubyGems.
- Docker-compatible container images.

It helps developers publish and manage software packages.

## 15. GitHub Webhooks

Webhooks allow GitHub to send HTTP notifications to external services when specific repository events occur.

### Common Events

- Push.
- Pull request.
- Issue creation.
- Release publication.
- Repository updates.

### Uses

- Trigger external automation.
- Notify applications.
- Integrate development tools.
- Connect external services.

## 16. GitHub REST API

GitHub REST API allows applications to interact with GitHub programmatically.

### Common Uses

- Retrieve repository information.
- List issues.
- Create pull requests.
- Manage releases.
- Access user information.

Example public repository request:

```http
GET https://api.github.com/repos/octocat/Hello-World
```

API access and permissions depend on the requested resource and authentication method.

## 17. GitHub GraphQL API

GitHub GraphQL API allows developers to request specific data using GraphQL queries.

### Advantages

- Request related data together.
- Select only required fields.
- Reduce unnecessary data transfer.
- Work with complex GitHub data.

## 18. GitHub Organizations

Organizations allow teams and companies to manage repositories under a shared account.

### Features

- Centralized repository management.
- Team permissions.
- Organization members.
- Security policies.
- Shared project management.

## 19. GitHub Teams

Teams help organizations manage members and repository access.

### Benefits

- Group members by responsibility.
- Assign repository permissions.
- Simplify access management.
- Improve collaboration.

## 20. Repository Permissions

GitHub provides different access levels.

| Permission | Description |
|---|---|
| Read | View and clone repositories |
| Triage | Manage issues and pull requests |
| Write | Push changes |
| Maintain | Manage repository without sensitive administrative actions |
| Admin | Full repository control |

Actual permissions can vary depending on repository and organization settings.

## 21. GitHub Forks

A fork is a personal copy of another user's repository.

### Uses

- Contribute to open-source projects.
- Experiment with code.
- Suggest improvements.
- Create pull requests.

### Basic Fork Workflow

1. Open the original repository.
2. Select Fork.
3. Create your fork.
4. Clone your fork locally.
5. Make changes.
6. Push changes to your fork.
7. Create a pull request.

## 22. GitHub Actions Secrets

GitHub Actions Secrets securely stores sensitive values used in workflows.

### Examples

- API tokens.
- Deployment credentials.
- Service passwords.

Secrets can be configured in repository or organization settings.

Access to secrets is controlled by GitHub permissions and workflow rules.

## 23. GitHub Environments

Environments help manage deployments to different stages.

Examples:

- Development.
- Testing.
- Staging.
- Production.

### Features

- Deployment protection rules.
- Environment-specific secrets.
- Required reviewers.
- Deployment history.

## 24. GitHub Marketplace

GitHub Marketplace provides applications and actions that extend GitHub functionality.

### Categories

- Code quality.
- Project management.
- Continuous integration.
- Security.
- Automation.
- Development tools.

Always review permissions and trustworthiness before installing an application.

## 25. GitHub CLI

GitHub CLI allows developers to interact with GitHub from the terminal.

### Login

```bash
gh auth login
```

### View Repository

```bash
gh repo view
```

### Clone Repository

```bash
gh repo clone owner/repository
```

### Create Repository

```bash
gh repo create
```

### List Pull Requests

```bash
gh pr list
```

### Create Pull Request

```bash
gh pr create
```

### List Issues

```bash
gh issue list
```

### Create Issue

```bash
gh issue create
```

## 26. GitHub Codespaces vs Local Development

| GitHub Codespaces | Local Development |
|---|---|
| Cloud-based environment | Runs on personal computer |
| Access through browser or supported editor | Uses locally installed tools |
| Cloud resources | Local hardware resources |
| Easy environment sharing | Requires local setup |

## 27. Best Practices

1. Write clear README files.
2. Use meaningful commit messages.
3. Protect important branches.
4. Review pull requests before merging.
5. Keep dependencies updated.
6. Never expose credentials.
7. Use GitHub Actions for automation.
8. Organize projects using GitHub Projects.
9. Add useful issue templates.
10. Maintain proper repository documentation.

## 28. Common Mistakes

1. Uploading API keys or passwords.
2. Giving unnecessary repository permissions.
3. Merging pull requests without reviewing changes.
4. Ignoring security alerts.
5. Writing unclear issue descriptions.
6. Using outdated dependencies.
7. Creating unnecessary workflow permissions.
8. Installing untrusted GitHub applications.

## 29. Practice Exercises

1. Create a GitHub repository.
2. Enable GitHub Pages for a static website.
3. Create a GitHub Actions workflow.
4. Explore GitHub Projects.
5. Create an issue in your repository.
6. Create a pull request using a feature branch.
7. Create a GitHub Release.
8. Explore GitHub Codespaces.
9. Install and explore GitHub CLI.
10. Review repository security settings.

## 30. GitHub Advanced Interview Questions

**Q1. What is GitHub Actions?**

GitHub Actions is a platform used to automate software development workflows.

**Q2. What is GitHub Pages?**

GitHub Pages is a service for hosting static websites.

**Q3. What is GitHub Codespaces?**

It is a cloud-based development environment.

**Q4. What is GitHub Copilot?**

It is an AI-powered coding assistant.

**Q5. What is Dependabot?**

Dependabot helps update project dependencies and identify vulnerabilities.

**Q6. What is Secret Scanning?**

It helps detect exposed credentials in repositories.

**Q7. What are Branch Protection Rules?**

They are rules that protect important branches from unwanted changes.

**Q8. What are GitHub Projects?**

GitHub Projects is a tool for organizing and tracking project work.

**Q9. What is a GitHub Release?**

A release is a published version of a software project.

**Q10. What is GitHub Packages?**

It is a service for hosting and managing software packages.

**Q11. What are Webhooks?**

Webhooks send notifications to external services when GitHub events occur.

**Q12. What is GitHub CLI?**

GitHub CLI is a command-line tool for interacting with GitHub.

**Q13. What is a GitHub Organization?**

An organization is a shared account for managing repositories and teams.

**Q14. What is the GitHub REST API?**

It allows applications to interact with GitHub using HTTP requests.

**Q15. What is the GitHub GraphQL API?**

It allows developers to request specific GitHub data using GraphQL queries.

## 31. Conclusion

GitHub Advanced features help developers manage professional projects, automate workflows, improve security, and collaborate with teams.

Learning these features is useful for modern software development and open-source contributions.