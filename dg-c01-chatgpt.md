## DG-C01 — *KAWA Can Provide Fork-Resistance for Honest Controllers (Under Strong Assumptions)*

### 1. Claim Summary

Del Giudice’s first claim is that **KERI’s Algorithm for Witness Agreement (KAWA)** can provide meaningful fork-resistance—specifically *validity*, *consistency*, and *reliability*—*when the controller is honest, when witnesses satisfy strong Byzantine-fault-tolerant assumptions, and when the adversary does not possess the controller’s signing keys*. In this framing, KAWA behaves analogously to a BFT agreement protocol scoped to a single controller’s establishment events: if enough correct witnesses participate and do not equivocate, they will only accept events genuinely produced by the controller, and they will not accept two different establishment events at the same sequence number for the same identifier.

Importantly, the claim is not that KERI prevents all forks or guarantees global agreement. Rather, it is a **conditional, local property**: under a constrained threat model (honest controller, bounded witness faults, proper thresholds, and no controller key compromise), witnesses will not internally diverge during establishment events. The claim is therefore about *local durability and agreement among witnesses*, not about global convergence among validators or universal fork prevention.

---

### 2. Faithfulness to KERI-as-Specified

Within its stated scope, the claim is **faithful to KERI-as-specified**.

KERI explicitly frames KAWA as a BFT-style agreement mechanism that operates at the level of **witness sets chosen by the controller**, and only for **establishment events**. The specification and the canonical background both make clear that:

- KERI does **not** aim for global consensus.
- KERI does **not** guarantee fork prevention in the presence of a malicious or compromised controller.
- KAWA’s guarantees are conditional and scoped.

In addition, the modeling choice that witnesses appear as **non-transferable AIDs** in the backer list is not merely an analytical simplification; it is **normative in KERI-as-specified**. DG-C01’s assumptions therefore align with the actual witness design rather than relaxing it.

DG-C01 respects these boundaries. It does not criticize a non-goal, nor does it assume properties that KERI disclaims. The claim accurately characterizes KAWA’s mechanics and correctly limits its guarantees to honest controllers and bounded witness faults.

A casual reader is unlikely to be misled *by this claim alone* into believing KERI is more secure than it is, because the assumptions and scoping are explicit and narrow.

---

### 3. Assumption Sensitivity

The claim is **highly sensitive** to its assumptions:

- **Honest controller without key compromise (A3):** This is the single most critical assumption. If the controller equivocates intentionally or its signing keys are compromised, the guarantees collapse immediately. KERI explicitly treats malicious or compromised controllers as out of scope for strong agreement guarantees.
- **Bounded witness faults and non-equivocation (A2, A4):** The claim inherits classical BFT assumptions. If witnesses collude, equivocate, or fall below threshold discipline, consistency no longer holds.
- **Threshold discipline (A7):** Misconfigured thresholds (too low, or poorly distributed witnesses) materially weaken the result.
- **Observer assumptions are excluded:** DG-C01 implicitly assumes *no help* from observers; it is purely a KAWA-level claim.

These assumptions correspond to **KERI’s optimal or idealized deployment**, not necessarily to early, sparse, or adversarial real-world deployments. Even modest degradation (lazy witnesses, partial compromise, poor diversity) erodes the guarantee.

---

### 4. Missing Factors or Context

The claim **deliberately omits** several factors that materially affect real-world security outcomes, but these omissions are consistent with its stated scope:

- **Observer mechanisms** (watchers, jurors, judges) are not considered, even though they materially affect *detectability* of forks outside a single witness set. Observers are not required to validate DG-C01, but they are required to generalize KERI’s security story beyond local prevention.
- **Validator behavior and policy variance** are excluded; the claim does not address whether different validators will converge on the same KERL.
- **Detectability vs. prevention** is cleanly separated; the claim is about preventing forks *among correct witnesses*, not about detecting duplicity globally.

These omissions do not invalidate the claim, but they do mean that readers who generalize it beyond KAWA’s local scope may overestimate KERI’s end-to-end security if they fail to account for observers and validator policy diversity.

---

### 5. Logical or Analytical Errors

There are **no internal logical fallacies** in DG-C01 as stated.

The claim does not commit category errors (e.g., treating non-goals as failures), nor does it conflate detectability with impossibility. However, it relies on a **classical BFT objective function**—agreement and consistency—which can invite misinterpretation if readers implicitly import *global consensus* expectations.

Here, *consistency* must be read strictly as **witness-scoped non-acceptance of conflicting establishment events**, not as global agreement or convergence across validators. Misreading this term is a *reader-side risk*, not an error in the claim itself.

---

### 6. Net Effect on Security Interpretation

Read in isolation and with its assumptions intact, DG-C01 makes KERI appear **appropriately secure under a narrow, correctly aligned objective function**: local agreement for honest controllers under strong witness assumptions.

Problems arise only if the claim is subconsciously reinterpreted as a statement about:
- malicious or compromised controllers,
- global convergence, or
- system-wide fork prevention.

When correctly scoped, the claim survives scrutiny.

---

### 7. Pragmatic CISO’s Operational Plausibility Notes (Non-Normative)

From a deployment realism perspective:

- **Honest-controller and uncompromised-key assumptions are often violated in practice**, not necessarily due to malice but due to compromise, misconfiguration, or operational error.
- **Witness quality and diversity are operational risks**, not purely technical parameters. Small or homogeneous witness sets are common in early deployments.
- **KAWA’s guarantees are brittle under partial failure**: they do not degrade gracefully; they fail sharply once thresholds or honesty assumptions are breached.
- **Observers matter in practice**, even though they are optional in the protocol. Deployments that omit them will experience materially weaker security *without violating the spec*.

In short, DG-C01 describes what KERI can do *when everything goes right*. Real systems should assume that not everything will—and plan accordingly.
