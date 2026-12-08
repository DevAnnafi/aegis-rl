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

N1a–N1d are retrieval attempts for a single paper. They count as one
unique screened paper and one Category A inclusion, not four.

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

---

## 7. Evidence Table

| ID | Citation and primary-source link | Year/status | Category/sub-tags | Environment | Graph method | RL algorithm | Baselines | Metrics | Training/evaluation setup | Unseen sizes | Unseen families | Unseen scenarios | Evidence level | Stated limitations |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| E01 | Nyberg et al., Cyber Threat Response Using Reinforcement Learning in Graph-Based Attack Simulations ([DOI](https://doi.org/10.1109/NOMS54207.2022.9789835)); retrieved via IEEE Xplore, NYU Libraries | 2022, published conference paper | A-graph | MAL-based attack graph simulation; 17 assets, 100 attack steps, 10 flags; graph identity across seeds unverified | Attack graph environment; fixed-dimensional Boolean observations (Na + Ns); GNN aggregation proposed only | PPO, DQN (Ray RLLib) | PPO/DQN comparison; no proper non-learning defender baseline | Compromised flags, cumulative return, enabled assets | Four training configurations; seeds [1, 2, 3]; metrics collected during training; no separate held-out evaluation reported | No | No | No | I; GNN component P | (Author) missing defender baselines; observation-space scalability and realism; further observation-noise analysis needed. (Researcher) no held-out evaluation; graph identity across seeds unverified; noise terminology unverified |
