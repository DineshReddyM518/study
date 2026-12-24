# Git and GitHub: beginner study guide

## What are Git and GitHub?

- **Git** is a version control tool. It records changes to files on your computer so you can review or restore earlier versions.
- **GitHub** is an online service that hosts Git repositories. It helps you back up work, share it, and collaborate through branches and pull requests.
- A **repository (repo)** contains project files and their Git history. A **branch** is a separate line of work inside one repository.

## The everyday workflow

1. Check the current branch and working changes:
   ```powershell
   git status
   git branch --show-current
   ```
2. Edit or create a file, then review the changes:
   ```powershell
   git diff
   ```
3. Stage only the file(s) you want included:
   ```powershell
   git add README.md
   git diff --staged
   ```
4. Save a snapshot with a commit:
   ```powershell
   git commit -m "Add study notes"
   ```
5. Send the commit to GitHub:
   ```powershell
   git push
   ```
   For the first push of a new branch, set its upstream:
   ```powershell
   git push -u origin <branch-name>
   ```

A commit is saved locally; pushing uploads it to the remote GitHub repository. `git add .` stages every changed file, so use it only when that is what you intend.

## Clone a repository

To download a GitHub repository to your computer:

```powershell
git clone https://github.com/DineshReddyM518/study.git
Set-Location study
```

To see which GitHub repository a local repo is connected to:

```powershell
git remote -v
```

## Work on a branch

Branches let you work on a change separately from the main branch:

```powershell
git switch -c notes/git-and-github
```

After committing, push the branch with `git push -u origin notes/git-and-github`. On GitHub, you can open a pull request to propose merging it into `main`. To return to the main branch locally, run `git switch main`.

## Useful commands

| Command | Purpose |
| --- | --- |
| `git status` | Show the current branch and changed files |
| `git diff` | Review unstaged changes |
| `git diff --staged` | Review staged changes before committing |
| `git log --oneline` | View recent commits |
| `git pull` | Get and integrate updates from the tracked GitHub branch |
| `git remote -v` | Show configured remote URLs |

## GitHub in the browser

The repository page shows files, branches, commits, and pull requests. A public repository can be viewed by anyone; a private repository is limited to you and people you grant access to. A pull request is a reviewable proposal to merge one branch into another; it does not merge until the merge action is taken.

## Practice exercise

1. Clone this repository.
2. Create a file named `practice.md` with a few lines about what you learned.
3. Run `git status` and `git diff` to inspect it.
4. Stage only `practice.md`, review it with `git diff --staged`, then commit.
5. Push your branch and view the commit on GitHub.

## Next topic

Linux commands are planned for the next study note; they are not included in this lesson yet.