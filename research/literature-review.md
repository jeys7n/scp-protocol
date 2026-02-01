# Literature Review: Hardware-Layer AI Containment

---

## 1. Hardware Security Foundations

### Trusted Execution Environments

| Technology | Vendor | SCP Relevance |
|------------|--------|---------------|
| Intel TDX | Intel | SCP *inverts* standard model |
| AMD SEV-SNP | AMD | Alternative for heterogeneity |
| ARM CCA | ARM | Mobile/embedded |

**Key insight:** Standard TEEs protect guest from host. SCP inverts this—protecting monitors from AI while maintaining visibility into AI execution.

### Hardware Security Modules

SCP requires **FIPS 140-3 Level 3** HSMs for the Alpha Layer—tamper-resistant with zeroization on physical intrusion.

---

## 2. AI Safety Context

| Approach | Limitation | SCP Relationship |
|----------|------------|------------------|
| RLHF | Trainable out | SCP assumes may fail |
| Constitutional AI | Gameable | SCP provides fallback |
| Interpretability | May not scale | Complementary |

**Key insight:** Software alignment exists in information space. SCP provides physics-based containment.

---

## 3. SCP Novel Contributions

1. **The M.A.K.I. System (Inverted TEE architecture)** — Monitors protected from AI, not vice versa
2. **Four-layer separation** — Hardware-enforced boundaries
3. **Firmware-enforced state machine** — AI cannot influence own state
4. **Graduated sovereignty** — Governance evolves to ownerless
5. **Asymmetric governance** — Shutdown easy, expansion hard, release impossible
6. **the Maki constraint** — Formalizing the hardware-over-software dominance hierarchy (Conceptually adapted from the 'Heavenly Restriction' archetype in fiction, prioritizing physical attributes over magical/software capabilities)
---

## References

- Intel TDX Module Architecture Specification (2023)
- NIST FIPS 140-3 (2019)
- Hubinger et al., "Risks from Learned Optimization" (2019)
- Bostrom, "Superintelligence" (2014)
- Greenblatt et al., "AI Control" (2024)
