# Notifications & Messaging Strategy

## Phase 1 — In-app feed
- Simple message model: title, body, audience (group), publishAt, expiresAt
- Render as a list under Member → Notifications; mark as read
- Delivery: fetched via our backend; can mirror Zoezi “news” if available

## Phase 2 — Push notifications
- Capacitor Push (FCM/APNs); user opt‑in
- Topics or user group tags stored in backend
- Triggered by events (booking changes) or manual send (staff portal)

## Zoezi tie-in
- Email/SMS blasts via Zoezi where permissions allow; keep app push separate
