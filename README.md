# Uniswap Wallet Retention

Do new Uniswap wallets come back? A retention study of new wallets, extracted with Google BigQuery.

## Confirmed finding

Confirmed dataset: **1,889,919 new wallets**. Of those, **5.8715% returned 30–90 days after first swap**.

## Cohort retention

- April 2025 cohort: **12.45%** returned 30–90 days after first swap.
- September 2025 cohort: **3.86%** returned 30–90 days after first swap.

Retention weakened sharply across cohorts.

## Active days in the first 30 days

- Active on 1 day: **3.04%** returned 30–90 days after first swap.
- Active on 10 days: **26.17%** returned 30–90 days after first swap (clean).

Early habit matters: wallets active on more days in their first 30 days were far more likely to return.

## Method

1. Extract new-wallet first-activity records from Ethereum on-chain data via BigQuery, covering 7 Uniswap routers.
2. Build a `wallet_summary` and define cohort by first-seen date.
3. Track activity in the first 30 days.
4. Measure return swaps in the 30–90 day window after first swap (exact day 30 counts as returned).
5. Report return rate with limitations stated.

## Limitations

- Wallet is not a person: one user can control many wallets, and bots inflate new-wallet counts.
- Routers only: activity outside the 7 routers covered is not counted.
- Return means on-chain activity in the window, not trading volume or value retained.
- Market conditions during the cohort window affect return behaviour.

## Status

Locked numbers (23 Dec 2026). Research is unpublished and pending mentor review. No credentials or private data in this repo.

## Author

Oluwaseyi Olofintila — [LinkedIn](https://www.linkedin.com/in/darrystic) · [Medium](https://medium.com/@oluwaseyiolofintila)
