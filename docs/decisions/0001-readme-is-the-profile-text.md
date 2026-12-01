# 0001 The README is the profile text

Status: accepted

## Context
GitHub shows this repository's `README.md` on the profile page of the `sopilnik` account, so the README is the
profile text. The repository holds no code: nothing is configured, built, tested or deployed. So four sections that
describe code have nothing to say here: usage, configuration, how to run, test, measure and deploy, and a runbook.

## Decision
The README leaves those sections out and stays the profile text alone.

## Alternatives
Keeping the four headings with nothing under them would show every visitor empty sections before the work itself.

## Consequences
How a change goes live is in `ARCHITECTURE.md`, under Shape. Code added to this repository would bring the
sections back.
