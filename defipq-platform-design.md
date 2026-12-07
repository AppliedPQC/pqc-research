# DeFiPQ: a post-quantum inventory platform for DeFi

> A design for an open-source platform that inventories the cryptographic
> surfaces of a DeFi protocol, correlates them across code, contracts, keys,
> and cross-chain dependencies, and maps them against the migration deadlines.
>
> Grounded in the surface taxonomy of [defi-pq-inventory-guide.md](defi-pq-inventory-guide.md),
> the tools documented in [awesome-pqc](https://github.com/AppliedPQC/awesome-pqc),
> and the gap analysis of commercial platforms (AQtiveGuard, CRYPTAGION).

## The gap this fills

The open-source ecosystem has **CBOM generators** (plysec, pqproof, qrp-mcp,
pqc-readiness-action) but **no platform that consumes CBOMs and does DeFi-specific
analysis**. Commercial platforms (AQtiveGuard at $250K/year, CRYPTAGION at €80K/year)
fill that gap but are general-purpose, not DeFi-aware, and expensive.

DeFiPQ is the missing middle: **open-source, DeFi-specific, and free**. It does not
replace AQtiveGuard's six sensors or its runtime enforcement. It does what the
DeFi inventory guide describes, as software.

## What it is not

- **Not a scanner.** It consumes the output of scanners (plysec, pqproof, qrp-mcp,
  custom contract analyzers). It does not replace them.
- **Not a runtime enforcement tool.** It does not block deployments or rotate keys.
  It tells you what to fix and in what order.
- **Not a compliance certification.** It maps findings against NIST IR 8547, CNSA 2.0,
  and the EU roadmap, but it does not certify compliance.

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        DeFiPQ Platform                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │  Ingesters  │  │   Store     │  │  Analyzers  │             │
│  │             │  │             │  │             │             │
│  │ • CBOM      │─▶│ • CycloneDX │─▶│ • Surface   │             │
│  │ • Contract  │  │   JSON      │  │   mapping   │             │
│  │   bytecode  │  │ • DeFi      │  │ • Deadline  │             │
│  │ • Key       │  │   extensions│  │   alignment │             │
│  │   custody   │  │ • Graph     │  │ • Risk      │             │
│  │ • Cross-    │  │             │  │   scoring   │             │
│  │   chain     │  │             │  │ • Coverage  │             │
│  │   deps      │  │             │  │   reporting │             │
│  └─────────────┘  └─────────────┘  └─────────────┘             │
│         │                │                │                    │
│         ▼                ▼                ▼                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                      Output                             │   │
│  │  • CBOM (CycloneDX 1.6 + DeFi extensions)               │   │
│  │  • Dashboard (web)                                      │   │
│  │  • CI gate (GitHub Action)                              │   │
│  │  • Report (PDF / JSON)                                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Component 1: Ingesters

Each ingester produces a **CycloneDX 1.6 CBOM** with DeFi-specific properties
(namespaced `defi:*`). The platform does not require a specific scanner; it
accepts any tool that outputs CycloneDX 1.6.

| Ingester | Input | Output | Tool |
|----------|-------|--------|------|
| **Code scanner** | Repository source | CBOM with `defi:surface` per finding | `plysec`, `pqproof`, `qrp-mcp` |
| **Contract analyzer** | Deployed bytecode (EVM) | CBOM with precompile calls (`ecrecover`, BN254, BLS12-381, KZG) | Custom: `cast disassemble` + AST walker |
| **Key custodian** | Manual input (YAML/JSON) | CBOM with `defi:custody`, `defi:owner`, `defi:rotation-policy` | `crypto-readiness-kit` template |
| **Cross-chain mapper** | Protocol config (YAML) | CBOM with `defi:dependency` edges | Custom: parse bridge/oracle configs |
| **Network probe** | Deployed host (RPC endpoint) | CBOM with negotiated TLS groups | `pq-tls-action`, `tr-02102-2-regelwerk` |

**Key design decision:** the platform is **scanner-agnostic**. It does not ship
its own scanners. It ships **adapters** that normalise each scanner's output into
the common CBOM format. This means:
- Users can choose their own scanners.
- New scanners can be added without changing the platform.
- The platform stays small and maintainable.

### Component 2: Store

The store is a **CycloneDX 1.6 JSON document** with DeFi-specific properties.
No database. No server. Just a file.

```json
{
  "bom-format": "CycloneDX",
  "bom-version": "1.6",
  "metadata": {
    "timestamp": "2026-12-07T00:00:00Z",
    "component": {
      "name": "my-defi-protocol",
      "version": "1.0.0",
      "type": "application"
    }
  },
  "components": [
    {
      "bom-ref": "algorithm:secp256k1",
      "type": "cryptographic-asset",
      "name": "secp256k1",
      "cryptoProperties": {
        "assetType": "algorithm",
        "algorithmProperties": {
          "primitive": "signature",
          "algorithmFamily": "ECDSA",
          "parameterSetIdentifier": "secp256k1",
          "classicalSecurityLevel": 128,
          "nistQuantumSecurityLevel": 0
        }
      },
      "properties": [
        { "name": "defi:surface", "value": "execution-accounts" },
        { "name": "defi:quantum-exposure", "value": "shor-recovers-discrete-log" }
      ]
    },
    {
      "bom-ref": "key:sequencer-key",
      "type": "cryptographic-asset",
      "name": "sequencer-key",
      "cryptoProperties": {
        "assetType": "related-crypto-material",
        "relatedCryptoMaterialProperties": {
          "type": "private-key",
          "state": "active",
          "securedBy": { "mechanism": "HSM" }
        }
      },
      "properties": [
        { "name": "defi:surface", "value": "consensus-sequencer" },
        { "name": "defi:custody", "value": "HSM" },
        { "name": "defi:owner", "value": "protocol-team" },
        { "name": "defi:rotation-policy", "value": "quarterly" },
        { "name": "defi:exposure", "value": "public-key-on-chain" }
      ]
    }
  ],
  "dependencies": [
    {
      "ref": "key:sequencer-key",
      "dependsOn": "algorithm:secp256k1",
      "scope": "required"
    },
    {
      "ref": "key:bridge-covenant-key",
      "dependsOn": "algorithm:musig2",
      "scope": "required"
    }
  ]
}
```

**DeFi extensions** are namespaced `defi:*` properties on standard CycloneDX
components. This means:
- The file is valid CycloneDX 1.6 (any CBOM tool can read it).
- DeFi-specific analysis can read the `defi:*` properties.
- No custom schema. No proprietary format.

### Component 3: Analyzers

The analyzers read the CBOM and produce **findings**. Each finding is a rule
violation with a severity, a surface, and a recommended action.

| Analyzer | Rule | Severity | Recommended action |
|----------|------|----------|-------------------|
| **Surface mapper** | Algorithm used on a surface that is broken by Shor | Critical | Migrate to ML-KEM / ML-DSA |
| **Deadline aligner** | Surface's migration deadline is before the protocol's target date | High | Prioritise migration |
| **Risk scorer** | Surface has high TVL + quantum-vulnerable algorithm | Critical | Bound exposure (rotate, cap value) |
| **Coverage reporter** | Scan coverage was truncated (dynamic loading, vendored binaries) | Warning | Manual inventory needed |
| **Dependency tracer** | Surface depends on a base layer that cannot migrate | Info | Bound exposure only |

**Key design decision:** rules are **YAML files**, not code. Users can add,
modify, and disable rules without touching the platform.

```yaml
# rules/quantum-vulnerable-signature.yaml
id: quantum-vulnerable-signature
severity: critical
description: Algorithm is broken by Shor's algorithm
condition:
  algorithmFamily: [ECDSA, EdDSA, DSA, Schnorr]
  surface: [execution-accounts, consensus-sequencer, bridge-covenant]
action: Migrate to ML-DSA-65 or SLH-DSA-SHAKE-256s
reference: https://csrc.nist.gov/pubs/fips/204/final
```

### Component 4: Output

| Output | Format | Use case |
|--------|--------|----------|
| **CBOM** | CycloneDX 1.6 JSON | Feed into other tools (SonarQube, AQG, CRYPTAGION) |
| **Dashboard** | Web (static HTML + JSON) | Human-readable inventory, filterable by surface, severity, owner |
| **CI gate** | GitHub Action | Fail the build if critical findings exist |
| **Report** | PDF / JSON | Compliance evidence, board reporting |

## The DeFi-specific surface model

The platform's core innovation is the **surface model**. Every cryptographic asset
is mapped to one of nine surfaces, and every surface has:

| Property | Meaning |
|----------|---------|
| `defi:surface` | Which of the nine surfaces |
| `defi:owner` | Who can fix it (protocol-team, base-layer, oracle-provider, upstream) |
| `defi:quantum-exposure` | What breaks it (shor-recovers-discrete-log, pairing-forged, grover-quadratic) |
| `defi:migration-deadline` | When it must be fixed (2030, 2031, 2035, none) |
| `defi:fallback` | What to do if it cannot be fixed (bound-exposure, hybrid, accept-risk) |

The nine surfaces are from the [DeFi inventory guide](defi-pq-inventory-guide.md):

1. L1 settlement outputs
2. Bridge attestation / covenant keys
3. Bridge proof system
4. Bridge data commitments
5. Consensus / sequencer keys
6. Execution accounts
7. EVM cryptographic precompiles
8. Oracle / attestation signatures
9. Cross-chain light clients

## Implementation plan

### Phase 1: MVP (4–6 weeks)

**Goal:** a CLI tool that ingests a CBOM, maps findings to surfaces, and outputs
a dashboard.

- [ ] CBOM parser (CycloneDX 1.6 + `defi:*` properties)
- [ ] Surface mapper (algorithm → surface, based on rules)
- [ ] Deadline aligner (surface → deadline, based on jurisdiction)
- [ ] Risk scorer (TVL × quantum-exposure)
- [ ] Static HTML dashboard (filterable by surface, severity, owner)
- [ ] CLI: `defipq scan --cbom cbom.json --out dashboard.html`

**Tools used:** none. Pure Python or Rust. No dependencies beyond a JSON parser.

### Phase 2: Ingesters (4–6 weeks)

**Goal:** adapters for the existing scanners, so users do not have to write
their own CBOM normalisation.

- [ ] Adapter for `plysec` (CycloneDX 1.6 → DeFiPQ CBOM)
- [ ] Adapter for `pqproof` (CycloneDX 1.6 → DeFiPQ CBOM)
- [ ] Adapter for `qrp-mcp` (CycloneDX 1.6 → DeFiPQ CBOM)
- [ ] Contract analyzer (EVM bytecode → CBOM with precompile calls)
- [ ] Key custodian template (YAML → CBOM with `defi:custody`, `defi:owner`)
- [ ] Cross-chain mapper (protocol config → CBOM with `defi:dependency` edges)

**Tools used:** `cast` (Foundry), `heimdall-rs`, custom AST walker.

### Phase 3: CI and reporting (2–4 weeks)

**Goal:** gate builds and produce compliance evidence.

- [ ] GitHub Action (fail on critical findings)
- [ ] PDF report generator (compliance evidence)
- [ ] JSON report generator (feed into other tools)
- [ ] Webhook support (notify Slack / Discord on new findings)

### Phase 4: Community (ongoing)

**Goal:** a rules repository and a surface model that the DeFi community can
extend.

- [ ] Rules repository (YAML rules, versioned, community-contributed)
- [ ] Surface model extension mechanism (users can define new surfaces)
- [ ] Integration with existing DeFi tools (The Graph, Etherscan, Dune Analytics)

## What makes this different from AQtiveGuard

| | DeFiPQ | AQtiveGuard |
|---|---|---|
| **Cost** | Free (open-source) | $250K+/year |
| **Scope** | DeFi-specific | General-purpose |
| **Sensors** | Code, contracts, keys, cross-chain | Binaries, network, endpoints, cloud, filesystems, code |
| **Enforcement** | None (advisory only) | Runtime guardrails, auto-rotation |
| **Deployment** | CLI + static HTML | SaaS + 6 sensors |
| **Surface model** | 9 DeFi surfaces | Generic cryptographic assets |
| **Rules** | YAML, community-contributed | Built-in + custom profiles |

**DeFiPQ does not try to be AQtiveGuard.** It does the one thing AQtiveGuard
does not: **understand DeFi's cryptographic surfaces**. AQtiveGuard sees a
"cryptographic asset." DeFiPQ sees a "bridge covenant key on an L2 settling to
Bitcoin, owned by a committee that deletes shares after presigning, with a
2030 deadline from the EU roadmap."

## What makes this different from the existing tools

| | DeFiPQ | plysec / pqproof / qrp-mcp |
|---|---|---|
| **Role** | Platform (consumes CBOMs) | Scanner (produces CBOMs) |
| **Output** | Dashboard, report, CI gate | CBOM (CycloneDX) |
| **Analysis** | Surface mapping, deadline alignment, risk scoring | Pattern matching, vulnerability flagging |
| **DeFi awareness** | Yes (9 surfaces, cross-chain deps) | No (generic code scan) |

**DeFiPQ is not a scanner. It is the platform that sits on top of scanners.**

## Technical stack

| Layer | Choice | Rationale |
|-------|--------|-----------|
| **Language** | Rust | Fast, single binary, no runtime dependencies |
| **CBOM parsing** | `cyclonedx` crate (if exists) or custom JSON parser | CycloneDX 1.6 is well-specified |
| **Dashboard** | Static HTML + Alpine.js | No server, no build step, works offline |
| **Rules** | YAML | Human-readable, community-editable |
| **CLI** | `clap` | Standard Rust CLI framework |
| **CI** | GitHub Action (Docker) | Runs in the caller's runner, no code leaves the environment |

## Risks and mitigations

| Risk | Mitigation |
|------|------------|
| **CBOM format evolves** | Pin to CycloneDX 1.6, provide migration path to 1.7 |
| **Surface model is too DeFi-specific** | Provide an extension mechanism for other domains |
| **Rules are too generic** | Community-contributed rules, versioned, tested |
| **Users expect enforcement** | Clear documentation: advisory only, not a runtime tool |
| **Scanners produce incomplete CBOMs** | Coverage reporter flags truncated scans, recommends manual inventory |

## Next steps

1. **Validate the surface model** with 2–3 DeFi protocol teams. Are the nine
   surfaces correct? Are there missing surfaces?
2. **Build the MVP** (Phase 1) as a proof of concept.
3. **Write the first rules** (quantum-vulnerable signature, deadline alignment,
   risk scoring).
4. **Publish on GitHub** under the AppliedPQC organisation, alongside the book
   and awesome-pqc.
5. **Write a blog post** on appliedpqc.io: "DeFiPQ: an open-source post-quantum
   inventory platform for DeFi."

## References

- [DeFi inventory guide](defi-pq-inventory-guide.md) — the surface taxonomy and process
- [awesome-pqc](https://github.com/AppliedPQC/awesome-pqc) — the tools DeFiPQ consumes
- [CycloneDX 1.6 specification](https://cyclonedx.org/specification/overview/) — the CBOM format
- [ECMA-424](https://ecma-international.org/wp-content/uploads/ECMA-424_1st_edition_june_2024.pdf) — the standard
- [NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final) — the migration deadlines
- [AQtiveGuard](https://www.aqtiveguard.com/) — the commercial platform this replaces for DeFi
- [CRYPTAGION](https://www.cryptagion.io/) — the mid-market competitor