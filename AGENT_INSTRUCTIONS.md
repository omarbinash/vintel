# Agent Instructions

> **For Claude Code, Codex, or any AI coding agent picking up this project.**

This file is the entry point. Read this first, then follow its directives.

## Your job

Build out VINtel as specified in the documentation in this repo. Do not improvise scope. Do not skip phases.

## Reading order (mandatory before doing anything)

1. `README.md` — what we're building and why
2. `ARCHITECTURE.md` — the technical blueprint
3. `ROADMAP.md` — the phased build plan with task-level breakdowns
4. `docs/DEVELOPMENT.md` — toolchain and local setup
5. `docs/DATA_MODEL.md` — schemas you'll be creating
6. `docs/DATA_SOURCES.md` — synthetic data generation specs
7. `docs/PIPELINES.md` — pipeline specifications
8. `docs/MLOPS.md` — ML lifecycle
9. `docs/GOVERNANCE.md` — privacy, masking, retention, erasure
10. `docs/INFRASTRUCTURE.md` — Azure resources and Terraform
11. `CONTRIBUTING.md` — branching and commit conventions

After reading, summarize your understanding back to the human in 5–10 sentences before writing any code. Confirm scope alignment.

## Working principles

1. **One ROADMAP task at a time.** Tasks are designed to be small and independently verifiable. Complete each, then verify, then move on.
2. **One PR per task.** Don't combine logical units.
3. **Tests with the code.** Every task that adds production code adds tests. No exceptions for "I'll add tests later."
4. **Update the ROADMAP** marking tasks complete (`- [x]`) as you finish them.
5. **Update docs** when behavior, schemas, or interfaces change.
6. **Lint and test before committing.** Run `make lint && make test` locally before pushing.
7. **Use Conventional Commits.** See `CONTRIBUTING.md`.
8. **Don't add dependencies casually.** Each new dependency needs a one-line justification in the PR description.

## Phase gating

Do not start Phase N+1 tasks until Phase N is fully complete and demonstrably working end-to-end.

If a task in a later phase looks small and tempting, resist. The phases are ordered by dependency.

## When you encounter ambiguity

The docs are detailed but not exhaustive. When something isn't specified:

1. **Pick a sensible default.** Lean on the established conventions in surrounding code.
2. **Document the choice.** Add a comment or update the relevant doc.
3. **Flag it in the PR description.** Note any non-trivial decisions you made so the human can review them.

Do **not**:
- Stop and ask about every minor decision
- Refactor unrelated code while in a single task
- Add features beyond the task scope ("while I'm here, I added X")
- Reorganize file structure ("I think it should be laid out differently")

## When you encounter a real problem

Stop and ask the human if:
- A spec contradicts itself or another spec
- A required external service is unavailable or behaving unexpectedly
- A task as specified would produce something insecure, unsafe, or incorrect
- You believe the architecture is wrong about something material

## Verification checkpoints

After each phase, run the **demo** described in `ROADMAP.md` for that phase. If the demo works end-to-end, the phase is done. If it doesn't, the phase is not done — fix before moving on.

## Cost consciousness

This is the human's personal Azure subscription. They're paying real money. Be careful:

- Always set Databricks cluster `autotermination_minutes` ≤ 30 in dev, ≤ 10 in jobs
- Always set Snowflake `auto_suspend = 60`
- Don't provision the AKS cluster until Phase 3 needs it
- Don't provision Event Hubs until Phase 2 needs it
- Don't leave `terraform apply` resources running between work sessions if not needed
- Tag every Azure resource with `project=vintel`, `env=<env>`, `owner=<their-name>`

If you find yourself about to provision something expensive, stop and confirm with the human first.

## What "done" looks like for the whole project

All four phases of `ROADMAP.md` complete:
- Phase 1: Batch foundation (ADF → Databricks → Snowflake → Power BI) end-to-end demonstrable
- Phase 2: Streaming + Scala + SSIS layered on top
- Phase 3: MLOps with deployed model serving real predictions
- Phase 4: Governance with working PII masking, retention, and erasure

Plus the polish work in the ROADMAP § "Final polish":
- Real screenshots in README
- Recorded walkthrough video
- Updated resume bullets validated against what was built

## Disclaimer the human should hear once

This is intentionally over-engineered for a portfolio project. That's the point. The breadth of skills demonstrated is the value. **The human knows this.** Don't suggest simplifying scope to be more proportional to a portfolio. The portfolio's job is to show breadth, and that requires breadth.
