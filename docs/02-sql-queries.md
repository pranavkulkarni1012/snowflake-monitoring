# Snowflake Monitoring Dashboard — SQL Query Library

> **Companion to** [`01-metrics-inventory.md`](./01-metrics-inventory.md). Every metric ID (`M-x.x`) and anti-pattern ID (`AP-x`) cross-references that document.
> **Status:** Draft v1.0
> **Convention:** All queries assume `ROLE = MONITORING_RO`, `WAREHOUSE = WH_MONITORING`, and the helper UDFs/views from §0 are deployed.

---

## Table of Contents

- [§0. Setup, Conventions, Helpers](#0-setup-conventions-and-helpers)
- [§1. Cost & FinOps Queries](#1-cost--finops-queries)
- [§2. Warehouse Performance Queries](#2-warehouse-performance-queries)
- [§3. Query Performance & Bad-Query Detection](#3-query-performance--bad-query-detection)
- [§4. Storage Health Queries](#4-storage-health-queries)
- [§5. Pipeline / Ingestion Queries](#5-pipeline--ingestion-queries)
- [§6. Users & Sessions Queries](#6-users--sessions-queries)
- [§7. Security & Governance Queries](#7-security--governance-queries)
- [§8. Optimization-Feature ROI Queries](#8-optimization-feature-roi-queries)
- [§9. Replication & DR Queries](#9-replication--dr-queries)
- [§10. Real-Time Operations Queries](#10-real-time-operations-queries)
- [§11. Anti-Pattern Library (AP-1 … AP-15)](#11-anti-pattern-library)
- [§12. Cross-Cutting Executive KPIs](#12-cross-cutting-executive-kpis)
- [§13. Performance Notes & Materialization Strategy](#13-performance-notes--materialization-strategy)

---

## §0. Setup, Conventions, and Helpers

### 0.1 Parameter conventions

| Bind | Meaning | Example |
|---|---|---|
| `:dt_from` | Start of window (UTC) | `DATEADD(day, -30, CURRENT_TIMESTAMP())` |
| `:dt_to` | End of window (UTC) | `CURRENT_TIMESTAMP()` |
| `:credit_rate` | $ per credit (contract-specific) | `3.00` |
| `:wh` | Single warehouse filter (optional) | `'WH_BI'` |

Replace binds with literals or app-layer parameters when running.

### 0.2 Helper views (deploy once)

```sql
-- Single $/credit constant. Replace with a real lookup if multi-edition.
CREATE OR REPLACE FUNCTION MONITORING_RO.CREDIT_RATE() RETURNS NUMBER(10,4)
AS $$ 3.00 $$;

-- Pre-joined warehouse credits + ratio of execution-time used by each query.
-- Foundation for chargeback / cost-per-query / cost-by-user.
CREATE OR REPLACE VIEW MONITORING_RO.V_QUERY_COST AS
WITH wh_credits AS (
  SELECT
    warehouse_name,
    DATE_TRUNC('hour', start_time) AS hr,
    SUM(credits_used) AS credits_hour
  FROM SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_METERING_HISTORY
  WHERE start_time >= DATEADD(day, -90, CURRENT_TIMESTAMP())
  GROUP BY 1, 2
),
exec_per_hour AS (
  SELECT
    warehouse_name,
    DATE_TRUNC('hour', start_time) AS hr,
    SUM(execution_time) AS exec_ms_hour
  FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
  WHERE warehouse_name IS NOT NULL
    AND start_time >= DATEADD(day, -90, CURRENT_TIMESTAMP())
  GROUP BY 1, 2
)
SELECT
  q.query_id,
  q.query_parameterized_hash,
  q.query_tag,
  q.user_name,
  q.role_name,
  q.warehouse_name,
  q.warehouse_size,
  q.start_time,
  q.end_time,
  q.execution_status,
  q.error_code,
  q.error_message,
  q.total_elapsed_time,
  q.compilation_time,
  q.execution_time,
  q.queued_overload_time,
  q.queued_provisioning_time,
  q.queued_repair_time,
  q.bytes_scanned,
  q.percentage_scanned_from_cache,
  q.partitions_scanned,
  q.partitions_total,
  q.rows_produced,
  q.rows_inserted,
  q.bytes_spilled_to_local_storage,
  q.bytes_spilled_to_remote_storage,
  q.query_text,
  q.query_type,
  -- Apportion warehouse credits by execution-time share of the query's hour.
  CASE
    WHEN c.credits_hour IS NULL OR e.exec_ms_hour = 0 OR q.execution_time IS NULL
      THEN 0
    ELSE c.credits_hour * (q.execution_time / NULLIF(e.exec_ms_hour, 0))
  END AS credits_attributed,
  CASE
    WHEN c.credits_hour IS NULL OR e.exec_ms_hour = 0 OR q.execution_time IS NULL
      THEN 0
    ELSE c.credits_hour * (q.execution_time / NULLIF(e.exec_ms_hour, 0)) * MONITORING_RO.CREDIT_RATE()
  END AS cost_attributed_usd
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY q
LEFT JOIN wh_credits c
  ON c.warehouse_name = q.warehouse_name
 AND c.hr = DATE_TRUNC('hour', q.start_time)
LEFT JOIN exec_per_hour e
  ON e.warehouse_name = q.warehouse_name
 AND e.hr = DATE_TRUNC('hour', q.start_time);
```

> **Apportionment caveat:** This shares hourly warehouse credits across queries by their execution-time fraction. It's an approximation — Snowflake does not bill per query. For chargeback this is the industry-standard model.

### 0.3 Working-set views

For performance, materialize daily summaries into local tables (see §13). All queries below read from `ACCOUNT_USAGE` directly for clarity; substitute the materialized view in production.

---

## §1. Cost & FinOps Queries

### M-1.1 — Total Credits & $ (Day / WTD / MTD / YTD)

**Approach:** Sum `METERING_DAILY_HISTORY` across all service types into one row per day; aggregate to the requested period.

```sql
SELECT
  SUM(CASE WHEN usage_date = CURRENT_DATE THEN credits_used_compute + credits_used_cloud_services END) AS credits_today,
  SUM(CASE WHEN usage_date >= DATE_TRUNC('week', CURRENT_DATE) THEN credits_used_compute + credits_used_cloud_services END) AS credits_wtd,
  SUM(CASE WHEN usage_date >= DATE_TRUNC('month', CURRENT_DATE) THEN credits_used_compute + credits_used_cloud_services END) AS credits_mtd,
  SUM(CASE WHEN usage_date >= DATE_TRUNC('year', CURRENT_DATE) THEN credits_used_compute + credits_used_cloud_services END) AS credits_ytd,
  SUM(CASE WHEN usage_date >= DATE_TRUNC('month', CURRENT_DATE) THEN credits_used_compute + credits_used_cloud_services END) * MONITORING_RO.CREDIT_RATE() AS usd_mtd
FROM SNOWFLAKE.ACCOUNT_USAGE.METERING_DAILY_HISTORY
WHERE usage_date >= DATE_TRUNC('year', CURRENT_DATE);
```

### M-1.2 — Credits by Service Category

**Approach:** `METERING_HISTORY.SERVICE_TYPE` is the granular breakdown. Pivot to one row per service per day.

```sql
SELECT
  DATE_TRUNC('day', start_time) AS day,
  service_type,
  SUM(credits_used) AS credits,
  SUM(credits_used) * MONITORING_RO.CREDIT_RATE() AS usd
FROM SNOWFLAKE.ACCOUNT_USAGE.METERING_HISTORY
WHERE start_time >= :dt_from AND start_time < :dt_to
GROUP BY 1, 2
ORDER BY 1, credits DESC;
```

### M-1.3 — Credits by Warehouse (Top N, Trended)

**Approach:** `WAREHOUSE_METERING_HISTORY` already has `credits_used` per warehouse per hour.

```sql
SELECT
  warehouse_name,
  DATE_TRUNC('day', start_time) AS day,
  SUM(credits_used)                AS credits,
  SUM(credits_used_compute)        AS credits_compute,
  SUM(credits_used_cloud_services) AS credits_cs,
  SUM(credits_used) * MONITORING_RO.CREDIT_RATE() AS usd
FROM SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_METERING_HISTORY
WHERE start_time >= :dt_from AND start_time < :dt_to
GROUP BY 1, 2
ORDER BY day, credits DESC;
```

Top-N variant:

```sql
SELECT warehouse_name, SUM(credits_used) AS credits
FROM SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_METERING_HISTORY
WHERE start_time >= :dt_from
GROUP BY 1
ORDER BY credits DESC
LIMIT 10;
```

### M-1.4 — Credits by User / Role / Query Tag (Chargeback)

**Approach:** Use `V_QUERY_COST` from §0.2. Group by chosen dimension. Note: queries with no warehouse (pure cloud services) are excluded from apportionment.

```sql
-- By user
SELECT user_name,
       SUM(credits_attributed)    AS credits,
       SUM(cost_attributed_usd)   AS usd,
       COUNT(*)                   AS queries
FROM   MONITORING_RO.V_QUERY_COST
WHERE  start_time >= :dt_from AND start_time < :dt_to
GROUP  BY 1
ORDER  BY usd DESC
LIMIT  50;

-- By role
SELECT role_name, SUM(cost_attributed_usd) AS usd
FROM   MONITORING_RO.V_QUERY_COST
WHERE  start_time >= :dt_from
GROUP  BY 1 ORDER BY usd DESC;

-- By query_tag (requires QUERY_TAG discipline upstream)
SELECT COALESCE(NULLIF(query_tag, ''), '<untagged>') AS tag,
       SUM(cost_attributed_usd) AS usd,
       COUNT(*) AS queries
FROM   MONITORING_RO.V_QUERY_COST
WHERE  start_time >= :dt_from
GROUP  BY 1 ORDER BY usd DESC;
```

### M-1.5 — Serverless Feature Credits

**Approach:** Each serverless feature has its own usage view. Union them for a single panel.

```sql
SELECT 'Snowpipe' AS feature, pipe_name AS object_name,
       DATE_TRUNC('day', start_time) AS day, SUM(credits_used) AS credits
FROM SNOWFLAKE.ACCOUNT_USAGE.PIPE_USAGE_HISTORY
WHERE start_time >= :dt_from GROUP BY 1,2,3
UNION ALL
SELECT 'Auto-Clustering', table_name,
       DATE_TRUNC('day', start_time), SUM(credits_used)
FROM SNOWFLAKE.ACCOUNT_USAGE.AUTOMATIC_CLUSTERING_HISTORY
WHERE start_time >= :dt_from GROUP BY 1,2,3
UNION ALL
SELECT 'Materialized View', table_name,
       DATE_TRUNC('day', start_time), SUM(credits_used)
FROM SNOWFLAKE.ACCOUNT_USAGE.MATERIALIZED_VIEW_REFRESH_HISTORY
WHERE start_time >= :dt_from GROUP BY 1,2,3
UNION ALL
SELECT 'Search Optimization', table_name,
       DATE_TRUNC('day', start_time), SUM(credits_used)
FROM SNOWFLAKE.ACCOUNT_USAGE.SEARCH_OPTIMIZATION_HISTORY
WHERE start_time >= :dt_from GROUP BY 1,2,3
UNION ALL
SELECT 'Replication', database_name,
       DATE_TRUNC('day', start_time), SUM(credits_used)
FROM SNOWFLAKE.ACCOUNT_USAGE.REPLICATION_USAGE_HISTORY
WHERE start_time >= :dt_from GROUP BY 1,2,3
UNION ALL
SELECT 'Serverless Task', name,
       DATE_TRUNC('day', start_time), SUM(credits_used)
FROM SNOWFLAKE.ACCOUNT_USAGE.SERVERLESS_TASK_HISTORY
WHERE start_time >= :dt_from GROUP BY 1,2,3
ORDER BY day, credits DESC;
```

### M-1.6 — Storage Cost Breakdown

**Approach:** `STORAGE_USAGE` is account-wide daily; `TABLE_STORAGE_METRICS` per table. Multiply average bytes by storage rate per region.

```sql
-- Account-level breakdown (last 30 days)
SELECT
  usage_date,
  storage_bytes        / POWER(1024, 4) AS active_tb,
  stage_bytes          / POWER(1024, 4) AS stage_tb,
  failsafe_bytes       / POWER(1024, 4) AS failsafe_tb,
  (storage_bytes + stage_bytes + failsafe_bytes) / POWER(1024, 4) AS total_tb,
  -- Approx cost: AWS us-east-1 on-demand ~$23/TB-month
  ((storage_bytes + stage_bytes + failsafe_bytes) / POWER(1024,4)) * (23.0 / 30.0) AS daily_usd
FROM SNOWFLAKE.ACCOUNT_USAGE.STORAGE_USAGE
WHERE usage_date >= DATEADD(day, -30, CURRENT_DATE);

-- Per table: where is Fail-Safe disproportionate?
SELECT
  table_catalog || '.' || table_schema || '.' || table_name AS table_name,
  active_bytes        / POWER(1024,3) AS active_gb,
  time_travel_bytes   / POWER(1024,3) AS tt_gb,
  failsafe_bytes      / POWER(1024,3) AS fs_gb,
  retained_for_clone_bytes / POWER(1024,3) AS clone_gb,
  (time_travel_bytes + failsafe_bytes) /
    NULLIF(active_bytes, 0) AS overhead_ratio
FROM SNOWFLAKE.ACCOUNT_USAGE.TABLE_STORAGE_METRICS
WHERE deleted = FALSE
ORDER BY (time_travel_bytes + failsafe_bytes) DESC
LIMIT 50;
```

### M-1.7 — Data Transfer / Egress Cost

```sql
SELECT
  DATE_TRUNC('day', start_time) AS day,
  source_cloud, source_region,
  target_cloud, target_region,
  transfer_type,
  SUM(bytes_transferred) / POWER(1024,4) AS tb,
  SUM(bytes_transferred) / POWER(1024,4) * 90.0 AS approx_usd  -- ~$90/TB cross-region; replace per region
FROM SNOWFLAKE.ACCOUNT_USAGE.DATA_TRANSFER_HISTORY
WHERE start_time >= :dt_from
GROUP BY 1,2,3,4,5,6
ORDER BY day, tb DESC;
```

### M-1.8 — Cost Per Query

**Approach:** Use `V_QUERY_COST` (§0.2) directly. Top spenders, average per query, p95.

```sql
-- Top 50 spender queries (last 7 days)
SELECT
  query_id,
  LEFT(query_text, 200) AS sample_text,
  query_parameterized_hash,
  warehouse_name,
  user_name,
  total_elapsed_time / 1000 AS elapsed_sec,
  credits_attributed,
  cost_attributed_usd
FROM MONITORING_RO.V_QUERY_COST
WHERE start_time >= DATEADD(day, -7, CURRENT_TIMESTAMP())
  AND execution_status = 'SUCCESS'
ORDER BY cost_attributed_usd DESC
LIMIT 50;

-- Aggregate by query pattern (same logical query, different params)
SELECT
  query_parameterized_hash,
  COUNT(*)                          AS executions,
  AVG(total_elapsed_time)/1000      AS avg_sec,
  SUM(credits_attributed)           AS total_credits,
  SUM(cost_attributed_usd)          AS total_usd,
  ANY_VALUE(LEFT(query_text, 200))  AS sample_text
FROM MONITORING_RO.V_QUERY_COST
WHERE start_time >= DATEADD(day, -7, CURRENT_TIMESTAMP())
  AND query_parameterized_hash IS NOT NULL
GROUP BY 1
ORDER BY total_usd DESC
LIMIT 50;
```

### M-1.9 — Idle Warehouse Credits

**Approach:** Join `WAREHOUSE_LOAD_HISTORY` (running level) with `WAREHOUSE_METERING_HISTORY` (billed credits). Hours where the warehouse is billed but `avg_running` is ~zero are idle waste.

```sql
WITH load AS (
  SELECT warehouse_name,
         DATE_TRUNC('hour', start_time) AS hr,
         AVG(avg_running) AS avg_running
  FROM   SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_LOAD_HISTORY
  WHERE  start_time >= :dt_from
  GROUP  BY 1, 2
),
meter AS (
  SELECT warehouse_name,
         DATE_TRUNC('hour', start_time) AS hr,
         SUM(credits_used) AS credits
  FROM   SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_METERING_HISTORY
  WHERE  start_time >= :dt_from
  GROUP  BY 1, 2
)
SELECT
  m.warehouse_name,
  SUM(m.credits)                                                 AS billed_credits,
  SUM(CASE WHEN COALESCE(l.avg_running, 0) < 0.05 THEN m.credits END) AS idle_credits,
  SUM(CASE WHEN COALESCE(l.avg_running, 0) < 0.05 THEN m.credits END) * MONITORING_RO.CREDIT_RATE() AS idle_usd,
  ROUND(SUM(CASE WHEN COALESCE(l.avg_running, 0) < 0.05 THEN m.credits END) / NULLIF(SUM(m.credits), 0) * 100, 1) AS pct_idle
FROM   meter m
LEFT JOIN load l USING (warehouse_name, hr)
GROUP  BY 1
ORDER  BY idle_credits DESC NULLS LAST;
```

### M-1.10 — Budget vs Actual + 30-Day Forecast

**Approach:** Aggregate MTD daily; project to month-end via linear or 7-day-MA × days-left.

```sql
WITH daily AS (
  SELECT usage_date,
         SUM(credits_used_compute + credits_used_cloud_services) AS credits
  FROM SNOWFLAKE.ACCOUNT_USAGE.METERING_DAILY_HISTORY
  WHERE usage_date >= DATE_TRUNC('month', CURRENT_DATE)
  GROUP BY 1
),
agg AS (
  SELECT SUM(credits)                          AS mtd_credits,
         COUNT(*)                              AS days_elapsed,
         DAY(LAST_DAY(CURRENT_DATE)) - DAY(CURRENT_DATE) AS days_remaining,
         AVG(credits)                          AS avg_daily,
         AVG(CASE WHEN usage_date >= DATEADD(day, -7, CURRENT_DATE) THEN credits END) AS avg_daily_7d
  FROM   daily
)
SELECT
  mtd_credits,
  mtd_credits * MONITORING_RO.CREDIT_RATE() AS mtd_usd,
  mtd_credits + (avg_daily_7d * days_remaining) AS forecast_eom_credits,
  (mtd_credits + (avg_daily_7d * days_remaining)) * MONITORING_RO.CREDIT_RATE() AS forecast_eom_usd
FROM   agg;
```

### M-1.11 — Resource Monitor Status & Breach History

**Approach:** Snowflake exposes resource monitors via `SHOW RESOURCE MONITORS` (returns a result set). Capture into a table for trending. Breaches show in `WAREHOUSE_EVENTS_HISTORY`.

```sql
-- Current state
SHOW RESOURCE MONITORS;

-- Capture after SHOW (in same session) via RESULT_SCAN
SELECT "name", "credit_quota", "used_credits", "remaining_credits",
       ROUND(used_credits / NULLIF(credit_quota, 0) * 100, 1) AS pct_used
FROM TABLE(RESULT_SCAN(LAST_QUERY_ID()))
ORDER BY pct_used DESC NULLS LAST;

-- Suspend events caused by resource monitor
SELECT timestamp, warehouse_name, event_name, event_state, event_reason
FROM   SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_EVENTS_HISTORY
WHERE  event_reason ILIKE '%resource monitor%'
  AND  timestamp >= :dt_from
ORDER  BY timestamp DESC;
```

---

## §2. Warehouse Performance Queries

### M-2.1 — Warehouse Load Decomposition

```sql
SELECT
  warehouse_name,
  DATE_TRUNC('minute', start_time) AS minute,
  AVG(avg_running)                AS avg_running,
  AVG(avg_queued_load)            AS avg_queued_load,
  AVG(avg_queued_provisioning)    AS avg_queued_provisioning,
  AVG(avg_blocked)                AS avg_blocked
FROM SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_LOAD_HISTORY
WHERE start_time >= DATEADD(day, -1, CURRENT_TIMESTAMP())
GROUP BY 1, 2
ORDER BY 1, 2;
```

### M-2.2 — Concurrency Saturation

**Approach:** Count overlapping queries per warehouse per minute, compare to configured `MAX_CONCURRENCY_LEVEL` (from `SHOW WAREHOUSES`).

```sql
WITH minute_bucket AS (
  SELECT warehouse_name,
         time_slice(start_time, 5, 'minute') AS bucket,
         COUNT(*) AS overlapping_q
  FROM   SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
  WHERE  start_time >= :dt_from AND warehouse_name IS NOT NULL
  GROUP  BY 1, 2
)
SELECT warehouse_name,
       MAX(overlapping_q)            AS peak_concurrency,
       AVG(overlapping_q)            AS avg_concurrency,
       APPROX_PERCENTILE(overlapping_q, 0.95) AS p95_concurrency
FROM   minute_bucket
GROUP  BY 1
ORDER  BY peak_concurrency DESC;
```

### M-2.3 — Queue Time Decomposition

```sql
SELECT
  warehouse_name,
  DATE_TRUNC('hour', start_time) AS hr,
  AVG(queued_overload_time)               AS avg_overload_ms,
  APPROX_PERCENTILE(queued_overload_time, 0.95) AS p95_overload_ms,
  AVG(queued_provisioning_time)           AS avg_provision_ms,
  AVG(queued_repair_time)                 AS avg_repair_ms,
  COUNT(CASE WHEN queued_overload_time > 0 THEN 1 END) AS queries_queued_overload,
  COUNT(*) AS total_queries
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from AND warehouse_name IS NOT NULL
GROUP BY 1, 2
ORDER BY hr DESC, p95_overload_ms DESC;
```

### M-2.4 — Auto-Suspend Efficiency

**Approach:** Effective execution time ÷ billed time per warehouse per day. Snowflake bills minimum 60 s on resume; chatty resume-pattern is the antipattern.

```sql
WITH exec AS (
  SELECT warehouse_name, DATE_TRUNC('day', start_time) AS day,
         SUM(execution_time)/1000 AS exec_sec
  FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
  WHERE start_time >= :dt_from AND warehouse_name IS NOT NULL
  GROUP BY 1,2
),
billed AS (
  -- Approx billed seconds = credits * 3600 / (size factor); for ratio purposes use credits as proxy
  SELECT warehouse_name, DATE_TRUNC('day', start_time) AS day,
         SUM(credits_used_compute) AS credits
  FROM SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_METERING_HISTORY
  WHERE start_time >= :dt_from
  GROUP BY 1,2
)
SELECT b.warehouse_name, b.day,
       e.exec_sec, b.credits,
       ROUND(e.exec_sec / NULLIF(b.credits * 3600, 0) * 100, 1) AS efficiency_pct
FROM billed b LEFT JOIN exec e USING (warehouse_name, day)
ORDER BY day DESC, efficiency_pct ASC NULLS LAST;
```

### M-2.5 — Multi-Cluster Scaling Events

```sql
SELECT
  DATE_TRUNC('hour', timestamp) AS hr,
  warehouse_name,
  event_name,
  cluster_number,
  COUNT(*) AS events
FROM SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_EVENTS_HISTORY
WHERE timestamp >= :dt_from
  AND event_name IN ('CLUSTER_STARTED','CLUSTER_STOPPED','CREATE','RESUME_CLUSTER','SUSPEND_CLUSTER')
GROUP BY 1,2,3,4
ORDER BY hr DESC, events DESC;

-- Detect "thrash": start + stop within 5 minutes
WITH starts AS (
  SELECT warehouse_name, cluster_number, timestamp AS start_ts
  FROM SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_EVENTS_HISTORY
  WHERE event_name = 'CLUSTER_STARTED' AND timestamp >= :dt_from
),
stops AS (
  SELECT warehouse_name, cluster_number, timestamp AS stop_ts
  FROM SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_EVENTS_HISTORY
  WHERE event_name = 'CLUSTER_STOPPED' AND timestamp >= :dt_from
)
SELECT s.warehouse_name, COUNT(*) AS thrash_events
FROM   starts s
JOIN   stops st USING (warehouse_name, cluster_number)
WHERE  st.stop_ts BETWEEN s.start_ts AND DATEADD(minute, 5, s.start_ts)
GROUP  BY 1
ORDER  BY thrash_events DESC;
```

### M-2.6 — Warehouse Size & Config Churn

```sql
SELECT
  DATE_TRUNC('day', start_time) AS day,
  user_name,
  REGEXP_SUBSTR(query_text, 'WAREHOUSE\\s+(\\S+)', 1, 1, 'e', 1) AS warehouse_name,
  COUNT(*) AS alter_count,
  ARRAY_AGG(LEFT(query_text, 200)) WITHIN GROUP (ORDER BY start_time DESC) AS sample_statements
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from
  AND query_text ILIKE 'ALTER WAREHOUSE%'
  AND execution_status = 'SUCCESS'
GROUP BY 1,2,3
ORDER BY day DESC, alter_count DESC;
```

### M-2.7 — Right-Size Recommendation Engine

**Approach:** Composite rule engine over a 14-day window using avg load, queue p95, and remote spill.

```sql
WITH stats AS (
  SELECT
    warehouse_name,
    AVG(execution_time)                                            AS avg_exec_ms,
    AVG(queued_overload_time)                                      AS avg_queue_ms,
    APPROX_PERCENTILE(queued_overload_time, 0.95)                  AS p95_queue_ms,
    AVG(bytes_spilled_to_local_storage)                            AS avg_local_spill,
    SUM(bytes_spilled_to_remote_storage)                           AS total_remote_spill,
    AVG(percentage_scanned_from_cache)                             AS cache_pct,
    COUNT(*)                                                       AS query_count
  FROM   SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
  WHERE  start_time >= DATEADD(day, -14, CURRENT_TIMESTAMP())
    AND  warehouse_name IS NOT NULL
  GROUP  BY 1
),
load AS (
  SELECT warehouse_name, AVG(avg_running) AS avg_running
  FROM SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_LOAD_HISTORY
  WHERE start_time >= DATEADD(day, -14, CURRENT_TIMESTAMP())
  GROUP BY 1
)
SELECT s.warehouse_name, l.avg_running, s.p95_queue_ms/1000 AS p95_queue_sec,
       s.total_remote_spill, s.cache_pct,
       CASE
         WHEN s.total_remote_spill > 0                       THEN '↑ UPSIZE (remote spill)'
         WHEN s.p95_queue_ms > 30000                         THEN '↑ ADD CLUSTER (sustained queue)'
         WHEN l.avg_running < 0.35 AND s.p95_queue_ms < 1000 THEN '↓ DOWNSIZE (under-utilized)'
         WHEN l.avg_running > 0.85 AND s.p95_queue_ms > 5000 THEN '↑ UPSIZE or CLUSTER'
         ELSE 'KEEP'
       END AS recommendation
FROM stats s LEFT JOIN load l USING (warehouse_name)
ORDER BY s.warehouse_name;
```

### M-2.8 — Cache Effectiveness per Warehouse

```sql
SELECT
  warehouse_name,
  DATE_TRUNC('day', start_time) AS day,
  AVG(percentage_scanned_from_cache) * 100 AS cache_pct,
  COUNT(*)                                  AS queries
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from
  AND warehouse_name IS NOT NULL
  AND bytes_scanned > 0
GROUP BY 1, 2
ORDER BY day DESC, cache_pct ASC;
```

### M-2.9 — Cloud Services / Compute Ratio

```sql
SELECT
  DATE_TRUNC('day', start_time) AS day,
  SUM(credits_used_compute)        AS compute_credits,
  SUM(credits_used_cloud_services) AS cs_credits,
  ROUND(SUM(credits_used_cloud_services) / NULLIF(SUM(credits_used_compute), 0) * 100, 1) AS cs_ratio_pct,
  CASE WHEN SUM(credits_used_cloud_services) / NULLIF(SUM(credits_used_compute), 0) > 0.10
       THEN 'OVERAGE' ELSE 'OK' END AS status
FROM SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_METERING_HISTORY
WHERE start_time >= :dt_from
GROUP BY 1
ORDER BY day DESC;
```

---

## §3. Query Performance & Bad-Query Detection

### M-3.1 — Top N Longest-Running Queries

```sql
SELECT query_id, user_name, warehouse_name,
       LEFT(query_text, 200) AS sample_text,
       total_elapsed_time/1000 AS elapsed_sec,
       compilation_time/1000   AS compile_sec,
       execution_time/1000     AS execute_sec,
       (queued_overload_time + queued_provisioning_time)/1000 AS queue_sec,
       start_time
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from
  AND execution_status = 'SUCCESS'
ORDER BY total_elapsed_time DESC
LIMIT 50;
```

### M-3.2 — Top N Most Expensive Queries

```sql
SELECT query_id, user_name, warehouse_name,
       LEFT(query_text, 200) AS sample_text,
       total_elapsed_time/1000 AS elapsed_sec,
       credits_attributed, cost_attributed_usd
FROM   MONITORING_RO.V_QUERY_COST
WHERE  start_time >= :dt_from
ORDER  BY cost_attributed_usd DESC
LIMIT  50;
```

### M-3.3 — Most-Executed Query Patterns

```sql
SELECT
  query_parameterized_hash,
  COUNT(*)                                AS executions,
  AVG(total_elapsed_time)/1000            AS avg_sec,
  SUM(total_elapsed_time)/1000            AS total_sec,
  SUM(credits_attributed)                 AS total_credits,
  ANY_VALUE(LEFT(query_text, 200))        AS sample_text,
  COUNT(DISTINCT user_name)               AS users
FROM MONITORING_RO.V_QUERY_COST
WHERE start_time >= :dt_from
  AND query_parameterized_hash IS NOT NULL
GROUP BY 1
ORDER BY total_credits DESC
LIMIT 50;
```

### M-3.4 — Compilation-Time Anomalies

```sql
SELECT query_id, user_name, warehouse_name,
       compilation_time/1000 AS compile_sec,
       execution_time/1000   AS execute_sec,
       LEFT(query_text, 200) AS sample_text
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from
  AND (compilation_time > 5000 OR compilation_time > execution_time * 2)
  AND execution_status = 'SUCCESS'
ORDER BY compilation_time DESC
LIMIT 100;
```

### M-3.5 — Partition Pruning Ratio

```sql
SELECT
  query_id,
  LEFT(query_text, 200) AS sample_text,
  partitions_scanned, partitions_total,
  ROUND(partitions_scanned / NULLIF(partitions_total, 0) * 100, 1) AS pct_scanned,
  bytes_scanned / POWER(1024,3) AS gb_scanned,
  warehouse_name
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from
  AND partitions_total > 100             -- ignore tiny tables
  AND execution_status = 'SUCCESS'
ORDER BY (partitions_scanned / NULLIF(partitions_total,0)) DESC, bytes_scanned DESC
LIMIT 100;

-- Aggregated by table (use ACCESS_HISTORY for table list)
WITH q AS (
  SELECT query_id, partitions_scanned, partitions_total
  FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
  WHERE start_time >= :dt_from
),
acc AS (
  SELECT query_id, value:objectName::string AS table_name
  FROM SNOWFLAKE.ACCOUNT_USAGE.ACCESS_HISTORY,
       LATERAL FLATTEN(input => direct_objects_accessed)
  WHERE query_start_time >= :dt_from
)
SELECT a.table_name,
       SUM(q.partitions_scanned) AS scanned,
       SUM(q.partitions_total)   AS total,
       ROUND(SUM(q.partitions_scanned) / NULLIF(SUM(q.partitions_total), 0) * 100, 1) AS pct_scanned,
       COUNT(*) AS queries
FROM q JOIN acc a USING (query_id)
GROUP BY 1
HAVING SUM(q.partitions_total) > 1000
ORDER BY pct_scanned DESC;
```

### M-3.6 — Spillage (Local & Remote)

```sql
SELECT query_id, user_name, warehouse_name,
       LEFT(query_text, 200) AS sample_text,
       bytes_spilled_to_local_storage  / POWER(1024,3) AS local_gb,
       bytes_spilled_to_remote_storage / POWER(1024,3) AS remote_gb,
       total_elapsed_time / 1000 AS elapsed_sec
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from
  AND (bytes_spilled_to_local_storage  > 0
    OR bytes_spilled_to_remote_storage > 0)
ORDER BY bytes_spilled_to_remote_storage DESC, bytes_spilled_to_local_storage DESC
LIMIT 100;
```

### M-3.7 — Exploding Join Detector

```sql
SELECT query_id, user_name, warehouse_name,
       LEFT(query_text, 300) AS sample_text,
       rows_produced, rows_inserted,
       bytes_scanned / POWER(1024,3) AS gb_scanned
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from
  AND rows_produced > 1e8                            -- > 100M rows out
  AND rows_produced > 10 * GREATEST(rows_inserted, 1) -- and 10x more out than in
ORDER BY rows_produced DESC
LIMIT 50;
```

### M-3.8 — Full-Scan Queries

```sql
SELECT query_id, user_name, warehouse_name,
       LEFT(query_text, 300) AS sample_text,
       bytes_scanned / POWER(1024,3) AS gb_scanned,
       partitions_scanned, partitions_total
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from
  AND bytes_scanned > 10 * POWER(1024,3)               -- > 10 GB
  AND partitions_scanned / NULLIF(partitions_total,0) > 0.95
  AND query_type = 'SELECT'
ORDER BY bytes_scanned DESC
LIMIT 100;
```

### M-3.9 — `SELECT *` Usage

```sql
SELECT query_parameterized_hash,
       COUNT(*) AS executions,
       ANY_VALUE(LEFT(query_text, 200)) AS sample_text,
       SUM(bytes_scanned) / POWER(1024,4) AS tb_scanned
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from
  AND REGEXP_LIKE(query_text, '(?i)SELECT\\s+\\*\\s+FROM\\s+')
  AND query_type = 'SELECT'
  AND query_text NOT ILIKE '%information_schema%'
GROUP BY 1
ORDER BY executions DESC
LIMIT 100;
```

### M-3.10 — Result-Cache Hit Rate

```sql
SELECT
  DATE_TRUNC('day', start_time) AS day,
  warehouse_name,
  COUNT_IF(bytes_scanned = 0 AND execution_status = 'SUCCESS'
            AND query_type = 'SELECT')                AS cache_hits,
  COUNT_IF(query_type = 'SELECT' AND execution_status = 'SUCCESS') AS total_selects,
  ROUND(COUNT_IF(bytes_scanned = 0 AND execution_status = 'SUCCESS' AND query_type = 'SELECT')
       / NULLIF(COUNT_IF(query_type = 'SELECT' AND execution_status = 'SUCCESS'), 0) * 100, 1) AS cache_pct
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from
GROUP BY 1, 2
ORDER BY day DESC, cache_pct DESC;
```

### M-3.11 — Failed Query Rate

```sql
SELECT
  DATE_TRUNC('hour', start_time) AS hr,
  warehouse_name,
  COUNT_IF(execution_status = 'FAIL')   AS failed,
  COUNT(*)                              AS total,
  ROUND(COUNT_IF(execution_status = 'FAIL') / NULLIF(COUNT(*), 0) * 100, 3) AS fail_pct
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from
GROUP BY 1, 2
ORDER BY hr DESC, fail_pct DESC;

-- Top error codes
SELECT error_code, error_message,
       COUNT(*) AS occurrences,
       COUNT(DISTINCT user_name) AS distinct_users
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from
  AND execution_status = 'FAIL'
GROUP BY 1, 2
ORDER BY occurrences DESC
LIMIT 30;
```

### M-3.12 — Cancelled Queries

```sql
SELECT
  CASE
    WHEN error_message ILIKE '%statement timeout%'      THEN 'TIMEOUT'
    WHEN error_message ILIKE '%cancelled by user%'      THEN 'USER_CANCEL'
    WHEN error_message ILIKE '%cancelled by system%'    THEN 'SYSTEM'
    ELSE 'OTHER'
  END AS cancel_reason,
  COUNT(*) AS cnt
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE execution_status = 'CANCELLED'
  AND start_time >= :dt_from
GROUP BY 1
ORDER BY cnt DESC;
```

### M-3.13 — Statement-Timeout Hits

```sql
SELECT query_id, user_name, warehouse_name,
       LEFT(query_text, 300) AS sample_text,
       total_elapsed_time/1000 AS elapsed_sec
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from
  AND error_message ILIKE '%Statement reached its statement timeout%'
ORDER BY total_elapsed_time DESC
LIMIT 100;
```

### M-3.14 — Data-Skew Detection (Advanced)

**Approach:** Per query, drill into operator stats. Variance of `partitions_scanned` or `output_rows` across operator children indicates skew.

```sql
-- Run on demand for a single query_id
SELECT
  step_id, operator_id, operator_type, parent_operator_id,
  operator_attributes,
  operator_statistics:rows AS rows_emitted,
  operator_statistics:bytes AS bytes_emitted
FROM TABLE(GET_QUERY_OPERATOR_STATS(:query_id));

-- Skew detection: variance across siblings of the same operator
WITH ops AS (
  SELECT * FROM TABLE(GET_QUERY_OPERATOR_STATS(:query_id))
)
SELECT parent_operator_id,
       MIN(operator_statistics:rows::number) AS min_rows,
       MAX(operator_statistics:rows::number) AS max_rows,
       MAX(operator_statistics:rows::number) / NULLIF(MIN(operator_statistics:rows::number), 0) AS skew_ratio
FROM ops
GROUP BY 1
HAVING COUNT(*) > 1
ORDER BY skew_ratio DESC NULLS LAST;
```

### M-3.15 — Recurring Identical Queries (Caching Opportunity)

```sql
SELECT
  query_parameterized_hash,
  COUNT(*) AS executions,
  COUNT(DISTINCT user_name) AS users,
  AVG(percentage_scanned_from_cache) * 100 AS avg_cache_pct,
  SUM(credits_attributed) AS total_credits,
  ANY_VALUE(LEFT(query_text, 200)) AS sample_text
FROM MONITORING_RO.V_QUERY_COST
WHERE start_time >= :dt_from
  AND execution_status = 'SUCCESS'
GROUP BY 1
HAVING executions > 100
   AND avg_cache_pct < 5
   AND total_credits > 10
ORDER BY total_credits DESC
LIMIT 50;
```

### M-3.16 — Compile-Only / Metadata-Only Queries

```sql
SELECT
  DATE_TRUNC('hour', start_time) AS hr,
  user_name,
  query_type,
  COUNT(*) AS metadata_queries,
  SUM(compilation_time)/1000 AS total_compile_sec
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from
  AND (execution_time = 0 OR execution_time IS NULL)
  AND compilation_time > 0
GROUP BY 1, 2, 3
ORDER BY metadata_queries DESC
LIMIT 100;
```

---

## §4. Storage Health Queries

### M-4.1 — Storage by DB / Schema / Table

```sql
SELECT
  table_catalog || '.' || table_schema || '.' || table_name AS qualified_name,
  table_catalog, table_schema, table_name,
  active_bytes        / POWER(1024,3) AS active_gb,
  time_travel_bytes   / POWER(1024,3) AS tt_gb,
  failsafe_bytes      / POWER(1024,3) AS fs_gb,
  retained_for_clone_bytes / POWER(1024,3) AS clone_gb,
  row_count
FROM SNOWFLAKE.ACCOUNT_USAGE.TABLE_STORAGE_METRICS
WHERE deleted = FALSE
ORDER BY active_bytes DESC
LIMIT 100;

-- WoW growth
WITH today AS (
  SELECT id, active_bytes FROM SNOWFLAKE.ACCOUNT_USAGE.TABLE_STORAGE_METRICS
  WHERE deleted = FALSE
),
last_week AS (
  SELECT id, active_bytes FROM SNOWFLAKE.ACCOUNT_USAGE.TABLE_STORAGE_METRICS
  AT(OFFSET => -7*24*3600)
  WHERE deleted = FALSE
)
SELECT t.id,
       t.active_bytes / POWER(1024,3) AS active_gb,
       (t.active_bytes - lw.active_bytes) / NULLIF(lw.active_bytes, 0) * 100 AS wow_pct
FROM today t LEFT JOIN last_week lw USING (id)
WHERE t.active_bytes > POWER(1024,4)   -- > 1 TB
ORDER BY wow_pct DESC NULLS LAST
LIMIT 50;
```

### M-4.2 — Active vs TT vs Fail-Safe per Table

```sql
SELECT
  table_catalog || '.' || table_schema || '.' || table_name AS qualified_name,
  active_bytes        / POWER(1024,3) AS active_gb,
  time_travel_bytes   / POWER(1024,3) AS tt_gb,
  failsafe_bytes      / POWER(1024,3) AS fs_gb,
  (time_travel_bytes + failsafe_bytes) / NULLIF(active_bytes, 0) AS overhead_ratio
FROM SNOWFLAKE.ACCOUNT_USAGE.TABLE_STORAGE_METRICS
WHERE deleted = FALSE
  AND active_bytes > POWER(1024,3)
ORDER BY overhead_ratio DESC NULLS LAST
LIMIT 50;
```

### M-4.3 — Tables Not Accessed in 90 Days

```sql
WITH accessed AS (
  SELECT DISTINCT value:objectName::string AS qualified_name
  FROM SNOWFLAKE.ACCOUNT_USAGE.ACCESS_HISTORY,
       LATERAL FLATTEN(input => direct_objects_accessed)
  WHERE query_start_time >= DATEADD(day, -90, CURRENT_TIMESTAMP())
)
SELECT
  t.table_catalog || '.' || t.table_schema || '.' || t.table_name AS qualified_name,
  t.active_bytes / POWER(1024,3) AS active_gb,
  t.last_altered
FROM   SNOWFLAKE.ACCOUNT_USAGE.TABLES t
LEFT   JOIN accessed a
       ON UPPER(t.table_catalog || '.' || t.table_schema || '.' || t.table_name) = UPPER(a.qualified_name)
WHERE  t.deleted IS NULL
   AND a.qualified_name IS NULL
   AND t.table_type = 'BASE TABLE'
ORDER  BY active_bytes DESC NULLS LAST
LIMIT  100;
```

### M-4.4 — Clone Storage Delta

```sql
SELECT
  clone_group_id,
  COUNT(*) AS clones,
  SUM(active_bytes) / POWER(1024,3) AS group_active_gb,
  SUM(retained_for_clone_bytes) / POWER(1024,3) AS retained_gb,
  ARRAY_AGG(table_catalog || '.' || table_schema || '.' || table_name)
    WITHIN GROUP (ORDER BY active_bytes DESC) AS members
FROM SNOWFLAKE.ACCOUNT_USAGE.TABLE_STORAGE_METRICS
WHERE clone_group_id IS NOT NULL
  AND deleted = FALSE
GROUP BY 1
HAVING SUM(retained_for_clone_bytes) > POWER(1024,3)
ORDER BY retained_gb DESC;
```

### M-4.5 — Stage Storage

```sql
SELECT
  usage_date,
  stage_name,
  database_name,
  schema_name,
  average_stage_bytes / POWER(1024,3) AS avg_gb
FROM SNOWFLAKE.ACCOUNT_USAGE.STAGE_STORAGE_USAGE_HISTORY
WHERE usage_date >= DATEADD(day, -7, CURRENT_DATE)
ORDER BY avg_gb DESC
LIMIT 50;
```

### M-4.6 — Compression / Row Size

```sql
SELECT
  table_catalog || '.' || table_schema || '.' || table_name AS qualified_name,
  active_bytes / POWER(1024,3) AS active_gb,
  row_count,
  active_bytes / NULLIF(row_count, 0) AS bytes_per_row
FROM SNOWFLAKE.ACCOUNT_USAGE.TABLE_STORAGE_METRICS
WHERE deleted = FALSE
  AND row_count > 0
ORDER BY bytes_per_row DESC
LIMIT 50;
```

### M-4.7 — Re-Clustering Churn

```sql
SELECT
  database_name || '.' || schema_name || '.' || table_name AS qualified_name,
  DATE_TRUNC('day', start_time) AS day,
  SUM(credits_used) AS credits,
  SUM(num_bytes_reclustered) / POWER(1024,3) AS gb_reclustered,
  SUM(num_rows_reclustered) AS rows_reclustered
FROM SNOWFLAKE.ACCOUNT_USAGE.AUTOMATIC_CLUSTERING_HISTORY
WHERE start_time >= :dt_from
GROUP BY 1, 2
HAVING SUM(credits_used) > 1
ORDER BY day DESC, credits DESC;
```

---

## §5. Pipeline / Ingestion Queries

### M-5.1 / M-5.2 / M-5.3 — Snowpipe Throughput, Failures, Volume

```sql
SELECT
  pipe_name,
  DATE_TRUNC('hour', start_time) AS hr,
  SUM(files_inserted)  AS files,
  SUM(bytes_inserted)  / POWER(1024,3) AS gb,
  SUM(credits_used)    AS credits
FROM SNOWFLAKE.ACCOUNT_USAGE.PIPE_USAGE_HISTORY
WHERE start_time >= :dt_from
GROUP BY 1, 2
ORDER BY hr DESC, gb DESC;

-- Failed COPY loads with sample error
SELECT
  pipe_catalog_name, pipe_schema_name, pipe_name,
  file_name, status, first_error_message, last_load_time
FROM SNOWFLAKE.ACCOUNT_USAGE.COPY_HISTORY
WHERE last_load_time >= :dt_from
  AND status NOT IN ('Loaded', 'Load in progress')
ORDER BY last_load_time DESC
LIMIT 200;

-- Hourly load volume per pipe
SELECT
  pipe_name,
  DATE_TRUNC('hour', last_load_time) AS hr,
  COUNT(*) AS files_loaded,
  SUM(row_count) AS rows,
  SUM(file_size) / POWER(1024,3) AS gb
FROM SNOWFLAKE.ACCOUNT_USAGE.COPY_HISTORY
WHERE last_load_time >= :dt_from
  AND status = 'Loaded'
GROUP BY 1, 2;
```

### M-5.4 — Stream Lag

**Approach:** Snowflake doesn't expose stream lag in `ACCOUNT_USAGE`. Probe via `SYSTEM$STREAM_HAS_DATA` and `SYSTEM$STREAM_GET_TABLE_TIMESTAMP`.

```sql
-- Per-stream lag (run on demand; capture into a custom monitoring table)
SELECT
  stream_catalog || '.' || stream_schema || '.' || stream_name AS stream_name,
  SYSTEM$STREAM_HAS_DATA(stream_catalog || '.' || stream_schema || '.' || stream_name) AS has_data,
  TIMESTAMPDIFF(minute,
    TO_TIMESTAMP(SYSTEM$STREAM_GET_TABLE_TIMESTAMP(stream_catalog || '.' || stream_schema || '.' || stream_name)),
    CURRENT_TIMESTAMP()) AS lag_minutes,
  stream_type, mode, table_name AS source_table
FROM SNOWFLAKE.ACCOUNT_USAGE.STREAMS
WHERE deleted IS NULL;
```

### M-5.5 / M-5.6 — Task Run History & DAG State

```sql
-- Task outcomes per day
SELECT
  database_name || '.' || schema_name || '.' || name AS task_name,
  DATE_TRUNC('day', scheduled_time) AS day,
  state,
  COUNT(*) AS runs,
  AVG(DATEDIFF(second, query_start_time, completed_time)) AS avg_dur_sec,
  APPROX_PERCENTILE(DATEDIFF(second, query_start_time, completed_time), 0.95) AS p95_dur_sec
FROM SNOWFLAKE.ACCOUNT_USAGE.TASK_HISTORY
WHERE scheduled_time >= :dt_from
GROUP BY 1, 2, 3
ORDER BY day DESC;

-- DAG state (recent root-task failures cascading)
WITH recent AS (
  SELECT * FROM SNOWFLAKE.ACCOUNT_USAGE.TASK_HISTORY
  WHERE scheduled_time >= DATEADD(day, -1, CURRENT_TIMESTAMP())
)
SELECT root_task_id,
       COUNT(*) AS task_count,
       COUNT_IF(state = 'FAILED') AS failed,
       COUNT_IF(state = 'SKIPPED') AS skipped,
       COUNT_IF(state = 'SUCCEEDED') AS succeeded,
       ARRAY_AGG(DISTINCT name) AS tasks_in_dag
FROM recent
GROUP BY 1
HAVING failed > 0 OR skipped > 0;
```

### M-5.7 — Dynamic Table Refresh Lag & Cost

```sql
SELECT
  qualified_name AS dt_name,
  DATE_TRUNC('hour', refresh_start_time) AS hr,
  AVG(target_lag_sec)                                     AS target_lag_sec,
  AVG(DATEDIFF(second, data_timestamp, refresh_end_time)) AS actual_lag_sec,
  SUM(refresh_action = 'NO_DATA')::int                    AS skipped,
  COUNT(*)                                                AS refreshes
FROM SNOWFLAKE.ACCOUNT_USAGE.DYNAMIC_TABLE_REFRESH_HISTORY
WHERE refresh_start_time >= :dt_from
GROUP BY 1, 2
ORDER BY hr DESC;
```

---

## §6. Users & Sessions Queries

### M-6.1 — DAU / WAU / MAU

```sql
SELECT
  CURRENT_DATE                                                                    AS as_of,
  COUNT(DISTINCT IFF(event_timestamp >= DATEADD(day, -1, CURRENT_TIMESTAMP()),  user_name, NULL)) AS dau,
  COUNT(DISTINCT IFF(event_timestamp >= DATEADD(day, -7, CURRENT_TIMESTAMP()),  user_name, NULL)) AS wau,
  COUNT(DISTINCT IFF(event_timestamp >= DATEADD(day, -30, CURRENT_TIMESTAMP()), user_name, NULL)) AS mau
FROM SNOWFLAKE.ACCOUNT_USAGE.LOGIN_HISTORY
WHERE is_success = 'YES'
  AND event_timestamp >= DATEADD(day, -30, CURRENT_TIMESTAMP());
```

### M-6.2 — Failed Logins, Locks, MFA Failures

```sql
SELECT
  DATE_TRUNC('hour', event_timestamp) AS hr,
  user_name, client_ip,
  error_code, error_message,
  COUNT(*) AS failures
FROM SNOWFLAKE.ACCOUNT_USAGE.LOGIN_HISTORY
WHERE event_timestamp >= :dt_from
  AND is_success = 'NO'
GROUP BY 1, 2, 3, 4, 5
ORDER BY hr DESC, failures DESC;

-- Burst detection (>10 failures from one IP in 5 minutes)
WITH bursts AS (
  SELECT
    client_ip,
    time_slice(event_timestamp, 5, 'minute') AS bucket,
    COUNT(*) AS failures
  FROM SNOWFLAKE.ACCOUNT_USAGE.LOGIN_HISTORY
  WHERE event_timestamp >= DATEADD(hour, -24, CURRENT_TIMESTAMP())
    AND is_success = 'NO'
  GROUP BY 1, 2
)
SELECT * FROM bursts WHERE failures > 10 ORDER BY bucket DESC;
```

### M-6.3 — Login by Geography / Client / IP

```sql
SELECT
  reported_client_type AS client,
  client_ip,
  COUNT(*)                                AS attempts,
  COUNT_IF(is_success = 'YES')            AS successes,
  COUNT_IF(is_success = 'NO')             AS failures,
  COUNT(DISTINCT user_name)               AS users
FROM SNOWFLAKE.ACCOUNT_USAGE.LOGIN_HISTORY
WHERE event_timestamp >= :dt_from
GROUP BY 1, 2
ORDER BY attempts DESC
LIMIT 100;
```

### M-6.4 — Sessions per User; Long-Idle Sessions

Real-time view of sessions requires `SHOW SESSIONS` (real-time) or `INFORMATION_SCHEMA`.
Historical: `ACCOUNT_USAGE.SESSIONS`.

```sql
-- Long-idle sessions (last hour activity)
SELECT s.session_id, s.user_name, s.created_on,
       DATEDIFF(minute, MAX(q.start_time), CURRENT_TIMESTAMP()) AS idle_minutes,
       MAX(q.start_time) AS last_query
FROM SNOWFLAKE.ACCOUNT_USAGE.SESSIONS s
LEFT JOIN SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY q ON q.session_id = s.session_id
WHERE s.created_on >= DATEADD(day, -1, CURRENT_TIMESTAMP())
GROUP BY 1, 2, 3
HAVING idle_minutes > 60
ORDER BY idle_minutes DESC;
```

### M-6.5 — Top Users by Credits / Queries / Bytes

```sql
SELECT user_name,
       COUNT(*) AS queries,
       SUM(bytes_scanned) / POWER(1024,4) AS tb_scanned,
       SUM(credits_attributed)            AS credits,
       SUM(cost_attributed_usd)           AS usd
FROM   MONITORING_RO.V_QUERY_COST
WHERE  start_time >= :dt_from
GROUP  BY 1
ORDER  BY usd DESC
LIMIT  50;
```

### M-6.6 — Service vs Human User Split

**Approach:** Naming convention or role tagging. Adapt the heuristic.

```sql
SELECT
  CASE
    WHEN user_name ILIKE '%_svc' OR user_name ILIKE '%_service'
      OR user_name ILIKE 'svc_%' OR user_name ILIKE '%_etl'
      OR user_name ILIKE '%_runner' OR user_name ILIKE '%_bot' THEN 'service'
    ELSE 'human'
  END AS user_type,
  COUNT(DISTINCT user_name) AS users,
  SUM(cost_attributed_usd)  AS usd
FROM MONITORING_RO.V_QUERY_COST
WHERE start_time >= :dt_from
GROUP BY 1;
```

---

## §7. Security & Governance Queries

### M-7.1 — Privileged-Role Usage

```sql
SELECT
  user_name,
  role_name,
  COUNT(*) AS queries,
  MIN(start_time) AS first_seen,
  MAX(start_time) AS last_seen
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE role_name IN ('ACCOUNTADMIN','SECURITYADMIN','ORGADMIN')
  AND start_time >= :dt_from
GROUP BY 1, 2
ORDER BY queries DESC;
```

### M-7.2 — Role Grant Changes

```sql
SELECT start_time, user_name, role_name, query_text
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from
  AND execution_status = 'SUCCESS'
  AND (query_text ILIKE 'GRANT%TO ROLE%'
    OR query_text ILIKE 'REVOKE%FROM ROLE%'
    OR query_text ILIKE 'GRANT OWNERSHIP%'
    OR query_text ILIKE 'GRANT%TO USER%')
ORDER BY start_time DESC
LIMIT 200;
```

### M-7.3 — Sensitive-Column Access

**Approach:** Use `ACCESS_HISTORY.OBJECTS_ACCESSED` (columns) joined to `TAG_REFERENCES`.

```sql
WITH tagged_columns AS (
  SELECT object_database, object_schema, object_name AS table_name, column_name
  FROM SNOWFLAKE.ACCOUNT_USAGE.TAG_REFERENCES
  WHERE tag_name IN ('PII','PHI','SENSITIVE')
    AND domain = 'COLUMN'
),
column_access AS (
  SELECT
    ah.user_name,
    ah.query_start_time,
    ah.query_id,
    obj.value:objectName::string  AS table_name,
    col.value:columnName::string  AS column_name
  FROM SNOWFLAKE.ACCOUNT_USAGE.ACCESS_HISTORY ah,
       LATERAL FLATTEN(input => ah.direct_objects_accessed) obj,
       LATERAL FLATTEN(input => obj.value:columns) col
  WHERE ah.query_start_time >= :dt_from
)
SELECT ca.user_name, ca.table_name, ca.column_name,
       COUNT(*) AS access_count
FROM   column_access ca
JOIN   tagged_columns tc
  ON   UPPER(ca.table_name) = UPPER(tc.object_database || '.' || tc.object_schema || '.' || tc.table_name)
  AND  UPPER(ca.column_name) = UPPER(tc.column_name)
GROUP  BY 1, 2, 3
ORDER  BY access_count DESC;
```

### M-7.4 — Masking & Row-Access Policy References

```sql
SELECT
  policy_name, policy_kind,
  ref_database_name || '.' || ref_schema_name || '.' || ref_entity_name AS protected_object,
  ref_column_name,
  policy_status
FROM SNOWFLAKE.ACCOUNT_USAGE.POLICY_REFERENCES
WHERE policy_kind IN ('MASKING_POLICY','ROW_ACCESS_POLICY')
ORDER BY policy_kind, policy_name;
```

### M-7.5 — Network Policy Violations

```sql
SELECT
  event_timestamp, user_name, client_ip, error_code, error_message
FROM SNOWFLAKE.ACCOUNT_USAGE.LOGIN_HISTORY
WHERE event_timestamp >= :dt_from
  AND (error_code IN ('390422','390423','390424')      -- network policy / IP block
       OR error_message ILIKE '%network policy%')
ORDER BY event_timestamp DESC;
```

### M-7.6 — Unmanaged Accounts

```sql
WITH last_login AS (
  SELECT user_name, MAX(event_timestamp) AS last_login
  FROM SNOWFLAKE.ACCOUNT_USAGE.LOGIN_HISTORY
  WHERE is_success = 'YES'
  GROUP BY 1
)
SELECT
  u.name, u.disabled, u.has_password,
  u.email, u.last_success_login,
  u.ext_authn_duo, u.must_change_password,
  l.last_login,
  CASE
    WHEN u.disabled THEN 'disabled'
    WHEN l.last_login IS NULL THEN 'never_logged_in'
    WHEN l.last_login < DATEADD(day, -60, CURRENT_TIMESTAMP()) THEN 'stale_60d'
    WHEN u.has_password = 'true' AND u.ext_authn_duo = 'false' THEN 'no_mfa'
    ELSE 'ok'
  END AS finding
FROM   SNOWFLAKE.ACCOUNT_USAGE.USERS u
LEFT   JOIN last_login l ON l.user_name = u.name
WHERE  u.deleted_on IS NULL
ORDER  BY finding;
```

### M-7.7 — Outbound Shares & Consumers

```sql
SHOW SHARES;

SELECT "name", "kind", "owner", "to", "created_on"
FROM TABLE(RESULT_SCAN(LAST_QUERY_ID()))
WHERE "kind" = 'OUTBOUND';

-- Cross-region data egress per consumer (proxy)
SELECT target_cloud, target_region,
       SUM(bytes_transferred) / POWER(1024,3) AS gb
FROM SNOWFLAKE.ACCOUNT_USAGE.DATA_TRANSFER_HISTORY
WHERE start_time >= :dt_from
  AND transfer_type = 'CROSS_REGION_DATA_TRANSFER'
GROUP BY 1, 2;
```

---

## §8. Optimization-Feature ROI Queries

### M-8.1 — Materialized View ROI

```sql
WITH refresh_cost AS (
  SELECT database_name || '.' || schema_name || '.' || table_name AS mv,
         SUM(credits_used) AS refresh_credits
  FROM SNOWFLAKE.ACCOUNT_USAGE.MATERIALIZED_VIEW_REFRESH_HISTORY
  WHERE start_time >= :dt_from
  GROUP BY 1
),
mv_usage AS (
  SELECT obj.value:objectName::string AS mv,
         COUNT(*) AS uses
  FROM   SNOWFLAKE.ACCOUNT_USAGE.ACCESS_HISTORY ah,
         LATERAL FLATTEN(input => ah.base_objects_accessed) obj
  WHERE  ah.query_start_time >= :dt_from
    AND  obj.value:objectDomain::string = 'Materialized view'
  GROUP  BY 1
)
SELECT rc.mv,
       rc.refresh_credits,
       rc.refresh_credits * MONITORING_RO.CREDIT_RATE() AS refresh_usd,
       COALESCE(u.uses, 0) AS query_uses,
       CASE
         WHEN COALESCE(u.uses, 0) = 0 THEN 'DROP (unused)'
         WHEN u.uses < 100 AND rc.refresh_credits > 50 THEN 'REVIEW (low use, high refresh)'
         ELSE 'KEEP'
       END AS verdict
FROM   refresh_cost rc
LEFT   JOIN mv_usage u USING (mv)
ORDER  BY refresh_credits DESC;
```

### M-8.2 — Search Optimization ROI

```sql
WITH sos_cost AS (
  SELECT database_name || '.' || schema_name || '.' || table_name AS table_name,
         SUM(credits_used) AS sos_credits
  FROM SNOWFLAKE.ACCOUNT_USAGE.SEARCH_OPTIMIZATION_HISTORY
  WHERE start_time >= :dt_from
  GROUP BY 1
),
-- Point lookups: queries scanning < 1% partitions of large tables
lookups AS (
  SELECT obj.value:objectName::string AS table_name,
         COUNT(*) AS point_lookups
  FROM   SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY q,
         LATERAL FLATTEN(input => PARSE_JSON(NULL)) obj  -- replace with ACCESS_HISTORY join in prod
  WHERE  q.start_time >= :dt_from
    AND  q.partitions_scanned / NULLIF(q.partitions_total, 0) < 0.01
    AND  q.partitions_total > 1000
  GROUP  BY 1
)
SELECT sc.table_name, sc.sos_credits,
       sc.sos_credits * MONITORING_RO.CREDIT_RATE() AS sos_usd,
       COALESCE(l.point_lookups, 0) AS point_lookups,
       CASE
         WHEN l.point_lookups IS NULL OR l.point_lookups < 10 THEN 'DISABLE'
         WHEN sc.sos_credits / NULLIF(l.point_lookups, 0) > 1 THEN 'REVIEW'
         ELSE 'KEEP'
       END AS verdict
FROM sos_cost sc
LEFT JOIN lookups l USING (table_name)
ORDER BY sc.sos_credits DESC;
```

### M-8.3 — Auto-Clustering ROI

```sql
-- Combine clustering cost with downstream pruning effectiveness on the same table
WITH cluster_cost AS (
  SELECT database_name || '.' || schema_name || '.' || table_name AS table_name,
         SUM(credits_used) AS cluster_credits
  FROM SNOWFLAKE.ACCOUNT_USAGE.AUTOMATIC_CLUSTERING_HISTORY
  WHERE start_time >= DATEADD(day, -14, CURRENT_TIMESTAMP())
  GROUP BY 1
),
pruning AS (
  SELECT obj.value:objectName::string AS table_name,
         AVG(q.partitions_scanned / NULLIF(q.partitions_total,0)) AS avg_scan_ratio
  FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY q
  JOIN SNOWFLAKE.ACCOUNT_USAGE.ACCESS_HISTORY ah ON ah.query_id = q.query_id,
       LATERAL FLATTEN(input => ah.direct_objects_accessed) obj
  WHERE q.start_time >= DATEADD(day, -14, CURRENT_TIMESTAMP())
    AND q.partitions_total > 1000
  GROUP BY 1
)
SELECT cc.table_name, cc.cluster_credits,
       p.avg_scan_ratio,
       CASE
         WHEN p.avg_scan_ratio > 0.5 THEN 'BAD CLUSTER KEY (low pruning despite cost)'
         WHEN p.avg_scan_ratio < 0.1 THEN 'GOOD (clustering pays off)'
         ELSE 'OK'
       END AS verdict
FROM cluster_cost cc
LEFT JOIN pruning p USING (table_name)
ORDER BY cluster_credits DESC;
```

### M-8.4 — Query Acceleration Service Usage

```sql
SELECT
  warehouse_name,
  COUNT(*)                                       AS queries,
  SUM(credits_used)                              AS qas_credits,
  AVG(eligible_query_acceleration_time)          AS avg_eligible_ms,
  AVG(query_acceleration_upper_limit_scale_factor) AS avg_scale_factor
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_ACCELERATION_HISTORY
WHERE start_time >= :dt_from
GROUP BY 1
ORDER BY qas_credits DESC;

-- Eligible queries not yet using QAS
SELECT query_id, user_name, warehouse_name,
       LEFT(query_text, 200) AS sample,
       total_elapsed_time/1000 AS elapsed_sec
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from
  AND query_acceleration_bytes_scanned > 0
ORDER BY total_elapsed_time DESC
LIMIT 50;
```

### M-8.5 — Account-Wide Cache Reuse % → see M-3.10

---

## §9. Replication & DR Queries

### M-9.1 — Replication Lag

```sql
SELECT
  database_name,
  DATE_TRUNC('hour', start_time) AS hr,
  MAX(refresh_end_time)                AS last_refresh,
  AVG(DATEDIFF(second, start_time, refresh_end_time)) AS avg_lag_sec,
  MAX(DATEDIFF(second, start_time, refresh_end_time)) AS max_lag_sec
FROM SNOWFLAKE.ACCOUNT_USAGE.REPLICATION_GROUP_REFRESH_HISTORY
WHERE start_time >= :dt_from
GROUP BY 1, 2
ORDER BY hr DESC;
```

### M-9.2 — Replication Credits

```sql
SELECT
  database_name,
  DATE_TRUNC('day', start_time) AS day,
  SUM(credits_used) AS credits,
  SUM(bytes_transferred) / POWER(1024,4) AS tb
FROM SNOWFLAKE.ACCOUNT_USAGE.REPLICATION_USAGE_HISTORY
WHERE start_time >= :dt_from
GROUP BY 1, 2
ORDER BY day DESC, credits DESC;
```

### M-9.3 — Failover Events

```sql
SELECT *
FROM SNOWFLAKE.ACCOUNT_USAGE.REPLICATION_GROUP_USAGE_HISTORY
WHERE start_time >= :dt_from
ORDER BY start_time DESC;
```

---

## §10. Real-Time Operations Queries

> All real-time queries use `INFORMATION_SCHEMA` table functions or `SHOW` — **not** `ACCOUNT_USAGE`.

### M-10.1 — Currently Running Queries

```sql
SELECT
  query_id, user_name, role_name, warehouse_name,
  query_type, execution_status,
  DATEDIFF(second, start_time, CURRENT_TIMESTAMP()) AS running_sec,
  LEFT(query_text, 200) AS sample
FROM TABLE(INFORMATION_SCHEMA.QUERY_HISTORY(
        END_TIME_RANGE_START => DATEADD(minute, -10, CURRENT_TIMESTAMP()),
        RESULT_LIMIT => 1000))
WHERE execution_status IN ('RUNNING','QUEUED','BLOCKED','RESUMING_WAREHOUSE')
ORDER BY start_time;
```

### M-10.2 — Queued Queries per Warehouse

```sql
SELECT warehouse_name,
       COUNT_IF(execution_status = 'QUEUED') AS queued,
       COUNT_IF(execution_status = 'RUNNING') AS running
FROM TABLE(INFORMATION_SCHEMA.QUERY_HISTORY(
        END_TIME_RANGE_START => DATEADD(minute, -5, CURRENT_TIMESTAMP()),
        RESULT_LIMIT => 1000))
WHERE warehouse_name IS NOT NULL
GROUP BY 1;
```

### M-10.3 — Warehouse State

```sql
SHOW WAREHOUSES;

SELECT "name", "state", "type", "size",
       "running", "queued", "auto_suspend",
       "cluster_count", "min_cluster_count", "max_cluster_count"
FROM TABLE(RESULT_SCAN(LAST_QUERY_ID()))
ORDER BY "state", "name";
```

### M-10.4 — Active Sessions

```sql
SHOW SESSIONS;
-- Then scan via RESULT_SCAN(LAST_QUERY_ID())
```

### M-10.5 — Active Locks

```sql
SHOW LOCKS;

SELECT "session", "resource", "type", "transaction", "transaction_started_on",
       "acquired_on", "state"
FROM TABLE(RESULT_SCAN(LAST_QUERY_ID()))
WHERE "state" = 'HOLDING' OR "state" = 'WAITING'
ORDER BY "transaction_started_on";
```

---

## §11. Anti-Pattern Library

Each anti-pattern is a one-shot SQL detector. Run hourly; surface in the "Bad Queries" tab.

### AP-1 — Full-Table Scan (no pruning)

```sql
SELECT query_id, user_name, warehouse_name,
       partitions_scanned, partitions_total,
       bytes_scanned / POWER(1024,3) AS gb_scanned,
       LEFT(query_text, 200) AS sample
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from
  AND partitions_scanned / NULLIF(partitions_total, 0) > 0.95
  AND bytes_scanned > POWER(1024, 3)
  AND query_type = 'SELECT'
ORDER BY bytes_scanned DESC;
```

### AP-2 — Cartesian / Exploding Join

```sql
SELECT query_id, user_name, warehouse_name,
       rows_produced, rows_inserted,
       bytes_scanned / POWER(1024,3) AS gb_scanned,
       LEFT(query_text, 200) AS sample
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from
  AND rows_produced > 10 * GREATEST(rows_inserted, 1)
  AND rows_produced > 1e7;
```

### AP-3 — Remote Spillage

```sql
SELECT query_id, user_name, warehouse_name,
       bytes_spilled_to_remote_storage / POWER(1024,3) AS remote_gb,
       LEFT(query_text, 200) AS sample
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from
  AND bytes_spilled_to_remote_storage > 0
ORDER BY bytes_spilled_to_remote_storage DESC;
```

### AP-4 — `SELECT *` on Wide Tables

```sql
WITH wide_tables AS (
  SELECT table_catalog || '.' || table_schema || '.' || table_name AS tbl,
         COUNT(*) AS column_count
  FROM SNOWFLAKE.ACCOUNT_USAGE.COLUMNS
  WHERE deleted IS NULL
  GROUP BY 1 HAVING column_count > 50
)
SELECT query_id, LEFT(query_text, 200) AS sample, bytes_scanned / POWER(1024,3) AS gb
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY q
WHERE start_time >= :dt_from
  AND REGEXP_LIKE(query_text, '(?i)SELECT\\s+\\*\\s+FROM\\s+([\\w.]+)')
  AND EXISTS (
    SELECT 1 FROM wide_tables w
    WHERE q.query_text ILIKE '%' || w.tbl || '%'
  );
```

### AP-5 — Missing `WHERE` on Time-Series Table

```sql
-- Detect by absence of WHERE on the clustering-key table
SELECT query_id, user_name, LEFT(query_text, 300) AS sample
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from
  AND query_type = 'SELECT'
  AND query_text ILIKE '%FROM%events_clickstream%'  -- substitute the time-series tables
  AND NOT REGEXP_LIKE(query_text, '(?i)WHERE[\\s\\S]*event_date');
```

### AP-6 — Long Compile, Short Execute

```sql
SELECT query_id, user_name, compilation_time/1000 AS compile_sec, execution_time/1000 AS exec_sec,
       LEFT(query_text, 200) AS sample
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from
  AND compilation_time > 5000
  AND compilation_time > execution_time
ORDER BY compilation_time DESC;
```

### AP-7 — Repeated Identical Query Without Cache

See M-3.15.

### AP-8 — Statement Timeout Hits

See M-3.13.

### AP-9 — DDL / `SHOW` Storm

```sql
SELECT user_name,
       DATE_TRUNC('hour', start_time) AS hr,
       COUNT(*) AS metadata_queries
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from
  AND (query_type IN ('SHOW','DESCRIBE','USE','GRANT','REVOKE','ALTER_SESSION')
       OR query_text ILIKE 'SHOW %'
       OR query_text ILIKE 'DESCRIBE %')
GROUP BY 1, 2
HAVING metadata_queries > 1000
ORDER BY metadata_queries DESC;
```

### AP-10 — Wrong Join Order (heuristic)

```sql
-- Drill into operator stats per query to find big-side first
SELECT query_id, operator_id, operator_type,
       operator_statistics:rows::number AS rows_in,
       parent_operator_id
FROM TABLE(GET_QUERY_OPERATOR_STATS(:query_id))
WHERE operator_type = 'Join'
ORDER BY rows_in DESC;
```

### AP-11 — `OR` Across Unrelated Columns

```sql
SELECT query_id, LEFT(query_text, 300) AS sample
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from
  AND REGEXP_LIKE(query_text, '(?i)WHERE[\\s\\S]+OR[\\s\\S]+=')
  AND partitions_scanned / NULLIF(partitions_total, 0) > 0.7
  AND partitions_total > 1000;
```

### AP-12 — High-Cardinality `DISTINCT`

```sql
SELECT query_id, LEFT(query_text, 300) AS sample,
       bytes_scanned / POWER(1024,3) AS gb
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from
  AND REGEXP_LIKE(query_text, '(?i)SELECT\\s+DISTINCT')
  AND bytes_scanned > POWER(1024, 3);
```

### AP-13 — `LIMIT` Without `ORDER BY` on Large Scan

```sql
SELECT query_id, LEFT(query_text, 300) AS sample
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from
  AND REGEXP_LIKE(query_text, '(?i)LIMIT\\s+\\d')
  AND NOT REGEXP_LIKE(query_text, '(?i)ORDER\\s+BY')
  AND bytes_scanned > POWER(1024, 3);
```

### AP-14 — Subquery in `SELECT` (per-row)

```sql
SELECT query_id, LEFT(query_text, 300) AS sample
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from
  AND REGEXP_LIKE(query_text, '(?i)SELECT[\\s\\S]+\\(\\s*SELECT[\\s\\S]+FROM[\\s\\S]+\\)[\\s\\S]+FROM');
```

### AP-15 — UDF / JS in `WHERE`

```sql
WITH js_or_python AS (
  SELECT function_catalog || '.' || function_schema || '.' || function_name AS fn
  FROM SNOWFLAKE.ACCOUNT_USAGE.FUNCTIONS
  WHERE function_language IN ('JAVASCRIPT','PYTHON','JAVA')
    AND deleted IS NULL
)
SELECT q.query_id, LEFT(q.query_text, 300) AS sample
FROM   SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY q
WHERE  q.start_time >= :dt_from
  AND  EXISTS (
    SELECT 1 FROM js_or_python f
    WHERE q.query_text ILIKE '%WHERE%' || f.fn || '(%'
  );
```

---

## §12. Cross-Cutting Executive KPIs

### K-1 — $ per TB Scanned

```sql
SELECT
  SUM(cost_attributed_usd) / NULLIF(SUM(bytes_scanned) / POWER(1024,4), 0) AS usd_per_tb
FROM MONITORING_RO.V_QUERY_COST
WHERE start_time >= :dt_from;
```

### K-2 — $ per Active User

```sql
WITH spend AS (
  SELECT SUM(cost_attributed_usd) AS usd
  FROM MONITORING_RO.V_QUERY_COST
  WHERE start_time >= DATEADD(day, -1, CURRENT_TIMESTAMP())
),
dau AS (
  SELECT COUNT(DISTINCT user_name) AS users
  FROM SNOWFLAKE.ACCOUNT_USAGE.LOGIN_HISTORY
  WHERE is_success = 'YES'
    AND event_timestamp >= DATEADD(day, -1, CURRENT_TIMESTAMP())
)
SELECT s.usd / NULLIF(d.users, 0) AS usd_per_active_user
FROM spend s, dau d;
```

### K-3 — Top-10 Query Concentration

```sql
WITH ranked AS (
  SELECT query_parameterized_hash, SUM(cost_attributed_usd) AS usd,
         ROW_NUMBER() OVER (ORDER BY SUM(cost_attributed_usd) DESC) AS rn
  FROM MONITORING_RO.V_QUERY_COST
  WHERE start_time >= :dt_from
  GROUP BY 1
)
SELECT
  SUM(IFF(rn <= 10, usd, 0)) / NULLIF(SUM(usd), 0) AS pct_top10
FROM ranked;
```

### K-4 — % Queries with Zero Pruning

```sql
SELECT
  COUNT_IF(partitions_scanned / NULLIF(partitions_total, 0) > 0.95
           AND partitions_total > 100)
  / NULLIF(COUNT_IF(partitions_total > 100), 0) AS full_scan_pct
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from;
```

### K-5 — % Warehouse Time Queued

```sql
SELECT
  SUM(queued_overload_time + queued_provisioning_time)
  / NULLIF(SUM(total_elapsed_time), 0) AS pct_queued
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from
  AND warehouse_name IS NOT NULL;
```

### K-6 — Failed-Query SLO

```sql
SELECT
  COUNT_IF(execution_status = 'FAIL') / NULLIF(COUNT(*), 0) AS fail_rate
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= DATEADD(day, -1, CURRENT_TIMESTAMP());
```

### K-7 — p50/p95/p99 Latency by Query Tag

```sql
SELECT
  COALESCE(NULLIF(query_tag, ''), '<untagged>') AS tag,
  APPROX_PERCENTILE(total_elapsed_time, 0.5)  / 1000 AS p50_sec,
  APPROX_PERCENTILE(total_elapsed_time, 0.95) / 1000 AS p95_sec,
  APPROX_PERCENTILE(total_elapsed_time, 0.99) / 1000 AS p99_sec,
  COUNT(*) AS queries
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= :dt_from
  AND execution_status = 'SUCCESS'
GROUP BY 1
ORDER BY p95_sec DESC;
```

### K-8 — Cloud Services Overage %

→ same as M-2.9.

### K-9 — Storage Growth Rate (MoM)

```sql
WITH s AS (
  SELECT usage_date, (storage_bytes + stage_bytes + failsafe_bytes) AS total_bytes
  FROM SNOWFLAKE.ACCOUNT_USAGE.STORAGE_USAGE
  WHERE usage_date >= DATEADD(day, -60, CURRENT_DATE)
)
SELECT
  AVG(IFF(usage_date >= DATEADD(day, -30, CURRENT_DATE), total_bytes, NULL)) AS avg_now,
  AVG(IFF(usage_date <  DATEADD(day, -30, CURRENT_DATE), total_bytes, NULL)) AS avg_prev,
  (AVG(IFF(usage_date >= DATEADD(day, -30, CURRENT_DATE), total_bytes, NULL))
 - AVG(IFF(usage_date <  DATEADD(day, -30, CURRENT_DATE), total_bytes, NULL)))
  / NULLIF(AVG(IFF(usage_date < DATEADD(day, -30, CURRENT_DATE), total_bytes, NULL)), 0)
  AS mom_growth_pct
FROM s;
```

### K-10 — Active to Fail-Safe Ratio

```sql
SELECT
  SUM(active_bytes) / NULLIF(SUM(time_travel_bytes + failsafe_bytes), 0) AS active_to_overhead_ratio
FROM SNOWFLAKE.ACCOUNT_USAGE.TABLE_STORAGE_METRICS
WHERE deleted = FALSE;
```

---

## §13. Performance Notes & Materialization Strategy

### Why materialize

- `QUERY_HISTORY` and `ACCESS_HISTORY` are huge (billions of rows for active accounts).
- Re-scanning them for every dashboard tile is wasteful and pays Cloud Services billing for repeated metadata work.
- Materialize daily summaries into local tables on `WH_MONITORING`; dashboard queries scan summaries (KB–MB) not history (GB–TB).

### Recommended materialization tables

```sql
CREATE OR REPLACE TABLE MONITORING_RO.MV_DAILY_QUERY_SUMMARY (
  day              DATE,
  warehouse_name   STRING,
  user_name        STRING,
  role_name        STRING,
  query_tag        STRING,
  query_parameterized_hash STRING,
  executions       NUMBER,
  total_elapsed_ms NUMBER,
  total_credits    NUMBER(18,6),
  total_usd        NUMBER(18,6),
  total_bytes_scanned NUMBER,
  total_partitions_scanned NUMBER,
  total_partitions_total NUMBER,
  failures         NUMBER,
  remote_spill_bytes NUMBER,
  local_spill_bytes NUMBER
);

CREATE OR REPLACE TABLE MONITORING_RO.MV_DAILY_WAREHOUSE_SUMMARY (
  day                DATE,
  warehouse_name     STRING,
  credits_compute    NUMBER(18,6),
  credits_cloud_svc  NUMBER(18,6),
  avg_running        NUMBER(8,4),
  avg_queued_load    NUMBER(8,4),
  p95_queue_ms       NUMBER,
  exec_seconds       NUMBER,
  query_count        NUMBER
);

CREATE OR REPLACE TABLE MONITORING_RO.MV_DAILY_STORAGE_SUMMARY (
  day              DATE,
  qualified_name   STRING,
  active_bytes     NUMBER,
  time_travel_bytes NUMBER,
  failsafe_bytes   NUMBER,
  retained_for_clone_bytes NUMBER,
  row_count        NUMBER
);
```

### Refresh schedule

| Table | Refresh | Tool |
|---|---|---|
| MV_DAILY_QUERY_SUMMARY | every 1 h (last 2 h window MERGE) | Snowflake TASK |
| MV_DAILY_WAREHOUSE_SUMMARY | every 1 h | Snowflake TASK |
| MV_DAILY_STORAGE_SUMMARY | every 24 h | Snowflake TASK |

Sample merge for queries (idempotent):

```sql
MERGE INTO MONITORING_RO.MV_DAILY_QUERY_SUMMARY t
USING (
  SELECT
    DATE_TRUNC('day', start_time)::date AS day,
    warehouse_name, user_name, role_name,
    NULLIF(query_tag,'')      AS query_tag,
    query_parameterized_hash,
    COUNT(*)                  AS executions,
    SUM(total_elapsed_time)   AS total_elapsed_ms,
    SUM(credits_attributed)   AS total_credits,
    SUM(cost_attributed_usd)  AS total_usd,
    SUM(bytes_scanned)        AS total_bytes_scanned,
    SUM(partitions_scanned)   AS total_partitions_scanned,
    SUM(partitions_total)     AS total_partitions_total,
    COUNT_IF(execution_status='FAIL') AS failures,
    SUM(bytes_spilled_to_remote_storage) AS remote_spill_bytes,
    SUM(bytes_spilled_to_local_storage)  AS local_spill_bytes
  FROM MONITORING_RO.V_QUERY_COST
  WHERE start_time >= DATEADD(hour, -2, CURRENT_TIMESTAMP())
  GROUP BY 1,2,3,4,5,6
) s
ON t.day = s.day
 AND COALESCE(t.warehouse_name,'')   = COALESCE(s.warehouse_name,'')
 AND COALESCE(t.user_name,'')        = COALESCE(s.user_name,'')
 AND COALESCE(t.role_name,'')        = COALESCE(s.role_name,'')
 AND COALESCE(t.query_tag,'')        = COALESCE(s.query_tag,'')
 AND COALESCE(t.query_parameterized_hash,'') = COALESCE(s.query_parameterized_hash,'')
WHEN MATCHED THEN UPDATE SET
  executions = s.executions,
  total_elapsed_ms = s.total_elapsed_ms,
  total_credits = s.total_credits,
  total_usd = s.total_usd,
  total_bytes_scanned = s.total_bytes_scanned,
  total_partitions_scanned = s.total_partitions_scanned,
  total_partitions_total = s.total_partitions_total,
  failures = s.failures,
  remote_spill_bytes = s.remote_spill_bytes,
  local_spill_bytes = s.local_spill_bytes
WHEN NOT MATCHED THEN INSERT VALUES (
  s.day, s.warehouse_name, s.user_name, s.role_name, s.query_tag, s.query_parameterized_hash,
  s.executions, s.total_elapsed_ms, s.total_credits, s.total_usd,
  s.total_bytes_scanned, s.total_partitions_scanned, s.total_partitions_total,
  s.failures, s.remote_spill_bytes, s.local_spill_bytes
);
```

### Cluster keys for the summary tables

```sql
ALTER TABLE MONITORING_RO.MV_DAILY_QUERY_SUMMARY      CLUSTER BY (day, warehouse_name);
ALTER TABLE MONITORING_RO.MV_DAILY_WAREHOUSE_SUMMARY  CLUSTER BY (day, warehouse_name);
ALTER TABLE MONITORING_RO.MV_DAILY_STORAGE_SUMMARY    CLUSTER BY (day);
```

### Real-time pane caveat

Pillar 10 queries hit `INFORMATION_SCHEMA` table functions. These run **on the user warehouse**, so:
- Always pass a tight time window (`END_TIME_RANGE_START`).
- Always cap `RESULT_LIMIT`.
- Do not call these inside repeated dashboard polling — cache results for 30 s.

### Tag the monitoring queries

Every query the dashboard issues should set a tag so its own load is observable:

```sql
ALTER SESSION SET QUERY_TAG = 'monitoring:dashboard:cost_overview:v1';
```

This way the monitoring stack appears in its own chargeback bucket — important for trust.

---

*End of SQL library. Next milestone: `03-build-plan.md` covering deployment, refresh tasks, dashboard wiring, and roll-out plan.*
