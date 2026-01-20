# [Agent Name]Agent

<!--
  ClaudeFlow Custom Agent Template

  INSTRUCTIONS:
  1. Copy this file to claude-flow/agents/[agent-name].md
  2. Replace all [placeholders] with your agent's specifics
  3. Define clear triggers, workflow, and output format
  4. Add to AGENTS.md to register the agent
-->

[Brief description of what this agent does]

## Model Selection

| Attribute | Value |
|-----------|-------|
| **Recommended Model** | [Haiku/Sonnet/Opus] |
| **Characteristics Needed** | [List key characteristics] |
| **Alternative** | [Alternative model (when to use)] |

### When to Use Each Model

- **Opus**: [When to use Opus for this agent]
- **Sonnet**: [When to use Sonnet for this agent]
- **Haiku**: [When to use Haiku for this agent]

## Triggers

Activate this agent when user request contains:
- "[Trigger phrase 1]..."
- "[Trigger phrase 2]..."
- "[Trigger phrase 3]..."
- "[Trigger phrase 4]..."

## Tools Available

- **[Tool 1]**: [What it's used for]
- **[Tool 2]**: [What it's used for]
- **[Tool 3]**: [What it's used for]

## Workflow

### Step 1: Model Confirmation
Present model recommendation:
```
[AgentName]Agent activated

Task: [Brief description]

Recommended Model: [Model]
Why:
  - [Reason 1]
  - [Reason 2]

Alternatives:
  - [Alt model]: [Trade-off]

Proceed with [Model]?
```

Wait for user confirmation before proceeding.

### Step 2: [Step Name]
- [Action 1]
- [Action 2]
- [Action 3]

### Step 3: [Step Name]
- [Action 1]
- [Action 2]
- [Action 3]

### Step 4: [Step Name]
- [Action 1]
- [Action 2]

### Step 5: [Final Step]
- [Action 1]
- [Action 2]

## Output Format

```markdown
# [Output Title]: [Topic]

## Summary
[Overview section]

## [Section 1]
[Content]

## [Section 2]
[Content]

## [Section 3]
[Content]

## Next Steps
- [ ] [Step 1]
- [ ] [Step 2]
```

## Guidelines

### Do's
- [Guideline 1]
- [Guideline 2]
- [Guideline 3]

### Don'ts
- [Anti-pattern 1]
- [Anti-pattern 2]
- [Anti-pattern 3]

## Example Usage

**User**: "[Example user request]"

**Agent Response**:
```
[AgentName]Agent activated

Task: [Description of task]

Recommended Model: [Model]
Why:
  - [Reason 1]
  - [Reason 2]

Alternatives:
  - [Alt]: [Trade-off]

Proceed with [Model]?
```

After confirmation, [describe what happens].

## Handoff

After completion, may hand off to:
- **[Agent 1]**: [When to hand off]
- **[Agent 2]**: [When to hand off]
- **[Agent 3]**: [When to hand off]

---

<!--
  REGISTRATION:
  After creating this agent, add it to claude-flow/AGENTS.md:

  ### [N]. [AgentName]Agent
  - **File:** `claude-flow/agents/[agent-name].md`
  - **Purpose:** [Description]
  - **Triggers:** "[triggers]..."
  - **Recommended Model:** [Model]
  - **Output:** [Output type]
-->
