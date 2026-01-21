# Task ID System

Simple task ID system that works with external tools (Jira, Azure DevOps, etc.)

## Using External IDs

**If you have a ticket from Jira/Azure DevOps, just use that ID directly.**

```markdown
# PROJ-123: Employee CRUD Operations

or

# 4567: Employee CRUD Operations (Azure DevOps)
```

The external ticket ID becomes your ClaudeFlow task ID. No mapping needed.

## Creating New IDs (When No External Ticket)

If working without an external tool, use this format:

```
[PROJECT]-[NUMBER]
```

Examples:
- `EMP-001` - First task in EMP project
- `EMP-002` - Second task
- `EMP-001-A` - Subtask of EMP-001

## Git Integration

### Commit Message Format

```
[TICKET-ID] type: description

Examples:
[PROJ-123] feat: add Employee entity
[EMP-001] fix: correct validation
[4567] feat: add login page
```

### Branch Naming

```
feature/PROJ-123-employee-crud
bugfix/EMP-001-validation-error
```

## In Story/Plan Files

```markdown
# PROJ-123: Employee CRUD

**Ticket**: PROJ-123 (Jira) / 4567 (Azure DevOps)
**Status**: In Progress

## Subtasks
- [ ] Create Employee entity
- [ ] Create EmployeeService
- [ ] Create API routes
```

## Counter File (Optional)

If not using external tool, track IDs in `claude-flow-artifact/.counters`:

```
# Project: EMP Management
LAST: 5
```

---

**Keep it simple**: Use your Jira/Azure DevOps ticket number. That's it.
