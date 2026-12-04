# Communicate limits and negotiate scope

## Goal

Explain the pilot limits and deal with trade offs

## Steps taken

1. The limitations statement records source coverage, freshness, supported formats, identity, capacity, read-only behaviour, missing evidence and human review.
2. The existing response offers three options: keep the date and narrow scope; expand scope and re-estimate; or run a separate timeboxed experiment.
3. It recommends the small first option and includes a decision note with requested approval, evidence, limits, blockers, owners and next review.

## Commands

I used claude to read all the relevant folders and mds and compile a list of limitations to the application, it was easier than flicking through them myself
then I put them all together, and verified everything

## Results

### Context

- File: [docs/limitations-statement.md](../limitations-statement.md)
- Sponsor asks: "Can we put every team, shipment updates, and ticket-model training in the same pilot date?"

### Scope response

I see why you want all three in—more teams and features would be nice. But each one needs its own proof, owners, and needs to be signed off first:

We only have one policy area (ACME-0042 Felixstowe demurrage and current SOP) and three owners (Tom, Priya, Lena) right now, so adding every team would need more owners, real login, and access checks. Right now the tool is read only (G16, G17), and changing shipments or billing is risky and needs extra security. Training a model on tickets also takes clean data, privacy checks, tests, and a way to undo it we should get basic search working on approved docs first, not fine-tune a model on live or private rules.

1. Keep the date and keep it small: Keep the pilot date and stick to read-only lookups on the approved ACME-0042 demurrage policy and current SOP. It has to stay safe and on time, shipment updates and ticket training can wait.
2. Add everything and push the date out: Pull all three extras in and push the pilot date back until owners, security checks, and new tests are sorted.
3. Do a separate short test: Keep the main pilot small on the current date, and run a separate short test using basic prompting and search. It keeps the pilot date safe while showing us if ticket help is actually worth doing.

Go with Option 1. We are at 0.65 right now because of old SOP versions, and login and rate limits are still open. Getting one small, safe product right first is much smarter.

### Decision note

#### Requested approval

Keep the pilot date with read-only ACME-0042 demurrage and current SOP lookups. Hold off on every team, shipment updates, and ticket-model training.

#### Evidence shown

- [docs/limitations-statement.md](../limitations-statement.md)
- [docs/demo-script.md](../demo-script.md)

#### What it proves

- Read-only search can answer approved policy questions with source/version info and block legal asks (G04) without leaking titles, paths, or snippets.
- A missing policy (G13) and a broken search service (G18) can look different so people do not think a rule is missing when the system is just down.

#### What it does not prove

- Does not prove it is ready for live traffic yet.
- Does not prove multi-team access, real login (G08), heavy load limits, write actions (G16 ,G17), or ticket-model accuracy.

#### Unresolved blockers

- Fix SOP versions so answer_correct hits at least 0.70.
- Get Lena to confirm raw tool/trace checks for G04.
- Find owners past Tom, Priya, and Lena for any new sources.
- Add real login (Customer Security) and rate limits/timeouts (G18).

#### Owners

- Tom and Priya: policy docs and SOP fix
- Lena: legal boundary and trace sign-off
- Customer Security: real login
- Platform Duty: rate limits, timeouts, and outage alerts
- Engineering: search, file reading, and G12–G20 fixes

#### Next review date

Friday (check the 0.70 score and trace sign-off).

Evidence status: this is a written scope decision for a fictional, planned service. Statements under "What it proves" describe intended storyboard behaviour, not demonstrated runtime results.

## Observations

People will probably be surprised that asking about a real legal file or a blocked account gives the exact same _"The assistant cannot answer from accessible sources"_ line as asking about something that does not exist—and that even when it looks up a real shipment like HLY-2026-000123, it will not change it. Without a heads-up, people will think it is broken when it is just blocking leaks or risky changes.
