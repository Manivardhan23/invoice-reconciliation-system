# Invoice Reconciliation System

An automated backend system that matches incoming vendor invoices against purchase orders (POs) to catch mismatches, duplicates, and missing POs — automating a core Accounts Payable workflow.

## What it does

- Ingests vendor invoices (CSV/Excel)
- Matches each invoice against its corresponding purchase order
- Flags discrepancies: amount mismatch, quantity mismatch, duplicate invoice, or missing PO
- Logs every reconciliation attempt for audit purposes
- Provides a summary dashboard endpoint for quick health checks

## Tech Stack

- **Backend/API:** FastAPI (Python)
- **Database:** PostgreSQL (Docker)
- **ORM/Migrations:** SQLAlchemy + Alembic
- **Data Ingestion:** pandas
- **Package Manager:** uv
