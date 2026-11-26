# Ask Halyard decomposition memo

## Decision requested

Approve a short test to build a simple read only tool, the tool quickly finds shipping information

## Evidence and uncertainties

Sources: HF-BRIEF-01, HF-INT-01 and data-inventory.md.
What we know:

- Sales an ops staff need quick accurate answers from the demurrage policy
- Sales staff must not see legal docs
- looking stuff up takes about 15 mins
  What we dont know:
- We don't have the list of who owns each doc yet
- We haven't confirmed who officialy controlls the handling documents
- Actual file types haven't been confirmed

## Options

Existing search clean-up: let staff clean up the folders themselves (no using AI to avoid hallucination and security issues)
Control Permissions: Before the AI looks for an answer, make it do a check and programme it not to look

## Recommended thin slice

Read-only policy lookup with source page and safe abstention.

## Work breakdown

Approve source: (Get filestone demurrage policy, current SOP, data flow retention approval, 1 week permissions estimate and the owner list) ->
parse sample: verify clean text extraction from sample docs ->
test ACL: make sure the sales queries dont return legal docs names ->
draft eval cases: check old legal docs, boundary tests, and old information.

## Dependencies and owners

Priya: demurrage policy;
Priya: permissions estimate;
Tom: policy authority;
Lena: access review;
Lena: boundary testing for legal documents
platform: operating model.
Engineering: Access control, evaluating test cases

## Stop and continue rules

Stop on any AI guesses
Stop on any Scope creep
Stop on leakage or unapproved egress;
continue only with approved evidence.
continue only with 100 percent accuracy with ACME-0042
continue only with 100 percent pass on lenas tests
a

## Estimate and next decision

Timebox: 2 weeks
range: 7 - 14 days
assumptions: will have the demurrage policy, Access to the SOP and passing boundary tests
evidence required: Signed-off Felixstowe Demurrage Policy, readable approved SOP, Lena's retention approval, zero-leak ACL test results
review date - Fridd22ay at the end of the timebox
