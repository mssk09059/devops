# Git Basics – Command Cheat Sheet

## 1. Setup & Configuration

> One-time settings that tell Git who you are, so your name and email appear on every commit.

```bash
git --version                                   # Check installed Git version
git config --global user.name "Your Name"       # Set your name
git config --global user.email "you@example.com" # Set your email
git config --global init.defaultBranch main     # Default branch name for new repos
git config --list                               # Show all config settings
```

## 2. Creating / Getting a Repository

> A repository (repo) is a project folder whose full history of changes is tracked by Git.

```bash
git init                      # Initialize a new repo in the current folder
git clone <repo-url>          # Copy a remote repo to your machine
git clone <repo-url> <folder> # Clone into a specific folder
```

## 3. Checking Status & History

> Use these to see what has changed and to look back at past commits.

```bash
git status                # Show changed, staged and untracked files
git log                   # Show commit history
git log --oneline         # Compact one-line history
git log --oneline --graph --all  # Visual branch history
git show <commit-id>      # Show details of a commit
git diff                  # Unstaged changes
git diff --staged         # Staged changes (ready to commit)
```

## 4. Staging & Committing

> Staging picks which changes to save, and a commit saves them as a snapshot with a message.

```bash
git add <file>            # Stage a specific file
git add .                 # Stage all changes in current folder
git commit -m "message"   # Commit staged changes
git commit -am "message"  # Stage tracked files and commit in one step
git commit --amend        # Edit the last commit (message or content)
```

## 5. Undoing Changes

> Ways to throw away edits, unstage files, or reverse commits you no longer want.

```bash
git restore <file>            # Discard unstaged changes in a file
git restore --staged <file>   # Unstage a file (keep changes)
git reset --soft HEAD~1       # Undo last commit, keep changes staged
git reset --hard HEAD~1       # Undo last commit and DELETE changes (careful!)
git revert <commit-id>        # Create a new commit that undoes a commit (safe for shared branches)
```

## 6. Branching

> A branch is a separate line of work, so you can build features without touching the main code.

```bash
git branch                    # List local branches
git branch -a                 # List local and remote branches
git branch <name>             # Create a branch
git switch <name>             # Switch to a branch
git switch -c <name>          # Create and switch to a new branch
git checkout -b <name>        # Older way: create and switch
git branch -d <name>          # Delete a merged branch
git branch -D <name>          # Force delete a branch
git branch -m <new-name>      # Rename current branch
```

## 7. Merging & Rebasing

> Both bring changes from one branch into another: merge keeps the history as it happened, rebase makes it a straight line.

```bash
git merge <branch>            # Merge <branch> into current branch
git merge --abort             # Cancel a merge with conflicts
git rebase <branch>           # Replay current commits on top of <branch>
git rebase --continue         # Continue after fixing conflicts
git rebase --abort            # Cancel a rebase
```

## 8. Working with Remotes

> A remote is the shared copy of the repo on a server such as GitHub, used to sync work with others.

```bash
git remote -v                         # List remotes
git remote add origin <repo-url>      # Add a remote named origin
git fetch                             # Download changes (don't merge)
git pull                              # Fetch + merge from remote
git pull --rebase                     # Fetch + rebase instead of merge
git push                              # Push commits to remote
git push -u origin <branch>           # Push and set upstream for a new branch
git push origin --delete <branch>     # Delete a remote branch
```

## 9. Stashing (Save Work Temporarily)

> Stash puts unfinished changes aside so you can switch tasks, then bring them back later.

```bash
git stash                 # Save uncommitted changes
git stash list            # List stashes
git stash pop             # Apply latest stash and remove it
git stash apply           # Apply latest stash and keep it
git stash drop            # Delete latest stash
```

## 10. Tags

> A tag is a fixed name for a specific commit, usually used to mark releases like v1.0.

```bash
git tag                       # List tags
git tag v1.0                  # Create a lightweight tag
git tag -a v1.0 -m "Release"  # Create an annotated tag
git push origin v1.0          # Push a tag
git push origin --tags        # Push all tags
```

## 11. Ignoring Files

> `.gitignore` lists files Git should never track, such as dependencies, logs and secrets.

Create a `.gitignore` file in the repo root:

```gitignore
node_modules/
*.log
.env
```

```bash
git rm --cached <file>    # Stop tracking a file already committed (keeps it locally)
```

## 12. Typical Daily Workflow

> The usual order of commands when you work on a change from start to finish.

```bash
git pull                          # 1. Get latest changes
git switch -c feature/my-change   # 2. Create a feature branch
# ...edit files...
git status                        # 3. Check what changed
git add .                         # 4. Stage changes
git commit -m "Add my change"     # 5. Commit
git push -u origin feature/my-change  # 6. Push and open a Pull Request
```
