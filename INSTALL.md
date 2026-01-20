# ClaudeFlow Installation Guide

## Quick Start (Portable Installation)

Copy the `claude-flow/` folder to any project and tell Claude:

```
"Initialize ClaudeFlow in this project"
```

Or if slash commands are set up:
```
/claudeflow:init
```

Claude will automatically:
1. Create `claude-flow-artifact/` directory (source of truth)
2. Create `.claude/commands/claudeflow/` with all slash commands
3. Update `CLAUDE.md` with framework instructions
4. Generate `project.md` and `architecture.md` templates

## What Gets Created

```
your-project/
├── claude-flow/                  # ← You copy this (READ-ONLY)
│   ├── INSTALL.md               # This file
│   ├── AGENTS.md                # Master AI instructions
│   ├── models.md                # Model selection guide
│   ├── agents/                  # Agent definitions
│   └── templates/               # Templates for init
│
├── claude-flow-artifact/         # ← Created by init (SOURCE OF TRUTH)
│   ├── project.md               # Your business domain
│   ├── architecture.md          # Your technical patterns
│   └── [output folders]/        # All generated content
│
├── .claude/commands/claudeflow/  # ← Created by init (COMMANDS)
│   └── [all slash commands]
│
└── CLAUDE.md                     # ← Updated by init
```

## Manual Installation

If automatic initialization doesn't work:

1. Copy `claude-flow/` to your project root
2. Tell Claude to read `claude-flow/AGENTS.md`
3. Ask Claude to set up the framework

## Updating ClaudeFlow

To update to a new version:
1. Replace `claude-flow/` folder with new version
2. Run `/claudeflow:init` - it will preserve your artifacts and only update commands

## Uninstalling

Remove these folders:
- `claude-flow/`
- `claude-flow-artifact/`
- `.claude/commands/claudeflow/`
- Remove ClaudeFlow block from `CLAUDE.md`
