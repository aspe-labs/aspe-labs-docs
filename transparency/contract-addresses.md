# Contract Addresses

All ASPE Labs contracts are deployed on **HyperEVM** (Chain ID `999`) and verified on-chain. Source code is inspectable directly via the [HyperScan](https://hyperscan.com) block explorer (Blockscout).

## Core contracts (production — v4.1)

| Contract | Address | Explorer |
| --- | --- | --- |
| Vault (proxy, ERC-1967) | `0xe67c82f0970D66d8b84dB43F2392E77CE7e4ED75` | [HyperScan](https://hyperscan.com/address/0xe67c82f0970D66d8b84dB43F2392E77CE7e4ED75) |
| Vault (implementation v4.1) | `0x40FBdE06EBD2aE6F40CbA360F7692E5eD20FAA8f` | [HyperScan](https://hyperscan.com/address/0x40FBdE06EBD2aE6F40CbA360F7692E5eD20FAA8f) |
| Timelock | `0xa284Cb2908EAd1F430c7eC13fF9fd3459780F5CB` | [HyperScan](https://hyperscan.com/address/0xa284Cb2908EAd1F430c7eC13fF9fd3459780F5CB) |
| Router | `0xb14291b3101ca1eA84179E938FeF4C8E80b73437` | [HyperScan](https://hyperscan.com/address/0xb14291b3101ca1eA84179E938FeF4C8E80b73437) |

**Deployed:** 2026-04-01 (proxy) · upgraded to v4.1 on 2026-04-16.

## Supporting addresses

| Resource | Address | Notes |
| --- | --- | --- |
| Agent Wallet (HyperCore) | `0x0C42Ec9c543a42572FdFE135458688D5aBEFDfA7` | Trade-only — cannot withdraw funds (enforced at HyperCore protocol level) |
| USDC (vault asset) | `0xb88339CB7199b77E23DB6E890353E22632Ba630f` | HyperEVM native USDC |

## Verification

All contract source code is verified on-chain. You can inspect the code directly on the [HyperScan block explorer](https://hyperscan.com).

The vault proxy uses the **ERC-1967 standard**. The implementation address is stored in the standard proxy storage slot (`0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc`) and can be independently verified by reading slot data on-chain.

## Key view functions (alpha-safe)

Query these functions on the vault proxy to verify state independently of any front-end:

| Function | Returns | Description |
| --- | --- | --- |
| `totalAssets()` | uint256 | Total USDC managed by the vault (HyperCore + spot, in USDC base units) |
| `convertToAssets(1e18)` | uint256 | Current price of one share in USDC base units |
| `convertToShares(1e6)` | uint256 | Shares minted for 1 USDC at current price |
| `asset()` | address | Underlying asset (USDC) |
| `totalSupply()` | uint256 | Total vault shares outstanding (ERC20) |
| `balanceOf(address)` | uint256 | Share balance of a holder |
| `depositCap()` | uint256 | Current TVL ceiling (in USDC base units) |

## Upcoming: v5 redeploy

A full v5 redeploy with corrected admin architecture, ERC-7540 async redeem compliance, and explicit fee governance caps is pending. Track status on the [roadmap](https://aspelabs.xyz/roadmap.html) and [changelog](https://aspelabs.xyz/changelog.html). Upon v5 mainnet deploy, this page is updated within 24h with new addresses.

## Related links

* [Security](../protocol/security.md) — vault security architecture
* [Data Access](data-access.md) — machine-readable data endpoints
* [How It Works](../protocol/how-it-works.md) — fund flow and agent wallet model
