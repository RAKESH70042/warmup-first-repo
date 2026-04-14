# warmup-first-repo

A learning repo created while studying Git and version control fundamentals.

## What I learned

### Git core concepts
- **Working directory** — where you edit files
- **Staging area** — a snapshot you build before committing (`git add`)
- **Commit** — a saved snapshot with a message explaining *why* the change was made
- **Remote** — the copy on GitHub; you sync with `git push` and `git pull`

### Key commands
| Command | What it does |
|---|---|
| `git init` | Initialise a new repo in the current folder |
| `git status` | Show what's modified, staged, or untracked |
| `git add <file>` | Stage a file for the next commit |
| `git commit -m "message"` | Save a snapshot with a description |
| `git push` | Upload local commits to the remote |
| `git pull` | Download and merge remote changes |
| `git log --oneline` | See commit history at a glance |

### Branching strategy (Git Flow)
- `main` — stable, always deployable
- `dev` — integration branch; features land here first
- `feature/*` — short-lived branches per task, merged via Pull Request

### Why Git matters in teams
- Parallel work without overwriting each other
- Full history of every change (who, what, when, why)
- Roll back any mistake instantly
- Code review baked in via Pull Requests

## Status
Working through Git basics as part of a developer warmup curriculum.
