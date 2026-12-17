# Git Learning Notes 🌳

These notes cover Git fundamentals, terminology, repository structure, common commands, staging, commits, history, branching, merging, rebasing, advanced Git usage, collaboration and best practices.

---

## 1. Introduction to Git

Git is a **Version Control System (VCS)**.

It allows you to track changes made to files and projects over time. You can see previous versions, return to earlier changes and work on different versions of a project without affecting the main codebase.

Git is commonly used alongside GitHub.

- **Git** is the version control tool installed on your computer.
- **GitHub** is an online platform where Git repositories can be stored and shared.

Git can be used locally without GitHub.

---

## 2. Git Terminology

Understanding Git terminology makes it easier to understand how Git manages your project and its history.

| Term | Meaning |
|---|---|
| Repository | A folder where your project and its files are stored, alongside a record of the changes made to them. |
| Commit | A saved snapshot of your project at a particular moment in time. |
| Branch | A separate line of development that allows you to make changes without directly affecting another branch. |
| Remote | A version of your Git repository stored somewhere else, usually online. |
| Staging Area | A place where you prepare and select which changes you want to include in your next commit. |
| Blob | A Git object that stores the contents of a file. |
| Tree | A Git object that stores information about a folder's structure, including filenames and references to their contents. |
| Commit Object | Stores information about a commit, including the snapshot, author, message and parent commit(s). |
| Refs (References) | Names that point to specific commits in your Git repository. Branches and tags are examples. |
| HEAD | Tells Git where your current working position is in the project's history, usually the branch you are currently on. |
| Index | A file that stores information about the staging area and the changes selected for your next commit. |
| Object Store | Stores the objects that make up your project's history and data, including blobs, trees and commits. |
| Tag | A name given to a specific point in your project's history, often used to mark releases. |

### Understanding the three main areas of Git

Git has three main areas:

**1. Working Directory**

This is where your actual project files are stored.

You make changes to your files here, such as editing code, creating new files or deleting existing ones.

**2. Staging Area (Index)**

This is where you prepare the changes you want to include in your next commit.

You use `git add` to move changes from your Working Directory into the Staging Area.

**3. Repository**

This is where your committed changes are stored as part of your project's history.

You use `git commit` to save the staged changes into the repository.

### How the three areas work together

```text
Working Directory
       |
       | git add
       v
Staging Area
       |
       | git commit
       v
Git Repository
```

A simple way to remember this:

- Working Directory = Make changes.
- Staging Area = Select changes.
- Repository = Save changes.

---

## 3. Git Directory Structure

When you initialise a Git repository using `git init`, Git creates a hidden directory called `.git`.

This directory contains the information Git needs to manage your project's history, configuration and references.

You can view hidden files and directories using:

```bash
ls -a
```

### Important files and directories inside `.git`

| Directory / File | Purpose |
|---|---|
| `.git/refs/` | Stores references that point to specific commits. |
| `.git/objects/` | Stores the actual Git objects that make up your project's history. |
| `.git/config` | Stores settings that apply to your particular repository. |
| `.git/HEAD` | Identifies your current working position, usually through the branch you are on. |
| `.git/index` | Stores information about the staging area. |

### Understanding `.git/refs/`

This directory contains references to commits.

For example:

- `.git/refs/heads/` stores local branch references.
- `.git/refs/tags/` stores tag references.

A branch reference points to the latest commit on that branch.

### Understanding `.git/objects/`

This directory stores Git's objects.

The main object types are:

- Blob – Stores file contents.
- Tree – Stores directory structure.
- Commit – Stores information about a saved snapshot and its history.
- Tag – Stores information about an annotated tag.

### Understanding `.git/HEAD`

HEAD tells Git where you currently are in the repository.

Normally, HEAD points to the branch you are working on.

For example, if you are on the `main` branch, HEAD normally references `main`.

When you switch branches, HEAD changes to reflect your new working position.

### Understanding `.git/index`

The index stores information about the files and changes you have selected for your next commit.

It is another name for the Staging Area.

---

## 4. Common Git Commands

These are some of the most commonly used Git commands.

### `git init` – Initialise a repository

Turns an ordinary folder into a Git repository.

```bash
git init
```

This creates the hidden `.git` directory.

### `git add` – Stage changes

Tells Git which changes you want to prepare for your next commit.

To stage an individual file:

```bash
git add filename
```

To stage all changes in the current directory and its subdirectories:

```bash
git add .
```

### `git commit` – Save changes

Saves the staged changes into the repository as a new commit.

```bash
git commit -m "Add project files"
```

The `-m` option allows you to include a commit message.

### `git status` – Check repository status

Shows what is happening in your repository.

```bash
git status
```

It tells you:

- Which branch you are currently on.
- Which files have been modified.
- Which files are untracked.
- Which changes are staged.
- Whether your local branch is ahead of or behind its remote branch.

### `git log` – View commit history

Displays the history of commits made to your repository.

```bash
git log
```

### `git diff` – View changes

Shows the differences between your files and the last committed version, including unstaged changes.

```bash
git diff
```

### `git config` – Configure Git settings

Allows you to configure Git settings, such as your name and email address.

To set your name globally:

```bash
git config --global user.name "Your Name"
```

To set your email globally:

```bash
git config --global user.email "your@email.com"
```

The `--global` option applies the setting to all your repositories for your user account.

To view your configuration:

```bash
git config --list
```

### `git help` – Access Git documentation

Provides the instruction manual for a particular Git command.

```bash
git help commit
```

You can replace `commit` with another Git command.

### `git clone` – Copy an existing repository

Copies an existing Git repository onto your computer.

```bash
git clone https://github.com/username/repository.git
```

This downloads the repository and its Git history.

### `git rm` – Remove files

Removes a file from your project and stages the removal for your next commit.

```bash
git rm filename
```

To remove a file from Git tracking but keep it on your computer:

```bash
git rm --cached filename
```

### `git mv` – Move or rename files

Moves or renames a file and stages the change.

To rename a file:

```bash
git mv old-name.txt new-name.txt
```

To move a file into another directory:

```bash
git mv filename.txt folder/
```

### `git restore` – Undo changes

Allows you to discard unstaged changes made to a file.

```bash
git restore filename
```

This restores the file to its last staged version, or its last committed version if there are no staged changes.

To remove a file from the Staging Area without deleting the changes from your Working Directory:

```bash
git restore --staged filename
```

**Important:** `git restore filename` can permanently discard unstaged changes. Make sure you do not need those changes before using it.

---

## 5. Viewing Git History

Git stores a history of your commits, allowing you to review changes and understand how your project has developed.

### `git log --oneline --graph --all`

Displays your commit history in a short, visual format.

```bash
git log --oneline --graph --all
```

- `--oneline` – Displays each commit on one line.
- `--graph` – Displays a visual representation of branch history.
- `--all` – Shows commits reachable from all references, including branches.

### `git log --graph`

Displays the visual structure of your commit history.

```bash
git log --graph
```

This helps you understand how branches have developed and where they split or merge.

### `git show`

Displays information about a specific commit.

```bash
git show <commit>
```

Replace `<commit>` with the commit ID you want to inspect.

It displays details such as the commit message and the changes made.

### `git diff --staged`

Shows the changes you have added to the Staging Area but have not committed yet.

```bash
git diff --staged
```

This allows you to review exactly what you are about to save in your next commit.

### `git blame`

Shows who last changed each individual line of a file and when the change was made.

```bash
git blame filename
```

This is useful when trying to understand who introduced a particular change.

### `git reflog`

Displays a history of changes to your local Git references, such as HEAD and branch movements.

```bash
git reflog
```

This can help you recover commits or find previous positions after operations such as resets, rebases and branch switches.

**Important:** The reflog is local to your repository and is not a permanent backup. Entries can eventually expire.

---

## 6. Branching

Branching allows you to create a separate line of development from your main codebase.

This means you can test, develop and modify code without directly affecting the main branch.

For example, you could create a branch to develop a new feature. Once the feature is complete, you can merge the changes back into `main`.

### `git branch`

Lists the branches in your repository.

```bash
git branch
```

To create a new branch:

```bash
git branch feature
```

This creates the branch but does not switch you onto it.

### `git checkout -b`

The older syntax for creating and switching to a new branch.

```bash
git checkout -b feature
```

This creates the branch and immediately switches to it.

### `git switch -c`

The modern command for creating and switching to a new branch.

```bash
git switch -c feature
```

### `git switch`

Switches to an existing branch.

```bash
git switch main
```

Git checks whether switching branches would overwrite changes in your Working Directory. If it would, Git may prevent the switch.

### `git branch -d`

Deletes a branch.

```bash
git branch -d feature
```

Git normally prevents you from deleting a branch if it contains changes that have not been merged.

To force-delete a branch:

```bash
git branch -D feature
```

**Important:** `-D` can delete a branch even if its changes have not been merged. Use it carefully.

---

## 7. Merging

Merging combines changes from one branch into another.

It allows you to bring completed work from a separate branch back into your main codebase.

For example:

- You create a `feature` branch.
- You make changes to the feature.
- You commit those changes.
- You switch back to `main`.
- You merge the feature branch into `main`.

### `git merge`

Merges a target branch into the branch you are currently working on.

```bash
git merge feature
```

This command merges `feature` into your current branch.

**Important:** You must switch to the branch you want to receive the changes before running the merge command.

Example:

```bash
git switch main
git merge feature
```

This merges the changes from `feature` into `main`.

### Fast-forward merge

A fast-forward merge happens when the branch receiving the changes has not developed any separate commits since the other branch was created.

Git can simply move the receiving branch forward to include the new commits.

It does not need to create a separate merge commit.

```text
Before:

A---B---C  main
         \
          D---E  feature

After:

A---B---C---D---E  main
```

### Three-way merge

A three-way merge happens when two branches have developed separately.

Git uses their common ancestor and the latest commits from both branches to combine their changes.

If Git can combine the changes automatically, it completes the merge.

If the same sections of a file have been changed differently, Git may produce a merge conflict that needs to be resolved manually.

```text
Before:

        C---D  feature
       /
A---B
       \
        E---F  main

After:

        C---D
       /     \
A---B         M  main
       \     /
        E---F
```

The merge commit `M` brings the two branches together.

### Merge conflicts

A merge conflict happens when Git cannot automatically combine changes from different branches.

For example, two branches might have edited the same line of a file differently.

Git marks the conflicting section so you can decide which changes to keep.

Once you have resolved the conflict:

```bash
git add filename
git commit
```

This stages the resolved file and completes the merge commit.

**Note:** The older `recursive` merge strategy was commonly used for three-way merges. Modern Git uses the `ort` strategy by default for ordinary two-branch merges. The important concept is understanding how Git combines separately developed branches and handles conflicts.

---

## 8. Rebasing

Rebasing takes the commits from your branch and replays them on top of another branch's latest commit.

It creates a cleaner, straighter commit history compared with a merge that creates a separate merge commit.

Rebasing is often used when working independently on a feature branch and keeping it up to date with the main branch.

### `git rebase`

Example:

```bash
git switch feature
git rebase main
```

This takes the commits on `feature` and replays them on top of the latest commit from `main`.

### Understanding rebase visually

Before rebasing:

```text
        C---D  feature
       /
A---B---E---F  main
```

After rebasing:

```text
A---B---E---F---C'---D'  feature
```

The commits `C` and `D` are replayed as new commits, shown as `C'` and `D'`.

### What happens after rebasing?

After rebasing, your feature branch contains the latest changes from `main`, followed by your own work.

You can then switch to `main` and merge the feature branch.

```bash
git switch main
git merge feature
```

If `main` has not moved on since the rebase, this will normally be a fast-forward merge.

**Important:** Rebasing does not automatically update the `main` branch. It updates the branch you are rebasing. You still need to merge your work into the target branch if you want that branch to receive your changes.

### Merge vs Rebase

| Merge | Rebase |
|---|---|
| Combines changes from two branches. | Replays commits on top of another branch. |
| Can create a merge commit. | Creates new commits with new commit IDs. |
| Preserves the original branch history. | Creates a straighter, cleaner history. |
| Often useful for collaboration and preserving how work was integrated. | Often useful for keeping feature branch history tidy. |

**Important:** Avoid rebasing commits that other people are already using. Rebase rewrites commit history, which can cause problems for collaborators.

---

## 9. Advanced Git Usage

These commands provide more control over your repository and its history.

### `git stash`

Temporarily saves uncommitted changes so you can work on something else without committing your current work.

```bash
git stash
```

Git saves your tracked modifications and normally returns your Working Directory to a clean state.

To include untracked files:

```bash
git stash -u
```

### `git stash list`

Displays all your saved stashes.

```bash
git stash list
```

### `git stash apply`

Reapplies your most recent stash but keeps it in the stash list.

```bash
git stash apply
```

### `git stash pop`

Reapplies your most recent stash and removes it from the stash list if it applies successfully.

```bash
git stash pop
```

### `git revert`

Undoes the changes introduced by an earlier commit by creating a new commit that reverses those changes.

```bash
git revert <commit>
```

This is generally safer when working with shared branches because it does not rewrite existing commit history.

### `git reset`

Moves the current branch reference back to an earlier commit.

There are three main types of reset.

**1. Soft reset**

```bash
git reset --soft <commit>
```

- Removes the later commit(s) from the current branch history.
- Keeps their changes in the Staging Area.
- Allows you to recommit those changes.

**2. Mixed reset**

```bash
git reset --mixed <commit>
```

- Removes the later commit(s) from the current branch history.
- Keeps the changes in your Working Directory.
- Removes those changes from the Staging Area.

This is the default reset mode.

You can also use:

```bash
git reset <commit>
```

**3. Hard reset**

```bash
git reset --hard <commit>
```

- Moves the current branch back to the selected commit.
- Removes the later commits from the current branch history.
- Discards staged and unstaged changes to tracked files that are not present in the selected commit.

<text>Warning: `--hard` can permanently discard uncommitted work. Use it carefully.</text>

### Understanding the three reset types

| Reset type | Commit history | Staging Area | Working Directory |
|---|---|---|---|
| Soft | Moves back | Changes kept staged | Changes kept |
| Mixed | Moves back | Changes unstaged | Changes kept |
| Hard | Moves back | Changes discarded | Tracked changes discarded |

### `git cherry-pick`

Takes a specific commit from another branch and applies its changes to your current branch as a new commit.

```bash
git cherry-pick <commit>
```

This is useful when you only need one particular change from another branch rather than merging the entire branch.

---

## 10. Remote Repositories and GitHub

A remote repository is a version of your Git repository stored somewhere else, usually on a platform such as GitHub.

It allows you to share your code, collaborate with others and keep your local repository synchronised with an online repository.

### `git remote`

Lists the remote repositories connected to your local repository.

```bash
git remote -v
```

The `-v` option displays the remote URLs.

### `git remote add`

Connects your local repository to an existing remote repository.

```bash
git remote add origin https://github.com/username/repository.git
```

Here, `origin` is the conventional name given to the remote repository.

### `git push`

Uploads your local commits to a remote repository.

```bash
git push
```

To push a branch for the first time and set its upstream tracking branch:

```bash
git push -u origin main
```

The `-u` option sets the upstream relationship, allowing you to use `git push` more easily in future.

### `git pull`

Downloads changes from a remote repository and integrates them into your current branch.

```bash
git pull
```

By default, Git generally performs a fetch followed by a merge.

### `git fetch`

Downloads updates from a remote repository without automatically merging them into your current branch.

```bash
git fetch
```

This allows you to inspect remote changes before integrating them.

### Understanding the difference

| Command | Purpose |
|---|---|
| `git fetch` | Downloads remote updates without integrating them into your current branch. |
| `git pull` | Downloads and integrates remote updates. |
| `git push` | Uploads your local commits to the remote repository. |

---

## 11. Forks, Clones and Pull Requests

These concepts are particularly important when collaborating on projects through GitHub.

### Fork

A fork is a copy of someone else's Git repository on a shared platform such as GitHub.

It creates a separate repository under your own GitHub account.

You can make changes to your fork without directly affecting the original repository.

### Clone

Cloning copies a repository onto your local computer.

```bash
git clone https://github.com/username/repository.git
```

You can then work on the files locally, make changes and commit them.

**Difference between Fork and Clone:**

| Fork | Clone |
|---|---|
| Creates a copy of a repository on GitHub. | Creates a local copy of a repository on your computer. |
| Allows you to work independently from the original repository. | Allows you to edit and manage files locally. |
| Usually used when contributing to someone else's project. | Used to download repositories for local development. |

### Pull Request (PR)

A Pull Request is a request to have changes reviewed and merged into another branch or repository.

For example, you might make changes to your own fork and then create a Pull Request asking the original project owner to review and merge your changes.

A Pull Request allows other developers to:

- Review your code.
- Leave comments.
- Suggest changes.
- Discuss the proposed changes.
- Approve the work before it is merged.

### Typical collaborative workflow

A common workflow for contributing to someone else's project is:

```text
Fork
  |
  v
Clone
  |
  v
Make Changes
  |
  v
Commit
  |
  v
Push to Your Fork
  |
  v
Create Pull Request
  |
  v
Code Review
  |
  v
Merge into Original Repository
```

### Collaborating with other developers

When working in a team, good practices include:

- Use branches to isolate your work.
- Push your changes to a remote repository.
- Open Pull Requests so changes can be reviewed.
- Assign reviewers to check your work.
- Resolve merge conflicts before merging.
- Use GitHub Issues to track tasks and bugs.
- Use GitHub Projects to organise and manage work.
- Use GitHub Discussions for conversations and questions.
- Keep commits focused and easy to understand.

---

## 12. Trunk-Based Development (TBD)

Trunk-Based Development is a software development approach where developers regularly integrate their changes into one main branch, often called the trunk.

Instead of maintaining lots of separate branches for long periods, developers work in small changes and integrate them frequently.

The main branch is kept in a stable and working condition.

### How it works

1. Developers make small changes.
2. Changes are tested.
3. Developers integrate their work into the main branch regularly.
4. Automated checks help identify problems.
5. The main branch is kept up to date.

Short-lived feature branches can still be used with Trunk-Based Development.

---

## 13. Git Best Practices

Following good Git practices makes projects easier to manage, maintain and collaborate on.

### Write good commit messages

Commit messages should explain what was changed.

For example:

```bash
git commit -m "Add Bash scripting learning notes"
```

Avoid vague messages such as:

```bash
git commit -m "Changes"
```

### Squashing commits

Squashing means combining multiple commits into one commit.

This is often done before merging a Pull Request to create a cleaner and more readable project history.

For example, instead of having several small commits:

```text
Fix typo
Update notes
Fix formatting
Add missing command
```

You could squash them into one commit:

```text
Add Bash scripting learning notes
```

### One logical change per commit

Each commit should ideally focus on one logical change.

For example:

- Add a new feature.
- Fix a specific bug.
- Update documentation.
- Correct a configuration file.

This makes it easier to understand what changed and why.

### Avoid noisy merges

Keep your commit history organised and avoid unnecessary merge commits.

This does not mean avoiding all merge commits. They can be useful when preserving the history of collaborative work.

### Pre-commit checks and automation

Pre-commit checks are automated checks that run before changes are committed.

They can help identify:

- Formatting problems.
- Syntax errors.
- Linting issues.
- Accidental mistakes.
- Poor code quality.

These checks help catch problems early, before changes are pushed to a shared repository.

---

## 14. Git Command Revision Table

| Command | Purpose |
|---|---|
| `git init` | Initialise a Git repository. |
| `git add` | Stage changes. |
| `git commit` | Save staged changes. |
| `git status` | Display repository status. |
| `git log` | View commit history. |
| `git diff` | View unstaged changes. |
| `git config` | Configure Git settings. |
| `git help` | Access Git documentation. |
| `git clone` | Copy a repository locally. |
| `git rm` | Remove a file and stage its removal. |
| `git mv` | Move or rename a file and stage the change. |
| `git restore` | Restore a file or unstage changes. |
| `git show` | Display details of a commit. |
| `git blame` | Show who last changed each line of a file. |
| `git reflog` | View recent local reference movements. |
| `git branch` | List or create branches. |
| `git checkout -b` | Create and switch to a branch using older syntax. |
| `git switch -c` | Create and switch to a branch. |
| `git switch` | Switch branches. |
| `git branch -d` | Delete a merged branch. |
| `git branch -D` | Force-delete a branch. |
| `git merge` | Merge another branch into the current branch. |
| `git rebase` | Replay commits on top of another branch. |
| `git stash` | Temporarily save uncommitted changes. |
| `git stash list` | View saved stashes. |
| `git stash apply` | Reapply a stash while keeping it saved. |
| `git stash pop` | Reapply and remove a stash if successful. |
| `git revert` | Reverse a previous commit with a new commit. |
| `git reset` | Move the current branch to an earlier commit. |
| `git cherry-pick` | Apply a specific commit to the current branch. |
| `git remote` | Manage or view remote repositories. |
| `git push` | Upload local commits to a remote. |
| `git pull` | Download and integrate remote changes. |
| `git fetch` | Download remote updates without integrating them. |

---
