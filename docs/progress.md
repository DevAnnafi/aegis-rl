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

---

## 2026-12-03 — Session 4

**Phase:** 2 (Literature Review, OQ-001 feasibility)

### Assignment

OQ-001 Gate A: install YAWNING-TITAN in an isolated environment and complete one seeded episode (3-hour limit).

### Completed work

- Fixed the Gate A acceptance rule before testing: at most two logged dependency changes (build tools included), no simulator source edits, one seeded episode within three hours.
- Ran Gate A outside the repository with Python 3.10.22 and uv 0.13.10 against YAWNING-TITAN commit `db25f45` (package 2.0.1).
- Recorded the evidence in `docs/literature/feasibility/gate-a-log.md` and the result in §13 of the OQ-001 note.
- Wrote and approved the PrimAITE fallback rule (§14) before any PrimAITE testing.

### Tests and results

- **Gate A: Fail** after 28 of 180 minutes, with 2 of 2 changes used.
- Gym 0.21.0's invalid requirement `opencv-python>=3.` caused three successive failures: setuptools validation, then wheel metadata generation (after constraining setuptools to 66), then uv dependency resolution (after constraining wheel to 0.38.4).
- An older pip was identified as a possible workaround but not tried, because it would have been a third change.
- The clone was unmodified (`git status --porcelain` and `git diff --stat` both empty). Nothing was installed, so `pip-freeze.txt` is empty.
- YAWNING-TITAN's own code never ran, so the result says nothing about its runtime behaviour.

### Technical decisions

- Gate A failure accepted under the original rule; no exception made for switching installers. Gate B skipped.
- PrimAITE fallback (§14): 2-hour install and seeded episode phase, then a 4-hour phase with four functional checks. At most two changes in total. Base package only (no `rl` extra). Python 3.11, the last version in its classifiers.
- If PrimAITE fails either phase, proceed with Custom. If it passes, it becomes the provisional selection and is compared with Custom under §14.5.

### Blockers

None.

### Lessons and concepts learned

- Decide pass/fail rules and change budgets before seeing results, and keep them afterwards.
- Read a traceback from the bottom up to find which tool actually raised the error.
- Packaging tools have become stricter over time, so old packages with malformed metadata can stop installing even when their pins are unchanged.
- Apply dependency workarounds from outside the cloned repository so the integrity check stays meaningful.

### Next assignment

PrimAITE fallback, installation phase: install the base package with Python 3.11 and complete one seeded episode (2-hour limit).

---

## 2026-12-03 to 2026-12-04 — Session 5

**Phase:** 2 (Literature Review, OQ-001 feasibility)

### Assignment

PrimAITE fallback, installation phase (§14.2 of the OQ-001 note): install the base package with Python 3.11 and complete one explicitly seeded episode within 120 minutes of working time.

### Completed work

- Tested PrimAITE v4.0.0 (commit `9861798`, Python 3.11.18, base package only), outside the repository.
- Fixed the seeding rules before running: `env.reset(seed=42)` only; no PyTorch install, runtime patching or config-only seeding.
- Wrote `run_episode.py` (fixed do-nothing action, no step cap).
- Recorded the evidence in `docs/literature/feasibility/gate-p-log.md`.

### Tests and results

- **Installation phase: Fail** after 114 of 120 working minutes, with 2 of 2 changes used.
- Change 1: setuptools 75.6.0. PrimAITE imports `pkg_resources` but does not declare setuptools, and uv environments do not include it.
- Change 2: typer 0.15.4. Recent Typer no longer depends on Click, which PrimAITE's CLI imports; 0.15.4 restores Click and keeps it below 8.2.
- Setup then succeeded, but `env.reset(seed=42)` raised `KeyError: 'torch'` in PrimAITE's `set_random_seed()`, which reads `sys.modules["torch"]` directly. This confirmed a defect found earlier by static inspection.
- The clone was unmodified (`git status --porcelain` and `git diff --stat` empty).
- The result does not show whether PrimAITE works with its `rl` extra, or anything about its simulation quality.

### Technical decisions

- Failure accepted under the pre-set rules. The functional phase was not run.
- Under §14.5, the next step is Custom. The OQ-001 decision has not yet been written; OQ-001 remains open until it is.
- The working-time budget was suspended once on 2026-12-03 (20:28). A second pause on 2026-12-04 was cancelled because work continued during it, so all time from 19:25 was counted.

### Blockers

None.

### Lessons and concepts learned

- Static inspection can predict runtime failures; here it did.
- Undeclared dependencies can be hidden by the authors' environment (for example, older `venv` versions installing setuptools).
- Run project code with the project's own interpreter (`.venv/bin/python`); editor run buttons may use a different Python.
- A time budget is only meaningful if no work happens while it is paused.

### Next assignment

Write §13.2 (PrimAITE result) and the OQ-001 decision in the OQ-001 note, for review.

---

## 2026-12-05 — Session 6

**Phase:** 2 (Literature Review, closing OQ-001)

### Assignment

Record the PrimAITE result and resolve OQ-001 under the pre-set fallback rules.

### Completed work

- Added §15 (PrimAITE fallback result) and §16 (OQ-001 decision) to `docs/literature/oq-001-simulator-decision.md`.
- Updated §12, §14.6, the status lines, the checklist and *Current decision status*.
- OQ-001 decision reviewed and approved.

### Tests and results

None run this session. The decision rests on the two recorded feasibility results:

- **YAWNING-TITAN, Gate A: Fail** (28 of 180 minutes, 2/2 changes). Gym 0.21.0's invalid metadata blocked installation.
- **PrimAITE, installation phase: Fail** (114 of 120 working minutes, 2/2 changes). An explicitly seeded reset raised `KeyError: 'torch'`.

### Technical decisions

- **OQ-001 resolved: Custom selected** because both reuse candidates failed their pre-set gates (§§11, 14.5). The decision does not claim Custom is better overall.
- Hybrid not selected: Gate A prevented runtime validation of the YAWNING-TITAN components it depended on. Their MIT licence permits reuse but does not show that reuse is feasible.
- Design inputs for Phase 3: a tested dependency lock and clean-install check; explicitly declared dependencies, with base installation tested without optional extras; dedicated RNG objects, with seeded and unseeded reset tested without ML frameworks.
- FR-013 and FR-046 stay as specified. OQ-003, OQ-015 and OQ-016 carry into Phase 3.

### Limitations

- Neither failure reached simulation steps, so neither says anything about simulation quality or total integration cost.
- Custom's must-haves remain Planned, and its Weak R1 and R3 ratings stand. Mitigations: publish reproducible baselines (R1) and document what the simulation does and does not model (R3).
- Evaluation criteria and some decision rules were revised after reading began; the changes are logged in §7.

### Blockers

None.

### Lessons and concepts learned

- A decision that follows a pre-set rule should say so, rather than argue that the chosen option is best.
- A negative feasibility result is limited to what was actually tested.
- Permission to reuse code (a licence) is not evidence that reuse is feasible.

### Next assignment

Awaiting permission to begin Phase 3 (Architecture).
