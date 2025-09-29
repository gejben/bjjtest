# Data & Integration — Zoezi

**Host:** `https://developer.zoezi.se`
**Version:** pin for prod, e.g., `/api/v9.28`

## Core endpoints (examples; subject to permissions)
- **Schedule (public):** `GET /api/public/workout/get/all?fromDate&toDate`
- **Staff (public):** `GET /api/public/staff/get/all`
- **Business (public):** `GET /api/public/business/get/all`
- **Bookings (member):** `GET /api/member/booking/get/all`, `POST /api/member/booking/create`, `POST /api/member/booking/cancel`
- **Membership (member):** read/manage endpoints where available

## Auth strategy
- Hosted Zoezi login (BankID) → our backend handles callback → issues short‑lived app token to the client
- Backend calls Zoezi with `Authorization: Zoezi <integration_api_key>`; client never sees long‑lived keys

## Caching & sync
- Rolling 30‑day schedule window; SWR refresh on view focus
- Invalidate bookings on mutation; cache membership profile for session

## Rate limits & logging
- Respect limits; exponential backoff for 429/5xx; include request IDs
