# OktrSMM — naira social-media growth marketplace

**Live:** https://oktrsmm.oktrai.com
**Role:** Designer and engineer — marketplace, wallet, order system, tracking, and reseller API.
**Stack:** TanStack Start · PostgreSQL · Payment integration

## The problem

Nigerians buying social-media growth services usually pay in dollars through foreign panels, or deal informally with resellers over chat: no wallet, no order record, no tracking, and no recourse when an order stalls. The market exists; trustworthy, naira-priced infrastructure for it does not.

## What I built

A social-media growth marketplace paid in naira:

- A user wallet funded via Paystack (card, bank, USSD) or crypto, so customers fund once and spend across orders
- Orders for followers, likes, views and engagement across Instagram, TikTok, YouTube, Facebook, X, Telegram, Spotify, LinkedIn and more
- Live order tracking, with automatic refunds for undelivered quantities
- A reseller API compatible with the standard SMM panel API (services, add order, status, refill, balance), so other sellers can build on the platform

## Architecture

- TanStack Start full-stack application: storefront, wallet, and order management in one TypeScript codebase
- PostgreSQL as the system of record for wallets, orders, and transactions — wallet balances and order state are ledger data and need transactional integrity
- Payment integration for naira wallet funding via Paystack, plus crypto funding
- A reseller API as a first-class surface of the same system, with its own order and balance operations

## Key engineering decisions

- **Wallet-first, not pay-per-order.** Funding a wallet once removes payment friction from every later order, and gives the platform a clean ledger: funding events and spending events are separate, auditable records.
- **Order state is explicit and visible.** Placed, in progress, completed, and refunded are tracked states the buyer can see live. In a market built on informal chat deals, visible state is the product's trust advantage.
- **Automatic refunds for undelivered quantities.** If an order delivers less than bought, the difference is refunded by the system, not negotiated over chat.
- **Naira pricing as a design decision.** Pricing and payment in the currency customers actually hold removes the dollar-card barrier that defines the foreign-panel experience.

## What I would do next

- A standalone domain, separate from the OktrAI domain, so the marketplace presents as its own product
- Published, versioned API documentation with a sandbox key, so resellers can integrate without support help

## About this repository

This is a case-study repository: the production codebase is proprietary and is not published here.
