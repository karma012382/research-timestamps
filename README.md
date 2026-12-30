# KΛRMA Research — Opaque Cryptographic Priority Timestamps

Public, zero-disclosure cryptographic timestamp ledger maintained by **Kangsu Kim (KΛRMA Research · ORCID: `0009-0003-3133-8151`)**.

## Scheme
- Each entry commits a single opaque **SHA-256 Merkle root** over independently 256-bit salted private research archives (padded to a power of two).
- Domain separation: `leaf = SHA256(0x00 || canonical_json_bytes)`, `node = SHA256(0x01 || left || right)`.
- Each Merkle root is anchored independently in:
  1. **Bitcoin** via [OpenTimestamps](https://opentimestamps.org) (`.ots` proofs stored under `ots/`), and
  2. **GitHub** via immutable commit history in `COMMITMENTS.tsv`.
- **Selective disclosure:** Upon future publication of any individual result, releasing that leaf's salted JSON manifest together with its Merkle authentication path proves existence prior to the recorded timestamp without revealing any other sealed work.

## Contact
- Email: `KARMA082@proton.me`
- ORCID: `https://orcid.org/0009-0003-3133-8151`
- Research portal: `https://thebenchmarque.com/karma-research#krForm`
