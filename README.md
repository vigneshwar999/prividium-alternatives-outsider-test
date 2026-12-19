# Alternatives to ZKsync Prividium: an outsider test

**Question:** What are the alternatives to ZKsync Prividium, and what can an outsider actually reach on each?

**Method:** compare the options from their docs, then try to reach each one from a plain browser on 19 December 2026. Steps in [METHOD.md](METHOD.md).

![cover](images/cover.png)

## The alternatives (docs read 19 Dec 2026)

| | Prividium | Canton | Besu + Paladin | Avalanche Evergreen | Rayls |
|---|---|---|---|---|---|
| Contracts | Solidity (EVM) | Daml; Solidity via Zenith | Solidity (EVM) | Solidity (EVM) | Solidity (EVM) |
| Bank data lives in | Operator's off-chain database | Each validator stores its own parties' data | Privacy-group members' nodes | The L1's validators | The bank's own Sovereign ledger |
| Privacy from | Access control; only proofs reach L1 | Encrypted views per party | Private EVM groups; opaque commitments | Permissioned validator set | No external access; encrypted hub messages |
| Trusted party sees | Operator sees everything (L2BEAT) | Mediator sees who trades with whom (L2BEAT) | Group members and node operators | L1 validators | Network operator sees cross-chain messages, not in-chain activity |
| Public link | State roots + ZK proofs to Ethereum | Global Synchronizer; Canton Coin public | None unless members add one | Avalanche C-Chain and other L1s | Lock on Sovereign, mint on Rayls Public Chain |
| My outsider test | Listed RPC did not resolve | 64.5% of updates private, counted only | Not tested (no public endpoint) | Not tested | Public Chain fully readable |

![matrix](images/image-1-alternatives-matrix.png)

![who can see](images/image-3-who-can-see.png)

## What I saw (19 Dec 2026)

**Prividium, Memento chain 51888**
- Chainlist lists "Memento Mainnet (deprecated)" with one RPC, rpc.mementoblockchain.com: no height, no latency, red score.
- DNSChecker: the RPC host did not resolve on any server. The main domain mementoblockchain.com resolved everywhere (52.85.31.x).
- The ZKsync network page lists Memento with data availability "NoDA" and no explorer link.
- The listing is deprecated, so this does not prove why the RPC is gone. It shows an outsider has no public endpoint. ZKsync docs: "Full RPC and explorer access is restricted to chain operators and internal systems."

**Canton, cantonscan.com (about 7:17 PM IST)**
- Private Updates (24h): 438,505 (64.5%). Total Transfers (24h): 248,044.
- Latest transfers: Canton Coin only, with party names (Cantex, Cantex-validator-1, pool-custodian) and amounts.
- Event detail: template splice-amulet TransferPreapproval, sender party ID, inputs 28,287.07 CC.

**Rayls, explorer.rayls.com**
- Public Chain: every block, contract call (PriceFeed), value and fee readable.
- TokenOne vault contract: token RLSTKONE02, implementation LagoonVault, 61 transactions, 12 transfers.
- Sovereign ledgers: no public explorer by design.

![outsider test](images/image-2-outsider-test.png)

## Evidence files
See the [evidence](evidence) folder: Chainlist, DNSChecker (RPC and main domain), Cantonscan stats, transfers and event detail, Rayls explorer and vault page.

## Write-up
Medium article: https://medium.com/@vigneshwaradla/what-are-the-alternatives-to-zksync-prividium-a400b31c5d64
Author: [@vigneshwar_009](https://x.com/vigneshwar_009). Screens are my own. Canton price and burn tiles and vault APY were left out on purpose. Nothing was signed or sent.
