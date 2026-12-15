---
title: 'How to Vet an AI Consultant: 5 Technical Questions That Expose Slideware'
bg_image: 'images/blog/artificial-intelligence.jpg'
date: 2026-12-15T00:00:00+01:00
author: 'Justin Guese'
description: 'Five specific technical questions US engineering and compliance leaders should ask before hiring an AI consultant—including red flags, data residency, evaluation harnesses, and production proof.'
image: 'images/blog/artificial-intelligence.jpg'
categories:
  - AI Engineering
  - Consulting
tags:
  [
    'AI consultant',
    'LLM deployment',
    'enterprise AI',
    'RAG architecture',
    'HIPAA AI',
    'vendor vetting'
  ]
type: post
faq:
  - q: 'What separates a real AI systems engineer from a prompt-wrapper agency?'
    a: 'A real AI systems engineer focuses on data pipelines, document permissions, retrieval evaluation harnesses, latency budgets, and cloud security inside your perimeter. A prompt-wrapper agency focuses almost entirely on UI demos and generic API calls without answering how accuracy, permissions, or compliance hold up in production.'
  - q: 'Should sensitive healthcare or financial data be sent to public LLM APIs?'
    a: 'Not without strict contractual and architectural controls. In regulated healthcare or finance workflows, teams often either deploy open-weight models inside their own cloud account/environment or route only through BAA-covered enterprise endpoints with zero retention and full audit logging.'
  - q: 'Why do so many enterprise AI pilots stall after the initial demo?'
    a: 'Most pilots stall on three unglamorous problems: dirty or stale upstream data, missing document-level access controls (RBAC), and legal or security review rejecting external data egress.'
  - q: 'What open-source or engineering proof should an AI consultant provide?'
    a: 'Look for verifiable production architectures, merged upstream open-source contributions to real ML/AI tooling, cloud certifications, and concrete latency or cost benchmarks rather than vague demo videos.'
  - q: 'When should a company skip hiring an AI consultant altogether?'
    a: 'Skip custom AI consulting if an off-the-shelf SaaS tool already solves 80% of the workflow safely, or if your core operational data is still trapped in uncleaned spreadsheets without basic ingestion pipelines.'
---

Between 2024 and 2026, thousands of agencies rebranded overnight as "AI consultancies." For a US CTO, general counsel, or VP of Engineering trying to ship a real internal copilot, clinical summarization workflow, or retrieval system, separating genuine systems engineers from slideware vendors has become unusually difficult.

Every vendor can build a slick three-minute RAG demo on ten clean PDFs. Production reality is completely different: messy SharePoint permissions, stale ERP tables, hallucinated citations, legal teams blocking external API egress, and unpredictable token bills.

Ask these five technical questions on your next vendor vetting call. The answers will separate experienced production engineers from prompt-wrapper agencies within fifteen minutes.

## Question 1: "Where do our prompts, embeddings, and logs actually live?"

**What weak vendors say:** "Everything is encrypted in transit, and we use standard enterprise APIs."

**What strong engineers say:** "Your documents, vector index, inference endpoints, and prompt logs stay inside your own AWS, GCP, or Azure cloud account—and if PHI is present, we sign a BAA and build a HIPAA-ready architecture with zero third-party model retention."

This single question ends 70% of misaligned sales conversations. Many off-the-shelf AI consultancies quietly ingest your files into their own multi-tenant cloud or route raw client records through consumer-grade hosted endpoints. Once your security or legal team discovers that data leaves your perimeter, the pilot stalls indefinitely.

Insist on a clear network diagram showing where ingestion workers, vector storage, model weights or API gateways, and observability logs sit. For regulated US teams, "data stays in the client's own cloud account" is the cleanest default posture.

## Question 2: "How do you measure accuracy and catch regressions before release?"

**What weak vendors say:** "We test prompts manually with your domain experts until outputs look good."

**What strong engineers say:** "We build an automated evaluation harness with a curated golden dataset—measuring retrieval recall, citation faithfulness, refusal accuracy, and latency percentiles on every prompt or chunking change in CI."

Without an automated evaluation suite, every prompt tweak or model upgrade is guesswork. Fixing one edge case breaks three others silently. A competent [AI consulting](/services/ai-consulting/) partner treats prompts, chunking strategies, and retrieval weights like production software: versioned in Git, tested against labeled examples, and monitored for drift after launch.

## Question 3: "What happens when token costs spike or a model changes?"

**What weak vendors say:** "We always use the largest frontier model for maximum intelligence."

**What strong engineers say:** "We profile query complexity, route routine classification or extraction tasks to smaller open-weight or lower-cost models, cache deterministic lookups, and track unit economics per workflow."

Sending every single internal search or extraction job to the most expensive frontier model creates bloated cloud bills and sluggish user experiences. In production systems, hybrid routing—combining deterministic SQL or search filters, lightweight embedding/reranking stages, and targeted LLM calls—often delivers better accuracy at a fraction of the cost and latency.

## Question 4: "How do you enforce document-level permissions and upstream data freshness?"

**What weak vendors say:** "We dump your PDFs and database exports into a vector database."

**What strong engineers say:** "Retrieval inherits source ACLs so users never surface documents they lack permission to read, and incremental CDC pipelines keep the index synchronized with your warehouse and operational databases."

This is why AI projects are fundamentally [data engineering and analytics](/services/data-engineering-analytics/) projects in disguise. If an intern asks a company assistant about Q4 compensation bands and the vector store ignores HR access-control lists, you have a security incident on day one. Similarly, if your pricing or policy docs update daily while the vector index refreshes monthly, employees stop trusting the tool within two weeks.

## Question 5: "What verifiable engineering and production proof can you walk us through?"

**What weak vendors say:** "We have built 50 AI agents for Fortune 500 clients under strict NDA, so we cannot share technical details."

**What strong engineers say:** Specific architectural breakdowns, verifiable open-source contributions, cloud certifications, and concrete production constraints.

While client confidentiality is real, real builders always leave verifiable footprints:

- **Upstream open-source contributions:** For example, merged pull requests into major research repositories (such as Google Research's TimesFM forecasting model) or recognition from programs like the Anthropic OpenSource Program demonstrate code reviewed by top maintainers.
- **Infrastructure credentials:** Certifications such as AWS Certified Solutions Architect - Professional paired with verifiable infrastructure builds.
- **Production constraints across industries:** Look for experience handling real operational stakes—whether building medical data warehouses (Clinic Buchinger Wilhelmi), high-throughput banking infrastructure (Atruvia/Volksbank), petabyte-scale replication (BMW/HPE across 60+ countries), or sub-100ms US quantitative trading infrastructure (Jim Harris Corp and Vios Investments).

## When you should NOT hire an AI consultant

Honest buyer advice includes knowing when to pause:

- **Your data foundation is missing:** If your company has no reliable warehouse, no consistent customer IDs, and key records live in ad-hoc spreadsheets, fix core [data engineering](/services/data-engineering-analytics/) first.
- **A standard SaaS feature solves it:** If built-in search or transcription in your existing productivity suite covers 80% of the use case safely, custom AI engineering rarely pays back.
- **No executive sponsor owns legal sign-off:** Do not fund a build unless compliance, security, and the business owner agree upfront on acceptable data boundaries.

## What Stands Out

- **Perimeter first:** Require that prompts, embeddings, and logs stay inside your own cloud account, backed by BAA signing and HIPAA-ready architecture whenever PHI is involved.
- **Evals over vibes:** Reject vendors without automated retrieval and faithfulness evaluation harnesses in CI/CD.
- **Data plumbing drives success:** Access-control inheritance (RBAC) and fresh ingestion pipelines decide whether an AI system survives week two in production.
- **Look for public engineering receipts:** Upstream open-source PRs, cloud architecture credentials, and named production [case studies](/case-studies/) beat generic slide decks.
- **Where DataFortress.cloud fits:** Led by Justin Güse from Bavaria, Germany and serving US clients remotely at **$250/h or fixed-price sprints**, DataFortress.cloud focuses on private, compliance-ready AI and data systems inside client-owned infrastructure—not generic prompt-wrapper apps or low-budget consumer chatbots.

## Frequently Asked Questions

### What separates a real AI systems engineer from a prompt-wrapper agency?
A real AI systems engineer focuses on data pipelines, document permissions, retrieval evaluation harnesses, latency budgets, and cloud security inside your perimeter. A prompt-wrapper agency focuses almost entirely on UI demos and generic API calls without answering how accuracy, permissions, or compliance hold up in production.

### Should sensitive healthcare or financial data be sent to public LLM APIs?
Not without strict contractual and architectural controls. In regulated healthcare or finance workflows, teams often either deploy open-weight models inside their own cloud account/environment or route only through BAA-covered enterprise endpoints with zero retention and full audit logging.

### Why do so many enterprise AI pilots stall after the initial demo?
Most pilots stall on three unglamorous problems: dirty or stale upstream data, missing document-level access controls (RBAC), and legal or security review rejecting external data egress.

### What open-source or engineering proof should an AI consultant provide?
Look for verifiable production architectures, merged upstream open-source contributions to real ML/AI tooling, cloud certifications, and concrete latency or cost benchmarks rather than vague demo videos.

### When should a company skip hiring an AI consultant altogether?
Skip custom AI consulting if an off-the-shelf SaaS tool already solves 80% of the workflow safely, or if your core operational data is still trapped in uncleaned spreadsheets without basic ingestion pipelines.

---

## Stress-Test Your AI Architecture Before Committing Budget

If you are evaluating AI vendors—or trying to unstick an internal pilot before security and legal review—start with an objective engineering review.

Book a **free 30-minute audit** with Justin Güse at DataFortress.cloud. We will review your data boundaries, retrieval design, and cloud compliance posture and give you an honest assessment of what it takes to reach production.

- [Book your free 30-minute audit](https://cal.com/datafortress-justin/audit)
- Explore our [AI consulting services](/services/ai-consulting/) and [client case studies](/case-studies/)
