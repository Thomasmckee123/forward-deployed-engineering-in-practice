# Write the engagement charter

## Goal

Define a bounded Ask Halyard engagement with a measurable user outcome, explicit exclusions, customer approval roles and a stop condition.

## Steps taken

1. Started from the course's nine-line charter and revised the wording with AI assistance.
2. Rewrote the outcome to describe a comparison of similar lookup tasks before and during a pilot, checking time, completion and correctness without inventing savings.
3. Clarified the first users, read-only exclusions, approval responsibilities, release evidence and escalation route.
4. Labelled every charter line as an assumption or approval pending; no customer sign-off is claimed.
5. Added the hypothetical sponsor objection and reply below, retaining the permission gate.

AI-use disclosure: Gemini was previously used to understand the question, suggest structure and review the draft. Codex assisted with this revision. These are drafting aids, not customer evidence or approval.

## Commands

Git commands for this correction:

```bash
git add -- docs/engagement-charter.md docs/01-the-forward-deployed-engineer-role/write-the-engagement-charter.md
git commit -m "01-the-forward-deployed-engineer-role: complete engagement charter requirements"
git push origin main
```

Earlier per-exercise Git commands were not recorded and have not been invented.

## Results

- [Revised engagement charter](../engagement-charter.md)
- All nine charter fields are present, with more than three lines rewritten, including Outcome.
- The measurement is proposed: matched lookup tasks, elapsed time, completion and correctness. No numerical improvement or completed pilot measurement is claimed.
- Every charter line ends with `(assumption)` or `(approval pending)`.

### Hypothetical sponsor objection and reply

**Objection:** "Can we show all the folders in Friday's demo and finish the permission checks afterwards? It would make the assistant look more useful."

**Reply:** "I can narrow the demonstration to one approved policy or show clearly labelled synthetic material. I cannot expose unapproved sources or postpone the permission gate. Real-user release still needs source approval and checks showing that users cannot receive restricted content, titles or snippets. If those checks are not ready, I would change the demonstration or date rather than bypass them."

This is a written scenario response, not a conversation with a real sponsor. The charter remains a proposal for a fictional engagement.

## Observations

The Open assumption line is least certain: no actual approved policy has been supplied. Tom, the ops lead, can identify the authoritative owner; that owner must confirm the current file and its page references. A filename or modification date alone cannot establish approval.
