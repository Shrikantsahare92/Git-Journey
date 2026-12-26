# Git Security

## 1. Introduction

Git Security means protecting Git repositories, source code, credentials, and project history from unauthorized access and accidental exposure.

Security is important for every developer and software project.

## 2. Importance of Git Security

- Protects source code.
- Prevents credential leaks.
- Controls repository access.
- Reduces security risks.
- Protects project history.
- Improves team collaboration.

## 3. Common Git Security Risks

1. Uploading passwords to GitHub.
2. Exposing API keys.
3. Sharing private access tokens.
4. Giving unnecessary repository permissions.
5. Using outdated dependencies.
6. Downloading untrusted code.
7. Accidentally publishing private files.

## 4. Protect Sensitive Information

Never store sensitive information directly in source code.

Examples:

- Passwords.
- API keys.
- Database credentials.
- Access tokens.
- Private certificates.

Use environment variables or an appropriate secrets manager.

Example:

```javascript
const apiKey = process.env.API_KEY;
```

Do not commit real secret values.

## 5. Using .gitignore

The `.gitignore` file tells Git which untracked files and directories to ignore.

Example:

```gitignore
.env
.env.local
*.log
node_modules/
config/secrets.json
```

Important: `.gitignore` does not automatically remove files that are already tracked by Git.

## 6. Remove a Sensitive File from Tracking

To stop tracking a file while keeping it locally:

```bash
git rm --cached .env
```

Then commit the change:

```bash
git add .gitignore
git commit -m "chore: stop tracking environment file"
```

If a secret was already pushed, removing the file from the latest commit is not enough. Treat the secret as exposed and rotate or revoke it.

## 7. GitHub Authentication Security

GitHub supports secure authentication methods.

Common methods include:

- Personal Access Tokens.
- SSH keys.
- GitHub CLI authentication.
- Supported credential managers.

Never share your authentication credentials.

## 8. Personal Access Tokens

Personal Access Tokens provide an alternative to password-based Git authentication.

Best practices:

1. Use the minimum required permissions.
2. Set an expiration date.
3. Store tokens securely.
4. Never upload tokens to repositories.
5. Revoke unused or exposed tokens.

## 9. SSH Authentication

SSH keys allow secure authentication between your computer and GitHub.

### Generate an SSH Key

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

### Start SSH Agent

```bash
eval "$(ssh-agent -s)"
```

### Add the SSH Key

```bash
ssh-add ~/.ssh/id_ed25519
```

### Test Connection

```bash
ssh -T git@github.com
```

Follow GitHub's official setup instructions for your operating system.

## 10. Two-Factor Authentication

Two-Factor Authentication (2FA) adds another verification step to an account login.

Benefits:

- Improves account security.
- Reduces unauthorized access risks.
- Adds protection if a password is compromised.

Enable 2FA in your GitHub account security settings.

## 11. Repository Visibility

GitHub repositories can have different visibility settings.

| Type | Description |
|---|---|
| Public | Accessible to everyone |
| Private | Accessible only to authorized users |
| Internal | Accessible within supported enterprise organizations |

Choose visibility carefully before uploading project files.

## 12. Repository Permissions

GitHub provides different repository permission levels.

| Permission | Description |
|---|---|
| Read | View and clone |
| Triage | Manage issues and pull requests |
| Write | Push changes |
| Maintain | Manage repository |
| Admin | Full repository control |

Give collaborators only the permissions they need.

## 13. Signed Commits

Signed commits help verify the identity associated with a commit.

Git supports commit signing using methods such as GPG and SSH.

Example:

```bash
git config --global commit.gpgsign true
```

This enables commit signing by default when the signing method is configured correctly.

## 14. GitHub Secret Scanning

Secret Scanning helps identify exposed credentials in GitHub repositories.

It can detect supported secret patterns and alert repository owners.

Benefits:

- Helps identify leaked credentials.
- Supports security monitoring.
- Reduces risks from exposed secrets.

## 15. Dependabot

Dependabot helps keep dependencies updated and identifies known vulnerabilities.

Benefits:

- Dependency update alerts.
- Security vulnerability alerts.
- Automated update pull requests.

Review dependency updates before merging them.

## 16. Code Scanning

Code Scanning helps identify potential security vulnerabilities and coding problems.

It can be integrated into GitHub workflows using supported analysis tools.

## 17. Branch Protection

Branch protection rules help protect important branches such as `main`.

Common settings:

- Require pull request reviews.
- Require status checks.
- Restrict direct pushes.
- Require conversation resolution.
- Require signed commits when appropriate.

## 18. Secure Git Workflow

A secure development workflow includes:

1. Authenticate securely.
2. Clone the correct repository.
3. Keep secrets outside source code.
4. Review changes before committing.
5. Use meaningful commits.
6. Review pull requests.
7. Run security checks.
8. Update dependencies.
9. Protect important branches.
10. Monitor repository security alerts.

## 19. What to Do if a Secret Is Exposed

If a password, token, or API key is accidentally published:

1. Revoke or rotate the exposed credential immediately.
2. Check for unauthorized usage.
3. Review repository access and activity.
4. Remove the secret from current files.
5. Follow the appropriate history-cleaning procedure if needed.
6. Notify the responsible team or service owner.

Deleting a secret from a commit does not guarantee that all copies have disappeared.

## 20. Git Security Commands

| Command | Purpose |
|---|---|
| `git status` | Check repository changes |
| `git diff` | Review file changes |
| `git log` | View commit history |
| `git remote -v` | View remote URLs |
| `git config --list` | View Git configuration |
| `git check-ignore -v .env` | Check ignore rules |
| `git ls-files` | List tracked files |

## 21. Common Security Mistakes

1. Committing `.env` files.
2. Publishing API keys.
3. Sharing personal access tokens.
4. Using weak authentication.
5. Giving excessive permissions.
6. Ignoring security alerts.
7. Using untrusted dependencies.
8. Forgetting to rotate exposed credentials.

## 22. Best Practices

- Use strong authentication.
- Enable two-factor authentication.
- Keep sensitive information out of Git.
- Use `.gitignore` correctly.
- Review changes before pushing.
- Use minimum required permissions.
- Keep dependencies updated.
- Protect important branches.
- Monitor security alerts.
- Rotate exposed credentials immediately.

## 23. Practice Exercises

1. Create a `.gitignore` file.
2. Add `.env` to `.gitignore`.
3. Check whether `.env` is ignored.
4. Review repository visibility settings.
5. Explore GitHub security settings.
6. Enable two-factor authentication.
7. Explore Dependabot alerts.
8. Review repository permissions.
9. Explore branch protection settings.
10. Learn how to manage exposed credentials safely.

## 24. Git Security Interview Questions

**Q1. What is Git Security?**

Git Security protects repositories, source code, and credentials.

**Q2. What is a .gitignore file?**

It tells Git which untracked files should be ignored.

**Q3. What is a Personal Access Token?**

It is a token used to authenticate with supported GitHub services.

**Q4. What is SSH authentication?**

It uses SSH keys to authenticate securely with GitHub.

**Q5. What is Two-Factor Authentication?**

It adds another verification step during login.

**Q6. What is Secret Scanning?**

It helps detect exposed credentials in repositories.

**Q7. What is Dependabot?**

It helps update dependencies and identify vulnerabilities.

**Q8. What are signed commits?**

Signed commits help verify the identity associated with a commit.

**Q9. Why should API keys not be committed?**

Because exposed API keys can be misused by unauthorized people.

**Q10. What should you do if a token is exposed?**

Revoke or rotate it immediately and investigate possible unauthorized usage.

## 25. Conclusion

Git Security is an important part of software development.

Using secure authentication, proper permissions, secret management, and security checks helps protect repositories and maintain safe development workflows.