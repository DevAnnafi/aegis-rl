# Design Note: Reward Specification and the Value of Inspection (`OQ-005`, `OQ-015`)

**Phase:** 3 (System Architecture), Assignment 3
**Status:** Accepted 2026-12-23. Written by the researcher and reviewed by Claude over four rounds (v1, v2, v3 and final). Three fixes agreed at acceptance are included: FR-078 wording (§2), "gap" rather than "regret" (§5), and the strategy shift with $N$ (§5 Implications).
**Scope:** Reward specification and inspection value. No changes are applied to `docs/requirements.md`, the Assignment 1 note or the Assignment 2 note. All numbers are assumptions or design choices made without a simulator; none are experimental results.

---

## Prerequisite Concepts

* **Reward hacking (specification gaming):** A policy achieves high numerical reward by exploiting a loophole in the reward function while producing a bad real-world outcome. *Outside example:* In the CoastRunners boat-racing benchmark, an RL agent learned to drive in tight circles repeatedly hitting respawning green boost pads instead of finishing the race, because the pads gave more cumulative points than crossing the finish line.
* **Return over a finite horizon:** When episodes have a fixed length $H$, the agent maximizes the expected sum of rewards over those $H$ steps: $G_0 = \sum_{t=0}^{H-1} \gamma^t r_{t+1}$. A discount factor $\gamma < 1$ is not strictly required for mathematical convergence when $H$ is finite, since the sum is always bounded; setting $\gamma = 1$ treats early and late security failures equally, while $\gamma < 1$ stabilizes bootstrapping in value-based algorithms.
* **Dominance:** Action $a_1$ dominates action $a_2$ if $a_1$ yields an expected return at least as high as $a_2$ in every state (and strictly higher in at least one state). A dominated action stops mattering because an optimal policy has no reason to ever choose it—effectively shrinking the useful action space.
* **Value of information (VoI):** Spending a step to inspect beats acting blind when the expected gain from making an informed decision on the next step outweighs the cost of delaying action by one step (including any damage or spread incurred during that delay). Formally: $\text{VoI} = \mathbb{E}[V_{\text{informed}}] - \mathbb{E}[V_{\text{blind}}] > 0$.
* **Reward shaping:** Adding auxiliary reward terms (such as recovery bonuses or intermediate milestones) to speed up learning. Extra terms can change which policy is optimal whenever they reward a *transition* or *event* that the agent can trigger repeatedly without improving the final state—creating loops like deliberate reinfection.

---

## 1. Reward Specification (`OQ-005`)

All state-based penalties are evaluated on the **post-dynamics state** $s_{t+1}$ (per `FR-055`). Every default value below is a **design choice**, not an empirical result.

| Component | Symbol | Basis | Target State / Trigger | Proposed Default | Decision |
| --- | --- | --- | --- | --- | --- |
| Compromise penalty | $c_C$ | Per node | Each compromised node in $s_{t+1}$ | $1.0$ | Keep (`FR-019`) |
| Isolation penalty | $c_I$ | Per node | Each isolated node in $s_{t+1}$ | $0.6$ | Keep (`FR-020`) |
| Recovery cost | $c_R$ | Per action | Executed `recover(v)` action, regardless of prior state of $v$ | $1.5$ | **Add** (proposed `FR-082`) |
| Recovery bonus | $b_R$ | Per action | Recovering a compromised node | $0.0$ | **Reject** (`FR-018` stays withdrawn) |
| Inspection cost | $c_{\text{insp}}$ | Per action | Executed `inspect(v)` action | $0.0$ | Keep at zero (opportunity cost captured via $\kappa$) |
| Isolation/reconnect action cost | $c_{\text{act}}$ | Per action | Executed `isolate(v)` / `reconnect(v)` | $0.0$ | Reject (already penalized by $c_I$ per step) |

Scalar reward per step (`FR-021`):

$$r_{t+1} = -c_C \cdot \vert{}C(s_{t+1})\vert{} - c_I \cdot \vert{}I(s_{t+1})\vert{} - c_R \cdot \mathbb{1}[a_t = \text{recover}]$$

**Key decisions & `OQ-009` alternatives:**

* **Reject recovery bonuses (`FR-018`):** Any $b_R > 0$ creates a deliberate-reinfection incentive.
* **Add recovery cost $c_R$:** Consistent with `FR-069` (recovery hides prior state), so charging $c_R$ regardless of prior state prevents free blind-recovery loops.
* **`OQ-009` mechanisms (delays, cooldowns):** Cooldowns or multi-step outage delays can also deter blind recovery without adding a reward term, but they complicate transitions and overlap with $c_I$. An explicit $c_R$ is cleaner for `OQ-015`.

---

## 2. Attacker Assumptions & Derived Propagation (`OQ-004`, `OQ-014` Placeholders)

Per `FR-047`, external compromise targets **entry nodes only**. `FR-078` fixes the first external attempt at step 1; recurring arrivals after that are an explicit **`OQ-014` modeling assumption**:

* **Entry nodes (4-node star illustration):** $E = 2$ leaves ($l_1, l_2$); hub $h$ and $l_3$ are not external entry nodes. *(Note: the 4-node star is an illustrative test-family graph, not a training graph.)*
* **External incident rate:** $p_{\text{ext}} = 0.02$ per entry node per step $\implies \lambda = E \cdot p_{\text{ext}} = 0.04\text{ incidents/step}$.
* **Propagation:** $p_{\text{prop}} = 0.20$ per edge per step.

### Propagation on the 4-Node Star ($D = 3$ steps detection + recovery)

* **Leaf incident (Case A, primary leaf-to-hub):** $1 - 0.80^3 = 0.488$.
* **Second-order spread through hub:**
  * Hub hit at step 1 (prob $0.20$): $0.20 \times 2 \times (1 - 0.80^2) = 0.144$.
  * Hub hit at step 2 (prob $0.16$): $0.16 \times 2 \times 0.20 = 0.064$.
  * Combined second-order term: $0.208 \approx 0.21$.
* **Post-window hub spread:** An already-infected hub is not cleared when the leaf recovers and continues spreading at Case B rates over its own delay.
* **Working range:** $m_{\text{prop}} \in [0.70, 1.00]$, giving per-incident cost $(1 + m_{\text{prop}})(3 c_C + c_R) = \mathbf{7.65\text{ to }9.00}$ and sensible-policy cost $\mathbf{-0.31\text{ to }-0.36\text{/step}}$.

---

## 3. Degenerate-Policy Analysis & Reversal Bounds

Under defaults ($c_C = 1.0, c_I = 0.6, c_R = 1.5, p_{\text{ext}} = 0.02, E = 2$ on the 4-node star):

| Policy | Expected Reward / Step (or Bound) | Basis / Notes |
| --- | --- | --- |
| **No-op** | $-4.00$ (steady state) | All 4 nodes compromised |
| **Isolate everything** | $-2.40$ (best case; $-2.80$ alt.) | $4 c_I$; stops spread in steady state |
| **Blind recovery in rotation** | $\approx -1.63$ | $-c_R$ ($-1.50$) plus residual compromise ($\approx -0.13$, using $0.8^{2.5} \approx 0.572$) |
| **Inspect only** | $-4.00$ (steady state) | Identical dynamics to no-op |
| **Uniformly random** | $-1.58$ to $-3.58$ | $0.25(-1.50) = -0.375$ recovery; symmetric `isolate`/`reconnect` yields $\approx N/2 = 2$ isolated ($-1.20$); connected compromise bounded in $[0, 2]$ |
| **Deliberate reinfection** | Strictly worse than same policy without loop | $b_R = 0$; each extra cycle pays $-c_C - c_R$ |
| **Inspect-then-Recover (sensible)** | **$-0.31$ to $-0.36$** | Beats all six degenerate policies under defaults |

**Reversal conditions:**

* **Blind recovery beats Inspect-then-Recover** when $c_R + 0.13 < 0.04(1 + m_{\text{prop}})(3 + c_R)$, i.e., **$c_R \lesssim 0.079\text{ to }0.120$** over $m_{\text{prop}} \in [0.70, 1.00]$.
* **Isolate-everything conservative bound (vs. Inspect-then-Recover):**

$$p_{\text{ext}}^* = \frac{N \cdot c_I}{E \cdot (1 + m_{\text{prop}})(D \cdot c_C + c_R)}$$

  At $N = 4, E = 2$: **$p_{\text{ext}}^* \in [0.133, 0.157]$** (at $E = 4$: $0.067\text{–}0.079$).
* **`OQ-014` guidance:** Treat $p_{\text{ext}} \lesssim 0.04$ as a **conservative guideline** measured against the un-isolating rotation reference policy, not a hard requirement.

---

## 4. Value of Inspection With Opportunity Cost $\kappa$ (`OQ-015`)

With step opportunity cost $\kappa \ge 0$ (value of the best alternative action on another node):

* Blind recovery (1 step): $-c_R - \kappa$.
* Inspect-then-recover (1 step inspect; 2nd step recover with prob $q$): $-\kappa - q(c_C + c_R + \kappa)$.

Inspecting beats blind recovery when:

$$q < \frac{c_R}{c_C + c_R + \kappa}$$

At defaults ($c_C = 1.0, c_R = 1.5$): $0.60$ when $\kappa = 0$, dropping to **$0.375$** in a busy network where $\kappa = 1.5$.

---

## 5. Scaling With $N$ & Held-Out Check at $N = 20$

### Framing Correction on the $N = 20$ Star Bound

The bound $p_{\text{ext}}^* = \frac{N c_I}{E(1+m)(D c_C + c_R)}$ compares **isolate-everything** against a single weak heuristic (**Inspect-then-Recover without precautionary isolation**). On a 20-node star ($D = N/2 + 1 = 11$, hub degree $19$), that heuristic lets the hub infect $\approx 15\text{–}17$ nodes per incident ($1 - 0.8^{11} \approx 0.914$, $1 - 0.8^{10} \approx 0.893$), producing $0.64$ recoveries/step at $E = 2$ and $3.2$ recoveries/step at $E = 10$ (exceeding the 1 action/step budget). Because the comparison baseline is weak, $p_{\text{ext}}^*$ is a **conservative lower bound** on when isolate-everything becomes optimal, not proof that the task collapses.

### Hub-Isolation Reference Policy at $N = 20$ (Entry Nodes on Leaves)

Consider a topology-aware reference policy that **isolates only the hub** and recovers leaf incidents:

* **Hub isolation cost:** $1 \cdot c_I = \mathbf{0.6\text{/step}}$ (vs. $N \cdot c_I = \mathbf{12.0\text{/step}}$ for isolate-everything).
* **Propagation:** $m_{\text{prop}} = 0$ (isolating the hub severs leaf-to-leaf spread).
* **Recoveries needed per step (at $p_{\text{ext}} = 0.02$):**
  * **$E = 2$:** $\lambda = 0.04\text{ recoveries/step}$ (well inside 1 action/step; $0.6 + 0.04 \times 12.5 = 1.1\text{/step}$, far below $12.0$).
  * **$E = 10$:** $\lambda = 0.20\text{ recoveries/step}$ (still well inside 1 action/step; even with $D \approx 11$, $0.6 + 0.20 \times 12.5 = 3.1\text{/step} \ll 12.0\text{/step}$).

**Implications:**

* **Assignment 1 upside:** Partial isolation of high-degree nodes is exactly where topology information earns its value.
* **The best strategy changes with $N$:** At $N = 4$, isolating the hub ($0.6$/step) loses to reactive inspection ($0.31$–$0.36$/step); at $N = 20$ it wins easily ($1.1$–$3.1$/step against a heuristic that cannot keep up). Policies trained on small graphs may therefore never learn precautionary isolation, the strategy that pays off at held-out sizes. This is a concrete, testable reason why size generalization is hard in this task.
* **Assignment 1 conflict flag:** Do **not** drop stars at $N = 20$ here; stars are a test family in Assignment 1 (`E4`, `E7`) and excluded from training by the rejection filter. Changing that would require an explicit Assignment 1 amendment.

### Normalization & Value Head

* Keep the reward **unnormalized** (sum over nodes) so it is **consistent with** the sum-pooled value head's linear scaling in $N$.
* Compare across held-out sizes (`E1, E2, E7, E8`) using the **gap against a same-$N$ reference baseline**, not raw per-node-step reward alone.

---

## 6. Horizon, Discounting, Security Metrics & Reward-Hacking Detection

* **Horizon & discounting:** $H = 50$. Training uses $\gamma = 0.99$ (final-step weight $0.99^{49} \approx 0.61$). Evaluation reports **undiscounted return** ($\gamma = 1.0$) alongside security metrics (`FR-022`–`FR-024`, `FR-037`, `FR-077`), explicitly documenting the train/eval mismatch.
* **End-of-horizon effect:** With $c_R = 1.5, c_C = 1.0$, recovering only pays off with $\ge 2$ steps remaining, so optimal policies withhold recovery at $t = H - 1$. Monitor recovery rates for $t \ge H - 2$ vs. mid-episode and track `FR-037` unresolved compromises.
* **Detection:** Plot reward vs. compromise ratio and connectivity ratio; flag high-reward/low-connectivity outliers and end-of-horizon withholding.

---

## 7. Recording (`FR-019` vs. `FR-071`)

* Record **per-category** step contributions summing to the scalar total (`FR-071`, `FR-021`, `FR-034`, `FR-081`): `r_compromise`, `r_isolation`, `r_recovery_cost`, `r_total`.
* Per-node compromise history is reconstructible from always-on MVP `FR-052` (compromise events) plus `FR-077` (recovery intervals).
* **Gap:** Per-node isolation history is not currently recorded (`FR-023` is aggregate only). Propose an MVP event/interval log for isolation/reconnection.

---

## 8. Proposed Requirement Impacts (Not Applied)

* Keep `FR-018` withdrawn; propose `FR-082` (recovery cost $c_R > 0$ regardless of prior state); clarify `FR-019` to align with `FR-071` per-category step logs; propose MVP per-node isolation event/interval logging.
* Close `OQ-005` and `OQ-015` with this specification (subject to re-check once `OQ-004` and `OQ-014` fix parameters).
* Flag any star-family exclusion at $N = 20$ as a conflict with Assignment 1 (`E4`, `E7`).
