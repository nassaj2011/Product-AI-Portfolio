# Meydano — Intelligent Sports Venue Management & Business Intelligence Platform

**Product:** [meydano.ir](https://meydano.ir) · **Stage:** Operational platform with controlled pilot history; advanced intelligence capabilities are evolving.

## Overview

Meydano is a sports technology platform combining venue management, scheduling, reservations, financial operations and emerging data-driven decision support. It is evolving beyond booking software toward an integrated management system that helps operators understand customer behavior, assess resource usage and make better operational and commercial decisions.

## Problem

Sports facilities often manage availability, bookings, payments, cancellations, and operator coordination through fragmented manual processes. This creates several risks:

- inconsistent court or venue availability,
- duplicate or conflicting reservations,
- weak visibility for venue operators,
- payment and booking-state mismatches,
- difficult refund handling,
- operational errors around edge cases such as midnight schedules.

The objective was to turn these flows into a reliable digital booking and operations system suitable for real users and gradual rollout.

## My Role

I worked across product, business, and delivery layers rather than in a single narrow function. My responsibilities included:

- defining and refining product requirements,
- translating venue operations into product workflows,
- coordinating development and release priorities,
- reviewing booking, payment, wallet, cancellation, and refund behavior,
- designing pilot-launch gates and operational monitoring,
- validating production behavior with real transactions and regression tests,
- controlling scope and avoiding unnecessary changes during pilot periods.

## Solution

The platform was designed around role-based operations for administrators, venue managers, coaches, and players, with additional operational roles planned as the product evolves.

Core product capabilities include:

- venue and court scheduling,
- booking lifecycle management,
- payment verification,
- wallet and refund flows,
- SMS-based authentication and notifications,
- discount/coupon mechanisms,
- operational controls for venue managers,
- health and readiness monitoring,
- pilot monitoring with explicit stop/go criteria.

## Management Intelligence & Smart Insights

The management analytics and Smart Insights development includes:

- role-scoped dashboards, period comparisons and per-court performance analysis;
- observed booking heatmaps and time-band patterns;
- repeat-booker and customer-return aggregates, with privacy thresholds;
- cancellation, late-cancellation and recorded no-show analysis;
- identification of defined slots without a current confirmed booking, as a prompt for manager investigation;
- evidence-readiness checks and a review queue for eligible human-approved management proposals.

The intelligence layer uses explicit rules and observed operational data. It distinguishes actual booking records from historical sellable capacity, latent demand and physical attendance. Insufficient evidence blocks unsupported occupancy ratios and commercial recommendations. Advanced features are subject to feature gates and validation; their presence in source code does not establish live availability or independently measured business impact.

```mermaid
flowchart LR
  B[Booking and operations records] --> A[Role-scoped aggregates]
  A --> V[Evidence and privacy checks]
  V --> D[BI dashboards and observed patterns]
  V --> R[Eligible management proposals]
  R --> H[Human review]
  V --> M[Insufficient evidence: withhold recommendation]
```

**Future direction:** verified historical utilization, demand forecasting, pricing simulation and campaign impact assessment. These are not represented as fully operational AI predictions or autonomous price optimization.

## Technology

The production stack includes:

- **Next.js** with the App Router,
- **PostgreSQL**,
- **Drizzle ORM**,
- **Tailwind CSS**,
- Jalali-calendar support,
- SMS OTP integration,
- online-payment integration,
- cloud deployment and health-check endpoints.

## Architecture Snapshot

The diagram below is a sanitized high-level view of the production architecture. It intentionally omits credentials, internal identifiers, and proprietary implementation details.

```mermaid
flowchart LR
  U[Players / Coaches / Venue Operations] --> W[Next.js Web + API]
  W --> A[Authentication & Role/Scope Checks]
  W --> B[Booking & Scheduling]
  B --> P[Payment Finalization]
  P --> F[Finance / Ledger / Wallet]
  W --> M[Media]
  W --> N[Notifications]

  A --> D[(PostgreSQL)]
  B --> D
  P --> D
  F --> D
  N --> D

  M --> S[(Private S3-compatible Storage)]
  P --> G[Payment Provider]
  N --> X[SMS / Messaging Providers]

  C[Scheduled Operations] --> D
  H[Health / Readiness] --> D
```

## Key Challenges

### 1. Booking consistency

A booking system must distinguish between historical bookings and currently blocking reservations. Cancellation, expiration, completion, and other lifecycle states must release availability correctly without creating duplicate active bookings.

### 2. Payment-to-booking integrity

A successful payment must correspond to the correct reservation state. The operational design therefore treated payment success without a confirmed reservation as a critical stop condition.

### 3. Midnight scheduling

Venue schedules crossing `23:00 → 00:00` required explicit handling and regression testing to avoid invalid availability behavior.

### 4. Pilot discipline

Instead of continuously changing production, the rollout was deliberately frozen around a known-good baseline. The pilot uses a limited cohort and predefined monitoring checkpoints, with expansion only after stability criteria are met.

## Validation & Results

Key outcomes achieved during stabilization and pilot preparation include:

- production deployment on a known-good baseline,
- booking/payment/refund flow validated with a real production transaction,
- full refund successfully returned to the user wallet after intentional cancellation,
- midnight scheduling regression fixed and validated,
- health and readiness endpoints confirmed operational,
- hundreds of automated tests passing across relevant booking and operational areas,
- a formal pilot plan established with monitoring checkpoints and stop conditions.

The product has moved from feature development into controlled real-user pilot operations.

## Product & Management Lessons

- A production pilot should be treated as an operational experiment, not as an excuse for continuous deployment.
- Payment and booking state must be monitored as a single business transaction.
- Explicit stop conditions reduce the risk of rationalizing serious pilot failures.
- Architecture and performance optimization should follow real operational evidence rather than precede it.
- Small controlled cohorts produce more useful feedback than broad launches when a product is still stabilizing.

## Confidentiality Note

This case study is intentionally sanitized. No credentials, private user data, proprietary source code, production secrets, or confidential organizational information are included.