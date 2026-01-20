---
name: ClaudeFlow: Init
description: Initialize or update ClaudeFlow framework
category: ClaudeFlow
tags: [claudeflow, init, setup]
model: haiku
---
<!-- CLAUDEFLOW:START -->
# ClaudeFlow Initialization

Initialize or update the ClaudeFlow framework in the current project.

## What This Does

1. Creates `claude-flow-artifact/` with project context files
2. Creates all slash commands in `.claude/commands/claudeflow/`
3. Updates `CLAUDE.md` with framework instructions

## Pre-Check

Before initializing, check:
- Does `claude-flow/` exist? (framework source)
- Does `claude-flow-artifact/` exist? (previous installation)

If `claude-flow-artifact/` exists, ask:
```
ClaudeFlow already initialized. What would you like to do?
1. Update commands only (preserve artifacts)
2. Full reset (lose all artifacts)
3. Cancel
```

## Initialization Steps

### Step 1: Create Artifact Directory

```bash
mkdir -p claude-flow-artifact/{analysis,brainstorms,plans,stories,sprints,devlog,decisions,ideas,solo,hotfixes}
```

### Step 2: Ask for Developer Name

```
What's your name? (for devlog and tracking)
```

Create `claude-flow-artifact/.developer`:
```
# ClaudeFlow Developer Identity
name: [Their Name]
```

Also add to `.gitignore`:
```
# ClaudeFlow local developer config
claude-flow-artifact/.developer
```

### Step 3: Create Project Context Files

Create `claude-flow-artifact/project.md`:
```markdown
# Project Context

## Business Domain
[Describe what this project does and who it's for]

## Key Concepts
| Term | Definition |
|------|------------|
| [Term] | [What it means in this project] |

## User Types
- **[User Type]**: [What they do]

## Business Rules
- [Rule 1]
- [Rule 2]
```

Create `claude-flow-artifact/architecture.md`:
```markdown
# Technical Architecture

## Tech Stack
- **Frontend**: [e.g., React, Next.js]
- **Backend**: [e.g., Node.js, Python]
- **Database**: [e.g., PostgreSQL, MongoDB]

## Project Structure
```
src/
├── [folder]/    # [purpose]
└── [folder]/    # [purpose]
```

## Patterns & Conventions
- **Naming**: [conventions]
- **File Structure**: [patterns]
- **Error Handling**: [approach]

## Key Dependencies
| Package | Purpose |
|---------|---------|
| [name] | [why we use it] |
```

### Step 4: Create Slash Commands

Read templates from `claude-flow/templates/commands/` and create in `.claude/commands/claudeflow/`:

Commands to create:
- `init.md` - This command
- `solo.md` - Solo workflow
- `plan.md` - Create plan (🔒 sign-off)
- `stories.md` - Create stories (🔒 sign-off)
- `implement.md` - Implement code
- `test.md` - Write tests
- `review.md` - Code review
- `archive.md` - Create devlog
- `analyze.md` - Deep analysis
- `decision.md` - Create ADR
- `sprint.md` - Sprint management
- `brainstorm.md` - Explore options (optional)
- `quickfix.md` - Fast bug fixes
- `hotfix.md` - Emergency production fixes

### Step 5: Update CLAUDE.md

Add or update the ClaudeFlow block in CLAUDE.md:

```markdown
<!-- CLAUDEFLOW:START -->
# ClaudeFlow Instructions

[Include full instructions from claude-flow/AGENTS.md summary]

<!-- CLAUDEFLOW:END -->
```

## Output

After successful initialization:

```
✅ ClaudeFlow Initialized!

📁 Created:
   claude-flow-artifact/
   ├── project.md      ← CUSTOMIZE THIS
   ├── architecture.md ← CUSTOMIZE THIS
   └── [output folders]

📝 Commands available:
   /claudeflow:solo      - End-to-end workflow (recommended)
   /claudeflow:plan      - Create implementation plan
   /claudeflow:stories   - Create user stories
   /claudeflow:implement - Write code
   /claudeflow:test      - Write tests
   /claudeflow:review    - Review code
   /claudeflow:quickfix  - Fast bug fixes
   /claudeflow:hotfix    - Emergency production fixes

🚀 Quick Start:
   1. Edit claude-flow-artifact/project.md
   2. Edit claude-flow-artifact/architecture.md
   3. Run /claudeflow:solo start "your idea"

⚡ Fast Paths:
   Simple bug:  /claudeflow:quickfix
   Prod issue:  /claudeflow:hotfix
   New feature: /claudeflow:solo start "idea"

💡 Tip: The more context in project.md and architecture.md,
   the better Claude understands your codebase.
```

## Model

Use **Haiku** - simple file creation task.
<!-- CLAUDEFLOW:END -->
