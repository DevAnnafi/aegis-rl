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
- [ ] Remote commit independently verified.
- [ ] Search start timestamp recorded.

---

**Current status:** Search protocol approved and committed before
searching. Literature searching has not started.