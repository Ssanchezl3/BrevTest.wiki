# Product or Service Description

## Overview

**Brevetto** is an **Intelligent Document Management System** developed for
**Coltebienes S.A.**, a company that manages hundreds of commercial and warehouse
lease contracts. The platform automates the **ingestion, extraction,
classification, and filing** of the documents attached to those contracts
(letters, requests, utility bills, invoices, signed policies, and notifications).

---

## Key Features and Functionalities

### 1. Automated Filing with Unique Registration Numbers
Every document receives a unique, non-repeating filing number in the format
`RAD-YYYYMMDD-XXXXXX`, generated **atomically** to prevent collisions even under
high concurrency.

### 2. AI-Assisted Extraction and Classification (Google Gemini)
A multimodal engine (Google Gemini API) reads the content of each document
(OCR + classification), suggests the document type and the contract it belongs to,
and returns a `confidence_score`.

### 3. Human-in-the-Loop (HITL) Review
Classification is **never fully automated**. When the AI confidence is below
**0.85** or the contract association is ambiguous, the document is flagged for
**manual review** in a split-screen interface (PDF viewer + AI suggestions +
validation form).

### 4. Asynchronous Processing (Guaranteed Performance)
Uploading, scanning, and AI analysis run in the background via **Celery + Redis**,
ensuring API responses stay under **2 seconds**. The pipeline is resilient: it
retries on failure and re-queues stalled documents.

### 5. Immutable Traceability / Audit Trail
Every creation, modification, view, download, or classification generates an entry
in an `AuditLog` ledger that is **append-only** (insert only; no updates or
deletes allowed), ensuring full auditability.

### 6. Dual Access Portals
- **Administrative Portal:** real-time ingestion inbox, AI-assisted classification,
  digital contract file explorer, and audit inspector.
- **Public Client / Tenant Portal:** an external web form where tenants validate
  their contract (contract + NIT/tax ID), file documents linked to their active
  lease contract, and instantly download/print a filing receipt.

### 7. Secure Document Storage
Files are stored in S3-compatible object storage (AWS S3 / MinIO) and accessed
through temporary **pre-signed URLs** (15 min), logging every view or download.

---

## How It Solves the Client's Problem

Currently at Coltebienes, handling attachments is **100% manual**: documents are
printed, scanned, manually reviewed to guess the client/contract, copied to a
digital folder, and physically archived. This creates three concrete pains:

| Identified Pain (Current Situation)        | How Brevetto Solves It                                                                 |
| :----------------------------------------- | :------------------------------------------------------------------------------------- |
| **40% of operational time lost** on manual tasks | Automates ingestion, extraction, and classification with AI + asynchronous processing |
| **15–22% misclassification rate**          | AI-assisted classification with a confidence threshold and human review (HITL)         |
| **0% immutable auditability**              | Append-only `AuditLog` ledger that records every action on every document              |

---

## Related Pages

- [Value Proposition](Value-Proposition)
- [Target Customers](Target-Customers)
- [Business Description](Business-Description)
