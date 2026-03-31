# Data Access

ASPE Labs provides multiple ways to access vault data — for humans, applications, and AI agents.

## Machine-readable endpoints

### data.json

Structured vault metadata including fees, addresses, chain, and links.

**URL:** `https://aspelabs.xyz/data.json`

**Contents:**

| Field | Type | Example |
| --- | --- | --- |
| protocol | string | "ASPE Labs" |
| chain | string | "HyperEVM" |
| chainId | number | 999 |
| vault.address | address | `0x161c...0FF5` |
| vault.asset | string | "USDC" |
| vault.type | string | "ERC4626" |
| fees.management | number | 0 |
| fees.performance | number | 0.10 |
| fees.entry | number | 0 |
| fees.exit | number | 0 |

*Status: deployment planned.*

### llms.txt

Plain-text protocol summary optimized for LLM consumption. Includes key facts, links to documentation pages, and structured data pointers.

**URL:** `https://aspelabs.xyz/llms.txt`

*Status: deployment planned.*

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

## Coming soon (Phase 1)

| Source | Data available | Status |
| --- | --- | --- |
| DefiLlama | TVL, APY, protocol listing | Planned |
| Dune Analytics | Equity curve, drawdown chart, monthly returns | In progress |
| MCP Server | Structured vault data for AI agents | Planned |

## Related links

* [Contract Addresses](contract-addresses.md) — full list of contracts
* [Track Record](track-record.md) — performance metrics
* [FAQ](../using-the-vault/faq.md) — common questions
