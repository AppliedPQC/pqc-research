# Post-quantum readiness capabilities: a summary

> A structured summary of what the [awesome-pqc](https://github.com/AppliedPQC/awesome-pqc)
> repository documents about post-quantum readiness — the tools, libraries,
> standards, and deployment patterns that exist today for organisations that need
> to inventory, migrate, and verify their cryptographic posture.
>
> Checked against the repository's README.md (last full review 2026-10-06, with
> entries through 6 December 2026).

## The four readiness pillars

The awesome-pqc list organises post-quantum readiness around four activities that
must happen in order:

1. **Discovery and inventory** — find where RSA, ECC, and other quantum-vulnerable
   algorithms are used.
2. **Standards and conformance** — know which algorithms are approved and how to
   test that an implementation is correct.
3. **Libraries and reference implementations** — the code that implements the
   algorithms.
4. **Protocol integration and deployment** — how the algorithms are wired into
   TLS, SSH, blockchains, and other protocols.

The list's own framing: "Migration begins before any algorithm is chosen: the EU
roadmap wants Member States supporting cryptographic inventories by end-2026, NCSC
wants discovery done by 2028, and OMB M-26-15 wants every US federal agency's
inventory in a cryptographic bill of materials, and all three assume an organisation
can say where RSA and the elliptic curves actually are."

---

## 1. Discovery and inventory tools

These are the tools that scan codebases, configurations, and running systems to
find quantum-vulnerable cryptography. The list documents eight tools, each with a
different scope and philosophy:

### Static analysis scanners

- **`bloriner/plysec`** — scans repositories (Python, TypeScript/JavaScript, Go,
  Java, Rust, config files), flags broken primitives and quantum-vulnerable
  asymmetric use, scores how hard the inventory would be to replace, and exports a
  CycloneDX CBOM. Runs entirely on the caller's machine or in CI — no code leaves
  the environment. Can gate a build on its score. **Limit:** static analysis —
  no findings means nothing matched, not that nothing is there.

- **`johnInarti/pqc-readiness-action`** — GitHub Action that statically scans for
  RSA, ECDSA, ECDH/X25519, Ed25519/Ed448, finite-field Diffie-Hellman, and DSA,
  including committed SSH and X.509 key material and manifest dependencies. Writes
  a CycloneDX 1.6 CBOM. **Honest about the limit:** a static scan cannot see dynamic
  loading, vendored binaries, or hardware modules, so zero findings means nothing
  matched rather than nothing is there. Prints a warning whenever its own coverage
  was truncated.

- **`StanimirTenev/qrp-mcp`** — offline post-quantum readiness scanner for code,
  run from the command line or as an MCP server. Writes a CycloneDX CBOM that
  records what the scan read and what it did not read, so the inventory carries its
  own coverage alongside the findings. Runs locally, no account, no network calls.

- **`g1mn/pqproof`** — offline command-line tool and GitHub Action that runs the
  same scanners and rules over a codebase **before and after** a post-quantum
  migration. Writes a per-location CBOM for both trees, and given the address of a
  running server, checks that it negotiates X25519MLKEM768. **Checks the end of a
  migration rather than the start:** classical public-key code left in the converted
  tree fails the run unless it is the classical half of a hybrid or an allowlist
  entry records why. Ends in a hashed evidence record (RFC 8785, SHA-256) that
  `pqproof --verify` recomputes from the files.

### Network-side checks

- **`ciphermeter/tr-02102-2-regelwerk`** — BSI TR-02102-2 (version 2026-01) as
  machine-readable JSON with the location of each rule in the TR, plus a GitHub
  Action that checks a host against it: protocol versions, TLS 1.2 and 1.3 cipher
  suites, groups including X25519MLKEM768, SecP256r1MLKEM768, and SecP384r1MLKEM1024,
  TLS 1.3 signature schemes, and the certificate. **Not a BSI document and not
  endorsed by BSI**; it shows whether a host already offers the hybrid groups BSI
  permits today.

- **`moncef00327-cloud/pq-tls-action`** — GitHub Action that asks a deployed host
  which TLS 1.3 key exchange it actually negotiates, and can fail the job when
  X25519MLKEM768 is missing or the grade drops below a threshold. **The network-side
  counterpart to a repository scan:** what clients get is decided by the CDN, load
  balancer, or origin in front of the code, which a static scan never sees.

### Non-code inventories

- **`MDGrey33/crypto-readiness-kit`** — a Markdown checklist of where RSA and
  elliptic curves sit **outside the codebase** (load balancers, SSO and token
  signing, VPN appliances, backups, DKIM, firmware and code signing), an inventory
  template with an owner and a "how it changes" column for each item, and playbooks
  for reissuing certificates, rotating keys, and resetting passwords. **For the part
  no code scanner reaches:** the appliances, third-party services, and signing keys
  that have to be listed by hand, which is where the gaps in a scan-based inventory
  usually are.

### Timeline reference

- **`gfopcadmin-ops/pqc-deprecation-timeline`** — the NIST IR 8547 transition tables
  as JSON and CSV under CC0, one row per algorithm family and security strength
  (RSA, ECDSA, EdDSA, finite-field and elliptic-curve DH and MQV), each public-key
  row marked deprecated after 2030 and disallowed after 2035.

### Key insight

The list's own commentary: "That is a different activity from the sections above,
and in practice the hard part is not the scan but trusting its gaps." Every scanner
documents its own limits — static analysis cannot see dynamic loading, vendored
binaries, or hardware modules; zero findings means nothing matched, not that nothing
is there. The tools that earn their place are honest about this.

---

## 2. Standards and conformance

### NIST standards (the approved algorithms)

- **FIPS 203: ML-KEM** — module-lattice KEM, from CRYSTALS-Kyber. Final, August 2024.
- **FIPS 204: ML-DSA** — module-lattice signatures, from CRYSTALS-Dilithium. Final,
  August 2024.
- **FIPS 205: SLH-DSA** — stateless hash-based signatures, from SPHINCS+. Final,
  August 2024.
- **FIPS 206: FN-DSA** (Falcon) — *in development*; the round-3 Falcon submission is
  the authoritative specification.
- **HQC** — code-based KEM, selected March 2025 as a backup to ML-KEM with different
  hardness assumptions. NIST IR 8547 says it becomes an approved scheme once its FIPS
  is published, and that no further KEMs are planned.
- **SP 800-208** — approves LMS and XMSS for narrow use (firmware signing is NIST's
  example). Stateful: key reuse is catastrophic.
- **NIST IR 8547** — the transition schedule. Final, October 2026. Every
  quantum-vulnerable public-key algorithm is deprecated after 2030 and disallowed
  after 2035, at every key size. Recommends ML-KEM-768 as the default, and accepts
  hybrid key establishment and dual signatures in FIPS 140 validation.

### Test vectors and conformance

- **`usnistgov/ACVP-Server`** — NIST's ACVP vectors. The `gen-val/json-files/` tree
  holds `internalProjection.json` files carrying both inputs and expected outputs for
  `ML-KEM-keyGen-FIPS203`, `ML-KEM-encapDecap-FIPS203`,
  `ML-DSA-{keyGen,sigGen,sigVer}-FIPS204`, and `SLH-DSA-{keyGen,sigGen,sigVer}-FIPS205`.
  This is the ground truth for byte-exact conformance. Release v1.1.0.43 (tagged
  2026-08-12) adds `-tr1` sets that exercise both private-key formats, seed and
  expanded.
- **Falcon round-3 KATs** — the submission package ships `KAT/falcon{512,1024}-KAT.rsp`.
  FIPS 206 is unpublished; these test round-3 Falcon, which FN-DSA is expected to change.
- **`mupq/pqm4`** — PQC on Cortex-M4, with testing and benchmarking harnesses.

### IETF protocols (the wire formats)

The list documents the full IETF stack for PQC deployment:

- **RFC 9958** — *Post-Quantum Cryptography for Engineers*, PQUIP's account of what
  a cryptographically relevant quantum computer breaks.
- **RFC 10024** — the hybrid TLS 1.3 groups actually deployed today: X25519MLKEM768,
  SecP256r1MLKEM768, and SecP384r1MLKEM1024.
- **RFC 10042** — hybrid ML-KEM key exchange for SSH, including the
  `mlkem768x25519-sha256` method OpenSSH uses by default.
- **RFC 10073** — composite ML-DSA for X.509 PKI (November 2026): ML-DSA-44, -65, or
  -87 paired with RSASSA-PSS, ECDSA, Ed25519, or Ed448 under 18 registered
  identifiers, so hybrid certificates no longer need vendor-specific OIDs.
- **RFC 9980** — post-quantum cryptography in OpenPGP: ML-KEM and ML-DSA composites
  with elliptic-curve algorithms, and SLH-DSA on its own.
- **draft-ietf-lamps-pq-composite-kem** — composite ML-KEM for X.509 PKI, the
  key-establishment counterpart to RFC 10073.

### National and regional guidance

The list tracks the migration deadlines and algorithm requirements from:

- **US** — Executive Order 14412, OMB M-26-15, NSA CNSA 2.0 (ML-KEM-1024 and
  ML-DSA-87 by end of 2031).
- **EU** — Coordinated Implementation Roadmap (high-risk use cases by 2030,
  medium-risk by 2035).
- **France (ANSSI)** — hybrid protection mandatory in the regulated scope; PQC
  required for products entering qualification from 2027.
- **Germany (BSI)** — classical asymmetric encryption only in hybrid after 2031
  (2030 for the most sensitive uses); advises against Classic McEliece for new systems.
- **UK (NCSC)** — discovery by 2028, priority migrations by 2031, complete by 2035.
- **Australia (ASD)** — the earliest blanket deadline: no traditional asymmetric
  cryptography after 2030.
- **China (ICCS)** — its own post-quantum competition, in place of adopting NIST's
  algorithms; no migration deadline, but research funding for migration agility.
- **Japan (CRYPTREC)** — ML-KEM joined the Recommended Ciphers List in March 2026.
- **Singapore (CSA)** — Critical Information Infrastructure migrated by 2031.
- **Canada (CCCS)** — classical public-key algorithms used without a post-quantum
  scheme are phased out by the end of 2035.

---

## 3. Libraries and reference implementations

### Multi-algorithm libraries

- **`open-quantum-safe/liboqs`** — the broadest C library. 0.16.0 (July 2026) makes
  `mldsa-native` the implementation behind ML-DSA, enables HQC by default, removes
  SPHINCS+ now that SLH-DSA has replaced it, and adds MQOM. Bindings: Python, Rust, Go.
- **`open-quantum-safe/oqs-provider`** — OpenSSL 3 provider exposing PQC and hybrid
  algorithms to anything that speaks OpenSSL.
- **`pqcrypto-cn/PQMagic`** — C library from Shanghai Jiao Tong University and East
  China Normal University: ML-KEM, ML-DSA, and SLH-DSA, each also built with SM3 in
  place of SHA-3, and the Chinese designs Aigis-Enc, Aigis-Sig, and SPHINCS-Alpha.

### General-purpose crypto libraries with PQC

The list documents PQC support in **every major cryptographic library**:

- **OpenSSL** — native ML-KEM, ML-DSA, and SLH-DSA since 3.5; 4.0 adds the
  `curveSM2MLKEM768` hybrid group.
- **AWS-LC** — AWS's BoringSSL fork, FIPS-validated branches; v5.9.0 adds ML-KEM to
  its HPKE.
- **BoringSSL** — where Chrome's ML-KEM lives, and now its ML-DSA and SLH-DSA.
- **Bouncy Castle (Java)** — the most complete JVM PQC support; 1.87 puts
  X25519MLKEM768 first among the BCJSSE default TLS groups.
- **Botan (C++)** — broad PQC coverage, and hybrid X25519/ML-KEM-768 key exchange on
  by default in TLS since 3.7.0.
- **Conscrypt (Java/Android)** — 2.7.0 makes X25519MLKEM768 the default for TLS.
- **GnuTLS** — post-quantum through leancrypto.
- **libsodium** — 1.0.22 adds post-quantum key encapsulation: ML-KEM768 and X-Wing
  (ML-KEM768 combined with X25519), which the release calls the recommended KEM for
  most applications.
- **Node.js** — post-quantum in the core module since 24.6.0.
- **NSS (Firefox)** — 3.134 enables ML-DSA signature verification for certificate
  chain validation.
- **Python cryptography** — post-quantum in five releases; 48.0.0 extends ML-KEM and
  ML-DSA to OpenSSL 3.5.0 or later.
- **.NET** — post-quantum in the base libraries since .NET 10 (November 2025):
  `MLKem`, `MLDsa`, `SlhDsa`, and `CompositeMLDsa`.
- **wolfSSL** — 5.9.1 turns ML-KEM on by default; 5.9.4 supports post-quantum-only
  TLS 1.3 builds.

### Rust and Go

- **`aws/aws-lc-rs`** — Rust over AWS-LC with a `ring`-compatible API, including
  ML-KEM and ML-DSA. v1.18.0 declares the ML-DSA APIs stable.
- **`RustCrypto/KEMs`** — pure-Rust ML-KEM, and the X-Wing hybrid KEM.
- **`RustCrypto/signatures`** — pure-Rust ML-DSA and SLH-DSA.
- **`rustls/rustls`** — the Rust TLS library, post-quantum by default on its
  aws-lc-rs provider; 0.23.44 enables ML-DSA certificates by default.
- **Go standard library** — `crypto/mlkem` since Go 1.24; Go 1.27 (August 2026) adds
  `crypto/mldsa`, ML-DSA in `crypto/x509` and TLS 1.3.

### High-assurance implementations

- **`pq-code-package`** — the Post-Quantum Cryptography Alliance's high-assurance
  implementations, `mlkem-native` and `mldsa-native`: portable C90 ML-KEM and ML-DSA,
  written for integration into other libraries. `mlkem-native`'s AArch64 and x86_64
  assembly is proved correct and constant-time in HOL-Light. Both reached v2.0.0 on
  7 August 2026.

---

## 4. Protocol integration and deployment

### Messaging and communication

- **Signal PQXDH** — X25519 + Kyber-1024 for initial key agreement, and ML-KEM-768
  in the ratchet; the first large-scale PQC messaging deployment.
- **OpenSSH** — `mlkem768x25519-sha256` is the default key exchange from 10.0;
  composite ML-DSA-44 + Ed25519 keys, experimental in 10.4 and final from 10.6.
- **GnuPG** — post-quantum encryption in two OpenPGP formats: LibrePGP Kyber (which
  it recommends) and RFC 9980 ML-KEM.

### TLS and web

- **Apple OS 26** — offers X25519MLKEM768 by default from URLSession and the Network
  framework. Apple's ML-KEM and ML-DSA code is formally verified against FIPS 203 and
  204.
- **Windows TLS** — hybrid key exchange, and from the October 2026 update pure ML-KEM
  and ML-DSA authentication, on Windows 11 24H2 and later; AD CS issues ML-DSA
  certificates.
- **Chrome** — ML-KEM and ML-DSA in the Web Cryptography API (Chrome 155);
  Merkle Tree Certificates from post-quantum CAs, alongside ML-DSA TLS keys.
- **Cloudflare** — automatic key exchange rolling out without customer action;
  post-quantum origin traffic rose from about 25 to 45 billion connections a day.
- **Akamai** — end-to-end post-quantum cryptography on the Enhanced TLS network,
  hybrid X25519MLKEM768 on by default from client to Akamai and between tiers.

### Cloud services

- **AWS KMS** — ML-KEM-512, -768, and -1024 key pairs held in HSMs, with
  `Encapsulate` and `Decapsulate` APIs.
- **Amazon CloudFront** — a header that tells the origin each viewer's key exchange,
  so it can count its post-quantum clients.
- **Google Cloud KMS** — ML-DSA and SLH-DSA signing keys, generally available since
  July 2026.

### Blockchains and consensus

The list documents PQC deployment across **Ethereum, Bitcoin, Cosmos, and beyond**:

- **Ethereum** — hash-based signatures aggregated in a zkVM (`leanEthereum/leanVM`);
  EIP-8355 (ML-DSA verification precompile), EIP-8141 (frame transactions),
  EIP-8288 (in-mempool signature aggregation), EIP-8450 (post-quantum consensus key
  registry).
- **Bitcoin** — BIP-360 (Pay-to-Merkle-Root output type), BIP-361 (phased sunset of
  legacy ECDSA/Schnorr), and SHRINCS (the first candidate signature scheme for
  BIP-361).
- **Cosmos** — Cosmos SDK v0.55 registers ML-DSA-65 as a validator consensus key
  type, opt-in through the consensus parameter.
- **Algorand** — native Falcon-1024 account signatures (v5.0.0, August 2026).
- **NEAR** — ML-DSA-65 stabilised as a third transaction-signature scheme (v2.13.0).
- **QRL (Quantum Resistant Ledger)** — signs with XMSS instead of ECDSA on mainnet.
- **Stellar** — CAP-0087 adds host functions for ML-DSA-44, -65, and -87 verification
  in Soroban contracts.

### Key insight

The list's own framing: "Most of the above is key exchange, which defends against
harvest-now-decrypt-later. Authentication is the harder half: a post-quantum
certificate chain in every handshake costs kilobytes." The deployment story is
lopsided — key exchange is shipping everywhere, but post-quantum authentication
(Merke Tree Certificates, composite signatures) is still finding its feet.

---

## 5. Learning and verification

### The AppliedPQC book

- **[Applied Post-Quantum Cryptography](https://appliedpqc.io/)** — a book building
  PQC from first principles to deployment, with worked SageMath in most chapters.
  Complete, byte-exact SageMath implementations, each covering **every numbered
  algorithm** of its standard and verified against the NIST ACVP vectors:
  - `fips203_mlkem.sage` (21/21 algorithms)
  - `fips204_mldsa.sage` (49/49)
  - `fips205_slhdsa.sage` (25/25, all 12 parameter sets)
  - `fips206_fndsa.sage` (18/18, tracking the Falcon submission)

### Other resources

- **pqcrypto.org** — Bernstein and Lange's site, listing PQCrypto, the field's main
  conference series.
- **Open Quantum Safe** — project documentation, and a good map of what is
  implementable today.
- **Post-Quantum Cryptography: What It Is and What to Do Now** — a dated, sourced
  summary of the December 2026 NSA, ONCD/CISA, and industry statements.

---

## The readiness picture in one paragraph

Post-quantum readiness today is **asymmetric**: the algorithms are standardised
(ML-KEM, ML-DSA, SLH-DSA are final; HQC and Falcon are pending), the libraries are
mature (OpenSSL, BoringSSL, Bouncy Castle, RustCrypto, Go standard library all ship
them), and the protocol integrations are real (Signal, OpenSSH, Apple, Windows,
Chrome, Cloudflare, Akamai, AWS KMS). **Key exchange is shipping everywhere** —
hybrid X25519MLKEM768 is the default in most modern TLS stacks.

But **authentication is the harder half**. A post-quantum certificate chain in every
handshake costs kilobytes, and the PKI is still finding its footing: Merkle Tree
Certificates are the chosen path for Chrome and Let's Encrypt, but they are years
from replacing X.509. And **inventory is the prerequisite everyone skips** — the EU,
NCSC, and OMB all want cryptographic inventories by 2026–2028, but the tools that
produce them are honest about their limits: a static scan cannot see dynamic loading,
vendored binaries, or hardware modules, and zero findings means nothing matched, not
that nothing is there.

The readiness capability that matters most is **crypto-agility** — the ability to add
or replace algorithms without re-engineering applications. A system that can swap
algorithms meets every deadline at once; a system that cannot will miss them all.