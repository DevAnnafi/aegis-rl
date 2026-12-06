# OQ-001: Custom Simulator vs. Existing Benchmark — Parts 1 and 2

**Date:** 2026-12-02  
**Status:** OQ-001 resolved: Custom selected under the predefined stopping rules (§16). Reviewer approved 2026-12-05.

## 1. Source: CybORG paper

| Field | Notes |
|---|---|
| Title | CybORG: A Gym for the Development of Autonomous Cyber Agents |
| Authors | Maxwell Standen, Martin Lucas, David Bowman, Toby J. Richer, Junae Kim, Damian Marriott |
| Year | 2021 |
| Link | https://ar5iv.labs.arxiv.org/html/2108.09118 |
| Research question | How to train and evaluate autonomous cyber agents (red and blue) across both fast simulation and realistic emulation using a common interface (CybORG paper Abstract, §1). |
| Methodology | Built CybORG with a dual-fidelity architecture (finite-state simulator and AWS emulator) behind a shared OpenAI Gym interface, and evaluated 21 independently trained red-team RL agents transferred from simulation to emulation on a test scenario (CybORG paper §3, §5.1–5.2). |
| Experimental environment | Scenario in §5.1 uses 3 hosts across 2 subnets (an attacker subnet with 1 Metasploit host and an internal subnet with 1 Ubuntu 18 gateway host and 1 Windows 2008 internal host) with 1 red agent and no blue or grey agents (CybORG paper §5.1). |
| Baseline models | Not reported in §5.2 (evaluates 21 independently trained red RL agents in the emulator rather than comparing against baseline policies) (CybORG paper §5.2). |
| Evaluation metrics | §5.2 measures emulator evaluation success across 21 independently trained RL agents run 10 times each in the emulator, giving 139 successful tests and a 66% success rate (CybORG paper §5.2). Derived: 21 × 10 = 210 total emulator runs; 210 − 139 = 71 unsuccessful runs. |
| Results | §5.2 reports 139 successful emulator tests across 21 trained RL agents (10 emulator runs per agent), yielding a 66% success rate, with nearly half of the trained agents succeeding on every emulator run (CybORG paper §5.2). Derived: 71 of 210 runs were not successful. §5.2 describes failure causes qualitatively and does not report a numeric breakdown of failure counts (CybORG paper §5.2). |
| Limitations | Authors' stated / §5.2 & §7 items: §7 identifies two specific future-work gaps—developing blue-agent actions, sensors, and actuators, and building a more complex scenario involving deception; §5.2 notes that some emulator failures stemmed from an agent overfitting to an artefact in the simulator's observations (CybORG paper §5.2, §7). Interpretation: The 2021 paper reflects an early snapshot rather than later CAGE Challenge releases (such as CAGE 4) and evaluates only a 3-host red-team scenario without blue-agent RL training. |
| Relevance to Aegis | Relevant as a reference point for dual-fidelity simulation/emulation design, Gym-style environment wrapping, simulator observation-artefact risks, and comparability with published CAGE/ACO benchmarks (such as OQ-002 and OQ-010) (CybORG paper §1, §3, §5.2). |

## 2. Source: CyberBattleSim

| Field | Notes |
|---|---|
| Link | https://github.com/microsoft/CyberBattleSim |
| Publication type | Open-source GitHub repository and accompanying blog/project materials, with no standalone peer-reviewed paper from the original authors (CyberBattleSim README). |
| Purpose | Experimentation platform to research how automated agents interact and evolve in abstract simulated network environments, staying high-level to avoid low-level weaponization (CyberBattleSim README, "Project goals"). |
| Learning agent role | Attacker RL training in the core framework, paired with built-in stochastic/rule-based defender mechanics rather than a blue RL training pipeline (CybORG paper §2; CyberBattleSim README, "Project goals"). |
| Observation model | Partial observability where the attacker starts on an initial compromised node and incrementally discovers reachable hosts, credentials, and network connectivity through actions (CyberBattleSim docs, quickintro.md). |
| Topology definition | Directed annotated graph built in Python/NetworkX where nodes represent hosts with properties/vulnerabilities and edges represent connectivity or knowledge, including static samples and procedural generators (CyberBattleSim README; quickintro.md). |
| Interface | Python OpenAI Gym / Gymnasium environment interface (CyberBattleSim README, "How to instantiate the Gym environments?"). |
| License | MIT License (matches both README and GitHub repository license metadata `MIT`) (CyberBattleSim README; GitHub API `repos/microsoft/CyberBattleSim`). |
| Last activity | Latest default-branch commit on 2026-08-25 per GitHub repository commit history (GitHub API `repos/microsoft/CyberBattleSim`). |

## 3. Guiding questions

### Q1. Which party is the learning agent designed for?
CybORG is designed to support both red and blue agents across scenarios, though the initial 2021 paper only implemented and evaluated red-agent training and left blue-agent training as future work in §7 (CybORG paper Abstract, §5.1, §7). CyberBattleSim's RL interface is designed for an attacker agent performing lateral movement against a built-in rule-based defender rather than a trainable blue RL agent (CybORG paper §2; CyberBattleSim README, "Project goals").

### Q2. Does the defender see compromise directly? Is there anything like our inspect action?
In CAGE 4, blue agents observe malicious process and network events rather than raw ground-truth compromise flags, and use targeted defensive actions (`Monitor`, `Analyse`, `DeployDecoy`, `Remove`, `Restore`, `BlockTrafficZone`, `AllowTrafficZone`), where `Analyse` inspects host state for compromise artifacts (CAGE 4 Challenge Details, Appendix B; CAGE 4 documentation: Observations, Blue Actions). CyberBattleSim models partial observability from the attacker's perspective rather than a CAGE-style blue `Analyse` action (CyberBattleSim docs, quickintro.md).

### Q3. Could you generate 100 path/star networks of different sizes?
CyberBattleSim defines topologies as Python/NetworkX graphs with programmatic generators (such as `chainpattern.py` and `generate_ad`) where each node is populated with properties, services, and vulnerabilities (CyberBattleSim README; quickintro.md). Interpretation: Generating 100 path or star graphs of varying sizes in CyberBattleSim is feasible in Python, provided node-level services and vulnerabilities are also populated alongside edges. In CybORG / CAGE 4, scenarios use a fixed multi-zone layout with randomized host counts per zone (up to 16 hosts per zone), so generating 100 arbitrary path or star topologies of varying sizes requires writing a custom scenario generator around CybORG's configuration schema (CybORG paper §3, §4.1; CAGE 4 Challenge Details; CAGE 4 BlueFlatWrapper docs).

### Q4. Graph or fixed-size vector given to the agent, and what that means for FR-065/066?
In CAGE 4, `BlueFlatWrapper` produces fixed-size flattened observation and action vectors bounded by a maximum of 16 hosts per zone rather than passing a raw dynamic graph object by default (CAGE 4 documentation: Observations, Wrappers). Interpretation: Because **FR-065–066** (`[Later]`) require evaluating trained policies on network sizes and topology families absent from training, a fixed-size flat vector capped at 16 hosts per zone cannot natively ingest larger networks or unseen topology structures without custom graph-based observation wrappers.

### Q5. Is the attacker scripted, stochastic or learned?
In the 2021 CybORG evaluation (§5.1–5.2), the attacker is a learned RL policy trained in simulation and evaluated in emulation, whereas CAGE 4 evaluates blue defenders against `FiniteStateRedAgent` (a probabilistic finite-state attacker) and defined scenario behaviors (CybORG paper §5.1–5.2; CAGE 4 Challenge Details). CyberBattleSim supports both scripted/baseline policies and RL agents on the attacker side alongside a stochastic rule-based defender (CyberBattleSim README).

### Q6. Interface and seeding?
Both CybORG and CyberBattleSim expose Python Gym/Gymnasium-style `reset` and `step` interfaces (CybORG paper §3; CyberBattleSim README). In CAGE 4, `EnterpriseScenarioGenerator` accepts an `np_random` generator object for scenario generation, though the 2021 CybORG paper does not mention RNG seeding or deterministic reproducibility in §5.2 or elsewhere (CybORG paper §5.2; CAGE 4 EnterpriseScenarioGenerator reference).

### Q7. Which Table 1 criteria matter for Aegis?
CybORG Table 1 compares environments across `Simulation`, `Emulation`, `Scalable`, `Flexible`, `Efficient`, `Adversarial CO`, and `Designed for RL` (CybORG paper Table 1). Interpretation: For Aegis's MVP, `Adversarial CO`, `Designed for RL`, `Flexible`, `Scalable`, and `Efficient` matter most for training and evaluating autonomous defense across varied scenarios, whereas `Emulation` is not needed for MVP.

### Q8. Which of our requirements would extending CybORG force us to bend? Name FR IDs.
Comparing CAGE 4's documented mechanics against Aegis's specification identifies four concrete conflicts (CAGE 4 Challenge Details, Appendix A; CAGE 4 Blue Actions, Wrappers):
- **FR-014 and FR-028 (node-level isolation):** Aegis isolates individual nodes, whereas CAGE 4's `BlockTrafficZone` / `AllowTrafficZone` actions block or allow traffic at the whole-zone level rather than isolating single hosts (CAGE 4 Blue Actions).
- **FR-053 and FR-068 (step/timing semantics):** CAGE 4 actions have multi-step execution durations (Appendix A of Challenge Details), which conflicts with Aegis's step-timing and action-execution assumptions under **FR-053** and **FR-068** (CAGE 4 Challenge Details, Appendix A).
- **FR-059–061 (path and star topology families selected via configuration):** CAGE 4 relies on a fixed enterprise multi-zone layout with randomized host counts per zone rather than selectable path and star topology families (CAGE 4 Challenge Details).
- **FR-065–066 (`[Later]` generalization to unseen network sizes and topology families):** CAGE 4's `BlueFlatWrapper` outputs fixed-size vectors capped at 16 hosts per zone, preventing direct zero-shot evaluation on larger networks or unseen topology families without replacing the observation/action representation (CAGE 4 Wrappers).

## 4. Preliminary comparison matrix

| Criterion | Custom | CybORG | CyberBattleSim |
|---|---|---|---|
| Defender support | Required by FR-013–017, FR-030; high build cost to implement defender actions and state transitions from scratch. | Multi-agent red/blue framework in CAGE 4 (`Monitor`, `Analyse`, `DeployDecoy`, `Remove`, `Restore`, `BlockTrafficZone`, `AllowTrafficZone`) (CAGE 4 Blue Actions). | Rule-based stochastic defender only; no native blue RL training interface (CybORG paper §2; CyberBattleSim README, "Project goals"). |
| Partial observability | Required by FR-038–045; must build sensor filtering and partial-state tracking from scratch. | Enforced; blue agents observe malicious process and network events via wrappers rather than full raw state (CAGE 4 Challenge Details, Appendix B; CAGE 4 Observations). | Enforced; attacker starts on one node and incrementally discovers nodes and edges (CyberBattleSim docs, quickintro.md). |
| Topology generation | Required by FR-059–061; full control over path/star topology generators at full build cost. | Structured scenario files and CAGE 4 fixed zone configurations with randomized host counts per zone (CybORG paper §4.1; CAGE 4 Challenge Details). | Python/NetworkX graph builders (`chainpattern.py`, `generate_ad`) registered as Gym environments (CyberBattleSim README). |
| Graph representation | Required by FR-001, FR-065–066; must implement graph data structures and transitions ourselves. | Subnet-and-host state model with `BlueFlatWrapper` fixed-size vectors capped at 16 hosts per zone in CAGE 4 (CybORG paper §4.1; CAGE 4 Wrappers). | Explicit directed annotated graph where nodes are hosts and edges are traffic/knowledge (CyberBattleSim docs, quickintro.md). |
| Reproducibility / seeding | Required by FR-010, NFR-001; deterministic RNG seeding must be built and verified internally. | CAGE 4 `EnterpriseScenarioGenerator` accepts `np_random`, while 2021 paper §5.2 never mentions seeding; end-to-end episode determinism unverified (CybORG paper §5.2; CAGE 4 EnterpriseScenarioGenerator reference). | unverified |
| Maintenance & license | Full internal ownership and IP control, with full maintenance burden on our team. | README states MIT License; GitHub license metadata reports NOASSERTION; `cage-challenge/CybORG` last pushed June 2024, separate from CAGE 4 repo (CybORG README; GitHub API `cage-challenge/CybORG`). | MIT License (both README and GitHub metadata); latest commit 2026-08-25; cited to `Microsoft Defender Research Team` (CyberBattleSim README; GitHub API `microsoft/CyberBattleSim`). |

## 5. Preliminary view (not a decision)

Interpretation: Neither option is ruled out before Part 2. CybORG (specifically CAGE 4's blue-agent actions and malicious process/network event observations) provides an established multi-agent cyber defense benchmark with comparability to published CAGE/ACO work, while a custom simulator avoids bending **FR-014/FR-028** (per-node isolation vs. whole-zone traffic blocking), **FR-053/FR-068** (step timing vs. multi-step action durations), **FR-059–061** (configurable path and star topology families), and **FR-065–066** (evaluating on unseen network sizes and topology families beyond 16 hosts per zone), at the cost of building core simulation infrastructure from scratch. CyberBattleSim remains misaligned with Aegis's trainable blue-agent requirement.

## 6. Open questions for Part 2

1. **Wrapper and observation fidelity vs. FR-065–066 (`[Later]`):** How much custom wrapper work is required in CAGE 4 to bypass `BlueFlatWrapper`'s 16-host-per-zone fixed-size cap and expose graph-structured observations for evaluating on unseen network sizes and topology families, compared to YAWNING-TITAN?
2. **Topology and action-model extensibility vs. FR-014/028, FR-053/068, and FR-059–061:** How cleanly can CAGE 4 be adapted to support configurable path and star topology families, per-node isolation instead of whole-zone blocking, and Aegis's step-timing semantics versus building a minimal custom simulator?
3. **Deterministic seeding via `np_random` (FR-010, NFR-001):** How does passing `np_random` to CAGE 4's `EnterpriseScenarioGenerator` interact with step-level randomness and `FiniteStateRedAgent` transitions so full episodes are reproducible across runs?

---

---

# Part 2: Build-vs-Extend Decision

**Date:** 2026-12-02

**Status:** Feasibility testing concluded; Custom selected (§16). Reviewer approved 2026-12-05.

## 7. Must-have criteria

### 7.1 Must-have criteria

| ID | Must-have | Related requirements | Rationale | Failure condition |
|---|---|---|---|---|
| M1 | Trainable defensive agent | FR-013–FR-016 | A learning agent must make defensive decisions affecting security outcomes. Exact defensive actions are not mandatory. | Supporting a trainable defender requires rewriting the simulation core rather than configuration or bounded extensions. |
| M2 | Configurable partial observability | FR-038, FR-042–FR-045 | Evaluate defensive decisions without privileged access to hidden security states. The exact observation model remains provisional. | Hidden security information cannot be separated from authorized observations through configuration or bounded extensions. |
| M3 | Configurable network structures and sizes | FR-059–FR-061, FR-065–FR-066 | Structural generalization requires evaluation across different network sizes and connectivity patterns. Specific topology families are not mandatory. | Network structures or sizes cannot be changed through configuration or bounded extensions. |
| M4 | Accessible graph-structured information | FR-039–FR-041 | Graph-based policies require node identities, relationships and observable node attributes. Native graph objects are not mandatory. | Required graph information cannot be extracted or converted through configuration or bounded extensions. |
| M5 | Seeded experimental reproducibility | FR-010, NFR-001 | Controlled randomness enables repeatable experiments and meaningful policy comparisons. | Experimental randomness cannot be controlled sufficiently through configuration or bounded extensions. |

### 7.2 Ranking criteria

| ID | Criterion | Rationale | Evaluation |
|---|---|---|---|
| R1 | Comparability with published research | Existing benchmarks and experimental protocols can improve the interpretability and reproducibility of research findings. | Published benchmarks, baseline implementations, experimental protocols and independent validation. |
| R2 | Engineering effort and maintenance | Simulator development competes with the time available for investigating graph-based defensive policy generalization. | Codebase familiarization, implementation, integration, testing, validation, dependencies and fork maintenance. |
| R3 | External validity | Experimental findings should be interpreted in relation to the realism and limitations of the underlying simulation. | Fidelity and validation of network behaviour, attacker mechanisms and defensive operations. |

### 7.3 Assessment scale

| Value | Meaning |
|---|---|
| Native | Existing capability supported by implementation or documentation evidence. |
| Extension | Capability can plausibly be added while preserving the core architecture; identify the required work. |
| Fail | Capability cannot be achieved through configuration or bounded extensions and requires rewriting the core. |
| Unverified | Available evidence is insufficient to establish the capability or its extension requirements. |
| Planned | Unimplemented capability belonging to a proposed custom simulation component; identify the required work. |

Native does not imply that Aegis has independently validated the capability through runtime testing.

Extension identifies an evidence-supported implementation path rather than a guarantee of successful integration.

Planned is reserved for custom simulation components, including custom components within the Hybrid option.

**Definition of bounded extension:**

Configuration, wrappers, adapters, scenario generators, subclasses and localized state-transition changes that preserve the core architecture qualify.

The cumulative target is 60 engineering hours, corresponding to ten working days at six hours per day.

This estimate includes:

- Codebase familiarization.
- Implementation.
- Integration.
- Testing.
- Validation.
- Initial dependency and maintenance preparation.

**Effort limit rule:**

Exceeding 60 hours does not automatically produce a Fail rating.

Mark the option as exceeding the target and compare its total estimated effort with Custom under R2.

Use effort ranges, document assumptions and compare equivalent implementation scope.

An option may be excluded on engineering-effort grounds if its estimated range lies entirely above the corresponding Custom range, subject to consideration of R1 and R3.

Overlapping ranges are not conclusive evidence for exclusion.

Total all Planned work for Custom under R2.

A Fail excludes an option unless the relevant criterion is reconsidered with documented justification.

Unverified remains unresolved.

Planned is not equivalent to Native.

Meeting the proposed Aegis specification alone is insufficient justification for selecting a custom simulator.

### 7.4 Scope and fairness

The following are not independent must-have criteria:

- Exact defensive action definitions.
- Specific topology families, such as path and star.
- Native graph-object observations.
- Built-in training and evaluation dataset splits.
- Built-in enforcement of disjoint training and evaluation seeds.
- A specific reinforcement learning interface or library.

Partial observability requires configurable information restrictions rather than the exact Aegis inspection model.

Apply the same research objectives and engineering scope to all options.

Existing environments must not be penalized for differences from provisional Aegis requirements when those differences do not prevent the intended research.

Existing environments must not be penalized for defects in optional components that Aegis would not use.

Custom must not receive favourable assessments solely because its implementation defects have not yet been discovered.

**Changes after reading:**

- 2026-12-02: Clarified that 60 engineering hours is a comparison threshold rather than an automatic exclusion condition.
- 2026-12-02: Shortened the must-have failure conditions and ranking criterion descriptions during document revision. This wording change occurred after reviewing source material and was not initially documented.
- 2026-12-02: Restored explicit references to configuration and bounded extensions in the failure conditions.
- 2026-12-02: Restored explicit rationales for R1, R2 and R3.
- 2026-12-02: Clarified that Planned applies to unimplemented custom components, including those within the Hybrid option.
- 2026-12-02: Clarified that unused optional components should not contribute repair costs to an implementation estimate.
- 2026-12-02: Revised the engineering-effort exclusion rule from "exceeds Custom's estimate" to requiring the candidate's estimated range to lie entirely above Custom's estimated range, subject to consideration of R1 and R3. This substantive decision-rule change occurred after reviewing source material.

- 2026-12-03: §14 refines §11’s six-hour fallback into two-hour and four-hour sub-limits and a two-change cap. Recorded before PrimAITE testing.

No must-have or ranking criterion was intentionally added or removed.

However, the post-reading wording changes and modification of the exclusion rule are acknowledged as methodological limitations.

Future evaluation criteria and decision rules should be committed before literature review begins to preserve an independently reviewable baseline.

## 8. Sources

### 8.1 YAWNING-TITAN paper

| Field | Notes | Section + quote |
|---|---|---|
| Title | Developing Optimal Causal Cyber-Defence Agents via Cyber Security Simulation | Title page |
| Authors | Alex Andrew, Sam Spillard, Joshua Collyer, Neil Dhir | Title page |
| Year | 2022 | arXiv:2207.12355 |
| Link | https://arxiv.org/abs/2207.12355 | |
| Research question | Can DCBO minimize intrusion-related and intervention costs through defensive interventions? | Abstract: "perform optimal interventions on host nodes" |
| Methodology | Simulated observations, structural causal relationships and Bayesian optimization comparisons. | §5–6 |
| Experimental environment | Ten identical ten-node environments; up to 25 steps, ending early if the high-value target is compromised. One topology; no cross-topology evaluation. | §6 |
| Baseline models | BO and CBO compete with the proposed application of DCBO. PPO is a separate comparison. | Abstract: "We propose that dcbo can act as a blue agent" |
| Evaluation metrics | Convergence toward minimum operating cost, intervention expenditure and cumulative PPO reward. | §5.2; §6; Figures 3–4 |
| Results | CBO generally converges faster than DCBO; causal methods improve convergence relative to BO. The PPO comparison is inconclusive. | §7: "converges to the optimal decision the quickest" |
| Limitations | Causal assumptions, continuous interventions and no evaluation on unseen topologies. | §8 |
| Relevance to Aegis | Candidate simulator with overlapping defensive mechanisms; variable-size policy interfaces require adaptation. | §4; interpretation |

#### Implementation sources

- Paper: https://ar5iv.labs.arxiv.org/html/2207.12355
- Repository: https://github.com/dstl/YAWNING-TITAN
- Documentation: https://dstl.github.io/YAWNING-TITAN/
- Source code: https://github.com/dstl/YAWNING-TITAN/tree/main/src/yawning_titan

The repository was archived on March 13, 2025.

This is relevant to R2 because extending an archived project may require independent dependency maintenance, bug fixes and maintaining a fork.

The paper and later implementation are treated as distinct sources.

Implementation findings below are based on static source-code inspection rather than runtime tests.

#### Python and dependency compatibility

**Fact:**

The technical reviewer identified the following requirements in YAWNING-TITAN's pyproject.toml:

| Dependency | YAWNING-TITAN requirement | Current Aegis environment |
|---|---|---|
| Python | >=3.8, <3.11 | 3.12.3; incompatible |
| Gym | ==0.21.0 | Compatibility not established |
| PyTorch | ==1.13.1 | Compatibility not established |
| NetworkX | ==2.5.1 | 3.7; conflict |

Sources:

- https://github.com/dstl/YAWNING-TITAN/blob/main/pyproject.toml
- Local environment and dependency verification by the technical reviewer.

**Interpretation:**

YAWNING-TITAN cannot be installed directly into Aegis's current Python environment while satisfying its declared Python version constraints.

Its pinned NetworkX version also differs from the version currently used by Aegis.

Two possible integration approaches exist:

1. Run YAWNING-TITAN in a separate environment using a supported Python version and compatible dependencies.
2. Port YAWNING-TITAN to newer Python and dependency versions.

The first approach should be investigated before considering a port.

An isolated legacy environment would prevent changes to Aegis's current dependencies during feasibility testing.

However, successful installation in a separate environment would not automatically establish compatibility with Aegis's eventual training and evaluation infrastructure.

Porting an archived simulator introduces additional implementation, regression-testing and maintenance responsibilities.

The compatibility problem may eliminate YAWNING-TITAN's estimated engineering advantage over Custom.

The revised engineering estimate includes a provisional compatibility allowance rather than assuming a complete port.

The additional 12–18 hour allowance is a placeholder equal to the previous estimated effort gap between YAWNING-TITAN and Custom, not an independent estimate of compatibility work.

Gate A failed before a task-based estimate could be established. The placeholder remains historical and is not used to justify further YAWNING-TITAN work.

Gate A installation testing failed; runtime compatibility was not tested. See §13.

#### Implications for research comparability

**Fact:**

The original YAWNING-TITAN paper primarily investigates causal Bayesian optimization for defensive interventions.

Its experiments use identical ten-node environments with a single topology.

The PPO comparison is inconclusive.

**Interpretation:**

The paper establishes a published defensive simulation precedent.

It does not establish a validated reinforcement learning benchmark for generalization across unseen network structures.

YAWNING-TITAN should therefore receive a Moderate R1 rating rather than Strong.

Aegis would still need to establish suitable baseline policies, evaluation protocols and structural generalization experiments.

### 8.2 Vyas et al. survey

| Field | Notes | Section + quote |
|---|---|---|
| Title | Automated Cyber Defence: A Review | Title page |
| Authors | Sanyam Vyas, John Hannay, Andrew Bolton, Pete Burnap | Title page |
| Year | 2023 | arXiv:2303.04926 |
| Link | https://arxiv.org/abs/2303.04926 | |
| Research question | Define automated cyber defence; identify suitable algorithms; identify suitable development environments. | §3.1: "What is Automated Cyber Defence?" |
| Methodology | Literature search, backward snowballing, publication screening and requirements-based assessment. | §3.1–3.3 |
| Experimental environment | Not applicable; literature review. | |
| Baseline models | Not applicable. | |
| Evaluation metrics | Qualitative comparison rather than a controlled experiment. | §6 |
| Results | Identifies limited availability of realistic open-source training environments and limitations in multi-agent defensive learning. | §6.3: "lack of open-source emulated/real-world ACO Gyms" |
| Limitations | Capabilities reflect publication-time implementations. Simulated environments may not adequately reproduce operational network behaviour. | §6.2.1; §6.3 |
| Relevance to Aegis | Assess simulator fidelity alongside scalability and engineering effort. Avoid equating simulated performance with operational effectiveness. | Interpretation |

**Full text:** https://arxiv.org/html/2303.04926

#### Research questions

Vyas et al. organizes the review around three research questions:

- RQ1: What constitutes automated cyber defence?
- RQ2: Which algorithms are suitable for automated cyber defence?
- RQ3: Which environments are suitable for developing automated cyber-defence algorithms?

Source: §3.1.

#### Simulation realism

**Fact:**

The authors identify limitations in the availability of realistic, open-source autonomous cyber operations training environments.

Simulated environments provide opportunities for scalable and controlled experimentation, but their abstractions may omit behaviour present in emulated or operational networks.

Sources: §6.2.1 and §6.3.

**Interpretation:**

Aegis must distinguish between experimental control and operational realism.

A custom simulator may provide precise control over topology, attacker behaviour and defensive observations. However, these advantages do not establish that its security model accurately represents real networks.

This consideration directly informs R3.

Experimental conclusions should be limited to the assumptions and scenarios represented by the selected environment.

### 8.3 Palmer et al. survey

| Field | Notes | Section + quote |
|---|---|---|
| Title | Deep Reinforcement Learning for Autonomous Cyber Defence: A Survey | Title page |
| Authors | Gregory Palmer, Chris Parry, Daniel J.B. Harrold, Chris Willis | Title page |
| Year | 2023; v3 September 2024 | arXiv:2310.07745 |
| Link | https://arxiv.org/abs/2310.07745 | |
| Research question | Identify DRL challenges in autonomous cyber defence and methods addressing them. | §1; §8 |
| Methodology | Review environments, observation and action representations, and adversarial learning methods. | §4–7 |
| Experimental environment | Not applicable; survey. | |
| Baseline models | Not applicable. | |
| Evaluation metrics | Qualitative environment comparison. | §4.2; Table 2 |
| Results | Low-fidelity environments enable rapid experimentation, while higher-fidelity environments improve evaluation relevance. NASimEmu alone has native graph observations in Table 2. Structural overfitting threatens generalization. | §4.2; §5.2 |
| Limitations | Graph policies may memorize training structures. Graph compression may discard information. | §5.2: "overfit on the graph structure(s) seen during training"; §8.1 |
| Relevance to Aegis | Evaluate structurally distinct topologies and investigate prior work before claiming novelty. | §5.2; interpretation |

**Full text:** https://arxiv.org/html/2310.07745v3

#### Graph-based observations

**Fact:**

Palmer et al., Table 2, identifies NASimEmu as the only reviewed environment with native graph-based observations.

The table distinguishes between supported capabilities, unsupported capabilities and capabilities that could potentially be introduced through modest development effort.

For graph-based observations, the relevant ratings are:

| Environment | Palmer Table 2 rating |
|---|---|
| NASimEmu | ✓ |
| CAGE 4 | ✗ |
| YAWNING-TITAN | ↗ |
| PrimAITE | ↗ |

Source: §4.2.10; Table 2.

**Interpretation:**

An environment does not need native graph observations to satisfy Aegis's M4 criterion.

If authorized node attributes and connectivity can be extracted through a bounded extension, the environment remains a candidate.

The unsupported rating for CAGE 4 is evidence that native graph observations are absent according to the survey.

It does not establish that extracting graph information requires rewriting the simulation core.

The extension ratings for YAWNING-TITAN and PrimAITE provide supporting evidence for investigating graph adapters.

They do not automatically establish that either implementation satisfies M4.

The existence of native graph observations also does not establish that an environment supports trainable defensive agents or variable-size defensive policies.

#### Structural generalization

**Fact:**

Palmer et al. identifies structural overfitting as a risk when combining GNNs with deep reinforcement learning.

A policy can become specialized to the graph structures encountered during training.

Source: §5.2.

**Interpretation:**

This directly motivates Aegis's proposed evaluation of defensive policies on previously unseen network structures.

However, the survey establishes research motivation rather than novelty.

The original studies and more recent literature must be reviewed under OQ-002.

### 8.4 PrimAITE

| Field | Notes | Source |
|---|---|---|
| Link | https://github.com/Autonomous-Resilient-Cyber-Defence/PrimAITE | Official repository |
| Purpose | Train and evaluate autonomous cyber-defence agents. | README |
| Learning agent role | Trainable agents through Gymnasium and configurable interfaces. | environment.py: PrimaiteGymEnv |
| Observation model | Configurable node, link, service, application, filesystem and interface observations; scan-dependent visibility. | observation_manager.py; node_observations.py |
| Topology definition | Configuration-based hosts, routers, firewalls, interfaces and links. | README; node_observations.py; link_observation.py |
| Interface | Gymnasium Env; reset(seed=None, options=None), step(), observation_space and action_space. | environment.py |
| License | MIT License. | LICENSE, dev branch |
| Last activity | Latest dev commit: 2025-03-17. Latest release: v4.0.0, 2025-03-18. Not archived; no more recent activity identified by the reviewer. | GitHub API; technical reviewer verification |

#### Implementation sources

- https://github.com/Autonomous-Resilient-Cyber-Defence/PrimAITE/blob/dev/LICENSE
- https://github.com/Autonomous-Resilient-Cyber-Defence/PrimAITE/blob/dev/src/primaite/session/environment.py
- https://github.com/Autonomous-Resilient-Cyber-Defence/PrimAITE/blob/dev/src/primaite/game/agent/observations/observation_manager.py
- https://github.com/Autonomous-Resilient-Cyber-Defence/PrimAITE/blob/dev/src/primaite/game/agent/observations/node_observations.py
- https://github.com/Autonomous-Resilient-Cyber-Defence/PrimAITE/blob/dev/src/primaite/game/agent/observations/link_observation.py

All implementation findings refer to the dev branch.

Repository activity dates were supplied by the technical reviewer following GitHub API inspection.

These dates were not independently reproduced during this source inspection.

#### Maintenance implications

PrimAITE is not archived.

However, the absence of recent development activity introduces uncertainty concerning dependency updates, issue resolution and future maintenance.

This is relevant to R2.

The absence of recent commits does not establish that the software is unusable or abandoned.

#### Python and dependency compatibility

**Fact:**

The technical reviewer inspected PrimAITE's dev branch pyproject.toml and identified the following requirements:

| Dependency | PrimAITE requirement | Current Aegis environment |
|---|---|---|
| Python | >=3.9, <3.13 | 3.12.3; allowed |
| NetworkX | ==3.1 | 3.7; conflict |
| Gymnasium | ==0.28.1 | Not used yet |

Source:

https://github.com/Autonomous-Resilient-Cyber-Defence/PrimAITE/blob/dev/pyproject.toml

PrimAITE's declared Python version range includes Python 3.12, although its package classifiers list versions only through Python 3.11.

**Interpretation:**

PrimAITE is declared compatible with Aegis's Python version, but installation and runtime compatibility remain untested.

The NetworkX version conflict requires an isolated environment to avoid modifying Aegis's existing dependencies.

Compared with YAWNING-TITAN, PrimAITE does not have a declared Python version incompatibility with the current Aegis environment.

This strengthens PrimAITE's position as a fallback candidate if YAWNING-TITAN fails feasibility testing.

Successful installation and execution must still be established through runtime testing.

A Gymnasium interface and declared Python compatibility do not establish that every dependency can be installed successfully under Python 3.12.

### 8.5 NASimEmu

| Field | Notes | Source |
|---|---|---|
| Title | NASimEmu: Network Attack Simulator & Emulator for Training Agents Generalizing to Novel Scenarios | Original paper |
| Authors | Jaromír Janisch, Tomáš Pevný, Viliam Lisý | Original paper |
| Year | 2023 preprint | arXiv:2305.17246 |
| Paper | https://arxiv.org/abs/2305.17246 | |
| Repository | https://github.com/jaromiru/NASimEmu | Official repository |
| Purpose | Train offensive RL agents that generalize to previously unseen network scenarios. | Abstract; README |
| Learning agent role | Offensive penetration-testing agent. | Abstract |
| Graph observations | Native graph-based observations. | Palmer Table 2; §4.2.10 |
| Topology variation | Scenario generation varies network size and configuration. | README |
| Results | Reports generalization to different scenarios and transfer from simulation to emulation. | Abstract |
| Relevance to Aegis | Provides related experimental methodology for structural generalization, but focuses on offensive agents. | Interpretation |

#### Interpretation of Palmer's Table 2

- ✓: Capability supported.
- ✗: Capability unsupported.
- ↗: Capability absent but potentially implementable with modest development effort.

These assessments describe the environments at the time of publication.

They do not automatically determine Aegis's current ratings under M1–M5.

#### M1 assessment

**Fact:**

Palmer et al., Table 2, identifies NASimEmu as lacking a trainable blue agent.

The original paper and repository establish that its intended learning agent performs offensive penetration testing.

**Interpretation:**

Native M1 support is absent.

Whether a defensive extension could satisfy M1 without rewriting the core environment remains unverified.

An unsupported capability should not automatically receive a Fail rating under Aegis's assessment scale unless the required core rewrite has been established.

NASimEmu remains relevant to OQ-002 even if it is subsequently excluded as the primary simulator.

### 8.6 CyberBattleSim: Trainable defender clarification

#### Original implementation

**Fact:**

The original CyberBattleSim implementation provides a stochastic defender that detects and reimages compromised nodes.

The supplied reinforcement learning benchmarks primarily train attacker policies against this defender.

Sources:

- https://github.com/microsoft/CyberBattleSim
- https://github.com/microsoft/CyberBattleSim/blob/main/notebooks/notebook_withdefender.py

A separate 2022 publication describes extending CyberBattleSim with a defender-specific learning interface.

#### Source-code verification

The stock DefenderAgent class provides a step(environment, actions, t) callback executed after attacker actions.

ScanAndReimageCompromisedMachines implements a stochastic scanning and remediation policy through this callback.

The primary Gymnasium action and observation definitions are attacker-oriented.

A defensive extension would require a defender-specific observation interface, action selection mechanism, reward function and appropriate episode handling.

The existing defender callback provides a potential extension point without establishing complete native defender training support.

Sources:

- https://github.com/microsoft/CyberBattleSim/blob/main/cyberbattle/_env/defender.py
- https://github.com/microsoft/CyberBattleSim/blob/main/cyberbattle/_env/cyberbattle_env.py

Verification method: static source inspection, not runtime execution.

#### Resolution of the conflicting literature

**Fact:**

Palmer et al., §4.1.2 and §4.2.5, credits Kunz et al. (2022) with extending CyberBattleSim to support trainable defensive agents.

Table 2 identifies CyberBattleSim as supporting trainable Blue agents.

However, Table 2 does not explicitly state that this rating refers to the extended implementation.

**Interpretation:**

The Trainable Blue rating may incorporate the capabilities introduced by Kunz et al.

This interpretation explains the apparent disagreement between the earlier CybORG comparison and Palmer's later survey, but the attribution is not explicitly established by Table 2 itself.

Original CyberBattleSim does not provide a native defender-training interface in the inspected source.

Published extension work provides evidence that defender training can be introduced without replacing the entire simulation core.

M1 is therefore assessed as Extension, conditional on reproducing or integrating an appropriate defender interface.

The existence of a defender callback does not establish that the resulting defensive observation model satisfies Aegis's partial-observability requirements.

A separate information-leakage audit would be required.

#### External implementation and licensing

The MARLon repository was previously identified as a potential implementation associated with this research.

Its relationship to Kunz et al. has not been independently established and must remain unverified.

The technical reviewer reports that GitHub detects no repository license and that its last push occurred in April 2022.

Public source-code availability does not establish permission to reuse, modify or redistribute the implementation.

Aegis must not assume that MARLon code can be incorporated without establishing appropriate licensing permission.

The engineering estimate assumes independent implementation of the necessary defender interface unless a suitable licensed implementation is identified.

The current estimate remains conditional on the published extension approach being reproducible within the proposed engineering scope.

References:

- Palmer et al., §4.1.2, §4.2.5 and Table 2:
  https://arxiv.org/html/2310.07745v3

- Kunz et al. (2022), A Multiagent CyberBattleSim for RL Cyber Operation Agents:
  https://doi.org/10.1109/CSCI58124.2022.00161

- Potential external implementation, relationship unverified:
  https://github.com/James-LG/MARLon

## 9. Guiding questions

### P2-Q1. How do YAWNING-TITAN's node states and actions compare with ours?

| Requirement | Equivalent | Match | Source |
|---|---|---|---|
| FR-004 | Actual and perceived compromise are separate. | Conceptual | network_interface.py: `make_node_safe()`, `__immediate_attempt_view_update()` |
| FR-027 | Isolation and reconnection are separate from compromise. | Conceptual | blue_action_set.py: `isolate_node()`, `reconnect_node()` |
| FR-013 | Global scanning rather than node-targeted inspection. | Partial | blue_interface.py: `BlueInterface.__init__()` |
| FR-014 | Node-targeted isolation. | Conceptual | blue_action_set.py: `isolate_node()` |
| FR-015 | Restore marks a node safe and resets vulnerability without requiring prior compromise. | Partial | blue_action_set.py: `restore_node()`; network_interface.py: `make_node_safe()` |
| FR-016 | Optional global do_nothing. | Match | blue_action_set.py: `do_nothing()`; blue_interface.py: `BlueInterface.__init__()` |
| FR-030 | Node-targeted reconnection. | Conceptual | blue_action_set.py: `reconnect_node()` |

**Fact:**

Scanning and no-action are global actions.

Recovery, isolation and reconnection target individual nodes.

`restore_node()` calls `make_node_safe()` without first checking whether the target is compromised.

`make_node_safe()` assigns zero to actual and perceived compromise states.

It also checks whether the attacker currently occupies the target and may change the attacker's position.

**Interpretation:**

Global scanning differs from Aegis's proposed node-specific inspection action.

This difference does not disqualify YAWNING-TITAN under M1 because exact action definitions are not mandatory.

However, the difference affects the review of FR-013 and OQ-015.

Healthy-node recovery avoids the particular action-rejection oracle identified in Aegis's requirements.

However, observations, rewards and additional step information still require hidden-state leakage audits.

The absence of an action-rejection oracle does not establish the absence of all hidden-state leakage.

YAWNING-TITAN's probabilistic detection mechanisms also favour an observation model containing noisy security indicators rather than strictly inspection-only information.

This is relevant to OQ-003.

**Sources:**

- https://github.com/dstl/YAWNING-TITAN/blob/main/src/yawning_titan/envs/generic/core/blue_interface.py
- https://github.com/dstl/YAWNING-TITAN/blob/main/src/yawning_titan/envs/generic/core/blue_action_set.py
- https://github.com/dstl/YAWNING-TITAN/blob/main/src/yawning_titan/envs/generic/core/network_interface.py

### P2-Q2. Can it create path and star networks of different sizes?

**Fact:**

The paper describes support for arbitrary network topologies in §4.

The `network_creator.py` module provides network generators and an adjacency matrix conversion function.

`create_star()` accepts:

- first_layer_size
- group_size
- group_connectivity

The total number of nodes is:

N = 1 + first_layer_size * group_size

The generator can produce a central node connected to groups of surrounding nodes rather than a conventional mathematical star.

Setting:

- group_size = 1
- first_layer_size = N - 1

produces a conventional star with one central node and N - 1 leaves.

`get_network_from_matrix_and_positions()` accepts an adjacency matrix and node positions.

A path graph can be represented by supplying an adjacency matrix in which consecutive nodes are connected.

**Interpretation:**

YAWNING-TITAN supports configurable network structures and sizes through its graph construction interface.

Its star generator should not be treated as equivalent to FR-060 without examining the generator's parameters.

A scenario generator could construct the desired topology families without rewriting the simulator's core.

Runtime compatibility with all environment configurations remains untested.

#### Attacker entry-node selection

**Fact:**

The technical reviewer identified optional random entry-node selection and the `choose_new_entry_nodes` reset setting.

The implementation uses Python's global random generator and NumPy's random choice mechanisms.

**Interpretation:**

These mechanisms provide a potential implementation path for FR-046.

External seeding must control both Python's global random generator and NumPy's random generator.

The entry-node selection distribution, reset behaviour and interaction with scenario construction must be validated before adopting the existing mechanisms.

The presence of configurable entry nodes does not establish complete experimental reproducibility.

**Sources:**

- Andrew et al. (2022), §4.
- https://github.com/dstl/YAWNING-TITAN/blob/main/src/yawning_titan/networks/network_creator.py
- https://github.com/dstl/YAWNING-TITAN/blob/main/src/yawning_titan/envs/generic/core/network_interface.py
- `create_star()`.
- `get_network_from_matrix_and_positions()`.
- Technical reviewer verification of entry-node selection and reset configuration.

### P2-Q3. What does its agent receive, and how do observation and action spaces change with network size?

#### Observation representation

**Fact:**

GenericNetworkEnv exposes a one-dimensional Gym Box observation space containing configurable network and node attributes.

These may include:

- Flattened adjacency information.
- Isolation status.
- Perceived compromise status.
- Vulnerability scores.
- Other configured environmental information.

#### Observation dimensions

Let:

- N = total node capacity, including reserved deceptive nodes where applicable.
- k = number of enabled per-node feature vectors.
- c = number of enabled scalar features.
- I = 1 if adjacency information is enabled, otherwise 0.

The observation length is:

D_obs = I * N^2 + k * N + c

The flattened adjacency matrix contributes N^2 elements.

Each enabled per-node feature vector contributes N elements.

Observation dimensionality therefore grows quadratically with network size when adjacency information is enabled.

Without adjacency information, the enabled per-node features produce at most linear growth.

**Sources:**

- network_interface.py: `get_observation_size_base()`.
- network_interface.py: `get_current_observation()`.
- generic_env.py: `GenericNetworkEnv.__init__()`.

#### Adjacency redundancy

**Interpretation:**

For a simple undirected graph without self-loops, the adjacency matrix is symmetric and its diagonal contains zeros.

Only N(N - 1)/2 distinct off-diagonal entries are needed to represent all possible undirected connections.

The remaining entries are redundant or fixed.

For a path graph, the actual number of edges is:

E = N - 1

An edge-list representation can therefore encode a sparse path using storage proportional to N rather than N^2.

This helps explain why message-passing GNN implementations commonly use edge lists instead of dense adjacency matrices.

For example, with 100 nodes:

- Dense adjacency matrix: 10,000 entries.
- Distinct possible undirected connections: 4,950.
- Actual edges in a path: 99.

An undirected message-passing implementation may represent each edge in both directions, producing 198 directed edge entries for the path.

The advantage depends on graph sparsity. Dense graphs may still require quadratic edge storage.

#### Action representation

**Fact:**

GenericNetworkEnv exposes a Gym Discrete action space.

BlueInterface separates defensive operations into:

- Standard node-targeted actions.
- Global actions.
- Edge-targeted deceptive actions.

#### Action dimensions

Let:

- N = total node capacity.
- S = number of enabled standard action types.
- G = number of enabled global actions.
- E = number of edges in the base graph.
- I_d = 1 if deceptive actions are enabled, otherwise 0.

The number of discrete defensive actions is:

D_action = S * N + G + I_d * E

For example, if three node-targeted actions and two global actions are enabled, with deceptive actions disabled:

D_action = 3N + 2

A network with 10 nodes has 32 actions.

A network with 20 nodes has 62 actions.

These are illustrative configurations rather than default simulator action counts.

**Sources:**

- blue_interface.py: `BlueInterface.__init__()`.
- blue_interface.py: `get_number_of_actions()`.
- generic_env.py: `GenericNetworkEnv.__init__()`.

#### Effect of changing network size

**Fact:**

FeatherGraphEmbedObservation replaces the flattened adjacency matrix with a whole-graph Feather-G embedding when adjacency information is enabled.

However, the implementation concatenates the remaining observation attributes without padding them to `max_num_nodes`.

The constructor accepts `max_num_nodes` but does not use it to pad per-node features.

The wrapper does not modify the underlying action space.

Consequently, the inspected wrapper does not establish complete variable-size observation and action compatibility.

**Sources:**

- graph_embedding_observations.py: `FeatherGraphEmbedObservation.__init__()`.
- graph_embedding_observations.py: `observation()`.
- graph_embedding_observations.py: `make_embedding()`.

#### Adjacency cache comparison defect

**Fact:**

The inspected implementation uses an ndarray.all() comparison to determine whether adjacency information has changed.

The `.all()` method returns a single Boolean indicating whether every element of the array evaluates to True.

It does not compare individual adjacency entries.

Consider two adjacency matrices:

```python
A = [
    [0, 1, 0],
    [1, 0, 1],
    [0, 1, 0]
]

B = [
    [0, 1, 1],
    [1, 0, 1],
    [1, 1, 0]
]
```

Matrix A represents a path.

Matrix B represents a triangle.

Both matrices contain zeros.

If represented as NumPy arrays:

A.all() = False

B.all() = False

Comparing the aggregate Boolean values produces:

A.all() != B.all() = False

The comparison does not detect the topology change.

An elementwise equality check such as `np.array_equal(A, B)` would distinguish these matrices.

**Interpretation (static inspection, not run):**

For every nonempty adjacency matrix representing a graph without self-loops, the diagonal contains zeros.

Consequently, `.all()` always returns False for such matrices.

The inspected cache comparison therefore cannot detect any adjacency change between two graphs without self-loops.

After the initial embedding has been computed, subsequent topology changes between these graphs would not trigger embedding recalculation through this comparison.

This could cause the observation wrapper to return an embedding corresponding to an earlier topology.

The issue is more extensive than a failure to detect occasional topology changes.

This conclusion follows from static inspection of the comparison logic. It has not been confirmed through runtime execution.

**R2 implications:**

YAWNING-TITAN is archived.

An upstream fix should not be assumed.

If Aegis adopted this wrapper, the project would need to account for:

- Correcting the adjacency comparison.
- Adding regression tests for topology changes.
- Validating embedding recalculation.
- Checking behaviour when graph dimensions change.
- Maintaining the correction in a local fork.

However, a message-passing GNN requires node features and graph connectivity rather than this optional whole-graph embedding.

Following the counterargument analysis in §9.7, the Feather-G wrapper is excluded from the proposed integration path.

Aegis would implement its own graph observation adapter.

The wrapper's repair is therefore excluded from the engineering effort estimate.

The defect remains documented as an implementation finding rather than a reason to reject YAWNING-TITAN.

**Source:**

- https://github.com/dstl/YAWNING-TITAN/blob/main/src/yawning_titan/envs/generic/wrappers/graph_embedding_observations.py

#### Implications for variable-size graph policies

**Interpretation:**

A GNN can accept variable-size graphs, but a fixed-size action prediction layer can reintroduce a dependency on the training graph size.

For example, a policy trained with a fixed output layer of 32 actions cannot directly produce the 62 actions required by the illustrative larger network.

A suitable policy architecture should support node-wise action predictions and global actions without requiring the number of learned output parameters to depend on the number of nodes.

The observation encoder, action representation and action prediction architecture must all support the intended network-size variation.

A whole-graph embedding is also different from exposing individual node features and graph connectivity for message passing.

Architectural support for variable-size graphs does not establish empirical generalization.

These considerations apply equally to existing simulators and the proposed custom simulator.

#### Additional finding: Reproducibility and reset semantics

**Fact:**

GenericNetworkEnv obtains its random seed from the network interface, which obtains it from the game configuration.

Inside `reset()`, the environment calls:

`set_random_seed(self.random_seed, True)`

whenever the configured seed is not None.

This occurs on every reset.

The older Gym reset signature does not accept a seed argument.

**Interpretation:**

Repeated reseeding with the same seed may reproduce the same sequences of random events across episodes.

Although this can improve repeatability, it may reduce environmental diversity during training.

An agent exposed repeatedly to similar attack sequences may learn policies specialized to those sequences rather than policies that generalize.

The exact degree of repetition depends on the random generators used by the environment, scenario construction and attacker behaviour.

Full reproducibility across all components remains unverified.

Leaving the internal seed unset and controlling the relevant random generators externally is a plausible alternative to modifying the simulator's reset implementation.

This approach should be investigated before introducing changes to the simulation core.

External seeding must include both Python's global random generator and NumPy's random generator because the inspected entry-node selection mechanisms use both.

#### OQ-016: Training and evaluation seeding

Training and evaluation require different seeding protocols.

| Phase | Proposed seeding protocol | Purpose |
|---|---|---|
| Training | Seed once at the beginning of an experimental run, then allow the random generator's state to advance between episodes. | Reproduce experimental runs while preserving episode diversity. |
| Evaluation | Use a fixed list of held-out seeds, reused for every evaluated policy. | Improve consistency and comparability across policy evaluations. |

For training, this follows the intended Gymnasium convention:

- First reset: `env.reset(seed=training_seed)`.
- Subsequent resets: `env.reset()`.

This describes the intended Aegis interface rather than the current YAWNING-TITAN reset signature.

For evaluation, each policy should be evaluated against the same predefined list of held-out seeds.

Training and evaluation seeds should be disjoint according to the experimental protocol.

**Important limitation:**

The same seed does not guarantee identical attack trajectories across different policies.

Different defensive actions can change the environment state, influence attacker decisions and alter the order or number of random draws.

Two policies initialized with the same seed may therefore experience different subsequent attack trajectories.

This distinction must be considered when interpreting paired policy comparisons.

Investigate random-stream separation and paired evaluation methodology during Phase 3.

These notes inform OQ-016 but do not resolve it.

**Sources:**

- https://github.com/dstl/YAWNING-TITAN/blob/main/src/yawning_titan/envs/generic/generic_env.py
- generic_env.py: `GenericNetworkEnv.__init__()`, `reset()`.
- network_interface.py: `NetworkInterface.__init__()`.
- https://gymnasium.farama.org/api/env/

### P2-Q4. Does PrimAITE meet the must-haves?

#### M1: Trainable defensive agent

**Fact:**

PrimaiteGymEnv inherits from `gymnasium.Env`.

It obtains the learning agent through a ProxyAgent and exposes the standard reinforcement learning environment interface.

The environment accepts policy-selected actions and returns observations, rewards, termination and truncation information.

The Gymnasium wrapper supports one learning agent.

**Sources:**

- session/environment.py: `PrimaiteGymEnv.__init__()`.
- session/environment.py: `step()`.
- session/environment.py: `agent`.

**Interpretation:**

The implementation provides direct evidence of trainable agent support within the cyber-defence environment.

#### M2: Configurable partial observability

**Fact:**

ObservationManager constructs observations by selecting configured components from simulator state.

NestedObservation allows multiple observation components to be combined into a Gymnasium dictionary space.

NodesObservation.ConfigSchema includes:

- file_system_requires_scan
- services_requires_scan
- applications_requires_scan

These configuration options control whether certain security attributes require scanning before their observed state is updated or whether their true state is directly exposed.

`PrimaiteGymEnv._get_obs()` returns the observation manager's current observation rather than the complete simulator state.

However, `PrimaiteGymEnv.step()` includes information about the latest actions of game agents in its info return value.

**Sources:**

- observation_manager.py: `ObservationManager.update()`.
- observation_manager.py: `NestedObservation.observe()`.
- node_observations.py: `NodesObservation.ConfigSchema`.
- session/environment.py: `_get_obs()`, `step()`.

**Interpretation:**

PrimAITE provides configurable partial-observability mechanisms.

However, these mechanisms do not automatically guarantee that every configuration preserves hidden-state boundaries.

The step information could expose opponent actions that would otherwise remain hidden from the defender.

Aegis would need to audit the observation configuration and restrict policy access to unauthorized information.

This may be achievable through configuration and a wrapper rather than core simulator modifications.

#### M3: Configurable network structures and sizes

**Fact:**

PrimAITE constructs its game from a configuration supplied by an episode scheduler.

During reset, the environment reconstructs the game using the configuration associated with the current episode.

**Sources:**

- session/environment.py: `PrimaiteGymEnv.__init__()`.
- session/environment.py: `reset()`.

**Interpretation:**

The architecture provides a mechanism through which different scenario configurations can be supplied across episodes.

A scenario generator could potentially produce different network structures and sizes.

However, compatibility between changing network dimensions and the same trained policy must be evaluated separately.

The supported range of topology variation and the work required for automated generation remain unverified.

#### M4: Accessible graph-structured information

**Fact:**

PrimAITE implements configurable node and link observations.

NodesObservation provides information associated with:

- Hosts.
- Routers.
- Firewalls.

LinkObservation provides information about configured network links, including categorized link utilization.

LinksObservation constructs a collection of observations for configured link references.

The environment supports dictionary or flattened observations depending on agent configuration.

**Sources:**

- node_observations.py: `NodesObservation.observe()`.
- node_observations.py: `space`, `from_config()`.
- link_observation.py: `LinkObservation.observe()`.
- link_observation.py: `LinksObservation.from_config()`.
- session/environment.py: `observation_space`, `_get_obs()`.

**Interpretation:**

The existence of node and link observation components provides evidence that graph-structured observations could potentially be constructed without replacing the simulation core.

A graph adapter would need to:

1. Map configured node references to graph node indices.
2. Construct connectivity from authorized topology information and configured link references.
3. Encode observable node and link attributes.
4. Preserve partial observability.
5. Support varying graph sizes.
6. Provide a policy-compatible graph observation interface.

Existing dictionary observations are not automatically equivalent to a complete graph observation interface.

The adapter appears architecturally plausible, but its implementation effort and runtime compatibility remain unverified.

#### M5: Seeded experimental reproducibility

**Fact:**

PrimaiteGymEnv initializes its random seed using the configured game settings before constructing the game.

The `set_random_seed()` function seeds:

- Python's random generator.
- NumPy's global random generator.
- PyTorch's random generator when available.

The function also configures deterministic cuDNN behaviour.

When `reset()` receives an explicit seed, it calls `set_random_seed()` using that seed.

When `reset()` receives seed=None, it does not explicitly reseed the global random generators.

The reset method reconstructs the game using the configuration supplied by the episode scheduler.

**Sources:**

- session/environment.py: `set_random_seed()`.
- session/environment.py: `PrimaiteGymEnv.__init__()`.
- session/environment.py: `PrimaiteGymEnv.reset()`.

**Interpretation:**

PrimAITE's explicit reset seed handling differs from YAWNING-TITAN's automatic reseeding on every reset.

This provides a useful starting point for reproducible training without automatically restarting the same random sequence on every episode.

However, full reproducibility has not been established through execution.

Additional limitations include:

- The implementation uses global random generators.
- The inspected reset does not call `super().reset(seed=seed)`.
- Independent random generators elsewhere may require separate control.
- Simulator reconstruction may introduce additional randomness.
- Optional PyTorch handling accesses sys.modules using the key "torch", which could raise KeyError when PyTorch is absent or has not been loaded.

These findings establish an explicit seeding mechanism rather than proof of complete deterministic execution.

The training and evaluation seeding protocol described under P2-Q3 should also be considered if PrimAITE is selected.

#### Preliminary conclusion

PrimAITE remains a candidate for Aegis.

The inspected implementation provides evidence for:

- Trainable agents.
- Configurable observations.
- Scenario reconstruction.
- Node and link information.
- Explicit seeding.

The main unresolved questions concern:

- Graph observation adapter implementation effort.
- Variable-size action compatibility.
- Hidden-state information leakage.
- Automated topology generation.
- Complete reproducibility.
- Dependency and maintenance costs.
- Installation and runtime compatibility.

Repository activity was subsequently checked by the technical reviewer and is documented in §8.4.

PrimAITE's declared Python requirements allow Aegis's Python version, although installation and runtime compatibility remain untested.

Its pinned NetworkX version conflicts with Aegis's current dependency version, requiring an isolated environment.

This makes PrimAITE a reasonable fallback candidate without establishing that it will pass feasibility testing.

#### Implementation sources

All implementation sources below refer to the dev branch.

- https://github.com/Autonomous-Resilient-Cyber-Defence/PrimAITE/blob/dev/LICENSE
- https://github.com/Autonomous-Resilient-Cyber-Defence/PrimAITE/blob/dev/pyproject.toml
- https://github.com/Autonomous-Resilient-Cyber-Defence/PrimAITE/blob/dev/src/primaite/session/environment.py
- https://github.com/Autonomous-Resilient-Cyber-Defence/PrimAITE/blob/dev/src/primaite/game/agent/observations/observation_manager.py
- https://github.com/Autonomous-Resilient-Cyber-Defence/PrimAITE/blob/dev/src/primaite/game/agent/observations/node_observations.py
- https://github.com/Autonomous-Resilient-Cyber-Defence/PrimAITE/blob/dev/src/primaite/game/agent/observations/link_observation.py

### P2-Q5. What does Palmer §5.2 say GNNs offer, and who already uses them?

**Fact:**

Palmer et al. identifies four desirable properties of GNNs when combined with deep reinforcement learning:

1. Support for dynamic graphs.
2. Scalability.
3. Generalization.
4. Applicability to multi-agent systems.

Cyber-defence agents may encounter changing network structures and varying numbers of hosts.

The authors identify structural overfitting as a risk and recommend exposing learning agents to different graph structures during training.

At the time of the survey, the authors identified a lack of evaluations of end-to-end DRL-GNN approaches on autonomous cyber-defence environments.

Source: Palmer et al., §5.2.

#### Related research for OQ-002

| Work | Contribution | Relevance to Aegis |
|---|---|---|
| Nyberg et al. (2022) | Investigates RL defensive agents operating on Meta Attack Language attack graphs. Proposes GNN-based neighborhood aggregation to address scalability limitations. | Closest identified defensive prior work. Verify implementation and evaluation in the original paper. |
| Munikoti et al. (2022) | Reviews combinations of GNNs and DRL and identifies structural generalization challenges. | Theoretical motivation for training and evaluating on different graph structures. |
| Ruan et al. (2023) | Reviews deep-learning approaches to cybersecurity; smart-grid scope identified from the referenced paper's title. | Background literature, not a direct defender policy implementation. |
| Mitra et al. (2024) | Surveys graph machine learning approaches for cybersecurity. | Background literature concerning graph representations and cybersecurity applications. |
| Biswas et al. (2023) | Presents GNN-based intrusion detection using Lyapunov optimization. | Related sensing methodology, not an autonomous RL defensive policy. |
| Janisch et al. (2023) | Demonstrates offensive RL generalization to unseen network scenarios through NASimEmu. | Relevant experimental methodology, but does not establish defensive policy generalization. |

#### Priority reference: Nyberg et al. (2022)

Nyberg, J., Johnson, P., and Méhes, A. (2022).

Cyber Threat Response Using Reinforcement Learning in Graph-Based Attack Simulations.

NOMS 2022 IEEE/IFIP Network Operations and Management Symposium.

DOI: https://doi.org/10.1109/NOMS54207.2022.9789835

**DOI verification status:** Unverified. The publisher page did not return accessible content during technical review.

Palmer describes GNN-based neighborhood aggregation as Nyberg et al.'s proposed approach to improving scalability.

Whether Nyberg et al. implemented and evaluated that architecture must be established by reading the original paper during OQ-002.

A proposed technique must not be reported as an experimentally validated contribution without supporting evidence.

Nyberg et al. should receive priority during the OQ-002 literature review because it directly concerns graph-based defensive decision-making.

#### Structural overfitting

**Fact:**

Palmer identifies the risk that graph-based learning agents become specialized to the structures encountered during training.

The survey recommends exposure to different graph structures as a way to address this problem.

Source: §5.2.

**Interpretation:**

A GNN's ability to process variable-size graphs does not guarantee that its learned policy generalizes to unseen graphs.

A policy may learn structural patterns specific to the training environments.

For example, a policy trained exclusively on star networks may learn that protecting a central node is generally effective.

That behaviour may be less useful on path networks, where no single node has the same connectivity pattern as the center of a large star.

This example is illustrative rather than an experimentally established result.

Aegis should evaluate whether policies learn transferable defensive behaviour rather than memorizing topology-specific patterns.

Evaluation should include structurally different topologies rather than relying exclusively on new random seeds applied to the same topology.

#### Additional finding from §8.1

**Fact:**

Palmer proposes a modular sensing architecture in which individual monitoring components process network-device data.

Their outputs are mapped into a graph representation for subsequent decision-making.

The authors warn that message aggregation and pooling can discard important information when compressing large graph representations.

They identify further investigation of state abstraction and variational graph autoencoders as possible research directions.

Source: §8.1.

**Interpretation:**

Graph representation introduces additional design choices concerning which node attributes, connectivity information and security observations are preserved.

Compressing an entire network into a single graph embedding may remove information required to select a particular defensive action.

A node-level representation may be more suitable for node-targeted defensive decisions, but this remains an architectural hypothesis requiring evaluation.

#### Implications for Aegis's research question

The relevant research question is whether defensive policies using graph-structured information achieve better generalization to previously unseen network structures and incident scenarios than suitable baseline policies.

Aegis must distinguish between:

- Architectural support for variable-size graphs.
- Compatibility of the action interface with variable network sizes.
- Empirically demonstrated generalization across graph structures.

Graph inputs can remove the fixed input-size constraint, but fixed-size action prediction layers can reintroduce a network-size limitation.

Architectural compatibility does not establish empirical generalization.

Aegis should not claim novelty solely from combining graph neural networks and reinforcement learning for autonomous cyber defence.

The identified studies and more recent primary literature must be reviewed under OQ-002 before establishing a specific research contribution.

**Sources:**

- Palmer et al., §5.2 and §8.1:
  https://arxiv.org/html/2310.07745v3

- Nyberg et al. (2022), bibliographic reference pending primary-source verification:
  https://doi.org/10.1109/NOMS54207.2022.9789835

- Janisch et al. (2023):
  https://arxiv.org/abs/2305.17246

### P2-Q6. What is the strongest reason not to build our own simulator?

**Interpretation:**

The strongest argument against custom development is the opportunity cost of implementing and validating an environment when existing simulators already provide relevant defensive mechanisms and configurable network models.

YAWNING-TITAN already implements graph construction, defensive actions, imperfect security observations and configurable seeding.

PrimAITE provides a more detailed network model, configurable observation components and a Gymnasium-compatible interface.

Building equivalent capabilities from scratch would require implementation, testing and validation before the primary research question concerning graph-based defensive policy generalization could be investigated.

Extending an established simulator may also improve comparability with published research and reduce dependence on unvalidated custom simulation assumptions.

However, this argument depends on whether the required observation and action adaptations can be implemented with less effort than a comparable custom environment.

For YAWNING-TITAN, the archived repository introduces additional maintenance considerations.

Its declared Python version constraints and pinned dependencies are incompatible with Aegis's current environment.

The cost of resolving this compatibility problem may eliminate the engineering advantage of reuse.

The optional Feather-G wrapper contains an identified defect, but repairing it is unnecessary if Aegis implements a separate graph observation adapter.

For PrimAITE, the complexity of its network model and the work required for graph observations and variable-size policies must be considered.

PrimAITE's declared Python compatibility makes it a reasonable fallback, although its NetworkX dependency conflict and untested installation remain relevant to R2.

Extension effort, dependency maintenance, fork maintenance and simulation fidelity must be compared against an equivalent custom build.

**Sources:**

- Andrew et al. (2022), §4.
- YAWNING-TITAN implementation findings in P2-Q1–P2-Q3.
- YAWNING-TITAN dependency findings in §8.1.
- PrimAITE implementation findings in P2-Q4.
- PrimAITE dependency findings in §8.4.
- Palmer et al., §4.1.6 and §4.2.

### 9.7 Counterargument analysis: Extending YAWNING-TITAN

**1. Does the adjacency-cache defect justify rejecting YAWNING-TITAN?**

No. The defect exists in the optional Feather-G observation wrapper, which Aegis would not need if it implements a message-passing GNN using node features and edges. The defect should remain documented but should not contribute to the R2 effort estimate unless Aegis actually depends on that wrapper.

**2. What additional work does YAWNING-TITAN require for size-independent actions compared with Custom?**

Both approaches require a size-independent policy interface, so the shared implementation effort should receive the same estimate. YAWNING-TITAN's additional work involves mapping node-wise policy outputs to its existing discrete action indices, handling configured action types and validating the mapping across different network sizes.

**3. What justifies rebuilding capabilities that YAWNING-TITAN already provides?**

The current evidence does not sufficiently justify rebuilding the simulation core, given that YAWNING-TITAN already provides several required defensive mechanisms, configurable networks and attacker behaviour. Leaving its internal seed unset and controlling randomness externally is also a plausible alternative to modifying its reset implementation, although this requires validation. Custom development would only be justified if adapting and validating the existing simulator proves more expensive or prevents the required experimental controls.

#### Effect on the provisional recommendation

The counterargument analysis weakens the original justification for selecting Custom.

YAWNING-TITAN's optional wrapper defect does not represent required repair work.

The size-independent action problem is shared across all candidates, although integration costs differ.

The existing simulation core reduces the amount of new implementation and validation work.

Consequently, extending YAWNING-TITAN initially becomes the leading candidate, subject to the comparison results in §10.

#### Subsequent dependency compatibility finding

The technical reviewer subsequently identified YAWNING-TITAN's incompatibility with the current Aegis Python version and NetworkX dependency.

This finding introduces additional engineering work that was absent from the initial comparison.

The three counterargument responses remain valid.

However, reduced simulation-core development does not necessarily produce lower total engineering effort when legacy environment integration and maintenance are included.

The revised comparison must account for this additional work before selecting a simulator.

The additional compatibility allowance remains provisional; Gate A failed before a task-based estimate could be established.

## 10. Results

### 10.1 Must-have results

Assessments follow the criteria and bounded-extension definition established in §7.

Native indicates existing implementation evidence rather than independently verified runtime behaviour.

Extension indicates a plausible implementation path that preserves the simulation core.

Unverified indicates insufficient evidence and does not constitute failure.

Planned capabilities remain unimplemented.

#### Hybrid definition

Hybrid builds a custom lightweight simulation core while reusing YAWNING-TITAN's graph-generation utilities and adapting its defensive mechanisms to reduce duplicated engineering work without inheriting its complete environment architecture.

#### Comparison matrix

| Option | M1 Trainable defender | M2 Partial observability | M3 Structures and sizes | M4 Graph information | M5 Seeding | Survives? |
|---|---|---|---|---|---|---|
| Custom | Planned: defender interface (FR-013–016) | Planned: restricted observations (FR-038–045) | Planned: topology generators (FR-059–066) | Planned: graph interface (FR-039–041) | Planned: RNG control (FR-010) | Conditional: unimplemented |
| CybORG / CAGE 4 | Native: trainable Blue (Palmer Table 2) | Native: partial observations (Palmer Table 2) | Unverified: structural variation (Part 1) | Unverified: graph extraction (Palmer Table 2) | Unverified: experimental RNG control (Part 1) | Conditional: unresolved |
| CyberBattleSim | Extension: defender interface (§8.6) | Unverified: defensive observation restrictions (§8.6) | Native: configurable networks (CBS README) | Extension: graph adapter (Palmer Table 2) | Unverified: complete RNG control (§8.6) | Conditional: unresolved |
| YAWNING-TITAN | Native: Blue learning (§8.1) | Native: perceived state (§9 P2-Q1) | Native: graph construction (§9 P2-Q2) | Extension: graph adapter (§9 P2-Q3) | Extension: reset and RNG control (§9 P2-Q3) | Conditional: dependency and runtime validation |
| PrimAITE | Native: Gymnasium agent (§9 P2-Q4) | Native: configurable observations (§9 P2-Q4) | Unverified: cross-size scenarios (§9 P2-Q4) | Extension: node/link adapter (§9 P2-Q4) | Extension: RNG integration (§9 P2-Q4) | Conditional: unresolved |
| NASimEmu | Unverified: defensive extension (§8.5) | Unverified: defensive visibility (§8.5) | Native: scenario generation (§8.5) | Native: graph observations (Palmer Table 2) | Unverified: experimental RNG control (§8.5) | Conditional: unresolved |
| Hybrid | Planned: custom defender (FR-013–016) | Planned: observation restrictions (FR-038–045) | Extension: reused generators (§9 P2-Q2) | Planned: graph interface (FR-039–041) | Planned: custom RNG control (FR-010) | Conditional: unimplemented |

The Hybrid contains a custom simulation core.

Planned therefore applies to its unimplemented custom components.

Native M4 support for NASimEmu describes its existing offensive graph observations rather than a verified defensive graph interface.

The suitability of those observations for a defensive extension remains conditional on resolving M1 and M2.

#### Interpretation of CAGE 4

Palmer Table 2 identifies CAGE 4 as supporting trainable defensive agents and partially observable environments.

The same table marks graph-based observations as unsupported.

By contrast, YAWNING-TITAN and PrimAITE are marked as candidates where graph observations could be introduced through modest development effort.

This provides comparative evidence concerning graph adaptation difficulty.

However, Palmer's graph-observation criterion is not identical to Aegis's M4 criterion.

Aegis requires accessible graph information rather than native graph observation objects.

Therefore, the absence of graph observations in CAGE 4 does not establish that graph information cannot be extracted through a bounded extension.

M4 remains Unverified rather than Fail.

#### Interpretation of CyberBattleSim

The original CyberBattleSim and the extended implementation discussed by Palmer must be distinguished.

Published defender-training extensions establish a plausible path toward M1 without replacing the entire underlying simulation.

However, the necessary defensive information restrictions and reproducibility mechanisms require verification.

The availability of an appropriately licensed external defender implementation also remains unverified.

Aegis must not assume that MARLon can be reused.

CyberBattleSim is retained as an unresolved candidate.

#### Interpretation of YAWNING-TITAN

YAWNING-TITAN has directly inspected implementation evidence across the must-have criteria.

Its graph and action interfaces require adaptation, but the inspected implementation does not establish a need to replace the simulation core.

The optional Feather-G wrapper is excluded from the proposed implementation.

Its adjacency-cache defect therefore does not create a required repair task.

However, its Python version constraints and legacy dependencies prevent direct installation into Aegis's current environment.

An isolated compatible environment must be investigated before treating the proposed extension as operationally feasible.

Dependency compatibility is an R2 concern rather than a newly introduced must-have criterion.

#### Interpretation of PrimAITE

PrimAITE provides defensive learning, configurable observations, node and link information, and explicit seed handling.

The primary unresolved issue is whether its configuration and scheduling architecture can support the required topology and network-size variation within reasonable engineering effort.

Its richer simulation model is relevant to R3 but may increase adaptation complexity under R2.

PrimAITE's declared Python requirements allow Python 3.12.3.

However, installation and runtime compatibility remain untested, and its pinned NetworkX version conflicts with Aegis's current dependency version.

An isolated environment is therefore required for feasibility testing.

#### Interpretation of NASimEmu

NASimEmu provides relevant graph-based learning and topology generalization capabilities.

However, its native learning interface targets offensive agents.

The effort required to construct an appropriate defensive environment remains unverified.

It is retained as related literature and an unresolved implementation candidate.

#### Must-have conclusion

No option is assigned Fail solely because a capability is absent or insufficiently investigated.

Custom and Hybrid remain planned implementations.

YAWNING-TITAN has the strongest currently inspected implementation evidence across the must-have criteria.

However, its operational feasibility remains conditional on dependency compatibility and runtime validation.

The remaining candidates contain unresolved must-have criteria that must be distinguished from demonstrated failures.

For the purposes of preliminary ranking, unresolved candidates are retained conditionally.

Their inclusion does not establish that they satisfy every must-have.

### 10.2 Ranking results

#### Engineering scope

All estimates cover the same minimum research environment:

- Defensive learning against a simulated attacker.
- Configurable partial observability.
- Observable graph-structured information.
- Size-independent policy actions.
- Configurable training and evaluation topologies.
- Reproducible seeding and reset behaviour.
- Tests and validation.
- Dependency integration and initial maintenance.

The estimates exclude:

- GNN architecture development shared by all environments.
- Full-scale model training and hyperparameter optimization.
- Literature review beyond OQ-001.
- Publication preparation.
- Operational network deployment.
- Unrelated simulator features.

All hour ranges are preliminary engineering estimates rather than measured implementation times.

For unresolved candidates, estimates are conditional on the feasibility of their missing capabilities.

The estimates assume that existing environments can be integrated without a complete port or replacement of their simulation cores.

#### Engineering effort estimates

| Work item | Custom | YAWNING-TITAN | PrimAITE | Hybrid | CAGE 4 | CyberBattleSim | NASimEmu |
|---|---:|---:|---:|---:|---:|---:|---:|
| Learn the codebase | 0–0 | 6–10 | 10–18 | 4–8 | 10–18 | 8–14 | 6–12 |
| Simulation core (states, attacker, actions, rewards) | 20–36 | 4–8 | 6–12 | 16–28 | 6–14 | 12–24 | 20–40 |
| Partial observability and leakage audit | 8–14 | 6–10 | 8–14 | 8–14 | 8–16 | 10–18 | 10–20 |
| Graph observation adapter | 4–8 | 6–12 | 10–18 | 4–8 | 12–24 | 8–16 | 4–8 |
| Size-independent action interface | 8–12 | 10–16 | 12–20 | 8–12 | 12–24 | 10–18 | 10–20 |
| Topology generation | 6–10 | 3–6 | 8–16 | 3–6 | 10–24 | 4–8 | 3–6 |
| Seeding and reset | 4–8 | 4–8 | 4–8 | 4–8 | 4–10 | 4–10 | 4–10 |
| Tests and validation | 16–28 | 12–22 | 14–26 | 16–28 | 14–28 | 14–28 | 16–32 |
| Dependencies and maintenance | 3–6 | 18–30* | 6–12 | 4–8 | 6–12 | 6–12 | 4–10 |
| **Total range** | **69–122** | **69–122*** | **78–144** | **67–120** | **82–170** | **76–148** | **77–158** |

Unit: engineering hours.

\* YAWNING-TITAN's revised dependency estimate and total include a provisional compatibility allowance that is not an independent engineering estimate.

The total ranges are calculated by summing the individual lower and upper estimates.

These ranges are planning assumptions and must not be interpreted as empirical measurements or statistical confidence intervals.

#### Estimate justification

**Learn the codebase**

Custom has no existing simulation codebase to learn.

Its architecture and implementation design costs are included in the simulation core estimate.

Existing simulators require familiarization with their internal state representations, action interfaces, scenario configurations and dependency structures.

Hybrid requires familiarization with the specific YAWNING-TITAN components being reused.

**Simulation core**

Custom requires implementation of security states, connectivity states, attacker transitions, defensive actions, reward calculation and episode progression.

Hybrid reuses selected mechanisms but still requires implementation and validation of its own simulation core.

YAWNING-TITAN already implements several overlapping capabilities, reducing the required simulation-core development.

PrimAITE and CAGE 4 provide established defensive environments, although adapting their existing mechanics introduces configuration and integration work.

CyberBattleSim requires additional work around its defensive learning extension.

Its estimate assumes independent implementation of the necessary defender interface unless an appropriately licensed implementation becomes available.

The estimate does not assume permission to reuse MARLon.

NASimEmu requires substantial defensive adaptation, assuming its existing simulation architecture can be retained.

**Partial observability and leakage audit**

Every candidate requires validation that unauthorized security information is unavailable through observations, action validity, rewards and additional step information.

Existing partial-observability mechanisms may reduce implementation work but do not eliminate the audit.

PrimAITE's additional step information requires particular attention because it may expose other agents' latest actions.

The lower estimate for YAWNING-TITAN assumes that its existing perceived-state mechanisms can be reused.

If those mechanisms require substantial modification, the estimate must be revised.

**Graph observation adapter**

All candidates require a consistent graph observation contract.

Custom and Hybrid can implement the representation directly.

YAWNING-TITAN requires extraction and conversion of authorized node features and connectivity.

PrimAITE requires mapping configured node and link references into a consistent graph representation.

CAGE 4 receives a wider conditional estimate because the necessary graph extraction work remains unresolved.

NASimEmu already provides graph observations but would require adaptation to a defensive observation model.

**Size-independent action interface**

A shared baseline estimate of 8–12 hours applies to constructing node-wise and global policy actions.

Custom and Hybrid can design their action interfaces around this representation.

Existing environments require additional action-index mapping, configuration handling and compatibility tests.

The extra estimated effort is attributed to integration rather than the general size-independent action problem.

For YAWNING-TITAN, the estimated additional integration work is 2–4 hours.

**Topology generation**

A common experimental topology suite is required for all candidates.

Existing graph construction utilities reduce the amount of new generator implementation.

The higher conditional estimates for PrimAITE and CAGE 4 account for uncertainty concerning scenario generation and configuration constraints.

**Seeding and reset**

Each option requires an experimental seeding protocol and deterministic replay tests.

For YAWNING-TITAN, external seeding with the internal reset seed disabled should be investigated before changing the simulator core.

External RNG control must include Python's global random generator and NumPy's random generator.

For PrimAITE, explicit seed handling is already present, but global RNG usage and optional PyTorch handling require validation.

**Tests and validation**

All options require common behavioural tests, information-leakage tests and reproducibility tests.

Custom and Hybrid additionally require validation of newly implemented simulation-core behaviour.

Existing implementations require integration and regression tests rather than being assumed correct.

The optional YAWNING-TITAN Feather-G wrapper is outside the selected integration path, so its repair is not included.

The absence of discovered defects in Custom does not reduce its validation requirements.

**Dependencies and maintenance**

YAWNING-TITAN's archived status increases the likelihood of independent dependency maintenance and local fork ownership.

Its declared Python version constraints and pinned NetworkX dependency are incompatible with the current Aegis environment.

The original estimate of 6–12 hours did not adequately account for these compatibility constraints.

The provisional revised estimate is 18–30 hours:

- Existing dependency and maintenance preparation: 6–12 hours.
- Additional legacy environment integration and compatibility allowance: 12–18 hours.

**Estimation limitation:**

The additional 12–18 hour compatibility allowance is a placeholder equal to the previous estimated effort gap between YAWNING-TITAN and Custom, not an independent estimate of compatibility work.

The technical review identified that this allowance was anchored on the previous engineering advantage rather than a separate assessment of the compatibility tasks.

The previous effort gap is not evidence of the actual cost of resolving dependency incompatibilities.

This allowance may eliminate YAWNING-TITAN's estimated engineering advantage over Custom.

The placeholder would require a task-based estimate if YAWNING-TITAN remained a candidate. Gate A failed, so replacement is not applicable.

Relevant compatibility tasks include:

- Establishing an isolated environment with a supported Python version.
- Resolving installation and dependency issues.
- Integrating the simulator with the research workflow.
- Validating dependency compatibility.
- Preparing reproducible environment configuration.

These tasks have not yet been individually estimated.

The additional compatibility allowance is distinct from the general simulator behaviour and experimental validation work in the tests and validation row.

This provisional estimate assumes that an isolated legacy environment can be made operational.

It does not include a complete port to Python 3.12 or newer dependency versions.

A full port would require a separate engineering estimate.

PrimAITE is not archived, although its prolonged inactivity creates maintenance uncertainty.

Its declared Python requirements allow Python 3.12.3, but its pinned NetworkX 3.1 dependency conflicts with Aegis's NetworkX 3.7 dependency.

PrimAITE therefore requires an isolated environment for feasibility testing.

Installation and runtime compatibility remain untested.

The existing 6–12 hour PrimAITE dependency estimate is retained provisionally and must be reassessed if PrimAITE becomes the selected feasibility candidate.

Custom and Hybrid still require dependency management and maintenance of newly written code.

The Hybrid estimate assumes that selected mechanisms and graph-generation utilities can be adapted independently without importing the complete legacy dependency stack.

That assumption remains unverified.

These estimates cover initial integration and maintenance preparation, not indefinite future maintenance.

#### Revised effort comparison

The technical review identified a previously omitted compatibility cost for YAWNING-TITAN.

| Estimate | Original | Provisional revised | Difference |
|---|---:|---:|---:|
| Dependencies and maintenance | 6–12 | 18–30 | +12–18 |
| Total YAWNING-TITAN effort | 57–104 | 69–122 | +12–18 |
| Total Custom effort | 69–122 | 69–122 | No change |

The revised YAWNING-TITAN estimate includes a placeholder equal to the previous estimated gap.

The resulting numerical equality between YAWNING-TITAN and Custom is a consequence of that placeholder.

It does not establish that both approaches require identical engineering effort.

The additional compatibility work may eliminate YAWNING-TITAN's previously estimated advantage over Custom.

Gate A was intended to inform an independent task-based estimate, but failed before sufficient evidence was obtained.

If Gate A fails, the project should follow the stopping rule rather than expanding the compatibility allowance to justify an unplanned port.

#### Effort threshold

The target established in §7.3 is 60 engineering hours.

| Option | Estimated hours | Assessment against target |
|---|---:|---|
| Custom | 69–122 | Above target |
| YAWNING-TITAN | 69–122 | Above target; provisional placeholder included |
| PrimAITE | 78–144 | Above target; conditional |
| Hybrid | 67–120 | Above target |
| CAGE 4 | 82–170 | Above target; conditional |
| CyberBattleSim | 76–148 | Above target; conditional |
| NASimEmu | 77–158 | Above target; conditional |

Exceeding the target does not automatically exclude an option.

All seven candidates exceed the target at their currently estimated lower bounds.

The provisional YAWNING-TITAN estimate numerically matches Custom's estimated range because of the compatibility placeholder.

The actual compatibility work may eliminate the previously estimated engineering advantage.

However, the placeholder cannot establish that the advantage has disappeared.

Hybrid has slightly lower estimated endpoints, but its reuse assumptions remain unverified and its range overlaps substantially with both Custom and YAWNING-TITAN.

The current estimates do not provide a sufficient basis for selecting YAWNING-TITAN on engineering effort alone.

A bounded feasibility investigation is required to reduce uncertainty before committing to an implementation.

#### Ranking matrix

| Option | R1 Comparability | R2 Effort and maintenance | R3 External validity |
|---|---|---|---|
| Custom | Weak: no established benchmark; proposed environment (§7) | Moderate: 69–122 hours; complete implementation required (§10.2) | Weak: simulation assumptions require independent validation (§8.2) |
| YAWNING-TITAN | Moderate: published defensive experiments, but limited topology coverage and inconclusive PPO comparison (§8.1) | Moderate: provisional 69–122 hours; compatibility placeholder and archived-project maintenance (§8.1; §10.2) | Moderate: abstract but established defensive simulation (§8.1) |
| PrimAITE | Moderate: established research environment (§8.3) | Moderate: 78–144 hours; declared Python compatibility, dependency conflict and integration uncertainty (§8.4; §10.2) | Strong: detailed network and defensive mechanisms (Palmer Table 2) |
| Hybrid | Moderate: reused mechanisms but new environment (§9.7; §10.1) | Moderate: 67–120 hours; reuse assumptions and custom validation remain unresolved (§10.2) | Weak: modified simulation assumptions require validation (§8.2) |
| CAGE 4 | Strong: established challenge benchmark (§8.3) | Weak: 82–170 hours; unresolved graph and topology integration (§10.2) | Strong: representative defensive actions and operational scenarios (Palmer Table 2) |
| CyberBattleSim | Strong: published benchmarks and defender extensions (§8.6) | Moderate: 76–148 hours; independent defender integration may be required (§10.2) | Moderate: abstract network and security model (Palmer §4.1.2) |
| NASimEmu | Moderate: published structural generalization experiments (§8.5) | Weak: 77–158 hours; defensive integration unresolved (§10.2) | Moderate: simulation and emulation support (§8.5) |

These rankings are comparative judgments supported by the available literature and preliminary engineering estimates.

YAWNING-TITAN's published experiments primarily investigate causal Bayesian optimization on a single ten-node topology.

The inconclusive PPO comparison does not establish a validated reinforcement learning benchmark for structural generalization.

Its R1 rating is therefore Moderate rather than Strong.

Its R2 rating is also reduced from Strong to Moderate because dependency compatibility and archived-project maintenance introduce unresolved engineering costs.

The compatibility placeholder may eliminate its estimated engineering advantage over Custom, but it is not independent evidence that the advantage has disappeared.

Strong R3 ratings indicate comparatively richer simulation models or more representative scenarios rather than independently established operational validity.

Rankings for candidates with Unverified must-have criteria remain provisional.

The complete engineering feasibility of CyberBattleSim, NASimEmu, PrimAITE and CAGE 4 has not been established.

#### Ranking conclusion

The revised comparison does not establish a clear overall winner.

YAWNING-TITAN retains relevant existing defensive mechanisms and stronger inspected implementation evidence across the must-have criteria than several competing candidates.

However, its dependency compatibility constraints may eliminate its estimated engineering advantage over Custom.

Its published research also provides more limited reinforcement learning comparability than initially assessed.

PrimAITE and CAGE 4 offer potentially stronger simulation fidelity but have unresolved integration requirements.

PrimAITE's declared Python compatibility strengthens its position as the fallback candidate, although its dependency conflict and runtime behaviour require validation.

Custom and Hybrid remain credible alternatives, particularly if legacy dependency integration proves difficult.

YAWNING-TITAN should remain the first candidate investigated because a short installation and compatibility test can resolve a major source of uncertainty at relatively low cost.

If YAWNING-TITAN passes both feasibility gates and its independently revised engineering effort range still overlaps Custom's range, YAWNING-TITAN is preferred over Custom based on its stronger R1 and R3 ratings, provided all must-haves are satisfied and maintenance risks remain acceptable.

This is a recommendation about the order of feasibility investigation rather than a final simulator selection.

## 11. Recommendation

**Recommendation:**

Investigate YAWNING-TITAN first. Its existing defensive mechanisms reduce simulation-core development, but legacy dependency work may eliminate its engineering advantage over Custom. The compatibility allowance was a placeholder; Gate A failed before a task-based estimate could be established. See §13.

**Strongest counterargument:**

YAWNING-TITAN is archived and requires Python below 3.11 alongside older dependencies. Legacy environment integration or porting may outweigh the benefits of reuse. Its published experiments also provide limited RL benchmark comparability.

**Stopping rule:**

| Gate | Limit | Pass condition |
|---|---:|---|
| A. Runs | 3 hours | Installs in an isolated environment outside the Aegis repository and completes one seeded episode. |
| B. Fits | 9 hours | All four feasibility checks pass. |

Gate B checks:

1. Construct networks of different sizes and structures.
2. Expose authorized node features and connectivity.
3. Map node-wise actions to existing defensive operations.
4. Reproduce seeded experiments without forced training-episode repetition.

Gate B begins only after Gate A passes.

If either gate fails, stop investigating YAWNING-TITAN without undertaking an unplanned port.

Allocate at most six additional engineering hours to PrimAITE, testing installation and the same four functional checks. Its declared Python compatibility supports this fallback.

If PrimAITE fails or cannot complete the checks within six hours, select Custom rather than investigating further simulators.

**What would change my mind:**

Prefer YAWNING-TITAN if both gates pass and its revised effort range lies entirely below Custom's range.

If the ranges overlap, prefer YAWNING-TITAN over Custom because its Moderate R1 and R3 ratings exceed Custom's Weak ratings, provided all must-haves are satisfied and maintenance risks remain acceptable.

Reconsider Custom if extension requires a core rewrite or its revised effort range lies entirely above Custom's range.

This was the pre-test recommendation. The final decision is recorded in §16.

## 12. Affected requirements and open questions

| ID | Current requirement or open question | Effect of adopting YAWNING-TITAN (historical assessment) |
|---|---|---|
| OQ-001 | Custom simulator or extend an existing benchmark? | Resolved in this note: Custom selected under §§11 and 14.5; requirements update separately subject to approval. |
| FR-013 | Node-targeted inspection action. | Review whether global scanning satisfies the research objectives or requires a node-targeted extension. |
| FR-046 | Attacker entry-node requirements. | Evaluate optional random entry nodes and the `choose_new_entry_nodes` reset setting. External seeding must control both Python's global random generator and NumPy's random generator because the entry-node selection mechanisms use both. |
| OQ-003 | Determine whether the defender receives inspection-only information, noisy alerts or other indicators. | YAWNING-TITAN's probabilistic detection mechanisms favour a noisy-alert observation model. Adoption would partially answer this design question, subject to experimental requirements and an information-leakage audit. |
| OQ-015 | Determine whether blind recovery dominates inspection. | Evaluate the interaction between global scanning, node-targeted recovery, action costs and perceived compromise information. |
| OQ-016 | Determine reset and seeding conventions. | Investigate external RNG control, repeated internal reseeding, entry-node randomization and compatibility with the intended training and evaluation protocols. |

**Implications following the selection of Custom:**

FR-013 and FR-046 remain unchanged because Aegis will define its own defensive actions and attacker entry-node mechanisms.

OQ-003, OQ-015 and OQ-016 remain open and carry forward into Phase 3 (Architecture). OQ-016 must incorporate the seeding design input established in §16.

### Supporting implementation evidence

- YAWNING-TITAN network_interface.py.
- YAWNING-TITAN blue_interface.py.
- YAWNING-TITAN blue_action_set.py.
- YAWNING-TITAN generic_env.py.
- Technical reviewer verification of entry-node selection and reset configuration.
- Technical reviewer verification of FR-046 and OQ-003 against the requirements specification.

### Decision status

YAWNING-TITAN was not selected. The remaining items are open design questions or existing requirements for Custom; the adoption-specific observations above are retained as historical evidence.

OQ-003 is not formally resolved by identifying the existing simulator's probabilistic detection mechanisms.

The suitability of noisy alerts must still be assessed against the research objectives.

FR-046 requires runtime verification of entry-node selection, reset behaviour and reproducibility.

No functional or non-functional requirements are changed by this decision.

The original requirements specification remains authoritative.

Any resulting requirement changes must be documented and approved separately before modifying docs/requirements.md.

## 13. Feasibility Results

### 13.1 YAWNING-TITAN — Gate A

- Evaluation date: 2026-12-03
- Repository commit: db25f45309dd37f61c157283fa459151a2afa465
- Package version evaluated: 2.0.1
- Python version: 3.10.22
- Installer: uv 0.13.10
- Time limit: 180 minutes
- Elapsed time: 28 minutes
- Dependency changes permitted: 2
- Dependency changes used: 2
- Simulator source modifications: None
- Result: Fail

The installation encountered three successive packaging compatibility
failures associated with Gym 0.21.0.

| Attempt | Failure stage | Outcome |
|---|---|---|
| Original installation | setuptools requirement validation | Failed |
| setuptools==66 | Wheel metadata generation | Failed |
| wheel==0.38.4 | uv dependency resolution | Failed |

The underlying defect was Gym 0.21.0's malformed dependency
requirement, `opencv-python>=3.`.

The two permitted build dependency constraints allowed installation
to progress through earlier failure stages. However, uv rejected
the resulting package metadata during dependency resolution.

An older pip version was identified as a potential workaround but
was not tested because it would exceed the predefined
dependency-change budget.

The original acceptance rule was preserved without modification.

### 13.2 Implications for Engineering Cost

The Gate A result provides empirical evidence supporting the
dependency and maintenance concerns identified in Section 10.2.

The observed failures occurred before YAWNING-TITAN's simulator
code could execute. Consequently, no conclusions can be drawn
about its runtime behavior, functional suitability, or
reinforcement learning performance.

Projects depending on legacy Gym releases may encounter recurring
compatibility costs as packaging and installation tools evolve.

The observed 28 minutes represent the cost of the bounded
installation attempt, not an estimate of the total effort
required to resolve the compatibility issues.

The provisional dependency-cost estimate in Section 10.2 remains
unverified. However, the observed failures support retaining
dependency compatibility as a material engineering risk.

### 13.3 Decision

YAWNING-TITAN failed Gate A under the predefined acceptance
criteria. Gate B will not be conducted.

This result does not establish that YAWNING-TITAN is impossible
to install. It establishes that installation was unsuccessful
under the tested environment and predefined constraints.

At this checkpoint, PrimAITE became the next candidate under the six-hour fallback in §11. That evaluation has since concluded; see §§15–16.

### 13.4 Supporting Evidence

- [Gate A evaluation log](feasibility/gate-a-log.md)

---

## 14. PrimAITE Fallback Acceptance Rule

Status: Approved before execution, as recorded in the Gate P log; evaluation concluded (see §15).

### 14.1 Evaluation Constraints

- Total time limit: 360 minutes (6 hours).
- Maximum dependency or build-tool pin changes: 2.
- Simulator source modifications: Prohibited.
- Environment: Isolated Python 3.11 virtual environment.
- Installation scope: Base PrimAITE package only; exclude the `rl` extra and its Ray, TensorFlow and Stable-Baselines3 dependencies.
- All dependency changes must be documented and applied externally.

The dependency-change budget applies to the entire fallback
evaluation, including installation and functional testing.

### 14.2 Installation Phase

Maximum duration: 120 minutes.

The installation phase passes only if:

1. PrimAITE installs successfully in an isolated environment.
2. At least one seeded episode completes successfully.
3. No simulator source files are modified.
4. No more than two dependency or build-tool pin changes are used.
5. All conditions are satisfied within 120 minutes.

Failure to satisfy these conditions terminates the fallback
evaluation.

### 14.3 Functional Evaluation Phase

Maximum duration: 240 minutes.

The functional evaluation begins only after the installation
phase passes.

| Check | Passes if |
|---|---|
| 1. Structures and sizes | Episodes complete on at least two distinct topologies with different node counts, using generated configurations. |
| 2. Graph information | Every observation field and info key in the tested configurations is listed, and node features and an edge list are constructed using authorized fields only. |
| 3. Action mapping | Each supported node-targeted action maps to the correct valid PrimAITE action index on both network sizes, demonstrated on paper or in a short script. |
| 4. Seeding | Repeated episodes with the same seed, configuration and fixed action sequence produce identical observation, reward and termination traces; a subsequent reset without a seed produces a different trace in a stochastic scenario. |

Check 2 is a preliminary exposure assessment, including the agent-action information identified in §9. It must identify unauthorized fields and how to exclude them from policy inputs. A full leakage audit is deferred to integration.

Each functional check must be supported by documented evidence.

Failure to satisfy any required functional check within the
allocated time terminates the fallback evaluation.

Unused installation time does not extend the functional
evaluation sub-limit.

### 14.4 Python Version Selection

Python 3.11 will be used in an isolated environment.

PrimAITE declares compatibility with Python versions below 3.13,
but its published classifiers extend only through Python 3.11.

Python 3.11 is selected to reduce avoidable compatibility risk
during the initial feasibility evaluation.

The classifiers indicate advertised support but do not
independently establish that every dependency was tested
on Python 3.11.

Compatibility with Aegis's Python 3.12 environment remains
a separate engineering consideration.

### 14.5 Stopping Rule

No acceptance criteria, dependency-change limits, or time limits
will be relaxed after observing evaluation results.

Any additional dependency change beyond the permitted budget
constitutes failure.

If PrimAITE passes both phases, it becomes the provisional selection. Revise its engineering estimates using the observed findings and compare them with Custom under §§7, 10 and 11. Prefer PrimAITE if its revised range lies entirely below Custom’s, or if the ranges overlap and its stronger R1/R3 ratings, satisfied must-haves and acceptable maintenance risks support selection. Reconsider Custom if PrimAITE requires a core rewrite or its revised range lies entirely above Custom’s. A feasibility pass does not itself resolve OQ-001.

If PrimAITE fails either phase, proceed with the custom
simulator approach as specified in Section 11.

### 14.6 Evaluation Status

- Installation phase: Fail; seeded reset failed before the first step.
- Functional evaluation phase: Not conducted.
- Dependency changes used: 2/2.
- Working time used: 114/120 minutes.
- Result: Fail under §14.2.
- OQ-001: Custom selected under §14.5; see §16.

---

## 15. PrimAITE Fallback Result

### 15.1 PrimAITE — Gate P

- Evaluation dates: 2026-12-03 and 2026-12-04
- Release: v4.0.0
- Repository commit: `98617981d7f6ae2c3ffd9a8cc39944e05c9a09ea`
- Python version: 3.11.18
- Environment: isolated uv virtual environment, WSL2 Ubuntu
- Installation scope: base package only, without RL or developer extras
- Installation-phase limit: 120 working minutes
- Recorded working time: 114 minutes (43 + 71)
- Dependency changes permitted and used: 2/2
- Simulator source modifications: none detected
- Result: **Fail (installation phase)**

The base package installed successfully. Post-installation setup initially failed twice:

| Failure | Approved correction | Outcome |
|---|---|---|
| Missing `pkg_resources` | Install `setuptools==75.6.0`, the project's development pin | Import succeeded |
| Missing `click` with Typer 0.29.3 | Pin `typer==0.15.4`; Click 8.1.8 resolved transitively | Setup succeeded |

Setup completed on 2026-12-03 at 20:23:17 EST. The dependency snapshot contained 132 lines. Both permitted corrections were consumed.

The initial start time was reconstructed from filesystem timestamps. A reviewer-approved overnight suspension clarified that the limit counts working time. Documentation time was counted, and a second attempted suspension was cancelled because the runner was edited during it. The log records 114 minutes at the seeded execution attempt; individual task durations are approximate.

### 15.2 Seeded execution and integrity

The runner used the packaged `data_manipulation.yaml` configuration (hash prefix `73c93965`), seed 42 and intended fixed defensive action 0 (`do-nothing`). At 20:36:38 EST on 2026-12-04, `env.reset(seed=42)` raised `KeyError: 'torch'` before the first step. The traceback identifies `set_random_seed()` in `primaite/session/environment.py`, line 58, indexing `sys.modules["torch"]` directly.

This confirms the defect identified during static inspection in P2-Q4. The pre-execution decisions in Gate P log §7.4 prohibited a third dependency change, runtime patching and configuration-only seeding as a substitute for explicit seeded reset. No such workaround was attempted.

Final `git status --porcelain` and `git diff --stat` returned empty output, and HEAD matched the selected commit. The ignored build directory was an installation artifact. The functional evaluation was not conducted.

### 15.3 Interpretation and supporting evidence

The result establishes failure to complete an explicitly seeded episode in the tested base-package environment under §14.2. It does not establish that PrimAITE cannot run with optional RL dependencies, that its simulation or observation model is poor, or that its Python 3.12 compatibility has been experimentally tested. No simulation steps or functional checks were completed. The observed time is the cost of the bounded attempt, not a repair-cost estimate.

- [Gate P evaluation log](feasibility/gate-p-log.md)

## 16. OQ-001 Decision

**Decision:** Select Custom because both reuse candidates failed their predefined feasibility gates.

**Basis:** YAWNING-TITAN failed Gate A (§13), triggering the PrimAITE fallback under §11. PrimAITE failed the installation phase (§15) under §14.2; §14.5 therefore directs selection of Custom. Neither failure reached simulation steps, so neither establishes inferior simulation quality or higher total engineering cost. Custom remains unimplemented, with Planned must-have assessments and provisional rankings. As §7.4 states: “Custom must not receive favourable assessments solely because its implementation defects have not yet been discovered.”

**Mitigations:** Retain Custom's Weak R1 and R3 ratings. For R1, publish reproducible baseline configurations, seeds, evaluation procedures and results. For R3, explicitly document modeled mechanisms, abstractions and omitted real-world behavior, limiting claims accordingly.

**Design inputs:**

- Gate A's Gym packaging failure: maintain a tested dependency lock and clean-environment installation check.
- Gate P's missing runtime dependencies: declare required dependencies explicitly and test base installation independently of optional extras.
- Gate P's seeded-reset failure and YAWNING-TITAN's static reseeding findings (§9): use dedicated RNG objects and test explicit seeded reset and unseeded continuation without optional ML frameworks.

**Hybrid:** Hybrid is not selected: Gate A prevented runtime validation of the YAWNING-TITAN components on which it depended. Its MIT licence permits reuse subject to its terms, but does not resolve compatibility or establish that component reuse is feasible; any later reuse requires separate assessment.

OQ-001 is resolved in this note. Reviewer approved 2026-12-05. The requirements specification records the resolution separately and is otherwise unchanged.

---

## Part 2 completion checklist

### Evaluation criteria

- [x] Must-have criteria established before reading.
- [x] Ranking criteria established before reading.
- [x] Bounded extension definition and effort rules established.
- [x] Effort rule clarification documented.
- [x] Post-reading wording changes acknowledged.
- [x] Explicit bounded-extension failure conditions restored.
- [x] Ranking criterion rationales restored.
- [x] Change log dates corrected.
- [x] Substantive engineering-effort exclusion rule change documented.

### Literature and source evidence

- [x] YAWNING-TITAN literature entry recorded.
- [x] YAWNING-TITAN DCBO quotation capitalization corrected.
- [x] YAWNING-TITAN research question quotation added.
- [x] YAWNING-TITAN convergence quotation added.
- [x] YAWNING-TITAN Python version constraints documented.
- [x] YAWNING-TITAN pinned dependencies documented.
- [x] Current Aegis environment incompatibility documented.
- [x] YAWNING-TITAN research comparability limitations documented.
- [x] Vyas et al. research questions recorded.
- [x] Vyas et al. simulation realism concerns recorded.
- [x] Vyas et al. findings and quotations added.
- [x] Palmer et al. findings and quotations added.
- [x] Palmer §5.2 structural overfitting discussion recorded.
- [x] Palmer §8.1 graph compression limitations recorded.
- [x] Nyberg et al. identified for OQ-002.
- [x] Nyberg DOI verification limitation documented.
- [x] Ruan paper-title attribution corrected.
- [x] NASimEmu entry added.
- [x] NASimEmu preliminary M1 assessment recorded.
- [x] Palmer Table 2 symbols documented.
- [x] CAGE 4 graph-observation rating clarified.
- [x] CyberBattleSim conflicting literature investigated.
- [x] Original and extended CyberBattleSim implementations distinguished.
- [x] CyberBattleSim M1 reassessed.
- [x] CyberBattleSim Table 2 interpretation distinguished from explicit source claims.
- [x] MARLon licensing uncertainty documented.
- [x] MARLon reuse excluded from current implementation assumptions.
- [x] PrimAITE license recorded.
- [x] PrimAITE interface inspected.
- [x] PrimAITE observation components inspected.
- [x] PrimAITE seeding implementation inspected.
- [x] PrimAITE latest repository activity recorded from technical reviewer verification.
- [x] PrimAITE declared Python compatibility documented.
- [x] PrimAITE pinned NetworkX dependency conflict documented.
- [x] PrimAITE installation and runtime compatibility distinguished from declared Python compatibility.
- [ ] MARLon relationship to Kunz et al. independently established, if relevant to future selection.
- [ ] Nyberg primary paper independently verified during OQ-002.

### Technical analysis

- [x] Preliminary answers to all six guiding questions recorded.
- [x] YAWNING-TITAN P2-Q1 reviewed and approved.
- [x] YAWNING-TITAN P2-Q2 reviewed and approved.
- [x] YAWNING-TITAN P2-Q3 reviewed and approved.
- [x] YAWNING-TITAN observation and action dimensions investigated.
- [x] Adjacency matrix redundancy explained.
- [x] Adjacency-cache defect interpretation corrected.
- [x] Adjacency-cache defect implications for R2 recorded.
- [x] Optional wrapper repair excluded from required implementation work.
- [x] YAWNING-TITAN reset and seeding behaviour reviewed.
- [x] External seeding alternative identified.
- [x] Training and evaluation seeding protocols recorded for OQ-016.
- [x] Limitations of identical evaluation seeds documented.
- [x] Optional random entry-node selection documented.
- [x] choose_new_entry_nodes reset setting documented.
- [x] Python and NumPy RNG control requirements documented.
- [x] Facts distinguished from interpretations.
- [x] Technical comprehension questions answered and approved.
- [x] Counterarguments against Custom addressed.
- [x] Shared and simulator-specific engineering work distinguished.
- [x] Legacy dependency compatibility considered in counterargument analysis.
- [x] Probabilistic detection implications for OQ-003 documented.

### Comparison and decision

- [x] Part 1 findings reassessed under the revised assessment scale.
- [x] Hybrid alternative explicitly defined.
- [x] Must-have comparison matrix completed.
- [x] Unverified capabilities distinguished from Fail.
- [x] Comparable engineering effort ranges established.
- [x] YAWNING-TITAN provisional dependency allowance recorded.
- [x] Engineering totals recalculated.
- [x] Compatibility allowance identified as a placeholder rather than an independent estimate.
- [x] Estimation anchoring limitation documented.
- [x] Definitive claims about the loss of YAWNING-TITAN's engineering advantage corrected.
- [x] Effort threshold applied consistently.
- [x] Ranking matrix completed.
- [x] YAWNING-TITAN R1 rating revised from Strong to Moderate.
- [x] YAWNING-TITAN R2 rating revised from Strong to Moderate.
- [x] Custom evaluated as proposed rather than implemented.
- [x] Recommendation revised following counterargument analysis.
- [x] Recommendation reconsidered following dependency compatibility findings.
- [x] Recommendation distinguished from final simulator selection.
- [x] Strongest counterargument identified.
- [x] Measurable conditions that would change the recommendation identified.
- [x] Overlapping-range decision rule documented.
- [x] Gate A stopping rule established before testing.
- [x] Gate B stopping rule established before testing.
- [x] Gate A failure decision documented.
- [x] Six-hour PrimAITE fallback limit established.
- [x] Custom selected as the fallback if PrimAITE fails.
- [x] Affected requirements and open questions identified.
- [x] FR-046 and OQ-003 definitions checked through technical reviewer verification.
- [x] Recommendation approved by technical reviewer, subject to final documentation corrections.
- [x] Final documentation corrections verified on disk.
- [x] Permission granted to commit the OQ-001 note and progress log.
- [x] Session 3 progress entry recorded.
- [x] Session 2 graph input and action-size wording corrected.
- [x] OQ-001 Part 2 committed before feasibility testing.
- [x] Commit pushed to origin main.

### Feasibility investigation

- [x] Gate A assignment authorized.
- [x] Gate A completed within three engineering hours.
- [x] Gate A findings recorded.
- Compatibility placeholder replacement: N/A — Gate A failed before a task-based estimate was possible.
- Gate B execution: N/A — Gate A failed.
- Gate B findings: N/A — Gate A failed.
- Engineering effort estimates: N/A — neither gate reached functional testing; total repair and integration costs remain unverified.
- [x] PrimAITE fallback acceptance rule proposed.
- [x] PrimAITE fallback acceptance rule approved before execution (Gate P log).
- [x] Pre-test fallback-rule push independently verified.
- [x] PrimAITE fallback terminated under its installation-phase stopping rule.
- [x] Gate P result and limitations documented.
- Functional evaluation: N/A — installation phase failed.
- [x] Final simulator selected according to the stopping rule; rankings retained without post-result upgrades.
- [x] OQ-001 decision recorded in §16.
- [x] Final reviewer approval and permission to commit Session 6 changes.
- [ ] Requirements specification updated if necessary and separately approved.

## Current decision status

OQ-001 is resolved in this note: Custom is selected under §§11 and 14.5. Reviewer approved 2026-12-05.

YAWNING-TITAN failed Gate A after 28 of 180 minutes and two permitted dependency changes (§13). PrimAITE failed its installation phase after a recorded 114 of 120 working minutes and two permitted dependency changes (§15). Neither functional evaluation was conducted. Neither result establishes simulation quality or total integration cost.

Custom's must-have assessments remain Planned and its Weak R1 and R3 ratings remain unchanged. The mitigation proposals and design inputs are recorded in §16.

No requirements have been modified. Updating OQ-001 in `docs/requirements.md`, committing this note and beginning Phase 3 require separate approval.
