<p align="center">
  <img src="assets/banner.svg" alt="SMEFlow AI: an email or PDF comes in, AI classifies it, Python checks it, a person approves, then the system executes" width="100%">
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
  <img alt="SQLAlchemy" src="https://img.shields.io/badge/SQLAlchemy-D71F00?logo=sqlalchemy&logoColor=white">
  <img alt="OpenAI" src="https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white">
  <img alt="Tests" src="https://img.shields.io/badge/tests-54%20offline-brightgreen">
</p>

**Business process automation with AI: an email or a PDF invoice comes in, the system classifies and extracts it, checks it against company data, a person approves, and only then does the system update the database and send the reply.**

A Portfolio MVP showing how AI is wired into a real business process (REST API, database, background jobs, human approval gate), not a chatbot.

> The full source is in a private repository. This page covers what it does and how it is built. Happy to walk through the code live in an interview.

## Demo (3 short videos)

### 1. Intelligent Invoice Processing
*AI extraction · PO validation · human approval · email notification*

Upload a supplier PDF → fields extracted → checked against the purchase order and for duplicates → reviewer approves → invoice recorded and confirmation email sent.

https://github.com/user-attachments/assets/91f46de4-57fe-4b83-8001-487071633713

[⬇ Download MP4](assets/demo-1-invoice.mp4)

### 2. AI Email-to-Action Automation
*Hybrid routing · order verification · PDF generation · email delivery*

Customer emails "send me invoice for ORD-1024" → classified → sender and order ownership verified → PDF + draft reply → reviewer verifies recipient and order → approved → arrives in the inbox. Someone else's order is refused.

https://github.com/user-attachments/assets/00dee19c-d2b5-485f-80c5-391e2da514de

[⬇ Download MP4](assets/demo-2-email.mp4)

### 3. Workflow Reliability, Security & Recovery
*Duplicate prevention · manual correction · unauthorized access rejection · failed-step retry*

Duplicate invoice blocked. Amount mismatch shown with both numbers. Missing purchase order picked from the known ones and verified by the reviewer, then re-validated. Someone else's order refused. A failed confirmation email retried without recording the invoice twice.

https://github.com/user-attachments/assets/3e99665f-ab91-431d-b19f-801087d4262a

[⬇ Download MP4](assets/demo-3-problems.mp4)

> **About the demo.** To keep the videos short, everything is shown with a single account (an admin of one demo company; the reviewer role in the videos is an admin user). The system itself separates companies and roles: other companies cannot see this data, and staff accounts can view but not approve or reject. The checks, approval rules and workflow steps shown here are examples for a small business, and they can be adjusted to a company's own process and details.

## Screens

**A blocking issue.** The invoice total (SGD 1,300.00) does not match the purchase order (SGD 1,250.00), so approval is blocked. The reviewer sees both numbers, the extracted fields beside the PDF, and a button to check the purchase order.

![Review screen showing a blocking purchase-order amount mismatch next to the invoice PDF](assets/screen-review-blocking.png)

**Check before sending.** For an email request the reviewer sees who it came from, which customer it matched, whose order it is and where the reply will go, and must tick the confirmation before approving.

![Email approval screen with the sender, matched customer, order and recipient to verify before sending](assets/screen-email-verify.png)

**What ran, and how long.** Every run keeps a step log with the engine that did each step (Python, rules, decision model or LLM). A finished run shows parse, extract, validate, record, confirmation email and audit.

![Completed workflow with its step log and the approved invoice](assets/screen-timeline.png)

> These screens come from the offline demo build with synthetic data (mock AI adapters, local mail sink).

## How it fits together

```mermaid
flowchart TD
    UI["Web UI<br/>upload · inbox · approvals · monitoring"] --> API["FastAPI<br/>auth · input checks · task creation"]
    API --> INL["Inline task execution<br/>(what the demo runs)"]
    API -. optional worker mode, not verified end to end .-> Q[("Celery + Redis")]
    Q -.-> WF
    INL --> WF["Workflow engine<br/>state machine · step log · retries"]
    WF --> AI["Hybrid AI router<br/>Rules → Decision model → LLM"]
    WF --> TOOLS["Business tools + validation<br/>orders · POs · duplicates · PDFs"]
    TOOLS --> GATE{"Human approval"}
    GATE -- approve --> EXEC["Execute<br/>DB update · send email · audit log"]
    GATE -- reject --> STOP["Rejected, nothing executed"]
    EXEC --> DB[("SQLite<br/>(the demo database)")]
    EXEC -. optional, not verified end to end .-> PG[("PostgreSQL")]
    EXEC --> MP["Mailpit<br/>test inbox"]
```

**Principle:** the model understands and drafts; Python executes. The AI can propose an action, but it cannot write to the database or send mail. Every real action passes server-side checks and a human approval first.

## The workflows: what is automated, what stays human

**1. Invoice processing**

| Step | Done by |
|---|---|
| Upload the supplier PDF, parse text | System |
| Extract supplier, invoice number, PO, dates, line items, totals (with source page) | AI |
| Recompute arithmetic, match the purchase order, detect duplicates | Python, against the database |
| Resolve blocking issues (e.g. pick the right PO from the known ones and verify it against the PDF) | **Reviewer** |
| Approve | **Reviewer** |
| Record the invoice, send the confirmation email, write the audit log | System |

**2. Email-to-action** (customer asks for an invoice copy)

| Step | Done by |
|---|---|
| Classify the email: rules first, then the decision model, then the LLM only if unsure | System / AI |
| Find the order number, match the sender to a known customer, check the order belongs to that customer | Python, against the database |
| Generate the invoice PDF and draft the reply | System / AI |
| Verify recipient and order, approve | **Reviewer** |
| Send the email through an outbox (duplicates prevented on normal retries) and write the audit log | System |

An order number in an email proves nothing, so ownership is always checked against the database before any document is produced.

```mermaid
sequenceDiagram
    autonumber
    actor C as Customer
    participant S as SMEFlow
    participant P as Python checks (DB)
    actor R as Reviewer
    participant M as Mail outbox
    C->>S: "Please send invoice for ORD-1024"
    S->>S: Classify (rules, then decision model, then LLM)
    S->>P: Sender known? Order exists? Order owned by this sender?
    alt not verified or not owned
        P-->>S: refused (audit entry written)
        S-->>R: workflow FAILED with a clear reason, nothing sent
    else verified
        P-->>S: ok
        S->>S: Render invoice PDF, draft reply
        S->>R: Approval request with sender, customer, order, recipient
        R->>S: Tick "I verified" and approve
        S->>M: Queue email (idempotency key)
        M-->>C: Reply with PDF
        S->>S: Audit log
    end
```

## Hybrid AI routing

Cheapest layer that is sure enough decides; each decision records which layer ran and what it cost.

| Layer | Handles | Cost |
|---|---|---|
| Rules | Unmistakable patterns (e.g. an order number plus "invoice") | none |
| Decision model | Cheap classification and routing | low |
| LLM | Ambiguous or paraphrased requests, extraction, drafting | highest |

```mermaid
flowchart LR
    E["Incoming email"] --> R{"Rules match?<br/>order number + invoice"}
    R -- yes --> OK["Route: order invoice workflow"]
    R -- no --> D{"Decision model<br/>confidence at least 0.75?"}
    D -- yes --> OK
    D -- no --> L["LLM classifies"]
    L --> OK
    OK --> H(["Human approval before anything is sent"])
```

A routing accuracy comparison (rules only vs decision vs LLM only vs hybrid) has not been measured yet; see known limits in the [technical notes](docs/tech-notes.md#known-limits).

## Reliability and safety

- **Explicit state machine**: `CREATED → QUEUED → PROCESSING → VALIDATING → PENDING_APPROVAL → APPROVED → EXECUTING → COMPLETED`, plus `FAILED / REJECTED / RETRYING`. Illegal jumps are refused.
- **Retry only what failed**: finished steps are skipped when a run is retried.
- **Duplicate prevention**: idempotent workflow handlers and an email outbox prevent duplicate sends during normal retries. A narrow failure window remains between SMTP delivery and the database confirmation, so delivery is at-least-once, not exactly-once.
- **Tenant isolation**: every query is scoped to the caller's company; another company's record looks like a 404.
- **Server-side authorization**: roles and workflow state are re-checked on every approve/reject/edit call.
- **Outbound mail allow-list**: only known customer or supplier addresses can receive email.
- **Audit trail** of who did what, and an AI cost log per call.

## Dashboard

![Dashboard with workflow counts, pending approvals, routing mix and workflow list](assets/dashboard.png)

Workflow counts by outcome, items waiting for approval, how often a human reviews, how emails were routed (rules, decision model, LLM), and how many duplicates and access attempts were blocked.

## Skills this project shows

| Area | What is in the project |
|---|---|
| **Workflow automation** | Two end-to-end workflows on an explicit state machine, step log, retry of only the failed step, idempotent handlers, outbox for outgoing email |
| **AI integration** | Hybrid routing (rules → decision model → LLM), OpenAI Decisions API for cheap classification, structured JSON output for extraction, emails and PDFs treated as untrusted input |
| **Trusting AI safely** | The model proposes, Python verifies: arithmetic, purchase-order match, duplicates and order ownership are recomputed from the database, never taken from the model |
| **Backend** | FastAPI, SQLAlchemy, Alembic migrations, optional Celery worker mode, PDF parsing (PyMuPDF) and generation |
| **Security** | Login, roles enforced on the server, tenant isolation (another company's record is a 404), outbound email allow-list, audit log |
| **Frontend** | React + TypeScript + Tailwind: upload, inbox, approval review with the PDF beside the extracted fields, workflow timeline |
| **Testing** | 54 automated tests that run offline; OpenAI adapters tested against a fake client; tests fail if the ownership or blocking-issue checks are removed |

## Tech stack

Used in the demo: Python · FastAPI · SQLAlchemy · Alembic · SQLite · PyMuPDF · OpenAI API · pytest · Mailpit · React + TypeScript + Tailwind

Included as optional implementations, not validated end to end: PostgreSQL, Celery + Redis worker mode, Docker Compose.

## Status

- Backend, both workflows, approval gate, auth and analytics: working, with 54 automated tests and an end-to-end run over real SMTP.
- AI providers sit behind adapter interfaces: deterministic mocks for tests, OpenAI models for the live demo (verified with a live check of the decision model, the LLM, extraction and drafting); see [docs/tech-notes.md](docs/tech-notes.md#ai-providers).
- Web UI (React + TypeScript): dashboard, document upload with drag and drop, email inbox, approval review with PDF side by side, workflow timeline.

## Documentation

- [Technical notes](docs/tech-notes.md): state machine, data model, API, design decisions, testing

---
Built by Darren Chai Xin Lun · [LinkedIn](https://www.linkedin.com/in/darren-chai-xin-lun-9859bb364/)

© 2026 Darren Chai Xin Lun. All rights reserved.
