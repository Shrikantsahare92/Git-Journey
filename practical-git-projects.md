Module 12: Practical Git and GitHub Projects

1. Introduction

Practical projects help developers understand how Git and GitHub work in real software development.

In this module, we will learn Git through hands-on projects, from creating a repository to collaboration and deployment.

Projects Covered

1. Personal Git Learning Repository
2. Student Portfolio Website
3. To-Do List Application
4. Student Notes Management Project
5. Team Collaboration Project
6. Open-Source Contribution Practice
7. Branching and Merge Practice
8. GitHub Actions Automation
9. Project Documentation
10. Final Project Deployment

---

Project 1: Personal Git Learning Repository

Objective

Create a repository to store Git learning notes, commands, and examples.

Step 1: Create a Project Folder

mkdir Git-Learning-Project
cd Git-Learning-Project

Step 2: Initialize Git

git init

Step 3: Create a README File

echo "# My Git Learning Project" > README.md

Step 4: Check Repository Status

git status

Step 5: Stage and Commit

git add README.md
git commit -m "docs: add project README"

Step 6: Connect GitHub Repository

Create a new empty repository on GitHub, then run:

git remote add origin YOUR_REPOSITORY_URL
git branch -M main
git push -u origin main

Replace "YOUR_REPOSITORY_URL" with your actual repository URL.

Learning Outcomes

- Create a repository.
- Initialize Git.
- Track files.
- Create commits.
- Push code to GitHub.

---

Project 2: Student Portfolio Website

Objective

Create a personal portfolio website to showcase skills, education, projects, and achievements.

Suggested Folder Structure

student-portfolio/
│
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── assets/
└── README.md

Git Workflow

git init
git add .
git commit -m "feat: create student portfolio"

Create a GitHub repository and connect it:

git remote add origin YOUR_REPOSITORY_URL
git branch -M main
git push -u origin main

Suggested Features

- Home section
- About section
- Education section
- Skills section
- Projects section
- Certificates section
- Contact section
- Responsive design

Learning Outcomes

- Manage multiple project files.
- Track website updates.
- Publish a project using GitHub Pages.

---

Project 3: To-Do List Application

Objective

Create a simple task management application.

Suggested Features

- Add tasks.
- View tasks.
- Mark tasks as completed.
- Delete tasks.
- Save tasks in browser storage.

Suggested Folder Structure

todo-app/
│
├── index.html
├── style.css
├── script.js
└── README.md

Development Workflow

git init
git add .
git commit -m "feat: create todo application"

After making changes:

git status
git add .
git commit -m "feat: add task management features"
git push

Learning Outcomes

- Track application development.
- Create multiple commits.
- Understand project version history.

---

Project 4: Student Notes Management Project

Objective

Create a website where students can organize their study notes.

Suggested Features

- Add notes.
- Edit notes.
- Delete notes.
- Search notes.
- Organize notes by subject.
- Store notes locally in the browser.

Suggested Structure

student-notes/
│
├── index.html
├── style.css
├── script.js
└── README.md

Git Workflow

git init
git add .
git commit -m "feat: create student notes project"

Learning Outcomes

- Organize project files.
- Track feature development.
- Maintain project history.

---

Project 5: Team Collaboration Project

Objective

Learn how multiple developers work on the same project using GitHub.

Workflow

1. Create a GitHub repository.
2. Add collaborators.
3. Clone the repository.
4. Create feature branches.
5. Make changes.
6. Commit changes.
7. Push branches.
8. Create pull requests.
9. Review code.
10. Merge approved changes.

Example Commands

Clone:

git clone YOUR_REPOSITORY_URL

Create a feature branch:

git switch -c feature/home-page

Stage and commit:

git add .
git commit -m "feat: add home page"

Push:

git push -u origin feature/home-page

Create a pull request on GitHub.

Learning Outcomes

- Collaborate with developers.
- Use feature branches.
- Review pull requests.
- Understand team workflows.

---

Project 6: Open-Source Contribution Practice

Objective

Understand how to contribute to public repositories.

Contribution Workflow

1. Find a suitable open-source repository.
2. Read its README.
3. Read "CONTRIBUTING.md".
4. Check existing issues.
5. Check open pull requests.
6. Fork the repository if required.
7. Clone your fork.
8. Create a feature branch.
9. Make a useful change.
10. Test the changes.
11. Commit and push.
12. Open a pull request.

Example Commands

git clone YOUR_FORK_URL
cd PROJECT_FOLDER
git switch -c docs/improve-readme

After making changes:

git add .
git commit -m "docs: improve project README"
git push -u origin docs/improve-readme

Create a pull request on GitHub.

Important Rules

- Follow project contribution guidelines.
- Do not copy someone else's work without permission.
- Keep changes focused.
- Explain what you changed.
- Respond politely to reviews.

Learning Outcomes

- Understand open-source collaboration.
- Read project instructions.
- Contribute documentation or code.

---

Project 7: Branching and Merge Practice

Objective

Understand how Git branches help developers work independently.

Step 1: Create a Branch

git branch feature-about

Step 2: Switch to the Branch

git switch feature-about

Step 3: Make Changes

Edit a project file.

Step 4: Commit Changes

git add .
git commit -m "feat: add about section"

Step 5: Return to Main

git switch main

Step 6: Merge the Branch

git merge feature-about

Step 7: Delete the Branch

git branch -d feature-about

Learning Outcomes

- Create branches.
- Switch between branches.
- Merge changes.
- Understand branch-based development.

---

Project 8: GitHub Actions Automation

Objective

Create an automated workflow that runs when code is pushed to GitHub.

Step 1: Create Workflow Folder

.github/
└── workflows/
    └── basic.yml

Step 2: Add Workflow

name: Basic GitHub Actions Workflow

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

Step 3: Commit and Push

git add .github/workflows/basic.yml
git commit -m "ci: add basic GitHub Actions workflow"
git push

Step 4: Check Workflow

Open your GitHub repository and select the Actions tab.

Learning Outcomes

- Create workflow files.
- Understand automation.
- View workflow execution results.

---

Project 9: Project Documentation

Objective

Learn how to write professional project documentation.

Important README Sections

1. Project Title
2. Project Description
3. Features
4. Technologies Used
5. Installation
6. Usage
7. Screenshots
8. Project Structure
9. Future Improvements
10. Author Information
11. License

Example README

# Student Portfolio

## About
A personal portfolio website.

## Features
- Responsive design
- About section
- Skills section
- Project showcase

## Technologies
- HTML
- CSS
- JavaScript

## Installation
Clone the repository and open index.html.

## Author
Your Name

Learning Outcomes

- Write clear documentation.
- Explain project features.
- Improve repository presentation.

---

Project 10: Final Project Deployment

Objective

Deploy a completed static website using GitHub Pages.

Step 1: Push Project to GitHub

git add .
git commit -m "feat: prepare project for deployment"
git push origin main

Step 2: Open Repository Settings

Go to:

GitHub Repository → Settings → Pages

Step 3: Configure Deployment

Under Build and deployment:

- Select Deploy from a branch.
- Choose "main".
- Choose "/ (root)" if your "index.html" is in the repository root.
- Save the configuration.

Step 4: Open Published Website

GitHub Pages will display a published website URL after deployment completes.

Step 5: Test Website

Check:

- Website opens successfully.
- Images load.
- CSS works.
- JavaScript works.
- Navigation links work.
- Website works on mobile devices.

Learning Outcomes

- Deploy static websites.
- Understand GitHub Pages.
- Test a published project.

---

11. Complete Git Workflow

The following is a common workflow for managing project changes.

Create or open project
        |
        v
Initialize Git
        |
        v
Create or edit files
        |
        v
Check git status
        |
        v
Stage changes
        |
        v
Create commit
        |
        v
Push to GitHub
        |
        v
Review repository
        |
        v
Deploy or collaborate

Common Commands

Command| Purpose
"git init"| Initialize repository
"git status"| Check status
"git add ."| Stage changes
"git commit -m "message""| Create commit
"git log --oneline"| View history
"git branch"| View branches
"git switch branch-name"| Switch branches
"git merge branch-name"| Merge a branch
"git pull"| Download and integrate changes
"git push"| Upload commits
"git clone URL"| Clone repository

---

12. Practical Challenge

Complete these tasks to test your Git and GitHub knowledge.

- [ ] Create a new local project.
- [ ] Initialize Git.
- [ ] Create a README file.
- [ ] Make at least three meaningful commits.
- [ ] Create a feature branch.
- [ ] Merge the feature branch.
- [ ] Create a public GitHub repository.
- [ ] Push your project.
- [ ] Add a ".gitignore" file.
- [ ] Create a GitHub Actions workflow.
- [ ] Write project documentation.
- [ ] Deploy a static website using GitHub Pages.

---

13. Interview Questions and Answers

Q1. Why are practical projects important?

They help developers understand how Git and GitHub are used in real development.

Q2. What is a feature branch?

A feature branch is a separate branch used to develop a particular feature.

Q3. What is a pull request?

A pull request proposes changes from one branch to another for review and merging.

Q4. What is open-source contribution?

It means contributing code, documentation, testing, or other improvements to publicly available projects.

Q5. What is GitHub Actions?

It is a platform for automating software development workflows.

Q6. What is GitHub Pages?

It is a service for hosting static websites from GitHub repositories.

Q7. Why is README important?

It explains the purpose, features, setup, and usage of a project.

Q8. What is a merge conflict?

A merge conflict occurs when Git cannot automatically combine changes.

Q9. What is a deployment?

Deployment means making an application available in its target environment.

Q10. What is version control?

Version control tracks changes to files over time.

---

14. Conclusion

Practical projects are one of the best ways to learn Git and GitHub.

By completing these projects, developers can understand repository management, branching, merging, collaboration, open-source contributions, automation, documentation, and deployment.

The goal is not just to learn commands but to use Git and GitHub confidently in real software development.

Module 12 completed: Practical Git and GitHub Projects.

Next Module: Git and GitHub Interview Questions and Revision.