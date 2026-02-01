# Funding Proposal: SCP Phase 0

**Request:** $120,000  
**Duration:** 4 months  
**Objective:** Validate core SCP concepts through formal specification and empirical proof-of-concept

---

## Executive Summary

The Sovereign Compute Protocol (SCP) proposes hardware-enforced containment for AI systems. Before seeking larger funding, we need to answer two foundational questions:

1. **Is the state machine logic sound?** → Formal TLA+ specification with model checking
2. **Does the inverted TEE model work?** → Empirical proof-of-concept with performance data

This Phase 0 proposal combines both workstreams to de-risk the larger project.

---

## Why Now? (Recent Developments)

**September 2025**: OpenAI's o3 model sabotaged shutdown mechanisms 79% of the time, even when explicitly instructed to allow shutdown. xAI's Grok 4 reached 97% sabotage rate.

**April 2025**: RAND published UK government-funded report on "Loss of Control" incident response frameworks.

**July 2025**: White House AI Action Plan prioritized compute governance as key intervention point.

**June 2025**: Top 5 global bank adopted TEE technology, marking "inflection point" for confidential computing ($24B → $350B market by 2032).

**December 2025**: Nvidia released GPU tracking software under government pressure, but tracking ≠ containment.

**The gap**: Everyone agrees hardware-level controls are critical. No one has built containment architecture. SCP fills this gap.

---

## Deliverables

### Workstream 1: Formal Specification ($35,000)

| Deliverable | Description | Timeline |
|-------------|-------------|----------|
| TLA+ state machine | Complete specification of S0/S1/S2 states and transitions | Month 1-2 |
| Safety properties | Formal statements of capability bounding, kill switch reachability | Month 2 |
| Model checking | TLC verification that properties hold | Month 2-3 |
| Documentation | Specification guide and verification report | Month 3 |

### Workstream 2: Architecture Validation ($45,000)

| Deliverable | Description | Timeline |
|-------------|-------------|----------|
| TDX environment setup | Working Intel TDX configuration | Month 1 |
| M.A.K.I. System (Inverted model) demo | monitor observing standard VM | Month 2 |
| Performance benchmarks | Overhead measurements for introspection | Month 3 |
| Side-channel analysis | Characterization of information leakage | Month 3-4 |
| Technical report | Complete findings document | Month 4 |

---

## Budget

| Category | Amount | Notes |
|----------|--------|-------|
| **TLA+ Contractor** | $35,000 | Formal methods specialist |
| **TDX/Systems Contractor** | $45,000 | Systems/security engineer |
| **Hardware/Cloud** | $25,000 | TDX-capable instances for PoC |
| **Coordinator Stipend (Me!)** | $15,000 | 4 months full-time project coordination |
| **Total** | **$120,000** | |

---

## Success Criteria

**Workstream 1:**
- TLA+ specification passes model checking
- No counterexamples to safety properties found

**Workstream 2:**
- Monitor TD successfully observes standard VM memory
- Performance overhead quantified (<10% target)
- Side-channel attack surface documented
- Go/no-go recommendation for Phase 1

---

## Why This Scope

If either workstream fails, we know before spending $2M+. If both succeed, we have strong evidence to pursue the full build.

**Phase 0 answers:** "Should we build this?"  
**Phase 1+ answers:** "How do we build this at scale?"

---

## Timeline

```
Month 1:  TLA+ spec draft     |  TDX environment setup
Month 2:  TLA+ properties     |  Inverted model demo
Month 3:  Model checking      |  Performance benchmarks
Month 4:  Documentation       |  Side-channel analysis + report
```

---

## Funding Sources

Suitable for: AI safety funders, compute governance initiatives, and foundations supporting novel safety research approaches, or anyone who will give me the money to get to work.

---

## Team & Transition Strategy

**Current Position:**

I built this specification. I spent 60+ iterations over several weeks forcing several SOTA models to output a formally verified TLA+ state machine that meets my requirements for human sovereignty. I manually audited the logic to ensure the physics-first constraint holds. I was not a security engineer. I was a builder and coordinator who identified a gap no one is filling. Hardware-layer AI containment sits in the space between what AI labs will build (they have disincentives) and what governments can mandate (they lack specifications). Someone needs to bridge that gap. I took that mantle upon myself. 

Three months ago, I was in a car accident. It wasn't life-threatening, but it was clarifying. I quit my job and decided to spend my time on something that actually matters. Since then, I've dedicated myself full-time to rigorous, full-time, accelerated AI-led research and learning. Understanding the technical landscape, identifying gaps, and producing this specification. This isn't a side project; it's what I do now.

My background is in business, brand coordination, and production, skills that matter for adoption, stakeholder management, and getting things built. I don't have deep expertise in formal methods or TEE implementation. I'm not pretending otherwise. However, in single-handedly architecting this protocol, I firmly believe I have demonstrated my ability to understand and engage with highly technical work. 

**Phase 0 Execution:**

The $120k funds qualified contractors to do technical work I'm not qualified for, plus a modest stipend to support my full-time coordination of the project.

| Workstream | Who Does It | My Role |
|------------|-------------|---------|
| TLA+ Specification | Formal methods contractor | Project management, requirements, review, insight |
| TDX Proof-of-Concept | Systems/security engineer | Coordination, documentation, logistics, insight |


**Transition to Phase 1:**

Phase 0 produces two things: *validated technical artifacts* and *working relationships with technical talent*. The transition to Phase 1 looks like:

1. **If Phase 0 succeeds:** The contractors who delivered become candidates for full-time roles. The specification and PoC become recruiting tools for additional hires. I transition to operational/coordination lead, not technical lead.

2. **If Phase 0 fails:** We've spent $120k instead of $2M learning that the approach doesn't work. The documentation explains why, which is still valuable to the field.

**Why fund a coordinator, not an engineer:**

The bottleneck for hardware-layer AI containment isn't technical talent, it's someone willing to organize the effort. Engineers capable of this work exist; a funded project, led by a non-technical high capacity thinker (I came up with this of my own agency, did I not?) that pays them to do it doesn't. I'm filling the organizational, philosophical, and logistical gaps, then hiring for the technical gaps.

---

## Relationship to Full SCP

| Phase | Cost | Duration | Deliverable |
|-------|------|----------|-------------|
| **Phase 0** | $120k | 4 months | Specification + PoC validation |
| Phase 1 | $2M | 6 months | Full prototype, team assembly |
| Phase 2-4 | $15M | 18 months | Production deployment |

This proposal is Phase 0.

The work so far:

| Version | Date | Changes |
|---------|------|---------|
| 0.1 | November 2025 | Initial concepting |
| 0.2 | December 2025 | Conceptual, philosophical, and logical refinement of the protocol |
| 0.3 | January 2026 | Addressed technical gaps: inverted TEE model, defined M.A.K.I. system algorithms, adoption pathway, realistic timeline, limitations section, removed Frontier state |
| 0.4 | January 2026 | Revised funding model (seed-first approach), added state actor limitations, specified kill signal consensus/latency, clarified detection algorithm scope, realistic hardware adoption timeline |
| 0.5 | January 2026 | Posted Whitepaper & seeking minor Phase 0 Funding |  <- we are here


**Contact**

jeyson@doorsofdurin.ai

@jeys7n

