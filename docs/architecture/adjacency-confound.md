# Phase 3 Design Note: Isolating Architecture from Topology Information (OQ-002)

**Phase:** 3 (System Architecture), Assignment 1: Adjacency Confound
**Status:** Accepted 2026-12-21. Submitted by the researcher and reviewed by Claude over five rounds (v1–v4 and final).
**Scope:** Design of the policy comparison for the OQ-002 qualified resolution only. Simulator, reward and environment architecture are not specified here. Requirement changes listed in §11 are proposals and have not been applied to `docs/requirements.md`.

---

## 1. Prerequisite Concepts

* **Permutation invariance vs. equivariance:** Permutation invariance means permuting node indices leaves the output unchanged; equivariance means permuting node indices permutes the output in the same order. A **value estimate** $V(s)$ needs **invariance** (one scalar for the whole network). Per-node **action scores** (logits for inspect, isolate, recover, reconnect) need **equivariance** so each score stays attached to its node; `no-op` is invariant.
* **Message passing:** A GNN layer aggregates messages from each node's local neighborhood (and combines with the node's own state) to update its representation. After $k$ layers, any node within a shortest-path distance of $k$ hops can influence a target node (assuming non-zero aggregation weights).
* **Self-attention:** An entity Transformer computes pairwise compatibility (queries, keys, values) across all entities in the set and aggregates weighted values. By default (unmasked), **every entity can influence every other entity** in a single layer, regardless of topology.
* **Size independence:** For **parameter counts**, weight matrices do not scale with $N$ (number of hosts); memory/compute may still scale with $N$ or $\vert{}E\vert{}$. For a **growing action space**, the policy uses a shared per-node head (plus a global `no-op` logit) over variable-length candidate sets rather than fixed per-slot output neurons. Sum-pooled value estimates scale linearly with $N$ (preserving magnitude when rewards/penalties are charged per node), whereas mean-pooled estimates stay $O(1)$ and systematically underestimate total return magnitude when $N$ grows beyond training size (noting PPO's value head runs only during training across $N \in \{6,8,10\}$).
* **Partial observability:** **Unknown** means no inspection has occurred (or state is unobservable/masked), so epistemic uncertainty is total. **Outdated** means a prior inspection exists, so you have a stale observation whose reliability decays with elapsed steps ($\Delta t$); conflating them hides freshness risk.

---

## 2. Factor Structure: Nested Topology Role × Operator

Because **routing on $E$ requires having $E$**, you cannot cross `no topology` with `graph routing`. The design uses **two factors** forming a single-change chain **C1 → C2 → C3 → C4**:

1. **Factor A — How topology enters the policy (3 levels, nested):**
   * `none`: No adjacency or graph descriptors anywhere.
   * `features`: Unmasked all-to-all computation; configured adjacency $A_{ij}$ enters solely as a pairwise additive input bias.
   * `routing`: Computation is restricted to neighbors defined by $A$ (message passing or adjacency-masked attention).
2. **Factor B — Aggregation operator (2 levels):**
   * `attention`: Scaled dot-product softmax weighting (data-dependent weights).
   * `fixed`: Uniform mean aggregation with learned projection (fixed $1/\vert{}N(v)\vert{}$ weights).

**Definition.** A policy is **graph-based** if it uses the graph topology to route computation. It is **non-graph** if its computation graph is independent of $E$, even if topological information is passed in as input.

| Topology Role \ Operator | `attention` | `fixed` (mean agg) |
| --- | --- | --- |
| **`none`** | **C1: Attn-NoTopo** (unmasked, no $A$) | *Dropped* |
| **`features`** | **C2: Attn-Bias** (unmasked + $A_{ij}$ bias) | *Not applicable* |
| **`routing`** | **C3: GAT-Masked** (masked attn + $A_{ij}$) | **C4: MPNN-Mean** (mean agg over $A$) |

* **C1 vs. C2** *(topology info)*: Tests whether giving a non-graph Transformer raw adjacency $A_{ij}$ and degree helps over being topology-blind.
* **C2 vs. C3** *(routing — **primary OQ-002 contrast**)*: Both use `attention` and receive the exact same $A_{ij}$ and degree scalar; **only routing changes** (all-to-all vs. neighbor-masked). Because $b \to +\infty$ lets C2 approximate C3's mask, a **C3 win** reflects **inductive bias and sample efficiency** (hard routing finds the sparse solution faster within 200k steps), not strictly greater representational capacity.
* **C3 vs. C4** *(operator)*: Both use `routing` over $A$; **only the aggregation operator changes** (`attention` vs. `fixed` mean).
* **C1 vs. C4** *(combined contrast)*: End-to-end naive baseline gap; never interpreted as a single-factor effect.

---

## 3. Exact Topology Input & Degree Specification

Every policy receiving topology (**C2, C3, C4**) receives:

1. The binary **configured adjacency matrix** $A \in \{0,1\}^{N \times N}$ (configured topology per FR-040), with self-loops $A_{ii} = 1$ added as a design choice. Isolation is encoded solely in the per-node connectivity feature (FR-041), not by mutating edges.
2. A **size-independent raw degree scalar**: $d_v = \log(1 + \deg(v))$, where $\deg(v)$ counts configured neighbors in $A$ excluding the self-loop. It depends only on node $v$'s local neighborhood, not on $N$ or any global summary.

| Condition | Exact Topology Input | How It Enters |
| --- | --- | --- |
| **C1: Attn-NoTopo** | None | — |
| **C2: Attn-Bias** | Binary $A_{ij}$ + $d_v$ | Learned scalar bias $b_{l,h} \cdot A_{ij}$ (one scalar per head $h$ per layer $l$) added to pre-softmax attention logits; no masking; $d_v$ concatenated to node features |
| **C3: GAT-Masked** | Binary $A_{ij}$ + $d_v$ | Hard attention mask ($-\infty$ where $A_{ij} = 0$); $d_v$ concatenated to node features |
| **C4: MPNN-Mean** | Binary $A_{ij}$ + $d_v$ | Defines neighborhood $N(v) = \{u : A_{uv} = 1\}$ for mean aggregation; $d_v$ concatenated to node features |

---

## 4. Size Independence & Architecture Choices

* **Value scale (pooling):** **$\sum_i \text{MLP}(h_i)$** (sum *after* the per-node value projection). Guarantees linear additivity in $N$ across training sizes $N \in \{6, 8, 10\}$ without saturating a nonlinear activation on large unscaled sums.
* **No-op prior bias:** A constant bias $\log(c)$ gives $p(\text{no-op}) = \frac{c}{4N + c}$ (at $c=1$: $4.0\%$ at $N=6$, $\approx 1.2\%$ at $N=20$). Holding it constant requires an $N$-dependent bias $\log\left(\frac{4N p_0}{1 - p_0}\right)$. We keep bias initialized at `0` (size-independent) and **log `no-op` selection rate vs. $N$** as a diagnostic.
* **Attention dilution:** Scaling by $1/\sqrt{d}$ controls variance with width, not $N$, and LayerNorm does not stop softmax dilution over $N$ tokens. We **log attention entropy across $N$** strictly as a diagnostic.
* **Depth & parameters:** Hold depth fixed at **$L = 3$** layers across C1–C4 (matching C3/C4's 3-hop receptive field as part of the inductive bias under test) and tune hidden width $d$ slightly to keep trainable parameter counts within **$\pm 10\%$**.

---

## 5. Partial Observability & Action Memory (FR-038, FR-041–045, FR-069)

Exact per-node input vector (identical across C1–C4; **C2–C4 additionally concatenate $d_v$**):

1. **Inspection status (one-hot, 3 dims):** `[unknown, healthy, compromised]`.
2. **Connectivity state (FR-041, one-hot, 2 dims):** `[connected, isolated]`.
3. **Inspection age (2 dims):** `has_inspection` (binary) + normalized elapsed steps $\min(\Delta t / H, 1.0)$, where $T_{\text{scale}} = H$ (episode horizon) to prevent clipping within an episode.
4. **Action memory (3 dims):** `[last_action_was_recover, last_action_was_inspect, steps_since_last_action / H]`. This **reduces state aliasing** (between "unrecovered" and "recovered since last inspection") without claiming the POMDP becomes Markov.

---

## 6. Evaluation Matrix, Splits & OQ-011 Overlap Constraint

### Evaluation Cell Matrix (CG1: single shifts + joint shifts)

Training values: **Sizes** $N \in \{6,8,10\}$, **Families** `train_fam`, **Attacker** $\pi_A^{\text{train}}$.

| Cell | Size ($N$) | Topology Family | Attacker Policy | Shift Type |
| --- | --- | --- | --- | --- |
| **E0** | $\{6,8,10\}$ | `train_fam` | $\pi_A^{\text{train}}$ | In-distribution baseline |
| **E1** | $14$ | `train_fam` | $\pi_A^{\text{train}}$ | Single: size |
| **E2** | $20$ | `train_fam` | $\pi_A^{\text{train}}$ | Single: size |
| **E3** | $\{6,8,10\}$ | `path` | $\pi_A^{\text{train}}$ | Single: family |
| **E4** | $\{6,8,10\}$ | `star` | $\pi_A^{\text{train}}$ | Single: family |
| **E5** | $\{6,8,10\}$ | `ring` | $\pi_A^{\text{train}}$ | Single: family |
| **E6** | $\{6,8,10\}$ | `train_fam` | $\pi_A^{\text{test}}$ | Single: attacker |
| **E7** | $20$ | `star` | $\pi_A^{\text{test}}$ | Joint (all 3 axes) |
| **E8** | $20$ | `path` | $\pi_A^{\text{test}}$ | Joint (all 3 axes) |

* **Relabelled identifiers:** Moved out of generalization axes into a **unit/correctness test under FR-074** (asserting invariant value estimates and identically permuted action logits on a permuted held-out graph).

### Family Disjointness Constraint (provisional, OQ-011 dependency)

To prevent training and validation families from generating test-family graphs (`path`, `star`, `ring`), **OQ-011 must enforce a graph-isomorphism rejection filter (plus parameter bounds) on all generated training and validation graphs**:

1. **Rejection rule:** Any sampled training/validation graph isomorphic to a path ($P_N$), star ($K_{1,N-1}$), or ring ($C_N$) is rejected and resampled.
2. **Parameter bounds:**
   * If using Watts–Strogatz: require base degree $k \ge 4$ and rewiring probability $p \ge 0.2$ (never $k=2$ with low $p$).
   * If using regular graphs: require degree $r \ge 3$ (exclude 2-regular connected graphs, which are rings). $N \cdot r$ must be even; this holds at all planned sizes, which are even.
   * If using Erdős–Rényi: reject any graph with $\vert{}E\vert{} = N - 1$ (trees, which can coincide with paths/stars at $N=6$).
   * Grids (validation family): both dimensions $\ge 2$ and not $2 \times 2$ (a $1 \times N$ grid is a path; a $2 \times 2$ grid is a ring).

### Attacker Policy Axis (provisional, OQ-004 dependency)

Train on $\pi_A^{\text{train}}$, validate on $\pi_A^{\text{val}}$, evaluate on withheld $\pi_A^{\text{test}}$ per OQ-004.

---

## 7. Validation Split, Tuning Protocol & Confounds

* **Splits:** Train $N \in \{6, 8, 10\}$; Validation **$N = 12$** (mild extrapolation), disjoint validation family (e.g., `grid`) and $\pi_A^{\text{val}}$; Test per E0–E8 with disjoint seeds.
* **Tuning protocol (3 configs × 2 seeds = 6 runs of 50k steps per condition):**
  * **Why 2 seeds:** Averaging 2 seeds reduces the standard deviation of the selection score by a factor of $\sqrt{2}$ (about 29%), lowering single-seed noise within the same 6-run budget.
  * **Named configurations (fixed 3-point diagonal/bracketed sweep over learning rate & entropy coefficient, chosen against validation return at $N=12$):**
    1. `low`: lr $= 1 \times 10^{-4}$, ent_coef $= 0.005$
    2. `mid`: lr $= 3 \times 10^{-4}$, ent_coef $= 0.01$
    3. `high`: lr $= 1 \times 10^{-3}$, ent_coef $= 0.02$
  * *Caveats:* 50k steps favors fast initial learning over asymptotic performance; accepted as a coarse stability filter only. The diagonal sweep moves learning rate and entropy coefficient together, so their separate effects cannot be distinguished.

**Between-condition confounds and controls:**

1. **Parameter count / depth:** Hold $L=3$ fixed; match total trainable parameters within $\pm 10\%$.
2. **Action head & masking:** Identical shared module class for logits, `no-op`, and obs-only masking.
3. **Training budget & RL algorithm:** Identical PPO implementation, rollout length, update epochs, and fixed total env steps (no early stopping).
4. **Normalization layers:** Identical pre-norm `LayerNorm` placement across C1–C4.
5. **Positional / structural encodings:** No node-index embeddings; $d_v$ and $A_{ij}$ are declared explicitly in §3.
6. **Training-size distribution:** Identical sampling probabilities over $N \in \{6, 8, 10\}$.
7. **Evaluation pairing:** Same env seeds/graph instances within each cell across conditions.
8. **OQ-012 leakage (deferred note):** Because the policy is a function of the observation alone, it can only use what is in the observation at test time; the FR-038–045 verification criteria test that observations do not expose hidden security state. Any future offline audit checking whether a policy targets uninspected nodes above chance must condition on **"without a neighbour *known* to be compromised"** (using observed state, not hidden state). Recorded as an **OQ-012** follow-up item.

---

## 8. Fixed-Size MLP Decision (OQ-013)

**Excluded.** Building one separate MLP per $N$ (as in E05) cannot address OQ-002's held-out size requirement, and padding to $N=10$ reintroduces position dependence. E05 is cited as prior fixed-size evidence only.

---

## 9. Compute Estimate & Contingency

* **Assumed hardware:** Local workstation (1× consumer GPU or 8-core CPU); **400 env steps/sec** baseline for $N \le 10$ graphs (assumption; to be measured once the simulator exists).
* **Training:** 4 conditions × 10 seeds × 200,000 steps $= 8{,}000{,}000$ steps $\div 400 = \mathbf{5.56\text{ hrs}}$.
* **Tuning:** 4 conditions × 3 configs × 2 seeds × 50,000 steps $= 1{,}200{,}000$ steps $\div 400 = \mathbf{0.83\text{ hrs}}$.
* **Evaluation:** 4 conditions × 10 seeds × 9 cells × 100 ep × 50 steps $= 1{,}800{,}000$ env steps. With $N=20$ cells (E2, E7, E8) budgeted at ~2× step cost (+600k eq. steps), effective load is $2.4\text{M}$ eq. steps $\div 400 = \mathbf{1.67\text{ hrs}}$. *(Note: **E1 at $N=14$** also costs modestly more per step than $N \le 10$, though less than 2×; actual wall time will sit slightly above 1.67 hrs.)*
* **Grand total:** **$\approx 8.1\text{ hours}$** locally.
* **Doubling contingency:** If mean validation return increases by **more than 10% between 150k and 200k steps** on any condition, double training to 400k steps for all four conditions equally (+$\approx 5.56\text{ hrs}$; total **$\approx 13.6\text{–}13.7\text{ hrs}$**).

---

## 10. Interpreting Results & Multiple-Comparison Control

* **Unit of replication:** One **training run (seed)**. For each condition $c$ and cell, compute one run mean $\bar{R}_{c,s}$ ($s = 1,\dots,10$). Evaluation episodes are paired by env seed *within* a cell to reduce episode noise, never pooled across runs.
* **Bootstrap & reported statistics:** For each pairwise contrast, draw **independent (unpaired) bootstrap resamples** of the 10 run means per condition ($B = 10{,}000$ replicates) to obtain a **two-sided percentile bootstrap p-value** and an **unadjusted 95% percentile CI** on $\bar{R}^*_{A} - \bar{R}^*_{B}$.
* **Primary vs. secondary families (Holm–Bonferroni at $\alpha = 0.05$):**
  * **Primary family (9 tests):** **C2 vs. C3** across all 9 evaluation cells (E0–E8). Apply **Holm–Bonferroni** to the 9 two-sided bootstrap p-values; report **Holm-adjusted p-values** alongside the **unadjusted 95% percentile CIs** (since Holm adjusts p-values, not standard CIs).
  * **Secondary family (27 tests, exploratory):** C1–C2, C3–C4, and C1–C4 across E0–E8, with Holm–Bonferroni applied separately within this secondary family and reported as Holm-adjusted p-values + unadjusted 95% CIs.
* **Decision rule and wording:** The **Holm-adjusted p-value decides**. The unadjusted CI is descriptive only. A Holm-adjusted $p \ge 0.05$ is reported strictly as **insufficient evidence to separate**, never as equivalence.
* **Per-axis reporting & diagnostics:** Report results separately for each cell (E0–E8). Treat "over-smoothing / over-squashing" as a hypothesis to check via layer-wise cosine similarity and performance stratified by shortest-path distance. All conclusions are strictly scoped to **this simulator, reward function, and horizon $H$**.

---

## 11. Requirement Impacts (Proposals Only — Not Applied)

* **FR-040 (Flagged for C1):** Permit topology-ablated baselines under OQ-002.
* **FR-038–045 & FR-017 / FR-070 (Flagged for action memory):** Extending observations with the 3-dim action-memory vector changes observation contents. Valid-action masks (FR-017, FR-070) do **not** use action memory.
* **FR-074 (Eval-time test):** Add a unit test asserting invariant value estimates and identically permuted action logits under graph permutation.
* **Open-question dependencies:** **OQ-011** (disjoint family sets + isomorphism rejection filter), **OQ-004** (train/val/test attacker policies), and **OQ-012** (audit conditioning on *known* compromised neighbors).

---

## Addendum (2026-12-23): Changes from Assignment 2

Assignment 2 (`docs/architecture/observation-model.md`) changes the following. Earlier sections of this note are left as accepted; where they conflict, this addendum applies.

1. **Action memory moves to the shared defender wrapper.** The features in §5 item 4 are computed by a wrapper from the defender's own actions, not provided in the environment observation. This supersedes the §11 proposal to extend the observation contents under FR-038–045. The features are unchanged and remain identical across C1–C4; valid-action masks still do not use them.
2. **The FR-040 exception is no longer needed.** The environment always supplies the configured topology; C1 simply does not use it. This supersedes the §11 FR-040 item. C1 remains the `none` level of Factor A.
3. **Step feature added.** `step_index / H` is computed by the wrapper and broadcast identically to every node in all four conditions, because the optimal policy is non-stationary under a fixed horizon (FR-056). The per-node input vector in §5 gains this one dimension.
