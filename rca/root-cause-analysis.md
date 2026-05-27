# Root Cause Analysis: High Latency Incident

## Executive Summary

**Incident:** API latency increased from 300ms (P95) to 5,000ms (P95)
**Impact:** 5,000 users experienced slow page loads, 5% error rate
**Duration:** 60 minutes (14:00-15:00 UTC, Jan 20, 2024)
**Root Cause:** Database connection pool exhaustion
**Status:** Resolved

## Timeline

| Time (UTC) | Event |
|------------|-------|
| 14:00 | CloudWatch alarm triggered: High latency detected |
| 14:05 | On-call engineer paged |
| 14:10 | Investigation started using RED method |
| 14:15 | Confirmed elevated error rate and latency |
| 14:20 | USE method applied to resources |
| 14:25 | Identified DB connection pool at 100% utilization |
| 14:30 | ROOT CAUSE: Connection pool exhausted (max 20) |
| 14:35 | Immediate fix: Increased pool size to 50 |
| 14:40 | Service began recovering |
| 14:50 | Latency returned to normal |
| 15:00 | Incident closed |

## Root Cause

**Problem:** Database connection pool exhausted

**Why it happened:**
1. Marketing campaign launched without engineering notification
2. Traffic increased 3x (500 → 1,500 requests/min)
3. Connection pool sized for normal load (20 connections)
4. No auto-scaling configured for connection pool
5. Requests queued waiting for connections
6. Timeouts and errors increased

**Evidence:**
- CloudWatch metric: DBConnectionPoolUsage at 100%
- Application logs: connection timeout errors
- Traffic spike correlates with latency spike
- CPU and memory remained normal (not a resource issue)

## Impact

**Users Affected:** 5,000 users
**Duration:** 60 minutes
**Revenue Impact:** Estimated $2,500
**Error Rate:** 5% (250 failed requests)
**Severity:** P1 - Service degraded but not completely down

## Resolution

### Immediate Fix (14:35)
Increased database connection pool size from 20 to 50

### Verification
- Latency P95 dropped from 5,000ms to 400ms within 5 minutes
- Error rate decreased from 5% to 0.2%
- Connection pool utilization: 60% (healthy headroom)

## Lessons Learned

### What Went Well
- Alerts triggered immediately (within 1 minute)
- On-call engineer responded quickly (5 minutes)
- RED/USE methodology led to root cause fast
- Clear monitoring data available

### What Went Wrong
- No capacity planning for marketing campaigns
- Connection pool not monitored
- No auto-scaling configured
- No communication between marketing and engineering

## Action Items

### Immediate (Week 1)
- Increase connection pool to 50 (DONE)
- Add CloudWatch alarm for connection pool > 80%
- Document connection pool sizing

### Short-term (Month 1)
- Implement auto-scaling for connection pool
- Load test with 5x normal traffic
- Create runbook for connection pool issues

### Long-term (Quarter 1)
- Establish engineering review process for marketing campaigns
- Implement capacity planning framework

## Prevention
- Alert on connection pool > 80%
- Auto-scaling for connection pool
- Engineering sign-off on marketing campaigns
- Load testing before campaigns
- Quarterly capacity review meetings