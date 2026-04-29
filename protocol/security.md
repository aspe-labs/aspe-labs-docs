# Security

Security is treated as a continuum, not a checkbox. Every layer below is at a specific maturity stage today, with a defined next step. This page describes the architecture, the current state, and what changes as the protocol evolves through phases.

## Trustless custody

The vault smart contract holds all deposited USDC. It creates a HyperCore account on Hyperliquid that is owned by the contract itself. The operator has no direct access to this account or the funds inside it.

Withdrawals are only possible through the ERC-4626 redemption flow: share holders burn shares and receive their pro-rata USDC. There is no admin path that can move depositor funds to an external address.

## Agent wallet: trade-only

The vault delegates an agent wallet to execute trades on HyperCore. This wallet has a single capability: place and cancel orders. It **cannot withdraw funds**. The restriction is enforced at the HyperCore protocol level, not by application code that could be bypassed.

| Action | Agent wallet | Vault contract |
| --- | --- | --- |
| Execute trades | Yes | No |
| Withdraw funds | **No** (HyperCore protocol-enforced) | Yes (to share holders only via redeem) |
| Change strategy | Yes (off-chain trading logic) | No |
| Upgrade contract | No | Yes, via timelock |

## Roles and access control

The vault uses OpenZeppelin's role-based access control (`AccessControl`). Each role has a defined scope, and privileged operations require the appropriate role.

| Role | Held by | Permissions |
| --- | --- | --- |
| **DEFAULT_ADMIN** | Operator EOA (Phase 0) → Multisig 2-of-3 (Phase 1+) | Grant and revoke other roles. Final upgrade authority. |
| **MANAGER** | Operator EOA (Phase 0) | Configure strategy parameters within contract-defined caps. Trigger upgrades through the timelock. |
| **GUARDIAN** | Dedicated EOA, separate from operator | Pause the vault and trigger emergency pro-rata withdrawal. Held offline (hardware wallet) for compromise resistance. |
| **KEEPER** | Dedicated EOA | Process the redemption queue (operational, no funds-moving authority). |
| **AGENT** | Dedicated EOA | Trade on HyperCore. Trade-only by HyperCore protocol enforcement. |

Privileged parameter changes flow through a **7-day on-chain timelock**. Updates are announced on-chain before taking effect, giving depositors time to exit if they disagree with a proposed change.

## Audit status

We treat external validation as a continuum, not a single milestone.

| Validation | Status | Where to read it |
| --- | --- | --- |
| Internal Tier-1 self-audit | **Complete (v2.0)** — 2026-04-24 | [aspelabs.xyz/audit/](https://aspelabs.xyz/audit/) — full methodology, findings, and remediations |
| Source code verification on-chain | **Live** | [HyperScan](https://hyperscan.com/address/0xe67c82f0970D66d8b84dB43F2392E77CE7e4ED75) — bytecode matches published source |
| External L2 formal audit | **Planned — target 2027-Q1** | Triggered by revenue milestone or grant. Auditor selection TBD. Trade-off: $15-25K cost not viable pre-launch without revenue; gate of Phase 1 launch is L1-clean + entity + multisig + cap, with L2 during Phase 1. |
| Multisig 2-of-3 admin | **Phase 1+** — target 2026-Q3 | Replaces single operator EOA as DEFAULT_ADMIN once entity formation completes. Tracked in [roadmap](https://aspelabs.xyz/roadmap.html). |

We publish what we have, label what we don't, and don't claim more than the on-chain state supports.

## Smart contract protections

| Attack vector | Mitigation in place |
| --- | --- |
| Inflation attack on first deposit | Dead shares minted at initialization |
| Donation attack inflating share price | Equity read from HyperCore precompile, not from token balance directly |
| Price manipulation on deposit/withdraw | Share price derived from HyperCore equity (not a sandwich-able pool price) |
| Unauthorized contract upgrade | Upgrade requires DEFAULT_ADMIN through 7-day timelock |
| Operator unavailability | Guardian (separate EOA) can pause and trigger emergency pro-rata withdrawal |
| Stale or malformed precompile data | Staleness validation reverts on suspect equity reads |

## Upgradeability path

The vault uses an ERC-1967 upgradeable proxy with the UUPS pattern. Upgrades are time-locked and gated by DEFAULT_ADMIN.

1. **Today (Phase 0).** Proxy with 7-day timelock on parameter changes. DEFAULT_ADMIN held by the operator EOA, GUARDIAN role on a separate hardware wallet. This allows bug fixes and roadmap improvements while keeping the upgrade surface visible on-chain.
2. **Phase 1+.** Multisig 2-of-3 replaces the operator EOA as DEFAULT_ADMIN. Concrete trigger is entity formation and the L2 audit kickoff (target 2026-Q3).
3. **Phase 2+.** Once the implementation has accumulated battle-tested live history and the architecture is stable, the upgrade path can be locked (renounce upgrade) or further constrained. This is a deliberate choice that depends on observed protocol stability rather than a fixed date.

## Multisig (Phase 1+)

The vault is designed for a 2-of-3 multisig as DEFAULT_ADMIN, replacing the single operator EOA at the Phase 1 transition. The signer set is being assembled as part of entity formation work; concrete signer addresses and the multisig contract address will be published here on activation. The migration path is a single AccessControl role transfer transaction routed through the existing timelock — no contract upgrade required, no funds at risk during the migration.

## Related links

* [Understanding Risks](understanding-risks.md) — full risk breakdown
* [Contract Addresses](../transparency/contract-addresses.md) — verify contracts on-chain
* [How It Works](how-it-works.md) — fund flow and strategy overview

---

*Last updated: 2026-04-29.*
