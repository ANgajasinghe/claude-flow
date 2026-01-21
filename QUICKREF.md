# ClaudeFlow Quick Reference

## First Time Setup

```
/claudeflow:init    ← Run this FIRST!
```

## Solo Workflow (Recommended)

```
/claudeflow:solo start "your idea"
    ↓
  IDEA → PLAN 🔒 → DESIGN 🔒 → BUILD → SHIP
    ↓
/claudeflow:solo next    (advance stages)
/claudeflow:solo status  (check progress)
```

## All Commands

| Command | Model | What it does |
|---------|-------|--------------|
| `/claudeflow:init` | Haiku | Initialize ClaudeFlow |
| `/claudeflow:solo` | - | End-to-end workflow |
| `/claudeflow:analyze` | Opus | Deep analysis |
| `/claudeflow:plan` | Opus | Implementation plan 🔒 |
| `/claudeflow:stories` | Sonnet | User stories 🔒 |
| `/claudeflow:implement` | Sonnet | Write code |
| `/claudeflow:test` | Sonnet | Write tests |
| `/claudeflow:review` | Sonnet | Code review |
| `/claudeflow:archive` | Haiku | Save devlog |
| `/claudeflow:quickfix` | Haiku | Fast bug fix |
| `/claudeflow:hotfix` | Sonnet | Emergency fix |
| `/claudeflow:decision` | Haiku | Record ADR |

🔒 = Needs approval before continuing

## Fast Paths

```
Simple bug      → /quickfix
Prod emergency  → /hotfix
New feature     → /solo start "idea"
Where was I?    → /solo status
End of day      → /archive
```

## Models

```
Haiku  = Fast, simple tasks (archival, quick fixes)
Sonnet = Balanced, most work (code, tests, reviews)
Opus   = Complex, critical tasks (analysis, planning)
```

## Key Files

```
claude-flow-artifact/
├── .project        ← Project identity (REQUIRED)
├── .developer      ← Your identity (git-ignored)
├── project.md      ← Your business context
├── architecture.md ← Your tech patterns
└── [outputs]/      ← Generated artifacts
```

## File Naming

All outputs use: `[slug]-[feature]-[type].md`

Example: `bixbloom-billing-plan.md`

## Sign-Off

When you see:
```
═══════════════════════════════════════
📋 SIGN-OFF REQUIRED
═══════════════════════════════════════
```

Respond with:
- `approved` or `lgtm` - Accept
- `change X` - Request changes
- `reject` - Go back

## Recovery

```
Lost?     → /solo status
Broke it? → /review then /quickfix
Complex?  → /analyze then /plan
```

---

**Tip**: Run `/claudeflow:init` first, then edit `claude-flow-artifact/project.md` for better AI understanding of your domain.
