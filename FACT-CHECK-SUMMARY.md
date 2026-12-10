# Applied Quantum PQC Migration Framework v3.0 - Fact-Checking Summary

**Date**: 2026-12-10  
**Document**: `global-pqc-migration-costs.md`  
**Framework Source**: [Applied Quantum PQC Migration Framework v3.0](https://pqcframework.org/wp-content/uploads/2026/09/The-Applied-Quantum-PQC-Migration-Framework-Universal-v3.0.pdf) (Marin Ivezic, September 2026, 297 pages)

---

## Fact-Checking Completed

### Section 2.6.1: Core Principle - Two Parallel Tracks (NOT Serial List)

**Claim**: "早期框架把'密钥交换 → 签名 → 静态数据'作为单一优先级列表。**v3.0 废除了这种串行化**"

**Correction**: Changed to "**v2.1 废除了这种串行化**（v3.0 延续）"

**Framework Evidence** (pages 99-100):
> "Sequencing operates within the Two-Track Migration Model defined in Phase 5: Track A (key exchange and confidentiality) and Track B (signatures, PKI, and authentication) run as parallel workstreams, not as a serial list. **Earlier versions of this framework presented key exchange, then signatures, then data at rest as a single priority order; v2.1 retires that serialization**, because treating signatures as second in line systematically delays the migrations with the longest lead times."

**Status**: ✅ Corrected and verified

---

### Section 2.6.4: Five-Phase Roadmap (2026–2035)

**Claim**: The five-phase roadmap (发现 → 优先排序 → 混合密钥交换 → 签名和 PKI → 完成) cites Secria/ArcQubit/NCSC/OMB M-26-15 as sources.

**Issue**: This table is **NOT** from the Applied Quantum Framework. The framework uses a different Year 1-5 structure in Activity 4.2.

**Correction**: Added clarification note and included the framework's actual Year 1-5 roadmap for comparison:

| Year | Focus | Key Milestones |
|------|-------|----------------|
| Year 1 | Foundation | Crypto-BOM v1; 2–4 hybrid pilots (TLS, VPN); vendor commitments; policy updates; team training |
| Year 2 | Tier-1 Rollout | All Tier-1 internet-facing endpoints on hybrid/PQC; PKI key-lifetime reductions; dual-sign pilots for code signing |
| Year 3 | Bulk Migration | Tier-2 systems migrated; internal east-west traffic hybrid-enabled; HSM firmware upgrades |
| Year 4 | Long Tail & OT | Tier-3/4 systems addressed; OT gateway protections; embedded device migration or containment |
| Year 5 | Hardening & Agility | Eliminate compensating controls; achieve crypto-agility; transition from hybrid to PQC-only |

**Framework Evidence**: Activity 4.2, pages 109-110

**Status**: ✅ Clarified and verified

---

### Section 2.6.5: Discovery Priority Tiers

**Claim**: Priority A/B/C tiers with "20–30% 的发现努力 → 70–80% 的风险覆盖"

**Framework Evidence** (Activity 1.0 Step 3, page 49):
> "Discovery Priority A: Internet-exposed + handles long-lived secrecy data or trust anchors → Discover these first (target: 30–60 days)"
> "Discovery Priority B: Internal Tier-1 systems with significant data sensitivity → Discover next (target: 60–120 days)"
> "Discovery Priority C: Everything else → Discover on an ongoing basis (target: 6–12 months)"
> "**This approach delivers 70–80% of risk coverage with 20–30% of total discovery effort.**"

**Status**: ✅ Verified - matches framework exactly

---

### Section 2.6.6: Typical Migration Sequence

**Claim**: Serial migration sequence (TLS → VPN → PKI → Code Signing → SSH → Internal TLS → Embedded)

**Issue**: This table presents a **serial sequence**, but the framework's Two-Track Migration Model requires Track A and Track B to run as **parallel workstreams**, not serially.

**Correction**: Added important note explaining the conflict:

> **重要说明**：此表呈现为**串行顺序**，但 Applied Quantum Framework 的 Two-Track Migration Model 明确指出：**Track A（密钥交换）和 Track B（签名/PKI）必须作为并行工作流运行，不是串行列表**。

**Framework Evidence** (pages 99-100, 132):
> "Earlier versions of this framework presented key exchange, then signatures, then data at rest as a single priority order; v2.1 retires that serialization..."
> "For most enterprises, the recommended approach is: start Track A immediately with hybrid key exchange on Tier-1 data-in-transit channels. **Launch Track B within 90 days**..."

**Correct Understanding**:
- **Track A internal**: Sequence by exposure (internet TLS/VPN → internal east-west → application-embedded)
- **Track B internal**: Sequence by trust-anchor longevity and lead time (code/firmware signing → CA modernization → end-entity)
- **Between Track A and Track B**: Parallel launch, Track B should start within 90 days

**Status**: ✅ Clarified and verified

---

### Section 2.6.8: HSM Procurement Timeline

**Claim**: "HSM 采购周期是 12–24 个月"

**Correction**: Framework states 6-12 months (page 156) and 12-18 months if deferred (page 168).

**Framework Evidence**:
- Page 156: "HSM procurement alone can take **6–12 months** from order to deployment, and root CA ceremonies require extensive planning."
- Page 168: "Organizations that wait until Year 3 to discover their HSMs don't support PQC key types face **12–18 month delays** for procurement, delivery, and deployment."

**Correction**: Updated to cite framework's actual figures with page references.

**Status**: ✅ Corrected and verified

---

## Key Findings

### What Was Verified ✅

1. **Two-Track Model**: Correctly identified as the core framework structure (v2.0+), replacing the serial list approach
2. **Discovery Priority Tiers**: A/B/C tiers match framework Activity 1.0 Step 3 exactly, including the 70-80% risk coverage claim
3. **Track A/B Internal Sequencing**: Correctly documented (exposure-based for Track A, trust-anchor longevity for Track B)
4. **Parallel Execution**: Track A and Track B must run as parallel workstreams, not serially
5. **Symmetric Encryption**: Framework confirms AES-256 and SHA-2/SHA-3 remain quantum-resistant (no migration needed)

### What Was Corrected 🔧

1. **Version attribution**: v2.1 (not v3.0) retired the serialization
2. **Five-phase roadmap**: Clarified that it cites external sources, not the framework directly; added framework's actual Year 1-5 structure
3. **Serial migration sequence**: Added note explaining conflict with framework's parallel track model
4. **HSM procurement timeline**: Corrected from 12-24 months to 6-12 months (framework's figure)

### What Remains Unverified ⚠️

The following claims in the document cite **external sources** (not the Applied Quantum Framework) and were not fact-checked against the framework:

- Section 1.1: Government budgets (GAO, BCG estimates)
- Section 2.1: Industry estimates (BCG $12B/$25B, McKinsey, etc.)
- Section 2.2: Enterprise budget percentages
- Section 3: PQC market size estimates
- Section 4: Overall cybersecurity budget context
- Section 5: China's special path
- Sections citing: Keyfactor, Sectigo, QuantumGate, NCSC, NIST, CNSA 2.0, OMB M-26-15

These sources were fact-checked in earlier iterations (see commit history) but are outside the scope of this framework-specific fact-check.

---

## Commits

1. **96ffcbd**: Fact-check migration sequencing sections against Applied Quantum Framework v3.0
   - Corrected v2.1/v3.0 attribution
   - Added framework's Year 1-5 roadmap for comparison
   - Added fact-check notes for A/B/C tiers
   - Added note about parallel track model vs serial sequence

2. **27c3f9e**: Correct HSM procurement timeline: 6-12 months per framework, not 12-24
   - Updated with framework's actual figures and page references

---

## Framework Structure Reference

The Applied Quantum PQC Migration Framework v3.0 has:

- **8 Phases** (Phase 0-7) plus Migration Verification & Program Closure
- **7 Program Foundations** (maturity model, metrics, crypto-agility, regulatory alignment, skills, SOC, GRC)
- **Two-Track Migration Model**: Track A (confidentiality/key exchange) and Track B (integrity/authentication/signatures)
- **Year 1-5 Roadmap** (Activity 4.2): Foundation → Tier-1 Rollout → Bulk Migration → Long Tail & OT → Hardening & Agility

**Key Dates**:
- NIST IR 8547: Final published October 27, 2026 (after framework's September 2026 edition)
- Executive Order 14412: HVA key establishment by Dec 31, 2030; signatures by Dec 31, 2031
- OMB M-26-15: Plans due Oct 22, 2026; key establishment through 2030; signatures 2031; full migration 2035
- CNSA 2.0: New NSS acquisitions compliant from Jan 1, 2027; phase-out Dec 31, 2030; algorithms mandated Dec 31, 2031

---

## Conclusion

The `global-pqc-migration-costs.md` document has been fact-checked against the Applied Quantum PQC Migration Framework v3.0 for all sections that cite the framework directly. Key corrections:

1. **Version attribution**: v2.1 (not v3.0) retired the serialization
2. **Roadmap structure**: Clarified external sources vs framework's Year 1-5 model
3. **Parallel tracks**: Emphasized Track A/B parallel execution, not serial sequence
4. **HSM timeline**: Corrected to framework's 6-12 month figure

All claims citing the framework are now verified with page references. Claims citing external sources (government budgets, market estimates, vendor surveys) were fact-checked in earlier iterations and remain unchanged.

**Status**: ✅ Fact-checking complete