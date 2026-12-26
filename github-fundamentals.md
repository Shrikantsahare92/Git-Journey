GitHub Fundamentals

1. Introduction to GitHub

GitHub is an online platform used to host Git repositories and collaborate on software development projects.

It helps developers store code, track changes, manage projects, and work together.

GitHub is built around Git, a distributed version control system.

2. Git vs GitHub

Git| GitHub
A version control system.| An online code hosting platform.
Works locally on your computer.| Hosts repositories online.
Tracks changes in files.| Supports collaboration and code sharing.
Uses commands such as commit and branch.| Provides pull requests, issues, and discussions.

3. Creating a GitHub Account

Basic steps:

1. Visit https://github.com
2. Select Sign up.
3. Enter your email address.
4. Create a username and password.
5. Complete the verification process.
6. Sign in to your account.

Keep your account secure and never share your password or authentication tokens.

4. GitHub Profile

A GitHub profile represents a developer's public presence on GitHub.

It can include:

- Profile name.
- Profile picture.
- Bio.
- Location (optional).
- Website or portfolio link.
- Social links.
- Public repositories.
- Contribution activity.

A clear and professional profile helps other developers understand your work.

5. Creating a GitHub Repository

A repository is a place where project files and their version history are stored.

Steps:

1. Sign in to GitHub.
2. Click the New repository option.
3. Enter a repository name.
4. Add a short description.
5. Choose Public or Private visibility.
6. Optionally initialize it with a README.
7. Click Create repository.

6. Public vs Private Repositories

Public Repository| Private Repository
Visible to everyone.| Access is restricted.
Can be discovered by other developers.| Only authorized users can access it.
Useful for open-source projects.| Useful for private or restricted projects.

Choose visibility according to your project's requirements.

7. Understanding README.md

A README file introduces a project and explains how to use it.

It is commonly written in Markdown.

A good README can contain:

- Project title.
- Project description.
- Features.
- Technologies used.
- Installation instructions.
- Usage instructions.
- Screenshots.
- Contribution guidelines.
- License information.
- Contact details.

Example:

# My Project

A simple project created to learn Git and GitHub.

## Features
- Easy to understand
- Beginner-friendly
- Simple interface

## Technologies
- HTML
- CSS
- JavaScript

8. Understanding Markdown

Markdown is a lightweight markup language used to format text.

Common Markdown syntax:

Syntax| Purpose
"# Heading"| Main heading
"## Heading"| Subheading
"**Text**"| Bold text
"*Text*"| Italic text
"- Item"| Bullet list
"[Title](URL)"| Link
"![Alt](image.png)"| Image
"`code`"| Inline code

Markdown is widely used in GitHub documentation.

9. Understanding .gitignore

".gitignore" is a configuration file that tells Git which untracked files and directories to ignore.

Example:

node_modules/
.env
*.log
dist/
__pycache__/

Important points:

- It helps prevent unnecessary files from being added.
- It helps avoid accidentally tracking local configuration files.
- It does not automatically stop tracking files that Git already tracks.

10. Forking a Repository

A fork is a personal copy of another user's repository under your GitHub account.

It is commonly used in open-source development.

Basic steps:

1. Open the original repository.
2. Click Fork.
3. Select your account.
4. Create the fork.

You can then clone your fork, make changes, and propose those changes to the original project through a pull request.

11. Star and Watch

Star

- Shows appreciation for a repository.
- Helps you bookmark interesting projects.
- Makes it easier to find projects later.

Watch

- Lets you receive notifications about repository activity.
- Notification settings can be customized.

A star and a watch have different purposes.

12. GitHub Issues

Issues help developers track tasks, bugs, questions, and improvements.

Common uses:

- Report bugs.
- Suggest features.
- Discuss problems.
- Track project tasks.
- Assign work to contributors.

A well-written issue should include a clear title, description, and relevant information.

13. GitHub Discussions

GitHub Discussions provides a space for community conversations.

It can be used for:

- Questions and answers.
- Announcements.
- Ideas.
- General discussions.
- Community support.

Issues are generally used for actionable work, while Discussions are useful for broader conversations.

14. Pull Requests

A pull request (PR) proposes changes from one branch into another.

It allows contributors to review and discuss code before merging.

Basic workflow:

1. Fork a repository if required.
2. Clone your fork.
3. Create a new branch.
4. Make changes.
5. Commit the changes.
6. Push your branch.
7. Open a pull request.
8. Respond to feedback.
9. Wait for review and merging.

Pull requests are an important part of collaborative development.

15. GitHub Releases

Releases help developers publish specific versions of their projects.

A release may include:

- Version number.
- Release title.
- Description of changes.
- Downloadable project files.
- Release notes.

Example version names:

- v1.0.0
- v1.1.0
- v2.0.0

Releases help users understand which version of a project they are using.

16. Git Tags

Tags identify specific points in a repository's history.

They are commonly used to mark software versions.

Create a tag:

git tag v1.0.0

List tags:

git tag

Push a tag:

git push origin v1.0.0

Create an annotated tag:

git tag -a v1.0.0 -m "First stable release"

Tags and branches are different: branches move as new commits are added, while tags normally identify a fixed point in history.

17. GitHub Pages

GitHub Pages is a service for hosting static websites directly from a GitHub repository.

It supports common static website files such as:

- HTML
- CSS
- JavaScript

Basic publishing steps:

1. Open your repository.
2. Go to Settings.
3. Select Pages.
4. Choose a publishing source, such as a branch.
5. Select the folder.
6. Save the settings.
7. Wait for the website to be published.

GitHub Pages is useful for portfolios, documentation, and project websites.

18. Repository Settings

Repository settings help manage how a project works.

Common settings include:

- Repository name and description.
- Public or private visibility.
- Collaborator access.
- Branch protection rules.
- GitHub Pages.
- Webhooks and integrations.
- Security features.

Only change settings when you understand their effect.

19. Collaborators and Permissions

Repository owners can give other users access to collaborate.

Common permission levels include:

Permission| General Access
Read| View and download repository content.
Triage| Manage issues and pull requests without writing code.
Write| Contribute code and manage certain repository activities.
Maintain| Manage repository tasks without full administrative access.
Admin| Manage repository settings and access.

Give users only the permissions they need.

20. GitHub Actions

GitHub Actions is a platform for automating software development workflows.

It can be used for:

- Running tests.
- Building applications.
- Checking code quality.
- Automating deployments.
- Running scheduled tasks.

Workflows are generally defined using YAML files inside:

.github/workflows/

Example workflow file name:

ci.yml

21. GitHub Codespaces

GitHub Codespaces provides a cloud-based development environment.

Developers can work on repositories without setting up the complete development environment on their local computers.

It supports coding through a browser-based environment and compatible development tools.

22. GitHub Security Features

GitHub provides features that help improve repository security.

Examples include:

- Dependabot alerts.
- Secret scanning.
- Code scanning.
- Branch protection rules.
- Security policies.

Good security practices:

1. Never commit passwords or API keys.
2. Use ".gitignore" appropriately.
3. Review repository permissions.
4. Keep dependencies updated.
5. Enable suitable security features.
6. Use secure authentication methods.

23. GitHub Contribution Graph

The contribution graph displays a user's contribution activity over time.

Activities may include:

- Commits.
- Pull requests.
- Issues.
- Certain other contributions.

Not every activity automatically appears in the graph. Contributions must meet GitHub's eligibility and display rules.

Focus on meaningful work and consistent learning rather than increasing contribution counts artificially.

24. Basic GitHub Workflow

A typical workflow:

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

25. Important GitHub Terms

Term| Meaning
Repository| Project storage space.
Fork| Personal copy of another repository.
Star| Bookmark or appreciation for a repository.
Watch| Receive repository notifications.
Issue| Track a bug, task, or discussion item.
Pull Request| Propose changes for review and merging.
Release| Publish a version of a project.
Tag| Mark a specific commit.
README| Project introduction and documentation.
GitHub Pages| Host a static website.
Actions| Automate development workflows.
Codespaces| Cloud development environment.

26. Practice Exercises

1. Create a GitHub account.
2. Customize your GitHub profile.
3. Create a public repository.
4. Add a README file.
5. Create and configure a ".gitignore" file.
6. Fork an existing public repository.
7. Star and watch a repository.
8. Explore GitHub Issues and Discussions.
9. Create a Git tag.
10. Explore GitHub Pages.
11. Review repository settings.
12. Explore GitHub Actions.

27. GitHub Interview Questions

Q1. What is GitHub?

GitHub is an online platform for hosting Git repositories and collaborating on software projects.

Q2. What is a repository?

A repository stores project files and their version history.

Q3. What is a fork?

A fork is a personal copy of another repository.

Q4. What is a pull request?

A pull request proposes changes from one branch to another for review.

Q5. What is README.md?

It is a documentation file that explains a project.

Q6. What is .gitignore?

It tells Git which untracked files and folders to ignore.

Q7. What is GitHub Pages?

It is a service for hosting static websites from GitHub repositories.

Q8. What is GitHub Actions?

It automates software development workflows.

Q9. What is the difference between a star and a watch?

A star bookmarks or appreciates a project, while a watch subscribes to repository notifications.

Q10. What is a GitHub release?

A release publishes a particular version of a project.

28. Conclusion

GitHub is an important platform for modern software development. It helps developers manage repositories, collaborate with teams, contribute to open-source projects, and publish websites.

Learning GitHub fundamentals builds a strong foundation for professional development and collaborative programming.