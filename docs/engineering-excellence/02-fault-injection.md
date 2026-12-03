# Fault Injection
Client Edition v1.0 | Reusable working template

## Purpose
Introduce a controlled failure to determine whether a component handles it as specified. Use local test doubles, synthetic data and isolated environments.

## Preconditions
Define the invariant, baseline, fault location, expected response, maximum duration and cleanup. Confirm the test harness detects both correct and incorrect behaviour. Disable real external effects unless separately authorised.

## Test catalogue
| Fault simulated in test harness | Expected behaviour | Evidence |
|---|---|---|
| Dependency timeout | Bounded wait; explicit failure | Duration and error |
| Temporary dependency failure | Bounded retries with backoff | Attempt count |
| Invalid input or malformed model output | Reject or safely request correction | Validation result |
| Storage write failure | No false success; consistent state | State before/after |
| Duplicate request | No duplicate committed effect | Operation IDs |
| Interrupted transaction | Rollback or explicit uncertain state | Transaction record |
| Permission denial | No unauthorised side effect | Mock call count |
| Missing retrieval source | Abstain or label uncertainty | Output and source trace |
| Worker cancellation | Release resources; no orphan work | Worker lifecycle |
| Budget exhausted | Stop within configured bounds | Usage record |

## Procedure
Run baseline; introduce one fault through a test seam; capture actual behaviour; remove fault; rerun baseline; inspect residual state. Repeat where nondeterminism matters. Add regression tests for confirmed defects.

## Acceptance
PASS requires the specified invariant, bounded failure handling and clean recovery. FAIL means a demonstrated violation. BLOCKED means prerequisites are absent. INCONCLUSIVE means evidence cannot distinguish outcomes.

## Experiment record
Record case ID, revision, seed, fault, expected outcome, actual outcome, duration, evidence, cleanup and verdict. Do not confuse a simulated dependency with a qualified real integration.

## Reusable agent instruction
Use controlled local fault simulations to challenge the stated invariant. Preserve the baseline, test both success and failure, inspect residual effects and report evidence. Do not introduce faults into shared or production systems.

## Select a meaningful fault
Start with the observed risk or invariant that matters to the user. Reuse existing tests or ordinary test seams rather than a new fault-injection framework. For each controlled case, specify a known-good control, expected failure behaviour and what state must remain true after recovery. Ensure a failing mandatory check cannot produce a false success signal. Use fixtures and local test doubles only; distinguish their results from live integration behaviour.

## Apply this module
“Choose the smallest relevant controlled failure in the authorised test environment. Establish the baseline and expected result first; run it if execution is available and authorised. Preserve evidence and check cleanup. Explain exactly which claim the result does and does not support.”
