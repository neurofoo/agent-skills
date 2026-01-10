---
name: start-stop-continue
description: Simple retrospective framework identifying what to Start doing, Stop doing, and Continue doing. Great for team retros, personal reflection, and habit review.
user-invocable: true
---

# Start-Stop-Continue

A simple but effective retrospective technique that focuses on actionable changes. Instead of general feedback, it forces specificity: what exactly should we start, stop, or keep doing?

## Available Commands

| Command | Purpose |
|---------|---------|
| `/retro` | Run Start-Stop-Continue retrospective |
| `/ssc` | Alias for /retro |

## Usage

```
/retro Sprint 14 retrospective
/retro My morning routine
/retro Our team's communication practices
```

## The Framework

```
┌─────────────────────────────────────────────────────┐
│                                                     │
│  START              STOP              CONTINUE      │
│  What new things    What should we    What's        │
│  should we begin?   stop doing?       working well? │
│                                                     │
│  (+) additions      (-) removals      (=) maintain  │
│                                                     │
└─────────────────────────────────────────────────────┘
```

## When to Use

- Sprint/iteration retrospectives
- Project post-mortems
- Personal habit reviews
- Team health checks
- After major changes or initiatives
- Regular check-ins (weekly, monthly, quarterly)

## Key Principle

**Be specific and actionable**

- Bad: "Start communicating better"
- Good: "Start posting daily async updates in #project channel"

## References

See `references/examples.md` for detailed walkthroughs.
