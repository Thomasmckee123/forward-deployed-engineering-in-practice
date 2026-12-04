# 0001: Permission-aware policy pilot

Status: Proposed; approval pending

## Context

Approved ops guidance must be retrievable without legal disclosure.
Production identity and operating ownership remain release blockers.

## Options

PostgreSQL/pgvector - limits access to documents, less likely to leak information, likely to meat lena's non disclosure rule from HF-INT-01
managed search - its faster so likely to meet pyiras couple seconds goal however it does require you to send internal policy docs to an external vendor
non-generative source search - it enforces tom's constraint against replacing missing evidence with general freight knowledge, however it doesn't really give a direct ready to use answer for sales staff working with customer questions

## Decision

Recommend the local PostgreSQL first slice for the lab.
Production promotion requires identity and source-owner approval.

## Consequences

One permission chokepoint simplifies review but needs query tests.
Local inference constrains throughput; no availability claim is implied.

## Verification

Negative ACL tests, approved-source evals and restore rehearsal.

## Revisit triggers

Unmet latency budget, indexing limits or changed deployment constraints.
