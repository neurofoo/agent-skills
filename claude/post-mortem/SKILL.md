---
name: post-mortem
description: Blameless incident analysis framework for understanding what happened, why, and how to prevent recurrence. Standard practice for production incidents and significant failures.
user-invocable: true
---

# Blameless Post-Mortem

A structured incident analysis that focuses on systemic causes rather than individual blame. The goal is learning and prevention, not punishment.

## Available Commands

| Command | Purpose |
|---------|---------|
| `/postmortem` | Run full blameless post-mortem analysis |
| `/incident` | Alias for /postmortem |

## Usage

```
/postmortem The 2-hour outage on Thursday
/incident Database migration failure
/postmortem Customer data exposure incident
```

## Core Principles

1. **Blameless**: People make mistakes; systems should prevent them from causing harm
2. **Thorough**: Understand the full chain of events
3. **Actionable**: Every post-mortem produces concrete improvements
4. **Shared**: Publish and discuss openly (within appropriate bounds)

## The Structure

```
1. Executive Summary
2. Timeline
3. Impact Assessment
4. Root Cause Analysis
5. Contributing Factors
6. Action Items
7. Lessons Learned
```

## When to Use

- Production incidents affecting customers
- Security incidents
- Significant project failures
- Near-misses (almost-incidents)
- Any event you want to prevent recurring

## References

See `references/template.md` for a detailed post-mortem template.
See `references/examples.md` for completed post-mortem examples.
