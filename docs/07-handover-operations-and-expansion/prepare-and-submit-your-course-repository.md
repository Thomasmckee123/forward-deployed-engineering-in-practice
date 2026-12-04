# Prepare and submit your course repository

## Goal

Organise the repository for review and record the preparation and checks that can be supported by the files and this conversation.

## Steps taken

- The README index was written with Codex assistance using the then-existing document locations.
- The learner subsequently moved the client documents directly under docs/; those moves are present in the current working tree. This note does not claim those moves have been committed or pushed.
- Blank missing exercise notes were added at the learner's request, then populated from existing answers during this evidence review.
- The learner supplied output from the course heading check showing missing headings. That is a recorded failing check, not a pass.
- Earlier in this conversation, assisted tag, clone and secret checks were run on a previous revision. Later restorations changed the repository, so those outputs are not presented as fresh checks of the current files.

## Commands

The learner originally reported running the course evidence-heading loop and supplied missing-heading messages. After populating these evidence notes, Codex ran the same loop again against the current working tree:

```bash
for f in docs/[0-9][0-9]-*/*.md; do
  for h in "## Goal" "## Steps taken" "## Commands" "## Results" "## Observations"; do
    grep -q "^$h" "$f" || echo "$f is missing: $h"
  done
done
```

The learner also showed:

```bash
gitleaks git .
```

No success output for that latest scan was supplied. Original per-exercise Git commands are not reconstructed from commit messages.

Current assisted heading check output: no output; exit status 0. The local evidence-link/anchor check passed for all fifteen exercise notes. `git diff --check` also produced no output.

## Results

- [README](../../README.md)
- Initial heading check: the learner supplied missing heading messages. Client artefacts were also matched while they remained in numbered folders.
- Current assisted heading check after this evidence update: no output; exit status 0. All fifteen exercise notes have the five sections populated, and their local links and anchors resolve. This verifies structure and links, not completion of unrecorded activities.
- The current README still links several old document locations after the learner's moves. Those links have not been silently fixed as part of this evidence-only task.
- All current public-access, browser rendering, fresh- lone, final tag and course submission checks remain unverified for this revision.
- No output proving completion of the learner's latest `gitleaks git .` command was supplied. The command was shown, but no result is inferred.
- This evidence update has not been committed, pushed or submitted.

## Observations

The main navigation issue is that the answer documents have moved but the README still refers to the former locations. A heading check also cannot distinguish a real completed answer from a heading-only template. These findings are recorded here without changing other files.
