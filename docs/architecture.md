# Architecture

The code is a `jobsearch/` package with three root CLI entrypoints, `evaluate_job_post.py`,
`discover_jobs.py` and `propose_jobs.py`, that parse arguments and delegate into it. A
read-only web UI over the evaluations database is a separate component in `ui/` (see
[Database UI](#database-ui)).

## System overview

![C4 container diagram](structurizr/containers.png)

The C4 container diagram shows two roles (job seeker, developer), three containers (job
search engine, eval harness, UI), four data stores (user profile, derived profile,
evaluations database, eval dataset) and the external systems each container calls.

The diagram omits these relationships because they do not exist:

- The eval harness neither reads nor writes the evaluations database.
- The UI calls no external system and reads neither profile store.
- The eval harness and the job search engine share the `jobsearch` package but do not
  call each other at runtime.

### Editing the diagram

| File | Content | Written by |
|------|---------|------------|
| `docs/structurizr/workspace.dsl` | Model: elements, relationships, styles (Structurizr DSL) | hand |
| `docs/structurizr/workspace.json` | Layout: element positions in the view | Structurizr, on save |
| `docs/structurizr/containers.png` | Rendered view embedded above | `scripts/export_diagram.sh` |

Structurizr local mode renders the workspace at http://localhost:8080:

```
podman run -it --rm --userns=keep-id --user "$(id -u):$(id -g)" -p 8080:8080 \
    -v ./docs/structurizr:/usr/local/structurizr:Z docker.io/structurizr/structurizr local
```

The `--userns` and `--user` flags let the container write to the mounted directory as the
host user. `validate` in place of `local` checks the DSL without starting a server.
`inspect` in place of `local` lists Structurizr's modelling recommendations.

Local mode reloads `workspace.dsl` on each page load. The view has no `autoLayout`.
Element positions are set by dragging in the diagram editor and saved to
`workspace.json`. Positions are keyed by element, so renaming an element in the DSL resets
its position. Local mode also writes a search index and logs to
`docs/structurizr/.structurizr/`, which is gitignored.

`scripts/export_diagram.sh` validates the DSL and renders the "Containers" view to
`containers.png`. It runs Structurizr and headless Chromium from the `ui` image in one
podman pod, with no host port, on a copy of the source files. Two runs on the same input
produce identical files.

The `export-diagram` pre-commit hook runs the script when `workspace.dsl` or
`workspace.json` is staged. An invalid DSL fails the commit. A re-rendered
`containers.png` also fails the commit; staging it and committing again passes. The hooks
are described under "Static analysis".

The "Diagram" workflow fails a pull request that changes `workspace.dsl` or
`workspace.json` without changing `containers.png`.

## Modules

| Module | Concern |
|--------|---------|
| `jobsearch/config.py` | Filesystem paths derived from `DATA_DIR` (`EVALS_DATA_DIR`) and `SAMPLE_DIR`, the user-data checks (`require_data`, `missing_data_message`, `empty_preferences_sections`), personalization-file access (`read_resume`, `read_job_preferences`, `file_hash`, `extract_section`), the `FULLY_REMOTE` sentinel, `API_KEYS`, lazy env access (`require_env`) so modules import without any keys, and `home_address()` which reads the `## Home Address` section of `job_preferences.md` or of a given preferences text. |
| `jobsearch/llm.py` | aisuite wrapper: one-shot JSON calls and a bounded agentic tool-call loop. |
| `jobsearch/storage.py` | SQLite persistence, URL normalization, cache-hash helpers. |
| `jobsearch/scrape.py` | Content acquisition for a URL: `public_posting_url`, `fetch_page_text`, `extract_post`, `validate_post`, `scrape_post`, `ScrapeError`. |
| `jobsearch/commute.py` | Office-address lookup and commute-time scoring via OpenRouteService. |
| `jobsearch/rubric.py` | The compatibility rubric: draft, reflect, cache, and regex application. |
| `jobsearch/evaluation.py` | Score a job against the rubric and commute; the `evaluate_job` orchestrator. |
| `jobsearch/discovery.py` | Derive queries, search Indeed and LinkedIn, surface or evaluate new URLs. |
| `jobsearch/preselection.py` | Cut the discovered job ads to the N worth evaluating. |
| `jobsearch/ranking.py` | Combine compatibility and commute into one score, order the saved evaluations, cut to the proposed shortlist. |

Fetch and extract are separate in `scrape.py` so a posting's raw page text can be saved
once and re-extracted later without re-fetching. `scrape_post` composes them for the live
path.

## Evaluating one posting

`jobsearch/evaluation.py:evaluate_job`:

```
evaluate_job(url)
  │
  ├─ URL already evaluated and rubric unchanged?  ──►  return the saved evaluation
  │
  └─ otherwise run the pipeline, then save the result:
       scrape_post              Tavily fetch, then extract title / company / location / description;
                                a caller holding these fields passes them as post=
       commute_score            geocode + route the office via OpenRouteService; skipped when remote.
                                A generic location (city, region, country) is first refined to
                                an office address via a Tavily search for company + location
       compatibility_score      regex-match the cached rubric, then judge an overall 0-100 score
       summarize_evaluation     one-line "works well / doesn't work" summary
       storage.save_evaluation  upsert into SQLite, keyed by the normalized URL
```

## LLM calls

All LLM calls go through `jobsearch/llm.py`'s `ask_json` and `ask_json_with_tools`
(aisuite). Both take a `model=` argument defaulting to `EXTRACTION_MODEL` (Anthropic
Haiku), which every pipeline stage uses except rubric compilation. `jobsearch/rubric.py`'s
draft and reflect calls pass `RUBRIC_MODEL` (Anthropic Sonnet): regex and criteria quality
justify a stronger model there, while the per-job hot path stays cheap.

`ask_json_with_tools` runs a bounded agentic loop (`max_iterations`) for the one caller
that needs it, rubric drafting.

Both functions disable Anthropic extended thinking (`_provider_kwargs`). aisuite's
response converter reads `content[0].text` and cannot parse a leading `ThinkingBlock`.

### Switching provider

The pipeline is configured for Anthropic models, but every call goes through aisuite, so
switching provider is a matter of changing the `provider:model` strings
(`EXTRACTION_MODEL`, `RUBRIC_MODEL`) in `jobsearch/llm.py` and setting that provider's key
in `~/.config/job-search-agent/.env` and adding its name to `config.API_KEYS` and
`.env.example`. `_provider_kwargs` is Anthropic-specific and would need its own branch for a
provider whose response converter has a similar quirk.

## Commands

| Entrypoint | Purpose |
|------------|---------|
| `discover_jobs.py` | Find, pre-select and optionally score new postings. `--help` lists every flag. |
| `evaluate_job_post.py <url>` | Score one posting directly, the manual path into the same pipeline. `--force` re-scrapes and re-scores, ignoring the cache. |
| `propose_jobs.py <n>` | Discover, pre-select and evaluate `3n` job ads, then print the top `n` over every saved evaluation and the top `n` over just this run's. `--no-discover` ranks the database as it stands, printing the overall shortlist only. |
| `scripts/recompile_rubric.py` | Force-rebuild the compatibility rubric, bypassing the file-hash cache. `--if-changed` respects it instead. |

Every flag has its own help string; the four commands above are the definitive list, kept
here only as pointers so it never needs to be transcribed and re-synced by hand. Test and
eval commands are in [evals.md](evals.md).

### Scoring one posting directly

The manual, single-URL path into the pipeline `discover_jobs.py` otherwise drives. Useful
to check one link, or to re-run a specific posting. Re-running the same URL is a database
read with no API calls, unless `--force` is passed:

```
$ python evaluate_job_post.py https://example-ats.com/acme/senior-backend-engineer

Evaluating Position: Senior Backend Engineer at Acme Robotics
Commute score: 41.5 min (2 days/week, Bahnhofstrasse 1, 8001 Zurich, Switzerland)
Compatibility score: 78/100
Works well: Backend-heavy role in robotics; Python and distributed systems match.
Does not work: Requires on-call rotation; team language is German.
Reviewed: no
Application status: new
```

### Listing without scoring

`discover_jobs.py` without `--evaluate` runs the same discovery and pre-selection, prints
the same `format_preselection()` report, and stops before spending anything on evaluation:

```
$ python discover_jobs.py --limit 3

3 job ad(s) selected for evaluation:

- Senior Backend Engineer at Acme Robotics (Zurich, Switzerland)
  https://example-ats.com/acme/senior-backend-engineer
  prescore 6: role match, python, hybrid
  why: strong skills match, hybrid schedule fits stated preferences
...

18 discovered -> 18 complete -> 16 fresh -> 14 distinct openings -> 11 not yet evaluated -> 3 selected (1 LLM call)

Run with --evaluate to score these (costs LLM, Tavily address-search and ORS calls per url).
```

`--no-preselect` skips pre-selection entirely (see [Pre-selection](#pre-selection)) and
prints the raw discovered list instead, in discovery order.

## The compatibility rubric

Compatibility is scored against a rubric, a set of weighted criteria, generated by an LLM
once per resume/preferences version rather than per job:

```
data/resume.md + data/job_preferences.md
        │  sha256 of both files vs the rubric's stored resume_hash / preferences_hash
        ▼
load_or_compile_rubric()   cheap check on every evaluate_job() call
        │  mismatch
        ▼
compile_rubric()  ->  draft_rubric()       agentic: proposes criteria, calls the
                                           test_regex tool to validate each pattern
                  ->  reflect_on_rubric()  one-shot critique and revision pass
        ▼
data/compatibility_rubric.json
    {resume_hash, preferences_hash, criteria[], scoring_guidance}
        │
        ▼
evaluate_rubric(rubric, match_text(job_title, location, description))
    pure regex, no LLM: each criterion gets matched (bool) and score
    (its signed weight in [-5, 5] if matched, 0 if not)
```

### Patterns match title, location and description

Patterns match against `match_text()`, which joins title, location and description, not the
description alone. A criterion's evidence is spread across all three: a role is stated in
the title, a city in the location. Matching the description alone reported those criteria
as unmatched regardless of pattern quality (measured: recall 0.68 to 0.86 on the eval set).

Every caller composes the same text. `evals/draft.py` must match `evals/run_evals.py` here
or drafted labels disagree with the scored ones. The drafting prompt in `rubric.py`
describes these three fields to the agent, so patterns are written for the phrasings each
field uses.

### Scoring guidance

`scoring_guidance` is the verbatim text of `job_preferences.md`'s `## Scoring Notes`
section, extracted by `config.extract_section()` and passed into the final LLM judgment
prompt unmodified. This keeps domain-specific scoring logic (for example, "this role only
counts if the company is in domain X") out of `.py` files and inside the user-owned
preferences file.

### Pinning a rubric

`load_or_compile_rubric()` is composed from `load_rubric()` (returns the cached rubric or
`None`, never compiles) and `rubric_is_stale(rubric)`. Callers that must not trigger a live
agentic recompile use those two directly. `evals/run_evals.py` resolves one rubric per run
and warns when it is stale, because a mid-run recompile would score different cases against
different rubrics. `compatibility_score(..., rubric=)` takes that pinned rubric and
defaults to the cached one when omitted.

## Discovery

`discover_jobs.py` finds new job ad URLs instead of requiring one to be pasted in:

- derives search phrases from `resume.md` and `job_preferences.md`, cached in
  `data/search_queries.json` and invalidated when either file changes;
- runs each phrase against Indeed and LinkedIn via
  [JobSpy](https://github.com/speedyapply/JobSpy);
- dedupes results against URLs already in `evaluations.db`;
- pre-selects the N job ads worth evaluating out of the L discovered;
- lists the result, or with `--evaluate` runs the selected N through `evaluate_job()`.

`discovery.discover_jobs()` owns the seams between the stages. It resolves the rubric once
before discovery, because `evaluate_job` loads the rubric per job and an unpinned recompile
mid-run would prescore against one rubric and score against another. It supplies
`known_job_openings` from `storage.list_evaluated_job_openings()` and prints
`format_preselection()`.

A selected job ad is evaluated on the title, company, location and description JobSpy
returned, so pre-selection and evaluation judge the same text. A job ad without a location
takes the location of the search that found it. Pre-selection drops a job ad with a blank
title, company, location or description as `incomplete`; with `--no-preselect`, evaluation
skips it and reports it.

`discover_jobs.py` and `propose_jobs.py` register the shared discovery flags
(`--max-results`, `--force`, `--debug`) through
`discovery.add_discovery_arguments(parser)`, so a new pipeline knob reaches both from one
edit. `--force` here recompiles the search queries; `evaluate_job_post.py --force` is
unrelated and re-runs one evaluation.

### Scraping a URL

`scrape_post()` serves the callers that hold only a URL: `evaluate_job_post.py` and
`evals/capture.py`.

LinkedIn's `/jobs/view/` page serves clients without a session either the posting or a
sign-in page with no description. `public_posting_url()` maps a LinkedIn URL naming a job
id (`/jobs/view/<id>`, `/jobs/view/<slug>-<id>`, or a `currentJobId` query parameter) to
LinkedIn's guest job-posting endpoint, which serves the posting. `fetch_page_text()`
fetches that address when there is one, and the URL itself otherwise.

`scrape_post()` raises `ScrapeError` for a page that cannot be extracted or holds no job
description. For the latter, the extraction prompt returns an empty description, which
`validate_post()` rejects.

## Pre-selection

`jobsearch/preselection.py` sits between discovery and evaluation. Discovery returns
roughly 100 job ads (4-10 query phrases multiplied by `--max-results`), and evaluating one
costs 3-5 LLM calls, up to one office-address search and up to 3 routing calls.
Pre-selection is the cut
between the two, made on the data JobSpy already returned:

```
DISCOVERY  ──►  PRE-SELECTION  ──►  EVALUATION
    L               N (10)             N
```

```
preselect(job_ads, n, rubric, resume, preferences, known_job_openings)
  │
  ├─ stage 1: deterministic, free, no LLM, any L
  │    drop_incomplete        a blank title, company, location or description, which
  │                           evaluation cannot score
  │    drop_stale             date_posted older than MAX_AGE_DAYS; a missing date is kept
  │    collapse_duplicates    one job opening = one normalized (company, title); the
  │                           survivor has a description, then the preferred url source
  │                           (own careers page > source board > re-poster)
  │    drop_already_evaluated the same job opening already has a saved evaluation
  │    prescore_job_ads       regex-apply the rubric to the untruncated ad; an annotation
  │                           for stage 2, never a filter
  │
  └─ stage 2: one LLM call, whatever L is
       every survivor is presented with an integer id, its fields, its prescore and an
       excerpt of its description; the reply names the N ids to evaluate, with a reason each

  => {"selected", "dropped", "stats"}; every input ad is in exactly one of the first two
```

### Invariants

**The LLM call count does not grow with L.** `select_batch` is one call and must never be
chunked.

**Every dropped ad is reported with the stage that dropped it**, whether the run is listing
or evaluating.

A reply naming out-of-range or repeated ids is policed the way `_validate_queries` polices
a query reply. A reply naming too few ids is backfilled by descending prescore, so the
stage returns up to N: exactly N once at least N ads survive stage 1, fewer only when stage
1 leaves fewer than N candidates to choose from.

The module opens no database and reads no files. Rubric, resume, preferences and
`known_job_openings` are passed in, which is what keeps stage 1 unit-testable offline in
`tests/unit/test_preselection.py`.

### What pre-selection deliberately does not filter

Location and work mode are not pre-selection filters. Remoteness reaches the score later
through the commute step, on a posting whose office and in-office days have been read from
the full ad rather than from JobSpy's `is_remote` flag.

`--no-preselect` skips the stage and its one LLM call, evaluating the first `--limit` job
ads in discovery order. That is the path the pipeline took before pre-selection existed, so
the two are comparable on one job ad set.

## Ranking

`jobsearch/ranking.py` turns the two stored axes into one number and cuts the saved
evaluations to the shortlist a person actually reads. `propose_jobs.py` drives it:

```
DISCOVERY  ──►  PRE-SELECTION  ──►  EVALUATION  ──►  RANKING
    L               3N              3N          top N of the whole DB
                                                + top N of this run
```

```
combined = clamp(round(compatibility_score + modifier), 0, 100)
modifier  = 15 * (1 - commute_score / 30)     # 0 -> +15, 30 -> 0, 60 -> -15, 80 -> -25
commute_score > 80  -> combined = 0           # strict cutoff
commute_score is None -> scored at 30, the modifier's zero point (commute_known: False)
```

Compatibility and commute are incommensurable (`compatibility_score` is 0-100, higher
better; `commute_score` is weighted minutes, lower better), so commute is a modifier on
compatibility, not a second sort key. The constants encode this candidate's commute
tolerance and should eventually move to `job_preferences.md`.

`rank_evaluations()` computes `combined_score` from `compatibility_score` and
`commute_score` on every call and it is never persisted, so a change to the constants needs
no cache invalidation.

`propose(evaluations, m)` ranks descending by `combined_score`, breaks ties on
`compatibility_score`, drops rows whose `application_status` is `applied` or `discarded`,
and returns the top `m` alongside an `excluded` list that accounts for every other row.
`propose_jobs.py` calls it twice per run, over `storage.list_evaluations()` (the whole
database) and over this run's evaluations, rendering each result under a heading via
`format_proposal(result, m, heading)`. `--no-discover` skips discovery and the second
call.

## Storage

SQLite, two tables:

- `evaluations`, one row per normalized URL
- `evaluation_criteria`, one row per rubric criterion per evaluation, replaced wholesale on
  every re-save

`normalize_url()` strips tracking params (`trk`, `utm_*`) and trailing slashes, so the same
posting under different tracking links dedupes to one row.

Schema upgrades go through `_MIGRATIONS` (`PRAGMA table_info` plus conditional `ALTER TABLE
ADD COLUMN`). They are never destructive; existing rows survive.

User-tracked fields (`reviewed`, `application_status`, `status_reason`, `notes`) are
preserved across re-evaluation of the same URL. Only pipeline-derived fields and
`evaluation_criteria` are overwritten.

`list_evaluations()` returns the ranking inputs (`compatibility_score`, `commute_score`,
`application_status`) and the display fields for every row, newest first, without the
rationale or per-criterion detail. `jobsearch/ranking.py` derives `combined_score` from
those inputs at rank time; it is not a stored column (see [Ranking](#ranking)).

### Querying the database

CLI wrappers cover evaluating, discovering and ranking jobs. The [Database UI](#database-ui)
lists, filters and shows saved jobs. Queries the UI does not cover use raw SQL. Review-status
updates have no dedicated command yet and use one Python call:

| Task | Command |
|------|---------|
| Browse, filter and sort saved jobs | `podman-compose exec ui python3 -m ui.browse_db --db data/evaluations.db`, then http://localhost:8000 |
| List the top-ranked saved jobs | `propose_jobs.py 5 --no-discover` (ranks the saved evaluations on the combined score without searching or evaluating) |
| Show everything saved for one job | `sqlite3 data/evaluations.db "SELECT * FROM evaluations WHERE url = '<url>';"` |
| Filter saved jobs | `sqlite3 data/evaluations.db "SELECT job_title, company FROM evaluations WHERE is_remote = 1 AND compatibility_score > 75;"` |
| Mark a job reviewed, applied or discarded | `storage.update_review(url, reviewed=True, application_status="applied", notes="...")` |

## Database UI

`ui/` holds a read-only Flask UI over one evaluations database: a list page (`/`) and a
detail page per job (`/job/<id>`).

```
ui/columns.py      the columns the UI reads, with labels; imports nothing
ui/browser.py      create_app(db_path), the only public name
ui/browse_db.py    entry point: python3 -m ui.browse_db --db PATH [--host HOST] [--port 8000]
ui/templates/      base.html (schema warning), list.html, detail.html, _fields.html
ui/Dockerfile      the ui image: Flask, Playwright, Chromium
```

**No pipeline imports.** No module in `ui/` imports from `jobsearch`. The UI shows stored
values only and computes no score, so it has no `combined_score`. The list's default order is
`compatibility_score` descending. The database path is a command-line argument, so the UI
never imports `config` and never loads the API keys. It does not call `config.require_data()`:
it reads neither the resume nor the job preferences.

**Read-only.** The connection uses SQLite's `mode=ro`, which rejects writes and does not
create a missing file. A missing file renders "no saved evaluations".

**Schema contract.** `ui/columns.py` lists the columns of `evaluations` and
`evaluation_criteria` the UI reads. On each request the UI intersects them with
`PRAGMA table_info`. The `SELECT` names only present columns, so added columns are never
read. A missing column hides its field, its filter and its sort, and every page names it in a
warning. The keys `evaluations.id` and `evaluation_criteria.evaluation_id` are mandatory: a
table without its key is treated as absent. `tests/unit/test_ui_contract.py` fails when
`storage._SCHEMA` lacks a column in `ui/columns.py`.

**Filters and sorting.** `status`, `reviewed`, `max_commute`, `sort` and `dir` are query
parameters, so each view is a URL. `max_commute` keeps rows at or below it, unknown commutes
and remote jobs. Values outside the allowed set are ignored.

**Container.** The `ui` compose service builds `ui/Dockerfile`, runs as a non-root user,
mounts the checkout read-only, does not mount the API key directory and publishes
`127.0.0.1:8000:8000`. `ui.browse_db` listens on `127.0.0.1` unless `--host` or `UI_HOST`
says otherwise; the service sets `UI_HOST=0.0.0.0` so the published port reaches it. The
pipeline image does not contain the UI's packages.

**Tests and CI.** `tests/ui/test_browser_ui.py` drives the UI with headless Chromium against
databases it builds from `ui/columns.py` under a temporary directory. It reads no user data.
`.github/workflows/ui-tests.yml` runs it on pull requests that change `ui/**`, `tests/ui/**`
or `docker-compose.yml`. The contract test runs in the `unit-tests` job of `ci.yml` on every
pull request.

## Static analysis

`.pre-commit-config.yaml` pins each hook by `rev`: pre-commit-hooks (whitespace, YAML,
TOML, JSON, large files), ruff (`ruff check --no-fix`, `ruff format --check`), shellcheck,
gitleaks and zizmor. The ruff fix entries (`ruff-fix`, `ruff-format-fix`) run in the manual
stage only. pre-commit installs each in its own environment, so the host needs uv and no
project dependencies. The local `export-diagram` hook runs `scripts/export_diagram.sh`.
pre-commit runs the hooks on the staged files; unstaged changes are stashed during the run.
`pyproject.toml` configures ruff. Size and complexity rules (`C901`, `PLR09xx`) are not
enabled.

The `check` job in `.github/workflows/ci.yml` runs every hook except `export-diagram` on all
files of each pull request and fails on any finding and on any file a hook would change.

`.claude/settings.json` registers `.claude/hooks/ruff.sh` as a Claude Code PostToolUse
hook for `Edit`, `Write` and `MultiEdit`. On a `.py` file inside the project it runs the
`ruff-check` and `ruff-format` hooks, then `ruff-check` again. Findings that remain go to
stderr with exit status 2, which Claude Code returns to Claude.

`.git-blame-ignore-revs` lists commits that only reformat code. `git blame` skips them after
`git config blame.ignoreRevsFile .git-blame-ignore-revs`.

## Files on disk

```
evaluate_job_post.py    CLI entrypoint: evaluate one posting by URL
discover_jobs.py        CLI entrypoint: find, pre-select and optionally score new postings
propose_jobs.py         CLI entrypoint: evaluate 3N job ads, propose the top N by combined score
jobsearch/              the package: scrape, commute, rubric, evaluation, discovery,
                        pre-selection, ranking, storage, LLM wrapper, config
ui/                     read-only web UI over the evaluations database, its own container
evals/                  the eval harness
tests/                  unit/ (offline), e2e/ (live, needs keys) and ui/ (browser, ui container)
scripts/                check_setup.py, recompile_rubric.py, export_diagram.sh
data.example/           example user's data, committed: the template for data/
data/                   user data, gitignored: personalization files, generated caches,
                        the evaluations database and the eval set
docs/                   architecture, evals; structurizr/ holds the C4 container diagram
.pre-commit-config.yaml lint, format, secret and workflow checks; re-renders the system diagram
.claude/                Claude Code project settings, skill links and the ruff hook
.agents/skills/         OpenSpec skills, generated by `openspec update`
pyproject.toml          ruff configuration
.git-blame-ignore-revs  reformat-only commits skipped by git blame
.env.example            template for ~/.config/job-search-agent/.env
```

| File | Written by | In git | Notes |
|------|-----------|--------|-------|
| `~/.config/job-search-agent/.env` | user | no | API keys; `.env.example` is the committed template |
| `data.example/resume.md` | maintainers | yes | fictional sample candidate, the template for `data/resume.md` |
| `data.example/job_preferences.md` | maintainers | yes | fictional sample candidate, the template for `data/job_preferences.md` |
| `data/resume.md` | user | no | created from `data.example/` |
| `data/job_preferences.md` | user | no | `## Location` lists the on-site search locations; `## Home Address` is the commute origin; `## Scoring Notes` is passed to the LLM verbatim |
| `data/compatibility_rubric.json` | `compile_rubric()` | no | regenerated when resume or preferences change |
| `data/search_queries.json` | `jobsearch/discovery.py` | no | cached search phrases |
| `data/evaluations.db` | `storage.save_evaluation()` | no | one row per URL plus per-criterion breakdown; real usage only, never eval runs |
| `data/evals/cases.json` | `capture.py` / `draft.py`, then hand-edited | no | ground truth; `"verified": false` until reviewed |
| `data/evals/ads/*.json` | `capture.py` | no | a posting's raw page text plus extracted fields, so a case outlives the posting |
| `data/evals/runs/*.json` | `run_evals.py` | no | one snapshot per run: metrics, rubric hash, model ids |

## API keys

API keys live in `~/.config/job-search-agent/.env`, shared by every checkout and worktree.
`docker-compose.yml` mounts that directory read-only at `/config`, and `config.py` loads
`/config/.env` at import. podman-compose creates the directory empty when it is missing; a
command that reads a missing key then fails in `config.require_env()`, and the error names
the key and the file. `config.API_KEYS` lists every key the pipeline and the SDKs it calls read.
`EnvExampleTest` in `tests/unit/test_units.py` checks that `.env.example` names each of them,
and `scripts/check_setup.py` reports each one that is unset.

## User data stays out of git

`.gitignore` lists `/data/`. Files in `data/` are never staged, and branch switches and
merges leave them unchanged.

## Cost and caching

Two independent cache layers. They invalidate against different things and should not be
conflated:

- **Rubric cache.** `load_or_compile_rubric()` invalidates the rubric against `resume.md`
  and `job_preferences.md` file hashes. The hash is whole-file, so any edit, including one
  to `## Scoring Notes` or `## Home Address`, triggers a recompile. `compile_rubric()` runs
  an agentic drafting loop plus a reflection pass and is the most expensive operation in
  the codebase.
- **Evaluation cache.** `storage.rubric_content_hash(rubric)` invalidates a saved job
  evaluation against the compiled rubric's `criteria` and `scoring_guidance`. A saved
  evaluation is reused when the same normalized URL is requested and that hash is
  unchanged, which is a pure SQLite read with no API cost. `--force` bypasses it.

`rubric_content_hash` must stay in sync with everything `compatibility_score()` reads from
the rubric. If a field is added to the rubric and used in that prompt, it has to be
included in the hash, or saved evaluations go stale without being invalidated.

Geocoding and routing use OpenRouteService, a free external API, not an LLM.

### Cost per discovery run

| Stage | Cost |
|-------|------|
| Search queries | 1 LLM call, cached until `resume.md` or `job_preferences.md` change |
| JobSpy search | No API spend. One extra HTTP request per LinkedIn result, for its description |
| Pre-selection stage 1 | Free: dates, url domains and regex, no LLM |
| Pre-selection stage 2 | Exactly 1 LLM call, whatever L is. `--no-preselect` skips it |
| Evaluation | Per selected job ad: 3-5 LLM calls, 1 Tavily search and extract when the ad names no street address, up to 3 routing calls |

Listing job ads without `--evaluate` costs one LLM call, pre-selection stage 2.
`--no-preselect` is the zero-call listing.

`propose_jobs.py <n>` costs one discovery run plus the evaluation of `3n` job ads, then
ranks for free. `--no-discover` ranks the existing database at zero cost.

Eval-run costs are in [evals.md](evals.md).
