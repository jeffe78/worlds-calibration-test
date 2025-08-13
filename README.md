# Project Name

## Description
Brief description of what this project does.

# Setup

## Prerequisites (install once if needed)
```bash
# Required tools:
# - Poetry: brew install poetry (on Mac)
# - Claude Code: brew install claude-code (on Mac)
# - Git: brew install git (on Mac)
# - GitHub CLI: brew install gh (on Mac)
```

## Quick Start

### 1a. Create from Template
```bash
gh repo create my-new-project --template jeffe78/project-template --clone --public
cd my-new-project
```

### 1b. Clone Existing Repo
```bash
gh repo clone owner/repo-name
cd repo-name
```

### 2. Initialize with Claude Code
```bash
# Let Claude Code customize for your project
claude code --dangerously-skip-permissions "Initialize this project as a [describe your project type]. Update README and pyproject.toml with project name '[project-name]' and description '[what it does]'"
```
