# ClaudeFlow Framework - Brainstorm Iterations

## Iteration 1: Gap Analysis

### Current State Assessment

**What we have:**
- 10 slash commands covering the development lifecycle
- 8 agent definitions with model recommendations
- Sprint management for tracking stories
- Artifact storage separated from framework
- CLAUDE.md integration

**Identified Gaps:**

1. **No dependency management between stories**
   - Stories may depend on each other
   - No way to block/unblock based on dependencies

2. **Missing context handoff between commands**
   - Each command starts fresh
   - Previous command output not automatically fed to next

3. **No rollback/undo mechanism**
   - If implementation goes wrong, no easy way to revert
   - No checkpoint system

4. **Limited error handling guidance**
   - What happens when a story is blocked?
   - How to handle partial implementations?

5. **No estimation tracking**
   - Story points exist but not tracked against actuals
   - No velocity calculation

6. **Missing code generation patterns**
   - ImplementerAgent has no templates
   - Each implementation starts from scratch

7. **No integration with external tools**
   - Jira/Linear export not structured
   - Git commit message standards not defined

8. **Sprint doesn't track time**
   - No time logging
   - Can't calculate actual vs estimated

### Proposed Improvements (Iteration 1)

1. Add dependency tracking to stories
2. Create context file that persists between commands
3. Add `/claudeflow:checkpoint` command
4. Add blocked state handling to sprint
5. Track actual time vs estimates
6. Create code templates in `claude-flow/templates/code/`
7. Add export formats for Jira/Linear
8. Add time tracking to sprint

---

## Iteration 2: Enhanced Framework Design

### New Commands to Add

| Command | Purpose |
|---------|---------|
| `/claudeflow:context` | Show/manage current context |
| `/claudeflow:checkpoint` | Create restore point |
| `/claudeflow:rollback` | Revert to checkpoint |
| `/claudeflow:export` | Export to Jira/Linear format |

### Enhanced Story Format

```markdown
## Story: S1 - Employee CRUD

**Dependencies**: None | S2, S3
**Blocked By**: None | S1
**Blocks**: S2, S3 | None

**Estimates**:
- Points: 5
- Time Estimate: 4h
- Actual Time: -

**Checkpoints**:
- [ ] CP1: Entity created
- [ ] CP2: Repository done
- [ ] CP3: Service layer done
- [ ] CP4: API endpoints done
- [ ] CP5: Tests passing
```

### Context Management

Create `claude-flow-artifact/.context.md`:

```markdown
# Current Context

## Active Sprint
sprint: hr-module
story: S2
subtask: 2.3

## Last Command
command: /implement
output: claude-flow-artifact/sprints/hr-module.md
timestamp: 2024-01-15 14:30

## Recent Files Modified
- src/services/SalaryService.ts
- src/entities/Salary.ts

## Open Decisions
- [ ] Which tax calculation library to use?

## Blockers
- None
```

### Checkpoint System

```
claude-flow-artifact/
├── checkpoints/
│   ├── S1-CP1-entity-created/
│   │   ├── files.tar.gz
│   │   └── metadata.md
│   └── S1-CP2-repository-done/
│       ├── files.tar.gz
│       └── metadata.md
```

### Time Tracking

Add to sprint file:
```markdown
## Time Log

| Date | Story | Subtask | Duration | Notes |
|------|-------|---------|----------|-------|
| 2024-01-15 | S1 | 1.1 | 45m | Entity creation |
| 2024-01-15 | S1 | 1.2 | 1h 30m | Repository with tests |

**Total**: 2h 15m
**Remaining Estimate**: 1h 45m
```

### Velocity Tracking

```markdown
## Velocity

| Sprint | Planned | Completed | Velocity |
|--------|---------|-----------|----------|
| Sprint 1 | 18 pts | 15 pts | 83% |
| Sprint 2 | 16 pts | 16 pts | 100% |
| **Avg** | - | - | **91.5%** |
```

---

## Iteration 3: Production-Ready Polish

### Workflow Modes

**1. Quick Mode** (for small tasks)
```
/analyze → /implement → /test → /archive
```

**2. Standard Mode** (for features)
```
/brainstorm → /plan → /stories → /sprint → /implement → /test → /review → /archive
```

**3. Full Mode** (for major features)
```
/analyze → /brainstorm → /plan → /decision → /stories → /sprint → /implement → /test → /review → /archive
```

### Smart Defaults

- If no sprint active, `/implement` works on standalone story
- If sprint active, `/implement` auto-loads current story
- `/test` auto-detects what was just implemented
- `/review` auto-loads recent changes

### Error Recovery

**Blocked Story Protocol:**
1. Mark story as blocked with reason
2. Log blocker to sprint
3. Auto-suggest: skip to next story or investigate blocker
4. Create decision record if architectural blocker

**Failed Implementation Protocol:**
1. Rollback to last checkpoint
2. Log failure reason
3. Update story with learnings
4. Re-estimate if needed

### Quality Gates

Before marking story complete:
- [ ] All subtasks checked
- [ ] Tests written and passing
- [ ] No linting errors
- [ ] No type errors
- [ ] Review comments addressed (if any)

### Integration Hooks

**Git Integration:**
```markdown
## Git Conventions

Commit format:
[SPRINT-ID][STORY-ID] type: description

Example:
[HR-1][S2] feat: add salary calculation service

Branch naming:
feature/[sprint]-[story]-[short-desc]

Example:
feature/hr-module-s2-salary-calc
```

**Export Formats:**

Jira CSV:
```csv
Summary,Description,Story Points,Priority,Epic Link
"Salary Calculation","As a HR Manager...",8,High,HR-Module
```

Linear Markdown:
```markdown
---
title: Salary Calculation
priority: 1
estimate: 8
labels: [backend, hr-module]
---
As a HR Manager...
```

### Metrics Dashboard (Sprint Summary Enhanced)

```markdown
## Sprint Metrics

### Velocity
- Planned: 18 pts
- Completed: 15 pts
- Velocity: 83%

### Time
- Estimated: 12h
- Actual: 14h
- Accuracy: 86%

### Quality
- Stories completed: 3/4
- Tests written: 24
- Test coverage: 78%
- Bugs found in review: 2
- Bugs fixed: 2

### Blockers
- Total blockers: 1
- Resolved: 1
- Avg resolution time: 2h

### Decisions Made
- ADRs created: 2
- Pending decisions: 0
```

---

## Summary of Improvements

### Iteration 1 → 2
- Added dependency tracking
- Added context persistence
- Added checkpoint system
- Added time tracking
- Added export capability

### Iteration 2 → 3
- Added workflow modes (quick/standard/full)
- Added smart defaults
- Added error recovery protocols
- Added quality gates
- Added git integration
- Added metrics dashboard

### Final Command Set

| Command | Model | Purpose |
|---------|-------|---------|
| `/claudeflow:init` | Haiku | Initialize framework |
| `/claudeflow:analyze` | Opus | Deep analysis |
| `/claudeflow:brainstorm` | Haiku | Explore options |
| `/claudeflow:plan` | Opus | Implementation plan |
| `/claudeflow:decision` | Haiku | Create ADR |
| `/claudeflow:stories` | Sonnet | Create stories |
| `/claudeflow:sprint` | Haiku | Manage sprint |
| `/claudeflow:implement` | Opus | Write code |
| `/claudeflow:test` | Sonnet | Generate tests |
| `/claudeflow:review` | Haiku | Code review |
| `/claudeflow:archive` | Haiku | Daily log |
| `/claudeflow:context` | Haiku | Manage context |
| `/claudeflow:checkpoint` | Haiku | Create checkpoint |
| `/claudeflow:export` | Haiku | Export to tools |

### Key Principles (Refined)

1. **Context is King** - Always maintain and pass context
2. **One Story at a Time** - Focus prevents errors
3. **Checkpoint Often** - Enable safe rollback
4. **Track Everything** - Data enables improvement
5. **Quality Gates** - Don't skip validation
6. **Adapt the Workflow** - Use the mode that fits
