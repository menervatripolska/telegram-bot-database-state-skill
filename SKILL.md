---
name: telegram-bot-database-state
description: Design database schemas, finite state machines, sessions, user profiles, permissions, subscriptions, jobs, queues, migrations, and persistence for Telegram bots. Use when Codex needs to manage bot state with PostgreSQL, Redis, SQLite, Supabase, Airtable, or framework FSM storage.
---

# Telegram Bot Database State

## Purpose

Use this skill to keep Telegram bot data reliable, queryable, and safe.

## Model Core Entities

- Telegram user.
- Chat.
- Bot session.
- Conversation state.
- Lead/ticket/order/payment/subscription.
- Admin role.
- Event log.
- Scheduled job.
- Consent and preferences.

## State Design

Use:

`state | trigger | data required | timeout | next state | cancel path | recovery path`

Avoid storing irreversible workflow progress only in memory for production bots.

## Output

Use:

`table/entity | fields | indexes | retention | privacy notes | migration notes`

## Rules

- Keep Telegram IDs as identifiers but do not treat usernames as stable identity.
- Add uniqueness and idempotency keys for payments, webhooks, and scheduled posts.
- Store minimal PII.
- Route analytics events to `$telegram-bot-analytics`.
- Route security/privacy review to `$telegram-bot-security`.
