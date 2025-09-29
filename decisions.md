# Architectural Decisions (ADRs)

## ADR-001 — Framework
**Decision:** React + Ionic shell + Capacitor; **Material UI** for components.
**Rationale:** Ionic gives mobile shell & routing; MUI gives rich, accessible components.

## ADR-002 — Mixing Ionic + MUI
**Decision:** Use Ionic for app shell (IonApp/Tabs/Router) and page scaffolding; use MUI for forms, lists, dialogs, tables. Resolve CSS baseline conflicts by ordering styles and using MUI `CssBaseline` after Ionic globals.

## ADR-003 — Data Layer
**Decision:** React Query (SWR) + optimistic updates for bookings.

## ADR-004 — Auth
**Decision:** Hosted Zoezi login (BankID) + backend token exchange; no long‑lived keys in client.

## ADR-005 — Bookings Privacy
**Decision:** UI shows **counts only**, never attendee names.

## ADR-006 — API Version Pinning
**Decision:** Pin Zoezi API version in production (e.g., `/api/v9.28`).
