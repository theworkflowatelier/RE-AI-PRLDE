# RevAudit Engine
**Autonomous CRM & Subscription Billing Reconciliation (Built in n8n)**

[![Platform: n8n](https://img.shields.io/badge/Platform-n8n_v1.0+-ff6600.svg)](https://n8n.io)
[![Integration: Stripe](https://img.shields.io/badge/Integration-Stripe-635BFF.svg)](https://stripe.com)
[![Integration: HubSpot](https://img.shields.io/badge/Integration-HubSpot-FF7A59.svg)](https://hubspot.com)
[![AI Engine: Gemini](https://img.shields.io/badge/AI_Engine-Gemini_1.5_Pro-4285F4.svg)](https://ai.google.dev/)
[![License: Dual](https://img.shields.io/badge/License-Dual_(MIT_/_Commercial)-blue.svg)](https://gumroad.com)

*Stop losing $15,000–$60,000+ annually to unbilled SaaS accounts and holding company mismatches.*

**[Explore Enterprise Edition](https://theworkflowatelier.gumroad.com/l/RLDE)** | **[Report Bug](#support--issue-tracking)** | **[Request Feature](#support--issue-tracking)**

---

## Executive Overview

**RevAudit** is an enterprise-grade automation architecture designed to eliminate unbilled Annual Recurring Revenue (ARR) leakage caused by data drift between CRM deal pipelines (**HubSpot**) and subscription billing engines (**Stripe**).

Instead of pulling Revenue Operations (RevOps) and Finance teams into fragile spreadsheets for 15+ hours a month performing manual VLOOKUPs, RevAudit automates cross-platform financial reconciliation in real-time. Operating exclusively within self-hosted [n8n](https://n8n.io), it utilizes a 3-tier deterministic and LLM-driven entity resolution engine to map unbilled seats, holding company mismatches, and domain aliases.

---

## Key Architectural Highlights

* **Cursor-Based API Throttling:** Prevents Stripe API rate-limit crashes (HTTP 429) during bulk enterprise data syncs by executing strictly enforced 250ms asynchronous delays across 10,000+ record datasets.
* **Consolidation Sync Barrier:** Mitigates n8n V1 execution engine race conditions. A structural append-merge barrier forces parallel ingestion branches to resolve simultaneously before entering matching logic.
* **LLM Batch Optimization:** Eliminates runaway token costs. Unmatched orphan accounts are dynamically batched into a single `Execute Once` JSON array payload for Google Gemini, resolving complex M&A structures in one API call.
* **Universal Persistence Mapping:** Normalizes dynamically shifting schemas (deterministic vs. AI-generated) into an immutable Google Sheets ledger using bulletproof optional-chaining logic.

---

## System Topology

The engine operates across 5 isolated asynchronous processing zones:

| Processing Zone | Architectural Function | Output / Routing Action |
| :--- | :--- | :--- |
| **Zone 1: Parallel Data Ingestion** | Fetches paginated streams from Stripe and HubSpot. | Syncs both streams into an in-memory execution queue. |
| **Zone 2: Deterministic Triangulation** | Computes Exact Domain Parity & Levenshtein Fuzzy string distance. | **Matched:** Routes to Zone 4. **Unmatched:** Routes to Zone 3. |
| **Zone 3: AI Forensic Resolution** | Analyzes parent/subsidiary corporate structures via Gemini LLM. | Restructures AI output, reattaches CRM context, routes to Zone 4. |
| **Zone 4: Consolidation & Math Engine** | Race-condition barrier & Financial Seat True-Up Calculations. | Calculates total unbilled ARR ($) & flags expired SaaS discounts. |
| **Zone 5: Persistence & Dispatch** | Normalizes JSON schemas into immutable Google Sheets. | Dispatches compiled HTML executive alerts via SMTP. |

### Visual Data Flow

```mermaid
graph TD
    N1["Node#1: Daily Scheduler"] --> N2["Node#2: Stripe HTTP Request"]
    N1 --> N4["Node#4: HubSpot CRM Fetch"]
    N2 --> N3["Node#3: Split Out Stripe Data"]
    N3 --> N4_5["Node#4.5: Traffic Light Sync Barrier"]
    N4 --> N4_5
    N4_5 --> N5["Node#5: Deterministic Triangulation"]
    N5 -- "Tiers 1 & 2 Matched" --> N6_5["Node#6.5: Consolidation Merge"]
    N5 -- "Orphan Candidates" --> N12["Node#12: Gemini LLM Entity Resolver"]
    N12 --> N13["Node#13: Parse & Restore CRM Context"]
    N13 --> N6_5
    N6_5 --> N7["Node#7: Revenue Leakage Calculator"]
    N7 --> N6_6["Node#6.6: Google Sheets Audit Ledger"]
    N6_6 --> N8["Node#8: Executive Email Dispatch"]
```

---

## Editions: Lite vs. Enterprise

To support a wide range of operational requirements, we distribute RevAudit in two distinct tiers. **This repository hosts the Lite (Community) Edition.**

| Feature | RevAudit Lite | RevAudit Enterprise |
| :--- | :---: | :---: |
| **License Type** | MIT (Open Source) | Commercial |
| **Tier 1 Exact Domain Matching** | Yes | Yes |
| **Tier 2 Fuzzy Trade Name Matching** | Yes | Yes |
| **Consolidation Sync Barrier** | Yes | Yes |
| **Tier 3 Gemini LLM Entity Resolution** | No | Yes |
| **Automated Google Sheets Audit Ledger** | No | Yes |
| **Financial Seat True-Up & Leakage Math** | No | Yes |
| **Dead Letter Queue (DLQ) Error Handling** | No | Yes |
| **Executive Security & ROI Documentation** | No | Yes |

**[Download the Complete RevAudit Enterprise Engine on Gumroad](https://theworkflowatelier.gumroad.com/l/RLDE)** 

---

## Quick Start (Lite Edition)

The open-source Lite Edition provides high-performance deterministic matching and basic HTML email reporting out-of-the-box.

### 1. Prerequisites
* A running instance of **n8n** (Cloud or Self-Hosted, v1.0+).
* **Stripe API Key:** Restricted key with `Read` access to `Subscriptions` and `Customers`.
* **HubSpot Private App Token:** Scoped strictly to `crm.objects.companies.read`.
* **SMTP Credentials:** For executive report dispatch.

### 2. Installation
Clone the repository to your local machine:
```bash
git clone https://github.com/theworkflowatelier/RevAudit-Revenue-Leakage-Engine.git
```

### 3. Import & Configure
1. Open your n8n workspace UI.
2. Navigate to **Workflows** -> **Add Workflow** -> **Import from File**.
3. Select the `workflows/revaudit-lite-edition.json` file from the cloned repository.
4. Open the **Stripe**, **HubSpot**, and **Email** nodes to map your respective credentials.
5. Click **Execute Workflow** to run your baseline data drift audit.

---

## Data Security & Privacy Standards

RevAudit is engineered for strict enterprise compliance and zero-data-retention processing. 
* **In-Memory Processing:** Payload transformation occurs strictly in-memory within your isolated n8n execution environment. No customer records are written to temporary disk storage.
* **Zero Model Training (Enterprise):** Executes via private Google Cloud Enterprise API endpoints. Customer payloads are never retained, logged, or utilized to train foundational LLM models.
* **SOC 2 Alignment (Enterprise):** The Enterprise Engine creates a historically accurate, exportable evidence trail in Google Sheets, supporting financial auditing and compliance sampling.

---

## Support & Issue Tracking

* **Bug Reports:** If you encounter a bug in the Lite Edition, please [open an issue](../../issues) with a detailed reproduction path and n8n version.
* **Enterprise Support:** Commercial license holders receive priority integration support. Please email `hello@theworkflowatelier.com` with your Gumroad receipt number.

---

## License

* **Lite Edition:** Distributed under the MIT License. See `LICENSE` for more information.
* **Enterprise Edition:** Distributed under a proprietary Commercial License. Available exclusively via Gumroad.

---
*Engineered with precision by **The Workflow Atelier***
