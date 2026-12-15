# Aegis — Software Requirements Specification

**Version:** 0.2.1  
**Status:** Draft

## 1. Purpose

Develop a reproducible simulation environment for investigating autonomous cyber defense using reinforcement learning and graph neural networks.

The environment shall support evaluating whether defensive policies generalize to network topologies and security scenarios not encountered during training.

### 1.1 Changelog

- v0.1.0: Initial software requirements specification.
- v0.2.0: Revised requirements for testability, separated security and connectivity states, defined provisional observability and incident dynamics, and added topology, episode and generalization requirements.

- v0.2.1: Clarified action validity, reward accounting, incident timing, verification and generalization controls; separated MVP and later scope.

### 1.2 Requirement Labels

- [Modified]: An existing requirement revised from v0.1.0.
- [New]: A requirement introduced after v0.1.0.
- [Provisional]: A requirement subject to literature review or architectural validation.

- [MVP]: Required for initial simulator and baseline.
- [Later]: Deferred to Phase 8.
- [Withdrawn]: Retained for traceability; no implementation required.

## 2. Functional Requirements

### 2.1 Network Modeling

Each node has two independent state dimensions:

**Security state:**

- Healthy: The node is not compromised.
- Compromised: The node has been affected by a simulated security incident.

**Connectivity state:**

- Connected: The node can communicate through its configured connections, subject to the connectivity states of neighboring nodes.
- Isolated: The node cannot communicate with other nodes.

A compromised node may be isolated without becoming healthy.

| ID | Requirement | Verification criterion |
|---|---|---|
| FR-001 [MVP] | The system shall represent a computer network as a graph. | The network contains identifiable nodes and edges. |
| FR-002 [MVP] | Each node shall have a unique identifier. | No two nodes share an identifier. |
| FR-003 [MVP] | Each node shall maintain a security state. | Every initialized node has a security state. |
| FR-004 [Modified] [MVP] | The system shall restrict node security states to healthy and compromised. | Unsupported security states are rejected. |
| FR-005 [Modified] [MVP] | The system shall support connections between existing nodes. | A connection between two valid nodes appears in the network topology. |
| FR-006 [Modified] [MVP] | Internal evaluation components shall retrieve the complete network state. | After a predetermined transition sequence, the returned state equals an independently specified expected state. |
| FR-007 [Modified] [MVP] | The system shall accept network sizes of at least four nodes. | N=4 and N=10 produce the requested node counts; N=3 is rejected. |
| FR-026 [New] [MVP] | Each node shall maintain a connectivity state. | Every initialized node has a connectivity state. |
| FR-027 [New] [MVP] | The system shall restrict connectivity states to connected and isolated. | Unsupported connectivity states are rejected. |
| FR-028 [New] [MVP] | Isolation shall disable communication through every connection incident to the isolated node. | An isolated node has no active communication connections. |
| FR-029 [New] [MVP] | Changes to connectivity state shall preserve security state. | Isolating or reconnecting a compromised node leaves it compromised. |
| FR-073 [New] [MVP] | Node identifiers shall be randomly permuted using a configurable permutation seed, with permutation enabled by default. | Identical permutation seeds reproduce identical labelings, and a predetermined set of different seeds produces at least two distinct labelings. |
| FR-074 [New] [MVP] | Identifier permutation shall preserve graph adjacency, security states, connectivity states and incident entry-node assignments under the corresponding identifier mapping. | For every original node and edge, the permuted network's adjacency, security state, connectivity state and entry-node assignment equal the original values under the identifier mapping. |

### 2.2 Simulation

| ID | Requirement | Verification criterion |
|---|---|---|
| FR-008 [Modified] [MVP] | The simulation shall advance through discrete time steps. | Advancing the simulation once increments its step counter by one. |
| FR-009 [Modified] [MVP] | Incident events shall compromise only healthy, connected nodes satisfying FR-047 or FR-049. | Controlled eligible events compromise their targets; ineligible events leave target security unchanged. |
| FR-010 [Modified] [MVP] | The simulation shall accept a configurable random seed. | Identical configurations, seeds and action sequences produce identical simulation trajectories. |
| FR-011 [Modified] [MVP] | The simulation shall support resetting an episode. | Resetting restores the configured initial conditions and clears episode-specific history. |
| FR-012 [Modified] [MVP] | The simulation shall accept a positive maximum episode length. | The configured maximum number of steps is retained by the simulation. |

### 2.3 Defensive Actions

The defender may perform inspection, isolation, recovery, reconnection or no action. Inspection and recovery accept any existing node. Isolation requires a connected target; reconnection requires an isolated target. No action requires no target. Invalid identifiers, malformed actions and observable precondition violations are errors; they consume no step. Valid actions consume one step even when they have no direct effect. Recovery has no mandatory additional action-specific cost or bonus.

| ID | Requirement | Verification criterion |
|---|---|---|
| FR-013 [Modified] [MVP] | Inspection shall reveal the targeted node's security state at the time of inspection. | Inspecting a node returns its actual security state at that time. |
| FR-014 [Modified] [MVP] | Isolation shall transition a connected node to the isolated connectivity state. | A connected target becomes isolated after a valid isolation action. |
| FR-015 [Modified] [MVP] | Recovery shall set the target security state to healthy regardless of its previous security state. | Both healthy and compromised targets are healthy immediately after recovery, before incident dynamics. |
| FR-016 [Modified] [MVP] | The defender shall support a no-action operation that directly changes no node states. | Applying no action leaves all node states unchanged before incident dynamics execute. |
| FR-017 [Modified] [MVP] | Action validity shall depend only on observable information. | Identical observations produce identical valid-action sets. |
| FR-030 [New] [MVP] | Reconnection shall transition an isolated node to the connected connectivity state. | An isolated target becomes connected after a valid reconnection action. |
| FR-031 [New] [MVP] | Rejected actions shall raise an error without modifying simulation state. | An invalid target or observable precondition violation raises an error and preserves state, history and random generator state. |
| FR-032 [New] [MVP] | Recovery shall preserve the target node's connectivity state. | Recovering an isolated node leaves it isolated. |
| FR-033 [New] [MVP] | Reconnection shall restore communication through configured connections whose endpoints are connected. | Eligible connections become active after reconnection. |
| FR-068 [New] [MVP] | Recovery of a healthy node shall consume one completed step. | A valid recovery on a healthy node increments the counter by one. |
| FR-069 [New] [MVP] | Recovery feedback shall not disclose the previous security state. | Recovery on otherwise identical healthy and compromised targets returns identical direct action feedback. |
| FR-070 [New] [MVP] | The valid-action mask shall be computable solely from the observation. | Identical observations yield identical masks without access to internal state. |

### 2.4 Reward System

Reward requirements define expected behavior without prescribing a mathematical reward function.

| ID | Requirement | Verification criterion |
|---|---|---|
| FR-018 [Modified] [Withdrawn] | Withdrawn: recovery bonuses are deferred to OQ-005. | Not applicable. |
| FR-019 [Modified] [MVP] | Each compromised node in the post-dynamics state shall incur a negative compromise contribution. | Internal records show a negative contribution for each compromised node and none for healthy nodes. |
| FR-020 [Modified] [MVP] | Each isolated node in the post-dynamics state shall incur a negative isolation contribution. | Internal records show a negative contribution for each isolated node and none for connected nodes. |
| FR-021 [Modified] [MVP] | The system shall calculate cumulative episode reward from the rewards recorded at each completed step. | The cumulative reward equals the sum of all recorded step rewards. |
| FR-034 [New] [MVP] | The system shall record one scalar reward for each completed simulation step. | An episode containing N completed steps contains N scalar reward records. |
| FR-071 [New] [MVP] | Internal evaluation records shall retain individual reward contributions. | A controlled step records compromise and isolation contributions separately from the total. |
| FR-081 [New] [MVP] | The scalar total reward shall equal the sum of recorded reward contributions. | The recorded total equals the sum of the contributions for a controlled step. |

Reward magnitudes, relative weights and additional action costs remain open architectural decisions.

### 2.5 Evaluation

| ID | Requirement | Verification criterion |
|---|---|---|
| FR-022 [Modified] [MVP] | The system shall record the proportion of compromised nodes at the end of each simulation step. | The recorded ratio equals the compromised node count divided by the total node count. |
| FR-023 [Modified] [MVP] | The system shall record the proportion of connected nodes at the end of each simulation step. | The recorded ratio equals the connected node count divided by the total node count. |
| FR-024 [Modified] [MVP] | The system shall record recovery duration as recovery step minus corresponding compromise step. | Compromise at step 3 and recovery at step 7 records four steps. |
| FR-025 [Modified] [MVP] | The system shall export episode metrics as JSON. | A JSON parser reads the export and its values equal the recorded metrics. |
| FR-035 [New] [MVP] | The system shall record the configuration associated with each experimental run. | Exported experiment metadata contains the configuration used for the run. |
| FR-036 [New] [MVP] | The system shall record the random seed associated with each experimental run. | Exported experiment metadata contains the seed used for the run. |
| FR-037 [New] [MVP] | The system shall identify compromise events that remain unresolved at episode termination. | A node that remains compromised at termination has an unresolved compromise record. |
| FR-077 [New] [MVP] | Each compromise-to-recovery interval shall be recorded independently. | Two compromise/recovery cycles on one node produce two separate duration records. |

The connected-node ratio is a provisional proxy for network availability. It does not measure application availability or end-to-end service reachability.

### 2.6 Observability

**Provisional decision: Partial observability.**

The defender does not receive the complete internal simulation state. It receives an observation containing permitted information about the network.

By default, the defender can observe:

- Node identifiers.
- Configured network topology.
- Current connectivity states.
- Previous inspection results and their observation times.

The defender cannot directly observe the current security state of an uninspected node.

Inspection reveals a node's security state at a specific simulation step. Previously observed security information may become outdated as the simulation progresses.

| ID | Requirement | Verification criterion |
|---|---|---|
| FR-038 [New] [Provisional] [MVP] | Defender observations shall not disclose hidden current security states. | Two states differing only in hidden current security states produce identical observations. |
| FR-039 [New] [Provisional] [MVP] | The defender observation shall include all node identifiers. | Every configured node identifier appears in the observation. |
| FR-040 [New] [Provisional] [MVP] | The defender observation shall include the configured network topology. | The observed topology matches the configured topology. |
| FR-041 [New] [Provisional] [MVP] | The defender observation shall include current node connectivity states. | Observed connectivity states match the internal connectivity states. |
| FR-042 [New] [Provisional] [MVP] | Uninspected nodes shall have unknown security observations. | Healthy and compromised uninspected nodes both have unknown security observations. |
| FR-043 [New] [Provisional] [MVP] | The defender observation shall retain the latest inspection record for each inspected node. | Two inspections separated by a security change retain the second result. |
| FR-044 [New] [Provisional] [MVP] | Inspection records shall include the simulation step at which inspection occurred. | An inspection record contains the correct observation step. |
| FR-045 [New] [Provisional] [MVP] | Hidden security-state changes shall not automatically update previous inspection results. | Compromising a previously inspected node leaves its recorded inspection result unchanged until another inspection occurs. |
| FR-072 [New] [MVP] | Individual reward contributions shall be excluded from defender observations and direct action feedback. | Changing internal contributions alone does not change either output. |
| FR-079 [New] [MVP] | Scalar rewards shall be returned separately from defender observations. | The observation contains no scalar reward field. |

The complete state exposed under FR-006 is reserved for simulation internals, testing and evaluation. It is not part of the defender's observation.

Under this provisional observation model, the defensive decision-making problem is a partially observable Markov decision process (POMDP).

### 2.7 Incident and Attacker Behavior

The attacker is represented through controlled simulation events. No real network exploitation is performed.

The provisional incident model starts with healthy, connected nodes at reset. Entry nodes are sampled independently of identifier meaning. External compromise attempts begin during step 1 and may recur; frequency and propagation probabilities remain architectural decisions. A blocked attempt need not produce a compromise. Compromise may spread through active connections.

| ID | Requirement | Verification criterion |
|---|---|---|
| FR-046 [Modified] [MVP] | Incident entry nodes shall be sampled reproducibly from the configured topology. | Identical topology and seed produce identical entry selections; all selected nodes exist. |
| FR-047 [Modified] [MVP] | External compromise events shall target only healthy, connected entry nodes. | Attempts against non-entry, compromised or isolated nodes produce no compromise transition. |
| FR-048 [New] [Provisional] [MVP] | Compromise propagation shall originate from a compromised node. | A healthy source node cannot propagate compromise. |
| FR-049 [New] [Provisional] [MVP] | Compromise propagation shall occur only through active connections. | A propagation event cannot compromise a node without an active connection to its compromised source. |
| FR-050 [New] [MVP] | Isolated nodes shall not propagate compromise to other nodes. | A compromised isolated node cannot compromise a neighboring node through propagation. |
| FR-051 [New] [MVP] | Isolated nodes shall not receive compromise through network propagation. | An isolated healthy node remains healthy during attempted network propagation. |
| FR-052 [New] [MVP] | The system shall record each simulated compromise event. | Each compromise transition produces an incident record identifying the affected node and simulation step. |
| FR-076 [New] [MVP] | Recovered nodes shall remain eligible for subsequent compromise under FR-009. | A recovered eligible node can be compromised by a later controlled event. |
| FR-078 [New] [MVP] | The first external compromise attempt shall occur in the incident phase of step 1. | Reset records no incident and the first completed step records an external attempt, even if blocked. |

Attacker policies, propagation probabilities, incident frequency and entry-node selection strategies remain open questions.

### 2.8 Episode Rules

The MVP provisionally uses fixed-horizon episodes.

Steps are numbered starting at 1; all events during a step use that step number. Recovery occurs before incident dynamics, so a recovered node may be compromised again during the same step. Each new healthy-to-compromised transition opens a separate interval.

Each completed simulation step consists of:

1. Validation of one defensive action.
2. Execution of the defensive action.
3. Execution of incident dynamics.
4. Recording of reward and evaluation metrics.
5. Advancement of the episode step counter.

Inspection results represent the targeted node's security state at the time of action execution, before subsequent incident dynamics.

| ID | Requirement | Verification criterion |
|---|---|---|
| FR-053 [New] [Provisional] [MVP] | Each completed simulation step shall execute exactly one valid defensive action. | Every completed step has exactly one defensive action record. |
| FR-054 [New] [MVP] | Defensive actions shall execute before incident dynamics. | Isolation prevents a controlled propagation event targeting that node in the same step. |
| FR-055 [New] [MVP] | State-dependent reward contributions shall use the post-dynamics state. | A controlled compromise during dynamics incurs a compromise contribution in that step. |
| FR-056 [New] [Provisional] [MVP] | An episode shall terminate when its configured maximum step count is reached. | An episode with a maximum length of N terminates after exactly N completed steps. |
| FR-057 [New] [MVP] | Advancing a terminated episode shall raise an error. | A step after termination raises an error without changing state. |
| FR-058 [New] [MVP] | Rejected actions shall not advance the step counter. | The counter is unchanged after an invalid target or observable precondition violation. |

Early termination conditions remain outside the provisional MVP episode model.

### 2.9 Network Topology and Generalization

The environment shall support evaluating defensive policies across different network structures rather than a single fixed topology.

| ID | Requirement | Verification criterion |
|---|---|---|
| FR-059 [New] [MVP] | The system shall support path network topologies. | A path topology with N nodes contains the expected sequential connections. |
| FR-060 [New] [MVP] | The system shall support star network topologies. | A star topology with N nodes contains one central node connected to every peripheral node, with no peripheral-to-peripheral connections. |
| FR-061 [New] [MVP] | The system shall support selecting a topology family through configuration. | Selecting a supported topology family produces a network belonging to that family. |
| FR-062 [New] [Later] | The system shall support assigning network configurations to separate training and evaluation sets. | Configurations can be assigned to either set independently. |
| FR-063 [New] [Later] | Held-out evaluation configurations shall be excluded from training. | No configuration designated as held out appears in the training configuration set. |
| FR-064 [New] [Later] | The system shall record the topology configuration associated with each evaluated episode. | Every evaluation episode identifies its network topology configuration. |
| FR-065 [New] [Later] | The system shall support evaluating defensive policies on network sizes absent from their training configurations. | A compatible policy can be evaluated on a configured network size excluded from its training set. |
| FR-066 [New] [Later] | The system shall support evaluating defensive policies on topology families absent from their training configurations. | A compatible policy can be evaluated on a supported topology family excluded from its training set. |
| FR-067 [New] [Later] | The system shall support separating training and evaluation incident configurations. | Held-out incident configurations are absent from the training incident configuration set. |
| FR-075 [New] [Later] | Training and evaluation seed sets shall be disjoint. | Their intersection is empty. |
| FR-080 [New] [Later] | Structurally equivalent topologies shall not cross splits designated for topology generalization. | Under the equivalence definition finalized in OQ-006, no equivalent pair crosses those splits. |

These requirements support the research objective of measuring generalization across previously unseen network sizes, topology families and incident scenarios.

The precise definition of topology equivalence and the prevention of structurally equivalent configurations appearing across dataset splits remain open research and architectural questions.

## 3. Non-Functional Requirements

| ID | Requirement | Verification criterion |
|---|---|---|
| NFR-001 [Modified] [MVP] | Experiments shall be reproducible under identical software versions, configurations, seeds and action sequences. | Repeated controlled runs produce identical simulation trajectories and recorded metrics. |
| NFR-002 [Modified] [MVP] | Core simulation components shall be independently testable. | Each core component can be tested without executing a complete simulation episode. |
| NFR-003 [MVP] | Public interfaces shall include type annotations. | Inspection confirms type annotations for public interface parameters and return values. |
| NFR-004 [Modified] [MVP] | Implemented functional requirements shall have corresponding automated tests. | Each implemented functional requirement maps to at least one automated verification test. |
| NFR-005 [MVP] | The system shall operate locally without external API dependencies. | A complete simulation episode executes without internet access. |
| NFR-006 [Modified] [MVP] | Simulation incidents shall not communicate with external network targets. | The simulation test suite passes with networking disabled and incident execution makes no network calls. |

## 4. MVP Acceptance Criteria

The MVP is considered complete when:

- All active functional requirements tagged MVP pass their verification checks.
- All non-functional requirements satisfy their verification criteria.
- Configurable path and star networks can be initialized.
- Security and connectivity states operate independently.
- Defender observations do not expose hidden security states.
- A complete fixed-horizon simulation episode can be executed.
- A rule-based defender can execute valid defensive actions.
- Episode rewards and evaluation metrics can be recorded and exported.
- Identical configurations, seeds and action sequences produce identical simulation trajectories.
- A rule-based defender completes an episode using only the defender observation and permitted feedback.

## 5. Out of Scope for MVP

- Real-world network exploitation.
- Live network monitoring.
- Reinforcement learning training.
- Graph neural network training.
- Web dashboard.
- Distributed training.
- Production deployment.
- Realistic application-level service simulation.
- Adaptive learning-based attackers.

## 6. Open Questions

The following questions must be investigated before their associated architectural or research decisions are finalized.

### OQ-001: Custom Simulator vs. Existing Benchmark

**Question:** Should Aegis implement a custom simulation environment or extend an existing cybersecurity benchmark?

**Why it matters:** The decision affects research comparability, implementation effort, reproducibility and potential scientific contribution.

**Resolution phase:** Literature review.

**Resolution (2026-12-05):** Resolved: custom simulator selected under the predefined fallback rules. See §16 of `docs/literature/oq-001-simulator-decision.md`.

### OQ-002: Research Novelty

**Question:** What research gap exists in graph-based reinforcement learning for autonomous cyber defense and generalization?

**Why it matters:** Combining existing methods does not automatically constitute an original research contribution.

**Resolution phase:** Literature review.

**Resolution (2026-12-14):** Resolved on a qualified basis (commit `04c3ac3`). See *Proposed Qualified Resolution of OQ-002* in `docs/literature/oq-002-research-novelty.md`. No research gap or novelty was established: candidate gaps CG1 (joint generalization including held-out topology families) and CG2 (graph versus size-independent non-graph policies under equivalent training) remain unresolved. Aegis proceeds as a controlled experimental investigation, not a novelty claim, under five conditions:

1. Any public description states that novelty was not established.
2. Unresolved records are cited as limitations.
3. AI-assisted provenance is disclosed for evidence not verified by the researcher.
4. The adjacency confound is carried into Phase 3 as a design question.
5. Phase 3 begins only with the researcher's separate explicit permission.

### OQ-003: Observation Model

**Question:** Should the defender receive inspection-only security information, noisy security alerts or additional observable indicators?

**Why it matters:** The observation model determines task difficulty, information availability and the suitability of different learning algorithms.

**Resolution phase:** Architecture.

### OQ-004: Attacker Dynamics

**Question:** What attacker policies, incident frequencies and propagation mechanisms should the simulation support?

**Why it matters:** Attacker behavior directly influences environment difficulty and the validity of defensive policy comparisons.

**Resolution phase:** Architecture.

### OQ-005: Reward Specification

**Question:** How should compromise and isolation penalties be balanced, and should recovery bonuses or action costs exist? Evaluate degenerate policies including isolate-everything and deliberate reinfection. Resolve whether reward contributions are recorded per node or per reward category, reconciling FR-019 and FR-071.

**Why it matters:** Poor reward specification may encourage defensive policies that maximize numerical rewards while producing undesirable security outcomes.

**Resolution phase:** Architecture.

### OQ-006: Generalization Evaluation

**Question:** How should training and evaluation environments differ, and how should structurally equivalent network topologies be identified? Path and star graphs overlap at sizes two and three, which are excluded provisionally.

**Why it matters:** Overlapping or equivalent environments may produce misleading generalization results.

**Resolution phase:** Literature review.

### OQ-007: Network Availability

**Question:** Should availability be measured through connected-node ratios, service reachability or another metric?

**Why it matters:** Connected-node ratios may fail to capture disruptions to important services or network partitions.

**Resolution phase:** Architecture.

### OQ-008: Episode Termination

**Question:** Should episodes terminate only at a fixed horizon or also when specific security outcomes occur?

**Why it matters:** Termination conditions influence reward accumulation, policy behavior and experimental comparability.

**Resolution phase:** Architecture.

### OQ-009: Defensive Action Constraints

**Question:** Should defensive actions have resource costs, execution delays, cooldown periods or additional preconditions?

**Why it matters:** Unrestricted recovery and isolation may produce unrealistic defensive strategies.

**Resolution phase:** Architecture.

### OQ-010: Baseline Selection

**Question:** Which traditional and reinforcement learning baselines provide meaningful comparisons for the proposed research question?

**Why it matters:** Weak or inappropriate baselines can lead to unsupported claims of improvement.

**Resolution phase:** Literature review.

### OQ-011: Topology Families

**Question:** Which additional topology families and network generation methods should be included beyond path and star networks?

**Why it matters:** Simple topologies may not capture the structural diversity needed for meaningful generalization experiments.

**Resolution phase:** Literature review.

### OQ-012: Information Leakage

**Question:** Can action outcomes or scalar reward histories indirectly reveal hidden security states, including aggregate compromised counts? Keeping rewards separate from observations does not eliminate this inference.

**Why it matters:** Unintended information leakage could undermine the partial observability assumption.

**Resolution phase:** Architecture.

### OQ-013: Baseline compatibility

**Question:** How can fixed-size non-graph policies be compared fairly on unseen network sizes?

**Why it matters:** Some policies cannot accept variable-size inputs.

**Resolution phase:** Architecture.

### OQ-014: External incident frequency

**Question:** How frequently should external compromise attempts recur after step 1?

**Why it matters:** A single initial incident may make permanent threat elimination trivial.

**Resolution phase:** Architecture.

### OQ-015: Recovery Cost and Information Gathering

**Question:** Should recovery incur costs beyond one step, and how should the trade-off between action cost and information gathering be defined?

**Why it matters:** Inspection and recovery both consume one step, so blind recovery may dominate inspection and make the partially observable component of the task irrelevant. This must be resolved before implementing the rule-based baseline.

**Resolution phase:** Architecture.

### OQ-016: Episode Seeding and Reset Semantics

**Question:** How should random seeds govern resets across multiple episodes, including whether each reset reproduces or resamples entry nodes and incident sequences, and how this aligns with Gymnasium seeding conventions?

**Why it matters:** Undefined seeding semantics can break reproducibility (NFR-001) across multi-episode runs and introduce unintended correlation between training and evaluation episodes.

**Resolution phase:** Architecture.

## 7. Document Status

This specification remains a draft.

Provisional requirements must be reviewed following the literature review and architectural design phases.

No claims of scientific novelty or experimental effectiveness have been established.
