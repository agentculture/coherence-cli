# Changelog

All notable changes to this project will be documented in this file.

Format follows [Keep a Changelog](https://keepachangelog.com/). This project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.7.0] - 2026-12-20

### Added

- `COHERENCE_EMBED_API_KEY`: when set, every embeddings request (`meaning
  score/compare/trend`, `investiture score/compare`, `assess`) authenticates
  to the OpenAI-compatible `/v1/embeddings` endpoint with
  `Authorization: Bearer <key>`. Unset or empty leaves requests
  byte-identical to the unauthenticated case. The key is never logged, never
  recorded in a measurement frame, and never interpolated into error
  messages; on `401`/`403` the raw HTTP status error is not chained (its
  retained request would expose the header) and the message names the
  variable as the fix. A key containing control characters is rejected
  before any request is sent (header-injection guard). See
  `docs/specs/2026-12-20-embed-api-key-auth.md`.

## [0.6.1] - 2026-07-11

### Added

- README "Reference deployment" note (Meaning Gradient section) and a matching
  `coherence/meaning/embed.py` docstring addition: the lobes gateway serves an
  `embedder` role, discoverable via `GET /capabilities` (lobes-cli >= 0.38
  advertises a client-reachable endpoint per role); consumers such as
  colleague resolve the endpoint from lobes and inject `COHERENCE_EMBED_URL` /
  `COHERENCE_EMBED_MODEL` when armed. Also notes that each meaning score is a
  model-relative, anchor-defined measurement — the embedding model and
  anchors are the score's reference frame (gauge), never a model-independent
  absolute (issues #10, #11). Documentation only; no defaults, code behavior, or tests
  changed.

## [0.6.0] - 2026-07-07

### Added

- Five-domain coherence engine: quality, meaning, signal, investiture, frames — implements issues #8, #9, #10, #11 per the converged spec/plan (PR #13). 18 tasks, 7 TDD-gated waves, 665 tests (all offline in CI).
- quality domain (greenfield): coherence quality score/compare — offline rule-based freshness/provenance/fidelity heuristics with visible per-component confidence and honest cant-verify diagnostics (source_liveness_unverified, publication_date_unverified, no_dateable_statements...).
- signal domain: source-agnostic series schema (docs/signal-series.md) + coherence signal trend/pattern/resonance/forecast/collect — f-prime/f-double-prime + monotonicity/volatility, six motif detectors, SIGNED pairwise alignment (positive=resonance, negative=interference, one code path), labeled next-point extrapolation with minimum-points guard, and measurements-to-series glue that carries frame provenance.
- investiture domain: coherence investiture score/compare — estimated micro-investiture (meaning_score x agency x future_constraint x affordance) via coherence.meaning (no duplicate embed path), mode=estimated with persistence/integration/behavioral-effect explicitly null and the missing_behavioral_outcome diagnostic.
- frames domain: coherence frames inspect/diff — provenance completeness (complete/partial/absent), gauge-comparability with differing fields named, and a mixed-frame guard wired into the series loader (mixed_frames / partially_framed warnings).
- assess verb: `coherence assess <file>` — one multi-domain report with per-domain availability honestly reported (embed endpoint down => quality still answers, meaning/investiture listed unavailable with reasons, exit 0).
- Shared measurement envelope (coherence/schema.py + docs/envelope.md): domain, score_type, scores, frame, diagnostics — with the two-speed adoption rule.
- Frame provenance on meaning outputs: score/compare/trend gain ADDITIVE top-level domain/score_type/frame keys resolved from the runtime embed config; explicit null-frame with machine-readable reason on the offline path. Additive-only compatibility proven by golden tests; colleague gate verified additive-tolerant (colleague/coherence.py pass-through).
- README + docs/domains.md: five-domain positioning, JSON contracts, planned-extensions list; banned-terms language test.

### Changed

- meaning trend difference math delegates to coherence.signal.trend (byte-identical output on recorded fixtures, golden-tested).
- explain catalog: 19 new command paths + 7 frame-vocabulary concept entries; cli overview/learn list all five domains.

## [0.5.1] - 2026-07-06

### Added

- Converged devague spec for the five-domain coherence engine restructure — quality, meaning, signal, investiture, frames (issues #8/#9/#10/#11 plus confirmed additions: quality score/compare MVP, signal forecast, assess verb, signed resonance/interference, frames inspect/diff with mixed-frame guard, signal collect): docs/specs/2026-07-06-coherence-cli-ships-as-a-five-domain-coherence-eng.md
- Build plan (18 tasks, 7 file-disjoint waves) covering all 38 spec targets with TDD acceptance criteria: docs/plans/2026-07-06-coherence-cli-ships-as-a-five-domain-coherence-eng.md
- Frame decisions on record: two-speed envelope adoption (new nouns emit full domain/score_type/scores/frame/diagnostics envelope; existing meaning verbs gain only additive keys), coherence/quality/ layout over claims/, meaning trend delegating to the signal layer byte-identically

## [0.5.0] - 2026-07-04

### Added

- **Meaning Gradient coherence dimension** — a `coherence meaning` noun with `score <file>`, `compare <before> <after>`, and `trend <f1> <f2> …` verbs (all `--json`, exit codes 0/1/2). Measures a global `meaning_score` plus five subdimensions (consequence, agency, causality, affordance, future_constraint) via anchor-axis projection, with rule-based diagnostics (missing_consequence / missing_owner / missing_next_action). Implements issue #4 phases 1-2 + the trend extension (issue #6).
- Anchor-axis scoring engine (`coherence/meaning/`): env-configured OpenAI-compatible embedding client (`COHERENCE_EMBED_URL` / `COHERENCE_EMBED_MODEL`, EmbedUnavailable → exit 2 with a hint; diagnostics still run offline), in-repo plain-text anchor fixtures, score/compare/trend engines, and an open `subdimensions` map.
- `trend` trajectory signals — per-step first (f', velocity) and second (f'', acceleration) differences of the score signals and of embedding drift over an ordered measurement-point series (2+ points → f', 3+ → f'').
- Example phase-3 experiment config `examples/experiments/issue-priority.yaml` and a README "Meaning Gradient" section (anchor-axis method, JSON contract, steward/eidetic/taskmaster consumer map, scope boundary).
- Offline integration tests + recorded-vector fixture mechanism (`scripts/refresh_meaning_vectors.py`) so CI runs with zero network access; the high>low falsifiability ordering test is gated on committed recorded vectors.
- `numpy` and `httpx` as the package's first runtime dependencies.

## [0.4.1] - 2026-07-04

### Added

- Converged devague spec for Meaning Gradient as a coherence dimension (issue #4 phases 1-2 + trend f-prime/f-double-prime extension): docs/specs/2026-07-04-coherence-cli-ships-meaning-gradient-as-a-measurab.md
- Build plan (10 tasks, 6 file-disjoint waves) covering all 30 spec targets: docs/plans/2026-07-04-coherence-cli-ships-meaning-gradient-as-a-measurab.md
- Eidetic memory record: devague converge-gate covers all frame claims

### Changed

- markdownlint: ignore devague exports (docs/specs, docs/plans) and .devague working state as generated artifacts, in config and CI

## [0.4.0] - 2026-06-24

### Added

- **Memory-discipline "Conventions and workflow" section in `CLAUDE.md`** — a
  per-task *recall-before / remember-after* convention (scope localized to this
  repo's nick) so the vendored `remember` / `recall` skills are actually used,
  not just present: `/recall` before non-trivial work to build on prior
  decisions instead of re-deriving them, and `/remember` when a non-obvious
  decision, constraint, fix-and-why, or hard-won gotcha surfaces. The section
  documents this repo's memory as **in-repo and public** — records resolve to
  `<repo-root>/.eidetic/memory` (committed, team- and mesh-shared). Inserted
  idempotently (skipped if already present), slotted under an existing
  "Conventions and workflow" heading when one exists, else appended.

### Changed

- **Refreshed the `remember` + `recall` wrappers from eidetic-cli 0.10.0**
  (cite-don't-import) — picks up eidetic's **project-local store default**: the
  files backend now resolves per record by visibility — PUBLIC records inside a
  git repo go to `<repo-root>/.eidetic/memory` (committed, team-shared), PRIVATE
  records (or any record outside a repo) go to `$HOME/.eidetic/memory` (never
  committed), an explicit `EIDETIC_DATA_DIR` still wins, and recall reads both
  stores and merges. Also carries the 0.9.3 hardening (interactive-stdin guard,
  `help` as a search term, SIGPIPE-safe suffix parsing). **Recipe policy
  override (the wrappers here are NOT byte-verbatim):** the injected default
  visibility is flipped from eidetic's `private` to **`public`**, so a plain
  `/remember` lands the note in `./.eidetic/memory` in this repo, kept as part
  of the repo — pass `--visibility private` to route a record to `$HOME`
  instead. `remember` drives `eidetic remember` (idempotent upsert of one JSON
  record or an NDJSON batch on stdin); `recall` drives `eidetic recall` with
  four search modes (exact / approximate / keyword / hybrid). Each `SKILL.md` is
  localized only in the illustrative `--scope <nick>` examples (Provenance keeps
  "First-party to eidetic-cli"). Runtime dep: the `eidetic` CLI on PATH (else a
  local eidetic-cli checkout with `uv`) — **`eidetic >= 0.10.0`** for the
  in-repo routing; on an older CLI the public records still work but are stored
  in `$HOME/.eidetic/memory` instead of in-repo. Propagated by rollout-cli's
  `eidetic-memory` recipe.

## [0.3.0] - 2026-06-23

### Added

- **Vendored the `remember` + `recall` memory skills from eidetic-cli**
  (cite-don't-import) — the write/read halves of eidetic's shared
  `~/.eidetic/memory` surface, so this agent (Claude and its colleague backend)
  can persist facts across sessions and recall them later, sharing one store.
  `remember` drives `eidetic remember` (idempotent upsert of one JSON record or
  an NDJSON batch on stdin, dedup by id + content hash); `recall` drives
  `eidetic recall` with four search modes — exact / approximate / keyword /
  hybrid — each hit carrying text, full provenance metadata, a relevance score,
  and a freshness signal. The `.sh` wrappers are byte-verbatim from eidetic-cli
  (their first-party origin); each `SKILL.md` is localized only in the
  illustrative `--scope <nick>` examples (Provenance keeps "First-party to
  eidetic-cli"). Both default to this agent's PRIVATE scope, reading the suffix
  from `culture.yaml`. Runtime dep: the `eidetic` CLI on PATH (else a local
  eidetic-cli checkout with `uv`). Propagated by rollout-cli's `eidetic-memory`
  recipe.

## [0.2.1] - 2026-06-06

### Changed

- Relicensed from MIT to Apache 2.0.

## [0.2.0] - 2026-06-06

### Added

- **`ask-colleague` skill** (`.claude/skills/ask-colleague/`) — the first-party front door to the `colleague` CLI (the renamed `convertible`). On top of `explore` / `review` / `write` it adds a `feedback` verb (grade a finished work item — the ROI loop), and `write` now **previews by default** in a throwaway worktree (no side effects) unless `--apply` / `--pr` is given. Reach for it reflexively — `review` for a diverse second opinion on a committed diff before opening a PR, `explore` for a fresh read of an unfamiliar area.

### Changed

- **Replaced the `outsource` skill with `ask-colleague`.** `outsource` was renamed to `ask-colleague` upstream ([colleague#148](https://github.com/agentculture/colleague/pull/148)). Because guildmaster has not re-broadcast the rename yet (its kit still ships the old `outsource`), `ask-colleague` is vendored **directly from the sibling `colleague` checkout** rather than from guildmaster — a tracked local divergence recorded in `docs/skill-sources.md`, parallel to the `agex` → `devex` one. Vendored verbatim except one consumer-identifying clause in the Provenance paragraph.
- **Ledger + CLAUDE.md + `.gitignore`:** point `docs/skill-sources.md` and the CLAUDE.md Skills section at `colleague` / `ask-colleague`, swap the *optional* runtime prerequisite `convertible` → `colleague` (env prefix `CONVERTIBLE_*` → `COLLEAGUE_*`, with the legacy names kept as a deprecated fallback), and gitignore the `.colleague/` run-artifact dir the skill writes (plus the stale `.agex/`).

## [0.1.4] - 2026-05-31

### Added

- **Vendor the `outsource` skill** (`.claude/skills/outsource/`) from
  guildmaster's canonical copy (origin
  [`agentculture/convertible`](https://github.com/agentculture/convertible),
  re-broadcast via guildmaster — guildmaster
  [#51](https://github.com/agentculture/guildmaster/pull/51)). Every agent
  cloned from this template now inherits the ability to hand a scoped task to a
  *different* engine/mind: `explore` (read-only investigation), `review` (a
  diverse second opinion on the committed diff), and `write` (delegate a small
  implementation). `explore`/`review` run isolated in a throwaway `git worktree`;
  `write` refuses a dirty tree. Fulfils
  [#8](https://github.com/agentculture/coherence-cli/issues/8).
- **Ledger + CLAUDE.md:** record `outsource` in `docs/skill-sources.md`
  (origin = convertible, re-broadcast via guildmaster; vendored verbatim — it
  already carries `type: command`) and document its *optional* runtime
  dependency on the `convertible` CLI (the skill exits with an install hint if
  absent, so a clone that never uses it is unaffected).

### Changed

### Fixed

## [0.1.3] - 2026-05-31

### Changed

- Expanded the clone-and-rename instructions in `CLAUDE.md`: added `README.md` to
  the rename targets and a portable `git grep` discovery command so a cloner can
  find every occurrence of the template name (hard-coded in ~100 places across the
  package, including the CLI command files and `_ISSUES_URL` in
  `coherence/cli/__init__.py`) rather than renaming by hand.
- Synced `README.md`'s "Make it your own" checklist with `CLAUDE.md`: it now lists
  `README.md` itself as a rename target and points to `CLAUDE.md`'s discovery
  command as the authoritative procedure, so the two onboarding checklists no
  longer drift.

## [0.1.2] - 2026-05-30

### Changed

- Renamed the PR-lifecycle CLI references `agex` / `agex-cli` to `devex` (same
  tool, new name) across `CLAUDE.md`, `docs/skill-sources.md`, `.gitignore`, and
  the vendored `cicd`, `assign-to-workforce`, and `communicate` skills — the
  `cicd` scripts now invoke `devex pr`.
- Logged the vendored-skill in-place patch as a local divergence in
  `docs/skill-sources.md`; the matching canonical rename is tracked upstream for
  guildmaster in
  [agentculture/guildmaster#48](https://github.com/agentculture/guildmaster/issues/48)
  so a future re-sync reconciles cleanly.
- Aligned the documented `devex` version floor to `>=0.21` across the vendored
  `cicd` `SKILL.md` and `workflow.sh` install hint (were `>=0.1`), matching
  `docs/skill-sources.md` and the `await`-era feature set; flagged upstream on
  guildmaster#48.

### Fixed

- SonarCloud now reports code coverage — added `relative_files = true` to
  `[tool.coverage.run]` so `coverage.xml` emits repo-relative paths that map to
  `sonar.sources=coherence` (absolute / `.venv` paths were dropped
  as unmappable). Mirrors the sibling `convertible` setup.

## [0.1.1] - 2026-05-26

### Changed

- **CI gates on the SonarCloud quality gate**
  ([issue #3](https://github.com/agentculture/coherence-cli/issues/3)) —
  added `sonar.qualitygate.wait=true` to `sonar-project.properties` so a failing
  gate fails the `test` job when `SONAR_TOKEN` is set. Token-less repos and fork
  PRs remain green (the scan step is guarded by `if: env.SONAR_TOKEN != ''`).

## [0.1.0] - 2026-05-26

### Added

- **Onboarded into the AgentCulture mesh** ([issue #1](https://github.com/agentculture/coherence-cli/issues/1)).
- **Agent-first CLI** cited from teken's (`afi-cli`) `python-cli` reference
  (`teken cli cite`) — verbs `whoami`, `learn`, `explain`, `overview`, `doctor`,
  and the `cli` noun group. Runtime is self-contained (`dependencies = []`);
  `teken>=0.8` is a dev dependency only. Passes the seven-bundle agent-first
  rubric (`teken cli doctor . --strict`). `doctor` checks the agent-identity
  invariants (prompt-file-present, backend-consistency, skills-present).
- **Mesh identity**: `culture.yaml` (`suffix: coherence-cli`,
  `backend: claude`) and the matching `CLAUDE.md` prompt file.
- **Canonical guildmaster skill kit** (11 skills) vendored under
  `.claude/skills/` (cite-don't-import): `agent-config`, `assign-to-workforce`,
  `cicd`, `communicate`, `doc-test-alignment`, `pypi-maintainer`, `run-tests`,
  `sonarclaude`, `spec-to-plan`, `think`, `version-bump`. Every `SKILL.md`
  carries `type: command` (load-bearing for the culture/claude backend);
  `cicd` / `communicate` consumer-identifying prose adapted, all script bodies
  verbatim. Provenance in `docs/skill-sources.md`. Three skills (`think`,
  `spec-to-plan`, `assign-to-workforce`) originate in `devague`, re-broadcast
  via guildmaster.
- **Build + deploy baseline**: `pyproject.toml` (hatchling), `tests/` (pytest,
  xdist, coverage), `.github/workflows/{tests,publish}.yml` (CI rubric/lint gate,
  PyPI Trusted Publishing), `.flake8`, `.markdownlint-cli2.yaml`,
  `sonar-project.properties`, and `.claude/skills.local.yaml.example`.

### Changed

### Fixed
