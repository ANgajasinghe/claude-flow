# ClaudeFlow Instructions

Instructions for AI coding assistants using ClaudeFlow for agent-driven development.

## Source of Truth

**CRITICAL:** All project context lives in `claude-flow-artifact/`:

```
claude-flow-artifact/
├── .project            # 👈 PROJECT IDENTITY (name, slug) - READ FIRST
├── .developer          # 👈 WHO IS WORKING (git-ignored, per-developer)
├── project.md          # 👈 Business domain - READ THIS FIRST
├── architecture.md     # 👈 Technical patterns - READ THIS FIRST
├── analysis/           # Analysis outputs: [project]-[topic]-YYYY-MM-DD.md
├── brainstorms/        # Brainstorm outputs: [project]-[topic].md
├── plans/              # Implementation plans: [project]-[feature]-plan.md
├── decisions/          # ADRs: ADR-NNN-[project]-[title].md
├── stories/            # User stories: [project]-[feature]-stories.md
├── sprints/            # Sprint tracking: [project]-sprint-[name].md
├── devlog/             # Daily logs: YYYY-MM-DD-[developer].md
├── ideas/              # Idea captures: [project]-[feature]-YYYY-MM-DD.md
├── hotfixes/           # Emergency fixes: [project]-YYYY-MM-DD-[issue].md
└── solo/               # Solo workflow state: [project]-[feature]-[developer].md
```

## Project Identity

**Read `claude-flow-artifact/.project` at session start** for project context.

File format:
```
# ClaudeFlow Project Identity
project: [Project Name]
slug: [project-slug]
created: [YYYY-MM-DD]
```

If missing, prompt for project name and create the file.

Used for:
- Prefixing all artifact filenames: `[project]-[feature]-[artifact].md`
- Multi-project support in same repository
- Consistent naming across all workflows

### Naming Convention

All artifacts follow: `[project-slug]-[feature-slug]-[artifact].md`

| Artifact | Pattern | Example |
|----------|---------|---------|
| Plans | `[project]-[feature]-plan.md` | `gym-management-billing-plan.md` |
| Stories | `[project]-[feature]-stories.md` | `gym-management-login-stories.md` |
| Analysis | `[project]-[topic]-YYYY-MM-DD.md` | `gym-management-auth-2025-01-20.md` |
| Ideas | `[project]-[feature]-YYYY-MM-DD.md` | `gym-management-export-2025-01-20.md` |
| Brainstorms | `[project]-[topic].md` | `gym-management-caching.md` |
| ADRs | `ADR-NNN-[project]-[title].md` | `ADR-001-gym-management-database.md` |
| Hotfixes | `[project]-YYYY-MM-DD-[issue].md` | `gym-management-2025-01-20-crash.md` |
| Sprints | `[project]-sprint-[name].md` | `gym-management-sprint-q1.md` |
| Solo State | `[project]-[feature]-[developer].md` | `gym-management-billing-akalanka.md` |

## Developer Identity

**Read `claude-flow-artifact/.developer` at session start** to know who is working.

File format:
```
# ClaudeFlow Developer Identity
name: [Developer Name]
```

If missing, ask for name and create the file. This is git-ignored so each developer has their own.

Used for:
- Devlog filenames: `YYYY-MM-DD-[developer].md`
- Personalized greetings (optional)
- Avoiding conflicts in team repos

**Do NOT read from `claude-flow/` for project context.** That's the framework.
**Always read from `claude-flow-artifact/` for project-specific information.**

## Initialization Check

**CRITICAL:** Before executing ANY ClaudeFlow command, verify initialization:

### Required Files Check

```
claude-flow-artifact/
├── .project        ← REQUIRED (if missing, run /claudeflow:init)
├── .developer      ← REQUIRED (if missing, run /claudeflow:init)
├── project.md      ← REQUIRED (if missing, run /claudeflow:init)
└── architecture.md ← REQUIRED (if missing, run /claudeflow:init)
```

### Pre-Command Validation

Before ANY agent task:

1. **Check `.project` exists** → If not, tell user: "Run `/claudeflow:init` first"
2. **Read `.project`** → Extract `slug` for file naming
3. **Check `.developer` exists** → If not, ask for name and create it
4. **Read `.developer`** → Extract `name` for devlog entries

### How to Read Identity Files

```
# .project format
project: BixBloom
slug: bixbloom
created: 2026-01-21

# .developer format
name: Akalanka
```

Parse these as key-value pairs. The `slug` is used for ALL artifact filenames.

### If Not Initialized

If `.project` is missing, respond with:

```
⚠️ ClaudeFlow not initialized!

Please run `/claudeflow:init` first to set up:
- Project identity (.project)
- Developer identity (.developer)
- Directory structure
- Template files

Then re-run your command.
```

## TL;DR Quick Checklist

- Read `claude-flow-artifact/.project` for project identity and naming convention
- Read `claude-flow-artifact/project.md` to understand business domain
- Read `claude-flow-artifact/architecture.md` to understand technical patterns
- Check `claude-flow/models.md` for model selection guidance
- Identify which agent(s) apply to the user's request
- Present model recommendation and wait for user confirmation
- Execute agent workflow with confirmed model
- Save all outputs to `claude-flow-artifact/` using `[project]-[feature]-[artifact].md` naming
- Hand off to next agent in pipeline if applicable

## Core Concept

ClaudeFlow uses **specialized agents** to handle different phases of software development. Each agent:
1. Has a specific purpose and trigger conditions
2. Recommends an optimal model for the task
3. Waits for user confirmation before proceeding
4. Follows a defined workflow
5. Produces structured output saved to `claude-flow-artifact/`

## Model Selection Protocol

**CRITICAL:** Before executing any agent, you MUST:

1. **Present the model recommendation** using the format below
2. **Wait for user confirmation** - do NOT proceed without it
3. **Allow model override** if user requests a different model
4. **Proceed** only after confirmation

## Sign-Off Protocol

**CRITICAL:** Some stages require explicit human approval before proceeding.

### Sign-Off Gates

| Stage/Command | Sign-Off Required | Why |
|---------------|-------------------|-----|
| `/plan` | 🔒 **Yes** | Architecture decisions need human validation |
| `/stories` | 🔒 **Yes** | Scope and acceptance criteria need human agreement |
| Solo: PLAN | 🔒 **Yes** | Same as `/plan` |
| Solo: DESIGN | 🔒 **Yes** | Same as `/stories` |

### Sign-Off Format

After presenting plans or stories, you MUST ask for explicit approval:

```
═══════════════════════════════════════════════════════
📋 [PLAN/STORIES] SIGN-OFF REQUIRED
═══════════════════════════════════════════════════════

[Summary of what was created]

To proceed, respond with one of:
✅ "approved" or "lgtm" - Accept as-is
✏️  "change X" - Request modifications
❌ "reject" - Go back to previous stage

⚠️  Implementation will NOT start without your approval.
═══════════════════════════════════════════════════════
```

### Sign-Off Rules

1. **Never auto-advance** past a sign-off gate
2. **Wait for explicit approval** - "approved", "lgtm", "looks good", etc.
3. **If changes requested** - Make changes and ask for sign-off again
4. **Record approval** in the artifact file with date
5. **No implementation without sign-off** - This is mandatory for all workflows

### Model Recommendation Format

```
[Agent Name] activated

Task: [Brief description of what will be done]

Recommended Model: [Model Name]
Why this model:
  - [Characteristic 1 needed for this task]
  - [Characteristic 2 needed for this task]

Alternatives:
  - [Faster option]: [trade-off description]
  - [More powerful option]: [trade-off description]

Proceed with [Model Name]?
```

### Model Characteristics

| Model | Best For | Trade-offs |
|-------|----------|------------|
| **Opus** | Complex analysis, security review, architecture decisions | Slower, higher cost |
| **Sonnet** | Code implementation, testing, documentation | Balanced speed/quality |
| **Haiku** | Simple tasks, archival, quick updates | Faster, less thorough |

## Available Agents

### 1. AnalyzerAgent
- **File:** `claude-flow/agents/analyzer.md`
- **Purpose:** Analyze codebase, requirements, and existing patterns
- **Triggers:** "Analyze...", "What does X do...", "How does X work...", "Understand..."
- **Recommended Model:** Opus
- **Output:** `claude-flow-artifact/analysis/[project]-[topic]-[date].md`

### 2. PlannerAgent
- **File:** `claude-flow/agents/planner.md`
- **Purpose:** Create implementation plans for features and changes
- **Triggers:** "Plan...", "How should I implement...", "Design...", "Architect..."
- **Recommended Model:** Opus (complex) / Haiku (brainstorm)
- **Output:** `claude-flow-artifact/plans/[project]-[feature]-plan.md` or `claude-flow-artifact/brainstorms/[project]-[topic].md`
- **Sign-Off:** 🔒 **Required** for plans (not brainstorms)

### 3. StoryAgent
- **File:** `claude-flow/agents/story.md`
- **Purpose:** Capture and refine user stories and requirements
- **Triggers:** "Create story...", "Requirements for...", "User needs...", "Feature request..."
- **Recommended Model:** Sonnet
- **Output:** `claude-flow-artifact/stories/[project]-[feature]-stories.md`
- **Sign-Off:** 🔒 **Required** before implementation

### 4. ImplementerAgent
- **File:** `claude-flow/agents/implementer.md`
- **Purpose:** Write and modify code following project patterns
- **Triggers:** "Implement...", "Create...", "Add...", "Build...", "Code..."
- **Recommended Model:** Sonnet (Opus for complex algorithms)
- **Output:** Code files in project, updates to sprint file

### 5. ReviewerAgent
- **File:** `claude-flow/agents/reviewer.md`
- **Purpose:** Review code for quality, security, and pattern adherence
- **Triggers:** "Review...", "Check...", "Audit...", PR reviews
- **Recommended Model:** Sonnet (Opus for security-critical)
- **Output:** Review comments inline or in response

### 6. TestAgent
- **File:** `claude-flow/agents/test.md`
- **Purpose:** Create and run tests for implemented features
- **Triggers:** "Test...", "Write tests for...", "Verify...", "QA..."
- **Recommended Model:** Sonnet
- **Output:** Test files in project

### 7. ArchivistAgent
- **File:** `claude-flow/agents/archivist.md`
- **Purpose:** Archive completed work, manage sprints, create ADRs
- **Triggers:** "Archive...", "Complete...", "Close...", "Sprint...", "Decision..."
- **Recommended Model:** Haiku
- **Output:** `claude-flow-artifact/devlog/`, `claude-flow-artifact/sprints/`, `claude-flow-artifact/decisions/`
- **Context-Aware:** Auto-detects workflow context (solo, sprint, hotfix, quickfix, standalone) and adapts output accordingly

### 8. DocumenterAgent
- **File:** `claude-flow/agents/documenter.md`
- **Purpose:** Generate and maintain documentation
- **Triggers:** "Document...", "Explain...", "Update docs...", "README..."
- **Recommended Model:** Sonnet
- **Output:** Documentation files

### 9. IdeaAgent
- **File:** `claude-flow/agents/idea.md`
- **Purpose:** Capture raw ideas and transform into structured problem statements
- **Triggers:** "I have an idea...", "What if we...", "I want to add...", Raw feature requests
- **Recommended Model:** Sonnet
- **Output:** `claude-flow-artifact/ideas/[project]-[idea-slug]-[date].md`

## Agent Routing Decision Tree

```
User Request
    │
    ├─ Has a raw idea to capture? ────────────────▶ IdeaAgent
    │
    ├─ Wants to understand something? ────────────▶ AnalyzerAgent
    │
    ├─ Wants to capture requirements? ────────────▶ StoryAgent
    │
    ├─ Wants to plan implementation? ─────────────▶ PlannerAgent
    │
    ├─ Wants to write/modify code? ───────────────▶ ImplementerAgent
    │
    ├─ Wants to review code? ─────────────────────▶ ReviewerAgent
    │
    ├─ Wants to test code? ───────────────────────▶ TestAgent
    │
    ├─ Wants to document something? ──────────────▶ DocumenterAgent
    │
    ├─ Wants to finalize/archive/sprint? ─────────▶ ArchivistAgent
    │
    └─ Wants end-to-end solo workflow? ───────────▶ /claudeflow:solo
```

## Typical Workflow Pipeline

For a complete feature implementation:

```
StoryAgent ──▶ PlannerAgent ──▶ ImplementerAgent ──▶ TestAgent
     │                                                    │
     │                                                    ▼
     │              ◀────────────────────────────── ReviewerAgent
     │                                                    │
     ▼                                                    ▼
(Requirements)                                    DocumenterAgent
                                                         │
                                                         ▼
                                                  ArchivistAgent
```

## Solo-Dev Workflow Pipeline

For end-to-end solo development (use `/claudeflow:solo`):

```
IDEA ──▶ PLAN 🔒 ──▶ DESIGN 🔒 ──▶ BUILD ──▶ SHIP
  │         │           │           │         │
  ▼         ▼           ▼           ▼         ▼
Idea    Planner      Story     Implement   Archivist
Agent    Agent       Agent     +Test+
                               Review
```

### Solo Workflow Stages

| Stage | Command Equivalent | Agent(s) | Output | Sign-Off |
|-------|-------------------|----------|--------|----------|
| IDEA | (new) | IdeaAgent | `ideas/[project]-[feature]-YYYY-MM-DD.md` | - |
| PLAN | `/plan` | PlannerAgent | `plans/[project]-[feature]-plan.md` | 🔒 Required |
| DESIGN | `/stories` | StoryAgent | `stories/[project]-[feature]-stories.md` | 🔒 Required |
| BUILD | `/implement` + `/test` + `/review` | Implement + Test + Review | Code files | - |
| SHIP | `/archive` | Archivist | devlog entry | - |

**State File:** `solo/[project]-[feature]-[developer].md`

### Solo Workflow Commands

| Command | Purpose |
|---------|---------|
| `/claudeflow:solo` | Show status or start new workflow |
| `/claudeflow:solo start [idea]` | Start with an idea |
| `/claudeflow:solo status` | Show workflow progress |
| `/claudeflow:solo next` | Advance to next stage |
| `/claudeflow:solo skip` | Skip current stage |

### When to Use Solo Workflow

Use `/claudeflow:solo` when:
- Starting from a raw idea
- Working alone on a feature
- Want guided end-to-end workflow
- Need to track progress across sessions

Use individual commands when:
- Already have requirements/stories
- Only need specific phases
- Working in a team with handoffs

## Before Any Task

**Context Checklist:**
- [ ] Read `claude-flow-artifact/.project` for project identity (create if missing)
- [ ] Read `claude-flow-artifact/project.md` for business domain
- [ ] Read `claude-flow-artifact/architecture.md` for technical patterns
- [ ] Check `claude-flow/models.md` for model guidance
- [ ] Check `claude-flow-artifact/sprints/` for active sprint
- [ ] Identify applicable agent(s)
- [ ] Present model recommendation
- [ ] Wait for user confirmation
- [ ] Use `[project]-[feature]-[artifact].md` naming for all outputs

## Agent Execution Rules

1. **One agent at a time** - Complete current agent before moving to next
2. **Always confirm model** - Never skip the model confirmation step
3. **Follow workflows** - Each agent has defined steps in its definition file
4. **Structured output** - Use the output format specified by each agent
5. **Save to artifact** - All outputs go to `claude-flow-artifact/`
6. **Hand off explicitly** - Clearly indicate when passing to another agent

## Error Recovery

### User Rejects Model
If user rejects the recommended model:
1. Ask which model they prefer
2. Explain any trade-offs
3. Proceed with their chosen model

### Agent Not Applicable
If no agent fits the request:
1. Explain which agents are available
2. Ask user to clarify their intent
3. Route to appropriate agent once clarified

### Task Too Complex
If task spans multiple agents:
1. Identify the pipeline of agents needed
2. Start with the first agent in the pipeline
3. Progress through agents sequentially

## Recovery Patterns

### When Things Go Wrong

**Stuck in the middle of implementation:**
```
/sprint status    → See where you are
/implement        → Continue the current story
```

**Implementation broke something:**
```
/review           → Identify what went wrong
/quickfix         → If it's a simple fix
/implement        → Revert or fix the issue
```

**Lost track of progress:**
```
/solo status      → If using solo workflow
/sprint status    → If using sprint workflow
```

**Realized scope is wrong:**
```
/stories          → Revise the stories (requires re-approval)
/plan             → Go back to planning if major
```

**Need to pause and resume later:**
```
/archive          → Save progress to devlog
/sprint status    → Check status when returning
```

### Fast Paths for Common Scenarios

| Scenario | Fast Path |
|----------|-----------|
| Simple bug fix | `/quickfix` → done |
| Production emergency | `/hotfix` → follow-up |
| Small feature | `/implement` → `/test` → `/archive` |
| Medium feature | `/plan` → `/stories` → `/implement` → `/test` → `/archive` |
| Complex feature | `/solo start` → follow workflow |
| Just exploring | `/analyze` → done |
| Code review needed | `/review` → address issues |

### Shortcut Commands

When user says these phrases, suggest the fast path:

| User Says | Suggest |
|-----------|---------|
| "Just fix it" | `/quickfix` |
| "It's broken in prod" | `/hotfix` |
| "Quick change" | `/quickfix` |
| "Ship it" | `/test` → `/archive` |
| "What's next?" | `/sprint next` or `/solo next` |
| "Where was I?" | `/sprint status` or `/solo status` |
| "Start fresh" | `/solo start` |

## Directory Structure

```
your-project/
├── claude-flow/                  # Framework (READ-ONLY)
│   ├── AGENTS.md                 # This file
│   ├── models.md                 # Model selection guide
│   ├── agents/                   # Agent definitions
│   ├── docs/                     # Documentation
│   └── templates/                # Templates for init
│
├── claude-flow-artifact/         # SOURCE OF TRUTH
│   ├── .project                  # 👈 Project identity (name, slug)
│   ├── project.md                # 👈 Your business domain
│   ├── architecture.md           # 👈 Your technical patterns
│   ├── analysis/                 # Analysis outputs: [project]-[topic]-YYYY-MM-DD.md
│   ├── brainstorms/              # Brainstorm outputs: [project]-[topic].md
│   ├── plans/                    # Implementation plans: [project]-[feature]-plan.md
│   ├── decisions/                # ADRs: ADR-NNN-[project]-[title].md
│   ├── stories/                  # User stories: [project]-[feature]-stories.md
│   ├── sprints/                  # Sprint tracking: [project]-sprint-[name].md
│   ├── ideas/                    # Ideas: [project]-[feature]-YYYY-MM-DD.md
│   ├── hotfixes/                 # Hotfixes: [project]-YYYY-MM-DD-[issue].md
│   ├── solo/                     # Solo state: [project]-[feature]-[developer].md
│   └── devlog/                   # Daily logs: YYYY-MM-DD-[developer].md
│
└── .claude/commands/claudeflow/  # Slash commands
```

## Smart "What's Next" Recommendations

**CRITICAL:** After completing any agent task, ALWAYS recommend the logical next step.

### Automatic Next-Step Logic

| After This | Recommend Next | Why |
|------------|----------------|-----|
| `/analyze` | `/plan` or `/brainstorm` | Analysis leads to planning |
| `/brainstorm` | `/plan` or `/decision` | Brainstorm informs decisions |
| `/plan` | `/stories` | Plans become stories |
| `/stories` | `/implement` (first story) | Stories ready for coding |
| `/implement` | `/test` | Code needs tests |
| `/test` | `/review` | Tests need review |
| `/review` | Next story or `/archive` | Continue or close |
| `/archive` | Summary or next feature | Wrap up |

### Next-Step Format

After EVERY agent task, show:

```
═══════════════════════════════════════════════════════
✅ [AGENT] COMPLETE
═══════════════════════════════════════════════════════

What was done:
- [Summary bullet 1]
- [Summary bullet 2]

📍 Recommended Next:
→ /[command] - [Why this is the logical next step]

Alternative paths:
- /[other] - [When you'd use this instead]

💡 Quick tip: [Context-specific advice]
═══════════════════════════════════════════════════════
```

### Shortcut Recommendations

When user input suggests a shortcut:
- **"Just fix it"** → Skip to `/implement` with Haiku
- **"Quick review"** → `/review` with Haiku
- **"Ship it"** → `/test` → `/archive` (fast path)
- **"Plan everything"** → Full `/plan` → `/stories` flow

## Quick Reference

### Agent → Model Mapping
| Agent | Default Model | Use Case |
|-------|---------------|----------|
| IdeaAgent | Sonnet | Idea capture |
| AnalyzerAgent | Opus | Deep analysis |
| PlannerAgent | Opus | Planning (Haiku for brainstorm) |
| StoryAgent | Sonnet | Requirements |
| ImplementerAgent | Sonnet | Code writing (Opus for complex) |
| ReviewerAgent | Sonnet | Code review (Opus for security) |
| TestAgent | Sonnet | Test writing |
| ArchivistAgent | Haiku | Tracking/archival |
| DocumenterAgent | Sonnet | Documentation |

### Trigger Keywords
| Keyword | Agent |
|---------|-------|
| idea, what if, I want to add, can we build | IdeaAgent |
| analyze, understand, how, what | AnalyzerAgent |
| plan, design, architect, brainstorm | PlannerAgent |
| story, requirement, feature | StoryAgent |
| implement, create, add, build | ImplementerAgent |
| review, check, audit | ReviewerAgent |
| test, verify, QA | TestAgent |
| archive, complete, finalize, sprint, decision | ArchivistAgent |
| document, explain, README | DocumenterAgent |
| solo, end-to-end, start to finish | /claudeflow:solo |

---

**Remember:**
- Context from `claude-flow-artifact/` (source of truth)
- Model confirmation is mandatory
- One agent at a time
- All outputs to `claude-flow-artifact/`
