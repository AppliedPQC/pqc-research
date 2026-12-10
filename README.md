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
| [Post-quantum Privacy Pass](privacy-pass-post-quantum.md) | Cloudflare Research's anonymous credentials from UOV and VOLE-in-the-head: PoMFRIT, VOLE-IHAT and VOLE-ACT, their sizes and costs, and the `vole-mole` code |
| [MuSig2 on P-521: a migration proposal](musig2-p521-migration-proposal.md) | How Bitcoin's multi-party functions migrate into the December 2026 two-world design: the P-521 nonce-width fix, what ports and what does not, and why post-quantum aggregation does not exist yet |
| [Global PQC migration: government plans and enterprise spend](global-pqc-migration-costs.md) | Government migration budgets and deadlines across 15+ jurisdictions; enterprise cost benchmarks (BCG, Everest, Meticulous, QSECDEF); budget allocation surveys (Forrester, Gartner, Keyfactor, Sectigo); migration sequencing (two-track model, five-phase roadmap); opportunity analysis (HSM, discovery, application refactoring); China's sovereign algorithm track |
| [Europe PQC migration research](europe-pqc-migration-research.md) | EU roadmap and Quantum Act; national timelines and budgets for Germany, France, Netherlands, UK; quantum technology investment vs PQC migration budget; STEF €50B fund status |
| [Post-quantum readiness capabilities](pqc-readiness-summary.md) | Discovery and inventory tools, standards and conformance, libraries and reference implementations, protocol integration and deployment patterns from the awesome-pqc repository |

## Method

Claims come from **primary artifacts** — specification text, changelogs, issue
trackers, repository trees, and the design documents of the schemes themselves —
not from secondary coverage. Each report records when it was checked and what it
could not verify.

## Status

Dated snapshots, not maintained documents. Standards, repositories and roadmaps
move quickly; check the date at the top of each report.
