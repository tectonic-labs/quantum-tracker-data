# Arc — Public PQC Readiness Report

| | |
|---|---|
| **Name** | Arc |
| **Website** | https://www.arc.network/ |
| **GitHub** | https://github.com/circlefin/arc-node |
| **Twitter / X** | https://x.com/Arc |
| **On-chain environment** | EVM |
| **Mainnet genesis** | 2026-09-16 (public mainnet launch) |

## Summary

| Category | Grade | Icon | Status |
|----------|:-----:|:----:|--------|
| Transaction Signatures | B | 🔧 | In Development |
| Consensus | C | 🗺️ | Roadmapped |
| P2P Networking | C | 🗺️ | Roadmapped |
| On-Chain Logic | A | ✅ | Shipped |
| Other Features | ➖ | ➖ | Not Applicable |
| EC Sunset | D | ⚠️ | Discussed |

> **Testnet activity**: Arc's public testnet (chain ID 1244) has offered opt-in **SLH-DSA-SHA2-128s** transaction signing alongside ECDSA. Post-quantum transaction signing is not yet active on mainnet.

Arc is a stablecoin-focused, EVM-compatible Layer 1 built by Circle, with USDC as its gas token. Its [public mainnet launched on 16 September 2026](https://www.theblock.co/news/ecosystems/2026-09-16-circle-launches-arc-mainnet-blackrock-and-visa-among-validators-mints-10-billion-arc-tokens-415250), operated by a permissioned validator set of Circle and a group of financial institutions. Circle published a [post-quantum research paper](https://6778953.fs1.hubspotusercontent-na1.net/hubfs/6778953/PDFs/quantum_paper.pdf) and roadmap before launch, describing a phased path: opt-in post-quantum signatures, then hybrid classical and post-quantum operation, then a switch to fully post-quantum systems.

As of December 2026, Arc mainnet [supports on-chain verification](https://www.circle.com/blog/circles-preparations-for-the-post-quantum-era) of **SLH-DSA-SHA2-128s**, the hash-based signature standard in FIPS 205, so applications can check post-quantum signatures alongside classical ones. Circle describes post-quantum transaction signing as the next deliverable and says it is front-loading most of its core post-quantum transition work into early 2027. Validator signatures and networking remain classical, with upgrades on the roadmap.

## Proposed and Implemented PQC Algorithms

| Algorithm | Replaces | Category | Status |
|-----------|----------|----------|--------|
| **SLH-DSA-SHA2-128s** (FIPS 205) | ecrecover / ECDSA verification | On-Chain | Implemented |
| **SLH-DSA-SHA2-128s** (FIPS 205) | ECDSA secp256k1 | Tx Signatures | In Development |

## Transaction Signatures

**Grade: B 🔧**

Arc accounts sign transactions with ECDSA over secp256k1, as on other EVM chains.

**Current state.** ECDSA is the default. Opt-in **SLH-DSA-SHA2-128s** signing has run on the public testnet. On mainnet, Circle's [December 2026 update](https://www.circle.com/blog/circles-preparations-for-the-post-quantum-era) describes post-quantum transaction signing as the next step, which it is building now.

**Planned future work.** Circle's [roadmap](https://www.arc.network/blog/arcs-quantum-resistant-design-and-roadmap-why-it-matters) begins with optional post-quantum wallets and signatures, followed by a hybrid phase in which classical and post-quantum signatures run side by side.

## Consensus

**Grade: C 🗺️**

Arc uses the Malachite BFT consensus engine with a permissioned validator set. Validator signatures are classical.

**Current state.** Validators sign with classical keys.

**Planned future work.** Circle's [research paper](https://6778953.fs1.hubspotusercontent-na1.net/hubfs/6778953/PDFs/quantum_paper.pdf) commits to upgrading validator signatures to a post-quantum scheme. The algorithm has not been chosen; the paper notes the need for a post-quantum alternative to aggregated signatures.

## P2P Networking

**Grade: C 🗺️**

Arc nodes communicate over libp2p, whose Noise handshake uses classical key exchange.

**Current state.** Classical key exchange and node identity.

**Planned future work.** The [research paper](https://6778953.fs1.hubspotusercontent-na1.net/hubfs/6778953/PDFs/quantum_paper.pdf) lists a post-quantum upgrade of libp2p and the Noise protocol as part of its transition phase.

## On-Chain Logic

**Grade: A ✅**

Arc offers the standard EVM signature-recovery precompile alongside a native verification function for a post-quantum scheme.

**Current state.** Arc mainnet [supports on-chain verification](https://www.circle.com/blog/circles-preparations-for-the-post-quantum-era) of **SLH-DSA-SHA2-128s** signatures, which applications can use alongside standard signatures.

**Planned future work.** Circle's paper describes an eventual post-quantum-only mode for signature recovery as part of the final transition phase.

## Other Features

Arc does not support any special features.

## EC Sunset

**Grade: D ⚠️**

> Adding PQC alongside EC is not the same as retiring EC. For reference, this chain's PQC-adoption ratings per category are: Tx Signatures 🔧, Consensus 🗺️, P2P 🗺️, On-Chain ✅, Other ➖.

Circle's [research paper](https://6778953.fs1.hubspotusercontent-na1.net/hubfs/6778953/PDFs/quantum_paper.pdf) states that Arc and USDC smart contracts will eventually reject ECDSA-signed transactions, and its [phased plan](https://www.circle.com/blog/circles-preparations-for-the-post-quantum-era) ends with a switch to fully post-quantum systems, with notice and recovery mechanisms.

**Current state.** ECDSA remains fully accepted, including for new accounts.

**Planned future work.** Retirement of ECDSA is part of Circle's final phase, with no date attached.

## Governance

Arc protocol changes are led by Circle. Circle releases new versions of the reference client, `arc-node`, and node operators upgrade before a hard fork activates at a set block height. Post-quantum milestones are published as Circle roadmap phases.

Post-quantum material:

- [Circle's preparations for the post-quantum era](https://www.circle.com/blog/circles-preparations-for-the-post-quantum-era): what is live on Arc and the phased plan for Arc, USDC and CCTP.
- [Arc's quantum-resistant design and roadmap](https://www.arc.network/blog/arcs-quantum-resistant-design-and-roadmap-why-it-matters)
- [Circle post-quantum research paper](https://6778953.fs1.hubspotusercontent-na1.net/hubfs/6778953/PDFs/quantum_paper.pdf)

Reference documentation:

- [Introducing Arc](https://www.circle.com/blog/introducing-arc-an-open-layer-1-blockchain-purpose-built-for-stablecoin-finance)
- [arc-node repository](https://github.com/circlefin/arc-node)

---

_Generated on 9 Dec 2026 based on information as of 9 Dec 2026._

_[Propose a correction or update](https://github.com/tectonic-labs/quantum-tracker-data/issues/new?template=data-correction.yml)_

_Editorial policy: none currently published._
