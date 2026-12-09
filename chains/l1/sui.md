# Sui (SUI) — Public PQC Readiness Report

| | |
|---|---|
| **Name** | Sui |
| **Ticker** | SUI |
| **Website** | https://sui.io |
| **GitHub** | https://github.com/MystenLabs/sui |
| **On-chain environment** | Move VM (Sui Move variant) |
| **Mainnet genesis** | 2023-05-03 |

## Summary

| Category | Grade | Icon | Status |
|----------|:-----:|:----:|--------|
| Transaction Signatures | A | ✅ | Shipped |
| Consensus | C | 🗺️ | Roadmapped |
| P2P Networking | D | ⚠️ | Discussed |
| On-Chain Logic | D | ⚠️ | Discussed |
| Other Features | C | 🗺️ | Roadmapped |
| EC Sunset | F | ❌ | Not Discussed |

Sui went from early library work to a live mainnet feature in 2026. After announcing its post-quantum plan in August, Sui shipped optional **ML-DSA-65** signatures for user transactions: devnet in October, testnet on 26 November, and [mainnet on 9 December 2026](https://sui.io/blog/post-quantum-signatures-mainnet). Existing accounts can switch to a post-quantum key through address aliases, keeping the same address and assets, and the new keys can be derived from the recovery phrase users already hold.

The rest of the stack has dated plans rather than shipped code. Validators are due to move block and checkpoint signing to **ML-DSA-44** in February 2027, a post-quantum version of zkLogin is targeted for the first quarter of 2027, and hash-based **SLH-DSA** is being offered through Move smart-contract vaults. Post-quantum signatures are optional, and Sui has not announced any plan to retire its elliptic-curve schemes.

## Proposed and Implemented PQC Algorithms

| Algorithm | Replaces | Category | Status |
|-----------|----------|----------|--------|
| **ML-DSA-65** (FIPS 204) | Ed25519, secp256k1, secp256r1 | Tx Signatures | Implemented |
| **ML-DSA-44** (FIPS 204) | BLS12-381 | Consensus | On Roadmap |
| **SLH-DSA-SHA2-128s** (FIPS 205) | Ed25519, secp256k1 (high-value vaults) | On-Chain | Discussed |

## 1. Transaction Signatures

**Grade: A ✅**

Sui transactions have been signed with Ed25519, secp256k1 or secp256r1, with MultiSig combining any of these. Sui's signature architecture registers each scheme with its own flag, which made adding a new one a contained change.

**Current state.** **ML-DSA-65** user signatures are [live on mainnet](https://sui.io/blog/post-quantum-signatures-mainnet) as an optional scheme (signature flag 0x07, [protocol version 145](https://cryptobriefing.com/sui-post-quantum-signatures-mainnet/)). Accounts can rotate their authorization key to **ML-DSA-65** through address aliases without changing address or moving assets, and the Sui SDK supports the new scheme. Slush, Mysten's wallet, enables post-quantum addresses in developer mode in December 2026, with a public release planned for January 2027. Ed25519, secp256k1 and secp256r1 continue to work.

**Planned future work.** Broader wallet support, and hardware wallet support in 2027. Sui has also described a multisig option that can require both a classical and an **ML-DSA-65** signature.

## 2. Consensus

**Grade: C 🗺️**

Sui uses [Mysticeti](https://docs.sui.io/concepts/how-sui-works/consensus), a low-latency BFT consensus protocol. Validators sign blocks and checkpoints with BLS12-381, a pairing-based elliptic-curve scheme.

**Current state.** Validators still sign with BLS12-381.

**Planned future work.** Sui has [committed](https://sui.io/blog/post-quantum-signatures-mainnet) to moving Mysticeti block signing and checkpoint signatures to **ML-DSA-44**, targeted for February 2027.

## 3. P2P Networking

**Grade: D ⚠️**

Sui runs a custom peer-to-peer networking layer with classical node identity and TLS.

**Current state.** Classical key exchange and node identity.

**Planned future work.** Sui has [said](https://sui.io/blog/post-quantum-signatures-mainnet) that core protocols, including TLS, will be made post-quantum in the coming months. No design or date has been published.

## 4. On-Chain Logic

**Grade: D ⚠️**

Sui Move provides built-in modules for Ed25519, secp256k1 and secp256r1 signature verification.

**Current state.** No post-quantum signature verification is available as a built-in Move module.

**Planned future work.** Sui's [post-quantum signature design](https://www.sui.io/blog/suis-post-quantum-signature-schemes) offers hash-based **SLH-DSA-SHA2-128s** for high-value assets through Move smart-contract vaults rather than as a native scheme. That work runs at the contract level; no native verification module has been announced.

## 5. Other Features

**Grade: C 🗺️**

**zkLogin** is Sui's social-login authentication system, letting users authenticate with Google, Twitch and other OpenID providers through zero-knowledge proofs. zkLogin uses [Groth16 SNARKs](https://docs.sui.io/concepts/cryptography/transaction-auth/zklogin) over BN254 elliptic-curve pairings. A quantum adversary could forge Groth16 proofs, and the exposure is **retroactive**: historical proofs could be used to link social accounts to on-chain identities.

**Current state.** zkLogin remains on Groth16/BN254.

**Planned future work.** A post-quantum zkLogin is [targeted for Q1 2027](https://sui.io/blog/post-quantum-signatures-mainnet). Sui notes it depends on upgrades by external single-sign-on providers and is adding a layer that can adapt to those changes.

## 6. EC Sunset

**Grade: F ❌**

> Adding PQC alongside EC is not the same as retiring EC. For reference, Sui's PQC-adoption ratings per category are: Tx Signatures ✅, Consensus 🗺️, P2P ⚠️, On-Chain ⚠️, Other 🗺️.

Post-quantum signatures on Sui are opt-in, and legacy addresses keep working. Sui has not published any timeline for retiring Ed25519, secp256k1, secp256r1, BLS12-381 or the Groth16-based zkLogin.

**Current state.** No EC removal plans disclosed for any category.

**Planned future work.** None disclosed.

## Governance

Sui's protocol changes follow the [SIP (Sui Improvement Proposal)](https://github.com/MystenLabs/sui-improvement-proposals) process on GitHub. Core development is led by [Mysten Labs](https://mystenlabs.com), with oversight from the Sui Foundation. Protocol features are switched on through versioned protocol upgrades, first on devnet and testnet and then on mainnet.

Post-quantum material:

- [Post-quantum signatures on mainnet](https://sui.io/blog/post-quantum-signatures-mainnet): mainnet launch and the roadmap for consensus, checkpoints and zkLogin.
- [Sui's post-quantum signature schemes](https://www.sui.io/blog/suis-post-quantum-signature-schemes): Mysten Labs' design for **ML-DSA-65** accounts and **SLH-DSA** vaults.

### References

- [Sui documentation: signature schemes](https://docs.sui.io/concepts/cryptography/transaction-auth/keys-and-addresses)
- [Sui documentation: zkLogin](https://docs.sui.io/concepts/cryptography/transaction-auth/zklogin)
- [Sui documentation: Mysticeti consensus](https://docs.sui.io/concepts/how-sui-works/consensus)
- [fastcrypto repository](https://github.com/MystenLabs/fastcrypto)
- [Sui Improvement Proposals](https://github.com/MystenLabs/sui-improvement-proposals)

---

_Generated on 9 Dec 2026 based on information as of 9 Dec 2026._

_[Propose a correction or update](https://github.com/tectonic-labs/quantum-tracker-data/issues/new?template=data-correction.yml)_

_Editorial policy: none currently published._
