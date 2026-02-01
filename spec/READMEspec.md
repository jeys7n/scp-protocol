# The Maki Constraint: Formal Specification

**Status:** In Development

---

## Overview

This directory will contain the TLA+ formal specification of SCP's core state machine, enabling model checking of the **Maki constraint** critical safety properties.

---

## Properties to Verify

```tla
(* AI capability never increases without human authorization *)
CapabilityBounded == ...

(* State transitions require Alpha Layer signature *)
StateRequiresAlpha == ...

(* Maki constraint: Kill switch/physical interdiction is always reachable within one step *)
KillSwitchLiveness == ...

(* Jailed state is absorbing without human action *)
JailedAbsorbing == ...
```

---

## M.A.K.I. System State Machine Summary

```
States: JAILED (S0), ACTIVE (S1), THROTTLED (S2)

Invariants:
- No transition from JAILED without human action
- No capability increase without 90% consensus + 90-day timelock
- Kill switch always reachable
```

---

## Files (Planned)

| File | Description |
|------|-------------|
| `scp_state_machine.tla` | M.A.K.I system state machine |
| `scp_properties.tla` | Safety and liveness properties |
| `scp_consensus.tla` | Kill signal consensus protocol |

---

## Contributing

Seeking collaborators with TLA+/formal methods experience.
