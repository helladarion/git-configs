# Multi-Account Git Configuration

Technical reference for configuring multiple GitHub accounts (personal and work) with automatic context switching based on project directory location.

## Overview

This configuration allows seamless use of two separate GitHub accounts:
- **Personal account**: `helladarion` (helladarion@gmail.com)
- **Work account**: `rdprog` (rrogerio@e-xact.com)

The setup uses:
1. **SSH host aliases** to route different GitHub repositories to different SSH keys
2. **Conditional Git configuration** (`includeIf`) to apply user-specific settings based on directory
3. **Git remote configuration** to specify which SSH alias (and thus which account) to use

## SSH Configuration

The `~/.ssh/config` file defines host aliases that route to different SSH identities while connecting to the same `github.com` hostname.

### Configuration Entries

```ini
# Personal GitHub account
Host github.helladarion
  Hostname github.com
  User git
  IdentityFile ~/.ssh/id_ed25519-rafa
  IdentitiesOnly yes

# Work GitHub account
Host github.rdprog
  Hostname github.com
  User git
  IdentityFile ~/.ssh/id_ed25519
  IdentitiesOnly yes
```

### Directive Explanations

| Directive | Purpose |
|-----------|---------|
| `Host` | The alias used when referencing this host (e.g., in git remote URLs) |
| `Hostname` | The actual server to connect to (always `github.com`) |
| `User` | The SSH user (always `git` for GitHub) |
| `IdentityFile` | Path to the private SSH key to use for authentication |
| `IdentitiesOnly yes` | Use only the specified key, not ssh-agent or default identities |

### Key Files

- Personal key: `~/.ssh/id_ed25519-rafa`
- Work key: `~/.ssh/id_ed25519`

## Git Configuration

Git uses conditional configuration loading via the `includeIf` directive in `~/.gitconfig`.

### Main Git Configuration (`~/.gitconfig`)

```ini
[user]
# Default user settings (commented out - overridden by includeIf)

[includeIf "gitdir/i:~/Documents/work/"]
  path = ~/Documents/work/.gitconfig

[includeIf "gitdir/i:~/Nextcloud/mac/projects/"]
  path = ~/Nextcloud/mac/projects/.gitconfig

[includeIf "gitdir/i:~/.password-store/"]
  path = ~/Nextcloud/mac/projects/.gitconfig

[core]
  excludesfile = ~/.gitignore

[init]
  defaultBranch = main
```

### How `includeIf` Works

The `gitdir/i:` pattern uses case-insensitive matching against the current repository's path. When a Git command is run:

1. Git checks the current working directory
2. Evaluates each `includeIf` condition in order
3. Loads the first matching `.gitconfig` file
4. Merges those settings with the global configuration

### Personal Projects Configuration

File: `~/Nextcloud/mac/projects/.gitconfig`

```ini
[user]
  name = Rafael de Paiva Rogerio
  email = helladarion@gmail.com

[credential]
  username = helladarion

[alias]
  co = checkout
  ci = commit
  st = status
  br = branch
  hist = log --pretty=format:\"%h %ad | %s%d [%an]\" --graph --date=short
  type = cat-file -t
  dump = cat-file -p
  unstage = reset HEAD --
  last = log -1 HEAD
  lol = log --pretty=oneline --abbrev-commit --graph --decorate
  lone = log --pretty=oneline --abbrev-commit --max-count=20
  remos = remote -v
  dt = difftool --dir-diff --no-symlinks
```

### Work Projects Configuration

File: `~/Documents/work/.gitconfig`

```ini
[user]
  name = Rafael de Paiva Rogério
  email = rrogerio@e-xact.com

[credential]
  username = rdprog

[filter "lfs"]
  clean = git-lfs clean -- %f
  smudge = git-lfs smudge -- %f
  process = git-lfs filter-process
  required = true

[alias]
  co = checkout
  ci = commit
  st = status
  br = branch
  hist = log --pretty=format:\"%h %ad | %s%d [%an]\" --graph --date=short
  type = cat-file -t
  dump = cat-file -p
  unstage = reset HEAD --
  last = log -1 HEAD
  lol = log --pretty=oneline --abbrev-commit --graph --decorate
  lone = log --pretty=oneline --abbrev-commit --max-count=20
  remos = remote -v
  dt = difftool --dir-diff --no-symlinks
```

## Git Remote Setup

The SSH host alias in the remote URL determines which SSH key is used for authentication.

### Setting Remotes

**Personal repository example:**
```bash
git remote add origin git@github.helladarion:helladarion/repo-name.git
# or modify existing remote
git remote set-url origin git@github.helladarion:helladarion/repo-name.git
```

**Work repository example:**
```bash
git remote add origin git@github.rdprog:company/repo-name.git
# or modify existing remote
git remote set-url origin git@github.rdprog:company/repo-name.git
```

### Initial Push Workflow

```bash
git remote add origin git@github.helladarion:username/repo.git
git branch -M main
git push -u origin main
```

The host alias (`github.helladarion` or `github.rdprog`) in the URL tells SSH which private key to use.

## How It Works

```
┌─────────────────────────┐
│  Project Directory      │
│  (e.g., ~/Nextcloud/)   │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│  includeIf Matching     │
│  → Loads .gitconfig     │
│  → Sets user.email      │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│  Git Remote URL         │
│  (git@github.XXX)       │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│  SSH Config Lookup      │
│  Host alias → Key       │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│  SSH Authentication     │
│  Using specified key    │
└─────────────────────────┘
```

### Decision Flow

When you run `git push`:

1. Git checks current directory → matches `includeIf` pattern
2. Git loads appropriate `.gitconfig` → sets correct `user.email`
3. Git reads remote URL → extracts host alias (e.g., `github.helladarion`)
4. SSH consults `~/.ssh/config` → finds matching `Host` entry
5. SSH uses specified `IdentityFile` for authentication
6. GitHub receives request → authenticates with corresponding account

## Quick Reference

### Paths

| Purpose | Path |
|---------|------|
| Personal projects | `~/Nextcloud/mac/projects/` |
| Work projects | `~/Documents/work/` |
| Password store | `~/.password-store/` |
| Main gitconfig | `~/.gitconfig` |
| Personal gitconfig | `~/Nextcloud/mac/projects/.gitconfig` |
| Work gitconfig | `~/Documents/work/.gitconfig` |
| SSH config | `~/.ssh/config` |

### Identities

| Account | Username | Email | SSH Alias | SSH Key |
|---------|----------|-------|-----------|---------|
| Personal | helladarion | helladarion@gmail.com | github.helladarion | ~/.ssh/id_ed25519-rafa |
| Work | rdprog | rrogerio@e-xact.com | github.rdprog | ~/.ssh/id_ed25519 |

### Template Commands

```bash
# Personal repo setup
git remote set-url origin git@github.helladarion:helladarion/REPO.git

# Work repo setup
git remote set-url origin git@github.rdprog:COMPANY/REPO.git

# New repo push
git remote add origin git@github.ALIAS:USER/REPO.git
git branch -M main
git push -u origin main
```

## Verification

### Test SSH Connections

```bash
# Test personal account
ssh -T git@github.helladarion

# Test work account
ssh -T git@github.rdprog
```

Expected output: `Hi username! You've successfully authenticated...`

### Verify Git Configuration

```bash
# Check which config is active
git config user.email
git config user.name

# Check all includeIf paths
git config --show-origin --list
```

### Verify Remote URL

```bash
git remote -v
# Should show the host alias (github.helladarion or github.rdprog)
```

## Git Aliases

Both configurations include the following aliases:

| Alias | Command |
|-------|---------|
| `co` | `checkout` |
| `ci` | `commit` |
| `st` | `status` |
| `br` | `branch` |
| `hist` | `log --pretty=format:\"%h %ad | %s%d [%an]\" --graph --date=short` |
| `type` | `cat-file -t` |
| `dump` | `cat-file -p` |
| `unstage` | `reset HEAD --` |
| `last` | `log -1 HEAD` |
| `lol` | `log --pretty=oneline --abbrev-commit --graph --decorate` |
| `lone` | `log --pretty=oneline --abbrev-commit --max-count=20` |
| `remos` | `remote -v` |
| `dt` | `difftool --dir-diff --no-symlinks` |
