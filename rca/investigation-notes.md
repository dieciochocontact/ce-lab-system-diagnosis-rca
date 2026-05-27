# Investigation Notes

## Initial Alert
- 14:00 UTC: CloudWatch alarm triggered for high latency

## Step 1: RED Method
- Rate: Traffic spiked from 500 to 1,500 requests/min
- Errors: Error rate jumped from 0.1% to 5%
- Duration: Latency went from 300ms to 5,000ms

## Step 2: USE Method
- CPU: 45% - normal
- Memory: 70% - normal
- Database Connection Pool: 100% - EXHAUSTED

## Step 3: Root Cause
Traffic spike exhausted the database connection pool (20 connections).
Requests queued causing high latency and errors.

## Step 4: Fix
Increased connection pool from 20 to 50.
Latency returned to normal within 5 minutes.