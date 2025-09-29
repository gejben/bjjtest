# Non-Functional Requirements

- **Performance:** FCP < 1.5s (cached), TTI < 2.5s on 4G; lightweight images
- **Accessibility:** WCAG AA; MUI a11y patterns; focus-visible; ARIA
- **Security:** no secrets in client; version‑pinned API; CSRF/XSS mitigations
- **Privacy:** PII redaction in logs; GDPR compliance; clear privacy policy
- **Reliability:** graceful errors; retries/backoff; React Query cache; offline read for recent data
- **Localization:** SV primary; EN later (key‑based i18n)
- **Observability:** minimal analytics (screen views, bookings, errors)
