# Record the architecture decision

## Goal

Record the proposed policy pilot architecture, alternatives, consequences, verification and reasons to revisit it.

## Steps taken

- created an adr file
- weighed up the options available to me
- made a decision to use the postgre sql first slice
- weighed up the consequences
- discussed the revisit triggers
- discussed the tabletop leak here as well

## Commands

I used AI to understand the question and the data
I used AI to make suggestions and give me a couple ideas on what to write, especially for consequences

## Results

- ADR: [docs/adr/0001-permission-aware-policy-pilot.md](adr/0001-permission-aware-policy-pilot.md)
- Tabletop: [docs/production-readiness-plan.md](../production-readiness-plan.md#tabletop-citation-cache-leak)

The ADR status remains "Proposed; approval pending". Its negative access checks, source evaluations and restore rehearsal are verification requirements, not executed results.

## Observations

In the future, someone reading this will probably ask: did this setup hold up as things grew, or did we hit speed issues and cache leaks when models and prompts changed?
