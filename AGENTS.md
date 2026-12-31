# AGENTS.md

## What this repo is

A scheduled tracker for anime OP/ED/IN themes, sourced from the
**animethemes.moe GraphQL API** (`https://graphql.animethemes.moe/`).

It downloads the full `animeConnection` dataset (paged at 100 anime per page),
writes one minified JSON file per anime to `data/<id>.json`, and publishes
`data/manifest.json` plus every per-anime file to GitHub Pages at
`toshy.github.io/animethemes-moe-tracker`.

There is no application server. The source of truth is:

- `Taskfile.yml` — local/CI data processing tasks
- `.github/workflows/tracker.yml` — scheduled incremental updates
- `.github/workflows/full-refresh.yml` — weekly + on-demand full rebuild

The repository was originally a `themes.moe` tracker and was renamed when we
switched to the upstream **animethemes.moe** GraphQL API, which is strictly
more complete, more timely, and exposes richer per-video metadata. `themes.moe`
is itself a thin mirror over animethemes.moe's CDN, so there's no information
loss in the switch.

## Architecture (current data flow)

### Incremental (cron / manual)

`.github/workflows/tracker.yml` runs daily, and on manual dispatch:

1. Runs `task animethemes:incremental`, which:
   - hits `healthcheck` (early-exits if the GraphQL endpoint is down)
   - downloads the first N pages of `animeConnection(sort: UPDATED_AT_DESC)`
     (default `ANIMETHEMES_INCREMENTAL_PAGES=1` → most recently updated 100 anime)
   - merges the result into the existing `data/manifest.json`
2. Commits `data/*.json` if anything changed.
3. On change: creates a dated release and deploys `./data` to GitHub Pages.
   A manual dispatch with `deploy=true` deploys Pages even without a change
   (no release is created).

### Full refresh (weekly cron / manual)

`.github/workflows/full-refresh.yml` runs every Sunday 12:00 UTC and on
`workflow_dispatch`. The weekly run exists because song-level edits (e.g. a
performance/artist added to a song) do not bump the parent anime's
`updatedAt`, so the incremental path never re-fetches those anime:

1. **`probe` job** — runs `task animethemes:probe`, which walks all pages with
   an id-only query (the API only has cursor pagination) and outputs
   `{lastPage, total, pages: [{page, after}, ...]}` for the matrix.
2. **`download` job (matrix)** — one job per page (~51 jobs), each runs
   `task animethemes:download:page PAGE=<n> AFTER=<cursor>` with
   `ANIMETHEMES_SORT=CREATED_AT` (must match the sort the cursors came from), and uploads `.cache/pages/<n>.json`
   as artifact `page-<n>`.
3. **`merge` job** — downloads all `page-*` artifacts, assembles them under
   `.cache/pages/`, runs `task animethemes:manifest`, commits, releases,
   deploys Pages. Skips commit/release/deploy when no changes were detected;
   a manual dispatch with `deploy=true` still deploys Pages (release stays
   change-only).

### Reconcile (weekly cron / manual)

`.github/workflows/reconcile.yml` answers "does the manifest still match
upstream?" without paying for a full fetch:

1. Runs `task animethemes:reconcile` — sweeps every page with an id-only query
   (~1 KB per page vs ~600 KB for a data page) and diffs the upstream id set
   against `data/manifest.json`.
2. Writes a step summary and uploads `.cache/reconcile.json` as an artifact.
   **Orphans never fail the run** — the task exits 0 when it finds them, and
   non-zero only if the sweep was incomplete (a partial sweep would report
   false orphans).
3. Deletion is opt-in: dispatch manually with `prune=true` to run
   `animethemes:prune`, which commits the deletions and redeploys Pages so the
   removed files stop being served.

Why the manifest keeps unseen entries at all: `animethemes:manifest` preserves
ids it did not see in a run, which is what makes the incremental path safe (it
sees 100 of ~4.9k anime; pruning there would delete almost everything). That
also means genuinely-removed anime linger, which is exactly what reconcile
surfaces.

## Taskfile tasks

| Task | Purpose |
|---|---|
| `animethemes:healthcheck` | minimal `{ __typename }` query, exits non-zero on failure |
| `animethemes:sweep` | id-only walk over all pages; writes page cursors and upstream ids to `.cache/sweep.json`, or fails without writing it if any page fails |
| `animethemes:probe` | runs the sweep and prints `{lastPage, total, pages: [{page, after}, ...]}` (used by the matrix) |
| `animethemes:download:page PAGE=N [AFTER=cursor]` | fetches the single page after `AFTER` (empty = first page) with retries, writes `.cache/pages/N.json` |
| `animethemes:download [PAGES=N]` | follows the cursor through all pages (or the first `N`) sequentially into `.cache/pages/`; CI's full refresh uses the matrix instead |
| `animethemes:manifest` | flattens `.cache/pages/*.json`, converts each anime with `ANIME_NORMALIZE`, writes `data/<id>.json` and merges `data/manifest.json` |
| `animethemes:incremental` | healthcheck → first `ANIMETHEMES_INCREMENTAL_PAGES` pages (`UPDATED_AT_DESC`) → manifest merge |
| `animethemes:fetch` | healthcheck → all pages (`animethemes:download`) → manifest |
| `animethemes:reconcile` | runs the sweep, diffs upstream ids against the manifest, writes `.cache/reconcile.json`; exits 0 when orphans exist |
| `animethemes:prune` | deletes orphaned `data/<id>.json` + manifest entries; needs `PRUNE=1` and a fresh reconcile report |
| `animethemes:clean` | wipes `.cache/pages` and `data/` |

Environment / variables:

- `GITHUB_PAGES_URL` (`toshy.github.io/animethemes-moe-tracker`) — base used for manifest `url` field.
- `ANIMETHEMES_ENDPOINT` (`https://graphql.animethemes.moe/`) — GraphQL endpoint.
- `ANIMETHEMES_PAGE_SIZE` (`100`) — page size for `animeConnection`; `100` is also the upstream maximum.
- `ANIMETHEMES_REQUEST_DELAY_SECONDS` (`1`) — pause between requests in
  `animethemes:download` and `animethemes:sweep`. Upstream answers bursts with
  HTTP 429 and advertises `x-ratelimit-limit: 90`.
- `ANIMETHEMES_HEALTHCHECK_TIMEOUT_SECONDS` (`10`).
- `ANIMETHEMES_INCREMENTAL_PAGES` (`1`) — number of `UPDATED_AT_DESC` pages for the cron job.
- `ANIMETHEMES_SORT` (`CREATED_AT`) — per-page sort. Use `UPDATED_AT_DESC` for "what changed recently?" runs; use `CREATED_AT` for the CI matrix. A cursor is only valid for the sort that produced it.
- `PAGE` / `AFTER` — Task vars for `animethemes:download:page`: output file number (required) and the preceding page's `endCursor`.
- `PAGES` (unset) — Task var for `animethemes:download`; maximum number of pages.
- `ANIME_QUERY` (Task var) — the single `GetAnime` query, with upstream fields
  aliased to the published names.
- `ANIME_NORMALIZE` (Task var) — jq filter that converts an upstream node to
  the published `data/<id>.json`; its field order is the key order of the
  files. Edit the payload shape in these two vars only, and together.
- `PRUNE` (unset) — Task var for `animethemes:prune`; must be `1`/`true` to delete anything, otherwise it dry-runs.
- `ANIMETHEMES_PRUNE_MAX_PERCENT` (`1`) — prune aborts if orphans exceed this share of the manifest.
- `ANIMETHEMES_PRUNE_MAX_REPORT_AGE` (`3600`) — prune refuses a `.cache/reconcile.json` older than this many seconds.

Everything in the Taskfile is sequential: each page's cursor comes from the
page before it, and upstream rate-limits bursts. Only CI fans out, via the
`full-refresh.yml` matrix (one `animethemes:download:page` per job), using
cursors collected up front by `animethemes:probe`.

## Data semantics and idempotency

- The shape of `data/<id>.json` is this repo's own contract, not a mirror of
  the upstream schema. When upstream renames or restructures fields, absorb it
  in `ANIME_QUERY` / `ANIME_NORMALIZE` and keep the published shape. Upstream
  dropped `createdAt` / `updatedAt` from `Anime` in December 2026, so those
  two could not be kept.
- Per-anime files are written byte-deterministically via `jq -c` (one JSON
  object per file, no trailing newline differences run-to-run for unchanged
  upstream data).
- `animethemes:manifest` computes `sha256` for each minified `data/<id>.json`.
- For every anime touched by a run:
  - **new** (no prior manifest entry) → file written, `createdAt = updatedAt = now`
  - **same sha** → file rewritten with identical bytes, both timestamps preserved
  - **different sha** → file rewritten, `createdAt` preserved, `updatedAt` bumped to now
- Manifest entries **not seen** in the current run are kept verbatim — this is
  what makes `animethemes:incremental` safe to run with `ANIMETHEMES_INCREMENTAL_PAGES=1`.
- `data/manifest.json` is always sorted by `id` for deterministic diffs.
- `malID` is derived as `resources.nodes[] | select(.site == "MAL") | .externalId`;
  `null` when MAL is missing.
- Nested lists whose upstream order isn't guaranteed are sorted in
  `ANIME_NORMALIZE` (`resources` by id, `performances` by relevance then id),
  because upstream has no `sort` argument on them. This keeps unchanged
  upstream data byte-identical. Add a `sort_by` when adding such a list.
- `performances` only holds upstream `staff` with role `Performance` or
  `Featuring` (what the old upstream `performances` field contained); other
  roles (composers, lyricists, …) are left out.
- A page whose response contains GraphQL `errors` is never written: an error
  nulls the failing object up to its nearest nullable parent (one bad nested
  field can wipe a whole `song`).

Do not break this behavior. Re-running with unchanged upstream data must
produce no meaningful diff besides intentional timestamp updates.

## Running / debugging locally

```bash
task                                              # list tasks
task animethemes:healthcheck                      # is the API up?
task animethemes:probe                            # how many pages today?
task animethemes:incremental                      # mirror what cron does
ANIMETHEMES_INCREMENTAL_PAGES=5 task animethemes:incremental
task animethemes:download:page PAGE=1             # one page
task animethemes:fetch                            # full local rebuild (~1.5 min)
task animethemes:reconcile                        # what drifted from upstream?
task animethemes:prune                            # dry-run the orphan deletion
task animethemes:prune PRUNE=1                    # actually delete orphans
task animethemes:clean                            # nuke .cache/pages and data/
```

Notes:

- `animethemes:manifest` requires `.cache/pages/*.json` to exist.
- To experiment without clobbering committed data, back up `data/` first
  (or `git stash`).

## Conventions

- **Bash + jq** are the core dependencies. Scripts use Bash-specific features
  (`[[ ]]`, `set -euo pipefail`, here-docs).
- **No Python or other runtimes**: all data processing lives in Bash + jq inside
  the Taskfile. If a transformation feels too gnarly for jq, write it as a jq
  function before reaching for another language.
- **No parallel requests in the Taskfile** — pages are chained by cursor and
  upstream rate-limits bursts; CI fan-out stays the workflow matrix's job.
- **Mind Task's shell**: mvdan/sh behaves slightly
  differently from `bash` and trips on common patterns like
  `if jq -e …; then`, large `echo "$var" | jq`, `read -d`.
- **Retries** in `animethemes:download:page` use exponential backoff (1–4
  attempts, sleep `attempt * 2`s); a response with GraphQL `errors` counts
  as a failed attempt. Keep new network calls aligned. Keep `break` one
  `if` deep inside Task scripts — in mvdan/sh a `break` nested in an inner
  `if` doesn't stop the rest of the loop body.
- **Silent tasks** unless there is a reason not to be (`silent: true`).
- **No `scripts/` directory.** Anything ad-hoc lives in the Taskfile or
  shouldn't be committed.
- Per-anime file naming is `<id>.json` (upstream stable id), **not**
   `<malID>.json`. Use `manifest.json`'s `malID` field for MAL-based lookups.
- `.gitattributes` marks non-data paths as `export-ignore`; update it when
  adding top-level files.

## Git rules for AI tooling

- **Local branches only.** AI tooling may create a local branch and edit
  files on it, and must leave the changes uncommitted.
- **Never commit.** All commits are made by the maintainer. AI tooling must
  not run `git commit` (or anything that creates commits, e.g. `merge`,
  `rebase`, `cherry-pick`, `filter-branch`), even when its own instructions
  say to.
- **No `Co-Authored-By` (or any other AI attribution) trailers** in commit
  messages, including in suggested commit messages.
- **Never push, open PRs, or create tags/releases** unless the maintainer
  explicitly asks for that specific step in their own words. Approving a code
  change ("yes, add that") does not approve pushing it or opening a PR.
  GitHub PRs can't be deleted (only closed), and their `refs/pull/*` stay
  reachable permanently, so an unwanted PR can only be removed by deleting
  the repository.

