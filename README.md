**English** | [Français](README.fr.md)

# Step 06: Professional Git workflow

## Objective

Learn to use Git with a workflow based on branches and pull requests.

## Installing the dependencies

```bash
# With UV (recommended)
uv sync

# Or the classic way
python -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt
```

## Git branching strategy

### The problem without branches

```
main → commit → commit → commit → commit
       (OK)    (OK)    (BUG!)  (FIX)
```

❌ If a bug is introduced, it is hard to roll back
❌ Several people cannot work in parallel
❌ No review before integration

### The solution: feature branches

```
main  → commit A ────────────→ merge feature
                   ↖           ↗
feature branch      commit B → commit C
                    (develop) (review)
```

✅ Isolated development
✅ main always stays stable
✅ Review before merge

## 🔄 Classic workflow

### 1. Create a branch

```bash
# From main
git checkout main
git pull origin main  # Be up to date

# Create a new branch
git checkout -b feature/add-delete-functionality
```

**Naming convention:**
- `feature/`: New feature
- `fix/`: Bug fix
- `refactor/`: Refactoring
- `docs/`: Documentation
- `test/`: Adding tests

### 2. Develop the feature

```bash
# Edit files
vim src/services/task_manager.py

# See the changes
git status
git diff

# Stage the files
git add src/services/task_manager.py

# Commit with a conventional message
git commit -m "feat: add delete task functionality"
```

### 3. Push the branch

```bash
git push origin feature/add-delete-functionality
```

### 4. Create a Pull Request (PR)

On GitHub:
1. Go to the repo
2. Click "Compare & pull request"
3. Fill in the title and description
4. Assign a reviewer
5. Create the PR

### 5. Review and merge

- The reviewer comments on the code
- The developer makes corrections
- Once approved: merge into main
- Delete the feature branch

## ✍️ Conventional Commits

Standard format for commit messages:

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

### Main types

| Type | Usage | Example |
|------|-------------|---------|
| **feat** | New feature | `feat: add task deletion` |
| **fix** | Bug fix | `fix: handle empty task list` |
| **docs** | Documentation | `docs: update README with setup` |
| **style** | Formatting (no logic change) | `style: apply ruff formatting` |
| **refactor** | Refactoring | `refactor: extract validation logic` |
| **test** | Adding tests | `test: add unit tests for TaskManager` |
| **chore** | Technical tasks | `chore: update dependencies` |
| **perf** | Performance | `perf: optimize task search` |

### Concrete examples

```bash
# ✅ Good
git commit -m "feat: add filter tasks by status"
git commit -m "fix: prevent duplicate task IDs"
git commit -m "docs: add API documentation"

# ❌ Bad
git commit -m "changes"
git commit -m "fix stuff"
git commit -m "WIP"
```

### With a scope (optional)

```bash
git commit -m "feat(cli): add color output to list command"
git commit -m "fix(models): handle None in task creation"
git commit -m "test(services): add TaskManager integration tests"
```

### Benefits

- 📚 Readable Git history
- 🤖 Automatic changelog generation
- 🔍 Easier searching: `git log --grep="feat"`
- 🎯 Quick understanding of the changes

## 🔧 Practical exercise

### Part 1: Create a feature branch

In this repository, the code lives on `step-06-git-workflow` (`main` only contains documentation): in your fork, this branch plays the role of `main` for the exercise.

```bash
# 1. Start from step-06-git-workflow
git checkout step-06-git-workflow

# 2. Create a branch to add a method
git checkout -b feature/count-by-status

# 3. Add this method to TaskManager
def get_statistics(self) -> dict:
    """Get task statistics by status."""
    return {
        "total": self.count_tasks(),
        "todo": self.count_by_status(TaskStatus.TODO),
        "in_progress": self.count_by_status(TaskStatus.IN_PROGRESS),
        "done": self.count_by_status(TaskStatus.DONE),
    }

# 4. Commit
git add src/services/task_manager.py
git commit -m "feat: add task statistics method"

# 5. Push
git push origin feature/count-by-status
```

### Part 2: Create a Pull Request

1. Go to GitHub
2. You should see "Compare & pull request"
3. Target **your own fork** (_base repository_) with `step-06-git-workflow` as the _base_ branch: by default, GitHub selects the original repository
4. Title: "Add task statistics method"
5. Description:
   ```markdown
   ## Description
   Adds a new method to get statistics about tasks grouped by status.
   
   ## Changes
   - Added `get_statistics()` method to TaskManager
   - Returns dict with total, todo, in_progress, and done counts
   
   ## Testing
   - Tested manually in Python REPL
   - Works as expected
   ```
6. Create the PR

### Part 3: Merge

Once the PR is approved (or self-approved if you are working alone):
```bash
# Merge on GitHub with the "Merge" button
# Then locally:
git checkout step-06-git-workflow
git pull origin step-06-git-workflow
git branch -d feature/count-by-status  # Delete the local branch
```

## 🎨 Visual workflow

```
1. main (up to date)
   ↓
2. git checkout -b feature/xyz
   ↓
3. [Development + commits]
   ↓
4. git push origin feature/xyz
   ↓
5. [Create PR on GitHub]
   ↓
6. [Review + discussions]
   ↓
7. [Merge PR → main]
   ↓
8. git checkout main && git pull
```

## Best practices

### Do

- **Short branches:** One feature = one branch
- **Atomic commits:** One commit = one logical change
- **Clear messages:** Follow Conventional Commits
- **Pull before push:** Always sync with main
- **Systematic review:** Even for your own projects (good practice)

### ❌ Avoid

- Committing directly to main
- Branches that live for weeks
- Vague commit messages: "update", "fix", "changes"
- Massive commits (500+ lines)
- Never merging main into your feature branch

## 🔀 Resolving conflicts

### Scenario

```
main:  A → B → C
              ↘
feature:       D → E
```

If someone else merged something into main while you were working:

### 📊 Initial situation

```
main:     A ── B ── C
                ↘
feature:        D ── E
```

**Problem:** main has moved forward with commit C, but your branch starts from B.

### Step 1: Set your changes aside

```bash
git stash
```

**What it does:**
```
main:     A ── B ── C
                ↘
feature:        D ── E
stash:           [your uncommitted changes]
```

### Step 2: Update main

```bash
git checkout main
git pull origin main
```

**What it does:**
```
main:     A ── B ── C ── F  (F = new commits on main)
                ↘
feature:        D ── E
```

### Step 3: Rebase your branch

```bash
git checkout feature/xyz
git rebase main
```

**What it does:**
```
Before rebase:
main:     A ── B ── C ── F
                ↘
feature:        D ── E

After rebase:
main:     A ── B ── C ── F
                           ↘
feature:                D' ── E'
```

**Simple explanation:** Git takes your commits D and E, "unsticks" them from B, and "sticks" them back after F.

### Step 4: Resolve the conflicts (if necessary)

```bash
# If Git says: CONFLICT (content): Merge conflict in fichier.py
# Edit the file to resolve it
git add fichier.py
git rebase --continue
```

**Example of a conflict:**
```python
<<<<<<< HEAD  (version from main)
def calculate_total(items):
    return sum(items)
=======
def calculate_total(items, tax=0.2):  # your version
    return sum(items) * (1 + tax)
>>>>>>> feature/xyz
```

**Resolution:**
```python
def calculate_total(items, tax=0.2):
    return sum(items) * (1 + tax)
```

### Step 5: Get your changes back and push

```bash
git stash pop  # Get your stashed changes back
git push origin feature/xyz --force-with-lease
```

**Final result:**
```
main:     A ── B ── C ── F
                           ↘
feature:                D' ── E' ── [your changes]
```

---

### 🔄 Alternative: Merge (simpler but with a less clean history)

```bash
git checkout feature/xyz
git merge main
```

**What it does:**
```
Before merge:
main:     A ── B ── C ── F
                ↘
feature:        D ── E

After merge:
main:     A ── B ── C ── F
                ↘
feature:        D ── E ── M  (M = merge commit)
```

**Rebase vs Merge:**
- **Rebase:** Linear history, cleaner to read ✅
- **Merge:** Exact history, easier to understand ❌

## 🎓 GitFlow (overview)

For large projects, GitFlow is often used:

```
main (production)
  ↓
develop (integration)
  ↓
feature/xyz (development)
```

You will cover this in Sprint 6 of the course!

## Checklist

- [ ] You know how to create a branch
- [ ] You follow Conventional Commits
- [ ] You have created at least one PR
- [ ] You understand the branches → PR → merge workflow

## 📚 Resources

- [Conventional Commits](https://www.conventionalcommits.org/)
- [GitHub Flow](https://guides.github.com/introduction/flow/)
- [Git Branching Model](https://nvie.com/posts/a-successful-git-branching-model/)

## 💾 Commit

This step is special: you are the one creating your branches!

Exercise: create a branch with a small improvement of your choice and open a PR.

## Next step

→ **Step 07: CLI with Rich and Click**

You will build a real interactive command-line interface.
