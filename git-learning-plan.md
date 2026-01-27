# Git & GitHub Practical Learning Plan

A comprehensive 17-day hands-on learning plan designed for SAP developers transitioning to modern Git workflows on Linux Mint.

---

## Phase 1: Core Git Concepts (Days 1-3)

### Goal: Understand Git's philosophy and basic operations

### Day 1: Local Repository Basics

Start by creating a practice project to experiment safely:

```bash
# Create a practice directory
mkdir ~/git-practice
cd ~/git-practice

# Initialize your first repository
git init

# Check status (you'll use this constantly)
git status

# Configure your identity (do this once globally)
git config --global user.name "Your Name"
git config --global user.email "your.email@company.com"

# Verify configuration
git config --list
```

**Exercises:**
1. Create a simple text file: `echo "Hello Git" > readme.txt`
2. Check status: `git status` (notice the "untracked file")
3. Stage the file: `git add readme.txt`
4. Check status again (see how it changed to "staged")
5. Commit: `git commit -m "Add readme file"`
6. View history: `git log`

**Key Concept to Grasp:** Git has three states:
- **Working Directory** (your actual files)
- **Staging Area** (files prepared for commit - like gathering transports before release)
- **Repository** (committed history - like released transports)

Unlike SAP where you create one transport request per task, Git encourages many small commits that tell a story.

### Day 2: Making Changes & History

```bash
# Modify your file
echo "Learning Git is interesting" >> readme.txt

# See what changed
git diff

# Stage and commit
git add readme.txt
git commit -m "Add learning note"

# View history (different formats)
git log
git log --oneline
git log --graph --oneline
```

**Exercises:**
1. Make 5 different changes, each with its own commit
2. Use `git log --oneline` to see your history
3. Try `git show <commit-hash>` to see what changed in a specific commit
4. Practice using `git diff` before committing to review your changes

### Day 3: Undoing Changes

This is crucial - understanding how to fix mistakes:

```bash
# Undo unstaged changes (discard working directory changes)
git checkout -- filename

# Unstage a file (remove from staging area)
git reset HEAD filename

# Amend last commit (fix message or add forgotten files)
git commit --amend -m "Better commit message"

# View what you're about to commit
git diff --staged
```

**Practice Scenario:** 
1. Make a mistake in a file and undo it
2. Stage a file accidentally and unstage it
3. Commit with a typo and amend the message

---

## Phase 2: Branching Strategy (Days 4-5)

### Goal: Master the feature that makes Git powerful

### Understanding Branches (The Paradigm Shift)

In SAP, you might work directly in DEV and promote through TR. Git's branching is different:
- Branches are lightweight and cheap (not like creating a new system)
- You create a branch for EVERY feature or fix
- Branches let multiple people work in parallel without conflicts

### Day 4: Creating and Switching Branches

```bash
# See all branches (* shows current)
git branch

# Create a new branch
git branch feature-1

# Switch to it
git checkout feature-1
# Or do both at once: git checkout -b feature-1

# Make changes, commit them
echo "New feature code" > feature.txt
git add feature.txt
git commit -m "Add feature-1"

# Switch back to main
git checkout main

# Notice feature.txt doesn't exist here!
ls

# Switch back to feature-1
git checkout feature-1
# Now it's back!
ls
```

**Mental Model:** Think of branches like parallel development systems that you can freely jump between, except they're all on the same machine!

### Day 5: Merging Branches

```bash
# Start on main branch
git checkout main

# Merge feature-1 into main
git merge feature-1

# If no conflicts, done! 
# Delete the feature branch (cleanup)
git branch -d feature-1
```

**Practice Exercise - Realistic Workflow:**
1. Create branch `feature-login`
2. Add 2 commits (simulate building a feature)
3. Create branch `bugfix-typo` (from main)
4. Fix something and commit
5. Merge bugfix first: `git checkout main && git merge bugfix-typo`
6. Then merge feature: `git merge feature-login`
7. Delete both feature branches

**Handling Merge Conflicts:**

Create a conflict on purpose to learn how to resolve it:

```bash
# On main
echo "Version from main" > conflict.txt
git add conflict.txt
git commit -m "Add file on main"

# Create and switch to feature branch
git checkout -b feature-conflict

# Edit the SAME line
echo "Version from feature" > conflict.txt
git add conflict.txt
git commit -m "Change file on feature"

# Try to merge
git checkout main
git merge feature-conflict
# CONFLICT! Git can't auto-merge
```

Now you'll see conflict markers in the file:
```
<<<<<<< HEAD
Version from main
=======
Version from feature
>>>>>>> feature-conflict
```

**To resolve:**
1. Open the file in a text editor
2. Choose which version to keep (or combine them)
3. Remove the conflict markers
4. Save the file
5. Stage: `git add conflict.txt`
6. Complete merge: `git commit -m "Resolve conflict"`

---

## Phase 3: GitHub Integration (Days 6-8)

### Goal: Connect local work to remote collaboration

### Day 6: GitHub Setup

1. **Create GitHub Account:** Go to github.com and sign up with your work email
2. **Create Your First Repository:**
   - Click "New repository"
   - Name it: `git-learning`
   - Keep it public (for learning)
   - Don't initialize with README (you already have local content)
   - Click "Create repository"

3. **Connect Local to Remote:**

```bash
# In your git-practice directory
git remote add origin https://github.com/your-username/git-learning.git

# Verify connection
git remote -v

# Push your local commits to GitHub
git push -u origin main
```

The `-u` flag sets up tracking so future `git push` commands know where to push.

### Day 7: Clone, Pull, Push Workflow

```bash
# Clone a repository (try cloning your own git-learning repo to another folder)
cd ~
git clone https://github.com/your-username/git-learning.git git-learning-clone
cd git-learning-clone

# Make changes
echo "Change from clone" >> readme.txt
git add readme.txt
git commit -m "Update from clone"

# Push to GitHub
git push

# Go back to original directory
cd ~/git-practice

# Pull changes from GitHub
git pull

# See the changes appear!
cat readme.txt
```

**Key Workflow Pattern:**
1. `git pull` - Get latest changes (start of day)
2. Create feature branch
3. Make changes and commit
4. `git push` - Share your work
5. Repeat

### Day 8: GitHub Features

Explore GitHub's interface:
- **Commits tab:** See your history visually
- **Branches:** View all branches
- **Pull Requests:** (We'll cover this next phase)
- **Issues:** Track tasks and bugs
- **Settings:** Repository configuration

**Create a README:**

```bash
# Create a proper README in your repo
cat > README.md << 'EOF'
# Git Learning Repository

This is my practice repository for learning Git and GitHub.

## What I'm Learning
- Git basics
- Branching and merging
- GitHub workflows

## Progress
- [x] Local repository operations
- [x] Branching strategy
- [x] Connected to GitHub
- [ ] Pull requests
- [ ] Collaboration workflows
EOF

git add README.md
git commit -m "Add comprehensive README"
git push
```

Visit your repo on GitHub - the README now displays on the main page!

---

## Phase 4: Real-World Workflows (Days 9-12)

### Goal: Practice patterns you'll use daily

### Day 9: Feature Branch Workflow

This is the standard workflow in teams:

```bash
# Always start from updated main
git checkout main
git pull

# Create feature branch
git checkout -b feature/new-capability

# Work on feature (multiple commits)
echo "Feature code" > feature-file.txt
git add feature-file.txt
git commit -m "Initial feature implementation"

echo "More feature code" >> feature-file.txt
git add feature-file.txt
git commit -m "Enhance feature"

# Push branch to GitHub
git push -u origin feature/new-capability
```

Now on GitHub:
1. You'll see "Compare & pull request" button
2. Click it to create a Pull Request (PR)
3. Add description of what you did
4. Create pull request

**Understanding Pull Requests:**
- PR = "Please review and merge my changes"
- Like submitting a transport for approval, but with conversation
- Team can comment, suggest changes
- Once approved, merge into main

### Day 10: Keeping Feature Branch Updated

When working on long-running features, main branch changes:

```bash
# You're on feature/new-capability
# Meanwhile main has new commits

# Option 1: Rebase (cleaner history)
git fetch origin
git rebase origin/main

# Option 2: Merge (preserves history)
git fetch origin
git merge origin/main

# After resolving any conflicts, push
git push --force-with-lease  # Needed after rebase
```

**When to use which:**
- **Rebase:** For your own feature branches (cleaner)
- **Merge:** For main/shared branches (safer)

### Day 11: Practical Scenarios

**Scenario 1: Found a bug while working on feature**

```bash
# You're on feature/new-capability
# Discover a bug that needs immediate fix

# Stash your current work (temporary storage)
git stash

# Switch to main and create bugfix
git checkout main
git pull
git checkout -b bugfix/critical-issue

# Fix bug and commit
git add .
git commit -m "Fix critical issue"
git push -u origin bugfix/critical-issue

# Create PR, get it merged

# Go back to feature and retrieve stashed work
git checkout feature/new-capability
git stash pop
```

**Scenario 2: Accidentally committed to wrong branch**

```bash
# Committed to main instead of feature branch!
git log  # Note the commit hash

# Undo commit (keeps changes)
git reset HEAD~1

# Create proper branch
git checkout -b feature/correct-branch

# Commit properly
git add .
git commit -m "Feature implementation"
```

### Day 12: Collaboration Patterns

**Reviewing Someone's PR:**

```bash
# Fetch all branches
git fetch origin

# Check out their branch locally
git checkout -b their-feature origin/their-feature

# Test their changes
# ... run tests, review code ...

# Add review comments on GitHub
# Approve or request changes
```

**Syncing Fork (if working on open source):**

```bash
# Add upstream remote (original repo)
git remote add upstream https://github.com/original-owner/repo.git

# Fetch upstream changes
git fetch upstream

# Merge into your main
git checkout main
git merge upstream/main

# Push to your fork
git push origin main
```

---

## Phase 5: Advanced Patterns (Days 13-15)

### Goal: Handle complex scenarios confidently

### Day 13: Interactive Rebase

Clean up commits before sharing:

```bash
# Made 5 messy commits, want to clean up
git rebase -i HEAD~5

# Editor opens showing commits
# Change 'pick' to 'squash' to combine commits
# Or 'reword' to change message
# Save and close
```

### Day 14: Cherry-Pick

Apply specific commits from one branch to another:

```bash
# Want one commit from feature-a in feature-b
git checkout feature-b
git cherry-pick <commit-hash-from-feature-a>
```

### Day 15: Git Workflow for Your Web Project

Apply everything to your actual project:

```bash
cd /path/to/your-web-project
git init
git add .
git commit -m "Initial project commit"

# Create GitHub repo
# Connect and push
git remote add origin https://github.com/your-username/project.git
git push -u origin main

# Start development workflow
git checkout -b feature/add-chart
# ... make changes ...
git add .
git commit -m "Add interactive chart"
git push -u origin feature/add-chart
# Create PR on GitHub
```

---

## Phase 6: Git Best Practices & Tooling (Days 16-17)

### Day 16: Writing Good Commits

**Good commit messages follow this pattern:**
```
type: short summary (50 chars or less)

Longer description if needed. Explain WHY, not what.
Wrap at 72 characters.

- Bullet points are okay
- Reference issue numbers: Fixes #123
```

**Types:**
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation
- `refactor:` Code restructuring
- `test:` Adding tests
- `chore:` Maintenance

**Example:**
```bash
git commit -m "feat: add user authentication

Implement JWT-based authentication system.
Users can now login and receive tokens for API access.

- Add login endpoint
- Add token validation middleware
- Update user model with password hashing

Fixes #45"
```

### Day 17: Useful Git Configuration

Create a `.gitconfig` customization:

```bash
# Better log viewing
git config --global alias.lg "log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"

# Now use: git lg

# Undo alias
git config --global alias.undo "reset HEAD~1 --mixed"

# Status shortcut
git config --global alias.st "status -sb"

# Common global settings
git config --global core.editor "nano"  # or "code --wait" for VS Code
git config --global init.defaultBranch main
git config --global pull.rebase false  # Use merge strategy for pulls
```

**Create `.gitignore` for Node.js projects:**

```bash
cat > .gitignore << 'EOF'
# Node
node_modules/
npm-debug.log
package-lock.json

# Environment
.env
.env.local

# IDE
.vscode/
.idea/

# OS
.DS_Store
Thumbs.db

# Build
dist/
build/
*.log
EOF

git add .gitignore
git commit -m "chore: add gitignore for Node.js project"
```

---

## Quick Reference Commands

### Daily Workflow
```bash
git status              # Check what's changed
git add .              # Stage all changes
git commit -m "msg"    # Commit with message
git push               # Push to remote
git pull               # Get latest changes
```

### Branching
```bash
git branch             # List branches
git checkout -b name   # Create and switch
git merge branch       # Merge branch into current
git branch -d name     # Delete branch
```

### Inspection
```bash
git log --oneline      # View history
git diff               # See unstaged changes
git diff --staged      # See staged changes
git show commit-hash   # View specific commit
```

### Undo Operations
```bash
git checkout -- file   # Discard changes to file
git reset HEAD file    # Unstage file
git reset --soft HEAD~1  # Undo commit, keep changes
git reset --hard HEAD~1  # Undo commit, discard changes
```

### Remote Operations
```bash
git remote -v          # List remotes
git fetch              # Download remote changes
git pull               # Fetch + merge
git push               # Upload local commits
```

### Stash (Temporary Storage)
```bash
git stash              # Save work in progress
git stash pop          # Restore stashed work
git stash list         # View stashes
```

---

## Learning Resources

**Practice Platforms:**
1. **Learn Git Branching** - visualize Git: https://learngitbranching.js.org/
2. **GitHub Skills** - interactive tutorials: https://skills.github.com/
3. **Oh My Git!** - game to learn Git: https://ohmygit.org/

**When You Need Help:**
```bash
git help command       # Detailed help
git command --help     # Same thing
man git-command        # Manual page
```

---

## Next Steps After Completion

1. **Apply to your web project:** Convert your existing project to Git
2. **Practice daily:** Make Git part of your workflow
3. **Explore GitHub Actions:** Automate deployments (like your Vercel setup)
4. **Learn Git hooks:** Automate checks before commits
5. **Contribute to open source:** Practice collaboration workflows

---

## Key Mindset Shifts from SAP to Git

| SAP Transports | Git |
|----------------|-----|
| One transport per task | Many commits per feature |
| Centralized (DEV → QA → PROD) | Distributed (everyone has full history) |
| Transport once, promote | Commit often, push when ready |
| Sequential (wait for approval) | Parallel (branches work independently) |
| Heavy (full system copy) | Lightweight (pointer to changes) |
| Transport describes what | Commit message explains why |

**The fundamental difference:** Git optimizes for **speed and collaboration**, while SAP optimizes for **control and stability**. Both are valid for their contexts!

---

## Getting Started

Begin with Day 1 tomorrow. Take your time with each phase - understanding the "why" is more important than rushing through commands. Each phase builds on the previous, just like learning ABAP from basic syntax to complex programs.

The most important thing is to practice daily. Even 30 minutes a day with these exercises will build muscle memory and confidence. By Day 17, Git will feel natural, and you'll wonder how you ever worked without it!