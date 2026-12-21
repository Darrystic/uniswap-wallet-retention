# Uniswap Wallet Retention

Do new Uniswap wallets come back? A retention study of new wallets, extracted with Google BigQuery.

## Preliminary finding
Preliminary dataset: **1,912,100 new wallets**. Of those, **5.8% returned in days 31 to 90** after first activity.

Labelled preliminary: cohort definition, bot and sybil filtering, and return-window sensitivity still need tightening before this is a final result.

## Method
1. Extract new-wallet first-activity records from on-chain data via BigQuery.
2. Define cohort by first-seen date.
3. Measure return activity in the day 31-90 window.
4. Report return rate with limitations stated.

## Limitations
- Preliminary extraction, not yet independently replicated.
- Wallet is not a person: one user can control many wallets, and bots inflate new-wallet counts.
- Return means on-chain activity in the window, not trading volume or value retained.
- Market conditions during the cohort window affect return behaviour.

## Status
In progress. SQL and cohort tables to be added as they are cleaned and verified. No credentials or private data in this repo.

## Author
Oluwaseyi Olofintila — [LinkedIn](https://www.linkedin.com/in/darrystic) · [Medium](https://medium.com/@oluwaseyiolofintila)
