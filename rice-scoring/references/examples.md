# RICE Scoring Examples

## Example 1: Product Feature Prioritization

**Context**: SaaS product, prioritizing Q1 features. Reach = users per quarter.

| Feature | Reach | Impact | Confidence | Effort | RICE Score |
|---------|-------|--------|------------|--------|------------|
| Dark mode | 5,000 | 0.5 | 100% | 2 weeks | 1,250 |
| API v2 | 500 | 3 | 80% | 8 weeks | 150 |
| In-app notifications | 10,000 | 1 | 80% | 4 weeks | 2,000 |
| Advanced search | 2,000 | 2 | 50% | 6 weeks | 333 |
| Mobile app | 8,000 | 2 | 50% | 16 weeks | 500 |

**Ranked Results**
1. **In-app notifications** — RICE: 2,000
2. **Dark mode** — RICE: 1,250
3. **Mobile app** — RICE: 500
4. **Advanced search** — RICE: 333
5. **API v2** — RICE: 150

### Detailed Breakdown

**In-app notifications**
- Reach: 10,000 — All active users would see notifications
- Impact: 1 (medium) — Improves engagement but not core value
- Confidence: 80% — Similar feature worked at previous company
- Effort: 4 weeks — 2 eng weeks + 1 design + 1 testing
- RICE: (10000 × 1 × 0.8) / 4 = 2,000

**Dark mode**
- Reach: 5,000 — Top user request; many would adopt
- Impact: 0.5 (low) — Nice to have; won't change behavior
- Confidence: 100% — Simple implementation, clear scope
- Effort: 2 weeks — Straightforward CSS work
- RICE: (5000 × 0.5 × 1.0) / 2 = 1,250

**API v2**
- Reach: 500 — Only API users (small segment)
- Impact: 3 (massive) — Unlocks key use cases for power users
- Confidence: 80% — Clear requirements from users
- Effort: 8 weeks — New endpoints, docs, migration
- RICE: (500 × 3 × 0.8) / 8 = 150

**Sensitivity Analysis**

| Feature | Base | Reach 2x | Impact -1 | Effort 2x |
|---------|------|----------|-----------|-----------|
| Notifications | 2,000 | 4,000 | 0 | 1,000 |
| Dark mode | 1,250 | 2,500 | N/A (already 0.5) | 625 |
| API v2 | 150 | 300 | 67 | 75 |

**Recommendation**
Prioritize In-app notifications, then Dark mode. Mobile app has high potential but low confidence—run a prototype to validate before full build.

---

## Example 2: Growth Initiatives

**Context**: E-commerce, prioritizing growth experiments. Reach = monthly visitors.

| Initiative | Reach | Impact | Confidence | Effort | RICE Score |
|------------|-------|--------|------------|--------|------------|
| Checkout optimization | 50,000 | 2 | 80% | 3 weeks | 26,667 |
| Referral program | 10,000 | 1 | 50% | 6 weeks | 833 |
| SEO content push | 100,000 | 0.5 | 50% | 8 weeks | 3,125 |
| Social proof badges | 50,000 | 0.5 | 80% | 1 week | 20,000 |
| Abandoned cart emails | 15,000 | 2 | 100% | 2 weeks | 15,000 |

**Ranked Results**
1. **Checkout optimization** — RICE: 26,667
2. **Social proof badges** — RICE: 20,000
3. **Abandoned cart emails** — RICE: 15,000
4. **SEO content push** — RICE: 3,125
5. **Referral program** — RICE: 833

### Breakdown of Top 3

**Checkout optimization**
- Reach: 50,000 — All who reach checkout monthly
- Impact: 2 (high) — Conversion rate is key metric
- Confidence: 80% — Have heatmap data showing friction
- Effort: 3 weeks — Design, build, A/B test
- RICE: (50000 × 2 × 0.8) / 3 = 26,667

**Social proof badges**
- Reach: 50,000 — All product page visitors
- Impact: 0.5 (low) — Small conversion bump expected
- Confidence: 80% — Well-documented best practice
- Effort: 1 week — Simple implementation
- RICE: (50000 × 0.5 × 0.8) / 1 = 20,000

**Abandoned cart emails**
- Reach: 15,000 — Monthly cart abandoners
- Impact: 2 (high) — Recover lost revenue
- Confidence: 100% — Industry benchmarks exist
- Effort: 2 weeks — Email setup, design, testing
- RICE: (15000 × 2 × 1.0) / 2 = 15,000

**What RICE Doesn't Capture**
- Referral program has compounding effects over time (undervalued by quarterly reach)
- SEO takes 6+ months to show results (reach is speculative)

---

## Example 3: Technical Debt vs Features

**Context**: Engineering team, quarterly planning. Reach = internal events or user-impacting changes.

| Initiative | Reach | Impact | Confidence | Effort | RICE Score |
|------------|-------|--------|------------|--------|------------|
| Database migration | 100,000 | 1 | 80% | 8 weeks | 10,000 |
| Onboarding redesign | 5,000 | 2 | 50% | 6 weeks | 833 |
| CI/CD improvements | 10,000 | 1 | 100% | 2 weeks | 5,000 |
| Dashboard feature | 20,000 | 1 | 80% | 4 weeks | 4,000 |
| Logging overhaul | 50,000 | 0.5 | 100% | 3 weeks | 8,333 |

**Ranked Results**
1. **Database migration** — RICE: 10,000
2. **Logging overhaul** — RICE: 8,333
3. **CI/CD improvements** — RICE: 5,000
4. **Dashboard feature** — RICE: 4,000
5. **Onboarding redesign** — RICE: 833

### Key Insight

Tech debt items (database, logging, CI/CD) score well because:
- High reach (affect every request or deploy)
- High confidence (known scope, internal)
- Moderate effort (engineering expertise available)

Onboarding redesign scores low despite being "sexy" because:
- Low confidence (50%)—haven't validated new design
- Moderate reach—only new users

**Recommendation**
Do database migration + CI/CD improvements. Run quick validation on onboarding before investing 6 weeks.

---

## Example 4: Personal Projects

**Context**: Side projects to work on. Reach = personal value events per month.

| Project | Reach | Impact | Confidence | Effort | RICE Score |
|---------|-------|--------|------------|--------|------------|
| Automate finances | 30 | 2 | 100% | 2 days | 30 |
| Learn new language | 30 | 1 | 50% | 90 days | 0.17 |
| Build personal site | 5 | 0.5 | 100% | 5 days | 0.5 |
| Write blog posts | 100 | 1 | 80% | 10 days | 8 |
| Organize photos | 10 | 0.5 | 100% | 3 days | 1.67 |

**Ranked Results**
1. **Automate finances** — RICE: 30
2. **Write blog posts** — RICE: 8
3. **Organize photos** — RICE: 1.67
4. **Build personal site** — RICE: 0.5
5. **Learn new language** — RICE: 0.17

### Why Language Learning Scores Low

Despite being valuable, it scores poorly because:
- Low confidence (will I stick with it?)
- Massive effort (90 days)
- Impact is long-term (not monthly)

RICE works best for discrete, completable projects—ongoing learning needs different evaluation.

---

## RICE Pitfalls

**Gaming the numbers**
> "I'll just say Reach is 100,000"

Require evidence or proxies for estimates. Compare to known baselines.

**Ignoring strategic fit**
A high-RICE feature might not align with company strategy. RICE is one input, not the only one.

**Low confidence = low score**
This is a feature, not a bug. If you're unsure, run a quick experiment to increase confidence before building.

**Comparing apples and oranges**
RICE works best within a category. Don't compare infrastructure projects to marketing campaigns.

**Over-precision**
"RICE of 1,247 vs 1,231" is false precision. Use RICE for rough ranking, not decimal decisions.
