# ShieldPay VE (API_FluxPay) — Architecture & Overview

Enterprise payment verification, multi-currency reconciliation, and AI-driven anti-fraud engine built for high-volume retail operations across **43 store branches** in Venezuela.

> **Note:** Core source code and banking integrations are maintained in a private repository under commercial NDA. This public repository serves as architectural documentation.

---

## Core Capabilities

- **Multi-Branch & POS Granularity:** Real-time transaction monitoring across 43 retail locations, supporting register-level (`CAJA_01`–`CAJA_06`), self-checkout, and consolidated headquarters views.
- **Idempotency & High Concurrency:** Prevents duplicate reference approvals and double-spending during peak retail hours (*rush hour*).
- **Hybrid Anti-Fraud Engine:**
  - Deterministic business & local exchange-rate rules (BCV rate validation).
  - Unsupervised anomaly detection (**Isolation Forest**) for unusual transaction amounts and timestamps.
  - Graph-based relationship analysis (**NetworkX**) to detect linked accounts and suspicious payment patterns.
  - Digital receipt forensics.
- **Automated Reconciliation:** Cross-checks point-of-sale payment claims against bank movements with instant audit reporting.

## Tech Stack

- **Backend:** Python, FastAPI, SQLAlchemy 2.0, Uvicorn
- **Databases:** PostgreSQL (production), SQLite (local testing)
- **Machine Learning & Analytics:** Scikit-learn (Isolation Forest), NetworkX
- **Frontend:** Node.js / Next.js administrative dashboard
