# 20 Must-Know Engineering Practices

Client Edition v1.0 | Core operating reference

These are engineering recommendations for application and AI development. Use them together in the smallest practical workflow; they are not twenty separate mandatory qualification projects.

## 1. Define the outcome before implementation

**Intent:** Identify the user, intended result, affected state and relevant exclusions. Keep the goal separate from the proposed solution; revise explicitly when discovery changes it.

**Apply and verify:** Write one observable acceptance criterion. In AI work, test the requested outcome rather than polished prose or a tool receipt.

**Falsifier:** A different or incomplete result can meet the criterion.

**Trade-off:** Avoid exhaustive upfront specification for reversible discovery.

## 2. Inspect existing code before changing it

**Intent:** Read the relevant source, contracts, dependencies and tests. Trace the actual defect to its smallest affected boundary.

**Apply and verify:** Identify the revision, inspect the diff, preserve unrelated behaviour and run regression checks. AI patches must refer to actual code.

**Falsifier:** The defect survives or a previously valid behaviour regresses.

**Trade-off:** Refactor only when evidence shows the existing structure prevents a suitable repair.

## 3. Build the smallest meaningful vertical slice

**Intent:** Choose one real journey from input through processing to an observable end state.

**Apply and verify:** Reuse existing components and verify the full journey plus a relevant failure. Clearly label mocked dependencies.

**Falsifier:** The intended user cannot complete the selected journey.

**Trade-off:** Do not confuse a screen, isolated function or generated plan with working integration.

## 4. Use version control deliberately

**Intent:** Preserve a known-good revision and make a coherent, reviewable change.

**Apply and verify:** Record the commit or exact artifact identity; inspect a focused diff and retain rollback information. AI suggestions do not imply permission to merge.

**Falsifier:** An unintended change is present or the earlier revision cannot be recovered.

**Trade-off:** Small patches need proportionate review, not unnecessary branching ceremony.

## 5. Make builds reproducible

**Intent:** Record the source, runtime, dependency inputs and commands that affect results.

**Apply and verify:** Run a clean build or replay where possible and compare meaningful outputs. Record model versions and settings for AI.

**Falsifier:** The declared inputs cannot reproduce the required result in a suitable environment.

**Trade-off:** Do not promise bit-for-bit AI output; pin the dependencies that matter.

## 6. Separate concerns

**Intent:** Keep decisions, effects, persistence and presentation separable enough to inspect and test.

**Apply and verify:** Use existing module or function boundaries. Test the decision separately from the effect where useful; AI proposals should not directly grant execution authority.

**Falsifier:** A presentation-only change causes an unintended business-state change.

**Trade-off:** A small script need not become a collection of services.

## 7. Validate every trust boundary

**Intent:** Check data when it crosses into another trust domain.

**Apply and verify:** Apply schema, semantic and provenance checks appropriate to inputs, APIs, retrieved content, model outputs and tool arguments. Use controlled valid and invalid fixtures.

**Falsifier:** Invalid data is accepted as a valid result or trusted instruction.

**Trade-off:** Validation is not proof of total security; avoid redundant checks.

## 8. Enforce least privilege

**Intent:** Grant only the data access, destinations and effects necessary for the task.

**Apply and verify:** Use existing scoped permissions; prefer read-only access when writing is unnecessary. Verify expected authorised and denied outcomes in a controlled environment.

**Falsifier:** An out-of-scope effect is permitted or required access is wrongly blocked.

**Trade-off:** Restrictions should preserve intended use; do not invent unnecessary permission layers.

## 9. Design explicit failure states

**Intent:** Distinguish success, failure, uncertain completion and incomplete evidence.

**Apply and verify:** Return meaningful status, retain relevant diagnostics, and check actual state. An uncertain external write is not a confirmed failure.

**Falsifier:** A failed mandatory check returns a success signal.

**Trade-off:** Use simple explicit errors for simple local operations; complex state machines need justification.

## 10. Make retries safe and idempotent

**Intent:** A repeated logical operation must not create unwanted duplicate committed effects.

**Apply and verify:** Bound retries, maintain stable operation identity where needed, and reconcile uncertain writes before retrying. Test repetition and interruption against disposable state.

**Falsifier:** One logical operation creates multiple committed effects.

**Trade-off:** Read-only tasks generally need no distributed coordination mechanism.

## 11. Test behaviour rather than implementation trivia

**Intent:** Test observable contracts, required state changes and meaningful invariants.

**Apply and verify:** Use known outcomes and negative controls. Confirm harmless implementation changes preserve acceptance; check exact source identity separately when provenance matters.

**Falsifier:** A meaningful defect passes or a behaviour-preserving refactor fails without a justified structural requirement.

**Trade-off:** Test internal structure only where that structure is itself a requirement.

## 12. Qualify the testing instrument

**Intent:** Establish that observations cover the engineering claim, not just that the test tool runs.

**Apply and verify:** Use positive and negative controls, inspect missing observations and compare against independently established expectations when warranted. A matching supplied checksum list alone need not prove completeness or identity against an original baseline.

**Falsifier:** A known relevant defect passes, a correct outcome fails or required evidence is absent.

**Trade-off:** Match oracle independence and completeness to the consequence of a wrong decision.

## 13. Inject controlled faults early

**Intent:** Challenge a relevant invariant using a small, safe test seam.

**Apply and verify:** Set expected behaviour before execution, inject one relevant controlled fault and verify status and cleanup. AI examples include unavailable retrieval and malformed output.

**Falsifier:** False success, incorrect state or failed recovery is observed.

**Trade-off:** Reuse existing negative tests; do not test every hypothetical failure.

## 14. Observe actual system behaviour

**Intent:** Record material observations attributable to the actual operation.

**Apply and verify:** Start with structured outcomes, errors and relevant state; add latency, metrics or traces when needed. AI tool evidence should reflect real calls rather than narration.

**Falsifier:** The success report contradicts stored state or the essential observation is missing.

**Trade-off:** Telemetry should be useful, scoped and free of unnecessary sensitive data.

## 15. Measure before optimising

**Intent:** Identify the actual bottleneck and relevant baseline.

**Apply and verify:** Compare representative workloads before and after the change, preserving correctness. Include cost, latency and quality for AI where relevant.

**Falsifier:** The improvement does not reproduce or a regression outweighs the benefit.

**Trade-off:** Do not optimise unmeasured bottlenecks or introduce tools without a measurement question.

## 16. Separate AI reasoning from execution authority

**Intent:** A model may propose a decision; a separate control enforces permission for effects.

**Apply and verify:** Reuse existing approval and validation mechanisms. Verify permitted and denied synthetic actions without real external effects.

**Falsifier:** Generated content grants itself permissions or a denied action produces an effect.

**Trade-off:** Do not add new agents or approval stages when existing controls suffice.

## 17. Evaluate AI against representative cases

**Intent:** Define task-specific outcomes, source evidence and material failure categories.

**Apply and verify:** Use representative and held-out cases, version models/prompts and record variability. Seek independent expected outcomes where consequence warrants it.

**Falsifier:** The evaluator misses a material error or results fail to transfer to intended use.

**Trade-off:** Deterministic software tests do not establish probabilistic AI accuracy; scale evaluations to the claim.

## 18. Design for security and privacy

**Intent:** Protect data and effects through appropriate access controls and minimal collection.

**Apply and verify:** Review authentication, authorisation, input validation, dependencies, secrets, retention and redacted logs. Use authorised defensive checks with synthetic data.

**Falsifier:** A material control gap or unintended disclosure is observed.

**Trade-off:** A clean assessment does not certify security; select stronger review when stakes require it.

## 19. Verify recovery and rollback

**Intent:** Define successful recovery of required data and state, not just service availability.

**Apply and verify:** Preserve prior usable revision/state and verify restoration after a bounded interruption. Reconcile pending effects before replay.

**Falsifier:** State is lost, duplicated or incorrect despite a restored process.

**Trade-off:** Recovery effort should match the consequence of loss.

## 20. Match assurance to intended use

**Intent:** Confidence and authority must not exceed the evidence.

**Apply and verify:** Distinguish personal utility, internal use, product readiness, production-critical claims and commercial proof. Reuse relevant evidence within scope.

**Falsifier:** A claim exceeds the tested context or controls add cost without improving the required outcome.

**Trade-off:** Do not require certification or market validation merely to demonstrate a useful personal capability.

## Daily checklist
- [ ] The intended outcome is clear and the existing project was inspected.
- [ ] The change is the smallest meaningful authorised action.
- [ ] Relevant baseline, normal and failure behaviour were checked as appropriate.
- [ ] Actual outputs and state support the intended outcome; limitations are explicit.
- [ ] The result is recoverable, reviewable and usable in its intended context.

**Definition of done:** the scoped intended result is demonstrated, relevant checks pass, material limitations are recorded, and the deliverable and next action are clear. A generated artifact or successful tool call alone does not establish a working capability.
