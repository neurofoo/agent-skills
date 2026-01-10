---
name: ooda-loop
description: Universal decision-making framework using the OODA loop (Observe, Orient, Decide, Act). Provides slash commands for structured problem-solving across any domain—business, creative, research, technical, or personal decisions.
user-invocable: true
---

# OODA Loop Framework

Slash commands for systematic decision-making based on Boyd's OODA loop.

## Available Commands

| Command | Purpose |
|---------|---------|
| `/ooda` | Run full OODE loop analysis on a problem |
| `/observe` | Gather facts and current state |
| `/orient` | Analyze root causes and context |
| `/decide` | Generate and evaluate options |
| `/execute` | Plan implementation with verification |

## Usage

```
/ooda Why did our conversion rate drop 20%?
/ooda Should I accept this job offer?
/ooda How should I approach writing my novel?
```

Or run individual phases:

```
/observe [describe situation]
/orient [after observing, analyze why]
/decide [after orienting, choose approach]
/execute [after deciding, plan action]
```

## The Loop

```
OBSERVE → ORIENT → DECIDE → EXECUTE
   ↑                           │
   └───────── feedback ────────┘
```

## When to Use

- Complex decisions with multiple factors
- Problems with unclear root causes
- High-stakes or irreversible choices
- Unfamiliar situations
- Any time you catch yourself jumping to solutions

## References

See `references/examples.md` for detailed walkthroughs across domains.
See `references/mental-models.md` for frameworks useful in the ORIENT phase.
