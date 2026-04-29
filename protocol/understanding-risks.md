# Understanding Risks

Depositing in the ASPE Labs vault carries real risk. **This list is not exhaustive** — DeFi systems are composed of multiple layers (smart contracts, exchanges, bridges, oracles, infrastructure, regulatory environments) and surprises happen. The categories below are the major risk surfaces we have identified and either mitigated, partially mitigated, or accepted as unmitigated. Read this before depositing.

## Risk taxonomy

| Risk | Mitigation in place | Mitigation deferred / not in place |
| --- | --- | --- |
| **Smart contract** | Source verified on-chain. Self-audit Tier-1 complete (v2.0). $500K TVL cap during Phase 0. 7-day param timelock. ERC-1967 proxy with single MANAGER admin role. | L2 formal external audit (target 2027-Q1, financed by revenue). Multisig 2-of-3 admin (Phase 1+). |
| **Market / strategy** | 14-month live track record, max drawdown published (-40.3%), no leverage above defined limits. Portfolio-level risk monitoring. | Future drawdowns may exceed historical maximums. Hyperliquid portfolio margin is pre-alpha software and not battle-tested at scale. |
| **Liquidity** | ERC-4626 instant share burn on redeem. FIFO redemption queue with carry-over for stress conditions. Emergency withdrawal as backstop. | Concentration cap if TVL grows. In extreme scenarios, withdrawal timing is uncertain (multiple bot iterations may be required to unwind positions). |
| **Venue (Hyperliquid)** | Single-venue concentration disclosed by design. Hyperliquid operations actively monitored. Vault assets remain in the smart contract during HyperCore downtime. Guardian role can pause and trigger emergency withdrawal. | Multi-venue diversification (Phase 2+). Catastrophic Hyperliquid failure is unmitigated — if HyperCore loses funds, the vault loses funds. HyperEVM halts can affect deposit/withdrawal availability. |
| **Operational** | Pseudonymous solo operator with on-chain skin in the game (own capital deployed since Feb 2025). Guardian EOA held separately and can act independently of the operator. Emergency withdrawal is a smart-contract function not dependent on the bot. | Multisig 2-of-3 for upgrades (Phase 1+). Entity formation (Phase 1, target 2026-Q3). Extended operator unavailability would halt trading; funds remain safe but no returns are generated. |
| **Regulatory** | Self-classified as Phase 0 personal vault. $500K cap during Phase 0. US/EU restricted-persons disclosure on landing. Pseudonymous operator structure. | MiCA / MiFID compliance review with lawyer (Phase 1, target 2026-Q3). Future regulatory action against Hyperliquid or pseudonymous DeFi vaults is unmitigated. |

## Detail by category

### 1. Smart contract risk

The vault is a smart contract. Smart contracts can contain bugs that lead to loss of funds. The vault uses an ERC-1967 upgradeable proxy with a 7-day param timelock, allowing time-bounded patching if a vulnerability is found.

**Verify:** The implementation address is published on the [Contract Addresses](../transparency/contract-addresses.md) page and is independently verifiable on [HyperScan](https://hyperscan.com).

**Not mitigated:** Unknown vulnerabilities (zero-days). No audit, internal or external, eliminates this risk entirely. The Tier-1 self-audit ([SEC-004 v2.0](https://aspelabs.xyz/audit/)) is published on-chain with full methodology, and the L2 external audit is targeted for 2027-Q1.

### 2. Market and strategy risk

The grid trading strategy may experience extended drawdowns. No trading approach is profitable in every market regime.

**Historical context:**
* Maximum drawdown: -40.3% (January–February 2026, BTC -35% in the same window)
* Max drawdown duration: 31 days
* 11 of 14 months have been positive
* 3 months with negative returns

Live equity curve and full monthly history: [Track Record](../transparency/track-record.md) and [dune.com/aspe/performance](https://dune.com/aspe/performance).

**Not mitigated:** Future drawdowns may exceed historical maximums. There is no guarantee of recovery. Hyperliquid's portfolio margin system is pre-alpha software and may behave unexpectedly under stress.

### 3. Liquidity risk

Withdrawals are asynchronous. When you request a redemption, the bot needs to close positions proportionally before releasing your USDC.

**Normal conditions:** Completes within 30 seconds to 1 minute (single bot iteration plus the HyperCore-to-HyperEVM bridge step). Withdrawal latency metrics will be published on the public Dune dashboard so depositors can monitor live behavior.

**Stress conditions:** May take multiple iterations if multiple large withdrawals happen simultaneously, market liquidity is thin, or positions need time to unwind. Emergency withdrawal serves as a backstop in adverse scenarios.

### 4. Venue risk (Hyperliquid)

The vault operates exclusively on Hyperliquid. Concentration in a single venue creates dependency risk. Vault assets remain in the smart contract on HyperEVM even during HyperCore downtime, and the guardian can pause the vault and trigger emergency withdrawal.

**Not mitigated:** Catastrophic Hyperliquid failure (chain halt with permanent fund loss, exchange exploit). Multi-venue diversification is on the Phase 2+ roadmap.

### 5. Operational risk

ASPE Labs is operated by a pseudonymous individual. This is a single point of failure for trading operations. Funds remain safe in the smart contract regardless of operator status.

**What this means:**
* If the operator becomes unavailable, the trading bot stops — but your funds remain in the vault and can be redeemed normally as long as positions are unwound or via emergency withdrawal
* The guardian role can trigger emergency withdrawal, distributing all funds pro-rata to depositors
* No legal entity backs the vault in Phase 0 — entity formation (Sociedad Limitada → BVI structure) is on the Phase 1 path

### 6. Regulatory risk

ASPE Labs in Phase 0 operates as a personal vault with the operator's own capital, with a $500K TVL cap until external audit and legal entity are in place. The structure may be evaluated differently by regulators in jurisdictions with strict marketing or fund-distribution rules. The operator is reviewing MiCA and MiFID applicability with counsel as part of Phase 1.

**Not available** in OFAC-sanctioned jurisdictions.

## Related links

* [Security](security.md) — vault security architecture and threat model
* [FAQ](../using-the-vault/faq.md) — common questions about risks
* [Track Record](../transparency/track-record.md) — historical performance including drawdowns

---

*Last updated: 2026-04-29.*
