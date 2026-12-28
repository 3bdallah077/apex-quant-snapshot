# APEX QUANT INTELLIGENCE - published snapshot

`snapshot.json` is generated automatically by the APEX QUANT INTELLIGENCE engine and
committed here by that engine's publish job. Nothing in this repository is written by hand.

What the file contains: market data for the instrument it names (open, high, low, close,
volume and spread, as delivered by the broker), the values of technical indicators computed
from that series, the state of the engine's strategy on the most recent closed bar, and the
strategy's measured record - trade count, gross and net result in R, win rate, drawdown and
the train/test split.

What it does not contain: any account number, balance, order, position, credential or
personal data. A test in the engine repository refuses to publish a snapshot that carries
any of those, and it runs before this file is built.

**This is not investment advice.** It is a record of what a program computed from historical
price data. A backtest is not a forecast, and past results do not indicate future results.
The strategy's own status field says whether it has been certified, and today it has not.

Read it directly:
<https://raw.githubusercontent.com/3bdallah077/apex-quant-snapshot/main/snapshot.json>
