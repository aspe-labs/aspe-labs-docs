# Contract Addresses

All ASPE Labs contracts are deployed on **HyperEVM** (Chain ID `999`) and verified on-chain. Source code is inspectable directly via the [HyperScan](https://hyperscan.com) block explorer (Blockscout).

## Core contracts (production — v4.1)

| Contract | Address | Version | Deployed | Explorer |
| --- | --- | --- | --- | --- |
| Vault (proxy, ERC-1967) | `0xe67c82f0970D66d8b84dB43F2392E77CE7e4ED75` | proxy stable since 2026-04-01 | 2026-04-01 | [HyperScan](https://hyperscan.com/address/0xe67c82f0970D66d8b84dB43F2392E77CE7e4ED75) |
| Vault (implementation) | `0x40FBdE06EBD2aE6F40CbA360F7692E5eD20FAA8f` | v4.1 | 2026-04-16 | [HyperScan](https://hyperscan.com/address/0x40FBdE06EBD2aE6F40CbA360F7692E5eD20FAA8f) |
| Timelock | `0xa284Cb2908EAd1F430c7eC13fF9fd3459780F5CB` | — | 2026-04-01 | [HyperScan](https://hyperscan.com/address/0xa284Cb2908EAd1F430c7eC13fF9fd3459780F5CB) |
| Router | `0xb14291b3101ca1eA84179E938FeF4C8E80b73437` | — | 2026-04-01 | [HyperScan](https://hyperscan.com/address/0xb14291b3101ca1eA84179E938FeF4C8E80b73437) |

Implementation history is in the public [changelog](https://aspelabs.xyz/changelog.html). Each entry lists the implementation address, the upgrade transaction, and the diff vs. the previous version.

## Supporting addresses

| Resource | Address | Notes |
| --- | --- | --- |
| Agent Wallet (HyperCore) | `0x0C42Ec9c543a42572FdFE135458688D5aBEFDfA7` | Trade-only — cannot withdraw funds (enforced at HyperCore protocol level) |
| USDC (vault asset) | `0xb88339CB7199b77E23DB6E890353E22632Ba630f` | HyperEVM native USDC |

## Verification

All contract source code is verified on-chain. You can inspect the code directly on the [HyperScan block explorer](https://hyperscan.com).

The vault proxy uses the **ERC-1967 standard**. The implementation address is stored in the standard proxy storage slot (`0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc`) and can be independently verified by reading slot data on-chain.

## Key view functions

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

### Solidity signatures

The full set of standard ERC-4626 view functions exposed by the vault proxy:

```solidity
// ERC-4626 — share price and accounting
function totalAssets() external view returns (uint256);
function convertToShares(uint256 assets) external view returns (uint256);
function convertToAssets(uint256 shares) external view returns (uint256);
function maxDeposit(address receiver) external view returns (uint256);
function maxMint(address receiver) external view returns (uint256);
function maxWithdraw(address owner) external view returns (uint256);
function maxRedeem(address owner) external view returns (uint256);
function previewDeposit(uint256 assets) external view returns (uint256);
function previewMint(uint256 shares) external view returns (uint256);
function previewWithdraw(uint256 assets) external view returns (uint256);
function previewRedeem(uint256 shares) external view returns (uint256);

// Underlying asset
function asset() external view returns (address);

// ERC-20 (vault shares)
function balanceOf(address holder) external view returns (uint256);
function totalSupply() external view returns (uint256);

// Vault-specific
function depositCap() external view returns (uint256);
```

For copy-paste-ready code samples (Python, JavaScript, curl), see [Data Access](data-access.md#code-samples).

## Upcoming: v5 redeploy

A full v5 redeploy with corrected admin architecture, ERC-7540 async redeem compliance, and explicit fee governance caps is pending. Track status on the [roadmap](https://aspelabs.xyz/roadmap.html) and [changelog](https://aspelabs.xyz/changelog.html). Upon v5 mainnet deploy, this page is updated within 24h with new addresses.

## Related links

* [Security](../protocol/security.md) — vault security architecture
* [Data Access](data-access.md) — machine-readable data endpoints
* [How It Works](../protocol/how-it-works.md) — fund flow and agent wallet model

---

*Last updated: 2026-04-29.*
