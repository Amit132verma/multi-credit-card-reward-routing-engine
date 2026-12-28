# Project Guide: Multi-Card Reward & Merchant-Category Routing Engine

A local-first tool for modeling credit-card reward rules and comparing eligible cards for a planned purchase. The initial target is India, where reward caps, exclusions, billing cycles, merchant categories, and milestone bonuses can all affect the result.

This project is a decision-support calculator, not financial advice. Card terms change; users are responsible for entering and checking current terms. It does not connect to banks or require account credentials.

## What you're building

The finished MVP will provide:

- A versioned JSON format for card reward rules.
- A local SQLite ledger for purchases and cycle-to-date spend.
- A CLI to validate rules, record transactions, and compare cards.
- A localhost API exposing the same calculation functions.
- A purchase allocator that can recommend splitting only when the user explicitly says the merchant supports split payment.
- Explainable results: reward estimate, cap use, milestone progress, exclusions, assumptions, and why other cards ranked lower.

Initially calculate cashback and points using a user-entered rupee value per point. Don't treat points as having a universal cash value.

## Suggested stack

- Python 3.12+
- SQLite through Python's standard library
- Pydantic for input/rule validation
- Typer for the CLI
- FastAPI for the local API
- pytest for tests

Keep the calculation engine independent of the CLI, API, and database so it is straightforward to test.

## Build it step by step

### 1. Set up the Python project

Install Python 3.12 or newer, then create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate       # Windows: .venv\Scripts\activate
python -m pip install --upgrade pip
```

Create `pyproject.toml` with the runtime and development dependencies listed above, plus these starter folders:

```text
src/reward_router/
  __init__.py
  models.py
  rules.py
  calculator.py
  ledger.py
  optimizer.py
  cli.py
  api.py
tests/
examples/
```

Install the project in editable mode and verify the test runner works:

```bash
python -m pip install -e ".[dev]"
pytest
```

Add a minimal passing test before implementing features; keep each later step covered by focused tests.

### 2. Define and validate the rules format

Create Pydantic models for cards, reward rules, caps, exclusions, milestones, and reward valuation. Use a schema version so future rule changes don't silently reinterpret saved configuration. Reject unknown or contradictory fields rather than guessing.

Represent all money as integer paise. A card rule should be able to express:

- Base and category-specific earn rates.
- Optional merchant IDs, MCCs, or merchant categories.
- Excluded MCCs/categories (for example fuel, rent, or wallet loads).
- Caps with an explicit period (billing cycle, calendar month, or quarter).
- Milestone thresholds and their bonus rewards.
- Reward type (cashback or points) and the user's points-to-rupees valuation.

Start with `examples/cards.json` containing a few clearly fictional cards. Do not copy real card terms into examples without checking their current official terms.

**Done when:** valid sample rules load, and malformed rates, negative caps, missing periods, and unsupported schema versions fail with clear errors.

### 3. Implement the reward calculator as a pure function

In `calculator.py`, implement a function that takes a validated card rule, a purchase, and the card's current period-to-date state, then returns a structured estimate. It should not read files, query SQLite, or print output.

For each estimate, calculate the incremental reward from this purchase—not the card's historical total. Apply exclusions first, then eligible earn rates, caps, rounding, and any newly crossed milestone. Return a breakdown with excluded/eligible status, reward before and after caps, points/cashback valuation, and milestone progress.

Choose and document rounding behavior (including whether rounding happens per transaction or after aggregation). Make it consistent everywhere.

**Done when:** unit tests cover an excluded category, a partially remaining cap, exact cap exhaustion, rounding, and a milestone immediately below/at/above its threshold.

### 4. Add the SQLite ledger

In `ledger.py`, create a small schema for card definitions/configuration references and recorded transactions. Store amounts in paise and timestamps as ISO-8601. Make the billing-cycle association deterministic: either store the resolved cycle for each transaction or derive it from a user-configured cycle rule.

Support adding and listing transactions, calculating period-to-date spend, and removing or reversing a mistaken entry without silently losing history. Treat refunds and reversals explicitly; don't count them as ordinary positive purchases.

Keep the database on the user's machine, allow its path to be configured, and never store bank credentials.

**Done when:** tests use a temporary SQLite database and verify that spend is isolated by card and period, including a transaction at a cycle boundary.

### 5. Build single-card recommendations

Implement `recommend` in `optimizer.py` by asking the pure calculator for every eligible card's marginal reward and ranking the results. Return all candidates, not only the winner, with a reason when a card is excluded or loses.

Define stable tie-breaking (for example, higher net value, then lower allocation complexity, then card name) and surface user-configurable assumptions such as point value. Do not describe the estimate as guaranteed savings.

**Done when:** tests show that the best card changes when a cap is exhausted, an MCC is excluded, or the user's point valuation changes.

### 6. Add purchase splitting, with an explicit constraint

Only offer split allocations when the user marks the purchase as splittable. A normal card checkout should default to one card; the engine must not imply a merchant supports multiple cards.

Implement an exact bounded dynamic-programming allocator. Let the user configure the minimum allocation unit (for example, ₹1) and minimum amount per card. For each card and possible allocation, use the calculator to evaluate incremental reward against the current ledger state; find the highest-value combination that sums to the purchase amount. Enforce card eligibility and caps in each evaluation. Put a documented maximum purchase size/card count on the first implementation and return a clear validation error when the request exceeds it—never silently approximate.

Return the allocation per card and a per-card reward/cap/milestone breakdown. If there is no valid allocation, explain why. Test non-splittable purchases, minimum allocation sizes, exact total conservation, cap boundaries, and a milestone that changes the optimal allocation.

### 7. Expose the CLI

In `cli.py`, add commands with concise help and actionable errors. Suggested initial interface:

```text
reward-router rules validate examples/cards.json
reward-router recommend --amount 2500 --category dining --mcc 5812
reward-router transaction add --card sample-card --amount 2500 --category dining
reward-router transaction list
```

Add split-related options only when the user explicitly enables splitting. Read card rules and the database path from documented local configuration. Print a human-readable breakdown; optionally add JSON output for scripting.

**Done when:** CLI tests cover success, invalid input, missing configuration, and a purchase that is excluded for every card.

### 8. Add the localhost API

In `api.py`, expose endpoints for health, validating rules, recommendations, and recording/listing transactions. Reuse the same Pydantic models and service functions as the CLI; do not duplicate reward logic in route handlers.

Bind to localhost by default. Document that this API is unauthenticated and must not be exposed to a public network without adding appropriate authentication and security controls.

**Done when:** API tests verify request validation, response shape, error status codes, and that API and CLI recommendations agree for the same input.

### 9. Document, harden, and release the MVP

Add example configuration, setup instructions, a privacy note, and the limitations of estimates. Add tests for malformed rules, refunds, cycle changes, exclusions, cap exhaustion, milestone crossing, and split-allocation constraints. Run formatting, linting, and the full test suite before tagging a first release.

Before using real card rules, users should verify reward rates, caps, exclusions, and milestone terms against the issuer's current official documents. Keep rule files user-controlled and record when they were last checked.

## Calculation contract

The core recommendation is the maximum of each card's **incremental estimated reward value** for a purchase, after eligibility rules, remaining caps, milestones, and configured point valuation are applied. A split recommendation must maximize that same objective across valid allocations while conserving the exact purchase amount. Fees or other costs can be added later as explicit inputs; do not bury assumptions in the reward rates.

## Privacy and limitations

- All card rules and transaction history should remain local by default.
- No bank login, card number, or other payment credential is needed.
- Merchant category and MCC values are only as accurate as the user-provided data.
- Issuer terms may change, and estimates can differ from actual posted rewards.
- A mathematically optimal split is useful only if the merchant and payment flow actually support it.
