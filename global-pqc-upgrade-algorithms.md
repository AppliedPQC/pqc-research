# Post-quantum algorithms worldwide: standards, candidates and national choices

> Which post-quantum public-key algorithms are standards today, which are selected
> or still under evaluation, and which ones each country has chosen. The note covers
> NIST, ISO/IEC, South Korea's KpqC, China's NGCC and Russia's TC 26, then the
> national agencies that adopt algorithms rather than design them.
>
> Checked 6 December 2026 against:
> - NIST FIPS 203, 204 and 205, SP 800-208, IR 8547 (final, October 2026) and IR 8610.
> - The ICCS notices and submission requirements for China's NGCC (20 September 2026).
> - The two IACR ePrint reports on the NGCC first round.
> - BSI's October 2026 statement on Classic McEliece.
> - The agencies' own pages for Australia, Canada, the EU, Singapore and the UK.
>
> Sizes and speeds come from the PQShield signatures and KEM benchmarks (data of
> 2 December 2026, CC BY-SA 4.0). Some national details come from the PQC Security
> country tracker (reviewed 4 December 2026); §9 lists which ones.

## The short version

1. **Three algorithms are final standards:** ML-KEM, ML-DSA and SLH-DSA (FIPS 203,
   204 and 205, August 2024). The stateful hash-based signatures LMS and XMSS have
   been standardised since 2020 (SP 800-208). FN-DSA (Falcon) and HQC are selected,
   but NIST has published no draft standard for either.
2. **Most countries adopt NIST's algorithms rather than choose their own:** the EU
   and its member-state agencies, the UK, Japan, Canada, Australia, Singapore and
   India. They differ on parameter sets, on whether to require hybrids, and on
   dates, not on the algorithms.
3. **Two programmes add algorithms alongside NIST's:**
   - South Korea's KpqC selected NTRU+, SMAUG-T, HAETAE and AIMer in January 2025.
   - ISO/IEC 18033-2 Amendment 2 (2026) standardises FrodoKEM and Classic McEliece
     next to ML-KEM.
4. **China and Russia are building separate suites.**
   - China's NGCC refuses any algorithm already standardised elsewhere. Its first
     round holds 84 public-key and 35 hash candidates and is due to end in June 2027.
   - Russia's TC 26 has adopted no post-quantum standard.
5. **Candidates fall quickly, and AI-assisted analysis has made that faster:**
   - SIKE and Rainbow were broken in 2022.
   - HAWK was withdrawn in July 2026 after an attack found by an AI model.
   - The NGCC first round drew 191 published findings in its first week.
   - Attacks on Classic McEliece improved sharply in 2026, and BSI no longer
     recommends it for new systems.
6. **For a product,** ML-KEM and ML-DSA cover almost every market. A system that
   must also serve China, and later Russia, will need a second algorithm suite, so
   the ability to change algorithms matters more than any single choice.

## 1. Scope

The note counts any post-quantum **public-key** algorithm that, in a national or
international programme, is a published standard, has been selected for one, or is
in an open evaluation round. It leaves out quantum key distribution.

It also leaves out symmetric cryptography, which needs larger parameters rather
than replacement. Grover's algorithm gives a square-root speed-up for key search
and preimages, so AES-256 keeps about 128 bits of security against a quantum
attacker and SHA-512 about 256 bits against preimage search.

Shor's algorithm breaks every public-key scheme in wide use today, because each
rests on factoring or a discrete logarithm. That covers RSA, Diffie–Hellman, ECDH,
ECDSA and EdDSA, as well as China's SM2 and SM9. The replacements rest on six
families of hard problem:

| Family | Hard problem | Examples |
|---|---|---|
| Lattices | Module-LWE / Module-SIS, Ring-LWE, NTRU, plain LWE | ML-KEM, ML-DSA, Falcon, FrodoKEM |
| Codes | Decoding random-looking linear codes (Goppa, QC-MDPC, quasi-cyclic) | Classic McEliece, HQC, BIKE |
| Hash functions | Preimage and second-preimage resistance | SLH-DSA, LMS, XMSS |
| Multivariate | Solving systems of quadratic equations | UOV, MAYO, SNOVA |
| Isogenies | Finding isogenies between supersingular curves | SQIsign (SIKE was broken in 2022) |
| Proofs of knowledge | A zero-knowledge proof of a secret for a symmetric, code or multivariate problem | FAEST, SDitH, MQOM |

## 2. Three ways to choose

Countries take one of three approaches.

- **Adopt the NIST algorithms.** The US, the EU and its agencies, the UK, Japan,
  Canada, Australia, Singapore and India all do this. A system that implements
  ML-KEM and ML-DSA interoperates across all of them, subject to each one's
  parameter and hybrid rules (§6).
- **Run a national competition within the same families.** South Korea is the
  example. KpqC chose lattice and symmetric designs much like NIST's, but they are
  different algorithms: NTRU+ and SMAUG-T do not interoperate with ML-KEM.
- **Build a separate suite.** China and Russia do this. China's NGCC rules exclude
  any algorithm already in standardisation elsewhere. Russia's TC 26 extends the
  GOST series. Neither suite will interoperate with NIST's.

ISO/IEC does not fit any of the three. It standardises ML-KEM together with two
conservative alternatives that NIST did not select (§3.4).

## 3. Standardised and selected algorithms

### 3.1 NIST: final standards

| Algorithm | Standard | Type | Hard problem | Parameter sets (NIST category) | Published |
|---|---|---|---|---|---|
| ML-KEM (from Kyber) | FIPS 203 | KEM | Module-LWE | 512 (1), 768 (3), 1024 (5) | 13 Aug 2024 |
| ML-DSA (from Dilithium) | FIPS 204 | Signature | Module-LWE / Module-SIS | 44 (2), 65 (3), 87 (5) | 13 Aug 2024 |
| SLH-DSA (from SPHINCS+) | FIPS 205 | Signature | Hash functions | 12 sets: SHA-2 or SHAKE × 128/192/256 × small or fast | 13 Aug 2024 |

IR 8547 names ML-KEM-768 as the default parameter set. It also notes that ML-DSA-44
drops from category 2 to category 1 if it is paired with a random bit generator of
less than 192-bit strength.

### 3.2 NIST: stateful hash-based signatures

SP 800-208 (October 2020) approves LMS and XMSS and their multi-tree forms HSS and
XMSS^MT. They are also specified in RFC 8554 and RFC 8391 and in ISO/IEC 14888-4.
Their security rests only on the hash function, but each one-time key may be used
once: a signer that loses track of its state can enable forgeries. NIST intends them
for uses such as firmware signing, where the signer is closely controlled. NSA's
CNSA 2.0 allows LMS and XMSS, but not HSS or XMSS^MT, for firmware and software
signing, and does not allow SLH-DSA at all.

### 3.3 NIST: selected, standard pending

| Algorithm | Standard | Type | Hard problem | Parameter sets | Status |
|---|---|---|---|---|---|
| FN-DSA (from Falcon) | FIPS 206 | Signature | NTRU lattices (SIS) | 512 (1), 1024 (5) | Selected July 2022; no draft published |
| HQC | not yet numbered | KEM | Quasi-cyclic syndrome decoding | 128 (1), 192 (3), 256 (5) | Selected 11 March 2025 |

- **FN-DSA:** NIST had published no draft of FIPS 206 by 6 December 2026. Falcon
  signs with floating-point Gaussian sampling, which is hard to implement in
  constant time, and implementations still follow the round-3 Falcon
  specification.
- **HQC:** a backup to ML-KEM built on a different family. When NIST selected it,
  NIST said it expected a draft standard in about a year and a final one in 2027.

### 3.4 ISO/IEC 18033-2, Amendment 2

The 2026 amendment to ISO/IEC 18033-2 (asymmetric encryption) adds three KEMs:

| Algorithm | Hard problem | Note |
|---|---|---|
| ML-KEM | Module-LWE | The same algorithm as FIPS 203 |
| FrodoKEM | Plain (unstructured) LWE | The conservative lattice option; keys of 9–21 KB |
| Classic McEliece | Decoding binary Goppa codes | Public keys from 261 KB to 1 MB; ciphertexts of 96–208 bytes |

NIST considered Classic McEliece in its fourth round but did not select it, citing
the ISO work. For most of its history Classic McEliece had the longest
cryptanalytic record of any KEM, but 2026 brought a series of structural attacks
(§7), and BSI's advice changed as a result.

### 3.5 South Korea: KpqC

KpqC announced its final selection in January 2025:

| Algorithm | Type | Hard problem |
|---|---|---|
| HAETAE | Signature | Module-LWE / Module-SIS |
| AIMer | Signature | A symmetric one-way function (AIM) |
| NTRU+ | KEM | NTRU |
| SMAUG-T | KEM | Module-LWE / Module-LWR |

## 4. Candidates under evaluation

### 4.1 NIST: additional signatures, round 3

NIST opened a second signature process in 2022 to find schemes that do not rely on
structured lattices. It advanced nine candidates to round 3 in May 2026
([IR 8610](https://csrc.nist.gov/pubs/ir/8610/final)); eight remain.

| Algorithm | Family | Hard problem |
|---|---|---|
| FAEST | Proof of knowledge | AES as a one-way function (VOLE-in-the-head) |
| SDitH | Proof of knowledge | Syndrome decoding |
| MQOM | Proof of knowledge | Multivariate quadratic equations |
| MAYO | Multivariate | Oil and vinegar |
| QR-UOV | Multivariate | Oil and vinegar |
| SNOVA | Multivariate | Oil and vinegar over a non-commutative ring |
| UOV | Multivariate | Oil and vinegar |
| SQIsign | Isogenies | Endomorphism rings of supersingular curves |
| ~~HAWK~~ | Lattices | Lattice isomorphism; withdrawn 29 July 2026 |

- **HAWK** was withdrawn after Anthropic reported a key-recovery attack found by
  its model Claude Mythos Preview. The attack halves the effective key size, so
  HAWK would need keys twice as large, which removes much of its appeal.
- **Multivariate schemes:** IR 8610 says NIST is unlikely to standardise any of
  them without a further round.
- **Next step:** NIST plans a conference in the first half of 2027.

### 4.2 China: NGCC

The Next-generation Commercial Cryptographic Algorithms program is run by the
Institute of Commercial Cryptography Standards (ICCS), which works under the State
Cryptography Administration. It is open to submitters worldwide.

| Date | Step |
|---|---|
| 5 Feb 2025 | Program launched; draft requirements put out for comment |
| 9 Oct 2025 | Calls for public-key and hash algorithms open |
| 30 Jun 2026 | Submissions close |
| 20 Sep 2026 | First-round candidates published: 84 public-key, 35 hash |
| Jun 2027 | First-round evaluation expected to end |

A call for block ciphers is planned but has not been issued. ICCS has published no
schedule beyond the first round and no number of winners.

The submission rules differ from NIST's in two ways:

- **Exclusion.** The program does not accept algorithms that are being, or have
  been, standardised by international organisations or by any country or region,
  nor variants of them without core changes. This rules out the KpqC and ISO
  algorithms as well as NIST's.
- **Security levels.** Each algorithm must support at least three classical levels
  (128, 256 and 512 bits), with quantum security of at least 80, 128 and 256 bits.
  A 384-bit level (192 quantum) is optional.

**Public-key candidates (84).** Lattice designs form the largest group. The rest
come from codes, isogenies, multivariate equations, proofs of knowledge and
symmetric primitives.

- *Signatures (34):* Aigis-Sig+, BIT, CEDRUS+C, CEDRUSα, Chinith, COMPASS-SIG, CS,
  DARTS, DOVE, Facto-DSA, FlexTree, Galas, GreatWall, Lynxer, MORNING-ATLAS,
  Octarine, OPS, Origami, Phoenix, Qing Luan, ReSolveD-α, Rhyme, Shuttle, Sigurd,
  SQIsign2D2, SQIsign2D-push1/2, SQIsignTriangle, SYDO, Tins, TRINE, TSUOV, UVW,
  VDOO, YuanYang.DSA.
- *KEMs (41):* Aigis-Enc+, Amoeba, BAG-Loong, BAG-Piglet, BIKE-MLThre, BRA, BRQC,
  BW-KEM, CheetahKEM, C-Multi-UR-AG, COMPASS-KEM, CTL, DKEM, DTRU, FLIT, HARE,
  Hybrid Equivalent Punctured and Quasi-Cyclic, LoongKEM, Lore, MAMBA-Frost,
  MAMBA-Viper, Mithril, Mito, MORNING-Scabbard, NEV, NSS-HQC, NTRE, OAEP-NTRU,
  Polar-KEM, PolarLAC, QIMEN-PIKE, Quasi-Cyclic Twisted McEliece, QUBE, Rudraksh2,
  Scloud+, TRIKE, TriQ-KEM, UVW, Weaver, YuanYang.KEM, ZEN.
- *Key exchange (9):* ADKEX, AFS-KEX, CreTAKE, DKEX, Loom, MAMBA-NIKE, NEV-AKE,
  NIIKE, TriQ-KEX.

**Hash candidates (35):** AFS-TrEDM, AXIS, C Hash, CHAMP, CHIME, Cuishen, Dragon,
Duet, Eijen, FEILIAN, Garnet, Iphe, JuziHash, Laurus, Litchi, LLH, MasterCube,
Megascon, MoFang, Mozi, Neulaser, Pavelor, QILIN, QuantaSylva, TaiChi, Thunder,
uHash, Vedak, WChain, Wish, XRH-1, XRH-2, ZC-DM, ZC-DMC, ZC-EDMC.

**Early cryptanalysis.** The first weeks of public review were unusually active,
with much of the work AI-assisted:

- **ePrint 2026/2266** (Saarinen) counts 191 published findings against 89
  candidates in the first seven days, 78 of them rated critical. They include
  universal forgeries, signing-key recovery and trivial hash collisions. The
  author's own AI-assisted workflow found 110 of them.
- **ePrint 2026/2232** (Xiong and Wang) reports eight design-level flaws among the
  public-key candidates.
- **[ngcc.dev](https://ngcc.dev/)** tracks the findings, and its report of
  30 November 2026 covers the first two months.

These are researchers' claims, not ICCS conclusions. Heavy attrition in a first
round is normal: NIST's own first round went from 69 submissions to 26.

### 4.3 Russia: TC 26

Technical Committee 26 of Rosstandart maintains the GOST cryptographic standards;
the FSB is the lead regulator. Its Working Group 2.5, on post-quantum mechanisms,
has operated since 2019. No post-quantum GOST standard has been adopted, and no
target date has been published. If one is adopted, it would presumably apply as
other GOST standards do: mandatory in Russian government systems and in regulated
sectors such as banking.

## 5. Sizes and speeds

Sizes are in bytes. Speeds are medians on an Intel Xeon 6975P-C from the PQShield
benchmarks (data of 2 December 2026). Levels are NIST categories, or each
programme's own equivalent.

### 5.1 KEMs

| Scheme | Programme | Level | Public key | Ciphertext | Keygen | Encaps | Decaps | Hard problem |
|---|---|---|---:|---:|---:|---:|---:|---|
| ML-KEM-512 | FIPS 203 | 1 | 800 | 768 | 6.2 µs | 6.9 µs | 8.2 µs | Module-LWE |
| ML-KEM-768 | FIPS 203 | 3 | 1,184 | 1,088 | 9.3 µs | 10.0 µs | 12.0 µs | Module-LWE |
| ML-KEM-1024 | FIPS 203 | 5 | 1,568 | 1,568 | 12.9 µs | 13.9 µs | 16.6 µs | Module-LWE |
| HQC-128 | NIST selected | 1 | 2,241 | 4,433 | 19.0 µs | 35.7 µs | 87.5 µs | QC syndrome decoding |
| HQC-192 | NIST selected | 3 | 4,514 | 8,978 | 42.8 µs | 81.6 µs | 191.0 µs | QC syndrome decoding |
| HQC-256 | NIST selected | 5 | 7,237 | 14,421 | 83.9 µs | 162.6 µs | 377.6 µs | QC syndrome decoding |
| Classic McEliece 348864 | ISO | 1 | 261,120 | 96 | 10.6 ms | 8.8 µs | 27.1 µs | Goppa decoding |
| Classic McEliece 460896 | ISO | 3 | 524,160 | 156 | 31.9 ms | 15.7 µs | 59.4 µs | Goppa decoding |
| Classic McEliece 6688128 | ISO | 5 | 1,044,992 | 208 | 76.4 ms | 35.6 µs | 79.9 µs | Goppa decoding |
| FrodoKEM-640-AES | ISO | 1 | 9,616 | 9,752 | 252.2 µs | 279.1 µs | 269.1 µs | LWE |
| FrodoKEM-1344-AES | ISO | 5 | 21,520 | 21,696 | 854.1 µs | 887.1 µs | 856.6 µs | LWE |
| NTRU+768 | KpqC | 1 | 1,152 | 1,152 | 7.4 µs | 9.2 µs | 6.3 µs | NTRU |
| NTRU+1152 | KpqC | 5 | 1,728 | 1,728 | 11.8 µs | 13.2 µs | 9.2 µs | NTRU |
| SMAUG-T128 | KpqC | 1 | 672 | 672 | 8.3 µs | 6.9 µs | 9.5 µs | Module-LWE/LWR |
| SMAUG-T256 | KpqC | 5 | 1,440 | 1,376 | 14.5 µs | 14.1 µs | 19.1 µs | Module-LWE/LWR |

The structured-lattice KEMs (ML-KEM, NTRU+, SMAUG-T) all fit in about 1–2 KB and
run in microseconds. HQC is roughly three to nine times larger. FrodoKEM pays for
an unstructured lattice with about 13 times the size and 40 to 65 times the time
of ML-KEM. Classic McEliece has
the smallest ciphertexts, but its public keys of a quarter to one megabyte limit it
to settings where a key is exchanged rarely.

### 5.2 Signatures

| Scheme | Programme | Level | Public key | Signature | Sign | Verify | Hard problem |
|---|---|---|---:|---:|---:|---:|---|
| ML-DSA-44 | FIPS 204 | 2 | 1,312 | 2,420 | 50.2 µs | 20.9 µs | Module-LWE/SIS |
| ML-DSA-65 | FIPS 204 | 3 | 1,952 | 3,309 | 73.3 µs | 33.5 µs | Module-LWE/SIS |
| ML-DSA-87 | FIPS 204 | 5 | 2,592 | 4,627 | 93.1 µs | 52.0 µs | Module-LWE/SIS |
| SLH-DSA-SHAKE-128s | FIPS 205 | 1 | 32 | 7,856 | 576 ms | 576 µs | Hash |
| SLH-DSA-SHAKE-128f | FIPS 205 | 1 | 32 | 17,088 | 26.6 ms | 1.58 ms | Hash |
| SLH-DSA-SHAKE-256f | FIPS 205 | 5 | 64 | 49,856 | 94.6 ms | 2.49 ms | Hash |
| Falcon-512 | NIST selected | 1 | 897 | 666 | 491 µs | 13.5 µs | NTRU lattices |
| Falcon-1024 | NIST selected | 5 | 1,793 | 1,280 | 1.03 ms | 23.4 µs | NTRU lattices |
| HAETAE-2 | KpqC | 2 | 992 | 1,474 | 1.45 ms | 41.1 µs | Module-LWE/SIS |
| HAETAE-5 | KpqC | 5 | 2,080 | 2,948 | 2.21 ms | 82.9 µs | Module-LWE/SIS |
| AIMer-128f | KpqC | 1 | 32 | 6,944 | 1.18 ms | 1.07 ms | Symmetric |
| SQIsign-I | NIST round 3 | 1 | 83 | 200 | 24.7 ms | 3.15 ms | Isogenies |
| SQIsign-V | NIST round 3 | 5 | 169 | 406 | 208 ms | 20.1 ms | Isogenies |
| MAYO-two | NIST round 3 | 1 | 2,928 | 239 | 22.0 µs | 10.5 µs | Multivariate |
| SNOVA-I-S | NIST round 3 | 1 | 1,016 | 272 | 143 µs | 47.6 µs | Multivariate |
| UOV-Is-pkc | NIST round 3 | 1 | 66,576 | 96 | 17.5 µs | 48.3 µs | Multivariate |
| FAEST-128f | NIST round 3 | 1 | 32 | 5,170 | 400 µs | 290 µs | AES |
| SDitH-L1-gf2-fast | NIST round 3 | 1 | 70 | 4,914 | 455 µs | 400 µs | Syndrome decoding |
| MQOM-L1-gf16-fast-ct | NIST round 3 | 1 | 64 | 3,316 | 237 µs | 227 µs | Multivariate |

The trade-offs fall into three groups:

- **Hash-based and symmetric schemes** (SLH-DSA, AIMer, FAEST, SDitH, MQOM) have
  public keys of 32–70 bytes. Their signatures run from 3 KB to 50 KB.
- **Multivariate schemes** reverse this. Signatures are 96–272 bytes, but public
  keys run from 1 KB (SNOVA) to 67 KB (UOV level 1, compressed), and up to 447 KB
  for UOV at level 5.
- **Lattice schemes** sit in between. Falcon is the most compact of the
  standards-track options, and SQIsign is the smallest overall, at the cost of
  slow signing.

## 6. National positions

| Country or body | Algorithms | Hybrids | Key dates | Binding? |
|---|---|---|---|---|
| US federal (NIST, OMB) | FIPS 203/204/205; ML-KEM-768 default | Allowed; room in FIPS 140 validation | Classical public-key cryptography deprecated after 2030, disallowed after 2035; high-value systems on PQC key establishment by end-2030 and signatures by end-2031 | Yes, for federal systems |
| US national security (NSA CNSA 2.0) | ML-KEM-1024, ML-DSA-87; LMS, XMSS for firmware | Not required | New acquisitions from 1 Jan 2027; mandatory by end-2031 | Yes, for national security systems |
| France (ANSSI) | ML-KEM, FrodoKEM, ML-DSA; SLH-DSA alone | Required for lattice schemes, not for hash-based ones | Aims to require PQC for product qualification from 2027 | Only in the regulated scope |
| Germany (BSI) | ML-KEM, ML-DSA; not Classic McEliece for new systems | Where possible | Classical encryption alone ends after 2031 (2030 for the most sensitive uses); classical-only signatures planned to end by 2035 | Guidance |
| United Kingdom (NCSC) | ML-KEM-768, ML-DSA-65 for most uses | Optional and interim | Discovery by 2028, priority migration by 2031, complete by 2035 | Guidance |
| European Union | NIST algorithms, through member states | Left to member states | Roadmaps and first steps by end-2026; high-risk by 2030; medium-risk by 2035 | Coordinated roadmap |
| Japan (CRYPTREC) | ML-KEM-768, ML-KEM-1024; signatures pending | Not specified | Government migration by 2035 as a general rule | Government procurement |
| Canada (TBS, Cyber Centre) | ML-KEM, ML-DSA, SLH-DSA, LMS, XMSS | Not specified | High-priority systems by end-2031, the rest by end-2035 | Yes, for federal systems |
| Australia (ASD) | ML-KEM-1024 and ML-DSA-87 after 2030 | Neither recommended nor prohibited | Plan by end-2026, transition begun by end-2028, complete by end-2030 | Guidance |
| Singapore (CSA, MAS) | ML-KEM, ML-DSA, SLH-DSA; LMS, XMSS for firmware | Not specified | Critical infrastructure by 2031; others planned by end-2027 and migrated by 2035 | Guidance |
| India (CERT-In, DST, regulators) | FIPS 203/204/205 | Not specified | Critical infrastructure 2029, other enterprises 2033 (DST roadmap) | Through financial regulators |
| South Korea (KpqC) | NTRU+, SMAUG-T, HAETAE, AIMer | Not specified | None published | See §9 |
| China (ICCS) | NGCC candidates only | — | First round ends June 2027; no migration deadline | — |
| Russia (TC 26) | None adopted | — | None published | — |

Notes on the entries that need more than a table cell:

- **France.** ANSSI's guide PG-083 (version 3.00, March 2026) accepts ML-KEM,
  FrodoKEM and ML-DSA only in hybrid, and SLH-DSA on its own. ANSSI's FAQ says its
  PQC recommendations are not a regulatory obligation outside the regulated scope.
  The state's digital security roadmap for 2026–2027 sets milestones for
  ministries: inventory long-lived sensitive data by end-2026, deploy PQC on all
  *Diffusion Restreinte* systems before end-2030, and from 2030 buy only encryption
  products that include it.
- **Germany.** BSI, the interior ministry and the digital ministry published a
  national implementation of the EU roadmap in September 2026. It calls for a
  cryptographic inventory by end-2026, high-risk systems quantum-safe by 2030 and
  near-complete migration by 2035. In October 2026 BSI advised against using
  Classic McEliece in new developments (§7).
- **United Kingdom.** NCSC's guidance is not law. In November 2026 the FCA, the
  PRA and the Bank of England told financial firms not to wait for NCSC's
  milestones.
- **European Union.** The coordinated roadmap sets dates rather than algorithms.
  Low-risk use cases are to migrate "as much as feasible" by 2035.
- **Japan.** On 30 March 2026 CRYPTREC added a post-quantum table to its e-Government
  Recommended Ciphers List with ML-KEM-768 and ML-KEM-1024. Signatures are due once
  their evaluations finish, expected in fiscal 2026.
- **India.** CERT-In's technical guidelines on cryptographic bills of materials are
  not binding. The binding requirements come from financial regulators: IRDAI,
  SEBI and IFSCA require cryptographic inventories and, for IFSCA, a PQC roadmap
  naming FIPS 203, 204 and 205.
- **Singapore.** The Monetary Authority of Singapore consulted in November 2026 on
  a plan by end-2027, critical systems by 2030 and the rest by 2034 for financial
  institutions.
- **China.** No law or regulation sets a post-quantum deadline. The State
  Cryptography Administration's Announcement No. 55 (30 January 2026) funds research
  on migration agility for critical infrastructure. Its discovery tools must flag
  SM2 and SM9 alongside RSA and ECC as quantum-vulnerable, but it sets no
  timetable.

## 7. Breaks and withdrawals

| Scheme | Family | What happened |
|---|---|---|
| SIKE | Isogenies | Broken in 2022 on a classical computer (Castryck–Decru); not selected in NIST's fourth round |
| Rainbow | Multivariate | Broken in 2022 on a classical computer (Beullens); a NIST finalist, not selected |
| HAWK | Lattices | July 2026 key-recovery attack found by Claude Mythos Preview halved the effective key size; withdrawn from NIST round 3 |
| Classic McEliece | Codes | A run of 2026 distinguishers and key-recovery algorithms; BSI no longer recommends it for new systems |
| NGCC round 1 | Mixed | 191 published findings against 89 candidates in the first week |

**Classic McEliece** is the case with practical weight, because it is standardised
by ISO and used in some deployed key-exchange tools.

- **What BSI found.** BSI's statement of October 2026 lists the 2026 results. One
  distinguisher claims 2^120–2^124 operations for the parameter sets BSI
  recommends. One key-recovery paper claims 2^99–2^102. Most of this work has not
  completed peer review, and BSI says none of it yet gives a practical attack.
- **What BSI concluded.** It also noted "a significant improvement in structural
  attacks" over a few months, and since October 2026 it advises against Classic
  McEliece in new developments.

AI-assisted cryptanalysis has shortened the time from publication to first serious
finding, as HAWK and the NGCC first round both show. The lesson for anyone planning
a migration is the usual one: a candidate that survives a round is not yet a
standard.

## 8. What it means in practice

- **The default.** ML-KEM-768 and ML-DSA-65, preferably in a hybrid with a
  classical scheme, satisfy NIST, the UK, the EU agencies, Japan, Canada, Singapore
  and India.
- **Jurisdictions that need more:**
  - US national security systems and Australia after 2030 need ML-KEM-1024 and
    ML-DSA-87.
  - France and Germany expect hybrids, except for hash-based signatures.
- **The dates cluster between 2030 and 2035.** The US deprecates classical
  public-key cryptography after 2030 and disallows it after 2035. That date reaches
  beyond the federal government through FIPS 140 validation, which any product sold
  into regulated markets inherits.
- **China, and later Russia, will need a second suite.** NGCC's rules exclude the
  NIST algorithms, and Russia's GOST track is separate by design. Until NGCC
  finishes, no product should use a first-round candidate except for testing.
- **Algorithm agility is the common preparation.** A system that can add or
  replace an algorithm without re-engineering its applications can meet every
  timeline above. It can also absorb a change like BSI's reversal on Classic
  McEliece.

## 9. What could not be verified

- **FIPS 206 and the HQC standard:** no draft of either had been published by
  6 December 2026, and NIST has given no new dates.
- **NGCC after round 1:** ICCS has announced no schedule and no number of winners.
- **ISO/IEC 18033-2 Amendment 2:** the publication month and the full list of
  contents. The ISO catalogue blocks automated access. The three KEMs above come
  from the amendment's published sample pages and the FrodoKEM team's IETF 122
  report.
- **National details taken from the PQC Security tracker and not checked against
  the issuers' own documents:**
  - France: the 2026–2027 state roadmap.
  - Germany: the September 2026 national implementation.
  - UK: the November 2026 statement by the financial regulators.
  - Japan: the government's 2035 target.
  - India: all entries.
  - South Korea: the status of KpqC as national standards.
  - Singapore: the MAS consultation.
  - Russia: the TC 26 working group.

## Sources

**NIST and US**
- FIPS 203 — <https://csrc.nist.gov/pubs/fips/203/final>
- FIPS 204 — <https://csrc.nist.gov/pubs/fips/204/final>
- FIPS 205 — <https://csrc.nist.gov/pubs/fips/205/final>
- SP 800-208, *Recommendation for Stateful Hash-Based Signature Schemes* — <https://csrc.nist.gov/pubs/sp/800/208/final>
- IR 8547, *Transition to Post-Quantum Cryptography Standards*, final, October 2026 — <https://csrc.nist.gov/pubs/ir/8547/final>
- IR 8610, status report on the third round of additional signatures, May 2026 — <https://csrc.nist.gov/pubs/ir/8610/final>
- NIST, *NIST Selects HQC as Fifth Algorithm for Post-Quantum Encryption*, 11 March 2025 — <https://www.nist.gov/news-events/news/2025/03/nist-selects-hqc-fifth-algorithm-post-quantum-encryption>
- NIST, *Nine candidates advance to the third round*, with the HAWK withdrawal note — <https://www.nist.gov/news-events/news/2026/05/nine-candidates-advance-third-round-additional-digital-signatures-pqc>
- Anthropic, *Discovering cryptographic weaknesses* (HAWK), 28 July 2026 — <https://www.anthropic.com/research/discovering-cryptographic-weaknesses>
- NSA, *CNSA 2.0 FAQ*, version 2.2, October 2026 (nsa.gov refuses automated clients)

**ISO/IEC and South Korea**
- ISO/IEC 18033-2:2006/Amd 2:2026 — <https://www.iso.org/standard/86890.html>
- FrodoKEM, report to the IETF 122 CFRG session — <https://datatracker.ietf.org/meeting/122/materials/slides-122-cfrg-frodokem-01>
- KpqC competition — <https://kpqc.or.kr>

**China and Russia**
- ICCS, first-round public-key candidates, 20 September 2026 — <https://niccs.org.cn/niccs/Notice/pc/content/content_2100875480644800512.html>
- ICCS, first-round hash candidates, 20 September 2026 — <https://niccs.org.cn/niccs/Notice/pc/content/content_2100880167381061632.html>
- ICCS, call for public-key proposals and submission requirements, 9 October 2025 — <https://www.niccs.org.cn/symmbzyjy/tzgg/pc/content/1976155884915003392/content_1976155884915003392.html>
- ICCS, NGCC overview at IETF 125 — <https://datatracker.ietf.org/meeting/125/materials/slides-125-saag-introduction-to-the-next-generation-commercial-cryptographic-algorithms-program-01>
- State Cryptography Administration, Announcement No. 55, 30 January 2026 — <http://nca.gov.cn/sca/xwdt/2026-01/30/content_1061322.shtml>
- TC 26, organisational structure and Working Group 2.5 — <https://tc26.ru/about/structure/>

**Cryptanalysis**
- Z. Xiong and M. Wang, *Cryptanalysis of the ICCS NGCC Round-1 Public-Key Candidates*, ePrint 2026/2232 — <https://eprint.iacr.org/2026/2232>
- M.-J. O. Saarinen, *Chinese NGCC Algorithms: The First Week of AI Cryptanalysis*, ePrint 2026/2266 — <https://eprint.iacr.org/2026/2266>
- ngcc.dev, including *NGCC Round 1: Independent Report on the First Two Months*, 30 November 2026 — <https://ngcc.dev/>
- BSI, statement on Classic McEliece, 1 October 2026 — <https://www.bsi.bund.de/DE/Service-Navi/Presse/Alle-Meldungen-News/Meldungen/2026/Classic-McEliece_261001.html>

**National agencies**
- ANSSI, *Guide des mécanismes cryptographiques* (PG-083), version 3.00, 20 March 2026 — <https://messervices.cyber.gouv.fr/documents-guides/anssi-guide-mecanismes-crypto-3.00.pdf>
- ANSSI, PQC FAQ — <https://cyber.gouv.fr/enjeux-technologiques/cryptographie-post-quantique/faq-pqc/>
- BSI, end of classical encryption (press release), 11 February 2026 — <https://www.bsi.bund.de/DE/Service-Navi/Presse/Pressemitteilungen/Presse2026/260211_Ende_klassischer_Verschluesselungsverfahren.html>
- BSI, BMI and BMDS, national implementation of the EU PQC roadmap, 11 September 2026 — <https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/Krypto/Leitlinie-Umstellung-PQC.pdf>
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
