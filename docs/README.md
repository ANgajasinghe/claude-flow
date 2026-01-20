# ClaudeFlow User Guide

A comprehensive guide to using ClaudeFlow for AI-assisted software development.

---

## Table of Contents

1. [Introduction](#introduction)
2. [Quick Start](#quick-start)
3. [Solo-Dev Workflow](#solo-dev-workflow)
4. [Core Concepts](#core-concepts)
5. [Commands Reference](#commands-reference)
6. [Workflows](#workflows)
7. [Best Practices](#best-practices)
8. [Troubleshooting](#troubleshooting)

---

## Introduction

### What is ClaudeFlow?

ClaudeFlow is an **agent-driven development framework** that helps you work with AI assistants in a structured, repeatable way. Instead of ad-hoc conversations, ClaudeFlow provides:

- **Specialized agents** for different tasks (analysis, planning, implementation, etc.)
- **Model selection** optimized for each task type
- **Artifact management** to track all outputs
- **Sprint tracking** for multi-story projects
- **Session continuity** to pick up where you left off

### Why Use ClaudeFlow?

| Without ClaudeFlow | With ClaudeFlow |
|-------------------|-----------------|
| Ad-hoc prompts | Structured commands |
| Lost context between sessions | Persistent artifacts |
| No progress tracking | Sprint management |
| Inconsistent quality | Model-optimized agents |
| Manual documentation | Auto-generated logs |

### Directory Structure

```
your-project/
├── claude-flow/              # Framework (read-only)
│   ├── AGENTS.md             # Master agent instructions
│   ├── models.md             # Model selection guide
│   ├── project.md            # Your project context
│   ├── architecture.md       # Your technical patterns
│   ├── agents/               # Agent definitions
│   └── docs/                 # Documentation (you are here)
│
├── claude-flow-artifact/     # Generated outputs (SOURCE OF TRUTH)
│   ├── project.md            # Your business domain
│   ├── architecture.md       # Your technical patterns
│   ├── analysis/             # Analysis reports
│   ├── brainstorms/          # Brainstorm outputs
│   ├── plans/                # Implementation plans
│   ├── decisions/            # ADRs
│   ├── stories/              # User stories
│   ├── sprints/              # Sprint tracking
│   ├── devlog/               # Daily logs
│   ├── ideas/                # Solo workflow idea captures
│   └── solo/                 # Solo workflow state files
│
└── .claude/commands/claudeflow/  # Slash commands
```

---

## Quick Start

### Step 1: Initialize (First Time Only)

```
/claudeflow:init
```

This creates the framework structure. Then customize:
- `claude-flow/project.md` - Add your business domain
- `claude-flow/architecture.md` - Add your technical patterns

### Step 2: Choose Your Workflow

**For solo developers (RECOMMENDED):**
```
/claudeflow:solo start "your idea here"
```
This guides you through the complete journey from idea to shipped feature.

**For a quick task:**
```
/claudeflow:implement
```
Just start coding with AI assistance.

**For a feature (manual workflow):**
```
/claudeflow:brainstorm → /claudeflow:plan → /claudeflow:stories → /claudeflow:implement
```

**For a sprint:**
```
/claudeflow:stories → /claudeflow:sprint create [name] → /claudeflow:sprint next → ...
```

### Step 3: End Your Session

```
/claudeflow:archive
```

This creates a daily log so you can resume tomorrow.

---

## Solo-Dev Workflow

The **Solo-Dev Workflow** is the recommended way to work for individual developers. It provides an end-to-end guided experience from raw idea to shipped feature.

### Why Use Solo Workflow?

- **No context switching** - The workflow tracks your progress
- **Guided experience** - Each stage tells you what to do next
- **Complete coverage** - From idea capture to final documentation
- **Session continuity** - Pick up exactly where you left off

### The Six Stages

```
IDEA → VALIDATE → PLAN → DESIGN → BUILD → SHIP
```

| Stage | What Happens | Output |
|-------|--------------|--------|
| **IDEA** | Capture and structure your raw idea | `ideas/[idea].md` |
| **VALIDATE** | Brainstorm solutions, explore options | `brainstorms/[topic].md` |
| **PLAN** | Create detailed architecture plan | `plans/[feature]-plan.md` |
| **DESIGN** | Break down into implementable stories | `stories/[feature]-stories.md` |
| **BUILD** | Sprint through implementation | Code + `sprints/[name].md` |
| **SHIP** | Document, archive, finalize | `devlog/[date].md` |

### Solo Commands

| Command | Purpose |
|---------|---------|
| `/claudeflow:solo start [idea]` | Start a new workflow with your idea |
| `/claudeflow:solo status` | See where you are in the workflow |
| `/claudeflow:solo next` | Move to the next stage |
| `/claudeflow:solo skip` | Skip the current stage |

### Example Solo Session

```
# Day 1: Start with an idea
You: /claudeflow:solo start "Add dark mode to the app"

# IdeaAgent captures and structures your idea
# Creates: ideas/dark-mode-2024-01-15.md

You: /claudeflow:solo next

# PlannerAgent explores options
# Creates: brainstorms/dark-mode-2024-01-15.md

You: /claudeflow:solo next

# PlannerAgent creates architecture
# Creates: plans/dark-mode-plan.md

# Day 2: Continue where you left off
You: /claudeflow:solo status
# Shows: PLAN stage complete, DESIGN next

You: /claudeflow:solo next

# StoryAgent creates stories
# Creates: stories/dark-mode-stories.md

You: /claudeflow:solo next

# BUILD stage: Auto-creates sprint, starts implementing
# Loops through: implement → test → review for each story

# Day 3: Finish up
You: /claudeflow:solo next

# SHIP stage: Archives everything, updates docs
# Creates: devlog/2024-01-17.md

# 🎉 WORKFLOW COMPLETE
```

### When to Use Solo vs Other Workflows

| Use Solo When | Use Other Commands When |
|---------------|------------------------|
| Starting from a raw idea | Already have requirements |
| Working alone | Working with a team |
| Want guided workflow | Need specific phases only |
| Building a complete feature | Making quick fixes |

---

## Core Concepts

### Agents

Agents are specialized AI personas optimized for specific tasks:

| Agent | Purpose | Model |
|-------|---------|-------|
| **IdeaAgent** | Capture and structure raw ideas | Sonnet |
| **AnalyzerAgent** | Understand code, find patterns | Opus |
| **PlannerAgent** | Design solutions, create plans | Opus/Haiku |
| **StoryAgent** | Capture requirements | Sonnet |
| **ImplementerAgent** | Write code | Opus |
| **ReviewerAgent** | Review code quality | Haiku |
| **TestAgent** | Generate tests | Sonnet |
| **ArchivistAgent** | Track progress, create logs | Haiku |
| **DocumenterAgent** | Write documentation | Sonnet |

### Model Selection

Each agent recommends a model based on task needs:

- **Opus**: Deep reasoning, complex code, security analysis
- **Sonnet**: Balanced quality/speed, standard development
- **Haiku**: Fast, simple tasks, tracking

**You always confirm** before the model is used. You can override if needed.

### Artifacts

All outputs are saved to `claude-flow-artifact/`:

- Never lose work
- Resume anytime
- Track progress over time
- Reference previous decisions

### Sprints

For multi-story work:

1. Create stories with `/claudeflow:stories`
2. Create sprint with `/claudeflow:sprint create`
3. Work through stories one by one
4. Track progress automatically
5. Close with summary

---

## Commands Reference

### Analysis & Planning

#### `/claudeflow:analyze`
**Model:** Opus | **Agent:** AnalyzerAgent

Deep analysis of code, architecture, or requirements.

```
/claudeflow:analyze

# Then specify what to analyze:
# - "Analyze the authentication flow"
# - "How does the payment system work?"
# - "Find security issues in user input handling"
```

**Output:** `claude-flow-artifact/analysis/[topic]-[date].md`

---

#### `/claudeflow:brainstorm`
**Model:** Haiku | **Agent:** PlannerAgent

Explore solution options without making decisions.

```
/claudeflow:brainstorm

# Then describe the problem:
# - Product: Gym Management App
# - Problem: Need to track member attendance
# - Constraints: Must work offline
```

**Output:** `claude-flow-artifact/brainstorms/[topic]-[date].md`

**Rules:**
- No code
- No decisions (just options)
- List trade-offs
- Identify unknowns

---

#### `/claudeflow:plan`
**Model:** Opus | **Agent:** PlannerAgent

Create detailed implementation plan.

```
/claudeflow:plan

# Provide:
# - Problem statement
# - Chosen approach (from brainstorm)
# - Constraints
```

**Output:** `claude-flow-artifact/plans/[feature]-plan.md`

**Produces:**
- Architecture diagram
- Component responsibilities
- Data flow
- Risks and mitigations
- Implementation phases

---

#### `/claudeflow:decision`
**Model:** Haiku | **Agent:** ArchivistAgent

Create Architecture Decision Record (ADR).

```
/claudeflow:decision

# Provide:
# - What was decided
# - Why (context)
# - Alternatives considered
```

**Output:** `claude-flow-artifact/decisions/ADR-XXX-[title].md`

---

### Story & Sprint Management

#### `/claudeflow:stories`
**Model:** Sonnet | **Agent:** StoryAgent

Create implementation-ready user stories.

```
/claudeflow:stories

# Provide:
# - Feature to implement
# - Plan (from /plan)
```

**Output:** `claude-flow-artifact/stories/[feature]-stories.md`

**Format:**
```markdown
## Story: [Title]
As a [role], I want to [goal] so that [benefit].

Acceptance Criteria:
- ✅ [Criterion 1]
- ✅ [Criterion 2]

Subtasks:
1. [ ] [Subtask 1]
2. [ ] [Subtask 2]
```

---

#### `/claudeflow:sprint`
**Model:** Haiku | **Agent:** ArchivistAgent

Manage a sprint with multiple stories.

**Sub-commands:**

| Command | Purpose |
|---------|---------|
| `/claudeflow:sprint create [name]` | Create sprint from stories |
| `/claudeflow:sprint status` | Show current progress |
| `/claudeflow:sprint next` | Start next pending story |
| `/claudeflow:sprint complete [id]` | Mark story as done |
| `/claudeflow:sprint close` | Close sprint, generate summary |

**Output:** `claude-flow-artifact/sprints/[name].md`

---

### Implementation

#### `/claudeflow:implement`
**Model:** Opus | **Agent:** ImplementerAgent

Write code for a story.

```
/claudeflow:implement

# If in sprint: auto-loads current story
# If standalone: paste the story to implement
```

**Rules:**
- Implement ONE story only
- Follow architecture patterns
- Add TODOs if blocked
- No extra features

---

#### `/claudeflow:test`
**Model:** Sonnet | **Agent:** TestAgent

Generate tests for implemented code.

```
/claudeflow:test

# Auto-detects recently implemented code
# Or specify what to test
```

**Generates:**
- Unit tests
- Edge cases
- Error cases

---

#### `/claudeflow:review`
**Model:** Haiku | **Agent:** ReviewerAgent

Code review like a senior engineer.

```
/claudeflow:review

# Reviews recent changes or specified code
```

**Checks:**
- Bugs
- Security
- Performance
- Maintainability
- Pattern adherence

---

### Session Management

#### `/claudeflow:archive`
**Model:** Haiku | **Agent:** ArchivistAgent

Create daily development log.

```
/claudeflow:archive
```

**Output:** `claude-flow-artifact/devlog/[date].md`

**Use at end of each session** to:
- Log what was done
- Track decisions
- Note blockers
- Set next steps

---

## Workflows

### Workflow 1: Quick Task

For small, well-defined tasks:

```
/claudeflow:implement → /claudeflow:test → /claudeflow:archive
```

### Workflow 2: Single Feature

For a medium feature:

```
/claudeflow:brainstorm
    ↓
/claudeflow:plan
    ↓
/claudeflow:stories
    ↓
/claudeflow:implement → /claudeflow:test → /claudeflow:review
    ↓
/claudeflow:archive
```

### Workflow 3: Sprint (Multiple Stories)

For larger work with multiple stories:

```
/claudeflow:brainstorm
    ↓
/claudeflow:plan
    ↓
/claudeflow:decision (for key decisions)
    ↓
/claudeflow:stories
    ↓
/claudeflow:sprint create [name]
    ↓
┌─────────────────────────────────┐
│ For each story:                 │
│   /claudeflow:sprint next       │
│   /claudeflow:implement         │
│   /claudeflow:test              │
│   /claudeflow:sprint complete   │
└─────────────────────────────────┘
    ↓
/claudeflow:sprint close
    ↓
/claudeflow:archive
```

### Workflow 4: Investigation

When you need to understand existing code:

```
/claudeflow:analyze
    ↓
(understand the findings)
    ↓
/claudeflow:brainstorm (if changes needed)
```

---

## Best Practices

### 1. Always Customize Context Files

Before starting any project work:

```markdown
# claude-flow/project.md
- Add your business domain
- List key entities
- Document business rules
- Note external dependencies

# claude-flow/architecture.md
- Document your patterns
- Show code examples
- List common pitfalls
- Define conventions
```

### 2. One Story at a Time

Don't try to implement multiple stories simultaneously:
- Focus prevents errors
- Progress is trackable
- Context stays manageable

### 3. Use the Right Model

Trust the recommendations, but override when:
- Task is simpler than expected → use Haiku
- Task is more complex than expected → use Opus
- Speed is critical → use Haiku
- Quality is critical → use Opus

### 4. Archive Daily

Always end sessions with `/claudeflow:archive`:
- Creates continuity
- Documents decisions
- Tracks blockers
- Enables handoff

### 5. Create ADRs for Important Decisions

When you make architectural decisions:
```
/claudeflow:decision
```
This creates a permanent record you can reference later.

### 6. Review Before Completing Stories

Before marking a story complete:
```
/claudeflow:test
/claudeflow:review
/claudeflow:sprint complete [id]
```

---

## Troubleshooting

### "I lost my context"

Check:
- `claude-flow-artifact/sprints/` for sprint state
- `claude-flow-artifact/devlog/` for recent sessions
- Run `/claudeflow:sprint status` to see current state

### "The model recommendation seems wrong"

You can always override:
```
Agent: Recommended Model: Haiku
You: Use Opus instead, this is complex
Agent: Switching to Opus...
```

### "I need to undo implementation"

Options:
1. Use git to revert changes
2. Re-implement the story from scratch
3. If you created checkpoints, restore from checkpoint

### "Story is blocked"

1. Mark as blocked in sprint: update the story status
2. Document the blocker
3. Use `/claudeflow:sprint next` to move to another story
4. Come back when unblocked

### "I'm starting a new session"

```
/claudeflow:sprint status    # See where you left off
/claudeflow:sprint next      # Continue with current/next story
```

### "I need to export to Jira"

Stories in `claude-flow-artifact/stories/` follow a format that can be copied to Jira. The structure maps to:
- Title → Summary
- Description → Description
- Acceptance Criteria → Acceptance Criteria field
- Subtasks → Subtasks

---

## Summary

ClaudeFlow gives you:

1. **Structure** - Repeatable workflows
2. **Persistence** - Artifacts saved automatically
3. **Tracking** - Sprint and progress management
4. **Quality** - Model-optimized agents
5. **Continuity** - Resume anytime

Start simple, add structure as needed. The framework adapts to your workflow.

---

*For a complete example walkthrough, see [EXAMPLE.md](./EXAMPLE.md)*
