<!--
Before any analysis, you MUST restate the claim verbatim from the claims catalog, including its ID. If you cannot do so, stop and ask.

Phase 1: Resolve identifiers (claim ID → normalized text).
Phase 2: Analyze.
Analysis output is invalid if Phase 1 is missing.
-->

## Standard Analysis Template for KERI Security Claims

The goal of a standard analysis is not to break or destroy a claim, but to hold it to a rigorous bar of logic and accuracy.

What follows is a set of instructions that are very detailed. However, although the instructions are detailed, your responses should not be overly long. Do not suppress important information, but always remember that concision is desirable.

Begin the analysis with a markdown h1 having content in this format: "Analysis of DG-C01". After that header, repeat the claim summary as it appears in the catalog so readers will not have to look it up. After this standard beginning, proceed as follows: 

### 0. Objective-Function Alignment

Before analyzing the claim, the analyst MUST explicitly identify the security objective function being applied.

- **Invulnerability-oriented framing** assumes that security requires prevention of entire classes of attack (e.g., forks, equivocation, conflicting histories) via mechanisms such as global ordering or consensus.
- **Survivability-oriented framing** does value prevention. However, it also assumes that some adversarial behaviors are inevitable and evaluates security in terms of a gestalt perspective that includes invulnerability, detectability, evidence preservation, recoverability, and mission-level continuity under disturbance.

KERI, as specified, adopts a **survivability-oriented security model**.  
Claims that criticize KERI for lacking prevention or global consistency MUST therefore be evaluated as either:
- identifying a deliberate non-goal aligned with survivability-oriented design, or
- demonstrating a genuine security failure only if the claim explicitly argues that invulnerability is a required objective and that KERI’s detection-and-response mechanisms are insufficient under stated assumptions.

The analyst MUST state which objective function the claim assumes and whether that assumption aligns with KERI’s design goals.

---

 ### 1. Claim Summary
 
Summarize the claim in 1-2 paragraphs using language accessible to a technically literate reader with background in cryptography, cybersecurity, and decentralized identity -- but not PhD level formalisms.

The summary MUST:
- distinguish descriptive statements about KERI’s behavior from evaluative conclusions,
- avoid importing unstated security goals, and
- preserve the claimant’s intended scope.

---

### 2. Faithfulness to KERI-as-Specified

Is the claim based on a characterization of KERI’s:
- assumptions,
- guarantees,
- non-goals, and
- threat model

that is faithful to the KERI specification and the canonical background?

Note explicitly whether the claim:
- criticizes a stated non-goal,
- assumes properties KERI explicitly disclaims, or
- misstates protocol mechanics or roles.

Indicate whether any mischaracterization would cause a casual reader to believe KERI is more or less secure than it is under its stated objectives.

---

### 3. Assumption Sensitivity

How sensitive is the claim to its assumptions?

For each material assumption, note whether it corresponds to:
- KERI’s optimal deployment,
- a plausible but suboptimal deployment, or
- an artificially degraded or incomplete deployment (e.g., observer absence).

Explicitly identify assumptions about:
- controller honesty,
- witness behavior and thresholds,
- observer presence, overlap, and diligence,
- network liveness.

Assess how assumption choices affect the survivability of the system.

---

### 4. Missing Factors or Context

Does the claim omit any important KERI features, layers, or contextual factors that materially affect the security outcome?

In particular, note whether the claim:
- considers detectability vs prevention,
- accounts for observer mechanisms (watchers, jurors, judges),
- distinguishes local durability from global convergence, or
- conflates protocol guarantees with operational or governance outcomes.

State whether omitted factors bias the reader toward overstating or understating KERI’s security.

---

### 5. Logical or Analytical Errors

Are there logical fallacies or analytical mistakes, such as:
- category errors (e.g., treating non-goals as failures),
- goalpost shifting between prevention and survivability,
- equivocation between detectability and impossibility,
- unstated objective-function assumptions?

Explain whether such errors materially distort the perceived security properties of KERI.

---

### 6. Net Effect on Security Interpretation

Conclude with a brief assessment of how the claim, if read without correction, would affect a casual reader’s understanding of KERI’s security:

- Does it make KERI appear more secure than it is?
- Less secure than it is?
- Secure or insecure under a mismatched objective function?

State clearly whether any criticism survives objective-function alignment.

### 7. Pragmatic CISO's Operational Plausibility Notes

After the six sections above, add this section, noting that it is **explicitly non-normative** and **non-argumentative**. (It does not assess logical correctness, protocol validity, or faithfulness to the KERI specification. Instead, it captures **deployment realism and operational risk**, from a pragmatic security engineering or CISO perspective. In other words, it considers the delta between KERI-as-likely-to-be-deployed and KERI-as-specified.)

Purpose:
- To assess how likely the claim’s assumptions are to hold in *real-world
  deployments*, especially early or imperfect ones.
- To evaluate how deviations from ideal assumptions affect *practical security
  outcomes*, without reclassifying those deviations as protocol failures.

Rules:
- This section MUST NOT introduce new criticisms of the claimant’s logic.
- This section MUST NOT redefine KERI’s goals or guarantees.
- This section MUST NOT be used to “rescue” or “invalidate” a claim.
- It MAY discuss incentives, operational maturity, misconfiguration, partial
  deployment, or governance failure.

Recommended content (when used):
- Likelihood that key assumptions (e.g., observer presence, witness overlap,
  polling frequency) will be weak, uneven, or absent in practice.
- Common real-world failure modes unrelated to protocol mechanics
  (e.g., underfunded monitoring, siloed observers, misconfiguration, miscommunication, human laziness, low alerting fidelity).
- Practical consequences (e.g., delayed detection vs. permanent ambiguity).
- Operational mitigations external to the protocol (e.g., policy, defaults,
  SLAs, audits, ecosystem norms).

Analytical constraint:
> Any insight stated here must be compatible with the conclusions reached in
> Sections 1–6, and must not alter their logical outcome.

This section exists to surface **survivability-in-practice**, not to revise
**security-in-principle**.
