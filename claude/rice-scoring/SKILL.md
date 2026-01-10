---
name: rice-scoring
description: Quantitative prioritization framework scoring initiatives by Reach, Impact, Confidence, and Effort. Cuts through opinion-based prioritization with (somewhat) objective numbers.
user-invocable: true
---

# RICE Scoring

A prioritization framework developed at Intercom that scores initiatives using four factors:

- **R**each: How many people/events in a time period?
- **I**mpact: How much will it move the needle per person?
- **C**onfidence: How sure are we about our estimates?
- **E**ffort: How much work (person-months)?

**RICE Score = (Reach × Impact × Confidence) / Effort**

## Available Commands

| Command | Purpose |
|---------|---------|
| `/rice` | Score and rank a list of initiatives |
| `/score` | Alias for /rice |

## Usage

```
/rice [list of features or initiatives to prioritize]
/score Feature A vs Feature B vs Feature C
```

## The Formula

```
RICE = (Reach × Impact × Confidence) / Effort
```

| Factor | How to Estimate |
|--------|-----------------|
| **Reach** | # of users/customers/events per quarter |
| **Impact** | 3=massive, 2=high, 1=medium, 0.5=low, 0.25=minimal |
| **Confidence** | 100%=high, 80%=medium, 50%=low |
| **Effort** | Person-months of work |

## When to Use

- Prioritizing product roadmap features
- Choosing between growth initiatives
- Resource allocation decisions
- Quarterly planning
- Any time "most important" is contested

## Key Insight

RICE doesn't give perfect answers—it forces structured thinking about what matters. The conversation about why scores differ is often more valuable than the scores themselves.

## References

See `references/examples.md` for detailed walkthroughs.
