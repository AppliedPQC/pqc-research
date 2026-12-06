# The global post-quantum upgrade algorithms

> A dated snapshot of the post-quantum public-key algorithms that are standards,
> selected candidates, or live candidates in the world's main programmes: NIST,
> ISO/IEC, South Korea's KpqC, China's NGCC and Russia's TC 26. For each it gives
> the hard problem behind it, the programme that carries it, and its sizes and
> speeds where they have been measured. It then sets out which algorithms and
> dates the national agencies have chosen.
>
> Checked on 6 December 2026 against:
> - NIST FIPS 203, 204 and 205, SP 800-208, IR 8547 (final, October 2026) and IR 8610.
> - The ICCS notices and submission requirements for China's NGCC (20 September 2026).
> - The two IACR ePrint reports on the NGCC first round.
> - BSI's October 2026 statement on Classic McEliece.
> - The agencies' own pages for Australia, Canada, the EU, France, Singapore and the UK.
>
> Sizes and speeds come from the PQShield benchmarks (data of 2 December 2026,
> CC BY-SA 4.0). Some national details come only from the PQC Security country
> tracker (reviewed 4 December 2026); the last section lists which.
>
> This is a snapshot, not a maintained document. Standards and attacks move
> quickly, so check the date.

## The problem in one paragraph

A quantum computer running Shor's algorithm would break every public-key scheme
in wide use: RSA, Diffie–Hellman, ECDH, ECDSA, EdDSA, and China's SM2 and SM9.
All of them rest on integer factorisation or a discrete logarithm. An *upgrade*
algorithm is a public-key scheme whose hard problem is believed to survive Shor.
Six families are in play:

- **Lattices** (Module-LWE, Ring-LWE, NTRU), the dominant family.
- **Codes** (syndrome decoding of Goppa, QC-MDPC and quasi-cyclic codes).
- **Hash functions**, as in SLH-DSA, LMS and XMSS, whose security rests on the
  hash function alone.
- **Multivariate equations** (UOV and its relatives).
- **Isogenies** (SQIsign; SIKE was broken in 2022).
- **Signatures built from zero-knowledge proofs** (MPC- or VOLE-in-the-head),
  which inherit whatever hard problem sits underneath.

Symmetric cryptography is not part of the upgrade. AES, SHA-2 and SHA-3 need
larger parameters, not replacement: Grover's algorithm gives only a square-root
speed-up, so AES-256 keeps about 128 bits of security against a quantum attacker
and SHA-512 about 256 bits against preimage search.

## Two tracks, not one

The world is not running a single post-quantum programme. Most countries adopt
the same algorithms; a few are building their own.

The **convergent track** is the majority. The United States (NIST), the
European Union and its member-state agencies (ANSSI in France, BSI in Germany),
the United Kingdom (NCSC), Japan (CRYPTREC), Canada, Australia, Singapore and
India all adopt ML-KEM, ML-DSA and SLH-DSA. HQC is NIST's selected backup KEM.
They differ on parameter sets, on whether to require hybrids, and on dates, but
not on the algorithms, so a system that implements ML-KEM interoperates across
all of them.

The **sovereign track** is deliberate. China's NGCC refuses any algorithm that
is being or has been standardised elsewhere, so its winners cannot be the NIST
algorithms. Russia's TC 26 is extending the GOST series on its own. Neither will
interoperate with the convergent track, and a system sold into either market
will need a second algorithm suite.

Two programmes sit between the tracks.

- **South Korea** ran its own competition and chose its own algorithms, NTRU+
  and SMAUG-T for key exchange. They are lattice schemes like ML-KEM but do not
  interoperate with it.
- **ISO/IEC** standardises ML-KEM together with two conservative KEMs that NIST
  did not select, FrodoKEM and Classic McEliece.

For anyone building across borders, the practical consequence is that the
ability to add or replace algorithms matters more than any single choice. A
product that must work in China and in Europe will need two suites.

## The standards that exist today

### NIST: three final, two pending

NIST published its first three post-quantum standards on 13 August 2024.

| Algorithm | FIPS | Primitive | Assumption | Parameter sets | Status |
|---|---|---|---|---|---|
| ML-KEM (Kyber) | 203 | KEM | Module-LWE | 512 (L1), 768 (L3), 1024 (L5) | Final, 13 Aug 2024 |
| ML-DSA (Dilithium) | 204 | Signature | Module-LWE / Module-SIS | 44 (L2), 65 (L3), 87 (L5) | Final, 13 Aug 2024 |
| SLH-DSA (SPHINCS+) | 205 | Signature | Hash-based | SHA-2 or SHAKE × 128/192/256 × s/f (12 sets) | Final, 13 Aug 2024 |

IR 8547 names ML-KEM-768 as the default parameter set. It also notes that
ML-DSA-44 drops from category 2 to category 1 if it is paired with a random bit
generator of less than 192-bit strength.

Two more algorithms are selected but have no published standard: FN-DSA
(Falcon) as a compact signature, and HQC as a code-based backup to the
lattice-based ML-KEM.

| Algorithm | FIPS | Primitive | Assumption | Parameter sets | Status |
|---|---|---|---|---|---|
| FN-DSA (Falcon) | 206 (planned) | Signature | NTRU-SIS | 512 (L1), 1024 (L5) | Selected July 2022; no draft published |
| HQC | not yet numbered | KEM | Quasi-cyclic syndrome decoding | 128 (L1), 192 (L3), 256 (L5) | Selected 11 Mar 2025 |

NIST had published no draft of FIPS 206 by 6 December 2026, and implementations
still follow the round-3 Falcon specification. Falcon signs with floating-point
Gaussian sampling, which is hard to implement in constant time. When NIST
selected HQC, it said it expected a draft standard in about a year and a final
one in 2027.

### NIST: stateful hash-based signatures

LMS and XMSS have been standards since before the competition finished. SP 800-208
(October 2020) approves them and their multi-tree forms, HSS and XMSS^MT; they are
also specified in RFC 8554 and RFC 8391 and in ISO/IEC 14888-4. Their security
rests only on the hash function, but each one-time key may be used once, so a
signer that loses track of its state can enable forgeries. NIST intends them for
closely controlled signers such as firmware signing. NSA's CNSA 2.0 allows LMS and
XMSS, but not HSS or XMSS^MT, for firmware and software signing, and does not
allow SLH-DSA for any use.

### NIST's second signature process

Because the first competition produced few signature schemes outside structured
lattices, NIST opened a second process in 2022. It advanced nine candidates to
round 3 in May 2026 ([IR 8610](https://csrc.nist.gov/pubs/ir/8610/final)), and
eight remain:

| Algorithm | Primitive family | Assumption |
|---|---|---|
| FAEST | Symmetric (VOLE-in-the-head) | AES as a one-way function |
| MQOM | MPC-in-the-head | Multivariate quadratic |
| SDitH | MPC-in-the-head | Syndrome decoding (code-based) |
| MAYO | Multivariate | Unbalanced Oil and Vinegar |
| QR-UOV | Multivariate | Unbalanced Oil and Vinegar |
| SNOVA | Multivariate | UOV over a non-commutative ring |
| UOV | Multivariate | Unbalanced Oil and Vinegar |
| SQIsign | Isogenies | Endomorphism ring problem |
| ~~HAWK~~ | Lattices | Lattice isomorphism; **withdrawn** 29 July 2026 |

HAWK was withdrawn after Anthropic published a key-recovery attack developed with
its model Claude Mythos Preview, which "effectively" cut HAWK's key strength in
half. Restoring the margin would need much larger parameters, which removes most
of HAWK's appeal. IR 8610 says NIST is unlikely to standardise any multivariate
candidate without a further round.

### South Korea: KpqC

South Korea ran its own national competition and selected four algorithms in
January 2025.

| Algorithm | Primitive | Assumption |
|---|---|---|
| AIMer | Signature | Symmetric (AIM one-way function) |
| HAETAE | Signature | MLWE / MSIS (lattice) |
| NTRU+ | KEM | NTRU (lattice) |
| SMAUG-T | KEM | MLWE / MLWR (lattice) |

### ISO/IEC: the 18033-2 amendment

Amendment 2 to ISO/IEC 18033-2 (asymmetric encryption), published in 2026, adds
three post-quantum KEMs:

| Algorithm | Primitive | Assumption |
|---|---|---|
| ML-KEM | KEM | Module-LWE (the same algorithm as FIPS 203) |
| FrodoKEM | KEM | LWE (unstructured) |
| Classic McEliece | KEM | Syndrome decoding (binary Goppa) |

NIST considered Classic McEliece in its fourth round but did not select it,
citing the ISO work. Its public keys are large, about 1 MB at level 5, but its
ciphertexts are tiny (96–208 bytes). For most of its history it had the longest
cryptanalytic record of any KEM. In 2026, though, a series of structural attacks
made rapid progress, and in October BSI stopped recommending it for new systems
(see [What has been broken](#what-has-been-broken-and-why-it-matters)).

### China: ICCS NGCC

China's Next-generation Commercial Cryptographic Algorithms program is run by the
Institute of Commercial Cryptography Standards (ICCS), which works under the
State Cryptography Administration. It launched on 5 February 2025. It accepts no
algorithm that is being, or has been, standardised by an international
organisation, a country or a region, so the NIST, ISO and KpqC algorithms are all
excluded. First-round candidates were published on 20 September 2026: 84
public-key and 35 hash algorithms. No NGCC algorithm is a standard, and the first
round is expected to end in June 2027. The candidates are covered in detail
below.

## What the algorithms actually cost

Sizes are in bytes. Speeds are medians on an Intel Xeon 6975P-C, from the
PQShield benchmarks (data of 2 December 2026). "pk" is the public key, "sig" the
signature, "ct" the ciphertext. Levels are NIST categories for the standards and
each programme's own scale for the others.

### Key encapsulation mechanisms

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

The structured-lattice KEMs (ML-KEM, NTRU+, SMAUG-T) all fit in one to two
kilobytes and run in microseconds. HQC is three to nine times larger. FrodoKEM,
the conservative lattice option with no algebraic structure to exploit, costs
about 13 times the size and 40 to 65 times the time of ML-KEM. Classic McEliece
has the smallest ciphertexts, but its public keys of a quarter to one megabyte
suit only settings where a key is exchanged rarely.

### Digital signatures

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
| SQIsign-I | round 3 | 1 | 83 | 200 | 24.7 ms | 3.15 ms | Isogenies |
| SQIsign-V | round 3 | 5 | 169 | 406 | 208 ms | 20.1 ms | Isogenies |
| MAYO-two | round 3 | 1 | 2,928 | 239 | 22.0 µs | 10.5 µs | MQ |
| SNOVA-I-S | round 3 | 1 | 1,016 | 272 | 143 µs | 47.6 µs | Ring UOV |
| UOV-Is-pkc | round 3 | 1 | 66,576 | 96 | 17.5 µs | 48.3 µs | UOV |
| FAEST-128f | round 3 | 1 | 32 | 5,170 | 400 µs | 290 µs | AES |
| SDitH-L1-gf2-fast | round 3 | 1 | 70 | 4,914 | 455 µs | 400 µs | Syndrome dec. |
| MQOM-L1-gf16-fast-ct | round 3 | 1 | 64 | 3,316 | 237 µs | 227 µs | MQ |

Two patterns stand out.

- **Hash-based and proof-based schemes** (SLH-DSA, AIMer, FAEST, SDitH, MQOM)
  have public keys of 32–70 bytes. The signature is where they pay: 3 to 7 KB
  for the proof-based schemes and 8 to 50 KB for SLH-DSA.
- **Multivariate schemes** (MAYO, SNOVA, UOV) invert this. Signatures are 96–272
  bytes, but public keys run from 1 KB (SNOVA) to 67 KB (UOV at level 1,
  compressed), and up to 447 KB for UOV at level 5.

Falcon and SQIsign are the compact options. Falcon has the smallest combined key
and signature of the standards-track schemes. SQIsign is smaller still, at the
cost of signing in tens to hundreds of milliseconds.

## China's first round, in detail

ICCS published 119 first-round candidates: 34 digital signatures, 41 key
encapsulation mechanisms, 9 key-exchange protocols and 35 hash functions. None is
a standard. The submission rules differ from NIST's in two ways.

- **Exclusion.** Algorithms that are being, or have been, standardised by
  international organisations, countries or regions are not accepted, nor are
  their variants without core modifications.
- **Security levels.** Each algorithm must support at least three classical
  levels, 128, 256 and 512 bits, with quantum security of at least 80, 128 and
  256 bits. A 384-bit level (192 quantum) is optional.

Lattice designs form the largest group of public-key candidates. The rest come
from codes, isogenies, multivariate equations, proofs of knowledge and symmetric
primitives. The official lists, by type:

- **Signatures (34):** Aigis-Sig+, BIT, CEDRUS+C, CEDRUSα, Chinith, COMPASS-SIG,
  CS, DARTS, DOVE, Facto-DSA, FlexTree, Galas, GreatWall, Lynxer, MORNING-ATLAS,
  Octarine, OPS, Origami, Phoenix, Qing Luan, ReSolveD-α, Rhyme, Shuttle, Sigurd,
  SQIsign2D2, SQIsign2D-push1/2, SQIsignTriangle, SYDO, Tins, TRINE, TSUOV, UVW,
  VDOO, YuanYang.DSA.
- **KEMs (41):** Aigis-Enc+, Amoeba, BAG-Loong, BAG-Piglet, BIKE-MLThre, BRA,
  BRQC, BW-KEM, CheetahKEM, C-Multi-UR-AG, COMPASS-KEM, CTL, DKEM, DTRU, FLIT,
  HARE, Hybrid Equivalent Punctured and Quasi-Cyclic, LoongKEM, Lore,
  MAMBA-Frost, MAMBA-Viper, Mithril, Mito, MORNING-Scabbard, NEV, NSS-HQC, NTRE,
  OAEP-NTRU, Polar-KEM, PolarLAC, QIMEN-PIKE, Quasi-Cyclic Twisted McEliece,
  QUBE, Rudraksh2, Scloud+, TRIKE, TriQ-KEM, UVW, Weaver, YuanYang.KEM, ZEN.
- **Key exchange (9):** ADKEX, AFS-KEX, CreTAKE, DKEX, Loom, MAMBA-NIKE,
  NEV-AKE, NIIKE, TriQ-KEX.
- **Hash functions (35):** AFS-TrEDM, AXIS, C Hash, CHAMP, CHIME, Cuishen,
  Dragon, Duet, Eijen, FEILIAN, Garnet, Iphe, JuziHash, Laurus, Litchi, LLH,
  MasterCube, Megascon, MoFang, Mozi, Neulaser, Pavelor, QILIN, QuantaSylva,
  TaiChi, Thunder, uHash, Vedak, WChain, Wish, XRH-1, XRH-2, ZC-DM, ZC-DMC,
  ZC-EDMC.

The first round drew heavy public analysis quickly, much of it AI-assisted.

- **ePrint 2026/2266** (Saarinen) counts 191 published findings against 89
  candidates in the first seven days, 78 of them rated critical, including
  universal forgeries, signing-key recovery and trivial hash collisions.
- **ePrint 2026/2232** (Xiong and Wang) reports eight design-level flaws among
  the public-key candidates.
- **[ngcc.dev](https://ngcc.dev/)** tracks the findings; its report of
  30 November 2026 covers the first two months.

These are researchers' claims, not ICCS conclusions. Heavy losses in a first
round are normal: NIST's own first round went from 69 submissions to 26.

## The rest of the world

The sections above cover the programmes that design algorithms. This one covers
the national agencies that adopt them, Russia's separate track, and the
international standards bodies.

### Europe

Europe has no single post-quantum algorithm standard. The national agencies
recommend the NIST algorithms, and the EU coordinates timelines rather than
algorithms.

**France (ANSSI).** ANSSI's cryptography guide PG-083 (version 3.00, 20 March
2026) accepts ML-KEM, FrodoKEM and ML-DSA only in hybrid with a classical
scheme; SLH-DSA may be used on its own. The guide says to aim for post-quantum
security where a mechanism will be used after 1 January 2030, or where data
recorded today could be attacked later. ANSSI's transition plan (2022, updated
December 2023) keeps hybrids through its first two phases and only in a third
phase, after about 2030, considers making them optional. ANSSI aims to require
post-quantum cryptography for product qualification from 2027. The state's
digital security roadmap for 2026–2027 sets milestones for ministries: inventory
long-lived sensitive data by end-2026, identify affected components by end-2027,
deploy post-quantum cryptography on all *Diffusion Restreinte* systems before
end-2030, and from 2030 buy only encryption products that include it. ANSSI's FAQ
is explicit that its recommendations are not a regulatory obligation outside the
regulated scope.

**Germany (BSI).** BSI's technical guideline TR-02102-1 recommends ML-KEM-768
and ML-KEM-1024, ML-DSA-65 and ML-DSA-87, and FrodoKEM, combined with a classical
scheme wherever possible. On 11 February 2026 BSI announced end dates for
classical cryptography: RSA and elliptic curves should not be used alone for
encryption after end-2031, or after end-2030 for the most sensitive uses, and
the end for classical-only signatures is planned for 2035. In September 2026
BSI and the interior and digital ministries published a national implementation
of the EU roadmap, with a cryptographic inventory by end-2026, high-risk systems
quantum-safe by 2030 and near-complete migration by 2035. In October 2026 BSI
advised against Classic McEliece for new developments.

**United Kingdom (NCSC).** The National Cyber Security Centre sets three
milestones: discovery and a plan by 2028, highest-priority migration by 2031, and
full migration by 2035. It recommends ML-KEM-768 and ML-DSA-65 for most uses, and
says all the parameter sets of ML-KEM and ML-DSA give acceptable security for
personal, enterprise and OFFICIAL-tier government information. Hybrids are
optional and treated as an interim measure. This is guidance, not law. In
November 2026 the FCA, the PRA and the Bank of England told financial firms not
to wait for the NCSC milestones.

**The EU level.** The EU's coordinated implementation roadmap asks member states
to have national roadmaps and first steps by end-2026, high-risk use cases
migrated by 2030, and medium-risk use cases by 2035, with low-risk ones following
"as much as feasible". It leaves algorithm choice to the member states.

### Japan (CRYPTREC)

CRYPTREC evaluates cryptography for Japanese government procurement and adopts
the NIST algorithms rather than designing its own. On 30 March 2026 it added a
post-quantum table to its e-Government Recommended Ciphers List with ML-KEM-768
and ML-KEM-1024, alongside AES-192, AES-256, SHA-384, SHA-512, SHA3-384 and
SHA3-512. No signatures are listed yet: ML-DSA and SLH-DSA are to be added once
their evaluations finish, expected in fiscal 2026. The government aims to
migrate its own systems to post-quantum cryptography by 2035 as a general rule,
and the Financial Services Agency advises banks to have high-priority systems
ready by the mid-2030s.

### Russia (TC 26 and the GOST track)

Russia's cryptographic standards are the GOST series, maintained by Technical
Committee 26 ("Cryptographic Information Protection") under Rosstandart, with the
FSB as lead regulator. TC 26's Working Group 2.5, on post-quantum mechanisms, has
operated since 2019. No post-quantum GOST standard has been adopted and no target
date has been published. Once one is adopted, it would presumably apply as other
GOST standards do: mandatory in Russian government systems and in regulated
sectors such as banking, where the central bank already requires GOST
algorithms.

### India

India has no single national post-quantum mandate. It has three layers instead:

- **A technical specification from CERT-In.** Its *Technical Guidelines on SBOM,
  QBOM & CBOM, AIBOM and HBOM* (version 2.0, 9 July 2025) define cryptographic
  bills of materials in detail and name CycloneDX and SPDX as formats. They are
  not binding.
- **A national roadmap from the Department of Science and Technology.** It sets
  2029 for critical information infrastructure and 2033 for other enterprises,
  for sectoral regulators to make binding.
- **Binding requirements from financial regulators.** IRDAI requires insurers to
  keep a cryptographic asset inventory, and SEBI requires the same of
  securities-market entities. IFSCA requires market infrastructure in GIFT IFSC
  to run a yearly cryptographic risk assessment and keep a PQC roadmap naming
  FIPS 203, 204 and 205.

### Canada, Australia, Singapore

**Canada.** A Treasury Board policy notice, in force since 9 October 2025,
covers every Government of Canada system that uses cryptography:
- High-priority systems are to be migrated by end-2031 and the rest by end-2035.
- Records of cryptographic systems are due by April 2028.

The Cyber Centre's guidance ITSP.40.111 (version 5) lists ML-KEM, ML-DSA and
SLH-DSA, and the stateful hash-based signatures LMS and XMSS.

**Australia.** The Australian Signals Directorate recommends ceasing traditional
asymmetric cryptography by the end of 2030. Its milestones are:
- a refined transition plan by end-2026;
- a transition begun by end-2028, starting with critical systems and data;
- the transition completed by end-2030.

The ISM's cryptography guidelines name ML-KEM-1024 and ML-DSA-87 for use after
2030. All of this is guidance, not law.

**Singapore.** The Cyber Security Agency set a 2031 target for critical
information infrastructure. It encourages other organisations to have a
migration plan by end-2027 and to complete migration by 2035. Its Quantum-Safe
Migration Handbook (July 2026) points to ML-KEM, ML-DSA and SLH-DSA, with LMS and
XMSS for firmware signing. In a November 2026 consultation, the Monetary
Authority of Singapore proposed that financial institutions have a plan by end-2027,
migrate critical systems by 2030 and complete the rest by 2034. Neither is yet a
legal obligation.

### The international standards bodies

Three bodies carry post-quantum cryptography into international standards.

- **ISO/IEC JTC 1/SC 27** published Amendment 2 to ISO/IEC 18033-2 in 2026. It
  adds ML-KEM, FrodoKEM and Classic McEliece, so ISO goes beyond NIST's KEM
  selection.
- **ETSI** specifies authenticated hybrid key establishment in TS 104 146
  (August 2026), which lists ML-DSA and SLH-DSA as the approved post-quantum
  signatures. It is also adapting its electronic-signature and trust-service
  standards.
- **The IETF** carries post-quantum cryptography into protocols:
  - RFC 9954, the framework for hybrid key exchange in TLS 1.3;
  - RFC 10024, the hybrid groups that pair ML-KEM with X25519 or a NIST curve;
  - RFC 10073, composite ML-DSA certificates;
  - draft-ietf-tls-mlkem, ML-KEM on its own in TLS.

The only national standards that will diverge from this set are China's and
Russia's.

### The global algorithm map

| Region or body | Track | Algorithms adopted or under evaluation | Key dates |
|---|---|---|---|
| United States (NIST, OMB) | Convergent | ML-KEM, ML-DSA, SLH-DSA, LMS, XMSS; FN-DSA and HQC pending; eight round-3 signature candidates | Classical public-key cryptography deprecated after 2030, disallowed after 2035 |
| United States (NSA CNSA 2.0) | Convergent | ML-KEM-1024, ML-DSA-87; LMS and XMSS for firmware; no SLH-DSA | New acquisitions from 1 Jan 2027; mandatory by end-2031 |
| European Union | Convergent | Left to member states | High-risk by 2030, medium-risk by 2035 |
| France (ANSSI) | Convergent | ML-KEM, FrodoKEM, ML-DSA in hybrid; SLH-DSA alone | PQC for qualification from 2027 (aim) |
| Germany (BSI) | Convergent | ML-KEM, ML-DSA, FrodoKEM, hybrid where possible; not Classic McEliece for new systems | Classical encryption alone ends after 2031 (2030 for the most sensitive) |
| United Kingdom (NCSC) | Convergent | ML-KEM-768, ML-DSA-65 for most uses | 2028, 2031, 2035 |
| Japan (CRYPTREC) | Convergent | ML-KEM-768/1024 listed; ML-DSA, SLH-DSA pending | Government by 2035 |
| Canada (TBS, Cyber Centre) | Convergent | ML-KEM, ML-DSA, SLH-DSA, LMS, XMSS | High-priority by 2031, the rest by 2035 |
| Australia (ASD) | Convergent | ML-KEM-1024, ML-DSA-87 after 2030 | Complete by end-2030 |
| Singapore (CSA, MAS) | Convergent | ML-KEM, ML-DSA, SLH-DSA; LMS, XMSS for firmware | Critical infrastructure by 2031; others by 2035 |
| India (CERT-In, DST, regulators) | Convergent | FIPS 203/204/205 named | Critical infrastructure 2029, other enterprises 2033 |
| South Korea (KpqC) | Own competition | NTRU+, SMAUG-T (KEMs); AIMer, HAETAE (signatures) | None published |
| ISO/IEC 18033-2 Amd 2 | International | ML-KEM, FrodoKEM, Classic McEliece | Published 2026 |
| China (ICCS NGCC) | Sovereign | 119 first-round candidates; excludes algorithms standardised elsewhere | Round 1 ends June 2027; no migration deadline |
| Russia (TC 26, GOST) | Sovereign | Working group since 2019; no standard adopted | None published |

## What has been broken, and why it matters

| Scheme | Family | Outcome |
|---|---|---|
| SIKE | Isogenies | Broken in 2022 on a classical computer (Castryck–Decru); not selected in NIST's fourth round |
| Rainbow | Multivariate | Broken in 2022 on a classical computer (Beullens); a round-3 finalist, not selected |
| HAWK | Lattices | Key strength effectively halved by an attack developed with Claude Mythos Preview; withdrawn from round 3 in July 2026 |
| Classic McEliece | Codes | Structural attacks improved sharply in 2026; BSI no longer recommends it for new systems |
| NGCC round 1 | Mixed | 191 published findings against 89 candidates in the first week |

Classic McEliece is the case with practical weight, because ISO has standardised
it and some key-exchange tools already deploy it. BSI's statement of October 2026
lists the year's results:
- a distinguisher claimed at 2^120–2^124 operations for the parameter sets BSI
  had recommended;
- a key-recovery attack claimed at 2^99–2^102 operations.

Most of this work has not completed peer review, and BSI says none of it yet
amounts to a practical attack. But it found "a significant improvement in
structural attacks" within a few months, and it now advises against Classic
McEliece in new developments.

The lesson repeats across programmes: a candidate that survives one round is not
a standard. AI-assisted cryptanalysis has also shortened the time from
publication to the first serious finding, as HAWK and the NGCC first round both
show.

## What to do about it

NIST IR 8547 (final, October 2026) and OMB M-26-15 set the schedule for US
federal systems:
- Quantum-vulnerable public-key cryptography is deprecated after 2030 and
  disallowed after 2035.
- The most sensitive systems are to move to post-quantum key establishment by
  31 December 2030 and to post-quantum signatures by 31 December 2031.

Outside the federal government the 2035 date binds nothing directly. It is,
though, the date a FIPS 140 module stops accepting RSA and elliptic curves, so
anything sold into regulated markets inherits it.

The convergent track's dates run from 2029 to 2035:
- India's critical infrastructure target is 2029.
- Australia's and the EU's high-risk deadlines are 2030, as is France's for
  restricted systems.
- Canada's and the UK's high-priority deadlines are 2031.
- Most full-migration targets are 2035.

ML-KEM-768 and ML-DSA-65, preferably in a hybrid with a classical scheme, meet
most of them. US national security systems and Australia after 2030 need
ML-KEM-1024 and ML-DSA-87, and France and Germany expect hybrids except for
hash-based signatures.

For a system that must operate in China, the NGCC winners will not be the NIST
algorithms, because the submission rules exclude them. A system scoped to China
will therefore need a second algorithm suite alongside ML-KEM and ML-DSA, and the
same will be true, later, for Russia's GOST track. No product should use a
first-round NGCC candidate for anything beyond testing.

The preparation that serves every one of these timelines is algorithm agility:
the ability to add or replace an algorithm without re-engineering the
application. It also absorbs a reversal like BSI's on Classic McEliece.

## What could not be verified

- **FIPS 206 and the HQC standard.** Neither had a published draft by
  6 December 2026, and NIST has given no new dates.
- **NGCC after round 1.** ICCS has announced no schedule and no number of
  winners.
- **China's migration deadline.** None exists. The Cryptography Law and the 2023
  Commercial Cryptography Regulations do not mention quantum computing. The only
  dated action is SCA Announcement No. 55 (30 January 2026), which funds research
  on migration agility and sets no timetable.
- **ISO/IEC 18033-2 Amendment 2.** The publication month and full contents could
  not be read, because the ISO catalogue blocks automated access. The three KEMs
  listed come from the amendment's published sample pages and the FrodoKEM
  team's IETF 122 report.
- **National details taken from the PQC Security tracker and not checked against
  the issuers' own documents:**
  - France: the 2026–2027 state roadmap.
  - Germany: the September 2026 national implementation.
  - UK: the November 2026 statement by the financial regulators.
  - Japan: the government's 2035 target and the FSA's advice.
  - India: all entries.
  - Canada: the April 2028 records deadline.
  - Singapore: the handbook's contents and the MAS consultation.
  - Russia: the TC 26 working group and the central bank's rules.

## Sources

**NIST and the United States**
- NIST FIPS 203 (ML-KEM) — <https://csrc.nist.gov/pubs/fips/203/final>
- NIST FIPS 204 (ML-DSA) — <https://csrc.nist.gov/pubs/fips/204/final>
- NIST FIPS 205 (SLH-DSA) — <https://csrc.nist.gov/pubs/fips/205/final>
- NIST SP 800-208, *Recommendation for Stateful Hash-Based Signature Schemes* — <https://csrc.nist.gov/pubs/sp/800/208/final>
- NIST IR 8547, *Transition to Post-Quantum Cryptography Standards*, final, October 2026 — <https://csrc.nist.gov/pubs/ir/8547/final>
- NIST IR 8610, status report on the second round of additional signatures, May 2026 — <https://csrc.nist.gov/pubs/ir/8610/final>
- NIST, *NIST Selects HQC as Fifth Algorithm for Post-Quantum Encryption*, 11 March 2025 — <https://www.nist.gov/news-events/news/2025/03/nist-selects-hqc-fifth-algorithm-post-quantum-encryption>
- NIST, *Nine candidates advance to the third round*, with the HAWK withdrawal note — <https://www.nist.gov/news-events/news/2026/05/nine-candidates-advance-third-round-additional-digital-signatures-pqc>
- Anthropic, *Discovering cryptographic weaknesses with Claude*, 28 July 2026 — <https://www.anthropic.com/research/discovering-cryptographic-weaknesses>
- NSA, *CNSA 2.0 FAQ*, version 2.2, October 2026 (nsa.gov refuses automated clients)

**International standards and South Korea**
- ISO/IEC 18033-2:2006/Amd 2:2026 — <https://www.iso.org/standard/86890.html>
- FrodoKEM, report to the IETF 122 CFRG session — <https://datatracker.ietf.org/meeting/122/materials/slides-122-cfrg-frodokem-01>
- ETSI TS 104 146 V1.1.1, *Authenticated Quantum Safe Hybrid Key Establishment*, August 2026 — <https://www.etsi.org/deliver/etsi_ts/104100_104199/104146/>
- RFC 9954, *Hybrid Key Exchange in TLS 1.3* — <https://www.rfc-editor.org/rfc/rfc9954>
- RFC 10024, *Post-Quantum Traditional (PQ/T) Hybrid Key Agreement Mechanisms for TLS 1.3* — <https://www.rfc-editor.org/rfc/rfc10024>
- RFC 10073, *Composite ML-DSA for Use in X.509 Public Key Infrastructure* — <https://www.rfc-editor.org/rfc/rfc10073>
- KpqC competition — <https://kpqc.or.kr>

**China and Russia**
- ICCS, *First-Round Candidate Public-Key Cryptographic Algorithms*, 20 September 2026 — <https://niccs.org.cn/niccs/Notice/pc/content/content_2100875480644800512.html>
- ICCS, *First-Round Candidate Cryptographic Hash Algorithms*, 20 September 2026 — <https://niccs.org.cn/niccs/Notice/pc/content/content_2100880167381061632.html>
- ICCS, call for public-key proposals and submission requirements, 9 October 2025 — <https://www.niccs.org.cn/symmbzyjy/tzgg/pc/content/1976155884915003392/content_1976155884915003392.html>
- ICCS, NGCC overview at IETF 125 — <https://datatracker.ietf.org/meeting/125/materials/slides-125-saag-introduction-to-the-next-generation-commercial-cryptographic-algorithms-program-01>
- State Cryptography Administration, Announcement No. 55, 30 January 2026 — <http://nca.gov.cn/sca/xwdt/2026-01/30/content_1061322.shtml>
- TC 26 (Rosstandart), organisational structure and Working Group 2.5 — <https://tc26.ru/about/structure/>

**Cryptanalysis**
- Z. Xiong and M. Wang, *Cryptanalysis of the ICCS NGCC Round-1 Public-Key Candidates*, ePrint 2026/2232 — <https://eprint.iacr.org/2026/2232>
- M.-J. O. Saarinen, *Chinese NGCC Algorithms: The First Week of AI Cryptanalysis*, ePrint 2026/2266 — <https://eprint.iacr.org/2026/2266>
- ngcc.dev, including *NGCC Round 1: Independent Report on the First Two Months*, 30 November 2026 — <https://ngcc.dev/>
- BSI, statement on Classic McEliece, 1 October 2026 — <https://www.bsi.bund.de/DE/Service-Navi/Presse/Alle-Meldungen-News/Meldungen/2026/Classic-McEliece_261001.html>

**National agencies**
- ANSSI, *Guide des mécanismes cryptographiques* (PG-083), version 3.00, 20 March 2026 — <https://messervices.cyber.gouv.fr/documents-guides/anssi-guide-mecanismes-crypto-3.00.pdf>
- ANSSI, PQC FAQ — <https://cyber.gouv.fr/enjeux-technologiques/cryptographie-post-quantique/faq-pqc/>
- BSI, end of classical encryption (press release), 11 February 2026 — <https://www.bsi.bund.de/DE/Service-Navi/Presse/Pressemitteilungen/Presse2026/260211_Ende_klassischer_Verschluesselungsverfahren.html>
- BSI, BMI and BMDS, *Nationale Umsetzung der EU-Roadmap zur Umstellung auf Post-Quanten-Kryptografie*, 11 September 2026 — <https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/Krypto/Leitlinie-Umstellung-PQC.pdf>
- NCSC, *Timelines for migration to post-quantum cryptography* — <https://www.ncsc.gov.uk/guidance/pqc-migration-timelines>
- NCSC, *Next steps in preparing for post-quantum cryptography* — <https://www.ncsc.gov.uk/paper/next-steps-in-preparing-for-post-quantum-cryptography>
- EU, *Coordinated Implementation Roadmap for the Transition to Post-Quantum Cryptography* — <https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography>
- CRYPTREC, *Ciphers List* LS-0001-2022R2, updated 30 March 2026 — <https://www.cryptrec.go.jp/list/cryptrec-ls-0001-2022r2.pdf>
- TBS Canada, *Migrating the Government of Canada to Post-Quantum Cryptography*, 9 October 2025 — <https://www.canada.ca/en/government/system/digital-government/policies-standards/spin/migrating-government-canada-post-quantum-cryptography.html>
- Canadian Centre for Cyber Security, ITSP.40.111, version 5 — <https://cyber.gc.ca/en/guidance/cryptographic-algorithms-unclassified-protected-and-protected-b-information-itsp40111>
- ASD, *Planning for post-quantum cryptography* — <https://www.cyber.gov.au/publication/planning-for-post-quantum-cryptography>
- ASD, ISM *Guidelines for Cryptography*, September 2026 — <https://www.cyber.gov.au/ism/2026-09/guidelines-for-cryptography>
- CSA Singapore, advisory on quantum-safe migration — <https://www.csa.gov.sg/alerts-and-advisories/advisories/advisory-on-quantum-safe-migration-for-organisations/>
- CERT-In, *Technical Guidelines on SBOM, QBOM & CBOM, AIBOM and HBOM*, version 2.0, 9 July 2025 — <https://www.cert-in.org.in/PDF/TechnicalGuidelines-on-SBOM,QBOM&CBOM,AIBOM_and_HBOM_ver2.0.pdf>
- PQC Security country tracker, reviewed 4 December 2026 — <https://pqc-security.org/countries>

**Benchmarks**
- PQShield signature and KEM benchmarks (data of 2 December 2026, CC BY-SA 4.0) — <https://pqshield.github.io/nist-sigs-zoo/>
