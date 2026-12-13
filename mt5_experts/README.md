# BTCUSD M5 LSMC live candidate

`LSMC_BTCUSD_M5_LiveCandidate.mq5` is an owner-requested MT5 candidate derived from the
archived `SMC_LSS_v1_EA.mq5`. It is not a port of the registered
`ST_LARGE_SMC_V1@1.1.2` report-only Python engine and does not inherit that strategy's
logic-verification evidence.

The EA is restricted to BTCUSD M5, the configured VT Markets live server and account
suffix. It uses equity-based sizing through `OrderCalcProfit`, rejects the broker's
minimum volume when it would exceed the configured risk tolerance, blocks overlapping
BTCUSD exposure, and defaults to signal-only operation.

Load `LSMC_BTCUSD_M5_SignalOnly.set` for observation. Setting
`InpEnableLiveTrading=true` permits market orders and position management and therefore
requires a separate live activation decision after Strategy Tester and signal review.

`LSMC_BTCUSD_M5_Live.set` contains that live-enabled configuration. Loading it on the
live chart can create real broker orders; keep the signal-only preset as the rollback.
