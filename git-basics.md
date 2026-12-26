# Git Basics

## 1. Introduction to Git Basics

Git is a distributed version control system used to track changes in files and manage source code.

It helps developers maintain project history, work on different versions, and collaborate with other developers.

## 2. Installing Git

Git can be installed on Windows, macOS, and Linux.

### Windows

1. Visit https://git-scm.com/
2. Download Git for Windows.
3. Run the installer.
4. Follow the installation instructions.
5. Open PowerShell or Git Bash.
6. Verify the installation.

```bash
git --version
```

### macOS

Git can be installed using the available package manager or Apple's developer tools.

```bash
git --version
```

### Linux

On Debian or Ubuntu-based systems:

```bash
sudo apt update
sudo apt install git
```

Verify the installation:

```bash
git --version
```

## 3. Git Configuration

Before creating commits, configure your name and email address.

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

View the configuration:

```bash
git config --global --list
```

### Configuration Levels

| Level | Description |
|---|---|
| System | Applies to all users on the computer |
| Global | Applies to the current user |
| Local | Applies only to the current repository |

Example of local configuration:

```bash
git config --local user.name "Project Name"
```

## 4. Creating a Git Repository

A Git repository stores project files and their version history.

Create a project folder and move into it:

```bash
mkdir my-project
cd my-project
```

Initialize Git:

```bash
git init
```

Git creates a hidden `.git` directory that stores repository information.

## 5. Checking Repository Status

The `git status` command displays the current state of the working directory and staging area.

```bash
git status
```

It helps identify:

- Modified files
- Untracked files
- Staged changes
- Branch information
- Files ready to commit

## 6. Understanding the Three Main Areas

Git uses three important areas:

### Working Directory

The working directory contains the project files where changes are made.

### Staging Area

The staging area contains changes selected for the next commit.

### Local Repository

The local repository stores committed project history.

### Basic Workflow

```text
Working Directory
        |
        | git add
        v
Staging Area
        |
        | git commit
        v
Local Repository
```

## 7. Adding Files to the Staging Area

The `git add` command stages changes.

Add one file:

```bash
git add index.html
```

Add multiple files:

```bash
git add index.html style.css
```

Add all changes in the current directory:

```bash
git add .
```

Check the staging status:

```bash
git status
```

## 8. Creating Commits

A commit saves staged changes in the local repository.

```bash
git commit -m "Add initial project files"
```

### Good Commit Message Practices

- Keep messages short and meaningful.
- Describe the changes clearly.
- Use action-oriented words.
- Avoid unclear messages such as `update` or `changes`.

Examples:

```bash
git commit -m "Add login page"
git commit -m "Fix navigation menu"
git commit -m "Update project documentation"
```

## 9. Viewing Commit History

Use `git log` to view commit history.

```bash
git log
```

Compact commit history:

```bash
git log --oneline
```

Show the latest three commits:

```bash
git log -3 --oneline
```

Show commits with a graphical branch representation:

```bash
git log --oneline --graph --all
```

## 10. Viewing Changes with Git Diff

The `git diff` command displays differences between file versions.

Show unstaged changes:

```bash
git diff
```

Show staged changes:

```bash
git diff --staged
```

Compare two commits:

```bash
git diff commit1 commit2
```

## 11. Viewing a Commit

The `git show` command displays information about a particular commit.

```bash
git show
```

View a specific commit:

```bash
git show <commit-hash>
```

## 12. Removing Files

The `git rm` command removes a tracked file from the working directory and stages its deletion.

```bash
git rm filename.txt
```

To stop tracking a file but keep it locally:

```bash
git rm --cached filename.txt
```

## 13. Renaming and Moving Files

The `git mv` command renames or moves a tracked file.

Rename a file:

```bash
git mv old-name.txt new-name.txt
```

Move a file:

```bash
git mv file.txt documents/file.txt
```

## 14. Ignoring Files

A `.gitignore` file specifies untracked files and directories that Git should ignore.

Example:

```gitignore
node_modules/
.env
*.log
__pycache__/
*.pyc
```

Important: `.gitignore` does not automatically stop tracking files that are already tracked by Git.

## 15. Cloning a Repository

The `git clone` command creates a local copy of an existing repository.

```bash
git clone <repository-url>
```

Example:

```bash
git clone https://github.com/user/project.git
```

Move into the cloned directory:

```bash
cd project
```

## 16. Connecting a Remote Repository

A remote is a reference to another repository, commonly hosted on GitHub.

Add a remote:

```bash
git remote add origin <repository-url>
```

View configured remotes:

```bash
git remote -v
```

Change a remote URL:

```bash
git remote set-url origin <new-url>
```

## 17. Pushing Changes

The `git push` command uploads local commits to a remote repository.

```bash
git push origin main
```

For the first push of a new branch:

```bash
git push -u origin main
```

The `-u` option sets the upstream tracking relationship.

## 18. Pulling Changes

The `git pull` command fetches remote changes and integrates them into the current branch.

```bash
git pull origin main
```

Use pull when you need to update your local branch with remote changes.

## 19. Fetching Changes

The `git fetch` command downloads updates from a remote repository without automatically merging them into the current branch.

```bash
git fetch origin
```

Difference between fetch and pull:

| Git Fetch | Git Pull |
|---|---|
| Downloads remote updates | Downloads and integrates remote updates |
| Does not automatically merge | Integrates changes using merge or configured strategy |
| Useful for reviewing updates | Useful for updating the current branch |

## 20. Branch Basics

A branch is an independent line of development.

Create a branch:

```bash
git branch feature-login
```

List branches:

```bash
git branch
```

Switch branches:

```bash
git switch feature-login
```

Create and switch to a new branch:

```bash
git switch -c feature-login
```

## 21. Common Git Commands Reference

| Command | Purpose |
|---|---|
| `git --version` | Check Git version |
| `git init` | Initialize repository |
| `git status` | Check repository status |
| `git add` | Stage changes |
| `git commit` | Save staged changes |
| `git log` | View commit history |
| `git diff` | View changes |
| `git show` | Display commit details |
| `git rm` | Remove tracked files |
| `git mv` | Rename or move files |
| `git clone` | Clone repository |
| `git remote -v` | View remote URLs |
| `git fetch` | Download remote updates |
| `git pull` | Fetch and integrate updates |
| `git push` | Upload commits |
| `git branch` | Manage branches |
| `git switch` | Switch branches |

## 22. Complete Basic Git Workflow

Follow this workflow when working on a project:

### Step 1: Create or open a project

```bash
mkdir git-practice
cd git-practice
```

### Step 2: Initialize Git

```bash
git init
```

### Step 3: Create a file

```bash
echo "Learning Git Basics" > README.md
```

### Step 4: Check status

```bash
git status
```

### Step 5: Stage the file

```bash
git add README.md
```

### Step 6: Commit the file

```bash
git commit -m "Add initial README"
```

### Step 7: Review commit history

```bash
git log --oneline
```

## 23. Common Git Mistakes

| Mistake | Solution |
|---|---|
| Forgetting to stage files | Run `git add` |
| Empty commit message | Provide a meaningful message |
| Wrong branch | Check using `git branch` |
| Uncommitted changes | Check using `git status` |
| Incorrect remote URL | Check using `git remote -v` |
| Committing unnecessary files | Configure `.gitignore` |
| Confusing fetch and pull | Understand their different purposes |

## 24. Git Best Practices

1. Check repository status regularly.
2. Write meaningful commit messages.
3. Commit related changes together.
4. Use branches for separate features.
5. Keep commits focused.
6. Avoid committing passwords and API keys.
7. Use `.gitignore` appropriately.
8. Pull remote changes when necessary.
9. Review changes before committing.
10. Maintain clear project documentation.

## 25. Practice Exercises

Complete these exercises to improve your Git skills.

1. Install Git on your computer.
2. Configure your Git username and email.
3. Create a new project folder.
4. Initialize a Git repository.
5. Create three sample files.
6. Stage one file using `git add`.
7. Stage all files using `git add .`.
8. Create your first commit.
9. View commit history.
10. Modify a file and inspect changes using `git diff`.
11. Rename a file using `git mv`.
12. Remove a tracked file using `git rm`.
13. Create a `.gitignore` file.
14. Create a new branch.
15. Clone an existing repository.

## 26. Git Interview Questions

### Q1. What is Git?

Git is a distributed version control system used to track changes in files.

### Q2. What is a repository?

A repository stores project files and their version history.

### Q3. What is `git init`?

It initializes a new Git repository.

### Q4. What is `git add`?

It stages changes for the next commit.

### Q5. What is a commit?

A commit is a saved snapshot of staged changes.

### Q6. What is `git status`?

It displays the current state of the working directory and staging area.

### Q7. What is `git log`?

It displays the commit history.

### Q8. What is `git diff`?

It shows differences between versions of files.

### Q9. What is the staging area?

It is the area where selected changes are prepared before committing.

### Q10. What is a branch?

A branch is an independent line of development.

### Q11. What is the difference between Git and GitHub?

Git is a version control system, while GitHub is an online platform for hosting Git repositories and collaboration.

### Q12. What is `git clone`?

It creates a local copy of an existing repository.

### Q13. What is `git push`?

It uploads local commits to a remote repository.

### Q14. What is `git pull`?

It fetches remote changes and integrates them into the current branch.

### Q15. What is `.gitignore`?

It specifies untracked files and directories that Git should ignore.

### Q16. What is the difference between `git fetch` and `git pull`?

Fetch downloads remote updates without integrating them. Pull downloads and integrates remote changes.

### Q17. What is `git remote`?

It manages references to remote repositories.

### Q18. What is HEAD in Git?

HEAD is a reference that identifies the currently checked-out commit, normally through the current branch.

### Q19. What is the `.git` directory?

It stores repository metadata, configuration, and version history.

### Q20. Why are meaningful commit messages important?

They make project history easier to understand and review.

## Conclusion

Git is an essential tool for modern software development.

Understanding Git basics helps developers track changes, manage project versions, collaborate effectively, and maintain organized code.

Practice these commands regularly to build confidence with Git and prepare for advanced Git and GitHub concepts.

---

**Keep Learning. Keep Building. Keep Improving!**