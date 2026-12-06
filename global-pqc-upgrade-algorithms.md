# The global post-quantum upgrade algorithms: a complete inventory

> A dated snapshot of every post-quantum public-key algorithm that is a standard,
> a selected candidate, or a live first-round candidate anywhere in the world,
> with the security assumption behind each, the standardising programme, and the
> concrete sizes and speeds where measured.
>
> Checked against primary sources on 6 December 2026: the NIST FIPS pages and
> NIST IR 8547 (final, October 2026); the PQShield NIST Signatures Zoo
> (data last changed 2026-12-02, CC BY-SA 4.0); the ICCS/NGCC first-round
> notices (niccs.org.cn, 20 September 2026); the KpqC and ISO/IEC 18033-2
> amendment records; and the Wikipedia NIST-PQC standardization article.
>
> This is a snapshot, not a maintained document. Standards and attacks move
> quickly; check the date at the top of this file.

## 0. What "upgrade" means here

A quantum computer running Shor's algorithm breaks every public-key scheme in
current use — RSA, Diffie–Hellman, ECDSA, EdDSA, ECDH, and China's SM2/SM9 —
because all of them rest on integer factorisation or the discrete logarithm.
An *upgrade* algorithm is a public-key scheme whose hardness assumption is
believed to survive Shor's algorithm. The candidate assumptions are:

- **Lattices** — Module-LWE / Module-SIS, Ring-LWE, NTRU. The dominant family.
- **Codes** — syndrome decoding, QC-MDPC, QCSD, rank syndrome decoding, the
  McEliece problem over binary Goppa codes.
- **Hashes** — collision and second-preimage resistance only (SPHINCS+, XMSS,
  and the symmetric-based signature families).
- **Multivariate** — solving systems of quadratic equations over finite fields
  (UOV and its relatives).
- **Isogenies** — the supersingular elliptic-curve isogeny problem (SIKE and
  SQIsign). SIKE was broken in 2022; SQIsign survives.
- **MPC-in-the-head / zero-knowledge** — a signature compiled from a
  zero-knowledge proof, resting on the underlying hard problem (code-based,
  multivariate, or symmetric).

Symmetric cryptography is *not* part of the upgrade. AES, SHA-2 and SHA-3 are
quantum-resistant by parameter choice — Grover's algorithm costs a square root,
so AES-256 and SHA-512 keep 128 and 256 bits of quantum security. The upgrade
is a public-key problem only.

## 1. The standardised algorithms

### 1.1 NIST FIPS — published and final

| Algorithm | FIPS | Primitive | Assumption | Parameter sets | Status |
|---|---|---|---|---|---|
| ML-KEM (Kyber) | 203 | KEM | Module-LWE | 512 (L1), 768 (L3), 1024 (L5) | Final, 13 Aug 2024 |
| ML-DSA (Dilithium) | 204 | Signature | Module-LWE / Module-SIS | 44 (L2), 65 (L3), 87 (L5) | Final, 13 Aug 2024 |
| SLH-DSA (SPHINCS+) | 205 | Signature | Hash-based | 128/192/256 × s/f | Final, 13 Aug 2024 |

ML-KEM-768 is the recommended default parameter set (NIST IR 8547, final).
ML-DSA-44 drops to category 1 if paired with a random bit generator offering
less than 192 bits of security (IR 8547 footnote).

### 1.2 NIST — selected, standard pending

| Algorithm | FIPS | Primitive | Assumption | Parameter sets | Status |
|---|---|---|---|---|---|
| FN-DSA (Falcon) | 206 (draft) | Signature | NTRU-SIS | 512 (L1), 1024 (L5) | Selected 2022; draft pending |
| HQC | (pending) | KEM | Quasi-Cyclic Syndrome Decoding | 128 (L1), 192 (L3), 256 (L5) | Selected 11 Mar 2025 |

Falcon's signing relies on floating-point Gaussian sampling, which is hard to
implement in constant time; NIST cites this as the reason FIPS 206 lags the
other three. As of mid-2026 the Initial Public Draft had not been released. HQC
was the fifth algorithm selected, as a code-based backup to the lattice-based
ML-KEM; a FIPS specifying HQC-KEM is under development, expected final 2027.

### 1.3 NIST on-ramp — additional digital signatures

A second NIST process, opened in 2022, for signatures outside structured
lattices. Round 3 (the current round) holds nine candidates:

| Algorithm | Primitive family | Assumption |
|---|---|---|
| FAEST | Symmetric | AES (breaking-AES ZK) |
| MQOM | MPC-in-the-head | Multivariate quadratic |
| SDitH | MPC-in-the-head | Syndrome decoding (code-based) |
| MAYO | Multivariate | Unbalanced Oil and Vinegar |
| QR-UOV | Multivariate | Unbalanced Oil and Vinegar |
| SNOVA | Multivariate | Non-commutative ring UOV |
| UOV | Multivariate | Unbalanced Oil and Vinegar |
| SQIsign | Isogenies | Endomorphism ring problem |
| HAWK | Lattices | Lattice isomorphism — **withdrawn** |

HAWK was withdrawn after an AI-assisted attack (Anthropic's Claude Mythos)
weakened it; parameter adjustments would have made it uncompetitive. NIST has
indicated the multivariate candidates will probably need a further round.

### 1.4 KpqC — South Korea (selected January 2025)

| Algorithm | Primitive | Assumption |
|---|---|---|
| AIMer | Signature | Symmetric (AIM OWF) |
| HAETAE | Signature | MLWE / MSIS (lattice) |
| NTRU+ | KEM | NTRU (lattice) |
| SMAUG-T | KEM | MLWE / MLWR (lattice) |

### 1.5 ISO/IEC — the 18033-2 amendment

Amendment 2 to ISO/IEC 18033-2 (asymmetric encryption), published June 2026,
adds post-quantum KEMs:

| Algorithm | Primitive | Assumption |
|---|---|---|
| Classic McEliece | KEM | Syndrome decoding (binary Goppa) |
| FrodoKEM | KEM | LWE (unstructured) |

Classic McEliece was a NIST round-4 candidate that NIST declined to
standardise, but ISO standardised it in June 2026. Its keys are large — a
1 MB public key at level 5 — but its ciphertexts are tiny (96–208 bytes) and
it has the longest cryptanalytic track record of any KEM.

### 1.6 China — ICCS NGCC

China's Next-generation Commercial Cryptographic Algorithms program, run by the
Institute of Commercial Cryptography Standards (ICCS), launched 5 February 2025.
It **excludes algorithms already standardised elsewhere**, so ML-KEM, ML-DSA and
the other NIST standards cannot be entered. First-round candidates were
published 20 September 2026: 84 public-key and 35 hash algorithms (section 3).
No NGCC algorithm is a standard yet; first-round evaluation is expected to
finish in June 2027.

## 2. Concrete sizes and speeds

Sizes are bytes; speeds are wall-clock medians on an Intel Xeon 6975P-C, from
the PQShield zoo (data 2026-12-02). "pk" = public key, "sig" = signature,
"ct" = ciphertext / encapsulated key. Levels are NIST categories for the
standards, and the programme's own scale for the others.

### 2.1 KEMs

| Scheme | Programme | Level | pk | ct | Keygen | Encaps | Decaps | Assumption |
|---|---|---|---:|---:|---:|---:|---:|---|
| ML-KEM-512 | FIPS 203 | 1 | 800 | 768 | 6.2 µs | 6.9 µs | 8.2 µs | MLWE |
| ML-KEM-768 | FIPS 203 | 3 | 1,184 | 1,088 | 9.3 µs | 10.0 µs | 12.0 µs | MLWE |
| ML-KEM-1024 | FIPS 203 | 5 | 1,568 | 1,568 | 12.9 µs | 13.9 µs | 16.6 µs | MLWE |
| HQC-128 | selected | 1 | 2,241 | 4,433 | 19.0 µs | 35.7 µs | 87.5 µs | QCSD |
| HQC-192 | selected | 3 | 4,514 | 8,978 | 42.8 µs | 81.6 µs | 191.0 µs | QCSD |
| HQC-256 | selected | 5 | 7,237 | 14,421 | 83.9 µs | 162.6 µs | 377.6 µs | QCSD |
| Classic McEliece 348864 | ISO | 1 | 261,120 | 96 | 10.6 ms | 8.8 µs | 27.1 µs | Goppa SD |
| Classic McEliece 460896 | ISO | 3 | 524,160 | 156 | 31.9 ms | 15.7 µs | 59.4 µs | Goppa SD |
| Classic McEliece 6688128 | ISO | 5 | 1,044,992 | 208 | 76.4 ms | 35.6 µs | 79.9 µs | Goppa SD |
| FrodoKEM-640-AES | ISO | 1 | 9,616 | 9,752 | 252.2 µs | 279.1 µs | 269.1 µs | LWE |
| FrodoKEM-1344-AES | ISO | 5 | 21,520 | 21,696 | 854.1 µs | 887.1 µs | 856.6 µs | LWE |
| NTRU+768 | KpqC | 1 | 1,152 | 1,152 | 7.4 µs | 9.2 µs | 6.3 µs | NTRU |
| NTRU+1152 | KpqC | 5 | 1,728 | 1,728 | 11.8 µs | 13.2 µs | 9.2 µs | NTRU |
| SMAUG-T128 | KpqC | 1 | 672 | 672 | 8.3 µs | 6.9 µs | 9.5 µs | MLWE/MLWR |
| SMAUG-T256 | KpqC | 5 | 1,440 | 1,376 | 14.5 µs | 14.1 µs | 19.1 µs | MLWE/MLWR |

The pattern is immediate: ML-KEM is two to three orders of magnitude smaller
than the code-based alternatives, and Classic McEliece trades a megabyte public
key for the smallest ciphertexts and the oldest security record. FrodoKEM is
the conservative lattice option — unstructured LWE, no algebraic shortcut
known, at the cost of 9–21 KB keys.

### 2.2 Signatures

| Scheme | Programme | Level | pk | sig | Sign | Verify | Assumption |
|---|---|---|---:|---:|---:|---:|---|
| ML-DSA-44 | FIPS 204 | 2 | 1,312 | 2,420 | 50.2 µs | 20.9 µs | MLWE/MSIS |
| ML-DSA-65 | FIPS 204 | 3 | 1,952 | 3,309 | 73.3 µs | 33.5 µs | MLWE/MSIS |
| ML-DSA-87 | FIPS 204 | 5 | 2,592 | 4,627 | 93.1 µs | 52.0 µs | MLWE/MSIS |
| SLH-DSA-SHAKE-128s | FIPS 205 | 1 | 32 | 7,856 | 576 ms | 576 µs | Hash-based |
| SLH-DSA-SHAKE-128f | FIPS 205 | 1 | 32 | 17,088 | 26.6 ms | 1.58 ms | Hash-based |
| SLH-DSA-SHAKE-256f | FIPS 205 | 5 | 64 | 49,856 | 94.6 ms | 2.49 ms | Hash-based |
| Falcon-512 | selected | 1 | 897 | 666 | 491 µs | 13.5 µs | NTRU-SIS |
| Falcon-1024 | selected | 5 | 1,793 | 1,280 | 1.03 ms | 23.4 µs | NTRU-SIS |
| HAETAE-2 | KpqC | 2 | 992 | 1,474 | 1.45 ms | 41.1 µs | MLWE/MSIS |
| HAETAE-5 | KpqC | 5 | 2,080 | 2,948 | 2.21 ms | 82.9 µs | MLWE/MSIS |
| AIMer-128f | KpqC | 1 | 32 | 6,944 | 1.18 ms | 1.07 ms | Symmetric |
| SQIsign-I | on-ramp R3 | 1 | 83 | 200 | 24.7 ms | 3.15 ms | Isogenies |
| SQIsign-V | on-ramp R3 | 5 | 169 | 406 | 208 ms | 20.1 ms | Isogenies |
| MAYO-two | on-ramp R3 | 1 | 2,928 | 239 | 22.0 µs | 10.5 µs | MQ |
| SNOVA-I-S | on-ramp R3 | 1 | 1,016 | 272 | 143 µs | 47.6 µs | Ring UOV |
| UOV-Is-pkc | on-ramp R3 | 1 | 66,576 | 96 | 17.5 µs | 48.3 µs | UOV |
| FAEST-128f | on-ramp R3 | 1 | 32 | 5,170 | 400 µs | 290 µs | AES |
| SDitH-L1-gf2-fast | on-ramp R3 | 1 | 70 | 4,914 | 455 µs | 400 µs | Syndrome dec. |
| MQOM-L1-gf16-fast-ct | on-ramp R3 | 1 | 64 | 3,316 | 237 µs | 227 µs | MQ |

Two structural facts stand out. First, the hash-based and symmetric schemes
(ML-DSA's siblings SLH-DSA, AIMer, FAEST) have tiny public keys (32–64 bytes)
but signatures in the tens of kilobytes — the signature is the cost. Second,
the multivariate schemes (MAYO, SNOVA, UOV) invert this: small signatures
(96–272 bytes) but large public keys (up to 447 KB for UOV level 5). Falcon
sits in the middle on both axes, which is why it was attractive as a compact
signature before its floating-point sampling proved hard to standardise.

## 3. China's NGCC first round (20 September 2026)

ICCS published 119 first-round candidates: 34 digital signatures, 41 key
encapsulation mechanisms, 9 key-exchange protocols, and 35 hash functions.
None is a standard. The submission rules exclude NIST-standardised algorithms
and variants without core modifications, set mandatory classical security
levels of 128/256/512 bits (quantum 80/128/256), and invite public review.

### 3.1 Public-key candidates by family

**Lattices (the largest group).** Signatures: Aigis-Sig+, BiT, COMPASS-SIG, CS,
DARTS, Lynxer, MORNING-ATLAS, Octarine, OPS-DSA, Phoenix, Rhyme, Shuttle,
YuanYang.DSA. KEMs: Aigis-Enc+, Amoeba, BIKE-MLThre, BW-KEM, CheetahKEM,
COMPASS-KEM, DKEM, DTRU, FLIT, HARE, HEP-QC, LoongKEM, Lore, MAMBA-Frost,
MAMBA-Viper, Mithril, NEV, NTRE, OAEP-NTRU, Polar-KEM, PolarLAC, Rudraksh2,
Scloud+, TRIKE, Weaver, YuanYang.KEM, ZEN.

**Codes.** Signatures: UVW signature. KEMs: BAG-Loong, BAG-Piglet, BRA, BRQC,
C-Multi-UR-AG, Mito, NSS-HQC, QCTM, QUBE, TriQ-KEM.

**Isogenies.** Signatures: SQIsign2D-push1/2, SQIsign2D2, SQIsignTriangle.
KEMs: QIMEN-PIKE.

**MPC-in-the-head.** Signatures: Qing Luan, ReSolveD-ɑ, Sigurd, SYDO, Tins.

**Multivariate.** Signatures: DOVE, Origami, TSUOV, VDOO.

**Symmetric / hash-based.** Signatures: CEDRUS+C, CEDRUSɑ, Chinith, FlexTree,
Galas, GreatWall, Lynxer, Phoenix.

**Other.** Facto-DSA (cubic factorisation), TRINE (trilinear form equivalence).

### 3.2 Hash candidates (35)

AFS-TrEDM, AXIS, C Hash, CHAMP, uHash, Cuishen, Dragon Hash Family, Duet,
Eijen, FEILIAN, Garnet, Iphe, JuziHash, Laurus, Litchi, LLH, MasterCube,
Megascon, MoFang, Mozi, Neulaser, Pavelor, QILIN, QuantaSylva, TaiChi, CHIME,
Vedak, XRH-1, XRH-2, ZC-DM, ZC-DMC, ZC-EDMC, Thunder Hash Family, WChain, Wish.

The 512-bit public-key levels depend on this hash track: FlexTree's 384- and
512-bit sets extend SM3 in counter mode, and SM3's 256-bit internal state caps
security at 256 bits, so candidates relying on the ICCS placeholder XOF inherit
the same ceiling until a wider-state hash is standardised.

### 3.3 Round-one cryptanalysis

Within three days of the list, ngcc.dev recorded 104 findings against 65 of the
119 candidates. Five designs were broken outright on day two: Tins (a single
signature leaks the signing witness), Facto-DSA-128 (public key yields an
equivalent trapdoor in seconds), MoFang and Neulaser (full-round hash
collisions), and FlexTree (specified verifier forges at 2^40.4). Two IACR
ePrint papers followed: 2026/2232 (eight design-level flaws, AI-assisted) and
2026/2266 (191 findings in seven days, 78 critical). These are preprint claims,
not ICCS conclusions, but they mean the first round will lose most of its
candidates — as NIST's 69→26 and China's own 2018–19 CACR 38→14 did.

## 4. Cross-programme comparison

| Programme | Region | Stage | Signatures | KEMs |
|---|---|---|---|---|
| NIST PQC | United States | FIPS 203/204/205 final; FN-DSA, HQC pending | ML-DSA, SLH-DSA; Falcon selected | ML-KEM; HQC selected |
| NIST on-ramp | United States | Round 3 | FAEST, MQOM, SDitH, MAYO, QR-UOV, SNOVA, UOV, SQIsign (HAWK withdrawn) | — |
| ICCS NGCC | China | Round 1, since 20 Sep 2026 | 34 candidates | 41 KEMs + 9 key exchange |
| KpqC | South Korea | Final selection, Jan 2025 | AIMer, HAETAE | NTRU+, SMAUG-T |
| ISO/IEC 18033-2 | International | Amendment published, Jun 2026 | — | Classic McEliece, FrodoKEM |

## 5. What was broken, and why it matters

| Scheme | Family | Outcome |
|---|---|---|
| SIKE | Isogenies | Broken 2022 (Castryck–Decru, classical computer); withdrawn from NIST round 4 |
| Rainbow | Multivariate | Broken (Beullens, classical computer); did not advance past round 3 |
| HAWK | Lattices | Weakened by AI-assisted attack (Claude Mythos); withdrawn from on-ramp round 3 |
| Classic McEliece | Codes | 2026 key-recovery attacks found; cost higher than information-set decoding for original parameters, mitigable by larger keys; still ISO-standardised |
| NGCC round 1 | mixed | Tins, Facto-DSA, MoFang, Neulaser, FlexTree broken in three days of public review |

The lesson repeats across programmes: a candidate that survives one round is
not a standard, and the arrival of AI-assisted cryptanalysis has compressed the
time from publication to break from months to days. No production system is
affected — none of these is deployed — but the attrition rate is the real
signal for anyone planning a migration.

## 6. Migration guidance

NIST IR 8547 (final, October 2026) and OMB M-26-15 set the schedule for US
federal systems: quantum-vulnerable public-key cryptography is deprecated after
2030 and disallowed after 2035, with the most sensitive systems on PQC key
establishment by 31 December 2030 and PQC signatures by 31 December 2031.
ML-KEM-768 is the recommended default; HQC is the only further KEM planned;
hybrid constructions get specific room in FIPS 140 validation.

Outside the US government the 2035 date binds nothing directly, but it is the
date a FIPS 140 module stops accepting P-256 and RSA-3072, so anything selling
into regulated markets inherits it.

For a system that must operate in China, the NGCC winners will not be the NIST
algorithms — the submission rules forbid them — so a Chinese-scoped system will
need an additional algorithm family alongside ML-KEM and ML-DSA. Crypto-agility
(the ability to add or replace algorithms without re-engineering applications)
is the preparation for that, and no product should implement a round-one NGCC
candidate for anything beyond testing.

## 7. What I could not verify

- **Falcon (FN-DSA) FIPS 206 timeline.** The draft has not been released as of
  mid-2026; the final is expected late 2026 or early 2027, but no date is
  confirmed.
- **HQC FIPS number and date.** Selected March 2025; a FIPS is under
  development, expected final 2027, but not yet published.
- **NGCC second round and winners.** ICCS has published no dates beyond
  June 2027 for the first round, and no winner list.
- **China's migration deadline.** No binding deadline exists. The Cryptography
  Law and the 2023 Commercial Cryptography Regulations contain no mention of
  quantum; the only dated PQC action is SCA Announcement No. 55 (30 January
  2026), a research-funding call, not a mandate.
- **Exact ISO/IEC 18033-2 amendment contents beyond FrodoKEM and Classic
  McEliece.** The PQShield data covers these two; the full amendment may list
  more.
- **Speeds for schemes not in the PQShield harness** show sizes only. The NGCC
  candidates' benchmark numbers are from the zoo's own runs on submitted code,
  which round-one cryptanalysis has shown to be buggy in many cases.

## Sources

- NIST FIPS 203 (ML-KEM) — <https://csrc.nist.gov/pubs/fips/203/final>
- NIST FIPS 204 (ML-DSA) — <https://csrc.nist.gov/pubs/fips/204/final>
- NIST FIPS 205 (SLH-DSA) — <https://csrc.nist.gov/pubs/fips/205/final>
- NIST IR 8547, *Transition to Post-Quantum Cryptography Standards*, final, October 2026 — <https://csrc.nist.gov/pubs/ir/8547/final>
- NIST, *NIST Selects HQC as Fifth Algorithm for Post-Quantum Encryption*, 11 March 2025 — <https://www.nist.gov/news-events/news/2025/03/nist-selects-hqc-fifth-algorithm-post-quantum-encryption>
- PQShield NIST Signatures Zoo (data 2026-12-02, CC BY-SA 4.0) — <https://pqshield.github.io/nist-sigs-zoo/>
- ICCS, *First-Round Candidate Public-Key Cryptographic Algorithms*, 20 September 2026 — <https://niccs.org.cn/niccs/Notice/pc/content/content_2100875480644800512.html>
- ICCS, *First-Round Candidate Cryptographic Hash Algorithms*, 20 September 2026 — <https://niccs.org.cn/niccs/Notice/pc/content/content_2100880167381061632.html>
- KpqC competition — <https://kpqc.or.kr>
- ISO/IEC 18033-2:2006/Amd 2:2026 — <https://www.iso.org/standard/86890.html>
- Wikipedia, *NIST Post-Quantum Cryptography Standardization* — <https://en.wikipedia.org/wiki/NIST_Post-Quantum_Cryptography_Standardization>
- Z. Xiong, M. Wang, *Cryptanalysis of the ICCS NGCC Round-1 Public-Key Candidates*, ePrint 2026/2232 — <https://eprint.iacr.org/2026/2232>
- M.-J. O. Saarinen, *Chinese NGCC Algorithms: The First Week of AI Cryptanalysis*, ePrint 2026/2266 — <https://eprint.iacr.org/2026/2266>