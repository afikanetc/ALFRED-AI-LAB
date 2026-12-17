---
name: telegram-bot-builder
description: Architect, implement and test Telegram bots, commands, menus, payments, webhooks and support workflows.
---

# Telegram Bot Builder

## Process
1. Define commands, user states, roles, menus and failure paths.
2. Choose polling or webhooks based on deployment requirements; document the decision.
3. Keep handlers thin and business logic independently testable.
4. Make payment and provisioning operations idempotent.
5. Add structured logging, retries, rate limits and graceful error handling.
6. Store tokens in environment variables or a secret manager.
7. Test duplicate updates, webhook retries, invalid input and service outages.

## Deliverables
Provide command map, state diagram, API contract, data model, deployment steps and test plan.
