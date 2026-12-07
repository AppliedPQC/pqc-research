# pqc-research

Research notes from [Applied Post-Quantum Cryptography](https://appliedpqc.io/) —
standards, chains, protocols, and the code that implements them.

Companion to the book at [`AppliedPQC/AppliedPQC`](https://github.com/AppliedPQC/AppliedPQC)
and the resource list at [`AppliedPQC/awesome-pqc`](https://github.com/AppliedPQC/awesome-pqc).

## Reports

| Report | Subject |
| --- | --- |
| [Post-quantum migration for Bitcoin layer 2s](bitcoin-l2-pq-migration.md) | Where an L2's quantum exposure sits, who owns each fix, and a read of the GOAT stack as the evidence it was derived from |
| [NIST IR 8547, from draft to final](nist-ir-8547-final.md) | What changed in NIST's transition schedule between the 2024 draft and the October 2026 final: deprecation at every key size, the EO 14412 and OMB M-26-15 deadlines, ML-KEM-768 as the default, and the room given to hybrids |
| [Global PQC upgrade algorithms](global-pqc-upgrade-algorithms.md) | Which post-quantum public-key algorithms are standards, selected or under evaluation at NIST, ISO/IEC, KpqC, China's NGCC and Russia's TC 26; their sizes and speeds; which algorithms and dates each country has chosen; and what has been broken |
| [PQSB vault 使用规则](pqsb-vault-usage.md) | In Chinese: how to use vaults in Espresso Systems' Practical Quantum Safe Bitcoin — no mnemonic support, one SegWit PQSB address and one payment per vault, one spend of the whole amount with no change output, and fee bumps by the recipient only |
| [Post-quantum Privacy Pass](privacy-pass-post-quantum.md) | Cloudflare Research's anonymous credentials from UOV and VOLE-in-the-head: PoMFRIT, VOLE-IHAT and VOLE-ACT, their sizes and costs, and the `vole-mole` code |

## Method

Claims come from **primary artifacts** — specification text, changelogs, issue
trackers, repository trees, and the design documents of the schemes themselves —
not from secondary coverage. Each report records when it was checked and what it
could not verify.

## Status

Dated snapshots, not maintained documents. Standards, repositories and roadmaps
move quickly; check the date at the top of each report.
