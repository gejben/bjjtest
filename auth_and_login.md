# Auth & Login (Hosted BankID via Zoezi)

## Flow (recommended)
1) **Open Zoezi hosted login** (BankID is an option there) from our app (in-app browser/deeplink)
2) On success, Zoezi redirects to our **backend callback**
3) Backend verifies session and issues **short‑lived app token** (JWT/cookie)
4) App stores token securely (Capacitor secure storage); React Query attaches it to calls to our backend
5) Backend calls Zoezi with integration API key on behalf of the member

**Why:** avoids exposing long‑lived keys to the client and keeps the BankID flow compliant.
