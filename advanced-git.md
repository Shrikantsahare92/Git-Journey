# Advanced Git

## 1. Introduction

Advanced Git includes powerful commands and techniques that help developers manage repositories, fix mistakes, and work efficiently.

## 2. Git Stash

Git Stash temporarily saves uncommitted changes without creating a commit.

### Save Changes

```bash
git stash
```

### Save with a Message

```bash
git stash push -m "my work"
```

### View Stashes

```bash
git stash list
```

### Apply Latest Stash

```bash
git stash apply
```

### Apply and Remove Latest Stash

```bash
git stash pop
```

### Delete a Stash

```bash
git stash drop
```

### Delete All Stashes

```bash
git stash clear
```

## 3. Git Rebase

Git Rebase moves or reapplies commits on top of another branch.

```bash
git switch feature
git rebase main
```

### Rebase vs Merge

| Rebase | Merge |
|---|---|
| Creates a linear history | Combines branch histories |
| Reapplies commits | Creates a merge commit when needed |
| Changes commit history | Preserves existing commit history |

**Important:** Avoid rebasing shared commits because it changes commit history.

## 4. Interactive Rebase

Interactive Rebase allows you to edit, reorder, combine, or remove commits.

```bash
git rebase -i HEAD~3
```

Common options:

- `pick` – Keep the commit.
- `reword` – Change the commit message.
- `edit` – Modify a commit.
- `squash` – Combine commits with the previous commit.
- `drop` – Remove a commit.

Use interactive rebase carefully, especially on shared branches.

## 5. Git Cherry-Pick

Cherry-pick applies a specific commit from another branch to the current branch.

```bash
git cherry-pick <commit-hash>
```

Find commit hashes:

```bash
git log --oneline
```

Continue after resolving conflicts:

```bash
git cherry-pick --continue
```

Cancel the operation:

```bash
git cherry-pick --abort
```

## 6. Git Reset

Git Reset moves the current branch pointer to another commit.

### Soft Reset

```bash
git reset --soft HEAD~1
```

Moves the branch pointer but keeps changes staged.

### Mixed Reset

```bash
git reset --mixed HEAD~1
```

Moves the branch pointer and unstages changes while keeping file modifications.

### Hard Reset

```bash
git reset --hard HEAD~1
```

Removes commits and discards associated working-tree changes.

**Warning:** Hard reset can permanently discard local work. Use it only when you understand the consequences.

## 7. Git Revert

Git Revert creates a new commit that reverses the changes introduced by an earlier commit.

```bash
git revert <commit-hash>
```

It is generally safer than reset for changes that have already been shared.

## 8. Git Reflog

Reflog records recent movements of HEAD and branch references.

View reflog:

```bash
git reflog
```

Inspect a previous state:

```bash
git show HEAD@{1}
```

Reflog can help locate commits that are no longer visible in normal Git history.

## 9. Git Tags

Tags mark important points in repository history, such as software releases.

### Create a Lightweight Tag

```bash
git tag v1.0
```

### Create an Annotated Tag

```bash
git tag -a v1.0 -m "Version 1.0"
```

### List Tags

```bash
git tag
```

### Show Tag Details

```bash
git show v1.0
```

### Push a Tag

```bash
git push origin v1.0
```

### Push All Tags

```bash
git push origin --tags
```

### Delete a Local Tag

```bash
git tag -d v1.0
```

### Delete a Remote Tag

```bash
git push origin --delete v1.0
```

## 10. Git Bisect

Git Bisect helps identify the commit that introduced a bug by using binary search.

Start:

```bash
git bisect start
```

Mark the current commit as bad:

```bash
git bisect bad
```

Mark a known working commit as good:

```bash
git bisect good <commit-hash>
```

Git checks commits between the two points. Test the project and mark each checked commit:

```bash
git bisect good
```

or

```bash
git bisect bad
```

Finish:

```bash
git bisect reset
```

## 11. Git Blame

Git Blame shows who last modified each line of a file and which commit introduced that change.

```bash
git blame README.md
```

It is useful for understanding the history of a particular file.

## 12. Git Grep

Git Grep searches for text inside tracked files.

```bash
git grep "Git"
```

Search with line numbers:

```bash
git grep -n "Git"
```

## 13. Git Worktree

Git Worktree allows you to work with multiple branches using separate working directories connected to the same repository.

Create a worktree:

```bash
git worktree add ../feature-work feature
```

List worktrees:

```bash
git worktree list
```

Remove a worktree:

```bash
git worktree remove ../feature-work
```

## 14. Git Submodules

Submodules allow one Git repository to include another repository as a subdirectory.

Add a submodule:

```bash
git submodule add <repository-url>
```

Clone a repository with its submodules:

```bash
git clone --recurse-submodules <repository-url>
```

Initialize and update submodules:

```bash
git submodule update --init --recursive
```

## 15. Git Hooks

Git Hooks are scripts that run automatically when specific Git events happen.

Examples:

- `pre-commit` – Runs before a commit is created.
- `commit-msg` – Checks the commit message.
- `pre-push` – Runs before pushing changes.

Hooks are stored in:

```text
.git/hooks/
```

Git provides sample hook files in this directory.

## 16. Git Clean

Git Clean removes untracked files from the working directory.

Preview what would be removed:

```bash
git clean -n
```

Remove untracked files:

```bash
git clean -f
```

Remove untracked directories:

```bash
git clean -fd
```

**Warning:** These commands can permanently delete untracked files. Always preview first.

## 17. Git Archive

Git Archive creates an archive of repository files.

```bash
git archive --format=zip --output=project.zip HEAD
```

It is useful for creating a ZIP of a particular commit without including the `.git` directory.

## 18. Git Maintenance

Git Maintenance helps keep a repository efficient by performing maintenance tasks.

Run maintenance:

```bash
git maintenance run
```

Check repository information:

```bash
git count-objects -v
```

## 19. Git Large File Storage (LFS)

Git LFS is an extension that helps manage large files by storing file contents separately from the normal Git repository history.

Install Git LFS from its official website.

Initialize Git LFS:

```bash
git lfs install
```

Track a file type:

```bash
git lfs track "*.psd"
```

Check tracked patterns:

```bash
git lfs track
```

After tracking, add and commit the generated `.gitattributes` file along with your project changes.

## 20. Useful Advanced Git Commands

| Command | Purpose |
|---|---|
| `git stash` | Temporarily saves changes |
| `git rebase` | Reapplies commits |
| `git cherry-pick` | Applies a specific commit |
| `git reflog` | Shows reference history |
| `git bisect` | Finds a bug-introducing commit |
| `git blame` | Shows line-level history |
| `git worktree` | Creates another working directory |
| `git clean` | Removes untracked files |
| `git tag` | Marks important commits |
| `git archive` | Creates a project archive |

## 21. Common Mistakes

1. Rebasing shared commits without coordinating with the team.
2. Using `git reset --hard` without checking local changes.
3. Running `git clean -f` without previewing the files.
4. Deleting important tags accidentally.
5. Forgetting to push tags to the remote repository.
6. Using Cherry-Pick without checking commit history.
7. Forgetting to initialize submodules after cloning.

## 22. Best Practices

- Understand commands before using them.
- Create backups before risky history operations.
- Use Revert for safely reversing shared changes.
- Avoid rewriting shared commit history.
- Preview files before using Git Clean.
- Use meaningful commit messages.
- Create tags for important releases.
- Review changes before committing.
- Keep your repository organized.

## 23. Practice Exercises

1. Save changes using Git Stash.
2. Apply and remove a saved stash.
3. Create a new branch and perform a rebase.
4. Create an annotated tag.
5. View commit history using Reflog.
6. Find a specific commit using Bisect.
7. Check file history using Blame.
8. Search for a word using Git Grep.
9. Create a separate working directory using Worktree.
10. Preview untracked files using Git Clean.

## 24. Git Interview Questions

**Q1. What is Git Stash?**

Git Stash temporarily saves uncommitted changes.

**Q2. What is Git Rebase?**

Git Rebase reapplies commits on top of another branch.

**Q3. What is Cherry-Pick?**

Cherry-Pick applies a specific commit to the current branch.

**Q4. What is Git Reflog?**

Git Reflog records recent changes to HEAD and branch references.

**Q5. What is Git Bisect?**

Git Bisect uses binary search to find a commit that introduced a bug.

**Q6. What is Git Tag?**

A Git Tag marks an important commit, usually for a release.

**Q7. What is Git Blame?**

Git Blame shows who last modified each line of a file.

**Q8. What is Git Worktree?**

Git Worktree allows multiple working directories connected to one repository.

**Q9. What is Git Hook?**

A Git Hook is a script that runs automatically during a Git event.

**Q10. What is Git LFS?**

Git LFS manages large files in Git projects.

**Q11. What is the difference between Reset and Revert?**

Reset moves a branch pointer, while Revert creates a new commit that reverses earlier changes.

**Q12. What is Interactive Rebase?**

Interactive Rebase allows developers to edit, reorder, combine, or remove commits.

## 25. Conclusion

Advanced Git commands help developers manage complex projects, maintain clean history, troubleshoot problems, and collaborate efficiently.

Learning these commands improves Git knowledge and makes development workflows more effective.