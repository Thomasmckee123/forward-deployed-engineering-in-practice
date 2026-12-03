# Forward Deployed Engineering in Practice

A documents-only course portfolio for the fictional Ask Halyard engagement. It contains client artefacts and exercise evidence; no application is deployed.

## Prerequisites and fresh-clone review

Use Git, a Markdown viewer or browser, and gitleaks for the history check (`brew install gitleaks` on macOS). No cloud account, GPU or model API is required.

From a fresh clone, open this README, follow the fourteen artefact links in order, then read each module’s evidence. Preview tables and any Mermaid diagrams on GitHub. Run the three checks below from the repository root.

## Client artefacts

1. [Engagement charter](docs/engagement-charter.md)
2. [Role boundaries](docs/role-boundaries.md)
3. [Discovery canvas](docs/discovery-canvas.md)
4. [Discovery question log](docs/discovery-question-log.md)
5. [Data inventory](docs/data-inventory.md)
6. [Decomposition memo](docs/decomposition-memo.md)
7. [Eval plan](docs/eval-plan.md)
8. [Production readiness plan](docs/production-readiness-plan.md)
9. [0001 permission aware policy pilot](docs/adr/0001-permission-aware-policy-pilot.md)
10. [Demo script](docs/demo-script.md)
11. [Limitations statement](docs/limitations-statement.md)
12. [Handover pack](docs/handover-pack.md)
13. [Runbook](docs/runbook.md)
14. [Expansion recommendation](docs/expansion-recommendation.md)

The role-boundaries document and some evidence notes are explicitly incomplete. Review them as gaps rather than completed exercises.

## Module evidence and snapshots

| Module | Evidence folder | Required tag |
| --- | --- | --- |
| 01-the-forward-deployed-engineer-role | [Evidence](docs/01-the-forward-deployed-engineer-role/) | [module-01](https://github.com/Thomasmckee123/forward-deployed-engineering-in-practice/tree/module-01) |
| 02-discovery-for-ai-engagements | [Evidence](docs/02-discovery-for-ai-engagements/) | [module-02](https://github.com/Thomasmckee123/forward-deployed-engineering-in-practice/tree/module-02) |
| 03-data-and-feasibility-assessment | [Evidence](docs/03-data-and-feasibility-assessment/) | [module-03](https://github.com/Thomasmckee123/forward-deployed-engineering-in-practice/tree/module-03) |
| 04-defining-success-with-evals | [Evidence](docs/04-defining-success-with-evals/) | [module-04](https://github.com/Thomasmckee123/forward-deployed-engineering-in-practice/tree/module-04) |
| 05-from-prototype-to-production | [Evidence](docs/05-from-prototype-to-production/) | [module-05](https://github.com/Thomasmckee123/forward-deployed-engineering-in-practice/tree/module-05) |
| 06-demos-trade-offs-and-expectations | [Evidence](docs/06-demos-trade-offs-and-expectations/) | [module-06](https://github.com/Thomasmckee123/forward-deployed-engineering-in-practice/tree/module-06) |
| 07-handover-operations-and-expansion | [Evidence](docs/07-handover-operations-and-expansion/) | [module-07](https://github.com/Thomasmckee123/forward-deployed-engineering-in-practice/tree/module-07) |

Tags 01–06 are reconstructed pointers to the last identifiable historical commit for each module. They preserve the work as it was, including missing evidence and the former file layout; they do not certify completion. Use the evidence-folder links above for the corrected current layout. Tag 07 identifies this submission preparation.

[Evidence template](docs/evidence-template.md)

## Submission checks

```bash
# Expect module-01 through module-07 on GitHub.
git ls-remote --tags origin 'module-*'

# Every exercise evidence file must contain all five headings.
for f in docs/[0-9][0-9]-*/*.md; do
  for h in "## Goal" "## Steps taken" "## Commands" "## Results" "## Observations"; do
    grep -q "^$h" "$f" || echo "$f is missing: $h"
  done
done

# Check the entire Git history for secrets.
gitleaks git .
```

The heading check should print nothing. Passing it confirms section presence, not completed exercise content. Record actual check outputs in the submission evidence. Confirm the public repository and rendered documents in a private browser window before submission.

## Review limitations

The structure has been corrected, but the portfolio is not yet submission-ready. Newly added evidence notes identify missing exercise records. The role-boundaries document was empty and still needs its decisions written. The charter still needs the course-required rewrites, labels and measurable outcome. Existing rehearsal notes do not record the required Ana legal-filename rehearsal. Historical commands, approvals, peer reviews and measurements have not been invented. See the submission evidence for executed checks and outstanding public-access or submission steps.
