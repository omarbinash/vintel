# Contributing

This is a portfolio project, but the contribution model is set up like a real one. Treat it that way.

## Getting started

Read in this order:

1. [`README.md`](README.md) — what we're building
2. [`ARCHITECTURE.md`](ARCHITECTURE.md) — the technical blueprint
3. [`ROADMAP.md`](ROADMAP.md) — what's done, what's next
4. [`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md) — local setup

Then run `make install && make verify` to confirm your environment is ready.

## Workflow

1. **Pick a task** from `ROADMAP.md`. Tasks are numbered and ordered by phase. Don't skip ahead in a phase.
2. **Branch**: `feat/<short-description>` or `fix/<short-description>`. Branch off `main`.
3. **Build**: implement the task. Add tests. Update relevant docs.
4. **Verify locally**:
   ```
   make lint
   make test
   ```
5. **Commit** following [Conventional Commits](https://www.conventionalcommits.org/):
   ```
   feat(silver): add OCR processing for bill-of-sale PDFs
   fix(streaming): handle backpressure in auction join
   docs(governance): document erasure tombstone strategy
   ```
6. **Open a PR**. Use the PR template. Link the ROADMAP task.
7. **Wait for CI** to pass.
8. **Squash-merge** into main once approved.

## Code review expectations

- Reviewer reads the linked ROADMAP task to confirm scope match
- Reviewer verifies tests cover the new behavior
- Reviewer confirms docs are updated if architecture or schema changed
- Reviewer flags PII handling carefully

## What good looks like

- **Small PRs.** A single logical unit. Easier to review, easier to revert.
- **Tests.** Unit at minimum; integration if the change touches a service boundary.
- **Idempotent changes.** Re-running the same notebook on the same input produces the same output.
- **No unexplained magic numbers.** Configuration in YAML or constants with comments.
- **Clear logs.** Use `structlog`; include the entity ID, the operation, and timing.

## What to avoid

- Pushing directly to `main`
- Committing secrets, `.tfvars`, or `profiles.yml`
- Adding dependencies without justification (each new dependency is review surface)
- "Just this once" disabling of lint or tests
- Coupling unrelated changes into one PR
- Replicating real PII into synthetic data

## When the agent is doing the work

If you're handing this to Claude Code or Codex:

- Tell it to read `README.md`, `ARCHITECTURE.md`, and `ROADMAP.md` before doing anything
- Have it work one ROADMAP task at a time
- Have it open a PR per task, not per file
- Have it run `make lint` and `make test` before declaring done
- Have it update the ROADMAP marking tasks complete

## Questions

Open an issue. Tag with `question`, `bug`, `feature`, `docs`, or `infra`.
