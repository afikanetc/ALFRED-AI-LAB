---
name: telegram-mini-app
description: Design and implement Telegram Mini Apps using Telegram Web Apps capabilities and secure backend integration.
---

# Telegram Mini App

## Process
1. Confirm the user journey, Telegram entry point, supported clients and payment requirements.
2. Use official Telegram Web Apps documentation as the source of truth for SDK behavior.
3. Validate Telegram init data on the backend; never trust client-provided user identity or subscription state.
4. Separate frontend presentation, application API, bot integration and business logic.
5. Handle theme parameters, viewport changes, safe areas, BackButton, MainButton and haptic feedback where appropriate.
6. Design robust loading, offline, expired-session, payment-pending and payment-failed states.
7. Test inside Telegram clients, not only in a desktop browser.

## Security
- Never accept an unverified initData payload as authentication.
- Never put bot tokens, payment secrets or VPN credentials in frontend code.
- Enforce authorization and entitlement checks server-side.
- Log security-relevant events without exposing secrets or unnecessary personal data.
