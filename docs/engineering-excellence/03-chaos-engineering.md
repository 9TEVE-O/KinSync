# Chaos Engineering
Client Edition v1.0 | Reusable working template

## Purpose
Evaluate whether a system maintains acceptable service and recovers when components or dependencies become unreliable. Begin in isolated staging; production experiments require separate explicit approval.

## Experiment design
Define a steady-state hypothesis using user-visible measures: success rate, latency, queue age, data consistency and recovery time. Set thresholds before running. Identify affected components, owners, blast radius, maximum duration, abort conditions and recovery procedure.

## Suggested isolated experiments
| Scenario | Measure |
|---|---|
| Mock service becomes unavailable | Graceful degradation and recovery |
| Test dependency latency increases | Tail latency and bounded queues |
| Disposable worker restarts | Job continuity and duplicate prevention |
| Synthetic traffic varies | Backpressure and resource limits |
| Model provider returns errors | Fallback correctness and cost |
| Retrieval index becomes unavailable | Honest abstention and service recovery |

## Procedure
1. Establish representative baseline and verify monitoring.
2. Run a small, time-bounded experiment in staging.
3. Observe service-level metrics and integrity invariants.
4. Abort on unexpected scope, data exposure, integrity loss or threshold breach.
5. Restore normal conditions and verify recovery, including queued work and persistent state.
6. Record the result and retest any remediation before expanding scope.

## Acceptance
Resilience is demonstrated only for the tested workload, environment and failure conditions. A recovered process does not prove recovered data. Record recovery time and data loss against project-specific objectives. Never infer production resilience from staging alone.

## Experiment card
Hypothesis; revision; owner; environment; baseline; thresholds; scenario; blast radius; duration; abort mechanism; observed metrics; recovery evidence; verdict; next action.

## Reusable agent instruction
Design the smallest isolated resilience experiment that challenges the steady-state hypothesis. Establish monitoring and abort criteria first. Do not run production experiments or expand scope automatically.

## When not to use chaos engineering
If the goal is a simple, isolated change, a unit or integration test with a controlled fault may be sufficient. Reserve broader resilience experiments for an actual service-level question. Define recovery objectives from real needs rather than arbitrary targets. Verify state integrity after recovery, not only a running process or green dashboard. This module does not authorise infrastructure or production disruption.

## Apply this module
“Identify one service-level resilience claim relevant to my goal. Use existing staging instrumentation, establish the steady state and bound the experiment. Propose an isolated test and its abort and recovery criteria. Execute only within the authorised environment; report observed service behaviour and state integrity separately.”
