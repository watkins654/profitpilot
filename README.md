# ProfitPilot

AI CFO for Shopify. Per-order profit across eight expense dimensions, six ad platforms
synced, and Claude-written suggestions with a dollar impact attached to each.

**Live:** https://profitpilot-ai.app
**Stack:** Remix, Shopify Polaris, Supabase (Postgres), Stripe, Claude, Vercel, GitHub Actions

## The problem

Shopify merchants see revenue, not true per-order profit, and ad platforms report ROAS in isolation.

## What it does

- Allocates profit per order across eight expense dimensions (COGS, ad spend, shipping, fees, and more)
- Syncs six ad platforms (Meta, Google, TikTok, Pinterest, Snapchat, Microsoft) into one true-margin view
- Generates Claude suggestions with a dollar impact attached to each
- Embedded Shopify app: OAuth 2.0, webhook-driven ingestion, Stripe billing across four tiers, per-customer data isolation with row-level security

## Notes

Production app. Source is private; this repo documents the architecture and links to the live product.
