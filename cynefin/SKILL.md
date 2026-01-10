---
name: cynefin
description: Sense-making framework that categorizes problems by their nature (Simple, Complicated, Complex, Chaotic, Confused) to select the right approach. Different problems require fundamentally different responses.
user-invocable: true
---

# Cynefin Framework

A sense-making framework developed by Dave Snowden that helps leaders recognize what kind of problem they're facing and respond appropriately.

The key insight: Different types of problems require fundamentally different approaches. What works in one domain can be counterproductive in another.

## Available Commands

| Command | Purpose |
|---------|---------|
| `/cynefin` | Analyze a situation through the Cynefin lens |
| `/categorize` | Determine which domain a problem belongs to |

## Usage

```
/cynefin Our new market expansion strategy
/cynefin Why is team morale so low?
/categorize The bug in our payment system
```

## The Five Domains

```
                    ORDERED              UNORDERED
              ┌─────────────────┬─────────────────┐
              │   COMPLICATED   │    COMPLEX      │
              │                 │                 │
              │   Analyze →     │   Probe →       │
              │   Sense →       │   Sense →       │
              │   Respond       │   Respond       │
              │                 │                 │
              │   (Expert)      │   (Emergent)    │
              ├─────────────────┼─────────────────┤
              │   OBVIOUS/      │    CHAOTIC      │
              │   SIMPLE        │                 │
              │                 │                 │
              │   Sense →       │   Act →         │
              │   Categorize →  │   Sense →       │
              │   Respond       │   Respond       │
              │                 │                 │
              │   (Best         │   (Novel)       │
              │   Practice)     │                 │
              └─────────────────┴─────────────────┘
                            CONFUSED
                      (Don't know which domain)
```

## The Domains

| Domain | Characteristic | Approach | Example |
|--------|---------------|----------|---------|
| **Simple/Obvious** | Clear cause→effect | Best practice | Following a recipe |
| **Complicated** | Cause→effect with analysis | Expert analysis | Engineering a bridge |
| **Complex** | Cause→effect only in hindsight | Safe-to-fail probes | Raising a child |
| **Chaotic** | No perceivable cause→effect | Act first to stabilize | Crisis response |
| **Confused** | Don't know which domain | Break down, categorize | Most initial states |

## When to Use

- Strategic planning and problem-solving
- Organizational change initiatives
- Project management approach selection
- Crisis response calibration
- Avoiding "best practice" when it doesn't apply

## References

See `references/domains.md` for detailed domain characteristics.
See `references/examples.md` for categorized examples.
