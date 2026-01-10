# Red Team Examples

## Example 1: Product Launch Plan

**Target**: Mobile app launch in 3 weeks

### Attack Surface

| Vector | Description | Severity |
|--------|-------------|----------|
| Server capacity | Launch spike could overwhelm infrastructure | Critical |
| App store approval | Rejection delays everything | High |
| Payment integration | Third-party dependency | High |
| Marketing timing | Press embargo might leak | Medium |
| Support readiness | New users overwhelm support | Medium |

### Adversary Scenarios

**Scenario 1: DDoS on launch day**
- Attacker motivation: Competitor, troll, extortion
- Attack method: Distributed traffic flood
- Likelihood: Low
- Impact if successful: Total launch failure
- Mitigation: DDoS protection, CDN, capacity headroom

**Scenario 2: App store rejection**
- "Attacker": Apple/Google review
- Attack method: Policy violation we didn't catch
- Likelihood: Medium
- Impact: 2+ week delay, missed marketing window
- Mitigation: Pre-submission review, backup launch date

**Scenario 3: Negative viral moment**
- Attacker: Unhappy early user
- Attack method: Video of bug goes viral
- Likelihood: Medium
- Impact: Brand damage, downloads stop
- Mitigation: QA on demo scenarios, prepared response

### Critical Findings

1. **No load testing at scale** — We've tested with 100 users, expecting 10,000 on launch. Critical gap.
2. **Single payment provider** — If Stripe has issues, all purchases fail. No fallback.
3. **No rollback plan** — If we find a critical bug post-launch, how do we revert?

### Recommendations

- Immediate: Load test at 10x expected traffic
- Before launch: Add payment fallback (or at least error handling)
- For launch: Prepare rollback procedure and test it

---

## Example 2: Devil's Advocate on Strategy

**Position**: "We should focus on enterprise customers rather than SMB"

### Steel Man
Enterprise customers have larger budgets, longer contracts, and lower churn. One enterprise deal can equal 100 SMB deals. The sales motion is more predictable, and enterprise references open more enterprise doors. Our product has complexity that enterprises appreciate but SMBs find overwhelming.

### Counterarguments

**Counterargument 1: Enterprise sales cycles kill startups**
- Enterprise deals take 6-18 months
- You need significant cash runway to survive
- Sales team costs more before revenue arrives
- Forecast accuracy is poor (deals slip)
- One lost deal devastates the quarter

**Counterargument 2: Product development gets hijacked**
- Enterprise customers demand custom features
- Product becomes Frankenstein of one-offs
- Engineering time goes to integration, not innovation
- You become a services company, not a product company

**Counterargument 3: SMBs are the path to enterprise**
- Successful products start with individuals/teams who later champion enterprise deals
- Bottom-up adoption (Slack, Notion) beats top-down sales
- SMBs provide faster learning cycles
- You can always go upmarket later; going downmarket is harder

### Assumption Challenges

| Assumption | Challenge |
|------------|-----------|
| Enterprise revenue is more stable | Losing one enterprise account hurts more than 10 SMB churn |
| We can close enterprise deals | We have no enterprise sales experience or references |
| Enterprise wants our complexity | Maybe they want simplicity + integration |

### Synthesis

Position is weakened. Enterprise focus makes sense eventually, but:
- Current team isn't equipped for enterprise sales
- Runway might not survive enterprise sales cycles
- SMB success could be the path to enterprise

Recommended refinement: Start with SMB/mid-market, build reference customers, then add enterprise sales capacity when cash flow supports it.

---

## Example 3: Security Architecture

**Target**: New authentication system

### Attack Surface

| Vector | Severity |
|--------|----------|
| Session token theft | Critical |
| Password database breach | Critical |
| Brute force login | High |
| Social engineering of support | High |
| Man-in-the-middle | Medium |

### Adversary Scenarios

**Scenario 1: Credential stuffing attack**
- Attacker uses leaked credentials from other breaches
- Attack: Automated login attempts with known email/password pairs
- Likelihood: High (very common)
- Mitigation: Rate limiting, breach database check, MFA

**Scenario 2: Insider threat**
- Disgruntled employee with database access
- Attack: Exports user credentials
- Likelihood: Low but catastrophic
- Mitigation: Encryption at rest, audit logging, minimal access

**Scenario 3: Session hijacking**
- Attacker on same network (coffee shop, corporate)
- Attack: Intercepts session token, impersonates user
- Likelihood: Medium
- Mitigation: Secure cookies, short sessions, device fingerprinting

### Critical Findings

1. **No MFA option** — Single factor auth in 2024 is inadequate
2. **Session tokens don't expire** — Stolen token works forever
3. **No breach notification plan** — If we're breached, then what?
4. **Password reset via email only** — Email account = full access

### Hardening Recommendations

**Must fix before launch**:
- Implement session expiration (1 hour inactive, 7 days max)
- Add optional MFA
- Rate limit login attempts

**Fix soon after launch**:
- Check passwords against breach databases
- Add device trust/fingerprinting
- Create incident response plan

---

## Example 4: Devil's Advocate on Belief

**Position**: "Remote work is better for productivity"

### Steel Man
Remote work eliminates commute time (average 1 hour/day), reduces interruptions, allows deep work, enables hiring from anywhere, cuts office costs, improves work-life balance which improves retention, and has been proven at scale during the pandemic.

### Counterarguments

**Counterargument 1: Collaboration suffers**
- Spontaneous conversations don't happen on Zoom
- Misunderstandings increase without nonverbal cues
- Creative breakthroughs often happen in person
- Onboarding new employees is much harder

**Counterargument 2: Some people are less productive**
- Home environment has distractions
- Loneliness and isolation hurt motivation
- Manager oversight keeps some people on task
- Career development and mentorship suffer

**Counterargument 3: Company culture erodes**
- Culture is transmitted through presence
- New hires don't absorb "how we do things"
- Trust is harder to build remotely
- Coordination costs increase with scale

**Counterargument 4: The data is mixed**
- Pandemic productivity was driven by fear/crisis, not normal
- Some studies show productivity drops, especially for complex work
- People worked more hours, not more productively
- Self-reported productivity isn't reliable

### Questions Not Answered

1. Productive for whom? (Individual vs. team vs. company)
2. Productive at what? (Solo work vs. collaboration)
3. Over what time horizon? (Short-term might differ from long-term)
4. Compared to what alternative? (Bad office vs. good remote?)

### Synthesis

Position is too absolute. Remote work is better for some people, some work, some companies. The nuance matters:
- Deep solo work: Remote often better
- Collaborative/creative work: In-person often better
- Senior employees: Remote works
- Junior employees: In-person mentorship matters

Refined position: "Hybrid work, with in-person time for collaboration and remote time for deep work, optimizes for most knowledge work."
