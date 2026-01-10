---
name: eisenhower
description: Prioritization matrix that categorizes tasks by urgency and importance. Helps distinguish what matters from what's just loud. Based on Eisenhower's "What is important is seldom urgent" principle.
user-invocable: true
---

# Eisenhower Matrix

A decision-making framework attributed to Dwight D. Eisenhower that prioritizes tasks based on two dimensions: urgency and importance.

The key insight: Urgent tasks demand attention but often aren't important. Important tasks drive results but rarely feel urgent.

## Available Commands

| Command | Purpose |
|---------|---------|
| `/eisenhower` | Categorize tasks into the 4-quadrant matrix |
| `/prioritize` | Alias for /eisenhower |

## Usage

```
/eisenhower [list of tasks or responsibilities]
/prioritize My work tasks for this week
```

## The Matrix

```
                    URGENT              NOT URGENT
              ┌─────────────────┬─────────────────┐
   IMPORTANT  │    Q1: DO       │   Q2: SCHEDULE  │
              │  Crisis, fires, │  Planning, growth│
              │   deadlines     │   relationships │
              ├─────────────────┼─────────────────┤
NOT IMPORTANT │   Q3: DELEGATE  │   Q4: ELIMINATE │
              │  Interruptions, │  Time wasters,  │
              │  some meetings  │   busy work     │
              └─────────────────┴─────────────────┘
```

## The Quadrants

| Quadrant | Action | Examples |
|----------|--------|----------|
| Q1: Urgent + Important | **DO** immediately | Deadlines, crises, emergencies |
| Q2: Not Urgent + Important | **SCHEDULE** time | Planning, learning, relationships |
| Q3: Urgent + Not Important | **DELEGATE** if possible | Most calls, some emails, some meetings |
| Q4: Not Urgent + Not Important | **ELIMINATE** | Social media, busy work, time fillers |

## Key Insight

**Q2 is where growth happens.** If you're always in Q1, you're firefighting. The goal is to spend more time in Q2 to prevent future Q1s.

## References

See `references/examples.md` for detailed walkthroughs.
