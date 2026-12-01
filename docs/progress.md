# Aegis — Progress Log

Records each development session. The repository is the source of truth for implementation progress.

---

## 2026-11-30 — Session 1

**Phase:** 0 (Project Initialization) verified; Phase 1 (Requirements Analysis) completed.

### Assignment

Requirements v0.2: make every requirement testable and record open questions.

### Completed work

- Verified Phase 0: public repository, Apache 2.0 license, Python 3.12.3 virtual environment, NetworkX 3.7 and pytest 9.2.0 installed and pinned, README, initial directory structure.
- Revised `docs/requirements.md` from v0.1.0 to v0.2.1 across two review rounds:
  - Separated node security state (healthy/compromised) from connectivity state (connected/isolated).
  - Added a provisional partial observability model with timestamped inspection records.
  - Rewrote vague verification criteria into concrete pass/fail checks.
  - Specified incident timing, entry-node sampling, re-infection and step ordering.
  - Added path and star topology families (minimum four nodes), seeded node-identifier permutation (enabled by default) and generalization split requirements.
  - Tagged requirements as MVP, Later, Provisional or Withdrawn.
  - Recorded 16 open questions with target resolution phases.
  - Normalized traceability labels: requirements introduced after v0.1.0 are tagged [New]; the observation model is consistently tagged [Provisional].
- Phase 1 approved.

### Tests and results

None. No application code exists yet; this was a requirements-only session.

### Technical decisions

- **Partial observability (provisional):** the defender does not see current security states; it sees topology, connectivity states and timestamped inspection results. The problem is therefore modelled as a POMDP.
- **Action validity depends only on observable information.** Recovery is valid on any node, consumes one step and returns identical direct feedback regardless of prior state. This removed a zero-cost hidden-state oracle created by the v0.2.0 recovery precondition.
- **Rejected actions** (invalid identifiers, malformed actions, observable precondition violations) raise errors and consume no step.
- **Recovery bonus withdrawn** (FR-018) to avoid reinfection farming; reward balance deferred to OQ-005.
- **Reward contributions are recorded internally** and kept out of defender observations; the scalar reward is returned separately from the observation.
- **Node identifiers are permuted by default** to prevent policies from exploiting identifier semantics instead of graph structure.
- **Train/evaluation split infrastructure deferred** to Phase 8 (tagged Later).

### Unresolved questions carried into later phases

- OQ-001: Custom simulator vs. extending an existing benchmark (literature review).
- OQ-005: Reward balance; per-node vs. per-category reward contributions (FR-019 vs. FR-071).
- OQ-012: Indirect hidden-state leakage through scalar reward histories.
- OQ-015: Blind recovery may dominate inspection; must be resolved before the rule-based baseline.
- OQ-016: Episode seeding and reset semantics, including Gymnasium conventions.
- See `docs/requirements.md` §6 for the full list.

### Blockers

None.

### Concepts learned

- Testable requirements: atomic, unambiguous, with a pass/fail check.
- State vs. observation; MDP vs. POMDP.
- Information leakage through action validity, action feedback and reward signals.
- Action masking must be computable from the observation alone.
- Generalization leakage: identifier shortcuts, shared seeds, isomorphic topologies across splits.

### Next assignment

Phase 2 — Literature Review, Assignment 1: OQ-001 simulator decision study (custom simulator vs. extending CybORG / CyberBattleSim). Deliverable: `docs/literature/oq-001-simulator-decision.md`.
