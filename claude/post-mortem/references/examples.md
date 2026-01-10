# Post-Mortem Examples

## Example 1: Production Outage

### Executive Summary

**Incident**: Complete site outage due to database connection exhaustion
**Date/Time**: March 15, 2024, 14:23 - 15:47 UTC
**Duration**: 1 hour 24 minutes
**Severity**: Critical
**Author**: Jane Smith
**Status**: Final

**Summary**
A deployment introduced a connection leak that gradually exhausted the database connection pool. All web requests began failing at 14:23. The issue was mitigated by restarting application servers at 15:15 and resolved with a code fix at 15:47.

---

### Timeline

All times in UTC.

| Time | Event | Actor |
|------|-------|-------|
| 13:00 | Deploy of feature X to production | Deploy pipeline |
| 14:20 | Connection pool warnings in logs | Monitoring |
| 14:23 | First 503 errors | Load balancer |
| 14:25 | PagerDuty alert fires | Alerting system |
| 14:28 | On-call engineer acknowledges | Alice (on-call) |
| 14:35 | Identified DB connection issue | Alice |
| 14:45 | Escalated to database team | Alice |
| 15:05 | Identified recent deploy as cause | Bob (DB team) |
| 15:15 | Rolling restart of app servers | Alice |
| 15:18 | Service restored | Verified by monitoring |
| 15:47 | Hotfix deployed with connection fix | Deploy pipeline |

---

### Impact

**Customer Impact**
- Users affected: ~50,000 (all users during window)
- Duration: 84 minutes of complete outage
- Symptoms: 503 errors on all pages

**Business Impact**
- Revenue: ~$45,000 estimated lost transactions
- SLA breach: Yes, 99.9% monthly SLA now at risk
- Reputation: 200+ tweets, Hacker News thread

**Technical Impact**
- Systems: All web application servers
- Data: No data loss

---

### Root Cause

**Root Cause**
New code path acquired database connections but didn't release them in the error handling path. Under normal load, connections leaked slowly. Once pool exhausted, all requests failed.

**Trigger**
Deployment of feature X at 13:00 introduced the leaking code path.

**Contributing Factors**
| Factor | Contribution |
|--------|--------------|
| No connection pool monitoring | Didn't alert until complete failure |
| Error path not tested | Unit tests only covered happy path |
| No staged rollout | 100% traffic immediately |
| Friday 1pm deploy | Reduced staffing for response |

---

### What Went Well

| What | Why |
|------|-----|
| Fast escalation | On-call knew to page DB team quickly |
| Rolling restart worked | Runbook was up to date |
| Communication | Status page updated within 10 min |

---

### What Went Poorly

| What | Impact | Why |
|------|--------|-----|
| 55 min to identify cause | Extended outage | No connection pool metrics |
| Deploy on Friday afternoon | Fewer responders available | No deploy freeze policy |
| Error path not tested | Bug shipped | Test coverage gap |

---

### Action Items

**Immediate**
| Action | Owner | Due | Status |
|--------|-------|-----|--------|
| Add connection pool dashboard | SRE | Mar 18 | [x] |
| Alert on pool > 80% | SRE | Mar 18 | [x] |

**Short-term**
| Action | Owner | Due | Status |
|--------|-------|-----|--------|
| Require staged rollout for deploys | Platform | Apr 1 | [ ] |
| Add error path integration tests | QA | Mar 30 | [ ] |

**Long-term**
| Action | Owner | Due | Status |
|--------|-------|-----|--------|
| Implement deploy freeze policy | Eng Mgmt | Q2 | [ ] |
| Connection pool auto-recovery | Platform | Q2 | [ ] |

---

### Lessons Learned

1. Connection pool exhaustion is invisible until catastrophic—need proactive monitoring
2. Error handling paths need the same test coverage as happy paths
3. Friday deploys are higher risk due to reduced incident response capacity

---

## Example 2: Security Incident

### Executive Summary

**Incident**: Exposed API keys in public GitHub repository
**Date/Time**: April 2, 2024, discovered 09:15 UTC
**Duration**: Exposure period ~6 months; remediation 4 hours
**Severity**: High
**Author**: Security Team
**Status**: Final

**Summary**
AWS access keys were committed to a public repository 6 months ago. Discovered by automated secret scanning. Keys were immediately rotated. Audit found no unauthorized access during exposure window.

---

### Timeline

| Time | Event | Actor |
|------|-------|-------|
| Oct 2023 | Keys committed to repo | Developer (historical) |
| Apr 2, 09:15 | Secret scanning alert | GitHub |
| Apr 2, 09:20 | Security team notified | Automated |
| Apr 2, 09:35 | Confirmed keys are valid | Security |
| Apr 2, 09:40 | Keys rotated in AWS | Security |
| Apr 2, 10:00 | Affected services updated | DevOps |
| Apr 2, 11:00 | CloudTrail audit started | Security |
| Apr 2, 13:15 | Audit complete, no unauthorized access | Security |
| Apr 2, 14:00 | Repo history cleaned | DevOps |

---

### Impact

**Customer Impact**
- Users affected: None confirmed
- Data exposure: None confirmed

**Business Impact**
- Revenue: None
- Compliance: Reportable under SOC2
- Reputation: Internal only

**Technical Impact**
- Credentials rotated across 3 services
- 2 hours of deployment freeze during rotation

---

### Root Cause

**Root Cause**
Developer hardcoded AWS keys in configuration file for local testing. File was not in .gitignore. Committed and pushed to public repo.

**Contributing Factors**
| Factor | Contribution |
|--------|--------------|
| No secret scanning | 6 months undetected |
| .gitignore incomplete | Config file not excluded |
| Hardcoded secrets | Should use env vars |
| No pre-commit hook | Could have caught at commit time |

---

### Action Items

**Immediate**
| Action | Owner | Due | Status |
|--------|-------|-----|--------|
| Rotate all exposed keys | Security | Apr 2 | [x] |
| Enable GitHub secret scanning | DevOps | Apr 2 | [x] |

**Short-term**
| Action | Owner | Due | Status |
|--------|-------|-----|--------|
| Pre-commit hook for secrets | DevOps | Apr 15 | [x] |
| Audit all repos for secrets | Security | Apr 30 | [ ] |

**Long-term**
| Action | Owner | Due | Status |
|--------|-------|-----|--------|
| Migrate to secrets manager | Platform | Q2 | [ ] |
| Mandatory security training | HR | Q2 | [ ] |

---

### Lessons Learned

1. Secret scanning should have been enabled from day one
2. Pre-commit hooks are low-cost, high-value prevention
3. "It's just for testing" secrets are still production secrets

---

## Post-Mortem Anti-Patterns

**The Blame Game**
> "This happened because Bob didn't follow the process"

Instead: "The process didn't prevent or catch this error"

**The Shallow Analysis**
> "Root cause: human error"

Instead: "Why was human error possible? What systemic changes prevent it?"

**The Action-less Post-Mortem**
> "We've learned our lesson"

Instead: Specific, assigned, time-bound action items

**The Forgotten Follow-up**
> Action items created but never reviewed

Instead: Schedule follow-up review, track completion

**The Secret Post-Mortem**
> "Too embarrassing to share"

Instead: Organizational learning requires transparency
