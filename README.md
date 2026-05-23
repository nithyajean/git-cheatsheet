# Git Cheatsheet

Quick reference for common Git commands.

## Setup

```bash
git config --global user.name "Your Name"
git config --global user.email "email@example.com"
```

## Basic Commands

```bash
git init                    # Initialize repository
git clone <url>             # Clone repository
git status                  # Check status
git add <file>              # Stage file
git add .                   # Stage all files
git commit -m "message"     # Commit changes
git push                    # Push to remote
git pull                    # Pull from remote
```

## Branching

```bash
git branch                  # List branches
git branch <name>           # Create branch
git checkout <name>         # Switch branch
git checkout -b <name>      # Create and switch
git merge <branch>          # Merge branch
git branch -d <name>        # Delete branch
```

## History

```bash
git log                     # View history
git log --oneline           # Compact history
git diff                    # Show changes
git show <commit>           # Show commit
```

## Undo Changes

```bash
git reset <file>            # Unstage file
git checkout -- <file>      # Discard changes
git reset --hard HEAD       # Reset to last commit
git revert <commit>         # Revert commit
```

## Remote

```bash
git remote -v               # List remotes
git remote add <name> <url> # Add remote
git fetch                   # Fetch changes
git push -u origin <branch> # Push and track
```

## Stash

```bash
git stash                   # Stash changes
git stash list              # List stashes
git stash pop               # Apply and remove
git stash apply             # Apply stash
```

## Tags

```bash
git tag                     # List tags
git tag <name>              # Create tag
git push --tags             # Push tags
```
