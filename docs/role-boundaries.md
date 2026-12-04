# Ask Halyard role boundaries

Status: Proposed responsibilities for the fictional engagement. No customer approvals have been received.

## Responsibility matrix

| Activity | Responsible (does the work) | Accountable (approves) | Status |
| --- | --- | --- | --- |
| Discovery | Embedded engineer records the user problem, supplied interview evidence, scope and open questions | Operations sponsor approves the proposed scope and user outcome | Approval pending |
| Source approval | Embedded engineer prepares the source request; Tom identifies the current pilot SOP and the relevant source owner | Named source owner approves the authoritative document; customer security approves access, with Lena reviewing the legal boundary | Approval pending |
| Deployment | Engineering prepares release checks and recovery instructions; platform team prepares operation | Platform operations lead accepts production operation after the required source and security approvals | Approval pending |
| Incident response | Platform duty role contains the problem; engineering investigates and repairs it; security/legal reviews any disclosure | Proposed incident lead coordinates the response; security/legal must approve reopening after a permission leak | Approval pending |
| Acceptance | Embedded engineer presents the evidence and limitations; receiving operators review and rehearse the runbook | Sponsor accepts the business workflow; platform operations accepts running it; source and security owners retain their separate approvals | Approval pending |

These are proposed assignments based on the course scenario. Customer security keeps authority over access. The source owner decides which policy is current. The platform team has not yet agreed to operate the service. The engineer prepares the work and proves the controls; that does not give the engineer authority to approve every decision. [HF-INT-01 Q3-Q5, Q10-Q11]

## Tensions

- **Sponsor wants speed:** This can push against the charter's Evidence gate. The sponsor can agree a smaller scope or a later date, but source owners and security must still approve their boundaries. The permission checks cannot be skipped. (Proposed decision)
- **Legal wants confidentiality:** This can limit the sources available to the charter's First users. Customer security approves access, with Lena reviewing the legal boundary. Sales must not see legal content, titles or snippets, even if broader access would make the demo look more useful. (Proposed decision; HF-INT-01 Q4-Q5)
- **Operations wants reliability:** This can delay release while support and recovery are unresolved. Under the charter's Decision rights and Escalation boundaries, the platform operations lead must accept the operating responsibility, and an access failure pauses release. (Proposed decision; HF-INT-01 Q10-Q11)

## Capacity reduction

If delivery capacity halves, propose postponing account-specific rate-card work, extra sources, additional teams and ticket-model training. Keep one useful read-only lookup on an approved operations policy for a small group of sales and operations users who already have access. The outcome remains finding current approved guidance without interrupting a colleague unnecessarily. (Proposed decision)

Keep the source-owner approval, source/page references, verified identity and permission checks, no-leak tests, safe refusal and human fallback. Do not lower the four course evaluation thresholds to keep a date. If the smaller workflow cannot meet those gates with the available capacity, propose delaying real-user release or showing a clearly labelled synthetic demonstration instead. The sponsor decides scope and timing; the relevant source, security and operations owners retain their approvals. (Proposed decision)
