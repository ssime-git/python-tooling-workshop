**English** | [Français](README.fr.md)

# Python Tooling Workshop

A hands-on workshop to master the tools and best practices of Python in production.

## How to use this workshop

This workshop is organised into **progressive branches**. Each branch contains a specific step with its own README.

### Navigating between steps

```bash
# List all available branches
git branch -a

# Switch to a specific step
git checkout step-01-structure

# See the differences between two steps
git diff step-01-structure..step-02-dependencies
```

### Workshop steps

| Branch | Content |
|---------|---------|
| **step-01-structure** | Modular Python project structure |
| **step-02-dependencies** | Virtual environments and dependencies |
| **step-03-implementation** | Implementing the OOP classes |
| **step-04-linting** | Linting and code quality with Ruff |
| **step-05-formatting** | Automatic code formatting |
| **step-06-git-workflow** | Professional Git workflow |
| **step-07-cli** | CLI with Rich and Click |

### Quick start

1. **Choose your step**:
   ```bash
   git checkout step-01-structure  # To get started
   ```

2. **Read the README** of the branch for detailed instructions

3. **Follow the exercises** step by step

### Prerequisites

- Python 3.10+
- Git
- [UV](https://docs.astral.sh/uv/) (recommended) or pip/venv
- A code editor (VSCode recommended)

### Installing the dependencies (from step-02 onwards)

```bash
# With UV (recommended)
uv sync

# Or the classic way
python -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt
```

### For trainers

See [docs/masterclass_plan.md](./docs/masterclass_plan.md) for the detailed training plan.


**Start with:** `git checkout step-01-structure`
