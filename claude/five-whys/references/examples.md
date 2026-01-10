# Five Whys Examples

## Example 1: Software Bug

**Problem**: Users are seeing 500 errors on the checkout page

| Level | Question | Answer |
|-------|----------|--------|
| 1 | Why are users seeing 500 errors? | The payment service is timing out |
| 2 | Why is the payment service timing out? | Database queries are taking >30 seconds |
| 3 | Why are database queries slow? | The orders table has 50M rows and no index on customer_id |
| 4 | Why is there no index? | The table was created before we had this query pattern |
| 5 | Why wasn't an index added when the query was added? | No database review process for new queries |

**Root Cause**: Missing process for database review when adding new query patterns.

**Corrective Actions**:
- Immediate: Add index on customer_id
- Systemic: Add database review checklist to PR template

---

## Example 2: Customer Churn

**Problem**: Enterprise customer canceled after 6 months

| Level | Question | Answer |
|-------|----------|--------|
| 1 | Why did the customer cancel? | They said the product wasn't delivering value |
| 2 | Why wasn't it delivering value? | They only had 12% feature adoption |
| 3 | Why was adoption so low? | Users weren't trained on key workflows |
| 4 | Why weren't users trained? | Onboarding ended after technical setup |
| 5 | Why does onboarding end at setup? | Success team is understaffed; prioritizes new sales |

**Root Cause**: Success team capacity forces them to end onboarding prematurely, before adoption is established.

**Corrective Actions**:
- Immediate: Reach out to at-risk accounts with training
- Systemic: Hire success capacity; redefine onboarding to include adoption milestone

---

## Example 3: Missed Deadline

**Problem**: Feature shipped 3 weeks late

| Level | Question | Answer |
|-------|----------|--------|
| 1 | Why did the feature ship late? | Integration with auth system took 2 extra weeks |
| 2 | Why did auth integration take longer? | The auth API didn't support our use case |
| 3 | Why didn't we know about the API limitation? | We didn't involve the auth team until implementation |
| 4 | Why wasn't auth team involved earlier? | No design review process includes dependent teams |
| 5 | Why no cross-team design review? | Design phase is seen as "just the UI team's job" |

**Root Cause**: Design process doesn't include technical stakeholders from dependent systems.

**Corrective Actions**:
- Immediate: N/A (already shipped)
- Systemic: Add "dependency mapping" step to design phase; require sign-off from affected teams

---

## Example 4: Production Outage (Branching)

**Problem**: Website was down for 45 minutes

| Level | Question | Answer |
|-------|----------|--------|
| 1 | Why was the site down? | All web servers became unresponsive |
| 2 | Why were servers unresponsive? | Memory exhaustion from memory leak |
| 3 | Why was there a memory leak? | New caching code didn't release connections |
| 4 | Why wasn't the leak caught? | **Branch A**: No memory profiling in CI |
|   |                            | **Branch B**: Staging doesn't run long enough |
| 5A | Why no memory profiling? | Not prioritized; "we've never had leaks" |
| 5B | Why short staging runs? | Staging is reset daily for fresh data |

**Root Causes** (two):
1. No automated memory profiling in CI pipeline
2. Staging environment resets too frequently to catch slow leaks

**Corrective Actions**:
- Immediate: Deploy fix, add memory monitoring alerts
- Systemic A: Add memory profiling to CI for affected services
- Systemic B: Create long-running staging instance for soak testing

---

## Example 5: Personal Productivity

**Problem**: I keep missing my exercise goals

| Level | Question | Answer |
|-------|----------|--------|
| 1 | Why do I miss exercise goals? | I don't go to the gym in the evening |
| 2 | Why don't I go in the evening? | I'm too tired after work |
| 3 | Why am I so tired after work? | I work through lunch without breaks |
| 4 | Why do I skip lunch breaks? | I feel behind on my task list |
| 5 | Why do I feel behind? | I take on too many commitments |

**Root Cause**: Over-commitment creates a cascade that eliminates recovery time.

**Corrective Actions**:
- Immediate: Block lunch + gym on calendar as non-negotiable
- Systemic: Practice saying no; audit current commitments

---

## Anti-patterns to Avoid

**Stopping too early**:
- Bad: "Why did the deploy fail?" → "Jenkins was down" (stop)
- Better: Keep asking why Jenkins was down, why it wasn't monitored, etc.

**Blame-focused answers**:
- Bad: "Why was the config wrong?" → "Bob made a mistake"
- Better: "Why was it possible to deploy a wrong config?" → No validation step

**Circular logic**:
- Bad: "Why are sales down?" → "Not enough leads" → "Why?" → "Sales are down"
- Better: Break the loop by examining the system

**Accepting vague answers**:
- Bad: "Communication breakdown"
- Better: "Which specific communication failed? Between whom? When?"
