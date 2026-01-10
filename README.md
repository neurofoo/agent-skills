# OODA Loop

A structured decision-making framework for AI coding assistants. Based on Boyd's OODA loop, adapted for any domain—business, creative, technical, personal, or research.

```
OBSERVE → ORIENT → DECIDE → EXECUTE
   ↑                           │
   └───────── feedback ────────┘
```

## The Framework

| Phase | Question | Risk if Skipped |
|-------|----------|-----------------|
| **Observe** | What is actually happening? | Solving the wrong problem |
| **Orient** | Why is it happening? | Treating symptoms, not causes |
| **Decide** | What's the best approach? | Suboptimal or risky choice |
| **Execute** | Did it work? | Unverified assumptions |

## Commands

| Command | Purpose |
|---------|---------|
| `/ooda` | Run full 4-phase analysis |
| `/observe` | Gather facts and current state |
| `/orient` | Analyze root causes and context |
| `/decide` | Generate and evaluate options |
| `/execute` | Plan implementation with verification |

## Usage Examples

```
/ooda Should I accept this job offer?
/ooda Why did our conversion rate drop 20%?
/ooda How should I approach this refactor?
```

Or run phases individually:

```
/observe The deploy failed and users are reporting errors
/orient [after gathering facts]
/decide [after understanding root cause]
/execute [after choosing approach]
```

## Installation

### Claude Code

```bash
# User-level (all projects)
git clone https://github.com/neurofoo/ooda-loop.git
cp -r ooda-loop/claude/ooda-loop ~/.claude/commands/

# Or project-level (single project)
cp -r ooda-loop/claude/ooda-loop .claude/commands/
```

<!--
### OpenCode

```bash
# TBD
```

### OpenAI

```bash
# TBD
```
-->

## Structure

```
claude/
  ooda-loop/
    SKILL.md              # Skill metadata and overview
    commands/
      ooda.md             # Full loop analysis
      observe.md          # Gather facts
      orient.md           # Analyze causes
      decide.md           # Evaluate options
      execute.md          # Plan action
    references/
      mental-models.md    # Frameworks for analysis
      examples.md         # Domain examples
```

## When to Use

**Full loop** (`/ooda`):
- High-stakes decisions
- Unfamiliar situations
- Multiple stakeholders
- Irreversible actions

**Individual phases**:
- When you're already mid-process
- To go deeper on a specific phase
- Quick lightweight analysis

## License

MIT
