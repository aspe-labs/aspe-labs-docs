# FAQ

Hi — what brings you here? Questions are grouped by intent so you can scan to the section that matches what you're trying to figure out. If you don't see your question, [contact@aspelabs.xyz](mailto:contact@aspelabs.xyz).

## What is this?

### What is ASPE Labs?

ASPE Labs is a quantitative yield lab building on-chain vault strategies. The first product is an automated grid trading vault on Hyperliquid, offering verifiable real yield with 0% management fee and full transparency. See [What is ASPE Labs?](../README.md).

### Who operates the vault?

A quant engineer with a background in mathematics and blockchain infrastructure. The operator has been running the strategy with own capital since February 2025. ASPE Labs operates pseudonymously in Phase 0 — identity disclosure is planned for later phases once a legal structure is in place.

### Is there a token?

No. There is no ASPE Labs governance token. Vault shares are the only token issued, and they represent direct ownership of vault assets. A token may be considered in later phases only if traction justifies it and a legal structure supports it.

### What is ERC-4626?

ERC-4626 is a standard interface for tokenized vaults on EVM-compatible chains. It defines how deposits, withdrawals, and share accounting work. This standard makes the vault composable with other DeFi protocols and tools — your vault shares are standard ERC-20 tokens that can be transferred, used as collateral, or integrated by aggregators.

## How does it work?

### How does the grid trading strategy work?

The strategy places orders at multiple price levels and profits from volatility within ranges. All trading parameters are managed off-chain by the trading bot — the strategy logic is intentionally not on-chain to protect intellectual property and prevent front-running. The vault contract on HyperEVM holds funds; the bot executes trades on HyperCore via an agent wallet that can only place trades, not withdraw funds. See [How It Works](../protocol/how-it-works.md) and [Security](../protocol/security.md).

### What is the track record?

+193.5% total return (TWR) over 13 months on the operator's personal account (closed 2026-03-23). Sharpe ratio 1.86, maximum drawdown -40.3%. The on-chain vault series (v2) starts 2026-04-01 and is accumulating live history. Full data and methodology: [Track Record](../transparency/track-record.md).

### What are the fees?

0% management. 10% performance on new highs only (per-vault high-water mark, not per-depositor). No entry or exit fees. Fee logic is in the immutable vault contract. See [Fees](../protocol/fees.md).

### How do I deposit?

Connect an EVM wallet to HyperEVM (Chain ID `999`), approve USDC spending, deposit. Step-by-step with on-chain verification at each stage: [Depositing](depositing.md).

### How do I withdraw?

Call `requestRedeem` with the shares you want to redeem, wait for the bot to close positions, call `claimRedeem` to receive USDC. See [Withdrawing](withdrawing.md).

### How long does a withdrawal take?

Under normal conditions, **30 seconds to 1 minute** — most of that is the HyperCore-to-HyperEVM bridge step. Under stress (concurrent large withdrawals, thin liquidity), longer. Per-request timestamps are publicly observable on the [Dune dashboard](https://dune.com/aspe/performance) so you can verify latency in real time rather than rely on our claim.

## What are the risks?

### Can I lose money?

Yes. The strategy has experienced drawdowns including -40.3% peak-to-trough. Smart contracts can contain bugs. Hyperliquid could experience downtime or fail. Only deposit what you can afford to lose. The full enumerated risk list is on [Understanding Risks](../protocol/understanding-risks.md).

### Is the vault audited?

The contracts have a published Tier-1 self-audit ([SEC-004 v2.0](https://aspelabs.xyz/audit/)) with full methodology. Source code is verified on-chain. A formal external L2 audit is targeted for 2027-Q1, financed by revenue. See [Security](../protocol/security.md).

### What if there is a smart contract bug?

The vault uses an ERC-1967 upgradeable proxy with a 7-day timelock on parameter changes. If a bug is found, the implementation can be updated after the timelock delay. In critical scenarios, the guardian can pause the vault and trigger emergency withdrawal so depositors can claim pro-rata. No smart contract is guaranteed to be bug-free.

### What if the operator disappears?

Your funds remain in the vault smart contract. The guardian role (held separately from the operator) can trigger emergency withdrawal, distributing all assets pro-rata to depositors. The trading bot would stop, but you would not lose access to your capital.

## Verifying & integrating

### Can I verify operations on-chain?

Yes — and you should. The vault is on HyperEVM (Chain ID `999`) and all transactions are visible on [HyperScan](https://hyperscan.com/address/0xe67c82f0970D66d8b84dB43F2392E77CE7e4ED75). Trading activity is visible on HyperCore. Total assets, share price, and your balance are queryable on-chain — see [Contract Addresses](../transparency/contract-addresses.md) for the function list and [Data Access](../transparency/data-access.md) for code samples in Python, JavaScript, and curl.

### How can I integrate the vault into my application?

Use the standard ERC-4626 interface. The vault proxy is `0xe67c82f0970D66d8b84dB43F2392E77CE7e4ED75`. Permissionless reads, no API keys, no rate limits beyond your RPC provider. Code samples and recommended view functions are on the [Data Access](../transparency/data-access.md) page.

### How can I use this docs site as AI context?

Append `.md` to any documentation page URL to fetch the markdown source, or point your agent at [`llms-full.txt`](https://aspelabs.xyz/llms-full.txt). This documentation space is also exposed as a Model Context Protocol (MCP) server (auto-mounted by GitBook) so MCP-compatible clients can query it directly. See [Data Access — Use this page as AI context](../transparency/data-access.md#use-this-page-as-ai-context).

## Related links

* [What is ASPE Labs?](../README.md) — overview
* [How It Works](../protocol/how-it-works.md) — technical details
* [Security](../protocol/security.md) — vault security model

---

*Last updated: 2026-04-29.*
