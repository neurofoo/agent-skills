---
name: moscow
description: Prioritization technique categorizing requirements as Must have, Should have, Could have, or Won't have. Clarifies scope and forces trade-off conversations.
user-invocable: true
---

# MoSCoW Prioritization

A prioritization framework that forces clarity about what's truly essential versus nice-to-have. The name comes from the categories: **M**ust, **S**hould, **C**ould, **W**on't.

## Available Commands

| Command | Purpose |
|---------|---------|
| `/moscow` | Categorize items into Must/Should/Could/Won't |

## Usage

```
/moscow [list of features for our MVP]
/moscow My weekend tasks: clean garage, fix bike, meal prep, call mom, organize photos
/moscow Requirements for the new hire
```

## The Categories

| Category | Meaning | If Missing... |
|----------|---------|---------------|
| **Must** | Non-negotiable; project fails without it | Failure; don't ship |
| **Should** | Important but not critical; workarounds exist | Degraded but viable |
| **Could** | Desirable if time/resources permit | No significant impact |
| **Won't** | Explicitly out of scope for this iteration | Not expected |

## Key Principle

**Must ≤ 60% of total effort**

If everything is a "Must," nothing is. The power of MoSCoW is forcing the "Won't" conversation—explicitly agreeing what you're NOT doing.

## When to Use

- Defining MVP scope
- Sprint or release planning
- Project scoping with stakeholders
- Personal to-do prioritization
- Any situation where everything feels "important"

## References

See `references/examples.md` for detailed walkthroughs.
