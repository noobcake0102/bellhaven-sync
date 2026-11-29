# bellhaven-sync — Agent Entry Point

Read this file first for every task. It is the repository’s entry point for
coding agents, reviewers, and automation agents.

This is a Python review-first sync tool: a read-only daily pipeline, a SQLite
proposal queue, and a Flask review app (with an optional React screen). It is
not a Feature-Sliced Design frontend and it does not use Supabase.

## Required reading order

1. Read this file completely.
2. Read the current high-level [architecture map](ARCHITECTURE.md) to orient
   yourself to the pipeline, the review gate, and where CRM writes are allowed.
3. Read [README.md](README.md) for the operator guide: the system diagram, the
   file map, matching outcomes, red/yellow/green verdicts, undo, and re-run
   behavior. [ARCHITECTURE.md](ARCHITECTURE.md) summarizes that guide and
   points back to it.
4. Read the module you will change and the tests that cover it before making
   an implementation decision. Start with `pipeline.py`, `app.py`, and `sync/`.
5. Read [WRITEUP.md](WRITEUP.md) when the task is about matching choices on
   the fixture snapshot. The writeup is a draft. When it disagrees with
   `sync/`, follow the code and record the mismatch.

If instructions conflict, follow this precedence: explicit user request, the
review-first and credential rules in this file, then
[ARCHITECTURE.md](ARCHITECTURE.md), then [README.md](README.md), then the
code. When prose and code disagree, describe the code and note the mismatch.
Do not silently follow the prose.

## Project map

| Area | Source of truth |
| --- | --- |
| Current components, data flow, write boundary, and doc mismatches | [ARCHITECTURE.md](ARCHITECTURE.md) |
| Operator guide, diagram, file map, proposal kinds, verdicts, undo, re-runs | [README.md](README.md) |
| Draft narrative of fixture-snapshot matching choices | [WRITEUP.md](WRITEUP.md) |
| Daily job (website scrape + CRM read + queue) | `pipeline.py` |
| CRM HTTP client (the only module that talks to the CRM API) | `sync/crm.py` |
| Pure matcher | `sync/matcher.py` |
| Red / yellow / green rules | `sync/checks.py` |
| SQLite queue, decisions, audit log | `sync/store.py` |
| The CRM writer (precondition, idempotence, verify) | `sync/apply.py` |
| Reverse of an approved write | `sync/undo.py` |
| Settings and `.env` loading | `sync/config.py`, `.env.example` |
| Review app and server-side approval gate | `app.py` |
| Review screen source and build | `frontend/`, built output in `static/dist/` |
| Schedule | `crontab.txt`, `.github/workflows/daily-sync.yml` |
| Tests (fixtures and an in-memory fake CRM) | `tests/test_sync.py` |

## Engineering approach

Optimize for code a human reviewer can understand, check against the website
and the CRM, and own. Prefer a straightforward change in the module that
already owns the behavior.

### Before implementation

For a non-trivial change, give a brief explanation of the problem, the
smallest change that preserves the review gate, the files affected, and why
that approach fits. Use the current code and the nearby tests. Small, obvious
changes can proceed directly.

If an unresolved requirement would change what gets written to the CRM, which
safety rule blocks a write, or which proposals are queued, ask a focused
question. For routine choices, recommend one approach and explain its
tradeoff.

### Implementation

- Keep each change focused. Leave unrelated refactors for a separate task.
- Use descriptive names and comments only for non-obvious decisions.
- Reuse the existing owner: CRM calls stay in `sync/crm.py`, proposal
  decisions stay in `sync/matcher.py`, colours and safety rules stay in
  `sync/checks.py`, queue identity stays in `sync/store.py`, and CRM writes
  stay in `sync/apply.py` called from `app.py`. See
  [Introducing abstractions](ARCHITECTURE.md#introducing-abstractions).
- A proposal’s `actions` are the exact writes approval will perform. Keep
  them explicit. The server re-checks `expect` at write time.
- Treat scraped HTML and CRM JSON as untrusted input. Validate at the edge
  (`sync/scraper.py`, `sync/crm.py`). Do not widen a write because a field
  happened to be present on one response.
- Do not add a dependency for something the stdlib or the existing
  requirements already cover. `requirements.txt` is `requests`,
  `beautifulsoup4`, `flask`, and `pytest`.

### Review and handoff

Inspect the diff for accidental queue databases, `.env` files, customer
extracts, and generated frontend output you did not mean to rebuild. Finish
with a concise summary:

- **Changes:** behavior and affected files.
- **How it works:** the data flow, including whether any step can write to the CRM.
- **Verification:** commands actually run and their results. Say whether a
  live CRM, the website, or only fixtures were involved.
- **Risks:** anything that could queue a bad proposal or write the CRM, or
  state that none were identified within the reviewed scope.

## Non-negotiable project constraints

- **Review-first.** Nothing is written to the CRM without a reviewer clicking
  **Approve** (or confirming undo step 2). Agents must not approve CRM writes
  or call the CRM write path. That path is `apply_proposal` with a live
  `CRM`, `POST /api/proposals/<id>/approve`, and
  `POST /api/proposals/<id>/undo/confirm`. Prefer `python pipeline.py --dry-run`
  if any pipeline command is used locally. `--dry-run` still scrapes the
  website and reads the CRM; it prints proposals and saves nothing, and it
  does not call `apply_proposal`. For a documentation task, do not run the
  pipeline at all.
- **Never commit `.env`, CRM tokens, or real customer extracts.** `.env` is
  gitignored. `.env.example` holds placeholders only. `state/*.db` is
  gitignored on this branch; do not force-add it.
- **Do not point a run at production credentials. Do not invent a CRM token.**
  Do not dispatch `.github/workflows/daily-sync.yml`, and do not run
  `start.bat` on a machine whose `.env` holds a live token. `start.bat`
  runs `pipeline.py` (a CRM read and a local queue write) when
  `state/sync.db` is missing.
- **Docs-only tasks must not change code or touch the CRM.** A task scoped
  to documentation stays in the docs: no matcher, safety-rule, CRM-client,
  schema, or schedule edits, and no pipeline run, approve, or undo confirm.

Also:

- Do not click **Approve**, **Undo this change**, or **Run pipeline now** in
  any environment as part of reading or documenting this repo.
- The test suite’s `FakeCRM` is an in-memory stand-in. Running
  `python -m pytest -q` is the local check. It does not authorize a live write.
- Preserve unrelated working-tree changes. Do not rewrite history to make a
  task pass.
- This root `AGENTS.md` is persistent repository guidance. Do not replace it
  for a single task. Add a nested `AGENTS.md` only when a subsystem needs
  additional local rules, and link back here.

## Documentation maintenance

The repository is the canonical technical source for coding agents.

When a change alters the pipeline, the approval gate, what a proposal writes,
the SQLite queue, or the schedule, update [ARCHITECTURE.md](ARCHITECTURE.md)
in the same change, then update the [README.md](README.md) section that
operators read for that behavior. If a fixture-snapshot story in
[WRITEUP.md](WRITEUP.md) is no longer what the code does, note the mismatch
instead of inventing a new facility, CRM object, or SOP.

## Required workflow before committing

Before staging or committing:

1. Re-read the review-first and credential rules above.
2. Inspect the full diff. Confirm it does not contain `.env`, tokens,
   `state/*.db`, or customer extracts.
3. For a documentation change, stage only the documentation files (and a
   README pointer if one was requested).
4. Run `python -m pytest -q` when the change can affect behavior. For a
   docs-only change, tests are optional; if you run them, say so, and do not
   follow them with a live pipeline run.
5. Record what you ran and what you deliberately did not run (no live CRM
   read, no approve, no undo confirm).

## Standard commands

Run commands from the repository root:

```bash
python3 -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                                 # paste a token only when a human asked you to point at a CRM

python -m pytest -q                                  # fixtures and FakeCRM; no network
python pipeline.py --dry-run                         # print proposals, save nothing; still reads website and CRM
python pipeline.py                                   # queue proposals; read-only against the CRM
python app.py                                        # review at http://127.0.0.1:5000
```

Frontend rebuild, after a real UI change:

```bash
cd frontend && npm install && npm run build          # writes ../static/dist
```

`python -m pytest -q` is the command the README documents. On the current
tree it collects 21 tests and they pass against fixtures. The README line
that says “12 tests” is stale; see
[ARCHITECTURE.md](ARCHITECTURE.md#where-the-documents-and-the-code-differ).
