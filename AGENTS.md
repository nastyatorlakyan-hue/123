# AGENTS.md

## Purpose

This file defines default operating guidance for coding agents working in this repository.

## Repository Snapshot

- Project is currently minimal (`README.md` only).
- Primary expectation: make focused, high-signal changes with clear commit history.

## Working Agreement for Agents

1. Confirm current branch and `git status` before editing.
2. Keep changes scoped to the user request; avoid unrelated refactors.
3. Prefer small, reviewable commits with descriptive messages.
4. Do not rewrite history (`push --force`) unless explicitly requested.
5. If behavior changes, update documentation in the same change.

## File and Code Conventions

- Default to ASCII content unless the file already requires Unicode.
- Keep prose concise and actionable.
- Prefer explicit instructions over broad policy language.
- Add comments in code only when the intent is not obvious.

## Validation

- Run the smallest meaningful validation for your change.
- If there are no tests or build scripts, state what you validated manually.

## Pull Request Expectations

- Include:
  - what changed,
  - why it changed,
  - how it was validated.
- Keep PR scope aligned to a single task.

## When Unsure

- Choose the safest minimal change that satisfies the request.
- Leave clear notes in the PR description about assumptions and risks.
