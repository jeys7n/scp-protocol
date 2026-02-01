# Sovereign Compute Protocol (SCP)

**Hardware-Enforced Human Sovereignty Over Artificial Intelligence**

---

## The Core Thesis

AI cannot think without compute. Compute requires silicon. Silicon is physical. Humans control the physical world.

SCP establishes human sovereignty over AI systems at the only layer that cannot be abstracted away: **hardware**. Through cryptographic controls in tamper-resistant HSMs, TEE-isolated execution environments, and distributed human oversight, SCP ensures no AI system can operate, expand, or persist without continuous human authorization.

This is not an alignment strategy. This is a **physical constraint**, dubbed "the Maki constraint", encoded in silicon.

> *this core constraint is named after Maki Zenin, whose 'Heavenly Restriction' sacrifices cursed energy for physical dominance. This mirrors our thesis that physical reality must overpower software complexity.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                 SOVEREIGN COMPUTE PROTOCOL                   │
├─────────────────────────────────────────────────────────────┤
│   ALPHA LAYER — "The Keys"                                   │
│   Air-gapped HSMs, physical key ceremonies, kill switch      │
│                           ↓                                  │
│   BETA LAYER — "The Cage"                                    │
│   Inverted TEE: AI in standard VM, monitors protected by TDX │
│                           ↓                                  │
│   DELTA LAYER — "The Watchers" (M.A.K.I system)                               │
│   Distributed sentinel network, consensus-based alerting     │
│                           |                                  │
│   LAYER 0 — "The Foundation"                                 │
│   TPM attestation, measured boot, hardware root of trust     │
└─────────────────────────────────────────────────────────────┘
```

**Key Innovation:** The *inverted TEE model*. Standard confidential computing protects guests from hosts. SCP inverts this—the AI runs in a standard VM with full host visibility, while monitoring systems run inside TDX Trust Domains protected from AI compromise.

---

## Key Properties

| Property | Mechanism |
|----------|-----------|
| **Kill switch latency** | <100ms from any single keyholder |
| **Capability expansion** | 90% consensus + 90-day timelock |
| **Emergency shutdown** | 10% threshold OR any 3 operators |
| **Final state** | Owner keys burned; no release mechanism exists |

**Critical asymmetry:** Shutting down AI is easy. Expanding AI is hard. Releasing AI is impossible.

---

## Repository Structure

```
scp-protocol/
├── README.md                 # You are here
├── FUNDING.md                # $120k Phase 0 proposal
├── LICENSE                   # Apache 2.0
├── docs/
│   └── whitepaper.md         # Full technical specification (2,100+ lines)
├── spec/
│   └── READMEspec.md         # TLA+ formal specification (in development)
├── research/
│   └── literature-review.md  # Prior art and related work
└── poc/
    └── READMEpoc.md          # Proof-of-concept status
```

---

## Current Status

| Component | Status |
|-----------|--------|
| Whitepaper | ✅ Complete (v0.5) |
| TLA+ Specification | 🔄 In Progress |
| Inverted TEE PoC | 🔄 In Progress |
| HSM Integration | ⏳ Planned |
| Sentinel Network | ⏳ Planned |

---

## What SCP Protects Against

- ✅ The AI itself (cannot access physical infrastructure)
- ✅ Individual bad actors (M-of-N requirements)
- ✅ Corporate pressure (burned keys, no owner override)
- ✅ Social engineering at scale (asymmetric governance, timelocks)

## What SCP Does NOT Protect Against

- ❌ State-level actors with physical jurisdiction
- ❌ Global coordination failures
- ❌ Hardware supply chain compromise by nation-states

---

## Documentation

- **[Full Whitepaper](docs/whitepaper.md)** — Complete technical specification
- **[Formal Specification](spec/READMEspec.md)** — TLA+ state machine (in development)
- **[Literature Review](research/literature-review.md)** — Prior art and context
- **[Proof of Concept](poc/READMEpoc.md)** — Implementation status
- **[Funding Proposal](FUNDING.md)** — Phase 0 ($120k) proposal

---

## Contributing

SCP is in active development. We welcome:
- Security review and adversarial analysis
- Formal methods expertise (TLA+, Coq, Certora)
- TEE/HSM implementation experience
- Funding and institutional support

To discuss contributions, funding, open an issue, or contact: 

jeyson@doorsofdurin.ai

@jeys7n

---

## License

Documentation: CC BY-SA 4.0 | Code: Apache 2.0

---

## The Honest Case

We acknowledge uncertainty:
- This may be a well-designed system for a problem that isn't solvable
- Adoption incentives are unclear
- Superintelligence may find attack vectors we haven't conceived

We're building it anyway. The alternative—no hardware containment when we need it—is worse. If we build it and don't need it, we've wasted money. If we don't build it and need it, there is no fallback.

**The Sovereign in "Sovereign Compute" is human. It must remain so.**
