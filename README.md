# CryptoHawking, Public Security Reviews 🛡️

Independent smart contract security reviews by **Mudaser Iqbal (Crypto Hawking)**, ETHDenver 2025 winner, auditor at [cryptohawking.com](https://www.cryptohawking.com).

> **Scope & honesty:** every review here is an **independent analysis of publicly verified contract source**, not commissioned by the projects unless explicitly stated. Reports are produced with my audit platform (AI analysis, Slither static analysis, manual review) against SWC Registry, OWASP Smart Contract Top 10, and EEA EthTrust checklists. A review is a risk snapshot, not a guarantee. "Risk" reflects worst-case residual risk (often centralization/key-compromise scenarios), not a claim of an active exploit.

## Reports

| # | Protocol | Category | Chain | Date | Risk | Findings | Report |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Uniswap v4 PoolManager | DEX | Ethereum | 2026-10-07 | Low | 5 | [PDF](reports/2026-10-07-uniswap-v4-poolmanager.pdf) |
| 2 | Uniswap V2 Router02 | DEX | Ethereum | 2026-10-07 | Low | 4 | [PDF](reports/2026-10-07-uniswap-v2-router02.pdf) |
| 3 | PancakeSwap v3 Factory | DEX | BNB Chain | 2026-10-07 | Medium | 6 | [PDF](reports/2026-10-07-pancakeswap-v3-factory.pdf) |
| 4 | Morpho Blue | Lending | Ethereum | 2026-10-07 | Low | 6 | [PDF](reports/2026-10-07-morpho-blue.pdf) |
| 5 | Lido wstETH | Liquid staking | Ethereum | 2026-10-07 | Medium | 2 | [PDF](reports/2026-10-07-lido-wsteth.pdf) |
| 6 | Rocket Pool rETH | Staking | Ethereum | 2026-10-07 | Medium | 4 | [PDF](reports/2026-10-07-rocketpool-reth.pdf) |
| 7 | Spark sDAI | Yield | Ethereum | 2026-10-07 | Medium | 4 | [PDF](reports/2026-10-07-spark-sdai.pdf) |
| 8 | Chainlink ETH/USD Aggregator Proxy | Oracle | Ethereum | 2026-10-07 | High | 5 | [PDF](reports/2026-10-07-chainlink-eth-usd.pdf) |
| 9 | OpenSea Seaport 1.6 | NFT marketplace | Ethereum | 2026-10-07 | Low | 6 | [PDF](reports/2026-10-07-seaport-1-6.pdf) |
| 10 | FermiSwap (FermiSwapper) | DEX router | Ethereum | 2026-10-11 | High | 10 | [PDF](reports/2026-10-11-fermiswap.pdf) |
| 11 | SATO (SatoHook) | Uniswap v4 hook | Ethereum | 2026-10-12 | Medium | 8 | [PDF](reports/2026-10-12-sato.pdf) |
| 12 | 3F (WrappedAsset) | Asset wrapper, leveraged farming | Ethereum | 2026-10-12 | High | 8 | [PDF](reports/2026-10-12-3f.pdf) |
| 13 | Aave v3 Pool (PoolInstance) | Lending | Ethereum | 2026-10-20 | High | 5 | [PDF](reports/2026-10-20-aave-v3-pool.pdf) |
| 14 | GMX v2 (ExchangeRouter, RoleStore, DataStore, Oracle) | Perpetuals / derivatives | Arbitrum | 2026-10-22 | High | 6 | [PDF](reports/2026-10-22-gmx-v2.pdf) |
| 15 | Ethena (USDe, StakedUSDeV2, EthenaMinting, Timelock) | Synthetic dollar / yield | Ethereum | 2026-11-22 | Medium | 6 | [PDF](reports/2026-11-22-ethena.pdf) |
| 16 | EigenLayer (StrategyManager, stETH Strategy, StrategyFactory) | Restaking | Ethereum | 2026-11-22 | Medium | 5 | [PDF](reports/2026-11-22-eigenlayer.pdf) |
| 17 | Sablier Flow v3.0 (SablierFlow, SablierComptroller) | Payment streaming / payroll | Ethereum | 2026-12-23 | Medium | 5 | [PDF](reports/2026-12-23-sablier-flow.pdf) |

Note on #17: no path was found by which an outside party or the admin can take funds out of a Flow stream. The accounting keeps 18 decimal precision for 6 decimal stablecoins, every withdrawal asserts that debt and balance fall by the same amount, and admin recovery can only sweep tokens above the tracked aggregate. The Medium rating is the withdrawal path: every withdrawal asks the comptroller for a fee, and the comptroller is a UUPS proxy held by a 2 of 4 Safe with no timelock, which can raise the fee to 100 USD per withdrawal, target one sender's streams, or upgrade the comptroller in the same block. The fee was 0 on 23 December 2026. The same day, five streams were insolvent with 369,270.55 USDC of unfunded debt that the sender can write off with void.

Note on #16: no flaw was found in EigenLayer's deposit path, share accounting or slash bookkeeping, and three designs are recorded as reference implementations: every upgrade ends at a 10 day timelock, pausing can only add bits while only the Executor can clear them, and strategy share math uses a virtual offset that closes the first depositor inflation attack. The Medium rating is the redistribution path. Slashed stake in a redistributing operator set is released after 50,400 blocks, by anyone, to a recipient the AVS chose, with no bound on amount or recipient in StrategyManager. 16 such operator sets existed on 22 November 2026, and no slash was pending.

Note on #15: no path was found by which an outside party can mint unbacked USDe or take staker funds, and the authority above Ethena is a one day timelock proposed by a 5 of 10 Safe, whose no delay whitelist was decoded from the chain and holds mostly brakes. The Medium rating has two parts. sUSDe's full restriction does not reach USDe already in the cooldown silo, and two of the 1,039 restricted addresses held 150.89 USDe there, claimable, on 22 November 2026. And all five active collaterals are stablecoins accepted strictly at par with no price input on chain, so a depeg is bounded by a per block limit and four gatekeeper keys.

Note on #14: no flaw was found in GMX v2's order lifecycle, position accounting or auto deleverage path, and two designs are recorded as reference implementations: arbitrary external calls are executed by a separate handler holding no user allowances, and ADL is bound to an oracle timestamp no older than the moment its flag was raised. The High rating is the oracle governance surface. The only independent check on keeper supplied prices is a Chainlink deviation comparison that is skipped entirely when a token's price feed address is zero, and both of its bounds are plain DataStore integers. Role membership was read from the live contracts on 22 October 2026: ROLE_ADMIN is three timelock contracts, which is the right answer, while CONTROLLER is 43 addresses and DataStore restricts neither which key a controller may write nor emits any event when one does.

Note on #13: no exploitable flaw was found in Aave v3's supply, borrow, repay, flash loan or liquidation arithmetic, and the position manager delegation added after v3.3 is recorded as a reference implementation of bounded delegation. The High rating is centralization only: reserve configuration, which carries the liquidation threshold that decides who is liquidatable, is assigned as an unvalidated packed word effective in the same block, and the liquidation grace period accepts any future timestamp with no ceiling. Both are deliberate, both sit behind Aave governance, and neither bound is expressed in the Pool contract itself.

Note on #10: the High rating is a centralization finding, an unrestricted arbitrary-call function held by a single immutable key, combined with the router holding user ERC-20 allowances. No exploitable bug was found in the swap logic itself.

Note on #8: the High rating reflects the well-known owner-controlled aggregator rotation in Chainlink's proxy pattern (a centralization/key-compromise risk documented in the report), not a newly discovered exploit.

## Methodology

[**The Contract Layer Trust Checklist**](CONTRACT-TRUST-CHECKLIST.md), seven questions you can answer yes or no from the source, each mapped to a real loss. This is the lens every review in this repository is written through.

## Responsible disclosure

If a review uncovers an unpatched vulnerability that endangers live user funds, the report is **withheld** and the finding is disclosed privately to the project team first. Reports appear here only when publication creates no exploit risk.

## Want your contracts reviewed?

- **Free AI audit** (90-second PDF): [cryptohawking.com/audit](https://www.cryptohawking.com/audit)
- **Manual audit** ($5,000, 3 business days) · **Full dApp audit** ($12,000): [cryptohawking.com/services](https://www.cryptohawking.com/services)
- WhatsApp: [+92 322 4274236](https://wa.me/923224274236)
