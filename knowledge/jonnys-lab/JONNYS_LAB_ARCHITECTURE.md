# Jonny's Lab Monorepo Architecture

Status: Proposed Foundation  
Scope: Full monorepo redesign for multi-domain engineering with AI-agent-first workflows  
Target root folder: `jonnys-lab`

---

## Architecture Overview
Jonny's Lab is a single monorepo with strict domain boundaries and shared core systems. The architecture is designed for:

1. Predictable locations for humans and agents.
2. Deterministic dependency and build behavior.
3. Shared reusable modules (DSP, plugin SDK, UI, agent infra).
4. Clear separation of product code vs experiments vs external references.
5. Automated governance to prevent architecture drift.

Design principles:

1. `core/` holds reusable code only.
2. `projects/` holds deployable products and bounded prototypes.
3. `external/` is read-only reference/vendor code.
4. `knowledge/` is canonical agent memory, not scattered notes.
5. `docs/` is the human architecture and operations source-of-truth.

---

## 1. Monorepo Structure

### Top-Level Tree
```text
jonnys-lab/
├── README.md
├── AGENTS.md
├── CODEOWNERS
├── .gitignore
├── .editorconfig
├── .gitattributes
├── .github/
│   ├── workflows/
│   └── ISSUE_TEMPLATE/
├── docs/
│   ├── architecture/
│   ├── domains/
│   ├── projects/
│   ├── runbooks/
│   ├── incidents/
│   └── adr/
├── knowledge/
│   ├── skills.md
│   ├── patterns.md
│   ├── lessons_learned.md
│   ├── common_errors.md
│   ├── troubleshooting.md
│   └── indices/
├── core/
│   ├── audio/
│   │   ├── dsp-primitives/
│   │   ├── audio-utils/
│   │   ├── plugin-sdk/
│   │   ├── preset-system/
│   │   └── test-fixtures/
│   ├── ui/
│   │   ├── juce-ui-kit/
│   │   ├── web-ui-kit/
│   │   └── design-tokens/
│   ├── agents/
│   │   ├── runtime/
│   │   ├── prompt-kits/
│   │   ├── orchestration/
│   │   └── eval/
│   └── infra/
│       ├── config/
│       ├── logging/
│       ├── schemas/
│       └── common-utils/
├── projects/
│   ├── audio-plugins/
│   │   ├── tempa-neuro/
│   │   ├── sample-studio/
│   │   └── <plugin-name>/
│   ├── web-apps/
│   │   ├── <next-app>/
│   │   ├── <react-app>/
│   │   └── <python-service>/
│   ├── ai-agents/
│   │   ├── gravity-claw/
│   │   └── <agent-name>/
│   └── prototypes/
│       ├── audio/
│       ├── web/
│       └── agent/
├── tools/
│   ├── build/
│   ├── dev/
│   ├── ci/
│   ├── governance/
│   └── scripts/
├── templates/
│   ├── plugin-template/
│   ├── web-app-template/
│   ├── python-service-template/
│   └── agent-template/
├── external/
│   ├── vendors/
│   │   ├── juce/
│   │   └── <pinned-third-party>/
│   ├── references/
│   │   ├── dsp-research/
│   │   └── ui-research/
│   └── EXTERNALS.yaml
├── research/
│   ├── notebooks/
│   ├── experiments/
│   └── reports/
├── build/                 # local-only; never committed
├── .cache/                # local-only; never committed
└── dist/                  # local-only; never committed
```

---

## 2. Core Systems Design

### What belongs in `core/`
`core/` contains reusable modules with stable APIs and tests:

1. Domain-agnostic or cross-project modules.
2. Any module used by 2+ projects.
3. Infrastructure code that should not be copy-pasted.

### Core module responsibilities

1. `core/audio/dsp-primitives`: oscillators, filters, envelopes, modulation sources, waveshapers.
2. `core/audio/audio-utils`: buffer helpers, resampling helpers, metering, spectral helpers.
3. `core/audio/plugin-sdk`: JUCE plugin scaffolding contracts, parameter registry, state/preset interfaces.
4. `core/audio/preset-system`: preset schema, serialization, migration versioning.
5. `core/ui/juce-ui-kit`: JUCE components, look-and-feel primitives, layout utilities.
6. `core/ui/web-ui-kit`: React components and shared styling primitives.
7. `core/ui/design-tokens`: shared typography/color/spacing token sources.
8. `core/agents/runtime`: common tool invocation, policy wrappers, logging.
9. `core/agents/prompt-kits`: normalized prompt blocks and workflow primitives.
10. `core/infra`: shared config schema, observability, filesystem abstractions.

### What does not belong in `core/`

1. Product-specific business logic.
2. One-off experiment code.
3. Temporary prototypes.
4. Unstable APIs still in active design exploration.

Those belong under `projects/*` or `research/*` until stabilized.

---

## 3. Project Domains

### `projects/audio-plugins/`
Each plugin is independently buildable/deployable, with explicit consumption of `core/audio` and `core/ui`.

Suggested plugin layout:
```text
projects/audio-plugins/<plugin>/
├── README.md
├── CMakeLists.txt
├── project.toml                  # metadata (owner, status, formats)
├── specs/
│   ├── contract_brief.md
│   ├── parameter_spec.yaml
│   └── signal_flow.md
├── src/
│   ├── plugin/
│   ├── dsp/                      # plugin-specific DSP only
│   └── ui/                       # plugin-specific UI only
├── presets/
│   ├── factory/
│   └── user-schema/
├── assets/
├── tests/
└── tools/
```

### `projects/web-apps/`
Contains deployable web frontends/backends and supporting services.

1. `next-*` for Next.js apps.
2. `react-*` for SPA apps.
3. `py-*` for Python services/APIs.

Each project includes its own runtime deps, tests, and docs.

### `projects/ai-agents/`
Contains production agent systems (bots, orchestrators, automation runtimes).

1. Shared policy and tools imported from `core/agents`.
2. Local project-specific tools kept under project `src/tools`.
3. Explicit safety policy files in each agent root.

### `projects/prototypes/`
Short-lived bounded experiments by domain.

1. Must include expiry/decision metadata.
2. Must not become dependency roots for production projects.
3. Graduation path: prototype -> project or core module.

---

## 4. Dependency Strategy

### Global rules

1. No network-floating dependencies in build scripts.
2. All lockfiles must be committed.
3. No `master/main` pins for build-critical dependencies.

### JUCE / C++

1. JUCE pinned to an exact commit in `external/vendors/juce`.
2. Plugins consume JUCE via local path only.
3. CMake presets standardized in `tools/build/cmake-presets/`.
4. Shared CMake helpers live in `tools/build/cmake/`.

### Python

1. Use `pyproject.toml` per Python project.
2. Use `uv` with committed `uv.lock` (or Poetry lock if chosen org-wide).
3. Per-project virtual envs; never shared hidden global state.

### Node/TypeScript

1. Use `pnpm` workspace at root.
2. Commit `pnpm-lock.yaml`.
3. Single workspace-level TypeScript baseline config.
4. Domain-specific package overrides via project-local configs.

### Internal monorepo dependencies

1. Import internal libraries by stable package names (`@jlab/*` or CMake targets).
2. Enforce acyclic dependencies from `core` -> `projects` (never reverse).
3. Breaking changes in core require changelog + migration note.

---

## 5. Plugin Development Framework

### Plugin template architecture
Create `templates/plugin-template` with a standardized skeleton and integration points.

### Shared framework components

1. `core/audio/plugin-sdk/parameter-system`
   - Parameter registry from `specs/parameter_spec.yaml`.
   - Stable ID generation and APVTS binding.
2. `core/audio/plugin-sdk/state`
   - Versioned state serialization.
   - Backward-compatible state migration hooks.
3. `core/audio/preset-system`
   - Preset schema + import/export API.
   - Factory/user preset conventions.
4. `core/audio/dsp-primitives`
   - Reusable DSP blocks.
5. `core/ui/juce-ui-kit`
   - Shared controls, panels, meters, layout patterns.

### Plugin consumption model

1. Plugins declare dependency on core modules in CMake target links.
2. Plugin-specific DSP/UI extends, not forks, core modules.
3. Specs-first workflow:
   - `contract_brief.md`
   - `parameter_spec.yaml`
   - generated parameter wiring
4. Plugin code owns only product-specific behavior and visual identity.

---

## 6. Agent Knowledge System

### Canonical knowledge location
All reusable agent knowledge lives under `knowledge/` only.

### Canonical files

1. `knowledge/skills.md`: normalized list of reusable operational skills.
2. `knowledge/patterns.md`: validated architecture/design/code patterns.
3. `knowledge/lessons_learned.md`: postmortem-style resolved failures.
4. `knowledge/common_errors.md`: high-frequency issues and fixes.

### Structure conventions

1. Every entry includes date, owner, context, trigger, fix, prevention.
2. Patterns link to concrete code/examples.
3. Lessons link to incidents and resulting updates.
4. Errors map to deterministic runbook steps.

### Agent usability requirements

1. Small sections, strict headings, searchable tags.
2. Explicit source-of-truth references.
3. No duplicate knowledge across project folders.

---

## 7. External Repository Strategy

### External code classes

1. `external/vendors/`: pinned build/runtime dependencies.
2. `external/references/`: read-only inspiration/research repos.

### Mandatory metadata
`external/EXTERNALS.yaml` tracks:

1. source URL
2. pinned commit/tag
3. license
4. purpose
5. owner
6. update cadence

### Policy

1. External directories are read-only by default.
2. Any local modifications must be stored as patch files under `external/patches/`.
3. No first-party feature implementation inside external trees.

---

## 8. Documentation System

### `docs/` layout

1. `docs/architecture/`: monorepo and subsystem architecture specs.
2. `docs/domains/`: domain playbooks (audio/web/agents).
3. `docs/projects/`: per-project operational docs.
4. `docs/runbooks/`: operational procedures and troubleshooting.
5. `docs/incidents/`: timestamped incident records.
6. `docs/adr/`: architecture decision records.

### Root README requirements
`README.md` must include:

1. architecture map
2. domain entry points
3. build/test quickstart
4. dependency policy summary
5. governance checks summary

---

## 9. Security and Operational Policies

### Secrets

1. No hardcoded secrets in code.
2. `.env.example` committed; real secrets local only.
3. Secret scanning required in CI and pre-commit.

### Dangerous scripts

1. Scripts with destructive actions must live in `tools/scripts/unsafe/`.
2. Require explicit confirmation flags (`--confirm`, `JLAB_CONFIRM=1`).
3. No `sudo`/destructive commands in default dev scripts.

### Dependency verification

1. Lockfile required checks.
2. Vulnerability scan for Node/Python/C++ dependencies.
3. Reject unpinned dependency sources for build-critical modules.

### CI safety checks

1. Secret scan
2. dependency lock enforcement
3. governance checks
4. changed-file policy checks (external is read-only)

---

## 10. Automated Architecture Governance

Implement `tools/governance/` checks and run in CI.

### Required checks

1. **Required-files check**
   - Verify canonical files exist (`knowledge/*.md`, root README, architecture docs).
2. **Duplicate-repo detection**
   - Hash and structure comparison for mirrored directories.
3. **Build artifact detection**
   - Block committed `build/`, `dist/`, `node_modules/`, `__pycache__/`, binaries.
4. **Secret scanning**
   - gitleaks/trufflehog baseline.
5. **Dependency policy check**
   - Reject `FetchContent` moving targets and missing lockfiles.
6. **Module-boundary check**
   - Prevent illegal imports/dependency inversion (`projects` -> `core` only).
7. **External write protection**
   - Fail PRs editing `external/*` unless approved update workflow label.

### CI execution model

1. Run all governance checks on every PR.
2. Run full scans nightly on default branch.
3. Publish a drift report artifact.

---

## 11. Migration Plan

### Phase 0: Freeze and inventory

1. Create immutable snapshot branch of current workspace.
2. Inventory active projects, duplicates, and artifact-heavy folders.
3. Define ownership map for domains/modules.

### Phase 1: Scaffold new monorepo

1. Create `jonnys-lab` root structure.
2. Add baseline configs (`pnpm`, `uv`, CMake presets, governance scripts).
3. Add root docs and canonical knowledge files.

### Phase 2: External cleanup

1. Move true dependencies into `external/vendors` with pinned commits.
2. Move reference repos into `external/references`.
3. Remove duplicated mirrors (keep single canonical copy).

### Phase 3: Core extraction

1. Extract reusable DSP/UI modules into `core/audio` and `core/ui`.
2. Extract shared agent runtime utilities into `core/agents`.
3. Add tests for extracted core modules before project migration.

### Phase 4: Project migration by domain

1. Migrate audio plugins to `projects/audio-plugins`.
2. Migrate web apps/services to `projects/web-apps`.
3. Migrate agent systems to `projects/ai-agents`.
4. Move unfinished experiments to `projects/prototypes` or `research/experiments`.

### Phase 5: Artifact purge and ignore hardening

1. Remove committed build artifacts and caches.
2. Harden `.gitignore` rules for all ecosystems.
3. Add CI checks to block reintroduction.

### Phase 6: Documentation and knowledge normalization

1. Consolidate scattered handoffs/status docs into `docs/incidents` and `docs/projects`.
2. Normalize and migrate learnings into `knowledge/*.md` canonical files.

### Phase 7: Cutover

1. Enable governance checks as required merge gates.
2. Mark old workspace archived/read-only.
3. Set contribution policy to new monorepo paths only.

---

## 12. Agent-Friendly Design Principles

1. **Predictable paths**: one obvious place for each artifact type.
2. **Single source-of-truth**: canonical files for architecture, knowledge, and specs.
3. **Small modules**: keep files scoped and composable for fast agent parsing.
4. **No duplication**: reuse from `core`, avoid copy forks.
5. **Boundary clarity**: explicit ownership and dependency direction.
6. **Specs-first**: parameter/spec files before implementation.
7. **Deterministic builds**: pinned versions, committed lockfiles, stable local deps.
8. **Shallow scanning defaults**: structured roots let agents locate context quickly.
9. **Operational safety**: secret hygiene + dangerous script constraints.
10. **Automated drift prevention**: CI governance as architecture guardrails.

---

## Ownership Model (Recommended)

1. `core/*`: platform maintainers.
2. `projects/audio-plugins/*`: audio team/plugin owners.
3. `projects/web-apps/*`: web/app owners.
4. `projects/ai-agents/*`: agent platform owners.
5. `knowledge/*` and `docs/architecture/*`: architecture/operations owners.
6. `external/*`: dependency curators only.

Use `CODEOWNERS` to enforce these boundaries.

---

## Definition of Done for Architecture Adoption

The architecture migration is complete when:

1. All active products are moved into `projects/*` domains.
2. Shared logic is extracted into `core/*` and reused.
3. External dependencies are pinned and read-only managed.
4. Canonical knowledge files are populated and actively updated.
5. Governance checks are enabled and blocking on PRs.
6. Build artifacts and secret leakage are prevented by policy and CI.
