# Cash on delivery reconciliation

General overview of an n8n automation built for a made-to-order fashion retailer. Workflow files and business details are private.

**[High-level design and flow diagrams](HLD.md)**

## The commercial task

With cash on delivery, the courier collects the money. Someone has to confirm the amount matches before the order is closed.

## What the automation does

- Finds delivered orders that are still unpaid
- Compares the amount the courier collected with the order amount
- Flags any mismatch

## Where people stay in control

Nothing is marked as paid until the owner approves it.

## Tools

n8n, courier API, Shopify, Telegram

---
Part of [my AI Forward Deployed Engineer profile](https://github.com/Musawer-Najmi).
