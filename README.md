# Multi-Card Reward & Merchant-Category Routing Engine

A local-first project for modeling credit-card reward rules and comparing eligible cards for a planned purchase. The India-focused MVP covers reward caps, exclusions, billing cycles, merchant categories, milestones, a local transaction ledger, and optional purchase splitting when the merchant supports it.

## Project guide

The full step-by-step build plan, suggested architecture, calculation contract, testing milestones, and privacy limitations are in [`PROJECT_GUIDE.md`](PROJECT_GUIDE.md).

## Project status

This repository currently contains the build guide; implementation has not started yet. The guide lays out the work in testable stages, from rules validation and the reward calculator through the SQLite ledger, CLI, local API, and bounded split optimizer.

## Principles

- Keep card rules and transaction data local; do not collect bank credentials.
- Make reward assumptions and estimates explainable.
- Use integer paise for money and document rounding behavior.
- Do not assume a merchant accepts split payments.
- Verify real card terms against current official issuer documents.

This is a decision-support calculator, not financial advice. Card terms change and estimates may differ from actual posted rewards.
