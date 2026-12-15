---
title: "The Practical Playbook to Cut Snowflake and Cloud Data Platform Costs Without Breaking SLAs"
bg_image: "images/blog/datacenter.jpg"
date: 2026-12-15T14:00:00+01:00
author: "Justin Guese"
description: "An actionable FinOps and data engineering playbook for cutting Snowflake, Databricks, Fivetran, and AWS data pipeline waste—from 48-hour quick wins to Trino + S3 + Iceberg migrations."
image: "images/blog/datacenter.jpg"
categories:
  - FinOps & Cost Optimization
  - Data Engineering
tags: ["snowflake cost optimization", "cloud finops", "trino", "dbt", "data warehouse", "apache iceberg", "aws"]
type: post
faq:
  - q: "Where does most unexpected Snowflake or cloud data warehouse spend actually come from?"
    a: "In audits, the largest drivers are rarely raw storage (~$23/TB/month). Spend usually concentrates in oversized dbt transformation warehouses running full-table rebuilds, BI dashboards polling every few minutes and keeping auto-suspend from triggering, and unclustered multi-terabyte tables causing full-table scans."
  - q: "Can we cut Snowflake or Databricks spend without migrating off the platform?"
    a: "Yes. Fixing auto-suspend timers, separating BI and ETL warehouses, converting full-refresh dbt models to incremental merges, pruning high-churn Fivetran tables, and eliminating NAT Gateway egress fees routinely cuts 20% to 40% of monthly spend within two to four weeks."
  - q: "When does migrating to Trino + S3 + Iceberg make financial sense over tuning Snowflake?"
    a: "When warehouse spend remains high after query and schedule tuning—typically above $6,000-$10,000/month—or when heavy batch transformations and data science workloads are paying SaaS credit markups for compute that could run cheaply on spot Kubernetes nodes."
  - q: "How much did Atruvia / Volksbank save by moving off legacy Hadoop to Trino and S3?"
    a: "In our documented Atruvia / Volksbank engagement across 120+ cooperative banks, replacing expensive legacy Hadoop infrastructure with Trino and S3 autoscaling clusters on OpenShift delivered a 45% reduction in data warehouse costs."
  - q: "Do cost optimization audits disrupt production dashboards or SLAs?"
    a: "No, when done methodically. You start with read-only query-history telemetry, shadow-test incremental model refactors and clustering keys, and separate interactive BI queues from batch ETL workloads so dashboard latency improves rather than degrades."
---

When a CFO asks why the data team's cloud bill tripled in 18 months while headcount stayed flat, the instinct is to blame "data growth." Yet raw S3 or Snowflake storage costs roughly $23 per terabyte per month—almost never the real culprit.

What drives five- and six-figure monthly invoices is **compute waste and SaaS tier multipliers**: full-table `dbt` refreshes running hourly on Large warehouses, BI tools pinging uncached queries that prevent auto-suspend, ingestion connectors billing Monthly Active Rows (MAR) on verbose audit logs, and AWS NAT Gateways quietly charging per gigabyte for internal S3 transfers.

You do not need a disruptive six-month platform rewrite to stop the bleeding. Below is a sequenced engineering playbook—moving from 48-hour telemetry fixes to structural lakehouse savings—that cuts waste while keeping analyst SLAs intact.

## What Stands Out

- **Storage is cheap; redundant compute is expensive:** Over 80% of most cloud warehouse bills comes from repeated full-table scans, oversized virtual warehouses, and uncoordinated job schedules.
- **Quick wins live in `QUERY_HISTORY`:** Ranking your top 20 queries by total credit consumption almost always reveals 3 to 5 runaway `dbt` models or polling dashboards responsible for 30%–50% of compute spend.
- **Watch the hidden perimeter costs:** Fivetran/Airbyte row-volume traps, AWS NAT Gateway data-processing charges, and cross-AZ Kubernetes traffic often add thousands per month outside the warehouse invoice itself.
- **Optimize the pipeline, not just the SQL:** Sampling, partitioning, and pre-aggregation cut downstream compute dramatically—as seen in our **VW/HPE engagement, which achieved 64% faster data sampling** through targeted pipeline architecture improvements.
- **Know when to change engines:** When tuning hits diminishing returns, moving heavy workloads to **Trino + S3 + Apache Iceberg** eliminates SaaS markups; in our **Atruvia / Volksbank** case study across 120+ cooperative banks, replacing legacy Hadoop with Trino and S3 autoscaling clusters on OpenShift achieved a **45% data warehouse cost reduction**.

## Phase 1: The 48-Hour Telemetry Audit (Zero Risk)

Before touching a single SQL model, pull 30 days of metadata from Snowflake (`SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY` and `WAREHOUSE_METERING_HISTORY`), Databricks (`system.billing.usage`), or AWS Cost Explorer:

1. **Identify the top 20 credit-burning queries/models:** Group by `QUERY_TAG` or `dbt` model name, not individual ad-hoc runs. A harmless-looking query running 288 times a day often costs more than a massive weekly backfill.
2. **Measure warehouse idle wakefulness:** Calculate the gap between actual query execution seconds and billed warehouse uptime. If a warehouse runs 15% of the hour but stays billed for 90% because `AUTO_SUSPEND = 600` (10 minutes) resets every time a BI tool sends `SELECT 1`, you are paying 6x for idle compute.
3. **Check spilling and oversized nodes:** Queries spilling to remote storage indicate undersized memory (needing a step up *or* a join fix), whereas warehouses averaging <15% CPU utilization on `M` or `L` sizes are over-provisioned.

## Phase 2: Warehouse & `dbt` Quick Wins (Weeks 1–2)

### 1. Fix `AUTO_SUSPEND` and Split Workloads
- Set `AUTO_SUSPEND = 60` (60 seconds) on interactive BI warehouses and `AUTO_SUSPEND = 30` or `60` on batch ETL warehouses—note that Snowflake bills a 60-second minimum on resume, so short bursts separated by 90 seconds should be batched rather than waking the warehouse 40 times an hour.
- **Separate BI from ETL:** Never let ad-hoc analyst queries share a `Large` warehouse sized for nightly `dbt` merges, and never let a slow Tableau extract block time-sensitive morning executive reports.

### 2. Kill Unnecessary Full-Table Rebuilds in `dbt`
- Audit every `materialized='table'` model over 10 GB. Convert append-only event, clickstream, and transaction tables to `materialized='incremental'` with strict partition predicates (`WHERE event_ts >= DATEADD(day, -3, CURRENT_DATE)`).
- Align schedule cadence with actual business decisions: if finance checks a revenue mart once at 08:00, running the upstream DAG every 15 minutes burns 96x the credits for zero business value.

### 3. Fix Partitioning, Clustering, and Pruning
- Check `PARTITIONS_SCANNED` vs. `PARTITIONS_TOTAL` in query profiles. A query filtering `WHERE account_id = 42` that scans 98% of micro-partitions needs a clustering key (or Iceberg sort/partition spec) on high-cardinality filter columns—or a pre-aggregated summary table for dashboard filters.
- Replace `SELECT *` in BI custom SQL and staging views with explicit column lists so columnar engines actually skip unused columns.

### 4. Cap Runaway Ingestion and Egress Costs
- **Audit SaaS ETL connectors (Fivetran / Airbyte):** Turn off high-volume webhook, audit-log, and CDC history tables that nobody queries. Moving non-critical raw API dumps from SaaS MAR billing to lightweight Python `dlt` or Prefect jobs on ECS/Kubernetes cuts connector bills sharply.
- **Eliminate AWS NAT Gateway taxes:** Add free **S3 Gateway VPC Endpoints** so EC2, EKS, and Lambda traffic to S3 stays off NAT Gateways ($0.045/GB saved immediately). Keep high-volume Spark/Trino shuffle nodes pinned within a single Availability Zone where fault-tolerance requirements allow, avoiding $0.02/GB cross-AZ transfer fees.

## Phase 3: Structural Cost Reduction (Weeks 3–8)

Once quick wins are captured, evaluate whether your remaining bill is caused by fundamental architecture mismatch:

| Bottleneck Symptom | Structural Fix | Typical Impact Profile |
| :--- | :--- | :--- |
| **Cold historical data inflating warehouse tier** | Offload >12-month history to S3 Parquet/Iceberg queried externally via Trino or DuckDB | Cuts active warehouse footprint & scan volume |
| **Heavy Python/ML feature engineering inside SQL warehouse** | Move batch feature prep to spot Kubernetes pods (Prefect/Dagster + DuckDB/Polars/Spark) | Replaces expensive warehouse credits with spot EC2 |
| **Multi-thousand-dollar SaaS DWH markup at >20 TB** | Adopt **Apache Iceberg on S3 + Trino** on EKS/GKE/OpenShift | Zero license markup; full compute/storage control |
| **Uncontrolled self-service BI scans** | Pre-compute materialized rollups + enforce query timeouts & resource monitors | Prevents Friday-afternoon runaway-query spikes |

In our documented [Atruvia / Volksbank data warehouse project](/portfolio/atruvia--volksbank-data-warehouse/) serving 120+ cooperative banks, replacing expensive legacy Hadoop infrastructure with **Trino and S3 autoscaling clusters on OpenShift** delivered a **45% cost reduction** while improving scalability and meeting strict BaFin regulatory standards. Similarly, in our [VW/HPE architecture engagement](/portfolio/vw-hpe-solution-architecture/), restructuring sampling and data pipelines delivered **64% faster sampling**, demonstrating how architectural efficiency cuts both wall-clock runtime and compute spend.

## 5. Governance So Costs Stay Down

Cost optimization decays within six months unless FinOps guardrails are automated in CI/CD and warehouse policies:

- **Enforce Resource Monitors:** Hard-cap sandbox and dev warehouses with daily credit quotas and Slack alerts at 75%.
- **Require `dbt` SQL cost/row checks in PRs:** Flag new `CROSS JOIN`s, unpartitioned full-table merges, or `SELECT *` views before merge.
- **Weekly top-10 cost digest:** Post the top 10 most expensive models and dashboards in your engineering channel every Monday so cost stays visible to model authors.

## Cut Your Cloud Data Spend With DataFortress.cloud

DataFortress.cloud is led by Justin Güse, an AWS Certified Solutions Architect - Professional based in Bavaria, Germany, serving US clients remotely. We audit Snowflake, Databricks, BigQuery, AWS, and Kubernetes data platforms—implementing both immediate FinOps fixes and open-source Trino/Iceberg migrations where appropriate.

Explore our [Data Platform Cost Reduction](/services/data-platform-cost-reduction/) and [Data Warehouse Consulting](/services/data-warehouse-consulting/) services, or inspect our [Atruvia / Volksbank case study](/portfolio/atruvia--volksbank-data-warehouse/) and broader [case studies](/case-studies/). Engagements are priced transparently at **$250/h** or as scoped **fixed-price sprints**.

- **Next step:** [Book a free 30-minute FinOps & architecture audit](https://cal.com/datafortress-justin/audit) to pinpoint your top warehouse, ingestion, and cloud network cost leaks.

## Frequently Asked Questions

### Where does most unexpected Snowflake or cloud data warehouse spend actually come from?

In audits, the largest drivers are rarely raw storage (~$23/TB/month). Spend usually concentrates in oversized dbt transformation warehouses running full-table rebuilds, BI dashboards polling every few minutes and keeping auto-suspend from triggering, and unclustered multi-terabyte tables causing full-table scans.

### Can we cut Snowflake or Databricks spend without migrating off the platform?

Yes. Fixing auto-suspend timers, separating BI and ETL warehouses, converting full-refresh dbt models to incremental merges, pruning high-churn Fivetran tables, and eliminating NAT Gateway egress fees routinely cuts 20% to 40% of monthly spend within two to four weeks.

### When does migrating to Trino + S3 + Iceberg make financial sense over tuning Snowflake?

When warehouse spend remains high after query and schedule tuning—typically above $6,000-$10,000/month—or when heavy batch transformations and data science workloads are paying SaaS credit markups for compute that could run cheaply on spot Kubernetes nodes.

### How much did Atruvia / Volksbank save by moving off legacy Hadoop to Trino and S3?

In our documented Atruvia / Volksbank engagement across 120+ cooperative banks, replacing expensive legacy Hadoop infrastructure with Trino and S3 autoscaling clusters on OpenShift delivered a 45% reduction in data warehouse costs.

### Do cost optimization audits disrupt production dashboards or SLAs?

No, when done methodically. You start with read-only query-history telemetry, shadow-test incremental model refactors and clustering keys, and separate interactive BI queues from batch ETL workloads so dashboard latency improves rather than degrades.
