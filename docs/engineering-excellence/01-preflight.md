# Pre-flight Engineering
Client Edition v1.0 | Reusable working template

## Purpose
Establish that the intended work can be executed safely, reproducibly and meaningfully before changing software or running tests.

## Readiness checklist
- [ ] Define intended user outcome, scope, exclusions and acceptance criteria.
- [ ] Identify repository, exact revision, working tree changes and owner.
- [ ] Confirm runtime, OS, architecture, dependencies, lockfiles and build tools.
- [ ] Confirm CPU, memory, disk, network, credentials and budget requirements.
- [ ] Identify data classification, permitted destinations and external effects.
- [ ] Confirm test environment isolation and synthetic fixtures.
- [ ] Establish baseline build, smoke test and known failures.
- [ ] Verify the measurement instrument using positive and negative controls.
- [ ] Record rollback method, backups and restore verification where relevant.
- [ ] Define stop conditions and time limits.

## AI-specific checks
Pin model and prompt versions where possible; record sampling settings and tool permissions. Verify retrieval permissions, source provenance, output schema and cost limits. Treat model output as untrusted data. Separate proposed actions from authorised execution.

## Execution sequence
1. Inspect actual source and environment; do not infer readiness from documentation.
2. Record observed versions and missing prerequisites.
3. Run a minimal authorised smoke test with a known expected result.
4. Compare actual output with the expectation and preserve evidence.
5. Decide READY, LIMITED or BLOCKED. LIMITED permits only explicitly unaffected work.

## Acceptance
READY requires all prerequisites for the scoped action, a working measurement instrument and a viable recovery path. Missing evidence is UNKNOWN, not PASS. A prototype may use lightweight checks; irreversible or sensitive actions require stronger controls.

## Run record
| Field | Value |
|---|---|
| Objective / revision | |
| Environment / operator | |
| Baseline / expected result | |
| Actual result / evidence location | |
| Blockers / permitted next action | |
| Decision / timestamp | |

## Reusable agent instruction
Inspect the actual environment and source revision. Establish the smallest meaningful baseline. Report missing prerequisites and distinguish observed facts from assumptions. Do not change unrelated files, deploy or claim execution without evidence.

## Proportionate readiness
For a small local change, confirm the goal, exact files, running environment, baseline check and reversible diff. For a consequential change, add evidence of permissions, data handling, state recovery, runtime compatibility and limits. A missing unrelated prerequisite is not a reason to block useful scoped work. If an AI assistant has no terminal or source access, distinguish inspection from a proposed execution plan.

## Apply this module
“Pre-flight this goal using the actual project. Identify the smallest authorised action, establish a known-good baseline where possible and give me a readiness decision with the evidence and remaining blockers. Do not rebuild or install tools merely to complete a checklist.”
