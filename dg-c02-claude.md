# Analysis of DG-C02

**Claim Summary (from catalog):**  
KERI does not natively prevent a malicious controller from creating duplicitous histories. At best, duplicity may become detectable through evidence propagation, but neither prevention nor timely detection is guaranteed.

---

## 0. Objective-Function Alignment

This claim assumes an **invulnerability-oriented objective function** when it evaluates KERI for "preventing" duplicity by malicious controllers. However, KERI adopts a **survivability-oriented security model** where:

- Duplicity by malicious actors is treated as *inevitable* in adversarial deployments
- Security is evaluated through *detectability*, *evidence preservation*, and *accountability*
- Prevention mechanisms (witness thresholds, pre-rotation) target *honest controllers under attack*, not malicious controllers

**Alignment assessment:** The claim criticizes KERI for lacking a capability (prevention of malicious controller duplicity) that is **explicitly outside KERI's design goals**. KERI's security model assumes malicious controllers can create duplicitous histories and focuses on making such duplicity *detectable* and *provable* rather than *impossible*.

The claim is factually correct about what KERI does not do, but frames this as a deficiency rather than a deliberate design choice aligned with survivability objectives.

---

## 1. Claim Summary

Del Giudice asserts that KERI cannot prevent a malicious controller from generating multiple conflicting event histories (duplicity). The claim acknowledges that such duplicity might become detectable if observers are present and active, but emphasizes that KERI provides no guarantees about whether or when detection will occur.

The evaluative conclusion implicit in the claim is that KERI's lack of prevention constitutes a security limitation. This framing treats prevention as the relevant success criterion, rather than detection and accountability.

---

## 2. Faithfulness to KERI-as-Specified

The claim is **faithful to KERI's mechanics** but **misaligned with KERI's stated security objectives**.

**Accurate characterizations:**
- KERI does not prevent malicious controllers from creating duplicity
- Detection depends on observer presence and activity (watchers, jurors, judges)
- KERI provides no protocol-level guarantees on detection timing

**Implicit mischaracterization:**
- Treating lack of prevention as a security failure conflates KERI with consensus systems that aim for global ordering
- KERI explicitly adopts a detection-based security model for malicious actors
- The specification positions duplicity-evidence (not duplicity-prevention) as the primary defense

**Effect on reader perception:** A casual reader would likely conclude KERI is "less secure than it should be" without understanding that prevention of malicious controller duplicity is a deliberate non-goal. The claim makes KERI appear deficient by measuring it against objectives it explicitly disclaims.

---

## 3. Assumption Sensitivity

The claim's strength depends critically on which deployment assumptions hold:

**Optimal deployment (strong observer coverage):**
- Watchers actively monitor all witness sets
- Jurors aggregate conflict evidence
- Judges provide governance-backed resolution
- Result: Duplicity is likely detected rapidly; malicious controllers face reputational/legal consequences

**Plausible but suboptimal deployment:**
- Sparse watcher coverage
- Inconsistent monitoring policies
- Delayed evidence propagation
- Result: Detection may occur but with significant latency; some conflicts may persist

**Artificially degraded deployment:**
- No watchers present
- No observer overlap between validator populations
- Result: Duplicity may go undetected indefinitely; claim is maximally true

**Assumption sensitivity verdict:** The claim is **highly sensitive** to observer layer assumptions (A8-A11). Under optimal deployment, the practical security impact is minimal (detection occurs, reputation is lost). Under degraded deployment, the impact is severe (persistent ambiguity, successful fraud).

The claim implicitly assumes weak observer presence without stating this dependency.

---

## 4. Missing Factors or Context

**Key omissions:**

1. **Detectability vs. prevention trade-off:** The claim does not acknowledge that KERI consciously trades prevention for other properties (low latency, no global consensus requirement, controller autonomy).

2. **Observer mechanisms:** While Del Giudice mentions watchers briefly, the claim does not analyze how watchers, jurors, and judges *change the practical threat model*. In deployments with active observation, duplicity by malicious controllers becomes a high-risk, low-reward attack.

3. **Cryptographic accountability:** The claim does not emphasize that duplicity produces *cryptographic proof of malfeasance*. Unlike reputation systems where evidence is disputable, KERI duplicity is mathematically verifiable. This enables legal, economic, or governance responses.

4. **Comparison class:** The claim does not clarify what alternative systems *do* prevent malicious controller duplicity without global consensus. X.509 CAs delegate this to trusted authorities; blockchain systems require proof-of-work or stake. KERI's choice reflects different trust assumptions.

**Bias introduced:** These omissions bias the reader toward seeing KERI as "broken" rather than as making explicit trade-offs consistent with decentralized key management without global state.

---

## 5. Logical or Analytical Errors

**Category error (non-goal treated as failure):**  
The claim treats KERI's inability to prevent malicious controller duplicity as a security deficiency, when in fact KERI explicitly adopts a detection-based model for this threat. This is analogous to criticizing a smoke detector for not preventing fires.

**Goalpost confusion:**  
The claim uses language like "KERI doesn't provide any native way of protecting validators" which implies validators should be *unable to encounter* duplicity. But KERI's protection model is that validators can *detect and prove* duplicity, not that they are shielded from seeing it.

**Equivocation between detectability and impossibility:**  
The phrase "at best, duplicity may become detectable" treats detectability as inferior to prevention without arguing *why* prevention is required given KERI's threat model and design constraints.

**Material distortion:** These errors cause a reader to believe KERI is insecure by design, when in fact KERI is secure *for its stated objectives* but insecure *for objectives it explicitly rejects*.

---

## 6. Net Effect on Security Interpretation

**Effect on casual reader:** The claim makes KERI appear **less secure than it is** by:
- Evaluating KERI against an invulnerability objective function it does not claim
- Omitting the role of observers in practical security
- Not contextualizing the prevention/detection trade-off

**Does any criticism survive objective-function alignment?**  
Yes, but reframed: Even within a survivability model, KERI's security *in practice* depends heavily on observer deployment quality. The valid residual criticism is:

"KERI delegates malicious controller detection to an observer layer that is optional, deployment-specific, and not guaranteed to be present or effective. Deployments with weak observer coverage may experience persistent duplicity."

This reframed criticism is legitimate and important for real-world risk assessment. However, it is a critique of *deployment readiness and ecosystem maturity*, not of KERI's protocol design.

---

## 7. Pragmatic CISO's Operational Plausibility Notes

**Non-normative; does not alter Sections 1-6 conclusions.**

**Likelihood of weak observer coverage (early deployments):**  
High. Watchers require infrastructure, operational discipline, and coordination. Early KERI adopters may deploy identifiers without robust observation, either due to cost, complexity, or underestimating risk. In such environments, malicious controller duplicity could indeed go undetected for extended periods.

**Real-world failure modes:**
- Underfunded watcher infrastructure (small deployments run by enthusiasts or startups)
- Siloed observers with no evidence-sharing mechanisms
- Inconsistent polling frequencies (watchers check weekly instead of continuously)
- Misconfiguration (watchers poll wrong witness sets, fail to aggregate evidence)
- Alert fatigue (evidence of duplicity exists but is not acted upon)

**Practical consequences:**
- Delayed detection: Duplicity discovered weeks or months after occurrence, allowing fraudulent transactions or credential issuance
- Partial network splits: Different validator populations accept different forks indefinitely
- Reputational ambiguity: Disputes over "who saw what when" complicate governance responses

**Operational mitigations (external to protocol):**
- Default watcher deployment in reference implementations
- SLAs requiring minimum observer coverage for high-value identifiers
- Ecosystem norms (e.g., credential issuers require proof of watcher coverage before accepting an identifier)
- Audits and compliance frameworks mandating observation infrastructure
- Economic incentives (insurance, staking) tied to observer quality

**Survivability-in-practice assessment:**  
In mature, well-resourced deployments (e.g., GLEIF for legal entity identifiers), observer coverage is likely strong and duplicity detection is plausible. In ad-hoc, grassroots, or cost-constrained deployments, the risk of undetected malicious controller duplicity is material and should inform deployment decisions.

The protocol provides the *tools* for detection; operational reality determines whether those tools are deployed.