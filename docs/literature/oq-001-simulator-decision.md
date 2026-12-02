# OQ-001: Custom Simulator vs. Existing Benchmark — Part 1

**Date:** 2026-12-02  
**Status:** Preliminary (Part 1 of 2). Not a decision.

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