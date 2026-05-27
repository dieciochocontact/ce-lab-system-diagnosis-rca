# System Diagnosis and Root Cause Analysis

## Investigation Summary
Production web application experienced high latency caused by
database connection pool exhaustion during a traffic spike.

## Key Findings
- Traffic increased 3x due to a marketing campaign
- Database connection pool exhausted (20 connections max)
- CPU and memory were normal (not a resource issue)
- Root cause: connection pool too small for traffic spike

## Timeline of Discovery
1. CloudWatch alarm triggered for high latency
2. RED method revealed: high traffic, errors and latency
3. USE method revealed: CPU and memory normal
4. Database connection pool found at 100% utilization
5. Root cause identified: connection pool exhaustion
6. Fix applied: increased pool from 20 to 50 connections
7. Latency returned to normal within 5 minutes

## Reflection Questions

**1. Why use RED method first, then USE?**
RED checks the service symptoms first (what is failing).
USE checks the resources second (why it is failing).
You need to know what is broken before looking for the cause.

**2. How did correlation help identify root cause?**
Traffic spike and latency spike happened at the same time.
This correlation pointed to the connection pool as the cause,
not CPU or memory which remained normal.

**3. What is the difference between immediate and long-term fix?**
Immediate fix stops the bleeding quickly (pool 20 → 50).
Long-term fix prevents it from happening again (auto-scaling).

**4. Why write RCA after issue is resolved?**
To learn from the incident and prevent it from happening again.
Future engineers can understand what happened and why.

**5. How do you determine severity P0, P1, P2?**
- P0: Service completely down, all users affected
- P1: Service degraded, many users affected (our case)
- P2: Minor issue, few users affected

## Repository Structure
ce-lab-system-diagnosis-rca/
├── README.md
├── rca/
│   ├── root-cause-analysis.md
│   ├── investigation-notes.md
│   └── evidence/
├── analysis/
│   ├── red-method-analysis.md
│   ├── use-method-analysis.md
│   └── correlation-analysis.md
├── proposals/
│   ├── immediate-fix.md
│   ├── long-term-fix.md
│   └── prevention.md
└── screenshots/