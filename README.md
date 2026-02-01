# Project Template

Fork this template to start a new project with Claude Code.

## Setup

1. Copy this folder to your new project location
2. Update `CLAUDE.md` with your project details
3. Fill in `docs/SOUL.md` with your vision
4. Run your kickoff prompt from `prompts/kickoff.md`

## Structure

```
.
├── .claude/
│   ├── settings.json    # Claude Code permissions
│   └── commands/        # Custom slash commands
├── .cursorrules         # Cursor AI rules
├── docs/
│   ├── ARCHITECTURE.md  # System design
│   ├── CONVENTIONS.md   # Code standards
│   └── SOUL.md          # Project vision
├── prompts/
│   └── kickoff.md       # Project start template
├── CLAUDE.md            # Main context for Claude
└── .gitignore
```

## First Steps After Forking

1. `git init` (if not already a repo)
2. Edit `CLAUDE.md` - this is what Claude reads first
3. Fill in the docs as you make decisions
4. Delete this README or replace with your project's README
