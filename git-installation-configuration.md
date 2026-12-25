Git Installation and Configuration

1. Introduction

Git is a free and open-source distributed version control system. Before using Git, we need to install it on our computer and configure some basic settings.

This module explains how to install Git, configure user information, and verify the installation.

2. System Requirements

Before installing Git, make sure you have:

- A computer running Windows, macOS, or Linux.
- Internet connection to download Git.
- Basic knowledge of using a terminal or command prompt.

3. Installing Git on Windows

Follow these steps:

1. Open the official Git website: https://git-scm.com/
2. Select the Download option.
3. Download the Windows installer.
4. Open the downloaded installer.
5. Follow the installation instructions.
6. Complete the installation using the recommended settings.

After installation, open PowerShell, Command Prompt, or Git Bash.

4. Verify Git Installation

Run this command:

git --version

It displays the installed Git version.

Example output:

git version 2.x.x

The exact version may be different depending on your installation.

5. Configure Your Git Username

Git uses a username to identify the author of commits.

Command:

git config --global user.name "Your Name"

Example:

git config --global user.name "Shrikant Sahare"

6. Configure Your Email Address

Set the email address associated with your Git commits.

Command:

git config --global user.email "your-email@example.com"

Use the email address associated with your GitHub account if you want your commits linked to your GitHub profile.

7. Understanding Git Configuration Levels

Git supports three main configuration levels.

System Level

Applies settings to every user on the computer.

git config --system

Global Level

Applies settings to the current operating system user.

git config --global

Local Level

Applies settings only to the current repository.

git config --local

Priority: Local settings override Global settings, and Global settings override System settings.

8. Configure the Default Branch Name

To use "main" as the default branch for newly initialized repositories:

git config --global init.defaultBranch main

This setting does not rename the current branch of an existing repository.

9. Configure Line Endings on Windows

Different operating systems can use different line-ending formats.

A commonly used Windows configuration is:

git config --global core.autocrlf true

This helps Git manage line endings when working across Windows and other operating systems.

10. View Git Configuration

To display all configuration settings:

git config --list

To check your username:

git config user.name

To check your email:

git config user.email

To view where a configuration value comes from:

git config --show-origin --list

11. Update Git Configuration

To change your username:

git config --global user.name "New Name"

To change your email:

git config --global user.email "new-email@example.com"

12. Remove a Configuration Setting

Example:

git config --global --unset user.name

This removes the global username setting. Configure it again before creating commits.

13. Common Installation Problems

Problem 1: Git is not recognized

Reason: Git may not be installed correctly or its executable directory may not be included in PATH.

Solution:

- Check whether Git is installed.
- Reopen the terminal after installation.
- Check the PATH configuration.

Problem 2: Author identity unknown

Reason: Git username or email has not been configured.

Solution:

git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"

Problem 3: Wrong username or email

Reason: Incorrect Git configuration.

Solution: Update the values using the configuration commands explained above.

14. Practical Exercises

Try these exercises:

1. Check your installed Git version.
2. Configure your Git username.
3. Configure your Git email.
4. Set the default branch to "main".
5. Display all Git configuration settings.
6. Check the source of your configuration values.

15. Interview Questions

Q1. What is Git?

Git is a distributed version control system used to track changes in source code.

Q2. How do you check the Git version?

Use "git --version".

Q3. What is the purpose of git config?

It is used to configure Git settings such as username, email, and default branch.

Q4. What is the difference between Global and Local configuration?

Global configuration applies to the current operating system user, while Local configuration applies only to a particular repository.

Q5. Which command sets the Git username?

"git config --global user.name "Your Name""

Q6. How do you display all Git settings?

Use "git config --list".

16. Summary

In this module, we learned how to install Git, verify its version, configure username and email, understand configuration levels, manage default branch settings, and troubleshoot common problems.

Next Module: Basic Git Commands and Practical Usage.

---

Learn. Practice. Build. Contribute.