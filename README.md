# SupportWise AI Co-pilot: Technical Design (MVP)

**Author:** Tiago

**Scope:** This document outlines the technical blueprint for the Minimum Viable Product (MVP) of the SupportWise AI Co-pilot, designed to empower our support leadership (Brenda) with actionable insights from Zendesk data.

---

## 1. Executive Summary & Guiding Principles

### 1.1. Project Goal

The SupportWise AI Co-pilot will transform our Zendesk data from a passive archive into an active, intelligent partner. Our Head of Support, Brenda, needs to move from simple data exports to asking complex questions in natural language. This system will provide her with immediate metrics, deep insights into *why* those metrics are changing, and the ability to automate her reporting workflows.

### 1.2. MVP User Journeys

This design directly enables the three core user journeys, **prioritizing Journey 1 (speed and accuracy) for MVP success:**

1.  **Basic Reporting (P1 - Core MVP):** Get fast, accurate answers to factual questions (e.g., "How many 'urgent' tickets last week?").
2.  **Deeper Business Insights (P2 - Enabling Feature):** Understand the root cause behind data trends (e.g., "Why did 'high' priority tickets spike?"). The MVP will focus on linking a metric spike to **pre-computed topic tags**, deferring complex LLM-driven root cause analysis.
3.  **Persistent, Reusable Analyses (P1 - Core MVP):** Save, schedule, and rerun common reports (e.g., "Save this chart as 'Weekly Ticket Report'").

### 1.3. Technical Principles

Our MVP architecture will be built on four guiding principles:

1.  **Speed & Accuracy First (The Metrics Catalog Principle):** For metric-based questions (Journey 1), answers must be near-instantaneous and verifiably correct. We will always prefer **deterministic SQL over probabilistic LLM calls** for these tasks.
2.  **Pragmatism Over Complexity (The Build-vs-Buy Trade-off):** We will choose the simplest, most robust tools that solve the immediate problem. We will **avoid building a custom LLM orchestration framework** in favor of simple, sequential API calls and focus on delivering value to Brenda quickly.
3.  **Security by Design (The PII Redaction Wall):** We are handling sensitive customer communications. **PII anonymization** is a foundational, non-negotiable MVP component.
4.  **Business-Aware AI (The Golden Set Principle):** The co-pilot will be built on a curated understanding of our specific business concepts (metrics, product areas, issue types) to provide relevant, actionable answers.

---

## 2. System Architecture Overview

The system is composed of six core components. **For the MVP, we will prioritize simplifying the initial ingestion and focusing heavily on the performance of the Analytics Store.**

1.  **Data Ingestion Layer (MVP Simplicity):** Connects to Zendesk APIs for a one-time historical backfill and uses Zendesk **webhooks** for a near-real-time stream of new/updated tickets and comments. **In the MVP, the data pipeline is a single stream and does not include advanced reconciliation/deduplication logic.**
2.  **Data Storage Layer (Bifurcated for Performance):**
    * **Analytics Store (Columnar OLAP - e.g., ClickHouse/BigQuery):** The primary engine for Journey 1. Holds all tickets, comments, and **pre-computed daily aggregates.**
    * **Application Database (Postgres):** Our reliable source of truth for app state (user accounts, chat history, saved reports, audit logs).
    * **Vector Database (Qdrant):** Dedicated store for comment text embeddings, essential for Journey 2's semantic search.
3.  **Co-pilot Core (AI & Logic Layer - The Brain):** Written in Python (FastAPI).
    * **Router:** Classifies the user intent (Metric Query, Insight Question, Workflow Command). **This is the critical decision point to ensure cost and speed control.**
    * **Metrics Catalog:** Repository of predefined, parameterized SQL queries that maps natural language concepts to optimized SQL. **This ensures Journey 1 is fast and accurate.**
    * **AI Services:** Manages interaction with LLMs for classification, SQL-generation, and summarization.
4.  **Jobs & Scheduling Layer (Celery/Redis):** A lightweight worker system responsible for the initial data backfill, running derived insight computations (sentiment, topic tagging), and executing scheduled weekly reports (Journey 3). **The MVP prioritizes simplicity and uses scheduled cron jobs over complex event-driven pipelines.**
5.  **API & Web Application:** The user-facing chat interface. Renders deterministic **Vega-Lite chart specifications** provided by the API.
6.  **Security & Observability (Foundational Layer):** Provides **SSO/OIDC** for authentication, **RBAC** for permissions, and the **PII Anonymization Service** to redact sensitive text *before* it touches an external LLM.

---

## 3. Data Flow Description

1.  **Backfill (One-time):** The backfill job pulls historical Zendesk data. Key actions: **Normalization** of custom fields, **pre-computation** of daily aggregates, and **initial processing** of comments (PII redaction $\rightarrow$ Sentiment/Topic tagging $\rightarrow$ Embedding and indexing in Qdrant).
2.  **Streaming (Real-time):** Zendesk webhooks push new/updated tickets/comments to a queue. A worker consumes the events, updates the Analytics Store, and triggers the derived insight computations for the new data.
3.  **Interactive Metric Query (Journey 1 - Fast Path):** User asks a question $\rightarrow$ **Router** classifies as **Metric Query** $\rightarrow$ Matches against **Metrics Catalog** $\rightarrow$ Executes optimized SQL against the **Analytics Store** (hitting pre-aggregated tables) $\rightarrow$ Streams result and **Vega-Lite** chart spec to the UI.
4.  **Interactive Insight Query (Journey 2 - AI Chain):** User asks a "why" question $\rightarrow$ Triggers the **Composite AI Chain-of-Reasoning** (Metric Analysis $\rightarrow$ Cohort ID $\rightarrow$ Vector Retrieval $\rightarrow$ LLM Summary). This is the only path that incurs high LLM cost/latency.
5.  **Saved/Scheduled Reports (Journey 3 - Persistent Workflow):** User saves a chart $\rightarrow$ Stores the **query definition** (parameterized JSON) and **chart definition** in the **Postgres `saved_reports`** table $\rightarrow$ **Jobs & Scheduling Layer** runs the definition on a cron schedule, saving the result.

---

## 4. Technology Choices

| Component | Technology | Justification (Pragmatism & Scalability) |
| :--- | :--- | :--- |
| **API & Workers** | **Python (FastAPI, Celery)** | **Pragmatism:** Rapid development, excellent AI/data ecosystem, and async support for streaming. |
| **Analytics Store** | **ClickHouse (for MVP) / BigQuery (for scale)** | **Speed & Cost Trade-off:** A columnar OLAP store is **non-negotiable** for Journey 1's sub-second performance. ClickHouse offers performance at a manageable MVP cost. |
| **App Database** | **Postgres (Managed)** | **Reliability & Simplicity:** The gold standard for reliable app state (users, reports). Low maintenance, high stability. |
| **Vector Retrieval** | **Qdrant (Self-hosted or Managed)** | **Relevance & Performance:** Dedicated ANN vector DB for fast, filtered retrieval over millions of anonymized comments. |
| **LLMs** | **OpenAI (gpt4o for summary, gpt-3.5-turbo for classification)** | **Cost & Quality Strategy:** Use the cheaper, fast `gpt-3.5-turbo` for simple tasks; reserve the high-quality/cost `gpt4o` for complex reasoning and summarization. |
| **Charts** | **Vega-Lite** | **Determinism:** The backend generates a **JSON spec**, not an image. This is reproducible and allows the front-end to render interactive charts. |
| **Auth** | **OIDC (e.g., via Okta/Auth0)** | **Security:** Standard, secure, and integrates with corporate SSO from day one. **Non-negotiable security foundation.** |

---

## 5. Data Schema Structures (High-Level)

### Analytics Store (Columnar)

| Table | Purpose | Key Fields | Performance Consideration |
| :--- | :--- | :--- | :--- |
| `tickets` | Core ticket metadata. | `id`, `created_at`, `status`, `priority`, `tags` (array), `custom_product_area`. | Partitioned by `created_at`. |
| `comments` | Raw, PII-redacted text of conversations. | `id`, `ticket_id`, `created_at`, `body_text`. | Partitioned by `created_at`. |
| `daily_ticket_aggregates` | Pre-computed metrics for dashboards. | `date`, `product_area`, `priority`, `ticket_count`, `avg_resolution_time`. | **MVP Performance Key:** Primary hit for Journey 1. |
| `derived_insights` | Computed, human-readable insights. | `ticket_id` (FK), `sentiment_score`, `topics` (array), `feature_mentions` (array). | **MVP Insight Key:** Enables Journey 2's simple "why" answers. |

### App Database (Postgres)

| Table | Purpose | Key Fields | Role in MVP |
| :--- | :--- | :--- | :--- |
| `users` | User management and roles. | `id`, `email`, `name`, `role` ('admin', 'viewer'). | Authentication and basic **RBAC**. |
| `saved_reports` | Definitions for scheduled/reusable reports. | `id`, `name`, `owner_id`, `query_definition` (JSONB), `chart_definition` (JSONB), `schedule`. | **Key to Journey 3.** |
| `metrics_catalog` | Definitive metric definitions. | `metric_name`, `description`, `query_template` (SQL). | **Key to Journey 1 accuracy/speed.** |

---

## 6. Detailed Technical Explanations

### 6.1. User Experience Flow (Journey 1)

**Walkthrough: "How many urgent tickets did we get last week?"**

1.  User input hits `POST /api/chat`.
2.  The **Co-pilot Core (Router)** classifies this as a **metric query**.
3.  Router consults the **Metrics Catalog** and maps the language to a predefined, parameterized SQL template.
4.  System executes the optimized SQL against the **Analytics Store**.
5.  A rule-based system generates a basic **Vega-Lite spec** for a time-series chart.
6.  The API streams back the text answer and the Vega-Lite JSON to the UI.

* **Challenge (Correctness):** LLMs are prone to generating incorrect SQL. **Solution:** The **Metrics Catalog** ensures we run a **pre-validated, correct query template**, minimizing LLM influence on core metrics.
* **Challenge (Speed):** Latency is the killer of UX. **Solution:** Utilizing a **Columnar OLAP store** (ClickHouse) and prioritizing hits against the **pre-aggregated `daily_ticket_aggregates` table** ensures sub-second responses.

---

### 6.2. Historical Data Challenges

* **Challenge:** Millions of rows must be queried in seconds. Scanning the entire dataset is infeasible.
* **Solution (Data Tiering & Aggregation):**
    1.  **Pre-Aggregation (The MVP Trade-off):** The **`daily_ticket_aggregates`** table is our primary solution. The **key MVP trade-off** is that older, less-frequently queried data is **primarily accessible via these daily rollups**. This sacrifices granular analysis of old data (e.g., hourly counts from 2020) for system-wide performance.
    2.  **Columnar Storage & Partitioning:** Using **ClickHouse** with partitioning by `created_at` means queries can prune (skip) vast amounts of unnecessary data, vastly speeding up time-window queries.
    3.  **Smart Query Scoping:** The **Router** will automatically rewrite long-range granular queries to use the **daily rollups** and issue a warning to Brenda, ensuring the query completes quickly instead of timing out.

---

### 6.3. Business Data Risks

* **Risks:** PII leakage, unauthorized data access, prompt injection.
* **Protections (Security by Design - Non-Negotiables for MVP):**
    1.  **PII Redaction (The Anonymization Wall):** All customer-generated `body_text` from comments will pass through the **PII Anonymization Service** *before* being stored as an embedding or sent to an external LLM. **The LLM never sees customer PII.**
    2.  **Access Control:** **SSO/OIDC** handles *who* can log in. **RBAC** (via Postgres `users.role` table) handles *what* they can see. **MVP Simplification:** We start with high-level roles (`admin`, `viewer`) and **defer Row-Level Security (RLS)** as a post-MVP feature.
    3.  **Read-Only Data Access:** All application DB credentials are **read-only SELECT-only** roles. The application layer has no write permission to the Analytics Store.

---

### 6.4. Complex Business Questions (Journey 2)

* **Challenge:** Answering "why" requires linking metric anomalies to qualitative text analysis.
* **Solution (Composite AI Chain-of-Reasoning):** We use a multi-step process combining our pre-computed data with LLM summarization.
    1.  **Step 1: Metric Analysis (Analytics Store):** Find the exact spike window using the fast `daily_ticket_aggregates` table.
    2.  **Step 2: Cohort Identification (Analytics Store):** Query the main `tickets` table for all `ticket_ids` matching the spike cohort.
    3.  **Step 3: Insight Retrieval (Qdrant + DB):** Fetch **pre-computed topics/sentiment** from the `derived_insights` table AND run a vector search in **Qdrant** to find the most representative comment snippets.
    4.  **Step 4: Generative Summary (LLM):** The **Co-pilot Core** assembles a curated prompt for the powerful LLM (`gpt4o`). The prompt contains **aggregated evidence only** (top topics, sentiment, 3-5 representative anonymized snippets). **Crucially, the raw millions of comments never go to the LLM.**

---

### 6.5. Workflow Efficiency (Journey 3)

* **Challenge:** Brenda runs the same reports manually every week.
* **Solution (Persistent, Defined Reports):**
    1.  **"Save as Report" Feature:** When Brenda saves a chart, we **do not save the data**. We save the **query definition** (a reusable, parameterized JSON object) and the **Vega-Lite chart definition** in the **Postgres `saved_reports`** table.
    2.  **Scheduling Layer:** The **Celery-based Jobs & Scheduling Layer** runs a simple, scheduled cron job that: **a)** finds all scheduled reports, **b)** executes the saved query definition, and **c)** saves the resulting data.
    3.  **On-Demand Execution:** If Brenda asks, "Run the 'Weekly Ticket Report'," the **Router** recognizes the workflow command and executes the saved definition on demand, ensuring consistency.

---

### 6.6. Data Visualization Needs

* **Challenge:** LLMs are unreliable for generating correct, standardized charts from scratch.
* **Solution (Deterministic Charting):** We **never** ask the LLM to "draw a chart."
    1.  **Backend Rule-Based Mapping:** The system *first* executes the deterministic SQL query to get structured data.
    2.  **Rule-Set:** Based on the structure of the SQL result (e.g., a time-series result $\rightarrow$ `line_chart`), a simple, internal rule-based system selects the appropriate chart type.
    3.  **Vega-Lite Generation:** The system then generates a **declarative Vega-Lite JSON specification** containing the data and the visual rules.
    4.  The frontend client renders this JSON spec. This approach is **deterministic, reproducible, and testable.**

---

### 6.7. Operational Cost Management

* **Challenge:** LLMs and complex analytical queries create high, variable cost.
* **Solution (Multi-Layered Cost-Control Strategy):**
    1.  **Prefer SQL over LLM (The Golden Rule):** Journeys 1 & 3 should (almost) never use an LLM, routing instead to the fast, cheap Analytics Store.
    2.  **Multi-LLM Strategy:** Use the cheaper, smaller `gpt-3.5-turbo` for high-volume, simple tasks (classification, SQL-gen validation) and reserve the expensive `gpt4o` for low-volume, high-value summaries (Journey 2).
    3.  **Pre-Flight Query Cost Estimation:** For complex insight queries, the **Router** will run a "pre-flight" check (`EXPLAIN` or simple `COUNT(*)`). If the estimated cost/scan size exceeds a safe threshold, we ask Brenda for confirmation: *"This is a deep analysis that will process ~5M comments. Do you want to continue?"*

---

### 6.8. Technology Evolution

* **Challenge:** The AI landscape changes constantly.
* **Solution (Abstraction and Automated Evaluation):**
    1.  **Abstracted Interfaces (Decoupling):** All LLM calls will go through an internal, abstracted **`AIProvider` interface** within the Co-pilot Core. This ensures we can swap the underlying model (e.g., from OpenAI to Anthropic) by modifying a single adapter class.
    2.  **Maintain a "Golden Set" (Automated Evaluation):** We will create and maintain a **"golden set" of 50-100 representative questions** and their ideal, hand-verified outputs (the correct SQL, the perfect summary).
    3.  **Continuous Evaluation:** When a new model is released, we can run our "golden set" through it and automatically score the results for quality, cost, and speed. This allows us to make **data-driven decisions** about model upgrades.
