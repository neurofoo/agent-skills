---
name: oode-loop
description: Universal decision-making and problem-solving framework using the OODE loop (Observe, Orient, Decide, Execute). Use this skill for any complex task requiring structured thinking—business decisions, creative projects, research, debugging, strategic planning, personal choices, analysis, or any situation where systematic reasoning improves outcomes. Triggers on requests involving decision-making, problem-solving, planning, analysis, or when facing ambiguous multi-step challenges.
---

# OODE Loop Framework

A universal approach to decision-making and problem-solving, adapted from Boyd's OODA loop.

## The OODE Loop

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│    ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│    │ OBSERVE  │───▶│  ORIENT  │───▶│  DECIDE  │───▶│ EXECUTE  │
│    └──────────┘    └──────────┘    └──────────┘    └──────────┘
│         │                                               │
│         └───────────────◀───────────────────────────────┘
│                        (feedback loop)
└─────────────────────────────────────────────────────────────┘
```

## Phase 1: OBSERVE

Gather information before acting. Separate facts from assumptions.

### Actions
- Collect relevant data and evidence
- Identify what is actually happening vs. what you expected
- Note constraints, resources, and stakeholders
- Document the current state objectively
- List unknowns and information gaps

### Output Format
```
## OBSERVE
- **Current State**: [What exists now—facts only]
- **Symptoms/Signals**: [What prompted this inquiry]
- **Scope**: [Boundaries of the situation]
- **Constraints**: [Resources, time, dependencies, rules]
- **Unknowns**: [What we don't yet know]
```

## Phase 2: ORIENT

Analyze and contextualize. Build understanding of *why*.

### Actions
- Identify root causes vs. surface symptoms
- Apply relevant mental models and frameworks
- Consider historical context and precedents
- Recognize patterns from similar situations
- Surface hidden assumptions and biases
- Understand different stakeholder perspectives

### Output Format
```
## ORIENT
- **Root Cause Analysis**: [Why is this happening]
- **Mental Models Applied**: [Frameworks that illuminate the situation]
- **Patterns/Precedents**: [Similar situations and their outcomes]
- **Stakeholder Perspectives**: [How different parties see this]
- **Assumptions**: [What we're taking for granted]
- **Biases to Watch**: [Cognitive traps to avoid]
```

## Phase 3: DECIDE

Choose the best path from viable options.

### Actions
- Generate multiple options (minimum 3)
- Evaluate trade-offs: cost, risk, reversibility, timeline
- Consider second-order effects
- Define success criteria
- Plan verification method
- Prepare contingencies

### Output Format
```
## DECIDE
- **Options Considered**:
  1. [Option A] — Pros / Cons / Risk level
  2. [Option B] — Pros / Cons / Risk level
  3. [Option C] — Pros / Cons / Risk level
- **Selected Approach**: [Choice and rationale]
- **Success Criteria**: [How we'll know it worked]
- **Implementation Steps**: [Ordered actions]
- **Contingency Plan**: [If primary approach fails]
```

## Phase 4: EXECUTE

Act on the decision with built-in verification.

### Actions
- Implement in incremental steps when possible
- Verify progress at each stage
- Document what was done and results
- Watch for unexpected consequences
- Confirm original goal is achieved

### Output Format
```
## EXECUTE
- **Action Taken**: [What was done]
- **Immediate Results**: [What happened]
- **Verification**: [Evidence of success/failure]
- **Unexpected Effects**: [Surprises, side effects]
```

## Feedback Loop

After execution, return to OBSERVE:

```
## FEEDBACK
- **Goal Achieved?**: [Yes/No with evidence]
- **New Information**: [What we learned]
- **Adjustments Needed**: [Course corrections]
- **Next Iteration**: [If needed, new OBSERVE phase]
```

## Quick Reference

| Phase   | Core Question                      | Risk if Skipped              |
|---------|------------------------------------|------------------------------|
| OBSERVE | What is actually happening?        | Solving the wrong problem    |
| ORIENT  | Why is it happening?               | Treating symptoms, not cause |
| DECIDE  | What's the best approach?          | Suboptimal or risky choice   |
| EXECUTE | Did it work?                       | Unverified assumptions       |

## When to Use Full vs. Abbreviated Loop

**Full Loop** (all phases documented):
- High-stakes decisions
- Unfamiliar territory
- Multiple stakeholders
- Irreversible actions
- Complex, ambiguous situations

**Abbreviated Loop** (quick mental pass):
- Routine decisions
- Low-stakes choices
- Familiar patterns
- Easily reversible actions

## Domain Applications

| Domain | OBSERVE | ORIENT | DECIDE | EXECUTE |
|--------|---------|--------|--------|---------|
| **Business** | Market data, metrics | Competitive analysis | Strategy selection | Launch, measure |
| **Creative** | Brief, references | Theme, audience | Concept selection | Create, iterate |
| **Research** | Literature, data | Hypotheses, frameworks | Methodology | Experiment, analyze |
| **Personal** | Situation facts | Values, priorities | Option evaluation | Act, reflect |
| **Technical** | Symptoms, logs | Root cause analysis | Solution design | Implement, test |

## Anti-Patterns to Avoid

1. **Premature Execution**: Acting before understanding
2. **Analysis Paralysis**: Endless orientation without deciding
3. **Single Option Fixation**: Not generating alternatives
4. **Skipping Verification**: Assuming execution succeeded
5. **Ignoring Feedback**: Not learning from results
6. **Confirmation Bias**: Only seeing evidence that supports existing beliefs

## Mental Models for ORIENT Phase

Useful frameworks to apply during orientation:
- **First Principles**: Break down to fundamental truths
- **Inversion**: What would make this fail?
- **Second-Order Thinking**: Then what happens?
- **Opportunity Cost**: What am I giving up?
- **Reversibility**: Can this be undone?
- **Stakeholder Mapping**: Who cares and why?

## Example Applications

See `references/examples.md` for detailed walkthroughs across domains:
- Business: Product launch decision
- Creative: Writing project approach
- Research: Investigation methodology
- Personal: Career decision
- Crisis: Rapid response situation
