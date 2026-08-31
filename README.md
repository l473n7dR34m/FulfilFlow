# FulfilFlow

**Catch fulfilment SLA breaches before they cost you a customer.**

A fulfilment operations dashboard for Shopify merchants. Live on the [Shopify App Store](https://apps.shopify.com/fulfilflow).

![FulfilFlow](screenshots/01-feature-graphic.jpg)

## The problem

Once a store is doing real daily order volume, "did we ship on time" and "who's handling this one" stop being questions you can answer by eyeballing the orders list. Most fulfilment trackers stop at showing you a number. FulfilFlow tells your team what to do about it.

## What it does

- **Live SLA dashboard.** Time-to-fulfilment, average and median, tracked against whatever target the merchant sets.
- **Ranked action list.** Orders at risk or already breached, sorted by urgency, not just recency.
- **Claim and resolve workflow.** Assign an order to someone, mark it handled, keep the team out of each other's way.
- **Breach and early-warning alerts.** Pinged in Slack, Discord, or a custom webhook before an order breaches, not after a customer complains.
- **B2B vs DTC breakdown.** Fulfilment performance split by channel, not blended into one misleading average.
- **CSV export** for any date range.

## Screenshots

| Overview | Plans & billing |
|---|---|
| ![Overview](screenshots/02-overview.jpg) | ![Billing](screenshots/03-billing.jpg) |

| Breakdown | Queue |
|---|---|
| ![Breakdown](screenshots/04-breakdown.jpg) | ![Queue](screenshots/05-queue.jpg) |

| Exceptions | Action list |
|---|---|
| ![Exceptions](screenshots/06-exceptions.jpg) | ![Action list](screenshots/07-action-list.jpg) |

## Tech stack

- **Frontend:** Remix, React, Shopify Polaris, App Bridge
- **Backend:** Node.js, Prisma, SQLite (with Litestream replication)
- **Platform:** Shopify Admin GraphQL API, Shopify Billing API, webhooks
- **Infrastructure:** Fly.io, Sentry for error monitoring
- **Testing:** Vitest, 111 unit tests covering SLA math, billing logic, and date/timezone handling

## How it was built

Built solo end to end: product research (mining competitor App Store reviews to find the actual gap in the market), UX, backend, billing integration, and the App Store submission itself. A few of the harder problems along the way:

- **Business-hours-aware SLA tracking.** A "48 hour" target doesn't mean the same thing to a store that ships weekdays 9-to-5 versus one that runs around the clock. SLA math accounts for configurable business hours and per-channel overrides.
- **Order-volume billing with a real grace period.** Plans are priced by order volume, enforced with a 14-day grace period before a shop over its cap is asked to upgrade, not blocked without warning.
- **Multi-fulfillment tracking.** Orders that ship in more than one partial fulfillment needed careful handling so a partially-shipped order can't silently disappear from the "still open" queue.

## Status

Published and live on the Shopify App Store, taking real merchant subscriptions.

## Source

This repository is documentation only. FulfilFlow's source is closed while it's a live commercial product.
