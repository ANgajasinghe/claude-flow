<!--
  ClaudeFlow CLAUDE.md Integration Template

  INSTRUCTIONS:
  1. Add this block to your project's CLAUDE.md file
  2. Place it at an appropriate location (usually near the top)
  3. The markers allow ClaudeFlow to update this block when needed
-->

<!-- CLAUDEFLOW:START -->
# ClaudeFlow Instructions

This project uses ClaudeFlow for agent-driven AI development.

## Quick Start

1. **Read context first:**
   - `claude-flow/project.md` - Business domain
   - `claude-flow/architecture.md` - Technical patterns
   - `claude-flow/models.md` - Model selection guide

2. **Identify the right agent** for the task using `claude-flow/AGENTS.md`

3. **Present model recommendation** and wait for user confirmation

4. **Execute agent workflow** following the agent's definition file

## Available Agents

| Agent | Model | Purpose |
|-------|-------|---------|
| AnalyzerAgent | Opus | Code analysis, understanding |
| PlannerAgent | Opus/Sonnet | Implementation planning |
| StoryAgent | Sonnet | Requirements capture |
| ImplementerAgent | Sonnet | Code writing |
| ReviewerAgent | Opus | Code review |
| TestAgent | Sonnet | Testing |
| ArchivistAgent | Haiku | Archival |
| DocumenterAgent | Sonnet | Documentation |

## Model Selection Protocol

**CRITICAL:** Before any agent task:

1. Present the recommended model with rationale
2. Show alternatives with trade-offs
3. Wait for user confirmation
4. Proceed only after confirmation

Example:
```
[AgentName] activated

Task: [Description]

Recommended Model: [Model]
Why:
  - [Reason 1]
  - [Reason 2]

Alternatives:
  - [Alt model]: [Trade-off]

Proceed with [Model]?
```

## Agent Trigger Keywords

| Keywords | Agent |
|----------|-------|
| analyze, understand, how, what | AnalyzerAgent |
| plan, design, architect | PlannerAgent |
| story, requirement, feature | StoryAgent |
| implement, create, add, build | ImplementerAgent |
| review, check, audit | ReviewerAgent |
| test, verify, QA | TestAgent |
| archive, complete, finalize | ArchivistAgent |
| document, explain, README | DocumenterAgent |

## Key Files

- `claude-flow/AGENTS.md` - Complete agent instructions
- `claude-flow/models.md` - Model characteristics and selection
- `claude-flow/project.md` - Project context (customize this)
- `claude-flow/architecture.md` - Technical patterns (customize this)
- `claude-flow/agents/*.md` - Individual agent definitions

## Rules

1. **Always confirm model** before executing agent tasks
2. **Read context files** before making decisions
3. **One agent at a time** - complete before moving to next
4. **Follow agent workflows** as defined in their files
5. **Hand off explicitly** when transitioning between agents

<!-- CLAUDEFLOW:END -->
