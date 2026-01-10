# OODE Examples

Condensed examples showing the framework in action.

---

## Business: Product Launch Timing

**Context**: Feature 85% complete, competitor launching similar feature next month.

### OBSERVE
- Core functionality works; edge cases unhandled
- Competitor announced similar launch
- 3 engineers available; Q4 revenue targets looming
- Unknown: competitor's actual date; customer bug tolerance

### ORIENT
- Root tension: First-mover advantage vs. quality reputation
- Pattern: Last rushed launch caused 3-month support burden
- Stakeholders: Sales wants it now; Support worried; Engineering wants 2 more weeks
- Bias watch: Competitive anxiety driving urgency

### DECIDE
| Option | Risk | Reversible? |
|--------|------|-------------|
| Launch now | High | No (reputation) |
| Delay 4 weeks | Medium | Yes |
| Soft launch to 10 customers | Low | Yes |

**Selected**: Soft launch → gather feedback → full launch in 3 weeks

### EXECUTE
1. Identify 10 beta customers (2 days)
2. Deploy with feature flag (1 day)
3. Monitor 2 weeks, fix critical issues
4. Full launch with case studies

**Result**: 8/10 activated, found 1 critical bug, two customers became case studies.

---

## Personal: Job Offer Decision

**Context**: 3 years at current company, plateaued. Offer is 30% raise, bigger scope.

### OBSERVE
- Current: comfortable but stagnant
- Offer: 30% raise, more scope, requires travel
- Constraints: Spouse's job not portable; young child
- Unknown: New company culture; real day-to-day

### ORIENT
- Root: Feeling undervalued + seeking growth
- Models: Regret minimization; total compensation (salary + learning + relationships)
- Pattern: Last job change was positive
- Bias watch: Grass-is-greener; status quo bias

### DECIDE
| Option | Risk |
|--------|------|
| Accept new offer | Medium |
| Stay and negotiate | Low |
| Use offer to negotiate, then decide | Medium |

**Selected**: Have transparent conversation with current manager, gather more info on new role, then decide.

### EXECUTE
1. List non-negotiables
2. Career conversation with current manager
3. Talk to future team at new company  
4. 48-hour reflection before final decision

**Result**: Current company offered promotion + 15% raise. Learned new company has high turnover. Stayed.

---

## Research: Engagement Drop Investigation

**Context**: DAU down 30% month-over-month; no recent deploys.

### OBSERVE
- Drop started Oct 15, gradual not sudden
- Mobile affected more than web
- No major releases
- Unknown: Root cause; whether seasonal

### ORIENT
- Hypotheses: (1) Seasonal, (2) Technical/mobile issues, (3) New competitor launched Oct 10
- Pattern: Similar dip last October but smaller
- Model: Cohort analysis (new vs returning users?)

### DECIDE
| Option | Speed | Confidence |
|--------|-------|------------|
| Deep-dive mobile issues | Medium | Medium |
| Comprehensive segment analysis | Slow | High |
| Quick user interviews | Fast | Low |

**Selected**: Segment analysis first, then interviews to validate.

### EXECUTE
1. Segment by platform, tenure, geography (2 days)
2. Funnel analysis per segment (1 day)
3. Compare to last year (0.5 days)
4. Interview 10 churned users (3 days)

**Result**: 80% of drop from Android users. Crash rate spiked 5x after Oct 14 OS update. Technical root cause identified.

---

## Crisis: Site Outage (Compressed Loop)

**Context**: Website returning 503 errors, customers complaining on social media.

### OBSERVE (5 min)
- All users affected, started 10 minutes ago
- Database connection errors in logs
- Cloud provider status shows issues in our region

### ORIENT (3 min)
- Not a deploy (nothing shipped)
- Likely external—cloud provider issue
- Similar to last year's outage

### DECIDE (2 min)
**Selected**: Begin failover while monitoring provider. Update status page immediately.

### EXECUTE (real-time)
1. Posted "Investigating" to status page
2. Initiated failover runbook
3. Escalated to secondary on-call
4. Site up in backup region after 15 min

**Result**: 25-minute total outage. Post-mortem identified outdated runbook step.

---

## Creative: Book Writing Approach

**Context**: Want to write productivity book, don't know where to start.

### OBSERVE
- Topic interest exists; no outline; scattered notes
- Multiple people have asked me to write about this
- Constraints: Day job, 12-month target, no publisher
- Unknown: Unique angle; market saturation

### ORIENT
- Goal: Synthesize personal system + help others + build expertise
- Models: Blue ocean (unique angle?); Jobs to be done (why hire this book?)
- Pattern: Successful books have strong frameworks; market rewards differentiation

### DECIDE
| Option | Risk | Timeline |
|--------|------|----------|
| Write full book, then pitch | High | 12 months |
| Build audience via newsletter first | Low | 6 months + book |
| Write proposal, pitch first | Medium | 2 months |

**Selected**: 6-month newsletter to test ideas and build audience, then write.

### EXECUTE
1. Define unique angle hypothesis (1 week)
2. Launch newsletter, 12-week content plan
3. Write weekly, track engagement
4. Survey readers on book interest (month 4)
5. Develop proposal based on data

**Result**: 200 subscribers month 1, "anti-hustle" angle resonated, podcast invitation received.
