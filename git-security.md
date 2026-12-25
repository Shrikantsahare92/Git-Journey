Module 11: Git and GitHub Security

1. Introduction

Git and GitHub security means protecting source code, repositories, accounts, and sensitive information from unauthorized access.

Security is important because developers often work with private code, passwords, API keys, and project information.

Topics Covered

- Git and GitHub security fundamentals
- SSH authentication
- Personal Access Tokens
- Credential management
- ".gitignore"
- Secret protection
- Secret scanning
- Commit signing
- Repository permissions
- Secure GitHub Actions

---

2. Git and GitHub Security Fundamentals

Important security principles:

1. Keep your GitHub account secure.
2. Never publish passwords or API keys.
3. Use strong authentication.
4. Give users only the permissions they need.
5. Review code before merging.
6. Keep dependencies updated.
7. Protect important branches.

---

3. SSH Keys and Authentication

SSH stands for Secure Shell.

SSH keys allow secure authentication between your computer and GitHub.

SSH Key Types

- Public key: Added to your GitHub account.
- Private key: Kept securely on your computer.

Important: Never share your private key.

Generate an SSH Key

ssh-keygen -t ed25519 -C "your-email@example.com"

Start SSH Agent

eval "$(ssh-agent -s)"

Add SSH Key

ssh-add ~/.ssh/id_ed25519

Test SSH Connection

ssh -T git@github.com

Note: These agent commands are for Git Bash or compatible Unix-like terminals. Windows PowerShell has its own SSH agent setup.

---

4. Personal Access Tokens (PAT)

A Personal Access Token is an alternative authentication method used to access GitHub resources.

Uses

- Authenticate Git operations over HTTPS.
- Access GitHub APIs.
- Automate authorized tasks.

Token Types

- Fine-grained personal access tokens.
- Personal access tokens (classic).

Security Rules

- Use minimum required permissions.
- Set an expiration date.
- Never publish tokens.
- Never commit tokens to repositories.
- Revoke exposed tokens immediately.

A token should be treated like a password.

---

5. Credential Management

Credential management means securely storing and using authentication information.

Best Practices

- Use Git Credential Manager.
- Avoid storing passwords directly in scripts.
- Do not share authentication details.
- Remove credentials from devices you no longer use.
- Use SSH or secure HTTPS authentication.

Check Git Configuration

git config --list

Check Remote URL

git remote -v

Do not share terminal output publicly if it contains private information.

---

6. .gitignore and Sensitive Files

".gitignore" tells Git which untracked files and directories should be ignored.

Example .gitignore

# Environment files
.env
.env.local

# Dependencies
node_modules/

# Python cache
__pycache__/
*.pyc

# Build files
dist/
build/

# IDE files
.vscode/

# Operating system files
.DS_Store
Thumbs.db

Why Use .gitignore?

- Prevents unnecessary files from being committed.
- Helps protect local configuration files.
- Keeps repositories organized.

Important: ".gitignore" does not remove files that are already tracked by Git. If a sensitive file was committed, simply adding it to ".gitignore" is not enough.

---

7. Preventing Secret Leaks

Secrets include:

- API keys
- Passwords
- Access tokens
- Database credentials
- Private keys

How to Protect Secrets

1. Never hardcode credentials in source code.
2. Use environment variables.
3. Use GitHub Secrets for workflows.
4. Keep private configuration files out of repositories.
5. Review changes before committing.

Example

Instead of writing:

const apiKey = "YOUR_SECRET_KEY";

Use:

const apiKey = process.env.API_KEY;

The actual secret should be configured securely in the environment.

If a Secret Is Exposed

- Revoke or rotate it immediately.
- Check where it was used.
- Review relevant account activity.
- Remove it from the repository history when necessary.
- Do not assume deleting the latest file removes every copy.

---

8. Secret Scanning

Secret scanning helps identify exposed credentials in repositories.

Benefits

- Detects possible leaked secrets.
- Helps prevent unauthorized access.
- Supports safer development.

GitHub provides secret scanning features for eligible repositories and plans.

---

9. Commit Signing

Commit signing helps verify that a commit was created by someone who controls a particular signing key.

Git supports signing commits using GPG and SSH keys.

Sign a Commit Using GPG

git config --global user.signingkey YOUR_GPG_KEY_ID
git config --global commit.gpgsign true

Create a Signed Commit

git commit -S -m "Add signed commit"

View Commit Information

git log --show-signature

Signing helps verify authenticity, but it does not prove that the code itself is safe.

---

10. Repository Permissions

GitHub provides different access levels for repositories.

Common Repository Roles

Role| Access
Read| View and clone repository
Triage| Manage issues and pull requests
Write| Push changes
Maintain| Manage repository without some sensitive administrative permissions
Admin| Full repository administration

Best Practices

- Give access only to trusted users.
- Use the minimum required role.
- Review collaborators regularly.
- Remove unnecessary access.
- Protect important branches.

---

11. Secure GitHub Actions

GitHub Actions workflows should follow security best practices.

Important Practices

1. Never hardcode passwords or tokens.
2. Use GitHub Secrets for sensitive values.
3. Apply minimum required workflow permissions.
4. Review third-party actions.
5. Prefer verified full commit SHA references for important third-party actions.
6. Avoid exposing secrets to untrusted pull request code.

Example

name: Secure Workflow

on:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Run a command
        run: echo "Running a secure workflow"

This is a basic example. Real workflows should be reviewed and configured according to their requirements.

---

12. GitHub Security Policy

A "SECURITY.md" file explains how users can report security vulnerabilities.

Example

# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability,
please report it privately to the repository maintainer.

Do not publish sensitive vulnerability details
before the issue has been reviewed.

This file helps contributors understand the responsible reporting process.

---

13. Important Security Commands

Command| Purpose
"git status"| Check repository status
"git diff"| Review changes
"git diff --staged"| Review staged changes
"git log"| View commit history
"git remote -v"| Check remote URLs
"git config --list"| View Git configuration
"git check-ignore -v FILE"| Check why a file is ignored
"git ls-files"| List tracked files

---

14. Security Best Practices Checklist

- [ ] Use strong account authentication.
- [ ] Enable two-factor authentication.
- [ ] Protect SSH private keys.
- [ ] Never publish API keys.
- [ ] Use ".gitignore".
- [ ] Use GitHub Secrets.
- [ ] Review repository permissions.
- [ ] Protect the main branch.
- [ ] Keep dependencies updated.
- [ ] Review GitHub security alerts.
- [ ] Sign commits when appropriate.
- [ ] Review GitHub Actions permissions.

---

15. Practical Exercises

Exercise 1: Create a .gitignore File

Create a ".gitignore" file and add common temporary and configuration files.

Exercise 2: Check Git Configuration

Run:

git config --list

Understand the configuration values.

Exercise 3: Check Ignored Files

Run:

git check-ignore -v .env

Exercise 4: Explore GitHub Security

Open your repository's Security section and explore the available security features.

Exercise 5: Understand Repository Permissions

Explore repository access roles and understand their differences.

Exercise 6: Review Commit History

Run:

git log --oneline

Understand how Git stores project history.

---

16. Interview Questions and Answers

Q1. What is Git security?

Git security means protecting source code, commits, and repository information.

Q2. What is SSH?

SSH is a secure protocol used for authentication and communication.

Q3. What is a Personal Access Token?

A PAT is a token used to authenticate with GitHub.

Q4. What is .gitignore?

It tells Git which untracked files should be ignored.

Q5. What is secret scanning?

It helps detect exposed credentials in repositories.

Q6. What is commit signing?

Commit signing helps verify the authenticity of a commit.

Q7. What is GitHub Secrets?

It securely stores sensitive information used by GitHub Actions and other supported workflows.

Q8. Why should API keys not be committed?

Because unauthorized people could access services or resources using those credentials.

Q9. What is two-factor authentication?

It adds another verification step when signing in.

Q10. What is the principle of least privilege?

It means giving users and applications only the permissions they need.

---

17. Conclusion

Git and GitHub security are essential skills for every developer.

By understanding authentication, SSH keys, Personal Access Tokens, ".gitignore", secret scanning, commit signing, and repository permissions, developers can protect their projects and work more safely.

Module 11 completed: Git and GitHub Security.

Next Module: Practical Git and GitHub Projects.