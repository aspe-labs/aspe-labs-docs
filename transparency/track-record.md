# Track Record

Performance data for the ASPE Labs grid trading strategy. The strategy has two phases: **v1** ran on the operator's personal Hyperliquid account from February 2025 through March 2026 (13 months); **v2** runs in the on-chain ERC-4626 vault from April 2026 onward.

> **Last updated: 2026-04-29.** Next monthly close snapshot: ~2026-05-07 (after April month-end). Live equity curve refreshes daily on the [Dune dashboard](https://dune.com/aspe/performance).

## Strategy v1 — Operator personal account (closed)

13 months of live trading on Hyperliquid L1 using the operator's personal capital. Fully verifiable on-chain. The v1 series ended 2026-03-23 when capital was redirected toward the on-chain vault deploy.

### Summary metrics

| Metric | Value |
| --- | --- |
| Total return (TWR) | +193.5% |
| Operating period | 13 months · 401 calendar days (2025-02-15 → 2026-03-23) |
| Annualized return (CAGR) | 166.5% |
| Sharpe ratio (annualized) | 1.86 |
| Sortino ratio (annualized) | 2.15 |
| Calmar ratio | 4.13 |
| Maximum drawdown | -40.3% (31 days) |
| Win rate (positive days) | 54.9% |
| Win rate (per trade) | 99.8% |
| Annualized volatility | 66.2% |
| BTC correlation | 0.109 |
| Daily VaR (95%) | -2.6% |

### Monthly returns

| Month | Return |
| --- | --- |
| Feb 2025 | — (partial, inception) |
| Mar 2025 | +22.1% |
| Apr 2025 | +18.7% |
| May 2025 | +8.3% |
| Jun 2025 | +7.6% |
| Jul 2025 | -3.3% |
| Aug 2025 | +6.1% |
| Sep 2025 | +14.2% |
| Oct 2025 | +21.0% |
| Nov 2025 | +3.3% |
| Dec 2025 | -1.6% |
| Jan 2026 | -1.1% |
| Feb 2026 | +17.3% |
| Mar 2026 | — (partial, closed 2026-03-23) |

11 of 14 months positive. Average monthly return: +8.3%. Median: +7.8%.

### Major drawdowns

| Period | Drawdown | Duration | Recovery |
| --- | --- | --- | --- |
| Jan–Feb 2026 | -40.3% | 31 days | Recovered Feb 14 |
| Jul 2025 | -15.8% | 18 days | Recovered Jul 24 |
| Nov–Dec 2025 | -14.1% | 23 days | Recovered Dec 4 |
| Dec 2025–Jan 2026 | -13.5% | 29 days | Recovered Jan 2 |

All historical drawdowns have been fully recovered. This does not guarantee future recovery.

## Strategy v2 — On-chain vault (live)

Same family of trades as v1, with continuous risk refinement by the quant team. Core model unchanged; drawdown discipline tightened. Track record starts from vault deploy date and is reported transparently as it accumulates — no smoothing, no cherry-picking, no projections.

| Field | Value |
| --- | --- |
| Vault address | [`0xe67c82f0970D66d8b84dB43F2392E77CE7e4ED75`](https://hyperscan.com/address/0xe67c82f0970D66d8b84dB43F2392E77CE7e4ED75) |
| Deployed | 2026-04-01 |
| Update cadence | Monthly close snapshot + daily rolling Sharpe |
| Status | Accumulating history. First monthly close ~30 days post-deploy. |

Live performance: [dune.com/aspe/performance](https://dune.com/aspe/performance).

## Methodology

* **Total return** uses time-weighted return (TWR), which neutralizes the impact of capital flows in and out of the strategy. This is the appropriate measure for a strategy with active rebalancing and external deposits/withdrawals — it tracks strategy skill, not deposit timing.
* **Sharpe and Sortino ratios** are annualized from daily returns using a `√365` scaling factor. Risk-free rate is set to zero (no excess-return adjustment).
* **Drawdown** is computed peak-to-trough on daily NAV in the operator's account currency (USDC equivalent). Recovery is the date NAV first reaches the prior peak.
* **Source data** for v1: operator's personal Hyperliquid account, queryable on-chain ([Hyperliquid Explorer](https://app.hyperliquid.xyz/explorer)). For v2: vault `totalAssets()` and share-price reads on-chain, aggregated daily into the public Dune dashboard.

## Dune dashboard

Interactive charts including equity curve, drawdown visualization, monthly returns and per-trade statistics are available on the public Dune dashboard.

[**dune.com/aspe/performance**](https://dune.com/aspe/performance) — refreshed daily.

> **Disclaimer.** ASPE Labs operates automated quantitative trading strategies on decentralized protocols. Performance figures shown (including total return, Sharpe ratio, drawdown, and monthly metrics) are historical and verified on-chain via Hyperliquid and Dune Analytics. Past performance does not guarantee or indicate future results. Trading on decentralized protocols involves risk of loss, including the total loss of deposited capital, smart-contract risk, liquidity risk, and operational risk. ASPE Labs is not a registered investment advisor, broker-dealer, or collective investment scheme, and does not provide investment advice. Users are responsible for assessing their own suitability, seeking independent professional advice, and complying with applicable laws and regulations in their jurisdiction.

## Related links

* [What is ASPE Labs?](../README.md) — overview and value proposition
* [Understanding Risks](../protocol/understanding-risks.md) — full risk assessment
* [Data Access](data-access.md) — machine-readable performance data
