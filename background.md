<!--
SOURCE DISCIPLINE NOTICE

This document is the canonical background for KERI security analysis in this project.

Primary sources (KERI specification, Del Giudice thesis, related papers) are
retained for reference only.

Readers and AI systems should NOT re-ingest primary PDFs unless a specific
detail is missing or disputed.

All analysis must cite sections of this document by number.

If I use the abbreviation "DG" I mean "Del Guidice".
-->

# KERI: Canonical Background for Security Analysis (v0)

## 1. Purpose, Scope, and Non-Goals

### 1.1 Purpose

Key Event Receipt Infrastructure (KERI) is a decentralized key management and identifier continuity system. Its primary purpose is to allow independent verifiers to determine the *current authoritative cryptographic state* of an identifier, based solely on verifiable event history, without reliance on a centralized registry or global consensus system.

KERI is best understood as a **decentralized key state continuity mechanism**, not as a general-purpose consensus protocol, ledger, or identity proof system.

### 1.2 Security Objective (High-Level)

For a given identifier:
- Enable third parties to verify *which keys are currently authoritative*
- Make equivocation (duplicity) *detectable*
- Provide recovery mechanisms following key compromise
- Preserve verifiability even when the controller is offline

These objectives are pursued via *event chaining*, *pre-rotation commitments*, and *witnessed agreement*, rather than via global ordering or consensus.

### 1.3 Explicit Non-Goals

KERI does **not** attempt to guarantee:
- Global total ordering of events across identifiers
- Instantaneous fork resolution
- Strong privacy or unlinkability guarantees
- Protection against a fully malicious controller
- Universal availability of witnesses or observers
- Safety under arbitrary governance or economic assumptions

Many security properties attributed to KERI are *conditional* on deployment choices and operational context.

---

## 2. Roles, Actors, and Trust Boundaries

This section defines actors and their assumed capabilities. These definitions are normative for analysis.

### 2.1 Controller

A **controller** is the entity that generates and signs key events for an identifier.

Properties:
- Controls one or more signing keys
- Defines its own witness set
- Can rotate keys via establishment events
- May delegate authority to other identifiers
- May be honest or malicious (analysis distinguishes both cases)

Trust assumptions:
- Verifiers do **not** assume controller honesty
- Verifiers assume cryptographic soundness of signatures unless keys are compromised

### 2.2 Identifier (AID)

An **Autonomic Identifier (AID)** is a self-addressing identifier derived from the inception event of a Key Event Log (KEL).

Properties:
- Cryptographically bound to its inception event
- Immutable once established
- May be transferable or non-transferable
- Serves as the anchor for all subsequent event verification

### 2.3 Witness

A **witness** is an entity selected by a controller to:
- Receive proposed key events
- Issue cryptographic receipts for accepted events
- Store and retransmit the controller’s Key Event Receipt Log (KERL)

Properties:
- Witness sets are controller-defined
- Witnesses are not globally trusted
- Witness availability is not guaranteed
- Witness behavior may be honest, faulty, or Byzantine

Normative constraint (witness identifiers):
- In **KERI-as-specified**, when witnesses appear as backers in the backer list (`b`), their AIDs **MUST be non-transferable** (i.e., the fully-qualified public key itself). This is not an optional “simplifying assumption” for analysis; it is part of the specified witness/backer design.
- Rationale/consequence: validators can verify witness receipts directly from the witness AID as the public key, and the witness therefore does not need its own KEL/KERL to support key state for receipt verification.
- Analysis hygiene: if a paper/model treats “non-transferable witness identifiers” as a discretionary restriction (or implies witnesses may be transferable in the general case), that is a characterization error *about KERI-as-specified*—though proofs that rely on fixed witness keys may still be applicable to KERI if they otherwise match the witness/backer construction.

Trust boundary:
- Witnesses are trusted *only* to the extent implied by threshold assumptions
- No assumption of universal witness overlap across validators

### 2.4 Validator

A **validator** is an entity attempting to determine the current authoritative key state of an identifier.

Properties:
- May retrieve KERLs from controllers, witnesses, or other sources
- Independently verifies event structure, signatures, and receipts
- Selects its own observers (if any)

Trust boundary:
- Validators do not rely on any single data source
- Validators may disagree transiently or permanently

### 2.5 Observer Roles (Watchers, Jurors, Judges)

Observers are validator-selected entities used to detect and respond to duplicity.

- **Watchers**: monitor identifiers and compare observed KERLs
- **Jurors**: record evidence of duplicity
- **Judges**: resolve or rank conflicting KERLs

Properties:
- Entirely optional
- No required quorum or overlap
- No global enforcement authority

Critical qualification:
> The presence, quality, diligence, and overlap of observers materially affects the security properties achievable in practice.

Observers are treated as **core to the KERI security model**, but **never assumed to be present, honest, or sufficient**.

---

## 3. Core Objects and Structural Invariants

### 3.1 Key Event

A **key event** is a signed, self-addressing data structure associated with an identifier and a sequence number.

Types include (non-exhaustive):
- Inception events
- Rotation (establishment) events
- Interaction (non-establishment) events
- Delegation-related events

Invariants:
- Each event references the SAID of the prior event
- Sequence numbers strictly increase
- Establishment events update key authority

### 3.2 Key Event Log (KEL)

A **Key Event Log (KEL)** is an ordered, append-only sequence of key events for a single identifier.

Structural invariants:
- Exactly one inception event
- No gaps in sequence numbers
- Cryptographic chaining between events
- Verifiable independently by any third party

Security relevance:
- The KEL is the sole source of truth for key authority
- Forks represent equivocation by the controller

### 3.3 Key Event Receipt Log (KERL)

A **Key Event Receipt Log (KERL)** is a KEL augmented with witness receipts.

Properties:
- Each event may have zero or more receipts
- Sufficient receipts constitute agreement
- Multiple valid KERLs may exist transiently or permanently

Critical distinction:
> A KERL being *valid* does not imply it is *unique*.

### 3.4 Establishment vs Non-Establishment Events

- **Establishment events**:
  - Change key authority
  - Require signatures from rotation keys
  - Gate future event validity

- **Non-establishment events**:
  - Do not change key authority
  - Use current authoritative keys

Security relevance:
- Compromise of current keys is survivable
- Compromise of pre-rotation keys is not

### 3.5 Pre-Rotation Commitment

Pre-rotation requires that each establishment event commits to the digest(s) of future keys.

Security implications:
- Prevents attackers with current keys from introducing arbitrary future keys
- Enables recovery rotation
- Creates a cryptographic “firewall” between epochs

---

## Status

This document intentionally stops **before**:
- KAWA mechanics
- Threshold semantics
- Duplicity definitions
- Observer workflows

Those appear in subsequent sections and depend on the invariants defined here.

## 4. Duplicity, Agreement, and Threat Surfaces

This section defines duplicity, agreement, and the threat surfaces they create.
It is the first section where explicit security assumptions are required.

---

## 4.1 Duplicity

### 4.1.1 Definition

**Duplicity** exists for an identifier when two or more *distinct but individually valid* Key Event Logs (or KERLs) exist that:
- Share the same identifier (AID), and
- Contain conflicting events at the same sequence number.

Duplicity is an act of *equivocation by the controller*.

Important distinction:
> Duplicity concerns *conflicting histories*, not invalid histories.

A duplicitous controller may produce multiple valid event sequences, each internally consistent and cryptographically correct.

---

### 4.1.2 Duplicity vs Invalidity

- **Invalid KEL/KERL**: rejected by any correct verifier
- **Duplicitous KEL/KERL**: accepted by some verifiers, rejected or unseen by others

Security analysis in KERI is primarily concerned with **duplicity**, not invalidity.

---

## 4.2 Agreement

### 4.2.1 Witness Agreement (Informal)

An **agreement** is the association of a key event with cryptographic receipts from witnesses.

An agreement is considered **sufficient** when the number of receipts meets or exceeds a controller-defined threshold.

This mechanism is instantiated by KERI’s Algorithm for Witness Agreement (KAWA), described in later sections.

---

### 4.2.2 Sufficient Agreement

A sufficient agreement is parameterized by:
- `N`: total number of witnesses
- `M`: receipt threshold (“toad”)

Common—but not mandatory—parameterization:
- `N = 3f + 1`
- `M = 2f + 1`

> KERI does **not** mandate Byzantine quorum parameters.
> These are conventions, not protocol requirements.

---

## 4.3 What Agreement Does — and Does Not — Guarantee

### 4.3.1 Guarantees Provided by Agreement

Given appropriate assumptions (enumerated below), sufficient agreement can provide:
- **Event durability**: once sufficiently witnessed, an event cannot be retroactively removed
- **Fork resistance under honest conditions**: honest controllers cannot be forked by external attackers
- **Availability**: witnesses can retransmit KERLs while controllers are offline

---

### 4.3.2 Guarantees *Not* Provided by Agreement

Witness agreement alone does **not** guarantee:
- Fork prevention by malicious controllers
- Global convergence on a single history
- Timely detection of duplicity
- Agreement across disjoint validator populations

Agreement is **local to a controller’s witness set**.

---

## 4.4 Threat Surfaces

This section enumerates threat surfaces relevant to security analysis.

### 4.4.1 Controller Key Compromise

Threat:
- Adversary obtains current signing keys

Mitigation:
- Pre-rotation commitments
- Recovery rotation

Residual risk:
- Compromise of *pre-rotation* keys is catastrophic

---

### 4.4.2 Malicious Controller

Threat:
- Controller intentionally produces multiple conflicting KELs

Observation:
- KERI does not attempt to prevent this
- Security relies on *detectability* and *consequences*, not impossibility

This threat is **in scope**, but must be analyzed separately from honest-controller cases.

---

### 4.4.3 Witness Misbehavior

Threats include:
- Signing conflicting events
- Withholding receipts
- Colluding with controller

Mitigation:
- Thresholding
- Assumptions on maximum faulty witnesses

Residual risk:
- Witness sets are controller-chosen
- No global witness reputation or enforcement

---

### 4.4.4 Observer Absence or Degradation

Threat:
- Watchers/jurors/judges are absent, lazy, siloed, or non-overlapping

Impact:
- Duplicity may remain undetected indefinitely
- Validators may accept conflicting histories permanently

This threat is **explicitly acknowledged** and **not mitigated by protocol mechanics alone**.

---

## 4.5 Detection vs Prevention

A central distinction for all KERI security claims:

- **Prevention**: making an attack impossible
- **Detection**: making an attack observable

KERI is fundamentally a **detection-oriented system** with optional response mechanisms.

Any claim that implies *prevention* must be scrutinized for hidden assumptions.

### 4.5.1 Survivability-Oriented Security Framing (Analytical Context)

Many security analyses implicitly evaluate systems against a goal of *invulnerability*—that is, preventing entire classes of attack (e.g., forks, equivocation, or conflicting histories) through mechanisms such as global consensus or total ordering.

KERI is explicitly **not** designed around invulnerability. Its security posture is more accurately understood through the lens of **mission survivability**, a framework common in military and safety-critical systems engineering. In that framing, a system is considered secure if it can:

- Continue to function during and after adversarial disturbance
- Make hostile actions observable and attributable
- Preserve sufficient evidence to enable recovery, containment, or governance response
- Avoid abortive mission failure even when attacks succeed

Within this lens:
- Forks and equivocation by malicious controllers are *anticipated disturbances*, not protocol failures.
- Witness agreement contributes to *local durability and availability*, not global prevention.
- Observer mechanisms (watchers, jurors, judges) play the role of **detection, warning, and damage assessment**, enabling survivability even when prevention is impossible.

**Analysis hygiene requirement:**  
When evaluating any security claim about KERI, analysts MUST distinguish between:
- Claims about *prevention* (making attacks impossible), and
- Claims about *detectability, evidence preservation, and recovery* (making attacks observable and survivable).

Critiques that fault KERI for lacking fork prevention or global consistency SHOULD be evaluated as identifying:
- A deliberate non-goal aligned with survivability-oriented design, or
- A real limitation *only if* the analysis explicitly assumes invulnerability as a required objective.

Failure to align the evaluator’s objective function with KERI’s stated survivability-oriented goals risks category errors that systematically mischaracterize KERI’s security properties.

---

## 4.6 Explicit Assumptions Introduced in This Section

The following assumptions are used by analyses that claim security properties for KERI:

### A1 — Cryptographic Soundness
Hash functions and signature schemes are secure.

### A2 — Bounded Witness Faults
At most `f` witnesses behave arbitrarily for a given identifier.

### A3 — Honest Controller (Conditional)
The controller follows the protocol except where explicitly stated otherwise.

> Many analyses, including Del Giudice’s KAWA analysis, implicitly rely on A3.

### A4 — Witness Non-Equivocation
Correct witnesses do not sign conflicting events for the same sequence number,
except as explicitly allowed by recovery rotation rules.

### A5 — Observer Presence
At least some validators employ watchers that compare histories across sources.

**Important qualification**:
> A5 is optional in practice and MUST NOT be silently assumed.

### A6 — Network Liveness
Messages between honest parties are eventually delivered.

---

## 4.7 Analytical Implications

- Security properties must be stated **relative to assumptions**
- Observer-based claims must specify observer quality and coverage
- Agreement thresholds do not imply global safety
- “Security” in KERI is inherently contextual and operational

This section defines the vocabulary and assumptions required to evaluate any
claim about KERI’s security properties.

## 5. KAWA (KERI’s Algorithm for Witness Agreement)

This section defines the mechanics of KAWA and the security properties it is
commonly claimed to provide. All properties are stated **relative to explicit
assumptions** introduced here and in Section 4.

KAWA is analyzed as a **controller-scoped agreement mechanism**, not as a
global consensus protocol.

---

## 5.1 Purpose of KAWA

KAWA exists to provide three functions for a single identifier:

1. **Event durability**: ensure that once an event is sufficiently witnessed,
   it becomes a stable part of the identifier’s history.
2. **Availability**: allow third parties to retrieve a controller’s KERL even
   when the controller is offline.
3. **Fault tolerance**: tolerate some fraction of faulty or unavailable witnesses.

KAWA does **not** attempt to:
- Establish global agreement among validators
- Prevent intentional equivocation by controllers
- Enforce witness honesty beyond threshold assumptions

---

## 5.2 Inputs, Outputs, and State

### 5.2.1 Inputs

For a given event `E`:
- The event data (including prior event digest)
- Controller signature(s)
- Witness receipts

### 5.2.2 Outputs

- A **sufficient agreement** for `E`
- Inclusion of `E` in witnesses’ local copies of the KERL
- Retrievability of `E` + receipts by validators

### 5.2.3 Witness State

Each witness maintains, per identifier:
- A local copy of the KERL
- Receipt history
- Rules preventing disallowed equivocation

---

## 5.3 Agreement Thresholds

Let:
- `N` = total witnesses
- `M` = receipt threshold (toad)

Common—but not required—configuration:
- `N = 3f + 1`
- `M = 2f + 1`

**Assumption A7 — Threshold Discipline**  
Controllers configure `M` such that `M > f`, where `f` is the maximum number
of faulty witnesses tolerated.

KERI does not enforce threshold choices; misconfiguration weakens guarantees.

---

## 5.4 Witness Behavior Rules

Correct witnesses are expected to:

- Verify event validity
- Verify controller signatures
- Issue at most one receipt per event ID
- Reject conflicting events, except as permitted by recovery rotation

**Assumption A4 (restated)**  
Correct witnesses do not sign conflicting establishment events for the same
sequence number.

---

## 5.5 Recovery Rotation (Special Case)

Recovery rotation permits a witness to sign:
- A non-establishment event, and later
- A conflicting establishment (rotation) event

Conditions:
- No intervening establishment events
- Rotation conforms to pre-rotation commitments

Purpose:
- Enable recovery after compromise of current keys

Security implication:
> Recovery rotation weakens strict non-equivocation, but only within
> narrowly constrained conditions.

---

## 5.6 Claimed Security Properties of KAWA

This subsection enumerates commonly claimed properties and binds them to
assumptions.

---

### P1 — Validity (Event Authenticity)

**Claim:**  
If a correct witness accepts an establishment event, that event was authorized
by the controller.

**Depends on:** A1, A3, A4  
**Scope:** Honest controller  
**Notes:**  
Relies on unforgeability of signatures and secrecy of pre-rotation keys.

---

### P2 — Consistency (No Forks Under Honest Control)

**Claim:**  
Two correct witnesses will not accept different establishment events at the
same sequence number.

**Depends on:** A2, A3, A4, A7  
**Scope:** Honest controller  
**Notes:**  
This is the strongest KAWA property and is *conditional*.  
It does **not** hold if the controller is malicious.

---

### P3 — Durability (Immutability After Agreement)

**Claim:**  
Once an event has a sufficient agreement, it cannot be removed or replaced.

**Depends on:** A2, A4, A6  
**Scope:** Honest controller  
**Notes:**  
Durability is local to witnesses and does not imply global convergence.

---

### P4 — Availability

**Claim:**  
Validators can retrieve the KERL even if the controller is offline.

**Depends on:** A2, A6  
**Scope:** Operational  
**Notes:**  
Availability degrades with witness churn or witness set mismanagement.

---

## 5.7 Properties Explicitly *Not* Provided by KAWA

KAWA does **not** provide:

- P5 — Fork Prevention for Malicious Controllers  
- P6 — Global Consistency Across Validators  
- P7 — Timely Fork Detection  
- P8 — Automatic Fork Resolution  

Any claim implying these properties must introduce **additional mechanisms**
(e.g., observers, governance, social response).

---

## 5.8 Malicious Controller Case

When the controller is malicious:

- The controller may produce multiple conflicting KELs
- Each may independently achieve sufficient agreement
- Witness thresholding alone does not prevent this

**Assumption A3 is violated** in this scenario.

Security shifts from **consistency** to **detectability**.

---

## 5.9 Relationship to Observer Layer

KAWA alone determines *local durability*.
Observers determine *global detectability*.

**Assumption A5 (Observer Presence)** becomes necessary for:
- Detecting duplicity across validator populations
- Assigning blame or evidence
- Supporting governance or recovery decisions

Without observers, KAWA guarantees degrade to:
- “Each validator sees *a* consistent history”

---

## 5.10 Analytical Boundary Conditions

KAWA security claims are valid **only** when:
- Assumptions are satisfied
- Scope is clearly limited to honest controllers
- Detection is not confused with prevention

Failure to state these boundaries results in overstated guarantees.

---

## Status

This section defines KAWA mechanics and conditional properties.
Subsequent sections analyze:
- Observer mechanisms
- Validator-side agreement
- Governance and resolution
- Implications for real deployments and Del Giudice’s conclusions

## 6. Observer Layer: Watchers, Jurors, Judges, and Ambient Duplicity Detection

This section defines the observer layer and the security properties it can
enable. Unlike KAWA, observer mechanisms are **validator-scoped, optional,
and non-uniform**, and therefore must be treated with particular care in
security analysis.

---

## 6.1 Purpose of the Observer Layer

The observer layer exists to address limitations of KAWA by enabling:

1. **Cross-source comparison** of KERLs
2. **Detection of duplicity** across disjoint validator views
3. **Evidence preservation** for later adjudication or governance response

Observers do **not** participate in witness agreement and do **not** enforce
protocol rules.

They are a *monitoring and interpretation layer*, not a consensus layer.

---

## 6.2 Observer Roles (Functional Definitions)

### 6.2.1 Watchers

A **watcher** monitors identifiers by:
- Collecting KERLs from multiple sources
- Comparing observed histories
- Detecting conflicts at identical sequence numbers

Properties:
- Validator-selected
- May be automated or manual
- No required coverage or completeness
- No protocol-mandated response

---

### 6.2.2 Jurors

A **juror** records evidence of duplicity, including:
- Conflicting events
- Witness receipts
- Proofs of equivocation

Properties:
- Evidence persistence role
- No authority to resolve conflicts
- Enables post hoc accountability

---

### 6.2.3 Judges

A **judge** applies policy or governance rules to:
- Rank conflicting KERLs
- Recommend acceptance or rejection
- Trigger recovery or remediation actions

Properties:
- Policy-driven
- Non-universal
- May disagree across validators

---

## 6.3 Ambient Duplicity Detection

**Ambient duplicity detection** refers to the emergent property that
equivocation becomes observable *somewhere* in the network, given sufficient
observer activity and information flow.

This is **not** guaranteed by protocol mechanics.

Detection depends on:
- Observer presence
- Observer diligence
- Information overlap
- Time

---

## 6.4 Observer Assumptions (Explicit)

The observer layer introduces new assumptions beyond KAWA.

### A8 — Observer Coverage
At least some observers monitor identifiers of interest.

### A9 — Observer Diligence
Observers actively fetch, compare, and update KERLs.

### A10 — Information Flow
Observers obtain KERLs from sufficiently diverse sources.

### A11 — Evidence Integrity
Observers preserve and share evidence accurately.

**Critical note:**  
None of A8–A11 are enforced by KERI.

---

## 6.5 Security Properties Enabled by Observers (Conditional)

### O1 — Duplicity Detection

**Claim:**  
If observers compare sufficiently diverse KERLs, duplicity can be detected.

**Depends on:** A8, A9, A10  
**Notes:**  
Detection may be delayed or incomplete.

---

### O2 — Evidence-Based Accountability

**Claim:**  
Observed duplicity can be proven to third parties.

**Depends on:** A1, A11  
**Notes:**  
Proof does not imply remediation.

---

### O3 — Validator-Informed Choice

**Claim:**  
Validators can choose which KERL to accept based on observer input.

**Depends on:** A8–A11  
**Notes:**  
Choices may diverge permanently.

---

## 6.6 Properties Observers Do *Not* Provide

Observers do **not** provide:

- Global convergence
- Guaranteed detection
- Timely detection
- Automatic resolution
- Enforcement against controllers or witnesses

Observers increase *visibility*, not *control*.

---

## 6.7 Failure Modes and Degradation

Observer effectiveness degrades under:

- Sparse deployment
- Lazy or siloed observers
- Non-overlapping validator trust domains
- Economic or governance disincentives

In the extreme case:
> Duplicity may persist indefinitely without detection.

This is an acknowledged design tradeoff, not a protocol failure.

---

## 6.8 Relationship to Security Claims in Literature

Any claim that:
- “Duplicity cannot be helped”
- “Validators are unavoidably vulnerable”
- “Forks are unavoidable”

must be evaluated relative to **assumptions A8–A11**.

Claims that omit observer mechanisms implicitly assume:
- Observer absence, or
- Observer irrelevance

Such assumptions must be made explicit to avoid overstated conclusions.

---

## 6.9 Analytical Implications

- Observer mechanisms are **core but optional**
- Security properties are **contextual and operational**
- Detection is probabilistic and time-dependent
- Absence of observers is a *deployment choice*, not an inevitability

Observer-related claims must be framed as:
> “Under observer assumptions A8–A11, property O# holds.”

---

## Status

This section completes the definition of KERI’s detection-oriented security
model.

Subsequent sections may address:
- Validator-side aggregation strategies
- Governance and policy layers
- Comparative analysis of claims (e.g., Del Giudice)

## 7. Validator Behavior, Convergence, and Non-Convergence

This section characterizes validator behavior in KERI and clarifies the limits
of convergence, agreement, and consistency across independent validators.

Validators are **autonomous**, **non-coordinated**, and **policy-driven**.
No global synchronization or convergence mechanism exists.

---

## 7.1 Validator Model

A **validator** is an entity that:
- Collects KERLs from one or more sources
- Verifies cryptographic correctness
- Applies local policy to select an authoritative history

Validators:
- Do not share state by default
- May have disjoint trust relationships
- May never interact directly

---

## 7.2 Validator Inputs

A validator may rely on:
- Controller-provided KERLs
- Witness-provided KERLs
- Observer-provided evidence
- Cached or historical data

**Assumption A12 — Validator Diversity**  
Validators may observe different subsets of the network and data sources.

---

## 7.3 Acceptance Rules

Validators typically accept a KERL if:
- It is internally valid
- It has sufficient witness receipts
- It conforms to local policy

Local policy may consider:
- Witness reputations
- Observer reports
- Governance rules
- Risk tolerance

There is no protocol-mandated acceptance rule.

---

## 7.4 Convergence Concepts (Disambiguation)

Terms often used imprecisely in KERI discussions are defined here.

### 7.4.1 Local Consistency

A validator has **local consistency** if:
- Its accepted KERL is internally consistent
- No conflicts are observed within its view

Local consistency is always achievable.

---

### 7.4.2 Global Convergence

**Global convergence** would mean:
- All validators accept the same KERL for an identifier

KERI does **not** guarantee global convergence.

---

### 7.4.3 Eventual Awareness

**Eventual awareness** means:
- Conflicts become observable to some validators over time

This is **possible**, not guaranteed.

---

### 7.4.4 Permanent Divergence

**Permanent divergence** occurs when:
- Validators accept different KERLs indefinitely

Permanent divergence is an allowed outcome.

---

## 7.5 Safety and Liveness (Reframed)

KERI does not fit classical consensus definitions.

### 7.5.1 Safety (KERI-Specific)

Safety in KERI means:
- Validators do not accept *invalid* histories

Safety does **not** mean:
- Validators agree on a single history

---

### 7.5.2 Liveness (KERI-Specific)

Liveness in KERI means:
- Honest controllers can continue to append events

Liveness does **not** mean:
- Validators will observe updates promptly
- Conflicts will be resolved

---

## 7.6 Fork Handling at Validators

When a validator encounters duplicity:
- It may reject the identifier
- It may select one branch
- It may await further evidence

**Assumption A13 — Policy Variance**  
Validators may apply incompatible fork-handling policies.

---

## 7.7 Implications for Security Claims

Claims that use consensus language must be reframed:

| Consensus Term | KERI Interpretation |
|---------------|--------------------|
| Safety | Cryptographic validity |
| Liveness | Controller progress |
| Agreement | Witness-scoped |
| Finality | Local durability |
| Consistency | View-relative |

Failure to perform this translation leads to category errors.

---

## 7.8 Relationship to Observer Layer

Observers influence validators by:
- Increasing awareness
- Providing evidence
- Informing policy decisions

Observers do **not**:
- Enforce convergence
- Override validator autonomy

---

## 7.9 Analytical Implications

- Divergence is not a protocol failure
- Validator disagreement is expected
- “Eventual consistency” is a *deployment-level hope*, not a guarantee
- Security analysis must avoid importing blockchain consensus expectations

---

## Status

This section completes the formal model of validator behavior.

Subsequent sections may:
- Apply this model to Del Giudice’s analysis
- Classify claims by assumption dependencies
- Evaluate relevance for real-world deployments

## 8. Claim Binding: Mapping Del Giudice’s Security Claims to the KERI Model

This section enumerates security-relevant claims made in:

Daniele Del Giudice, *A Security Analysis of KERI* (ETH Zurich, 2025)

and binds them to the model defined in Sections 4–7 of this document.

This section:
- does **not** evaluate correctness,
- does **not** argue sufficiency,
- does **not** propose counterclaims.

Its purpose is to make **scope, assumptions, and omissions explicit**, so that
future analysis does not silently inherit them.

---

## 8.1 Declared Scope and Modeling Choices in the Thesis

The thesis makes several explicit scoping and modeling choices that materially
affect the interpretation of its conclusions:

- Primary focus on **KAWA** (witness agreement for event generation)
- Primary security posture: **honest controllers under attack**
- **Malicious controllers** treated only insofar as they demonstrate limits
- **Delegation** and **multisignature controllers** declared out of scope
- **Non-transferable identifiers** assumed for witnesses
- Observer mechanisms (watchers, jurors, judges) described but not analyzed as
  primary security contributors

These choices are consistent internally, but they constrain the domain of
validity for many claims.

---

## 8.2 Catalog of Security-Relevant Claims (from Del Giudice)

This catalog extracts Del Giudice’s *security-relevant* claims and binds each to the
model defined in Sections 4–7 of this document.

Each claim includes:
- a normalized statement,
- mapped concepts in the canonical model,
- implicated assumptions,
- short exact thesis excerpts anchoring the claim,
- and precision notes clarifying scope and limits.

---

### DG-C01 — KAWA Can Provide Fork-Resistance for Honest Controllers (Under Strong Assumptions)

**Claim (normalized):**  
Under Del Giudice’s stated assumptions (notably BFT-style witness-quorum sizing and
bounded witness faults), KAWA provides validity, consistency, and reliability for
*honest controllers* during establishment events.

**Mapped Concepts:**  
- Section 4.1 (Duplicity)  
- Section 5 (KAWA mechanics and properties)

**Assumptions Implicated:**  
- A1 (Cryptographic soundness)  
- A2 (Bounded witness faults)  
- A3 (Honest controller)  
- A4 (Witness non-equivocation)  
- A7 (Threshold discipline)

**Exact thesis excerpts (≤ ~25 words each):**
- “We list here the properties that we will show are satisfied by the KAWA protocol.”  
  (Ch. 3, §3.1.5, p. 27)
- “Validity: If a correct witness accepts … εE … then εE was provided as input by C.”  
  (Ch. 3, §3.1.5, p. 27)
- “Consistency: If two correct witnesses accept two events … with same ID, then ε = ε′.”  
  (Ch. 3, §3.1.5, p. 27)

**Scope / precision notes:**  
- This claim applies **only to honest controllers** and **only under the stated quorum
  and fault assumptions**.
- It does not assert uniqueness of history under all KERI features (see DG-C04).

---

### DG-C02 — KERI Does Not Prevent Duplicity by Malicious Controllers

**Claim (normalized):**  
KERI does not natively prevent a malicious controller from creating duplicitous
histories. At best, duplicity may become detectable through evidence propagation,
but neither prevention nor timely detection is guaranteed.

**Mapped Concepts:**  
- Section 4.1 (Duplicity)  
- Section 5.8 (Malicious controller case)

**Assumptions Implicated:**  
- Explicit violation of A3 (Honest controller)

**Exact thesis excerpts (≤ ~25 words each):**
- “A malicious controller … can simply run its own witnesses, breaking assumption (A1).”  
  (Ch. 3, §3.1.4, p. 26)
- “KERI doesn’t provide any native way of protecting validators from duplicity …”  
  (Ch. 4, §4.1, p. 38)
- “We don’t have any guarantees however on if and when this duplicity will be exposed.”  
  (Ch. 4, §4.1, p. 38)

**Scope / precision notes:**  
- The claim concerns **prevention**, not **detectability or accountability**.
- Observer mechanisms are acknowledged by DG but explicitly excluded from primary
  guarantees.

---

### DG-C03 — Validators May Accept Conflicting KERLs Indefinitely

**Claim (normalized):**  
Different validators may accept different valid KERLs for the same identifier,
and such divergence may persist indefinitely without protocol-level resolution.

**Mapped Concepts:**  
- Section 7 (Validator behavior and divergence)

**Assumptions Implicated:**  
- A12 (Validator diversity)  
- A13 (Policy variance)

**Exact thesis excerpts (≤ ~25 words each):**
- “Two disjoint parts of the network … could be using two different versions of a KERL …”  
  (Ch. 4, §4.1, p. 38)
- “KERI is therefore not duplicity-resistant but only duplicity-evident.”  
  (Ch. 4, §4.1, p. 38)

**Scope / precision notes:**  
- This is a **non-convergence** claim, not a cryptographic invalidity claim.
- Permanent divergence is treated as a permitted outcome.

---

### DG-C04 — Recovery Rotation Blocks Proof of a Single Authoritative KERL

**Claim (normalized):**  
Recovery rotation semantics allow correct witnesses to sign certain conflicting
events, enabling multiple fully verifiable forks and preventing proof of a
single authoritative KERL per controller.

**Mapped Concepts:**  
- Section 7.4 (Global convergence vs local consistency)

**Assumptions Implicated:**  
- None beyond the base model

**Exact thesis excerpts (≤ ~25 words each):**
- “it is possible for correct witnesses to sign conflicting events …”  
  (Ch. 3, §3.2.2, p. 28)
- “This allows for ‘forked’ KERLs where both … forks are fully verifiable …”  
  (Ch. 3, §3.2.2, p. 28)
- “prevents us from proving stronger properties that only allow for one version …”  
  (Ch. 3, §3.2.2, p. 28)

**Scope / precision notes:**  
- This is a limitation on **provability of uniqueness**, not on validity.
- It narrows the strength of DG-C01.

---

### DG-C05 — Practical Mitigation Requires Governance and Monitoring

**Claim (normalized):**  
Effective mitigation of duplicity in real deployments likely requires governance,
monitoring, or centralized archival services (e.g., a “super watcher”), which
introduce additional trust assumptions.

**Mapped Concepts:**  
- Section 6 (Observer layer)  
- Section 7 (Validator behavior)

**Assumptions Implicated:**  
- A8–A11 (Observer assumptions)

**Exact thesis excerpts (≤ ~25 words each):**
- “getting caught doing such a thing could have serious repercussions …”  
  (Ch. 4, “Fighting Duplicity”, p. 39)
- “GLEIF … plans to adopt the solution of a ‘super watcher’ …”  
  (Ch. 4, “Fighting Duplicity”, p. 39)
- “it requires a centralized component that needs to be trusted …”  
  (Ch. 4, “Fighting Duplicity”, p. 39)

**Scope / precision notes:**  
- These mechanisms are **non-protocol** and **deployment-specific**.
- They trade decentralization for stronger practical assurances.

---

### DG-C06 — Strong Security Results Depend on Narrow Scope and Strong Assumptions

**Claim (normalized):**  
Del Giudice’s strongest security results apply only within a constrained scope:
honest controllers, bounded witness faults, reliable communication, and
uncompromised pre-committed rotation keys. Malicious controller behavior breaks
termination and liveness guarantees.

**Mapped Concepts:**  
- Section 6.3 (Ambient duplicity detection)  
- Section 7.4.3 (Eventual awareness)

**Assumptions Implicated:**  
- A1–A4 (Cryptography, witness bounds, honest controller)  
- A8–A11 (Observer-related assumptions, implicitly excluded from guarantees)

**Exact thesis excerpts (≤ ~25 words each):**
- “analysis … will only look at the guarantees that KAWA can provide to an honest controller …”  
  (Ch. 3, §3.1.4, p. 26)
- “A can break C’s private key … but not the pre-committed rotation keys …”  
  (Ch. 3, §3.1.4, p. 26)
- “if C doesn’t follow the protocol … we cannot prove a termination property.”  
  (Ch. 3, §3.2.3, p. 28)

**Scope / precision notes:**  
- Any use of DG’s proofs must carry these assumptions forward explicitly.
- Dropping them materially changes the security interpretation.

---

## 8.3 Explicit Omissions Relative to the KERI Specification

The following KERI mechanisms are present in the specification but are not
analyzed in depth in the thesis:

- Watchers, jurors, and judges as first-class security mechanisms
- Effects of delegation on attack surface and recovery
- Multisignature controller configurations
- Governance-driven fork resolution
- Economic or reputational incentives for observers

These omissions should be considered boundary conditions, not oversights,
when interpreting conclusions.

---

## 8.4 Terminology Normalization

Several terms used in the thesis correspond to more precise concepts in this
document:

| Thesis Term | Model Mapping |
|------------|---------------|
| Consistency | P2 (Section 5.6) |
| Safety | Cryptographic validity (Section 7.5.1) |
| Liveness | Controller progress (Section 7.5.2) |
| Agreement | Witness-scoped agreement (Section 5) |
| Eventual consistency | Eventual awareness (Section 7.4.3) |

This mapping should be applied before comparative or critical analysis.

---

## 8.5 Analytical Status

This section establishes:
- A stable index of claims
- Their scope and dependencies
- Known omissions and terminology shifts

Evaluation of correctness, sufficiency, or relevance must occur in a separate
analysis artifact.

## Output Hygiene and Formatting Constraints (Normative)

All generated analytical text for this project MUST comply with the following constraints:

1. Markdown purity
   - Output MUST be valid, plain Markdown.
   - Output MUST NOT contain any tool-, UI-, or model-generated citation artifacts
     (e.g., contentReference[], oaicite markers, inline provenance tags, or similar).
   - Provenance, if needed, MUST be expressed only in natural language or by
     human-authored citations added later.

2. Typographic restraint
   - Use straight ASCII quotes only.
   - Avoid smart quotes, typographic dashes, or other presentation-layer glyphs.
   - Avoid bold and italics except where syntactically required (e.g., section headings).
   - Do not rely on typographic emphasis to carry analytical meaning.

3. Analysis-first prose
   - Prefer precise declarative sentences over rhetorical emphasis.
   - Treat Markdown as a serialization and interchange format, not a presentation format.
   - Assume all output may be version-controlled, diffed, or re-ingested by future tools.

These constraints are mandatory and apply to all analyses, summaries, and draft text
produced within this project.
