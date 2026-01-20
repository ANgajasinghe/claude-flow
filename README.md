# ClaudeFlow

A portable, agent-driven AI development framework for Claude Code.

## Quick Start

```bash
# Copy claude-flow/ to your project, then:
"Initialize ClaudeFlow in this project"
# or
/claudeflow:init
```

## What is ClaudeFlow?

ClaudeFlow structures AI-assisted development into specialized agents:

```
IDEA → PLAN 🔒 → DESIGN 🔒 → BUILD → SHIP
```

Each stage uses the right AI model for the task, with mandatory human sign-off at critical points.

## Features

- **Portable**: Copy `claude-flow/` to any project
- **Agent-driven**: Specialized agents for each development phase
- **Smart model selection**: Haiku/Sonnet/Opus based on task complexity
- **Human-in-the-loop**: Sign-off gates for plans and stories
- **Recovery patterns**: Guidance when things go wrong
- **Fast paths**: Quick fixes and emergency hotfixes

## Commands

### Workflows
| Command | Purpose |
|---------|---------|
| `/solo start [idea]` | End-to-end development workflow |
| `/solo status` | Check workflow progress |
| `/solo next` | Advance to next stage |

### Individual Commands
| Command | Model | Purpose |
|---------|-------|---------|
| `/analyze` | Opus | Deep codebase analysis |
| `/plan` | Opus | Create implementation plan 🔒 |
| `/stories` | Sonnet | Create user stories 🔒 |
| `/implement` | Opus | Write code |
| `/test` | Sonnet | Write tests |
| `/review` | Haiku | Code review |
| `/archive` | Haiku | Create devlog entry |
| `/quickfix` | Haiku | Fast bug fixes |
| `/hotfix` | Sonnet | Emergency production fixes |

🔒 = Requires human sign-off before proceeding

## Directory Structure

```
your-project/
├── claude-flow/              # Framework (READ-ONLY)
│   ├── AGENTS.md             # Master AI instructions
│   ├── models.md             # Model selection guide
│   ├── README.md             # This file
│   ├── INSTALL.md            # Installation guide
│   ├── agents/               # Agent definitions
│   └── templates/            # Templates for init
│
├── claude-flow-artifact/     # YOUR DATA (source of truth)
│   ├── project.md            # Business domain context
│   ├── architecture.md       # Technical patterns
│   ├── analysis/             # Analysis reports
│   ├── plans/                # Implementation plans
│   ├── stories/              # User stories
│   ├── sprints/              # Sprint tracking
│   ├── devlog/               # Daily logs
│   ├── decisions/            # Architecture decisions
│   ├── ideas/                # Captured ideas
│   ├── solo/                 # Solo workflow state
│   └── hotfixes/             # Emergency fix records
│
└── .claude/commands/claudeflow/  # Slash commands
```

## Model Selection

ClaudeFlow recommends the optimal model for each task:

| Complexity | Model | Use Cases |
|------------|-------|-----------|
| Simple | Haiku | Bug fixes, reviews, archival |
| Standard | Sonnet | Implementation, testing, stories |
| Complex | Opus | Analysis, planning, security |

### Smart Switching

- Auto-downgrade when task is simpler than expected
- Auto-upgrade when security concerns are found
- User can override any recommendation

## Sign-Off Protocol

Plans and stories require explicit human approval:

```
═══════════════════════════════════════════════════════
📋 PLAN SIGN-OFF REQUIRED
═══════════════════════════════════════════════════════

✅ "approved" - Accept and proceed
✏️  "change X" - Request modifications
❌ "reject" - Go back

⚠️  Cannot proceed without your approval.
═══════════════════════════════════════════════════════
```

## Fast Paths

| Scenario | Command |
|----------|---------|
| Simple bug fix | `/quickfix` |
| Production emergency | `/hotfix` |
| New feature | `/solo start "idea"` |
| Continue work | `/sprint next` |

## Recovery

Lost track of progress?
```
/solo status     # Check solo workflow
/sprint status   # Check sprint progress
```

Something broke?
```
/review          # Identify issues
/quickfix        # Simple fix
```

## Installation

See [INSTALL.md](INSTALL.md) for detailed instructions.

**Quick version:**
1. Copy `claude-flow/` to your project
2. Tell Claude: "Initialize ClaudeFlow"
3. Edit `claude-flow-artifact/project.md` and `architecture.md`
4. Start building!

## Best Practices

1. **Fill in context files** - More context = better AI assistance
2. **Use sign-off gates** - Don't skip human review on plans
3. **Start with /solo** - Best for solo developers
4. **Use /quickfix for simple bugs** - Don't over-engineer
5. **Log your work** - `/archive` at end of day

## Version

ClaudeFlow v1.0 - Portable AI Development Framework
