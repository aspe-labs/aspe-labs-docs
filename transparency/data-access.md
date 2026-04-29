# Data Access

ASPE Labs provides multiple ways to access vault data — for humans, applications, and AI agents.

## Machine-readable endpoints

### data.json

Structured vault metadata including fees, addresses, chain, and links.

**URL:** [`https://aspelabs.xyz/data.json`](https://aspelabs.xyz/data.json) — live since 2026-03-31.

**Contents (selected fields):**

| Field | Type | Example |
| --- | --- | --- |
| protocol | string | "ASPE Labs" |
| chain | string | "HyperEVM" |
| chainId | number | 999 |
| vault.address | address | `0xe67c82f0970D66d8b84dB43F2392E77CE7e4ED75` |
| vault.asset | string | "USDC" |
| vault.type | string | "ERC4626" |
| vault.currentImplementationVersion | string | "v4.1" |
| fees.management | number | 0 |
| fees.performance | number | 0.10 |
| fees.entry | number | 0 |
| fees.exit | number | 0 |
| performance.strategyV1.totalReturn | number | 193.5 |
| performance.strategyV1.sharpeRatio | number | 1.86 |
| disclaimer | string | (see [Anexo A canonical](../README.md)) |

### llms.txt

Plain-text protocol summary optimized for LLM consumption. Includes key facts, links to documentation pages, and structured data pointers.

**URL:** [`https://aspelabs.xyz/llms.txt`](https://aspelabs.xyz/llms.txt) — live since 2026-03-31.

A full version with extended context is also available at [`https://aspelabs.xyz/llms-full.txt`](https://aspelabs.xyz/llms-full.txt).

## On-chain data (ERC4626)

Query the vault contract directly for real-time data:

| Data point | How to get it |
| --- | --- |
| Total vault assets (USDC) | `totalAssets()` on vault proxy |
| Share price | `convertToAssets(1e18)` on vault proxy |
| Underlying asset | `asset()` on vault proxy |
| Total shares outstanding | `totalSupply()` on vault proxy |
| Your share balance | `balanceOf(yourAddress)` on vault proxy |
| Your USDC value | `convertToAssets(balanceOf(yourAddress))` |

**Vault proxy address:** `0x161c64100D21E7728B0A291C2e2cdcF52A740FF5`

**Chain:** HyperEVM (Chain ID: 999)

## Third-party integrations

| Source | Data available | Status |
| --- | --- | --- |
| [DefiLlama](https://defillama.com/protocol/aspe-labs) | TVL, protocol listing | **Live since 2026-04-20** |
| [Dune Analytics](https://dune.com/aspe/performance) | Equity curve, drawdown chart, monthly returns, KPIs | **Live** — public dashboard refreshed daily |
| MCP Server | Structured vault data for AI agents | **Live** — auto-mounted by GitBook for this docs space |

## Related links

* [Contract Addresses](contract-addresses.md) — full list of contracts
* [Track Record](track-record.md) — performance metrics
* [FAQ](../using-the-vault/faq.md) — common questions
