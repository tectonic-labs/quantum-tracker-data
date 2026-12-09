# Stellar (XLM) — Public PQC Readiness Report

| | |
|---|---|
| **Name** | Stellar |
| **Ticker** | XLM |
| **Website** | https://www.stellar.org/ |
| **GitHub** | https://github.com/stellar |
| **Twitter/X** | [@StellarOrg](https://x.com/StellarOrg) |
| **On-chain environment** | WASM (Soroban; Rust-compiled) |
| **Current mainnet version** | Protocol 30 / Bell (activated 2026-11-23) |

## Summary

| Category | Grade | Icon | Status |
|----------|:-----:|:----:|--------|
| Transaction Signatures | C | 🗺️ | Roadmapped |
| Consensus | D | ⚠️ | Discussed |
| P2P Networking | F | ❌ | Not Discussed |
| On-Chain Logic | A | ✅ | Shipped |
| Other Features | F | ❌ | Not Discussed |
| EC Sunset | D | ⚠️ | Discussed |

Stellar moved from a single open proposal to shipped post-quantum code in the second half of 2026. Protocol 30, known as Bell, activated on mainnet after a validator vote on 23 November 2026 and added **ML-DSA** signature verification to [Soroban](https://developers.stellar.org/docs/build/smart-contracts/overview) as native host functions ([CAP-87](https://crypto.news/stellar-protocol-30-bell-upgrade-goes-live-on-testnet-ahead-of-mainnet-vote/)). Smart contract accounts can now require a post-quantum signature before they authorize a transaction.

The Stellar Development Foundation's [Quantum Preparedness Plan](https://stellar.org/blog/foundation-news/introducing-the-quantum-preparedness-plan) lays out what comes next: quantum-safe signers for every classic account by the end of 2027, an upgrade to the Stellar Consensus Protocol, and an eventual cutoff after which Ed25519 is no longer accepted for new transaction authorization. Classic accounts, validator signatures and the peer-to-peer overlay all still rely on Ed25519 today.

## Proposed and Implemented PQC Algorithms

| Algorithm | Replaces | Category | Status |
|-----------|----------|----------|--------|
| **ML-DSA-44 / ML-DSA-65** (FIPS 204) | Ed25519 (contract-account authorization) | On-Chain | Implemented (Protocol 30, CAP-87) |
| **ML-DSA** quantum-safe signer (FIPS 204) | Ed25519 (classic-account signers) | Tx Signatures | On Roadmap (end-2027 target) |

## Transaction Signatures

**Grade: C 🗺️**

Classic Stellar accounts sign with Ed25519. Because account identity on Stellar is separate from signing keys, an account can add or replace signers without changing its address, which makes an in-place migration possible.

**Current state.** Classic accounts cannot yet hold a post-quantum signer. Contract accounts can require an **ML-DSA** signature through Soroban (see On-Chain Logic), but that path does not cover ordinary classic accounts.

**Planned future work.** Stage 2 of the [Quantum Preparedness Plan](https://stellar.org/blog/foundation-news/introducing-the-quantum-preparedness-plan) commits to a Core Advancement Proposal that adds quantum-safe signer types as first-class signers on classic accounts, so that every account can add one alongside its Ed25519 signer by the end of 2027 without moving funds.

## Consensus

**Grade: D ⚠️**

Stellar uses the [Stellar Consensus Protocol (SCP)](https://developers.stellar.org/docs/learn/fundamentals/stellar-consensus-protocol), a Federated Byzantine Agreement mechanism [formally specified](https://datatracker.ietf.org/doc/html/draft-mazieres-dinrg-scp-02) by David Mazieres. Every nomination and ballot message is signed with Ed25519, and validator identity is Ed25519-based.

**Current state.** Validator signatures remain Ed25519.

**Planned future work.** The [Quantum Preparedness Plan](https://stellar.org/blog/foundation-news/introducing-the-quantum-preparedness-plan) identifies forged validator signatures as a threat and says it will be addressed through a protocol upgrade to SCP. No scheme, design or date has been published.

## P2P Networking

**Grade: F ❌**

Stellar uses a [custom overlay network](https://github.com/stellar/stellar-core/blob/master/docs/architecture.md) for peer-to-peer communication, with Ed25519-based node identity and TLS-based transport encryption. Peer discovery uses static configuration rather than DHT or gossip protocols.

We have found no public information indicating migration activity for Stellar in this category. If we are mistaken and a proposal, draft, working group, or implementation effort exists that we have missed, we would like to hear about it. See the contact link in the footer.

## On-Chain Logic

**Grade: A ✅**

Soroban exposes signature verification as native host functions: `ed25519_verify`, `secp256r1_verify` and `secp256r1_recover` have been available for some time. Protocol 30 adds **ML-DSA** verification at the same level ([CAP-87](https://crypto.news/stellar-protocol-30-bell-upgrade-goes-live-on-testnet-ahead-of-mainnet-vote/)), so post-quantum verification is as available to contracts as the classical schemes. Verification runs inside Stellar Core rather than in contract WASM, which keeps the cost manageable.

**Current state.** **ML-DSA** verification is [live on mainnet](https://coingape.com/block-of-fame/pulse/stellar-activates-bell-protocol-30-upgrade-begins-work-on-quantum-resistant-signatures/) since Protocol 30 (testnet vote 3 November 2026, mainnet vote 23 November 2026). Contract accounts can use it to require a quantum-safe signature before authorizing.

**Planned future work.** The SDF expects enterprise wallets to begin using contract-account post-quantum signing as Stage 1 of its plan.

## Other Features

**Grade: F ❌**

### Stellar Anchors and SEP Standards

[Stellar anchors](https://developers.stellar.org/docs/learn/fundamentals/anchors) are on/off-ramps connecting Stellar to traditional finance. Stellar Ecosystem Proposals (SEPs) define interoperability standards for anchor-to-wallet communication, which rely on HTTPS/TLS (EC or RSA-dependent). No SEP or SDF guidance recommends or enforces hybrid PQC-TLS for anchor communication.

**Current state.** Anchors depend on standard TLS with EC-based cipher suites. Ed25519 keypair identities are used for signing in stellar.toml (SEP-1).

**Planned future work.** No post-quantum anchor or SEP migration has been proposed.

### Soroban ZK Proof Verification

Soroban supports Poseidon and Poseidon2 permutation primitives for ZK proof verification. While Poseidon is hash-based and considered quantum-resistant for collision resistance, ZK proofs built on EC pairings (e.g., Groth16 over BN254) remain quantum-vulnerable.

**Current state.** Poseidon/Poseidon2 primitives available. Pairing-based proof systems remain classical.

**Planned future work.** No post-quantum replacement for pairing-based proof verification has been proposed.

## EC Sunset

**Grade: D ⚠️**

> Adding PQC alongside EC is not the same as retiring EC. For reference, Stellar's PQC-adoption ratings per category are: Tx Signatures 🗺️, Consensus ⚠️, P2P ❌, On-Chain ✅, Other ❌.

Stage 3 of the [Quantum Preparedness Plan](https://stellar.org/blog/foundation-news/introducing-the-quantum-preparedness-plan) names a concrete retirement step: a ledger after which Ed25519 is no longer accepted for new transaction authorization. The SDF says readiness work should be complete in 2027, but the activation date depends on quantum computing progress and ecosystem readiness, and a recovery mechanism for dormant accounts will be discussed with the community first.

**Current state.** Ed25519 remains fully accepted. Protocol changes have also added secp256r1 ([CAP-0051](https://github.com/stellar/stellar-protocol/blob/master/core/cap-0051.md)).

**Planned future work.** An Ed25519 cutoff for new transaction authorization has been proposed, with no date set.

## Governance

Stellar protocol changes follow the [Core Advancement Proposal (CAP)](https://github.com/stellar/stellar-protocol) process. CAPs are filed in the `stellar/stellar-protocol` GitHub repository, reviewed by SDF and the community, tested on Testnet, and activated on Mainnet via SCP validator voting. Bell (Protocol 30) bundled CAP-84 (muxed contract addresses), CAP-87 (**ML-DSA** verification) and CAP-88 (millisecond ledger close times).

PQ-relevant material:

- [Introducing the Quantum Preparedness Plan](https://stellar.org/blog/foundation-news/introducing-the-quantum-preparedness-plan): the SDF's staged plan for contract accounts, classic accounts and Ed25519 retirement.
- [Bell mainnet vote announcement coverage](https://crypto.news/stellar-protocol-30-bell-upgrade-goes-live-on-testnet-ahead-of-mainnet-vote/): CAP-84, CAP-87 and CAP-88 and the vote schedule.

Reference documentation:

- [SCP Overview](https://developers.stellar.org/docs/learn/fundamentals/stellar-consensus-protocol)
- [SCP Formal Specification (IETF)](https://datatracker.ietf.org/doc/html/draft-mazieres-dinrg-scp-02)
- [Stellar Core Architecture](https://github.com/stellar/stellar-core/blob/master/docs/architecture.md)
- [Soroban Overview](https://developers.stellar.org/docs/build/smart-contracts/overview)
- [CAP-0051: secp256r1 verification](https://github.com/stellar/stellar-protocol/blob/master/core/cap-0051.md)

---

_Generated on 9 Dec 2026 based on information as of 9 Dec 2026._

_[Propose a correction or update](https://github.com/tectonic-labs/quantum-tracker-data/issues/new?template=data-correction.yml)_

_Editorial policy: none currently published._
