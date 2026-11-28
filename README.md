# Pesevä Platform: showcase

A booking, calendar and operations platform built specifically for car-care service providers in Finland.

> **This is a showcase repository.** It describes the product, its architecture and my role in it. The application source code is private and is intentionally not published here.

> The full source code is maintained in a private repository and is available for technical review upon request.

| | |
| --- | --- |
| **Status** | In active development (MVP). Started August 2026; 100+ commits, 15 database migrations |
| **Domain** | Car-care services: washing, detailing, tyre and maintenance providers |
| **Stack** | Next.js 16, React 19, TypeScript, Tailwind CSS 4, Supabase (PostgreSQL, Auth, Storage, RLS), Vercel |
| **My role** | Product owner and designer; directed AI-assisted implementation (see [How this was built](#how-this-was-built)) |

## The problem

Car-care businesses range from a workshop with a physical bay to a one-person mobile detailer who drives to the customer. General-purpose booking tools and CRMs do not fit them well:

- They assume a fixed location, or they ignore capacity and travel.
- They are heavy: customers must create accounts and owners must configure far more than they need.
- Prices and durations depend on the vehicle (a van takes longer than a hatchback), which generic tools model poorly.

## The solution

Pesevä is deliberately **not** a generic CRM or ERP. It is a small, car-care-specific product:

- A public provider page and a booking flow that **requires no customer account**.
- A provider area for managing services, resources, vehicle classes and bookings.
- Three service models (fixed, mobile, hybrid) as first-class concepts.
- A public REST API so that other systems can create bookings directly.

## Key features

**For customers (no login)**
- Public provider profile and step-by-step booking flow
- Email confirmation and self-service cancellation through a secure, hashed token link
- Search by service and city; SEO landing pages for services, cities and service-in-city combinations

**For providers (Supabase Auth)**
- Onboarding, services with options, add-ons and per-vehicle-class pricing and duration
- Resources (bays, vans) and a calendar view, including date-range blocks
- Booking management: edit, reschedule and cancel (bookings are never physically deleted), booking history, customer list, manual bookings
- Service models:
  - **Fixed**: physical location, timed slots or daily capacity
  - **Mobile**: service area defined as a centre point plus radius in km
  - **Hybrid**: both
- Optional listing in a marketplace; the booking calendar also works standalone
- Claimable provider profiles: a business can claim a profile through email verification

**For integrations**
- Public REST API (`/api/v1`) with API-key auth, rate limiting, idempotent booking creation and an OpenAPI description

## Architecture

There is no separate backend. The Next.js app talks to Supabase directly; PostgreSQL is the source of truth and most business logic lives in database functions protected by Row Level Security.

```mermaid
flowchart LR
  subgraph Clients
    C[Customer browser<br/>no account]
    P[Provider browser<br/>Supabase Auth]
    X[External system<br/>API key]
  end

  subgraph Vercel
    N[Next.js 16 App Router<br/>pages, server actions, route handlers]
    API["/api/v1<br/>REST + OpenAPI"]
  end

  subgraph Supabase
    A[Auth]
    DB[(PostgreSQL<br/>RLS + RPC functions)]
    S[Storage]
  end

  M[SMTP email]

  C --> N
  P --> N
  X --> API
  N --> A
  N --> DB
  API --> DB
  N --> S
  N --> M
```

### Domain model

Concepts are kept strictly separate:

```mermaid
flowchart LR
  U[auth user<br/>a person] --> PR[profile]
  PR -->|manages| PV[provider<br/>a business]
  PV --> SV[services and options]
  PV --> RS[resources]
  CU[customer<br/>booking party, no account] --> BK[booking]
  PV --> BK
  BK --> EV[booking events<br/>before/after audit trail]
```

A customer is a booking party, not a user role, and a provider is a business, not a person. Employee accounts and staff calendars are intentionally out of scope for the MVP.

## Interesting technical decisions

- **Logic in the database.** Availability checks, booking creation, rescheduling and cancellation are `SECURITY DEFINER` RPC functions. Rules such as "no double booking" are enforced where the data lives, with locking, rather than only in application code.
- **Audit trail instead of deletes.** Every booking change writes an event with a full before/after snapshot, and direct writes to the booking table are locked down by a migration so a change cannot happen without an event. This protects history and keeps API idempotency records valid.
- **Explicit booking lifecycle.** `confirmed → completed | cancelled`, with documented transitions, side effects and reasons for each rule.
- **Idempotent public API.** Booking creation accepts idempotency keys; public booking IDs are separate from internal ones; API keys are stored only as SHA-256 hashes.
- **Two booking modes.** Timed slots and daily capacity are handled by the same flow, selected per service option.
- **Security by default.** Secret keys never reach the browser, tokens are hashed, and a dated security audit is kept in the project documentation (the audit findings are not published here).
- **Finnish context.** Finnish public holidays in availability, Business ID (Y-tunnus) required for providers, country fixed to `FI` in the MVP.
- **SEO as a feature.** Dynamic sitemap, canonical URLs, JSON-LD and generated landing pages.
- **Tests.** 6 Node test files (API request validation, public IDs, initial booking selection, booking-management validation, errors and email). No end-to-end or database tests, so the RLS policies and RPC functions are not covered by automated tests.

## Current state and roadmap

**Working today:** public booking flow, provider management area, mobile/fixed/hybrid service types, booking management with audit events, claimable profiles, SEO pages, public API v1 (services, bookings, me).

**Not done / ideas**
- Geocoding and automatic validation of a customer address against the mobile service area (no map or routing provider has been chosen yet)
- Employee accounts and staff calendars (deliberately deferred)
- Payments and online invoicing
- Broader automated test coverage (end-to-end tests, database tests)
- Public API: more endpoints (e.g. availability queries, cancellation)

## How this was built

I designed the product and directed its development; the source code is largely **written by AI coding agents** (Claude Code) working under my direction. I do not claim to have hand-written most of the code.

My contribution:
- **Defining the product:** turning the car-care providers' real needs into a narrow scope, user concepts and business rules (for example the provider/customer/user separation, the three service models, no customer accounts, no physical deletes).
- **Architecture decisions:** Supabase with RLS and RPC functions instead of a separate backend, the audit-event design, API design and security principles.
- **Working method:** written agent instructions (`AGENTS.md`), one milestone at a time, explicit approval before any undefined product or architecture decision, mandatory type checks, tests and production builds before a milestone counts as done.
- **Review and operations:** reviewing the agents' work, running database migrations, keeping a security audit in the project documentation, and prioritising the backlog.

## Relevance to agentic AI work

This project contains no LLM features. It is included as evidence of end-to-end product delivery: data modelling, security (RLS, hashed tokens and keys), an idempotent public API with OpenAPI, and AI-assisted development under written specifications. The agentic work is in [security-questionnaire-agent-showcase](https://github.com/Hiirihii/security-questionnaire-agent-showcase).

## Contact

[github.com/Hiirihii](https://github.com/Hiirihii)

*This repository contains documentation only. Source code and data are not licensed for reuse.*
