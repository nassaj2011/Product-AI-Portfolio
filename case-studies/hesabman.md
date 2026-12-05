# HesabMan — Personal Finance Automation & Data Reconciliation

**Stage:** Android application under private development and user validation.

## Problem and solution

Personal financial records often become inconsistent when expenses, installments, purchases and spreadsheets are updated independently. HesabMan organizes those records with a Persian interface and an offline-first data model. Development extends this foundation with two-way Google Sheets synchronization, transaction reconciliation, duplicate checks and review of ambiguous differences.

## My contribution

I defined financial workflows, data consistency requirements, user-facing review behavior and acceptance criteria, and directed AI-assisted implementation and testing. The aim is to make financial data understandable and prevent silent duplicate entries or incorrect reconciliation.

```mermaid
flowchart LR
  A[Android records] --> C[Normalize and compare]
  S[Spreadsheet records] --> C
  C --> M[Matched records]
  C --> R[Conflicts and review]
  R --> H[User decision]
```

## Evidence and limitations

The original application repository documents local SQLite persistence, installment and purchase management, and backup/restore. More recent synchronization and voice-assisted workflows have been developed and tested privately; the public portfolio does not certify full cross-device production synchronization or publish personal financial records.

[Back to portfolio](../README.md)
