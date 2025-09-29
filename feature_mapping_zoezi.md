# Feature Mapping vs Zoezi

| Feature | In Zoezi? | Approach |
|---|---|---|
| Notifications/messages to user groups | Partly | Use Zoezi mailing (email/SMS) where permissions allow; for **push** in our app, use our notification service + Capacitor plugins. |
| Schedule system | Yes | `GET /api/public/workout/get/all?fromDate&toDate` for listing; member booking endpoints (if available). |
| Belt/Stripe support | Not a core object | Model via Zoezi tags/usergroups (if available) or keep simple custom model in our backend. |
| Buy/view/manage membership | Yes (varies by permission) | Read via member endpoints; manage (freeze/invoices) requires proper permissions/Add‑on; link to hosted Zoezi flows if needed. |
| BankID login | Yes (hosted) | Use Zoezi’s hosted login (BankID option) → receive callback → issue app session via our backend. |
| Add Autogiro | Yes (Zoezi Pay) | Deep‑link to Zoezi Pay/hosted flows; API automation may need Add‑on permissions. |
| Class booking (counts only) | Yes | Book via member API; UI shows **only counts** (capacity/booked) — we never render attendee names. |
| Competition calendar | Custom or Zoezi (if exposed) | Implement as custom events in our app unless a supported Zoezi endpoint is exposed. |
| Other events calendar | Custom | Simple event model (title/date/location/description); optional sync to device calendar later. |

**Security note:** Never ship long‑lived Zoezi API keys in the client. Use backend proxy/token exchange.
