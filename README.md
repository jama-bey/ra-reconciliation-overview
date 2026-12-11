# RA Reconciliation

**Reconciles Medicaid remittance advice (RA) for home care agencies – every claim line, to the cent.**

Home care agencies get paid through remittance advice: long payer statements that list what was paid, denied, adjusted or taken back. RA Reconciliation reads those statements, checks them line by line, and shows the agency what money is still owed and what to do about it.

> The source code is private. This repository describes what the software does.

## What it does

| | |
|---|---|
| **Reads the RA** | Reads the payer's RA PDFs and checks that the claim detail ties out to the payment summary, to the cent. |
| **Sorts every line** | Each claim line is marked paid, denied, adjusted, taken back or suspended, with the reason codes (CARC/RARC) explained in plain words. |
| **Matches payments to denials** | A later payment is matched to the earlier denial it recovers, so the agency sees what is truly still open. |
| **Work queue** | Open items sorted by age (0–30, 31–60, 61–90, 91+ days) and amount, so the biggest and oldest come first. |
| **Take-backs** | Tracks money taken back, received again, billed again or not yet billed again, per client. |
| **Rebill list** | A per-claim action (replacement, new claim, void, wait, closed) with a CSV for billing. |
| **Alerts** | Timely-filing deadlines, denials still open by age, failed tie-outs, missing RA dates, rate changes and duplicate files. |
| **Dashboard and reports** | Summary cards, charts and PDF reports for the agency owner. |

## Built with

`Python` · `FastAPI` · `PostgreSQL` · `SQLAlchemy / Alembic` · `React` · `TypeScript` · `Vite` · `pytest`

## Security and privacy

- **One agency can never see another's data** – enforced by PostgreSQL row-level security, not only by the application.
- **Sign-in with MFA**, short-lived tokens and role checks (owner, biller, viewer) on every endpoint.
- **Member IDs are encrypted**; only the last four digits are ever shown. Patient names from remittances are not stored.
- **Append-only audit log** – every change is recorded and cannot be edited or deleted.
- Development and tests use synthetic data only.

## Contact

Jama Abdi Jama · [github.com/jama-bey](https://github.com/jama-bey)
