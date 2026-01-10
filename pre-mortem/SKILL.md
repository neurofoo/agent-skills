---
name: pre-mortem
description: Prospective hindsight technique that imagines a plan has failed, then works backward to identify causes and preventions. Surfaces risks that optimism blinds us to.
user-invocable: true
---

# Pre-Mortem

A technique developed by psychologist Gary Klein. Instead of asking "what could go wrong?" (which triggers defensiveness), you assume the project has already failed and ask "what went wrong?"

This mental time-travel bypasses optimism bias and surfaces risks people are reluctant to voice.

## Available Commands

| Command | Purpose |
|---------|---------|
| `/premortem` | Imagine failure and work backward to prevent it |

## Usage

```
/premortem We're launching the new pricing page next week
/premortem I'm about to accept this job offer
/premortem We're migrating to the new database over the weekend
```

## The Process

```
1. Assume complete failure
   ↓
2. "It's 6 months later. This was a disaster. What happened?"
   ↓
3. List all plausible causes of failure
   ↓
4. Prioritize by likelihood × impact
   ↓
5. Create mitigations for top risks
```

## When to Use

- Before launching a product, feature, or campaign
- Before making a major decision (hire, investment, partnership)
- Before a risky operation (migration, deployment, event)
- When the team seems overconfident
- When you suspect people are holding back concerns

## Why It Works

- **Prospective hindsight**: Imagining an event has happened increases ability to identify causes by 30%
- **Permission to criticize**: Framing as "what went wrong" rather than "what could go wrong" makes it safe to voice concerns
- **Defeats groupthink**: Legitimizes dissent

## References

See `references/examples.md` for detailed walkthroughs.
