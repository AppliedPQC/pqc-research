# Post-quantum migration for Bitcoin layer 2s

### Abstract

A Bitcoin layer 2 has a post-quantum problem that neither Bitcoin nor Ethereum
has alone. It settles to a base layer it cannot change, borrows a consensus stack
from a third ecosystem, and operates a bridge whose trust root is cryptography of
its own choosing. Its migration therefore divides into surfaces the L2 can
change, surfaces it inherits from an upstream ecosystem, and surfaces on which it
can only bound exposure until the base layer acts.

This paper gives a taxonomy of an L2's cryptographic surfaces keyed on the party
that can fix each, and a roadmap that carries every surface through the four
stages of a cryptographic migration. It reviews the state of the three base
layers an L2 draws on, analyses the migration options for each surface, and
examines one deployed L2, GOAT, as a case study. Four findings recur. Symmetric
and hash-based layers protect only what they carry, so a bridge built from
post-quantum primitives remains exposed when what it carries is an
elliptic-curve assertion. Settlement and bridge outputs depend on the base
layer's output types, so the L2 can only bound their exposure until the base
layer acts. A bridge's pairing-based verifier can be replaced by a hash-based one
under garbling but not under witness encryption, and the measured cost of such a
verifier is of the order of $`10^8`$ gates. Consensus keys are the least costly
surface, and their migration costs bandwidth and storage rather than computation.

### Contents

1. Introduction
2. Surfaces and their owners
3. A migration roadmap
4. The base layers
5. Settlement and bridge outputs
6. The bridge proof system
7. Consensus keys
8. The execution layer
9. Case study: GOAT
10. Conclusion

---

## 1. Introduction

Most post-quantum analysis of blockchains treats a chain as one cryptographic
system: one signature scheme securing funds, one consensus mechanism and one
governance process to change them. A Bitcoin L2 is instead a composition of
systems designed separately, migrating on separate timelines and owned by
separate parties.

- **The L2 cannot fix its base layer.** Bitcoin has specified no post-quantum
  signature scheme:
  [BIP-360](https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki)
  states that it "does not include the introduction of post-quantum signature
  schemes", and
  [BIP-361](https://github.com/bitcoin/bips/blob/master/bip-0361.mediawiki)
  lists `Requires: TBD Post Quantum Signature BIP`. Several proposals of
  December 2026 (section 4.1) would supply both, but all are drafts and none has
  consensus. Value held in classical L1 outputs is on Bitcoin's timeline, not the
  L2's.
- **The L2 borrows a consensus stack** from a third ecosystem, and inherits that
  ecosystem's migration path and constraints.
- **The L2 owns a bridge** whose trust root is cryptography of its own choosing,
  and which is the highest-value target in the system.

The goal is to make both the L2 and the base layer post-quantum secure, while
recognising that the L2 can schedule only part of the work. The contributions of
this paper are a taxonomy of the surfaces and their owners (section 2); a roadmap
placing each surface against the four stages of a migration (section 3); a review
of the base layers (section 4); an analysis of the options for each surface
(sections 5 to 8), each with the pitfalls specific to it; and a case study of one
deployed L2 (section 9).

**Method.** The analysis is drawn from primary sources: BIP and EIP texts, the
Cosmos SDK and CometBFT release notes, the design documents and security analyses
of the protocols discussed, and the published designs and code of the L2
examined. Cost figures for hash-based verifiers are measured on real proofs
rather than estimated. One L2 is examined in depth, so the taxonomy rests on
structural reasoning supported by a single case rather than on a survey.

## 2. Surfaces and their owners

A Bitcoin L2 that settles to L1 and runs its own consensus has at least the
following cryptographic surfaces, listed in Table 1. The taxonomy makes the
ownership question explicit before the question of which scheme to adopt.

**Table 1.** Cryptographic surfaces of a Bitcoin L2 and the party that can fix
each.

| # | Surface | Typical scheme | Broken by Shor? | Who can fix it |
| --- | --- | --- | --- | --- |
| 1 | L1 settlement outputs | secp256k1 / Schnorr | yes | **the base layer only** |
| 2 | Bridge attestation and covenant keys | secp256k1, Schnorr, MuSig2, BLS | yes | **the L2**, within the base layer's output types |
| 3 | Bridge proof system | Groth16, PLONK (pairing-based) or STARK (hash-based) | if pairing-based, including a pairing-based wrap of a STARK | **the L2**, with its proof-system provider |
| 4 | Bridge data commitments | Merkle, Winternitz, Lamport | **no** (hash-based) | — |
| 5 | L2 consensus keys | ed25519, secp256k1, BLS12-381 | yes | **the L2**, through its consensus stack |
| 6 | L2 execution accounts | secp256k1 ECDSA | yes | **the L2**, following its execution ecosystem |
| 7 | EVM cryptographic precompiles | ecrecover, BN254 pairing, BLS12-381, KZG | yes | **upstream**, and not at all for immutable callers |

*Notes.* Row numbers are used throughout the paper. "Broken by Shor?" asks
whether Shor's algorithm, run on a cryptographically relevant quantum computer,
recovers keys or forges proofs; the hash-based schemes of row 4 face only the
quadratic speed-up of Grover's algorithm, which parameter choice absorbs. Row 2
has two owners: the L2 chooses the signing scheme and the signer set, while the
base layer fixes the output types that hold the value.

Three parties hold the fixes. The base layer alone can change rows 1 and part of
row 2; the L2 controls rows 2, 3 and 5; the execution ecosystem, Ethereum for an
EVM-compatible L2, determines rows 6 and 7.

## 3. A migration roadmap

A cryptographic migration passes through four stages, as formulated in 
[NIST CSWP 39](https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final):
*identify dependencies*; *introduce and test* the replacement; *move users and
data*; and *retire old paths*, disabling the vulnerable authorisation path so
that it cannot be forced back into use. The roadmap applies the four stages to
each surface of Table 1. Figure 1 gives its shape, and Table 2 states each step.

[![The migration roadmap: six surfaces in order against the four NIST CSWP 39 stages, coloured by the party that gates each row](https://raw.githubusercontent.com/AppliedPQC/pqc-research/main/figures/bitcoin-l2-pq-migration/roadmap.png)](https://raw.githubusercontent.com/AppliedPQC/pqc-research/main/figures/bitcoin-l2-pq-migration/roadmap.png)

**Figure 1.** The migration roadmap. Rows are surfaces in migration order and
columns are the four stages; the fill marks the party that gates the row. Dashed
cells await a party other than the L2, and the hatched cell marks the one step
that cannot be completed, the retirement of immutable precompile callers.

**Table 2.** The four migration stages applied to each surface.

| Order | Surface | Identify dependencies | Introduce and test | Move users and data | Retire old paths | Gated by |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | All surfaces | Inventory every signature and proof verification path, including fixed-length signature checks | — | — | — | the L2 |
| 1 | Bridge attestation keys (row 2) | Operator and committee signing keys | A post-quantum signature for attestations | Rotate the operator set, with dual signing | Stop accepting classical attestations | the L2 |
| 2 | Bridge proof system (row 3) | Every layer that asserts a pairing relation: wrap, verifier, witness encryption | A hash-based verifier, in script or garbled (section 6) | Move the dispute path to the new verifier | Disable the pairing-based dispute path | the L2, with its prover |
| 3 | Consensus keys (row 5) | Validator key types | A post-quantum key type in the consensus stack | Per-validator key rotation | Disallow new classical consensus keys | the L2, with its consensus stack |
| 4 | Execution accounts (row 6) | Accounts whose public keys are revealed; signature authority accepted by contracts | Post-quantum transactions and verification | Each holder migrates its own account | Revoke both the transaction and the `ecrecover` powers of the old key (section 8) | the execution ecosystem |
| 4 | EVM precompiles (row 7) | Callers of pairing and KZG precompiles, and their upgradeability | Additive post-quantum precompiles | Upgradeable callers move | Immutable callers cannot be retired | the execution ecosystem |
| 5 | Settlement and bridge outputs (rows 1–2) | Outputs that commit a public key on chain | A post-quantum output type and signature (candidate: a script-tree output with SHRINCS checks, section 4.1) | Move value into the new output type; for the covenant, presign new peg-ins under N SHRINCS keys (section 5.1) | Sunset of legacy spends; stop accepting peg-ins under the MuSig2 key | the base layer |

*Notes.* Row references are to Table 1; row 4, the hash-based data commitments,
needs no migration and is omitted. Order 0 is a precondition for every other row,
and rows sharing an order number can proceed in parallel. A dash marks a stage
that does not apply. "Gated by" names the party whose action the row waits on,
which is not always the party that performs the work: the holders of execution
accounts perform stage 3 themselves.

The order follows ownership and severity rather than novelty.

1. **Bridge attestation keys** carry the highest value per unit of control: the
   operator set is the bridge's trust root, the change is entirely the L2's, and
   dual signing gives rollback at every step.
2. **The bridge proof system** is the most severe exposure, since its failure
   breaks soundness rather than individual keys, and the hardest, since it means
   replacing the verifier the bridge is built around.
3. **Consensus keys** often have the mechanism upstream already, so the work is a
   dependency upgrade rather than cryptographic design.
4. **Execution accounts and precompiles** follow the execution ecosystem; an L2
   that diverges ahead of it breaks wallet and tooling compatibility, which for
   an L2 is usually the product. The precompile inventory is the exception and
   can be taken now, since an immutable caller can be identified before it
   matters but never migrated after.
5. **Settlement outputs** cannot be fixed by the L2. Exposure is bounded instead
   (section 5) until the base layer provides an output type and a signature.

The fourth stage is the one most often omitted. A surface on which a new
algorithm has been introduced but the old path has not been retired is no more
secure than before, since an adversary uses the old path: an account that adds a
post-quantum key still answers to its ECDSA key until both of that key's powers
are revoked (section 8.1), and a chain that admits ML-DSA-65 consensus keys still
accepts secp256k1 ones until they are disallowed (section 7). The inventory of
stage 0 should also include fixed-length signature checks: code that validates a
64-byte signature rejects a 3,309-byte ML-DSA-65 signature, and such checks sit in
transaction decoding, gossip limits and commit validation, where they surface only
at activation.

## 4. The base layers

An L2 draws on up to three ecosystems: Bitcoin for settlement, Ethereum for
execution and Cosmos for consensus. Table 3 compares their positions.

**Table 3.** The post-quantum position of the three base layers, as of October
2026.

| | **Bitcoin** | **Ethereum** | **Cosmos** |
| --- | --- | --- | --- |
| Core problem | public-key exposure on an immutable ledger | signature size at validator scale | key-type negotiation across chains |
| Layer addressed first | output type and script | consensus signatures, and accounts separately | validator consensus keys |
| Post-quantum scheme chosen | none | hash-based, aggregated | ML-DSA-65 (FIPS 204) |
| Furthest artifact | draft BIPs | prototypes | shipped, opt-in |
| Governance | soft fork, rough consensus | coordinated upgrades | per-chain opt-in through genesis parameters |

*Notes.* "Post-quantum scheme chosen" records a scheme adopted by the protocol, not
a candidate: SHRINCS is a draft proposal for Bitcoin (section 4.1), and Ethereum's
hash-based direction rests on prototypes (section 4.2). "Furthest artifact" is the
most advanced stage reached, from specification through prototype to release.
Cosmos's "shipped" means available in a Cosmos SDK release for chains that opt in;
no chain is required to adopt it.

### 4.1 Bitcoin

Two draft BIPs address the problem; neither is activated.
[BIP-360](https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki)
defines an output type that commits no public key on chain, and
[BIP-361](https://github.com/bitcoin/bips/blob/master/bip-0361.mediawiki)
proposes a pre-announced sunset of legacy ECDSA and Schnorr spends. BIP-361
depends on a post-quantum signature BIP, and none has been merged. The first
candidate, [SHRINCS](https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md),
posted as a draft in August 2026 and since numbered BIP 363 (an
[open pull request](https://github.com/bitcoin/bips/pull/2407)), is hash-based: a stateful signature from 548
bytes with an SLH-DSA fallback of 5,777 bytes under one 48-byte public key. It
supports no multi-signature aggregation, which bears directly on a bridge whose
covenant is emulated by a multi-signature (section 5).

In December 2026 several competing soft-fork proposals paired such a signature
with an output type. As of 2026-12-23 none has consensus, an assigned BIP number
for its script rules, or an activation plan:

- **[Waystone](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789)**
  (2026-12-17) revises an [earlier design](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338)
  by the same group. It takes BIP-360's P2MR output and offers P-521 Schnorr,
  SHRINCS, a hybrid of the two, and each of these with a secp256k1 key added. It
  does not offer secp256k1 alone.
- **[Hashstone](https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835)**
  (2026-12-19) also takes P2MR, SHRINCS and P-521, and keeps secp256k1 alone as an
  option. It is the most specified: its
  [draft BIPs](https://github.com/bitcoin-hashstone/bips/pull/4) define a new
  tapscript leaf version in which the existing signature opcodes select the
  scheme by key length. It extends
  **[Hashcover](https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559)**
  (2026-12-11), which had P2MR and SHRINCS only.
- **[P2ST](https://delvingbitcoin.org/t/3552)** (2026-12-11) replaces BIP-360 with
  a simpler script-tree output and leaves the signature schemes to other BIPs. Its
  authors' wider proposal, [Golditree](https://delvingbitcoin.org/t/3663), pairs it
  with another curve, Decaf448, and with hash-based signatures other than SHRINCS
  at a later stage.

They disagree mainly on elliptic curves: whether secp256k1 may be used alone, and
which larger curve to add. That matters little here, because no elliptic curve
resists a quantum computer; a larger one is a hedge against classical
cryptanalysis. On what a post-quantum bridge needs, Waystone, Hashstone and
Hashcover agree: an output that commits only to a script tree, SHRINCS
verification with 48-byte keys and signatures of 548 to 4,615 bytes (stateful) or
5,777 bytes (stateless), and checks that can be combined in one script. The drafts
that state a stack-element limit raise it from 520 bytes far enough for SHRINCS: to
6,000 bytes in Hashstone, Hashcover and
[CHECKSIGMUX](https://github.com/pqc-workgroup/CHECKSIGMUX), the key-prefix design
that Waystone cites, and to 10,000 in P2ST. None defines a multi-signature for
SHRINCS or a covenant opcode, and none obliges a user to choose the post-quantum
option. This paper therefore plans against the shared part and not against one
proposal.

### 4.2 Ethereum

Ethereum treats consensus migration as an aggregation problem: hash-based
signatures rest only on hash security but are too large to place on chain one per
validator, so recursive aggregation in a hash-based zkVM,
[leanVM](https://github.com/leanEthereum/leanVM), compresses them, with
[leanSig](https://github.com/leanEthereum/leanSig) as the prototype signature
scheme. Accounts follow a separate path. Account abstraction is the vehicle:
[EIP-8141](https://eips.ethereum.org/EIPS/eip-8141) (frame transactions) admits an
arbitrary post-quantum signature scheme, and
[EIP-7885](https://eips.ethereum.org/EIPS/eip-7885) exposes the number-theoretic
transform as a precompile rather than welding one scheme into the protocol.
Section 8 takes up the consequences for an EVM-compatible L2. Nothing
post-quantum has shipped to Ethereum mainnet; the proposals cited are drafts.

### 4.3 Cosmos

[Cosmos SDK v0.55](https://github.com/cosmos/cosmos-sdk/blob/main/UPGRADING.md)
ships ML-DSA-65 as a validator consensus key type, opt-in through the chain's
permitted key types, together with validator key rotation, so an existing chain
can move its validators without a new genesis. Public keys grow from 32 to 1,952
bytes and signatures from 64 to 3,309. CometBFT does not aggregate commit
signatures: a commit carries one signature per voting validator, so its size is
linear in the validator set (Table 4).

**Table 4.** Signature bytes in one CometBFT commit, by validator count and key
type.

| Validators | ed25519 | ML-DSA-65 |
| --- | ---: | ---: |
| 50 | 3.2 KB | 165 KB |
| 100 | 6.4 KB | 331 KB |
| 150 | 9.6 KB | 496 KB |

*Notes.* Computed from signature sizes of 64 bytes for ed25519 and 3,309 bytes for
ML-DSA-65, assuming that every validator votes; 1 KB is 1,000 bytes. Vote
metadata, which is the same under both key types, is excluded.

One hazard generalises beyond Cosmos: an IBC light client verifies a counterparty's commit
signatures with its own compiled-in cryptography, so enabling a key type before
counterparties can verify it stops packet flow and eventually expires the
client. Migration in an interoperable ecosystem is a coordination problem before
it is a cryptographic one.

## 5. Settlement and bridge outputs

A bridge holds deposited value in base-layer outputs, and the post-quantum
security of those outputs is set by the output types and signatures the base
layer offers. On Bitcoin none is post-quantum yet: the outputs a BitVM-style
bridge uses commit a public key on chain, and only a new output type, as BIP-360
proposes, together with a post-quantum signature removes that exposure. Both are
on the base layer's timeline.

In a federated bridge these outputs are held in custody by a threshold of
signers. A BitVM-style bridge holds no custody: Bitcoin has no covenant opcode, so
the bridge emulates one. An N-of-N MuSig2 key of the signer set presigns the
transaction graph that may spend a deposit, and each signer deletes its share, so
that a single honest deletion confines the deposit to the presigned graph. The
emulation rests on the deleted key being unrecoverable, which is the assumption a
quantum adversary removes: the discrete logarithm of the aggregated public key is
a key that signs any transaction, and the presigned graph then no longer
constrains the deposit. A post-quantum emulation needs a post-quantum
multi-signature to presign with, which SHRINCS does not provide, or a script that
checks N individual post-quantum signatures, at a size linear in N. The second
option becomes expressible under any proposal that adds SHRINCS to script
(section 4.1); section 5.1 lays it out. A native
covenant opcode, such as `OP_CHECKTEMPLATEVERIFY`
([BIP-119](https://github.com/bitcoin/bips/blob/master/bip-0119.mediawiki)),
would enforce the graph without a signing key, and so without the exposure,
wherever the graph can be expressed as templates. Each option is on the base
layer's timeline.

What an L2 can do unilaterally is bound the exposure. It grows with the time value
remains in such outputs, so a policy that rotates outputs on a schedule, caps the
value in any one output and shortens the lifetime of connector outputs reduces it
without waiting on the base layer. Such a policy bounds the risk rather than
removing it.

### 5.1 Switching the covenant to SHRINCS

This section assumes only what the leading proposals of section 4.1 share: a
script-tree output and SHRINCS checks that a script can combine. Whether moving to
the new output also forces a new covenant key depends on the proposal. Under
Hashstone the bridge could keep its secp256k1 MuSig2 key; under Waystone it could
not. Neither makes the covenant post-quantum by itself, so the bridge has to choose
that. Three routes have been proposed, and one gives both post-quantum security and
the covenant's present trust assumption.

**P-521 MuSig2.** The signer set aggregates one P-521 key and presigns the graph
exactly as today, with one 66-byte key and one signature of 131 bytes (Waystone) or
132 bytes (Hashstone) per spend. This keeps the construction but not the goal: the
aggregate's discrete logarithm falls to a quantum adversary just as on secp256k1.
The scheme is still a draft, in a
[public thread](https://delvingbitcoin.org/t/exploring-p-521-for-bitcoin-bip-32-schnorr-and-musig2/3723)
and its Go implementation, [libp521](https://github.com/Roasbeef/libp521), whose
unforgeability against malicious cosigners is listed there as unproven. Hashstone
specifies the signature of its draft 4, while libp521 itself has moved to draft 6.
[MuSig2-P521](https://github.com/GOATNetwork/MuSig2-P521), a Rust port, follows
drafts 4 and 5. Its
[last benchmark against secp256k1](https://github.com/GOATNetwork/MuSig2-P521/blob/07afb18/README.md#performance)
measures a two-signer session at 12.0 ms, against 0.92 ms for libsecp256k1, a
factor of 13. Part of that is the implementation: Wuille's preliminary figures
for an optimised C version put P-521 Schnorr at 3.5 to 4 times secp256k1.

**One SHRINCS key, signed by multi-party computation.** Signers can jointly produce
one ordinary SHRINCS signature, so a spend would carry one signature whatever N is.
A [prototype](https://github.com/pGerhart/SHRINCS-MPC) for four parties generates a
key for 2,048 signatures in 160 s and then signs in 72 ms each, between four
European data centres. It tolerates one malicious party of four. That is a weaker
assumption than the covenant makes today, where one honest signer of N is enough,
so it suits custody better than covenant emulation. Threshold schemes such as
[PRAWNS](https://eprint.iacr.org/2026/2142) and
[CRABS](https://delvingbitcoin.org/t/3754) are at the research stage.

**N SHRINCS keys, presigned.** The leaf commits one SHRINCS key per signer and
requires all N signatures, through a chain of verifying checks or a counted sum
compared with N (`OP_CHECKSIGVERIFY` and `OP_CHECKSIGADD` in Waystone and
Hashstone, dedicated SHRINCS opcodes in Hashcover). Presigning does not need aggregation. For
each peg-in, every signer generates a fresh SHRINCS key, signs every transaction
of the graph with it, and deletes it. A spend carries the N presigned
signatures, and a single honest deletion again confines the deposit to the
graph. There is no aggregate key, so there is no discrete logarithm to recover.
SHRINCS's state, a counter that must never repeat, is the easy case here: a key
signs one batch, the graph of one peg-in, and is then deleted, so the counter
never outlives a single signing run. A graph of G transactions needs a stateful
tree with at least G leaves; beyond the tree, signing falls back to 5,777-byte
stateless signatures.

**Table 5.** Cost of the SHRINCS covenant, from the
[shrincs-rs](https://github.com/AppliedPQC/shrincs-rs) reference implementation.

| Graph size G (balanced tree) | Signature | Sign, per transaction | Key generation | Verify | Witness per spend, N=4 | Witness per spend, N=7 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 32 (d=5) | 612 B | 3.5 ms | 66 ms | 0.059 ms | ~2.4 KB | ~4.3 KB |
| 256 (d=8) | 660 B | 29 ms | 91 ms | 0.054 ms | ~2.6 KB | ~4.6 KB |
| 1,024 (d=10) | 693 B | 113 ms | 178 ms | 0.055 ms | ~2.8 KB | ~4.9 KB |
| stateless fallback | 5,777 B | 362 ms | — | 0.33 ms | ~23 KB | ~40 KB |

*Notes.* Sizes are exact. Timings are medians of three runs of
`cargo run --release --example bench` at commit `e4b37e8` on one shared Xeon
Platinum 8375C, so read them as orders of magnitude. Witness per spend counts
the N signatures; the N keys, 48 bytes each or 49 with a type prefix, sit in the leaf script, which a
spend also reveals, adding about 0.2 KB at N=4 and 0.3 KB at N=7. At these rates
a signer presigns a 256-transaction graph in about 7 s and a 1,024-transaction
graph in about 2 minutes. Nearly all of that is the reference implementation
rebuilding the stateful tree for every signature; a signer that keeps the tree
pays for it once. Every signature exceeds today's 520-byte element limit and fits
the 6,000 bytes of the drafts in section 4.1. Hashstone also charges each stateful
check 160 units of the input's signature budget; each check adds over 600 bytes of
witness, and so more budget than it uses.

Against today's single 64-byte MuSig2 signature, the witness of a spend grows
roughly forty- to eighty-fold, linearly in N, and presigning a large graph with
the reference implementation costs each signer seconds to minutes. A hybrid leaf can check the P-521 aggregate
and the N SHRINCS signatures together, keeping classical security if SHRINCS
breaks and post-quantum security if P-521 does, at the sum of both costs.

**The switch, stage by stage.** *Identify*: the covenant key and the outputs
that commit it (done for GOAT, Table 9). *Introduce and test*: per-signer
SHRINCS presigning, measured off chain (Table 5), then a signer and witness builder.
The key, the signature and the presigning flow are the same under every proposal that
uses SHRINCS; only the leaf format and the signed message differ, so these should sit
behind one interface until a proposal is adopted. *Move*: after
activation, new peg-ins lock to the SHRINCS leaf, and existing deposits move as
their outputs rotate under the policy above. *Retire*: the bridge stops
accepting peg-ins under the MuSig2 key, and the base layer's sunset of legacy
spends closes the old path. The L2 can do the first two stages now; the last
two wait on Bitcoin.

## 6. The bridge proof system

### 6.1 The wrapper pattern

A BitVM-style bridge convinces Bitcoin script that a proof of the L2's state
transition verified. In current designs a zkVM produces a hash-based STARK, the
STARK is wrapped in a constant-size Groth16 proof over BN254, and the Groth16
verifier is what the dispute protocol evaluates. Hash-based layers surround the
wrap: the STARK below it, and the Winternitz or Lamport commitments that carry
values into script above it. Every layer between them asserts, or is keyed to,
the BN254 pairing relation, and a forged pairing relation is a forged peg-out:
the failure is one of soundness rather than of an individual key.

The pattern is as easily introduced during a migration as inherited from an
existing design. Wrapping a classical proof in a post-quantum one leaves the
classical assertion in place: a STARK proving that a Groth16 proof verified, or a
zkVM proving that an ECDSA signature verified, is forged as soon as the inner
pairing or signature is. A migration step helps only if it changes what is
asserted.

### 6.2 Generations of the on-chain verifier

The designs that bring a SNARK verifier to Bitcoin form one line of work. Each
answers the question *how is a Bitcoin script convinced that a Groth16 proof
verified*, and each moves more of the pairing arithmetic off chain. What varies
across generations is the execution of verification; the relation verified is
invariant (Table 6).

**Table 6.** Generations of the Groth16 verifier on Bitcoin.

| Generation | Mechanism | Cost addressed | Relation asserted |
| --- | --- | --- | --- |
| BitVM2 | Groth16 verifier compiled to Bitcoin script | on-chain: a Disprove script of several hundred KB, **over \$14,000** in a reported unhappy-path experiment | Groth16 / BN254 |
| [BitVM3](https://eprint.iacr.org/2026/933) | verifier circuit garbled; the dispute evaluates the garbling | on-chain cost collapses, but a garbled circuit is **42 GiB** | Groth16 / BN254 |
| [BABE](https://eprint.iacr.org/2026/065) | witness encryption for linear pairing relations, with a garbled scalar multiplication for the non-linear part | off-chain storage and setup, **~1000× lower** than BitVM3 | Groth16 / BN254 |
| [Deferred Binding](https://hackmd.io/@goatresearch/HkKp2g1Zfl) | BABE extended so that part of the public input may be fixed after garbling | usable when L2 state is known only at withdrawal | Groth16 / BN254 |

*Notes.* Costs are those reported for each design and are not measured on a
common workload. The BitVM2 and BitVM3 figures are as quoted by the BABE authors,
and the BABE figure is their reduction relative to BitVM3. The last column is
constant across the generations, so none of them changes the quantum exposure of
row 3 of Table 1.

[BABE](https://eprint.iacr.org/2026/065) (Garg, Kolonelos, Sergeevitch, Sridhar
and Tse) keeps BitVM3's on-chain savings and "reduces its off-chain storage and
setup costs by three orders of magnitude", using "a witness encryption scheme for
linear pairing relations to verify Groth16 proofs" together with "a very
efficient garbled circuit for scalar multiplication on elliptic curves", which
builds on [Argo MAC](https://eprint.iacr.org/2026/049) (Eagen and Lai);
[Duty-Free Bits](https://eprint.iacr.org/2026/476) (Khambhati, Bhattacharya and
Heath) improves both encodings further. Deferred Binding, with its formal
primitive
[partial-binding witness encryption](https://github.com/GOATNetwork/bitvm-gc/blob/main/docs/partial_binding_we.tex),
lets the dynamic part of the public input (L2 state, sequencer commitments) be
bound at withdrawal rather than at garbling.

### 6.3 The relation and the security reduction

The witness encryption is keyed to the Groth16 verification equation on BN254,

```math
e(\pi_1, \pi_2) = e(\alpha, \beta) \cdot e(\mathit{vk}_x, \gamma) \cdot e(\pi_3, \delta_2)
```

so the witness that decrypts the payout secret is a valid Groth16 proof, and the
scheme's correctness guarantees that anyone holding one can decrypt. The on-chain
side is hash-based: Bitcoin script performs hash commitments, garbled-gate
unlocking and a hashlock on the payout secret, and "No pairings or target-group
arithmetic are evaluated on chain." The security analysis of partial-binding
witness encryption states the reduction directly:

```math
\mathrm{Adv}_{\mathrm{pbWE}}(\lambda) \le \mathrm{Adv}_{\mathrm{BABE}}(\lambda) + \mathrm{Adv}_{\mathrm{DLog}[\mathbb{G}_1]}(\lambda)
```

and concludes that it "stays within standard BABE assumptions plus GC-security
and Lamport one-wayness". Against a quantum adversary $`\mathrm{Adv}_{\mathrm{DLog}[\mathbb{G}_1]}`$ on BN254 goes
to 1 and $`\mathrm{Adv}_{\mathrm{BABE}}`$ rests on the same curve, so the bound becomes vacuous: the
adversary forges a Groth16 proof for a withdrawal that never occurred, decrypts
the payout secret through the scheme's own correctness, and spends the hashlocked
output, without breaking any garbling or inverting any hash.

This is the wrapper pattern in its least visible form. Witness encryption,
garbled circuits, hashlocks and Lamport commitments are post-quantum primitives,
and three of the four on-chain primitives are post-quantum; the pairing persists
in the relation being encrypted against. The garbling layer has a parameter of its
own: 128-bit wire labels under an AES-128 PRF place it at NIST post-quantum
category 1, the floor of the approved range. Where garbling gates decryption of a
payout secret rather than serving as an optimisation, the label width warrants an
explicit decision; 256-bit labels restore category-5 margin at roughly twice the
garbling cost.

### 6.4 Replacing the pairing-based verifier

Witness encryption does not transfer to a hash-based verifier. BABE encrypts
against a linear pairing relation; a STARK verifier has no pairing relation, no
target group and no short algebraic acceptance predicate, so there is nothing for
a ciphertext to be keyed to, and witness encryption for hash-based proof systems
is an open problem. Garbling does transfer: a garbled circuit requires only that
the verifier be a Boolean circuit, which a hash-based verifier is. BABE thereby
creates a tension between cost and security: it lowers the cost of verifying
Groth16 on Bitcoin, and with it the pressure to replace Groth16, whereas
replacement is the post-quantum requirement.

A hash-based verifier can reach Bitcoin by two routes.

**In script.** Bitcoin script has no multiplication and no concatenation
opcodes; multiplication is emulated, as BitVM already does at 254 bits, but a
script cannot assemble the two-child preimage a SHA-256 Merkle step hashes
without `OP_CAT` ([BIP-347](https://github.com/bitcoin/bips/blob/master/bip-0347.mediawiki),
specified but not activated). The dependency belongs to the hash rather than to
the proof system: an algebraic hash such as Poseidon2 over a 31-bit field is
field arithmetic, which script emulates, so a FRI or WHIR verifier over such a
hash needs no soft fork. Its cost is the hash: a Poseidon2 permutation is about
572 KB of script, a Merkle path costs one permutation per level, and a full
verifier at 100-bit security is several hundred megabytes of script, about 97%
of it query work. Divided into transaction-sized segments for a disprove
protocol, of which a dispute executes one, it is of the order of two thousand
segments, the same order as BitVM2's own. Lattice-based arguments avoid the
per-level hash but pay in verifier work and require changing the prover's
commitment scheme; their cost in script is unmeasured.

**Garbled.** A binary-field STARK verifier, WHIR over $`\mathrm{GF}(2^{128})`$ with Blake3,
garbled as in BitVM3, is measured in the repository's public code at
$`9.4 \times 10^7`$ non-free gates and 1.5 GB for a $`2^{18}`$-row Keccak-f trace at 104
bits of soundness, and at $`2.18 \times 10^8`$ non-free gates, 3.49 GB and 564,552 input
bits for a zkVM proof brought through four recursion levels
([`bitcoin-stark-verifier`](https://github.com/GOATNetwork/bitcoin-stark-verifier)).
The latest revision of the paper proves Ethereum mainnet block 26,206,588 the same
way and shortens the final proof further: its verifier has $`1.754 \times 10^8`$
non-free gates, about fifteen times fewer than the $`2.7 \times 10^9`$ of the
Boolean-garbled Groth16 verifier, with 2.81 GB of garbled tables and 520,832 input
bits, and publishing that input under translated Winternitz keys takes 3.93 MvB in
41 standard transactions
([Duan et al., *Toward Efficient Post-Quantum Bitcoin Bridges*](https://eprint.iacr.org/2026/2877)).
These figures rest on Plonky3, Ziren and garbling revisions that are unpublished,
and the public commits do not rebuild the level-4 figures exactly. The operator
garbles the verifier once and proves the garbling correct in place of
cut-and-choose, so one instance is stored, 2.61 GiB of garbled tables and 0.89 GiB
of input-label translation tables, against seven instances of 40.5 GiB of garbled
tables for BitVM3's garbled Groth16. Off-chain storage falls, and the
authenticated proof input becomes the dominant on-chain cost: BitVM3 publishes
Groth16's input in about 2.4 kvB, with Schnorr adaptor signatures that are not
post-quantum.
The field and the hash, more than the proof system, determine the cost of a
garbled verifier: as a Boolean circuit, a Poseidon2 permutation over a 31-bit
prime field costs about 120 Blake3 compressions, so a proof committed with an
algebraic hash over a prime field is better wrapped into a binary-field proof
than garbled directly. Ziren, the zkVM in the case study, defines exactly this
route alongside its pairing-based wrap: a binary stage over $`\mathrm{GF}(2^{128})`$ with Blake3
and a narrow recursion reduce its proof to one whose verifier is a compact
Boolean circuit ([Duan et al.](https://eprint.iacr.org/2026/2330)), and the
Ethereum-block measurement above is of that route.

A hash-based verifier is necessary for post-quantum security but not sufficient.
The same work estimates the generic quantum search scale of each component of
the measured configuration
([Duan et al., §6.1](https://github.com/GOATNetwork/bitcoin-stark-verifier/tree/main/paper)):
about 64 bits for the 128-bit garbling labels and the output hashlock, 66.7 bits
for collisions in the 200-bit Merkle digests of Ziren's recursion path, and 54.5
bits for the Lamport input keys under multi-target preimage search over 520,832
inputs. The composed soundness of the recursive WHIR proof is not instantiated,
and the proof of correct garbling, which must itself be hash-based, is not
constructed. A common target of 100 quantum bits calls for 256-bit labels, Merkle
digests of about three times the target, and at least 219 bits of preimage
entropy per input key, each paid in gates, storage or input.

Both routes are feasible without a soft fork. What remains is integration into
the dispute protocol and a choice by cost. The integration is a rebuild rather
than the removal of a wrapper, because the garbling stacks in use are organised
around the Groth16 verifier: a garbled-circuit library whose gadgets implement
BN254 field and pairing arithmetic offers nothing to a hash-based verifier, which
needs binary-field multipliers and hash gadgets, so replacing the proof system
replaces the circuit library.

## 7. Consensus keys

Consensus keys admit the least costly migration. Where the consensus stack ships
a post-quantum key type, as Cosmos SDK v0.55 does with ML-DSA-65 (section 4.3),
the work is a dependency upgrade, a key rotation and a re-tuning of block
parameters. Two threats are distinct. Forged votes in live consensus become
possible when a cryptographically relevant quantum computer exists, and not
before. Forgery of recorded history, an alternative chain assembled from archived
commit signatures, is a harvest-now, forge-later threat: blocks signed before a
migration remain forgeable after it.

A migration that avoids a network-wide switch rotates validators individually.
In the design published for the case-study L2
([GOAT Research, *Post-Quantum Consensus Keys on GOAT*](https://hackmd.io/MPLgpnyATaiFfskWDXumRQ)),
each validator keeps a permanent identity mapped to its current consensus key,
rotates with a single transaction carrying the new key and a proof of possession,
and is limited to one rotation per retention period; the validator set may remain
mixed indefinitely, and the classical key is retained as an account key rather
than combined with the new one in a hybrid signature. Activation is gated by fork
heights, and each validator then rotates at a time of its choosing.

The measured costs, in Table 7, reverse a common expectation.

**Table 7.** Cost of moving the case-study L2's consensus keys from secp256k1 to
ML-DSA-65.

| | secp256k1 | ML-DSA-65 |
| --- | ---: | ---: |
| Verification, per signature | 173 µs | 23 µs |
| Signing, per signature | 46 µs | 196 µs |
| Commit signatures per block, 20 validators | 1.3 KB | 66 KB |
| Validator public keys in state, 20 validators | 0.7 KB | 39 KB |

*Notes.* Measurements as reported in the published design. Timings depend on
implementation and hardware and are comparable within a row only. Sizes count
signature and key bytes alone; an ML-DSA-65 public key is 1,952 bytes and a
signature 3,309 bytes.

Verification becomes faster, so the migration costs bandwidth and storage rather
than computation, linearly in the validator count: at 20 validators the commit
signatures add about 585 GB per year, and at 100 about 3 TB, so block, gossip and
storage budgets must be re-tuned together with the key type. Aggregation of
post-quantum consensus signatures, as in Ethereum's recursive designs, would
remove the linear term, but no such mechanism exists in CometBFT, where two
attempts to add BLS aggregation were closed without merging. Two points of a
rotation design need deliberate treatment: the interaction between the evidence
window and the retention period, since misbehaviour under a rotated-out key must
remain attributable; and the final stage, disallowing new classical consensus
keys once rotation is complete.

## 8. The execution layer

### 8.1 Accounts

An EVM-compatible L2 inherits Ethereum's account model, and with it two findings
of a cost analysis of Ethereum's proposals
([AppliedPQC, *Post-Quantum Migration in Ethereum's Execution Layer*](https://github.com/AppliedPQC/pqc-research/issues/35)).
First, the cost of a post-quantum transaction lies in its bytes rather than its
verification: with a verification precompile, verification is a few percent of a
transaction's gas, and the signature's size sets the rest. Second, obtaining a
post-quantum key does not complete a migration. The old key retains two
independent powers, originating transactions from the address and authorising
actions through `ecrecover` in contracts, and each requires its own revocation.
Installing code at the account
([EIP-8298](https://eips.ethereum.org/EIPS/eip-8298)) brings
[EIP-3607](https://eips.ethereum.org/EIPS/eip-3607) into force and ends ECDSA
transaction origination, whereas a delegation under
[EIP-7702](https://eips.ethereum.org/EIPS/eip-7702) alone does not;
[EIP-8151](https://eips.ethereum.org/EIPS/eip-8151) restricts `ecrecover` for
such accounts, closing signature-based authorisation through immutable contracts
such as ERC-20 `permit`. Until both revocations exist, abandoning the address is
the only action that removes both powers. For an L2 the consequence is to follow
Ethereum's account semantics rather than diverge ahead of them. An execution
client forked from upstream inherits changes such as EIP-8141 and EIP-8151 only
after rebasing onto the release that ships them, so the fork's divergence sets the
earliest date at which they can reach the L2.

### 8.2 Precompiles

The EVM exposes elliptic-curve and pairing operations as consensus-level
precompiles: secp256k1 recovery, BN254 addition, multiplication and pairing,
BLS12-381 operations, KZG point evaluation and secp256r1 verification. A
precompile cannot be migrated by its users, since it is a consensus rule and its
callers are often immutable. What decides whether an exposure can be migrated is
the caller set rather than the precompile (Table 8).

**Table 8.** Migratability of the EVM's elliptic-curve and pairing precompiles,
determined by their caller sets.

| Precompile | Caller set | Migratable |
| --- | --- | --- |
| `ecrecover` | every account, gated by per-account state | yes: narrow it, as EIP-8151 does |
| KZG point evaluation | rollup contracts: bounded, known and maintained | plausibly: coordinate the set |
| BN254 and BLS12-381 pairing | every SNARK verifier deployed: unbounded and largely unmaintained | no |

*Notes.* A precompile is migratable if its exposure can be removed without
breaking a caller that cannot be changed. The rows are representative: the BN254
and BLS12-381 group operations share the caller set of the pairing row.

A precompile bound to an account identity can be narrowed conditionally on that
account's state; a stateless mathematical precompile cannot, since there is no
account whose migration status could gate it. For the latter, the levers are
additive post-quantum precompiles, which solve the forward problem only;
repricing, which breaks callers silently through exhaustion of gas; removal on a
fixed date, without precedent on Ethereum; or nothing. The question for a given
L2 is therefore whether its own verifier contracts are upgradeable. A pairing
precompile also appears on the Bitcoin side of the same bridge, through the
Groth16 wrap of section 6, so a single broken assumption compromises the bridge
from both directions and should be tracked as one dependency.

## 9. Case study: GOAT

GOAT is a Bitcoin L2 with a CometBFT and Cosmos SDK consensus layer, an EVM
execution layer, and a BitVM2-style bridge whose dispute protocol is moving to
garbled verification. Its proof system, the Ziren zkVM, is hash-based: shards and
recursion commit with Poseidon2 over the 31-bit KoalaBear field and open through
WHIR, and "every component of the compressed proof is hash-based"
([Duan et al.](https://eprint.iacr.org/2026/2330)). The bridge does not verify that
proof directly. Its node requests Ziren's terminal SNARK, a Groth16 proof over
BN254, and the garbling stack verifies Groth16 or a designated-verifier SNARK over
BN254 or the binary curve sect233k1. Table 9 maps its surfaces onto the taxonomy.

**Table 9.** The surfaces of GOAT against the taxonomy of Table 1 and the roadmap
of Table 2.

| Row | Surface | Current scheme | Quantum status | Roadmap stage | Owner |
| --- | --- | --- | --- | --- | --- |
| 1 | Settlement outputs | secp256k1 / Schnorr | broken | bounded only | Bitcoin |
| 2 | Peg-in covenant | MuSig2 N-of-N, presigned | broken | bounded; SHRINCS replacement measured off chain (section 5.1) | GOAT, within Bitcoin's output types |
| 3 | Bridge proof system | Ziren, hash-based through the compressed proof; terminal Groth16/BN254 SNARK, garbled pairing-based or designated-verifier verifier, and witness encryption | post-quantum through the compressed proof; broken at the terminal SNARK and the verifiers built on it | replacement measured end to end | GOAT, with ZKM |
| 4 | Bridge commitments | Winternitz one-time signatures | post-quantum | — | — |
| 5 | Consensus keys | secp256k1 | broken until rotated | design published | GOAT |
| 6 | Execution accounts | secp256k1 ECDSA | broken | follows Ethereum | Ethereum, inherited |
| 7 | EVM precompiles | upstream set | broken for pairing and curve precompiles | inventory | Ethereum, inherited |

*Notes.* Row numbers follow Table 1. "Broken" is conditional on a
cryptographically relevant quantum computer. "Roadmap stage" is the furthest step
of Table 2 that GOAT has reached. "Bounded only" means that no replacement
exists yet and exposure is limited by the output policy of section 5.

Three observations follow. Row 3 is hash-based on both sides of a single
pairing-based layer: the proof system below it and the Winternitz commitments
that carry values into script above it are post-quantum, and only the terminal
SNARK between them, with the garbled verifier built on it, is not. The work on
row 3 is therefore not a migration of the proof system but the removal of that
one layer, the step section 6.1 warns is easy to leave in place. Ziren already
defines the route that removes it, a binary stage and narrow recursion ending in
a garbled hash-based verifier, and the route has been measured: at
$`2.18 \times 10^8`$ non-free gates in the public code, and on an Ethereum block at
$`1.754 \times 10^8`$ non-free gates and 3.93 MvB of dispute-time input in the latest
revision of the paper ([Duan et al.](https://eprint.iacr.org/2026/2877)). The remaining work is in the
garbling stack and the dispute protocol: a hash-based proof that the single
garbling is correct, labels, digests and input keys raised to a common quantum
target (section 6.4), the presigned transaction graph, and a bridge node that
requests the binary-stage proof in place of Groth16. And the consensus keys, the only surface with a published
migration design, are also the least costly, which makes them a natural first
deployment of post-quantum cryptography in the stack even though the bridge is
the more severe exposure.

## 10. Conclusion

A Bitcoin L2's post-quantum migration is a set of migrations owned by different
parties. The L2 controls its bridge and its consensus keys and can carry both
through every stage of the roadmap; it inherits its execution layer from Ethereum;
and on its settlement outputs it can only bound exposure until Bitcoin defines a
post-quantum output type and signature. The bridge is the decisive surface. Its
post-quantum position is set not by the primitives it is built from, most of which
are already post-quantum, but by the relation those primitives carry, and
replacing that relation is feasible today under garbling at a measured cost of the
order of $`10^8`$ gates.

The analysis has three limits. One L2 has been examined in depth, so the taxonomy
rests on a single case. The hash-based verifiers are measured on proofs of
Plonky3's systems and on Ziren proofs through its binary route, whose Plonky3 and
Ziren changes are unreviewed and, for the Ethereum-block figures, unpublished, at
component security levels below a common quantum target, and not on a deployed
dispute protocol. And several designs discussed, among them BIP-360, BIP-361,
SHRINCS, Waystone, Hashstone, P2ST, Deferred Binding and the Ethereum account
proposals, are drafts whose details may change.

## 11. Appendix: post-quantum covenant options and PQSB

This appendix works through two questions raised after section 5. First, what
would it cost to replace the MuSig2 covenant key with a script that checks N
individual post-quantum signatures? Second, where does PQSB — Espresso Systems'
hash-based quantum-safe Bitcoin construction — fit against the surfaces of
Table 1?

### 11.1 N individual post-quantum signatures in script

The MuSig2 covenant key fails under quantum attack because the discrete
logarithm of the aggregated public key is recoverable, and a recovered key
signs any transaction, freeing the deposit from the presigned graph. The
replacement section 5 names is a script that checks N individual post-quantum
signatures instead of one aggregated one. This section sizes that option.

**Why the aggregated key is the problem, not the signature.** A MuSig2 key is
one public key with one private key split into shares. The shares are what
signers delete; the aggregate is what the script commits to. Under quantum
attack the aggregate's discrete logarithm falls, and with it the confinement
the whole emulation rests on. Any replacement must therefore remove the
*aggregated key* from the script, not merely swap the signature algorithm on
a single spend.

**What "N individual signatures" means.** Instead of one MuSig2 public key,
the script holds N post-quantum public keys, one per signer, and requires N
signatures — one per signer — on the same transaction. There is no aggregate,
so there is no discrete logarithm to recover; each signer's key stands alone.
The confinement property is preserved differently: the script only accepts a
spend that carries all N signatures, so no subset of signers, however
compromised, can move the deposit alone.

**The cost is size, linear in N.** Each signature is verified against its own
public key, so both signatures and keys grow with N. Three limits apply. Every
stack element, whether a witness item or a push inside the script, is capped at
520 B by consensus in both P2WSH and Tapscript (`MAX_SCRIPT_ELEMENT_SIZE`). A
P2WSH witness script is capped at 10,000 B by consensus (`MAX_SCRIPT_SIZE`)
and at 3,600 B by relay policy; Tapscript has no script-size limit of its own.
A transaction has no size limit beyond the block's: a block holds 4M weight
units, and a standard transaction at most 400,000. Taking the standardised
schemes:

| Scheme | Signature size | Public key size | N=4 signer set | N=7 signer set |
| --- | ---: | ---: | ---: | ---: |
| ML-DSA-65 (FIPS 204) | 3,309 B | 1,952 B | ~21 KB | ~37 KB |
| SLH-DSA-SHAKE-128s (FIPS 205) | 7,856 B | 32 B | ~32 KB | ~55 KB |
| SLH-DSA-SHAKE-256f (FIPS 205) | 49,856 B | 64 B | ~200 KB | ~350 KB |
| Falcon-512 (FN-DSA, pending) | 666 B | 897 B | ~6 KB | ~11 KB |
| SHRINCS stateful, balanced d=8 | 660 B | 48 B | ~2.8 KB | ~5.0 KB |
| SHRINCS stateless fallback | 5,777 B | 48 B | ~23 KB | ~41 KB |

*Notes.* Sizes from the PQShield NIST Signatures Zoo (2026-12-02); SHRINCS
sizes from the draft and shrincs-rs (section 5.1). The N-signer
column sums signature plus public key bytes for each signer; the script itself
adds overhead per check. Every signature in the table exceeds the 520 B element
limit, Falcon-512 included, and so do the ML-DSA-65 and Falcon public keys. None
of these schemes can be checked in today's Script at any N. The N-signature
option needs new script rules that lift the element limit. The drafts of section
4.1 that state a limit set it at 6,000 or 10,000 bytes, which fits every signature in
the table except those of SLH-DSA-SHAKE-256f and, at 6,000, SLH-DSA-SHAKE-128s; of
these schemes, Waystone, Hashstone and Hashcover add only SHRINCS. Witness bytes cost one weight unit each, so the SLH-DSA-256f set at
N=7 (~350 KB) would take most of a standard transaction's 400,000 WU. Falcon is
the most compact but is not yet a standard and its floating-point sampling is
hard to make constant-time.

**The presignature graph.** Section 5's emulation presigns a *graph* of
transactions: the deposit may be spent along many paths, and the graph is what
confines it. An earlier version of this section held that N individual
signatures cannot presign a graph. They can. Each signer signs every
transaction of the graph with its own key and deletes the key, and a spend
carries the N presigned signatures. Confinement then rests, as with MuSig2, on
one honest deletion. Aggregation never made the graph binding; it only made the
spend small. A stateful scheme spends one signature of its budget per graph
transaction, which SHRINCS's stateful trees provide (section 5.1).

**What this option buys.** It removes the discrete-logarithm exposure from the
covenant key. A quantum adversary who recovers one signer's key cannot sign
for the others, so the deposit stays confined to the N-of-N rule and to the
presigned graph. It costs witness size linear in N, and it needs script rules that
lift the 520 B element limit, as the drafts of section 4.1 do. Given those, the cost is
manageable for a small signer set with SHRINCS, ML-DSA or Falcon; for large
signer sets or SLH-DSA-256f, it is not.

### 11.2 PQSB against the surfaces of Table 1

PQSB (Practical Quantum Safe Bitcoin, Espresso Systems, December 2026) is a
hash-based quantum-safe Bitcoin construction. It is an *introspection
signature*: a one-time signature scheme plus a puzzle predicate that is the
verifier's only access to the message, verified through ECDSA checks in Script
without a protocol change. Mapping it onto Table 1:

| Row | Surface | PQSB fit | Why |
| --- | --- | --- | --- |
| 1 | Settlement outputs | **No** | PQSB is a spend mechanism, not an output type. It does not define a new Bitcoin output; it locks funds into a P2WSH script that PQSB can spend. The exposure of row 1 is the output type itself. |
| 2 | Peg-in covenant (MuSig2 N-of-N) | **No** | PQSB is one-time and per-lock. It has no aggregation and no threshold construction. The covenant key is an aggregated multi-signature with share deletion; PQSB cannot replace it. A covenant needs a graph presignature or a covenant opcode, not a per-transaction signature. |
| 3 | Bridge proof system | **No** | PQSB is a signature scheme; the proof system's exposure is the BN254 pairing relation. Different problem. |
| 4 | Bridge commitments (Winternitz) | **Redundant** | Already hash-based and already post-quantum. PQSB adds nothing. |
| 5 | Consensus keys | **Partial** | PQSB could quantum-safe individual validator *spends* if the consensus layer accepted it, but consensus keys are rotated and aggregated, not spent one-time. PQSB's one-time model does not fit validator key rotation. |
| 6 | Execution accounts | **No** | Accounts follow Ethereum's migration path, not Bitcoin script. |
| 7 | EVM precompiles | **No** | Precompiles are consensus rules; PQSB is a Bitcoin script construction. |

**Where PQSB does fit.** PQSB is a *transaction-level* quantum-safe spend tool.
It is useful for:

- **Individual attestations or peg-out transactions** that a bridge operator
  signs one-off, not as part of a presigned graph. Each is a single spend under
  a single key, which is exactly PQSB's model.
- **Bonding and slashing transactions** in a BitVM dispute protocol, where a
  party posts a bond or claims a slash as a one-time spend.
- **Transition-period protection** for coins that must move before a protocol-
  level post-quantum signature exists, which is Espresso's own framing.

**Where PQSB does not fit.** Anything that requires aggregation, threshold
signing, key rotation, or a graph presignature. PQSB is one-time, per-lock,
and has no multisig or threshold construction. The paper is explicit: "The key
pair is used for at most one signing request," and the repository warns each
lock is single-use.

**The structural point.** PQSB's security comes from hash commitments and a
search bound, not from a share-deletion or aggregation mechanism. The MuSig2
covenant's confinement property lives in the *key management* — signers delete
shares, the aggregate becomes unrecoverable — not in any single signature.
Bolt-ing a one-time hash signature onto a covenant key does not fix a
structural problem. PQSB is a bridge for the waiting period before a
protocol-level fix, not a replacement for the covenant mechanism itself.

### 11.3 The covenant opcode remains the clean answer

Section 5 names the cleanest option: a native covenant opcode such as
`OP_CHECKTEMPLATEVERIFY` (BIP-119) enforces the transaction graph without a
signing key, and so without the exposure, wherever the graph can be expressed
as templates. This removes the covenant key from the equation entirely. The
N-signature script of section 11.1 and PQSB of section 11.2 are both workarounds
for the absence of that opcode; neither removes the need for it. A covenant
opcode is a protocol change, and like BIP-360 and BIP-361 it is on the base
layer's timeline, not the L2's.

### References

**Base layers**

- BIP-360, *Pay-to-Merkle-Root (P2MR)* — <https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki>
- BIP-361, *Post Quantum Migration and Legacy Signature Sunset* — <https://github.com/bitcoin/bips/blob/master/bip-0361.mediawiki>
- BIP-347, *OP_CAT in Tapscript* — <https://github.com/bitcoin/bips/blob/master/bip-0347.mediawiki>
- conduition et al., *Handling PQ signatures on the stack*, Delving Bitcoin, 2026-11-27 — <https://delvingbitcoin.org/t/handling-pq-signatures-on-the-stack/3128>
- Bitcoin Core, script and policy size limits — <https://github.com/bitcoin/bitcoin/blob/master/src/script/script.h>, <https://github.com/bitcoin/bitcoin/blob/master/src/policy/policy.h>
- SHRINCS Working Group, *SHRINCS: an efficient hash-based signature scheme for Bitcoin (first draft)*, bitcoin-dev, 2026-08-27 — <https://groups.google.com/g/bitcoindev/c/HbVboXIFiG8>, <https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md>
- P. Wuille, *Waystone: Bitcoin cryptography upgrade proposal*, Delving Bitcoin, 2026-12-17 — <https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789>
- J. O'Beirne, *Hashstone: Hashcover + P-521*, Delving Bitcoin, 2026-12-19 — <https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835>; B. Black, E. Voskuil, J. O'Beirne, *Tapscript Leaf Version 0xc2: SHRINCS & P-521 Keys* (draft BIP) — <https://github.com/bitcoin-hashstone/bips/pull/4>
- J. O'Beirne, *Hashcover*, Delving Bitcoin, 2026-12-11 — <https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559>
- M. Orlovsky, G. Zucco, *Pay-to-script tree (P2ST) outputs: consensus layer* (draft BIP), Delving Bitcoin, 2026-12-11 — <https://delvingbitcoin.org/t/3552>; M. Orlovsky, *Golditree*, 2026-12-14 — <https://delvingbitcoin.org/t/3663>
- conduition, E. Heilman, M. Kudinov, notmike, *CHECKSIG Multiplexer* (draft BIP) — <https://github.com/pqc-workgroup/CHECKSIGMUX>
- P. Gerhart, *Distributed SHRINCS signing with Fantastic Four* — <https://github.com/pGerhart/SHRINCS-MPC>
- D. Boneh et al., *PRAWNS: Threshold Hash-Based Signatures from Threshold PRFs*, IACR ePrint 2026/2142 — <https://eprint.iacr.org/2026/2142>
- AppliedPQC, *shrincs-rs*, a SHRINCS reference implementation — <https://github.com/AppliedPQC/shrincs-rs>
- O. Osuntokun, *Exploring P-521 for Bitcoin: BIP-32, Schnorr and MuSig2*, Delving Bitcoin, 2026-12-16 — <https://delvingbitcoin.org/t/exploring-p-521-for-bitcoin-bip-32-schnorr-and-musig2/3723>; *libp521* — <https://github.com/Roasbeef/libp521>
- GOAT Network, *MuSig2-P521*, MuSig2 on P-521 — <https://github.com/GOATNetwork/MuSig2-P521>
- AntoineP et al., *Design for a Bitcoin cryptography upgrade*, Delving Bitcoin, December 2026 — <https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338>
- Espresso Systems, *Practical Quantum Safe Bitcoin (PQSB)*, December 2026 — <https://github.com/EspressoSystems/PQSB>
- NIST, FIPS 204 (ML-DSA) and FIPS 205 (SLH-DSA) — <https://csrc.nist.gov/pubs/fips/204/final>, <https://csrc.nist.gov/pubs/fips/205/final>
- Post-Quantum Ethereum — <https://pq.ethereum.org/>
- `leanEthereum/leanVM` and `leanEthereum/leanSig` — <https://github.com/leanEthereum/leanVM>, <https://github.com/leanEthereum/leanSig>
- Cosmos SDK, `UPGRADING.md`, and PR #26436 (ML-DSA-65 consensus keys) — <https://github.com/cosmos/cosmos-sdk/blob/main/UPGRADING.md>, <https://github.com/cosmos/cosmos-sdk/pull/26436>
- CometBFT issue #3455 and PRs #3632 and #4763, BLS signature aggregation — <https://github.com/cometbft/cometbft/issues/3455>, <https://github.com/cometbft/cometbft/pull/3632>, <https://github.com/cometbft/cometbft/pull/4763>

**Migration framework**

- NIST CSWP 39-upd1, *Considerations for Achieving Cryptographic Agility* — <https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final>

**Bridge proof systems**

- R. Linus et al., *BitVM3: Efficient Bitcoin Bridges via Garbled Circuits* — <https://eprint.iacr.org/2026/933>
- S. Garg, D. Kolonelos, M. Sergeevitch, S. Sridhar, D. Tse, *BABE: Verifying Proofs on Bitcoin Made 1000x Cheaper* — <https://eprint.iacr.org/2026/065>
- L. Eagen, Y. T. Lai, *Argo MAC: Garbling with Elliptic Curve MACs* — <https://eprint.iacr.org/2026/049>
- N. Khambhati, A. Bhattacharya, D. Heath, *Duty-Free Bits: Projectivizing Garbling Schemes* — <https://eprint.iacr.org/2026/476>
- GOAT Research, *Deferred Binding: Extending BABE for Dynamic Public Inputs in GOAT BitVM3* — <https://hackmd.io/@goatresearch/HkKp2g1Zfl>
- GOAT, *Partial-Binding Witness Encryption over Groth16* — <https://github.com/GOATNetwork/bitvm-gc/blob/main/docs/partial_binding_we.tex>
- S. Duan, J. Yin, B. Hou, V. Pham, E. Zhu, M. Guo, *Ziren: Succinct Arguments for MIPS32 Execution*, Cryptology ePrint Archive 2026/2330 — <https://eprint.iacr.org/2026/2330>
- S. Duan, V. Pham, B. Hou, E. Zhu, J. Yin, *Toward Efficient Post-Quantum Bitcoin Bridges*, Cryptology ePrint Archive 2026/2877 — <https://eprint.iacr.org/2026/2877>
- `GOATNetwork/bitcoin-stark-verifier`, the latest revision of that paper and the measured verifiers in script and garbled — <https://github.com/GOATNetwork/bitcoin-stark-verifier/tree/main/paper>, <https://github.com/GOATNetwork/bitcoin-stark-verifier>

**Consensus and execution layers**

- GOAT Research, *Post-Quantum Consensus Keys on GOAT* — <https://hackmd.io/MPLgpnyATaiFfskWDXumRQ>
- AppliedPQC, *Post-Quantum Migration in Ethereum's Execution Layer: The Full Picture* — <https://github.com/AppliedPQC/pqc-research/issues/35>
- EIP-3607, EIP-7702, EIP-7885, EIP-8141, EIP-8151 and EIP-8298 — <https://eips.ethereum.org/EIPS/eip-3607>, <https://eips.ethereum.org/EIPS/eip-7702>, <https://eips.ethereum.org/EIPS/eip-7885>, <https://eips.ethereum.org/EIPS/eip-8141>, <https://eips.ethereum.org/EIPS/eip-8151>, <https://eips.ethereum.org/EIPS/eip-8298>
