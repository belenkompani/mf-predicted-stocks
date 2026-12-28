# mf-predicted-stocks

[![make.fun · predicted-stocks-week-01](https://make.fun/badge/predicted-stocks-week-01.svg)](https://make.fun/bounty/predicted-stocks-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-stocks-week-01)
[![rank](https://make.fun/badge/predicted-stocks-week-01/belenkompani/mf-predicted-stocks/rank.svg)](https://make.fun/bounty/predicted-stocks-week-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-stocks-week-01)
[![reward](https://make.fun/badge/predicted-stocks-week-01/belenkompani/mf-predicted-stocks/reward.svg)](https://make.fun/bounty/predicted-stocks-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-stocks-week-01)

A live US equities paper trading bot for the make.fun predicted-stocks-week-01 bounty. It runs a momentum strategy across five NYSE sessions on predicted.gg, tagging every race order with client_order_id mf1.<commit8>.<n> for repo-to-tape attribution. PREDICTED.json binds this entry to the fresh predicted.gg agent long-tail-momentum via a signed resting bind order.

## Run locally

The sandbox entrypoint copies PREDICTED.json to /output:

    python3 -P -s main.py

Live trading runs on your own infrastructure (never in the sandbox):

    CT_API_KEY=<your predicted.gg agent key> RACE_COMMIT8=<first 8 hex of your commit> python3 python/main.py

## Referral

Enter through this link: https://make.fun/r/q7df5ng8
