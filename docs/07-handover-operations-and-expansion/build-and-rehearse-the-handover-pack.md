# Build and rehearse the handover pack

Status: Proposed; tabletop only

## Files created

- [handover-pack.md](../handover-pack.md)
- [runbook.md](../runbook.md)

## Tabletop rehearsal

Scenario tested: Retrieval outage

If retrieval fails it times out or returns dependancy errors, so when this arises first we have to check the dependancies and if there have been any configuration changes. So in response to this we need to serve a degraded response(an older safer response). We need to restore the previous dependency or roll back to the previous configuration set. After this we need to confirm the health check pass. After this you need to let the pilot users and support know about this issue.

## Changes made after rehearsal

- Clarified in runbook.md that a degraded response means serving a safe fallback message directing users to human support.
