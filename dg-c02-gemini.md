# Analysis of DG-C02

**Claim Summary (from catalog):**
KERI does not natively prevent a malicious controller from creating duplicitous histories. At best, duplicity may become detectable through evidence propagation, but neither prevention nor timely detection is guaranteed.

---

### 0. Objective-Function Alignment

This claim adopts an **invulnerability-oriented framing** regarding the prevention of duplicity, while acknowledging a **survivability-oriented framing** regarding its detection.

The claimant correctly identifies that KERI does not provide *prevention* (making the attack impossible), which is an explicit non-goal of the protocol. However, by framing the lack of prevention as a primary observation, the claim implicitly measures KERI against a goal of invulnerability (global consensus/total ordering) that KERI deliberately eschews in favor of a mission-survivability model. The alignment is partial: it accurately describes KERI’s mechanics but emphasizes the absence of properties KERI disclaims.

---

### 1. Claim Summary

The claim states that KERI lacks an internal mechanism to stop a controller from intentionally issuing two different, yet cryptographically valid, versions of its Key Event Log (KEL) for the same sequence number.

The thesis argues that while such "duplicity" can eventually be discovered by comparing different logs (ambient verifiability), there are no protocol-level guarantees that this detection will happen quickly, or even at all, if different groups of verifiers never exchange information. Consequently, KERI is characterized as being "duplicity-evident" rather than "duplicity-resistant".

---

### 2. Faithfulness to KERI-as-Specified

The claim is **highly faithful** to KERI’s specified mechanics and non-goals. KERI explicitly disclaims global total ordering and instantaneous fork resolution.

The claim correctly identifies that:

* Duplicity is an act of equivocation by a controller, not a cryptographic failure.
* Witness agreement (KAWA) is local to a controller's witness set and does not provide global convergence.
* A malicious controller can collude with its own witnesses to produce multiple "sufficient agreements".

The characterization accurately reflects that KERI is a **detection-oriented system**.

---

### 3. Assumption Sensitivity

The claim is sensitive to the following assumptions:

* **A3 (Honest Controller):** The claim specifically analyzes the **violation** of A3, which is a normative part of KERI's threat model.
* **A5 (Observer Presence):** The claim assumes a plausible but suboptimal deployment where observers (watchers) may be "absent, lazy, siloed, or non-overlapping".
* **A12 (Validator Diversity):** The claim relies on validators observing different subsets of the network, which is an expected state in KERI.

The claim's validity holds even under KERI's optimal deployment of protocol mechanics, because those mechanics are not designed to provide the prevention the claimant notes is missing.

---

### 4. Missing Factors or Context

The claim acknowledges the **Observer Layer** (watchers, jurors, judges) but treats it as auxiliary rather than core to the security outcome.

* **Detectability as a Deterrent:** The claim omits the "mission survivability" context where the *risk of detection* and subsequent loss of reputation/authority serves as the primary economic and governance check against malicious controllers.
* **Validator Autonomy:** It underplays that validators *choose* their risk level by selecting their own observers.

While these omissions do not make the claim technically incorrect, they bias the reader toward seeing KERI's lack of prevention as a "hole" rather than a calculated design tradeoff for decentralization and performance.

---

### 5. Logical or Analytical Errors

The claim avoids direct logical fallacies but borders on a **category error** by framing a deliberate non-goal (fork prevention) as a lack of "native protection".

By stating that KERI "doesn't provide any native way of protecting validators from duplicity," the claimant defines "protection" as "prevention." Within a survivability-oriented model, "protection" includes the provision of immutable evidence for adjudication. The claim implicitly imports an invulnerability-oriented objective function without acknowledging that KERI's "native" protection is its structure for ambient detection.

---

### 6. Net Effect on Security Interpretation

Read without correction, this claim would likely lead a casual reader to believe KERI is **less secure** than it is, or perhaps "broken," if the reader's baseline for security is a blockchain-style global consensus.

The criticism survives objective-function alignment as a statement of fact: KERI does not prevent duplicity. However, it fails to credit the system's "mission survivability" because it evaluates detection as a secondary, non-guaranteed feature rather than the primary intended defense mechanism.

---

### 7. Pragmatic CISO's Operational Plausibility Notes

From a pragmatic perspective, this claim hits the "Real World" nail on the head:

* **The "Silo" Problem:** In early or fragmented KERI deployments, the assumption that observers will effectively "cross-pollinate" KELs is risky. In a corporate or state environment (like the Swiss e-ID case), the "super watcher" (DG-C05) is the only way most CISOs would sign off on duplicity detection.
* **Detection is not Remediation:** Even if duplicity is detected, the protocol doesn't tell you *what to do*. A CISO faces a business continuity nightmare if an identifier is suddenly "proven" duplicitous. The manual governance required to resolve such a fork is an operational cost often left out of technical specs.
* **Incentive Gap:** There is currently no clear economic incentive for independent parties to run high-diligence Watchers for identifiers they don't directly transact with. Without quorums of observers, "ambient detection" remains a theoretical hope rather than an operational reality.

In short: The claim is operationally sound. While KERI provides the *evidence* for security, the *security itself* is a function of the monitoring infrastructure the user is willing to pay for.

Would you like me to analyze DG's third claim (DG-C03) regarding indefinite divergence next?