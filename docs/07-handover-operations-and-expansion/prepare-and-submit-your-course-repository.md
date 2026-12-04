# Prepare and submit your course repository

## Goal

Prepare the Ask Halyard portfolio for review and record the actual submission checks, including anything that still needs fixing.

## Steps taken

1. Added a README index with links to the client documents, module folders and module tags, with Codex assistance.
2. Moved the client documents directly under docs/ and added the missing exercise evidence notes. Existing answers were used to populate those notes without inventing reviews or test runs.
3. Ran the evidence-heading check. The latest supplied output identified one missing heading: `## Results` in communicate-limits-and-negotiate-scope.md.
4. Added only that missing heading and reran the loop with Codex assistance. It printed nothing.
5. Ran `gitleaks git .` and supplied the output below: seventeen commits scanned, no leaks found.
6. Checked the local tag list and current README link targets with Codex assistance. All seven module tag names exist locally. The check initially found twelve README links pointing to old locations; these were corrected before publication, along with the module 02 folder link and the index of existing exercise notes.

## Commands

Evidence-heading check, rerun after the correction:

```bash
for f in docs/[0-9][0-9]-*/*.md; do
  for h in "## Goal" "## Steps taken" "## Commands" "## Results" "## Observations"; do
    grep -q "^$h" "$f" || echo "$f is missing: $h"
  done
done
```

Output: no output; exit status 0.

Secret scan, with the learner's supplied terminal output:

```bash
gitleaks git .
```

```text
4:31PM INF 17 commits scanned.
4:31PM INF scanned ~123202 bytes (123.20 KB) in 74.4ms
4:31PM INF no leaks found
```

Local tag check run with Codex assistance:

```bash
git tag --list
```

```text
module-01
module-02
module-03
module-04
module-05
module-06
module-07
```

Remote-tag check: the learner supplied the following output from the course command. It confirms all seven tags exist on GitHub; this listing was captured before updating module-07 to the final corrections:

```bash
git ls-remote --tags origin 'module-*'
```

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
3c191047e721a2c731fa71d7943a31bb27dfe051 refs/tags/module-07
a76ee82ce1676528525471c351a0180ad03633fb refs/tags/module-07^{}
```

Codex reran the heading check before publication: no output. A fresh pre-publication `gitleaks git . --redact --no-banner` run also reported:

```text
4:36PM INF 17 commits scanned.
4:36PM INF scanned ~123202 bytes (123.20 KB) in 63.3ms
4:36PM INF no leaks found
```


## Results

- [README index](../../README.md)
- **Evidence headings: pass.** The corrected loop prints nothing. This checks heading presence, not the quality or completeness of every answer.
- **Secret scan: pass for the supplied seventeen-commit scan.** Gitleaks reported no leaks. That output is not presented as a scan of later uncommitted edits.
- **Remote tags: seven present.** The supplied output confirms module-01 through module-07 on GitHub. Earlier module tags remain historical snapshots. At the learner's request, the publication step updates only module-07 to the commit containing the latest corrections; the final remote target must be checked after pushing.
- **README links: pass locally after correction.** The twelve obsolete document targets were updated to current locations, the module 02 evidence-folder target was corrected, and missing existing exercise notes were indexed. All 38 local README links resolve. This does not replace GitHub visual review.
- **Repository hygiene: still needs attention.** The supplied commit output shows `.DS_Store` was tracked. This is macOS folder metadata, not course evidence; it should be removed from tracking and ignored. The current ignore rules have not been confirmed by this update.
- **Fresh-clone review, GitHub visual rendering, public-access verification and course submission: not verified for this revision.** No completion is claimed.
- The publication step is to commit this evidence and the missing-heading correction, push main, then update module-07 to that commit. This is publication of the current corrected work, not a claim that browser, public-access and course-submission checks are complete.

## Observations

The hardest navigation issue was that the README sent reviewers to previous document locations. Those links now point to the existing documents and module 02 evidence folder. A fresh-clone and GitHub visual review still needs recording. The checks must be reported separately: a clean secret scan does not mean the links, tags or submission have passed.
