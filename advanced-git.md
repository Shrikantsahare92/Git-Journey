Advanced Git

1. Introduction

Advanced Git features help developers manage complex version histories, correct mistakes, organize commits, and work efficiently with branches.

These features are useful in professional software development and team collaboration.

Topics covered:

- Git Reset
- Git Revert
- Git Rebase
- Git Cherry-pick
- Git Stash
- Git Reflog
- Interactive Rebase
- Amend Commit
- Detached HEAD
- Git Bisect

2. Understanding Git Reset

"git reset" moves the current branch reference to another commit.

It has three commonly used modes.

Soft Reset

Moves the branch reference but keeps changes staged.

git reset --soft HEAD~1

Mixed Reset

Moves the branch reference and unstages changes while keeping the working files.

git reset --mixed HEAD~1

This is the default reset mode.

git reset HEAD~1

Hard Reset

Moves the branch reference and resets the staging area and working files to match the selected commit.

git reset --hard HEAD~1

Warning: Hard reset can permanently discard uncommitted changes and should only be used when you understand its effects and have backups where needed.

3. Difference Between Reset Modes

Mode| Commit History| Staging Area| Working Files
"--soft"| Moves backward| Changes remain staged| Changes remain
"--mixed"| Moves backward| Changes become unstaged| Changes remain
"--hard"| Moves backward| Reset| Reset

4. Understanding Git Revert

"git revert" creates a new commit that reverses the changes introduced by an earlier commit.

Command:

git revert <commit-id>

Example:

git revert a1b2c3d

Benefits:

- Preserves existing history.
- Safely reverses changes.
- Useful for shared branches.
- Makes the reversal visible in the commit history.

5. Reset vs Revert

Git Reset| Git Revert
Moves the branch reference.| Creates a new commit.
Can rewrite local history.| Preserves existing history.
Can remove changes depending on the mode.| Reverses changes through a new commit.
Requires caution on shared branches.| Often safer for shared branches.

6. Understanding Git Rebase

"git rebase" moves or replays commits onto another base commit.

It is commonly used to integrate changes and maintain a more linear history.

Example:

git switch feature
git rebase main

This replays commits from the feature branch on top of the current main branch.

Benefits:

- Creates a cleaner linear history.
- Helps organize branch history.
- Can make project history easier to read.

Important: Avoid rebasing commits that other developers are already depending on unless the team has agreed to that workflow.

7. Merge vs Rebase

Merge| Rebase
Combines branch histories.| Replays commits onto a new base.
May create a merge commit.| Usually creates a linear history.
Preserves original commit identities.| Replayed commits receive new identities.
Useful for preserving integration history.| Useful for organizing local branch history.

8. Understanding Rebase Conflicts

A conflict may occur when Git cannot replay a commit automatically.

Useful commands:

git status

After resolving a conflicting file:

git add filename
git rebase --continue

To cancel the rebase:

git rebase --abort

To skip the current commit:

git rebase --skip

Use "--skip" only when you intentionally want to omit that commit's changes.

9. Understanding Git Cherry-pick

"git cherry-pick" applies the changes introduced by a specific commit to your current branch.

Command:

git cherry-pick <commit-id>

Example:

git cherry-pick a1b2c3d

Common uses:

- Applying a specific bug fix.
- Moving a selected change to another branch.
- Reusing a commit without merging the entire source branch.

To cancel an in-progress cherry-pick:

git cherry-pick --abort

10. Understanding Git Stash

"git stash" temporarily stores changes in the working directory so you can work on something else.

Save changes:

git stash

Save with a description:

git stash push -m "Work in progress"

List saved stashes:

git stash list

Apply the latest stash:

git stash apply

Apply and remove the latest stash from the stash list:

git stash pop

Delete a particular stash:

git stash drop stash@{0}

Clear all saved stashes:

git stash clear

Warning: "git stash clear" removes all saved stash entries. Use it carefully.

11. Understanding Git Reflog

"git reflog" records updates to local references such as HEAD and branch tips.

Command:

git reflog

It helps developers locate earlier commit positions and recover from certain accidental local changes.

Example output:

a1b2c3d HEAD@{0}: commit: Update README
e4f5g6h HEAD@{1}: reset: moving to HEAD~1

The reflog is local to your repository and is not a shared remote history.

12. Recovering a Previous Commit

If you accidentally move a branch reference, reflog may help you find the previous commit.

First inspect the reflog:

git reflog

Identify the correct commit, then create a recovery branch:

git branch recovery-branch <commit-id>

This preserves a reference to that commit so you can inspect it safely.

Do not immediately run destructive recovery commands. Confirm the correct commit first.

13. Understanding Git Amend

"git commit --amend" modifies the most recent commit.

To update the last commit message:

git commit --amend -m "Updated commit message"

To include currently staged changes in the previous commit:

git add filename
git commit --amend

Important: Amend creates a replacement commit. Avoid amending a commit already shared with other developers unless everyone agrees.

14. Understanding Interactive Rebase

Interactive rebase allows developers to edit, reorder, combine, or remove commits in a selected range.

Command:

git rebase -i HEAD~3

Common actions:

Action| Purpose
"pick"| Keep the commit.
"reword"| Change the commit message.
"edit"| Stop to modify a commit.
"squash"| Combine a commit with the previous one.
"fixup"| Combine changes and discard the selected commit message.
"drop"| Remove a commit from the rebased history.

Use interactive rebase carefully, especially on shared branches.

15. Understanding Detached HEAD

Normally, HEAD points to the current branch.

In detached HEAD state, HEAD points directly to a commit rather than a branch.

For example:

git switch --detach <commit-id>

This is useful for:

- Inspecting an older commit.
- Testing an earlier version.
- Comparing project states.

To return to a branch:

git switch main

If you create commits in detached HEAD state and want to preserve them, create a branch before switching away:

git switch -c recovery-branch

16. Understanding Git Bisect

"git bisect" helps identify which commit introduced a bug by performing a binary search through commit history.

Start bisect:

git bisect start

Mark the current version as bad:

git bisect bad

Mark a known working version as good:

git bisect good <commit-id>

Git checks a selected commit. Test the project and mark it:

git bisect good

Or:

git bisect bad

Repeat until Git identifies the commit that introduced the problem.

Finish:

git bisect reset

17. Understanding Git Worktree

Git worktree allows multiple working directories to be connected to the same repository.

Example:

git worktree add ../feature-work feature

List worktrees:

git worktree list

Remove a worktree:

git worktree remove ../feature-work

It is useful when developers need to work on different branches in separate folders without repeatedly switching branches.

18. Understanding Git Clean

"git clean" removes untracked files from the working directory.

Preview which files would be removed:

git clean -n

Preview untracked files and directories:

git clean -nd

Remove untracked files:

git clean -f

Remove untracked files and directories:

git clean -fd

Warning: These commands can permanently delete untracked files. Always preview the results first and back up important work.

19. Useful Advanced Git Commands

Command| Purpose
"git reset --soft HEAD~1"| Move branch reference and keep changes staged.
"git reset --mixed HEAD~1"| Move branch reference and unstage changes.
"git reset --hard HEAD~1"| Reset branch, staging area, and working files.
"git revert COMMIT"| Reverse a commit with a new commit.
"git rebase main"| Replay current branch commits onto main.
"git cherry-pick COMMIT"| Apply a selected commit.
"git stash"| Temporarily save working changes.
"git reflog"| View local reference history.
"git commit --amend"| Modify the latest commit.
"git rebase -i HEAD~3"| Interactively edit recent commits.
"git bisect start"| Start binary-search debugging.
"git worktree list"| List linked working directories.
"git clean -n"| Preview untracked files for cleanup.

20. Advanced Git Best Practices

1. Understand a command before using it.
2. Check "git status" regularly.
3. Create backups before risky history changes.
4. Prefer revert for reversing changes on shared branches.
5. Avoid rewriting published history without team agreement.
6. Use meaningful commit messages.
7. Review commits before pushing.
8. Use reflog to inspect local reference history.
9. Preview cleanup operations before deleting files.
10. Test your project after applying advanced Git operations.

21. Practical Exercises

Practice these commands in a separate test repository rather than experimenting with destructive commands in an important project.

1. Create a test repository.
2. Create multiple commits.
3. Explore "git log".
4. Practice a soft reset.
5. Compare reset and revert.
6. Create a feature branch and practice rebase.
7. Apply a commit using cherry-pick.
8. Save and restore changes using stash.
9. Inspect the reflog.
10. Amend a test commit.
11. Explore detached HEAD.
12. Identify a test bug using bisect.
13. Create and inspect a Git worktree.
14. Preview untracked files using "git clean -n".

22. Advanced Git Interview Questions

Q1. What is git reset?

It moves the current branch reference to another commit and can change the staging area and working files depending on the mode.

Q2. What is the difference between soft, mixed, and hard reset?

They differ in how they affect the staging area and working directory.

Q3. What is git revert?

It creates a new commit that reverses an earlier commit's changes.

Q4. What is git rebase?

It replays commits onto another base commit.

Q5. What is cherry-pick?

It applies the changes from a selected commit to the current branch.

Q6. What is git stash?

It temporarily stores working changes.

Q7. What is git reflog?

It records local updates to Git references and can help locate earlier commit positions.

Q8. What is detached HEAD?

It is a state where HEAD points directly to a commit rather than a branch.

Q9. What is git bisect?

It uses binary search to identify a commit that introduced a bug.

Q10. What is interactive rebase?

It allows developers to edit, reorder, combine, or remove commits in a selected history range.

Q11. What is git worktree?

It allows multiple working directories to share one Git repository.

Q12. Why should hard reset be used carefully?

Because it can discard staged and uncommitted working changes.

23. Conclusion

Advanced Git commands help developers manage complex histories, recover from mistakes, organize commits, and debug issues efficiently.

Understanding these features improves Git knowledge and prepares developers for professional software development workflows.