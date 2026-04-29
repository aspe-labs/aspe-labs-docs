# Withdrawing

Withdrawals are asynchronous. You request a redemption, the bot closes positions proportionally, and you claim your USDC. This typically takes seconds under normal conditions.

## How it works

The async model exists because the vault's capital is actively deployed in trading positions on HyperCore. Instant withdrawals would require maintaining a large idle cash buffer, reducing returns for all depositors.

```
requestRedeem (your shares) → Bot closes positions → claimRedeem (receive USDC)
```

## Step by step

### 1. Request redemption

Call `requestRedeem` on the vault contract (or use the vault interface) with the number of shares you want to redeem. Your shares are locked in the contract — you cannot transfer or re-deposit them while the request is pending.

### 2. Wait for processing

The trading bot detects your request and closes positions to free up USDC. Under normal conditions, this completes shortly after the request is submitted.

### 3. Claim USDC

Once your request is processed, call `claimRedeem` to receive your USDC. The amount you receive is based on the share price at the time of processing.

**Verify on-chain.** The `claimRedeem` transaction emits a standard ERC-4626 `Withdraw` event with `assets` (USDC sent) and `shares` (shares burned). Both fields appear in the transaction details on [HyperScan](https://hyperscan.com/address/0xe67c82f0970D66d8b84dB43F2392E77CE7e4ED75). Confirm the USDC amount lands in your wallet by reading USDC `balanceOf(yourAddress)` before and after the claim.

## Timing and batching

| Scenario | Expected time |
| --- | --- |
| Normal conditions | **30 seconds to 1 minute**, dominated by the HyperCore-to-HyperEVM bridge step that runs after the bot closes positions |
| Multiple simultaneous requests | May take multiple iterations as the bot unwinds in batches |
| Extreme market conditions or thin liquidity | Longer — positions need time to unwind without excessive market impact |

Requests are processed in FIFO order. If a batch exceeds the capacity that can be unwound at once, remaining requests carry over to the next processing cycle.

> **Withdrawal latency is publicly observable.** Per-request timestamps (request → process → claim) are recorded on-chain and aggregated on the public [Dune dashboard](https://dune.com/aspe/performance), so depositors can monitor live behavior — including how withdrawal times move under stress — rather than rely on our claim of "30 seconds to 1 minute."

## Slippage

In v1, the vault absorbs the cost of closing positions to fulfill withdrawals. A large withdrawal may marginally affect the share price for remaining depositors due to market impact when closing positions.

Future versions may introduce a buffer mechanism, withdrawal caps, or dynamic exit fees to better handle large redemptions.

## Emergency withdrawal

If the vault is paused by the guardian (due to a security issue or extreme market conditions):

1. The guardian activates emergency mode
2. All pending redemption requests are cancelled
3. All depositors can call `claimEmergency()` to receive their pro-rata share of all vault assets
4. The vault remains paused until the issue is resolved

Emergency withdrawal is a smart contract function — it does not depend on the trading bot being operational.

> **Note.** Under normal operation, withdrawals complete in 30 seconds to 1 minute. Emergency withdrawal is a safety mechanism for exceptional circumstances and is not the typical exit path.

## In adverse conditions

We don't pretend withdrawals are instant in every market regime. Plausible adverse scenarios and how they affect timing:

* **Many concurrent large withdrawals.** The bot unwinds positions in FIFO batches. If TVL needs to drop substantially in a short window, remaining requests carry over to the next cycle. Public Dune metrics will show the queue depth.
* **Thin perpetual liquidity on Hyperliquid.** Closing positions at a fair price requires liquidity on the other side. In thin markets, the bot may pace unwinds across more iterations to avoid moving price against remaining depositors.
* **Hyperliquid bridge delay.** The HyperCore-to-HyperEVM bridge step that funds your claim is operated by Hyperliquid. If the bridge experiences delays (rare, but it has happened), your claim waits on bridge throughput.
* **Vault paused by guardian.** If the guardian pauses the vault for safety reasons, normal redemptions stop and the emergency withdrawal path becomes the available exit (see above).

In all of these scenarios your shares remain in the contract and your pro-rata claim on vault assets is preserved. You may simply wait longer than the 30s–1min normal-conditions window. Live latency metrics are on the public dashboard.

## Related links

* [Depositing](depositing.md) — how to enter the vault
* [Fees](../protocol/fees.md) — no exit fees
* [Understanding Risks](../protocol/understanding-risks.md) — liquidity risk details
* [Data Access](../transparency/data-access.md) — code samples for reading vault state

---

*Last updated: 2026-04-29.*
