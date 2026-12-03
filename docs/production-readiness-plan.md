### Prototype debt register

| Shortcut                             | Production risk                                                                  | Replacement                                                      | Owner                                | Verification                                                          | Release status                                 |
| ------------------------------------ | -------------------------------------------------------------------------------- | ---------------------------------------------------------------- | ------------------------------------ | --------------------------------------------------------------------- | ---------------------------------------------- |
| User named by a typed request header | Anyone can pretend to be legal                                                   | Identity from verified company login                             | Customer security (approval pending) | Forged-header negative test                                           | Blocks pilot                                   |
| Missing rate limits                  | nothing stops one caller flooding the service                                    | Request timeout, concurrency, input size and model output limits | platform duty role                   | A traffic load test                                                   | Blocks pilot                                   |
| Mutable Prompts                      | The models instructions can change without a version                             | versioned prompts for known model, a config                      | engineering owner                    | prompt rollback and model investigation                               | doesn't block pilot, will block larger release |
| A shared administrator credential    | One leaked credential exposes the whole system with no individual accountability | Individual company login accounts with role-based access control | Customer security (approval pending) | Negative access test confirming shared/unassigned accounts are denied | Blocks pilot                                   |

| Area                            | Evidence required                                                                        | Status  | Owner              | If missing              |
| ------------------------------- | ---------------------------------------------------------------------------------------- | ------- | ------------------ | ----------------------- |
| Identity and access             | Verified company login token checks tested; forged-header negative test rejected         | Missing | Customer security  | No-go for pilot         |
| Rate limits                     | Burst-traffic load test passing (returns HTTP 429 when caller cap is exceeded)           | Missing | Platform duty role | No-go for pilot         |
| Bounded retries & durable state | Max retry limit configured and dead-letter handling verified on failing ingestion jobs   | Missing | Platform duty role | No-go for pilot         |
| Timeouts and size limits        | Request timeout, input-size, and tool/model output caps verified with oversized payloads | Missing | Platform duty role | No-go for pilot         |
| Search chokepoint & ACLs        | Negative ACL tests passing at the search chokepoint for unauthorized users               | Missing | Engineering owner  | No-go for pilot         |
| Tool permissions & egress       | Read-only tool scope checks and approved-source egress rules verified                    | Missing | Legal and security | No-go for pilot         |
| Ingestion & reconciliation      | Idempotent rerun test and reconciliation report matching source and index counts         | Missing | Source owner       | No-go for external beta |
| Deletion & revocation           | Deleted or revoked source documents verified absent from index and caches                | Missing | Source owner       | No-go for external beta |
| Backup & restore                | Completed restore rehearsal recovering index and prompt/model config within target time  | Missing | Platform duty role | No-go for external beta |
| Observability, evals & rollback | Redacted traces with request/prompt IDs, golden set run record | Missing | Engineering owner (proposed) | Readiness evidence pending |

## Readiness table

Decision: No go, missing rate limits, nothing stops one caller flooding the service
Containment: freeze rollout to users, a time out limit, input size and model output limits
Configuration: dont release the feature to the pilot because theres no limit
Cache invalidation: remove any previous responses from failed or flooded test runs
incident owner: platform durty role
Re-test required: A flood test is required after limit has been set

## Tabletop: citation cache leak

Leak: A saved cache can expose a legal filename to an unauthorised user, this can happen after a model changes as well because the prompts can change per model
Decision: No go, even if the model is more successful the prompt could be different now, and could give untested unexpected results
Containment: dont release this version to the public until it is tested properly against legal boundaries, and make sure it isn't hallucinating
Configuration rollback: use the older version until this version is ready, and make sure the cache is cleared so old unauthorised users cant keep hitting old copies
Cache invalidation: clear saved entries so the model dosn't return stale responses
Incident owner: legal and security
Re-test required:test for the same boundaries with the new model
