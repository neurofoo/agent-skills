---
name: five-whys
description: Root cause analysis technique that iteratively asks "why" to drill past symptoms to underlying causes. Simple yet powerful for debugging, process issues, and understanding failures.
user-invocable: true
---

# Five Whys

A root cause analysis technique developed by Sakichi Toyoda at Toyota. By asking "why" repeatedly (typically five times), you move past surface symptoms to discover the true underlying cause.

## Available Commands

| Command | Purpose |
|---------|---------|
| `/5whys` | Run iterative why analysis on a problem |

## Usage

```
/5whys The deployment failed
/5whys Customer satisfaction scores dropped
/5whys The project is behind schedule
```

## The Process

```
Problem
  └─ Why? → Cause 1
       └─ Why? → Cause 2
            └─ Why? → Cause 3
                 └─ Why? → Cause 4
                      └─ Why? → Root Cause
```

## When to Use

- Debugging failures or defects
- Understanding process breakdowns
- Investigating customer complaints
- Post-incident analysis
- Any time you're treating symptoms instead of causes

## Key Principles

- Don't stop at the first answer—keep pushing
- Answers should be factual, not speculative
- Multiple root causes are possible (branch the analysis)
- The "five" is a guideline, not a rule—stop when you hit bedrock

## References

See `references/examples.md` for detailed walkthroughs.
