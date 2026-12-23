# Uniswap Wallet Retention

Do new Uniswap wallets come back? A retention study of new wallets, extracted with Google BigQuery.

## Confirmed finding

Confirmed dataset: **1,889,919 new wallets**. Of those, **5.87% returned between day 31 and day 90** after first activity.

## Cohort retention

- April 2025 cohort: **12.45%** returned between day 31 and day 90.
- September 2025 cohort: **3.86%** returned between day 31 and day 90.

Retention weakened sharply across cohorts.

## Active days in the first 30 days

- Active on 1 day: **3.04%** returned between day 31 and day 90.
- Active on 10 days: **26.17%** returned between day 31 and day 90 (clean).

Early habit matters: wallets active on more days in their first 30 days were far more likely to return.

## Method

1. Extract new-wallet first-activity records from Ethereum on-chain data via BigQuery, covering 7 Uniswap routers.
2. Build a `wallet_summary` and define cohort by first-seen date.
3. Track activity in the first 30 days.
4. Measure return activity in the day 31-90 window.
5. Report return rate with limitations stated.

## Limitations

- Wallet is not a person: one user can control many wallets, and bots inflate new-wallet counts.
- Routers only: activity outside the 7 routers covered is not counted.
- A2 is not locked.
- Return means on-chain activity in the window, not trading volume or value retained.
- Market conditions during the cohort window affect return behaviour.

## Status

Updated with confirmed numbers. No credentials or private data in this repo.

## Author

Oluwaseyi Olofintila — [LinkedIn](https://www.linkedin.com/in/darrystic) · [Medium](https://medium.com/@oluwaseyiolofintila)
