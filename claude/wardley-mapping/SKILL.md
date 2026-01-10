---
name: wardley-mapping
description: Strategic analysis technique that maps value chains against evolution. Created by Simon Wardley, it reveals where to invest, build vs buy decisions, and competitive dynamics.
user-invocable: true
---

# Wardley Mapping

A strategic mapping technique developed by Simon Wardley that plots the components of a business or system on two axes: the value chain (visibility to user) and evolution (from genesis to commodity).

## Available Commands

| Command | Purpose |
|---------|---------|
| `/wardley` | Create a Wardley Map for a situation |
| `/map` | Alias for /wardley |

## Usage

```
/wardley Our SaaS product's technology stack
/wardley The job search market
/map Where should we invest R&D?
```

## The Map

```
                           VISIBLE TO USER
                                  ↑
                                  │
    GENESIS ─────────────────────────────────────→ COMMODITY
    (Novel)     Custom     Product    Commodity    (Utility)
                           │
                           │
                           ↓
                        INVISIBLE
```

**Y-axis**: Value Chain (top = visible to user, bottom = underlying infrastructure)
**X-axis**: Evolution (left = novel/uncertain, right = commodity/well-understood)

## Evolution Stages

| Stage | Characteristics | Strategy |
|-------|-----------------|----------|
| **Genesis** | New, uncertain, expensive, poorly understood | Explore, experiment |
| **Custom** | Emerging, improving, growing market | Build differentiators |
| **Product** | Defined, feature competition, scalable | Optimize, improve |
| **Commodity** | Standardized, price competition, utility | Buy, don't build |

## Key Principles

- **Build where it differentiates** (left side of map)
- **Buy where it's commodity** (right side of map)
- **Everything evolves rightward** over time
- **Inertia** is the enemy—yesterday's differentiator is tomorrow's commodity
- **Anchor on user need**—start mapping from what the user wants

## When to Use

- Technology investment decisions (build vs. buy)
- Competitive analysis
- Understanding market dynamics
- Identifying strategic moves
- Spotting commoditization threats

## References

See `references/components.md` for evolution characteristics.
See `references/examples.md` for sample Wardley Maps.
