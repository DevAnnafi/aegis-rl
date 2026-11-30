# Aegis — Software Requirements Specification

**Version:** 0.1.0  
**Status:** Draft

## 1. Purpose

Develop a reproducible simulation environment for investigating autonomous cyber defense using reinforcement learning and graph neural networks.

## 2. Functional Requirements

### 2.1 Network Modeling

- FR-001: The system shall represent a computer network as a graph.
- FR-002: Each node shall have a unique identifier.
- FR-003: Each node shall maintain a security state.
- FR-004: The system shall support healthy, compromised and isolated states.
- FR-005: The system shall support connections between nodes.
- FR-006: The system shall retrieve the current network state.
- FR-007: The system shall support configurable network sizes.

### 2.2 Simulation

- FR-008: The simulation shall advance through discrete time steps.
- FR-009: The system shall generate simulated security incidents.
- FR-010: The system shall support reproducible random seeds.
- FR-011: The system shall reset to an initial state.
- FR-012: The system shall support configurable episode lengths.

### 2.3 Defensive Actions

- FR-013: The defender shall support inspecting nodes.
- FR-014: The defender shall support isolating nodes.
- FR-015: The defender shall support recovering compromised nodes.
- FR-016: The defender shall support taking no action.
- FR-017: The system shall validate defensive actions.

### 2.4 Reward System

- FR-018: The system shall reward successful defensive outcomes.
- FR-019: The system shall penalize compromised nodes.
- FR-020: The system shall penalize unnecessary service disruption.
- FR-021: The system shall calculate cumulative episode rewards.

### 2.5 Evaluation

- FR-022: The system shall record compromised node ratios.
- FR-023: The system shall record network availability.
- FR-024: The system shall record recovery times.
- FR-025: The system shall export experimental results.

## 3. Non-Functional Requirements

- NFR-001: Experiments shall be reproducible.
- NFR-002: Components shall be modular and independently testable.
- NFR-003: Public interfaces shall include type annotations.
- NFR-004: Core functionality shall have automated unit tests.
- NFR-005: The system shall operate locally without external API dependencies.
- NFR-006: Security incidents shall remain within the simulated environment.

## 4. MVP Acceptance Criteria

- A configurable network can be initialized.
- A complete simulation episode can be executed.
- A rule-based defender can respond to simulated incidents.
- Rewards and evaluation metrics can be recorded.
- Identical configurations and random seeds produce identical results.

## 5. Out of Scope for MVP

- Real-world network exploitation
- Live network monitoring
- Reinforcement learning training
- Graph neural networks
- Web dashboard
- Distributed training

These requirements are subject to revision following architectural design and literature review.