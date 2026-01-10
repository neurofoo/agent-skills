# RICE Prioritization Scoring

Score and rank initiatives using Reach, Impact, Confidence, and Effort to make prioritization decisions more objective.

## Instructions

For each initiative, estimate the four RICE factors, calculate the score, and rank them. Be explicit about assumptions behind each estimate.

### Output Format

**Context**
What are we prioritizing? What's the time horizon for Reach?

**Factor Definitions**
- **Reach**: [Define for this context, e.g., "users affected per quarter"]
- **Impact**: [Define for this context, e.g., "effect on conversion rate"]
- **Effort**: [Define unit, e.g., "engineer-weeks"]

**Scoring Table**

| Initiative | Reach | Impact | Confidence | Effort | RICE Score |
|------------|-------|--------|------------|--------|------------|
| [Name A] | [#] | [0.25-3] | [%] | [#] | [calculated] |
| [Name B] | [#] | [0.25-3] | [#] | [#] | [calculated] |
| [Name C] | [#] | [0.25-3] | [#] | [#] | [calculated] |

**Ranked Results**

1. **[Highest score]** — RICE: X
2. **[Second]** — RICE: X
3. **[Third]** — RICE: X

**Detailed Breakdown**

For each initiative:

### [Initiative Name]
- **Reach**: [X] — [Assumption: how did you estimate this?]
- **Impact**: [X] — [Reasoning for impact level]
- **Confidence**: [X%] — [What would increase confidence?]
- **Effort**: [X] — [What's included in this estimate?]
- **RICE Score**: (R × I × C) / E = [score]

**Sensitivity Analysis**
Which scores would change significantly if assumptions are wrong?

| Initiative | If Reach is 2x | If Impact is lower | If Effort is 2x |
|------------|----------------|--------------------|-----------------|
| [Name] | [new score] | [new score] | [new score] |

**Recommendation**
Based on the scores and analysis, the recommendation is:
> [What to prioritize and why, including any caveats]

**What RICE Doesn't Capture**
Note any important factors not reflected in scores:
- Strategic alignment
- Dependencies
- Team capability gaps
- Technical risk

## Guidelines

### Scoring Guide

**Reach** (per quarter or per time period)
- Be specific: "1,000 users" not "many users"
- Count events if relevant: "10,000 checkout attempts"

**Impact** (per person/event)
| Score | Meaning | Example |
|-------|---------|---------|
| 3 | Massive | Core value prop; people would quit without it |
| 2 | High | Significant improvement to key flow |
| 1 | Medium | Noticeable improvement |
| 0.5 | Low | Minor enhancement |
| 0.25 | Minimal | Nice to have |

**Confidence**
| Score | Meaning |
|-------|---------|
| 100% | High confidence; have data |
| 80% | Medium; reasonable estimate |
| 50% | Low; mostly guessing |

**Effort** (person-months or person-weeks)
- Include all work: design, engineering, QA, launch
- Round to nearest 0.5

$ARGUMENTS
