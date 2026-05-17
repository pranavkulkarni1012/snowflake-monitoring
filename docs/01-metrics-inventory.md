# Snowflake Monitoring Dashboard — Metrics Inventory & Specification

> **Status:** Draft v1.0
> **Owner:** Platform / Data Engineering
> **Purpose:** Canonical specification of every metric the Snowflake monitoring dashboard will surface. Every panel built in later phases must trace back to a row in this document. No build work begins until this spec is approved.

---

## Table of Contents

1. [Goals & Non-Goals](#1-goals--non-goals)
2. [Audiences & Use Cases](#2-audiences--use-cases)
3. [Data Sources, Latency & Retention](#3-data-sources-latency--retention)
4. [Access & Grants Required](#4-access--grants-required)
5. [Severity & Alerting Framework](#5-severity--alerting-framework)
6. [The Ten Metric Pillars](#6-the-ten-metric-pillars)
   - [Pillar 1 — Cost & Credit Consumption](#pillar-1--cost--credit-consumption-finops)
   - [Pillar 2 — Warehouse Performance & Right-Sizing](#pillar-2--warehouse-performance--right-sizing)
   - [Pillar 3 — Query Performance & Bad-Query Detection](#pillar-3--query-performance--bad-query-detection)
   - [Pillar 4 — Storage Health](#pillar-4--storage-health)
   - [Pillar 5 — Data Ingestion & Pipeline Health](#pillar-5--data-ingestion--pipeline-health)
   - [Pillar 6 — User, Session & Login Activity](#pillar-6--user-session--login-activity)
   - [Pillar 7 — Security & Governance](#pillar-7--security--governance)
   - [Pillar 8 — Optimization-Feature Effectiveness](#pillar-8--optimization-feature-effectiveness)
   - [Pillar 9 — Replication, DR & Account Health](#pillar-9--replication-dr--account-health)
   - [Pillar 10 — Real-Time Operations Pane](#pillar-10--real-time-operations-pane)
7. [Cross-Cutting Executive KPIs](#7-cross-cutting-executive-kpis)
8. [Anti-Patterns Catalogue (Bad-Query Library)](#8-anti-patterns-catalogue-bad-query-library)
9. [Open Questions](#9-open-questions)
10. [Glossary](#10-glossary)

---

## 1. Goals & Non-Goals

### Goals
- Single source of truth for **cost**, **performance**, **reliability**, and **security** of the Snowflake account.
- Be actionable: every metric must trigger either an alert, an investigation, or an optimization decision.
- Be tiered: executives see headline KPIs; engineers drill into query-level detail.
- Be **change-aware**: highlight week-over-week and month-over-month deltas, not just absolute values.

### Non-Goals
- This dashboard is **not** an APM for downstream BI tools (Looker/Tableau). It stops at the Snowflake boundary.
- It is **not** a replacement for Snowflake's Resource Monitors — it observes them.
- It is **not** a real-time query profiler — drill-downs link out to Snowsight Query Profile UI.

---

## 2. Audiences & Use Cases

| Audience | Primary Pillars | Top Questions Answered |
|---|---|---|
| **FinOps / Finance** | 1, 4, 8 | "Are we tracking to budget? Who owns this spend? Which optimizations have ROI?" |
| **Platform / DBA** | 2, 3, 10 | "Are warehouses sized right? What is queuing? What is broken right now?" |
| **Data Engineering** | 3, 5, 8 | "Which queries / pipelines are slow or failing? Which need rewrites?" |
| **Security / Governance** | 6, 7 | "Who logged in from where? Who touched PII? Are roles drifting?" |
| **Executives** | Executive Strip (§7) | "Is the platform healthy and economical?" |

---

## 3. Data Sources, Latency & Retention

Snowflake exposes monitoring data through three primary mechanisms. Choosing the right one per metric is critical.

| Source | Latency | History | When to use |
|---|---|---|---|
| `SNOWFLAKE.ACCOUNT_USAGE.*` | up to **45 minutes** | **365 days** | Default for historical & cost dashboards. |
| `SNOWFLAKE.ORGANIZATION_USAGE.*` | up to **3 hours** | **365 days** | Multi-account / org-level rollups. |
| `INFORMATION_SCHEMA.*` table functions | **real-time** | **7–14 days** | Live ops pane only (Pillar 10). Higher query cost. |
| `SHOW <object>` commands | real-time | n/a | Current object state (warehouses, sessions, locks). |
| `SYSTEM$` functions / `GET_QUERY_OPERATOR_STATS()` | real-time | per query | Deep dive on individual queries. |

**Implication:** Most panels will use `ACCOUNT_USAGE`; the Real-Time Ops pane (Pillar 10) must use `INFORMATION_SCHEMA` / `SHOW`. The dashboard refresh schedule must be set **per pillar**, not globally.

---

## 4. Access & Grants Required

At minimum the dashboard role needs the **MONITOR** privilege plus read on the SNOWFLAKE database's ACCOUNT_USAGE schema.

```sql
-- Dedicated read-only monitoring role (recommended)
CREATE ROLE IF NOT EXISTS MONITORING_RO;

-- ACCOUNT_USAGE (the big one)
GRANT IMPORTED PRIVILEGES ON DATABASE SNOWFLAKE TO ROLE MONITORING_RO;

-- Warehouse usage / load (no data, just metadata)
GRANT MONITOR USAGE ON ACCOUNT TO ROLE MONITORING_RO;

-- For the real-time pane: each warehouse needs MONITOR
GRANT MONITOR ON WAREHOUSE <each_wh> TO ROLE MONITORING_RO;

-- Optional: needed if surfacing object tags / governance views
GRANT APPLY TAG ON ACCOUNT TO ROLE MONITORING_RO;   -- read-only via IMPORTED PRIVS usually enough

-- A dedicated, small warehouse for the dashboard itself
CREATE WAREHOUSE IF NOT EXISTS WH_MONITORING
  WAREHOUSE_SIZE = XSMALL
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE
  INITIALLY_SUSPENDED = TRUE;
GRANT USAGE ON WAREHOUSE WH_MONITORING TO ROLE MONITORING_RO;
```

> **Note:** ACCOUNTADMIN is *not* required for the dashboard role and should **not** be used. Use a least-privilege monitoring role.

---

## 5. Severity & Alerting Framework

Every alertable metric is tagged with one of:

| Severity | Definition | Channel |
|---|---|---|
| **P1 — Critical** | Active outage, runaway cost, security incident. | Page on-call. |
| **P2 — Warning** | Trending toward a threshold; needs same-day attention. | Slack / email. |
| **P3 — Info** | Optimization opportunity; review in weekly meeting. | Digest. |
| **—** | Informational metric, no alert. | Dashboard only. |

Thresholds are **environment-specific** and listed inline per metric below as defaults; tune after a 2-week baseline.

---

## 6. The Ten Metric Pillars

Each metric below uses this schema:

- **ID** — stable identifier for cross-reference (e.g., `M-1.3`).
- **Metric** — name.
- **Definition** — exact calculation.
- **Source** — view / function.
- **Grain** — natural aggregation unit.
- **Purpose** — why it matters.
- **Action** — what a user should do when this metric moves.
- **Severity** — alert tier.

---

### Pillar 1 — Cost & Credit Consumption (FinOps)

#### `M-1.1` Total Credits & Estimated $ (Day / WTD / MTD / YTD)
- **Definition:** `SUM(CREDITS_USED)` across all services; multiply by effective $/credit rate.
- **Source:** `ACCOUNT_USAGE.METERING_DAILY_HISTORY`, `WAREHOUSE_METERING_HISTORY`.
- **Grain:** Account × day.
- **Purpose:** Headline KPI for finance; compare against contract commitment and burn-down.
- **Action:** If burn-rate projects to exceed commit, escalate to capacity-planning review.
- **Severity:** P2 when projected month-end > 110% of monthly commit.

#### `M-1.2` Credits by Service Category
- **Definition:** Group `METERING_HISTORY` by `SERVICE_TYPE` (`WAREHOUSE_METERING`, `CLOUD_SERVICES`, `AUTO_CLUSTERING`, `MATERIALIZED_VIEW`, `PIPE`, `REPLICATION`, `SEARCH_OPTIMIZATION`, `SERVERLESS_TASK`, `SNOWPIPE_STREAMING`, `WAREHOUSE_LOAD`, `STORAGE`).
- **Source:** `ACCOUNT_USAGE.METERING_HISTORY`.
- **Grain:** Service × hour.
- **Purpose:** Cloud Services is free up to 10% of compute; above that it bills. Serverless features hide outside warehouse bills.
- **Action:** If `cloud_services / warehouse_compute > 10%` sustained → investigate metadata-heavy / micro-query workload.
- **Severity:** P2 on sustained CS overage.

#### `M-1.3` Credits by Warehouse (Top N, Trended)
- **Definition:** `SUM(CREDITS_USED)` per `WAREHOUSE_NAME` per day, ranked.
- **Source:** `ACCOUNT_USAGE.WAREHOUSE_METERING_HISTORY`.
- **Grain:** Warehouse × day.
- **Purpose:** Identify runaway warehouses.
- **Action:** For top movers, pivot to right-sizing recommendation (M-2.7).
- **Severity:** P2 when a warehouse's daily credits > 2× its 14-day median.

#### `M-1.4` Credits by User / Role / Query Tag (Chargeback)
- **Definition:** Apportion warehouse credits to queries by execution time share, then aggregate by `USER_NAME`, `ROLE_NAME`, `QUERY_TAG`.
- **Source:** `QUERY_HISTORY` × `WAREHOUSE_METERING_HISTORY`.
- **Grain:** User/Role/Tag × day.
- **Purpose:** Cost allocation / showback.
- **Action:** Drives departmental chargeback. Requires disciplined `QUERY_TAG` usage upstream (see Open Question §9).
- **Severity:** —

#### `M-1.5` Serverless Feature Credits
- **Definition:** Credits per serverless service tied to the table/pipe they serve.
- **Source:**
  - `PIPE_USAGE_HISTORY` (Snowpipe)
  - `AUTOMATIC_CLUSTERING_HISTORY`
  - `MATERIALIZED_VIEW_REFRESH_HISTORY`
  - `SEARCH_OPTIMIZATION_HISTORY`
  - `REPLICATION_USAGE_HISTORY`
  - `SERVERLESS_TASK_HISTORY`
- **Grain:** Object × day.
- **Purpose:** Serverless costs are invisible in warehouse bills and frequently dominate.
- **Action:** Cross-reference with feature ROI in Pillar 8 — disable when cost > benefit.
- **Severity:** P3.

#### `M-1.6` Storage Cost Breakdown
- **Definition:** Active vs Time Travel vs Fail-safe vs Stage bytes; convert to $ using region storage rate.
- **Source:** `STORAGE_USAGE`, `TABLE_STORAGE_METRICS`, `STAGE_STORAGE_USAGE_HISTORY`.
- **Grain:** Account & table × day.
- **Purpose:** Fail-safe is fixed at 7 days for permanent tables and is not configurable. Tables with high churn pay disproportionately.
- **Action:** Tables where `(time_travel + fail_safe) > active` → candidate for `TRANSIENT` or `TEMPORARY`.
- **Severity:** P3.

#### `M-1.7` Data Transfer / Egress Cost
- **Definition:** Bytes transferred across regions / clouds × egress rate.
- **Source:** `ACCOUNT_USAGE.DATA_TRANSFER_HISTORY`.
- **Grain:** Source × Target × day.
- **Purpose:** Cross-region replication, data shares, and external table reads can silently dominate cost.
- **Action:** Co-locate workloads, prune outbound shares.
- **Severity:** P2 on > 2× WoW spike.

#### `M-1.8` Cost Per Query
- **Definition:** `(query_execution_time_ms / warehouse_active_ms) * warehouse_credits * $/credit`, aggregated by query hash.
- **Source:** `QUERY_HISTORY` × `WAREHOUSE_METERING_HISTORY`.
- **Grain:** Query / query-pattern × day.
- **Purpose:** Unit economics ("$ per dashboard load", "$ per ETL run").
- **Action:** Top-N expensive queries enter tuning backlog.
- **Severity:** —

#### `M-1.9` Idle Warehouse Credits
- **Definition:** Credits billed while `AVG_RUNNING < 0.05` (i.e., warehouse on but doing nothing).
- **Source:** `WAREHOUSE_LOAD_HISTORY` × `WAREHOUSE_METERING_HISTORY`.
- **Grain:** Warehouse × hour.
- **Purpose:** Money burned on running-but-empty compute; signals wrong `AUTO_SUSPEND`.
- **Action:** Lower `AUTO_SUSPEND` (Snowflake bills minimum 60 seconds after resume).
- **Severity:** P3.

#### `M-1.10` Budget vs Actual + 30-Day Forecast
- **Definition:** Linear/seasonal projection of MTD spend vs monthly contract.
- **Source:** `METERING_DAILY_HISTORY` + projection.
- **Grain:** Account × day.
- **Purpose:** Early warning before contract overrun.
- **Action:** Trigger Resource Monitor adjustment.
- **Severity:** P1 at 95% projected; P2 at 80% projected.

#### `M-1.11` Resource Monitor Status & Breach History
- **Definition:** Current quota, used %, suspend triggers fired.
- **Source:** `SHOW RESOURCE MONITORS`, `ACCOUNT_USAGE.RESOURCE_MONITORS` (where available).
- **Grain:** Monitor × day.
- **Purpose:** Confirms guardrails exist and are firing.
- **Action:** Investigate every breach; tune thresholds.
- **Severity:** P1 on breach.

---

### Pillar 2 — Warehouse Performance & Right-Sizing

#### `M-2.1` Warehouse Load Breakdown
- **Definition:** Per warehouse per minute: `AVG_RUNNING`, `AVG_QUEUED_LOAD`, `AVG_QUEUED_PROVISIONING`, `AVG_BLOCKED`.
- **Source:** `ACCOUNT_USAGE.WAREHOUSE_LOAD_HISTORY`.
- **Grain:** Warehouse × minute.
- **Purpose:** Distinguishes under-sized (queue > 0) from over-sized (running ≪ 1).
- **Action:** Drives M-2.7 recommendation.
- **Severity:** P2 if `AVG_QUEUED_LOAD > 1` sustained > 15 min.

#### `M-2.2` Concurrency Saturation
- **Definition:** Observed concurrent queries vs `MAX_CONCURRENCY_LEVEL`.
- **Source:** `QUERY_HISTORY` (count overlapping by warehouse) + `SHOW WAREHOUSES`.
- **Grain:** Warehouse × 5-min bucket.
- **Purpose:** Tune `MAX_CONCURRENCY_LEVEL` and multi-cluster `MIN/MAX`.
- **Action:** If saturation > 90% with queueing → raise `MAX_CONCURRENCY_LEVEL` or scale out.
- **Severity:** P2.

#### `M-2.3` Queue Time Decomposition
- **Definition:** `QUEUED_OVERLOAD_TIME`, `QUEUED_PROVISIONING_TIME`, `QUEUED_REPAIR_TIME` — avg / p95 / max.
- **Source:** `QUERY_HISTORY`.
- **Grain:** Warehouse × hour.
- **Purpose:**
  - Overload queue → not enough compute (scale up/out).
  - Provisioning queue → cluster cold-start (raise `MIN_CLUSTER_COUNT`).
  - Repair queue → Snowflake-internal recovery (track only).
- **Action:** See above per-cause.
- **Severity:** P2 if p95 overload-queue > 30 s.

#### `M-2.4` Auto-Suspend Efficiency
- **Definition:** `effective_execution_seconds / billed_seconds` per warehouse per day.
- **Source:** Derived from `QUERY_HISTORY` (execution time) and `WAREHOUSE_METERING_HISTORY` (billed seconds, with 60-s minimum after resume).
- **Grain:** Warehouse × day.
- **Purpose:** Detects warehouses that resume frequently for short bursts and pay the 60-s minimum repeatedly.
- **Action:** Increase `AUTO_SUSPEND`, or co-locate workload to fewer warehouses.
- **Severity:** P3 if efficiency < 50%.

#### `M-2.5` Multi-Cluster Scaling Events
- **Definition:** Count and timeline of cluster start/stop events.
- **Source:** `ACCOUNT_USAGE.WAREHOUSE_EVENTS_HISTORY`.
- **Grain:** Warehouse × event.
- **Purpose:** Verify elasticity is working; detect thrash (start/stop within < 5 min).
- **Action:** Tune `SCALING_POLICY` (`STANDARD` vs `ECONOMY`) and `MIN_CLUSTER_COUNT`.
- **Severity:** P3 on thrash.

#### `M-2.6` Warehouse Size & Config Churn
- **Definition:** Count of manual ALTER WAREHOUSE actions (resize, auto-suspend change).
- **Source:** `WAREHOUSE_EVENTS_HISTORY`, `QUERY_HISTORY` (DDL).
- **Grain:** Warehouse × day.
- **Purpose:** Manual interventions = automation gap.
- **Action:** Investigate root cause; codify if pattern persists.
- **Severity:** —

#### `M-2.7` Right-Size Recommendation Engine (Derived)
- **Definition:** Per warehouse, recommend size change based on:
  - low `AVG_RUNNING` + low queue → downsize
  - high queue + high running → scale up or add cluster
  - high spillage (M-3.6) → scale up
- **Source:** Composite of M-2.1, M-2.3, M-3.6.
- **Grain:** Warehouse × day (rolling 14-day window).
- **Purpose:** Replaces manual right-sizing reviews.
- **Action:** Reviewed weekly; approved changes applied via IaC.
- **Severity:** P3.

#### `M-2.8` Cache Effectiveness Per Warehouse
- **Definition:** `AVG(PERCENTAGE_SCANNED_FROM_CACHE)` per warehouse.
- **Source:** `QUERY_HISTORY`.
- **Grain:** Warehouse × day.
- **Purpose:** Sudden drops signal cache eviction (warehouse resized/suspended) or upstream invalidation.
- **Action:** Consider consolidating workloads to retain warm cache.
- **Severity:** P3.

#### `M-2.9` Cloud Services / Compute Ratio
- **Definition:** `cloud_services_credits / warehouse_credits` per day.
- **Source:** `METERING_HISTORY`.
- **Grain:** Account × day.
- **Purpose:** Above 10% means billable CS overage; usually caused by thousands of tiny / metadata-only queries.
- **Action:** Investigate top CS consumers (M-3.16).
- **Severity:** P2 when ratio > 10% sustained.

---

### Pillar 3 — Query Performance & Bad-Query Detection

#### `M-3.1` Top N Longest-Running Queries
- **Definition:** `TOTAL_ELAPSED_TIME` ranked descending, with execution / compile / queue split.
- **Source:** `QUERY_HISTORY`.
- **Grain:** Query × day.
- **Purpose:** Tuning backlog.
- **Action:** Open in Snowsight Query Profile; categorize bottleneck.
- **Severity:** P3 for queries > 30 min.

#### `M-3.2` Top N Most Expensive Queries (Credit-Weighted)
- **Definition:** `M-1.8` ranked.
- **Source:** Composite.
- **Grain:** Query × day.
- **Purpose:** The 80/20 — usually 20 queries drive 80% of compute.
- **Action:** Highest-ROI tuning targets.
- **Severity:** —

#### `M-3.3` Most-Executed Query Patterns
- **Definition:** Group by `QUERY_PARAMETERIZED_HASH`; aggregate count × avg-duration = total impact.
- **Source:** `QUERY_HISTORY`.
- **Grain:** Query pattern × day.
- **Purpose:** Frequency × duration matters more than max duration. A 10k×/day fast query may exceed one slow query.
- **Action:** Materialized View / result cache candidate.
- **Severity:** —

#### `M-3.4` Compilation-Time Anomalies
- **Definition:** Queries where `COMPILATION_TIME > 5000 ms` OR `COMPILATION_TIME > EXECUTION_TIME`.
- **Source:** `QUERY_HISTORY`.
- **Grain:** Query × hour.
- **Purpose:** Indicates over-complex query, missing metadata cache, or schema churn.
- **Action:** Simplify joins; check object count; investigate stale GS cache.
- **Severity:** P3.

#### `M-3.5` Partition-Pruning Ratio
- **Definition:** `PARTITIONS_SCANNED / PARTITIONS_TOTAL`. Lower is better.
- **Source:** `QUERY_HISTORY`.
- **Grain:** Query × day; aggregated by table.
- **Purpose:** < 10% pruning → candidate for clustering / search optimization. > 90% → full-scan smell.
- **Action:** Add cluster key, add filter, or Search Optimization.
- **Severity:** P2 on a top-cost query with > 90% scanned.

#### `M-3.6` Spillage (Local & Remote)
- **Definition:** `BYTES_SPILLED_TO_LOCAL_STORAGE`, `BYTES_SPILLED_TO_REMOTE_STORAGE`.
- **Source:** `QUERY_HISTORY`.
- **Grain:** Query × hour.
- **Purpose:** Local spill = warehouse too small. **Remote spill is severe** — order-of-magnitude perf hit.
- **Action:** Scale up warehouse; rewrite query to reduce intermediate result size.
- **Severity:** P1 on remote spill on any production query.

#### `M-3.7` Exploding-Join Detector
- **Definition:** `ROWS_PRODUCED / GREATEST(ROWS_INSERTED, 1)` anomaly OR rows-produced ≫ sum of input rows.
- **Source:** `QUERY_HISTORY` + `GET_QUERY_OPERATOR_STATS()` for drill-down.
- **Grain:** Query.
- **Purpose:** Classic cartesian product or missing join key.
- **Action:** Code review; add join keys; validate cardinality.
- **Severity:** P2.

#### `M-3.8` Full-Scan Queries (No Filter, Large Scan)
- **Definition:** Queries scanning > 10 GB with no `WHERE` (parsed) or pruning ratio = 1.0.
- **Source:** `QUERY_HISTORY` + `QUERY_TEXT` parsing.
- **Grain:** Query × day.
- **Purpose:** Most common cost waste in BI workloads.
- **Action:** Add filter, add cluster key, or move to a Materialized View.
- **Severity:** P2.

#### `M-3.9` `SELECT *` Usage
- **Definition:** `QUERY_TEXT` regex match `SELECT\s+\*\s+FROM`.
- **Source:** `QUERY_HISTORY`.
- **Grain:** Query pattern × day.
- **Purpose:** Defeats columnar pruning.
- **Action:** Code review; rewrite to projected columns.
- **Severity:** P3.

#### `M-3.10` Result-Cache Hit Rate
- **Definition:** Queries where `BYTES_SCANNED = 0` AND `EXECUTION_STATUS = 'SUCCESS'` AND not DDL.
- **Source:** `QUERY_HISTORY`.
- **Grain:** Account / Warehouse × day.
- **Purpose:** Free wins. Sudden drops = cache invalidated by upstream writes; or session settings disabling cache.
- **Action:** Investigate root cause of drop; check `USE_CACHED_RESULT` parameter.
- **Severity:** P3.

#### `M-3.11` Failed Query Rate
- **Definition:** Failed queries / total queries; grouped by `ERROR_CODE`, user, warehouse.
- **Source:** `QUERY_HISTORY`.
- **Grain:** Multiple.
- **Purpose:** Reliability KPI.
- **Action:** Top errors → root-cause queue.
- **Severity:** P2 if > 1% per day.

#### `M-3.12` Cancelled Queries
- **Definition:** `EXECUTION_STATUS = 'CANCELLED'`, split by user-cancelled vs timeout.
- **Source:** `QUERY_HISTORY`.
- **Grain:** User × day.
- **Purpose:** Indicates frustrated users or run-away protections firing.
- **Action:** If user-cancelled high → UX/perf issue. If timeout high → tune query, not timeout.
- **Severity:** P3.

#### `M-3.13` Statement-Timeout Hits
- **Definition:** Queries where `ERROR_MESSAGE LIKE '%Statement reached its statement timeout%'`.
- **Source:** `QUERY_HISTORY`.
- **Grain:** Query × day.
- **Purpose:** Symptom, not solution — tune the query.
- **Action:** Tuning backlog.
- **Severity:** P2.

#### `M-3.14` Data-Skew Detection (Advanced)
- **Definition:** Variance of bytes per partition across operators in the query profile.
- **Source:** `GET_QUERY_OPERATOR_STATS()` per top-cost query.
- **Grain:** Query.
- **Purpose:** Skewed joins kill MPP parallelism.
- **Action:** Rewrite join key or use salting.
- **Severity:** P3.

#### `M-3.15` Recurring Identical Queries (Caching Opportunity)
- **Definition:** High-frequency `QUERY_PARAMETERIZED_HASH` with low cache-hit rate.
- **Source:** `QUERY_HISTORY`.
- **Grain:** Pattern × day.
- **Purpose:** Materialized View or upstream pre-aggregation candidate.
- **Action:** Build MV or pre-aggregate table.
- **Severity:** P3.

#### `M-3.16` Compile-Only / Metadata-Only Queries
- **Definition:** Queries where `EXECUTION_TIME ≈ 0` but `COMPILATION_TIME > 0` (DDL, `SHOW`, `DESCRIBE`).
- **Source:** `QUERY_HISTORY`.
- **Grain:** User × hour.
- **Purpose:** Pure Cloud Services consumers — drive M-2.9.
- **Action:** Often BI tool metadata polling; configure connector caching.
- **Severity:** P3.

---

### Pillar 4 — Storage Health

#### `M-4.1` Storage by DB / Schema / Table (Top N + Growth)
- **Definition:** `ACTIVE_BYTES` ranked; WoW & MoM growth.
- **Source:** `TABLE_STORAGE_METRICS`.
- **Grain:** Table × day.
- **Purpose:** Cost attribution & growth alarms.
- **Action:** Top growers reviewed for retention/partitioning.
- **Severity:** P2 on > 50% WoW growth on top-50 tables.

#### `M-4.2` Active vs Time-Travel vs Fail-Safe per Table
- **Definition:** `ACTIVE_BYTES`, `TIME_TRAVEL_BYTES`, `FAILSAFE_BYTES`, `RETAINED_FOR_CLONE_BYTES`.
- **Source:** `TABLE_STORAGE_METRICS`.
- **Grain:** Table.
- **Purpose:** High-churn tables pay disproportionately.
- **Action:** Convert to `TRANSIENT` (no fail-safe) if business-acceptable.
- **Severity:** P3.

#### `M-4.3` Tables Not Accessed in 90 Days
- **Definition:** Tables present in `TABLES` not appearing in `ACCESS_HISTORY.OBJECTS_ACCESSED` in 90 days.
- **Source:** `ACCESS_HISTORY` × `TABLES`.
- **Grain:** Table.
- **Purpose:** Archive / drop candidates.
- **Action:** Quarterly cleanup review.
- **Severity:** P3.

#### `M-4.4` Clone Storage Delta
- **Definition:** Per `CLONE_GROUP_ID`, sum of `ACTIVE_BYTES` minus original.
- **Source:** `TABLE_STORAGE_METRICS`.
- **Grain:** Clone group.
- **Purpose:** Zero-copy clones grow as mutations diverge.
- **Action:** Drop stale dev clones.
- **Severity:** P3.

#### `M-4.5` Stage Storage
- **Definition:** Bytes per named & user stage.
- **Source:** `STAGE_STORAGE_USAGE_HISTORY`.
- **Grain:** Stage × day.
- **Purpose:** Forgotten staged files.
- **Action:** Add lifecycle policy / cleanup task.
- **Severity:** P3.

#### `M-4.6` Compression Ratio per Table
- **Definition:** `BYTES / (ROW_COUNT × estimated raw row size)`. Comparison vs schema average.
- **Source:** `TABLE_STORAGE_METRICS`.
- **Grain:** Table.
- **Purpose:** Bloat / wrong column types detection.
- **Action:** Review column types (e.g., `VARCHAR` vs typed).
- **Severity:** —

#### `M-4.7` Re-Clustering Churn
- **Definition:** Credits spent on auto-clustering per table per day.
- **Source:** `AUTOMATIC_CLUSTERING_HISTORY`.
- **Grain:** Table × day.
- **Purpose:** Bad cluster key choice causes endless re-clustering.
- **Action:** Review cluster key; consider dropping clustering if no query benefit (cross-ref M-8.3).
- **Severity:** P2 on > 100 credits/day per table.

---

### Pillar 5 — Data Ingestion & Pipeline Health

#### `M-5.1` Snowpipe Throughput & Latency
- **Definition:** Bytes/sec, files/min, end-to-end lag.
- **Source:** `PIPE_USAGE_HISTORY`, `COPY_HISTORY`.
- **Grain:** Pipe × hour.
- **Purpose:** SLA tracking.
- **Action:** Latency spike → check file size (Snowpipe optimal 100–250 MB).
- **Severity:** P1 if lag > pipe SLA.

#### `M-5.2` Failed COPY / Snowpipe Loads
- **Definition:** `COPY_HISTORY.STATUS != 'Loaded'` with error sample.
- **Source:** `COPY_HISTORY`.
- **Grain:** File × event.
- **Purpose:** Pipeline reliability.
- **Action:** Triage by error type; quarantine bad files.
- **Severity:** P1 on > 0 in production pipes.

#### `M-5.3` Load Volume Trends
- **Definition:** Bytes / files / rows loaded per pipe per hour.
- **Source:** `COPY_HISTORY`.
- **Grain:** Pipe × hour.
- **Purpose:** Volume baselining; spot upstream outages (sudden drop).
- **Action:** Investigate anomalies.
- **Severity:** P2 on > 50% deviation from 7-day average.

#### `M-5.4` Stream Lag
- **Definition:** Age of oldest unconsumed offset.
- **Source:** `SYSTEM$STREAM_HAS_DATA` + custom probe table.
- **Grain:** Stream.
- **Purpose:** Detect stalled CDC consumers.
- **Action:** Check consumer task; ensure it runs before stream `DATA_RETENTION_TIME`.
- **Severity:** P1 on > 70% of retention period.

#### `M-5.5` Task Run History
- **Definition:** Success / fail / skipped / cancelled counts; duration p50/p95.
- **Source:** `TASK_HISTORY`, `SERVERLESS_TASK_HISTORY`.
- **Grain:** Task × day.
- **Purpose:** Scheduler health.
- **Action:** Failing tasks → root-cause queue.
- **Severity:** P1 on consecutive failures.

#### `M-5.6` Task DAG State
- **Definition:** Parent/child task graph with last run outcome.
- **Source:** `TASK_HISTORY`.
- **Grain:** Task graph.
- **Purpose:** Find broken root task → cascading skips downstream.
- **Action:** Visualize DAG; alert on root failure.
- **Severity:** P1.

#### `M-5.7` Dynamic Table Refresh Lag & Cost
- **Definition:** `TARGET_LAG` vs actual lag; credits per refresh.
- **Source:** `DYNAMIC_TABLE_REFRESH_HISTORY`.
- **Grain:** Dynamic table × refresh.
- **Purpose:** DT is newer alternative to streams/tasks; track separately.
- **Action:** Lagging DT → increase warehouse size or relax target lag.
- **Severity:** P2 on lag > 2× target.

---

### Pillar 6 — User, Session & Login Activity

#### `M-6.1` Active Users (DAU / WAU / MAU)
- **Source:** `LOGIN_HISTORY`, `SESSIONS`.
- **Purpose:** Platform adoption.
- **Severity:** —

#### `M-6.2` Failed Logins, Locked Accounts, MFA Failures
- **Source:** `LOGIN_HISTORY.IS_SUCCESS = FALSE` with `ERROR_CODE`.
- **Purpose:** Security signal.
- **Action:** Triage every spike; correlate with M-6.3.
- **Severity:** P1 on > 10 failures from a single IP in 5 min.

#### `M-6.3` Login by Geography / Client / IP
- **Source:** `LOGIN_HISTORY`.
- **Purpose:** Detect anomalous source (impossible-travel, new geographies).
- **Action:** Confirm with user; block IP if needed.
- **Severity:** P1 on impossible-travel.

#### `M-6.4` Sessions per User; Long-Idle Sessions
- **Source:** `SESSIONS`.
- **Purpose:** Connection-pool leak detection (BI tool / app misconfig).
- **Severity:** P3 on > 100 sessions per service account.

#### `M-6.5` Top Users by Credits / Queries / Bytes Scanned
- **Source:** `QUERY_HISTORY` × meter.
- **Purpose:** Heavy-hitter identification.
- **Severity:** —

#### `M-6.6` Service-Account vs Human-User Split
- **Source:** `QUERY_HISTORY.USER_NAME` × naming convention or role.
- **Purpose:** Capacity planning; security review.
- **Severity:** —

---

### Pillar 7 — Security & Governance

#### `M-7.1` Privileged-Role Usage
- **Definition:** Logins / queries where role is `ACCOUNTADMIN`, `SECURITYADMIN`, `ORGADMIN`.
- **Source:** `LOGIN_HISTORY` + `QUERY_HISTORY.ROLE_NAME`.
- **Purpose:** Privileged use should be rare & alerted.
- **Action:** Review every session; ensure break-glass procedure.
- **Severity:** P1.

#### `M-7.2` Role Grant Changes & Ownership Transfers
- **Source:** `GRANTS_TO_ROLES` snapshots + DDL in `QUERY_HISTORY`.
- **Purpose:** Audit trail of privilege drift.
- **Severity:** P2.

#### `M-7.3` Sensitive-Column Access
- **Definition:** Columns tagged PII/PHI accessed.
- **Source:** `ACCESS_HISTORY.OBJECTS_ACCESSED.columns` × `TAG_REFERENCES`.
- **Purpose:** Who read PII, when.
- **Action:** Quarterly review with compliance.
- **Severity:** P2.

#### `M-7.4` Masking & Row-Access Policy Hits
- **Source:** `POLICY_REFERENCES`, `ACCESS_HISTORY`.
- **Purpose:** Verify enforcement.
- **Severity:** —

#### `M-7.5` Network Policy Violations
- **Source:** `LOGIN_HISTORY.ERROR_CODE` (390422 etc.).
- **Purpose:** Blocked IP attempts.
- **Severity:** P2.

#### `M-7.6` Unmanaged Accounts
- **Definition:** Users with no role assignment OR inactive 60 days OR no MFA on human users.
- **Source:** `USERS`, `LOGIN_HISTORY`, `GRANTS_TO_USERS`.
- **Purpose:** Attack surface reduction.
- **Severity:** P2.

#### `M-7.7` Outbound Shares & Consumers
- **Source:** `DATA_TRANSFER_HISTORY`, `SHOW SHARES`.
- **Purpose:** Detect unsanctioned data sharing.
- **Severity:** P2 on new share creation.

---

### Pillar 8 — Optimization-Feature Effectiveness

#### `M-8.1` Materialized View Hit Rate vs Refresh Cost
- **Definition:** Queries using MV (plan inspection) / MV refresh credits.
- **Source:** `MATERIALIZED_VIEW_REFRESH_HISTORY` + query plans.
- **Purpose:** Is the MV paying for itself?
- **Action:** Drop unused MVs.
- **Severity:** P3.

#### `M-8.2` Search Optimization ROI
- **Definition:** SOS credits per table vs queries benefiting (point-lookup pruning improvement).
- **Source:** `SEARCH_OPTIMIZATION_HISTORY` + `QUERY_HISTORY` pruning ratios.
- **Purpose:** SOS is often the most expensive feature; must justify.
- **Severity:** P2 on cost > benefit.

#### `M-8.3` Auto-Clustering ROI
- **Definition:** Auto-clustering credits per table vs pruning ratio improvement on top queries.
- **Source:** `AUTOMATIC_CLUSTERING_HISTORY` + M-3.5.
- **Purpose:** Bad cluster keys → endless reclustering with no perf gain.
- **Action:** Disable; choose different key.
- **Severity:** P2.

#### `M-8.4` Query Acceleration Service Eligibility & Usage
- **Source:** `QUERY_ACCELERATION_ELIGIBLE`, `QUERY_ACCELERATION_HISTORY`.
- **Purpose:** Identify queries QAS could help that don't yet use it.
- **Severity:** P3.

#### `M-8.5` Account-Wide Result Cache Reuse %
- **Source:** Aggregated M-3.10.
- **Purpose:** Architectural signal.
- **Severity:** —

---

### Pillar 9 — Replication, DR & Account Health

#### `M-9.1` Replication Lag & Last-Refresh
- **Source:** `REPLICATION_USAGE_HISTORY`, `REPLICATION_GROUP_REFRESH_HISTORY`.
- **Purpose:** RPO compliance.
- **Severity:** P1 if lag > RPO target.

#### `M-9.2` Replication Credits
- **Source:** `REPLICATION_USAGE_HISTORY`.
- **Purpose:** DR cost transparency.
- **Severity:** P3.

#### `M-9.3` Failover / Failback Events
- **Source:** `REPLICATION_GROUP_USAGE_HISTORY`.
- **Purpose:** DR drill audit.
- **Severity:** —

#### `M-9.4` Account Edition / Region / Contract Header
- **Source:** Static config.
- **Purpose:** Contextual header on every dashboard page.
- **Severity:** —

---

### Pillar 10 — Real-Time Operations Pane

> All metrics here use **real-time** sources, not `ACCOUNT_USAGE`. Refresh on demand or every 30–60 s.

#### `M-10.1` Currently Running Queries
- **Source:** `INFORMATION_SCHEMA.QUERY_HISTORY` table function.
- **Purpose:** NOC view.
- **Severity:** —

#### `M-10.2` Currently Queued Queries per Warehouse
- **Source:** Same.
- **Purpose:** Live triage.
- **Severity:** P2 on sustained queue.

#### `M-10.3` Warehouse State (started / suspended / resuming)
- **Source:** `SHOW WAREHOUSES`.
- **Purpose:** Live ops.
- **Severity:** —

#### `M-10.4` Active Sessions
- **Source:** `SHOW SESSIONS`.
- **Purpose:** Live ops.
- **Severity:** —

#### `M-10.5` Active Locks / Blocked Transactions
- **Source:** `SHOW LOCKS`.
- **Purpose:** Deadlock detection.
- **Action:** Identify holder; coordinate cancel.
- **Severity:** P1 on > 60-s lock wait.

---

## 7. Cross-Cutting Executive KPIs

The "executive strip" at the top of the landing page. Single-number tiles with trend sparklines.

| ID | KPI | Definition | Why It Matters |
|---|---|---|---|
| `K-1` | **$ per TB scanned** | $ ÷ TB | Efficiency trend independent of volume. |
| `K-2` | **$ per active user** | $ ÷ DAU | Unit economics. |
| `K-3` | **Top-10 query concentration** | % of credits in top-10 query patterns | If > 60% → tuning is high-leverage. |
| `K-4` | **% queries with zero pruning** | full-scan ratio | Data-modeling debt indicator. |
| `K-5` | **% warehouse time queued** | account-wide queue ratio | Capacity stress indicator. |
| `K-6` | **Failed-query SLO** | failed ÷ total | Reliability headline. Target < 1%. |
| `K-7` | **p50 / p95 / p99 query latency by workload tag** | by `QUERY_TAG` | User-experience headline. |
| `K-8` | **Cloud Services overage %** | CS ÷ compute | Quick health check for micro-query anti-patterns. |
| `K-9` | **Storage growth rate (MoM)** | % change | Capacity & cost planning. |
| `K-10` | **Active-to-fail-safe ratio (account)** | active ÷ (TT + FS) | Storage efficiency. |

---

## 8. Anti-Patterns Catalogue (Bad-Query Library)

These are the specific query shapes the dashboard's "Bad Queries" tab will detect and rank. Each has a detection rule, a remediation hint, and an example.

| # | Pattern | Detection | Remediation |
|---|---|---|---|
| **AP-1** | Full-table scan | `partitions_scanned / partitions_total > 0.95` AND `bytes_scanned > 1 GB` | Add filter, add cluster key, MV. |
| **AP-2** | Cartesian / exploding join | `rows_produced > 10× sum(input_rows)` | Add join key; review cardinality. |
| **AP-3** | Remote spillage | `bytes_spilled_to_remote_storage > 0` | Larger warehouse; reduce intermediate. |
| **AP-4** | `SELECT *` on wide table | regex match + > 50 columns in target | Project required columns only. |
| **AP-5** | Missing `WHERE` on time-series table | text parse: no `WHERE` on table with cluster key on time | Add time filter. |
| **AP-6** | Long compile, short execute | `compile > 5s` AND `compile > execute` | Simplify; check GS load; investigate object explosion. |
| **AP-7** | Repeated identical query without cache | high frequency + cache hit = 0 | Enable caching; build MV. |
| **AP-8** | Statement timeout hits | error code 604 | Tune, do not raise timeout. |
| **AP-9** | DDL/SHOW storm | > 1000 metadata queries / hour / user | BI tool config; turn on connector cache. |
| **AP-10** | Wrong join order (small driving large via NL) | operator stats: row blow-up at join | Hint with `/*+ join_order */` or rewrite. |
| **AP-11** | `OR` across unrelated columns | text parse | Rewrite to `UNION ALL` for pruning. |
| **AP-12** | High-cardinality `DISTINCT` | operator stats: large hash | Pre-aggregate; approx functions. |
| **AP-13** | `LIMIT` without `ORDER BY` on huge scan | text parse | Push down filter; use `SAMPLE`. |
| **AP-14** | Subquery in `SELECT` per row | text parse | Convert to JOIN. |
| **AP-15** | UDF / JS function in WHERE | text parse + UDF lang | Inline or pre-compute. |

---

## 9. Open Questions

These must be resolved before the build phase. Each blocks specific pillars.

| # | Question | Blocks | Default if unanswered |
|---|---|---|---|
| **Q-1** | Where will the dashboard render? (SiS / Snowsight / Grafana / Streamlit-external / Power BI) | All | Streamlit in Snowflake (least infra). |
| **Q-2** | Primary audience for v1? | Pillar prioritization | FinOps + Platform. |
| **Q-3** | Required latency per pillar? | Refresh strategy | Daily for cost/storage; hourly for queries; live for Pillar 10. |
| **Q-4** | Is `QUERY_TAG` discipline in place? | M-1.4 chargeback | If no, defer chargeback by tag; allocate by role only. |
| **Q-5** | $/credit rate per edition & contract terms? | All $ KPIs | Use list price as placeholder; flag for finance review. |
| **Q-6** | Object-tagging (PII/PHI) in place? | M-7.3 | If no, defer sensitive-column access; track raw access only. |
| **Q-7** | Multi-account or single account? | All — switches to `ORGANIZATION_USAGE` | Assume single account. |
| **Q-8** | Alert delivery channel? (Slack / PagerDuty / email) | Alerting | Email digest for v1. |
| **Q-9** | Retention beyond Snowflake's 365 days? | Long-term storage of metrics | Materialize into local tables monthly. |
| **Q-10** | Existing tooling (Select.dev, Capital One Slingshot, dbt artifacts, internal)? | Build vs buy | Assume greenfield. |

---

## 10. Glossary

- **Account Usage** — `SNOWFLAKE.ACCOUNT_USAGE` schema; primary source for historical monitoring data. ~45-min latency, 365-day retention.
- **Cloud Services** — Snowflake layer that handles metadata, optimization, and query compilation. Billed only above 10% of daily compute.
- **Cluster Key** — Columns Snowflake uses to organize micro-partitions; affects pruning.
- **Fail-Safe** — Non-configurable 7-day Snowflake-managed recovery period after Time Travel expires for permanent tables.
- **Micro-Partition** — Snowflake's columnar storage unit (~16 MB compressed).
- **MV** — Materialized View.
- **`QUERY_PARAMETERIZED_HASH`** — Hash of query text with literals stripped; groups "the same query with different parameters."
- **Resource Monitor** — Snowflake object enforcing credit quotas; can notify or suspend warehouses.
- **Result Cache** — 24-hour cache of query results; returns instantly when query, data, and role match.
- **Search Optimization Service (SOS)** — Per-table service that speeds up point-lookup and range queries via secondary indexes. Expensive.
- **Spillage** — When intermediate results exceed warehouse memory; spills to local (fast) or remote (slow) storage.
- **Time Travel** — Configurable 0–90 day (Enterprise+) point-in-time query / undrop window.

---

*End of document. Next milestone: review and answer Open Questions (§9), then produce `02-build-plan.md`.*
