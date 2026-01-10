# Red Team Techniques

## Attack Categories

### 1. Assumption Attacks
Challenge the foundational beliefs behind a plan.

**Questions**:
- What would have to be true for this to work?
- Which of those things might NOT be true?
- What are we taking for granted?
- What if the opposite were true?

**Example**: Plan assumes customers want more features → What if they want simplicity?

---

### 2. Boundary Attacks
Push against the limits and edge cases.

**Questions**:
- What happens at 10x scale?
- What happens at 0.1x scale?
- What are the edge cases?
- What if the extreme scenario happens?

**Example**: System handles 100 users → What happens with 10,000? What about 1?

---

### 3. Resource Attacks
Challenge resource availability and dependencies.

**Questions**:
- What if key person leaves?
- What if funding is cut 50%?
- What if a critical vendor fails?
- What if the timeline is cut in half?

**Example**: Project depends on Sarah → What happens if Sarah gets sick?

---

### 4. Timing Attacks
Challenge sequencing and scheduling.

**Questions**:
- What if we're too late?
- What if a competitor moves first?
- What if the market window closes?
- What if dependencies are delayed?

**Example**: Launch timed for holiday → What if shipping delays hit?

---

### 5. External Attacks
Consider outside forces and adversaries.

**Questions**:
- How would a competitor respond?
- What regulatory changes could affect this?
- What economic shifts would break this?
- How would a malicious actor exploit this?

**Example**: New product launch → Competitor drops prices 30%

---

### 6. Incentive Attacks
Challenge whether incentives are aligned.

**Questions**:
- Who benefits if this fails?
- Are there perverse incentives?
- What behavior does this actually encourage?
- Who might sabotage this and why?

**Example**: Bonus tied to launch date → Incentivizes shipping broken product

---

### 7. Information Attacks
Challenge the quality of information and decisions.

**Questions**:
- What if our data is wrong?
- What are we not measuring?
- What information are we missing?
- How could our analysis be biased?

**Example**: Decision based on survey data → What if people lied or were a skewed sample?

---

### 8. Cascade Attacks
Find failure chains and domino effects.

**Questions**:
- If X fails, what else breaks?
- What are the single points of failure?
- What's the blast radius of each component?
- Where does one failure compound into many?

**Example**: Database failure → API fails → App fails → Revenue stops → Support overwhelmed

---

## Red Team Best Practices

### Independence
- Red team should be separate from planning team
- If same person, create psychological distance ("imagine you're the attacker")
- Red team shouldn't have stake in plan's success

### Documentation
- Record all attacks, even ones that seem unlikely
- Categorize by severity and likelihood
- Track which attacks have mitigations

### Adversarial Mindset
- Think like someone who wants this to fail
- Be creative—real attackers don't follow rules
- Consider both malicious and accidental failures
- Don't self-censor "impossible" attacks

### Constructive Output
- Every attack should suggest a mitigation
- Prioritize attacks by impact and likelihood
- Distinguish "must fix" from "nice to fix"
- Remember the goal is improvement, not destruction

---

## Devil's Advocate Techniques

### Steel Manning
Before attacking, state the position as strongly as possible. You can only effectively attack what you truly understand.

### Inversion
Ask: "What would guarantee this fails?" Then check if any of those conditions exist.

### Alternative Explanation
For any evidence supporting the position, find other ways to interpret it.

### Stakeholder Perspective
Argue from the viewpoint of someone who would disagree (customer, competitor, regulator).

### Pre-Mortem Framing
"It's a year from now and this failed. What went wrong?"

### Assumption Listing
Enumerate every assumption, then attack each one.

---

## Common Red Team Failures

| Failure | Problem | Fix |
|---------|---------|-----|
| Too gentle | Don't want to upset planners | Independence |
| Too narrow | Only test obvious attacks | Diverse team |
| Not creative | Attacks that follow rules | Adversarial mindset |
| No follow-through | Find issues, don't fix | Require mitigations |
| Isolated | Red team ignored | Leadership sponsorship |
