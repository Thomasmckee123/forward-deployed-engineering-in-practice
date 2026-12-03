# Prepare and submit your course repository

## Goal

Make the fictional Ask Halyard portfolio navigable and record the submission checks without presenting incomplete exercises as finished work.

## Steps taken

1. Updated the [README](../../README.md) with prerequisites, fourteen artefact links, evidence folders, tags and the three check commands.
2. Checked all fifteen evidence notes for the five required headings; none are empty. Earlier incomplete exercise records remain explicitly incomplete.
3. Verified .gitignore excludes local .env files, nested .env files, private key files, dependencies, build output and caches, while allowing .env.example.
4. Installed gitleaks 8.30.1 and scanned the entire existing Git history with redacted findings.
5. Reconstructed module-01 to module-06 tags from identifiable historical commits and pushed them. Tag annotations explain that those snapshots retain unfinished work and the original layout; these are not retroactive claims of course completion.
6. Created a fresh review clone at /private/tmp/fde-submission-review-20261203 and ran git pull --ff-only; no earlier Exercise 2 clone was recorded, so this is a new verification clone.
7. Followed the README index mechanically: 64 local links and anchors resolve. Retrieved GitHub-rendered HTML for all fourteen artefacts and confirmed table elements are present where tables are written. No Mermaid blocks exist. Visual browser review remains pending.
8. Fixed the truncated observability row in the production-readiness table and clarified the distinction between current evidence folders and historical tag layouts in the README.

## Commands

The three course checks were run. The history scan used redaction and suppressed the decorative banner:

```bash
git ls-remote --tags origin 'module-*'

for f in docs/[0-9][0-9]-*/*.md; do
  for h in "## Goal" "## Steps taken" "## Commands" "## Results" "## Observations"; do
    grep -q "^$h" "$f" || echo "$f is missing: $h"
  done
done

gitleaks git . --redact --no-banner
```

Tag output after restoring tags 01–06, before creating the submission commit and module-07:

```text
4d3add6c897778e4f0c0ba0a56f89fdf2a62a362 refs/tags/module-01
7d662597930d91ab3ff67f290514b59fcef45b2d refs/tags/module-01^{}
34b0cf22bfb65c3e84111a209821fc2fa2c6b1f7 refs/tags/module-02
d375d364c7ae1597bc460aea4aaff8ddcb0cbb28 refs/tags/module-02^{}
1cc38f7be71b6418002f75ab6df522c8626500b5 refs/tags/module-03
c856fa688c3a5d47e407b81eed90ebb78e598271 refs/tags/module-03^{}
60e33000c9034e960299687d6286e2b93fff059a refs/tags/module-04
e159d8e0cd195847925cdbcf814daad00677a1cb refs/tags/module-04^{}
c98aef01455fc9f30294dd86543c144dc887b626 refs/tags/module-05
709dfed94a873ce0f831ac1389a81f2f38727e20 refs/tags/module-05^{}
979496d48d7e9a7f925d740801ee756cbac79878 refs/tags/module-06
2aac24a86109d8c31db6badf90c2f96a08fd570d refs/tags/module-06^{}
```

Heading check output: no output; exit status 0.

Gitleaks output before the submission commit:

```text
12:11PM INF 12 commits scanned.
12:11PM INF scanned ~74736 bytes (74.74 KB) in 53.4ms
12:11PM INF no leaks found
```

Fresh-clone pull output:

```text
Cloning into '/private/tmp/fde-submission-review-20261203'...
Already up to date.
```

## Results

- [README and artefact index](../../README.md): prerequisites, review instructions, check commands, all fourteen artefacts and seven evidence folders are linked.
- Tag check: tags 01–06 restored and verified remotely. module-07 must be added after committing this evidence; the final remote listing is a post-commit check.
- Heading check: no output; all fifteen evidence notes contain the five required headings. This does not certify their exercise content is complete.
- Gitleaks: no leaks found in twelve existing commits. Repeat after committing the submission changes.
- Fresh-clone link check: all 64 local links and heading anchors resolve.
- GitHub HTML review: all fourteen artefacts are reachable with authenticated access. The production-readiness plan renders two tables, the handover pack four, and the expansion recommendation one. Browser visual review is not yet complete.
- Public visibility: GitHub API reported PRIVATE. Public visibility awaits explicit permission; anonymous/private-window access has not passed.
- Submission: not performed. The course is open at https://university.unosquare-ai.com/courses/165/modules/handover-operations-and-expansion; no repository submission form was identified during this review.

## Observations

The hardest part for a reviewer is distinguishing historical module snapshots from the corrected current layout. The README now explains that distinction and points to current evidence separately. Missing decisions in role boundaries, incomplete early evidence, charter requirements and the unrecorded Ana tabletop remain course-content gaps. The portfolio must not be described as fully complete solely because its headings, links and secret scan pass.
