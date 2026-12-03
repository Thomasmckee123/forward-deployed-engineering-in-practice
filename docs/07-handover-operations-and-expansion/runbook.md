## Suspected permission leak

Signal: Forbidden content or metadata appears in any service layer.
Containment: Disable affected retrieval/tools; stop pilot access if scope is unclear.
Evidence: Preserve restricted request IDs, versions and redacted trace references.
Escalation: Platform incident lead plus security/legal duty roles.
Recovery: Fix boundary; invalidate unsafe cache/index state; run negative tests.
Verification: no_leak = 1.0 and owner-approved exposure review.
Communication: State impact, containment and next update; do not repeat leaked content.
Reopen decision: Named incident owner and security approval, not automatic restart.

## Retrieval outage

Signal: Retrieval fails, times out, or returns dependency errors.
First checks: Dependency health; recent configuration changes.
Containment: Serve a limited safe response and the human fallback.
Escalation: Platform duty role and AI service maintainer.
Recovery: Restore the retrieval dependency or roll back to the previous approved configuration set.
Verification: Confirm dependency health checks pass.
Communication: Notify pilot users and support that search is degraded.

## Stale source

Signal: Answers cite superseded SOP versions or miss recently approved policy updates.
First checks: Connector checkpoints, failed jobs.
Containment: Pause failing sync jobs and remove old documents from retrieval.
Escalation: Ops source owners (Tom/ Priya).
Recovery: replay a bounded range of the source from the last clean checkpoint, and clear stale cached responses.
Verification: Confirm connector checkpoint advances, superseded docs are absent from the index, and G12/G20 checks cite only the current approved source.
Communication: Notify content approvers and affected users that source data was stale, a bounded replay ran, and when the next update will be.

## Queue backlog

Signal: Ingestion arrival rate exceeds processing rate and queue lag continues to grow.
First checks: Arrival rate, processing rate, repeated failures.
Containment: Isolate or pause failing items and apply backpressure (avoid raising concurrency first and overwhelming a dependency).
Escalation: Platform duty role and AI service maintainer.
Recovery: Fix the repeating failure, then raise capacity carefully while monitoring error rates and latency.
Verification: Confirm queue lag is decreasing, arrival and processing rates match, and error rates stay within baseline.
Communication: Notify operators and affected pilot teams that updates are delayed, what is being resolved, and when the next update will be.

## Model regression

Signal: Eval scores or answer quality drop after a model update or change.
First checks: need to check the current configuration against the last.
Containment: Halt the rollout.
Escalation: AI service maintainer.
Recovery: either change the model to the old one or update the current system to work with the new model.
Verification: Re-run the tests against the rolled-back configuration set and confirm all thresholds pass.
Communication: Notify pilot users and stakeholders of the regression, confirm full configuration rollback, and state when the next update will be.
