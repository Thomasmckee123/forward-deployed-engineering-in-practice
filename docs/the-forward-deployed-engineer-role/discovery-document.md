# Ask Halyard discovery canvas

## Users and jobs

Sales and operations staff need to access the current approved demurrage policy to answer customer questions [Interview claim | HF-INT-01]

## Current workflow and baseline

*Interview estimate: about fifteen minutes for one lookup though it isn't recorded this is an estimate [Interview claim | HF-INT-01].
*Baseline Plan: Priya cannot approve a response time target just yet, waiting on a one week permissions estimate[Decision |HF-INT-01]

## Wrong-answer cost

*Operational error, confidential disclosure or misquoted rate. [Supplied fact | HF-BRIEF-01]
*Information Error: A page reference and a clear statement doesn't answer the question, a confident summary of an old incident is not a policy [Interview claim | HF-INT-01]
*Legal Documents: Lena stated that sales must not see legal documents, Do not reveal a legal title or snippet while saying access is denied. Even confirming a litigation note can be a disclosure [Interview claim | HF-INT-01]
*AI hallucinations: Tom worries that ai can can replace missing evidence with freight knowledge
\*Approval Assertion: Tom said modification time doesn't mean approval in reference to recieving the owner list [Interview claim | HF-INT-01]

## First slice and exclusions

*Baseline Plan, Tom stated that he will find the current handling SOP for the first pilot [Interview Claim | HF-INT-01]
*Workflow, Pyira stated that she would rather have one working workflow than 10 guessess, opted to focus on account ACME-0042 [Interview Assertion| HF-INT-01]
*Response time, The engineer asked what response time would justify a pilot Pyria said a couple seconds[Interview Assertion| HF-INT-01]
*Restriction, They must be correct responses, not responses people like[Interview Assertion| HF-INT-01]
*Exclusion, Tom also said we don't have the owner list yet so can't do more [Interview Claim | HF-INT-01]
*Exclusion, It doesn't update shipments or issue credits [Restriction| HF-INT-01]

## Systems and data owners

*SOP Access, Top has taken responsibility for accessing SOP [Interview Claim | HF-INT-01]
*Demurrage Policy, Pyira has taken responsbility for accessing the Demurrage Policy [Interview Claim | HF-INT-01]
*Security of legal docs, The Engineer has taken responsibility for not leaking legal documents to sales after a conversation with Lena [Interview Warning | HF-INT-01]
*Handover, The Engineer must rehearse a runbook before accepting a handover [Interview Claim | HF-INT-01]

## Success hypothesis

If we can deploy a small working read only application with Tom's SOP, eg an account like ACME-0042, 100 percent accuracy, no security or data transfer leaks, a couple second response time, and passing lenas boundary tests then we will have completed a decent product for an mvp that we can handover

## Constraints and approvals

*Sign off, Demurrage Policy for Felixtone
*Constraint, Do not replace missing evidence with general knowledge
*Sign off, Lena must approve data flow retention policy
*Constraint, sales must not see legal documents

## Questions to validate

Owner, evidence needed, due date, consequence if unanswered.
