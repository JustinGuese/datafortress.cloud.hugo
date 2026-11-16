---
title: "Fivetran vs. Airbyte vs. dlt: Real-World Costs at 10M, 100M, and 1B Rows"
bg_image: "images/blog/Data.jpg"
date: 2026-02-25T08:00:00+01:00
author: "Justin Guese"
description: "A financial and operational breakdown of Fivetran, Airbyte, and dlt at 10M, 100M, and 1 Billion rows per month. Covers MAR pricing limits, Airbyte self-hosting overhead, and dlt pipeline architectures."
image: "images/blog/Data.jpg"
categories:
- Data Engineering
tags: ["data engineering", "etl", "elt", "fivetran", "airbyte", "dlt", "data ingestion"]
type: post
---

Moving data into a cloud warehouse usually starts the same way: a contract with Fivetran, syncing Stripe, Salesforce, and Postgres replicas into Snowflake or BigQuery without writing ingestion scripts.

When volumes grow from millions of rows to hundreds of millions or billions of events monthly, driven by clickstream, sensor data, database change data capture (CDC), and transaction logs, Fivetran's Monthly Active Rows (MAR) billing model scales steeply.

Engineering leaders typically evaluate three approaches:
1. **Fivetran**: A fully managed SaaS with reliable connectors and steep volume pricing tiers.
2. **Airbyte**: A platform available as managed Airbyte Cloud or self-hosted on Kubernetes.
3. **dlt (data load tool)**: An open-source Python library that runs pipeline code on existing compute (AWS Lambda, ECS, or Airflow) with automated schema inference and evolution.

Here is the operational breakdown and total cost comparison across 10M, 100M, and 1 Billion monthly rows.

## 1. Cost breakdown: 10M, 100M, and 1B rows

Comparing ELT tools requires accounting for three distinct cost centers:
- Direct SaaS subscription or credit costs
- Cloud infrastructure compute (Kubernetes nodes, worker memory, egress)
- Internal engineering time (calculated at $75 per hour loaded internal cost)

### Total cost of ownership across volume tiers

| Volume Tier | Tool | SaaS or License Cost | Cloud Infrastructure | Maintenance (Eng Hours) | Total Monthly Cost | Annual Run Rate |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **10 Million Rows / Mo** | **Fivetran** (Standard MAR) | ~$1,100 / mo | $0 (fully hosted) | 2 hrs ($150) | **$1,250** | $15,000 |
| | **Airbyte Cloud** | ~$400 / mo (credits) | $0 (fully hosted) | 5 hrs ($375) | **$775** | $9,300 |
| | **Airbyte Self-Hosted** | $0 (Open Source) | $180 / mo (EKS t3.xlarge) | 12 hrs ($900) | **$1,080** | $12,960 |
| | **dlt on AWS ECS** | $0 (Open Source) | $45 / mo (ECS Fargate / S3) | 4 hrs ($300) | **$345** | **$4,140** |
| **100 Million Rows / Mo** | **Fivetran** (Standard MAR) | ~$6,800 / mo | $0 (fully hosted) | 3 hrs ($225) | **$7,025** | $84,300 |
| | **Airbyte Cloud** | ~$2,800 / mo | $0 (fully hosted) | 10 hrs ($750) | **$3,550** | $42,600 |
| | **Airbyte Self-Hosted** | $0 (Open Source) | $450 / mo (EKS nodes + disk) | 25 hrs ($1,875) | **$2,325** | $27,900 |
| | **dlt on AWS ECS** | $0 (Open Source) | $180 / mo (Batch Fargate) | 8 hrs ($600) | **$780** | **$9,360** |
| **1 Billion Rows / Mo** | **Fivetran** (Enterprise MAR) | ~$35,000 to $55,000 / mo | $0 (fully hosted) | 5 hrs ($375) | **$35,375 to $55,375** | **$424,500 to $664,500** |
| | **Airbyte Cloud** | ~$14,000 to $22,000 / mo | $0 (fully hosted) | 15 hrs ($1,125) | **$15,125 to $23,125** | $181,500 to $277,500 |
| | **Airbyte Self-Hosted** | $0 (Open Source) | $1,800 / mo (EKS multi-node) | 40 hrs ($3,000) | **$4,800** | $57,600 |
| | **dlt on AWS ECS** | $0 (Open Source) | $650 / mo (Parallel Fargate/EC2)| 15 hrs ($1,125) | **$1,775** | **$21,300** |

### Observations from the numbers
- At 10 million rows, Fivetran or Airbyte Cloud is practical. The engineering time needed to configure and maintain self-hosted infrastructure offsets the software subscription savings.
- At 100 million rows, self-hosted Airbyte or dlt reduces total spending by more than $50,000 per year compared to Fivetran.
- At 1 billion rows, high-volume event tables and CDC logs make Fivetran difficult to justify financially when the same data transfers can run on under $1,000 of cloud compute per month.

## 2. API connector maintenance and schema drift

Connector reliability determines whether engineers spend mornings resolving pipeline alerts when upstream APIs change.

### Handling schema evolution
When an upstream API alters a field type or returns nested JSON arrays with dynamic keys:
- **Fivetran:** Automatically detects new columns, adjusts data types, alters warehouse DDL, and backfills missing history.
- **Airbyte:** Normalizes common schemas well, but edge-case JSON schema evolution in community connectors can cause sync failures that require manual schema resets.
- **dlt:** Infers schemas at runtime. When new keys appear in API responses, dlt adjusts column types, unpacks nested structures into relational child tables or JSON variants, and alters destination tables without breaking active runs.

### Implementation examples

#### dlt pipeline in Python
dlt runs as an embedded Python library, without requiring separate server daemons:

```python
import dlt
from dlt.sources.helpers import requests

@dlt.resource(write_disposition="append", primary_key="event_id")
def stream_stripe_events():
    url = "https://api.stripe.com/v1/events"
    headers = {"Authorization": "Bearer sk_live_secret"}
    params = {"limit": 100}
    
    while True:
        response = requests.get(url, headers=headers, params=params).json()
        data = response.get("data", [])
        if not data:
            break
        yield data
        if not response.get("has_more"):
            break
        params["starting_after"] = data[-1]["id"]

pipeline = dlt.pipeline(
    pipeline_name="stripe_to_snowflake",
    destination="snowflake",
    dataset_name="raw_stripe_data"
)

load_info = pipeline.run(stream_stripe_events())
print(load_info)
```

#### Airbyte declarative YAML configuration
Airbyte uses its Connector Development Kit (CDK) or declarative YAML manifests:

```yaml
version: "0.29.0"
type: DeclarativeSource
check:
  type: CheckStream
  stream_names: ["stripe_events"]
streams:
  - type: DeclarativeStream
    name: stripe_events
    primary_key: "id"
    retriever:
      type: SimpleRetriever
      requester:
        url_base: "https://api.stripe.com/v1/"
        path: "events"
        http_method: "GET"
        authenticator:
          type: BearerAuthenticator
          api_token: "{{ config['api_key'] }}"
      record_selector:
        type: RecordSelector
        extractor:
          type: DpathExtractor
          field_path: ["data"]
      paginator:
        type: DefaultPaginator
        pagination_strategy:
          type: CursorPagination
          cursor_value: "{{ response.data[-1].id }}"
          stop_condition: "{{ not response.has_more }}"
```

Debugging rate-limit retries or custom pagination logic in declarative YAML requires inspecting container execution logs within the Airbyte runtime.

#### Fivetran managed configuration
Fivetran manages connectors through its web UI. Configuration is limited to providing credentials and selecting sync tables. Teams cannot inspect or customize extraction logic, and sync frequency is constrained by billing tiers.

## 3. Self-hosted vs. managed infrastructure realities

### Operating self-hosted Airbyte
Self-hosting open-source Airbyte on Kubernetes introduces specific operational requirements:
1. **Service dependencies:** Airbyte OSS requires running PostgreSQL, MinIO, Temporal, a server, an API worker, a web UI, and individual worker pods for each sync job.
2. **Kubernetes pod lifecycle:** High-frequency syncs launch hundreds of short-lived pods. This increases load on the Kubernetes API server, consumes VPC CNI IP addresses, and requires managing disk space for ephemeral container storage.
3. **Database maintenance:** The internal metadata Postgres database accumulates job logs and state payloads over time, requiring routine cleanup jobs.

### Operating dlt as stateless compute
dlt operates without a dedicated cluster or server process:
- Pipeline state is stored directly in the destination warehouse or in an S3 metadata file.
- If a run fails, the job retries without cluster-level recovery steps.
- Code can execute in an AWS Lambda function, an ECS Fargate task, or as a step within an existing Airflow or Prefect task.

## 4. Decision framework for engineering teams

| Use Case | Recommended Architecture | Reasoning |
| :--- | :--- | :--- |
| **Small team, standard SaaS, <20M rows** | **Fivetran** | Avoids dedicating engineering hours to pipeline maintenance when data volume is low. |
| **Strict compliance or VPC isolation** | **dlt or Airbyte OSS** | Data stays within your private VPC without third-party SaaS network access. |
| **Internal APIs and custom databases** | **dlt** | Custom sources require standard Python functions rather than building connector containers. |
| **High scale (>100M rows) for CDC or logs** | **dlt with Iceberg, ClickHouse, or Snowflake** | Eliminates MAR multiplier costs by utilizing standard compute infrastructure. |
| **Broad SaaS catalog with mixed custom feeds** | **Hybrid (Airbyte Cloud + dlt)** | Airbyte Cloud covers standard SaaS connectors; dlt handles high-volume internal sources. |

<div style="background: rgba(43, 108, 176, 0.08); border-left: 4px solid #3182ce; padding: 24px; border-radius: 4px; margin: 32px 0;">
<h3 style="margin-top: 0; color: #2b6cb0;">Auditing Your Data Ingestion Architecture?</h3>
<p style="font-size: 1.05rem; line-height: 1.6;">
If your Fivetran bills are growing faster than your data infrastructure budget, or self-hosted Airbyte clusters require constant manual tuning, evaluating your pipeline architecture can free up engineering resources.
</p>
<p style="font-size: 1.05rem; line-height: 1.6;">
At <strong>DataFortress.cloud</strong>, we design high-throughput ingestion architectures using dlt, Kafka, and modern lakehouses, helping data teams reduce data movement expenses and stabilize operations.
</p>
<p style="margin-bottom: 0;">
<a href="https://cal.com/datafortress-justin/15min" style="display: inline-block; background: #3182ce; color: #fff; padding: 10px 20px; font-weight: 600; text-decoration: none; border-radius: 4px; margin-right: 12px;">Schedule an Ingestion Architecture Review</a>
or <a href="/contact/" style="font-weight: 600; color: #2b6cb0;">Contact Us</a>.
</p>
</div>
