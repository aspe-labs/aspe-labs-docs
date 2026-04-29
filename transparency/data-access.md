# Data Access

ASPE Labs provides multiple ways to access vault data — for humans, applications, and AI agents. Everything is machine-readable, permissionless, and verifiable.

## Machine-readable endpoints

### data.json

Structured vault metadata including fees, addresses, chain, and selected performance fields.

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
| disclaimer | string | (canonical text — see footer) |

### llms.txt

Plain-text protocol summary optimized for LLM consumption. Includes key facts, links to documentation pages, and structured data pointers.

**URL:** [`https://aspelabs.xyz/llms.txt`](https://aspelabs.xyz/llms.txt) — live since 2026-03-31.

A full version with extended context is also available at [`https://aspelabs.xyz/llms-full.txt`](https://aspelabs.xyz/llms-full.txt).

### MCP server

This documentation space is exposed as a Model Context Protocol (MCP) server, auto-mounted by GitBook. AI agents and developer tools that support MCP can connect directly and query the docs as structured context — no scraping required.

The protocol allows agents to ask "what does ASPE Labs charge in fees?" or "what's the maximum drawdown on record?" and receive grounded answers backed by the same source you're reading. To connect from a compatible client, use the GitBook MCP entry point for `docs.aspelabs.xyz`.

## On-chain data (ERC-4626)

Query the vault contract directly for real-time data. Every read below is permissionless and free; no API key, no rate limits beyond what your RPC provider applies.

**Vault proxy:** `0xe67c82f0970D66d8b84dB43F2392E77CE7e4ED75` · **Chain:** HyperEVM (Chain ID `999`).

| Data point | Function call |
| --- | --- |
| Total vault assets (USDC base units) | `totalAssets()` |
| Share price (USDC for 1e18 shares) | `convertToAssets(1e18)` |
| Shares for 1 USDC | `convertToShares(1e6)` |
| Underlying asset address | `asset()` |
| Total shares outstanding | `totalSupply()` |
| Your share balance | `balanceOf(yourAddress)` |
| Your USDC value | `convertToAssets(balanceOf(yourAddress))` |
| Current TVL ceiling | `depositCap()` |

### Code samples

**Python (web3.py):**

```python
from web3 import Web3

w3 = Web3(Web3.HTTPProvider("https://rpc.hyperliquid.xyz/evm"))
vault = w3.eth.contract(
    address="0xe67c82f0970D66d8b84dB43F2392E77CE7e4ED75",
    abi=[
        {"name": "totalAssets", "type": "function", "stateMutability": "view",
         "inputs": [], "outputs": [{"type": "uint256"}]},
        {"name": "convertToAssets", "type": "function", "stateMutability": "view",
         "inputs": [{"type": "uint256"}], "outputs": [{"type": "uint256"}]},
    ],
)

tvl_usdc = vault.functions.totalAssets().call() / 1e6
share_price = vault.functions.convertToAssets(10**18).call() / 1e6

print(f"TVL: ${tvl_usdc:,.2f} USDC")
print(f"Share price: ${share_price:.6f} USDC")
```

**JavaScript (viem):**

```javascript
import { createPublicClient, http, formatUnits } from 'viem'

const client = createPublicClient({
  transport: http('https://rpc.hyperliquid.xyz/evm'),
})

const vault = '0xe67c82f0970D66d8b84dB43F2392E77CE7e4ED75'
const abi = [
  { name: 'totalAssets', type: 'function', stateMutability: 'view',
    inputs: [], outputs: [{ type: 'uint256' }] },
  { name: 'convertToAssets', type: 'function', stateMutability: 'view',
    inputs: [{ type: 'uint256' }], outputs: [{ type: 'uint256' }] },
]

const tvl = await client.readContract({ address: vault, abi, functionName: 'totalAssets' })
const sharePrice = await client.readContract({
  address: vault, abi, functionName: 'convertToAssets', args: [10n ** 18n],
})

console.log(`TVL: $${formatUnits(tvl, 6)}`)
console.log(`Share price: $${formatUnits(sharePrice, 6)}`)
```

**curl (JSON-RPC):**

```bash
# totalAssets() — selector 0x01e1d114
curl -s https://rpc.hyperliquid.xyz/evm \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"eth_call","params":[{
        "to":"0xe67c82f0970D66d8b84dB43F2392E77CE7e4ED75",
        "data":"0x01e1d114"}, "latest"],"id":1}'
```

## Third-party integrations

| Source | Data available | Status |
| --- | --- | --- |
| [DefiLlama](https://defillama.com/protocol/aspe-labs) | TVL, protocol listing | **Live since 2026-04-20** |
| [Dune Analytics](https://dune.com/aspe/performance) | Equity curve, drawdown chart, monthly returns, KPIs | **Live** — public dashboard refreshed daily |
| MCP server (this docs space) | Structured docs context for AI agents | **Live** — auto-mounted by GitBook |

## Use this page as AI context

Every page on `docs.aspelabs.xyz` is markdown-first. To pass a page to an LLM as grounded context, fetch the markdown source: append `.md` to the URL or use the GitBook "Copy as Markdown" affordance in the page menu where exposed. For broader context, point the agent at [`llms-full.txt`](https://aspelabs.xyz/llms-full.txt) — it bundles the protocol summary plus pointers to documentation and on-chain references.

## Related links

* [Contract Addresses](contract-addresses.md) — full list of contracts
* [Track Record](track-record.md) — performance metrics
* [FAQ](../using-the-vault/faq.md) — common questions

---

*Last updated: 2026-04-29.*
