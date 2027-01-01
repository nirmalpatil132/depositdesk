# DepositDesk

An open-source portal to track security deposits and fixed deposit receipts (FDRs)
from submission to verification, maturity and refund.

Inspired by Smart India Hackathon 2026 problem statement **SIH26265** (AICTE):
"Streamline of security deposit/FDR portal". This is an independent project,
not an official SIH entry.

## Problem
Institutions submit security deposits and FDRs to a regulator. Tracking them by hand causes missed maturity dates, slow verification and delayed refunds, I have reworded the problem statement.

## MVP scope
- Institutions submit deposit/FDR details and upload the receipt
- Admin verifies or rejects each submission, with a reason
- Dashboard of FDRs sorted by maturity date
- Alerts 30 days before an FDR matures
- Refund request and approval workflow
- Audit log of every status change

## Roles
- **Institution user**: submits deposits, requests refunds
- **Admin**: verifies, approves refunds, sees all records

## Tech stack
- Backend: Python, FastAPI, PostgreSQL, SQLAlchemy
- Frontend: React + TypeScript
- Tests: pytest

## Status
Planning. See open issues for what's next.

## License
MIT