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

---

## 2026-12-02 — Session 2

**Phase:** 2 (Literature Review)

### Assignment

OQ-001 Part 1: first-pass comparison of CybORG, CyberBattleSim and a custom simulator (60–90 minute time box).

### Completed work

- Wrote `docs/literature/oq-001-simulator-decision.md` (Part 1 of 2), approved after two review rounds:
  - Structured entry for the CybORG paper (Standen et al., 2021) with all CLAUDE.md §6 fields.
  - Short entry for CyberBattleSim (repository and blog; MIT license; latest default-branch commit 2026-08-25).
  - Answers to eight guiding questions, using CAGE 4 documentation as evidence of current CybORG behavior.
  - Preliminary 3×6 comparison matrix (Custom / CybORG / CyberBattleSim).
  - Preliminary view (not a decision) and three open questions for Part 2.

### Tests and results

None. Research-only session.

### Findings (preliminary)

- CyberBattleSim trains attacker agents only; its defender is rule-based and stochastic.
- The 2021 CybORG paper trains only a red agent; blue-agent training was future work (§7).
- CAGE 4 provides trainable blue agents, but uses a fixed multi-zone enterprise layout and a `BlueFlatWrapper` with fixed-size vectors (maximum 16 hosts per zone).
- Extending CAGE 4 would conflict with FR-014/028 (zone-level traffic blocking vs. per-node isolation), FR-053/068 (multi-step action durations), FR-059–061 (path/star families) and FR-065–066 (evaluation on unseen sizes and families).

### Technical decisions

- None final. The OQ-001 build-vs-extend decision is deferred to Part 2.

### Blockers

None.

### Lessons and concepts learned

- Every factual claim must be verified against the primary source. The first draft contained a failure breakdown not present in the paper; derived numbers must be labelled as derived.
- Separate cited facts from interpretation in research notes.
- Sim-to-real transfer (simulator → emulator) is a different problem from generalization across topologies.
- Fixed-size flattened observations limit evaluation on unseen network sizes; graph inputs do not have that limit.
- Simulator observation artefacts can cause overfitting (CybORG §5.2), the same class of shortcut that FR-073 guards against.

### Next assignment

OQ-001 Part 2: YAWNING-TITAN, the Vyas et al. (2023) and Palmer et al. (2023) surveys, and the final build-vs-extend decision.
