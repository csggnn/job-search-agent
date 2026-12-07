# CLAUDE.md

Guidance for Claude Code (claude.ai/code) working in this repository.

Descriptive architecture lives in [docs/architecture.md](docs/architecture.md) and
[docs/evals.md](docs/evals.md). This file holds the rules and invariants that constrain
changes. `docs/structurizr/workspace.dsl` lists every container, data store and external
system, and which of them accesses which.

## What this is

A job-search evaluation pipeline: given a job posting URL, it scrapes the ad, scores the
commute against the home address in `data/job_preferences.md`, scores fit against a
candidate's resume and preferences via an LLM-drafted regex rubric, and caches the result
in SQLite so the same URL is never re-evaluated for free.

## Rules

**The code is candidate-agnostic.** No resume, domain or role content may live in any
`.py` file. All personalization flows through `data/resume.md` and
`data/job_preferences.md`. `scoring_guidance` (the verbatim `## Scoring Notes` section) is
the mechanism that keeps domain-specific scoring logic out of code.

**The database is for usage; `data/evals/` is for eval.** `data/evaluations.db` records real
evaluations and grows on its own. The eval set is curated by hand and stays small enough to
hold verified ground truth. Eval code (`evals/*.py`) may import only the pure helpers from
`jobsearch.storage` (`normalize_url`, `rubric_content_hash`), never `get_*`, `save_*` or
`list_*`, which open the database. Nothing under `evals/` may read or write
`data/evaluations.db`, and the eval set must never be populated by sweeping it.

**Stored ads are data, not code.** `data/evals/ads/` holds verbatim scraped job-ad text. It
must never be inlined into a `.py` file.

**Keep the docs current.** When you change a file's behavior or logic, check whether
`README.md`, `docs/architecture.md` or `docs/evals.md` documents that behavior and update it
in the same change. The pipeline diagrams, cost tables and metric descriptions are meant to
stay accurate, not aspirational.

**Design against the system diagram.** Before designing a change, read
`docs/structurizr/workspace.dsl` and the omitted relationships listed under "System
overview" in `docs/architecture.md`. New behavior goes in the container that already owns
its concern. A design states each container, data store, external system or relationship
it adds or removes. A design that introduces an omitted relationship is confirmed with the
user before implementation.

**Keep the system diagram current.** When a change adds or removes a container, a data
store, an external system, or an access between any of them, update
`docs/structurizr/workspace.dsl` in the same change and run `scripts/export_diagram.sh`
to re-render `docs/structurizr/containers.png`. The `export-diagram` pre-commit hook does
this on commit. If the change affects a relationship listed in
`docs/architecture.md` as omitted, update that list too.

**Do not cite line numbers** in documentation or issues. Name the file and the function.

**OpenSpec artifact edits run the level check.** After writing or revising a file
under `openspec/changes/`, run `openspec instructions <artifact-id> --change <name> --json`
and test each statement against its `rules`. Report each statement that fails.
Note: this instruction replaces OpenSpec per-operation guidance in `openspec/config.yaml`,
which at the moment only supports `apply` and `archive`, not `propose` or `update`.

**A feature described under `openspec/changes/<name>/` is implemented with
`/openspec-apply-change <name>`.**

## Invariants

**Pre-selection makes one LLM call regardless of L.** `select_batch` must never be chunked.

**Every dropped ad is reported with the stage that dropped it**, whether listing or
evaluating.

**`jobsearch/preselection.py` opens no database and reads no files.** Rubric, resume,
preferences and `known_job_openings` are passed in. This is what keeps stage 1
unit-testable offline.

**`storage.rubric_content_hash(rubric)` must stay in sync with everything
`compatibility_score()` reads from the rubric.** If a new field is added to the rubric and
used in that prompt, it must be included in this hash, or saved evaluations will silently
go stale without being invalidated. Do not conflate this with the rubric cache, which
invalidates against `resume.md` and `job_preferences.md` file hashes.

**Eval ground truth is one value per step, never a `[lo, hi]` range.** The accepted margin
belongs to the harness (`--tolerance-*`), not the case data. `dataset.py`'s
`EXPECTED_TYPES` and `validate_expected` enforce this.

**Eval `criteria` labels use exact rubric criterion names.** Unknown names sort to
`stale_label` or `unlabeled` and are excluded from accuracy rather than scored.

**Every caller of the rubric composes the same `match_text()`** (title, location,
description). `evals/draft.py` must match `evals/run_evals.py` here, or drafted labels
disagree with the scored ones.

**Callers that must not trigger a live agentic recompile** use `load_rubric()` plus
`rubric_is_stale()` directly, not `load_or_compile_rubric()`. `evals/run_evals.py` resolves
one rubric per run; a mid-run recompile would score different cases against different
rubrics.

**Schema upgrades go through `_MIGRATIONS`** (`PRAGMA table_info` plus conditional
`ALTER TABLE ADD COLUMN`). Never destructive; existing rows survive. User-tracked fields
(`reviewed`, `application_status`, `status_reason`, `notes`) are preserved across
re-evaluation of the same URL.

**`combined_score` is computed by `ranking.rank_evaluations()` and never persisted.** It is
derived from `compatibility_score` and `commute_score` on every rank, so the modifier
constants can change with no cache to invalidate. Do not add a stored column for it.

**`ranking.propose()` excludes `application_status` `applied` and `discarded`**, and every
input row appears exactly once across `proposed` and `excluded`.

## Commands

The host machine has no Python deps installed. The app and its tests run inside the podman
compose container. Dev tools that read files as text run on the host from pre-commit's
isolated environments, which uv provides.

```
podman-compose up -d
podman-compose exec job-search python3 evaluate_job_post.py <job-url>
podman-compose exec job-search python3 evaluate_job_post.py <job-url> --force
podman-compose exec job-search python3 discover_jobs.py [--evaluate] [--limit N] [--no-preselect]
podman-compose exec job-search python3 scripts/check_setup.py
```

Tests use stdlib `unittest`.

```
podman-compose exec job-search python3 -m unittest discover -s tests/unit   # offline
podman-compose exec job-search python3 -m unittest discover -s tests/e2e    # needs keys
```

`.pre-commit-config.yaml` defines the text checks: whitespace, YAML, TOML and JSON, ruff
(configured in `pyproject.toml`), shellcheck, gitleaks, zizmor, and the `export-diagram`
hook. Install the hooks once per clone with `uvx pre-commit install`. Every file passes
`uvx pre-commit run --all-files`. The commit hooks report findings and leave files
unchanged. The ruff fixes and formatting run from the manual stage. To exclude one line
from a ruff rule, end it with `# noqa: <code>`, e.g. `# noqa: E501`.

```
uvx pre-commit run --all-files
uvx pre-commit run ruff-fix --hook-stage manual --files <file>
uvx pre-commit run ruff-format-fix --hook-stage manual --files <file>
```

In Claude Code, `.claude/hooks/ruff.sh` applies the ruff fixes and formatting to each
edited `.py` file and returns the findings ruff cannot fix.

CI (`.github/workflows/ci.yml`) runs the hooks except `export-diagram`, a gitleaks scan of the
checkout (the manual-stage `gitleaks-dir` hook) and the OpenSpec
checks, in the `check` job on pull requests and pushes to `master`. The `unit-tests` job
runs the unit suite in the container. `check` and `unit-tests` are required before merge. `package.json` pins the OpenSpec CLI. CI runs
`npx openspec validate --all --no-interactive` and checks that the files under `.claude/` and `.agents/`
match `openspec update` at the pinned version. The `.agents/skills/` files and the
`.claude/skills/openspec*` links to them are generated. Dependabot updates GitHub Actions, pre-commit hooks, pip and npm packages and
Docker base images weekly. `.github/workflows/openspec-regenerate.yml` regenerates the
OpenSpec files on a Dependabot bump. `.github/workflows/dependabot-automerge.yml` enables
auto-merge on a Dependabot pull request with a minor or patch update and disables it for
any other update.

Evals:

```
podman-compose exec job-search python3 evals/capture.py <url>
podman-compose exec job-search python3 evals/capture.py --list-cases
podman-compose exec job-search python3 evals/capture.py --re-extract --all
podman-compose exec job-search python3 evals/draft.py --all
podman-compose exec job-search python3 evals/run_evals.py --criteria-only
podman-compose exec job-search python3 evals/run_evals.py --no-commute
podman-compose exec job-search python3 evals/run_evals.py --verified-only
podman-compose exec job-search python3 evals/run_evals.py --compare
```

The read-only UI in `ui/` runs in its own `ui` container:

```
podman-compose exec ui python3 -m ui.browse_db --db data/evaluations.db   # http://localhost:8000
podman-compose exec ui python3 -m unittest discover -s tests/ui            # browser tests
```

UI changes can be checked in a browser through the Playwright MCP when it is registered.
Queries the UI does not cover use `sqlite3` directly against `data/evaluations.db`.
Marking a job reviewed, applied or discarded is a direct call to
`storage.update_review(url, ...)`, with no CLI wrapper yet.

## API keys

API keys live in `~/.config/job-search-agent/.env`, outside every checkout. The container
mounts that directory read-only at `/config`, and `config.py` loads `/config/.env`.
`.env.example` names every key in `config.API_KEYS`; a unit test enforces it.

## User data

```
data.example/   example user's data, committed: resume.md, job_preferences.md
data/           user data, gitignored as a whole
  resume.md, job_preferences.md
  evaluations.db, compatibility_rubric.json, search_queries.json
  evals/        cases.json, ads/, runs/
```

Every user data path derives from `config.DATA_DIR`. `config.EVALS_DATA_DIR` is
`DATA_DIR/evals`, and `evals/dataset.py` derives the eval set paths from it. No other
module names the directory.

No pipeline or eval command reads `data.example/`. A user creates `data/` with
`cp -r data.example data`. Every pipeline and eval entry point calls `config.require_data()`
after parsing arguments and before any other work, so a run without a resume or job
preferences fails before any API call or write. A new pipeline or eval entry point must do
the same. The UI in `ui/` reads neither file, makes no API call and writes nothing, and does
not call it. No message suggests copying template files into an existing `data/`: the user
restores the file or recreates `data/` from the template.

The example data must keep every section the code parses (`## Location`,
`## Home Address`, `## Scoring Notes`) filled in, with a geocodable home address and no
placeholder text. `DefaultDataTest` in `tests/unit/test_units.py` checks this against
`config.SAMPLE_DIR` and does not read `data/`.

Each checkout, a clone or a worktree, has its own `data/`. Keep personal data in one
checkout and run the example data in another. Running the example data in a checkout that
holds personal data writes the sample candidate's evaluations into the personal database.
The e2e tests write to `data/` and belong in a checkout holding the example data.

## Issue tracking

Issues are filed in Linear (team Csggnn) and mirrored to GitHub. Do not create GitHub
issues directly.
