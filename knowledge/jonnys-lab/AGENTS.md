# AGENTS.md

Agent operating rules for Jonny's Lab.

## Primary References

Read these first, in order:

1. [`JONNYS_LAB_ARCHITECTURE.md`](./JONNYS_LAB_ARCHITECTURE.md)
2. [`README.md`](./README.md)
3. [`docs/architecture/AGENT_GUARDRAILS.md`](./docs/architecture/AGENT_GUARDRAILS.md)
4. [`docs/runbooks/agent-verification-checklist.md`](./docs/runbooks/agent-verification-checklist.md)
5. Knowledge canon in `knowledge/`

## Repository Conventions

1. Reusable code belongs in `core/`.
2. Deployable products belong in `projects/`.
3. External code in `external/` is read-only unless explicitly updating pinned dependencies.
4. New patterns and resolved failures must be recorded in `knowledge/`.
5. Avoid duplication; extract common logic when reused by 2+ projects.

## Dependency Rules

1. No moving-target dependency pins for build-critical systems.
2. Commit lockfiles for Python and Node projects.
3. Prefer local pinned vendors for C++ framework dependencies.

## Safety Rules

1. Do not commit secrets.
2. Do not add destructive scripts without explicit guard flags.
3. Do not commit build artifacts (`build/`, `dist/`, `node_modules/`, `__pycache__/`, binaries).

## Contribution Policy

1. New feature development is allowed only in canonical roots: `core/`,
   `projects/`, `docs/`, `knowledge/`, `tools/`, `external/`.
2. Legacy roots are read-only by default; see
   [`docs/migration/LEGACY_PATHS_READ_ONLY.md`](./docs/migration/LEGACY_PATHS_READ_ONLY.md).
3. Legacy-root edits require explicit migration or hotfix justification in the
   commit message.

## Required Updates After Fixes

After resolving a bug or incident:

1. Add/append an entry to [`knowledge/lessons_learned.md`](./knowledge/lessons_learned.md).
2. If reusable, add a pattern in [`knowledge/patterns.md`](./knowledge/patterns.md).
3. If frequent, add an item to [`knowledge/common_errors.md`](./knowledge/common_errors.md).
