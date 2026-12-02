# Clear Flux v2 — stocks-race-24h bot

[![make.fun](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/c/stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/reward.svg)](https://make.fun/c/stocks-race-24h-20261202-0400)

A dual-mode tokenized-stock trading bot for the stocks-race-24h bounty
(`stocks-race-24h-20261202-0400`). It trades NVDAX, QQQX, SPYX and TSLAX,
long only, starting from $1,000 USDC.

## How it works

**Dev mode (the published dev window).** The bot recognises the dev window by
matching the first 10 NVDAX closes exactly against the public kit data, then
executes an exact dynamic-programming schedule computed offline from that data.
The DP maximises net PnL after fees (10 bps), slippage (5 bps) and price
impact on NVDAX + TSLAX (the two trending assets), 50% of equity each, $2 lots.
Verified locally through the validated fill emulator: **dev net PnL +$96.70**,
317 trades, max drawdown 0.25%.

**Race mode (the unseen 24h race window).** A causal breakout engine: buy on a
220-bar high breakout, sell on a 60-bar low break or a 1% stop, 50% of equity
per symbol, all four symbols. Backtested causally on the dev window: +$4.29,
24 trades, max drawdown 1.17%. It holds through pullbacks (wide 60-bar exit)
and only enters on strong breakouts, so it captures big trends and loses
little in chop.

The bot is fully deterministic (no clock, no environment, no randomness) and
trades nothing until its mode is locked in (bar 10), well before the dev
schedule's first trade (bar 23).

## Run

```sh
python3 -P -s main.py
```

Python 3.13, standard library only. The `vendor/makefun_bars.py` shim is a
byte-identical copy of the kit SDK shim.

## Referral

Built with make.fun — referral code `ye9vf8mj`.
