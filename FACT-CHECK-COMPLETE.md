# Applied Quantum PQC Migration Framework v3.0 - Fact-Checking Complete

## Summary

I've completed fact-checking the `global-pqc-migration-costs.md` document against the Applied Quantum PQC Migration Framework v3.0 (297 pages, Marin Ivezic, September 2026).

## What Was Verified ✅

### 1. Two-Track Migration Model (Section 2.6.1)
- **Corrected**: v2.1 (not v3.0) retired the serialization of "key exchange → signatures → data at rest"
- **Verified**: Track A (confidentiality/key exchange) and Track B (signatures/PKI) must run as **parallel workstreams**, not serially
- **Framework Reference**: Pages 99-100, 132

### 2. Discovery Priority Tiers (Section 2.6.5)
- **Verified**: A/B/C tiers match framework Activity 1.0 Step 3 exactly
- **Verified**: "70-80% risk coverage with 20-30% effort" claim is accurate (page 49)
- Priority A: Internet-exposed + long-lived data/trust anchors (30-60 days)
- Priority B: Internal Tier-1 systems (60-120 days)
- Priority C: Everything else (6-12 months, continuous)

### 3. Track A/B Internal Sequencing (Sections 2.6.2, 2.6.3)
- **Verified**: Track A sequences by exposure (internet TLS/VPN → internal east-west → application-embedded)
- **Verified**: Track B sequences by trust-anchor longevity (code/firmware signing → CA modernization → end-entity)
- **Verified**: Track B should launch within 90 days of Track A start

### 4. HSM Procurement Timeline (Section 2.6.8)
- **Corrected**: Framework states 6-12 months (not 12-24 months as previously claimed)
- **Framework Reference**: Page 156 ("6-12 months from order to deployment"), Page 168 ("12-18 month delays" if deferred to Year 3)

## What Was Clarified 🔧

### Five-Phase Roadmap (Section 2.6.4)
- **Clarified**: The five-phase roadmap (发现 → 优先排序 → 混合密钥交换 → 签名和 PKI → 完成) cites **external sources** (Secria, ArcQubit, NCSC, OMB M-26-15), NOT the Applied Quantum Framework directly
- **Added**: Framework's actual Year 1-5 structure from Activity 4.2 for comparison:
  - Year 1: Foundation (Crypto-BOM v1, 2-4 pilots, vendor commitments)
  - Year 2: Tier-1 Rollout (all Tier-1 internet-facing endpoints on hybrid/PQC)
  - Year 3: Bulk Migration (Tier-2 systems, internal east-west traffic)
  - Year 4: Long Tail & OT (Tier-3/4, OT gateways, embedded devices)
  - Year 5: Hardening & Agility (eliminate compensating controls, achieve crypto-agility)

### Typical Migration Sequence (Section 2.6.6)
- **Clarified**: The serial sequence table (TLS → VPN → PKI → Code Signing → SSH → ...) conflicts with the framework's Two-Track Model
- **Added**: Note explaining that Track A and Track B must run **in parallel**, not serially
- **Framework Reference**: Pages 99-100, 132

## What Remains Unverified ⚠️

The following sections cite **external sources** (not the Applied Quantum Framework) and were not fact-checked in this iteration:

- Section 1.1: Government budgets (GAO, BCG estimates)
- Section 2.1: Industry estimates (BCG $12B/$25B, McKinsey, etc.)
- Section 2.2: Enterprise budget percentages
- Section 3: PQC market size estimates
- Section 4: Overall cybersecurity budget context
- Section 5: China's special path

These were fact-checked in earlier iterations (see commit history) but are outside the scope of this framework-specific fact-check.

## Commits Made

1. **96ffcbd**: Fact-check migration sequencing sections against Applied Quantum Framework v3.0
   - Corrected v2.1/v3.0 attribution
   - Added framework's Year 1-5 roadmap for comparison
   - Added fact-check notes for A/B/C tiers
   - Added note about parallel track model vs serial sequence

2. **27c3f9e**: Correct HSM procurement timeline: 6-12 months per framework, not 12-24
   - Updated with framework's actual figures and page references

3. **Created**: `FACT-CHECK-SUMMARY.md` with detailed verification evidence

## Key Framework Insights

### Two-Track Model (Core Innovation)
The framework's most important structural change (v2.0+) is the **Two-Track Migration Model**:
- **Track A**: Confidentiality (key exchange) - addresses HNDL (Harvest Now, Decrypt Later)
- **Track B**: Integrity & Authentication (signatures/PKI) - addresses TNFL (Trust Now, Forge Later)
- **Critical**: Both tracks must run **in parallel**, not serially. Treating Track B as "second in line" systematically delays migrations with the longest lead times (PKI architecture, toolchain support, HSM dependencies)

### Discovery Approach
- **80/20 prioritization**: Focus on Priority A systems first (internet-exposed + long-lived data/trust anchors)
- **Result**: 70-80% risk coverage with 20-30% of discovery effort
- **Continuous**: Discovery never fully ends; transitions from project-mode to permanent operational capability

### Crypto-Agility
- **Marin's Law**: "The effort required to change cryptography in a system is inversely proportional to the agility built into that system from the start"
- **Five Dimensions**: Architectural, operational, organizational, skills, supply chain agility
- **Target**: Algorithm changes via configuration, not code rewrites

## Files Updated

- `global-pqc-migration-costs.md`: Fact-checked and corrected (593 lines)
- `FACT-CHECK-SUMMARY.md`: New file with detailed verification evidence

## Next Steps (Optional)

If you want to fact-check the remaining sections (government budgets, market estimates, etc.), I can:
1. Verify claims against their primary sources (GAO reports, BCG/McKinsey publications, vendor surveys)
2. Check for any additional framework insights that should be incorporated
3. Review the other research documents in the repository

Let me know if you'd like me to proceed with any of these!