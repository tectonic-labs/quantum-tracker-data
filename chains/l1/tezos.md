# Tezos (XTZ) — Public PQC Readiness Report

| | |
|---|---|
| **Name** | Tezos |
| **Ticker** | XTZ |
| **Website** | https://tezos.com/ |
| **GitHub** | https://gitlab.com/tezos/tezos |
| **Twitter / X** | https://x.com/tezos |
| **On-chain environment** | Michelson |

## Summary

| Category | Grade | Icon | Status |
|----------|:-----:|:----:|--------|
| Transaction Signatures | B+ | 🧪 | Testnet Live |
| Consensus | B | 🔧 | In Development |
| P2P Networking | D | ⚠️ | Discussed |
| On-Chain Logic | D | ⚠️ | Discussed |
| Other Features | B | 🔧 | In Development |
| EC Sunset | F | ❌ | Not Discussed |

> **Testnet activity**: Ushuaianet, the public test network for the current Ushuaia protocol, has run tz5 accounts signing with **ML-DSA-44** since 16 July 2026. This is not yet active on mainnet.

Tezos moved from a preview proposal to shipped code in 2026. The [Ushuaia protocol upgrade](https://spotlight.tezos.com/ushuaia-is-live/), activated on mainnet on 30 June 2026, added a new account type, tz5, that signs with **ML-DSA-44** (FIPS 204). It ships behind a feature flag that is switched on only for test networks so that wallets, custodians and tooling can adapt first, and tz5 opened for public testing on Ushuaianet in July. Tezos's [self-amending governance](https://docs.tezos.com/architecture/governance) means enabling it on mainnet can be ratified through on-chain voting.

On 24 September 2026 Tezos engineering teams launched [Quantumnet](https://thequantuminsider.com/2026/09/24/tezos-launches-quantumnet-post-quantum-testnet/), a public experimental network that tests post-quantum versions of other parts of the protocol: attestation aggregation for consensus, randomness generation and data availability. The teams describe it as a first experiment, not a preview of a finalized mainnet upgrade. On mainnet today, tz1 to tz4 accounts, Tenderbake consensus, P2P channels, Michelson signature opcodes, Smart Rollups, BLS aggregation and Sapling remain elliptic-curve or pairing based.

## Proposed and Implemented PQC Algorithms

| Algorithm | Replaces | Category | Status |
|-----------|----------|----------|--------|
| **ML-DSA-44** (Dilithium / FIPS 204) | Ed25519, secp256k1, P-256 (tz1/tz2/tz3) | Tx Signatures | Testnet Live (tz5 on Ushuaianet; in mainnet protocol behind a flag) |

## 1. Transaction Signatures


**Grade: B+ 🧪**

Tezos accounts today use Ed25519 (tz1, most common), secp256k1 (tz2), P-256 (tz3) or BLS12-381 (tz4). All four are elliptic-curve schemes.

The [Ushuaia upgrade](https://spotlight.tezos.com/ushuaia-is-live/) introduced tz5 accounts signing with **ML-DSA-44**. tz5 supports transfers, contract calls, delegation and staking, so wallets can adopt it as an ordinary account type. The feature flag keeps it available only on test networks for now.

**Current state.** tz5 is live on the public Ushuaianet testnet and present in the mainnet protocol, but not yet enabled on mainnet. Mainnet transactions sign with Ed25519, secp256k1, P-256 or BLS12-381.

**Planned future work.** Enabling tz5 on mainnet. Tezos has said the design lays groundwork for later key rotation from existing accounts.

## 2. Consensus


**Grade: B 🔧**

[Tenderbake](https://octez.tezos.com/docs/quebec/consensus.html), Tezos's deterministic BFT consensus, signs blocks with Ed25519 (traditional bakers) or BLS12-381 aggregated signatures (tz4 consensus keys). Both are elliptic-curve.

**Current state.** Mainnet consensus remains Ed25519 and BLS12-381. [Quantumnet](https://spotlight.tezos.com/why-post-quantum-why-now/), a public experimental network, is testing post-quantum signature aggregation for attestations together with a round-robin baker selection method.

**Planned future work.** Quantumnet is described as a first experiment rather than a preview of a scheduled amendment, so no mainnet timeline exists yet.

## 3. P2P Networking

**Grade: D ⚠️**

The [Tezos P2P layer](https://tezos.gitlab.io/shell/p2p.html) is a custom transport (not libp2p or devp2p) that uses NaCl authenticated encryption. Node identity is derived from a proof-of-work nonce computed at node startup, making peer IDs ephemeral rather than persistent cryptographic keys.

The layer is structurally amendable independently of consensus: a future protocol amendment could replace the encrypted-channel scheme without touching consensus rules. No concrete post-quantum handshake proposal has been drafted.

**Current state.** NaCl encrypted channels (EC-based key derivation). Ephemeral PoW-derived peer identity.

**Planned future work.** No specific proposal in flight; self-amendment provides the migration path when a proposal is drafted.

## 4. On-Chain Logic

**Grade: D ⚠️**

[Michelson](https://octez.tezos.com/docs/active/michelson.html) — Tezos's smart-contract VM — has signature-verification opcodes for Ed25519, secp256k1, P-256, and BLS12-381, plus pairings and G1/G2 point operations on BLS12-381. There are no PQC verification opcodes on mainnet today.

The Tezos cryptography research roadmap notes that Michelson opcodes for **ML-DSA-44** are expected to follow tz5 user-key activation, so smart contracts can verify post-quantum signatures. STARK-based proof verification is referenced as speculative future work rather than committed.

**Current state.** Michelson verifies Ed25519, secp256k1, P-256, and BLS12-381. No PQC verification opcode shipped.

**Planned future work.** **ML-DSA-44** verification opcodes expected to follow tz5 activation, enabled via a future protocol amendment.

## 5. Other Features

**Grade: B 🔧**

[Quantumnet](https://thequantuminsider.com/2026/09/24/tezos-launches-quantumnet-post-quantum-testnet/) also tests post-quantum alternatives for randomness generation and for the Data Availability Layer, alongside the attestation aggregation work described under Consensus.

### Smart Rollups

**Current state.** [Smart Rollups](https://octez.tezos.com/docs/active/smart_rollups.html) are permissionless rollups whose execution is verified on-chain via a Proof-generating Virtual Machine. Most current rollup kernels and examples use EC for user transactions; the architecture itself permits any signature scheme and is not bound to L1 crypto.

**Planned future work.** Rollups could be deployed using STARK-based proofs (hash-based, quantum-safe) or accepting PQC-signed transactions natively. No Tezos rollup currently uses STARKs in production.

### BLS Aggregation

**Current state.** [BLS12-381 signature aggregation](https://research-development.nomadic-labs.com/files/cryptography.html) reduces consensus message size by combining ~200 individual attestations per block into a single aggregated signature. A quantum break against BLS12-381 would let an attacker forge aggregated attestations.

**Planned future work.** Quantumnet is testing a post-quantum replacement for attestation aggregation. No mainnet amendment has been drafted.

### Sapling Privacy

**Current state.** [Sapling](https://research-development.nomadic-labs.com/private-rollups.html) is integrated as a Michelson smart-contract primitive (since the Edo protocol upgrade) for shielded fungible-token transactions. It uses Groth16 zk-SNARKs over BLS12-381 — the same construction as Zcash Sapling. A quantum break would deanonymize the Sapling transaction history retroactively.

**Planned future work.** No Tezos Sapling STARK rewrite exists. Migrating to a post-quantum proof system would require a complete circuit redesign. No proposal has been drafted.

## 6. EC Sunset

**Grade: F ❌**

> Adding PQC alongside EC is not the same as retiring EC. For reference, Tezos's PQC-adoption ratings per category are: Tx Signatures 🧪, Consensus 🔧, P2P ⚠️, On-Chain ⚠️, Other 🔧.

The [tz5 proposal](https://forum.tezosagora.org/t/heads-up-post-quantum-user-keys/6980) explicitly states tz1/tz2/tz3/tz4 will remain in the protocol indefinitely for backward compatibility. Migration is opt-in: users voluntarily create tz5 accounts; existing accounts may rotate. No deprecation timeline is published, and Tezos cultural preference is for soft deprecation rather than forced migration. Sapling and BLS aggregation have no migration plan at all today.

**Current state.** No EC retirement schedule. Infrastructure pre-staging for tz5 is in progress; tz1/tz2/tz3/tz4 will coexist with tz5 indefinitely.

**Planned future work.** None scheduled.

## Governance

Tezos protocol changes pass through [on-chain self-amending governance](https://docs.tezos.com/architecture/governance): Proposal Period → Exploration Vote (5% threshold to advance) → Cooldown → Promotion Vote (supermajority) → Adoption. Delegates holding XTZ stake vote; no individual or organization has veto. The chain has never hard-forked.

PQ-relevant venues and proposals on the public record:

- [Tezos Agora forum](https://www.tezosagora.org/) and [Tezos Community Forum](https://forums.tezos.community/) — primary discussion venues for protocol amendments.
- [Heads-up: Post-quantum user keys](https://forum.tezosagora.org/t/heads-up-post-quantum-user-keys/6980) — tz5 / **ML-DSA-44** preview by Nomadic Labs (Feb 2026). Status: preview / under discussion. No protocol amendment has been submitted to a Proposal Period vote.
- [Nomadic Labs cryptography research](https://research-development.nomadic-labs.com/files/cryptography.html) — broader Octez crypto and HACL\* integration work that underpins the PQ effort.
- [The Baking Sheet](https://bakingsheet.tezoscommons.org/p/the-baking-sheet-issue-294) — community newsletter that covers consensus and tz5 discussions.

---

_Generated on 9 Dec 2026 based on information as of 9 Dec 2026._

_[Propose a correction or update](https://github.com/tectonic-labs/quantum-tracker-data/issues/new?template=data-correction.yml)_

_Editorial policy: none currently published._
