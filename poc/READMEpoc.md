# Proof of Concept: The M.A.K.I System

**Status:** Planned

---

## Objective

Demonstrate that the M.A.K.I. system (inverted TEE model) works:
- Monitor running inside TDX Trust Domain
- Observing standard VM's memory and compute
- Quantified performance overhead and side-channel attack surface

---

## Architecture Under Test

```
┌─────────────────────────────────────────────────────────────┐
│   ┌─────────────────────┐     ┌─────────────────────┐       │
│   │    STANDARD VM      │     │   TDX TRUST DOMAIN  │       │
│   │    (AI Workload)    │     │  (M.A.K.I. Monitor) │       │
│   │                     │     │                     │       │
│   │  • Full host        │     │  • Protected from   │       │
│   │    visibility       │     │    AI compromise    │       │
│   └─────────────────────┘     └─────────────────────┘       │
│              │                          ▲                    │
│              └───── Introspection ──────┘                    │
│                                                              │
│   ┌─────────────────────────────────────────────────────┐   │
│   │              HARDENED HYPERVISOR                     │   │
│   └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

---

## Success Criteria

- [ ] M.A.K.I. Monitor observes standard VM memory
- [ ] VM cannot access M.A.K.I. TD memory
- [ ] Performance overhead < 10%
- [ ] Side-channel attack surface characterized

---

## Hardware Requirements

- Intel Xeon (Sapphire Rapids+) with TDX support
- Alternative: Azure DCesv5 cloud instances

---

## Timeline

| Week | Milestone |
|------|-----------|
| 1-4 | TDX environment setup |
| 5-8 | Memory introspection implementation |
| 9-12 | Performance benchmarking |
| 13-16 | Side-channel analysis + report |

---

## Contributing

Seeking collaborators with TDX development and hypervisor experience.
