---
title: "Data Platform on Kubernetes Without Vendor Lock-In: Reference Architecture and Trade-Offs"
bg_image: "images/blog/kubernetes.jpg"
date: 2026-12-15T00:00:00+01:00
author: "Justin Guese"
description: "How to build a portable modern data platform on Kubernetes (EKS, AKS, GKE, or OpenShift) using S3, Apache Iceberg, Trino, Prefect or Dagster, GitOps, and HashiCorp Vault—without proprietary warehouse lock-in."
image: "images/blog/kubernetes.jpg"
categories:
  - Kubernetes
  - Data Engineering
tags: ["kubernetes", "trino", "apache iceberg", "vendor lock-in", "gitops", "data platform", "open source"]
type: post
faq:
  - q: "When does running a data platform on Kubernetes make more sense than buying a managed SaaS warehouse?"
    a: "Kubernetes makes strong sense when cloud warehouse spend scales past $5,000-$10,000/month, when regulatory rules require data and compute to stay inside your own VPC or on-premises hardware, or when you want to run Python ML, streaming, and SQL analytics on one unified platform."
  - q: "How do you avoid EKS, AKS, or GKE lock-in when deploying on managed Kubernetes?"
    a: "Keep your storage in standard S3-compatible buckets using open table formats like Apache Iceberg or Parquet, define workloads with standard Helm charts and Terraform/OpenTofu, manage secrets with HashiCorp Vault, and avoid proprietary cloud-specific operators where CNCF equivalents exist."
  - q: "Is running stateful databases like PostgreSQL or Kafka on Kubernetes safe in production?"
    a: "Yes, provided you use mature operators (such as CloudNativePG or Strimzi), fast local or replicated block storage, tested backup/restore drills, and strict PodDisruptionBudgets. For small teams without K8s storage expertise, keeping OLTP state in managed RDS while running stateless compute (Trino, Spark, Prefect) on K8s is often the pragmatic middle ground."
  - q: "What kind of cost savings can teams see when moving off legacy Hadoop or proprietary SaaS to Trino on Kubernetes?"
    a: "Savings depend heavily on workload shape and existing licensing. In our documented Atruvia / Volksbank engagement across 120+ cooperative banks, replacing legacy Hadoop with Trino and S3 autoscaling clusters on OpenShift achieved a 45% data warehouse cost reduction."
  - q: "How much platform engineering effort is required to maintain a Kubernetes data platform?"
    a: "Expect 5 to 15 hours per month of ongoing maintenance once GitOps, autoscaling (Karpenter or Cluster Autoscaler), and observability are properly automated. The main upfront investment is getting node pools, spot/on-demand isolation, and upgrade paths right."
---

Every managed data SaaS starts cheap and feels effortless—until your data volume hits 20 TB, compliance asks where intermediate tables are staged, or a renewal notice increases per-credit pricing by 30%. At that point, migrating away from proprietary storage formats, vendor-specific SQL dialects, and closed-source connectors becomes an expensive multi-quarter project.

Running a modern data platform on Kubernetes solves the lock-in problem when designed around open standards: S3-compatible object storage, open table formats such as Apache Iceberg, decoupled SQL and Python compute (Trino, Spark, DuckDB), and GitOps-managed infrastructure. At the same time, Kubernetes is not magic—putting every stateful component into containers without operational discipline simply trades vendor lock-in for cluster pager fatigue.

Here is a battle-tested reference architecture for a portable Kubernetes data platform, along with honest guidance on where managed cloud primitives still earn their keep.

## What Stands Out

- **Separate storage openness from cluster orchestration:** Even if you run on AWS EKS today, storing tables as Apache Iceberg or Parquet on S3/MinIO means you can move to GCP GKE, Azure AKS, or bare-metal OpenShift without rewriting your data layer.
- **Run stateless compute on Kubernetes first:** Trino coordinators/workers, Spark executors, Prefect/Dagster workers, and FastAPI inference services are straightforward to autoscale and drain on Kubernetes.
- **Treat stateful storage carefully:** Use CloudNativePG or Strimzi if you must run Postgres/Kafka inside the cluster, or pair stateless K8s compute with managed RDS/S3 when your ops team is small.
- **Automate platform hygiene via GitOps and Vault:** Declarative ArgoCD/Flux deployments, HashiCorp Vault dynamic secrets, and Istio/NetworkPolicy boundaries keep multi-tenant clusters auditable across clouds.
- **Proven at regulated enterprise scale:** Replacing legacy Hadoop with Trino and S3 autoscaling clusters on OpenShift delivered a **45% data warehouse cost reduction** across 120+ cooperative banks in our Atruvia / Volksbank engagement.

## 1. The Four-Layer Portable Reference Architecture

To stay portable across EKS, AKS, GKE, OpenShift, or bare metal, keep cloud-specific APIs confined to the lowest bootstrap layer (VPC, IAM, CSI storage driver) and build the data stack on CNCF and Apache open-source standards:

```text
┌─────────────────────────────────────────────────────────────────────────┐
│  Layer 4: Consumption & ML                                              │
│  Superset / Metabase / JupyterHub / FastAPI Model Serving / RAG         │
├─────────────────────────────────────────────────────────────────────────┤
│  Layer 3: Compute & Orchestration (Stateless K8s Workloads)             │
│  Trino (SQL)  │  Spark Operator  │  Prefect / Dagster  │  Kafka/RabbitMQ│
├─────────────────────────────────────────────────────────────────────────┤
│  Layer 2: Open Table & Metadata Layer                                   │
│  Apache Iceberg / Parquet  │  Nessie or Hive/Glue-compatible Catalog    │
├─────────────────────────────────────────────────────────────────────────┤
│  Layer 1: Portable Storage & Platform Foundation                        │
│  S3 or MinIO  │  GitOps (ArgoCD/Flux)  │  HashiCorp Vault  │  Istio     │
└─────────────────────────────────────────────────────────────────────────┘
```

### Layer 1: Storage, Secrets, and GitOps
- **Object Storage:** On AWS, use S3 via standard S3A/HTTP endpoints; on-premises or multi-cloud, use MinIO with the exact same S3 client configuration.
- **Secrets Management:** HashiCorp Vault keeps database credentials, object-store keys, and TLS certificates decoupled from AWS Secrets Manager or GCP Secret Manager.
- **GitOps:** ArgoCD or Flux reconciles every Helm release and CRD from Git, making cluster rebuilds across providers reproducible.
- **Service Mesh & Ingress:** Istio provides mTLS between data services and consistent traffic policies, a pattern we implemented in production during the Atruvia DevOps modernization alongside Jenkins-to-GitLab CI/CD migrations and HashiCorp Vault integration.

### Layer 2: Open Table Formats (Where Lock-In Actually Breaks)
Compute engines come and go; data gravity is what traps teams. Using **Apache Iceberg** over Parquet files gives you ACID transactions, time travel, schema evolution, and partition evolution without tying your tables to Snowflake's proprietary storage or Databricks' managed catalog. Trino, Spark, DuckDB, and even Snowflake (via external Iceberg tables) can all read the same S3 prefix concurrently.

### Layer 3: Decoupled Compute and Orchestration
- **SQL Analytics:** **Trino** scales workers horizontally on Kubernetes nodes (including spot/preemptible instances for batch transformations) and queries Iceberg, Postgres, and Kafka in place.
- **ETL & Orchestration:** **Prefect** or **Dagster** workers spin up ephemeral Kubernetes pods per flow run, keeping baseline idle CPU near zero. For [Clinic Buchinger Wilhelmi](/portfolio/clinic-buchinger-wilhelmi-data-warehouse/), we deployed Prefect, MinIO, and PostgreSQL on bare-metal Kubernetes to satisfy strict German medical data residency rules.
- **Real-Time Streaming:** **Apache Kafka** and **RabbitMQ** on Kubernetes can power low-latency pipelines when tuned properly—for example, in the real-time quant trading infrastructure we built for [Jim Harris Corp](/portfolio/jim-harris-corp-quant-trading/), Kubernetes-hosted Kafka, RabbitMQ, and TensorFlow Serving achieved sub-100ms end-to-end latency.

## 2. Node Pools, Autoscaling, and FinOps Hygiene

A common mistake on Kubernetes is dumping web APIs, Spark shuffle jobs, and Trino memory-heavy workers into one generic node group. Split node pools by workload profile:

1. **System & Control Plane Pool (On-Demand, Small/Medium):** Runs CoreDNS, ArgoCD, Vault, Prometheus, and Trino coordinator. Never put these on spot nodes.
2. **Batch & ETL Pool (Spot/Preemptible via Karpenter):** Runs Prefect/Dagster batch pods and Spark executors. Configure pod disruption tolerance and checkpointing so spot interruptions cost pennies instead of breaking jobs.
3. **Interactive Query / GPU Pool (Memory-Optimized or GPU):** Runs Trino interactive workers or vLLM/TensorFlow inference pods with scale-to-zero or scheduled scale-down outside business hours.

Using Karpenter (on AWS) or GKE Autopilot / node auto-provisioning avoids paying for 40% idle EC2 capacity overnight.

## 3. Honest Trade-Offs: Where Lock-In Avoidance Hurts

Building on Kubernetes is not always the right call on day one. Be honest about three real costs:

- **Control-plane and upgrade overhead:** Managed EKS/GKE upgrades still require testing CRD compatibility (for Spark Operator, Istio, or Strimzi) every few months.
- **Small teams under five engineers:** If you have 200 GB of data and two analysts, a managed warehouse or DuckDB-on-a-VM gets you to business insights faster than maintaining a Trino + Iceberg + Vault stack.
- **Stateful storage pitfalls:** Running distributed storage or high-churn OLTP databases inside Kubernetes demands deep storage-class, backup, and fsync expertise. Using managed S3 (for durability) and keeping only compute inside Kubernetes delivers 90% of the portability with 20% of the operational risk.

## 4. Migration Path Without a "Big Bang" Rewrite

You do not have to turn off your existing cloud warehouse overnight to regain leverage:

1. **Start storing raw and silver tables in Iceberg on your own S3 bucket** so new pipelines produce open, vendor-neutral assets.
2. **Deploy a stateless Kubernetes cluster via Terraform + GitOps** and move heavy batch transformations or ML scoring jobs onto Prefect/Spark/Trino pods first.
3. **Shift high-cost BI or ad-hoc workloads to Trino** once Iceberg tables are populated, keeping your legacy warehouse only for workloads that genuinely need it—or retiring it completely once parity is verified.

## Build a Portable Platform With DataFortress.cloud

DataFortress.cloud is led by Justin Güse, an AWS Certified Solutions Architect - Professional based in Bavaria, Germany, serving US clients remotely. We design production Kubernetes data platforms on EKS, AKS, GKE, and OpenShift where every byte of data remains inside your own cloud account or private infrastructure.

Learn more about our [Kubernetes Consulting](/services/kubernetes-consulting/), [Data Platform Cost Reduction](/services/data-platform-cost-reduction/), and [Cloud Infrastructure & DevOps](/services/cloud-infrastructure-devops/) services, or read the [Atruvia / Volksbank Trino & OpenShift case study](/portfolio/atruvia--volksbank-data-warehouse/). Engagements run at **$250/h** or as **fixed-price architecture sprints**.

- **Next step:** [Book a free 30-minute architecture audit](https://cal.com/datafortress-justin/audit) to review your cluster design, lock-in risks, and TCO roadmap.

## Frequently Asked Questions

### When does running a data platform on Kubernetes make more sense than buying a managed SaaS warehouse?

Kubernetes makes strong sense when cloud warehouse spend scales past $5,000-$10,000/month, when regulatory rules require data and compute to stay inside your own VPC or on-premises hardware, or when you want to run Python ML, streaming, and SQL analytics on one unified platform.

### How do you avoid EKS, AKS, or GKE lock-in when deploying on managed Kubernetes?

Keep your storage in standard S3-compatible buckets using open table formats like Apache Iceberg or Parquet, define workloads with standard Helm charts and Terraform/OpenTofu, manage secrets with HashiCorp Vault, and avoid proprietary cloud-specific operators where CNCF equivalents exist.

### Is running stateful databases like PostgreSQL or Kafka on Kubernetes safe in production?

Yes, provided you use mature operators (such as CloudNativePG or Strimzi), fast local or replicated block storage, tested backup/restore drills, and strict PodDisruptionBudgets. For small teams without K8s storage expertise, keeping OLTP state in managed RDS while running stateless compute (Trino, Spark, Prefect) on K8s is often the pragmatic middle ground.

### What kind of cost savings can teams see when moving off legacy Hadoop or proprietary SaaS to Trino on Kubernetes?

Savings depend heavily on workload shape and existing licensing. In our documented Atruvia / Volksbank engagement across 120+ cooperative banks, replacing legacy Hadoop with Trino and S3 autoscaling clusters on OpenShift achieved a 45% data warehouse cost reduction.

### How much platform engineering effort is required to maintain a Kubernetes data platform?

Expect 5 to 15 hours per month of ongoing maintenance once GitOps, autoscaling (Karpenter or Cluster Autoscaler), and observability are properly automated. The main upfront investment is getting node pools, spot/on-demand isolation, and upgrade paths right.
