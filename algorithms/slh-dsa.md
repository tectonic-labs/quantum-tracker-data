# SLH-DSA (SPHINCS+) — PQC Adoption Across L1s

| | |
|---|---|
| **Type** | Signature |
| **Cryptographic family** | Hash-based (stateless) |
| **NIST standardization** | FIPS 205 |
| **Typically replaces** | ECDSA / EdDSA |
| **L1 blockchains tracked** | 12 |

SLH-DSA, standardized by NIST as FIPS 205 and developed as SPHINCS+, is a stateless hash-based signature scheme. Its security rests only on the underlying hash function, giving it the most conservative assumptions of the standardized post-quantum signatures, at the cost of larger signatures.

## Adoption summary

| Status | L1s |
|--------|----:|
| ✅ Implemented | 2 |
| 🧪 Testnet Live | 0 |
| 🔧 In Development | 2 |
| 🗺️ On Roadmap | 1 |
| ⚠️ Discussed | 7 |
| **Total** | **12** |

Each L1 is counted once, in its furthest-along adoption status. A chain listed under a given status may still be earlier-stage in some categories; the per-chain detail below shows every category each chain applies the algorithm to.

## L1 blockchains (12)

- ✅ **[Arc](../chains/l1/arc.md)**
  - On-Chain — Implemented
  - Tx Signatures — In Development
- ✅ **[Nervos Network](../chains/l1/nervos-network.md)** — Tx Signatures, On-Chain — Implemented (Quantum-Resistant Lock Script, mainnet 2025)
- 🔧 **[Aptos](../chains/l1/aptos.md)**
  - Tx Signatures — In Development
  - On-Chain — In Development
- 🔧 **[Zcash](../chains/l1/zcash.md)** — Tx Signatures — In Development
- 🗺️ **[Solana](../chains/l1/solana.md)** — Tx Signatures — On Roadmap (recovery-key program, target 31 March 2027)
- ⚠️ **[Bitcoin](../chains/l1/bitcoin.md)** — Tx Signatures, On-Chain — Discussed (named in earlier BIP-360 drafts; Project Eleven's "Quantum-Safe Taproot" SLH-DSA fallback)
- ⚠️ **[Cardano](../chains/l1/cardano.md)** — Tx Signatures, On-Chain — Discussed (CIP #1144 survey)
- ⚠️ **[Ethereum](../chains/l1/ethereum.md)** — Tx Signatures — Discussed (researcher proposal, June 2026; no EIP filed)
- ⚠️ **[IOTA](../chains/l1/iota.md)** — Other (IOTA Identity) — Discussed
- ⚠️ **[Sei](../chains/l1/sei.md)** — Tx Signatures, Consensus — Discussed
- ⚠️ **[Sonic](../chains/l1/sonic.md)** — Tx Signatures, Consensus — Discussed
- ⚠️ **[Sui](../chains/l1/sui.md)** — On-Chain — Discussed

---

_Generated on 09 December 2026 from the L1 chain reports in this dataset._

_[Propose a correction or update](https://github.com/tectonic-labs/quantum-tracker-data/issues/new?template=data-correction.yml)_
