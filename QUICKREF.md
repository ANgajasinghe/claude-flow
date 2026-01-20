# ClaudeFlow Quick Reference

## Solo Workflow (Recommended)

```
/solo start "your idea"
    ↓
  IDEA → PLAN 🔒 → DESIGN 🔒 → BUILD → SHIP
    ↓
/solo next    (advance stages)
/solo status  (check progress)
```

## All Commands

| Command | Model | What it does |
|---------|-------|--------------|
| `/solo` | - | End-to-end workflow |
| `/analyze` | Opus | Deep analysis |
| `/plan` | Opus | Implementation plan 🔒 |
| `/stories` | Sonnet | User stories 🔒 |
| `/implement` | Opus | Write code |
| `/test` | Sonnet | Write tests |
| `/review` | Haiku | Code review |
| `/archive` | Haiku | Save devlog |
| `/quickfix` | Haiku | Fast bug fix |
| `/hotfix` | Sonnet | Emergency fix |
| `/sprint` | Haiku | Sprint management |
| `/decision` | Haiku | Record ADR |

🔒 = Needs approval before continuing

## Fast Paths

```
Simple bug      → /quickfix
Prod emergency  → /hotfix
New feature     → /solo start "idea"
Where was I?    → /solo status or /sprint status
End of day      → /archive
```

## Models

```
Haiku  = Fast, simple tasks
Sonnet = Balanced, most work
Opus   = Complex, critical tasks
```

## Key Files

```
claude-flow-artifact/
├── project.md      ← Your business context
├── architecture.md ← Your tech patterns
└── [outputs]/      ← Generated artifacts
```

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
Lost?     → /solo status or /sprint status
Broke it? → /review then /quickfix
Complex?  → /analyze then /plan
```

---

**Tip**: Edit `claude-flow-artifact/project.md` for better AI understanding of your domain.
