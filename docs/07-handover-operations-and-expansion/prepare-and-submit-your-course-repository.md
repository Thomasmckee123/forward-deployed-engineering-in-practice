# Prepare and submit your course repository

## Goal

Document the exercise outcome and its supporting artefacts.

## Steps taken

Reorganised the fourteen client artefacts directly under docs/ (with the ADR under docs/adr/), corrected module folder names, added missing evidence notes, repaired local links, and updated the README and .gitignore.

## Commands

Commands executed during structural review:

```bash
git diff --check
command -v gitleaks
git tag --list
```

The README’s three submission checks have not all been executed.

## Results

- [Repository README](../../README.md)

Structural review: `git diff --check` produced no errors. `command -v gitleaks` found no installed executable. `git tag --list` printed no local tags. Remote tags, the history scan, a fresh-clone review, browser rendering and public visibility remain not verified. No commit, push, tag creation or submission was performed.

## Observations

The structure can pass a heading check while exercise content remains incomplete. Finish the outstanding exercise records and submission checks before submitting.
