# Pre-Mortem Examples

## Example 1: Product Launch

**The Plan**: Launch redesigned checkout flow next Tuesday. Success = 5% conversion lift, no increase in support tickets.

**Time Jump**: It's 4 weeks later. The checkout redesign was a disaster. Conversion dropped 15%, support tickets doubled, and we had to roll back after 3 days.

**What Went Wrong**

| Category | Failure Mode | How It Played Out |
|----------|--------------|-------------------|
| Technical | Payment integrations broke | Stripe webhook format changed; we tested against old format |
| Execution | No gradual rollout | Pushed to 100% of users at once; couldn't isolate issues |
| Assumptions | "Users will figure it out" | New flow confused returning users; muscle memory broken |
| External | Mobile Safari bug | iOS 17.2 had rendering issue; 30% of users affected |
| People | Key engineer on vacation | Only person who understood payment code was unreachable |
| Data | A/B test was underpowered | Saw "5% lift" but it was noise; real effect was negative |

**Risk Prioritization**

| Failure Mode | Likelihood | Impact | Priority |
|--------------|------------|--------|----------|
| No gradual rollout | High | High | 1 |
| Key person unavailable | High | High | 2 |
| Payment integration issues | Medium | High | 3 |
| A/B test underpowered | Medium | Medium | 4 |
| Mobile Safari bug | Low | Medium | 5 |

**Top 3 Risks & Mitigations**

**Risk 1: No gradual rollout**
- Early Warning: N/A (binary decision)
- Prevention: Implement feature flag; start at 5%, ramp over 1 week
- Mitigation: Pre-build rollback script; test it
- Owner: Release manager

**Risk 2: Key person unavailable**
- Early Warning: Check vacation calendar now
- Prevention: Pair programming session to transfer knowledge before launch
- Mitigation: Document payment flow; have backup contact for Stripe
- Owner: Engineering lead

**Risk 3: Payment integration issues**
- Early Warning: Monitor webhook error rates in first hour
- Prevention: Test against Stripe's latest webhook format; use their test mode
- Mitigation: Alert on payment failures >1%; auto-notify on-call
- Owner: Payments team

---

## Example 2: Hiring Decision

**The Plan**: Accept the VP of Engineering offer from FastGrow startup. Start in 3 weeks.

**Time Jump**: It's 8 months later. Leaving my stable job for FastGrow was a huge mistake. I'm job hunting again.

**What Went Wrong**

| Category | Failure Mode | How It Played Out |
|----------|--------------|-------------------|
| External | Funding fell through | Series B didn't close; layoffs at month 4 |
| People | Toxic CEO | Charming in interviews; micromanager in reality |
| Assumptions | "VP" was real authority | Actually reported to CEO's friend; couldn't make decisions |
| Culture | Not what was advertised | "Collaborative" meant endless meetings; no ownership |
| Personal | Wrong stage for me | Needed builder, but company needed a scaler; mismatch |
| Execution | Burned bridges | Left previous job abruptly; hard to go back |

**Risk Prioritization**

| Failure Mode | Likelihood | Impact | Priority |
|--------------|------------|--------|----------|
| CEO is difficult to work with | Medium | High | 1 |
| Funding doesn't close | Medium | High | 2 |
| Role isn't what was described | Medium | Medium | 3 |
| Wrong stage fit | Low | High | 4 |

**Top 3 Risks & Mitigations**

**Risk 1: CEO is difficult**
- Early Warning: References mention "strong opinions"
- Prevention: Backchannel reference; talk to departed execs; spend informal time with CEO
- Mitigation: Negotiate severance in offer letter
- Owner: Me (before signing)

**Risk 2: Funding doesn't close**
- Early Warning: Series B taking longer than expected
- Prevention: Ask for term sheet details; runway if B fails; investor references
- Mitigation: Don't vest cliff until month 4; keep network warm
- Owner: Me (before signing)

**Risk 3: Role isn't real**
- Early Warning: Vague answers about decision authority
- Prevention: Get specific scenarios: "If I want to fire someone, what's the process?"
- Mitigation: Written offer letter with explicit reporting structure
- Owner: Me (before signing)

**Pre-Mortem Insights**
I'm so focused on the opportunity that I haven't done real diligence. Need to talk to at least 3 people who left the company.

---

## Example 3: System Migration

**The Plan**: Migrate from PostgreSQL to CockroachDB over the holiday weekend. Success = zero downtime, no data loss.

**Time Jump**: It's Monday morning. The migration was a catastrophe. We lost 6 hours of production data and 40 customers are threatening legal action.

**What Went Wrong**

| Category | Failure Mode | How It Played Out |
|----------|--------------|-------------------|
| Technical | Schema incompatibility | Postgres-specific column type caused silent data truncation |
| Execution | Rollback didn't work | Tested rollback on staging, but prod had 10x data; took 4 hours |
| Timing | Traffic during "quiet" period | Black Friday promo emails went out; traffic spiked |
| People | Everyone was traveling | Holiday weekend meant no one could come to office |
| Data | Backup was stale | Last verified backup was 2 weeks old |
| Assumptions | "We've tested everything" | Tested happy path; edge cases weren't in staging data |

**Risk Prioritization**

| Failure Mode | Likelihood | Impact | Priority |
|--------------|------------|--------|----------|
| Rollback takes too long | High | Critical | 1 |
| Holiday staffing gaps | High | High | 2 |
| Schema compatibility issues | Medium | Critical | 3 |
| Stale backups | Medium | Critical | 4 |

**Top 3 Risks & Mitigations**

**Risk 1: Rollback takes too long at prod scale**
- Early Warning: Rollback time in staging × data ratio
- Prevention: Test rollback on prod-size replica; time it
- Mitigation: Have "abandon and restore from backup" as nuclear option
- Owner: DBA

**Risk 2: Holiday staffing**
- Early Warning: Check vacation calendar
- Prevention: Move to non-holiday weekend; require 3 people physically available
- Mitigation: Create runbook that doesn't require experts
- Owner: Ops lead

**Risk 3: Schema compatibility**
- Early Warning: Any warnings during migration dry-run
- Prevention: Run production data through migration on replica; validate checksums
- Mitigation: Automated data validation before cutting over
- Owner: Data team

**Decision**: Move migration to a regular weekend with full staffing.

---

## Example 4: Personal Goal

**The Plan**: Write and publish a book in 12 months while working full-time.

**Time Jump**: It's 18 months later. The book never happened. Half-finished draft sits in my Dropbox.

**What Went Wrong**

| Category | Failure Mode | How It Played Out |
|----------|--------------|-------------------|
| Execution | No consistent schedule | Wrote in bursts; long gaps killed momentum |
| Priorities | Work always won | "I'll catch up this weekend" but never did |
| Motivation | Middle slog | Chapter 5 wasn't fun; stopped there |
| External | Life happened | Kid got sick, house repairs, promotion increased hours |
| Assumptions | "I write fast" | 2K words/day was optimistic; 500 was realistic |
| Feedback | Isolation | No one saw drafts; lost perspective on whether it was good |

**Top 3 Risks & Mitigations**

**Risk 1: No consistent schedule**
- Prevention: 6am daily slot blocked on calendar; phone in other room
- Mitigation: Minimum viable session = 15 minutes; something is better than nothing
- Owner: Me

**Risk 2: Middle slog kills momentum**
- Prevention: Skip ahead to exciting chapter if stuck; outline ensures nothing is "lost"
- Mitigation: Accountability partner with weekly check-ins
- Owner: Me + accountability partner

**Risk 3: Life disruption**
- Prevention: Build 30% buffer into timeline; "done by month 9" to ship by month 12
- Mitigation: Define minimum viable book (shorter is okay)
- Owner: Me

**Pre-Mortem Insights**
I've never finished anything this long. Need to find someone who has and learn their system.
