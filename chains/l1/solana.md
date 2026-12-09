# Solana (SOL) — Public PQC Readiness Report

| | |
|---|---|
| **Name** | Solana |
| **Ticker** | SOL |
| **Website** | https://solana.com |
| **GitHub** | https://github.com/solana-foundation |
| **Twitter / X** | https://x.com/solana |
| **On-chain environment** | SVM (Solana Virtual Machine) |

## Summary

| Category | Grade | Icon | Status |
|----------|:-----:|:----:|--------|
| Transaction Signatures | C | 🗺️ | Roadmapped |
| Consensus | C | 🗺️ | Roadmapped |
| P2P Networking | F | ❌ | Not Discussed |
| On-Chain Logic | C | 🗺️ | Roadmapped |
| Other Features | F | ❌ | Not Discussed |
| EC Sunset | F | ❌ | Not Discussed |

Solana's post-quantum work moved from discussion to a dated plan in December 2026. On 3 December the Solana Foundation published "Solana Is Going Post-Quantum", committing to [post-quantum asset protection on mainnet by 31 March 2027](https://solanacompass.com/news/solana-targets-post-quantum-asset-security-on-mainnet-by-march-31-2027). A native program will let holders pre-register recovery keys under several post-quantum schemes (**Falcon-512**, **ML-DSA-44** and **SLH-DSA-128s**), with a zero-knowledge proof that lets seed-phrase wallets demonstrate ownership without revealing the seed. A second milestone, Quantumglow, replaces the BLS12-381 signatures in consensus with a hash-based scheme by the end of 2027.

Before that announcement, post-quantum signatures had already run on a private Agave prototype cluster at about 18,500 transactions per second from October 2026. Nothing has reached a public testnet or mainnet yet. Earlier in 2026 a chain-provided **Falcon** verification syscall proposal ([SIMD-0461](https://github.com/solana-foundation/solana-improvement-documents/pull/461)) was closed unmerged; the December milestone table puts a verification syscall back on the Q1 2027 schedule alongside the recovery-key program.

## Proposed and Implemented PQC Algorithms

| Algorithm | Replaces | Category | Status |
|-----------|----------|----------|--------|
| **Falcon / FN-DSA** | Ed25519 | On-Chain (verification syscall) | On Roadmap (SIMD-0461 syscall proposal closed unmerged June 2026; client PRs firedancer#9446 and solana-sdk#537 stale) |
| **Falcon-512** (FN-DSA) | Ed25519 (account recovery keys) | Tx Signatures | On Roadmap (recovery-key program, target 31 March 2027) |
| **ML-DSA-44** (FIPS 204) | Ed25519 (account recovery keys) | Tx Signatures | On Roadmap (recovery-key program, target 31 March 2027) |
| **SLH-DSA-128s** (FIPS 205) | Ed25519 (account recovery keys) | Tx Signatures | On Roadmap (recovery-key program, target 31 March 2027) |
| **Ax** (hash-based, XMSS family) | BLS12-381 consensus signatures | Consensus | On Roadmap (Quantumglow, target end-2027) |

## 1. Transaction Signatures


**Grade: C 🗺️**

Solana transactions are signed exclusively with Ed25519, and each account's address is its Ed25519 public key, so public keys are exposed in every account record.

**Current state.** Mainnet transactions are Ed25519 only. Post-quantum signatures have run on a private prototype cluster since October 2026, and the multisig provider Squads has tested post-quantum signing, but no public network accepts them yet. Userland constructions such as the Winternitz Vault are application programs, not protocol changes.

**Planned future work.** The Solana Foundation's [3 December 2026 plan](https://coincentral.com/solana-targets-march-2027-to-bring-quantum-defenses-to-mainnet-assets/) commits to a native recovery-key program on mainnet by 31 March 2027. Holders will be able to register backup keys under **Falcon-512**, **ML-DSA-44** and **SLH-DSA-128s**, so that if a scheme is broken the network can stop accepting it while owners still control their assets. Exchanges and custodians would register keys for the accounts they manage, and a separate path for keys imported without a seed phrase is still to be detailed.

## 2. Consensus


**Grade: C 🗺️**

Solana's consensus is [Tower BFT](https://docs.anza.xyz/implemented-proposals/tower-bft), with every validator vote signed by the validator's Ed25519 key. The consensus rewrite [Alpenglow (SIMD-0326)](https://github.com/solana-foundation/solana-improvement-documents/pull/326) introduces BLS12-381 aggregate signatures.

**Current state.** Validator votes use classical signatures on mainnet.

**Planned future work.** The December 2026 plan commits to [Quantumglow](https://forklog.com/en/solana-and-zcash-accelerate-move-to-post-quantum-cryptography-after-nsa-warning/), an Anza project that replaces BLS12-381 with a hash-based scheme called **Ax**, from the same family as the NIST-approved XMSS, targeted for mainnet by the end of 2027.

## 3. P2P Networking

**Grade: F ❌**

We have found no public information indicating migration activity for Solana in this category. If we are mistaken and a proposal, draft, working group, or implementation effort exists that we have missed, we would like to hear about it — see the contact link in the footer.

## 4. On-Chain Logic

**Grade: C 🗺️**

This category rates whether the chain itself provides a post-quantum signature-verification primitive — a precompile, builtin, or syscall callable by on-chain programs. It does not credit verification logic a developer writes inside their own program; an application-level Falcon verifier is the smart-contract-wallet pattern, available on any sufficiently expressive chain, and is not a chain-provided facility.

Solana exposes EC signature verification through native [precompiled programs](https://solana.com/docs/core/programs/precompiles): Ed25519Program, Secp256k1Program (ECDSA secp256k1 with pubkey recovery), and Secp256r1Program (NIST P-256). All three are EC-based; no PQC verification primitive is on mainnet, testnet, or feature-flagged.

A chain-provided **Falcon** verification syscall was proposed in [SIMD-0461](https://github.com/solana-foundation/solana-improvement-documents/pull/461), but it was [closed unmerged on June 17, 2026](https://github.com/solana-foundation/solana-improvement-documents/pull/461); maintainers paused the effort pending demand and signalled they would reopen it later, pointing to an application-level on-chain Falcon verifier as the near-term route. The two validator-client syscall efforts that supported it — [firedancer-io/firedancer#9446](https://github.com/firedancer-io/firedancer/pull/9446) (native C, Jump Trading; last iterated April 22–29, 2026) and [anza-xyz/solana-sdk#537](https://github.com/anza-xyz/solana-sdk/pull/537) (liboqs-based, external contributor; stale since February 1, 2026, `mergeable_state: dirty`) — are no longer in active development. A separate hash-primitive proposal, [SIMD-0563](https://github.com/solana-foundation/solana-improvement-documents/pull/563) (a Keccak-f1600 syscall, opened June 15, 2026), is referenced as something that would speed an application-level verifier.

This is graded on the chain-provided primitive only. With the syscall proposal closed and the client implementations stale, no PQ verification primitive is in active flight; a chain-provided primitive remains plausible (the proposal can be reopened) but is back at the roadmap stage, hence the C rather than a higher grade.

**Current state.** No PQC verification primitive on mainnet, testnet, or behind a feature flag. The chain-provided syscall proposal is closed; the surviving Falcon path is application-level.

**Planned future work.** The Solana Foundation's December 2026 milestone table lists a post-quantum verification syscall for Q1 2027 alongside the recovery-key program. SIMD-0563 (Keccak-f1600 syscall) would also speed application-level verifiers.

## 5. Other Features

### Turbine block propagation

**Current state.** Turbine splits blocks into Reed-Solomon-coded packets and distributes them via a stake-weighted random tree per packet, [derived from Ed25519 packet signatures](https://www.helius.dev/blog/turbine-block-propagation-on-solana). Shred ordering and Merkle roots are leader-signed with Ed25519. Turbine has a real EC dependency in its tree derivation and packet authentication.

**Planned future work.** No SIMD or working-group thread proposes PQ alternatives for Turbine.

### Gulf Stream and Proof of History

**Current state.** [Gulf Stream](https://www.helius.dev/blog/solana-gulf-stream) is a mempool-less forwarding protocol — transactions are forwarded directly to the current or next slot leader. It adds no cryptography beyond the transaction-layer Ed25519. Proof of History is a VDF-like sequential SHA-256 hashing chain; it is hash-based and unaffected by Shor's algorithm in isolation.

**Planned future work.** No PQ-specific work published for Gulf Stream or PoH.

## 6. EC Sunset

**Grade: F ❌**

> Adding PQC alongside EC is not the same as retiring EC. For reference, Solana's PQC-adoption ratings per category are: Tx Signatures 🗺️, Consensus 🗺️, P2P ❌, On-Chain 🗺️, Other ❌.

The [Foundation's April 27, 2026 statement](https://solana.com/news/quantum-readiness) is explicit: *"no change is required today or likely anytime soon."* The proposed wallet-migration sequence — research, then new wallets, then migrate existing wallets — does not impose mandatory deprecation, a fork date, or a scheduled retirement of Ed25519. SIMD-0461 frames **Falcon** as *"an alternative to the existing Ed25519 signatures,"* explicitly additive. Searches for `deprecate`, `sunset`, `retire`, or `remove ed25519` against the Solana Improvement Documents repository return no matches.

**Current state.** No EC retirement scheduled. All proposed PQC work is additive.

**Planned future work.** None published.

## Governance

Solana's protocol changes flow through the [Solana Improvement Documents (SIMDs)](https://github.com/solana-foundation/solana-improvement-documents) repository, with implementation work in [Anza's Agave](https://github.com/anza-xyz/agave), [Firedancer](https://github.com/firedancer-io/firedancer) (Jump Trading), and [Sig](https://github.com/Syndica/sig) (Syndica) validator clients. SIMDs progress through `Idea` → `Review` → `Implemented` lifecycle; merging requires Anza approval per `simd-bot`'s gating rules.

Active PQ-relevant work:

- [SIMD-0461](https://github.com/solana-foundation/solana-improvement-documents/pull/461) — Falcon verification syscall. Status: Closed (unmerged) 2026-06-17; maintainers paused pending demand.
- [SIMD-0563](https://github.com/solana-foundation/solana-improvement-documents/pull/563) — Keccak-f1600 syscall. Status: Open (created 2026-06-15). Hash primitive referenced as support for an application-level Falcon verifier.
- [firedancer-io/firedancer#9446](https://github.com/firedancer-io/firedancer/pull/9446) — Native C Falcon syscall. Last iterated April 22–29, 2026; stale.
- [anza-xyz/solana-sdk#537](https://github.com/anza-xyz/solana-sdk/pull/537) — Falcon via liboqs. Status: stale since 2026-02-01; merge conflicts.
- [SIMD-0326 (Alpenglow)](https://github.com/solana-foundation/solana-improvement-documents/pull/326) — consensus rewrite. Non-PQC; included for context.

Foundation activity:

- 2025-12 — [Project Eleven partnership](https://www.prnewswire.com/news-releases/project-eleven-to-advance-post-quantum-security-for-the-solana-network-302642847.html) announced; research prototype testnet with **ML-DSA** / Dilithium.
- 2026-04-27 — [Solana Foundation: Solana's Quantum Readiness](https://solana.com/news/quantum-readiness) — first Foundation-level statement naming Falcon. Wallet-scoped. Both Anza and Firedancer/Jump independently named Falcon/FN-DSA as their candidate.
- 2026-04-27 to 2026-04-28 — [Cointelegraph](https://cointelegraph.com/news/solana-introduces-post-quantum-solution-falcon-on-two-validator-clients) and other outlets cover the Foundation post and dual-client algorithm convergence.

Searches across `firedancer-io`, `anza-xyz`, and `Syndica` for `post-quantum`, `pqc`, `liboqs`, `mlkem`, and similar terms found no P2P PQ work as of the source's last scan.

---

_Generated on 9 Dec 2026 based on information as of 9 Dec 2026._

_[Propose a correction or update](https://github.com/tectonic-labs/quantum-tracker-data/issues/new?template=data-correction.yml)_

_Editorial policy: none currently published._
