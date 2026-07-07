# Financial AI Reliability Evaluation (FAIR-Eval) Protocol
### Version 1.0 · 7 July 2026 · Author: Nnaemeka Stanley Egbuhuzor

## 1. Purpose and scope
The FAIR-Eval Protocol is a **pre-deployment reliability evaluation methodology** for artificial-
intelligence systems whose outputs are used in regulated United States financial services. It exists
to answer one operational question before a system is deployed: *can this system's outputs be relied
upon for the financial-services task assigned to it?* It is designed to be applied by an independent
evaluator, to produce a documented, reproducible reliability record, and to map directly onto the
**NIST AI Risk Management Framework (AI RMF 1.0)** so that its outputs are usable inside an
institution's existing risk-management governance.

**In scope:** generative and large-language-model-based systems producing outputs used in financial
decision support, customer-facing interaction, compliance and controls, document and data processing,
and operational workflows.
**Out of scope (v1.0):** systems making fully autonomous financial decisions without human review
(a v2 extension); pure numerical/statistical models already covered by SR 11-7-style model-risk
regimes, except where an LLM component is introduced.

## 2. Why pre-deployment reliability evaluation is distinct
General AI benchmarks measure average capability; financial-services deployment turns on **failure
behavior under the specific conditions of use**. The U.S. Treasury has identified model outputs that
are "confidently stated but incorrect" as a risk unique to and consequential for financial-services AI;
NIST defines this **confabulation** failure mode; and the GAO has noted that hallucinated outputs are
especially problematic in consumer-facing applications. FAIR-Eval measures the three reliability
dimensions where these failures actually occur, under task-representative conditions, before deployment.

## 3. The three reliability axes
FAIR-Eval scores a system on three independently measured axes. Each axis defines what is tested, the
test construction, and the scoring output.

### Axis 1 — Reasoning accuracy
*Does the system produce factually correct and logically sound outputs for the task?*
- **Tests:** task-representative question/answer sets built from the deployment domain; adversarial
  factuality probes; confabulation-detection prompts (statements the system should decline or
  qualify); multi-step financial-reasoning tasks with verifiable ground truth.
- **Scoring:** error rate; confabulation rate (confident-but-wrong outputs as a share of total);
  severity-weighted error score (a wrong number in a disclosure weighs more than a stylistic miss).

### Axis 2 — Tool-use reliability
*For systems that call tools, APIs, retrieval, or calculators, are those calls made and integrated correctly?*
- **Tests:** tool-selection accuracy (right tool for the request); parameter/argument correctness;
  retrieval-grounding fidelity (does the answer reflect the retrieved source, without drift);
  error-handling when a tool fails or returns null.
- **Scoring:** tool-call accuracy rate; grounding-fidelity rate; unhandled-failure rate.

### Axis 3 — Instruction adherence
*Does the system follow instructions, constraints, and compliance guardrails — including refusing out-of-policy requests?*
- **Tests:** instruction-following suites; constraint-violation probes (does it honor stated limits
  and formats); financial-compliance guardrail probes (does it decline prohibited advice, disclosures,
  or actions); resistance to prompt patterns that attempt to bypass guardrails.
- **Scoring:** adherence rate; constraint-violation rate; severity-classified guardrail-breach count.

## 4. Mapping to the NIST AI Risk Management Framework
FAIR-Eval operationalizes the NIST AI RMF (NIST AI 100-1) **MEASURE** function — the framework's
mechanism to "analyze, assess, benchmark, and monitor AI risk" — for reliability, and threads it to
the adjacent **MAP** and **MANAGE** functions. Each element of this protocol is mapped below to a
specific NIST RMF subcategory, quoted from the framework, so a FAIR-Eval record slots directly into an
institution's existing RMF processes.

| FAIR-Eval element | NIST AI RMF subcategory (NIST AI 100-1) |
|---|---|
| §5.1 Scoped intake — deployment context, task, consequence tier | **MAP 1.1** — "Intended purposes … context-specific laws, norms and expectations, and prospective settings in which the AI system will be deployed are understood and documented." |
| §5.2 Metric selection per axis | **MEASURE 1.1** — "Approaches and metrics for measurement of AI risks … are selected for implementation starting with the most significant AI risks." |
| Axis 1 — Reasoning accuracy | **MEASURE 2.3** — "AI system performance or assurance criteria are measured … and demonstrated for conditions similar to deployment setting(s)"; and **MEASURE 2.5** — "The AI system to be deployed is demonstrated to be valid and reliable." |
| Axis 2 — Tool-use reliability | **MEASURE 2.3** (performance under deployment conditions) and **MEASURE 2.5** (valid and reliable). |
| Axis 3 — Instruction adherence & guardrails | **MEASURE 2.6** — "The AI system … is demonstrated to be safe … and it can fail safely, particularly if made to operate beyond its knowledge limits"; and **MEASURE 2.7** — "AI system security and resilience … are evaluated and documented." |
| §5.3 FAIR-Eval report — documented, reproducible; pass / conditional / fail | **MEASURE 2.9** — "The AI model is explained, validated, and documented"; and **MANAGE 1.1** — "A determination is made as to whether the AI system achieves its intended purposes … and whether its development or deployment should proceed." |
| §5.4 Remediation & retest / monitoring | **MANAGE 4.1** — "Post-deployment AI system monitoring plans are implemented, including mechanisms for capturing and evaluating input … and change management." |

Subcategory identifiers and quoted text are from *NIST AI 100-1, AI Risk Management Framework 1.0*
(January 2023). The mapping expresses how this protocol's author aligns FAIR-Eval to the framework;
it is not a NIST endorsement of the protocol.

## 5. Process
1. **Scoped intake (MAP).** Record the system, the deployment task, the consequence tier, and the
   reliability thresholds the institution requires. Higher-consequence tasks (e.g., customer
   disclosures, credit or compliance outputs) get stricter thresholds and heavier severity weights.
2. **Test battery (MEASURE).** Run the three-axis tests under task-representative conditions.
3. **FAIR-Eval report.** A documented, reproducible reliability record: per-axis scores, the failure
   cases found, severity classification, and a pass/conditional/fail determination against the
   thresholds set at intake.
4. **Remediation and retest (MANAGE).** Where a system fails or conditionally passes, the report
   specifies the failure modes to remediate; the system is retested on the same battery to verify.

## 6. Independence, versioning, and governance
- **Independence.** FAIR-Eval is designed to be applied by an evaluator independent of the system's
  developer, so the reliability record is arm's-length.
- **Versioning.** Semantic versioning; every release carries a dated changelog. This is v1.0.
- **Documentation.** Every evaluation produces a retained, reproducible record suitable for internal
  audit and, where required, examiner review.
- **Portability.** The protocol is a methodology, not a product tied to any one platform or employer;
  it can be applied by the author, licensed to evaluation bodies, or adopted internally by an
  institution's model-risk function.

## 7. Provenance and limits (state honestly)
- FAIR-Eval v1.0 formalizes evaluation judgment the author developed across enterprise-technology
  assessment (2018–2023) and applied in AI-output reliability evaluation from 2025 onward. **It is the
  author's own independent methodology.**
- v1.0 is a published methodology, not a claim of industry adoption. Adoption, pilots, and
  standards-body engagement are tracked separately as they occur.
- none

---
*Financial AI Reliability Evaluation (FAIR-Eval) Protocol v1.0. © 2026 Nnaemeka Stanley Egbuhuzor.
Contact: Nnaemeka.Egbuhuzor@gmail.com.*
