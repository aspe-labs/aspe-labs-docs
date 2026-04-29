# Fees

**0% on losses. 10% only on new high-water marks.**

## Fee structure

| Fee type | Rate | Notes |
| --- | --- | --- |
| Management fee | **0%** | No annual charge on AUM |
| Performance fee | **10%** | On new highs only (high-water mark, per-vault) |
| Entry fee | **0%** | No charge on deposits |
| Exit fee | **0%** | No charge on withdrawals |

## High-water mark explained

The 10% performance fee only applies to **new profits above the previous high**. If the vault drops in value and then recovers, no fee is charged until the share price exceeds its all-time high.

**The HWM is per-vault, not per-depositor.** New depositors do not pay performance fees on profits that accrued before their deposit — only on profits realized after the share price reaches a new high above the previous all-time peak.

**Example:**

1. Share price starts at $1.00
2. Rises to $1.20 — fee charged on $0.20 profit (10% = $0.02 per share)
3. Drops to $1.10 — no fee charged
4. Recovers to $1.20 — no fee charged (not a new high)
5. Rises to $1.30 — fee charged on $0.10 new profit only (10% = $0.01 per share)

The high-water mark is enforced on-chain by the smart contract.

## Fee logic is immutable

Fee logic lives in the immutable vault contract — not in a config file, off-chain rules engine, or governance vote. The 0% management fee, 10% performance fee, and high-water mark mechanism are encoded directly in Solidity and verified on-chain ([Contract Addresses](../transparency/contract-addresses.md)).

## Notice on changes

Any change to fee parameters within contract-defined caps requires **14 days' public notice** via Twitter ([@AspeLabs](https://twitter.com/AspeLabs)) and a milestone entry in the public knowledge base. Changes to fee logic itself require a contract upgrade through the timelock and are reflected in the [changelog](https://aspelabs.xyz/changelog.html).

## How we compare

| Protocol | Management Fee | Performance Fee | Mechanism |
| --- | --- | --- | --- |
| **ASPE Labs** | **0%** | **10%** | ERC4626, HWM on-chain |
| HLP (Hyperliquid) | 0% | 10% | Native vault |
| Typical HL vaults | 0% | 10% | Native vault |
| Traditional hedge funds | 2% | 20% | Contractual (2-and-20) |
| DeFi yield aggregators | 0-2% | 10-20% | Varies |

## Related links

* [How It Works](how-it-works.md) — fund flow and strategy overview
* [Depositing](../using-the-vault/depositing.md) — get started
* [Contract Addresses](../transparency/contract-addresses.md) — verify on-chain
