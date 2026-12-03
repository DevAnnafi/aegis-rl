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
- Fixed-size flattened observations limit evaluation on unseen network sizes. Graph inputs remove the fixed input size, but a fixed-size action layer can bring the limit back. (Corrected in Session 3; the original line overstated what graph inputs solve.)
- Simulator observation artefacts can cause overfitting (CybORG §5.2), the same class of shortcut that FR-073 guards against.

### Next assignment

OQ-001 Part 2: YAWNING-TITAN, the Vyas et al. (2023) and Palmer et al. (2023) surveys, and the final build-vs-extend decision.

---

## 2026-12-02 — Session 3

**Phase:** 2 (Literature Review)

### Assignment

OQ-001 Part 2: compare build and extend options, and recommend a direction.

### Completed work

- Completed Part 2 of `docs/literature/oq-001-simulator-decision.md`; recommendation approved after several review rounds:
  - Five must-have criteria, three ranking criteria, an assessment scale and an effort rule.
  - Source entries for YAWNING-TITAN, Vyas et al. (2023), Palmer et al. (2023), PrimAITE and NASimEmu, plus a CyberBattleSim defender clarification.
  - Answers to six guiding questions.
  - Must-have matrix, effort estimates and ranking for seven options.
  - Feasibility gates and stopping rules, written before any testing.

### Tests and results

None. Findings come from reading papers and static source inspection. No simulator was installed or run.

### Findings

- YAWNING-TITAN's flat observation grows with N² when adjacency is enabled, and its action count grows with network size.
- Its optional Feather-G wrapper has an adjacency-cache comparison defect (static inspection, not run). Aegis would not use that wrapper.
- It requires Python `>=3.8, <3.11` and pins NetworkX 2.5.1; Aegis uses Python 3.12.3 and NetworkX 3.7.
- PrimAITE declares Python `>=3.9, <3.13` but pins NetworkX 3.1. Installation is untested.
- The inspected CyberBattleSim source has no native defender-training interface. Palmer et al. credit Kunz et al. (2022) with adding one.

### Technical decisions

- Investigate YAWNING-TITAN first. This is an order of investigation, not a final selection. **OQ-001 remains open.**
- Gate A (3 hours): install in an isolated environment outside the repository and complete one seeded episode.
- Gate B (9 hours, only if Gate A passes): four functional checks.
- If either gate fails: up to 6 hours on PrimAITE, then Custom. No unplanned port.
- If both gates pass and effort ranges still overlap, prefer YAWNING-TITAN over Custom on R1 and R3, provided all must-haves are satisfied and maintenance risks remain acceptable.

### Limitations

- Criteria wording and the effort exclusion rule changed after reading began; the changes are logged in §7.
- Effort ranges are planning estimates. YAWNING-TITAN's 12–18 hour compatibility allowance is a placeholder to replace after Gate A.

### Blockers

None.

### Lessons and concepts learned

- Commit evaluation criteria before reading sources.
- Check Python and dependency constraints before estimating integration effort.
- An estimate set equal to the gap it is compared against is not independent evidence.
- A variable-size policy needs a size-independent observation encoder and action interface; neither proves generalization.
- Reseeding identically on every reset can reduce training diversity.

### Next assignment

OQ-001 Gate A: YAWNING-TITAN installation and one seeded episode, outside the repository, 3-hour limit.
