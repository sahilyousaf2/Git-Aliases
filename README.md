
# Git Aliases README

## What are Git Aliases?

Git aliases are shortcuts that allow you to create custom commands for frequently used Git operations. They help streamline your workflow by reducing typing.

## How to Set Up Git Aliases

### Method 1: Using git config

```bash
# Set a global alias
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.cm commit
```

### Method 2: Editing .gitconfig directly

Open your global git config file:

```bash
git config --global --edit
```

Add aliases under the `[alias]` section:

```ini
[alias]
    st = status
    co = checkout
    br = branch
    cm = commit
    lg = log --oneline --graph --decorate
```

## Common Git Aliases

| Alias | Command | Description |
|-------|---------|-------------|
| `st` | `status` | Show working tree status |
| `co` | `checkout` | Switch branches |
| `br` | `branch` | List branches |
| `cm` | `commit -m` | Commit with message |
| `lg` | `log --oneline --graph --decorate` | Pretty log output |
| `unstage` | `reset HEAD --` | Unstage files |
| `last` | `log -1 HEAD` | Show last commit |
| `undo` | `reset --soft HEAD~1` | Undo last commit |
| `graph` | `log --graph --oneline --all` | Branch visualization |

## Advanced Aliases

```bash
# Quick amend
git config --global alias.amend "commit --amend --no-edit"

# Show changed files in last commit
git config --global alias.last "log -1 --name-status"

# Create and switch to new branch
git config --global alias.new "checkout -b"

# Show all aliases
git config --global alias.aliases "config --get-regexp alias"

# Undo last commit (keep changes)
git config --global alias.undo "reset --soft HEAD~1"
```

## Benefits

- **Saves time** - Less typing for repetitive commands
- **Reduces errors** - Fewer typos from long commands
- **Customizable** - Create aliases that match your workflow
- **Productivity** - Quick access to complex commands

## Tips

- Keep aliases short but memorable
- Avoid overwriting existing Git commands
- Use `--global` to apply aliases across all repositories
