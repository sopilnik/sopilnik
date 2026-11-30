# 0001 No run sections in the README

Status: accepted

## Context
GitHub shows this repository's `README.md` on the profile page of the `sopilnik` account, so the README is the
profile text. The repository holds no code: nothing is configured, built, tested or deployed. A code repository's
README would also cover usage, configuration, how to run, test, measure and deploy, and a runbook.

## Decision
The README has none of those sections. It stays the profile text alone.

## Alternatives
Keeping the headings with «none» under each would show every visitor four empty sections before the work itself.

## Consequences
How a change goes live is in `ARCHITECTURE.md`, under Shape. Code added to this repository would bring the
sections back.
