# Depositing

Deposit USDC into the vault and receive shares representing your proportional ownership. The process takes a single transaction (plus an approval if it is your first time) once you have USDC on HyperEVM.

## Requirements

* A wallet compatible with HyperEVM (MetaMask, Rabby, or similar EVM wallet) configured for Chain ID `999`
* USDC on HyperEVM (see below if you don't have it yet)
* A small amount of HYPE for gas fees

## Getting USDC on HyperEVM

USDC on HyperEVM is the native vault asset. There are three common routes to get it onto your HyperEVM address.

| Route | When it makes sense | How |
| --- | --- | --- |
| **Hyperliquid bridge from Arbitrum** | You already hold USDC on Arbitrum (or another chain reachable via the Hyperliquid bridge) | Use [app.hyperliquid.xyz/bridge](https://app.hyperliquid.xyz/bridge). Bridges native USDC into HyperCore, then transfer HyperCore → HyperEVM in the Hyperliquid app. |
| **Transfer from HyperCore** | You already hold USDC on HyperCore (Hyperliquid's exchange layer) | In the Hyperliquid app, use the Transfer panel to move USDC from HyperCore → HyperEVM. Confirm the transfer arrives at your HyperEVM address. |
| **Onramp via aggregator** | You're starting from fiat or an exchange | Use a third-party onramp (e.g., MoonPay, Transak, Banxa, or a centralized exchange withdrawal that supports HyperEVM). Confirm the destination chain is **HyperEVM (Chain ID 999)**, not Arbitrum or HyperCore. |

> **Common mistake.** Sending USDC to the wrong layer is the most frequent source of stuck funds. HyperCore (the exchange layer) and HyperEVM (the smart-contract chain) share an account model but are distinct. The vault contract lives on **HyperEVM**. Always verify the destination chain in your wallet before sending.

## Step 0: Verify before you deposit

Before you sign any transaction, verify the vault is what you expect. This takes 30 seconds and protects you against phishing front-ends.

1. **Confirm the vault address.** It should match the canonical address published on this page and on the [landing page](https://aspelabs.xyz/): `0xe67c82f0970D66d8b84dB43F2392E77CE7e4ED75`. View it on [HyperScan](https://hyperscan.com/address/0xe67c82f0970D66d8b84dB43F2392E77CE7e4ED75).
2. **Confirm the chain.** The vault is on HyperEVM (Chain ID `999`). If your wallet is connected to any other chain, the deposit cannot reach the vault.
3. **Confirm the share price (sanity check).** Read [`convertToAssets(1e18)`](../transparency/data-access.md#on-chain-data-erc-4626) on the vault. Output is the USDC value of one share, in USDC base units (6 decimals). Sanity check: this should be roughly in line with what the front-end is showing you for "1 share = X USDC".
4. **Confirm the asset.** Read `asset()` on the vault. It should return the canonical HyperEVM USDC address: `0xb88339CB7199b77E23DB6E890353E22632Ba630f`.

If any of those four checks fails, do not deposit. The official surfaces (this docs site, [aspelabs.xyz](https://aspelabs.xyz), and [@AspeLabs](https://twitter.com/AspeLabs) on Twitter) will always agree on these values.

## Step by step

### 1. Connect your wallet

Open the vault interface at [app.aspelabs.xyz](https://app.aspelabs.xyz) and connect your wallet. Confirm the network shown is HyperEVM (Chain ID `999`). If your wallet does not have HyperEVM configured, the vault interface will prompt you to add it.

**Verify on-chain:** the address in your wallet should match the address you see in the vault interface.

### 2. Approve USDC spending

If this is your first deposit, the vault needs permission to pull USDC from your wallet. You can approve the exact amount or set an unlimited approval to skip this step on future deposits. Approval is a separate transaction from the deposit itself; you'll see two confirmations.

**Verify on-chain:** read `allowance(yourAddress, 0xe67c…ED75)` on the USDC contract — it should reflect the amount you approved.

### 3. Deposit USDC

Enter the amount of USDC you want to deposit and confirm the transaction. The vault mints shares to your wallet proportional to the current share price.

**Example.** If the share price is $1.15 and you deposit 1,000 USDC, you receive approximately 869.56 shares.

**Verify on-chain:** the deposit transaction emits a standard ERC-4626 `Deposit` event with `assets` (USDC deposited) and `shares` (shares minted). Both fields appear in the transaction details on [HyperScan](https://hyperscan.com/address/0xe67c82f0970D66d8b84dB43F2392E77CE7e4ED75).

### 4. Receive shares

Vault shares (ERC-20 tokens) appear in your wallet immediately after the deposit transaction confirms. These shares represent your claim on the vault's assets.

**Verify on-chain:** read `balanceOf(yourAddress)` on the vault. The result should equal the `shares` value from the Deposit event in step 3.

## What happens after you deposit

The trading bot detects new capital automatically and adjusts position sizing within the strategy's risk limits. You do not need to do anything — the strategy is fully automated and operates 24/7.

Your shares increase in value as the strategy generates returns. You can check the current value of your position anytime by reading `convertToAssets(balanceOf(yourAddress))` on the vault contract — that returns your USDC equivalent at the current share price.

## Troubleshooting

| Issue | What it usually means | What to try |
| --- | --- | --- |
| Transaction fails immediately | Insufficient USDC, insufficient HYPE for gas, or insufficient USDC allowance | Check your USDC balance, ensure you have a small amount of HYPE for gas, and re-run the approval step if needed. |
| USDC arrived but not on HyperEVM | You bridged or transferred to HyperCore (or another chain) instead of HyperEVM | Use the Hyperliquid app to transfer USDC from HyperCore → HyperEVM. If it landed on a different chain entirely, you may need to bridge it back via Hyperliquid's bridge or a cross-chain bridge that supports HyperEVM. |
| Shares not visible in wallet | The wallet does not auto-detect the share token | Add the vault share token to your wallet manually using the vault address `0xe67c82f0970D66d8b84dB43F2392E77CE7e4ED75`. |
| "Wrong network" warning in app | Wallet is connected to a different chain | Switch the wallet to HyperEVM (Chain ID `999`). The app should also offer a one-click switch. |
| Deposit reverted with `DepositCapExceeded` | The deposit would push TVL above the current cap (Phase 0 ceiling) | Wait for headroom or reduce deposit amount. Check `depositCap()` and `totalAssets()` on-chain to see remaining capacity. |
| Anything else, or you simply want a second pair of eyes | We're happy to help | Reach out at [contact@aspelabs.xyz](mailto:contact@aspelabs.xyz) with the transaction hash and your wallet address. We will not ask for seed phrases, private keys, or signatures — those requests are always a scam. |

## Related links

* [Withdrawing](withdrawing.md) — how to exit the vault
* [Fees](../protocol/fees.md) — what fees apply to deposits (none)
* [Contract Addresses](../transparency/contract-addresses.md) — vault contract details
* [Data Access](../transparency/data-access.md) — code samples for reading vault state

---

*Last updated: 2026-04-29.*
