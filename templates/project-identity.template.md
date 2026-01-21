# ClaudeFlow Project Identity Template

This template is used to create the `.project` file during `/claudeflow:init`.

## File: `.project`

```
# ClaudeFlow Project Identity
project: [Project Name]
slug: [project-name-slug]
created: [YYYY-MM-DD]
```

## Usage

The `.project` file:
- Created during `/claudeflow:init` or first workflow command
- Located at `claude-flow-artifact/.project`
- Used to prefix all artifact filenames for multi-project support
- Should NOT be git-ignored (shared across team)

## Naming Convention

With project identity, all artifacts follow this pattern:
```
[project-slug]-[feature]-[artifact-type].md
```

### Examples

| Artifact | Without Project | With Project |
|----------|-----------------|--------------|
| Plan | `billing-plan.md` | `gym-management-billing-plan.md` |
| Stories | `login-stories.md` | `gym-management-login-stories.md` |
| Analysis | `auth-2025-01-20.md` | `gym-management-auth-2025-01-20.md` |
| Idea | `export-2025-01-20.md` | `gym-management-export-2025-01-20.md` |
| ADR | `ADR-001-database.md` | `ADR-001-gym-management-database.md` |
| Hotfix | `2025-01-20-crash.md` | `gym-management-2025-01-20-crash.md` |
| Sprint | `sprint-q1.md` | `gym-management-sprint-q1.md` |
| Solo State | `current.md` | `gym-management-current.md` |

## Slug Generation

Convert project name to slug:
1. Convert to lowercase
2. Replace spaces with hyphens
3. Remove special characters
4. Keep alphanumeric and hyphens only

Examples:
- "Gym Management" → `gym-management`
- "MSPlus Billing" → `msplus-billing`
- "My App v2.0" → `my-app-v20`
