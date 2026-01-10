# OODE Loop Examples

Detailed walkthroughs demonstrating the framework across different domains.

---

## Example 1: Business — Product Launch Decision

**Situation**: "Should we launch our new feature now or delay for more polish?"

### OBSERVE
- **Current State**: Feature 85% complete; core functionality works, some edge cases unhandled
- **Symptoms/Signals**: Competitor announced similar feature launching next month; sales team requesting timeline
- **Scope**: B2B SaaS product, 2,000 active customers, enterprise segment
- **Constraints**: 3 engineers available; Q4 revenue targets; existing customer commitments
- **Unknowns**: Competitor's actual launch date; customer tolerance for bugs; holiday impact on adoption

### ORIENT
- **Root Cause Analysis**: Tension between first-mover advantage and quality reputation
- **Mental Models Applied**: 
  - First-mover advantage (diminishes in enterprise B2B)
  - Reversibility (can we patch quickly post-launch?)
  - 80/20 rule (which 20% of polish matters most?)
- **Patterns/Precedents**: Last rushed launch caused 3-month support burden; competitor's previous launch was delayed 2 months
- **Stakeholder Perspectives**:
  - Sales: Need it now for Q4 deals
  - Support: Worried about ticket volume
  - Engineering: Want 2 more weeks minimum
  - Customers: Value reliability over novelty
- **Assumptions**: Competitor will actually ship on time; our customers care about this feature
- **Biases to Watch**: Sunk cost (we've worked so hard); competitive anxiety

### DECIDE
- **Options Considered**:
  1. **Launch now** — Pro: Beat competitor; Con: Quality risk; Risk: High
  2. **Delay 4 weeks** — Pro: Polish; Con: May lose deals; Risk: Medium
  3. **Soft launch to subset** — Pro: Test with real users; Con: Complexity; Risk: Low
  
- **Selected Approach**: Option 3 — Soft launch to 10 friendly customers, gather feedback, full launch in 3 weeks
- **Success Criteria**: <5 critical bugs reported; >70% positive feedback; support load manageable
- **Implementation Steps**:
  1. Identify 10 beta customers (2 days)
  2. Deploy with feature flag (1 day)
  3. Monitor for 2 weeks
  4. Fix critical issues (1 week buffer)
  5. Full launch with case studies
- **Contingency Plan**: If critical issues emerge, extend beta; communicate transparently

### EXECUTE
- **Action Taken**: Launched to 10 customers with dedicated support channel
- **Immediate Results**: 8/10 customers activated; 3 bugs reported (1 critical)
- **Verification**: NPS from beta group: 45; support tickets: manageable
- **Unexpected Effects**: Two beta customers requested to be case studies

### FEEDBACK
- **Goal Achieved?**: Partially — feature works but needs the critical bug fixed
- **New Information**: Customers want integration we hadn't prioritized
- **Adjustments Needed**: Fix critical bug; add integration to roadmap
- **Next Iteration**: New OBSERVE phase for full launch readiness

---

## Example 2: Creative — Book Writing Approach

**Situation**: "I want to write a book about productivity but don't know where to start"

### OBSERVE
- **Current State**: Have general topic interest; no outline; scattered notes from years of reading
- **Symptoms/Signals**: Multiple people have asked me to write about this; feel compelled to share perspective
- **Scope**: Non-fiction book, targeting professionals, 50-60k words
- **Constraints**: Day job limits writing to evenings/weekends; no publisher yet; 12-month target
- **Unknowns**: Unique angle; target reader specifics; market saturation

### ORIENT
- **Root Cause Analysis**: Desire to synthesize personal system + help others + establish expertise
- **Mental Models Applied**:
  - Blue ocean strategy (what's my unique angle?)
  - Jobs to be done (what "job" will readers hire this book for?)
  - Minimum viable product (could I test the idea first?)
- **Patterns/Precedents**: Successful productivity books have strong frameworks (GTD, Atomic Habits); oversaturated market rewards differentiation
- **Stakeholder Perspectives**:
  - Readers: Want actionable, not theoretical
  - Publishers: Want platform/audience proof
  - Me: Want authentic expression, not trend-chasing
- **Assumptions**: I have something unique to say; market isn't too saturated; I can maintain writing habit
- **Biases to Watch**: Overconfidence in own expertise; underestimating competition

### DECIDE
- **Options Considered**:
  1. **Write full book, then pitch** — Pro: Complete vision; Con: Might miss market; Risk: High (time)
  2. **Build audience first via blog/newsletter** — Pro: Test ideas, build platform; Con: Delays book; Risk: Low
  3. **Write proposal, pitch first** — Pro: Validates market; Con: Need strong hook now; Risk: Medium
  
- **Selected Approach**: Option 2 — 6-month newsletter to test ideas and build audience, then write
- **Success Criteria**: 1,000 subscribers; identify 3 resonant themes; refine unique angle
- **Implementation Steps**:
  1. Define unique angle hypothesis (1 week)
  2. Launch newsletter with 12-week content plan (2 weeks)
  3. Write weekly, track engagement (3 months)
  4. Survey readers on book interest (month 4)
  5. Develop book proposal based on data (months 5-6)
- **Contingency Plan**: If newsletter doesn't gain traction, pivot angle or reconsider book

### EXECUTE
- **Action Taken**: Launched "Calm Productivity" newsletter focusing on sustainable systems
- **Immediate Results**: 200 subscribers in month 1; 3 posts went viral in niche communities
- **Verification**: Open rate 45%; replies indicate strong resonance with "anti-hustle" angle
- **Unexpected Effects**: Podcast invitation; collaboration opportunity with established author

### FEEDBACK
- **Goal Achieved?**: On track — early signals positive
- **New Information**: "Sustainable" angle resonates more than expected; readers want personal stories
- **Adjustments Needed**: Include more narrative; focus on burnout recovery angle
- **Next Iteration**: Continue building; reassess at 6-month mark

---

## Example 3: Research — Investigation Methodology

**Situation**: "Why did user engagement drop 30% last month?"

### OBSERVE
- **Current State**: DAU down 30% month-over-month; revenue stable; no major releases
- **Symptoms/Signals**: Drop began around Oct 15; gradual, not sudden; affects mobile more than web
- **Scope**: Consumer app, 500k MAU, freemium model
- **Constraints**: Limited analytics granularity; no A/B tests running; 1 analyst available
- **Unknowns**: Root cause; whether it's seasonal; if specific segments affected more

### ORIENT
- **Root Cause Analysis**: Three hypotheses:
  1. Seasonal (post-summer return to work)
  2. Technical (mobile app issues)
  3. Competitive (new entrant launched Oct 10)
- **Mental Models Applied**:
  - Cohort analysis (new vs. returning users?)
  - Funnel analysis (where is drop-off?)
  - External factors (what else changed in the world?)
- **Patterns/Precedents**: Similar dip last October but smaller (10%); competitor launches historically cause 5-10% temporary drops
- **Stakeholder Perspectives**:
  - Product: Want to know if their changes caused it
  - Marketing: Concerned about CAC efficiency
  - Execs: Need explanation for board
- **Assumptions**: Data is accurate; drop is real, not tracking error
- **Biases to Watch**: Confirmation bias toward preferred explanation; recency bias

### DECIDE
- **Options Considered**:
  1. **Deep-dive on mobile technical issues** — Pro: Actionable; Con: May be wrong tree; Risk: Medium
  2. **Comprehensive cohort/segment analysis first** — Pro: Systematic; Con: Time-consuming; Risk: Low
  3. **Quick user interviews** — Pro: Direct insight; Con: Small sample; Risk: Medium
  
- **Selected Approach**: Option 2 first, then Option 3 to validate
- **Success Criteria**: Identify specific segment or behavior driving 80%+ of drop
- **Implementation Steps**:
  1. Segment analysis by platform, tenure, geography (2 days)
  2. Funnel analysis for each major segment (1 day)
  3. Compare to same period last year (0.5 days)
  4. Interview 10 churned users (3 days)
  5. Synthesize and present findings (1 day)
- **Contingency Plan**: If data inconclusive, expand user interviews

### EXECUTE
- **Action Taken**: Completed segment analysis; identified 80% of drop from Android users in 3 countries
- **Immediate Results**: Android app crash rate spiked 5x on Oct 14 after OS update
- **Verification**: Crash logs confirm; affected users show 70% lower session frequency
- **Unexpected Effects**: Discovered second issue — push notification delivery failure

### FEEDBACK
- **Goal Achieved?**: Yes — root cause identified (technical, not competitive/seasonal)
- **New Information**: Android OS update broke background process; push provider had outage
- **Adjustments Needed**: Hotfix for Android; switch push providers
- **Next Iteration**: Monitor recovery after fixes; reassess in 2 weeks

---

## Example 4: Personal — Career Decision

**Situation**: "Should I take the job offer or stay at my current company?"

### OBSERVE
- **Current State**: Employed 3 years, promoted once, comfortable but plateaued
- **Symptoms/Signals**: Recruiter reached out; offer is 30% raise; new role is bigger scope
- **Scope**: Career trajectory, family considerations (spouse, young child), financial goals
- **Constraints**: Spouse's job not portable; new job requires some travel; current company has good parental benefits
- **Unknowns**: New company culture; real day-to-day; growth potential at current company

### ORIENT
- **Root Cause Analysis**: Feeling undervalued + seeking growth; external validation triggered reflection
- **Mental Models Applied**:
  - Regret minimization (which choice would I regret more at 80?)
  - Optionality (which opens more doors?)
  - Total compensation (salary + benefits + learning + relationships)
- **Patterns/Precedents**: Last job change was positive; people who stayed at current company 5+ years often got stuck
- **Stakeholder Perspectives**:
  - Spouse: Values stability but supports growth; concerned about travel
  - Manager: Would counter-offer; has hinted at promotion track
  - Self: Excited but anxious about unknown
- **Assumptions**: Offer is real and final; current company would counter; new company is stable
- **Biases to Watch**: Grass-is-greener; loss aversion; status quo bias

### DECIDE
- **Options Considered**:
  1. **Accept new offer** — Pro: Higher pay, growth; Con: Risk, travel; Risk: Medium
  2. **Stay and negotiate** — Pro: Known entity; Con: Might not change; Risk: Low
  3. **Use offer to negotiate, decide after** — Pro: More information; Con: Could burn bridges; Risk: Medium
  
- **Selected Approach**: Option 3 — Have transparent conversation with current manager, then decide
- **Success Criteria**: Clear growth path at current company OR confident the new role is right fit
- **Implementation Steps**:
  1. List non-negotiables (growth path, compensation floor, travel limits)
  2. Have honest conversation with current manager (don't bluff)
  3. Request conversation with future team at new company
  4. Discuss with spouse after gathering info
  5. Make decision with 48-hour reflection period
- **Contingency Plan**: If current company can't offer path, accept new role; if new role has red flags, stay

### EXECUTE
- **Action Taken**: Had career conversation; current company offered promotion in 6 months + 15% raise now
- **Immediate Results**: Also learned new company has high turnover in the specific role
- **Verification**: Spoke with 2 people who left new company; confirmed culture concerns
- **Unexpected Effects**: Current manager revealed new project that aligns with interests

### FEEDBACK
- **Goal Achieved?**: Yes — made informed decision (staying with clear growth path)
- **New Information**: Was undervaluing current situation; new company had hidden issues
- **Adjustments Needed**: Set 6-month checkpoint to verify promotion happens
- **Next Iteration**: Reassess if promotion doesn't materialize

---

## Example 5: Crisis — Rapid Response

**Situation**: "Our website is down and customers are complaining on social media"

### OBSERVE (Compressed — 5 minutes max)
- **Current State**: Site returning 503 errors; started 10 minutes ago
- **Symptoms/Signals**: Customer tweets; monitoring alerts; support queue spiking
- **Scope**: All users affected; API and web both down
- **Constraints**: On-call engineer alone; others asleep (2am); no recent deploys
- **Unknowns**: Root cause; scope of data impact; ETA to resolution

### ORIENT (Compressed — 5 minutes max)
- **Quick Analysis**: 
  - Not a deploy (nothing shipped)
  - Database connection errors in logs
  - Cloud provider status page shows issues in our region
- **Pattern**: Similar to last year's cloud outage
- **Key Insight**: This is likely external; focus on communication + failover

### DECIDE (Compressed — 2 minutes)
- **Options**:
  1. Wait for cloud provider to fix
  2. Failover to backup region
  3. Both: start failover while monitoring provider
  
- **Selected**: Option 3 — Begin failover process, update status page, monitor provider
- **Success Criteria**: Service restored within 30 minutes

### EXECUTE (Real-time)
- **Action 1**: Posted to status page "Investigating outage"
- **Action 2**: Initiated failover runbook
- **Action 3**: Escalated to secondary on-call
- **Verification**: Site came back in backup region after 15 minutes
- **Communication**: Updated status page; posted on social media

### FEEDBACK (Post-incident)
- **Goal Achieved?**: Yes — 25-minute total outage, acceptable given external cause
- **New Information**: Failover process had outdated step; need to update
- **Adjustments Needed**: Schedule post-mortem; update runbook; consider multi-region active-active
- **Next Iteration**: Post-mortem tomorrow; runbook update this week
