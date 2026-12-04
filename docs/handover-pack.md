# Ask Halyard handover pack

Status: Planned service, tabletop evidence only

## Service description

Ask Halyard is a planned read-only helper for Halyard sales and ops staff. It answers questions from approved docs stored in local PostgreSQL/pgvector, shows source/page citations, and refuses safely when evidence is missing (G13) or blocked (G04). Both the HTTP API and the MCP server go through the exact same permission check and source list they're just two ways into the same rules.

First slice and excluded actions: The first pilot only covers read-only lookup on the approved ACME-0042 Felixstowe demurrage policy and current SOP, while blocking Lena's legal docs and litigation notes from sales. Write actions—like changing shipment destinations (G17), updating billing/credits, or editing policies—are excluded. After a permission refusal, nobody should tell a user to "try a different prompt" because the block is supposed to happen. Everything here is planned and tabletop only.

## Configuration set

| Item                    | Identifier or version | Recorded where  |
| ----------------------- | --------------------- | --------------- |
| Application commit      | Planned               | Not yet created |
| Prompt version          | Planned               | Not yet created |
| Model identifier        | Planned               | Not yet created |
| Embedding configuration | Planned               | Not yet created |
| Source snapshot         | Planned               | Not yet created |
| Index version           | Planned               | Not yet created |
| Permission mapping      | Planned               | Not yet created |
| Eval manifest           | Planned               | Not yet created |

## Linked artefacts

- Charter: `docs/01-the-forward-deployed-engineer-role/write-the-engagement-charter.md`
- Role boundaries: `docs/01-the-forward-deployed-engineer-role/map-role-boundaries.md`
- Discovery canvas: `docs/02-discovery-for-ai-engagements/build-the-discovery-canvas.md`
- Discovery unknowns: `docs/02-discovery-for-ai-engagements/resolve-discovery-unknowns.md`
- Data inventory: `docs/03-data-and-feasibility-assessment/build-the-data-inventory.md`
- Decomposition memo: `docs/03-data-and-feasibility-assessment/write-the-decomposition-memo.md`
- Eval plan & golden questions: `docs/04-defining-success-with-evals/design-twenty-golden-questions.md` and `docs/04-defining-success-with-evals/make-a-release-decision.md`
- Readiness plan & ADR: `docs/05-from-prototype-to-production/create-the-production-readiness-plan.md` and `docs/05-from-prototype-to-production/record-the-architecture-decision.md`
- Demo script & limitations statement: `docs/06-demos-trade-offs-and-expectations/write-and-rehearse-the-demo.md` and `docs/06-demos-trade-offs-and-expectations/communicate-limits-and-negotiate-scope.md`

## Responsibilities and coverage

| Responsibility         | Proposed owner                                        | Backup role                       | Coverage hours                           | Escalation channel                      | Response expectations                                         | Handover evidence                                                                                 |
| ---------------------- | ----------------------------------------------------- | --------------------------------- | ---------------------------------------- | --------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Business acceptance    | Halyard Sponsor                                       | Commercial / Ops Sponsor Delegate | Business hours (09:00–17:00)             | Sponsor channel + weekly sync           | Ack within 1 business day                                     | Signed scope, success review, and 1-week baseline plan approval (pending)                         |
| Service operation      | Platform duty role                                    | Backup platform duty role         | 24/7 on-call (proposed)                  | Platform incident channel + duty bridge | Ack < 15 min critical / < 1 hr degraded                       | Runbook rehearsal, rate-limit/timeout checks, and escalation sign-off (pending)                   |
| Source authority       | Tom Reyes & Priya Nair (Ops source owners)            | Ops content backup                | Business hours (09:00–17:00)             | Ops content channel                     | Ack within 1 business day; remove/quarantine old SOPs < 2 hrs | Signed Felixstowe demurrage policy, approved SOP list, and review schedule (pending)              |
| Access policy          | Lena Vogel (Legal lead) & Customer Security duty role | Backup legal / security lead      | Business hours + on-call leak escalation | Security & legal incident channel       | Ack < 30 min suspected leak                                   | Verified login/RBAC tests, retention approval, G04 trace check, and no_leak = 1.0 tests (pending) |
| Model / prompt release | AI service maintainer (Engineering owner)             | Backup engineering maintainer     | Business hours + release windows         | AI release channel                      | Ack within 2 business hours; rollback < 30 min                | Passing G01–G20 eval manifest answer_correct >= 0.70 and rollback rehearsal (pending)             |
| Cost and capacity      | Platform duty role + Halyard Sponsor                  | Platform lead                     | Business hours + monthly review          | Ops/cost channel                        | Ack within 1 business day                                     | Budget, HTTP 429 load test, and alert response agreed (pending)                                   |

## Open risks

| Risk                                                                          | Severity | Owner                                      | Due                      | Mitigation now                                                                       | If overdue                                                                       |
| ----------------------------------------------------------------------------- | -------- | ------------------------------------------ | ------------------------ | ------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------- |
| Platform team hasn't agreed to operate the service yet                        | High     | Platform duty role                         | Before pilot launch      | Drafted runbook and started tabletop review                                          | Release blocker: do not launch even if technical tests pass                      |
| Prototype login shortcuts (typed request header and shared admin credential)  | Critical | Customer Security / Legal duty role        | Before pilot launch      | Logged in prototype debt register; requires real company login + individual RBAC     | No-go for pilot; block release until G08 fake-header and shared-login tests pass |
| Citation cache leak or group-sync lag showing restricted legal filenames      | Critical | Lena Vogel & Customer Security duty role   | Before pilot launch      | Single PostgreSQL/pgvector permission check across HTTP & MCP; cache wipe in runbook | Hold release; freeze pilot access until no_leak = 1.0 passes                     |
| Missing rate limits, timeouts, and size caps allowing traffic floods          | High     | Platform duty role                         | Before pilot launch      | Logged in readiness table; requires HTTP 429 burst test and payload caps             | No-go for pilot; keep rollout frozen                                             |
| SOP version mix-ups or rolling back model alone                               | High     | AI service maintainer (Engineering owner)  | Before pilot launch      | Release held; versioned prompts and full 8-item rollback documented                  | Hold release until answer_correct >= 0.70 and full-set rollback is rehearsed     |
| Missing full owner list or pending Felixstowe demurrage / retention sign-offs | Medium   | Tom Reyes & Priya Nair (Ops source owners) | Before pilot / expansion | Stick to approved pilot docs only and delete superseded SOPs                         | Hold off on adding any extra sources                                             |

## Acceptance

| Decision                          | Accountable role                           | Evidence required                                                                                  | Status           | Next action                                                          |
| --------------------------------- | ------------------------------------------ | -------------------------------------------------------------------------------------------------- | ---------------- | -------------------------------------------------------------------- |
| Business workflow accepted        | Halyard Sponsor                            | Signed scope, success review, and 1-week baseline plan approval                                    | Approval pending | Review pilot scope and 1-week baseline plan with sponsor             |
| Source authority accepted         | Tom Reyes & Priya Nair (Ops source owners) | Signed Felixstowe demurrage policy, current SOP version list, and deletion/review cadence          | Approval pending | Lock in approved doc list and quarterly update/deletion schedule     |
| Security boundary reviewed        | Lena Vogel & Customer Security duty role   | Verified login/RBAC tests, retention policy approval, G04 raw trace check, and no_leak = 1.0 tests | Approval pending | Do security/legal walkthrough of permissions, traces, and revocation |
| Operations ownership acknowledged | Platform duty role                         | Runbook rehearsal, rate-limit/timeout readiness checks, and escalation sign-off                    | Approval pending | Schedule and complete runbook rehearsal with platform on-call        |
| Recovery rehearsed                | AI service maintainer + Platform duty role | Tabletop/rehearsal log covering leak containment, cache wipe, and full 8-item rollback             | Approval pending | Finish tabletop/rehearsal checks and close open gaps                 |
| Known limitations understood      | Halyard Sponsor + AI service maintainer    | Shared sign-off on read-only scope (G16, G17), single-policy limit, and open blockers              | Approval pending | Confirm agreement on pilot limits and release blockers               |
