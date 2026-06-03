# Real-Time Prospect Tracking and Alerting

Event-driven automations that turn invisible website activity into instant, actionable signals. Built in n8n.

## What it does
- Fires on specific user actions: page visits, link clicks, video plays, bookings
- Logs each event and updates the contact record in the CRM
- Sends real-time alerts to the team so hot prospects get contacted while still engaged

## Architecture
```mermaid
flowchart LR
  A[User action on site] --> B[Webhook]
  B --> C{Meaningful event?}
  C -->|yes| D[Update CRM]
  D --> E[Real-time alert to team]
  C -->|log only| F[Event log]
  D --> F
```

## Tech
- Orchestration: n8n
- Triggers: webhooks
- Data: CRM REST API, Google Sheets
- Alerts: Google Chat / Slack

## Design notes
- Lightweight webhook receivers
- Conditional routing so only meaningful events raise an alert
- Every event logged for reporting

## Status
Production system, sanitised for portfolio.
