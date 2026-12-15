# OQ-002: Research Novelty and Gap Analysis

**Project:** Aegis
**Phase:** Phase 2 — Literature Review
**Session:** 7
**Date:** 2026-12-06
**Status:** Search protocol approved and pre-registered; searching not started.

---

## 1. Research Objective

OQ-002 asks:

> What research gap exists in graph-based reinforcement learning
> for autonomous cyber defense and generalization?

The objective is to determine what existing research has proposed,
implemented, and experimentally evaluated regarding graph-based
reinforcement learning for autonomous cyber defense, with particular
attention to generalization across:

- Unseen network sizes.
- Unseen network topology families.
- Unseen incident scenarios.

This investigation does not assume that combining graph neural
networks with reinforcement learning constitutes a novel contribution.

The research direction of Aegis may be refined based on the
evidence collected.

---

## 2. Search Protocol

### 2.1 Protocol Registration

- Protocol date: 2026-12-06.
- Protocol status: Approved and pre-registered (committed before searching).
- Search execution status: Not started.
- Technical reviewer approval: Approved 2026-12-06 19:11 EST.

Execution details added after registration:

- Pre-registered protocol commit: `6bd73b3`.
- Remote verification: Confirmed by technical reviewer.
- Search start: 2026-12-06 19:12:58 EST.
- Search execution status: In progress (see §5.3).

The protocol must be approved before the first search is executed.

The protocol approval timestamp and search start timestamp will be
recorded before evidence collection begins.

Any subsequent changes to the search protocol must be documented,
dated, and justified. Changes must not be introduced solely to
support a preferred research conclusion.

### 2.2 Search Sources

The following sources will be used:

| Source | Purpose |
|---|---|
| Google Scholar | Broad academic literature discovery and citation tracking |
| Semantic Scholar | Literature discovery and forward citation searching |
| arXiv | Access to primary research papers and recent preprints |
| IEEE Xplore | Published engineering and cybersecurity research |
| ACM Digital Library | Computer science and machine learning research |
| KTH DiVA | Retrieval of Nyberg et al. and related institutional publications |

Search engines and academic indexes are discovery mechanisms.
Evidence must be extracted from the original research paper rather
than from search snippets or secondary summaries.

Publisher-hosted papers, author manuscripts, institutional
repository copies, and original preprints are acceptable primary
sources.

Secondary sources may identify potentially relevant papers but
must not be used to establish their methodological or experimental
findings.

### 2.3 Fixed Search Queries

The following six queries are established before searching:

| ID | Search query | Publication years |
|---|---|---|
| Q1 | ("graph neural network" OR GNN) "reinforcement learning" ("cyber defense" OR "cyber defence") | 2019–2026 |
| Q2 | (CybORG OR "CAGE challenge" OR "YAWNING-TITAN" OR PrimAITE) (graph OR GNN) | 2019–2026 |
| Q3 | "reinforcement learning" ("cyber defense" OR "cyber defence") (generalization OR generalisation) | 2019–2026 |
| Q4 | "reinforcement learning" ("cyber defense" OR "cyber defence") "network topology" | 2019–2026 |
| Q5 | ("graph neural network" OR GNN) "reinforcement learning" cybersecurity (generalization OR generalisation) | 2023–2026 |
| Q6 | "reinforcement learning" ("autonomous cyber operations" OR "network defense" OR "network defence") (GNN OR "graph neural" OR "attack graph") | 2023–2026 |

Both American and British spellings are included wherever
defense/defence or generalization/generalisation terminology
appears in the fixed queries.

Q2 deliberately uses simulator and benchmark names instead of
requiring cyber defense terminology. This reduces the risk of
missing relevant work published under benchmark-specific titles.

Q6 includes alternative terminology used in autonomous cyber
operations and network defense research.

Where a search platform supports publication-year filters, the
specified year range will be applied directly.

Where a platform does not support the required filter, publication
years will be checked manually during screening.

Where a platform does not support Boolean OR expressions,
alternative terms will be searched separately and recorded under
the same query ID.

Results from these alternative searches must be deduplicated.
Separate spelling variants must not be counted as independent
activities for the saturation stopping rule.

Platform-specific syntax adjustments that preserve the meaning
of a query are permitted and must be recorded in the search log.

Substantive query changes require a documented protocol amendment.

Targeted falsification searches defined in Section 2.13 are
additional protocol-authorized searches and do not replace any
of the six fixed queries.

### 2.4 Previously Identified Research

The following previously identified works will be investigated
through direct primary-source retrieval and citation tracking:

1. Nyberg et al. (2022).
2. Janisch et al. (2023), NASimEmu.
3. Palmer et al., graph-based autonomous cyber defense discussion.

Their identification during OQ-001 does not constitute independent
verification for OQ-002.

The primary paper by Nyberg et al. must be retrieved and examined
to establish:

- What method was proposed.
- What method was implemented.
- Whether a graph neural network was actually used.
- Which reinforcement learning algorithm was used.
- Which simulation environment was used.
- How training and evaluation were conducted.
- Whether generalization was experimentally tested.

If the primary paper cannot be accessed, the retrieval attempts
and reason for inaccessibility must be recorded.

The paper must remain in the potentially relevant research
register with the status Inaccessible.

Its absence from the verified evidence table must not be
interpreted as evidence that its contribution does not exist.

### 2.5 Inclusion Criteria

Research will be classified into two evidence categories.

#### Category A — Directly relevant research

Include original research published between 2019 and 2026 that:

- Investigates reinforcement learning for autonomous cyber defense.
- Uses or proposes graph-based representations, graph learning,
  or generalization across network configurations.
- Describes a defensive decision-making agent or a proposed
  method for such an agent.

Proposed methods may be included even when no implementation
or experimental validation is reported.

Category A papers will receive one or both of the following
sub-tags:

| Sub-tag | Meaning |
|---|---|
| A-graph | Uses or proposes a graph-based representation or graph learning method for defensive decision-making |
| A-general | Investigates or proposes generalization across network configurations or incident scenarios |

A paper may receive both sub-tags.

Non-graph reinforcement learning research that investigates
defensive-agent generalization remains eligible under A-general.

This allows comparison with generalization methods that do not
depend on graph neural networks.

#### Category B — Adjacent methodological research

Include original research published between 2019 and 2026 that:

- Investigates reinforcement learning for offensive cyber agents
  or related network-security decision-making tasks.
- Uses graph-based methods or explicitly evaluates generalization
  across network configurations.
- Provides methodological evidence relevant to Aegis.

Category B research must be clearly distinguished from direct
autonomous cyber defense research.

Offensive-agent generalization must not be treated as experimental
evidence of defensive-agent generalization.

However, such research may demonstrate that a proposed
methodological contribution already exists in another setting.

### 2.6 Exclusion Criteria and Unresolved Evidence

#### 2.6.1 Exclusion criteria

Exclude research that:

- Focuses exclusively on intrusion detection or classification
  without reinforcement learning-based decision-making.
- Uses graphs only for visualization, without a relevant
  graph-based representation or learning method.
- Does not address autonomous cyber defense or an applicable
  adjacent methodological problem.
- Falls outside the publication-year range.
- Is a duplicate version of an already screened paper.

Survey papers may be used for literature discovery and citation
tracking but will not substitute for primary experimental evidence.

Preprints are eligible but must be identified as preprints.

Exclusions and their reasons must be recorded.

#### 2.6.2 Unresolved evidence

Potentially relevant papers must not be excluded solely because:

- The primary paper cannot be accessed.
- Only an abstract or secondary description is available.
- Methodological information is insufficient.
- The training and evaluation configurations cannot be established.
- The strongest supported evidence level cannot be determined.

Instead, record the paper in the unresolved evidence register
using one of the following statuses:

| Status | Meaning |
|---|---|
| Unclear | Available primary-source information is insufficient to determine the relevant contribution or evidence level |
| Inaccessible | The primary paper could not be retrieved or examined sufficiently |

For each unresolved paper, record:

- Citation and available discovery or primary-source link.
- Potential relevance to OQ-002.
- Information that could be verified.
- Information that could not be verified.
- Retrieval or verification attempts.
- Candidate research gaps that the paper might invalidate.

Unresolved papers must remain visible in the investigation.

Missing information must weaken the strength of a research gap
claim rather than strengthen it.

### 2.7 Screening Procedure

Each discovered paper will undergo the following screening process:

1. Check for duplicate records.
2. Verify publication year where possible.
3. Examine the title and abstract.
4. Apply the inclusion and exclusion criteria.
5. Retrieve the primary paper if potentially relevant.
6. Examine the methodology and experimental evaluation.
7. Assign Category A or Category B, including applicable
   Category A sub-tags.
8. Assign the strongest supported evidence level, where possible.
9. Record the relevant findings and limitations.
10. Register potentially relevant but unresolved papers as
    Unclear or Inaccessible.

Where multiple versions of a paper exist, the most complete
accessible version will be used, with the version recorded.

At least eight unique papers must be screened.

At least three included papers should have been published in
2023 or later. If fewer are identified, the reason must be
documented rather than relaxing the inclusion criteria.

The following counts must be reported separately:

- Unique papers screened.
- Included Category A papers.
- Included Category B papers.
- Unclear papers.
- Inaccessible papers.
- Excluded papers.
- Duplicate records.

Each unique screened paper must have one final disposition:
included, excluded, Unclear, or Inaccessible.

Duplicate search records must not inflate the number of unique
papers screened.

### 2.8 Evidence Classification

Each included paper will be assigned the strongest evidence
level supported by its methodology and experimental results.

| Level | Classification | Required evidence |
|---|---|---|
| P | Proposed | Method described or suggested, but not implemented |
| I | Implemented | Method implemented and trained, without demonstrated held-out network evaluation |
| V | Validated | Evaluated on held-out data within the same topology families and sizes used during training, without demonstrated generalization to an unseen incident scenario |
| G | Generalization tested | Evaluated on unseen network sizes, topology families, or incident scenarios |

Evidence levels describe the scope of the evaluation, not the
quality or success of the reported results.

A paper may receive Level G even if its generalization results
are poor, provided that the relevant generalization experiment
was actually conducted.

For each Level G paper, the tested generalization dimensions
must be recorded separately:

- Unseen network sizes.
- Unseen topology families.
- Unseen incident scenarios.

Testing on an unseen graph instance does not automatically
establish generalization to an unseen topology family or size.

Evaluation against a red-agent policy or attacker behaviour
that was excluded from training may establish generalization
on the incident-scenario dimension.

Such an evaluation must not be interpreted as evidence of
generalization to unseen network sizes or topology families.

The training and evaluation separation must be established
from the primary paper.

If the training and evaluation split cannot be established,
the uncertainty must be recorded and the stronger evidence
level must not be assigned without support.

If a lower evidence level can be established, record that
level together with the unresolved higher-level claim.

If no evidence level can be established reliably, register
the paper as Unclear or Inaccessible, as appropriate.

Unclear and Inaccessible are evidence-availability statuses,
not additional levels in the P/I/V/G hierarchy.

### 2.9 Evidence Extraction

#### 2.9.1 Category A — Full extraction

For each included Category A paper, record:

- Full citation and verified primary-source link.
- Publication year and publication status.
- Evidence category and applicable sub-tags.
- Simulation or experimental environment.
- Graph representation or graph learning method.
- Reinforcement learning algorithm.
- Baseline methods.
- Evaluation metrics.
- Training and evaluation configurations.
- Generalization dimensions tested.
- Evidence level: P, I, V, or G.
- Author-stated limitations.
- Additional reviewer-identified limitations, clearly distinguished
  from author-stated limitations.

#### 2.9.2 Category B — Light extraction

For each included Category B paper, examine:

- Abstract.
- Relevant methodology.
- Experimental evaluation setup.
- Evidence of the relevant graph-based or generalization method.
- Training and evaluation separation.
- Strongest supported evidence level.
- Methodological relevance to Aegis.

Category B papers must still appear in the evidence table.

Fields not examined under light extraction must be marked
"Not examined under light extraction" rather than assumed
to be absent.

If a Category B paper is central to a candidate research gap,
additional extraction must be conducted before relying on its
findings to support that gap.

#### 2.9.3 Unresolved papers — Light extraction

For Unclear papers, examine the accessible abstract, methodology,
and evaluation information to the extent possible.

For Inaccessible papers, record available bibliographic information
and retrieval attempts without attributing unverified experimental
findings to the paper.

Both statuses must be recorded in the unresolved evidence register.

#### 2.9.4 Evidence table structure

The evidence table will use the following columns:

| ID | Citation and primary-source link | Year/status | Category/sub-tags | Environment | Graph method | RL algorithm | Baselines | Metrics | Training/evaluation setup | Unseen sizes | Unseen families | Unseen scenarios | Evidence level | Stated limitations |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

Each included paper must have one evidence-table row.

Generalization dimensions must be recorded individually using:

- Yes: experimentally demonstrated.
- No: verified as not tested.
- Unverified: available evidence is insufficient to determine
  whether the dimension was tested.
- N/A: not applicable to the proposed or implemented method.

Missing information must be distinguished as follows:

| Label | Meaning |
|---|---|
| Not reported | The relevant primary-source sections were examined, but the information was not reported |
| Unverified | Available evidence is insufficient to establish the information |
| Not examined under light extraction | The information was outside the bounded extraction scope |
| N/A | The field does not apply to the paper's method or evidence level |

No missing experimental details may be inferred solely from
an abstract or secondary source.

### 2.10 Citation Tracking

Backward and forward citation tracking will be conducted using
the previously identified research and relevant included papers.

Forward-citation tracking of both Nyberg et al. (2022) and
Janisch et al. (2023) is mandatory before search saturation
can be declared.

This requirement applies even if the Nyberg primary paper
cannot be accessed.

Citation tracking must follow the same inclusion, exclusion,
and evidence classification rules as the fixed search queries.

Each citation-tracking activity must be recorded in the search
log, including:

- Originating paper.
- Citation direction: backward or forward.
- Search platform.
- Publication-year filter.
- Number of records screened.
- Newly identified eligible papers.
- Newly identified unresolved papers.
- Duplicate records.

If mandatory citation tracking cannot be completed because of
platform access limitations or the time limit, record the
reason and do not claim saturation.

Forward-citation screening is limited to papers published from
2023 onward, with a maximum of 20 citing papers per source paper,
screened in the platform's default order. Record the total number
of citing papers returned, the number screened, and the number
left unscreened to make the coverage limitation explicit.

### 2.11 Time Budget and Stopping Rule

The maximum literature-search and evidence-collection budget
is 150 minutes.

| Activity | Planned time |
|---|---:|
| Nyberg primary-source retrieval and examination | 25 minutes |
| Fixed-query searching and initial screening | 40 minutes |
| Primary-paper examination and evidence extraction | 55 minutes |
| Citation tracking and saturation assessment | 15 minutes |
| Candidate-gap formulation and falsification searches | 15 minutes |
| Total | 150 minutes |

These allocations are planning estimates rather than independent
stopping limits. Time may be redistributed between activities
without exceeding the total budget.

Full extraction is prioritized for Category A papers.

Light extraction is permitted for Category B and unresolved
papers as defined in Section 2.9.

Final documentation, gap-analysis writing, and research-question
wording may be completed outside the 150-minute budget using
only the evidence collected within the budget.

Additional searches, paper retrieval, citation verification,
and methodological evidence extraction must not be conducted
outside the recorded evidence-collection budget.

#### 2.11.1 Saturation definition

Operationally, saturation is defined as three consecutive
completed search or citation-tracking activities producing:

- No newly identified eligible papers; and
- No newly identified potentially relevant Unclear or
  Inaccessible papers.

An activity that identifies a potentially relevant unresolved
paper interrupts the saturation sequence.

An activity interrupted by the time limit or an access failure
does not count as a completed saturation activity.

Saturation must not be declared before:

1. All six fixed queries have been executed.
2. At least eight unique papers have been screened.
3. Forward-citation tracking of Nyberg et al. has been completed.
4. Forward-citation tracking of Janisch et al. has been completed.

Alternative spelling searches belonging to the same fixed query
must be treated as one activity for saturation purposes.

For each fixed query, screen up to the first 20 results in
the platform's default relevance order, subject to the
overall time limit.

Where alternative query variants are necessary, record the
screening coverage for each variant and distribute screening
across the variants rather than allowing one spelling to
consume the entire query's screening allocation.

This bounded screening procedure limits search coverage.
It does not establish exhaustive coverage of the literature.

#### 2.11.2 Stopping rule

General literature discovery stops when either:

1. 135 minutes of working time have elapsed; or
2. Search saturation is reached under Section 2.11.1.

The final 15 minutes of the 150-minute evidence-collection
budget are reserved exclusively for candidate-gap falsification
searches and examination of their resulting evidence.

At minute 135, general literature discovery must stop,
regardless of whether saturation has been reached.

If saturation is reached before minute 135, the remaining
working time may also be used for candidate-gap falsification
searches.

Falsification searches are mandatory for any candidate gap
that will be presented as supported.

If a falsification search identifies new eligible or potentially
relevant unresolved research, the earlier saturation assessment
must be reconsidered. This does not authorize resuming general
literature discovery after minute 135.

The total evidence-collection time must not exceed 150 minutes.

If the time limit is reached before the planned coverage or
required falsification searches are completed, record which
activities remain incomplete.

Candidate gaps without completed falsification searches
must remain unresolved.

The time limit must not be extended solely to obtain evidence
supporting a preferred research gap.

Any subsequent investigation requires a separately documented
assignment and technical reviewer approval.

### 2.12 Search Log Requirements

Each search activity must record:

- Search date and time.
- Search platform.
- Query ID and actual query used.
- Publication-year filter.
- Number of results returned, if available.
- Number of results screened.
- Number of duplicate records.
- Number of newly included Category A papers.
- Number of newly included Category B papers.
- Number of newly identified Unclear papers.
- Number of newly identified Inaccessible papers.
- Number of excluded papers and exclusion reasons.
- Whether the activity contributed to saturation.
- Working time consumed.

Unique-paper counts must be distinguished from total search
result counts to avoid double-counting duplicate records.

The search log must also identify:

- Mandatory forward-citation tracking activities.
- Targeted candidate-gap falsification searches.
- Protocol deviations and their reasons.
- Incomplete search activities.
- The final stopping condition.
- Total evidence-collection working time.

The search log will use the following structure:

| Activity ID | Date/time | Platform | Query or originating paper | Year filter | Returned | Screened | Duplicates | Included A | Included B | Unclear | Inaccessible | Excluded | Saturation contribution | Working time |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

Exclusion reasons and unresolved-paper details may be recorded
in separate registers linked to the relevant activity ID.

### 2.13 Gap Assessment Rules

#### 2.13.1 Candidate gap structure

Candidate research gaps must use the following structure:

> Work X does A (cited); no reviewed work does B; Aegis tests B.

Each candidate gap must be supported by specific evidence-table
entries.

The absence of a method or evaluation from the reviewed
literature does not establish its absence from all published
research.

The investigation must distinguish between:

- A proposed method that has not been implemented.
- An implemented method that has not been evaluated for
  generalization.
- A method evaluated under limited generalization conditions.
- A method evaluated under conditions equivalent to the
  proposed Aegis research question.

No claim of research novelty may be made solely because
existing work uses a different simulator, algorithm name,
or implementation framework.

#### 2.13.2 Effect of unresolved evidence

Every candidate gap must be checked against the unresolved
evidence register.

If an Unclear or Inaccessible paper might already address
the proposed contribution B, an unqualified gap claim on B
must not be made.

Instead, the candidate gap must be marked unresolved and
the potentially conflicting papers must be identified.

A qualified observation may be recorded using the following
structure:

> Work X does A (cited); no verified reviewed work was found
> to do B, but N potentially relevant papers remain unclear
> or inaccessible. Whether B constitutes a research gap
> remains unresolved.

The number and identity of unresolved papers must be recorded.

Such an observation is not sufficient to establish novelty.

Missing information must not be treated as evidence that
prior research has not addressed B.

#### 2.13.3 Mandatory falsification searches

Before presenting a candidate gap as supported, conduct at
least one targeted search specifically designed to identify
prior research that already addresses B.

The falsification query must describe the proposed missing
contribution as directly as possible.

Where appropriate, it must include alternative terminology,
benchmark names, and American and British spelling variants.

The purpose is to challenge the candidate gap rather than
collect additional evidence supporting it.

For each falsification search, record:

- Candidate gap ID.
- Proposed contribution B.
- Exact search query.
- Search platform.
- Publication-year filter.
- Results screened.
- Newly identified eligible papers.
- Newly identified unresolved papers.
- Whether the candidate gap was contradicted, weakened,
  retained, or left unresolved.
- Working time consumed.

Any newly identified research must be evaluated under the
same screening and evidence classification rules as the
fixed-query results.

If a falsification search identifies work that already
addresses B, the candidate gap must be rejected or refined.

A refined candidate gap requires its own falsification search
before it can be presented as supported.

If the evidence-collection time limit prevents a required
falsification search, the affected candidate gap must remain
unresolved.

A falsification search that finds no conflicting evidence
does not establish that conflicting evidence does not exist.

#### 2.13.4 Research question assessment

The final draft research question must:

- Be stated in one sentence.
- Be supported by the verified evidence collected.
- Identify the generalization dimensions being investigated.
- Avoid unsupported novelty claims.
- Be narrow enough to evaluate experimentally.

The research question must include an explicit condition
describing what would establish that it has already been
answered by prior work.

If existing research has already answered the proposed
research question, the question must be refined or replaced.

If the evidence is insufficient, OQ-002 must remain unresolved.

---

## 3. Protocol Change Log

| Date | Change | Reason |
|---|---|---|
| 2026-12-06 | Initial search protocol proposed | Establish search methodology before evidence collection |
| 2026-12-06 | Queries, exclusion handling, saturation and falsification revised after reviewer feedback, before searching | Reduce terminology-related selection bias, preserve unresolved evidence, require mandatory citation tracking, and actively challenge candidate research gaps |
| 2026-12-06 | Forward-citation screening capped at 20 papers per source paper, restricted to 2023 onward, before searching | Prevent uncapped citation tracking from consuming the evidence-collection budget while preserving transparent coverage reporting |
| 2026-12-06 | Final 15 minutes reserved exclusively for candidate-gap falsification, before searching | Prevent general literature discovery from consuming the time required to challenge candidate research gaps |

The second revision also introduces Category A sub-tags,
bounded extraction depth for adjacent and unresolved research,
and explicit separation between evidence-collection time
and final documentation time.

All revisions were made before literature searching began.

### Post-registration amendments

The sentence above refers to the 2026-12-06 revisions only. Amendments
below were made after searching began. The original protocol text is
unchanged.

| Date | Amendment | Status | Reason |
|---|---|---|---|
| 2026-12-14 | Operational definition of topology family (below) | Proposed | The protocol uses "unseen topology families" (§2.8) without defining when two families are distinct |

**Proposed definition.** A topology family is a class of network graphs
generated according to a specified structural model or construction rule.

Distinct families differ in their underlying structural models, rather
than merely their node counts, random seeds, node labels or parameter
values.

A held-out topology family must be excluded from training at the
structural-model level.

**Disclosure.** This is not an original pre-registered definition. It was
written after E01–E07 were examined and before any falsification search
was run.

#### Approval and further amendments (2026-12-14)

| Date | Amendment | Status | Reason |
|---|---|---|---|
| 2026-12-14 | Topology family definition (above) | **Approved** by the researcher | As stated above |
| 2026-12-14 | Withheld attacker policy definition | **Approved** by the researcher | The protocol does not define when an attacker policy counts as withheld |
| 2026-12-14 | Equivalent training conditions definition | **Approved** by the researcher | CG2 and the already-answered condition depend on this term |
| 2026-12-14 | Targeted falsification queries F1 and F2 (§5) | **Registered** before execution | Fix the queries before any results are seen (§2.13.3) |

All were introduced after E01–E07 were examined and before targeted
falsification. None is an original pre-registered definition.

**Withheld attacker policy.** An attacker policy is a decision rule that
determines attacker actions based on available observations, internal
state, or interaction history.

A withheld attacker policy is a decision rule excluded from defender
training and introduced during evaluation without additional defender
training.

Three kinds of shift are distinguished and reported separately:

- Policy-instance shift: different seeds or stochastic realizations of
  the same policy.
- Policy-parameter shift: changes to timing, aggression, action
  probabilities, or other policy parameters.
- Policy-family shift: a substantively different attacker decision
  strategy.

Different seeds alone do not constitute a withheld attacker policy.
Parameter modifications may qualify as policy shifts but must not
automatically be classified as distinct policy families.

King et al.'s sleepy attacker (E02) is provisionally classified as a
policy-variant shift rather than a distinct attacker strategy, subject
to verification (V8).

**Equivalent training conditions.** A controlled architecture comparison
should maintain equivalent conditions across:

- Training network distributions.
- Training attacker distributions.
- Available observation information.
- Available defensive actions.
- Reward functions.
- Environment transition dynamics.
- Environment interaction budgets.
- Evaluation scenarios.
- Evaluation metrics.
- Access to hyperparameter tuning resources.

Equivalent conditions do not require identical hyperparameters or
identical parameter counts. Architecture-specific hyperparameter tuning
is permitted when tuning effort is reasonably comparable and
transparently documented.

Differences in parameter counts, computational cost, training time and
implementation details should be reported.

Where equivalence cannot be established, the comparison is classified as
partially controlled or unverified.

#### Falsification query revisions (2026-12-14)

Approved by the researcher **before either query was executed**. No
results had been seen for any version.

F1, superseded version:

```text
"reinforcement learning" ("cyber defense" OR "cyber defence") ("unseen" OR "generalization" OR "generalisation") ("topology" OR "network size") ("attacker" OR "adversary")
```

- Change: "generalization" and "generalisation" replaced with "zero-shot"
  and "held-out"; "network size" replaced with "topologies"; "red agent"
  added.
- Rationale: The superseded version closely repeated Q3 and was likely to
  return mostly screened papers. The revision targets terms specific to
  held-out evaluation.

F2, superseded version:

```text
"reinforcement learning" ("cyber defense" OR "cyber defence") ("graph neural network" OR GNN) ("transformer" OR "entity-based" OR "attention" OR "size-independent" OR "permutation-invariant")
```

- Change: "attention" removed.
- Rationale: It matches graph attention network papers generally, which
  could fill the 20-result limit with GNN-only work.

The active versions are in §5.3, *Targeted falsification plan*.

---

## 4. Protocol Approval Checklist

- [x] Research objective defined.
- [x] Search sources identified.
- [x] Six fixed search queries established.
- [x] American and British terminology variants incorporated.
- [x] Benchmark-specific and alternative research terminology incorporated.
- [x] Publication-year limits established.
- [x] Direct and adjacent research distinguished.
- [x] Category A sub-tags established.
- [x] Inclusion and exclusion criteria established.
- [x] Unclear and Inaccessible evidence handling established.
- [x] Evidence classification rules established.
- [x] Generalization dimensions distinguished.
- [x] Evidence extraction requirements established.
- [x] Full and light extraction scopes distinguished.
- [x] Time budget established.
- [x] Evidence-collection and documentation time distinguished.
- [x] Operational saturation rule established.
- [x] Mandatory forward-citation tracking established.
- [x] Gap assessment rules established.
- [x] Unresolved evidence restrictions on gap claims established.
- [x] Mandatory candidate-gap falsification searches established.
- [x] Initial technical reviewer feedback recorded.
- [x] Protocol revised before searching.
- [x] Revised protocol reviewed and approved by technical reviewer.
- [x] Protocol approval timestamp recorded.
- [x] Permission granted to commit the approved protocol.
- [x] Approved protocol committed before searching.
- [x] Approved protocol pushed to origin main.
- [x] Remote commit independently verified.
- [x] Search start timestamp recorded.

---

**Current status:** Search protocol approved and committed before
searching. Literature searching has not started.

The status line above records the state at registration. It is
superseded by the current execution status in §5.3.

---

## 5. Search Execution Log

### 5.1 Execution Details

- Pre-registered protocol commit: `6bd73b3`.
- Protocol approval: 2026-12-06 19:11 EST.
- Remote verification: Confirmed by technical reviewer.
- Search start: 2026-12-06 19:12:58 EST.
- Search execution status: In progress.
- Total evidence-collection budget: 150 minutes.
- General discovery limit: 135 minutes.
- Protected falsification reserve: 15 minutes.
- General discovery cutoff: 2026-12-06 21:27:58 EST.
- Hard deadline: 2026-12-06 21:42:58 EST.

The deadlines assume uninterrupted working time.

### 5.2 Search Activities

| Activity ID | Date/time | Platform | Query or originating paper | Year filter | Returned | Screened | Duplicates | Included A | Included B | Unclear | Inaccessible | Excluded | Saturation contribution | Working time |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| N1a | Not recorded | IEEE Xplore (direct) | Nyberg et al. (2022), DOI retrieval | N/A | 1 | — | — | — | — | — | — | — | N/A | Not recorded |
| N1b | Not recorded | KTH DiVA | Nyberg et al. (2022), title search | N/A | Not recorded | — | — | — | — | — | — | — | N/A | Not recorded |
| N1c | Not recorded | Google Scholar | Nyberg et al. (2022), title search | N/A | Not recorded | — | — | — | — | — | — | — | N/A | Not recorded |
| N1d | Not recorded | IEEE Xplore via NYU Libraries | Nyberg et al. (2022), full-text retrieval | N/A | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | N/A | Not recorded |
| **N1 total** | 19:12:58–19:41:52 EST | | Nyberg et al. (2022) | | | **1 unique** | | **1** | 0 | 0 | 0 | 0 | N/A | **28 min 54 s** |
| Q1 | 2026-12-07 19:02:02–19:21:04 EST | Google Scholar | Q1 (as registered) | 2019–2026 | Not recorded | 20 | 1 | 10 | 2 | 4 | 0 | 3 | Reset | 19 min 02 s |
| Q2 | 2026-12-08 17:13:17–17:37:00 EST | Google Scholar | Q2 (as registered) | 2019–2026 | ~9,900 | 20 | 5 | 3 | 1 | 3 | 0 | 8 | Reset | 23 min 43 s |
| Q3 | 2026-12-10 19:07:27–19:17:00 EST | Google Scholar | Q3 (as registered) | 2019–2026 | ~3,000 | 20 | 4 | 5 | 0 | 11 | 0 | 0 | Reset | 9 min 33 s |
| Q4 | 2026-12-10 19:17:00–19:22:00 EST | Google Scholar | Q4 (as registered) | 2019–2026 | ~1,210 | 20 | 11 | 3 | 0 | 6 | 0 | 0 | Reset | 5 min |
| Q5 | 2026-12-10 19:22:00–19:28:00 EST | Google Scholar | Q5 (as registered) | 2023–2026 | ~5,060 | 20 | 7 | 1 | 0 | 10 | 0 | 2 | Reset | 6 min |
| Q6 | 2026-12-10 19:28:00–19:31:00 EST | Google Scholar | Q6 (as registered) | 2023–2026 | ~650 | 20 | 12 | 0 | 0 | 7 | 0 | 1 | Reset | 3 min |
| **Q1–Q6 total** | | | | | | **120 records** | **40** | **22** | **3** | **41** | **0** | **14** | Not saturated | **66 min 18 s** |
| FC1 | 2026-12-10 19:44–19:47 EST | Google Scholar (Cited by) | Forward citations of Nyberg et al. (2022), E01 | 2023–2026 | ~20 | 20 | 1 | 3 | 0 | 14 | 0 | 2 | Reset | 3 min |
| FC2 | 2026-12-10 19:47–19:50 EST | Google Scholar (Cited by) | Forward citations of Janisch et al. (2023), NASimEmu; ~62 unscreened | 2023–2026 | ~82 | 20 | 2 | 1 | 0 | 12 | 0 | 5 | Reset | 3 min (AI-assisted; entered during pause) |

N1a–N1d are retrieval attempts for a single paper. They count as one
unique screened paper and one Category A inclusion, not four.

Rows Q1–Q3 were transcribed on 2026-12-10 from their screening records
in this section; row Q4 was added with the Q4 record. Counts are
record-level and provisional, as stated in each query's record.

The Q1–Q6 total row reflects screening-time counts. After the Q2-R12
reclassification, Q1–Q6 totals are 23 Include A and 40 Unclear (see
Post-Screening Reclassifications). Cumulative counts including FC1 are
reconciled in the FC1 record.

#### Nyberg retrieval notes

1. N1a, IEEE Xplore (direct): full text required a subscription.
2. N1b, KTH DiVA: the repository website could not be accessed.
3. N1c, Google Scholar: did not resolve the access restriction.
4. N1d, IEEE Xplore via NYU Libraries institutional subscription:
   full text retrieved successfully.

Primary source used:

- Title: Cyber Threat Response Using Reinforcement Learning in Graph-Based Attack Simulations
- Authors: Nyberg et al.
- Publication year: 2022
- Source version: Published conference paper
- DOI: 10.1109/NOMS54207.2022.9789835
- Direct PDF URL: https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=9789835
- Persistent URL: https://doi.org/10.1109/NOMS54207.2022.9789835

Individual retrieval timestamps and durations were not recorded.

**Nyberg investigation timing:**

- Start: 2026-12-06 19:12:58 EST.
- End: 2026-12-06 19:41:52 EST.
- Elapsed working time: 28 minutes and 54 seconds.
- Planned allocation: 25 minutes.
- Allocation exceeded by: 3 minutes and 54 seconds.

At the recorded completion time (19:41:52 EST):

- General discovery remaining: 106 minutes and 6 seconds.
- Total evidence-collection time remaining: 121 minutes and 6 seconds.
- Protected falsification reserve: 15 minutes.

#### Research-clock update

- Nyberg investigation completed: 2026-12-06 19:41:52 EST.
- Documentation and technical review interval: 9 minutes and 29 seconds
  (19:41:52–19:51:21 EST), excluded from the evidence-collection budget.
- Evidence collection resumed: 2026-12-06 19:51:21 EST.
- Evidence-collection time consumed: 28 minutes and 54 seconds.
- General discovery remaining: 106 minutes and 6 seconds.
- Protected falsification reserve: 15 minutes.
- Total remaining: 121 minutes and 6 seconds.
- Revised general discovery cutoff: 2026-12-06 21:37:27 EST.
- Revised hard deadline: 2026-12-06 21:52:27 EST.

The revised cutoff and deadline supersede those in §5.1, which assumed
uninterrupted working time.

#### Research pause (2026-12-06)

- Evidence clock running: 19:51:21–19:52:14 EST (53 seconds). No Q1
  searching was performed; the interval is counted conservatively
  because the clock was running.
- Evidence clock stopped: 2026-12-06 19:52:14 EST, when the researcher
  stopped work.
- Pause recorded: 2026-12-06 19:52:27 EST. The time from 19:52:14 is
  documentation only and is excluded from the budget.
- Total evidence-collection time consumed: 29 minutes and 47 seconds
  (28:54 Nyberg + 0:53 after resuming).
- General discovery remaining: 105 minutes and 13 seconds.
- Protected falsification reserve: 15 minutes (unchanged).
- Total remaining: 120 minutes and 13 seconds.
- On resumption: general discovery cutoff = resume time + 105:13;
  hard deadline = resume time + 120:13.
- No OQ-002 searching, reading or evidence extraction may take place
  while paused.

The cutoff and deadline in the research-clock update above
(21:37:27 and 21:52:27 EST) no longer apply.

**Nyberg primary-source investigation: Closed.** Independent technical
reviewer verification of the extracted claims remains pending (§6.1).

### 5.3 Current Execution Status

Status at registration of the Nyberg investigation (superseded by the
update at the end of this section):

- Search execution: In progress.
- Unique papers screened: 1.
- Category A inclusions: 1.
- Category B inclusions: 0.
- Included papers from 2023 onward: 0.
- Fixed queries completed: 0 of 6.
- Mandatory forward-citation searches completed: 0 of 2.
- Research novelty determination: Pending.
- Nyberg primary-source investigation: Closed (2026-12-06 19:41:52 EST).
- Next activity: Q1, ready to begin.
- Research execution: In progress. Paused 2026-12-06 19:52:14 EST;
  resumed 2026-12-07 19:02:02 EST.
- Evidence-collection time consumed at resumption: 29 minutes and 47 seconds.
- General discovery remaining at resumption: 105 minutes and 13 seconds.
- Protected falsification reserve: 15 minutes.
- Total remaining at resumption: 120 minutes and 13 seconds.
- General discovery cutoff: 2026-12-07 20:47:15 EST.
- Falsification reserve window: 20:47:15–21:02:15 EST.
- Hard deadline: 2026-12-07 21:02:15 EST.

#### Status at pause (2026-12-07)

- Research execution: **Paused** at 2026-12-07 19:21:04 EST, on the
  researcher's statement that no evidence collection occurred after that
  time.
- Evidence-collection time consumed: 48 minutes and 49 seconds
  (28:54 Nyberg + 0:53 on 2026-12-06 + 19:02 Q1). No documentation-only
  intervals were identified within the counted periods.
- General discovery remaining: 86 minutes and 11 seconds.
- Protected falsification reserve: 15 minutes (unchanged).
- Total remaining: 101 minutes and 11 seconds.
- On resumption: general discovery cutoff = resume time + 86:11; hard
  deadline = resume time + 101:11. The 20:47:15 and 21:02:15 times above
  no longer apply.
- Unique papers screened: 20 (Nyberg + 19 unique Q1 records).
- Category A inclusions: 11 (Nyberg + 10 from Q1).
- Category B inclusions: 2.
- Unclear: 4. Inaccessible: 0. Excluded: 3. Duplicate records: 1.
- Included papers from 2023 onward: 12 (all Q1 inclusions).
- Fixed queries: Q1 abstract screening complete; Q1 administratively
  open (total result count and R20 retrieval status outstanding).
  Q2–Q6 not started.
- Mandatory forward-citation searches completed: 0 of 2.
- Outstanding duplicate checks: Q1-R01/R14, Q1-R08/R09, Q1-R04/R08/R09.
- Research novelty determination: Pending. OQ-002 is not resolved.
- **Next activity: Q2.**
- No OQ-002 searching, reading or evidence extraction may take place
  while paused.

#### Resumption (2026-12-08)

- Research execution: **In progress.** Resumed 2026-12-08 17:13:17 EST.
- Starting commit: `e9fc5d7`.
- Evidence-collection time consumed at resumption: 48 minutes and 49 seconds.
- General discovery remaining at resumption: 86 minutes and 11 seconds.
- General discovery cutoff: 2026-12-08 18:39:28 EST.
- Falsification reserve: 2026-12-08 18:39:28–18:54:28 EST.
- Hard deadline: 2026-12-08 18:54:28 EST.
- Current activity: Q2.

#### Research clock after Q2 (2026-12-08)

- Q2 working time: 23m 43s (17:13:17–17:37:00 EST).
- Cumulative evidence-collection time consumed: 72m 32s.
- General discovery remaining: 62m 28s.
- Protected falsification reserve: 15m.
- Total remaining: 77m 28s.
- General discovery cutoff: 2026-12-08 18:39:28 EST (unchanged).
- Hard deadline: 2026-12-08 18:54:28 EST (unchanged).
- Clock accounting assumes continuous research activity and
  minute-level precision for the Q2 completion timestamp.
- Fixed queries: Q1 screening complete (administratively open); Q2
  screening complete; Q3–Q6 not started.
- **Next activity: Q3, ready to begin.**

#### Time-allocation decision (2026-12-08 17:38 EST)

**Decision: Option A.** Prioritize completing all six registered search
queries before conducting priority full-text extraction and mandatory
forward citation tracking.

Rationale:

- Preserves the pre-registered search protocol.
- Reduces the risk of overlooking conflicting prior work.
- Prioritizes breadth of discovery before depth of extraction.
- Accepts that some included papers may remain incompletely extracted
  within the time budget.

Revised working schedule (EST):

| Time | Activity |
|---|---|
| 17:38–17:58 | Q3–Q6 screening |
| 17:58–18:24 | Priority extraction of King, Sandoval and Chen |
| 18:24–18:39:28 | Mandatory forward citation tracking of Nyberg and Janisch |
| 18:39:28–18:54:28 | Protected candidate-gap falsification |

These are flexible working targets, not protocol amendments.

If time prevents complete extraction, explicitly record unresolved
evidence and qualify any resulting research-gap claims.

#### Pause and resumption (2026-12-10)

- Previous pause: 2026-12-08 17:37:00 EST (Q2 completion).
- Resumed: 2026-12-10 19:07:27 EST.
- Cumulative evidence-collection time consumed: 72m 32s.
- General discovery remaining: 62m 28s.
- Protected falsification reserve: 15m.
- Total remaining: 77m 28s.
- General discovery cutoff: 2026-12-10 20:09:55 EST.
- Falsification reserve: 2026-12-10 20:09:55–20:24:55 EST.
- Hard deadline: 2026-12-10 20:24:55 EST.
- Clock accounting assumes no additional evidence collection occurred
  after Q2, as confirmed by the researcher.

Revised Option A working schedule (EST, 2026-12-10):

| Time | Activity |
|---|---|
| 19:07–19:27 | Q3–Q6 screening |
| 19:27–19:54 | Priority extraction of King, Sandoval and Chen |
| 19:54–20:09:55 | Mandatory forward citation tracking of Nyberg and Janisch |
| 20:09:55–20:24:55 | Protected candidate-gap falsification |

These remain flexible working targets, not protocol amendments.

- **Current activity: Q3.**

#### Status after Q3 (2026-12-10)

- Q3 screening pass complete at 19:17:00 EST (working time 9m 33s);
  unresolved evidence retained. See the Q3 record for the clock.
- **Next activity: Q4, ready to begin.**

#### Status after Q4 (2026-12-10)

- Q4 screening pass complete at 19:22:00 EST (working time 5m);
  unresolved evidence retained. See the Q4 record for the clock and the
  cumulative Unresolved Evidence Register.
- **Next activity: Q5, ready to begin.**

#### Status after Q5 (2026-12-10)

- Q5 screening pass complete at 19:28:00 EST (working time 6m);
  unresolved evidence retained (cumulative register: 34 records).
- **Next activity: Q6, ready to begin.**

#### Status after Q6 (2026-12-10)

- Q6 screening pass complete at 19:31:00 EST (working time 3m);
  unresolved evidence retained (cumulative register: 41 records).
- Registered query screening (Q1–Q6): **Complete.** 120 records
  screened; formal saturation not established.
- **Next activity: Priority full-text extraction, ready to begin.**

#### Status after Sandoval extraction (2026-12-10)

- Sandoval et al. (Q2-R13) full-text extraction complete; recorded as
  §6 E03 and §7 row E03. Completion timestamp pending researcher
  confirmation.
- **Next activity: Chen et al. (Q2-R12) extraction, ready to begin.**

#### Status after Chen extraction (2026-12-10)

- Chen et al. (Q2-R12) full-text extraction complete; recorded as §6
  E04 and §7 row E04. Reclassified Unclear → Include A (see Post-Screening
  Reclassifications). Completion timestamp pending researcher
  confirmation.
- Nyberg and Johnson (2024) added to citation-tracking candidates (high
  priority).

#### Priority full-text extraction — completion (2026-12-10)

- Extraction interval: 19:31:00–19:44:00 EST.
- Completion: 2026-12-10 19:44:00 EST.
- Completed, as reported by the researcher:
  - E02: King et al. (2025)
  - E03: Sandoval et al. (2025)
  - E04: Chen et al. (2025)
- Record note: E03 and E04 are recorded in §6 and §7. **No E02 entry
  for King et al. has yet been recorded in this document**; its
  extraction findings are pending entry.

Research clock:

- Previous cumulative time: 96m 05s.
- Extraction working time: 13m 00s.
- Updated cumulative time: 109m 05s.
- Remaining discovery time: 25m 55s.
- Protected falsification time: 15m 00s.
- Total remaining time: 40m 55s.
- General discovery cutoff: 2026-12-10 20:09:55 EST (unchanged).
- Hard deadline: 2026-12-10 20:24:55 EST (unchanged).
- Accounting assumes continuous research work between 19:31 and 19:44,
  with no excluded intervals.

Status:

- Priority full-text extraction: **Complete.**
- **Next activity: Mandatory forward citation screening, ready to begin.**

#### Status after FC1 (2026-12-10)

- FC1 (Nyberg et al. 2022 forward citations) complete at 19:47:00 EST
  (working time 3m). Cumulative time 112m 05s; discovery remaining
  22m 55s; total remaining 37m 55s.
- Cumulative records: 140; unresolved register: 54.
- **Next activity: FC2 (Janisch et al. forward citations), ready to
  begin.**

#### Status after E05 extraction (2026-12-10)

- Nyberg and Johnson (2024) full-text extraction complete; recorded as
  §6 E05 and §7 row E05. Separate backward-citation discovery from E04.
  Completion timestamp pending researcher confirmation; the research
  clock has not been updated.
- Working Candidate Gap Assessment (CG1–CG3) added under §5. No gap is
  established; no falsification search has yet been run.
- FC2 (Janisch et al. forward citations): **Not yet run.**

#### Research clock after E05 (2026-12-10)

- E05 extraction interval: 19:47:00–19:53:00 EST (completion supplied by
  the researcher).
- E05 working time: 6m 00s.
- Previous cumulative time: 112m 05s.
- Updated cumulative time: 118m 05s.
- General discovery remaining: 16m 55s.
- Protected falsification reserve: 15m 00s.
- Total remaining: 31m 55s.
- General discovery cutoff: 2026-12-10 20:09:55 EST (unchanged).
- Hard deadline: 2026-12-10 20:24:55 EST (unchanged).
- Accounting assumes continuous research activity from FC1 completion
  to E05 completion, with minute-level precision.
- **Next activity: FC2 (Janisch et al. forward citations), ready to
  begin.**

#### Research clock after E06 (2026-12-10)

- Paper: Molina-Markham et al. (2025) (FC1-R15).
- Activity: Full-text evidence extraction.
- Start: 2026-12-10 19:53:00 EST.
- Completion: 2026-12-10 19:54:00 EST.
- Working time: 1m 00s.
- Previous cumulative time: 118m 05s.
- Updated cumulative time: 119m 05s.
- General discovery remaining: 15m 55s.
- Protected falsification reserve: 15m 00s.
- Total remaining: 30m 55s.
- General discovery cutoff: 2026-12-10 20:09:55 EST (unchanged).
- Hard deadline: 2026-12-10 20:24:55 EST (unchanged).
- Accounting assumes continuous research activity and minute-level
  timestamp precision.

Status:

- E06 extraction (Molina-Markham et al.): **Complete**, as reported by
  the researcher.
- Record note: **No E06 entry has yet been recorded in §6 or §7**; its
  extraction findings are pending entry. Until entered, FC1-R15 remains
  listed as potentially conflicting for CG1 in the working Candidate Gap
  Assessment.
- FC2 (Janisch et al. forward citations): **Not yet run.**
- Candidate research question: Retained; **unresolved**.
- **Next activity: E07 (Symes Thompson et al., Q3-R01) extraction,
  ready to begin.**

#### Prioritization decision (2026-12-10 19:56 EST)

- Decision: The researcher prioritized E07 (Symes Thompson et al.)
  extraction over FC2 for the remaining general discovery time.
- Reason: Time limit; the remaining discovery time (about 14 minutes)
  was allocated to evidence bearing directly on CG2.
- Consequence under §2.10: If FC2 is not completed before the general
  discovery cutoff (20:09:55 EST), mandatory forward-citation tracking of
  Janisch et al. (2023) is recorded as **incomplete because of the time
  limit**, and **search saturation is not claimed**.

#### Record corrections and audit (2026-12-10, audit at 20:01 EST)

Corrections reported by the researcher. Earlier §5.3 entries are
retained as written; where they differ, this block supersedes them.

1. **FC2 (Janisch et al., 2023) was performed; it was not skipped.**
   This supersedes "FC2: Not yet run" in *Status after E05 extraction*
   and *Research clock after E06*, and the consequence stated in the
   *Prioritization decision (19:56)*.
   - Platform: Google Scholar. Method: Forward citation tracking.
   - Year range: 2023–2026. Sorting: Relevance.
   - Returned: Approximately 82. Screened: First 20.
     Unscreened: Approximately 62 (coverage limitation under §2.10).
   - Completion: 2026-12-10 19:50 EST. Start time: Not recorded.
   - Screening rows and disposition counts: **Not yet entered.**
   - Clock: The 19:47:00–19:53:00 interval was charged as E05
     extraction; FC2's 19:50 completion falls inside it. Under the
     continuous-accounting assumption, FC2 time is already included in
     the cumulative total. **No additional time is charged.** The split
     between FC2 and E05 within that interval is not recorded.
2. **E06 (Molina-Markham et al., 2025):** The primary-source PDF was
   analyzed with AI assistance. The researcher did not independently
   perform a complete manual extraction. This supersedes "E06
   extraction: Complete" in *Research clock after E06*. Status:
   AI-assisted extraction performed; findings not entered; researcher
   verification pending. The 1m 00s charged is unchanged.
3. **E02 (King et al., 2025):** Full-text analysis performed; findings
   not entered in §6 or §7.
4. **E07 (Symes Thompson et al.):** Published ACM version obtained and
   analyzed with AI assistance. DOI: 10.1145/3689933.3690835. The
   published version is dated **2024**; Q3-R01, Q4-R01 and Q6-R05 record
   2023 from search-result metadata and are retained as recorded, with
   this correction. Findings pending entry and researcher verification.
   E07 start and completion times: Not recorded.
5. **Evidence collection paused** at the researcher's request. Pause
   timestamp: Not yet supplied. Last recorded clock: 119m 05s at
   19:54:00 EST. Activity after 19:54:00 (E07 analysis) is not yet
   charged.

#### Evidence status register (as of audit)

| Record | Evidence collected | AI-assisted | Findings entered (§6/§7) | Researcher-verified |
|---|---|---|---|---|
| E01 Nyberg et al. (2022) | Yes | Not recorded | Yes | Not recorded |
| E02 King et al. (2025) | Yes | Not stated | No | No |
| E03 Sandoval et al. (2025) | Yes | Not recorded | Yes | Not recorded |
| E04 Chen et al. (2025) | Yes | Not recorded | Yes | Not recorded |
| E05 Nyberg and Johnson (2024) | Yes | Not recorded | Yes | Not recorded |
| E06 Molina-Markham et al. (2025) | Yes | Yes | No | No |
| E07 Symes Thompson et al. (2024) | Yes | Yes | No | No |
| FC2 Janisch forward citations | Yes (20 of ~82) | Not stated | Metadata only | No |

Search saturation is not claimed. OQ-002 is not resolved.

#### Research clock reconciliation and pause (2026-12-10)

Researcher-reported activity intervals (EST, 2026-12-10). These
supersede the interval attributions in *Research clock after E05*
(19:47:00–19:53:00 charged wholly to E05) and *Research clock after
E06*. Earlier entries are retained as written.

| Activity | Start | Finish | Duration |
|---|---|---|---|
| FC1 | 19:44 | 19:47 | 3m |
| FC2 | 19:47 | 19:50 | 3m |
| E05 | 19:50 | 19:53 | 3m |
| E06 | 19:53 | 19:54 | 1m |
| E07 | 19:54 | 19:56 | 2m |

- FC2 and E05 have distinct working intervals. Their combined 6m was
  already charged in *Research clock after E05*; neither is counted
  twice.
- Total charged since extraction completion (19:44): 12m 00s.

E07 status:

- Evidence collected: Yes.
- AI-assisted full-text analysis: Yes.
- Findings entered: No.
- Independent researcher verification: Not confirmed.
- Working time: 2m.
- E07 is **not** a completed independent manual extraction.

Clock at pause:

- Pause: 2026-12-10 19:56:00 EST (E07 analysis ended; evidence
  collection paused).
- Previous cumulative time: 119m 05s.
- Additional working time: 2m 00s.
- Updated cumulative time: 121m 05s.
- General discovery remaining: 13m 55s.
- Protected falsification reserve: 15m 00s.
- Total remaining: 28m 55s.
- Research status: **Paused.**
- Accounting assumes continuous research activity and minute-level
  timestamp precision.
- The previous wall-clock deadlines (cutoff 20:09:55 EST; hard deadline
  20:24:55 EST) are **suspended**. New deadlines will be calculated on
  resumption: cutoff = resume + 13m 55s; hard deadline = resume +
  28m 55s.

Documentation recovery (documentation-only; not charged to the
evidence-collection budget, provided no additional evidence is
examined):

1. Enter existing FC2 screening findings.
2. Enter existing E02 findings.
3. Enter existing E07 findings.
4. Enter existing E06 findings.
5. Reconcile evidence provenance and verification.
6. Reconcile master evidence tables and counts.
7. Update candidate gap assessments.
8. Define the already-answered condition.
9. Audit documentation consistency.

Any new source examination or independent verification will be
accounted for as research activity.

Search saturation is not claimed. OQ-002 is not resolved.

#### FC2 documentation recovery (2026-12-10, clock paused)

- FC2 screening record entered under §5 (after FC1), with its §5.2 row.
- Activity interval: 19:47–19:50 EST (as reconciled above; 3m already
  charged, not added again).
- Unresolved evidence register: 66 records. Cumulative records: 160.
- Evidence status register update for FC2 (supersedes the FC2 row in
  the audit table): Evidence collected: Yes; AI-assisted screening:
  Yes; Findings entered: Yes; Researcher verification: Not confirmed.
- FC2 documentation recovery: **Complete.**
- Research clock: **Paused** at 19:56 EST; 121m 05s consumed; 13m 55s
  discovery and 15m 00s falsification remaining (28m 55s total).

#### E02 documentation recovery (2026-12-10, clock paused)

- E02 (King et al., 2025) entered under §6 with its §7 row; linked from
  Q1-R01 and Q1-R14. Screening dispositions unchanged. Not counted as a
  new publication discovery.
- Evidence status register update for E02 (supersedes the E02 row in
  the audit table): Evidence collected: Yes; AI-assisted extraction:
  Yes; Findings entered: Yes; Independent researcher verification: Not
  confirmed.
- Source discrepancies and unresolved claims flagged in E02 for later
  verification.
- E02 documentation recovery: **Complete.**
- Research clock: **Paused** (unchanged).

#### Status at commit (2026-12-10)

- FC2 and E02 documentation recovery: Complete; verified present in §5,
  §5.2, §6 and §7.
- E07 (Symes Thompson et al., 2024; DOI 10.1145/3689933.3690835):
  Evidence collected (AI-assisted); **documentation pending**; researcher
  verification not confirmed.
- E06 (Molina-Markham et al., 2025): Evidence collected (AI-assisted);
  **documentation pending**; researcher verification not confirmed.
- Evidence collection: **Paused** since 2026-12-10 19:56 EST.
  Remaining budget preserved: 13m 55s general discovery + 15m 00s
  protected falsification = **28m 55s**.
- Search saturation: Not claimed.
- OQ-002: **Unresolved.**

#### E07 documentation recovery (2026-12-14, clock paused)

- E07 (Symes Thompson et al., 2024) entered under §6 with its §7 row;
  linked from Q3-R01, Q4-R01, Q6-R05 and FC2-R12. Screening dispositions
  unchanged. Not counted as a new publication discovery.
- Evidence status register update for E07 (supersedes the E07 row in the
  audit table and "documentation pending" above): Evidence collected:
  Yes; AI-assisted extraction: Yes; Findings entered: Yes; Independent
  researcher verification: Not confirmed.
- Source discrepancies added to the Verification Register (§6).
- CG2 implications recorded as provisional.
- E07 documentation recovery: **Complete.** E06 remains pending.
- Research clock: **Paused** (unchanged): 121m 05s consumed; 28m 55s
  remaining.

#### E06 documentation recovery (2026-12-14, clock paused)

- E06 (Molina-Markham et al., 2025) entered under §6 with its §7 row;
  linked from FC1-R15.
- Evidence status register update for E06 (supersedes the E06 row in the
  audit table and "E06 remains pending" above): Evidence collected: Yes;
  AI-assisted extraction: Yes; Findings entered: Yes; Independent
  researcher verification: Not confirmed.
- E06 documentation recovery: **Complete.**
- **Clock reconciliation required before resuming.** The E06 PDF was
  subsequently inspected by AI after the original extraction. Source
  examination is chargeable research activity. Its date and duration are
  not recorded and have **not** been charged.
- Research clock: **Paused.** Last recorded: 121m 05s consumed; 28m 55s
  remaining. The remaining figure is provisional until the inspection
  above is reconciled.

#### Evidence status register — reconciled (2026-12-14)

Supersedes the audit table of 2026-12-10 and its later row updates.

| Record | Evidence collected | AI-assisted | Findings entered | Researcher verification |
|---|---|---|---|---|
| E01 Nyberg et al. (2022) | Yes | Yes | Yes | Targeted (key findings) |
| E02 King et al. (2025) | Yes | Yes | Yes | Not confirmed |
| E03 Sandoval et al. (2025) | Yes | Yes | Yes | Targeted (key findings) |
| E04 Chen et al. (2025) | Yes | Yes | Yes | Targeted (key findings) |
| E05 Nyberg and Johnson (2024) | Yes | Yes | Yes | Targeted (key findings) |
| E06 Molina-Markham et al. (2025) | Yes | Yes | Yes | Not confirmed |
| E07 Symes Thompson et al. (2024) | Yes | Yes | Yes | Not confirmed |
| FC2 Janisch forward citations | Yes (20 of ~82) | Yes | Yes | Not confirmed |

- "Targeted (key findings)": AI-assisted extraction with targeted
  researcher verification of key findings. The researcher read the
  relevant primary-source sections. They did not read every PDF in full or
  independently verify every extracted statement.
- Wording correction (2026-12-14): An earlier draft of this register, §6
  and §7 recorded these four entries as "Confirmed", based on reading the
  PDFs and verifying the extracted findings. The researcher narrowed that
  claim before it was committed.
- Clock reconciliation: When the E01, E03, E04 and E05 verification
  reading took place, and whether it falls within time already charged,
  is not recorded. This is open alongside the E06 inspection. The 28m 55s
  remaining figure stays provisional. Nothing further has been charged.
- Evidence collection: **Paused.**

#### Research clock reconciliation (2026-12-14, proposed)

- E01, E03, E04 and E05: The researcher confirms that the targeted
  reading and verification of key findings took place entirely within
  previously recorded research intervals. No additional time is charged.
- E06 subsequent AI-assisted PDF inspection (2026-12-14): Proposed charge
  of **2m 00s**. The exact duration was not recorded. This is an
  **estimate pending researcher approval**.

| | Last recorded | Proposed |
|---|---:|---:|
| Consumed | 121m 05s | 123m 05s |
| General discovery remaining | 13m 55s | 11m 55s |
| Protected falsification reserve | 15m 00s | 15m 00s |
| Total remaining | 28m 55s | 26m 55s |

- Status: **Paused.**
- On resumption, if approved: discovery cutoff = resume + 11m 55s; hard
  deadline = resume + 26m 55s.

Proposed allocation of remaining time:

| Phase | Activity | Time |
|---|---|---:|
| General discovery | E04 verification (V7) | 4m 00s |
| General discovery | E07 verification (V3, V4) | 4m 00s |
| General discovery | E02 verification (V8) | 3m 55s |
| Protected falsification | CG1 | 7m 30s |
| Protected falsification | CG2 | 7m 30s |

V9, V10 and V11 are not covered by this allocation and will remain open.

#### Documentation consistency check (2026-12-14)

Checked and consistent: 20 unique rows in each of Q2–Q6, FC1 and FC2,
with decisions matching their recorded counts; column counts in every
table; no repeated section headings; E01–E07 present in §6 and §7.

Clarifications to earlier entries, which are retained as written:

- E03 and E04 completion timestamps: No individual times recorded; both
  fall within the 19:31–19:44 EST extraction interval (2026-12-10). E05
  completed at 19:53 EST.
- Q2 *Outstanding actions*: Chen and Sandoval extraction, Q3–Q6 and
  mandatory forward citation tracking have since been completed. The
  Kiely relationship, Kluge, Silva and falsification items remain open.
- "Next activity" lines in earlier status blocks are historical.

Outstanding:

1. Extraction coverage is incomplete (§2.9). Of 27 Include A search
   records, 22 have no full extraction or §7 row. The 3 Include B records
   have no light extraction or §7 row.
2. The 66 unresolved records have not received light extraction (§2.9.3).
3. Unique-paper counts (§2.7) are not final, because publication overlaps
   are unresolved. Only record-level counts are available.
4. Q1 total reported results, the Q1-R20 retrieval attempt and one Q1
   source link are not recorded.
5. Falsification searches for CG1 and CG2 have not been run.
6. The E06 clock estimate, topology-family amendment and already-answered
   condition await approval.

Items 1 and 2 cannot be completed in the remaining time. They must be
reported as incomplete coverage under §2.11.2.

#### Researcher approvals and final reconciled clock (2026-12-14)

Approved: the estimated two-minute E06 inspection charge, the
topology-family amendment and the already-answered condition. The E06
charge is an accounting estimate rather than a measured duration.

| | Time |
|---|---:|
| Total budget | 150m 00s |
| Consumed | 123m 05s |
| General discovery remaining | 11m 55s |
| Protected falsification reserve | 15m 00s |
| Total remaining | 26m 55s |

- Status: **Paused.**
- On resumption: discovery cutoff = resume + 11m 55s; hard deadline =
  resume + 26m 55s.

#### Targeted falsification plan (registered 2026-12-14, not executed)

F1 and F2 below are the revised versions. The superseded versions are
preserved in §3, *Post-registration amendments*.

- Platform: Google Scholar.
- Publication years: 2019–2026.
- Ordering: Default relevance.
- Maximum screening: First 20 results per query, subject to the
  protected time budget.

**F1 — CG1: Joint generalization (7m 30s)**

```text
"reinforcement learning" ("cyber defense" OR "cyber defence") ("zero-shot" OR "unseen" OR "held-out") ("topology" OR "topologies") ("attacker" OR "adversary" OR "red agent")
```

- Objective: Identify prior defensive RL experiments jointly evaluating
  held-out network sizes, distinct topology families and withheld
  attacker policies.
- Evidence of only one or two dimensions narrows CG1 but does not
  independently falsify the joint claim.

**F2 — CG2: Controlled architecture comparison (7m 30s)**

```text
"reinforcement learning" ("cyber defense" OR "cyber defence") ("graph neural network" OR GNN) ("transformer" OR "entity-based" OR "size-independent" OR "permutation-invariant")
```

- Objective: Identify controlled experimental comparisons between
  graph-based and size-independent non-graph defensive RL policies under
  equivalent training conditions.
- CG2 does not require simultaneous distribution shifts across all three
  dimensions.
- Relevant papers are inspected for actual experimental comparisons
  rather than relying on terminology alone.

Execution rules:

- Allocate 7m 30s to each candidate gap.
- Follow the existing search and screening protocol.
- Log unsupported Boolean operators and query variants.
- Record actual screening counts and elapsed time.
- Treat interrupted searches as incomplete.
- Do not interpret missing search results as proof that relevant research
  does not exist.
- Preserve potentially conflicting unresolved records.
- Do not change these queries after seeing results without recording a
  protocol amendment.

#### Acknowledged coverage limitations (2026-12-14)

- 22 included Category A search records lack full extraction.
- Three Category B records lack light extraction.
- 66 unresolved records lack light extraction.
- Possible duplicates prevent establishing a definitive unique-paper
  count.
- Q1's total result count is missing.
- Q1-R20's retrieval attempt is incompletely documented.
- One Q1 source link is missing.
- Search saturation has not been established.

These limitations restrict the strength of any research-gap or novelty
conclusion.

#### Final research session (2026-12-14)

- Resumed: 2026-12-14 18:37:24 EST, from commit `9aeceee`.
- Planned schedule at resumption (historical): E04 to 18:41:24; E07 to
  18:45:24; E02 to 18:49:19 (discovery cutoff); F1 to 18:56:49; F2 to
  19:04:19 (hard deadline).

Activity log. Times are when each result was received and logged by the
reviewer; the researcher's own start and end times were not reported.

| Logged | Activity | Provenance |
|---|---|---|
| 18:39:32 | E04 verification (V7) | Located by researcher |
| 18:40:55 | E07 verification (V1, V3, V4) | Located by researcher |
| 18:42:13 | E02 verification (V8) | Located by researcher |
| 18:45:21 | E06 update (V9); Dudman & Bull, E08 (V10) | AI-assisted |
| 18:47:09 | Silva, E09 (V11); general discovery stopped | AI-assisted (HTML) |
| 18:48:02 | F1 screening counts | AI-assisted |
| 18:51:12 | Ramamurthy & Dhir, E10 | AI-assisted |
| 18:53:28 | F2 first 10 results | Supplied by researcher |
| 18:54:35 | F2 counts; Subramanian & Martin retrieval not successful | AI-assisted |
| 18:57:27 | Documentation request received; evidence collection ended | — |

Schedule changes (separate from the historical plan):

- General discovery stopped at 18:47:09, before the 18:49:19 cutoff, by
  the reviewer's recommendation. 2m 10s of discovery time was unused.
- Falsification began at 18:47:09. Ramamurthy & Dhir and Subramanian &
  Martin were examined as falsification evidence.
- The exact end of evidence collection was not reported. It is charged
  conservatively to 18:57:27, when the documentation request was
  received.

Research clock:

| | Time |
|---|---:|
| Consumed before session | 123m 05s |
| General discovery (18:37:24–18:47:09) | 9m 45s |
| Falsification (18:47:09–18:57:27, conservative) | 10m 18s |
| **Total consumed** | **143m 08s** |
| Unused general discovery (cutoff passed) | 2m 10s |
| Unused falsification reserve | 4m 42s |
| Total budget | 150m 00s |

- Status: **Evidence collection ended.** The 150-minute limit was not
  exceeded.

Outstanding documentation (no clock time):

1. The 20 F1 records and F2 records 11–20 (per-record decisions).
2. F1 and F2 start and end times and total reported results.
3. Per-record decisions for F2 records 1–10.
4. Researcher approval of the proposed qualified resolution.

### Q1 — Preliminary Screening

**Status:** Preliminary. Decisions are based on titles and search-result
snippets, not complete abstracts. They are provisional until confirmed.

**Query:** `("graph neural network" OR GNN) "reinforcement learning" ("cyber defense" OR "cyber defence")`

| Field | Value |
|---|---|
| Activity ID | Q1 |
| Recorded | 2026-12-07 19:06 EST |
| Platform | Google Scholar |
| Actual query syntax used | `("graph neural network" OR GNN) "reinforcement learning" ("cyber defense" OR "cyber defence")`; `OR` used directly, no separate variants run |
| Year filter | 2019–2026, applied in Google Scholar |
| Ordering | Default relevance |
| Results returned | Pending |
| Results screened | 20 (preliminary, titles and snippets) |
| Working time | Pending final screening completion |

| Rank | Paper | Year | Preliminary decision | Reason |
|---:|---|---|---|---|
| 1 | King et al. — Automated cyber defense with generalizable graph-based RL agents | 2025 | A-graph, A-general candidate | Direct research overlap |
| 2 | Li et al. — ACDZero | 2026 | A-graph candidate | Graph-based defensive policy learning |
| 3 | Palmer et al. — DRL for autonomous cyber defence: A survey | 2023 | Exclude | Secondary literature; retained for discovery |
| 4 | Xu et al. — Efficient network defense policies via GNN-enhanced RL | 2025 | A-graph candidate | Direct defensive RL application |
| 5 | Goel — Enhancing network resilience through ML-powered graph combinatorial optimization | 2023 | Unclear | Defensive RL scope requires verification |
| 6 | Jaber et al. — Automated cybersecurity response for critical infrastructures | 2025 | A-graph candidate | GNN and RL defensive response |
| 7 | Radha et al. — Adaptive cybersecurity risk management in FinTech | 2025 | Unclear | Operational defensive actions not established |
| 8 | Shi et al. — Autonomous Cyber Defense using GAT Enhanced RL | 2024 | A-graph candidate | Direct defensive RL application |
| 9 | Shi et al. — Autonomous cyber defense for AIoT | 2025 | A-graph candidate | Possible extended version of rank 8 |
| 10 | Mou et al. — Model-based graph RL for cyber-attack defense | 2026 | A-graph candidate | Graph-based defensive RL in power systems |
| 11 | Kumar et al. — Adaptive NeuroDefense | 2026 | A-graph candidate | GNN and DQN self-healing architecture |
| 12 | Wang et al. — Learning Autonomous Defense Strategies via Multi-Agent GNNs | 2025 | A-graph candidate | Multi-agent defensive RL |
| 13 | Manohar et al. — ZT-GNN-MARL | 2026 | A-graph candidate | Adaptive defensive decision-making |
| 14 | King et al. — Generalizable Graph-based RL Agents | 2026 | Probable duplicate | Likely published version of rank 1 |
| 15 | Kiranmai et al. — Proactive Ransomware Detection | 2025 | Unclear | Exclude if limited to detection |
| 16 | Fondo et al. — Agentic RL for Polymorphic Adversarial AI Threats | 2026 | A-graph candidate | RL-based mitigation |
| 17 | Addu — AI-Driven Adaptive Cyber Defense Systems | 2024 | Unclear | Primary experimental contribution not established |
| 18 | Mitra et al. — Use of GNNs in aiding defensive cyber operations | 2024 | Probable exclusion | Appears to be a survey; confirm abstract |
| 19 | Zhang — Adaptive Cyber Defense Using Dynamic Attack Graphs and GNNs | 2026 | Unclear | RL component not established |
| 20 | Mark — Combining DQNs with GNNs for Network Attack Prediction | 2025 | Unclear | Citation-only result; primary source and scope unverified |

All 20 results are dated 2023 or later according to the supplied search
metadata.

#### Abstract confirmations

##### Q1-R01 — King et al. (2025)

- Title: Automated Cyber Defense with Generalizable Graph-based Reinforcement Learning Agents.
- Authors: Isaiah J. King, Benjamin Bowman, H. Howie Huang.
- Source: https://arxiv.org/abs/2509.16151 (DOI 10.48550/arXiv.2509.16151).
- Publication status: arXiv preprint; v1 submitted 2025-09-19; no later
  version or journal reference listed on the abstract page.
- Screening basis: Abstract.
- Screening decision: Include A.
- Sub-tags: A-graph, A-general.
- From 2023 onward: Yes.
- Duplicate check: Potential duplicate of Q1-R14; pending confirmation.
- Evidence level: Pending full extraction.

**Inclusion rationale:** The paper investigates autonomous cyber defense
using attributed-graph observations within a two-player "context-based
partially observable Markov decision problem". The authors claim their
agents "zero-shot adapt" and defend "never-before-seen networks" against
"a wide range of adversaries" in multi-agent environments.

These are the authors' claims from the abstract. They do not establish
which generalization dimensions were experimentally tested.

**Relevance to Aegis:** Direct overlap with the proposed research
direction. Full extraction is required to determine which generalization
dimensions were experimentally tested.

**Novelty assessment:** Pending.

- Full-text status (2026-12-10): AI-assisted analysis of the arXiv v1
  PDF entered as E02 (§6, §7); independent researcher verification not
  confirmed. Screening disposition unchanged; Q1-R14 remains its
  duplicate record.

**Reviewer check (abstract page, 2026-12-07):** Title, authors, version
and the quoted phrases were checked against the arXiv abstract page. The
researcher's first draft said "process", "unseen networks" and "multiple
adversaries"; the abstract's wording is "problem", "never-before-seen
networks" and "a wide range of adversaries", and the entry above uses the
abstract's wording. The paper body has not been checked.

##### Q1-R03 — Palmer et al. (2023)

- Title: Deep Reinforcement Learning for Autonomous Cyber Defence: A Survey.
- Source: https://arxiv.org/abs/2310.07745
- Publication status: arXiv preprint (v3, September 2024, was used in OQ-001).
- Screening basis: Abstract.
- Screening decision: Excluded.
- Exclusion reason: Secondary literature (survey).
- From 2023 onward: Yes.
- Duplicate check: No duplicate within Q1. Previously identified in
  §2.4 as a discovery source.
- Evidence level: N/A.
- Retain for citation discovery: Yes.

**Exclusion rationale:** The paper surveys existing DRL literature,
compares ACD benchmarking environments, conceptualizes an idealized
defensive agent, and identifies open research questions. It does not
report an original experimental evaluation in the supplied abstract.

**Relevance to Aegis:** Useful for identifying primary research,
benchmarking environments, scalability challenges, and potential
research gaps.

**Novelty assessment:** Not applicable as primary evidence.

##### Q1-R04 — Xu et al. (2025)

- Title: Efficient Network Defense Policies via GNN-Enhanced Reinforcement Learning.
- Source: Not yet recorded (link or DOI required).
- Publication venue: The Journal of Supercomputing.
- Publication status: Journal article, according to search metadata.
- Screening basis: Abstract.
- Screening decision: Include A.
- Sub-tags: A-graph.
- From 2023 onward: Yes.
- Duplicate check: Potential overlap with Q1-R08 and Q1-R09; pending
  confirmation. Basis for the suspected overlap not yet recorded.
- Evidence level: Pending full extraction.

**Inclusion rationale:** The paper proposes GraphSAGE-PPO (GPPO),
integrating graph neural networks into the PPO actor-critic framework
for autonomous network defense against Advanced Persistent Threats.
The authors report experimental evaluation using CybORG.

**Relevance to Aegis:** Directly relevant to GNN-based defensive policy
learning and relational reasoning between network hosts.

**Outstanding verification:**

- Graph representation and node features.
- Observation and action space design.
- Training and evaluation methodology.
- Network sizes and topology families.
- Whether evaluation networks were excluded from training.
- Attacker policies and incident scenarios.
- Baseline algorithms and evaluation metrics.
- Relationship to Q1-R08 and Q1-R09.

**Novelty assessment:** Pending.

##### Q1-R05 — Goel (2023)

- Title: Enhancing Network Resilience Through Machine Learning-Powered Graph Combinatorial Optimization: Applications in Cyber Defense and Information Diffusion.
- Source: https://arxiv.org/abs/2310.10667
- Publication type: Thesis.
- Screening basis: Abstract.
- Screening decision: Include B.
- From 2023 onward: Yes.
- Duplicate check: No duplicate identified.
- Evidence level: Pending light extraction.

**Inclusion rationale:** The thesis investigates graph-based Active
Directory defense using reinforcement learning and evolutionary
diversity optimization to generate edge-blocking defensive plans. The
RL component appears to train attacking policies to inform defensive
optimization.

**Relevance to Aegis:**

- Graph-based defensive optimization.
- Attack graph representations.
- Edge-blocking defensive actions.
- Scalability across large network graphs.

**Classification limitation:** The abstract does not establish that the
defensive policy itself is learned directly through reinforcement
learning. Generalization to unseen graphs is described for a separate
information diffusion task and must not be attributed to the cyber
defense experiments.

**Extraction requirement:** Light extraction. Reconsider Category A if
primary-source evidence establishes direct RL-based defensive
decision-making.

**Novelty assessment:** Pending.

**Provisional counts (before abstract confirmation):**

- Results screened: 20.
- Unique papers: 19 if rank 14 is confirmed as a duplicate of rank 1;
  18 if rank 9 is also confirmed as a version of rank 8.
- A-graph candidates: 11 (ranks 1, 2, 4, 6, 8, 9, 10, 11, 12, 13, 16).
- Unclear: 6 (ranks 5, 7, 15, 17, 19, 20).
- Exclude or probable exclusion: 2 (ranks 3, 18).

**Priority papers for the extraction phase:**

1. King et al. (2025/2026), arXiv:2509.16151 — generalizable graph-based
   RL agents for automated cyber defense. Critical research relevance.
2. Li et al. (2026), ACDZero — graph embeddings and tree-search-based
   defensive policies. High relevance.
3. Xu et al. (2025) — GNN-enhanced RL for network defense. High relevance.
4. Shi et al. (2024/2025) — graph attention networks for autonomous
   defensive policies. High relevance.
5. Wang et al. (2025) — multi-agent graph-based defensive learning in
   dynamic networks. High relevance.

**King et al.: questions for full extraction.** Determine whether the
authors experimentally evaluated generalization across:

- Unseen network sizes.
- Unseen topology families.
- Unseen incident scenarios.
- Different attacker policies.
- Different network instances within the same topology family.

If they already addressed Aegis's proposed research question, the
question will need to be refined.

### Q1 — Abstract-Based Screening Update

#### Q1-R02 — Li et al. (2026)

- Title: ACDZero: Graph-Embedding-Based Tree Search for Mastering Automated Cyber Defense.
- Screening basis: Abstract.
- Screening decision: Include A.
- Sub-tags: A-graph.
- From 2023 onward: Yes.
- Duplicate check: No duplicate identified within the first 20 results.
- Evidence level: Pending full extraction.
- Code: https://github.com/Skylanding/ACDZero

**Inclusion rationale:** The paper combines GNN-based observation
embeddings, learned action priors, policy distillation, and Monte Carlo
Tree Search for autonomous cyber defense in CAGE Challenge 4.

**Outstanding verification:** Exact RL training methodology and whether
evaluation networks and adversary policies were held out during
training.

Do not assign A-general or Level G based solely on the reported
diversity of evaluation environments.

#### Q1-R06 — Jaber et al. (2025)

- Screening decision: Include A.
- Sub-tags: A-graph.
- Screening basis: Abstract.
- From 2023 onward: Yes.
- Duplicate check: No duplicate identified.
- Evidence level: Pending full extraction.

Rationale: The paper combines graph representations of
critical infrastructure networks with reinforcement
learning for adaptive defensive strategy optimization.

Verification required: Identify the actual defensive
action space, RL algorithm, simulation environment,
experimental methodology, and evaluation metrics.

#### Q1-R07 — Radha et al. (2025)

- Screening decision: Unclear.
- Screening basis: Abstract.
- From 2023 onward: Yes.
- Duplicate check: No duplicate identified.
- Evidence level: Pending light extraction.

Rationale: The paper claims adaptive cybersecurity
response using GNNs and RL. However, the reported
evaluation focuses on classification metrics, including
accuracy, precision, recall, and ROC-AUC.

It is unclear whether the RL component selects
operational defensive actions or optimizes threat
classification.

Do not exclude solely because of its FinTech domain
or dataset-based evaluation.

#### Q1-R08 — Shi et al. (2024)

- Screening decision: Include A.
- Sub-tags: A-graph, A-general.
- Screening basis: Abstract.
- From 2023 onward: Yes.
- Duplicate check: Potential overlap with Q1-R09
  and Q1-R04.
- Evidence level: Pending full extraction.

Rationale: The paper proposes Normalized
Graph-Attention PPO (NGA-PPO) for autonomous network
defense and evaluates it using YAWNING-TITAN.

The abstract explicitly discusses robustness and
generalization capabilities as network scenarios
increase in complexity.

Verification required:
- Exact training and evaluation network configurations.
- Whether network sizes were held out.
- Whether topology families were held out.
- Whether attacker policies were held out.
- Relationship to Q1-R09 and Q1-R04.

The generalization claim does not independently
establish Level G.

#### Q1-R09 — Shi et al. (2025)

- Screening decision: Include A.
- Sub-tags: A-graph.
- Screening basis: Abstract.
- From 2023 onward: Yes.
- Duplicate check: Potential extension of Q1-R08;
  relationship to Q1-R04 also requires verification.
- Evidence level: Pending full extraction.

Rationale: The paper integrates Graph Attention
Networks with DQN and PPO to produce GAT-DQN and
GAT-PPO defensive agents evaluated in YAWNING-TITAN.

The abstract reports improved robustness and
performance as scenario complexity increases.

Do not infer held-out generalization from these
claims alone.

The addition of GAT-DQN suggests possible substantive
differences from Q1-R08. Do not automatically merge
the papers based on shared authorship.

#### Q1-R10 — Mou et al. (2026)

- Screening decision: Include B.
- Screening basis: Abstract.
- From 2023 onward: Yes.
- Duplicate check: No duplicate identified.
- Evidence level: Pending light extraction.

Rationale: The paper proposes model-based graph
reinforcement learning for defending electrical
distribution systems against cyber-physical attacks.

Its policy operates in a power-grid control domain,
with evaluation focused on voltage violations,
power losses, and operational resilience.

Relevant adjacent research for graph-based policies,
sample efficiency, and adversarial scenario training.

The abstract claims scalability with network size,
but evaluation across multiple network sizes is
not established.

#### Q1-R11 — Kumar et al. (2026)

- Screening decision: Include A.
- Sub-tags: A-graph.
- Screening basis: Abstract.
- From 2023 onward: Yes.
- Duplicate check: No duplicate identified.
- Evidence level: Pending full extraction.

Rationale: Adaptive NeuroDefense combines GNN-based
attack representations with a DQN counter-agent
that selects countermeasures, including affected-node
isolation and service restoration.

Verification required: Determine whether the
defensive agent was actually implemented and evaluated
in an interactive environment.

Reported detection accuracy and response latency do
not independently establish defensive policy quality.

#### Q1-R12 — Wang et al. (2025)

- Screening decision: Include A.
- Sub-tags: A-graph.
- Screening basis: Abstract and search-result snippet.
- From 2023 onward: Yes.
- Duplicate check: No duplicate identified.
- Evidence level: Pending full extraction.

Rationale: The paper proposes a multi-agent GNN
architecture incorporating mission-phase context
and graph-structured local observations.

Evaluation uses CybORG CAGE Challenge 4, including
dynamic topology transitions and multiple mission
phases.

Verification required:
- Exact reinforcement learning algorithm.
- Training and evaluation separation.
- Whether topology transitions were previously unseen.
- Whether generalization was explicitly evaluated.

Dynamic topology transitions do not independently
establish held-out topology generalization.

#### Q1-R13 — Manohar and Reddy (2026)

- Screening decision: Include A.
- Sub-tags: A-graph.
- Screening basis: Abstract.
- From 2023 onward: Yes.
- Duplicate check: No duplicate identified.
- Evidence level: Pending full extraction.

Rationale: ZT-GNN-MARL combines graph-based threat
representations with multi-agent reinforcement
learning for automated zero-trust policy decisions.

Defensive actions include micro-segmentation,
quarantine, and step-up authentication.

Verification required: Establish whether the MARL
defensive policies were trained and experimentally
evaluated, rather than only the threat detection
component.

The reported classification metrics do not establish
the effectiveness of defensive actions.

#### Q1-R14 — King et al. (2026)

- Screening decision: Duplicate of Q1-R01.
- Screening basis: Author list, title, and abstract.
- From 2023 onward: Yes.
- Duplicate check: Same underlying work strongly
  supported by substantively identical abstracts
  and identical author lists.
- Count as separate unique paper: No.

Rationale: Q1-R14 appears to be the conference
publication of the Q1-R01 preprint.

Retain one unique evidence record for King et al.

- Evidence record (2026-12-10): E02 (§6, §7). Screening disposition unchanged.

Verify publication metadata and version completeness
during extraction. Prefer the most complete version
in accordance with the registered protocol.

#### Q1-R15 — Kiranmai et al. (2025)

- Screening decision: Excluded.
- Exclusion reason: Detection-only RL application.
- Screening basis: Abstract.
- From 2023 onward: Yes.
- Duplicate check: No duplicate identified.
- Evidence level: N/A.

Rationale: The RL component dynamically selects and
weights classifiers to improve ransomware and malware
detection.

The abstract does not establish RL-based selection
of operational network-defense actions.

#### Q1-R16 — Fondo et al. (2026)

- Screening decision: Include A.
- Sub-tags: A-graph.
- Screening basis: Abstract.
- Publication status: Preprint.
- From 2023 onward: Yes.
- Duplicate check: No duplicate identified.
- Evidence level: Pending full extraction.

Rationale: The paper combines GNN-based anomaly
detection, GAN-based polymorphic attack simulation,
and reinforcement learning-based mitigation.

The abstract reports ablation studies involving
the RL mitigation component.

Verification required: Identify the actual mitigation
actions, RL environment, policy training procedure,
and defensive evaluation metrics.

Classification accuracy and F1 scores alone do not
establish effective autonomous defense.

#### Q1-R17 — Addu (2024)

- Screening decision: Unclear.
- Screening basis: Abstract.
- From 2023 onward: Yes.
- Duplicate check: No duplicate identified.
- Evidence level: Pending light extraction.

Rationale: The proposed system uses deep graph
neural networks for adaptive threat detection.

The abstract mentions reinforcement signals and
adversarial feedback but does not establish an
explicit reinforcement learning agent, action space,
reward function, or defensive policy.

Do not treat reinforcement signals alone as evidence
of an RL-based autonomous defender.

#### Q1-R18 — Mitra et al. (2024)

- Screening decision: Excluded.
- Exclusion reason: Secondary literature.
- Screening basis: Abstract.
- From 2023 onward: Yes.
- Duplicate check: No duplicate identified.
- Evidence level: N/A.
- Retain for citation discovery: Yes.

Rationale: The paper reviews GNN applications across
the stages of the Lockheed Martin Cyber Kill Chain
and discusses open research directions.

The supplied abstract does not report an original
RL-based defensive policy experiment.

#### Q1-R19 — Zhang (2026)

- Screening decision: Unclear.
- Screening basis: Abstract.
- From 2023 onward: Yes.
- Duplicate check: No duplicate identified.
- Evidence level: Pending light extraction.

Rationale: The paper proposes a mathematical
framework for dynamic attack graphs, adaptive
threat propagation, defensive optimization, and
recovery-aware stabilization.

The abstract does not establish that the defensive
optimization uses reinforcement learning.

Verify whether an eligible RL component exists.

#### Q1-R20 — Mark (2025)

- Screening decision: Unclear.
- Screening basis: Citation-only search result.
- From 2023 onward: Yes, according to search metadata.
- Duplicate check: No duplicate identified.
- Evidence level: Unverified.

Rationale: The title suggests a combination of
DQN and GNN for network attack prediction.

No primary-source abstract was supplied.

Primary-source retrieval has not been established
as successful or unsuccessful.

Do not classify as Inaccessible until a retrieval
attempt has been made and documented.

### Q1 — Out-of-Scope Material

An AI-generated summary was supplied for the
entity-based reinforcement learning paper by
Symes Thompson et al., appearing at rank 21.

This result is outside the registered Q1 screening
limit of 20 results.

Do not include it in Q1 screening counts or use
the AI-generated summary as primary evidence.

The paper may be screened if encountered through
a subsequent registered search or citation activity.

### Q1 — Updated Disposition Counts

| Disposition | Count |
|---|---:|
| Search results screened | 20 |
| Category A | 10 |
| Category B | 2 |
| Excluded | 3 |
| Unclear | 4 |
| Inaccessible | 0 |
| Duplicate records | 1 |
| Total | 20 |

Unique screened records after current deduplication: 19.

Unique included papers: 12, subject to verification
of remaining potential publication overlaps.

All included papers are dated 2023 or later according
to the supplied publication metadata.

### Q1 — Outstanding Duplicate Checks

- Q1-R01 and Q1-R14: Treat as one underlying work;
  verify preferred publication version.
- Q1-R08 and Q1-R09: Possible conference-to-journal
  extension; compare substantive contributions.
- Q1-R04, Q1-R08, and Q1-R09: Shared author group,
  but different stated architectures or environments.
  Do not merge without evidence.

### Q1 — Extraction Priorities

Highest priority:
- King et al. (Q1-R01/R14).
- Shi et al. (Q1-R08).
- Li et al. (Q1-R02).
- Xu et al. (Q1-R04).
- Shi et al. (Q1-R09).
- Wang et al. (Q1-R12).

These papers appear especially relevant to the
proposed graph-based autonomous cyber defense
and generalization research question.

Priority determines extraction order, not eligibility.

All Category A papers remain subject to the registered
full-extraction requirements.

### Q1 — Saturation Observation

Q1 identified new eligible and potentially relevant
unresolved research.

Saturation contribution: Reset consecutive no-new-
evidence activity counter to zero.

Nyberg et al. (2022) did not appear among the first
20 results.

### Q1 — Outstanding Administrative Fields

- Platform: Google Scholar.
- Query: As registered.
- Actual OR syntax execution: Confirmed; used directly without separate variants.
- Total platform-reported results: Pending.
- Actual working time: Pending.
- Completion timestamp: Pending.

### Q1 — Administrative Corrections

- OR syntax: Confirmed; used directly without separate variants.
- Category A: 10 abstract-screened records (Q1-R02 confirmed from its
  abstract after the disposition counts above were first recorded).
- Category B: 2.
- Excluded: 3.
- Unclear: 4.
- Duplicate: 1.
- Inaccessible: 0.
- Unique screened records: 19.
- Unique included papers: 12, subject to remaining duplicate checks.

### Q1 — Timing Record

- Start: 2026-12-07 19:02:02 EST.
- End: 2026-12-07 19:21:04 EST.
- Elapsed time: 19m 02s.
- Planned duration: 7m.
- Schedule variance: +12m 02s.
- Total platform-reported results: Not yet recorded.
- R20 primary-source retrieval: Unresolved.
- Documentation-only intervals excluded: None identified within
  19:02:02–19:21:04; the full 19m 02s is counted as evidence-collection
  time.
- General discovery remaining at 19:21:04: 86m 11s.
- General discovery cutoff (unchanged): 2026-12-07 20:47:15 EST.
- Hard deadline (unchanged): 2026-12-07 21:02:15 EST.

Q1 abstract screening is complete. Q1 remains administratively open
until the total platform-reported result count and R20 retrieval
status are recorded.

### Q1 — Research Limitations

Screening decisions are based on researcher-supplied
abstracts and search metadata.

Primary-source publication metadata, full methodology,
experimental results, and publication relationships
have not been independently verified.

No evidence levels or research novelty conclusions
are assigned from abstract claims alone.

### Q2 — Search Execution and Screening

#### Search metadata

- Platform: Google Scholar
- Query: (CybORG OR "CAGE challenge" OR "YAWNING-TITAN" OR PrimAITE) (graph OR GNN)
- Year filter: 2019–2026
- Sorting: Relevance
- Boolean syntax: OR used directly
- Total reported results: Approximately 9,900
- Results screened: First 20
- Abstracts examined: 7
- Working time: Pending researcher confirmation

An initial unfiltered search returned approximately 16,900 results. The year filter was subsequently applied before official screening. Only the filtered result set contributes to Q2 disposition counts.

#### Screening decisions

| ID | Authors | Decision | Sub-tag | 2023+ | Duplicate? | Reason |
|---|---|---|---|---|---|---|
| Q2-R01 | King et al. (2025) | Duplicate | N/A | Yes | Q1-R01 | Previously screened |
| Q2-R02 | Li et al. (2026) | Duplicate | N/A | Yes | Q1-R02 | Previously screened |
| Q2-R03 | Kiely et al. (2025) | Unclear | Potential A-graph/A-general | Yes | Pending R06 comparison | MARL benchmark contribution; graph-based defensive policy and generalization evaluation unverified |
| Q2-R04 | Kluge et al. (2026) | Include A | A-graph | Yes | No identified | Inductive GNN-PPO distributed defensive policies under partial observability |
| Q2-R05 | Dahle et al. (2026) | Excluded | N/A | Yes | No identified | Compromised UAV detection; no defensive RL policy indicated |
| Q2-R06 | Kiely et al. (2025) | Unclear | Potential A-graph/A-general | Yes | Probable R03 overlap | Nearly identical abstract; publication relationship requires verification |
| Q2-R07 | Silva (2026) | Include A | A-graph/A-general (provisional) | Yes | No identified | Safety-constrained graph MARL with topology and adaptive adversary stress tests |
| Q2-R08 | King et al. (2026) | Duplicate | N/A | Yes | Q1-R14/R01 | Previously screened publication version |
| Q2-R09 | Wang et al. (2025) | Duplicate | N/A | Yes | Q1-R12 | Previously screened |
| Q2-R10 | Swaby et al. (2024) | Include B | N/A | Yes | No identified | Graph-based adversary modeling and prediction; defensive RL policy not established |
| Q2-R11 | Shi et al. (2024) | Duplicate | N/A | Yes | Q1-R08 | Previously screened |
| Q2-R12 | Chen et al. (2025) | Unclear | Potential A-graph/A-general | Yes | No identified | Unseen topology evaluation reported; explicit RL methodology unverified |
| Q2-R13 | Sandoval et al. (2025) | Include A | A-graph/A-general | Yes | No identified | GAT-based defensive RL evaluated across varying network sizes and unexpected topology changes |
| Q2-R14 | Zeng et al. (2025) | Excluded | N/A | Yes | No identified | News detection |
| Q2-R15 | Zheng et al. (2024) | Excluded | N/A | Yes | No identified | Robotic navigation |
| Q2-R16 | Mencattini et al. (2025) | Excluded | N/A | Yes | No identified | Biomedical research |
| Q2-R17 | Ye et al. (2024) | Excluded | N/A | Yes | No identified | EEG emotion recognition |
| Q2-R18 | Wang et al. (2024) | Excluded | N/A | Yes | No identified | Skeleton-based interaction recognition |
| Q2-R19 | Wang et al. (2026) | Excluded | N/A | Yes | No identified | Neuroscience |
| Q2-R20 | Xie et al. (2026) | Excluded | N/A | Yes | No identified | Medical image segmentation |

#### Disposition counts

- Records screened: 20
- Confirmed duplicates: 5
- Included Category A: 3
- Included Category B: 1
- Unclear: 3
- Inaccessible: 0
- Excluded: 8
- New nonduplicate records: 15
- New included records: 4
- Potential additional duplication: Q2-R03 and Q2-R06
- Saturation contribution: Reset consecutive no-new-evidence count to zero.

Counts are record-level and provisional until the Kiely publication relationship is resolved.

#### Newly included papers

##### Q2-R04 — Kluge et al. (2026)

Title: Inductive Graph-Based Multi-Agent Reinforcement Learning for Autonomous Cyber Defense

- Category: A-graph
- Evidence basis: Author abstract supplied by researcher
- Formulation: Dec-POMDP
- Method: GNN-based multi-agent PPO
- Baseline: Expert-informed heuristic defensive policy
- Explainability: Reward decomposition and action distribution analysis
- Reported result: Performance comparable to benchmark solutions
- Reported limitation: Reward misalignment favors reactive connectivity control over proactive situational awareness
- Held-out generalization: Unverified
- Evidence level: Pending full extraction
- Extraction priority: High

##### Q2-R07 — Silva (2026)

Title: Safety-Contract Graph Multi-Agent Reinforcement Learning for Autonomous Network Security Response

Source: https://arxiv.org/abs/2606.13832

- Publication status: Preprint
- Category: A-graph; provisional A-general
- Evidence basis: Author abstract supplied by researcher
- Environment: CAGE Challenge 4
- Methods: ACD3-GAT and C-MAPPO-GAT
- Baselines: IPPO and MAPPO-GAT
- Constraints: Recovery time, false-positive response and firewall disruption
- Evaluation: Three 200-episode seeds per method
- Downtime budget: 50
- MAPPO-GAT: 100% violation rate; mean downtime cost 355.4
- C-MAPPO-GAT: 0.3% violation rate; mean downtime cost 15.5
- ACD3-GAT: 13.8% violation rate; mean downtime cost 48.2
- Topology-seed and adaptive Red-process stress tests reported
- Held-out sizes, topology families and attacker policies: Unverified
- Evidence level: Pending full extraction
- Extraction priority: High

##### Q2-R10 — Swaby et al. (2024)

Title: Machine Theory of Mind for Autonomous Cyber-Defence

- Category: B
- Evidence basis: Author abstract supplied by researcher
- Method: Graph-In, Graph-Out Theory of Mind (GIGO-ToM)
- Baseline: Graph-In, Dense-Out Theory of Mind (GIDO-ToM)
- Objective: Predict adversarial goals and attack trajectories
- Metric: Network Transport Distance (NTD)
- Reported generalization: Prediction of unseen adversarial agents across network topologies
- Direct defensive RL decision-making: Not established
- Evidence level: Pending light extraction
- Extraction priority: Medium

##### Q2-R13 — Sandoval et al. (2025)

Title: An Attentive Graph Agent for Topology-Adaptive Cyber Defence

- Category: A-graph and A-general
- Evidence basis: Author abstract supplied by researcher
- Environment: Customized CybORG
- Representation: Directed graph with node, edge and global features
- Method: GAT integrated with policy gradient methods
- Comparisons: Flattened alternatives and configuration-specific trained policies
- Reported results: Comparable performance across varying network sizes within the same structural distribution
- Unexpected topology changes: Explicitly evaluated
- Held-out network sizes: Training/evaluation separation requires verification
- Unseen topology families: Unverified
- Unseen attacker policies: Unverified
- Zero-shot transfer: Unverified
- Evidence level: Pending full extraction
- Extraction priority: Very high
- Full-text status (2026-12-10): Full text examined (arXiv v3). See §6, E03, and §7 row E03. The abstract-level fields above are retained as recorded.

#### Unresolved evidence

Q2-R12 — Chen et al. (2025)

Title: Topology-Adaptive Network Defense Leveraging Graph Attention Network v2 and Multi-Task Learning: A Generalization Approach

- Method: GATv2-MTL
- Environment: CybORG
- Training: Cross-scenario multi-task learning across multiple topologies
- Baseline: MPNN
- Reported improvement in mean average reward: 35.3%
- Reported improvement in average Perfect Episode Rate: 58.3%
- Evaluation across unseen network structures explicitly reported
- Explicit RL algorithm and training methodology remain unverified
- Unseen topology families and attacker policies remain unverified
- Retain as potentially conflicting unresolved evidence
- Extraction priority: Very high
- Full-text status (2026-12-10): Full text examined; reclassified Unclear → Include A. See §5 Post-Screening Reclassifications and §6 E04. The abstract-level fields above are retained as recorded.

Q2-R03 and Q2-R06 — Kiely et al. (2025)

- Both publications introduce CAGE Challenge 4 as a MARL environment for enterprise network defense.
- Their abstracts are nearly identical.
- Search snippets indicate graph-based observations and graph-edit actions.
- The relationship between the publications remains unverified.
- Do not count them as two independent research contributions.
- Do not confirm duplication without sufficient publication-level evidence.
- Graph-based defensive policy implementation and held-out generalization remain unverified.

#### Research implications

The Q2 results identify additional prior work potentially overlapping with Aegis.

Sandoval et al. report generalization across varying network sizes within a consistent structural distribution.

Chen et al. report evaluation across unseen network structures, but their RL methodology and precise evaluation protocol require verification.

Kluge et al. investigate inductive graph-based MARL, while Silva investigates safety-constrained graph MARL under topology and adversarial stress tests.

No research gap or novelty claim is established at this stage.

All reported findings are abstract-level evidence supplied by the researcher and have not undergone independent full-text verification.

#### Outstanding actions

- [x] Record Q2 completion timestamp and working time.
- [ ] Resolve the relationship between Q2-R03 and Q2-R06.
- [ ] Verify Chen et al.'s RL methodology.
- [ ] Extract Sandoval et al.'s training and evaluation protocol.
- [ ] Verify Kluge et al.'s generalization experiments.
- [ ] Verify Silva's topology and adversarial stress-test separation.
- [ ] Complete Q3–Q6.
- [ ] Complete mandatory forward citation tracking.
- [ ] Complete candidate-gap falsification searches.

Do not assign final evidence levels or declare novelty based on abstract screening.

#### Q2 — Timing and status

- Start: 2026-12-08 17:13:17 EST.
- Completion: 2026-12-08 17:37:00 EST (minute-level precision).
- Working time: 23m 43s.
- Q2 screening: **Complete.** Outstanding verification requirements
  above are retained.

### Q3 — Search Execution and Screening

#### Search metadata

- Platform: Google Scholar
- Query: "reinforcement learning" ("cyber defense" OR "cyber defence") (generalization OR generalisation)
- Year filter: 2019–2026
- Sorting: Relevance
- Reported results: Approximately 3,000
- Search response time: 0.07 seconds
- Records screened: First 20
- Abstracts examined: 5
- Session start: 2026-12-10 19:07:27 EST
- Completion: 2026-12-10 19:17:00 EST
- Working time charged: 9m 33s

#### Screening decisions

| ID | Authors | Decision | Sub-tag | 2023+ | Duplicate? | Reason | Basis |
|---|---|---|---|---|---|---|---|
| Q3-R01 | Symes Thompson et al. (2023) | Include A | A-general | Yes | No identified | Entity-based Transformer RL with zero-shot transfer to unseen network sizes | Abstract |
| Q3-R02 | King et al. (2025) | Duplicate | N/A | Yes | Q1-R01 | Previously screened | Metadata |
| Q3-R03 | Terranova et al. (2024) | Unclear | Potential B | Yes | No identified | Offensive RL attack-path prediction; abstract not examined | Snippet |
| Q3-R04 | Farooq & Kunz (2025) | Include A | A-general | Yes | No identified | Hybrid RL/SL defense across network topologies and adversarial strategies | Abstract |
| Q3-R05 | Palmer et al. (2023) | Duplicate | N/A | Yes | Q1-R03 | Previously screened | Metadata |
| Q3-R06 | Farooq (2025) | Unclear | Potential A-general | Yes | Possible R04 overlap | Hybrid RL/SL; publication relationship and evaluation unverified | Snippet |
| Q3-R07 | Dudman & Bull (2025) | Include A | A-graph, A-general | Yes | No identified | Heterogeneous GNN-PPO with transfer across network segments | Abstract |
| Q3-R08 | Shi et al. (2024) | Duplicate | N/A | Yes | Q1-R08 | Previously screened | Metadata |
| Q3-R09 | Abbas & Asghar (2025) | Unclear | Potential A-general | Yes | No identified | Adaptive defensive RL; evaluation unverified | Snippet |
| Q3-R10 | Sylvester & de Lemos (2025) | Unclear | Potential A-general | Yes | No identified | Generic defensive policy knowledge retention | Snippet |
| Q3-R11 | Wang et al. (2022) | Unclear | N/A | No | No identified | Potential secondary research | Snippet |
| Q3-R12 | King et al. (2026) | Duplicate | N/A | Yes | Q1-R14/R01 | Previously screened | Metadata |
| Q3-R13 | Thomas et al. (2026) | Include A | A-general | Yes | No identified | Zero-shot MARL transfer to larger networks | Abstract |
| Q3-R14 | Chunchure et al. | Unclear | Potential A-general | Unverified | No identified | Meta-RL defense against adaptive malware | Snippet |
| Q3-R15 | Bates et al. (2026) | Unclear | Potential A | Yes | No identified | Defensive RL evaluation methodology | Snippet |
| Q3-R16 | Goswami et al. (2026) | Unclear | Potential A-general | Yes | No identified | Federated defensive RL; generalization experiments unverified | Snippet |
| Q3-R17 | Bates et al. | Unclear | Potential A | Unverified | Probable R15 duplicate | Publication relationship unverified | Metadata |
| Q3-R18 | Nagalla | Unclear | N/A | Unverified | No identified | Book chapter; original research unverified | Snippet |
| Q3-R19 | Keller (2025) | Unclear | Potential A | Yes | No identified | Citation-only record | Title |
| Q3-R20 | Collyer et al. (2022) | Include A (provisional) | A-graph, A-general | No | No identified | Graph-embedded observations evaluated in randomized defense simulations; RL methodology requires verification | Abstract |

#### Disposition counts

- Records screened: 20
- Confirmed duplicates: 4
- Included Category A: 5 (including provisional R20)
- Included Category B: 0
- Unclear: 11
- Inaccessible: 0
- Excluded: 0
- New nonduplicate records: 16
- Possible additional duplication: R04/R06 and R15/R17
- Saturation contribution: Reset to zero

Counts are record-level and provisional.

#### Newly included papers

##### Q3-R01 — Symes Thompson et al. (2023)

Title: Entity-based Reinforcement Learning for Autonomous Cyber Defence

- Category: A-general
- Environment: YAWNING-TITAN
- Method: Entity-based RL with Transformer policy
- Observation/action spaces: Discrete entities
- Baseline: Fixed-input MLP
- Reported results: Improved fixed-network performance and zero-shot generalization to unseen network sizes
- Held-out topology families and attacker policies: Unverified
- Explicit graph architecture: Not established
- Evidence level: Pending full extraction
- Priority: Very high
- Full-text status (2026-12-14): AI-assisted findings entered as E07 (§6, §7); published version dated 2024; independent researcher verification not confirmed. Linked duplicates: Q4-R01, Q6-R05, FC2-R12. Screening fields above are retained as recorded.

##### Q3-R04 — Farooq & Kunz (2025)

Title: Combining Supervised and Reinforcement Learning to Build a Generic Defensive Cyber Agent

- Category: A-general
- Method: Hybrid RL and supervised learning
- Training: Specialized RL defenders followed by supervised training of a generic defender
- Representation: Variational autoencoder
- Reported results: Generalization across network topologies and adversarial strategies
- Exact held-out evaluation dimensions: Unverified
- Evidence level: Pending full extraction
- Priority: High

##### Q3-R07 — Dudman & Bull (2025)

Title: Towards a Generalisable Cyber Defence Agent for Real-World Computer Networks

Source: https://arxiv.org/abs/2511.09114

- Category: A-graph, A-general
- Environment: CybORG CAGE Challenge 4
- Method: TERLA
- Architecture: Heterogeneous GNN with PPO
- Representation: Fixed-size latent network embedding
- Actions: Reduced fixed-size semantic action space
- Baseline: Vanilla PPO
- Reported results: Retained defensive performance and improved action efficiency
- Transfer across network segments of differing sizes and topologies without retraining: Reported
- Exact held-out training/evaluation separation: Unverified
- Evidence level: Pending full extraction
- Priority: Very high

##### Q3-R13 — Thomas et al. (2026)

Title: Multi-Agent Reinforcement Learning for Cyber Defence Transferability and Scalability

- Category: A-general
- Method: Multi-agent reinforcement learning
- Training: Machine-level defensive subtasks
- Transfer: Remapping trained local agents to larger networks
- Reported results: Zero-shot transfer and robustness to network activity, attack scenarios and network scale
- Held-out topology families and attacker policies: Unverified
- Evidence level: Pending full extraction
- Priority: High

##### Q3-R20 — Collyer et al. (2022)

Title: ACD-G: Enhancing Autonomous Cyber Defense Agent Generalization Through Graph Embedded Network Representation

- Category: Provisional A-graph, A-general
- Initially discovered as a citation-only record; abstract subsequently obtained by researcher
- Method: Graph-embedded network observations
- Baseline: Agent without graph-embedded observations
- Evaluation: Randomized cyber defense simulations
- Reported finding: Graph embedding effectiveness depends on graph complexity, including node and edge counts
- RL algorithm and methodology: Unverified
- Held-out evaluation dimensions: Unverified
- Evidence level: Pending full extraction
- Priority: Very high

All five entries are based on researcher-supplied abstracts. No independent full-text verification or final evidence-level assignment has occurred.

#### Research implications

Q3 identifies prior work addressing graph-based defensive generalization, size-independent policies, zero-shot network-size transfer and topology adaptation.

Broad novelty claims concerning these capabilities are unsupported.

Unexamined potentially eligible papers remain unresolved because of the research time constraint. They must not be treated as excluded or as evidence that a research gap exists.

#### Research clock after Q3

- Completion: 2026-12-10 19:17:00 EST
- Cumulative consumed: 82m 05s
- General discovery remaining: 52m 55s
- Protected falsification reserve: 15m
- Total remaining: 67m 55s
- Discovery cutoff: 20:09:55 EST
- Hard deadline: 20:24:55 EST

Clock accounting assumes continuous research activity since resume and minute-level completion timestamp precision.

#### Q3 — Status

- Q3 screening pass: **Complete.** Unresolved evidence is retained.
- Next activity: Q4, ready to begin.

### Q4 — Search Execution and Screening

#### Search metadata

- Platform: Google Scholar
- Query: "reinforcement learning" ("cyber defense" OR "cyber defence") "network topology"
- Year filter: 2019–2026
- Sorting: Relevance
- Reported results: Approximately 1,210
- Search response time: 0.06 seconds
- Records screened: First 20
- Abstracts examined: 3
- Working interval: 2026-12-10 19:17:00–19:22:00 EST
- Working time charged: 5m

#### Screening decisions

| ID | Authors | Decision | Sub-tag | 2023+ | Duplicate? | Reason | Basis |
|---|---|---|---|---|---|---|---|
| Q4-R01 | Symes Thompson et al. (2023) | Duplicate | N/A | Yes | Q3-R01 | Previously screened | Metadata |
| Q4-R02 | Farooq (2025) | Include A | A-general | Yes | No identified | RL-XGBoost and RL-Transformer evaluated across adversaries and topology modifications | Abstract |
| Q4-R03 | King et al. (2025) | Duplicate | N/A | Yes | Q1-R01 | Previously screened | Metadata |
| Q4-R04 | Dudman & Bull (2025) | Duplicate | N/A | Yes | Q3-R07 | Previously screened | Metadata |
| Q4-R05 | Sandoval et al. (2025) | Duplicate | N/A | Yes | Q2-R13 | Previously screened | Metadata |
| Q4-R06 | Shi et al. (2025) | Duplicate | N/A | Yes | Q1-R09 | Previously screened | Metadata |
| Q4-R07 | Ramamurthy & Dhir (2025) | Include A | A-general | Yes | No identified | Generalizable defensive policies across dynamic network environments | Abstract |
| Q4-R08 | O'Driscoll et al. (2025) | Unclear | Potential A | Yes | No identified | Multi-objective defensive RL; generalization evaluation unverified | Snippet |
| Q4-R09 | Abbas & Asghar (2025) | Duplicate | N/A | Yes | Q3-R09 | Previously screened; original disposition remains unresolved | Metadata |
| Q4-R10 | Shi et al. (2024) | Duplicate | N/A | Yes | Q1-R08 | Previously screened | Metadata |
| Q4-R11 | Wang et al. (2022) | Duplicate | N/A | No | Q3-R11 | Previously screened; original disposition remains unresolved | Metadata |
| Q4-R12 | Palmer et al. (2023) | Duplicate | N/A | Yes | Q1-R03 | Previously excluded secondary research | Metadata |
| Q4-R13 | Algikar et al. (2026) | Unclear | Potential B | Yes | No identified | Topology-agnostic defense for virtual power plants | Snippet |
| Q4-R14 | Singh et al. (2024) | Include A | A-general | Yes | No identified | Hierarchical multi-agent PPO with transferable defensive sub-policies | Abstract |
| Q4-R15 | Nagalla | Duplicate | N/A | Unverified | Q3-R18 | Previously screened; original disposition remains unresolved | Metadata |
| Q4-R16 | Subramanian & Martin (2026) | Unclear | Potential A | Yes | No identified | Defensive DRL and network representations; methodology unverified | Snippet |
| Q4-R17 | Bates et al. (2026) | Duplicate | N/A | Yes | Q3-R15 | Previously screened; original disposition remains unresolved | Metadata |
| Q4-R18 | Borchjes (2024) | Unclear | Potential A | Yes | Possible R19 overlap | Adversarial DRL defense in software-defined networks | Snippet |
| Q4-R19 | Borchjes et al. (2023) | Unclear | Potential A | Yes | Possible R18 overlap | Defensive DRL in software-defined networks; publication relationship unverified | Snippet |
| Q4-R20 | Khan (2026) | Unclear | N/A | Yes | No identified | Probable secondary research; exclusion not yet verified | Snippet |

Evidence link (2026-12-14): Q4-R01 → E07 (§6, §7). Disposition unchanged.

#### Disposition counts

- Records screened: 20
- Confirmed duplicates: 11
- Included Category A: 3
- Included Category B: 0
- Unclear: 6
- Inaccessible: 0
- Excluded: 0
- New nonduplicate records: 9
- Possible additional duplication: R18/R19
- Saturation contribution: Reset to zero

Counts remain provisional pending publication relationship verification.

#### Newly included papers

##### Q4-R02 — Farooq (2025)

Title: Robust Defensive Cyber Agent for Multi-Adversary Defense

- Category: A-general
- Evidence basis: Researcher-supplied author abstract
- Method: Reinforcement learning integrated with XGBoost and Transformer architectures
- Architectures: RL-XGBoost and RL-Transformer (RL-BERT)
- Baselines: Specialized defensive agents and hierarchical generic agents
- Evaluation: Varied adversarial strategies, network configurations, topology modifications and attacker entry points
- Reported results: Improved defensive accuracy, efficiency and performance consistency
- Reported finding: RL-BERT demonstrates robustness to altered attacker entry points
- Graph-based architecture: Not established
- Held-out network sizes: Unverified
- Held-out topology families: Unverified
- Held-out attacker policies: Unverified
- Zero-shot transfer: Unverified
- Evidence level: Pending full extraction
- Extraction priority: High

##### Q4-R07 — Ramamurthy & Dhir (2025)

Title: General Autonomous Cybersecurity Defense: Learning Robust Policies for Dynamic Topologies and Diverse Attackers

Source: https://arxiv.org/abs/2506.22706

- Publication status: Preprint
- Category: A-general
- Evidence basis: Researcher-supplied author abstract
- Research problem: Overfitting to static network topologies and stationary network dynamics
- Proposed direction: General autonomous cybersecurity defense (GACD)
- Objective: Learn generalizable defensive policies across dynamic network environments
- Graph-based architecture: Unverified
- RL algorithm: Unverified
- Experimental methodology and results: Unverified
- Held-out network sizes: Unverified
- Held-out topology families: Unverified
- Held-out attacker policies: Unverified
- Evidence level: Pending full extraction
- Extraction priority: Very high

The abstract establishes research relevance but does not establish successful experimental generalization.

##### Q4-R14 — Singh et al. (2024)

Title: Hierarchical Multi-Agent Reinforcement Learning for Cyber Network Defense

- Category: A-general
- Evidence basis: Researcher-supplied author abstract
- Environment: CybORG CAGE Challenge 4
- Method: Hierarchical multi-agent PPO
- Architecture: Specialized defensive sub-policies coordinated by a master policy
- Defensive subtasks: Network investigation and host recovery
- Transfer mechanism: Fine-tuning and reuse of trained sub-policies
- Observability: Partial observability addressed
- Evaluation: Multiple baselines and adversaries
- Metrics: Convergence speed, episodic return, fraction of clean machines, precision and false positives
- Reported results: Improved performance across evaluated metrics
- Zero-shot transfer: Not established
- Held-out network sizes: Unverified
- Held-out topology families: Unverified
- Held-out attacker policies: Unverified
- Graph-based architecture: Not established
- Evidence level: Pending full extraction
- Extraction priority: High

#### Research implications

Q4 identifies additional prior work addressing dynamic network environments, adversarial diversity and transferable defensive policies.

Distinguish between:

- Zero-shot transfer
- Transfer requiring fine-tuning
- Robustness to within-episode topology changes
- Generalization to held-out network configurations
- Generalization to held-out attacker policies

These are not interchangeable experimental claims.

Candidate research direction:

Investigate whether reviewed graph-based defensive RL approaches jointly evaluate generalization across unseen network sizes, topology families and attacker policies under a controlled experimental protocol.

This remains a candidate direction, not an established research gap. Full-text extraction and targeted falsification are required.

All new inclusion decisions are abstract-based. No independent full-text verification or final evidence-level assignment has occurred.

#### Research clock after Q4

- Completion: 2026-12-10 19:22:00 EST
- Q4 working time: 5m
- Cumulative consumed: 87m 05s
- General discovery remaining: 47m 55s
- Protected falsification reserve: 15m
- Total remaining: 62m 55s
- Discovery cutoff: 20:09:55 EST
- Hard deadline: 20:24:55 EST

Clock accounting assumes continuous research activity and minute-level timestamp precision.

#### Q4 — Status

- Q4 screening pass: **Complete.** Unresolved evidence is retained.
- Next activity: Q5, ready to begin.

### Unresolved Evidence Register (cumulative, after Q4)

Compiled 2026-12-10 from the Q1–Q4 screening records. No disposition
below has been changed by this register.

#### Unclear or unretrieved records (24)

| Source | Records | Count |
|---|---|---:|
| Q1 | R07 Radha; R17 Addu; R19 Zhang; R20 Mark (primary-source retrieval unresolved) | 4 |
| Q2 | R03 and R06 Kiely; R12 Chen | 3 |
| Q3 | R03 Terranova; R06 Farooq; R09 Abbas & Asghar; R10 Sylvester & de Lemos; R11 Wang; R14 Chunchure; R15 Bates; R16 Goswami; R17 Bates; R18 Nagalla; R19 Keller | 11 |
| Q4 | R08 O'Driscoll; R13 Algikar; R16 Subramanian & Martin; R18 Borchjes; R19 Borchjes; R20 Khan | 6 |
| **Total** | | **24** |

#### Unresolved publication relationships

- Q1-R01 / Q1-R14 (King et al.): treated as one work; preferred version unverified.
- Q1-R08 / Q1-R09 (Shi et al.): possible conference-to-journal extension.
- Q1-R04 / Q1-R08 / Q1-R09: shared author group; do not merge without evidence.
- Q2-R03 / Q2-R06 (Kiely et al.): nearly identical abstracts.
- Q3-R04 / Q3-R06 (Farooq): possible overlap.
- Q3-R15 / Q3-R17 (Bates et al.): probable duplicate.
- Q4-R18 / Q4-R19 (Borchjes): possible overlap.

#### Other outstanding verification

- Q1 total platform-reported result count: not recorded.
- Chen et al. (Q2-R12) RL methodology: unverified.

Unresolved records must not be treated as excluded or as evidence that
a research gap exists (§2.13.2).

### Q5 — Search Execution and Screening

#### Search metadata

- Platform: Google Scholar
- Query: ("graph neural network" OR GNN) "reinforcement learning" cybersecurity (generalization OR generalisation)
- Year filter: 2023–2026
- Sorting: Relevance
- Reported results: Approximately 5,060
- Search response time: 0.32 seconds
- Records screened: First 20
- Relevant abstracts examined: 2
- Additional abstract supplied but mismatched to target publication: 1
- Working interval: 2026-12-10 19:22:00–19:28:00 EST
- Working time charged: 6m

#### Screening decisions

| ID | Authors | Decision | Sub-tag | Duplicate? | Reason | Basis |
|---|---|---|---|---|---|---|
| Q5-R01 | Doremure Gamage et al. (2025) | Exclude | N/A | No identified | Systematic literature review | Title |
| Q5-R02 | King et al. (2025) | Duplicate | N/A | Q1-R01 | Previously screened | Metadata |
| Q5-R03 | Xu et al. (2025) | Duplicate | N/A | Q1-R04 | Previously screened | Metadata |
| Q5-R04 | Kumar (2025) | Unclear | N/A | No identified | Intrusion detection focus; probable exclusion | Snippet |
| Q5-R05 | Shi et al. (2024) | Duplicate | N/A | Q1-R08 | Previously screened | Metadata |
| Q5-R06 | Moulood & Farman (2026) | Unclear | N/A | No identified | Intrusion detection; probable exclusion | Snippet |
| Q5-R07 | Chavali (2026) | Include A | A-graph, A-general | No identified | Proposed GNN-RL mitigation framework with topology-shift evaluation protocol but no completed experiments established | Abstract |
| Q5-R08 | Gohil et al. (2024) | Unclear | Potential B | No identified | Offensive RL against hardware-security GNNs | Snippet |
| Q5-R09 | Radha et al. (2025) | Duplicate | N/A | Q1-R07 | Previously screened; original disposition unresolved | Metadata |
| Q5-R10 | Alkorani et al. (2025) | Unclear | N/A | No identified | DDoS detection; probable exclusion | Snippet |
| Q5-R11 | King et al. (2026) | Duplicate | N/A | Q1-R14/R01 | Previously screened | Metadata |
| Q5-R12 | Kraust & Mottok (2026) | Unclear | Potential B | No identified | Supplied abstract does not match target publication | Title/snippet |
| Q5-R13 | Zhang & Liu (2025) | Unclear | Potential B | No identified | Adversarial evasion of graph-based malware detection | Snippet |
| Q5-R14 | Kashikar (2024) | Unclear | N/A | No identified | Cybersecurity application insufficiently established | Snippet |
| Q5-R15 | Mitra et al. (2024) | Duplicate | N/A | Q1-R18 | Previously excluded secondary research | Metadata |
| Q5-R16 | Williams (2026) | Unclear | Potential A or B | No identified | Graph-based RL dissertation; cybersecurity task unspecified in abstract | Abstract |
| Q5-R17 | Sibiya & Nleya (2026) | Unclear | Potential B | No identified | Security-aware resource allocation; defensive RL role unverified | Snippet |
| Q5-R18 | Mark (2025) | Duplicate | N/A | Q1-R20 | Previously screened citation-only record | Metadata |
| Q5-R19 | Munikoti et al. (2023) | Exclude | N/A | No identified | Comprehensive review | Title |
| Q5-R20 | Banerjee et al. (2026) | Unclear | N/A | No identified | Direct cybersecurity relevance unverified | Snippet |

#### Disposition counts

- Records screened: 20
- Confirmed duplicates: 7
- Included Category A: 1
- Included Category B: 0
- Unclear: 10
- Inaccessible: 0
- Excluded: 2
- New nonduplicate records: 13
- Saturation contribution: Reset to zero

#### Newly included paper

##### Q5-R07 — Chavali (2026)

Title: AI-Driven Explainable Graph Neural Network–Reinforcement Learning Framework for Zero-Day Attack Detection and Autonomous Mitigation in Software-Defined Networks

- Category: A-graph, A-general
- Evidence basis: Researcher-supplied author abstract
- Proposed framework: XGNN-RL-ZD
- Environment: Software-defined networks
- Representation: Dynamic attributed graph containing hosts, switches, controllers, flows and communication relationships
- Architecture: GNN, temporal representation module, explainability layer and safety-constrained RL
- Proposed defensive actions: Rate limiting, selective blocking, quarantine, rerouting and alert escalation
- Proposed evaluation: Unseen attack families, temporal shifts and topology shifts
- Proposed operational metrics: Detection latency, mitigation latency, mitigation success, service disruption and computational/communication overhead
- Completed experiments: Not established
- Numerical results: Explicitly absent according to the supplied abstract
- Evidence level: P (proposed), based on available abstract evidence
- Full-text verification: Pending
- Extraction priority: Medium

Author statement:

"Numerical results in this manuscript are deliberately not fabricated; placeholder tables and figures must be populated with measurements from actual experiments before submission."

Interpretation:

The paper proposes an architecture and evaluation protocol relevant to Aegis. It cannot currently be credited with implemented, trained or experimentally validated defensive generalization.

Do not infer research misconduct from the absence of experimental results.

The supplied text also contains an apparently unrelated passage about SDN software maintainability. Its relationship to the target publication is unverified. Do not attribute that passage to the target framework.

#### Priority unresolved records

##### Q5-R16 — Williams (2026)

Title: Graph-ReCoN: A Graph-Based Framework for Induced Relational Context in Model-Free Reinforcement Learning

- Publication type: Dissertation
- Category: Unclear; potential A or B
- Evidence basis: Researcher-supplied author abstract
- Framework: Graph-ReCoN
- Method: Online relational state representation learning for model-free RL
- Components: Experience graph, GNN and two auxiliary losses
- Reported results: Improved sample efficiency, training stability, generalization and interpretability across multiple environments and algorithms
- Cybersecurity evaluation: Reported in Part II
- Specific cybersecurity environment: Unverified
- Autonomous defensive RL task: Unverified
- Cybersecurity-specific held-out generalization: Unverified
- Evidence level for autonomous cyber defense: Pending
- Extraction priority: High

The experience graph must not be conflated with a graph representing computer network topology.

Retain in the unresolved evidence register because its cybersecurity experiments may overlap with Aegis.

##### Q5-R12 — Kraust & Mottok (2026)

Title: Topology-Aware State Abstraction with GNNs for Generalizable RL in Automated Network Penetration Testing

- Category: Unclear; potential B
- Evidence basis: Search title and snippet
- Retrieval issue: Supplied abstract describes tangle-core abstraction, overlapping abstract MDPs, mazes and MiniGrid rather than the target penetration-testing publication
- Target abstract: Not verified
- Evidence level: Pending
- Extraction priority: Medium

Do not attribute the supplied tangle-core methodology or experimental results to Kraust & Mottok.

Do not classify the target publication as inaccessible because a failed retrieval has not been established.

#### Research implications

Q5 identifies a proposed GNN-RL defensive mitigation framework that explicitly considers unseen attack families and topology shifts.

This establishes overlap at the research proposal level, not experimental validation.

Graph-ReCoN remains potentially relevant, but its cybersecurity task and evaluation design require verification.

No new experimentally verified generalization claims were established during Q5.

#### Research clock after Q5

- Completion: 2026-12-10 19:28:00 EST
- Q5 working time: 6m
- Cumulative consumed: 93m 05s
- General discovery remaining: 41m 55s
- Protected falsification reserve: 15m
- Total remaining: 56m 55s
- Discovery cutoff: 20:09:55 EST
- Hard deadline: 20:24:55 EST

Clock accounting assumes continuous research activity and minute-level timestamp precision.

#### Unresolved Evidence Register — additions after Q5

Additions to the cumulative register recorded after Q4. Earlier entries
are unchanged.

| Source | Records | Count |
|---|---|---:|
| Q5 | R04 Kumar; R06 Moulood & Farman; R08 Gohil; R10 Alkorani; R12 Kraust & Mottok (target abstract not verified); R13 Zhang & Liu; R14 Kashikar; R16 Williams (priority); R17 Sibiya & Nleya; R20 Banerjee | 10 |
| **Cumulative total (Q1–Q5)** | | **34** |

Q5-R09 (Radha, Q1-R07) and Q5-R18 (Mark, Q1-R20) are duplicates of
records already in the register and are not counted again.

#### Q5 — Status

- Q5 screening pass: **Complete.** Unresolved evidence is retained.
- Next activity: Q6, ready to begin.

### Q6 — Search Execution and Screening

#### Search metadata

- Platform: Google Scholar
- Query: "reinforcement learning" ("autonomous cyber operations" OR "network defense" OR "network defence") (GNN OR "graph neural" OR "attack graph")
- Year filter: 2023–2026
- Sorting: Relevance
- Reported results: Approximately 650
- Search response time: 0.33 seconds
- Records screened: First 20
- Abstracts examined: 2, including one requiring publication identity verification
- Additional AI-generated summary supplied: 1; not accepted as primary evidence
- Working interval: 2026-12-10 19:28:00–19:31:00 EST
- Working time charged: 3m

#### Screening decisions

| ID | Authors | Decision | Sub-tag | Duplicate? | Reason | Basis |
|---|---|---|---|---|---|---|
| Q6-R01 | Li et al. (2025) | Unclear | Potential A-graph or B | No identified | GNN-DRL framework with IoT traffic case study; sequential defensive actions unverified | Abstract |
| Q6-R02 | King et al. (2025) | Duplicate | N/A | Q1-R01 | Previously screened | Metadata |
| Q6-R03 | Li et al. (2026) | Duplicate | N/A | Q1-R02 | Previously screened | Metadata |
| Q6-R04 | Campbell et al. (2024) | Unclear | Potential A-general | No identified | Scalable autonomous network defense; original methodology unverified | Snippet |
| Q6-R05 | Symes Thompson et al. (2023) | Duplicate | N/A | Q3-R01 | Previously screened | Metadata |
| Q6-R06 | Le et al. (2023) | Unclear | Potential A-graph | No identified | Attack graph-based defensive RL; primary abstract not verified | Title/snippet |
| Q6-R07 | Xu et al. (2025) | Duplicate | N/A | Q1-R04 | Previously screened | Metadata |
| Q6-R08 | Palmer et al. (2023) | Duplicate | N/A | Q1-R03 | Previously excluded secondary research | Metadata |
| Q6-R09 | Miles et al. (2024) | Unclear | Potential A-graph | No identified | Defensive RL and heterogeneous GNNs; experimental methodology unverified | Snippet |
| Q6-R10 | Jankowski (2026) | Unclear | Potential A-graph, A-general | No identified | Supplied simulator abstract does not establish temporal GNN implementation or publication identity | Abstract/snippet |
| Q6-R11 | Shi et al. (2024) | Duplicate | N/A | Q1-R08 | Previously screened | Metadata |
| Q6-R12 | Shi et al. (2025) | Duplicate | N/A | Q1-R09 | Previously screened | Metadata |
| Q6-R13 | Kumar et al. (2026) | Duplicate | N/A | Q1-R11 | Previously screened | Metadata |
| Q6-R14 | Doremure Gamage et al. (2025) | Duplicate | N/A | Q5-R01 | Previously excluded systematic review | Metadata |
| Q6-R15 | King et al. (2026) | Duplicate | N/A | Q1-R14/R01 | Previously screened | Metadata |
| Q6-R16 | Chavali (2026) | Duplicate | N/A | Q5-R07 | Previously screened proposed framework | Metadata |
| Q6-R17 | Wang et al. (2025) | Duplicate | N/A | Q1-R12 | Previously screened | Metadata |
| Q6-R18 | Chennupati (2026) | Unclear | Potential A | No identified | Hierarchical defensive RL and GNN discussion; original contribution unverified | Snippet |
| Q6-R19 | Vyas et al. (2025) | Exclude | N/A | No identified | Systematic review | Title |
| Q6-R20 | Ren et al. | Unclear | Potential A | No identified | Original research and publication year unverified | Snippet |

Evidence link (2026-12-14): Q6-R05 → E07 (§6, §7). Disposition unchanged.

#### Disposition counts

- Records screened: 20
- Confirmed duplicates: 12
- Included Category A: 0
- Included Category B: 0
- Unclear: 7
- Inaccessible: 0
- Excluded: 1
- New nonduplicate records: 8
- Saturation contribution: Reset to zero

#### Priority unresolved records

##### Q6-R01 — Li et al. (2025)

Title: Achieving Network Resilience Through Graph Neural Network-Enabled Deep Reinforcement Learning

- Category: Unclear; potential A-graph or B
- Evidence basis: Researcher-supplied author abstract
- Method: GNN-enhanced deep reinforcement learning
- Contribution: Tutorial, proposed framework and empirical case study
- Evaluation: Encrypted traffic dataset collected from real IoT environments
- Sequential defensive decision-making: Unverified
- Defensive action space: Unverified
- Held-out generalization dimensions: Unverified
- Evidence level: Pending
- Extraction priority: Medium

Do not exclude solely because the publication contains tutorial material. The abstract describes an original case study, but its eligibility as autonomous defensive RL remains unresolved.

##### Q6-R06 — Le et al. (2023)

Title: Automated APT Defense Using Reinforcement Learning and Attack Graph Risk-Based Situation Awareness

- Category: Unclear; potential A-graph
- Evidence basis: Search title and snippet
- Potential relevance: Attack graph representations and risk-aware defensive RL
- Primary-source abstract: Not verified
- RL algorithms: Unverified
- Reward formulation: Unverified
- Experimental environment: Unverified
- Generalization evaluation: Unverified
- Evidence level: Pending
- Extraction priority: High

The researcher supplied text explicitly labeled "AI Summary." Do not use this text as primary evidence or attribute its methodological and experimental claims to the authors.

##### Q6-R10 — Jankowski (2026)

Title: Event-Driven Temporal Graph Networks for Asynchronous Multi-Agent Cyber Defense in NetForge_RL

Source: https://arxiv.org/abs/2604.09523

- Category: Unclear; potential A-graph, A-general
- Evidence basis: Search metadata and researcher-supplied abstract requiring publication identity verification
- Evidence level: Pending
- Extraction priority: Very high

The supplied abstract describes a NetForge RL environment with:

- Procedurally generated enterprise and operational-technology networks
- Noisy partial observations
- Three zone-split defensive agents
- Synthetic SIEM and Windows/Sysmon telemetry embeddings
- PettingZoo parallel API
- Adaptive adversaries and self-play
- Scripted and JAX IPPO baselines
- Five scenarios and a held-out evaluation split
- Deterministic seeded replay
- Evaluation reporting 95% confidence intervals

These are claims from the supplied abstract, not verified findings attributable to Q6-R10.

The abstract does not establish the temporal GNN architecture identified in the target publication title.

Verify publication identity before attributing these claims to the target paper.

Do not infer that the held-out evaluation split establishes unseen network sizes, topology families or attacker policies.

#### Registered query completion

All six registered query screening passes have been completed.

- Q1: Complete
- Q2: Complete
- Q3: Complete
- Q4: Complete
- Q5: Complete
- Q6: Complete

Total fixed-query search records screened: 120.

This is a record count, not a count of unique papers.

Reconcile aggregate disposition counts against the individual query logs. Keep confirmed duplicates separate from possible publication overlaps.

Formal saturation has not been established because new potentially eligible records continued to appear.

Retain all unresolved potentially conflicting publications in the unresolved evidence register.

#### Aggregate disposition reconciliation (Q1–Q6)

Reconciled 2026-12-10 against the six query logs. Record-level counts;
not a count of unique papers.

| Query | Screened | Duplicate | Include A | Include B | Unclear | Inaccessible | Excluded |
|---|---:|---:|---:|---:|---:|---:|---:|
| Q1 | 20 | 1 | 10 | 2 | 4 | 0 | 3 |
| Q2 | 20 | 5 | 3 | 1 | 3 | 0 | 8 |
| Q3 | 20 | 4 | 5 | 0 | 11 | 0 | 0 |
| Q4 | 20 | 11 | 3 | 0 | 6 | 0 | 0 |
| Q5 | 20 | 7 | 1 | 0 | 10 | 0 | 2 |
| Q6 | 20 | 12 | 0 | 0 | 7 | 0 | 1 |
| **Total** | **120** | **40** | **22** | **3** | **41** | **0** | **14** |

- Each row and the total sum to the records screened.
- Non-duplicate records across Q1–Q6: 80.
- Included across Q1–Q6: 22 Category A (including provisional Q3-R20)
  and 3 Category B. Nyberg et al. (N1, Category A) is recorded
  separately in §5.2 and is not included in these totals.
- Confirmed duplicates (40) are counted above. Possible publication
  overlaps are **not** subtracted; they are listed in the unresolved
  evidence register. Unique-paper counts therefore remain provisional.

#### Unresolved Evidence Register — additions after Q6

Additions to the cumulative register. Earlier entries are unchanged.

| Source | Records | Count |
|---|---|---:|
| Q6 | R01 Li; R04 Campbell; R06 Le (AI summary not accepted); R09 Miles; R10 Jankowski (publication identity unverified); R18 Chennupati; R20 Ren | 7 |
| **Cumulative total (Q1–Q6)** | | **41** |

The cumulative register total (41) matches the aggregate Unclear count
above.

#### Research clock after Q6

- Completion: 2026-12-10 19:31:00 EST
- Q6 working time: 3m
- Cumulative consumed: 96m 05s
- General discovery remaining: 38m 55s
- Protected falsification reserve: 15m
- Total remaining: 53m 55s
- Discovery cutoff: 20:09:55 EST
- Hard deadline: 20:24:55 EST

Clock accounting assumes continuous research activity and minute-level timestamp precision.

#### Next assignment: Priority full-text extraction

Primary extraction targets:

1. King et al. (2025) — Q1-R01
2. Sandoval et al. (2025) — Q2-R13
3. Chen et al. (2025) — Q2-R12

Conditional additional targets:

4. Dudman & Bull (2025) — Q3-R07
5. Collyer et al. (2022) — Q3-R20
6. Jankowski (2026) — Q6-R10

Working schedule:

- 19:31–19:54: Priority full-text extraction
- 19:54–20:09:55: Mandatory forward citation screening
- 20:09:55–20:24:55: Targeted falsification only

These are flexible working targets, not amendments to the pre-registered protocol.

Do not assign experimental evidence levels without sufficient primary-source support.

Do not declare a research gap established.

#### Q6 — Status

- Q6 screening pass: **Complete.** Unresolved evidence is retained.
- Registered query screening (Q1–Q6): **Complete.**
- Next activity: Priority full-text extraction, ready to begin.

### Post-Screening Reclassifications

Reclassifications made after full-text examination. The original
screening rows, per-query counts and §5.2 rows are retained as
recorded at screening time; this log supersedes them where they differ.

| Date | Record | From | To | Basis |
|---|---|---|---|---|
| 2026-12-10 | Q2-R12 (Chen et al., 2025) | Unclear | Include A (A-graph, A-general) | Full text confirms PPO-based defensive RL; see §6 E04 |

#### Disposition counts after reclassification

| Scope | Duplicate | Include A | Include B | Unclear | Inaccessible | Excluded | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| Q2 | 5 | 4 | 1 | 2 | 0 | 8 | 20 |
| Q1–Q6 | 40 | 23 | 3 | 40 | 0 | 14 | 120 |

- Unresolved evidence register: 40 records (Q2-R12 removed; Q2 entries
  now Q2-R03 and Q2-R06 only).
- Non-duplicate records across Q1–Q6: 80 (unchanged).

### Citation-Tracking Candidates

| Candidate | Identified via | Status | Priority |
|---|---|---|---|
| Nyberg, J., and Johnson, P. (2024). Structural Generalization in Autonomous Cyber Incident Response with Message-Passing Neural Networks and Reinforcement Learning. 2024 IEEE CSR, pp. 282–289. | Chen et al. (2025), reference [11] (E04) | Not yet screened; full text not examined; separate publication from E01 | High; potentially conflicting |

Do not infer this paper's findings from Chen et al.'s characterization.

Update (2026-12-10): Nyberg and Johnson (2024) full text examined;
recorded as §6 E05. Not counted within Q1–Q6, FC1 or FC2.

### FC1 — Nyberg et al. (2022) Forward Citation Screening

#### Search metadata

- Activity ID: FC1
- Platform: Google Scholar
- Method: Forward citation tracking
- Originating paper: Cyber Threat Response Using
  Reinforcement Learning in Graph-Based Attack Simulations
- Originating evidence ID: E01
- Year filter: 2023–2026
- Sorting: Relevance
- Reported results: Approximately 20
- Search response time: 0.02 seconds
- Records screened: 20
- Unscreened displayed records: 0
- Original author abstracts examined: 4
- Working interval: 2026-12-10 19:44–19:47 EST
- Working time: 3m

#### Screening decisions

| ID | Authors | Decision | Sub-tag | Reason |
|---|---|---|---|---|
| FC1-R01 | Jaber et al. (2024) | Exclude | N/A | Digital twin cybersecurity review |
| FC1-R02 | Santoso & Finn (2023) | Unclear | Potential A/B | Original eligible contribution unverified |
| FC1-R03 | Grov et al. (2024) | Unclear | Potential A | Neurosymbolic defensive AI |
| FC1-R04 | Rezapour et al. (2024) | Exclude | N/A | Systematic mapping study |
| FC1-R05 | Palmer et al. (2023) | Duplicate | N/A | Q1-R03 |
| FC1-R06 | Nyberg et al. (2026) | Include A | A-graph | Attack and defense graph simulator with implemented RL defenders |
| FC1-R07 | Hammar & Stadler (2023) | Unclear | Potential A-general | Scalable defensive RL; policy generalization unverified |
| FC1-R08 | Song et al. (2025) | Unclear | Potential B | GAT-based attack path generation |
| FC1-R09 | Le & Stadler (2025) | Unclear | Potential A | POMDP-based CAGE-2 defense |
| FC1-R10 | Madsen et al. (2024) | Unclear | Potential A/B | RL incident response for autonomous vehicles |
| FC1-R11 | Eckhoff et al. (2025) | Unclear | Potential A | Neurosymbolic cyber defense experiments |
| FC1-R12 | Eckhoff et al. (2025) | Unclear | Potential A | Probable duplicate of FC1-R11 |
| FC1-R13 | Lee et al. (2025) | Unclear | Potential B | RL attack path generation |
| FC1-R14 | d'Andréa et al. (2024) | Unclear | Potential B | Attack graph navigation |
| FC1-R15 | Molina-Markham et al. (2025) | Include A | A-general | Open-ended learning for generalizable network defense |
| FC1-R16 | Makarem et al. (2026) | Include A | A-graph | Co-adaptive defensive RL over attack graphs |
| FC1-R17 | Le & Stadler (2026) | Unclear | Potential A/B | OT intrusion response |
| FC1-R18 | Naseer et al. (2025) | Unclear | Potential A/B | Attacker profiles and vulnerability assessment |
| FC1-R19 | Li et al. (2023) | Unclear | Potential B | PPO-based penetration testing |
| FC1-R20 | d'Andréa (2025) | Unclear | Potential A/B | Reusable and adaptable ML for network security |

#### Disposition counts

- Records screened: 20
- Confirmed duplicates: 1
- Included A: 3
- Included B: 0
- Unclear: 14
- Inaccessible: 0
- Excluded: 2
- Nonduplicate records: 19
- Saturation contribution: Reset to zero

Possible publication overlaps:
- FC1-R11 and FC1-R12.
- FC1-R03 and the later Eckhoff publications.
- FC1-R14 and FC1-R20.

Do not subtract probable overlaps until confirmed.

#### Abstract-level evidence records

##### FC1-R06 — Nyberg et al. (2026)

Title: The MAL Simulator: Cyber Operations Simulation
Based on Attack & Defense Graphs

- Category: A-graph
- Evidence basis: Researcher-supplied author abstract
- Environment: MAL Simulator
- Graph modeling: Meta Attack Language
- Experimental grounding: Emulated network in CRATE
- Implemented offensive and defensive RL agents
- Defender observations: Noisy alerts
- Defensive baseline: Naive heuristic
- Offensive baselines: Search methods
- Reported defender cost lower than heuristic baseline
- Defender performance decreases against trained RL
  attacker
- GNN implementation: Unverified
- RL algorithm: Unverified
- Held-out sizes, families and attacker policies:
  Unverified
- Provisional evidence level: I
- Extraction priority: High

Simulator adaptability across domains does not
establish learned policy generalization.

##### FC1-R07 — Hammar & Stadler (2023)

Title: Scalable Learning of Intrusion Response
Through Recursive Decomposition

- Category: Unclear; potential A-general
- Evidence basis: Researcher-supplied author abstract
- Formulation: Partially observed stochastic game
- Algorithm: Decompositional Fictitious Self-Play
  (DFSP)
- Method: Recursive decomposition into computationally
  simpler subgames
- Mathematical foundation: Optimal stopping theory,
  stochastic approximation and Nash equilibria
- Attacker and defender co-evolve through self-play
- Evaluation: Emulated IT infrastructure supporting
  real intrusions and response actions
- Reported results: Approximate equilibrium and
  improved performance over a state-of-the-art
  comparison algorithm
- Size-independent non-graph policy: Unverified
- Held-out sizes, families and attacker policies:
  Unverified
- Implementation evidence: I, provisional
- Final eligibility: Pending
- Extraction priority: High

Computational scalability does not establish
zero-shot policy generalization.

##### FC1-R15 — Molina-Markham et al. (2025)

Title: Training RL Agents for Multi-Objective
Network Defense Tasks

- Category: A-general
- Evidence basis: Researcher-supplied author abstract
- Approach: Open-ended learning-inspired RL training
- Objective: Robust and generalizable network defense
- Training diversity:
  - Network conditions
  - Attacker behaviors
  - Defender goals
- Task representation: Consistent interface across
  goals, rewards and action spaces
- Reported improved robustness and generalization
- GNN architecture: Unverified
- RL algorithm: Unverified
- Size-independent non-graph policy: Unverified
- Held-out sizes, families and attacker policies:
  Unverified
- Joint held-out evaluation: Unverified
- Evidence level: Pending full-text extraction
- Extraction priority: Very high

Flag as potentially conflicting prior work for
the joint generalization candidate gap.

Evidence link (2026-12-14): FC1-R15 → E06 (§6, §7). Disposition unchanged.

##### FC1-R16 — Makarem et al. (2026)

Title: Co-Adaptive Attacker–Defender Learning over
Attack Graphs: A Stochastic Game Approach to
Dynamic Network Defense

- Category: A-graph
- Evidence basis: Researcher-supplied author abstract
- Environment: Attack graph-guided simulation
- Formulation: Repeated zero-sum stochastic game
- Observability: Partial
- Algorithms: Tabular Q-learning and DQN
- Attacker and defender: Adaptive learning agents
- Evaluation: Multiple training scenarios and budgets
- Metrics: Defender win rate and computational cost
- Multi-run statistical comparisons reported
- Q-learning reported as more computationally efficient
- DQN reported to achieve the highest defender win
  rate with extended training
- GNN implementation: Unverified
- Held-out sizes, families and attacker policies:
  Unverified
- Provisional evidence level: I
- Extraction priority: High

Adaptive adversaries during training do not establish
generalization to held-out attacker policies.

#### Separate citation discovery

Nyberg and Johnson (2024), Structural Generalization
in Autonomous Cyber Incident Response with
Message-Passing Neural Networks and Reinforcement
Learning, did not appear in the 20 displayed FC1
records.

Retain it as a separate backward-citation discovery
from Chen et al. (2025).

Do not count it as an FC1 result.

#### Research clock after FC1

- Completion: 2026-12-10 19:47:00 EST
- Previous cumulative time: 109m 05s
- FC1 working time: 3m 00s
- Updated cumulative time: 112m 05s
- General discovery remaining: 22m 55s
- Protected falsification reserve: 15m 00s
- Total remaining: 37m 55s
- General discovery cutoff: 20:09:55 EST
- Hard deadline: 20:24:55 EST

Accounting assumes continuous research activity
and minute-level timestamp precision.

All abstract-derived findings remain provisional.
Do not declare a research gap established.

#### Unresolved Evidence Register — additions after FC1

Additions to the cumulative register. Earlier entries are unchanged.

| Source | Records | Count |
|---|---|---:|
| FC1 | R02 Santoso & Finn; R03 Grov; R07 Hammar & Stadler (priority); R08 Song; R09 Le & Stadler; R10 Madsen; R11 Eckhoff; R12 Eckhoff; R13 Lee; R14 d'Andréa; R17 Le & Stadler; R18 Naseer; R19 Li; R20 d'Andréa | 14 |
| **Cumulative total** (40 after the Chen reclassification + 14) | | **54** |

Unresolved publication relationships added: FC1-R11 / FC1-R12
(Eckhoff); FC1-R03 / later Eckhoff publications; FC1-R14 / FC1-R20
(d'Andréa).

#### Cumulative disposition reconciliation (after FC1)

Record-level counts. Includes the Q2-R12 reclassification (Unclear →
Include A). Nyberg et al. (N1) is recorded separately in §5.2.

| Scope | Records | Duplicate | Include A | Include B | Unclear | Inaccessible | Excluded |
|---|---:|---:|---:|---:|---:|---:|---:|
| Q1–Q6 (after reclassification) | 120 | 40 | 23 | 3 | 40 | 0 | 14 |
| FC1 | 20 | 1 | 3 | 0 | 14 | 0 | 2 |
| **Cumulative** | **140** | **41** | **26** | **3** | **54** | **0** | **16** |

- Each row sums to its record count.
- Non-duplicate records: 99 (80 + 19).
- The cumulative Unclear count (54) matches the unresolved evidence
  register total.
- Possible publication overlaps are not subtracted.

#### FC1 — Status

- FC1 forward citation screening: **Complete.**
- Next activity: FC2 (Janisch et al. forward citations), ready to begin.

### FC2 — Janisch et al. (2023) Forward Citation Screening

Documentation recovery (entered 2026-12-10 while the research clock was
paused). Not a new search; the results below were collected
19:47–19:50 EST.

#### Search metadata

- Activity ID: FC2
- Platform: Google Scholar
- Method: Forward citation tracking
- Originating paper: NASimEmu: Network Attack Simulator
  & Emulator for Training Agents Generalizing to Novel
  Scenarios
- Year filter: 2023–2026
- Sorting: Relevance
- Reported results: Approximately 82
- Search response time: 0.02 seconds
- Records screened: First 20
- Unscreened results: Approximately 62
- Author abstracts examined: 3
- AI-labeled passages examined: 1
- Start: 2026-12-10 19:47 EST
- Completion: 2026-12-10 19:50 EST
- Working time: 3m (already charged; not added again)
- AI-assisted screening: Yes
- Independent researcher verification: Not confirmed

#### Screening decisions

| ID | Authors | Decision | Sub-tag | Reason |
|---|---|---|---|---|
| FC2-R01 | Vyas et al. (2025) | Duplicate | N/A | Q6-R19 |
| FC2-R02 | Chen et al. (2024) | Exclude | N/A | Penetration testing survey |
| FC2-R03 | Yang et al. (2026) | Exclude | N/A | Intrusion detection survey |
| FC2-R04 | Nguyen et al. (2025) | Unclear | Potential B | PenGym; offensive RL environment |
| FC2-R05 | Singer et al. (2026) | Unclear | Potential B | Incalmo; RL eligibility unverified |
| FC2-R06 | Oesch et al. (2024) | Unclear | Potential A | Cyberwheel; original abstract unverified |
| FC2-R07 | Castro et al. (2025) | Unclear | Potential A | LLM defense; RL eligibility unverified |
| FC2-R08 | Rigaki et al. (2023) | Unclear | Potential A/B | RL eligibility unverified |
| FC2-R09 | Moreno et al. (2026) | Exclude | N/A | Intrusion detection focus; provisional |
| FC2-R10 | Hammar et al. (2024) | Exclude | N/A | Online planning rather than defensive RL |
| FC2-R11 | Becker et al. (2024) | Unclear | Potential B | Offensive RL for penetration testing |
| FC2-R12 | Symes Thompson et al. (2023) | Duplicate | N/A | Q3-R01; published version dated 2024 |
| FC2-R13 | Oesch et al. (2024) | Unclear | Potential A | Autonomous cyber defense; eligibility unverified |
| FC2-R14 | Velazquez et al. (2025) | Unclear | Potential A | Cyber operations gyms for NATO |
| FC2-R15 | Hammar & Stadler (2024) | Unclear | Potential A | Feedback control; RL eligibility unverified |
| FC2-R16 | Hammar (2024) | Unclear | Potential A | Possible overlap with earlier publications |
| FC2-R17 | Jeong et al. (2025) | Unclear | Potential B | C2 attack simulation using RL |
| FC2-R18 | Wang et al. (2025) | Include A | A-graph | Node2vec-based defensive RL |
| FC2-R19 | Cevallos-Moreno et al. (2026) | Exclude | N/A | Intelligence acquisition and detector retraining |
| FC2-R20 | Kapur & Saurabh (2025) | Unclear | N/A | Probable secondary research |

Evidence link (2026-12-14): FC2-R12 → E07 (§6, §7). Disposition unchanged.

#### Disposition counts

- Screened: 20
- Confirmed duplicates: 2
- Included A: 1
- Included B: 0
- Unclear: 12
- Inaccessible: 0
- Excluded: 5
- Nonduplicate records: 18
- Saturation contribution: Reset to zero

Possible publication relationships:

- FC2-R06 and FC2-R13.
- FC2-R16 and earlier Hammar publications.
- FC2-R09 and FC2-R19.

These relationships do not establish duplication.
They are not subtracted from the nonduplicate count.

#### Abstract-level evidence records

##### FC2-R18 — Wang et al. (2025)

Title: A Novel Framework for Enhancing Decision-Making
in Autonomous Cyber Defense Through Graph Embedding

- Category: A-graph
- Evidence basis: Researcher-supplied author abstract
- Extraction method: AI-assisted
- Independent researcher verification: Not confirmed
- Environment: Extended Cyberwheel simulator
- Formulation: Cyber confrontation game model
- Graph representation: Node2vec embeddings
- RL algorithm: Unverified
- Observations: Low-dimensional embeddings of node
  attributes and network structural information
- Defensive actions: Extended fine-grained mechanisms
- Baselines: Traditional perception methods
- Reported findings:
  - Improved defensive strategy selection.
  - Reduced reliance on sparse one-hot representations.
  - Analysis of Node2vec parameter effects.
- GNN implementation: Not established
- Held-out network sizes: Unverified
- Held-out topology families: Unverified
- Held-out attacker policies: Unverified
- Joint held-out evaluation: Unverified
- Provisional evidence level: I
- Extraction priority: High

Node2vec is a graph embedding method.
It is not classified as a GNN implementation.

##### FC2-R10 — Hammar et al. (2024)

Title: Optimal Defender Strategies for CAGE-2
Using Causal Modeling and Tree Search

- Decision: Exclude
- Evidence basis: Researcher-supplied author abstract
- Extraction method: AI-assisted
- Independent researcher verification: Not confirmed
- Environment: CAGE-2
- Algorithm: Causal Partially Observable Monte-Carlo
  Planning (C-POMCP)
- Method: Causal modeling and online tree search
- Reported state-of-the-art defensive effectiveness
- Reported two-orders-of-magnitude improvement in
  computing time over the closest competitor
- Exclusion reason: Proposed method uses online
  planning rather than an established defensive
  reinforcement learning policy
- Retain as contextual baseline reference

The authors' optimality claim remains subject to
the assumptions of their formal model.

##### FC2-R06 — Oesch et al. (2024)

Title: Towards a High Fidelity Training Environment
for Autonomous Cyber Defense Agents

- Decision: Unclear; potential A
- Environment: Cyberwheel, identified in supplied text
- Source limitation: Passage labeled "AbstractAI Summary"
- Original author abstract: Not verified
- Defensive RL implementation: Unverified
- Graph-based policy: Unverified
- Generalization evaluation: Unverified
- Evidence level: Pending
- Final eligibility: Pending

The AI-labeled passage is not treated as verified
primary-source evidence.

##### FC2-R19 — Cevallos-Moreno et al. (2026)

Title: TIGER: An Open-Source Cyber-Threat Intelligence
Game Environment for Reinforcement Learning

- Decision: Exclude
- Evidence basis: Researcher-supplied author abstract
- Extraction method: AI-assisted
- Independent researcher verification: Not confirmed
- Environment: TIGER
- Method: RL-based active learning
- Objective: Optimize intelligence acquisition costs
  and intrusion detection effectiveness
- Agent actions: Purchase labeled attack samples
  for detector retraining
- Resource constraints: Limited acquisition budget
- Exclusion reason: Intelligence acquisition and
  detector retraining rather than network-level
  defensive response actions
- Retain as contextual environment reference

#### Unresolved Evidence Register — additions after FC2

Additions to the cumulative register. Earlier entries are unchanged.

| Source | Records | Count |
|---|---|---:|
| FC2 | R04 Nguyen; R05 Singer; R06 Oesch (AI-labeled passage only); R07 Castro; R08 Rigaki; R11 Becker; R13 Oesch; R14 Velazquez; R15 Hammar & Stadler; R16 Hammar; R17 Jeong; R20 Kapur & Saurabh | 12 |
| **Cumulative total** (54 after FC1 + 12) | | **66** |

Unresolved publication relationships added: FC2-R06 / FC2-R13
(Oesch); FC2-R16 / earlier Hammar publications (including FC1-R07 and
FC2-R15); FC2-R09 / FC2-R19.

#### Cumulative screening reconciliation (after FC2)

Record-level counts, including the Q2-R12 reclassification. E01 and E05
are separately discovered and are outside these totals.

| Activity | Dup | A | B | Unclear | Inacc. | Excl. | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| Q1–Q6 (updated) | 40 | 23 | 3 | 40 | 0 | 14 | 120 |
| FC1 | 1 | 3 | 0 | 14 | 0 | 2 | 20 |
| FC2 | 2 | 1 | 0 | 12 | 0 | 5 | 20 |
| **Total** | **43** | **27** | **3** | **66** | **0** | **21** | **160** |

- Search records screened: 160
- Confirmed duplicate records: 43
- Nonduplicate records: 117
- Included A/B records: 30
- Unclear records: 66 (matches the unresolved evidence register)
- Reconciled against the per-activity tables in this document on
  2026-12-10: no discrepancies found.

These are provisional record-level counts. Possible publication
overlaps remain unresolved.

#### Protocol status

- Six registered search queries: Complete
- Minimum screening threshold: Satisfied
- Nyberg forward citation screening: Complete
- Janisch forward citation screening: Complete
- Search saturation: Not reached
- Targeted falsification: Pending
- OQ-002 resolution: Pending

The approximately 62 unscreened FC2 records are a coverage limitation
resulting from the registered 20-record screening cap (§2.10).

#### FC2 — Status

- FC2 documentation recovery: **Complete.**

### Candidate Gap Assessment (working, 2026-12-10)

Working record under §2.13. **No candidate gap below is established.**
No falsification search (§2.13.3) has yet been run for any of them, so
each remains unresolved. Statements use the §2.13.2 qualified form.

Evidence base at this point: full-text records E01, E03, E04 and E05.
E02 (King et al.) is reported as extracted but not yet recorded in this
document. All other Included Category A papers are abstract-level only.
Unresolved evidence register: 54 records.

#### CG1 — Jointly held-out sizes, topology families and attacker policies

- **A (verified):** Nyberg and Johnson (E05) evaluate zero-shot on six
  held-out network sizes jointly with a withheld attacker policy
  (B-Line), within one CAGE-2 structure. Sandoval et al. (E03) and Chen
  et al. (E04) evaluate held-out sizes or configurations within a common
  structure, with a fixed attacker.
- **B (candidate):** Joint evaluation that additionally holds out
  distinct topology families.
- **Potentially conflicting, not yet verified:** Molina-Markham et al.
  (FC1-R15); Dudman & Bull (Q3-R07); Collyer et al. (Q3-R20); Ramamurthy
  & Dhir (Q4-R07); Thomas et al. (Q3-R13); Farooq (Q4-R02); Jankowski
  (Q6-R10); King et al. (E02, not yet recorded).
- **Qualified observation:** E05 does joint held-out sizes and attacker
  policy (cited); no verified reviewed work was found to also hold out
  distinct topology families, but the papers above and 54 unresolved
  records remain unverified. Whether B constitutes a research gap
  remains unresolved.
- Falsification search: Not yet run.

#### CG2 — Graph policy versus size-independent non-graph policy under equivalent training

- **A (verified):** E05 compares MPNNs with size-specific MLP agents;
  the specialized MLP ensemble performs better in aggregate. E04
  compares GATv2-MTL with flattened-vector PPO and graph baselines, but
  training diversity differs between models (researcher-identified
  confound) and the flattened-PPO size-handling mechanism is unverified.
  E03 reports no non-graph comparison.
- **B (candidate):** Comparison of graph-based policies with a trained
  size-independent non-graph policy under equivalent training
  distributions and budgets.
- **Potentially conflicting, not yet verified:** Symes Thompson et al.
  (Q3-R01, entity-based Transformer); Farooq (Q4-R02, RL-Transformer);
  King et al. (E02, not yet recorded).
- **Qualified observation:** E04 and E05 compare graph policies with
  non-graph baselines (cited); no verified reviewed work was found to
  compare against a trained size-independent non-graph policy under
  equivalent training, but the papers above and 54 unresolved records
  remain unverified. Whether B constitutes a research gap remains
  unresolved.
- Falsification search: Not yet run.

**Provisional update (2026-12-14, E02 and E07 entered):**

- CG2 is **narrowed, not resolved**. E07 (provisional) reports zero-shot
  size transfer by a size-independent non-graph policy, so graph
  architectures are not uniquely capable of it.
- The E07 notes report no direct GNN comparison (V3, open). E02's entry
  does not establish a matched size-independent non-graph comparator.
- Possible design confound: a GNN given adjacency compared with a
  Transformer given none mixes information access with architecture.
- "A (verified)" in this assessment means entered from a full-text
  record. It does not mean independently verified by the researcher.
- The assessment is not finalized until E06 is entered.
  Falsification search: Not yet run.

#### CG3 — Controlled within-episode topology changes

- **A (verified):** E03 reports qualitative resilience to unexpected
  runtime connections without quantified limits. E04 evaluates across
  configurations but not within-episode mutation.
- **B (candidate):** Controlled measurement of generalization under
  within-episode topology changes.
- **Potentially conflicting, not yet verified:** Ramamurthy & Dhir
  (Q4-R07, dynamic topologies); Chavali (Q5-R07, proposed only, level P).
- **Qualified observation:** As above; unresolved.
- Falsification search: Not yet run.

#### Candidate research question (from E05 record)

"To what extent does graph-based reinforcement learning improve
autonomous cyber defense generalization across jointly held-out network
sizes, topology families, and attacker policies compared with
size-independent non-graph policies under equivalent training
conditions?"

Candidate only. It combines CG1 and CG2. The "already answered if…"
condition required by §2.13.4 has not yet been written.

#### Register and citation-tracking updates (E05)

- Citation-tracking candidate Nyberg and Johnson (2024): **Resolved** —
  full text examined and recorded as §6 E05.
- Unresolved evidence register: No change (E05 was never an unresolved
  record); total remains 54.

### Candidate Gap Reassessment (2026-12-14, E01–E07)

Supersedes the 2026-12-10 assessment and its provisional update where
they differ. **No gap is established.** No falsification search has been
run. Marks: [C] AI-assisted, key findings checked by the researcher; [N]
AI-assisted, not checked by the researcher.

Not yet examined in full text: 22 Include A records. Unresolved evidence
register: 66 records.

| Record | Unseen sizes | Distinct unseen families | Withheld attacker | Joint shift | Graph vs size-independent non-graph |
|---|---|---|---|---|---|
| E01 [C] | No | No | No | No | No |
| E02 [N] | Yes | Unverified | Yes | Not established | Not established |
| E03 [C] | Yes | Not established | Not established | Not established | No |
| E04 [C] | Yes | Not established | No | Not established | Unverified (see CG2) |
| E05 [C] | Yes | Not established | Yes | Sizes and attacker | No |
| E06 [N] | Unverified | Unverified | Yes (DoS scenario) | Unverified | No GNN comparison established |
| E07 [N] | Yes | No | No | No | No GNN comparison in notes |

#### CG1 — Reassessed: narrowed, unresolved

- **A:** E05 [C] evaluates held-out sizes jointly with a withheld
  attacker policy within one CAGE-2 structure. E02 [N] tests sizes and
  attackers in separate experiments. E06 [N] tests a withheld attacker
  scenario.
- **B:** Adding distinct held-out topology families to that joint
  evaluation. Joint sizes and attackers alone is not a gap.
- **Potentially conflicting:** E02 and E06 (unverified dimensions);
  Dudman & Bull (Q3-R07); Silva (Q2-R07); Ramamurthy & Dhir (Q4-R07);
  Collyer et al. (Q3-R20); Farooq & Kunz (Q3-R04); Farooq (Q4-R02);
  Thomas et al. (Q3-R13); Jankowski (Q6-R10, Unclear).
- **Open definition:** The protocol does not define what makes two
  topology families distinct. CG1 cannot be tested or falsified
  consistently until that is stated.
- **Qualified observation:** No verified reviewed work was found to do
  B, but the records above, the other unexamined Include A records and 66
  unresolved records remain. Whether B is a research gap is unresolved.

#### CG2 — Reassessed: narrowed, at risk, unresolved

- **A:** E05 [C] compares MPNNs with size-specific MLPs. E04 [C] compares
  graph policies with flattened-vector PPO. E07 [N] and E06 [N] provide
  size-independent non-graph policies without an established GNN
  comparison. E02 [N] does not establish a matched comparator.
- **B:** Graph policy versus trained size-independent non-graph policy
  under equivalent training. Joint distribution shift belongs to CG1 and
  is not part of B.
- **Main risk — E04:** Its flattened PPO is evaluated across
  configurations of 9 to 15 devices by a mechanism recorded as
  unverified, and GATv2, GAT and the comparison baselines are described
  as trained on S4. If that PPO is one policy applied across sizes, E04
  may already partly address B.
- **Potentially conflicting:** E04 (above); E07 (V3, V4); E02; Dudman &
  Bull (Q3-R07); Farooq (Q4-R02); Thomas et al. (Q3-R13).
- **Qualified observation:** No verified reviewed work was established
  to do B, but the records above, the other unexamined Include A records
  and 66 unresolved records remain. Whether B is a research gap is
  unresolved.

#### CG3 — Reassessed: unchanged, unresolved

- **A:** E03 [C] reports qualitative resilience to unexpected runtime
  connections without quantified limits. E04 [C] does not establish
  within-episode mutation. E07 [N] lists it as future work.
- **B:** Controlled measurement under within-episode topology changes.
- **Potentially conflicting:** E02 (its CAGE-4 policies can block or allow
  traffic, so connectivity may change within an episode; not checked);
  Ramamurthy & Dhir (Q4-R07); Silva (Q2-R07); Chavali (Q5-R07, level P).
- **Scope:** CG3 is not part of the candidate research question.
- **Qualified observation:** As for CG1 and CG2; unresolved.

#### Verification priorities

Ordered by effect on the candidate research question. Each is chargeable
research activity. The V-numbers continue the Verification Register (§6).

| Priority | ID | Record | Question | Affects |
|---|---|---|---|---|
| 1 | V7 | E04 | How does flattened PPO handle different sizes, and which networks was each baseline trained on? | CG2 |
| 2 | V3, V4 | E07 | Is there a GNN comparison, and were training conditions matched? | CG2 |
| 3 | V8 | E02 | Does any experiment combine held-out sizes or families with a withheld attacker? Does Figure 5 support the withheld-attacker rating? | CG1 |
| 4 | V9 | E06 | What sizes and topologies were used in training? Was multi-attacker DoS in training? | CG1 |
| 5 | V10 | Q3-R07 | Dudman & Bull full text: held-out sizes, topologies and baselines | CG1, CG2 |
| 6 | V11 | Q2-R07 | Silva full text: what the topology-seed and adaptive-attacker tests hold out | CG1, CG3 |
| Deferred | V1, V2, V5, V6 | E07 | Reporting discrepancies and seed selection | Result reliability |

#### Candidate research question

Retained as a candidate; **unresolved**. The "already answered if…"
condition (§2.13.4) has not yet been written.

#### Candidate gap decisions (2026-12-14)

| Gap | Decision |
|---|---|
| CG1 | Retained; unresolved |
| CG2 | Retained independently of CG1; unresolved |
| CG3 | Set aside as outside the research question; its earlier assessments are preserved |

CG1 uses the topology-family definition proposed in §3,
*Post-registration amendments*.

#### Proposed already-answered condition (2026-12-14)

Supersedes "has not yet been written" above. Status: Proposed.

> The research question is already answered if prior work experimentally
> compares graph-based and size-independent non-graph defensive RL
> policies under equivalent training conditions while jointly evaluating
> previously unseen network sizes, distinct topology families, and
> attacker policies excluded from training.

- This applies regardless of which architecture performs better.
- CG1 and CG2 are also assessed independently. Work that addresses only
  one of them counts against that gap even if this condition is not met.
- **Approved** by the researcher on 2026-12-14. This supersedes "Status:
  Proposed" above. Its terms are defined in §3, *Post-registration
  amendments*.

### Falsification Searches F1–F2 (executed 2026-12-14)

Queries as registered in §5.3, *Targeted falsification plan*.

#### F1 — CG1

- Executed: 2026-12-14, within the falsification interval that began at
  18:47:09 EST. Exact start and end times: Not reported.
- Platform: Google Scholar; 2019–2026; default relevance.
- Total reported results: Not reported.
- Records screened: 20.
- Provenance: AI-assisted screening using supplied Google Scholar
  snippets. Full-text findings are not established by this screening.

Provisional counts reported by the researcher:

| Duplicate | Include A-general | Include B | Unclear | Excluded | Inaccessible | Total |
|---:|---:|---:|---:|---:|---:|---:|
| 14 | 1 | 2 | 2 | 1 | 0 established | 20 |

- Possible duplicate: F1-R12 of F1-R07, pending version confirmation.
- F1-R09: Ramamurthy & Dhir (2025), duplicate of Q4-R07; examined as E10.
- Alshamrani (2025), *Federated Hierarchical MARL for Zero-Shot Cyber
  Defense*: flagged as secondary priority; not examined. Unresolved.
- **The 20 individual F1 records have not been supplied and are not
  recorded.** The F1 record is incomplete until they are.

#### F2 — CG2

- Executed: 2026-12-14, after F1. Exact start and end times: Not
  reported.
- Platform: Google Scholar; 2019–2026; default relevance.
- Total reported results: Not reported.
- Records screened: 20.
- Provenance: All 20 results were supplied to ChatGPT and screened
  (AI-assisted). Independent researcher verification: Not performed.

Provisional counts reported by the researcher:

| Duplicate | Include A | Include B | Unclear | Excluded | Inaccessible | Total |
|---:|---:|---:|---:|---:|---:|---:|
| 9 | 0 | 0 | 11 | 0 | 0 confirmed | 20 |

First 10 records as supplied (search-result metadata only). Per-record
decisions were not supplied, except Tyagi and Shukla, which are retained
as Unclear pending confirmation of detection-only scope.

| ID | Title | Authors, venue, year | Decision |
|---|---|---|---|
| F2-R01 | Scalable Proactive Cyber Threat Forecasting Architecture Using Self-Supervised Learning and Reinforcement-Driven Decision Policies | K Sivaraman - 2026 International Conference on Computing …, 2026 - ieeexplore.ieee.org | Not recorded |
| F2-R02 | Next-Generation Cyber Defense: Transformer-Based AI for Threat Detection and Autonomous Response in Dynamic Environments | G OIse - 2025 - assets-eu.researchsquare.com | Not recorded |
| F2-R03 | Graph Attention and Deep Reinforcement Learning-based Adaptive Threat Intelligence Framework for Robust AI Malware Detection | NK Tyagi, P Sudeshna, M Meena… - 2026 4th …, 2026 - ieeexplore.ieee.org | Unclear (researcher) |
| F2-R04 | Scalable hierarchical federated graph-transformer architecture for efficient multi-modal intrusion detection in 6G UAV-assisted vehicular IoT | KH Alnafisah, AM Almutairi, A Ibraheem, A Almutawa… - Scientific Reports, 2026 - nature.com | Not recorded |
| F2-R05 | Use of graph neural networks in aiding defensive cyber operations | S Mitra, T Chakraborty, S Neupane, A Piplai… - arXiv preprint arXiv …, 2024 - arxiv.org | Not recorded |
| F2-R06 | Machine Learning for Semi-Autonomous Cybersecurity Operations: From Anomaly Detection to Threat Response | Y Kim - 2026 - diva-portal.org | Not recorded |
| F2-R07 | Graph-ReCoN: A Graph-Based Framework for Induced Relational Context in Model-Free Reinforcement Learning | NB Williams - 2026 - search.proquest.com | Not recorded |
| F2-R08 | Adaptive Cyber Defense Using Dynamic Attack Graphs and Graph Neural Networks | BT Zhang - 2026 - elarispublications.com | Not recorded |
| F2-R09 | Deep Reinforcement Learning-Based Adaptive Cyber Defense for Dynamic Threat Detection and Automated Security Response | N Subramanian, S Martin - 2026 - researchgate.net | Not recorded |
| F2-R10 | Deep neural network-based cyber-attack avoidance system with hybrid optimization: PK Shukla and R. Agarwal | PK Shukla, R Agarwal - The Journal of Supercomputing, 2026 - Springer | Unclear (researcher) |

- **Records 11–20 have not been supplied and are not recorded.**
- F2-R09, Subramanian & Martin (2026), corresponds to Q4-R16 (Unclear).

#### Subramanian & Martin (2026) — retrieval

- Snippet: compares "recurrent, and transformer-based policy encoders"
  and reports that "Graph neural network integration further enhanced
  policy state representation".
- Retrieval: AI-assisted retrieval did not obtain the exact primary
  source. A researcher retrieval attempt is not recorded.
- Controlled GNN/Transformer comparison, matched training, size
  independence and an interactive defensive RL environment: all
  Unverified. Section and page references: Unavailable.
- Status: **Unresolved; potentially conflicting with CG2.** Under §2.9.3
  it can be registered as Inaccessible only after a documented retrieval
  attempt fails.

### Final Candidate Gap Assessment (2026-12-14)

Supersedes the 2026-12-14 reassessment where they differ.

| Record | Unseen sizes | Distinct families | Withheld attacker | Joint | Graph vs size-independent non-graph |
|---|---|---|---|---|---|
| E02 | Yes | Not established | Yes (Figure 5); sleepy = variant | No (separate) | Not established |
| E03 | Yes | Not established | No | No | No |
| E04 | Yes | Not established | No | No | Partially controlled; size independence not established |
| E05 | Yes | Not established | Yes | Sizes and attacker | No (size-specific MLPs) |
| E06 | Not established | Not specified | Variant (DoS vs DDoS) | No | No GNN |
| E07 | Yes | No | No | No | No GNN |
| E08 | No held-out networks | No | Not stated | No | No |
| E09 | Unverified | No (seeds) | Not formally held out | No (separate) | No |
| E10 | Unverified | Not established | Yes | No (separate) | Partially controlled |

**CG1 — Narrowed, unresolved.** E05 jointly evaluates held-out sizes and a
withheld attacker within one structure. No examined record establishes a
held-out distinct topology family, alone or jointly. Potentially
conflicting and unexamined: Alshamrani (2025, F1); the unrecorded F1
records; 22 unextracted Include A records; the unresolved register.
Falsification search F1 was executed but its record is incomplete.

**CG2 — Narrowed, unresolved.** E04 and E10 contain partially controlled
graph versus non-graph comparisons; E07 and E06 contain size-independent
non-graph policies without a GNN comparison. No examined record
establishes a graph versus size-independent non-graph comparison under
equivalent training conditions. Potentially conflicting and
unexamined: Subramanian & Martin (2026); the unrecorded F2 records.
Falsification search F2 was executed but its record is incomplete.

**CG3 — Outside the current research scope.**

Search saturation: **Not achieved.** Research novelty: **Not established.**

### Proposed Qualified Resolution of OQ-002 (2026-12-14)

**Status: Proposed. Pending researcher approval.** OQ-002 is not resolved
until approved.

**Finding.** The reviewed literature does not support a claim that Aegis
is novel. Graph-based defensive RL, zero-shot transfer to unseen network
sizes, withheld-attacker evaluation, and their pairwise combination
(E05) all have prior work. Two candidate gaps remain unresolved rather
than established, and coverage limitations are recorded in §5.3.

**Resolution.** Aegis proceeds as a **controlled experimental
investigation**, not a novelty claim. It does not claim to be the first
work on any question. Its contribution is a controlled, reproducible
evaluation that the reviewed work does not provide in one study.

**Research question (proposed).**

> Under equivalent training conditions, how does a graph-based defensive
> RL policy compare with a size-independent non-graph policy when
> evaluated zero-shot on network sizes, topology families and attacker
> policies that were excluded from training?

- Terms are as defined in §3, *Post-registration amendments*.
- The approved already-answered condition applies. If later evidence
  meets it, the question is reframed as a replication.
- The result is informative whichever architecture performs better.

**Positioning against prior work.**

- E05: joint held-out sizes and attacker within one CAGE-2 structure;
  specialized MLPs outperformed MPNNs.
- E02, E03, E04, E09, E10: generalization along single dimensions or in
  separate experiments.
- E07: size-independent entity-based Transformer, without a GNN
  comparison.
- E04, E10: partially controlled graph versus non-graph comparisons.

**Conditions attached to the resolution.**

1. Any public description states that novelty was not established.
2. Unresolved records (Subramanian & Martin, Alshamrani, unrecorded F1
   and F2 records, 22 unextracted Include A records and the unresolved
   register) are cited as limitations.
3. AI-assisted provenance is disclosed for all evidence not verified by
   the researcher.
4. The adjacency confound noted under CG2 is carried into Phase 3 as a
   design question, not resolved here.
5. Phase 3 begins only with the researcher's separate explicit
   permission.

`docs/requirements.md` is not changed by this proposal.

**Approval (2026-12-14).** The researcher approved this qualified
resolution as written. This supersedes "Status: Proposed. Pending
researcher approval" above. **OQ-002 is resolved on a qualified basis:**
novelty is not established, CG1 and CG2 remain unresolved, and the
attached conditions apply. Outstanding F1 and F2 record documentation
remains open. Phase 3 has not begun.

### Phase 2 Documentation Closure (2026-12-14)

#### F1 and F2 screening registers

The researcher authorized completing both registers from the previously
supplied results. The supplied material was checked again. It contains:

- **F1:** Aggregate counts only, plus three identified records: F1-R07
  and F1-R12 (possible duplicates of each other; titles not supplied),
  F1-R09 (Ramamurthy & Dhir, Q4-R07) and Alshamrani (2025; record number
  not supplied). The other individual F1 records were never supplied.
- **F2:** Search-result metadata for records 1–10 and aggregate counts.
  Records 11–20 and per-record decisions for records 1–10 (other than
  Tyagi and Shukla) were never supplied.

The missing records are marked **unrecorded**. Both registers remain
**incomplete** and are not reconstructed. The aggregate counts stay as
reported by the researcher.

| Field | F1 | F2 |
|---|---|---|
| Records screened (reported) | 20 | 20 |
| Individual records recorded | 3 identified | 10 (metadata only) |
| Start and end times | Unrecorded | Unrecorded |
| Total reported results | Unrecorded | Unrecorded |
| Status | Incomplete | Incomplete |

#### Research clock — confirmed timestamps

| Timestamp | Basis |
|---|---|
| 2026-12-14 18:37:24 EST, resumption | Taken at resumption |
| 18:47:09 EST, end of general discovery | Logged when discovery was stopped |
| Activity log times | Times results were received, not researcher start or end times |
| 18:57:27 EST, end of evidence collection | Accounting bound (time the documentation request was received); the actual stop was not reported |

The recorded consumption of **143m 08s** uses that bound and is
therefore an upper estimate. It does not exceed the 150-minute budget.
Earlier sessions' clock records are unchanged.

#### Closure review

| Item | Status |
|---|---|
| OQ-001 | Resolved (2026-12-05; `oq-001-simulator-decision.md` §16; requirements note) |
| OQ-002 | Resolved on a qualified basis (`04c3ac3`); requirements note added |
| Pre-registered protocol (`6bd73b3`) | Unchanged; later definitions are dated amendments in §3 |
| Novelty | Not established; no unsupported novelty claim found in this document, `docs/requirements.md` or `README.md` |
| Saturation | Not achieved |
| Limitations | Retained: coverage limitations (§5.3), unresolved register, verification register, incomplete F1 and F2 registers, AI-assisted provenance |
| Phase 3 | Not begun; requires the researcher's explicit permission |

---

## 6. Primary-Source Evidence

### 6.1 Nyberg et al. (2022)

**Title:** Cyber Threat Response Using Reinforcement Learning in Graph-Based Attack Simulations

**DOI:** 10.1109/NOMS54207.2022.9789835

**Primary source:** Published conference paper, retrieved through IEEE
Xplore using NYU Libraries institutional access (see §5.2, N1d).

**Independent technical reviewer verification:** Pending.

#### Evidence Classification

- Evidence category: A-graph.
- Overall evidence level: I — Implemented.
- GNN component evidence level: P — Proposed.
- Unseen network sizes: No.
- Unseen topology families: No.
- Unseen incident scenarios: No.

#### Claim-level evidence

The following claims and locations were extracted by the researcher.
They have not been independently verified by the technical reviewer.

| Claim | Supporting location |
|---|---|
| PPO and DQN were implemented using Ray RLLib | Section II.B, p. 2; Section IV, p. 3 |
| Defender observations consist of a Boolean vector of dimension Na + Ns | Section III.B, p. 2 |
| GNN-based neighbourhood aggregation was proposed rather than implemented | Section VI, p. 4 |
| Experimental graph dimensions were 17 assets, 100 attack steps and 10 flags | Section IV, p. 3; Figure 3, p. 4 |
| Four training configurations were run using seeds [1, 2, 3] | Section IV, p. 3 |
| Reported metrics were collected during training iterations | Section V, p. 3; Figure 3, p. 4 |
| No separate held-out evaluation was reported | Researcher assessment of Sections IV–V and Figure 3 |
| Proper defender baseline policies were missing | Section VI, pp. 3–4 |

Verbatim quotation extracted by the researcher (Section VI, p. 4):

> This may for example be done using graph neural networks (GNNs), to aggregate information about a neighborhood of nodes.

**Interpretation:** the sentence describes GNN-based aggregation as a
possible alternative to the implemented Boolean observation
representation. It is a proposal, so the GNN component is Level P.

#### Summary

Nyberg et al. implemented and trained PPO and DQN defensive agents
in a MAL-based attack graph simulation. The reported experiments use
a graph with 17 assets, 100 attack steps and 10 flags.

The implemented agents received a fixed-dimensional Boolean
observation vector rather than a graph-structured observation.

Reported metrics were collected during training across three random
seeds. No separate held-out evaluation is reported.

The paper demonstrates implemented reinforcement learning for
defensive decision-making in a graph-based simulation. It does not
demonstrate an implemented GNN-based defensive policy or its
generalization.

#### Graph identity across seeds

The reported experimental graph dimensions are 17 assets, 100 attack
steps and 10 flags. Whether the exact same graph instance was reused
across all three random seeds remains unverified.

This uncertainty does not change the overall Level I classification,
because no separate held-out evaluation is reported.

#### Observation noise

The researcher extracted evidence that the observation representation
incorporates noise affecting observations of attack-step states.

The exact terminology used by the authors (TPR, FPR or FNR) and the
interpretation of its numerical parameters have not been verified.
This remains an outstanding verification item. The authors' wording
should be quoted directly once verified.

#### Generalization Assessment

| Dimension | Tested? | Supporting evidence |
|---|---|---|
| Unseen network sizes | No | Sections IV–V report experiments with one graph size. |
| Unseen topology families | No | No held-out topology-family evaluation is reported. |
| Unseen incident scenarios | No | No separate evaluation on scenarios excluded from training is reported. |

Random-seed variation and stochastic episode initialization do not
independently establish generalization to unseen network
configurations or incident scenarios.

#### Limitations

Author-stated:

- (Author) Proper defender baseline policies were missing.
- (Author) Observation-space scalability and realism.
- (Author) Further analysis of observation-noise parameters is needed.

Researcher-identified:

- (Researcher) No separate held-out evaluation is reported.
- (Researcher) Graph identity across random seeds is unverified.
- (Researcher) The exact observation-noise terminology requires verification.

#### Comparison With Palmer et al.

The primary-source findings support the characterization of Nyberg
et al. as proposing GNN-based neighbourhood aggregation for defensive
decision-making.

The distinction is that the authors implemented PPO and DQN using
vector observations, while GNN-based aggregation remained a proposed
alternative.

#### Implications for Aegis

The following concepts are established prior work:

- Reinforcement learning for autonomous defensive decision-making.
- Graph-based cyber defense simulation.
- Balancing defensive effectiveness against asset availability.
- Proposed use of GNNs for neighbourhood information aggregation.

Observation noise in defensive decision-making is not listed here
until its precise characterization in the paper is verified.

Consequently, Aegis cannot claim novelty solely on the basis of
combining graph representations, reinforcement learning and
autonomous cyber defense.

Nyberg et al. do not report implementing a GNN-based defensive
policy or evaluating such a policy across unseen network sizes,
topology families or incident scenarios.

This observation identifies a direction for further literature
investigation, not an established research gap.

A research gap claim remains subject to the remaining fixed queries,
citation tracking, unresolved evidence assessment and mandatory
falsification searches.

#### E01 — Provenance update (2026-12-14)

- Classification: **AI-assisted extraction with targeted researcher
  verification of key findings.**
- The researcher personally read the relevant primary-source sections and
  verified the key findings. The PDF was not necessarily read in full, and
  not every extracted statement was independently verified.
- Scope: This does not establish implementation verification or resolve
  the uncertainties and source inconsistencies recorded above, which are
  all retained.

### E02 — King et al. (2025)

Documentation recovery (entered 2026-12-10 while the research clock was
paused). Not a new extraction or independent source verification.

#### Bibliographic information

- Authors: Isaiah J. King, Benjamin Bowman,
  H. Howie Huang.
- Title: Automated Cyber Defense with Generalizable
  Graph-Based Reinforcement Learning Agents.
- Year: 2025.
- Version: arXiv:2509.16151v1, September 19, 2025.
- Publication status: Preprint version examined.
- Primary source:
  https://arxiv.org/abs/2509.16151
- Implementation repository:
  https://github.com/cybermonic/ACD-With-GraphRL
- Discovery: Q1-R01.
- Duplicate publication record: Q1-R14.
- Category: A-graph / A-general.
- Provisional evidence level: G.
- Evidence basis: Uploaded primary-source PDF.
- Extraction method: AI-assisted.
- Independent researcher verification: Not confirmed.
- Implementation independently audited: No.

The later IEEE publication was identified during
screening but was not compared against the examined
arXiv version.

All findings are attributed to the examined preprint.

#### Problem formulation

Source: Section 3, p. 3.

- Autonomous cyber defense formulated using a
  contextual partially observable Markov decision
  process.
- Environment contexts represent different network
  configurations.
- Objective: Learn defensive policies that transfer
  across network configurations without retraining.

#### Graph representation

Source: Section 4.1, p. 4.

- Attributed graph observation O = (V, E, X).
- Nodes represent network entities.
- Edges represent relationships between entities.
- Node features represent observed entity attributes.
- Graph observations can contain incomplete
  information.
- Defensive actions can target individual nodes
  and edges.
- Observation and action dimensions vary with
  network structure.

The absence of hidden-state leakage has not been
independently established.

#### Policy architecture

Source: Section 4.2, pp. 4–5.

- Reinforcement learning algorithm: PPO.
- Graph encoder: Two-layer graph convolutional
  network (GCN).
- Implementation framework: PyTorch Geometric.
- Actor-critic architecture.

Three graph-based policy variants:

1. Transductive:
   - Concatenates node embeddings into a fixed-size
     representation.
   - Architecture depends on network size.
   - Does not inherently support variable-sized
     network configurations.

2. Naive inductive:
   - Shared node-level action scoring.
   - Graph pooling for graph-level representations.
   - Supports variable numbers of nodes.

3. Attention inductive:
   - Shared node-level scoring conditioned on
     graph-level information.
   - Mean and maximum pooling used to construct
     graph-level representations.
   - Edge action scoring uses source and destination
     embeddings combined through a Hadamard product.
   - Supports variable-size node and edge actions.

Appendix B, pp. 14–15, additionally examines
GCN, GraphSAGE, GAT and GIN architectures.

#### Experimental environments

Source: Table 1 and Section 5.

| Environment | Hosts | Blue agents | Red agents | Actions |
|---|---|---|---|---|
| YAWNING-TITAN | 10–100 | 1 | 1 | 3 node actions |
| CAGE Challenge 2 | 13 default | 1 | 1 | 10 node actions |
| CAGE Challenge 4 | 32–128 | 5 | 1–5 | 4 node and 2 edge actions |

These environments differ in complexity,
observation representations and action spaces.

Results across different simulators are not treated
as a controlled cross-environment transfer
experiment.

#### Experiment 1 — YAWNING-TITAN

Sources: Section 5.1, pp. 6–7;
Appendix C, p. 15.

Environment:
- Erdős–Rényi network generation.
- Node observations include vulnerability and
  compromise indicators.
- Graph connectivity supplied to graph-based
  policies.
- Defensive actions include Restore, Upgrade
  and Sleep.
- Sleep is reported as not implemented in the
  evaluated environment.

Training:
- Training sizes: 10, 20 and 40 nodes.
- Policies trained on a single randomly generated
  graph for each training-size configuration.
- Training budget: 5 million environment steps.

Evaluation:
- 50 newly generated graphs.
- 10 episodes per graph.
- Evaluation without additional training.
- Same-size evaluation on unseen graph instances.
- Separate cross-size evaluation of a policy
  trained on a 40-node graph.

Baselines:
- Standard observation policy.
- Graph observation policy.
- Doorman, a modified DQN approach.
- Transductive graph policy.
- Naive inductive graph policy.
- Attention inductive graph policy.

Table 2: Same-size generalization on 40-node graphs.

| Method | Mean normalized reward |
|---|---:|
| Standard | 0.1683 ± 0.010 |
| Graph Obs | 0.2047 ± 0.013 |
| Doorman | -0.0300 ± 0.007 |
| Transductive | -0.0966 ± 0.000 |
| Naive Inductive | 0.9308 ± 0.004 |
| Attention Inductive | 0.9955 ± 0.002 |

The reported uncertainty values are preserved.
They are not classified as confidence intervals
or independent training-seed uncertainty without
source verification.

Cross-size results, Figure 3:
- Attention inductive policy maintains near-perfect
  performance up to approximately 50 nodes.
- Performance deteriorates at larger sizes.
- Naive inductive policy degrades more gradually
  than the attention inductive policy at larger
  evaluated sizes.

Generalization:
- Unseen graph instances: Yes.
- Unseen network sizes: Yes.
- Distinct unseen topology families: Unverified.
- Held-out attacker policies: Not established
  for this experiment.

The evaluated Erdős–Rényi instances are not
classified as distinct topology families merely
because their sizes or connectivity differ.

#### Experiment 2 — CAGE Challenge 2

Sources: Section 5.2, pp. 7–9;
Appendices A and C.

Environment:
- Default network configuration: 13 hosts.
- Attacker policies: B-Line and Meander.
- Partial observability.
- Host, subnet, connection and file representations.

Training:
- B-Line and Meander sampled with equal probability
  in the main training configuration.
- Training episode length: 100 steps.
- Main text reports 100,000 training episodes.

Source inconsistency:
Appendix A, Table 4, reports 1 million training
episodes for CAGE-2 and CAGE-4.

Both reported quantities are preserved.
The discrepancy is not resolved.

Evaluation:
- Episode horizons of 30, 50 and 100 steps.
- Comparison against established CAGE-2 approaches,
  including Cardiff HPPO and Keeping it RL.
- Default-network evaluation.
- Host-index permutations.
- Additional inter-subnet connections.
- Host additions and removals.
- Separate attacker-policy generalization tests.

Attacker-policy generalization:
- Sleepy attacker variants introduce a 50%
  probability of taking no action.
- These variants are evaluated without additional
  policy training.
- Figure 4 reports evaluation involving the
  transductive policy and CardiffUni.
- Figure 5 separately examines policies trained
  against one attacker and evaluated against both
  B-Line and Meander.

Topology generalization:
- Inductive policies change performance by less
  than 2% under full host-index permutation.
- The transductive policy reports a score of
  approximately -1950.72 under full permutation.
- Additional network connections are evaluated.
- Host additions and removals are evaluated.
- Both inductive approaches struggle when eight
  additional user hosts are introduced.

Permutation invariance is distinguished from
generalization across topology families.

The experiments establish transfer across structural
perturbations and withheld attacker behaviors.

They do not establish a controlled evaluation in
which distinct topology families, network sizes and
attacker policies are all jointly excluded from
the training distribution.

#### Experiment 3 — CAGE Challenge 4

Sources: Section 5.3, p. 10;
Appendix C, pp. 15–17.

- Multi-agent defensive environment.
- Five independently trained attention inductive
  defender policies.
- Randomized subnet configurations per episode.
- Between one and six servers and three and ten
  user hosts per subnet, as reported.
- Variable network size.
- Local observations.
- Limited inter-agent communication.
- Node-level and edge-level defensive actions.
- Edge actions include AllowTraffic and BlockTraffic.
- Reward includes service disruption penalties.
- Authors report fifth overall performance and
  the highest-performing non-heuristic approach
  in the referenced comparison.

Explicit held-out topology-family and attacker-policy
splits remain unverified for this experiment.

Training across randomized network configurations
is not equated with demonstrated generalization
to excluded configurations.

#### Generalization evidence classification

| Dimension | Status | Evidence |
|---|---|---|
| Implemented graph-based RL | Yes | I |
| Unseen network instances | Yes | V |
| Unseen network sizes | Yes | G |
| Unseen structural configurations | Yes | G |
| Unseen attacker policies | Yes | G |
| Host-index permutation robustness | Yes | Experimental |
| Distinct held-out topology families | Unverified | Not established |
| Joint held-out sizes and attacker policies | Unverified | Not established |
| Joint held-out sizes, families and attacker policies | Unverified | Not established |
| Zero-shot policy transfer | Yes | G |
| Size-independent non-graph comparator under matched joint shifts | Unverified | Not established |
| Real-world deployment | No | Simulation evaluation |

Overall provisional evidence level: G.

Joint generalization is not inferred merely because
individual generalization dimensions are tested
in separate experiments.

"Unverified" is not evidence that an experiment
was definitively absent.

#### Author-stated limitations

Source: Section 6, p. 10.

- Evaluated graphs remain relatively small compared
  with realistic enterprise networks.
- Computational scaling remains a concern.
- Simulation-to-real transfer requires further work.
- More complex edge and global actions require
  investigation.
- Multi-agent communication and coordination
  remain research directions.

#### Researcher-identified limitations

These are provisional AI-assisted assessments,
not independently verified conclusions:

- Explicit held-out topology-family splits are
  not established.
- Joint three-dimensional distribution-shift
  evaluation is not established.
- A matched size-independent non-graph comparison
  under joint distribution shifts is not established.
- Independent training seed count requires checking.
- Interpretation of reported uncertainty requires
  checking.
- Observation leakage has not been audited.
- CAGE training-duration reporting is inconsistent.
- The later IEEE version has not been compared.
- Repository implementation has not been audited.

#### Novelty implications

E02 provides prior evidence for:

1. Graph-based RL for autonomous cyber defense.
2. Inductive variable-size defensive policies.
3. Graph-based node-level and edge-level actions.
4. Zero-shot generalization across unseen graphs.
5. Zero-shot generalization across network sizes.
6. Generalization to withheld attacker behaviors.
7. Robustness to network structural perturbations.
8. Graph-based multi-agent defensive policies.

Aegis must not claim any of these individual
contributions as unexplored research directions.

The remaining candidate direction concerns
controlled generalization across jointly held-out
network sizes, topology families and attacker
policies, with size-independent non-graph
comparators under matched experimental conditions.

E02 does not establish novelty for that direction.

Its findings remain provisional pending independent
verification and targeted falsification.

#### Candidate research question

The existing candidate is retained:

"To what extent does graph-based reinforcement
learning improve autonomous cyber defense
generalization across jointly held-out network
sizes, topology families, and attacker policies
compared with size-independent non-graph policies
under equivalent training conditions?"

Status: Unresolved. The candidate gap assessment is
not finalized until E06 and E07 have also been entered.

#### Flags for later verification

- Training-duration discrepancy: main text 100,000 episodes vs
  Appendix A, Table 4, 1 million episodes (CAGE-2 and CAGE-4).
- Meaning of reported ± values (Table 2).
- Independent training seed count.
- Observation leakage (not audited).
- Correspondence between the examined arXiv v1 and the later IEEE
  version (Q1-R14).
- CAGE-4 held-out topology-family and attacker-policy splits.
- Repository implementation (not audited).

#### E02 — Status

- E02 documentation recovery: **Complete.**
- Not counted as a new publication discovery.

### E03 — Sandoval et al. (2025)

- Screening ID: Q2-R13
- Title: An Attentive Graph Agent for Topology-Adaptive Cyber Defence
- Authors: Ilya Orson Sandoval, Isaac Symes Thompson,
  Vasilios Mavroudis, Chris Hicks
- Source: https://arxiv.org/abs/2501.14700
- Version examined: arXiv v3, February 18, 2025
- Publication status: Preprint version examined
- Evidence basis: Uploaded primary-source PDF, 17 pages
- Category: A
- Sub-tags: A-graph, A-general
- Overall evidence level: G

#### Focused evidence extraction

| Dimension | Evidence | Reference |
|---|---|---|
| Training networks | Custom CybORG CAGE 2 environment; Scenario 2; hierarchical User, Enterprise and Operational subnets | §4, §6 |
| Evaluation networks | Six modified configurations created by adding or removing user hosts from Scenario 2 | Figure 7, p. 10 |
| Topology families | Evaluation retains the same hierarchical subnetwork structure | §6, §8 |
| Attacker policies | Fixed Meander attacker; no held-out attacker evaluation reported | §4.1, §6 |
| Baselines | Untrained random policy and locally trained GAT policies for each network configuration | Figures 6–7 |
| Fixed-input MLP baseline | Discussed but not experimentally compared in reported results | §2, §6 |
| Size-independent non-graph baseline | Entity-based RL discussed as related work but not experimentally compared | §2, §6 |

#### Architecture and methodology

- RL algorithm: REINFORCE
- Architecture: Two-layer GAT
- Intermediate node embedding dimension: 3
- Optimizer: Adam
- Learning rate: 0.01
- Episodes per batch: 1,000
- Optimizer iterations: 300
- Episode length: 30 steps
- Observation: Directed attributed graph
- Node features: Subnet enumeration, number of open
  ports, malicious-file indicator
- Edge features: Number of open connections
- Global features: Previous action and reported success
- Action representation: Per-host action scores and
  aggregated global action scores
- References: §4.4, §5, §6, Figure 5

#### Generalization evidence

| Dimension | Status | Evidence level |
|---|---|---|
| Implemented graph-based defensive RL | Yes | I |
| Unseen network sizes | Yes | G |
| Modified structures within the same topology family | Yes, coupled with size variation | G |
| Distinct unseen topology families | No reported evaluation | Not established |
| Unseen attacker policies | No reported evaluation | Not established |
| Joint held-out sizes, families and attacker policies | No reported evaluation | Not established |
| Unexpected runtime connections | Qualitative resilience reported; controlled limits not quantified | Unverified as a held-out generalization dimension |

Overall evidence level: G.

#### Results

Figure 6 compares trained and untrained policies
in Scenario 2.

Figure 7 compares a foreign policy trained on
Scenario 2 against locally trained policies across
modified network configurations.

The authors report:

- Comparable median final rewards.
- Comparable interquartile ranges.
- Increased performance variability in more
  divergent configurations.
- Zero-shot generalization across network sizes
  within similar structural distributions.

Do not invent exact numerical values from the
distribution plots.

#### Author-stated limitations

References: §7–8, pp. 8–10.

- Unexpected simulator connections can deviate
  from the configured network structure.
- Reliance on expected structural patterns can
  become detrimental when actual connectivity differs.
- Limits of resilience to structural changes
  remain unquantified.
- Generalization under differences in local
  graph structure is not guaranteed.
- Prior knowledge of network layout may be
  incomplete in realistic environments.
- Simulation-to-real applicability remains open.

#### Researcher-identified limitations

- Evaluation changes network size through user-host
  additions and removals within a common hierarchy.
- Distinct graph-generating topology families are
  not experimentally compared.
- The attacker policy remains fixed.
- No direct comparison against a size-independent
  non-graph policy is reported.
- No joint factorial evaluation across network size,
  topology family and attacker policy is reported.
- Independent training seed count remains unverified.
- Implementation repository has not been audited.

#### Implications for OQ-002

Sandoval et al. establish prior experimental work on:

- GAT-based autonomous cyber defence.
- Low-level directed graph observations.
- Variable-sized defensive action spaces.
- Zero-shot generalization to unseen network sizes.
- Adaptation to structural changes within a
  common hierarchical topology.

These cannot independently establish Aegis's novelty.

The following candidate research directions remain
unresolved:

1. Generalization across distinct held-out topology
   families.
2. Joint generalization across held-out network sizes,
   topology families and attacker policies.
3. Controlled comparison against size-independent
   non-graph defensive policies.

Do not interpret these observations as proof that
no other publication addresses these questions.

#### Extraction status

- Sandoval et al. extraction: **Complete.**
- Completion timestamp: Pending researcher confirmation.
- Next extraction: Chen et al. (Q2-R12), ready to begin.
- Evidence ID E02: Not assigned in this document as of this entry.

#### E03 — Provenance update (2026-12-14)

- Classification: **AI-assisted extraction with targeted researcher
  verification of key findings.**
- The researcher personally read the relevant primary-source sections and
  verified the key findings. The PDF was not necessarily read in full, and
  not every extracted statement was independently verified.
- Scope: This does not establish implementation verification or resolve
  the uncertainties and source inconsistencies recorded above, which are
  all retained.

### E04 — Chen et al. (2025)

- Screening ID: Q2-R12
- Title: Topology-Adaptive Network Defense Leveraging
  Graph Attention Network v2 and Multi-Task Learning:
  A Generalization Approach
- Authors: Juan Chen, Ling Chen, Zhanfeng Wang,
  Hanye Wang
- Publication: 2025 7th International Conference on
  Electronic Engineering and Informatics (EEI)
- Pages: 759–765
- DOI: 10.1109/EEI67650.2025.11334863
- Source: https://doi.org/10.1109/EEI67650.2025.11334863
- Publication status: Published IEEE conference paper
- Evidence basis: Uploaded primary-source PDF, 7 pages
- Category: A
- Sub-tags: A-graph, A-general
- Overall evidence level: G

Change Q2-R12 from Unclear to Included A following
full-text confirmation of PPO-based defensive RL.

#### Architecture and methodology

References: §II.A–D, §III.A, Figure 1.

- Simulator: CybORG.
- RL algorithm: PPO.
- Architecture: GATv2 Actor-Critic.
- Graph representation: Undirected asset communication
  graph.
- Node features: One-hot encoded abstract states.
- Edge representation: Edge index matrix.
- Edge attributes: Described as unused in §II.A,
  although included in the formal state tuple.
- Action representation: Node-level policy outputs
  with object and action-type masks.
- Critic: Global graph representation.
- Training: Shared policy trained across parallel
  network configurations.
- Training episodes: 10,000 per model.
- Episode length: 30 steps.
- Evaluation episodes: 1,000 per topology.
- Attacker policy: Meander.
- Baselines: MPNN, flattened-vector PPO, GATv2,
  and GAT.
- Metrics: Average Reward and Perfect Episode Rate.

#### Training and evaluation separation

References: §III.A.2, Table I, Figure 2.

Training configurations:
- S4
- S8
- S9
- S10

Testing configurations:
- S1
- S2
- S3
- S4
- S5
- S6
- S7

Strictly held-out configurations:
- S1
- S2
- S3
- S5
- S6
- S7

Training/test overlap:
- S4

Device counts derived from Table I:

| Configuration | Listed devices | Assignment |
|---|---:|---|
| S1 | 15 | Test only |
| S2 | 14 | Test only |
| S3 | 13 | Test only |
| S4 | 12 | Train and test |
| S5 | 11 | Test only |
| S6 | 10 | Test only |
| S7 | 9 | Test only |
| S8 | 12 | Train only |
| S9 | 12 | Train only |
| S10 | 12 | Train only |

Counts represent listed hosts and servers, including
the defender device, rather than independently
verified graph node counts.

All four training configurations contain 12 listed
devices but differ in their subnet device distributions.

The six held-out configurations vary in device count.

The paper describes seven unseen configurations,
but S4 is explicitly used during training.

Do not classify S4 as unseen.

The experiments retain a common three-subnet
organizational structure. Distinct held-out topology
families are not established.

#### Experimental results

References: §III.B–C, Tables II–IV.

| Model | Mean average reward |
|---|---:|
| GATv2-MTL | -3.065 |
| GATv2 | -4.181 |
| GAT | -5.083 |
| MPNN | -4.739 |

The authors report:

- 35.3% mean average reward improvement over MPNN.
- 26.7% improvement over GATv2.
- 39.7% improvement over GAT.
- 58.3% relative average PER improvement over MPNN,
  based on reported rounded aggregate percentages.

Results from Tables III–IV:

| Scenario | GATv2-MTL reward | MPNN reward | PPO reward | GATv2-MTL PER | MPNN PER | PPO PER |
|---|---:|---:|---:|---:|---:|---:|
| S1 | -6.470 | -7.713 | -7.490 | 0% | 0% | 0% |
| S2 | -4.739 | -6.523 | -5.367 | 4% | 2% | 5% |
| S3 | -2.456 | -5.501 | -2.673 | 50% | 3% | 2% |
| S4 | -4.138 | -5.013 | -4.303 | 9% | 0% | 4% |
| S5 | -2.657 | -6.599 | -4.136 | 20% | 0% | 11% |
| S6 | -0.591 | -1.402 | -0.012 | 90% | 66% | 99% |
| S7 | -0.391 | -0.424 | 0.000 | 94% | 95% | 100% |

GATv2-MTL outperforms MPNN on average reward
across all seven reported configurations.

PPO outperforms GATv2-MTL on average reward
and PER in S6 and S7.

The paper does not report a macro-average for PPO.

Do not claim universal superiority over PPO.

#### Generalization evidence

| Dimension | Status | Evidence level |
|---|---|---|
| Implemented graph-based defensive RL | Yes | I |
| Unseen network sizes | Yes | G |
| Unseen network configurations | Yes, six explicitly held-out configurations | G |
| Multi-topology training | Yes | I |
| Distinct unseen topology families | Not established | Unverified |
| Unseen attacker policies | No reported evaluation | No |
| Joint held-out size, family and attacker evaluation | Not established | No reported evaluation |
| Size-independent non-graph baseline | Not established | Unverified |

Overall evidence level: G.

#### Author-stated future work

Reference: §IV.

- Adversarial training between offensive and
  defensive agents.
- Improving robustness against more complex
  attack scenarios.

#### Researcher-identified limitations

1. Training/test configuration overlap:

   S4 is included in both sets despite the paper
   describing seven unseen configurations.

   Classify only six configurations as strictly
   held out.

2. Architecture and training-diversity confound:

   GATv2-MTL is trained on four configurations,
   whereas GATv2, GAT and comparison baselines
   are described as trained on S4.

   Equal total episode counts do not establish
   equal exposure to topology diversity.

   No complete factorial ablation across graph
   architecture and training diversity is reported.

3. Fixed attacker policy:

   Meander is used in the reported experiments.
   Stochastic attack trajectories do not constitute
   held-out attacker-policy evaluation.

4. Topology-family generalization:

   The configurations are derived from a common
   CybORG network structure.

   Generalization across independently defined
   graph-generating families is not established.

5. Non-graph baseline:

   Flattened-vector PPO is included, but a
   size-independent non-graph policy is not
   established.

   The precise mechanism enabling flattened PPO
   evaluation across varying input sizes remains
   unverified.

6. Reproducibility:

   Independent training seed counts, complete
   hyperparameters and implementation details
   remain unverified.

   Figure 3's moving-average standard deviation
   must not be interpreted as independent-seed
   uncertainty without further evidence.

7. Reporting inconsistency:

   The ablation discussion reports -3.063,
   whereas Tables II and III report -3.065.

   Use -3.065 as the tabulated value and retain
   the discrepancy in the evidence record.

8. Runtime topology changes:

   Cross-configuration evaluation is established.
   Controlled within-episode topology mutation
   experiments are not established.

#### Citation-tracking candidate

Reference [11] identifies:

Nyberg, J., and Johnson, P. (2024).
Structural Generalization in Autonomous Cyber
Incident Response with Message-Passing Neural
Networks and Reinforcement Learning.

2024 IEEE International Conference on Cyber
Security and Resilience (CSR), pp. 282–289.

This is a separate publication from Nyberg
et al. (2022), recorded as E01.

Flag it as a high-priority potentially conflicting
primary source for citation tracking.

Do not infer its experimental findings from
Chen et al.'s characterization.

Do not mark it as full-text examined.

#### Implications for OQ-002

Chen et al. establish prior experimental work on:

- GATv2-based defensive reinforcement learning.
- PPO with graph-based network observations.
- Shared policies trained across multiple
  network configurations.
- Zero-shot generalization to held-out network
  sizes and configurations.
- Comparisons against graph and conventional
  flattened-vector RL baselines.

These cannot independently establish Aegis's novelty.

Candidate unresolved research directions:

1. Joint generalization across independently
   held-out network sizes, topology families
   and attacker policies.

2. Isolating the effect of graph structure
   through comparisons against size-independent
   non-graph policies under equivalent training
   distributions and computational budgets.

3. Measuring generalization under controlled
   within-episode topology changes.

These are candidate directions, not established
literature gaps.

#### Extraction status

- Chen et al. extraction: **Complete.**
- Completion timestamp: Pending researcher confirmation.

#### E04 — Provenance update (2026-12-14)

- Classification: **AI-assisted extraction with targeted researcher
  verification of key findings.**
- The researcher personally read the relevant primary-source sections and
  verified the key findings. The PDF was not necessarily read in full, and
  not every extracted statement was independently verified.
- Scope: This does not establish implementation verification or resolve
  the uncertainties and source inconsistencies recorded above, which are
  all retained.

### E05 — Nyberg and Johnson (2024)

#### Bibliographic information

- Authors: Jakob Nyberg and Pontus Johnson
- Title: Structural Generalization in Autonomous
  Cyber Incident Response with Message-Passing
  Neural Networks and Reinforcement Learning
- Venue: 2024 IEEE International Conference on
  Cyber Security and Resilience (CSR)
- Pages: 282–289
- DOI: 10.1109/CSR61664.2024.10679456
- Publication status: Published conference paper
- Discovery: Backward citation from Chen et al. (2025)
- Category: A-graph / A-general
- Evidence level: G
- Source: Full primary-source PDF obtained through
  NYU Libraries
- Repository:
  https://github.com/kasanari/incident-response-rl-gnn
- Repository implementation independently audited: No

#### Architecture and environment

Source: Sections II–III, pp. 283–286.

- Environment: Modified CybORG / CAGE-2.
- Graph: Homogeneous undirected graph.
- Nodes: Hosts and routers.
- Edges: Network connections.
- Host features: Observed activity and attacker
  access privileges, encoded as four binary values.
- Router features: Fixed inactive and uncompromised.
- Routers excluded from defensive action space.
- RL algorithm: PPO.
- Architecture: Symbolic Relational Deep
  Reinforcement Learning (SR-DRL).
- Graph encoder: Message-passing neural network.
- Variants: Local and global MPNNs.
- Evaluated message-passing depths: 2, 3 and 4.
- Local message aggregation: Max aggregation.
- Global graph aggregation: Attention-based.
- Policy: Factorized node and command selection.
- Local policy uses node representations during
  inference and graph representation for the critic
  during training.
- Global policy incorporates graph-level information.
- Frameworks: PyTorch Geometric and Stable Baselines 3.
- Environment modifications:
  - Removed attacker starting host from defender
    action space.
  - Removed decoy deployment actions.

Do not assume absence of hidden-state leakage without
auditing the underlying observation wrapper.

#### Training and evaluation

Source: Section IV, p. 286.

- Original network: 16 hosts.
- Six additional variants generated through
  progressive removal of eligible hosts.
- Evaluation sizes: 10, 11, 12, 13, 14, 15, 16.
- MPNN training size: 13 hosts.
- Six held-out network sizes.
- Training attacker: Meander.
- Evaluation attackers: Meander and B-Line.
- B-Line explicitly withheld during training.
- Training episode length: 50 steps.
- Evaluation episode lengths: 30, 50 and 100 steps.
- Training budget: 500,000 environment steps per agent.
- Evaluation repetitions: 1,000 episodes for each
  combination of attacker, episode length and agent
  on the evaluated network variants.
- Zero-shot evaluation: Yes.
- Baselines:
  - Seven separately trained size-specific MLP agents.
  - Untrained MLP agents.
- Size-independent trained non-graph baseline:
  Not reported.
- Independent training seed count: Unverified.

#### Quantitative results

Source: Section V, Tables I–II, pp. 287–288.

| Agent | Perfect rounds | Sum average reward |
|---|---:|---:|
| MPNN-G-2 | 8% | -154 ± 42 |
| MPNN-G-3 | 25% | -270 ± 252 |
| MPNN-G-4 | 1% | -172 ± 63 |
| MPNN-L-2 | 2% | -136 ± 22 |
| MPNN-L-3 | 18% | -113 ± 63 |
| MPNN-L-4 | 31% | -150 ± 99 |
| Trained MLP ensemble | 39% | -78 ± 42 |
| Untrained MLP ensemble | 0% | -2104 ± 605 |

- Perfect round: Episode without negative reward.
- Results aggregated over network sizes, attacker
  policies and episode lengths.
- MPNN-L-3 achieves the highest aggregate reward
  among MPNN variants.
- MPNN-L-4 achieves the highest perfect-round
  percentage among MPNN variants.
- Specialized MLP ensemble performs better overall.
- MPNNs outperform the untrained MLP baseline.
- Local MPNNs outperform their corresponding global
  variants in aggregate reward.
- Authors caution that high variance limits the
  strength of conclusions.
- MLP training time: Approximately 4 minutes/model.
- MPNN training time: Approximately 40 minutes/model.
- Interpretation of reported ± quantities:
  Do not label as confidence intervals or independent
  seed uncertainty without further verification.

#### Generalization classification

| Dimension | Status | Evidence |
|---|---|---|
| Unseen network sizes | Yes | G |
| Unseen structural configurations | Yes | G |
| Distinct unseen topology families | Unverified | Not established |
| Unseen attacker policies | Yes | G |
| Joint unseen sizes and attacker policies | Yes | G |
| Joint unseen sizes, families and attacker policies | Unverified | Not established |
| Size-independent trained non-graph comparison | No reported comparison | Not established |
| Zero-shot transfer | Yes | G |

The evaluation combines network variants, attacker
policies and episode lengths. Therefore, the joint
evaluation of unseen sizes and a withheld attacker
policy is established.

However, the network variants derive from a common
CAGE-2 network structure. Do not classify host
removal as evidence of distinct topology-family
generalization.

#### Author-stated limitations

Sources: Sections V and VII, pp. 286–289.

- High evaluation score variability.
- Limited hyperparameter exploration.
- Generalized MPNNs underperform specialized MLPs
  in aggregate.
- MPNN training is approximately ten times slower
  per model.
- Relational representations do not directly
  address changes in opponent-induced dynamics.
- The theoretical optimality of learned policies
  remains unknown.
- Simplified CAGE-2 observations omit information
  needed for certain defensive actions.
- Future work should investigate unwrapped
  observations closer to real IDS output.

#### Researcher-identified limitations

- No independently defined held-out topology
  families reported.
- No trained size-independent non-graph comparator
  reported.
- Independent training seed count unverified.
- Joint OOD-specific results are not separately
  isolated in the aggregate Table II metrics.
- Hidden-state leakage not independently audited.
- Figure 5 legend states training with 10 hosts,
  while Section IV, Figure 5 caption, Table I and
  Table II state training with 13 hosts.

Figure 5 discrepancy: recorded. Use 13 hosts as the
consistently documented experimental setup, subject
to implementation verification.

#### Novelty implications

This paper establishes prior work on:

1. Graph-based RL for autonomous cyber defense.
2. Zero-shot transfer across unseen network sizes.
3. Evaluation against withheld attacker policies.
4. Joint evaluation across unseen network sizes
   and a withheld attacker policy.

Do not claim any of these individually, or the
combination of unseen sizes and attacker policies,
as an unexplored research gap.

The following candidate research question remains
unresolved:

"To what extent does graph-based reinforcement
learning improve autonomous cyber defense
generalization across jointly held-out network
sizes, topology families, and attacker policies
compared with size-independent non-graph policies
under equivalent training conditions?"

Retain this as a candidate only.

Reject or refine it if subsequent evidence
establishes an equivalent prior evaluation.

#### Accounting

- E05 is a separate backward-citation discovery.
- Not counted within Q1–Q6, FC1 or FC2.
- E05 full-text extraction: **Complete.**
- Completion timestamp: Pending researcher confirmation.

#### E05 — Provenance update (2026-12-14)

- Classification: **AI-assisted extraction with targeted researcher
  verification of key findings.**
- The researcher personally read the relevant primary-source sections and
  verified the key findings. The PDF was not necessarily read in full, and
  not every extracted statement was independently verified.
- Scope: This does not establish implementation verification or resolve
  the uncertainties and source inconsistencies recorded above, which are
  all retained.

### E06 — Molina-Markham et al. (2025)

Documentation recovery (entered 2026-12-14 from previously collected
extraction notes while the research clock was paused).

- Title: Training RL Agents for Multi-Objective Network Defense Tasks
- Source: https://arxiv.org/abs/2505.22531
- Version: arXiv v2, June 13, 2025
- Discovery: FC1-R15
- Category: A-general
- Provisional evidence level: G
- Extraction: AI-assisted
- Independent researcher verification: Not confirmed

#### Methodology

- Environment: FARLAND.
- Algorithm: PPO using RLlib.
- Policy network: Four fully connected layers of 128 units.
- Value network: Four fully connected layers of 256 units.
- Activation: ReLU.
- Fixed-size normalized aggregate observations.
- Semantic defensive actions with heuristic target selection.
- Dynamic difficulty-based curriculum inspired by open-ended learning.
- 43 goal-metric pairs represented using PDDL.

#### Experimental results

- Evaluation on 200-host networks.
- 100 evaluation episodes.
- Five million training simulation steps for the Figure 5 comparison.
- Dynamic training included exfiltration and ransomware tasks.
- Single-attacker DoS was withheld from dynamic training.
- The dynamically trained policy outperformed the policy trained specifically against DoS on the DoS evaluation task.
- Fixed-task training achieved better QoS without an active attack.
- Semantic action representations improved learning compared with larger host-parameterized action spaces.

#### Generalization dimensions

| Dimension | Status |
|---|---|
| Held-out attacker scenario | Yes |
| Held-out network sizes | Unverified |
| Held-out topology families | Unverified |
| Joint three-dimensional generalization | Unverified |
| Size-independent non-graph policy | Yes |
| Direct GNN comparison | Not established |

#### Limitations

- Heuristic target selection differs from learned node-level action selection.
- Independent training seed count remains unverified.
- Observation leakage has not been audited.
- Matched GNN comparison is not established.
- Optimal task-selection strategies remain an open question.
- Replication source code was forthcoming at publication.

#### Novelty implications

E06 establishes prior evidence for curriculum-based
defensive generalization to withheld attacker scenarios
using non-graph reinforcement learning.

It does not establish a controlled comparison between
graph-based and size-independent non-graph policies
under jointly held-out network sizes, topology families
and attacker policies.

CG1 and CG2 remain unresolved.

#### Evidence provenance

- Original extraction: AI-assisted (2026-12-10, 19:53–19:54 EST).
- The PDF was subsequently inspected by AI. Date, duration and which
  statements above depend on that inspection: Not recorded.
- Independent researcher verification: Not confirmed.

#### E06 — Status

- E06 documentation recovery: **Complete.**
- Not counted as a new publication discovery (FC1-R15).

#### E06 — Updated generalization assessment (2026-12-14 session)

Provenance: AI-assisted source inspection. Independent researcher verification: Not performed.

#### Training Network Sizes & Topologies vs. 200-Host Evaluation

* **Dynamic Training (Curriculum):** Across curriculum levels 0 to 45, the maximum number of subnets scales from **2** (at level 0) up to **5** (from level 3 onward), and the maximum hosts per subnet scales linearly from **5** (at level 0) up to **40** (from level 35 onward), sampling values between the level-0 minimum and the current level's maximum. At the highest curriculum levels (levels 35–45), the maximum network size reaches **5 subnets × 40 hosts per subnet = 200 hosts** (matching the 200-host evaluation scale).
* **Goal-Curriculum / Uniformly Sampled Comparison (§4.3):** For the 11-goal comparison where parameters were sampled uniformly at random from consistent sets, networks had **2 to 5 subnets** with **5 to 20 hosts per subnet** (i.e., **10 to 100 hosts** total).
* **Fixed Training Baseline (§4.1 & §4.2):** Fixed task selection keeps the task definition constant throughout training using a task representative of the testing task (the 200-host network).
* **Network Topology Details:** Aside from parameterizing networks by the **number of subnets** and the **number of hosts per subnet** (plus initial host connectivity/packet forwarding rules in $I$ and gray/red traffic configurations), the paper does not specify named graph topology families (e.g., Erdős–Rényi, star, or hierarchical enterprise templates).



#### Multi-Attacker or Distributed DoS (DDoS) in Training Tasks

* **Distributed DoS (DDoS):** **Yes.** In **§3.2** and **§4.4**, the paper explicitly lists **DDoS** (alongside Exfiltration, Ransomware, and DoS) as one of the four red-agent attack goals/TTPs used to define training tasks (with **§4.2** noting that for the DoS generalization experiment specifically, a single-attacker **DoS** task was held out of dynamic training while other TTPs were included).
* **Multi-Attacker:** The task representation $N = (I, \{\pi_{g_i}\}, \{\pi_{r_j}\}, f)$ formally allows a set of red-agent policies $\{\pi_{r_j}\}$ and tracks multiple initially compromised hosts ("number of RATs"), and DDoS is included in the training TTP set; however, the paper does not specify multi-agent/coordinated multi-attacker setups in the experimental descriptions (referring instead to "a red agent" / "red agent id" in the evaluation plots).

Assessment (V9):

- Held-out network sizes: **Not established.** Dynamic training reaches
  200 hosts, the evaluation size.
- Withheld attacker: The single-attacker DoS task was held out, but DDoS
  was among the training goals. Under the approved definition this is
  provisionally a **policy-variant shift**, not a distinct attacker
  strategy. The earlier "Yes (G)" attacker rating is retained as
  recorded but is **weakened**.
- Topology families: Not specified by the paper. Not established.
- E06 does not conflict with CG1 or CG2 as currently scoped.

### E07 — Symes Thompson et al. (2024)

Documentation recovery (entered 2026-12-14 from existing notes while the
research clock was paused). Not a new extraction or independent source
verification.

#### Bibliographic information

- Authors: Isaac Symes Thompson, Alberto Caron,
  Chris Hicks, Vasilios Mavroudis.
- Affiliation: Alan Turing Institute.
- Title: Entity-based Reinforcement Learning for
  Autonomous Cyber Defence.
- Year: 2024.
- Publication: ACM AutonomousCyber '24.
- Pages: 56–67.
- DOI: 10.1145/3689933.3690835.
- Primary source:
  https://doi.org/10.1145/3689933.3690835
- Discovery: Q3-R01.
- Duplicate records: Q4-R01, Q6-R05, FC2-R12.
- Category: A-general.
- Provisional evidence level: G.
- Evidence basis: Previously uploaded primary-source PDF.
- Extraction method: AI-assisted.
- Independent researcher verification: Not confirmed.
- Implementation independently audited: No.

The published ACM version is dated 2024.
Preserve the historical 2023 screening metadata
with the bibliographic correction already recorded.

#### Research objective

Investigate whether entity-based reinforcement
learning can produce autonomous cyber defense
policies that operate across network configurations
with different numbers of hosts without retraining.

#### Experimental environment

- Simulator: YAWNING-TITAN.
- Network generation: Erdős–Rényi random graphs.
- Edge probability: 0.1.
- Connectivity enforced through graph postprocessing.
- One randomly selected attacker entry node.
- Fixed attacker configuration.
- Episode length: 100 steps.
- Reward based on the proportion of uncompromised
  network nodes.
- Maximum cumulative episode reward: 100.

The environment does not establish evaluation
across distinct network topology families.

#### Observation representation

The entity-based policy receives a variable-length
collection of network node entities.

Node attributes include:

- Vulnerability.
- Boolean compromise status.

Important distinctions:

- Network adjacency is not supplied to the policy.
- No explicit graph message passing is implemented.
- Nodes use a common entity type.
- Compromise status is directly represented.
- Action masking is not reported in the existing notes.

The observation representation therefore does not
establish realistic partial observability equivalent
to Aegis's proposed requirements.

Hidden-state leakage has not been independently
audited.

#### Entity-based policy architecture

- Framework: Entity Gym.
- Architecture: RogueNet Transformer.
- Two Transformer blocks.
- Shared single-layer MLP entity encoder.
- Normalization and ReLU activation.
- Variable-length entity representations.
- Global self-attention between entities.
- Reinforcement learning algorithm: PPO.
- Training framework: Entity Neural Network Trainer,
  derived from CleanRL.

The architecture supports variable numbers of
entities without requiring a fixed-size flattened
network representation.

Although self-attention models relationships
between entities, the policy does not explicitly
consume network adjacency.

Classify this as a size-independent non-graph
policy for the purposes of the candidate research
question.

Do not classify it as a conventional GNN.

#### Action representation

The policy uses learned action selection with:

- A global categorical action-type head.
- An entity-selection head for choosing the
  target node.
- A dummy defender entity supporting the
  action representation.

Defensive actions include:

1. Reduce Vulnerability.
2. Restore Node.

Each action targets one network node per step.

The target-selection mechanism is learned rather
than relying on a manually designed heuristic
mapping from semantic actions to nodes.

This makes the entity-based policy particularly
relevant as a potential size-independent non-graph
comparison architecture.

#### Baselines

The experimental comparison includes:

1. Entity-based Transformer policy trained using PPO.
2. Conventional fixed-input MLP policy trained using
   Stable-Baselines3 PPO.

A direct experimental comparison against a GNN
policy is not reported in the existing notes.

Consequently:

- E07 demonstrates non-graph variable-size
  generalization.
- E07 does not establish whether explicit graph
  connectivity or graph message passing improves
  generalization relative to entity self-attention.
- E07 does not establish the superiority of
  Transformers over GNNs.

The two policy architectures also use different
PPO implementations, creating a potential
experimental confound.

#### Training conditions

Two training regimes are evaluated:

1. Static:
   - A fixed network graph.
   - Attacker entry node varies.

2. Random:
   - A newly generated network graph per episode.

Training network sizes:

- 10 nodes.
- 20 nodes.
- 40 nodes.

Each policy is trained at one network size.

Experimental design:

- 2 policy architectures.
- 2 network generation regimes.
- 3 training network sizes.
- 3 random seeds.

Total: 36 trained policies.

The existing notes indicate a common factorial
experimental design across architectures.

However:

- Whether paired architectures received identical
  graph instances: Not in notes.
- Whether identical environment random-number
  streams were used: Not in notes.
- Whether PPO hyperparameters were fully matched:
  Not in notes.
- Whether model parameter counts were matched:
  Not in notes.
- Whether computational budgets were matched:
  Not in notes.

Do not describe the comparison as fully controlled
under equivalent training conditions.

#### Training-budget inconsistency

The existing notes record:

- 10 million training steps.
- 10,000 episodes.
- 100 steps per episode.

These quantities are inconsistent:

10,000 × 100 = 1,000,000 steps.

Preserve the reported quantities as an unresolved
source discrepancy.

Do not silently substitute one training budget
for the other.

Independent verification is required.

Training evaluation is reported at intervals of
10,000 environment steps.

#### Generalization evaluation

Source: Section 6.2 and Table 1, as recorded
in the previous extraction notes.

Three entity-based policies from the Random
training regime were selected:

- Policy trained on 10-node networks.
- Policy trained on 20-node networks.
- Policy trained on 40-node networks.

Each policy was evaluated on:

- 10-node networks.
- 20-node networks.
- 40-node networks.

This produces nine training/evaluation size
combinations.

Evaluation used 1,000 randomly generated test
episodes per combination.

No additional policy training was performed
during the reported zero-shot evaluation.

The exact policy-selection procedure across
the three training seeds is not in notes.

#### Quantitative results

Table 1: Mean cumulative episode reward.

| Training size | Test: 10 | Test: 20 | Test: 40 |
|---|---:|---:|---:|
| 10 nodes | 93.840 | 96.279 | 97.591 |
| 20 nodes | 93.764 | 96.233 | 95.499 |
| 40 nodes | 92.848 | 96.254 | 97.601 |

Table 1: Reported standard deviations.

| Training size | Test: 10 | Test: 20 | Test: 40 |
|---|---:|---:|---:|
| 10 nodes | 1.523 | 0.547 | 0.188 |
| 20 nodes | 1.230 | 0.415 | 0.333 |
| 40 nodes | 7.655 | 0.454 | 0.162 |

These values are recovered from the previous
AI-assisted extraction and remain unverified
by the researcher.

The standard deviations describe reported
evaluation variability.

Do not interpret them as confidence intervals
or independent training-seed uncertainty.

#### Interpretation of results

- Entity-based policies transfer across network
  sizes without retraining.
- Policies trained on smaller networks achieve
  high rewards on larger networks.
- Policies trained on larger networks also
  transfer to smaller networks.
- The 40-node-trained policy exhibits substantially
  greater variability when evaluated on 10-node
  networks.
- The minimum recorded reward for that combination
  is 16.100.

High average reward therefore does not establish
uniformly reliable generalization.

The normalized reward and fixed attacker
configuration may make larger networks easier
under the evaluated environment.

Do not interpret larger-network rewards as
unconditional evidence that larger networks
are easier to defend.

#### Additional source inconsistency

The previous extraction notes identify a
discrepancy between Section 6.2 and Table 1:

- Section 6.2 reportedly discusses standard
  deviations of approximately 0.87 and 1.31.
- Table 1 reports values including 7.655 and 1.523
  for the relevant comparisons.

Preserve the table values with attribution.

The exact relationship between the textual
discussion and table values requires independent
verification.

#### Held-out generalization dimensions

| Dimension | Status | Evidence |
|---|---|---|
| Implemented entity-based RL | Yes | I |
| Unseen network instances | Yes | V |
| Unseen network sizes | Yes | G |
| Distinct unseen topology families | No | Same Erdős–Rényi family |
| Held-out attacker policies | No | Fixed attacker configuration |
| Joint held-out sizes and families | No | Not evaluated |
| Joint held-out sizes and attackers | No | Not evaluated |
| Joint held-out sizes, families and attackers | No | Not evaluated |
| Zero-shot policy transfer | Yes | G |
| Explicit graph connectivity | No | Entity observations |
| Direct GNN comparison | Not reported in notes | Pending verification |
| Within-episode topology changes | No | Not evaluated |

Overall provisional evidence level: G.

The G classification is supported by zero-shot
evaluation across network sizes.

It does not imply demonstrated generalization
across all dimensions.

All classifications remain provisional pending
researcher verification.

#### Author-stated limitations

Recovered from the existing Section 7 notes:

- Training instability.
- Limitations of relatively immature entity-based
  reinforcement learning tools.
- Need for more complex network environments.
- Need to investigate additional topology varieties.
- Incorporation of network connectivity as
  future work.
- Adaptation to within-episode network changes
  as future work.

#### Researcher-identified limitations

These are provisional AI-assisted assessments:

- Directly represented compromise status limits
  conclusions about realistic partial observability.
- Different PPO implementations may confound
  architecture comparisons.
- Matched training-network instances are unverified.
- Matched computational budgets are unverified.
- Selection of evaluated policies across seeds
  requires clarification.
- Training-budget reporting is inconsistent.
- Standard-deviation reporting requires checking.
- No direct GNN comparison is established.
- No distinct held-out topology-family evaluation.
- No held-out attacker-policy evaluation.
- No joint distribution-shift evaluation.
- Observation leakage has not been audited.

#### Novelty implications

E07 provides prior evidence for:

1. Entity-based RL for autonomous cyber defense.
2. Size-independent non-graph defensive policies.
3. Learned node-level action selection.
4. Zero-shot generalization across network sizes.
5. Defensive policies using global entity
   self-attention without explicit network adjacency.

Aegis must not claim that GNNs are necessary
for variable-size defensive policies or zero-shot
network-size generalization.

E07 establishes an important alternative
architecture that should be considered when
evaluating graph-based defensive policies.

#### Implications for CG2

CG2 is narrowed but not resolved.

E07 weakens any argument that graph-based
architectures are uniquely capable of
generalizing across network sizes.

However, the existing notes do not establish
a direct controlled comparison between:

- A graph-based defensive RL policy.
- A size-independent entity-based non-graph policy.
- Jointly held-out network sizes, topology
  families and attacker policies.
- Equivalent training conditions.

CG2 remains a candidate gap requiring
independent verification and targeted
falsification.

Do not treat the absence of a reported GNN
comparison in these notes as proof of novelty.

#### Potential experimental implications for Aegis

The entity-based Transformer is a candidate
non-graph comparison architecture.

A future experimental design may need to
distinguish two separate questions:

1. Does access to explicit network connectivity
   improve defensive generalization?

2. Does graph message passing improve defensive
   generalization compared with other architectures
   given equivalent structural information?

These are different experimental questions.

Comparing a GNN receiving adjacency against a
Transformer receiving no adjacency would
combine an information-access difference with
an architecture difference.

Record this as a potential experimental
confound requiring later design consideration.

Do not approve or modify the Aegis architecture
during OQ-002 documentation recovery.

#### Candidate research question

Retain the existing candidate:

"To what extent does graph-based reinforcement
learning improve autonomous cyber defense
generalization across jointly held-out network
sizes, topology families, and attacker policies
compared with size-independent non-graph policies
under equivalent training conditions?"

Status: Unresolved.

#### Evidence provenance

- Primary-source PDF previously obtained: Yes.
- AI-assisted full-text analysis: Yes.
- Researcher independently checked Table 1:
  Not confirmed.
- Researcher independently checked training budget:
  Not confirmed.
- Researcher independently checked baseline design:
  Not confirmed.
- Researcher independently checked held-out splits:
  Not confirmed.
- Implementation audited: No.
- PDF reopened during documentation recovery: No.

Do not claim independent verification of any
specific finding without researcher confirmation.

#### E07 — Status

- E07 documentation recovery: **Complete.**
- Not counted as a new publication discovery.

#### E07 — Verification update (2026-12-14 session)

Located in the primary-source PDF by the researcher (V1, V3, V4):

- V3: No GNN baseline is compared experimentally. GNN and message
  passing are mentioned only in §1, §2.1, §5.3 and §7/§7.1.1 (PDF pp. 2,
  8, 10 / printed pp. 57, 63, 65). Experiments compare RogueNet and a
  Stable-Baselines3 MLP PPO policy (§6, §6.1, §6.2, Table 1; PDF pp. 8–10
  / printed pp. 63–65).
- V4: Both policies were trained on the same network settings (10-, 20-
  and 40-node Erdős–Rényi; Static and Random; 3 seeds; 36 policies) and
  the same step budget (§6.1, PDF p. 8 / printed p. 63). Use of identical
  graph instances is not shown. The two use different PPO
  implementations. Only the Transformer policies were tested on unseen
  sizes, because the fixed-input MLP cannot accept other sizes.
- V1: §6.1 states 10,000,000 total environment steps, and Figure 2's
  x-axis runs to 1.0 × 10^7 (PDF p. 9 / printed p. 64). The stated
  10,000 episodes × 100 steps equals 1,000,000, so the source remains
  internally inconsistent. 10 million steps is better supported; the
  episode count is the likely error. V1 stays open as a reporting
  discrepancy.

Assessment: E07 has no GNN comparison and does not conflict with CG2. Its
architecture comparison is partially controlled.

#### E02 — Verification update (2026-12-14 session)

Located in the primary-source PDF by the researcher (V8):

- Figure 5 (§5.2): Blue agents trained against one red agent (B-Line or
  Meander, or both in the baseline) and tested against both. The text
  refers to "our models" without naming the variants in the chart.
- Figure 4 (§5.2): The text evaluates "our transductive model and the
  CardiffUni model" against Sleepy-Meander and Sleepy-B-Line. Evaluation
  of the inductive policies against sleepy attackers is not stated.
- Host additions and removals (§5.2, Figure 7): Evaluated with parameters
  learned in the default CC2 environment, where training sampled B-Line
  and Meander with equal probability. **No attacker was withheld in these
  experiments.**
- CAGE-4 (§5.3, Appendix C): Nothing is stated as held out.

Assessment: E02 tests sizes and attackers in **separate** experiments.
Under the approved withheld-attacker definition, the sleepy attackers are
a policy-variant shift; B-Line versus Meander in Figure 5 is the
withheld-policy evidence. E02 does not establish joint generalization.

#### E04 — Verification update (2026-12-14 session)

Located in the primary-source PDF by the researcher (V7):

- PPO size handling (§III.C, PDF p. 6 / printed p. 764): Not stated. PPO
  uses a flattened state vector. No padding, maximum dimension or
  retraining across S1–S7 is mentioned, and the paper does not say
  whether one PPO policy or one per size was used.
- Training networks (§III.A.4 and §III.B, PDF p. 5 / printed p. 763):
  PPO, MPNN, GAT and GATv2 were trained on S4. GATv2-MTL was trained on
  S4, S8, S9 and S10 (§III.A.2, PDF p. 4 / printed p. 762; Table II).

Assessment: E04 compares graph and flattened non-graph policies trained
on the same network (S4). Size independence of the flattened PPO is not
established, so it is a **partially controlled** comparison under the
approved definition. That one PPO policy was evaluated across sizes is
an inference, not a stated fact.

### E08 — Dudman & Bull (2025)

- Screening ID: Q3-R07 (not a new discovery).
- Title: Towards a Generalisable Cyber Defence Agent for Real-World
  Computer Networks.
- Source: https://arxiv.org/abs/2511.09114
- Category: A-graph, A-general.
- Provenance: AI-assisted source inspection (2026-12-14). Independent
  researcher verification: Not performed.

#### Trained vs. Tested & Held-Out Networks

* **Training and Testing Environment:** TERLA was trained and evaluated in **CAGE Challenge 4 (CC4)** across its five defended network segments (two 16-host segments in Deployed Network A, two 16-host segments in Deployed Network B, and one 48-host segment across three 16-host subnets in the HQ and Public Services Network, with varying active hosts per episode).


* **Separate vs. Single TERLA Deployment:** Two setups were tested—**separate TERLA agents** (one per segment) and a **single TERLA agent** deployed multiple times across the segments to demonstrate size/topology transfer without retraining.


* **Were test networks left out of training?** **No**—the paper does not split CC4 into disjoint held-out test networks; both training and evaluation run on the CC4 segments (with active host counts varying between episodes, and observation padding enabled during single-agent training for RLlib batching but disabled during evaluation).


* *(§IV, §IV-E footnote 9, §V, §V-A, §V-B; PDF pages 4, 7–9 / printed pages 4, 7–9)*



#### Test Network Construction Rule vs. CAGE-4 Segments

* The evaluated networks **are the CC4 network segments themselves** (Deployed Network A, Deployed Network B, and HQ and Public Services Network), rather than a separate synthetic topology-generation rule. Within CC4, the number of active hosts in each subnet varies between episodes (causing some actions in the fixed CC4 space to be invalid).


* *(§IV, §V, §V-B; PDF pages 4, 7–9 / printed pages 4, 7–9)*



#### Was Any Attacker Withheld?

* **Not stated / not found in time** as a held-out attacker—the paper describes CC4's red agent behavior generally (starting in the unguarded Contractor Network with additional red agents activating once a foothold is achieved so compromised subnets can be attacked simultaneously later in an episode), without specifying a withheld test attacker.


* *(§IV, §V; PDF pages 4, 7–8 / printed pages 4, 7–8)*



#### Non-Graph Baseline Handling Any Size?

* **No.** The baselines evaluated are **vanilla PPO** (MLP-based, sized to fixed observation/action spaces), **PPO with action waiting and reward shaping**, **random agents**, and **sleep (no-op) agents**—none of which is a non-graph architecture designed to handle arbitrary network sizes natively.


* *(§II, §V, §V-A, §V-B, Table V; PDF pages 2, 7–9 / printed pages 2, 7–9)*

#### Assessment

- Held-out networks: **None.** Training and evaluation use the CAGE-4
  segments.
- Distinct topology families: Not established.
- Withheld attacker: Not stated.
- Size-independent non-graph baseline: None.
- Evidence level: I for graph-based defensive RL. Transfer of one agent
  across segments of different sizes is reported, but without a
  train/test split it is not classified as G under §2.8.
- Does not falsify CG1 or CG2.

### E09 — Silva (2026)

- Screening ID: Q2-R07 (not a new discovery).
- Title: Safety-Contract Graph Multi-Agent Reinforcement Learning for
  Autonomous Network Security Response.
- Source: https://arxiv.org/abs/2606.13832 (v1).
- Category: A-graph; provisional A-general.
- Provenance: AI-assisted inspection of the primary-source HTML.
  PDF page numbers not verified. Independent researcher verification:
  Not confirmed.

#### Findings

- §7.6: Five training topology seeds and five unseen
  topology seeds are specified, with different host
  counts.
- Exact held-out network sizes remain unverified.
- Distinct topology families are not established.
- Topology stress tests retain the finite-state Red
  process.
- §3.2 and §8.6: Adaptive Red PPO is evaluated against
  frozen defender policies for 20 updates.
- Formal held-out Red-policy evaluation remains
  future work.
- Topology and adaptive-attacker stress tests are
  conducted separately.
- Joint three-dimensional generalization is not
  established.
- CG1 remains unresolved.

#### Assessment

- Unseen topology seeds with different host counts are tested (§7.6).
  Under the approved definition, new seeds of the same generator are not
  a distinct topology family.
- The adaptive Red PPO is evaluated against frozen defenders, but formal
  held-out Red-policy evaluation is future work.
- Topology and attacker tests are separate. Joint evaluation is not
  established.
- Provisional evidence level: G (unseen topology seeds), subject to
  verification of held-out sizes.
- Does not falsify CG1.

### E10 — Ramamurthy & Dhir (2025)

Title: General Autonomous Cybersecurity Defense:
Learning Robust Policies for Dynamic Topologies
and Diverse Attackers

Source: https://arxiv.org/abs/2506.22706
Version: v1, June 28, 2025
Discovery: Q4-R07; F1-R09
Category: A-graph/A-general
Evidence level: G
Provenance: AI-assisted primary-source PDF extraction
Researcher verification: Not confirmed

#### Methodology

- Modified CybORG CAGE-2.
- Procedural scenario generator.
- MPNN and Graphormer architectures.
- PPO with optimal transport.
- Seven features per graph node.
- Mean pooling.
- Learned host and action selection.
- Standard training budget: 2 million timesteps.
- Maximum episode length: 100 steps.
- M3 uses a pretrained, frozen graph encoder.

Sources: §4.1–4.5, pp. 4–8.

#### Experimental evidence

1. Network scalability (§5.1, p. 9):
   Models trained across configurations containing
   4–1024 procedurally generated topologies.
   This does not establish distinct held-out
   topology families.

2. Large-network evaluation (§5.3, pp. 9–10):
   M3 evaluated on 1000 hosts across 10 subnets.
   50 episodes per attacker.
   Meander: -2.40 ± 5.65.
   B-Line: -50.77 ± 20.45.
   Exact training size exclusion remains unverified.

3. Withheld attackers (§5.4, p. 10, Table 3):
   Meander training / B-Line evaluation:
   -15.93 ± 5.24.
   B-Line training / Meander evaluation:
   -20.76 ± 14.52.
   Establishes cross-attacker evaluation.

4. GNN comparison (§5.5, pp. 10–11):
   M3 fine-tuned on seven evaluation environments
   containing 10–16 hosts.
   MPNN baseline trained for 800,000 timesteps.
   M3 trained for 2 million timesteps plus pretraining.
   Not a matched zero-shot comparison.

5. Non-graph comparison (§5.6, pp. 10–11):
   GACD and Cardiff PPO trained for 2 million steps.
   GACD trained against both attackers.
   Separate Cardiff PPO policies trained per attacker.
   Evaluation uses a fixed 13-host network with
   randomized node ordering.
   Size independence of Cardiff PPO not established.

6. Within-episode topology changes (§5.7, pp. 10–11):
   M1 trained on eight topologies.
   Evaluation switches from vanilla CAGE-2 to one
   of the trained topologies.
   1000 evaluation episodes of 100 steps.
   Does not establish unseen-family adaptation.

#### Generalization classification

- Held-out instances: Unverified.
- Held-out sizes: Unverified.
- Held-out topology families: Not established.
- Withheld attacker policies: Yes (G).
- Joint three-dimensional generalization:
  Not established.
- Size-independent non-graph comparator:
  Not established.
- Equivalent training conditions: Partial.

#### Limitations

- Training size range for the 1000-host evaluation
  remains unverified.
- Distinct topology-family exclusion not demonstrated.
- Separate size and attacker experiments.
- Unequal training budgets in the MPNN comparison.
- Different attacker distributions in the PPO comparison.
- Independent training seed count unverified.
- Observation leakage not audited.
- Authors report 3–10 times greater training
  requirements to match other SOTA agents (§6, p. 12).
- Implementation available by contacting the author;
  implementation not independently inspected.

#### Gap implications

CG1 remains unresolved.
CG2 remains unresolved.
CG3 remains outside the research scope.

Do not claim novelty based on this record.
Do not count this paper as a new unique discovery;
it was previously screened as Q4-R07.

#### Session follow-up (2026-12-14)

- Discovery: Q4-R07, also F1-R09. Not a new unique discovery.
- The AI-assisted inspection did not establish the evaluation networks
  for §5.4 or the largest training network for §5.3. No additional
  verification is claimed.
- Classification under the approved definitions: withheld-attacker
  evidence (B-Line versus Meander) is a policy-family shift; topology
  families are not established; the MPNN and PPO comparisons are
  partially controlled.

### Verification Register (as of 2026-12-14)

Source discrepancies and unchecked claims in AI-assisted entries.
Checking any item requires reopening a source and is charged as
research activity.

| ID | Record | Item to check | Status |
|---|---|---|---|
| V1 | E07 | Training budget: 10 million steps vs 10,000 episodes × 100 steps (= 1,000,000 steps) | Open |
| V2 | E07 | Standard deviations: Section 6.2 (approximately 0.87 and 1.31) vs Table 1 (7.655 and 1.523) | Open |
| V3 | E07 | Whether any direct GNN comparison is reported (bears on CG2) | Open |
| V4 | E07 | Whether architectures had matched graph instances, hyperparameters, parameter counts and compute | Open |
| V5 | E07 | How the evaluated policies were selected across the three training seeds | Open |
| V6 | E07 | Table 1 values and held-out splits | Open |

The E02 items are listed in E02, *Flags for later verification*, and
remain open.

#### Verification register status after the 2026-12-14 session

| ID | Status | Basis |
|---|---|---|
| V1 | Open (reporting discrepancy); 10 million steps better supported | Researcher, E07 update |
| V3 | Resolved: no experimental GNN comparison | Researcher, E07 update |
| V4 | Partly resolved: same settings and budget; instances and PPO implementation differ | Researcher, E07 update |
| V7 | Partly resolved: shared S4 training; PPO size handling not stated | Researcher, E04 update |
| V8 | Resolved: no joint size and withheld-attacker experiment | Researcher, E02 update |
| V9 | Resolved: no unseen sizes; DoS shift is a policy variant | AI-assisted, E06 update |
| V10 | Resolved: no held-out networks | AI-assisted, E08 |
| V11 | Partly resolved: unseen topology seeds; no joint test | AI-assisted, E09 |
| V2, V5, V6 | Open | Not examined |

---

## 7. Evidence Table

| ID | Citation and primary-source link | Year/status | Category/sub-tags | Environment | Graph method | RL algorithm | Baselines | Metrics | Training/evaluation setup | Unseen sizes | Unseen families | Unseen scenarios | Evidence level | Stated limitations |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| E01 | Nyberg et al., Cyber Threat Response Using Reinforcement Learning in Graph-Based Attack Simulations ([DOI](https://doi.org/10.1109/NOMS54207.2022.9789835)); retrieved via IEEE Xplore, NYU Libraries | 2022, published conference paper | A-graph | MAL-based attack graph simulation; 17 assets, 100 attack steps, 10 flags; graph identity across seeds unverified | Attack graph environment; fixed-dimensional Boolean observations (Na + Ns); GNN aggregation proposed only | PPO, DQN (Ray RLLib) | PPO/DQN comparison; no proper non-learning defender baseline | Compromised flags, cumulative return, enabled assets | Four training configurations; seeds [1, 2, 3]; metrics collected during training; no separate held-out evaluation reported | No | No | No | I; GNN component P | (Author) missing defender baselines; observation-space scalability and realism; further observation-noise analysis needed. (Researcher) no held-out evaluation; graph identity across seeds unverified; noise terminology unverified |
| E02 | King, Bowman, Huang, Automated Cyber Defense with Generalizable Graph-Based Reinforcement Learning Agents ([arXiv:2509.16151](https://arxiv.org/abs/2509.16151)); arXiv v1 PDF examined; [code](https://github.com/cybermonic/ACD-With-GraphRL) (not audited); IEEE version (Q1-R14) not compared | 2025, preprint (v1, 2025-09-19) | A-graph, A-general | YAWNING-TITAN (Erdős–Rényi, 10–100 hosts); CAGE-2 (13 hosts default; B-Line, Meander); CAGE-4 (32–128 hosts, multi-agent) | Two-layer GCN encoder (GraphSAGE, GAT, GIN in Appendix B); transductive, naive inductive and attention inductive policies; node- and edge-level actions | PPO (PyTorch Geometric) | Standard observation; graph observation; Doorman (modified DQN); transductive graph policy; Cardiff HPPO; Keeping it RL | Mean normalized reward (YAWNING-TITAN); CAGE scores | YT: trained on one ER graph at 10, 20 or 40 nodes (5M steps), tested on 50 new graphs (same size) and across sizes. CAGE-2: trained on B-Line and Meander (100,000 episodes in text vs 1M in Appendix A), tested under permutation, added connections, host additions/removals, sleepy attackers and one-attacker training. Separate experiments; no joint split | Yes (G; YT cross-size, CAGE-2 host additions/removals) | Unverified (ER instances not distinct families) | Yes (G; CAGE-2 withheld attacker, Figure 5) | G (provisional; AI-assisted; not verified) | (Author) small graphs; computational scaling; sim-to-real; complex edge/global actions; multi-agent coordination. (Researcher, provisional) no held-out families; no joint 3-D shift; no matched size-independent non-graph comparator; seed count and ± meaning unchecked; leakage not audited; training-duration inconsistency; IEEE version and repository not checked |
| E03 | Sandoval, Symes Thompson, Mavroudis, Hicks, An Attentive Graph Agent for Topology-Adaptive Cyber Defence ([arXiv:2501.14700](https://arxiv.org/abs/2501.14700)); arXiv v3 PDF examined | 2025, preprint (v3, 2025-02-18) | A-graph, A-general | Custom CybORG CAGE 2, Scenario 2; hierarchical User, Enterprise and Operational subnets; fixed Meander attacker | Two-layer GAT over directed attributed graph (node, edge and global features); per-host and global action scores | REINFORCE | Untrained random policy; locally trained GAT policy per configuration; MLP and entity-based RL discussed, not compared | Final reward (median, IQR) | Trained on Scenario 2; zero-shot evaluation on six configurations with user hosts added or removed; independent seed count unverified | Yes (G) | No (same hierarchy) | No (fixed attacker) | G (sizes only); I for graph defensive RL | (Author) unexpected connections; resilience limits unquantified; local-structure generalization not guaranteed; layout knowledge may be incomplete; sim-to-real open. (Researcher) no distinct topology families; fixed attacker; no size-independent non-graph baseline; no joint evaluation; repository not audited |
| E04 | Chen, Chen, Wang, Wang, Topology-Adaptive Network Defense Leveraging Graph Attention Network v2 and Multi-Task Learning: A Generalization Approach ([DOI](https://doi.org/10.1109/EEI67650.2025.11334863)); IEEE EEI 2025, pp. 759–765; PDF examined | 2025, published conference paper | A-graph, A-general | CybORG; common three-subnet structure; fixed Meander attacker | GATv2 actor-critic over undirected asset graph; one-hot node states; edge attributes unused; masked node-level actions | PPO | MPNN; flattened-vector PPO; GATv2; GAT | Average reward; Perfect Episode Rate | Trained on S4, S8, S9, S10 (12 listed devices each); tested on S1–S7 (9–15 devices); **S4 in both**, so six strictly held out; 10,000 training episodes per model, 1,000 evaluation episodes per topology | Yes (G; six held-out configurations) | No (common structure) | No (fixed attacker) | G (sizes/configurations only); I for graph defensive RL | (Author) future work: adversarial training; more complex attacks. (Researcher) S4 train/test overlap; architecture vs training-diversity confound; fixed attacker; no distinct families; no size-independent non-graph baseline; seed count unverified; -3.063 vs -3.065 inconsistency; no within-episode topology mutation |
| E05 | Nyberg and Johnson, Structural Generalization in Autonomous Cyber Incident Response with Message-Passing Neural Networks and Reinforcement Learning ([DOI](https://doi.org/10.1109/CSR61664.2024.10679456)); IEEE CSR 2024, pp. 282–289; PDF via NYU Libraries; [code](https://github.com/kasanari/incident-response-rl-gnn) (not audited) | 2024, published conference paper | A-graph, A-general | Modified CybORG CAGE-2; 16-host original plus six host-removal variants (10–16 hosts) | Local and global MPNNs (SR-DRL), depths 2–4, over homogeneous undirected host/router graph; factorized node and command policy | PPO (Stable Baselines 3, PyTorch Geometric) | Seven size-specific trained MLP agents; untrained MLP agents | Perfect rounds; sum average reward | MPNN trained on 13 hosts with Meander, 50-step episodes, 500,000 steps; zero-shot on 10–16 hosts with Meander and withheld B-Line, 30/50/100-step episodes, 1,000 episodes per combination; seed count unverified | Yes (G; six held-out sizes) | No (common CAGE-2 structure) | Yes (G; B-Line withheld) | G (sizes and attacker, jointly) | (Author) high variance; limited hyperparameter search; MPNNs underperform specialized MLPs; ~10× slower training; opponent-induced dynamics not addressed; simplified observations. (Researcher) no distinct families; no size-independent non-graph comparator; joint OOD results not isolated; leakage not audited; Figure 5 legend says 10 hosts vs 13 elsewhere |
| E06 | Molina-Markham et al., Training RL Agents for Multi-Objective Network Defense Tasks ([arXiv:2505.22531](https://arxiv.org/abs/2505.22531)); arXiv v2; AI-assisted, not verified | 2025, preprint (v2, 2025-06-13) | A-general | FARLAND; evaluated on 200-host networks | None: fixed-size normalized aggregate observations; fully connected networks (policy 4 × 128, value 4 × 256); semantic actions with heuristic target selection | PPO (RLlib) | Policy trained specifically against DoS; fixed-task training; larger host-parameterized action spaces; no GNN comparison established | Goal-metric pairs (43, PDDL), including QoS | Dynamic difficulty-based curriculum including exfiltration and ransomware; 5 million training steps (Figure 5 comparison); tested on withheld single-attacker DoS; 100 evaluation episodes; seed count unverified | Unverified | Unverified | Yes (G; withheld single-attacker DoS) | G (attacker scenario only; provisional) | Optimal task selection remains open; replication code forthcoming at publication; heuristic target selection, not learned node selection; leakage not audited; no matched GNN comparison |
| E07 | Symes Thompson, Caron, Hicks, Mavroudis, Entity-based Reinforcement Learning for Autonomous Cyber Defence ([DOI](https://doi.org/10.1145/3689933.3690835)); AutonomousCyber '24, pp. 56–67; AI-assisted, not verified | 2024, published ACM paper | A-general | YAWNING-TITAN; connected Erdős–Rényi graphs (edge probability 0.1); fixed attacker configuration | None: entity-based Transformer (RogueNet, two blocks) over node entities; adjacency not supplied; no message passing | PPO | Fixed-input MLP (Stable-Baselines3 PPO); no direct GNN comparison reported in notes | Cumulative episode reward (maximum 100) | Static and Random regimes; trained at 10, 20 or 40 nodes; 3 seeds; 36 policies; three Random-regime entity policies tested zero-shot at 10, 20 and 40 nodes, 1,000 episodes per combination | Yes (G) | No (same Erdős–Rényi family) | No (fixed attacker) | G (sizes only; provisional) | (Author) training instability; immature tooling; more complex environments, topology varieties, connectivity and within-episode changes left to future work. (Researcher, provisional) compromise status directly represented; different PPO implementations; matched conditions unverified; training-budget and standard-deviation discrepancies |
| E08 | Dudman & Bull, Towards a Generalisable Cyber Defence Agent for Real-World Computer Networks ([arXiv:2511.09114](https://arxiv.org/abs/2511.09114)); AI-assisted, not verified | 2025, preprint | A-graph, A-general | CybORG CAGE-4 segments | Heterogeneous GNN (TERLA) | PPO | Vanilla PPO; PPO with action waiting and reward shaping; random; sleep | Not recorded | Trained and evaluated on the CAGE-4 segments; no held-out networks | No held-out sizes | No | Not stated | I (no train/test split) | (Researcher, provisional) no held-out networks; no size-independent non-graph baseline |
| E09 | Silva, Safety-Contract Graph Multi-Agent Reinforcement Learning for Autonomous Network Security Response ([arXiv:2606.13832](https://arxiv.org/abs/2606.13832)); HTML, AI-assisted, not verified | 2026, preprint (v1) | A-graph; provisional A-general | CAGE Challenge 4 | GAT (ACD3-GAT, C-MAPPO-GAT) | MAPPO variants | IPPO; MAPPO-GAT | Constraint violation rate; downtime cost | Five training and five unseen topology seeds (§7.6); adaptive Red PPO against frozen defenders (§3.2, §8.6); separate tests | Unverified | No (seeds of one generator) | No (formal held-out Red is future work) | G, provisional (unseen topology seeds) | (Researcher, provisional) separate topology and attacker tests; held-out sizes unverified |
| E10 | Ramamurthy & Dhir, General Autonomous Cybersecurity Defense: Learning Robust Policies for Dynamic Topologies and Diverse Attackers ([arXiv:2506.22706](https://arxiv.org/abs/2506.22706)); AI-assisted, not verified | 2025, preprint (v1) | A-graph, A-general | Modified CybORG CAGE-2 with procedural scenario generator | MPNN and Graphormer; mean pooling | PPO with optimal transport | MPNN (unequal budget); Cardiff PPO (different attacker distribution) | Episode reward | Trained across 4–1024 generated topologies; 1000-host evaluation (training size unverified); withheld-attacker tests (Table 3); separate experiments | Unverified | Not established | Yes (G; B-Line/Meander) | G (attacker) | (Author) 3–10× more training to match SOTA. (Researcher, provisional) separate experiments; unequal budgets; leakage not audited |

### Evidence provenance and verification (2026-12-14)

Applies to the master evidence rows above.

| ID | AI-assisted extraction | Researcher verification |
|---|---|---|
| E01 | Yes | Targeted (key findings) |
| E02 | Yes | Not confirmed |
| E03 | Yes | Targeted (key findings) |
| E04 | Yes | Targeted (key findings) |
| E05 | Yes | Targeted (key findings) |
| E06 | Yes | Not confirmed |
| E07 | Yes | Not confirmed |
| E08 | Yes | Not performed |
| E09 | Yes | Not confirmed |
| E10 | Yes | Not confirmed |

"Targeted (key findings)" means AI-assisted extraction with targeted
researcher verification of key findings. Not every extracted statement
was independently verified. Implementations and recorded source
inconsistencies are not covered.
