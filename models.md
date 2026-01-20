# Model Selection Guide

## Quick Decision (TL;DR)

```
Simple/fast task     → Haiku   (cheap, fast)
Code/tests/docs      → Sonnet  (balanced)
Complex/security     → Opus    (thorough)
```

## Smart Model Switching

**Auto-downgrade when:**
- Task simpler than expected → suggest Haiku
- Just wrapping up → switch to Haiku
- User says "keep it simple" → use lower model

**Auto-upgrade when:**
- Found security concerns → suggest Opus
- Unexpected complexity → suggest Opus
- User says "be thorough" → use higher model

---

This guide helps you choose the right model for each task in ClaudeFlow.

## Available Models

### Haiku
**Best for:** Fast, simple tasks that don't require deep reasoning.

| Attribute | Rating |
|-----------|--------|
| Speed | Fast |
| Cost | Low |
| Reasoning | Basic |
| Code Quality | Adequate |
| Creativity | Limited |
| Attention to Detail | Basic |
| Complex Analysis | Not recommended |

**Ideal tasks:**
- Simple file operations
- Archival and cleanup
- Quick documentation updates
- Straightforward bug fixes
- Formatting changes

**Avoid for:**
- Security analysis
- Complex refactoring
- Architecture decisions
- Deep code analysis

---

### Sonnet
**Best for:** Balanced tasks requiring good quality with reasonable speed.

| Attribute | Rating |
|-----------|--------|
| Speed | Moderate |
| Cost | Medium |
| Reasoning | Good |
| Code Quality | High |
| Creativity | Good |
| Attention to Detail | Good |
| Complex Analysis | Capable |

**Ideal tasks:**
- Code implementation
- Test writing
- Documentation generation
- Standard feature development
- Requirements capture
- Most day-to-day development tasks

**Avoid for:**
- Critical security reviews
- Complex architectural decisions
- Deep codebase analysis

---

### Opus
**Best for:** Complex tasks requiring deep reasoning and thorough analysis.

| Attribute | Rating |
|-----------|--------|
| Speed | Slower |
| Cost | Higher |
| Reasoning | Exceptional |
| Code Quality | Excellent |
| Creativity | High |
| Attention to Detail | Exceptional |
| Complex Analysis | Excellent |

**Ideal tasks:**
- Security audits
- Architecture design
- Complex algorithm implementation
- Code review (thorough)
- Deep codebase analysis
- Strategic planning
- Trade-off analysis

**Consider alternatives for:**
- Simple, repetitive tasks
- Quick fixes
- Basic documentation

---

## Model Selection by Agent

| Agent | Recommended | Alternative | When to Switch |
|-------|-------------|-------------|----------------|
| **AnalyzerAgent** | Opus | Sonnet | Quick overview vs deep analysis |
| **PlannerAgent** | Opus | Sonnet | Complex feature vs simple change |
| **StoryAgent** | Sonnet | Haiku | Detailed story vs simple requirement |
| **ImplementerAgent** | Sonnet | Opus/Haiku | Standard code vs complex algorithm vs trivial fix |
| **ReviewerAgent** | Opus | Sonnet | Security-critical vs general review |
| **TestAgent** | Sonnet | Opus/Haiku | Standard tests vs complex scenarios vs simple units |
| **ArchivistAgent** | Haiku | Sonnet | Simple archive vs summary generation |
| **DocumenterAgent** | Sonnet | Opus/Haiku | Standard docs vs API reference vs quick update |

---

## Decision Framework

### Choose Haiku when:
- Task is straightforward with clear steps
- Speed is more important than depth
- No security implications
- Simple pattern matching/replacement
- Cost optimization is priority

### Choose Sonnet when:
- Task requires good code quality
- Balanced speed and quality needed
- Standard development workflows
- Documentation and testing
- Most feature implementations

### Choose Opus when:
- Task involves security considerations
- Deep reasoning required
- Architectural decisions needed
- Complex analysis or refactoring
- Quality is paramount over speed
- Multiple trade-offs to evaluate

---

## Model Confirmation Flow

When an agent is activated, always present:

```
[Agent Name] activated

Task: [Description]

Recommended Model: [Model]
Why:
  - [Reason 1]
  - [Reason 2]

Alternatives:
  - [Other model]: [Trade-off]

Proceed with [Model]?
```

Wait for user confirmation before proceeding.

---

## Override Guidelines

Users may override model recommendations. When they do:

1. **Acknowledge** the override
2. **Explain** any trade-offs clearly
3. **Proceed** with the selected model
4. **Note** in output if quality may be affected

### Example Override Dialogue

**User:** "Use Haiku instead, this is a simple task"

**Response:** "Switching to Haiku. Note that for complex analysis, some patterns may be missed. Proceeding with Haiku..."

---

## Cost-Quality Trade-off Matrix

```
                    Quality
                      │
         Opus ────────┼────────────────▶
                      │              ▲
                      │              │
       Sonnet ────────┼──────────▶   │
                      │          ▲   │
                      │          │   │
        Haiku ────────┼──────▶   │   │
                      │      ▲   │   │
                      │      │   │   │
                      └──────┴───┴───┴────▶ Cost/Speed
                           Fast  Med  Slow
```

---

## Quick Reference Card

| Need | Model | Agent Examples |
|------|-------|----------------|
| Fast & cheap | Haiku | Archivist |
| Balanced | Sonnet | Implementer, Tester, Documenter |
| Thorough | Opus | Analyzer, Reviewer, Planner |

---

## Token Optimization Tips

1. **Start lean** - Begin with recommended model, upgrade only if needed
2. **Batch operations** - Do all file reads at once
3. **Skip optional steps** - If user has stories, skip straight to implement
4. **Concise artifacts** - Focus on decisions, not boilerplate
5. **Smart completion** - Switch to Haiku for final cleanup

## Recommended Model by Task Size

| Task | PLAN | DESIGN | BUILD | SHIP |
|------|------|--------|-------|------|
| Small fix | Haiku | Skip | Sonnet | Haiku |
| Medium feature | Sonnet | Sonnet | Sonnet | Haiku |
| Complex feature | Opus | Sonnet | Sonnet | Haiku |
| Security-critical | Opus | Opus | Opus | Sonnet |

## Brief Confirmation Format

Keep model confirmation concise:

```
📊 Model: Sonnet
   Why: Standard code implementation
   Alt: Haiku (if very simple) | Opus (if complex)

Proceed? (y/n/change)
```

Don't over-explain. Users learn the models quickly.
