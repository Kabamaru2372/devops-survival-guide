# Git Workflows Reference — Junior DevOps Survival Guide

## Table of Contents
1. Essential Commands
2. Branching Strategies
3. Pull Requests
4. Merge Conflicts
5. Undoing Mistakes
6. .gitignore
7. Real-World Scenarios

---

## 1. Essential Commands

### Daily workflow
```bash
# Start your day — get the latest
git pull origin main
git checkout -b feature/my-task         # create a new branch

# Do your work...
git status                              # what changed?
git diff                                # see the actual changes
git add <file>                          # stage specific files
git add .                               # stage everything (be careful)
git commit -m "feat: add health check endpoint"

# Push and create PR
git push origin feature/my-task
# → Go to GitHub/GitLab and open a Pull Request

# After PR is merged
git checkout main
git pull origin main
git branch -d feature/my-task           # delete the local branch
```

### Information commands (safe, read-only)
```bash
git status                              # current state
git log --oneline -10                   # last 10 commits, compact
git log --graph --oneline --all         # visual branch history
git branch                              # list local branches
git branch -a                           # list all branches (including remote)
git remote -v                           # show remote URLs
git diff                                # unstaged changes
git diff --staged                       # staged changes (ready to commit)
git stash list                          # list stashed changes
```

### Stashing (save work without committing)
```bash
git stash                               # save current changes
git stash push -m "WIP: fixing login"   # save with a description
git stash pop                           # restore and remove from stash
git stash apply                         # restore but keep in stash
git stash drop                          # delete the latest stash
```

## 2. Branching Strategies

### Trunk-Based Development (most common in modern teams)
- `main` is always deployable
- Create short-lived feature branches from `main`
- Merge back to `main` quickly (within a day or two)
- Use feature flags for incomplete features

### GitFlow (more structured)
- `main` — production code
- `develop` — integration branch
- `feature/*` — feature branches (from develop)
- `release/*` — release preparation
- `hotfix/*` — emergency production fixes

### Branch naming conventions
```
feature/add-user-auth
bugfix/fix-login-timeout
hotfix/patch-security-vuln
chore/update-dependencies
docs/add-api-documentation
```

## 3. Pull Requests

### Writing a good PR
- **Title**: Clear, descriptive (`feat: add health check endpoint` not `fix stuff`)
- **Description**: What changed, why, how to test, any risks
- **Size**: Keep PRs small (< 400 lines). Easier to review, faster to merge.
- **Screenshots**: If there are UI changes, include before/after
- **Link to ticket**: Reference the issue/task number

### Reviewing a PR
```bash
# Check out someone's PR locally to test it
git fetch origin
git checkout origin/feature/their-branch

# Or use the GitHub CLI
gh pr checkout 42                       # checkout PR #42
```

### Commit message conventions (Conventional Commits)
```
feat: add user authentication
fix: resolve login timeout issue
docs: update API documentation
chore: update npm dependencies
refactor: extract validation logic
test: add unit tests for auth module
ci: add linting step to pipeline
```

## 4. Merge Conflicts

### When they happen
Two people changed the same lines in the same file. Git doesn't know which version to keep.

### How to resolve
```bash
# Step 1: Update your branch
git checkout feature/my-branch
git pull origin main                    # or: git merge main

# Step 2: Git shows conflicts
# Look for files marked as "both modified" in git status
git status

# Step 3: Open the file — you'll see conflict markers
<<<<<<< HEAD
your changes here
=======
their changes here
>>>>>>> main

# Step 4: Edit the file — keep what's correct, remove the markers
# (sometimes you keep both, sometimes one, sometimes a mix)

# Step 5: Mark as resolved and commit
git add <resolved-file>
git commit -m "merge: resolve conflicts with main"
git push origin feature/my-branch
```

### Tips for avoiding conflicts
- Pull from main frequently (daily)
- Keep branches short-lived
- Communicate with your team about who's working on what
- Avoid reformatting files in feature branches

## 5. Undoing Mistakes

```bash
# Undo unstaged changes to a file
git checkout -- <file>                  # discard changes (git < 2.23)
git restore <file>                      # discard changes (git >= 2.23)

# Unstage a file (keep changes, remove from staging)
git reset HEAD <file>                   # git < 2.23
git restore --staged <file>             # git >= 2.23

# Undo the last commit (keep changes)
git reset --soft HEAD~1

# Undo the last commit (discard changes) — DESTRUCTIVE
git reset --hard HEAD~1

# Create a new commit that undoes a previous one (safe for shared branches)
git revert <commit-hash>

# Fix the last commit message
git commit --amend -m "better message"

# Add a forgotten file to the last commit
git add forgotten-file.txt
git commit --amend --no-edit
```

### ⚠️ The cardinal rule
**Never force push to `main` or shared branches.**
`git push --force` rewrites history and can destroy other people's work.
Only use `--force-with-lease` on YOUR OWN feature branches if you must.

## 6. .gitignore

```gitignore
# Dependencies
node_modules/
vendor/
.venv/
__pycache__/

# Build outputs
dist/
build/
*.o
*.class

# Environment and secrets
.env
.env.local
*.pem
*.key

# IDE files
.vscode/
.idea/
*.swp
*.swo

# OS files
.DS_Store
Thumbs.db

# Terraform
*.tfstate
*.tfstate.backup
.terraform/
*.tfvars     # if it contains secrets

# Docker
docker-compose.override.yml

# Logs
*.log
```

## 7. Real-World Scenarios

### "I committed to the wrong branch"
```bash
# Move the commit to the right branch
git log --oneline -1                    # note the commit hash
git reset --soft HEAD~1                 # undo commit, keep changes
git stash                               # stash the changes
git checkout correct-branch
git stash pop                           # apply changes here
git commit -m "the commit message"
```

### "I need to update my branch with the latest from main"
```bash
# Option 1: Merge (creates a merge commit)
git checkout feature/my-branch
git merge main

# Option 2: Rebase (cleaner history, but rewrites commits)
git checkout feature/my-branch
git rebase main
# If conflicts: resolve them, then git rebase --continue
```

### "I accidentally pushed secrets to Git"
1. **Rotate the secret immediately** — it's already exposed
2. Remove from the file, commit
3. Use `git filter-branch` or BFG Repo-Cleaner to remove from history
4. Force push the cleaned history
5. Add the file/pattern to `.gitignore`
6. Set up a pre-commit hook to scan for secrets (e.g., `git-secrets`, `detect-secrets`)
