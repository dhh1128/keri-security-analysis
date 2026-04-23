# Analysis of DG-C03

**Claim (as catalogued):**  
Different validators may accept different valid KERLs for the same identifier, and such divergence may persist indefinitely without protocol-level resolution.

---

## 0. Objective-Function Alignment

DG-C03 makes a **descriptive claim** about KERI's behavior under validator autonomy. It does not explicitly criticize KERI for failing to achieve a security goal; rather, it observes a *permitted outcome* of KERI's design.

The claim is best understood as operating within a **survivability-oriented framing**, acknowledging that:
- KERI allows permanent divergence (Section 7.4.4)
- Divergence is an expected outcome when validators are autonomous and non-coordinated (Section 7.9)
- Detection and evidence preservation are prioritized over prevention and convergence

However, the concluding statement—"KERI is therefore not duplicity-resistant but only duplicity-evident"—may imply an **invulnerability-oriented expectation** (that duplicity should be *prevented*, not merely *detected*). This tension must be resolved during analysis.

**Alignment Assessment:**  
The descriptive portion of the claim aligns with KERI's survivability-oriented design. The evaluative conclusion ("not duplicity-resistant") depends on whether "resistance" is interpreted as:
- **Prevention** (invulnerability framing) → misalignment with KERI's goals
- **Detectability + consequences** (survivability framing) → alignment with KERI's goals

---

## 1. Claim Summary

DG-C03 asserts that KERI permits scenarios where independent validators accept different, cryptographically valid KERLs for the same identifier, and that this divergence may persist indefinitely. The claim further characterizes this as evidence that KERI is "duplicity-evident" rather than "duplicity-resistant."

Descriptively, the claim states:
- Validators with disjoint network views or data sources may observe different KERLs
- Both KERLs may be internally valid and sufficiently witnessed
- No protocol mechanism forces validators to converge on a single history
- This state of divergence can persist permanently

Evaluatively, the claim interprets this behavior as a limitation: KERI can detect duplicity but cannot prevent it or enforce convergence.

---

## 2. Faithfulness to KERI-as-Specified

**Assessment:** The descriptive portions of DG-C03 are **faithful** to KERI-as-specified.

Supporting evidence from background.md:

1. **Validators are autonomous and non-coordinated** (Section 7.1):
   - "Validators do not share state by default"
   - "May have disjoint trust relationships"
   - "May never interact directly"

2. **No protocol-mandated convergence** (Section 7.4.2):
   - "KERI does not guarantee global convergence"

3. **Permanent divergence is allowed** (Section 7.4.4):
   - "Permanent divergence is an allowed outcome"

4. **Validator diversity and policy variance are acknowledged** (A12, A13):
   - Validators may observe different network subsets
   - Validators may apply incompatible fork-handling policies

5. **Duplicity detection vs. prevention** (Section 4.5, 4.4.2):
   - "KERI is fundamentally a detection-oriented system"
   - "KERI does not attempt to prevent [malicious controller duplicity]"
   - "Security relies on detectability and consequences, not impossibility"

**Evaluative characterization:**  
The statement "not duplicity-resistant but only duplicity-evident" could mislead readers depending on interpretation:
- If "resistance" means *prevention*, the claim is accurate and faithful
- If "resistance" means *survivability* (detection + response), the phrasing understates KERI's security model

However, the claim does not appear to *criticize* KERI for lacking a stated goal. It accurately describes a design choice.

**Conclusion:** No material mischaracterization detected. The claim faithfully represents KERI's non-convergence properties.

---

## 3. Assumption Sensitivity

DG-C03 relies on two explicit assumptions:

**A12 — Validator Diversity:**  
Validators may observe different subsets of the network and data sources.

**A13 — Policy Variance:**  
Validators may apply incompatible fork-handling policies.

**Sensitivity Analysis:**

**Under optimal deployment:**
- Even with active observers (watchers, jurors) and high-quality governance, A12 and A13 remain true in principle
- Observers increase *awareness* but do not *enforce convergence* (Section 7.8)
- Validators retain autonomy over acceptance rules (Section 7.3)

**Under plausible suboptimal deployment:**
- Sparse or siloed observer networks exacerbate divergence likelihood
- Weak governance or inconsistent fork policies increase divergence duration

**Under artificially degraded deployment:**
- Complete observer absence guarantees divergence will be undetected
- However, this is not required for the claim to hold—divergence is permitted *even with observers present*

**Assessment:**  
The claim is **not assumption-sensitive** in a way that invalidates it. Permanent divergence is a protocol-level property, not a deployment artifact. Observers and governance can reduce divergence *probability* or *duration*, but cannot eliminate it as a possible outcome.

**Survivability Impact:**  
Under survivability framing, permanent divergence is a known risk that requires:
- Out-of-band dispute resolution (governance)
- Validator risk management (policy choices)
- Ecosystem norms (e.g., relying party due diligence)

These are operational mitigations, not protocol guarantees.

---

## 4. Missing Factors or Context

**Omitted KERI features that are relevant:**

1. **Observer mechanisms** (Section 7.8, 4.4.4):
   - Watchers, jurors, and judges can detect duplicity and inform validators
   - However, DG correctly notes that observers do not *enforce* convergence
   - Omission does not materially change the claim's validity

2. **Governance and consequences** (Section 4.4.2):
   - KERI assumes duplicity has *reputational or transactional consequences*
   - A malicious controller who creates divergent histories may lose trust
   - These are out-of-band mechanisms, correctly excluded from protocol analysis

3. **Local durability vs. global convergence** (Section 7.4.1, 7.4.2):
   - KERI guarantees local consistency, not global convergence
   - This distinction is implicit in DG-C03 but not explicitly stated
   - Could be clarified for readers unfamiliar with KERI's non-consensus design

**Does omission bias the reader?**

The claim could be read as implying KERI has a *deficiency* because it lacks convergence. However:
- Section 7.9 states: "Divergence is not a protocol failure"
- Section 1.3 lists global total ordering as an explicit non-goal

A reader familiar with KERI's survivability framing will understand divergence as *permitted*, not *problematic*. A reader expecting blockchain-like convergence may misinterpret the claim as identifying a flaw.

**Recommendation:**  
For maximum clarity, DG-C03 could benefit from a clarifying sentence:
> "This divergence reflects KERI's design as a detection-oriented system rather than a consensus protocol. It is a permitted outcome, not a protocol failure."

However, as written, the claim does not *mischaracterize* KERI—it accurately describes permitted behavior.

---

## 5. Logical or Analytical Errors

**Category Errors:**  
None detected. The claim does not treat permanent divergence as a "failure" in violation of KERI's stated goals.

**Goalpost Shifting:**  
None detected. The claim does not demand prevention when KERI specifies detection.

**Equivocation:**  
The phrase "not duplicity-resistant but only duplicity-evident" could be equivocal:
- If "resistant" means "prevents duplicity," the statement is accurate
- If "resistant" means "detects and enables response," the statement is imprecise

However, this is a terminological ambiguity, not a logical error. The intended meaning is clear from context.

**Unstated Objective-Function Assumptions:**  
The claim does not explicitly assume invulnerability as a requirement. However, framing duplicity-evidence as "only" (rather than "correctly") may subtly imply prevention is preferable. This is a rhetorical choice, not a logical flaw.

**Conclusion:**  
No material logical errors detected. The claim is analytically sound.

---

## 6. Net Effect on Security Interpretation

**If read without correction, how would DG-C03 affect a casual reader's understanding?**

**Readers with consensus/blockchain background:**
- May interpret "not duplicity-resistant" as a criticism
- May underestimate KERI's security if they expect convergence as a baseline
- Risk: Misunderstanding KERI as "weaker than a blockchain" when it solves a different problem

**Readers familiar with KERI's survivability model:**
- Will recognize permanent divergence as an expected outcome
- Will understand detectability as the primary security property
- No misunderstanding likely

**Readers evaluating KERI for real-world use:**
- May correctly conclude KERI requires governance and monitoring
- May overestimate risk if unaware that divergence is detectable and consequential

**Net Effect:**  
The claim is **accurate but potentially misleading** without context. It could cause readers to:
- Understate KERI's security (by focusing on lack of prevention)
- Overstate KERI's limitations (by ignoring detection and consequences)

However, **no criticism survives objective-function alignment** if KERI is correctly evaluated as a survivability-oriented system rather than a consensus protocol.

**Corrected Understanding:**  
KERI permits permanent validator divergence. This is not a bug—it is a design choice that prioritizes:
- Autonomy over forced agreement
- Detectability over prevention
- Governance-based resolution over protocol-enforced convergence

Whether this trade-off is acceptable depends on deployment context and risk tolerance.

---

## 7. Pragmatic CISO's Operational Plausibility Notes

**[Explicitly non-normative. Does not affect Sections 1–6 conclusions.]**

**Likelihood of divergence in practice:**

In early or imperfect KERI deployments:
- **High likelihood** of divergence in the absence of mature observer infrastructure
- Validators relying solely on controller-provided KERLs or disjoint witness sets will diverge easily
- Siloed ecosystems (e.g., regional or industry-specific deployments) may operate indefinitely with conflicting histories

**Real-world consequences:**

- **Financial transactions:** A payment processor accepting one KERL and a bank accepting another could lead to double-spend scenarios or contested ownership
- **Supply chain:** Different auditors accepting different histories could enable inventory fraud
- **Credential verification:** Divergent views of a credential issuer's key state could enable credential forgery or repudiation

**Operational mitigations external to protocol:**

1. **Observer deployment standards:**
   - Require high-overlap watcher networks as a precondition for production use
   - Establish SLAs for watcher uptime and polling frequency
   - Implement alerting on detected divergence with low latency

2. **Governance frameworks:**
   - Define canonical dispute resolution processes
   - Require validators to escalate divergence rather than silently accepting a fork
   - Publish authoritative KELs for high-stakes identifiers (e.g., root authorities)

3. **Validator policy defaults:**
   - Reject identifiers on detection of duplicity (fail-closed)
   - Require human review before accepting minority-branch KERLs
   - Integrate with threat intelligence feeds for known-malicious controllers

4. **Ecosystem norms:**
   - Relying parties should verify identifiers with multiple independent validators
   - High-value transactions should require evidence of observer coverage
   - Public logging of accepted KERLs to enable ex-post auditing

**Practical survivability assessment:**

Even with divergence, KERI can maintain mission continuity if:
- Duplicity is detected promptly (requires observers)
- Consequences are enforced (requires governance)
- Validators have clear escalation paths (requires policy)

Without these operational layers, KERI's protocol-level security (detection) may be insufficient for high-stakes use cases.

**Bottom line for CISOs:**
- Protocol permits divergence → must assume divergence will occur
- Detectability is valuable → but only if detection is operationalized
- Governance is not optional → it is a required component of KERI security
- Risk tolerance matters → low-stakes use cases tolerate divergence better than financial systems

This does not invalidate KERI, but it does highlight that protocol-level properties must be complemented by operational rigor to achieve practical security.