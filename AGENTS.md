# The Morning Paper: walkthrough for Codex (and any other agent)

This file is the starting point. [CLAUDE.md](CLAUDE.md) has the same operational notes in shorter form; when the
two disagree, the code wins, then this file.

## 1. What the app is

A personal daily newspaper that runs on the owner's Mac. A Flask + SQLite app pulls news from RSS feeds, Google
News and a few web pages, keeps only recent stories, picks and summarises them, checks links, dates and maths,
and publishes one issue per day. The reader opens it at http://127.0.0.1:5055/ or through a small Mac app in the
Dock. The reader is not a developer: you run commands for them, they don't use Terminal.

## 2. Setup

Requirements: macOS, Python 3.11+, and [uv](https://docs.astral.sh/uv/) (preferred).

```bash
cd ~/Projects/morning-paper
uv sync --extra dev        # installs the app and test dependencies into .venv
```

Without uv:

```bash
python3 -m venv .venv && .venv/bin/pip install -e '.[dev]'
```

The database lives at `data/paper.db` (override with `MORNING_PAPER_DB`). It holds the profile, the plan,
every published issue, the notebook and run diagnostics. Don't delete it.

## 3. Run it

| What | Command |
| --- | --- |
| Start the server (foreground) | `uv run morning-paper` (port 5055, `--port` to change) |
| Start in the background / restart after Python changes | `lsof -ti tcp:5055 \| xargs kill; nohup uv run morning-paper > data-server.log 2>&1 &` |
| Make today's issue if there isn't one | `uv run morning-paper --generate` |
| Make a *new* issue for today (e.g. after a fix) | see below |
| Run tests | `uv run --extra dev pytest -q` |

Templates reload by themselves; Python changes need a server restart.

Regenerating today's issue (makes issue 2, 3, ... for the date; the home page shows the latest one; earlier
issues stay at `/edition/YYYY-MM-DD/<n>`):

```bash
uv run python -c "
from paper.db import DB; from paper.pipeline import run_pipeline; from paper.app import today_in
db = DB('data/paper.db'); print(run_pipeline(db, today_in(db.get_profile()['timezone']), new_issue=True))"
```

The UI also has a "make a fresh issue" action. A failed run never touches a published issue.

### The writer (the AI that picks and writes stories)

`paper/llm.py` uses Claude when it can: `ANTHROPIC_API_KEY` (or an `ant auth login` profile), otherwise a signed-in
`claude` CLI. If neither works, the paper still publishes using fixed rules (keyword scoring, newest first,
extractive briefs). So if Claude is unavailable, generation still works, just plainer. Edit my paper → Advanced
shows which writer is active. Model: `MORNING_PAPER_MODEL`.

## 4. The Mac (Dock) app

`mac/MorningPaper.swift` is a small WebKit window, built by `mac/build-app.sh --dock` into
`~/Applications/Morning Paper.app` and pinned to the Dock. On launch it starts the server if it isn't running,
POSTs `/generate` (only makes an issue if today has none) and shows the paper. Links to originals open in the
default browser. The project and uv paths are baked into Info.plist, so rebuild if either moves.

## 5. Where things live

```
paper/
  app.py        Flask routes and pages; CLI entry point (main)
  pipeline.py   fetch → filter & group → select → compose → validate → publish (the core)
  fetchers.py   RSS, Google News (+ link decoding), page link scraping, article extraction, Wikipedia, link checks
  planner.py    profile → plan of sections ("slots"); manual edits; proposals
  extras.py     non-article sections: tasks, weather, markets, prompts, Concept of the day
  maths.py      "Do the Maths" exercises, computed safely from formulas
  db.py         SQLite schema and queries
  llm.py        the writer (see above)
  seed.py       generic defaults; paper/seed_local.py (private, gitignored) overrides them
  templates/, static/styles.css   the UI
mac/            Dock app
tests/          offline tests; fetchers are stubbed, no network
```

### Curation and the recency rules (pipeline.py)

- Each section is a *slot* in the current plan (`db.current_plan()["slots"]`) with a `kind`, `sources`,
  `selection_rule`, `item_limit`, `freshness_hours`, `placement`, etc.
- `Run.fetch_slot` / `fetch_source` pull candidates from the slot's sources (with a fallback URL if one fails).
- `Run.keep_recent` enforces recency for News, Discover, Startup Story and Weekend Deep Dive:
  - keeps items published within the slot's `freshness_hours`, or `DEFAULT_FRESH_HOURS` (48) when unset;
  - links with no date (scraped listing pages) get their date from the article page (up to `MAX_DATE_LOOKUPS`);
  - anything still undated, older than the window, or dated more than 12 h in the future is dropped.
- `filter_group` drops trivia, merges duplicate coverage across sources and marks stories seen in the last 30 days.
- A section that comes back empty is retried once by `relaxed()`, which widens the window to
  `FALLBACK_FRESH_HOURS` (168 = one week). If it's still empty, `check_rules` lists it as "Missing today" on the
  page. Never drop a section silently.
- Startup Story (`case_study`) rotates through business types and pulls from Starter Story topic pages plus its
  latest-stories page; it never repeats a business from the last 60 days. Do the Maths uses that business (or the
  Concept of the day company if there's no Startup Story).

### Config

- Per-section settings live in the plan in the database. Change them through the UI (Edit my paper), or in code with
  `db.save_plan(slots, note, "manual", db.get_profile())` on a copy of the current slots.
- `paper/seed_local.py` is the reader's own starting profile and plan. `uv run morning-paper --apply-local` pushes it
  into the database, but note it **replaces the profile**; to change one section, edit that slot via `save_plan`
  instead.
- Env vars: `PORT`, `MORNING_PAPER_DB`, `MORNING_PAPER_MODEL`, `ANTHROPIC_API_KEY`, `MORNING_PAPER_WORKERS` (default 4).

## 6. Checking a run

Every run stores diagnostics: sources fetched (status, counts, errors), steps, and warnings. See Edit my paper →
Advanced, or in Python: `DB('data/paper.db').list_runs(1)[0]["diagnostics"]`. The server log is `data-server.log`.

Quick way to see what's in today's issue and how old each item is:

```bash
uv run python -c "
from paper.db import DB; from paper.app import today_in
db = DB('data/paper.db'); ed = db.latest_edition_for(today_in(db.get_profile()['timezone']))
[print(s['id'], it.get('published_at'), (it.get('headline') or '')[:70]) for s in ed['content']['sections'] for it in s['items']]"
```

## 7. Common fixes

| Symptom | Likely cause / fix |
| --- | --- |
| Page won't load | Server not running: start it in the background (section 3). Port busy: kill what's on 5055. |
| Code change has no effect | Restart the server. |
| Old stories in the paper | Check the slot's `freshness_hours` and `keep_recent`; check the source's dates in diagnostics. |
| A section shows "Missing today" | Its sources had nothing recent even with a week's window, or a source broke. Look at that slot's source records in diagnostics; fix the URL or add a source. |
| A source fails (HTTP 403/429/503) | Publishers block bots or rate-limit. Add a `fallback_method`/`fallback_url`, or swap to RSS/Google News. |
| Briefs look plain, picks look random | No writer available (rule-based mode). Check Advanced → writer. |
| Dock app opens a blank window | Server failed to start; run `uv run morning-paper` by hand to see the error. Moved the project or uv? Rebuild with `mac/build-app.sh --dock`. |
| Tests fail after a change | `uv run --extra dev pytest -q`; tests are offline and use `tests/plan_fixture.py`. |

## 8. Rules from the owner (follow these)

- **Keep the UI simple.** Don't add features, settings or clutter that weren't asked for, and don't redesign pages
  when fixing the pipeline.
- **The repo is private, and personal data stays out of git.** Never commit `data/`, `*.db`, logs, `.env`,
  `paper/seed_local.py` or `paper/seed_edition.py` (all gitignored). Run `git ls-files` before pushing.
- Don't write the reader's interests, goals, sources or targets into code, prompts, tests or docs. Prompts read
  them from the profile at run time; tests use the neutral `tests/plan_fixture.py`.
- The README screenshot uses made-up stories; keep it that way.
- Behaviour to preserve: one issue per date unless a fresh one is asked for; failed runs never touch a published
  issue; every scheduled section appears or is listed as missing; links to originals open in a new tab.
- Run the app for the reader; they don't use Terminal. After a fix, regenerate today's issue so they can see it.
- Commit with clear messages; add or update a test for every pipeline change.
