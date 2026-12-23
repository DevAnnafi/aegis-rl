# Phase 3 Design Note: Observation Model and Information Leakage (OQ-003, OQ-012)

**Phase:** 3 (System Architecture), Assignment 2
**Status:** Accepted 2026-12-23. Written by the researcher and reviewed by Claude over three rounds (v1, v2 and final). Three fixes agreed at acceptance are included: independent tie-break seed (§4c), permutation condition (§4a, §6), and broadcast step feature (§4c).
**Scope:** Defender observation specification, information-leakage audit, permitted feedback, and verification criteria. No requirements files are edited; proposed edits to accepted artifacts are flagged only.

---

## 1. Prerequisite Concepts

* **MDP vs. POMDP:** In an MDP, the agent observes the full underlying state $s_t$. In a POMDP, the agent receives a partial observation $o_t$. The observation function $O(o \mid s', a)$ gives the probability distribution over observations $o$ given post-transition state $s'$ and action $a$.
* **Belief state:** A probability distribution $b_t(s) = P(s_t = s \mid o_{1:t}, a_{1:t-1})$ over hidden states given interaction history. A policy seeing only the latest observation can act worse than a history-aware one because distinct histories can alias to identical current fields.
* **Reward as training signal vs. input:** As a training signal, scalar reward $r_t$ updates parameters or value targets offline/during training. Exposing $r_t$ at decision time turns a training objective into a runtime state estimator whenever $r_t$ correlates with hidden compromises.
* **Side channel:** An unintended information path outside the designed interface—for example, **timing or power-analysis side channels** in cryptographic hardware.
* **Inspection vs. blind action (OQ-015):** Inspection has value only if acting blindly carries a downside (cost, error, or lost inference) relative to gathering information first.

---

## 2. Environment Outputs in One Step (Inventory)

During one step, the environment/runner interface can emit:

1. Observation payload (`node_ids`, `adj_configured`, `connectivity`, `inspected_status`, `has_inspection`, `inspection_age`).
2. Action validity mask (boolean mask computed from the observation).
3. Scalar reward $r_t$ (separate from observation per FR-079).
4. Termination / truncation flags (`terminated`, `truncated`, governed by FR-056).
5. Action-rejection / validation errors (FR-031).
6. Direct action feedback (FR-069 recovery feedback; per-action outcome payload).
7. Info / telemetry dictionary.
8. Implicit in-process timing/latency (accepted as low-threat for MVP; see §6).

---

## 3. OQ-003: Observation Model Selection

| Criterion | Model A: Inspection-Only (Selected) | Model B: Inspection + Noisy Alerts | Model C: Inspection + Aggregate Telemetry *(strawman)* |
| --- | --- | --- | --- |
| **Task difficulty** | High (sparse, exact, stale point queries) | Medium (FPR/FNR cues) | Medium-high (global counts) |
| **Partial observability** | Preserved on uninspected nodes | Partially diluted | Preserved locally; high OQ-012 risk |
| **OQ-015 interaction** | High sensitivity to blind-action trade-offs | Lower urgency to inspect | Encourages broad defensive actions |
| **Implementation cost** | Lowest | Moderate | Low-moderate, poor fit for OQ-012 |
| **Fit with Assignment 1** | Direct match | Requires extra parity rules | Conflicts with OQ-012 leakage scope |

**Selection:** **Model A (Inspection-Only)**. Needs from **OQ-005** (reward design) and **OQ-015** (deferred): cost/risk asymmetry so inspection is meaningful. Under current assumptions, **no situation has been identified where inspecting strictly beats recovering** on direct step cost alone; however, inspection may still be useful for **isolation decisions** (avoiding FR-020 per-step penalties on healthy nodes) and **attacker inference** (FR-069 hides prior state after recovery, so inspection can reveal compromise and neighbor risk). This remains contingent on resolving OQ-015.

*Limitation:* Model C is a strawman; weaker per-node indicators (for example, partial alerts on neighbors of compromised nodes) were not evaluated and are left for future OQ-003 follow-up.

---

## 4. Separation: Environment Observation vs. Policy Encoding & Wrapper

### (a) Environment Observation (identical for every consumer)

| Field | Type | Range / Domain | Update Rule | Trace |
| --- | --- | --- | --- | --- |
| `node_ids` | Ordered list of tokens | $N$ active IDs, canonically sorted by label | Deterministically sorted by `node_id` after FR-073 relabelling (not construction order) | FR-073, FR-074 |
| `adj_configured` | Binary matrix | $\{0,1\}^{N \times N}$ | Configured topology; static unless topology changes | FR-040 |
| `connectivity` | Categorical / one-hot | `{connected, isolated}` | Updated on isolate/reconnect outcomes | FR-041 |
| `inspected_status` | Categorical / one-hot | `{unknown, healthy, compromised}` | Set to pre-dynamics state of target $u$ on `inspect(u)`; `unknown` before first inspect | FR-013, FR-038, FR-042–044 |
| `has_inspection` | Boolean | `{false, true}` | `true` after first `inspect` on $u$; kept strictly for **schema clarity** | FR-042–045 |
| `inspection_age` | Float or `null` | `null` before first inspect; $[0.0, 1.0]$ after | `null` until inspected; `0.0` on inspect step; increments by $\Delta t / H$ (capped at $1.0$) | FR-045 |

**Permutation condition:** Experiments run with FR-073 identifier permutation enabled. If permutation is disabled, sorting by `node_id` reproduces construction order and the node-order channel (§6) is open.

### (b) Policy-Side Encoding (Assignment 1)

`degree_log` (C2–C4 only), self-loop conventions, attention biases/masks, and pooling remain inside the policy/encoder layer, not the environment observation. Because the environment always supplies `adj_configured` and C1 simply ignores it, **no FR-040 exception is needed** in the observation contract.

### (c) Shared Defender Wrapper (Action Memory & Time)

Computed in a shared wrapper from the defender's own past actions and step counter (not in the core FR-038–045 environment observation):

* **Per-node features:** `[last_action_was_recover, last_action_was_inspect, steps_since_last_action / H]`.
* **Global feature:** `step_index / H`, **broadcast identically to every node** in all four Assignment 1 conditions (capturing non-stationarity under fixed horizon FR-056). `steps_remaining / H` is omitted because the two always sum to 1. Broadcasting is chosen over feeding only the value and `no-op` heads because per-node action logits share the same node representations as the value head, and late-step urgency changes per-node action trade-offs (for example, whether a node is still worth isolating).
* **Edge cases:** Rejected actions (FR-031) **do not** mutate wrapper memory; `reset()` clears all wrapper memory and step counters.
* **FR-017 / FR-070 impact:** Action masks depend only on the raw observation, never on wrapper memory.
* **Rule-based tie-breaking:** When multiple nodes tie on a rule-based score, break ties deterministically using a seeded tie-key `(tie_break_seed, step, node_id)`—never by list index. `tie_break_seed` is an independent seed held in the defender wrapper. The environment's episode seed is never used, because it generates entry nodes and incidents (hidden state) and is not permitted feedback.

---

## 5. POMDP Formulation

* **State ($s_t$):** Configured topology, hidden compromise states, connectivity states, stored pre-dynamics inspection records, attacker state, and step counter.
* **Observation ($o_t$):** The §4(a) fields in canonical `node_id` order.
* **Observation function $O(o_t \mid s'_t, a_{t-1})$:** Deterministic given post-transition state $s'_t$ (which holds the inspection result recorded prior to incident dynamics under FR-054/FR-013) and action $a_{t-1}$. On `inspect(u)`, `inspected_status[u]` reflects the pre-dynamics state captured at inspection time and `inspection_age[u] = 0.0` (meaning zero steps since the inspection event, **not** guaranteed agreement with post-dynamics $s_t$; post-dynamics divergence is permitted).

---

## 6. Leakage Audit (OQ-012) & Permitted Feedback

| Channel | Leakage Risk / Condition | Verdict | Control / Decision |
| --- | --- | --- | --- |
| Observation fields | Uninspected compromise or target encoding | Closed | Strict projection; FR-013 gating |
| Node ordering | Construction-order or entry-node bias | Closed (with FR-073 permutation enabled) | Canonical sort by permuted `node_id` + independently seeded tie-break |
| Action mask | Masking driven by hidden compromise | Closed | Compute strictly from observation (FR-017, FR-070) |
| Direct action feedback | Extra status/counts on non-inspect actions | Closed | Fixed schema; FR-069 recovery rules |
| Error messages | State-dependent rejection payloads | Closed | Generic observation/schema errors (FR-031) |
| Done / truncation flags | Early stop on hidden counts | Closed | Governed by FR-056 fixed horizon |
| Info / telemetry dict | Leaked counters or labels | Closed | Strip hidden/aggregate fields before return |
| Scalar reward $r_t$ | Runtime consumption leaking state | Closed | Training-only; excluded from runtime API |
| In-process timing | Branching latency differences | Accepted | Low threat for MVP; no padding added |

**Permitted feedback:** Both the rule-based baseline and learned policies may use only `(observation, mask, wrapper_state)`. Neither may read $r_t$ at decision time.

---

## 7. Verification Criteria (Closed Channels)

1. **Inspection timing (FR-013, FR-054):** On `inspect(u)`, assert `o_t["inspected_status"][u]` equals pre-dynamics state $s_{t-1}^{\text{sec}}[u]$ with `inspection_age[u] == 0.0`, and verify post-dynamics divergence is allowed.
2. **Node ordering:** Assert two hidden configurations with identical observable state produce identical `node_ids` ordering (and identical rule-based tie-break choices).
3. **Action mask (FR-017, FR-070):** Assert `mask(o_t)` is invariant under hidden compromise perturbations that preserve $o_t$.
4. **Direct feedback (FR-069, FR-013):** For identical `(o_t, action)` across hidden states, assert feedback is identical except for the deterministic inspection status of `u` when `action == inspect(u)`.
5. **Error consistency (FR-031):** Assert rejection error types/payloads are identical across hidden states for the same `(o_t, action)`.
6. **Info hygiene:** Assert `info` keys are within a non-leaking allowlist.
7. **Reward isolation (contract test):** Assert the defender `act()` API contract takes only `(observation, mask, wrapper_state)` and the evaluation runner passes no reward argument (no runtime read-blocker needed).

---

## 8. Requirement Impacts (Proposals Only — Not Applied)

* **FR-038–045 (provisional):** Confirm `null` sentinel for uninspected `inspection_age`, `has_inspection` for schema clarity, and canonical `node_id` ordering.
* **Assignment 1 cross-reference:** Action memory lives in the shared wrapper (not mutating FR-038–045), the FR-040 exception is no longer needed because C1 simply ignores `adj_configured`, and `step_index / H` is broadcast to every node. Recorded as a dated addendum in `docs/architecture/adjacency-confound.md`.
* **New requirement proposal (FR-079 scope):** Explicitly forbid runtime consumption of $r_t$ by policies and rule-based baselines.
* **OQ-015:** Remains open and linked to the inspection-vs-recovery trade-off.
