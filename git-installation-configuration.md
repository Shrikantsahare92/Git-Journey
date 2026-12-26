# Git Installation and Configuration

## 1. Introduction

Git is a distributed version control system used to track changes in files and manage software development projects.

Before using Git, you need to install it and configure your identity.

This guide explains how to install Git on different operating systems and configure it correctly.

## 2. System Requirements

Git works on major operating systems:

- Windows
- macOS
- Linux

You should have:

- A supported operating system.
- Permission to install software.
- A terminal or command-line application.
- An internet connection for downloading Git.

## 3. Installing Git on Windows

Follow these steps:

1. Visit the official Git website.
2. Open the Downloads section.
3. Select Windows.
4. Download the Git installer.
5. Run the downloaded installer.
6. Follow the installation wizard.
7. Review the default configuration options.
8. Complete the installation.

Official website:

https://git-scm.com/

### Verify Installation

Open PowerShell, Command Prompt, or Git Bash.

Run:

```bash
git --version
```

Example output:

```text
git version 2.x.x
```

The exact version depends on the installed release.

## 4. Installing Git on macOS

Git can be installed through Apple's Command Line Tools or a supported package manager.

### Option 1: Command Line Tools

```bash
xcode-select --install
```

Follow the installation instructions.

### Option 2: Homebrew

If Homebrew is installed:

```bash
brew install git
```

Verify installation:

```bash
git --version
```

## 5. Installing Git on Linux

The installation command depends on the Linux distribution.

### Ubuntu and Debian

```bash
sudo apt update
sudo apt install git
```

### Fedora

```bash
sudo dnf install git
```

### Arch Linux

```bash
sudo pacman -S git
```

Verify installation:

```bash
git --version
```

## 6. Git Configuration

After installing Git, configure your author identity.

Git uses the configured name and email address when creating commits.

### Configure Username

```bash
git config --global user.name "Your Name"
```

### Configure Email

```bash
git config --global user.email "your-email@example.com"
```

Replace the example values with your own details.

**Important:** These settings identify the author of commits. They do not automatically authenticate you to GitHub.

## 7. Understanding Git Configuration Levels

Git supports three main configuration levels.

| Level | Description |
|---|---|
| System | Applies to all users on the computer |
| Global | Applies to the current operating system user |
| Local | Applies only to the current repository |

### System Configuration

```bash
git config --system user.name "Your Name"
```

System configuration generally requires administrative permissions.

### Global Configuration

```bash
git config --global user.name "Your Name"
```

### Local Configuration

Run this command inside a Git repository:

```bash
git config --local user.name "Project Author"
```

Local settings override global settings for that repository.

## 8. Configuration Priority

When the same setting exists at multiple configuration levels, Git generally uses this priority:

```text
System
   |
   v
Global
   |
   v
Local
```

The lower level takes priority over the higher level.

For example, a repository-specific username configured locally overrides the global username.

## 9. Viewing Git Configuration

View all effective configuration settings:

```bash
git config --list
```

View global configuration:

```bash
git config --global --list
```

View local configuration:

```bash
git config --local --list
```

View a particular setting:

```bash
git config user.name
git config user.email
```

Show where configuration values are defined:

```bash
git config --show-origin --list
```

## 10. Changing Git Configuration

To update your global username:

```bash
git config --global user.name "New Name"
```

To update your global email:

```bash
git config --global user.email "new-email@example.com"
```

To remove a global username:

```bash
git config --global --unset user.name
```

To remove a global email:

```bash
git config --global --unset user.email
```

To remove a local setting:

```bash
git config --local --unset user.name
```

## 11. Default Branch Configuration

Git allows you to choose the default branch name for newly initialized repositories.

For example, set the default branch to `main`:

```bash
git config --global init.defaultBranch main
```

Verify the setting:

```bash
git config --global init.defaultBranch
```

This setting affects newly initialized repositories. It does not automatically rename existing branches.

## 12. Line Ending Configuration

Different operating systems may use different line-ending conventions.

- Windows commonly uses CRLF.
- Linux and macOS commonly use LF.

Git provides the `core.autocrlf` setting to help manage line endings.

### Windows

A commonly used setting is:

```bash
git config --global core.autocrlf true
```

### macOS and Linux

A commonly used setting is:

```bash
git config --global core.autocrlf input
```

The appropriate setting can depend on project requirements and repository attributes.

## 13. Git Editor Configuration

Git may open a text editor when you create certain commits or perform other operations.

You can configure the default editor.

### Visual Studio Code

```bash
git config --global core.editor "code --wait"
```

### Vim

```bash
git config --global core.editor "vim"
```

The `--wait` option makes Git wait until the VS Code editing window is closed.

## 14. Git Configuration File Locations

Git stores configuration in different files depending on the configuration level.

| Configuration | Typical Location |
|---|---|
| System | Git installation's system configuration |
| Global | `~/.gitconfig` or `~/.config/git/config` |
| Local | `.git/config` inside the repository |

The exact locations can vary by operating system and installation.

To inspect the source of configuration values:

```bash
git config --show-origin --list
```

## 15. Connecting Git with GitHub

Git and GitHub work together, but they serve different purposes.

- Git manages version history.
- GitHub hosts remote repositories.
- Git communicates with GitHub using HTTPS or SSH.

### HTTPS

A remote URL commonly looks like:

```text
https://github.com/username/repository.git
```

GitHub authentication may require a supported authentication method, such as a Personal Access Token or credential manager.

Your Git account password is not accepted as a substitute for a Personal Access Token in ordinary HTTPS Git authentication.

### SSH

An SSH remote URL commonly looks like:

```text
git@github.com:username/repository.git
```

SSH uses a key pair for authentication.

## 16. Checking Git Installation and Configuration

Use these commands to verify your setup.

```bash
git --version

git config user.name

git config user.email

git config --global --list

git config --show-origin --list
```

You should confirm that the configured identity is correct before making commits.

## 17. Troubleshooting Common Problems

### Problem 1: Git command is not recognized

Possible reason:

- Git is not installed.
- Git was not added to the system PATH.
- The terminal was opened before installation completed.

Solution:

1. Verify that Git is installed.
2. Restart the terminal.
3. Check the PATH configuration.
4. Reinstall Git if necessary.

### Problem 2: Author identity unknown

Example error:

```text
Author identity unknown
```

Solution:

```bash
git config --global user.name "Your Name"

git config --global user.email "your-email@example.com"
```

### Problem 3: Wrong username or email

Update the configuration:

```bash
git config --global user.name "Correct Name"

git config --global user.email "correct-email@example.com"
```

### Problem 4: Permission denied

Possible causes:

- Incorrect repository permissions.
- Authentication problems.
- Incorrect SSH key configuration.

Check your remote URL:

```bash
git remote -v
```

Verify that you have the required repository access.

### Problem 5: Incorrect default branch

Set the default branch for future repositories:

```bash
git config --global init.defaultBranch main
```

## 18. Best Practices

1. Configure your Git identity before creating commits.
2. Use a consistent author name and email.
3. Use local configuration only when repository-specific identity is required.
4. Review configuration before making commits.
5. Keep Git updated.
6. Use secure authentication methods.
7. Never share private SSH keys or access tokens.
8. Understand line-ending settings before changing them.
9. Use meaningful commit messages.
10. Verify Git installation after setup.

## 19. Practice Exercises

Complete these exercises to understand Git installation and configuration.

1. Download and install Git.
2. Check the installed Git version.
3. Configure your global username.
4. Configure your global email.
5. Display global configuration.
6. Create a new repository.
7. Configure a local username.
8. Compare global and local settings.
9. Set the default branch to `main`.
10. Inspect configuration origins.
11. Configure your preferred Git editor.
12. Check your line-ending configuration.
13. Review your remote repository URL.

## 20. Git Installation and Configuration Interview Questions

### Q1. What is Git?

Git is a distributed version control system used to track changes in files.

### Q2. How do you check the Git version?

Use:

```bash
git --version
```

### Q3. How do you configure a Git username?

Use:

```bash
git config --global user.name "Your Name"
```

### Q4. How do you configure a Git email?

Use:

```bash
git config --global user.email "your-email@example.com"
```

### Q5. What are the three Git configuration levels?

System, Global, and Local.

### Q6. What is the difference between Global and Local configuration?

Global configuration applies to the current user, while Local configuration applies only to a specific repository.

### Q7. Which configuration level has the highest priority?

Local configuration generally takes priority over Global and System configuration when the same setting is defined at each level.

### Q8. How do you view Git configuration?

Use:

```bash
git config --list
```

### Q9. How do you remove a global username?

Use:

```bash
git config --global --unset user.name
```

### Q10. How do you set the default branch name?

Use:

```bash
git config --global init.defaultBranch main
```

### Q11. What is `core.autocrlf`?

It is a Git setting that helps manage line-ending conversions.

### Q12. What is the purpose of `core.editor`?

It specifies the editor Git should use for operations that require text editing.

### Q13. Does configuring a Git email authenticate you to GitHub?

No. It sets the author email used in commits. GitHub authentication is handled separately.

### Q14. What is the difference between HTTPS and SSH?

HTTPS uses an HTTPS-based remote connection and supported credential authentication, while SSH uses an SSH key pair for authentication.

### Q15. Where is local Git configuration stored?

It is stored in the `.git/config` file inside the repository.

## Conclusion

Installing and configuring Git correctly is the first step toward effective version control.

Understanding configuration levels, author identity, authentication, and line endings helps developers avoid common problems.

With a properly configured Git environment, you can confidently manage repositories and collaborate on software projects.

---

**Keep Learning. Keep Building. Keep Improving!**