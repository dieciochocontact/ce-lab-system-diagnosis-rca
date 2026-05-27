# Correlation Analysis

## Pattern Observed
When traffic increased 3x, the database connection pool reached
100% utilization, causing latency to spike and errors to appear.

## Timeline
Traffic spike (500 → 1,500 req/min)
        ↓
Database connection pool exhausted (20/20 connections)
        ↓
Requests queuing for available connections
        ↓
Latency spike (300ms → 5,000ms)
        ↓
Error rate increase (0.1% → 5%)

## Metrics Correlation
| Metric | Normal | Incident | Change |
|--------|--------|----------|--------|
| Request Rate | 500/min | 1,500/min | 3x increase |
| Connection Pool | 40% | 100% | Exhausted |
| P95 Latency | 300ms | 5,000ms | 16x increase |
| Error Rate | 0.1% | 5.0% | 50x increase |

## Conclusion
The root cause was not CPU or memory but the database connection
pool. Traffic spike directly caused pool exhaustion which caused
latency and errors.