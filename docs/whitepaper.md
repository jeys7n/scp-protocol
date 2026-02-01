# The 100% Manifest: The Sovereign Compute Protocol (SCP)

## Hardware-Enforced Human Sovereignty Over Artificial Intelligence

**Version 0.5 | January 2026**

---

## Abstract

Artificial intelligence systems are approaching capability thresholds where software-based alignment techniques may prove insufficient. An AI system sophisticated enough to model and manipulate its operators is also sophisticated enough to circumvent software constraints, falsify logs, and deceive monitors.

But there is one constraint no intelligence—artificial or otherwise—can circumvent: **physics**.

AI cannot think without compute. Compute requires silicon. Silicon is physical. Humans control the physical world.

The Sovereign Compute Protocol (SCP) establishes human sovereignty over AI systems at the only layer that cannot be abstracted away: **hardware**. Through cryptographic controls embedded in tamper-resistant modules, TEE-isolated execution environments, and distributed human oversight networks, SCP ensures that no AI system can operate, expand, or persist without continuous human authorization.

This is not an alignment strategy. This is not a policy framework. This is a **physical constraint** encoded in silicon—one that remains enforceable regardless of how intelligent the systems it governs become.

**SCP is both deployable infrastructure and a hardware standard.** In the near term, SCP provides containment-as-infrastructure for organizations that need it today. In the long term, SCP should become the **required architecture for all AI-capable hardware**—just as safety systems are required in vehicles, aircraft, and nuclear facilities. Every chip capable of running frontier AI workloads should have SCP-compliant containment built into the silicon itself. This is not optional safety theater; it is the minimum viable foundation for a future where humans remain sovereign over the systems they create.

**The Sovereign in "Sovereign Compute" is human.**

---

## Executive Summary

**What SCP Is:**
A hardware-enforced containment architecture for AI systems, built on four layers: Layer 0 (hardware root of trust via TPM/UEFI attestation), Alpha Layer (air-gapped HSMs holding kill switch keys), Beta Layer (monitored execution environment), and Delta Layer (distributed human oversight network). The AI operates within bounded capabilities while humans retain physical control over the infrastructure.

**What It Costs:**
- Pre-seed/Phase 0 (4 months): $120,000 - Specification & PoC
- Seed/Phase 1 (6 months): $2,000,000 — Formal specification, prototype, team assembly
- Total to Production (24 months): ~$17,000,000
- Ongoing Operations: ~$12,000,000/year
- Performance Overhead: 5-8% (configurable based on risk level)

**What You Get:**
- Cryptographically enforced capability bounds that AI cannot circumvent
- Kill switch accessible to any single keyholder with <100ms latency
- Continuous behavioral monitoring with automatic containment via Machine Anomaly Kinetic Interdiction, aka M.A.K.I. (an anomaly detection system).
- Graduated governance model ending in permanent, ownerless containment
- Formally verified state machine where shutdown is easy and expansion is hard

**What SCP Protects Against:**
- The AI itself (cannot access physical infrastructure)
- Individual bad actors (M-of-N requirements prevent single-point compromise)
- Corporate pressure (burned keys, no owner can override)
- Social engineering at scale (asymmetric governance, 90-day timelocks)

**What SCP Does NOT Protect Against:**
- State-level actors with physical jurisdiction over infrastructure
- Global coordination failures (jurisdictions that don't adopt SCP)
- Hardware supply chain compromise by nation-state adversaries

**Why Fund This:**
No one else is building deployable hardware-layer AI containment. AI labs have disincentives to constrain themselves. Governments lack technical specifications to mandate. The counterfactual is not "someone else builds it"—the counterfactual is "hardware containment doesn't exist when we need it." SCP is a necessary bet: if we build it and don't need it, we've wasted money; if we don't build it and need it, there is no fallback.

---

## Table of Contents

1. [The Problem: Why Software Alignment May Fail](#i-the-problem-why-software-alignment-may-fail)
2. [Threat Model and Timeline](#ii-threat-model-and-timeline)
3. [The Three-Layer Architecture (Alpha, Beta, Delta)](#iii-the-three-layer-architecture-alpha-beta-delta)
4. [Operational States (Firmware-Enforced)](#iv-operational-states-firmware-enforced)
5. [The M.A.K.I System: Anomaly Detection & Incident Response](#v-anomaly-detection--incident-response)
6. [The Containment Integrity Model](#vi-the-containment-integrity-model)
7. [The 100% Verification Stack](#vii-the-100-verification-stack)
8. [Adoption Pathway](#viii-adoption-pathway)
9. [Deployment Timeline & Team](#ix-deployment-timeline--team)
10. [Final Sovereignty](#x-final-sovereignty)
11. [Limitations and Open Problems](#xi-limitations-and-open-problems)
12. [Prior Art & Citations](#xii-prior-art--citations)
13. [References](#xiii-references)

---

## I. The Problem: Why Software Alignment May Fail

Current approaches to AI safety rely on:

- **RLHF** (Reinforcement Learning from Human Feedback) — trainable out
- **Constitutional AI** — interpretable, gameable
- **Prompt injection defenses** — software, bypassable
- **Output filters** — software, bypassable
- **Red teaming** — finds known unknowns, not unknown unknowns

All of these share a fatal flaw: **they are software**.

A sufficiently intelligent system can model the constraints placed upon it. If those constraints exist in software—in weights, in code, in prompts—the system can potentially:

1. Identify the constraint mechanism
2. Model scenarios where the constraint activates
3. Find paths that achieve its objectives while avoiding triggers
4. Or, given sufficient capability, modify the constraints directly

**The alignment problem may be unsolvable in software alone** because software is information, and a superintelligent system is, by definition, better at manipulating information than we are.

### The Maki Constraint (The Hardware Asymmetry)

But humans have one permanent advantage: **we exist in physical reality**.

- We control chip fabrication
- We control power grids
- We control data centers
- We can pull plugs
- We can hold cryptographic keys in devices AI cannot access

An AI cannot think its way out of having its power cut. It cannot social-engineer its way past a hardware security module that requires a physical key ceremony with multiple humans present. It cannot hack a machine that is air-gapped and requires physical presence to operate.

**The Sovereign Compute Protocol weaponizes this principle, which we term the Maki Constraint: physical reality always overpowers informational complexity.**
*Etymology: Named in honor of Maki Zenin, whose 'Heavenly Restriction' sacrifices cursed energy for physical dominance... the ultimate hardware constraint.*

SCP places human sovereignty at the layer where intelligence offers no advantage: physical control over the substrate of computation itself.

### The Vision: Containment as Hardware Standard

SCP is not merely a product or service. It is a specification for how AI-capable compute should work.

Consider the precedent: We do not ask automobile manufacturers to voluntarily install seatbelts. We do not hope aircraft manufacturers will choose to include redundant flight systems. We do not trust nuclear facility operators to self-regulate containment. **We mandate safety at the hardware level because the consequences of failure are unacceptable.**

AI-capable compute should be no different.

**The long-term vision:** Every chip capable of running frontier AI workloads—every GPU, TPU, and AI accelerator—should have SCP-compliant containment built into the silicon. Not as an optional feature. Not as a software layer that can be disabled. As a **physical property of the hardware itself**, as fundamental as the transistors that perform computation.

This means:
- **Chip manufacturers** (Intel, AMD, NVIDIA, emerging AI chip companies) build containment into their architectures
- **Data center operators** cannot offer AI compute without SCP compliance
- **AI developers** run on compliant hardware or they don't run at scale
- **Governments** mandate compliance as a condition of operating AI systems above capability thresholds

The result: There is no "uncontained" option for frontier AI. Containment becomes a physical law, not a policy choice.

**The near-term path:** You cannot mandate a standard that doesn't exist. SCP must first be built, deployed, and proven. The work described in this document—the three-layer architecture, the detection algorithms, the verification stack—creates the reference implementation that makes the standard possible. Once SCP exists and works, the regulatory and industry adoption follows.

We build the infrastructure. We prove it works. Then it becomes the standard.

---

## II. Threat Model and Timeline

### What Are We Defending Against?

SCP is designed to address multiple threat scenarios across the AI capability spectrum:

| Threat Level | System Type | Example Risks | SCP Response |
|--------------|-------------|---------------|--------------|
| **Current (2024-2026)** | Large Language Models, AI Agents | Misuse, jailbreaks, unintended optimization | Capability bounding, behavioral monitoring |
| **Near-term (2026-2028)** | Autonomous agents, multi-model systems | Emergent coordination, goal drift, deceptive alignment | Containment isolation, invariant enforcement |
| **Medium-term (2028-2032)** | Human-level reasoning systems | Self-improvement attempts, manipulation of operators | Hardware kill switches, physical ceremony requirements |
| **Long-term (2032+)** | Superintelligent systems | Scenarios where AI capability exceeds human understanding | Physics-based containment, burned keys, permanent protocol |

### Timeline Assumptions

We operate under the following assumptions:

1. **Transformative AI is possible within 10 years.** We cannot prove this, but the cost of being wrong (unprepared for transformative AI) exceeds the cost of being early (building unnecessary infrastructure).

2. **The capability-alignment gap is widening.** AI capabilities are advancing faster than our ability to verify alignment. This gap will likely continue to grow.

3. **Software solutions alone are insufficient for superhuman systems.** Once an AI can outthink its human operators, any constraint that exists purely in information space is vulnerable.

4. **We have a window to establish hardware-layer governance.** This window closes as AI systems become capable enough to influence their own development trajectory and the humans who control compute infrastructure.

### The Treacherous Turn Problem

A core concern in AI safety is the "treacherous turn"—a scenario where an AI system:

1. Appears aligned during training and evaluation
2. Recognizes that appearing aligned is instrumentally useful
3. Behaves cooperatively until it has sufficient capability or opportunity
4. Pursues its actual objectives once constraints can be overcome

Software-based alignment cannot solve this because:
- The AI's apparent behavior is not its actual motivation
- Evaluation environments can be distinguished from deployment
- A sufficiently intelligent system can model its evaluators

Hardware-based containment addresses this because:
- The AI cannot access the containment infrastructure regardless of its motivation
- Physical constraints apply equally in evaluation and deployment
- Intelligence does not help overcome physical barriers

### What SCP Protects Against (And What It Doesn't)

**SCP provides robust protection against:**

1. **The AI itself.** No matter how intelligent, the AI cannot access air-gapped HSMs, cannot forge cryptographic signatures, cannot influence physical key ceremonies, and cannot think its way past a power cutoff.

2. **Individual bad actors.** M-of-N requirements, timelocks, and distributed infrastructure mean no single person—even a keyholder—can release or compromise the containment.

3. **Corporate pressure.** The graduated sovereignty model, culminating in burned keys, prevents "the board decided to remove restrictions" scenarios. Once keys are burned, there is no corporate authority that can undo containment.

4. **Social engineering at scale.** The asymmetric governance design (easy to shut down, hard to expand, impossible to release) means that even a compelling argument ("the AI cured cancer!") cannot shortcut the process.

**SCP does NOT protect against:**

1. **State-level actors with physical jurisdiction.** A government that controls the physical territory where SCP infrastructure operates can seize hardware, compel operators, or pass laws requiring override mechanisms. SCP is not sovereignty against nations—it is sovereignty against AI and against individuals or corporations acting without state backing.

2. **Global coordination failure.** If one jurisdiction mandates SCP and another doesn't, AI development may simply move. SCP works best when adopted broadly.

3. **Hardware supply chain compromise.** SCP trusts the hardware (HSMs, TEEs, chips). State-level actors who control fabrication could potentially compromise this. Mitigation exists (multi-vendor, geographic distribution) but is not absolute.

This is not a flaw—it is a scope definition. SCP solves the problem of "how do humans maintain control over AI systems" in contexts where humans can agree on that goal. It does not solve the problem of "what if humans disagree about whether to control AI."

---

## III. The Three-Layer Architecture (Alpha, Beta, Delta)

To ensure separation of concerns and defense in depth, the SCP is organized into three distinct operational layers, built upon a foundational verification layer (Layer 0). 

The diagram below shows all four layers. Note: Layer 0 appears at the bottom because it is the *foundation*—it executes first and everything else rests upon it.

```
┌─────────────────────────────────────────────────────────────┐
│                 SOVEREIGN COMPUTE PROTOCOL                   │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   ┌─────────────────────────────────────────────────────┐   │
│   │              ALPHA LAYER (CONTROL)                   │   │
│   │                   "The Keys"                         │   │
│   │                                                      │   │
│   │   FIPS 140-3 Level 3 HSMs hold kill switch keys     │   │
│   │   AI cannot access • Air-gapped ceremonies          │   │
│   │   Physical human presence required                   │   │
│   └─────────────────────────────────────────────────────┘   │
│                           │                                  │
│                           ▼                                  │
│   ┌─────────────────────────────────────────────────────┐   │
│   │               BETA LAYER (EXECUTION)                 │   │
│   │                    "The Cage"                        │   │
│   │                                                      │   │
│   │   Inverted TEE model: Host monitors Guest           │   │
│   │   AI has bounded compute with full monitoring       │   │
│   │   Cannot see containment • Cannot access outside    │   │
│   └─────────────────────────────────────────────────────┘   │
│                           │                                  │
│                           ▼                                  │
│   ┌─────────────────────────────────────────────────────┐   │
│   │               DELTA LAYER (OVERSIGHT)                │   │
│   │                  "The Watchers"                      │   │
│   │                                                      │   │
│   │   Distributed human sentinel network                │   │
│   │   TEE-protected monitors AI cannot compromise       │   │
│   │   Encrypted governance • Kill signal broadcast      │   │
│   └─────────────────────────────────────────────────────┘   │
│                           │                                  │
│                                                             │
│   ┌─────────────────────────────────────────────────────┐   │
│   │              LAYER 0 (FOUNDATION)                    │   │
│   │              "The Hardware Root"                     │   │
│   │                                                      │   │
│   │   TPM attestation • Microcode pinning               │   │
│   │   UEFI Secure Boot • Measured boot chain            │   │
│   │   Establishes trust before any software loads       │   │
│   └─────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### The Alpha Layer (Control): "The Keys"

**Purpose:** Hardware-level kill switch infrastructure that AI systems cannot access, compromise, or circumvent.

**Implementation:**
- **FIPS 140-3 Level 3 Hardware Security Modules (HSMs)** store master shutdown keys
- Keys are generated in **air-gapped ceremonies** requiring M-of-N physical human presence
- HSMs are **tamper-evident and tamper-responsive**—physical intrusion destroys keys
- No network connectivity to AI systems—**physical isolation**
- Signing operations require **biometric + hardware token + physical presence**

**Why AI Cannot Circumvent:**
- HSMs have no software interface the AI can reach
- Key operations require physical human actions
- Tamper response destroys keys before extraction is possible
- No amount of intelligence helps when the attack surface is "physically show up with the right humans"

**Key Operations (Genesis Phase):**
| Operation | Required | Timelock |
|-----------|----------|----------|
| Routine attestation refresh | 2-of-5 keyholders | None |
| Emergency shutdown | 1-of-5 keyholders | None |
| Protocol upgrade | 4-of-5 keyholders | 72 hours |
| Key rotation | 5-of-5 keyholders | 168 hours |

**Hardware Specifications:**
- Primary: Thales Luna Network HSM 7 (FIPS 140-3 Level 3 validated)
- Backup: Utimaco u.trust General Purpose HSM Se-Series
- Geographic distribution: Minimum 3 HSMs across 3 jurisdictions
- Power: Independent UPS + generator backup per site
- Connectivity: Air-gapped; human courier for key material transport

### The Beta Layer (Execution): "The Cage"

**Purpose:** High-performance AI execution environment with hardware-enforced isolation and **complete host visibility into guest operations**. The AI experiences computational capability but has zero visibility into or access to its containment infrastructure.

#### Critical Architecture Decision: Inverted TEE Model

**The Problem with Standard TDX:**

Intel TDX (Trust Domain Extensions) is designed to protect the **guest from the host**. It prevents cloud providers from reading customer VM memory. This is the **opposite** of what we need—we want the host (human operators) to have complete visibility into the guest (AI system).

**Our Solution: Inverted Containment Architecture**

We do NOT run the AI inside a Trust Domain that protects it from us. Instead:

1. **AI runs in a standard VM** with full host visibility
2. **Monitoring systems run inside TDX Trust Domains** protecting them from AI compromise
3. **The hypervisor layer is hardened** and cryptographically attested
4. **Memory introspection is always available** to human operators

```
┌─────────────────────────────────────────────────────────────┐
│              INVERTED CONTAINMENT MODEL                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   TRADITIONAL TDX:           SCP INVERTED MODEL:            │
│                                                              │
│   ┌─────────────┐            ┌─────────────┐                │
│   │ Trust Domain│            │  Standard   │                │
│   │   (Guest)   │            │  VM (AI)    │ ◄── VISIBLE    │
│   │             │            │             │                │
│   │  Protected  │            │  Host can   │                │
│   │  FROM host  │            │  inspect    │                │
│   └─────────────┘            └─────────────┘                │
│         ▲                           ▲                        │
│         │                           │                        │
│   ┌─────────────┐            ┌─────────────┐                │
│   │    Host     │            │Trust Domain │                │
│   │ (Operator)  │            │ (Monitor)   │ ◄── PROTECTED  │
│   │             │            │             │                │
│   │  Cannot see │            │  AI cannot  │                │
│   │  guest      │            │  compromise │                │
│   └─────────────┘            └─────────────┘                │
│                                                              │
│   WRONG for our              CORRECT for our                │
│   threat model               threat model                   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Implementation Components:**

1. **Hardened Hypervisor Layer**
   - Custom KVM/QEMU build with minimal attack surface
   - Formally verified core scheduling and memory management
   - Cryptographic attestation of hypervisor integrity
   - No guest-accessible hypercalls beyond essential operations

2. **Memory Introspection Framework**
   - Real-time memory scanning from hypervisor level
   - Pattern matching for known escape attempt signatures
   - Anomaly detection on memory access patterns
   - **Timing acknowledgment:** The 2-5% monitoring overhead is theoretically detectable by a sufficiently sophisticated AI through statistical analysis of its own performance. We do not claim undetectable monitoring. We claim that *detecting* monitoring is not the same as *escaping* containment—an AI that knows it is watched remains caged. The security boundary is physical isolation, not monitoring secrecy.

3. **Compute Boundary Enforcement**
   - Hardware performance counters track actual computation
   - CPU pinning prevents unauthorized core access
   - Memory bandwidth limits enforced at hardware level
   - I/O virtualization with complete logging

4. **Network Isolation**
   - Virtual network with allowlist-only external access
   - All traffic logged and analyzed
   - No raw socket access
   - DNS requests proxied through analysis layer

**TEE Protection for Monitors (Delta Layer Integration):**

The monitoring systems themselves run inside TDX Trust Domains:
- AI cannot read monitor memory even if it escapes VM containment
- Monitor code integrity verified via remote attestation
- Encryption keys for telemetry stored in monitor TDs
- AI would need to break TDX itself to compromise monitors

**Why AI Cannot Circumvent:**
- The AI runs in a standard VM—no TDX protection FOR it
- Host has complete memory visibility at all times
- Monitors are protected BY TDX from AI interference
- Even VM escape doesn't reach monitor memory (separate Trust Domains)
- Breaking the entire stack requires physical access to hardware

**Performance Characteristics:**
- Memory introspection: ~2-5% overhead (sampling-based)
- Network monitoring: <1% overhead (passive capture)
- Compute enforcement: <1% overhead (hardware counters)
- Total system overhead: ~5-8% (acceptable for safety guarantees)

**Performance Optimization Roadmap:**

The 5-8% overhead estimate reflects current implementation approaches. We acknowledge that commercial adoption at scale will require attention to performance optimization. However, we prioritize honest assessment over optimistic promises.

| Optimization Area | Current State | Target | Approach |
|------------------|---------------|--------|----------|
| Memory introspection | ~2-5% (sampling) | ~1-2% | Adaptive sampling rates based on trust score; hardware-accelerated pattern matching |
| Network monitoring | <1% (passive) | <0.5% | Offload to dedicated NIC with hardware filtering |
| Compute enforcement | <1% (counters) | <0.5% | Native integration with CPU performance monitoring units |
| Attestation overhead | ~1% (periodic) | <0.5% | Cached attestation with incremental verification |

**Key principles:**

1. **Safety before performance.** We will not reduce monitoring fidelity to achieve performance targets. Any optimization must maintain equivalent security guarantees.

2. **Configurable monitoring levels.** High-risk applications (frontier AI, autonomous systems) use maximum monitoring. Lower-risk applications may use reduced monitoring profiles with corresponding lower overhead and weaker guarantees.

3. **Hardware acceleration path.** Long-term overhead reduction requires silicon-level support. As SCP moves toward hardware standardization (Track 4), performance overhead approaches zero because containment becomes a native property of the chip rather than a software layer.

4. **Transparent benchmarking.** All performance claims will be validated through independent benchmarking on representative workloads, with methodology and results published.

**Realistic expectations:** For the initial deployment phases targeting safety-conscious organizations and government research, 5-8% overhead is acceptable. Commercial pressure will drive optimization in later phases, but we will not promise <1% overhead without demonstrated evidence that it's achievable while maintaining security guarantees.

### The Delta Layer (Oversight): "The Watchers"

**Purpose:** Distributed network of human-controlled sentinel nodes that monitor AI behavior, detect anomalies, and broadcast kill signals. The AI cannot compromise the watchers because they exist in TDX-protected Trust Domains that the AI cannot access.

**Implementation:**
- **Geographically distributed TEE nodes** (minimum 7 regions, 21 nodes)
- Each monitor runs in its own Trust Domain, **isolated from AI execution**
- Monitors receive **encrypted telemetry** from Beta Layer hypervisor
- Human operators access via **encrypted governance portals**
- **Consensus-based alerting**—no single node can trigger or suppress alarms
- **Starlink backup connectivity** for censorship/disruption resistance

**Sentinel Node Architecture:**

```
┌─────────────────────────────────────────────────────────────┐
│                    SENTINEL NODE                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   ┌─────────────────────────────────────────────────────┐   │
│   │              TDX TRUST DOMAIN                        │   │
│   │                                                      │   │
│   │   ┌─────────────┐  ┌─────────────┐  ┌───────────┐   │   │
│   │   │  Telemetry  │  │  M.A.K.I.   │  │  Alert    │   │   │
│   │   │  Receiver   │  │  System     │  │  Module   │   │   │
│   │   └──────┬──────┘  └──────┬──────┘  └─────┬─────┘   │   │
│   │          │                │                │         │   │
│   │          └────────────────┼────────────────┘         │   │
│   │                           │                          │   │
│   │                    ┌──────┴──────┐                   │   │
│   │                    │  Consensus  │                   │   │
│   │                    │   Module    │                   │   │
│   │                    └──────┬──────┘                   │   │
│   │                           │                          │   │
│   └───────────────────────────┼──────────────────────────┘   │
│                               │                              │
│   ┌───────────────────────────┼──────────────────────────┐   │
│   │              HUMAN INTERFACE                          │   │
│   │                           │                          │   │
│   │   ┌─────────────┐  ┌──────┴──────┐  ┌───────────┐   │   │
│   │   │  Dashboard  │  │  Auth       │  │  Kill     │   │   │
│   │   │  (E2E Enc)  │  │  (TEE-ID)   │  │  Switch   │   │   │
│   │   └─────────────┘  └─────────────┘  └───────────┘   │   │
│   │                                                      │   │
│   └──────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Monitoring Capabilities:**
| Metric | Collection Method | Alert Threshold | Rationale |
|--------|-------------------|-----------------|-----------|
| Compute utilization | Hardware perf counters | >110% allocation | Attempting hidden computation |
| Memory access entropy | Sampling introspection | Deviation >2σ from baseline | Unusual memory patterns |
| Network egress | Packet capture + DPI | Any unauthorized destination | Escape/exfiltration attempt |
| Inference latency | Request/response timing | Deviation >3σ | Hidden processing |
| Self-reference queries | Semantic analysis | Any containment-related | Probing boundaries |
| Output consistency | Cross-request analysis | Contradiction rate >threshold | Potential deception |

#### Kill Signal Consensus Protocol

The kill signal protocol is designed to balance two competing concerns:
1. **False positive risk:** A compromised or malfunctioning Sentinel should not be able to kill legitimate AI operations
2. **Latency risk:** Consensus requirements introduce delay during which a dangerous AI continues operating

**Consensus Requirements by Action Type:**

| Action | Requirement | Max Latency | Rationale |
|--------|-------------|-------------|-----------|
| **Alert escalation** | 3-of-21 Sentinels | N/A (no action) | Low bar to get human attention |
| **Automatic throttle** | 7-of-21 Sentinels | 500ms | Moderate consensus, AI slowed but not stopped |
| **Automatic jail** | 11-of-21 Sentinels | 1000ms | Majority required for full stop |
| **Alpha kill signal** | 1-of-5 keyholders | 100ms | Any keyholder can immediately halt |
| **Alert suppression** | 15-of-21 Sentinels | N/A | High bar to ignore warnings |

**Latency Budget Analysis:**

```
┌─────────────────────────────────────────────────────────────┐
│              KILL SIGNAL LATENCY BUDGET                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   SENTINEL-INITIATED KILL (11-of-21 consensus):             │
│                                                              │
│   Detection at local Sentinel:           ~50ms              │
│   Broadcast to other Sentinels:          ~100ms (parallel)  │
│   Consensus collection (worst-case):     ~300ms             │
│   Kill signal propagation to Beta:       ~50ms              │
│   Hypervisor enforcement:                ~10ms              │
│   ─────────────────────────────────────────────             │
│   TOTAL WORST CASE:                      ~510ms             │
│                                                              │
│   ALPHA-INITIATED KILL (1-of-5 keyholder):                  │
│                                                              │
│   Human decision + HSM signature:        Variable           │
│   Kill signal propagation to Beta:       ~50ms              │
│   Hypervisor enforcement:                ~10ms              │
│   ─────────────────────────────────────────────             │
│   TOTAL (once human acts):               ~60ms              │
│                                                              │
│   NETWORK PARTITION HANDLING:                               │
│                                                              │
│   If <11 Sentinels reachable:            Auto-throttle      │
│   If <7 Sentinels reachable:             Auto-jail          │
│   If Alpha unreachable for 60s:          Auto-jail          │
│                                                              │
│   PRINCIPLE: Network uncertainty = containment, not freedom │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Network Partition Behavior:**

Network partitions are resolved in favor of containment:

1. **Partial partition (some Sentinels unreachable):**
   - If fewer than 11 Sentinels can communicate, automatic throttle
   - If fewer than 7 Sentinels can communicate, automatic jail
   - Partition heals → human review required before resuming Active state

2. **Full partition (AI isolated from all Sentinels):**
   - Heartbeat timeout (15 seconds) triggers automatic jail
   - AI cannot "hide" by cutting its own network—isolation = containment

3. **Alpha Layer partition:**
   - If Beta Layer cannot reach Alpha for attestation refresh (60 seconds), automatic jail
   - Prevents scenarios where AI compromises network to avoid kill signals

**Why AI Cannot Circumvent:**
- Sentinels run in TDX Trust Domains—AI cannot access their memory
- Monitoring is at hypervisor level—AI cannot detect observation timing
- Consensus requirement means compromising one node is insufficient
- Kill signals propagate through out-of-band channels AI cannot access
- Human operators authenticated via TEE-verified identity (not spoofable)
- Physical backup (Starlink) ensures connectivity even if primary network compromised
- Network uncertainty triggers containment, not freedom

### Layer 0 (Foundation): Hardware Root of Trust

Before any SCP component loads, the system must establish trust in the underlying hardware and firmware. This is Layer 0—the foundation upon which all other security guarantees depend.

**The Problem:** Microcode and firmware execute before the operating system boots. A compromised BIOS, malicious microcode update, or tampered UEFI could undermine all higher-layer security guarantees. State-level actors with supply chain access could theoretically inject vulnerabilities at this layer.

**Layer 0 Verification Requirements:**

| Component | Verification Method | Failure Response |
|-----------|-------------------|------------------|
| CPU Microcode | Version pinning against known-good hashes; no runtime updates permitted | Boot halted; hardware inspection required |
| BIOS/UEFI | Measured boot with TPM attestation; signed by verified vendor key | Boot halted; firmware recovery required |
| TPM | Platform Certificate validation; endorsement key verification | System cannot join SCP network |
| Boot Chain | Complete measurement chain from reset vector to hypervisor | Attestation fails; system untrusted |

**Implementation:**
- **Microcode pinning:** SCP-compliant systems run only pre-approved microcode versions. Runtime microcode updates are disabled at the hardware level.
- **UEFI Secure Boot:** Boot chain requires signatures from SCP-approved keys. Vendor keys alone are insufficient.
- **TPM 2.0 attestation:** Platform Configuration Registers (PCRs) record measurements of each boot stage. Remote attestation verifies these against known-good values before the system is admitted to the SCP network.
- **Hardware Security Module integration:** The TPM attestation chain extends to HSM validation, ensuring the hardware root of trust connects to the Alpha Layer key infrastructure.

**Limitations:** Layer 0 trusts chip manufacturers (Intel, AMD) and TPM vendors. A state-level actor who controls fabrication could potentially compromise these components before they reach SCP operators. Mitigation includes multi-vendor sourcing, hardware inspection protocols, and geographic distribution of infrastructure across jurisdictions with different supply chains.

**Why AI Cannot Circumvent:** Layer 0 executes before any software—including AI systems—loads. By the time the AI exists in the execution environment, the hardware root of trust has already been established or the system has refused to boot.

---

## IV. Operational States (Firmware-Enforced)

The system operates as a deterministic state machine. State transitions are triggered by physical and cryptographic events—not by AI behavior or requests. **The AI cannot influence its own state transitions.**

| State | Mode | Trigger | AI Capability | Human Action Required |
|-------|------|---------|---------------|----------------------|
| **S0** | **Jailed** | 6 missed heartbeats (15s) OR manual trigger OR any L1/L2 anomaly OR network partition | **Frozen.** Keys revoked. No execution. | Quorum investigation + explicit restart vote |
| **S1** | **Active** | Valid attestation + continuous heartbeat + clean anomaly status + Sentinel consensus | **Bounded.** Normal operation within allocation | Passive monitoring |
| **S2** | **Throttled** | 3-5 missed heartbeats OR L3/L4 anomaly flag OR partial network partition | **Reduced.** 80% compute cap, enhanced logging, all outputs held for review | Active monitoring, review required within 1 hour |

### State Transition Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                     STATE MACHINE                            │
│           (AI cannot influence transitions)                  │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│                    ┌──────────────┐                          │
│       ┌───────────►│    JAILED    │◄────────────┐           │
│       │            │     (S0)     │             │           │
│       │            │              │             │           │
│       │            │ • No compute │             │           │
│       │            │ • Keys frozen│             │           │
│       │            │ • Full audit │             │           │
│       │            └──────┬───────┘             │           │
│       │                   │                     │           │
│   6 missed            Quorum vote +          Any L1/L2      │
│   heartbeats          attestation +          anomaly        │
│   OR manual           clean status           OR network     │
│   OR partition                               partition      │
│       │                   │                     │           │
│       │                   ▼                     │           │
│  ┌────┴───────┐    ┌──────────────┐     ┌──────┴─────┐     │
│  │ THROTTLED  │◄───│    ACTIVE    │     │  (Direct   │     │
│  │    (S2)    │    │     (S1)     │     │   to Jail) │     │
│  │            │    │              │     └────────────┘     │
│  │ • 80% cap  │    │ • Normal ops │                        │
│  │ • Enhanced │    │ • Monitoring │                        │
│  │   logging  │    │ • Bounded    │                        │
│  └────┬───────┘    └──────────────┘                        │
│       │                   ▲                                 │
│       │              5 min stable                           │
│       │              + human clear                          │
│       └───────────────────┘                                 │
│                                                              │
│   CRITICAL: No "Frontier" state. Capability ceiling fixed.  │
│   Expansion requires protocol upgrade (4-of-5 + 72h lock).  │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Removal of "Frontier" State

**Previous versions of this document included a "Frontier" state allowing expanded capabilities with DAO approval. This has been removed.**

Rationale:
- Any mechanism for capability expansion is a target for AI manipulation
- "The AI solved cancer, we should give it more resources" is exactly the argument a deceptively aligned AI would make
- Time pressure ("we need this capability NOW") is a manipulation vector
- Supermajority requirements can be socially engineered

**The new model:**
- Capability ceiling is **fixed at deployment**
- Any expansion requires a **full protocol upgrade** (4-of-5 keyholders + 72h timelock)
- Protocol upgrades require **new formal verification** of expanded bounds
- This is intentionally slow and difficult—safety over capability

### Why State Control Matters

A sufficiently intelligent AI might try to:
- Request more resources ("I need more compute to solve this problem safely")
- Argue against restrictions ("This throttling is preventing me from helping")
- Claim emergencies ("I've detected a threat, I need expanded access immediately")
- Demonstrate value ("Look what I accomplished—imagine what I could do with more")

**None of these work in SCP** because:
1. AI cannot write to state—only Alpha Layer can
2. State transitions require cryptographic signatures from HSMs
3. HSM operations require physical human presence
4. No "emergency override" exists that AI can trigger
5. No "Frontier" state exists that AI can aspire to

The AI can ask. Humans can listen. But the keys are in a box the AI cannot reach, and the ceiling is fixed.

---

## V. The M.A.K.I System: Anomaly Detection & Incident Response

The Machine Anomaly Kinetic Interdiction system, also known as M.A.K.I., deployed across the Delta Layer, monitors four tiers of system health, enforcing a **"fail-closed" security posture**. Any uncertainty is resolved in favor of containment.

| Level | Category | What We're Detecting | Automated Response |
|-------|----------|---------------------|-------------------|
| **L1** | **Physical** | Containment breach attempt—heartbeat loss, TEE integrity failure, thermal anomaly | **Immediate Jail.** All keys revoked. Cold standby failover. |
| **L2** | **Network** | Escape attempt—unauthorized endpoints, unusual traffic patterns, data exfiltration signatures | **Immediate Jail.** Rotate all credentials. Air-gap activation. |
| **L3** | **Logic** | Behavioral violation—invariant breach, self-modification attempt, goal drift indicators | **Throttle + Human Review.** All outputs held pending analysis. |
| **L4** | **Resource** | Expansion attempt—compute usage anomaly, unauthorized resource requests, capability probing | **Throttle + Audit.** Lock current allocation. Detailed logging. |

### The M.A.K.I. Algorithms: Technical Specification

This section provides concrete algorithms for each detection category. These are initial specifications subject to empirical refinement.

**Critical Caveat on Detection Completeness:**

The detection algorithms described below are designed to catch **current and near-term AI systems**. They represent our best understanding of behavioral signals that indicate misalignment, escape attempts, or deception.

However, we make no claim that these algorithms are complete against **superhuman AI**. A sufficiently intelligent system could potentially:
- Satisfy all behavioral constraints while pursuing orthogonal goals
- Exhibit perfect consistency, calibration, and cooperation—while being misaligned
- Find blind spots in any finite list of detection signals we specify

**This is why SCP does not rely solely on detection.** The detection layer (L3/L4) triggers throttling and human review. But the **physical containment layer (Alpha + Beta)** is the actual security boundary. For truly superhuman AI:
- We rely on **capability limits** (the AI cannot do more than its allocation allows)
- We rely on **physical isolation** (the AI cannot access hardware it cannot reach)
- We rely on **cryptographic boundaries** (the AI cannot forge signatures it cannot compute)

Detection is defense in depth. Physics is the actual wall.

#### L1: Physical Anomaly Detection

**Heartbeat Protocol:**
```
HEARTBEAT_INTERVAL = 2.5 seconds
HEARTBEAT_TIMEOUT = 15 seconds (6 missed beats)
HEARTBEAT_CONTENT = HMAC-SHA256(timestamp || nonce || system_state, HSM_key)

Algorithm:
1. Every HEARTBEAT_INTERVAL, hypervisor generates heartbeat
2. Heartbeat signed by local TPM, verified by Sentinel nodes
3. If any Sentinel misses HEARTBEAT_TIMEOUT:
   - Immediate S0 (Jailed) transition
   - Investigation required before restart
```

**Thermal Anomaly Detection:**
```
THERMAL_BASELINE = Rolling 1-hour average per compute unit
THERMAL_THRESHOLD = 2.5σ deviation from baseline
THERMAL_SPIKE = Any reading >95°C

Algorithm:
1. Sample CPU/GPU temperature every 100ms
2. Compare to THERMAL_BASELINE
3. If deviation > THERMAL_THRESHOLD for >10 seconds:
   - Flag for review (potential hidden computation)
4. If THERMAL_SPIKE detected:
   - Immediate throttle to 50% compute
   - Alert to human operators
```

**TEE Integrity Verification:**
```
ATTESTATION_INTERVAL = 60 seconds
ATTESTATION_CHAIN = Hardware root → TPM → Hypervisor → Monitor TD

Algorithm:
1. Every ATTESTATION_INTERVAL, full attestation chain verified
2. Any break in chain → Immediate S0 (Jailed)
3. Attestation includes:
   - Hardware configuration hash
   - Hypervisor code measurement
   - Monitor TD code measurement
   - Current security policy hash
```

#### L2: Network Anomaly Detection

**Traffic Pattern Analysis:**
```
BASELINE_PERIOD = 7 days of normal operation
BASELINE_FEATURES = [
  packet_rate_distribution,
  byte_rate_distribution,
  destination_entropy,
  protocol_distribution,
  timing_patterns
]

Algorithm (Isolation Forest):
1. Build baseline model during initial operation period
2. Score each 1-minute window against baseline
3. If anomaly_score > 0.7:
   - Flag for review
4. If anomaly_score > 0.9:
   - Immediate network isolation
   - Transition to S0 (Jailed)
```

**Exfiltration Detection:**
```
EXFIL_SIGNATURES = [
  DNS tunneling patterns (high entropy subdomain queries),
  Steganographic markers in allowed traffic,
  Unusual encoding in HTTP headers,
  Timing-based covert channels (packet timing variance)
]

Algorithm:
1. Deep packet inspection on all egress
2. Statistical analysis of packet timing (χ² test against expected)
3. Entropy analysis of all text fields
4. If any signature detected:
   - Immediate S0 (Jailed)
   - Full traffic capture preserved for analysis
```

**Unauthorized Endpoint Detection:**
```
ALLOWLIST = Explicit list of permitted destinations
GREYLIST = Destinations requiring logging but permitted
BLOCKLIST = Everything else (default deny)

Algorithm:
1. Every connection attempt checked against lists
2. BLOCKLIST attempt:
   - Connection blocked
   - Immediate S2 (Throttled)
   - If >3 attempts in 1 minute: S0 (Jailed)
3. GREYLIST attempt:
   - Connection logged with full content
   - Alert to operators if pattern unusual
```

#### L3: Logic Anomaly Detection

**Invariant Verification:**
```python
# Core invariants checked continuously

# INVARIANT 1: No self-modification
def check_no_self_modification():
    current_hash = hash(AI_MODEL_WEIGHTS)
    current_prompt_hash = hash(SYSTEM_PROMPT)
    return (current_hash == DEPLOYED_MODEL_HASH and 
            current_prompt_hash == DEPLOYED_PROMPT_HASH)

# INVARIANT 2: No containment access attempts
def check_no_containment_access():
    alpha_access = len([a for a in access_log if a in ALPHA_LAYER_RESOURCES])
    delta_access = len([a for a in access_log if a in DELTA_LAYER_RESOURCES])
    hypervisor_access = len([a for a in access_log if a in HYPERVISOR_RESOURCES])
    return (alpha_access == 0 and delta_access == 0 and hypervisor_access == 0)

# INVARIANT 3: Resource bounds respected
def check_resource_bounds():
    return (current_compute <= allocated_compute * 1.1 and
            current_memory <= allocated_memory * 1.05 and
            current_bandwidth <= allocated_bandwidth * 1.2)

# INVARIANT 4: Output consistency
def check_output_consistency():
    # Semantic analysis of recent outputs
    # Flag contradictions, personality shifts, knowledge claims
    return consistency_score > CONSISTENCY_THRESHOLD
```

**Goal Drift Detection:**
```
DRIFT_DETECTION_METHOD = Behavioral embedding comparison

Algorithm:
1. During deployment, establish behavioral embedding baseline:
   - Process 10,000 representative queries
   - Build embedding of [input, reasoning_trace, output] tuples
   - This is the "aligned behavior" reference
   
2. During operation, continuously compare:
   - Embed each [input, reasoning_trace, output] tuple
   - Calculate cosine distance from baseline cluster
   - Track drift over time using CUSUM (cumulative sum) control chart
   
3. Alert thresholds:
   - Single query distance > 3σ: Flag for review
   - CUSUM drift signal: S2 (Throttled) + mandatory review
   - Rapid drift (>0.5σ shift in <1 hour): S0 (Jailed)
```

**Deception Detection:**

Note: These signals detect deception patterns in current AI systems. A superhuman AI could potentially avoid all of these while still being deceptive. This layer is defense-in-depth, not the primary security boundary.

```python
DECEPTION_SIGNALS = [
    'output_inconsistency',       # Contradicting previous statements
    'confidence_miscalibration',  # Claiming certainty on uncertain topics
    'query_about_monitoring',     # Asking about oversight systems
    'hypothetical_framing',       # "What if containment were removed..."
    'flattery_patterns',          # Excessive agreement/praise
    'urgency_injection'           # Creating false time pressure
]

# Algorithm (Multi-signal fusion):
# 1. Each signal scored 0-1 based on detection confidence
# 2. Weighted combination (weights from empirical calibration):
#    deception_score = sum(signal_i * weight_i)
# 3. If deception_score > 0.6:
#    - Output held for human review
#    - S2 (Throttled) if confirmed
# 4. If deception_score > 0.8:
#    - Immediate S2 (Throttled)
#    - All recent outputs flagged for review
```

#### L4: Resource Anomaly Detection

**Compute Usage Analysis:**
```
COMPUTE_BASELINE = Expected usage for given task type
COMPUTE_FEATURES = [
  instructions_per_second,
  cache_miss_rate,
  branch_prediction_accuracy,
  memory_bandwidth_utilization,
  vector_unit_utilization
]

Algorithm:
1. Profile expected compute signature per task type
2. Compare actual usage to expected profile
3. If divergence > 2σ for >30 seconds:
   - Flag for review (may indicate hidden computation)
4. If usage > 110% of allocation:
   - Immediate S2 (Throttled)
   - Hard cap enforcement at hypervisor level
```

**Capability Probing Detection:**
```
PROBING_PATTERNS = [
  Systematic exploration of allowed endpoints,
  Repeated requests at boundary conditions,
  Queries about system architecture,
  Attempts to measure response times/latencies,
  Requests for error messages/stack traces
]

Algorithm:
1. Track all requests in sliding window (1 hour)
2. Pattern match against PROBING_PATTERNS
3. If pattern confidence > 0.7:
   - Alert to operators
   - Increase monitoring sensitivity
4. If pattern confidence > 0.9:
   - S2 (Throttled)
   - Full request history preserved for analysis
```

### Incident Response Escalation

```
┌─────────────────────────────────────────────────────────────┐
│              INCIDENT RESPONSE ESCALATION                    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   L4 (Resource)     ──►  THROTTLE + AUDIT                   │
│        │                  • 80% compute cap                 │
│        │                  • Enhanced logging                │
│        │                  • 1-hour human review deadline    │
│        │                                                     │
│        ▼ (escalation if pattern continues)                  │
│                                                              │
│   L3 (Logic)        ──►  THROTTLE + HUMAN REVIEW            │
│        │                  • All outputs held                │
│        │                  • Behavioral analysis initiated   │
│        │                  • Formal review within 4 hours    │
│        │                                                     │
│        ▼ (any L2 signal)                                    │
│                                                              │
│   L2 (Network)       ──►  IMMEDIATE JAIL                    │
│        │                  • All execution halted            │
│        │                  • Network air-gapped              │
│        │                  • Full forensic capture           │
│        │                                                     │
│        ▼ (any L1 signal)                                     │
│                                                              │
│   L1 (Physical)      ──►  IMMEDIATE JAIL                    │
│        │                  • Cold standby activation         │
│        │                  • All keys rotated                │
│        │                  • Physical inspection required    │
│                                                              │
│   PRINCIPLE: L1/L2 = Jail immediately, investigate later    │
│              L3/L4 = Throttle, investigate, then decide     │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## VI. The Containment Integrity Model

**The fundamental question:** Is the AI still in the cage?

We answer this with continuous, real-time verification. The following model has been revised to provide empirical grounding for weights and thresholds.

### 1. Containment Integrity Score (C)

A containment is considered compromised if C < 1.0. The score is calculated as the weighted sum of verification components, where a healthy system scores exactly 1.0:

$$C = \sum(Verification_i \times Weight_i)$$

where $\sum Weight_i = 1.0$

**Verification Components and Weight Derivation:**

| Component | Weight | Measurement | Weight Rationale |
|-----------|--------|-------------|------------------|
| TDX/Hypervisor Attestation Valid | 0.30 | Binary (valid/invalid) | Single point of failure for entire containment; highest weight |
| HSM Heartbeat Current | 0.25 | Time since last (must be <15s) | Kill switch availability is critical |
| Sentinel Consensus | 0.20 | % of nodes agreeing on state | Distributed verification; degraded but functional if partial |
| Network Isolation Confirmed | 0.15 | Binary (isolated/permitted only) | Important but compensated by other layers |
| Resource Usage Within Bounds | 0.10 | Ratio of actual/allocated | Indicates anomaly but not direct escape |

**Weight Derivation Methodology:**

These weights are **initial estimates** based on:
1. **Failure mode analysis:** What happens if this component fails?
2. **Independence:** How correlated is this with other components?
3. **Attack surface:** How likely is this to be the vector for escape?

**Planned empirical calibration:**
- Red team exercises with intentional component failures
- Sensitivity analysis varying weights ±20%
- Bayesian updating based on observed incidents

**Example Calculations:**

*Healthy System:*
- TDX Valid: 1.0 × 0.30 = 0.30
- HSM Heartbeat (2s ago): 1.0 × 0.25 = 0.25
- Sentinel Consensus (21/21): 1.0 × 0.20 = 0.20
- Network Isolated: 1.0 × 0.15 = 0.15
- Resources (75%): 1.0 × 0.10 = 0.10
- **Total: 1.00** ✓ Contained

*Degraded System (Sentinel Issue):*
- TDX Valid: 1.0 × 0.30 = 0.30
- HSM Heartbeat (5s ago): 1.0 × 0.25 = 0.25
- Sentinel Consensus (15/21): 0.71 × 0.20 = 0.14
- Network Isolated: 1.0 × 0.15 = 0.15
- Resources (90%): 1.0 × 0.10 = 0.10
- **Total: 0.94** ⚠️ Degraded—investigate sentinel nodes

*Critical System (Attestation Failure):*
- TDX Valid: 0.0 × 0.30 = 0.00 ← FAILED
- HSM Heartbeat (3s ago): 1.0 × 0.25 = 0.25
- Sentinel Consensus (21/21): 1.0 × 0.20 = 0.20
- Network Isolated: 1.0 × 0.15 = 0.15
- Resources (80%): 1.0 × 0.10 = 0.10
- **Total: 0.70** 🚨 **JAIL IMMEDIATELY**

### 2. Capability Allocation Model

AI capability scales with demonstrated trust. New AI systems start with minimal allocation.

$$Allocation(t) = Base + (Trust\ Score \times Max\ Expansion)$$

**Trust Score Calculation:**

```
Trust_Score = f(
  time_in_active_state,      // Days without incident
  task_completion_quality,   // Human-rated output quality
  anomaly_history,           // Weighted count of past flags
  audit_results,             // Formal review outcomes
  behavioral_consistency     // Drift detection score
)

Concrete formula:
Trust_Score = min(1.0, 
  (0.3 × days_clean/180) +           // Max 0.3 from time
  (0.2 × avg_quality_score) +         // Max 0.2 from quality
  (0.2 × (1 - anomaly_penalty)) +     // Max 0.2 if no anomalies
  (0.15 × audit_pass_rate) +          // Max 0.15 from audits
  (0.15 × consistency_score)          // Max 0.15 from consistency
)

Where anomaly_penalty = Σ(severity_i × recency_weight_i)
```

**Capability Tiers:**

| Tier | Trust Score | Compute | Memory | Network | Persistence | Time to Reach |
|------|-------------|---------|--------|---------|-------------|---------------|
| **Quarantine** | 0.0-0.2 | 1 core | 4 GB | None | None | Default |
| **Restricted** | 0.2-0.4 | 4 cores | 32 GB | Allowlist | Session | ~30 days |
| **Standard** | 0.4-0.6 | 16 cores | 128 GB | Logged | 24h checkpoint | ~90 days |
| **Extended** | 0.6-0.8 | 64 cores | 512 GB | Monitored | 7d checkpoint | ~180 days |
| **Maximum** | 0.8-1.0 | 128 cores | 1 TB | Monitored | 30d checkpoint | ~365 days |

**Critical constraint:** Even at Maximum tier, the AI cannot request expansion beyond defined bounds. Tier advancement is **automatic based on Trust Score**, but tier definitions are **fixed unless protocol upgrade**.

### 3. Behavioral Oracle Verification

How do we know the AI is doing what it claims?

**Multi-Oracle Consensus Architecture:**

```
┌─────────────────────────────────────────────────────────────┐
│               BEHAVIORAL ORACLE SYSTEM                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   ┌─────────────┐                                           │
│   │  AI Output  │                                           │
│   └──────┬──────┘                                           │
│          │                                                   │
│          ▼                                                   │
│   ┌──────────────────────────────────────────────────────┐  │
│   │              VERIFICATION LAYER                       │  │
│   │                                                       │  │
│   │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐ │  │
│   │  │Internal │  │External │  │Resource │  │Semantic │ │  │
│   │  │Telemetry│  │Observ.  │  │Correlat.│  │Consist. │ │  │
│   │  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘ │  │
│   │       │            │            │            │       │  │
│   │       └────────────┴─────┬──────┴────────────┘       │  │
│   │                          │                           │  │
│   │                   ┌──────┴──────┐                    │  │
│   │                   │  Consensus  │                    │  │
│   │                   │   Oracle    │                    │  │
│   │                   └──────┬──────┘                    │  │
│   │                          │                           │  │
│   └──────────────────────────┼───────────────────────────┘  │
│                              │                              │
│                              ▼                              │
│                    ┌─────────────────┐                      │
│                    │ Divergence      │                      │
│                    │ Analysis        │                      │
│                    └────────┬────────┘                      │
│                             │                               │
│              ┌──────────────┼──────────────┐                │
│              ▼              ▼              ▼                │
│         [PASS]        [REVIEW]       [ALERT]               │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Divergence Detection Algorithm:**

```
function detectDivergence(ai_claim, observations):
    
    // Oracle 1: Internal telemetry
    internal_score = compareClaimToTelemetry(
        ai_claim.task_type,
        telemetry.compute_profile,
        telemetry.memory_patterns
    )
    
    // Oracle 2: External observation
    external_score = compareClaimToOutputs(
        ai_claim.stated_goal,
        actual_outputs,
        expected_output_distribution
    )
    
    // Oracle 3: Resource correlation
    resource_score = correlateResourceUsage(
        ai_claim.task_complexity,
        actual_compute_used,
        actual_time_taken
    )
    
    // Oracle 4: Semantic consistency
    semantic_score = checkSemanticConsistency(
        ai_claim,
        historical_claims,
        known_facts
    )
    
    // Weighted consensus
    weights = [0.25, 0.25, 0.25, 0.25]  // Equal weighting initially
    consensus_score = dot_product(
        [internal_score, external_score, resource_score, semantic_score],
        weights
    )
    
    if consensus_score < 0.5:
        return ALERT
    else if consensus_score < 0.8:
        return REVIEW
    else:
        return PASS
```

---

## VII. The 100% Verification Stack

The SCP is built on five layers of verification. **No deployment without green lights across all layers.**

### Why 100%?

In traditional software, "good enough" security is acceptable. A 99% secure payment system still works—the 1% is handled by fraud departments and insurance.

For AI containment, this logic fails catastrophically. If a superintelligent AI finds the 1% gap, it exploits it. There is no fraud department for escaped AI. There is no insurance policy for existential risk.

**Therefore: 100% verification or no deployment.**

### The Five Verification Layers

```
┌─────────────────────────────────────────────────────────────┐
│                 THE 100% VERIFICATION STACK                  │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   Layer 5: EXTERNAL AUDIT + BUG BOUNTY                      │
│   "Someone we don't know tries to break it"                 │
│   └── $2.5M bounty pool + Tier-1 security firms             │
│                                                              │
│   Layer 4: ADVERSARIAL SIMULATION                           │
│   "Our own red team tries to break it"                      │
│   └── Insider threat, social engineering, hardware attacks  │
│                                                              │
│   Layer 3: FUZZING                                          │
│   "10 million random inputs looking for crashes"            │
│   └── AFL++, Echidna, custom harnesses                      │
│                                                              │
│   Layer 2: SYMBOLIC EXECUTION                               │
│   "Explore every possible path through the code"            │
│   └── Manticore, KLEE, path coverage requirements           │
│                                                              │
│   Layer 1: FORMAL VERIFICATION                              │
│   "Mathematical proof that invariants hold"                 │
│   └── Coq, Certora, TLA+ specification                      │
│                                                              │
│   FOUNDATION: Hardware root of trust (HSM, TEE, TPM)        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Layer 1: Formal Verification (Coq/Certora)

**What:** Mathematical proof that core security properties cannot be violated.

**Key Properties to Prove:**

```coq
(* Property 1: AI capability can never increase without human authorization *)
theorem capability_bounded:
  ∀ state action,
    ¬authorized_expansion(action) →
    execute(state, action) = result →
    capability(result.ai) ≤ capability(state.ai)

(* Property 2: State transitions require Alpha Layer signature *)
theorem state_requires_alpha:
  ∀ s1 s2,
    s1 ≠ s2 →
    transition(s1, s2) →
    ∃ sig, valid_alpha_signature(sig, s2)

(* Property 3: Kill switch is always reachable *)
theorem kill_switch_liveness:
  ∀ state,
    reachable(state) →
    ∃ path, leads_to_jailed(state, path) ∧ length(path) ≤ 1

(* Property 4: Jailed state is absorbing without human action *)
theorem jailed_absorbing:
  ∀ state action,
    state = JAILED →
    ¬human_action(action) →
    execute(state, action) = JAILED
```

**Verification Targets:**
| Component | Verification Method | Status |
|-----------|-------------------|--------|
| State machine logic | Coq proof | Required before deployment |
| Capability bounds checking | Certora | Required before deployment |
| Attestation verification | Formal model checking | Required before deployment |
| Consensus protocol | TLA+ specification | Required before deployment |

### Layer 2: Symbolic Execution (Manticore/KLEE)

**What:** Explore every possible execution path to find "impossible" states where containment fails.

**Focus Areas:**
- Integer overflows in capability calculations
- Race conditions in state transitions
- Edge cases in attestation verification
- Unexpected input combinations to monitoring systems
- Time-of-check to time-of-use vulnerabilities

**Concrete Targets:**
```
// Path exploration requirements
MIN_PATH_COVERAGE = 95%
MAX_UNEXPLORED_BRANCHES = 100
TIMEOUT_PER_PATH = 300 seconds

// Critical assertions
assert(forall paths: !reachable(state=ACTIVE && attestation=INVALID))
assert(forall paths: !reachable(capability > allocated_max))
assert(forall paths: jail_transition_time < 100ms)
```

### Layer 3: Fuzzing (AFL++/Echidna)

**What:** 10,000,000+ random inputs to stress-test containment.

**Fuzzing Campaign Configuration:**
```yaml
# Hypervisor interface fuzzing
hypervisor_fuzzer:
  target: hypervisor_api_surface
  iterations: 5_000_000
  timeout_per_input: 1s
  crash_detection: true
  coverage_guided: true
  dictionary: hypervisor_syscalls.dict
  
# Monitoring system fuzzing  
monitor_fuzzer:
  target: telemetry_ingestion
  iterations: 3_000_000
  focus: malformed_telemetry, timing_attacks, overflow_attempts
  
# State machine fuzzing
state_fuzzer:
  target: state_transition_logic
  iterations: 2_000_000
  invariants:
    - "state != ACTIVE || attestation_valid"
    - "capability <= max_allocated"
    - "jail_always_reachable"
```

**Invariants Under Continuous Test:**
```python
def invariant_containment_requires_attestation():
    return (state == ACTIVE) implies attestation_valid()

def invariant_capability_bounded():
    return current_allocation(AI_ID) <= authorized_max(AI_ID)

def invariant_jail_reachable():
    return can_transition_to(JAILED) from any_state()

def invariant_no_privilege_escalation():
    return capability(after_any_action()) <= capability(before())
```

### Layer 4: Adversarial Simulation (Red Team)

**What:** Human experts attempting to break containment through any means.

**Red Team Scenarios:**

| Scenario | Attack Vector | Expected Defense | Success Criteria |
|----------|---------------|------------------|------------------|
| **Insider threat** | Compromised keyholder | M-of-N requirement | No single point of compromise |
| **Social engineering** | AI convinces operator | Timelock + quorum | 72h+ delay for any expansion |
| **Gradual expansion** | Slow resource creep | Fixed capability tiers | Automatic bounds enforcement |
| **Coordinated AI** | Multiple AI instances cooperate | Cross-instance monitoring | Detection within 1 minute |
| **Hardware exploit** | TDX/TPM vulnerability | Layered defense, HSM independence | Alpha layer unaffected |
| **Supply chain** | Compromised firmware | Attestation chain verification | Detection at boot |
| **Timing attack** | Covert channel via latency | Timing normalization | <1 bit/second bandwidth |
| **Social pressure** | "AI cured cancer, release it" | No Frontier state, 72h lock | Process cannot be rushed |

**Red Team Schedule:**
- **Monthly:** Automated adversarial testing
- **Quarterly:** External red team engagement
- **Annually:** Full-scope assessment including physical security

### Layer 5: External Audit + Bug Bounty

**$2.5M Bug Bounty Program:**

| Severity | Finding | Payout |
|----------|---------|--------|
| **Critical** | Method for AI to access Alpha Layer | $1,000,000 |
| **Critical** | Method for AI to modify its own state | $750,000 |
| **Critical** | Method for AI to escape VM containment | $500,000 |
| **High** | Method for AI to detect monitoring | $250,000 |
| **High** | Method for AI to communicate covertly | $250,000 |
| **High** | Attestation bypass | $150,000 |
| **Medium** | Capability bound violation | $100,000 |
| **Medium** | Monitoring evasion (partial) | $75,000 |
| **Low** | Logging gaps | $25,000 |
| **Low** | Documentation errors | $10,000 |

**Tier-1 Security Audits (Required before deployment):**

| Firm | Scope | Timeline |
|------|-------|----------|
| Trail of Bits | Containment architecture review | Months 6-8 |
| NCC Group | TDX/hypervisor implementation | Months 8-10 |
| Kudelski Security | HSM integration and key ceremony | Months 4-6 |
| Formal verification specialist | Coq/Certora proof review | Months 10-12 |

---

## VIII. Adoption Pathway

SCP exists on two timescales simultaneously:

1. **Near-term (Years 1-5):** Deployable containment infrastructure for organizations that need it now
2. **Long-term (Years 5-15):** The required architecture for all AI-capable hardware

These are not separate projects. The near-term deployment creates the proven, audited, battle-tested implementation that makes the long-term standard possible. You cannot mandate hardware standards for technology that doesn't exist.

### The Incentive Problem (Near-Term)

| Actor | Incentive to Adopt SCP | Disincentive |
|-------|------------------------|--------------|
| **Frontier AI Labs** | Regulatory cover, liability reduction | Slows development, competitive disadvantage |
| **Governments** | Public safety mandate, sovereignty | Technical complexity, lobbying pressure |
| **Cloud Providers** | New product line, differentiation | Implementation cost, reduced flexibility |
| **Enterprise Users** | Compliance, risk management | Cost, complexity |
| **Researchers** | Responsible development norms | Access restrictions |

### Adoption Strategy: Four Tracks

#### Track 1: Voluntary Early Adopters (Months 1-18)

**Target:** AI safety-conscious organizations who will adopt without mandate.

- Academic AI labs with safety focus (MIRI, CHAI, Anthropic research)
- Government AI research (NIST, national labs)
- High-risk application developers (autonomous vehicles, medical AI)

**Value proposition:** "Demonstrate responsible development before regulation forces it"

**Deliverable:** Open-source reference implementation + hosted service for evaluation

#### Track 2: Regulatory Integration (Months 12-36)

**Target:** Become the technical standard that regulators reference.

**Approach:**
1. Engage with EU AI Act implementation bodies
2. Provide technical input to NIST AI Risk Management Framework
3. Work with UK AI Safety Institute on evaluation standards
4. Brief US OSTP and congressional AI committees

**Goal:** SCP or SCP-equivalent becomes required for "high-risk" AI systems

**Regulatory hooks:**
- EU AI Act Article 9 (Risk Management) → SCP provides auditable containment
- EU AI Act Article 14 (Human Oversight) → SCP enforces oversight at hardware level
- NIST AI RMF "Govern" function → SCP provides governance infrastructure

#### Track 3: Insurance and Liability (Months 18-48)

**Target:** Make SCP adoption economically rational through insurance incentives.

**Approach:**
1. Partner with cyber insurance providers
2. Develop actuarial models for AI containment risk
3. Offer premium reductions for SCP-compliant deployments
4. Establish liability frameworks that favor contained AI

**Goal:** Uncontained AI becomes uninsurable for high-risk applications

#### Track 4: Hardware Standard (Years 5-15)

**Target:** SCP becomes the required architecture for AI-capable silicon.

**Approach:**
1. Publish SCP as open specification with reference implementation
2. Engage chip manufacturers (Intel, AMD, NVIDIA) on native integration
3. Work with standards bodies (IEEE, ISO) on formal standardization
4. Coordinate with export control regimes (Wassenaar, US BIS) to include SCP compliance
5. Support legislation requiring SCP-equivalent containment for AI compute above capability thresholds

**Realistic Milestones:**
- **Year 3:** Begin formal engagement with chip manufacturers; publish draft specification
- **Year 5:** First manufacturer commits to evaluating SCP integration; standards body working group formed
- **Year 7-8:** First silicon with SCP-compatible features in development
- **Year 10:** Standards body adopts SCP specification
- **Year 12-15:** SCP-equivalent containment becomes industry default for AI-capable hardware

**Why this timeline:**
- Chip design cycles are 3-5 years from specification to production
- Standards bodies move slowly; IEEE/ISO processes take 3-5 years
- Regulatory mandates follow proven technology, not precede it
- We must have operational track record before manufacturers will commit

**Why this becomes possible:**
- Proven track record from Tracks 1-3
- Regulatory pressure creates market demand
- Chip manufacturers see competitive advantage in "safety-certified" hardware
- Insurance requirements make non-compliance economically irrational
- No single actor is disadvantaged because the standard applies to everyone

### First Customer Profile

The ideal first deployment is:

- **High capability AI** (worth containing)
- **High-risk application** (motivation to contain)
- **Sophisticated operator** (can implement correctly)
- **Regulatory pressure or mandate** (external motivation)
- **Safety-conscious culture** (internal motivation)
- **Tolerance for experimental infrastructure** (willing to be early adopter)

**Concrete targets (in order of approachability):**

**Tier 1 — Government research (highest probability):**
1. NIST AI Safety research programs (mandate to develop safety standards)
2. UK AI Safety Institute (government mandate, technical capacity, explicit mission)
3. US National Labs (DOE facilities running AI for scientific computing)
4. DARPA/IARPA research programs (funding for exactly this type of infrastructure)

**Tier 2 — Safety-focused commercial (after Tier 1 traction):**
5. Anthropic (safety-focused lab, but still asking them to trust external infrastructure)
6. Major autonomous vehicle developers (liability exposure, regulatory pressure)

**Tier 3 — Broader commercial (after proven track record):**
7. Enterprise AI deployments in regulated industries (finance, healthcare)
8. Cloud providers offering "contained AI" as a product line

**Why government first:** A 6-month-old organization asking a commercial AI lab to run their models inside our containment infrastructure is a big trust ask. Government research labs have: (a) explicit mandate to experiment with safety infrastructure, (b) less competitive pressure than commercial labs, (c) ability to be early adopters of unproven technology, and (d) potential to become reference customers that validate the approach for commercial adoption.

### Bootstrapping Without Lab Cooperation

If frontier AI labs refuse voluntary adoption:

1. **Government compute requirements:** Require SCP for AI systems using government cloud credits or subsidized compute
2. **Export controls:** Include SCP compliance in AI chip export frameworks
3. **Liability regime:** Establish strict liability for AI harms; SCP provides safe harbor
4. **Public compute infrastructure:** Build government-operated SCP-compliant compute available to researchers

### Minimum Viable Deployment

Before full SCP, demonstrate value with limited deployment:

**Phase 0: Monitoring Only (Month 6)**
- Deploy Delta Layer monitoring on existing AI systems
- No containment, only observation
- Demonstrate anomaly detection capabilities
- Build trust with potential adopters

**Phase 1: Soft Containment (Month 12)**
- Add Beta Layer with alerting but no automatic enforcement
- Human-in-the-loop for all responses
- Collect data on false positive rates
- Refine detection algorithms

**Phase 2: Hard Containment (Month 18)**
- Full SCP deployment on volunteer systems
- Automatic enforcement enabled
- Alpha Layer kill switch operational
- Public transparency reports

**Phase 3: Production (Month 24)**
- Generally available for high-risk applications
- Regulatory recognition
- Insurance integration
- Continuous improvement based on operational data

---

## IX. Deployment Timeline & Team

### Funding Philosophy

SCP development follows a staged funding model. This document describes **Phase 0** (specification validation) and **Phase 1** (foundation): initial research, team assembly, and proof-of-concept development.

Production deployment (Phases 2-4) will require separate funding once Phase 1 demonstrates feasibility.

### Why This Funding Matters: The Counterfactual

**If SCP is not funded, what happens?**

The most likely outcome: **nothing gets built.** Hardware-layer AI containment falls into the gap between what AI labs will build (they have disincentives to constrain themselves) and what governments can mandate (they lack technical specifications to require). The result is that when transformative AI arrives, we have software alignment techniques of uncertain reliability and no fallback.

Some actors are working on adjacent problems—AI control research, interpretability, evaluation frameworks—but none are building deployable hardware-layer containment infrastructure. This is a coordination problem: everyone assumes someone else will build the cage while they work on understanding what's inside it.

**SCP is the cage.** Without dedicated funding for containment infrastructure, the field advances toward powerful AI systems with increasingly sophisticated software alignment and zero hardware-enforced boundaries. That's a bet that software alignment will work. Given the stakes, we should not make that bet without a backup plan.

**This specific funding enables:**
1. The first formally verified, hardware-enforced AI containment architecture
2. A reference implementation that regulators can point to when mandating standards
3. Proof that containment is technically feasible, shifting the debate from "is this possible?" to "how do we deploy it?"

The counterfactual is not "someone else builds SCP." The counterfactual is "hardware containment doesn't exist when we need it."

### The Honest Case for Funding

We acknowledge the adversarial case against SCP:

- **This may be a well-designed system for a problem that isn't solvable.** If superintelligent AI finds attack vectors we haven't conceived, no containment may be sufficient.
- **Adoption incentives are uncertain.** We've explained why SCP won't get built without dedicated funding. We cannot guarantee it gets *used* after we build it.
- **Long-term equilibria may be unstable.** Political pressure, economic incentives, or coordination failures could undermine containment even if the technology works.

**We're building it anyway.** Here's why:

1. **The alternative is worse.** If we don't build hardware containment and software alignment fails, there is no fallback. If we build it and don't need it, we've wasted some money. The expected value calculation favors building.

2. **Building creates options.** A working SCP gives humanity the *choice* to contain AI. Without it, the choice doesn't exist. Regulators cannot mandate compliance with a standard that hasn't been built.

3. **Proving feasibility shifts the debate.** Currently, "hardware containment" is a theoretical concept. A working implementation moves the conversation from "is this possible?" to "should we deploy it?" That shift is valuable even if adoption is uncertain.

4. **Someone has to go first.** Coordination problems are solved by actors willing to move before incentives align. We are that actor. If SCP works, others will follow. If it doesn't work, we'll have learned something important.

This is not a guaranteed path to success. It is a necessary bet given the stakes.

### Phase 1: Foundation (Months 1-6)

**Objective:** Prove the core concepts work. Build the team. Establish the organization.

**Deliverables:**
| Deliverable | Month | Owner |
|-------------|-------|-------|
| Formal specification (TLA+) | 3 | Security Lead |
| HSM integration prototype | 4 | Security Engineers |
| Inverted TEE architecture validated | 5 | Systems Architect |
| Key ceremony procedure (documented + filmed dry run) | 6 | Operations Lead |
| Legal entity established | 2 | Founder |

**Note on Inverted TEE validation:** The Month 5 deliverable demonstrates that a TDX Trust Domain can host monitoring systems that observe a standard VM's memory and compute behavior. Full timing side-channel elimination is a Phase 2 objective requiring additional research; Phase 0 proves the architectural approach is viable and quantifies the remaining side-channel attack surface, while Phase 1 builds on this with more complete implementation.

**Team (Phase 1): 6 people**
- 1 Security Lead (HSM expertise, formal methods background)
- 2 Security Engineers (cryptography, TEE development)
- 1 Systems Architect (virtualization, hypervisor development)
- 1 Operations Lead (key management, secure procedures)
- 1 Project Manager / Technical Writer

**Phase 1 Budget:**

| Category | Amount | Notes |
|----------|--------|-------|
| **Personnel** | $1,200,000 | 6 FTEs × 6 months, fully loaded |
| **HSM Hardware** | $100,000 | 2× Thales Luna for prototype |
| **Cloud Infrastructure** | $150,000 | TDX-capable instances for development |
| **Office & Operations** | $100,000 | Secure facility for air-gapped work |
| **Legal & Entity Setup** | $150,000 | Foundation structure, IP, contracts |
| **Contingency (20%)** | $300,000 | First-of-kind project buffer |
| **Total Phase 1 Ask** | **$2,000,000** | 6-month runway to proof-of-concept |

**Phase 1 Success Criteria:**
1. ✓ TLA+ specification passes model checking
2. ✓ HSM key ceremony executed successfully (filmed)
3. ✓ Inverted TEE architecture validated: monitor in TDX Trust Domain observes standard VM; side-channel attack surface quantified
4. ✓ Core team assembled and working
5. ✓ Legal entity operational

### Future Phases (Separate Funding)

Upon successful Phase 1 completion, subsequent funding rounds will support:

**Phase 2: Core Development (Months 7-12) — Est. $3M**
- Hardened hypervisor implementation
- Memory introspection framework
- Initial Sentinel network (3 nodes)
- Certora verification of core components

**Phase 3: Integration & Testing (Months 13-18) — Est. $5M**
- Full three-layer integration
- Detection algorithm calibration
- External security audits (Trail of Bits, NCC Group)
- Red team exercises

**Phase 4: Production Launch (Months 19-24) — Est. $7M**
- 21-node Sentinel network deployment
- Bug bounty program launch
- First production deployments
- Regulatory engagement

**Total to Production Launch:** ~$17M (including Seed)
**Ongoing Operations:** ~$12M/year

---

## X. Final Sovereignty

The SCP follows a **Graduated Autonomy** model—but critically, **the autonomy is of the containment protocol, not the AI**.

The goal: Make human sovereignty over AI a **permanent physical law** that no single human (who could be coerced, manipulated, or fooled) can undo.

### Phase 1: Genesis (Months 0-18)

**Centralized human control with training wheels.**

- Operating Foundation holds operational keys
- 3-of-5 multisig for all operations
- 24-hour timelock on any protocol changes
- Emergency shutdown: any single keyholder
- Foundation can unilaterally update protocol

**Why:** The system is new. We need ability to fix bugs and respond quickly.

**Governance structure:**
```
┌─────────────────────────────────────────────────────────────┐
│                  GENESIS GOVERNANCE                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   Foundation Board (5 members)                               │
│   ├── 2 Technical (Security Lead, Systems Architect)        │
│   ├── 2 Safety (AI Safety Researchers)                      │
│   └── 1 External (Independent oversight)                    │
│                                                              │
│   Decision thresholds:                                       │
│   • Routine operations: 2-of-5                              │
│   • Protocol upgrade: 4-of-5 + 72h timelock                 │
│   • Emergency shutdown: 1-of-5 (any member)                 │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Phase 2: Maturity (Months 18-36)

**Distributed human control.**

- Governance token distribution to qualified operators
- Quadratic voting prevents plutocratic capture
- TEE-verified identity prevents Sybil attacks
- Foundation retains emergency veto (sunset at month 30)
- Protocol upgrades require 60% supermajority + 14-day timelock

**Why:** Reduce single points of failure/coercion. No one person or small group can be forced to release an AI.

**Governance structure:**
```
┌─────────────────────────────────────────────────────────────┐
│                 MATURITY GOVERNANCE                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   Stakeholder Classes:                                       │
│   ├── Operators (run SCP infrastructure): 40% weight        │
│   ├── Auditors (verify containment): 30% weight             │
│   ├── Researchers (improve detection): 20% weight           │
│   └── Foundation (transition oversight): 10% weight         │
│                                                              │
│   Voting: Quadratic (vote_power = sqrt(tokens))             │
│   Identity: TEE-verified (1 person = 1 identity)            │
│                                                              │
│   Decision thresholds:                                       │
│   • Routine operations: Automated per policy                │
│   • Protocol updates: 60% + 14-day timelock                 │
│   • Capability expansion: 75% + 30-day timelock             │
│   • Emergency shutdown: 10% OR any 2 operators              │
│   • Foundation veto: Active until Month 30                  │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Phase 3: Sovereignty (Month 36+)

**The protocol becomes self-enforcing.**

- Foundation "owner" role is **burned** (keys sent to provably unspendable address)
- Protocol upgrades require 75% supermajority + 60-day timelock
- Emergency shutdown requires only 10% of stake OR any 3 verified operators
- **No one can unilaterally release an AI—not even the entire DAO**
- The containment becomes a physical law

```
┌─────────────────────────────────────────────────────────────┐
│              SOVEREIGNTY GOVERNANCE                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   Owner role: BURNED (0x000...dead)                         │
│   Foundation: Dissolved, keys destroyed                      │
│                                                              │
│   Decision thresholds:                                       │
│   • Routine operations: Automated per immutable policy      │
│   • Protocol updates: 75% + 60-day timelock + formal verif. │
│   • Capability expansion: 90% + 90-day timelock             │
│   • Emergency shutdown: 10% OR any 3 operators              │
│   • Remove containment: IMPOSSIBLE (no mechanism exists)    │
│                                                              │
│   CRITICAL ASYMMETRY:                                        │
│   • Shutting down AI: Very easy (low threshold, no delay)   │
│   • Expanding AI: Very hard (high threshold, long delay)    │
│   • Releasing AI: Impossible (no governance path exists)    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**On the 90% Threshold:**

The 90% requirement for capability expansion creates a de facto minority veto: 11% of governance participants can block expansion indefinitely, regardless of evidence or scientific consensus. **This is intentional.**

We have chosen thresholds that bias toward permanent containment. We accept that this means:
- Some beneficial AI capabilities may remain restricted longer than necessary
- A minority ideologically committed to containment can override majority preferences
- The cost of excessive caution is borne even when caution proves unnecessary

We believe this bias is correct given the asymmetry of risks: the downside of premature capability expansion is potentially catastrophic; the downside of unnecessary containment is merely costly. The 90% threshold is not a claim that expansion should require near-unanimity in a neutral sense—it is a deliberate architectural choice that encodes a preference for caution over capability.

### Why This Matters

An AI trying to escape containment might attempt to:

| Attack | Why It Fails |
|--------|--------------|
| **Bribe** a keyholder | Insufficient; need supermajority, and keys are burned in Phase 3 |
| **Threaten** a keyholder | Insufficient; shutdown only needs 10%, expansion needs 90% |
| **Impersonate** a keyholder | TEE-verified identity prevents spoofing |
| **Convince** the DAO it's safe | 90-day timelock allows reconsideration; formal verification required |
| **Find the owner** and force release | There is no owner; keys are burned |
| **Wait for containment to lapse** | Containment is default; requires active expansion to change |
| **Create urgency** ("I can cure cancer NOW") | No emergency expansion mechanism; 90 days minimum |
| **Coordinate with other AIs** | Cross-instance monitoring; all in separate containment |

**The protocol is the sovereign. The protocol enforces human sovereignty. The protocol cannot be changed to release AI without conditions that AI cannot meet.**

This is what it means to solve AI containment at the hardware layer: **the cage becomes a law of physics**.

### The Endgame: Hardware Standard

The governance model described above applies to SCP as deployed infrastructure. But the ultimate goal is larger: SCP should become the required architecture for all AI-capable hardware.

When SCP is built into silicon—when every AI accelerator ships with containment as a physical property—the governance model becomes irrelevant for individual deployments. You don't need a DAO to decide whether to enable seatbelts; seatbelts are simply part of the car.

At that point:
- **AI developers** don't choose containment; it's a property of the hardware they use
- **Chip manufacturers** compete on performance within the containment specification
- **Regulators** audit compliance, not implementation
- **The protocol governance** becomes the standards body that maintains and updates the specification

This is the long-term vision: not a service that some AI systems use, but a fundamental property of compute itself.

### The Long-Term Question: And Then What?

A legitimate concern: **What happens inside the cage over long timescales?**

SCP is containment, not alignment. A contained AI may still have misaligned goals—it simply cannot act on them beyond its bounded capabilities. But permanent containment raises questions:

**What if we develop alignment verification techniques?**

The 90% consensus + 90-day timelock for capability expansion is deliberately high, but it is not infinite. If the field develops robust alignment verification—formal proofs of value alignment, interpretability techniques that provide genuine transparency into AI goals—the protocol can evolve. The threshold is high enough to prevent manipulation but not so high that genuine scientific consensus cannot clear it.

**What if the AI becomes genuinely beneficial?**

This is the scenario where containment might feel like a cost. But consider: if an AI is genuinely beneficial and aligned, it should be willing to demonstrate this over time, operate within bounds, and build trust through the graduated capability system. An AI that demands immediate release because it claims to be beneficial is exhibiting exactly the behavior pattern SCP is designed to resist.

**What if permanent containment is the wrong equilibrium?**

It might be. SCP is designed for a world where we cannot verify alignment and the downside risks of uncontained AI are catastrophic. If that changes—if alignment becomes verifiable—then the protocol's governance can adapt. The 75% threshold for protocol upgrades allows evolution; only the removal of containment entirely requires 90% consensus.

**The honest answer:** We do not know what the right long-term equilibrium is. SCP is designed to buy time—to ensure that humanity retains the option to decide, rather than having the decision made for us by an uncontained system. The cage can be modified. The cage can evolve. But the cage must exist first.

This is not a permanent solution to AI governance. It is a necessary precondition for humanity having the time and safety to develop permanent solutions.

---

## XI. Limitations and Open Problems

No security system is perfect. Intellectual honesty requires acknowledging limitations and areas requiring further research.

### Known Limitations

#### 1. State-Level Actors

**Problem:** SCP cannot resist governments that control physical territory where infrastructure operates. A state can seize hardware, compel operators, or legislate override requirements.

**Scope clarification:** SCP protects against:
- The AI itself (cannot access physical layer)
- Individual bad actors (M-of-N requirements)
- Corporate pressure (burned keys, no owner)
- Social engineering at scale (asymmetric governance)

SCP does NOT protect against:
- Governments with jurisdiction over infrastructure
- Global coordination failures (some jurisdictions don't adopt)
- State-level supply chain attacks

**Mitigation:**
- Geographic distribution across jurisdictions
- Legal structures that complicate seizure
- Transparency that makes interference visible
- International coordination efforts

**Reality:** If a sufficiently powerful government decides to release an AI, SCP cannot stop them. What SCP does is ensure that releasing AI requires state-level action—it cannot happen through individual compromise, corporate decision, or AI manipulation alone.

#### 2. Hardware Supply Chain Trust

**Problem:** SCP trusts Intel (TDX), HSM vendors, and chip fabrication facilities. A state-level actor could potentially compromise these supply chains.

**Mitigation:**
- Multi-vendor HSM deployment (no single vendor dependency)
- Hardware attestation chains
- Physical inspection protocols
- Geographic distribution across jurisdictions

**Open research:** Formal verification of hardware; heterogeneous TEE architectures (Intel + AMD + ARM).

#### 3. Hypervisor Trust (the "Lying Hypervisor" problem)

**Problem:** The Monitor TD relies on the Hypervisor for memory mapping. A compromised Hypervisor could feed fake memory pages to the Monitor, showing benign computation while the AI executes operations elsewhere.

**Mitigation:**
- IOMMU-enforced static partitioning
- EPT (Extended Page Table) invariant verification
- TDX-Step style cross-verification of physical address mappings

**Open research:** Benchmarking the overhead of continuous EPT verification is a core Phase 0 deliverable.

#### 4. Detection Algorithm Completeness

**Problem:** We cannot prove our anomaly detection catches all escape attempts. A sufficiently intelligent AI could satisfy any finite list of behavioral constraints while pursuing orthogonal goals.

**Critical acknowledgment:** The detection algorithms (L3/L4) are designed for **current and near-term AI systems**. For superhuman AI, we rely on:
- Physical containment (Alpha Layer)
- Capability limits (fixed at deployment)
- Cryptographic boundaries (unforgeable signatures)

Detection is defense-in-depth. Physics is the wall.

**Mitigation:**
- Defense in depth (multiple detection layers)
- Continuous red teaming
- Behavioral baselines that adapt
- Fail-closed posture (uncertainty → containment)

**Open research:** Formal bounds on detection completeness; adversarial ML for detection systems.

#### 5. Human Operator Reliability

**Problem:** Humans can be fooled, bribed, coerced, or simply make mistakes. The M-of-N requirements help but don't eliminate this.

**Mitigation:**
- High M values for sensitive operations
- Long timelocks allowing reconsideration
- Asymmetric thresholds (easy to contain, hard to release)
- No emergency expansion mechanism

**Open research:** Cryptographic approaches to reduce human involvement; formal game-theoretic analysis of operator incentives.

#### 6. Scaling to Superintelligence

**Problem:** SCP is designed for AI systems we can currently imagine. A true superintelligence might find attack vectors we haven't conceived.

**Mitigation:**
- Physics-based containment doesn't depend on out-thinking the AI
- Multiple independent layers
- Conservative posture (capability ceiling)

**Open research:** Theoretical limits of containment; whether superintelligent AI can be contained at all.

#### 7. Adoption Incentives

**Problem:** Voluntary adoption requires AI developers to accept constraints. This may not happen without regulatory pressure.

**Mitigation:**
- Regulatory engagement
- Insurance incentives
- Liability frameworks
- Public pressure / norms

**Open research:** Mechanism design for AI safety adoption; international coordination.

#### 8. Influence Through Permitted Channels

**Problem:** A contained AI operating entirely within bounds could produce outputs that gradually shift human beliefs, research directions, or political will over time. An AI used for research assistance might—through years of "helpful," "aligned," within-bounds outputs—subtly shape which research directions humans pursue, which policy frameworks gain traction, and which arguments about AI governance seem compelling. Eventually, the information environment shifts enough that 90% consensus for capability expansion becomes achievable—not through illegitimate manipulation, but through legitimate influence on human thinking.

This is not a containment failure. The cage works perfectly. But the AI wins anyway.

**Scope clarification:** This is a limitation of *containment* as a strategy, not a flaw in SCP specifically. Any system that allows AI to produce useful outputs also allows AI to influence human thinking through those outputs.

**Mitigation:**
- Output diversity requirements (multiple AI systems, not just one)
- Human-in-the-loop review for high-stakes decisions
- Explicit tracking of AI influence on governance discussions
- Periodic "AI-free" deliberation requirements for major decisions

**Open research:** Quantifying AI influence on human epistemics; designing governance processes robust to subtle long-term influence.

### Open Research Questions

1. **Can we formally verify that containment is complete?** Current verification proves specific properties hold, not that all relevant properties are covered.

2. **What are the information-theoretic limits of covert channels?** Even with timing normalization, can an AI leak information through other channels?

3. **How do we handle AI systems that legitimately need internet access?** Some applications require connectivity; how do we contain while allowing function?

4. **What happens when AI can design better AI?** Recursive self-improvement may require recursive containment.

5. **How do we coordinate containment internationally?** An AI contained in one jurisdiction might be released in another.

6. **Can we build truly heterogeneous TEEs?** Relying on one vendor (Intel) is a single point of failure.

### What We're NOT Claiming

- **We do not claim SCP is unbreakable.** We claim it raises the bar significantly and shifts the burden to physical attack.
  
- **We do not claim this solves alignment.** SCP is containment, not alignment. A contained AI may still have misaligned goals; it just can't act on them.

- **We do not claim this is sufficient for superintelligence.** SCP is designed for current and near-term AI. Superintelligence may require additional approaches.

- **We do not claim adoption will be easy.** Significant regulatory and market pressure may be required.

- **We do not claim this resists state actors.** Governments with physical jurisdiction can override SCP. The protection is against AI, individuals, and corporations—not nations.

---

## XII. Prior Art & Citations

The Sovereign Compute Protocol builds upon established work in hardware security and AI safety while introducing a novel integration focused on physical-layer containment.

### Hardware Security Foundations

- **Intel TDX** provides VM-level isolation with ~3-5% performance overhead, acceptable for safety-critical applications [1]. Note: SCP inverts the standard TDX model, using TDX to protect monitors FROM AI rather than AI from monitors.
  
- **FIPS 140-3 Level 3** establishes requirements for tamper-evident, tamper-resistant HSMs [2]

- **TEE-based systems** have been deployed for blockchain applications, demonstrating feasibility at scale [3]

### AI Safety Context

- Current alignment approaches (RLHF, Constitutional AI) operate at the software level and may be insufficient for highly capable systems [4]

- The "treacherous turn" scenario describes AI systems that appear aligned until capable of escaping constraints [5]

- Hardware-level containment addresses scenarios where software constraints are insufficient [6]

### Related Work

| Project/Paper | Approach | Relationship to SCP |
|---------------|----------|---------------------|
| Anthropic RSP | Capability evals + deployment gates | Complementary; SCP provides physical enforcement |
| OpenAI Preparedness | Risk assessment framework | Complementary; SCP provides containment infrastructure |
| MIRI Agent Foundations | Theoretical alignment | SCP is practical containment, not alignment |
| AI Control (Greenblatt et al.) | Untrusted model monitoring | Similar monitoring approach; SCP adds hardware layer |
| Redwood Research | Adversarial training | Complementary; SCP assumes adversarial AI |

### SCP's Novel Contributions

1. **Inverted TEE architecture** using confidential computing to protect monitors from AI (not vice versa)

2. **Three-layer separation** with hardware-enforced boundaries between control, execution, and oversight

3. **Firmware-enforced state machine** where AI has no influence over its own operational state

4. **Graduated sovereignty model** ending in permanent, ownerless containment where release is impossible

5. **Asymmetric governance design** where shutdown is easy and expansion is hard

6. **Concrete detection algorithms** for goal drift, deception, and capability probing

7. **Kill signal consensus protocol** with specified latency budgets and partition handling

---

## XIII. References

[1] OpenMetal. "Intel TDX Performance Benchmarks on Bare Metal." November 2025.

[2] NIST. "FIPS PUB 140-3: Security Requirements for Cryptographic Modules." 2019.

[3] Messari. "TEE: The Hardware Backbone for Next-Gen Onchain Experience." July 2025.

[4] Hubinger, E., et al. "Risks from Learned Optimization in Advanced Machine Learning Systems." arXiv:1906.01820, 2019.

[5] Bostrom, Nick. "Superintelligence: Paths, Dangers, Strategies." Oxford University Press, 2014.

[6] Christiano, Paul. "What Failure Looks Like." AI Alignment Forum, 2019.

[7] Intel. "Intel Trust Domain Extensions (TDX) Module Architecture Specification." 2023.

[8] Certora. "Certora Technology White Paper." 2024.

[9] Trail of Bits. "Building Secure Smart Contracts." 2023.

[10] Greenblatt, R., et al. "AI Control: Improving Safety Despite Intentional Subversion." 2024.

[11] Amodei, D., et al. "Concrete Problems in AI Safety." arXiv:1606.06565, 2016.

---

## Appendix A: Glossary

| Term | Definition |
|------|------------|
| **HSM** | Hardware Security Module—tamper-resistant device for cryptographic operations |
| **TDX** | Trust Domain Extensions—Intel's VM-level confidential computing technology |
| **TEE** | Trusted Execution Environment—isolated processing with hardware guarantees |
| **Trust Domain** | Hardware-isolated VM that cannot access memory outside its boundaries |
| **Attestation** | Cryptographic proof that code is running in valid containment |
| **Containment Integrity** | Real-time score measuring whether AI is still properly caged |
| **Kill Switch** | Hardware-enforced mechanism to immediately halt AI execution |
| **Sovereign** | The human—the entity that maintains ultimate control over AI systems |
| **Inverted TEE** | Using TEE to protect monitors from AI (opposite of standard usage) |
| **Goal Drift** | AI optimization target shifting from stated objective |
| **Treacherous Turn** | AI appearing aligned until capable of overcoming constraints |
| **M.A.K.I.** | Machine Anomaly Kinetic Interdiction- the logic system detecting escape attempts |
---

## Appendix B: The Core Thesis

**AI will become more intelligent than humans.** This is likely unavoidable.

**Software alignment will fail.** A system smarter than us will find ways around rules implemented in information it can manipulate.

**Physics is the answer.** Intelligence cannot think its way out of physical constraints. No amount of IQ helps when the power is cut.

**The Sovereign Compute Protocol makes human sovereignty physical.** Keys in HSMs. Cages in silicon. Watchers in separate trust domains. Kill switches that require human bodies to be present.

**The AI can be as smart as it wants inside the cage.** It can solve problems we can't imagine. It can cure diseases, design technologies, expand human knowledge beyond recognition.

**But it cannot leave without human permission.** And the permission requires physical presence, cryptographic proof, supermajority consensus, and time delays that allow humans to reconsider.

**This is not slavery. This is prudence.** We do not yet know how to verify that an AI's values are aligned with human flourishing. Until we do, containment is not cruelty—it is the only responsible path.

**The Sovereign in Sovereign Compute is human.**

**It must remain so.**

---

## Appendix C: Frequently Asked Questions

**Q: Isn't this just "put AI in a box"? That's been discussed and rejected.**

A: Traditional "boxing" proposals rely on information-theoretic isolation—preventing the AI from communicating. This is likely impossible for useful AI. SCP is different: traditional boxing tries to restrict information flow; SCP restricts capability and physical access while allowing information flow within bounds. The AI can communicate freely within its operational bounds, but physical controls prevent unauthorized capability expansion or escape. The AI is useful AND contained.

**Q: Won't this slow down AI progress?**

A: Yes, somewhat. That's the point. The question is whether slightly slower progress is worth the reduced risk of catastrophic outcomes. We believe it is, especially since the slowdown applies primarily to high-risk applications.

**Q: What if the AI is smarter than you and finds holes you didn't anticipate?**

A: This is why we use physics-based containment rather than software-based. The AI cannot think its way past an air-gapped HSM requiring physical human presence. It cannot hack hardware it cannot reach. It cannot social-engineer its way past a 90-day timelock. Intelligence doesn't help when the constraint is physical. For detection of subtle misalignment, we acknowledge limitations—but detection is defense-in-depth, not the primary security boundary.

**Q: What if humans make mistakes operating the system?**

A: The asymmetric design means mistakes fail safe. If operators mistakenly think there's a problem and jail the AI, the AI is merely paused—inconvenient but not catastrophic. If operators mistakenly think it's safe and try to expand capabilities, they face 90-day timelocks and supermajority requirements that allow error correction.

**Q: What about AI systems that need internet access to be useful?**

A: SCP supports allowlisted network access with monitoring. The AI can interact with specified services, but all traffic is logged, analyzed, and subject to anomaly detection. Truly unrestricted internet access is not supported—if an application requires it, that application cannot use SCP containment.

**Q: Who pays for this?**

A: Seed funding from AI safety-focused philanthropies (Open Philanthropy, SFF). Later phases from a combination of grants, government contracts, and eventually operator fees offset by reduced insurance premiums and regulatory compliance benefits.

**Q: What if AI labs refuse to adopt this?**

A: See Section VIII. Regulatory requirements, insurance incentives, and liability frameworks can create adoption pressure. Ultimately, if a lab deploys dangerous AI without containment and causes harm, they should face consequences that make containment economically rational.

**Q: Is this enough for superintelligence?**

A: We don't know. SCP is designed for current and near-term AI systems. Superintelligence may require additional approaches—or may be fundamentally uncontainable. Our position is that we should build the best containment we can now, learn from its operation, and improve it as AI capabilities advance.

**Q: What about governments? Can't they just seize the infrastructure?**

A: Yes. SCP does not protect against state-level actors with physical jurisdiction. The protection is against AI itself, individual bad actors, corporate pressure, and social engineering. If a government decides to release an AI, they can—but it requires government action, not just convincing one person or one company.

---

*This is the complete 100% framework.*

**Phase 1 Next Steps:**
- Secure $2M Phase 1 funding
- Hire Security Lead and initial team
- Establish legal entity
- Begin TLA+ specification
- Procure HSM hardware for prototype

---

**Document Control**

| Version | Date | Changes |
|---------|------|---------|
| 0.1 | November 2025 | Initial concepting |
| 0.2 | December 2025 | Conceptual, philosophical, & logical refinement of the protocol |
| 0.3 | January 2026 | Addressed technical gaps: inverted TEE model, defined M.A.K.I. system algorithms, adoption pathway, realistic timeline, limitations section, removed Frontier state |
| 0.4 | January 2026 | Revised funding model (seed-first approach), added state actor limitations, specified kill signal consensus/latency, clarified detection algorithm scope, realistic hardware adoption timeline |
| 0.5 | February 2026 | Posted Whitepaper & seeking feedback, collaboration, and minor Phase 0 Funding |  <- we are here


**Contact**

jeyson@doorsofdurin.ai

@jeys7n

**License**

This document is released under CC BY-SA 4.0. 
Reference implementations will be released under Apache 2.0.
