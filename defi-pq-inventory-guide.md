# Building a post-quantum inventory for DeFi

> A practical guide to inventorying the cryptographic surfaces of a DeFi protocol,
> adapted from the surface taxonomy in [Post-quantum migration for Bitcoin layer 2s](bitcoin-l2-pq-migration.md)
> and the readiness tools in [awesome-pqc](https://github.com/AppliedPQC/awesome-pqc).
>
> Checked against the awesome-pqc repository (last full review 2026-10-06, entries
> through 6 December 2026) and the L2 paper's Table 1.

## Why DeFi is different

A general code scan finds where RSA and ECC appear in source files. That is
necessary but not sufficient for DeFi, because DeFi's cryptographic exposure lives
in places a static scan cannot see:

- **On-chain contracts** — the signature scheme is baked into the bytecode and the
  EVM precompiles, not in a config file.
- **Bridge trust roots** — the multisig or covenant key that authorises peg-outs is
  often held by a committee whose keys are deleted after presigning, and the
  exposure is in the *key management*, not in any single transaction.
- **L2 sequencer keys** — the key that signs batches and state roots, often in a
  different ecosystem from the execution layer.
- **Cross-chain message passing** — a message signed by one chain's validator set
  is verified by another chain's light client, so the exposure spans two stacks.
- **Oracle signatures** — price feeds and attestation services sign with keys that
  may be external to the protocol entirely.
- **Proxy and upgradeability patterns** — the logic that verifies a signature can
  change without changing the address that holds the funds.

The inventory must therefore cover **code, contracts, keys, and cross-chain
dependencies**, not just source files.

---

## The DeFi surface taxonomy

Adapted from the L2 paper's Table 1. Each surface is keyed on the party that can
fix it, because the inventory's purpose is to assign ownership before choosing an
algorithm.

| # | Surface | Typical scheme | Broken by Shor? | Who can fix it |
|---|---------|----------------|-----------------|----------------|
| 1 | **L1 settlement outputs** | secp256k1 ECDSA, Schnorr | yes | the base layer only |
| 2 | **Bridge attestation / covenant keys** | secp256k1, Schnorr, MuSig2, BLS | yes | the protocol, within the base layer's output types |
| 3 | **Bridge proof system** | Groth16, PLONK (pairing-based) or STARK (hash-based) | if pairing-based | the protocol, with its proof-system provider |
| 4 | **Bridge data commitments** | Merkle, Winternitz, Lamport | no (hash-based) | — |
| 5 | **Consensus / sequencer keys** | ed25519, secp256k1, BLS12-381 | yes | the protocol, through its consensus stack |
| 6 | **Execution accounts** | secp256k1 ECDSA | yes | the protocol, following its execution ecosystem |
| 7 | **EVM cryptographic precompiles** | ecrecover, BN254 pairing, BLS12-381, KZG | yes | upstream, and not at all for immutable callers |
| 8 | **Oracle / attestation signatures** | secp256k1, ed25519 | yes | the oracle provider |
| 9 | **Cross-chain light clients** | depends on source chain's scheme | yes | the source chain |

*Notes.* Row numbers are used throughout. "Broken by Shor?" asks whether Shor's
algorithm, run on a cryptographically relevant quantum computer, recovers keys or
forges proofs; the hash-based schemes of row 4 face only the quadratic speed-up of
Grover's algorithm, which parameter choice absorbs.

---

## The inventory process

### Stage 0: Scope and ownership

Before scanning anything, answer:

1. **What is the protocol's scope?** One chain, multiple chains, L2 on a specific
   L1?
2. **Who owns each surface?** The protocol team, a base-layer team, an external
   oracle provider, a bridge committee?
3. **What is the upgrade path?** Proxy contracts, immutable bytecode, governance
   vote?

The L2 paper's framing: "The taxonomy makes the ownership question explicit before
the question of which scheme to adopt." A surface the protocol cannot fix (row 1,
row 7 for immutable callers) can only have its exposure *bounded*, not removed.

### Stage 1: Code and contract scan

**Tools from awesome-pqc:**

- **`bloriner/plysec`** — scans repositories (Python, TypeScript/JavaScript, Go,
  Java, Rust, config files), flags broken primitives and quantum-vulnerable
  asymmetric use, exports a CycloneDX CBOM. Runs locally, no code leaves the
  environment.
- **`johnInarti/pqc-readiness-action`** — GitHub Action that statically scans for
  RSA, ECDSA, ECDH/X25519, Ed25519/Ed448, finite-field Diffie-Hellman, and DSA,
  including committed SSH and X.509 key material. Writes a CycloneDX 1.6 CBOM.
- **`StanimirTenev/qrp-mcp`** — offline scanner, run from the command line or as an
  MCP server. The CBOM records what the scan read and what it did not read.

**DeFi-specific additions:**

- **Contract bytecode analysis** — scan deployed bytecode for precompile calls
  (`ecrecover` at 0x01, BN254 pairing at 0x08, BLS12-381 at 0x09, KZG at 0x0a).
  Tools: `cast disassemble`, `heimdall-rs`, or a custom AST walker over the
  decompiled bytecode.
- **Solidity source scan** — look for `ecrecover`, `keccak256` over public keys,
  signature verification libraries (OpenZeppelin's `ECDSA`), and any assembly that
  calls precompiles directly.
- **Dependency audit** — check `package.json`, `Cargo.toml`, `go.mod`, `requirements.txt`
  for cryptographic libraries and their versions. Does the project depend on
  `secp256k1`, `libsecp256k1`, `elliptic`, `noble-secp256k1`, `libsodium`, or
  similar?

**What the scan cannot see:**

- Dynamic loading (e.g., a contract that calls a factory at runtime).
- Vendored binaries (a `.so` or `.wasm` bundled with the frontend).
- Hardware modules (an HSM or secure element that signs off-chain).
- Off-chain key management (a sequencer's key in a KMS, a bridge committee's
  shares in a multisig wallet).

The tools are honest about this: "zero findings means nothing matched, not that
nothing is there." The inventory must record this limit.

### Stage 2: Key and custody inventory

This is the surface static analysis misses entirely. For each key:

| Field | What to record |
|-------|----------------|
| **Key type** | secp256k1, ed25519, BLS12-381, ML-DSA, etc. |
| **Usage** | signing transactions, attesting bridges, sequencing batches, oracle feeds |
| **Custody** | HSM, KMS, multisig wallet, hardware wallet, software key |
| **Rotation policy** | how often, by whom, with what approval |
| **Exposure** | public key on-chain? revealed in a transaction? held offline? |
| **Owner** | which party can rotate or replace this key |

**DeFi-specific surfaces:**

- **Sequencer key** — signs batches and state roots. Often in a KMS or HSM. If the
  sequencer is centralized, the key is a single point of failure; if decentralized,
  it is a committee key with a rotation mechanism.
- **Bridge covenant key** — the multisig or covenant key that presigns the
  transaction graph. The L2 paper's §5: "An N-of-N MuSig2 key of the signer set
  presigns the transaction graph that may spend a deposit, and each signer deletes
  its share, so that a single honest deletion confines the deposit to the presigned
  graph." The exposure is in the *key management*: if the discrete log of the
  aggregate key is recoverable, the presigned graph no longer confines the deposit.
- **Oracle signing key** — the key that signs price feeds or attestation
  signatures. Often external to the protocol; the protocol consumes the signature
  but does not control the key.
- **Admin / governance keys** — the keys that can upgrade proxy contracts or change
  protocol parameters. Often a multisig with a time lock.

**Tool:** `MDGrey33/crypto-readiness-kit` — a Markdown checklist of where RSA and
elliptic curves sit *outside the codebase* (load balancers, SSO and token signing,
VPN appliances, backups, DKIM, firmware and code signing), an inventory template
with an owner and a "how it changes" column for each item, and playbooks for
reissuing certificates, rotating keys, and resetting passwords. "For the part no
code scanner reaches."

### Stage 3: Cross-chain and bridge dependency map

DeFi protocols rarely operate in isolation. Map the dependencies:

| Dependency | Source chain | Target chain | Signature scheme | Who verifies |
|------------|--------------|--------------|------------------|--------------|
| Bridge peg-in | Bitcoin / Ethereum | L2 | secp256k1 / MuSig2 | L2 bridge contract |
| Bridge peg-out | L2 | Bitcoin / Ethereum | L2 sequencer key | L1 light client or fraud proof |
| Cross-chain message | Chain A | Chain B | Chain A validator key | Chain B light client |
| Oracle feed | External | Any | Oracle provider key | Protocol contract |

For each edge, record:

- **What is signed?** A transaction, a state root, a message, an attestation.
- **What verifies it?** A contract, a light client, a fraud proof, a human.
- **Can the verifier be upgraded?** If the verifier is immutable (row 7 of the
  taxonomy), the exposure cannot be removed, only bounded.

**The L2 paper's warning:** "A bridge built from post-quantum primitives remains
exposed when what it carries is an elliptic-curve assertion." The inventory must
trace the assertion, not just the primitive.

### Stage 4: Proof system audit

If the protocol uses zero-knowledge proofs (ZK rollups, validity bridges, private
transactions), audit the proof system:

| Component | Scheme | Quantum-safe? | Notes |
|-----------|--------|---------------|-------|
| **Proof system** | Groth16, PLONK, STARK, Marlin | Groth16/PLONK: pairing-based, not PQ-safe. STARK: hash-based, PQ-safe. | |
| **Trusted setup** | Powers-of-tau, MPC | Depends on the hash used in the ceremony | |
| **Verifier circuit** | Arithmetic over BN254, BLS12-381, or a hash-based field | BN254/BLS12-381: pairing-based, not PQ-safe. Hash-based field: PQ-safe. | |
| **Aggregation** | Recursive SNARK, hash-based zkVM | Recursive SNARK: depends on the inner scheme. Hash-based zkVM: PQ-safe. | |

**Tools from awesome-pqc:**

- **`leanEthereum/leanVM`** — "minimal hash-based zkVM, for post-quantum Ethereum",
  built for recursive aggregation of post-quantum signatures. v0.10 rewrote it over
  binary fields; it now hashes with Keccak-256, and its README states 125-bit ROM
  (62-bit QROM) soundness.
- **`ProjectZKM/OPSuccinct`** — a post-quantum take on the zk OP-stack validity
  bridge: a Solidity verifier that checks Ziren's compact shrink proofs (WHIR over
  KoalaBear, Keccak256 transcript) directly on an EVM chain, where OP Succinct-style
  bridges normally wrap the proof in pairing-based BN254 Groth16 or PLONK.

**The L2 paper's §6:** "Wrapping a classical proof in a post-quantum one leaves the
classical assertion in place: a STARK proving that a Groth16 proof verified, or a
zkVM proving that an ECDSA signature verified, is forged as soon as the inner
pairing or signature is. A migration step helps only if it changes what is asserted."

The inventory must record **what is asserted**, not just what proves it.

### Stage 5: Timeline and deadline alignment

Map the inventory against the regulatory timelines from awesome-pqc:

| Jurisdiction | Deadline | Scope |
|--------------|----------|-------|
| **US federal** | 2030 (key establishment), 2031 (signatures), 2035 (full migration) | High-value assets, high-impact systems |
| **EU** | 2030 (high-risk), 2035 (medium-risk), 2035 (low-risk as far as feasible) | Member States, critical infrastructure |
| **UK** | 2028 (discovery), 2031 (priority migration), 2035 (complete) | All organisations |
| **France** | 2027 (products entering qualification), 2030 (restricted systems) | ANSSI-regulated scope |
| **Germany** | 2026 (inventory), 2030 (high-risk), 2035 (near-complete) | NIS2-regulated entities (~29,500) |
| **Australia** | 2030 (no traditional asymmetric cryptography) | All organisations |
| **China** | No deadline; research funding for migration agility | ICCS-regulated scope |

For each surface in the inventory, record:

- **Which deadline applies?** Is the protocol in scope for US federal, EU, UK, or
  another jurisdiction?
- **Can the surface be migrated before the deadline?** Or is it gated by a base
  layer or upstream dependency?
- **What is the fallback if the deadline cannot be met?** Crypto-agility, hybrid
  schemes, bounded exposure?

---

## The inventory output

The inventory should be a **CycloneDX 1.6 CBOM** (or a custom extension of it),
with additional fields for DeFi-specific surfaces:

```json
{
  "bom-format": "CycloneDX",
  "bom-version": "1.6",
  "metadata": {
    "timestamp": "2026-12-07T00:00:00Z",
    "tools": [{ "vendor": "plysec", "name": "plysec", "version": "1.0.0" }],
    "component": {
      "name": "my-defi-protocol",
      "version": "1.0.0",
      "type": "application"
    }
  },
  "components": [
    {
      "type": "cryptographic-asset",
      "name": "sequencer-key",
      "cryptoProperties": {
        "algorithm": "secp256k1",
        "protocol": "transaction-signing",
        "assetType": "key",
        "securityLevel": 128
      },
      "properties": [
        { "name": "defi:surface", "value": "consensus-sequencer" },
        { "name": "defi:custody", "value": "HSM" },
        { "name": "defi:owner", "value": "protocol-team" },
        { "name": "defi:rotation-policy", "value": "quarterly" },
        { "name": "defi:exposure", "value": "public-key-on-chain" }
      ]
    },
    {
      "type": "cryptographic-asset",
      "name": "bridge-covenant-key",
      "cryptoProperties": {
        "algorithm": "MuSig2",
        "protocol": "bridge-attestation",
        "assetType": "key",
        "securityLevel": 128
      },
      "properties": [
        { "name": "defi:surface", "value": "bridge-covenant" },
        { "name": "defi:custody", "value": "multisig-committee" },
        { "name": "defi:owner", "value": "bridge-committee" },
        { "name": "defi:rotation-policy", "value": "per-bridge-instance" },
        { "name": "defi:exposure", "value": "aggregate-key-on-chain" },
        { "name": "defi:quantum-exposure", "value": "shor-recovers-discrete-log" }
      ]
    }
  ],
  "dependencies": [
    {
      "ref": "bridge-committee",
      "dependsOn": "l1-settlement-outputs",
      "scope": "required",
      "description": "Bridge peg-out requires L1 settlement output type"
    }
  ]
}
```

**Tools that produce this:**

- **`bloriner/plysec`** — exports a CycloneDX CBOM.
- **`g1mn/pqproof`** — writes a per-location CBOM for both trees (before and after
  migration).
- **`StanimirTenev/qrp-mcp`** — writes a CycloneDX CBOM that records what the scan
  read and what it did not read.
- **`johnInarti/pqc-readiness-action`** — writes a CycloneDX 1.6 CBOM (ECMA-424).

---

## What the inventory cannot tell you

The inventory is a map, not a verdict. It tells you:

- **Where** quantum-vulnerable cryptography lives.
- **Who** owns each surface.
- **What** the deadline is.
- **What** the upgrade path is.

It does **not** tell you:

- **Whether** a migration is feasible before the deadline. That requires engineering
  effort, not scanning.
- **Whether** a hybrid scheme is acceptable. That requires policy decisions and
  regulatory alignment.
- **Whether** the exposure is bounded or removed. That requires the base layer or
  upstream dependency to act.

The L2 paper's conclusion: "The analysis has three limits. One L2 has been examined
in depth, so the taxonomy rests on a single case. The hash-based verifiers are
measured on proofs of Plonky3's systems and on Ziren proofs through its binary route,
whose Plonky3 and Ziren changes are unreviewed and, for the Ethereum-block figures,
unpublished. And several designs discussed, among them BIP-360, BIP-361, SHRINCS,
Deferred Binding and the Ethereum account proposals, are drafts whose details may
change."

The inventory is the same: a map of the terrain, not a guarantee of the route.

---

## Quick-start checklist

1. **Scope the protocol.** One chain or multiple? L1 or L2? Which jurisdictions?
2. **Run a static scan.** Use `plysec`, `pqc-readiness-action`, or `qrp-mcp` on
   the codebase. Record the CBOM.
3. **Scan deployed bytecode.** Look for precompile calls (`ecrecover`, BN254,
   BLS12-381, KZG). Use `cast disassemble` or a custom AST walker.
4. **Inventory keys and custody.** For each key: type, usage, custody, rotation
   policy, exposure, owner. Use `crypto-readiness-kit` as a template.
5. **Map cross-chain dependencies.** For each bridge, oracle, and cross-chain
   message: what is signed, what verifies it, can the verifier be upgraded?
6. **Audit proof systems.** For each ZK proof: what scheme, what field, what is
   asserted? Is the assertion quantum-safe, or just the proof?
7. **Align with deadlines.** Map each surface against the regulatory timeline. Can
   it be migrated before the deadline? What is the fallback?
8. **Record the limits.** What did the scan not see? What is gated by a base layer
   or upstream dependency? What requires policy decisions?

The output is a CBOM with DeFi-specific properties, a dependency map, and a
deadline alignment table. That is the inventory. From there, the migration plan
writes itself — or it doesn't, and the inventory tells you why.