# Build and rehearse the handover pack

## Goal

Document the planned service, proposed ownership, open risks, acceptance gaps and operator recovery procedures.

## Steps taken

- The handover pack describes the read only policy pilot and records all eight configuration items as planned.
- It links prior work, proposes owners/backups/coverage/escalation, lists risks and keeps acceptance decisions pending.
- The runbook covers a permission leak, retrieval outage, stale source, queue backlog and model regression.
- The existing exercise note describes a retrieval outage tabletop and a clarification to the fallback message; that note is preserved below.

## Commands

None recorded for the original exercise.

## Results

Status: Proposed; tabletop only

### Files created

- [Handover pack](../handover-pack.md)
- [Runbook](../runbook.md)

### Tabletop rehearsal

Scenario tested: Retrieval outage

If retrieval fails it times out or returns dependancy errors, so when this arises first we have to check the dependancies and if there have been any configuration changes. So in response to this we need to serve a degraded response(an older safer response). We need to restore the previous dependency or roll back to the previous configuration set. After this we need to confirm the health check pass. After this you need to let the pilot users and support know about this issue.

### Changes made after rehearsal

- Clarified in runbook.md that a degraded response means serving a safe fallback message directing users to human support.

No live service handover or customer acceptance is claimed. The required Ana legal-filename rehearsal, elapsed tabletop time, questions and independent-operator result are not recorded in the existing note.

## Observations

The original note explicitly clarifies that the degraded fallback should direct users to human support. Its earlier phrase "an older safer response" must not be treated as permission to present stale policy as current. The runbook and pack remain proposals; no new rehearsal is invented.
