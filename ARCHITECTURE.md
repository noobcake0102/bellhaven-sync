# bellhaven-sync Architecture

This is the current high-level technical map for bellhaven-sync. It orients
coding agents to the pieces, the data flow, and the CRM write boundary. It
summarizes the operator guide and points at it.

The system diagram, the file map, the matching table, the verdict table, undo,
and re-run behavior live in [README.md](README.md). Read that for the operator
view. This file does not replace it. When this file and the README disagree,
the mismatch is called out in
[Where the documents and the code differ](#where-the-documents-and-the-code-differ).
The code wins.

## System at a glance

bellhaven-sync keeps the CRM picture of **Bellhaven Senior Living** in line
with Bellhaven’s public website: which facilities exist, what they are called,
and which parent account owns them. The parent account is found at run time by
name (`OPERATOR_NAME` in `sync/config.py`), not by a hardcoded id.

```text
website ──scrape──┐
                  ├──► matcher ──► proposals (SQLite queue) ──► review app ──approve──► CRM API
CRM API ──read────┘                                                  └─reject──► remembered, never re-proposed
```

The daily pipeline (`pipeline.py`) scrapes the website, reads accounts and
contacts, and queues proposals. It does not call `apply_proposal`. CRM writes
happen only after a reviewer approves in `app.py`, or confirms undo step 2.
Both of those call `sync/apply.py`.

`sync/crm.py` is the only module that issues HTTP to the CRM. `sync/matcher.py`
is pure: lists in, proposals out. `sync/checks.py` scores every proposal
before the server will accept an approval.

## Application composition

Three runtimes share one queue file (`state/sync.db` unless `DB_PATH` is set):

| Piece | Role |
| --- | --- |
| `pipeline.py` | Daily job. Scrape, CRM read, match, `store.save_run`. `--dry-run` prints and returns before `save_run`. |
| `app.py` | Flask JSON API and the server-side approval gate. Serves the built screen from `static/dist`. Listens on port 5000 (Flask’s default host, `127.0.0.1`) with `debug=True`. |
| `frontend/` | Optional React source (Vite, Tailwind). `npm run build` writes `../static/dist`, which Flask already serves. Node is not required to review the queue. |
| `start.bat` | Windows double-click launcher. Creates `.venv`, installs requirements, runs `pipeline.py` when `state/sync.db` is missing, then starts `app.py`. |

`frontend/vite.config.ts` sets `base` to `/static/dist/` and proxies `/api` to
`http://127.0.0.1:5000` for Vite dev. The screen in `frontend/src/App.tsx`
loads `GET /api/state` and posts to the approve, reject, undo, reopen, and
`/api/run` routes.

The review screen shows the queue, decided items, clean matches, a Rules tab,
and an activity log. The Rules tab reads `FIELD_RULES` and `SAFETY_RULES` from
`sync/checks.py` via `/api/state`. The same file supplies the verdict the
server enforces, so the tab and the gate cannot drift apart.

## Runtime data flow and ownership

### Read path (daily pipeline)

1. `sync/scraper.py` crawls the public site and returns one dict per location,
   sorted by name. It follows the directory’s real “Next” link, also reads
   `/` and `/about`, and de-duplicates on the community URL slug. Looping
   until an empty page is wrong for this site: a page past the end repeats the
   last page.
2. `sync/crm.py` reads every page of `GET /accounts` and `GET /contacts`
   (`page` / `page_size`, stop on the reported total). Auth is
   `Authorization: Bearer <CRM_TOKEN>`. `CRM()` raises `CRMError` when
   `CRM_TOKEN` is empty.
3. `pipeline.py` aborts before matching when the scrape is empty or returns
   fewer than `MIN_SCRAPE_RATIO` (0.7) of the previous run’s location count.
   The message is `ABORT: scraped N locations...`.
4. `sync/matcher.py` `build_proposals` returns proposals and confident
   no-change matches. It expects exactly one parent account whose name starts
   with `Bellhaven Senior Living` and whose `parent_id` is empty. Any other
   count raises `RuntimeError`.
5. `sync/store.py` `save_run` inserts the run, upserts proposals by
   fingerprint, marks vanished pending rows `stale`, and replaces the
   `matches` table.

`--dry-run` stops after step 4. It still performs steps 1 and 2. It does not
write SQLite and it does not write the CRM.

`POST /api/run` and the screen button **Run pipeline now** call
`pipeline.run()` with no dry-run flag. That queues proposals. It is still
read-only against the CRM. Agents do not press it against a live token.

### Write path (review app only)

`sync/apply.py` `apply_proposal` is the only function that calls
`create_account` or `update_account`. Production callers are two routes in
`app.py`:

| Route | When it writes |
| --- | --- |
| `POST /api/proposals/<id>/approve` | After the verdict gate. Green proceeds. Yellow requires `confirm`. Red requires `override` and a reason of at least `MIN_OVERRIDE_REASON` (10) characters, which is audited as `override`. |
| `POST /api/proposals/<id>/undo/confirm` | After step 1 (`/undo/request`) stored a reason of at least `undo.MIN_REASON` (10) characters, and the body contains the word `UNDO` plus `ack`. |

Reject (`POST .../reject`), undo request, undo cancel, and reopen
(`POST .../reopen`) change SQLite and the audit log only.

Each write action is one of:

- `create` — `POST /accounts`. Before creating, the writer looks for an
  existing account at the same parent, state, and normalised street that is
  not already a duplicate or a CHOW record. A hit is reused.
- `patch` — `GET /accounts/<id>`, then `PATCH` only fields that differ.
  `note_append` is concatenated onto the current note when that text is not
  already present. `expect` is compared to the re-read account; a mismatch
  raises `Conflict` and nothing is written. After a patch, the account is
  read again and a value that did not stick raises `CRMError`.

`Conflict` moves the proposal to `conflict` (approve) or back to `applied`
with an `undo_conflict` audit (undo confirm). `CRMError` moves an approval to
`failed` (retryable) or audits `undo_failed` and leaves the undo request in
place.

Undo builds the reverse from the approval’s stored `result`
(`sync/undo.py`). Field values go back to the recorded `from`. An account the
approval created is set `Inactive` (the client has no delete). Notes are not
replaced with an old copy; a dated “Reversed” line is appended. Steps run in
reverse order through the same `apply_proposal` checks. `related` lists other
applied or undo-requested proposals that touch the same account ids, so a
reviewer can see a linked set.

### Identity and proposal kinds

A facility’s name and owner change; the building does not. Identity is the
normalised street address in the same state, with zip or city agreeing
(`same_place` in `sync/matcher.py`). Normalisation collapses suffix and
directional words (`1250 Northwest Franklin St` and `1250 NW Franklin Street`
match). A similar name at a different street is not a match. Accounts with no
physical street (blank or PO Box) can fall back to city + state plus a
near-identical name or the same phone. A real, different street is a veto.

Accounts already marked `duplicate_of_account` or `chow_current_account` are
excluded from matching (`is_retired`).

The billing check used by the matcher and again by the safety rules: open
billing means `lifetime_revenue > 0` and `outstanding_ar > 0`
(`has_open_billing`). An account with open billing is not re-parented and is
not deactivated. The old record stays, and `chow_current_account` points at
the current account.

| Kind | When the matcher emits it | Write stored on the proposal |
| --- | --- | --- |
| `CREATE` | Website location, no live account at that address | Create under the Bellhaven parent |
| `REPARENT` | Matched, wrong parent, no open billing | `parent_id` to Bellhaven, with revenue and AR in `expect` |
| `CHOW` | Matched, wrong parent, open billing | Create a new account; old account’s `chow_current_account` points at it; old parent and other fields stay |
| `RENAME` | Matched name differs from the website | `name`, previous name kept via `note_append` |
| `FIX_ADDRESS` | Street matches; zip and/or city differs | Those fields only. Street spelling is left as stored |
| `FIX_CARE_TYPE` | CRM `care_type` is not one of the website’s mapped offerings | `care_type` set to the first mapped offering |
| `REACTIVATE` | Matched account status is not `Active` | `status` = `Active` |
| `DUPLICATE` | Another live account at the same address, no open billing on the loser | Loser: `duplicate_of_account` to the survivor, `status` = `Inactive` |
| `CHOW_LINK` | Same address, and the record that must be preserved has open billing; also the “left the website, successor account already exists, open billing” case | `chow_current_account` only |
| `OFF_WEBSITE` | Under Bellhaven, not on the website, no successor at that address, status is not already `Needs Review` | `status` = `Needs Review` plus a note. Parent is unchanged |

While a `CHOW` is pending for the matched account, the matcher does not also emit `RENAME`, `FIX_ADDRESS`, `FIX_CARE_TYPE`, `REACTIVATE`, `DUPLICATE`, or `CHOW_LINK` for that building. Field fixes are skipped so the old record stays as it is. The duplicate pass says to wait: the next run sees the new account and can treat it as the survivor.

Survivor rank is a fixed tuple: already under Bellhaven, then open billing,
then phone, then administrator contact, then any revenue, then contact count,
then `Active`, then name similarity, then `account_id` as a stable tie-break.
`clear_winner` is false when the top two share the first six of those signals.
Confidence is `high` or `medium`. There is no `low` tier in the matcher.

Website care labels are mapped in `CARE_MAP` (`Memory Support` → `Memory Care`,
`Short-Term Rehabilitation & Nursing` → `Skilled Nursing`; Assisted Living and
Independent Living stay as written).

Phone and administrator are evidence and tie-breakers. Contacts are read and
never written; `sync/crm.py` has no contact write method. Phone is copied onto
a **newly created** account (`new_account_fields`). No proposal kind patches
phone on an existing account. See the mismatch note below.

The README matching table lists the kinds operators see first. The matcher
also emits `FIX_CARE_TYPE` and `REACTIVATE`, and `app.py` `KIND_LABELS`
includes both. Detail is in the mismatch section.

### Verdicts

`sync/checks.py` `evaluate` colours data points (street, city, state, zip,
name, care type, phone, administrator, parent, status) and then applies the
seven safety rules: `identity`, `second_signal`, `one_record`, `billing`,
`lookalike`, `source`, `reversible`. The verdict is the worst colour among
those safety rules. Field colours feed the rules. A red field by itself does
not set the verdict, because the red field is often the thing being fixed.

| Verdict | Server requirement |
| --- | --- |
| Green | Approve with an empty body |
| Yellow | `confirm: true` |
| Red | `override: true` and a reason of at least 10 characters |

The gate runs in `approve()` in `app.py` before `apply_proposal`. The browser
dialogs mirror it; they are not the control.

### Why a re-run does not duplicate a decision

`store.fingerprint` is the first 16 hex chars of SHA-1 over the proposal
`key`. The `proposals.fingerprint` column is UNIQUE.

`FINAL` statuses, which a later run will not queue again, are `applied`,
`rejected`, `reversed`, and `undo_requested`. Open rows (`pending`, `failed`)
keep their status and refresh evidence. `conflict` and `stale` refresh back
to `pending`. A `pending` row this run did not emit becomes `stale`.

Approved writes are supposed to remove the condition, so the next match no
longer emits that key. A reversed fingerprint stays final until
**Send back to review** (`/reopen`) sets `pending`. The next pipeline run can
then refresh it or mark it stale.

Create idempotence and the approval-time `expect` re-read (including revenue
and AR on a re-parent) are in `sync/apply.py`, matching README items 4 and 5.

## Introducing abstractions

Start with the smallest function in the module that already owns the
behavior. Add a module when it has its own boundary or its own tests. File
count is not a reason.

Keep these boundaries:

- HTTP to the CRM stays in `sync/crm.py`.
- Match decisions stay in `sync/matcher.py`, which does not import the client.
- Rule text and verdicts stay in `sync/checks.py`.
- Fingerprints, statuses, and the audit log stay in `sync/store.py`.
- Live creates and patches stay in `sync/apply.py`, called from `app.py`.
- Settings stay in `sync/config.py`.

Do not add a second CRM client, a second rules table, or a service wrapper
around `apply_proposal`. A new proposal kind belongs in the matcher, in
`KIND_LABELS` / `LOOK_AT` when the screen describes it, and in
`sync/checks.py` when a safety rule must treat it differently.

## Core data and workflow map

| Workflow | Primary flow | Detailed reference |
| --- | --- | --- |
| Daily sync | Scrape → CRM read → abort check → match → SQLite queue | `pipeline.py`, [README.md](README.md) diagram |
| Review and approve | `/api/state` → verdict → approve / reject | `app.py`, `sync/checks.py`, [README.md](README.md) “Red, yellow, green” |
| Undo | Request (reason, no CRM write) → confirm (`UNDO` + ack) → `apply_proposal` | `sync/undo.py`, `app.py`, [README.md](README.md) “Undoing an approved change” |
| Re-run safety | Fingerprint, `FINAL`, stale, conflict refresh, scrape ratio | `sync/store.py`, `pipeline.py`, [README.md](README.md) “Why re-runs are safe” |
| Schedule | Host crontab at 06:15 server time, or GitHub Actions `15 11 * * *` | `crontab.txt`, `.github/workflows/daily-sync.yml` |
| Fixture snapshot stories | Worked examples of the saved CRM extract | [WRITEUP.md](WRITEUP.md), `tests/test_sync.py`, `tests/fixtures/` |

The writeup names individual facilities from that snapshot (which buildings
became CHOW, which duplicate was red, which off-website rows had no
successor). Those names are fixture facts, not extra CRM objects. Do not add
facilities, parents, or SOPs that the matcher and the fixtures do not already
express. The billing rule in code is the open-billing predicate above.

## Data, schema, and environments

SQLite schema is created in `sync/store.py` (`runs`, `proposals`, `matches`,
`audit`). Proposal `evidence` and `actions` are JSON. `result` stores what an
approval actually wrote and is the input to undo. Status values used by the
code:

| Status | Meaning in `sync/store.py` |
| --- | --- |
| `pending` | Waiting for review |
| `applied` | Approved and written |
| `rejected` | Reviewer said no; fingerprint remembered |
| `failed` | Approved, CRM write errored; retryable; evidence can refresh |
| `conflict` | Approved, CRM no longer matched `expect`; next run returns it to `pending` |
| `stale` | A later run no longer emits this pending proposal |
| `undo_requested` | Step 1 filed; step 2 or cancel still required |
| `reversed` | Undo confirm wrote the reversal; reopen can send it back to `pending` |

Environment variables read by `sync/config.py` (a tiny `.env` loader;
real environment variables win):

| Variable | Role | Default in code |
| --- | --- | --- |
| `CRM_TOKEN` | Bearer token. Required before `CRM()` will run. | empty; `.env.example` says `paste-your-token-here` |
| `REVIEWER` | `decided_by` / audit actor | `reviewer` (example file says `Your Name`) |
| `DB_PATH` | SQLite file | `state/sync.db` |
| `SITE_BASE` | Website origin the scraper uses | the host string in `sync/config.py` |
| `API_BASE` | CRM API origin | `SITE_BASE + "/api/v1"` |

With no `.env`, `SITE_BASE` and `API_BASE` still have those defaults, and
`CRM()` still refuses to start without a token. Do not invent a token to
satisfy that check. Do not point `SITE_BASE` or `API_BASE` at a production
CRM for an agent run.

CRM reads and writes implemented in `sync/crm.py`:

- `GET /accounts`, `GET /contacts` (paged)
- `GET /accounts/<id>`
- `POST /accounts`
- `PATCH /accounts/<id>`

Account fields the matcher and writer actually use: `account_id`, `name`,
`parent_id`, `parent_name`, `billing_street`, `billing_city`,
`billing_state`, `billing_zip`, `care_type`, `phone`, `status`, `note`,
`lifetime_revenue`, `outstanding_ar`, `chow_current_account`,
`duplicate_of_account`. Contact fields actually used: `account_id`, `name`,
`is_active`. Status strings the writer sets: `Active`, `Inactive`,
`Needs Review`.

`.gitignore` ignores `.env`, `__pycache__/`, `.pytest_cache/`, `.venv/`,
`state/*.db`, and `frontend/node_modules/`. `state/.gitkeep` keeps the
directory. The GitHub workflow checks out a `sync-state` branch, runs the
pipeline with `secrets.CRM_TOKEN`, and force-adds `state/sync.db` so the
queue survives between hosted runs. That commit is the workflow’s job. An
agent working on `main` does not reproduce it and does not put a customer
database in git.

The workflow cron comment says `15 11 * * *` is 11:15 UTC, which it equates
to 06:15 US Eastern **standard** time. `crontab.txt` is 06:15 in the host’s
server clock, on the same machine as the review app so both share
`state/sync.db`. The workflow uses a concurrency group `bellhaven-sync` and
does not cancel an in-progress run. It runs `python -m pytest -q` and then
`python pipeline.py`. It never calls the review app.

## Delivery and quality boundaries

Local verification is `python -m pytest -q`. The header of
`tests/test_sync.py` states that the run needs no network: it uses
`tests/fixtures/` and `FakeCRM`. Tests that approve or undo call
`apply_proposal` on that fake, including through Flask’s test client with
`CRM` monkeypatched. That is the supported way to exercise the write path.

There is no separate CI workflow for pull requests. The only workflow is the
scheduled (and manually dispatchable) daily sync. Do not dispatch it to
“see if docs are fine.”

The review app is a local Flask process. This repo has no production WSGI
entry and no hosting config. Do not deploy it as part of a documentation
change.

Commands, confirmed against the README and the source:

```bash
python -m pytest -q
python pipeline.py --dry-run
python pipeline.py
python app.py
cd frontend && npm install && npm run build
```

## Where the documents and the code differ

These are the disagreements found while reading the README, the writeup, and
`sync/`. Later edits should close them on purpose, not by guessing.

1. **Test count.** The README says `python -m pytest -q` is “12 tests”.
   `tests/test_sync.py` defines 21 tests. A local `python -m pytest -q` on
   this tree reported `21 passed` using fixtures only. The README number was
   left unchanged in the documentation-only pass.
2. **Proposal kinds in the README table.** The README “How matching works”
   table lists `CREATE`, `REPARENT`, `CHOW`, `RENAME`, `FIX_ADDRESS`,
   `DUPLICATE`, `CHOW_LINK`, and `OFF_WEBSITE`. `sync/matcher.py` also emits
   `FIX_CARE_TYPE` and `REACTIVATE`. `app.py` labels both. The table is the
   operator summary; the matcher is the full set.
3. **Phone.** [WRITEUP.md](WRITEUP.md) says phone numbers are shown as
   evidence and not written. The phone field-check note in `sync/checks.py`
   says a differing phone is “not written”. Both are true for an existing
   account: no proposal patches `phone`. `new_account_fields` does copy
   `phone` onto accounts created for `CREATE` and `CHOW`. Contacts are not
   written.
4. **Street spelling.** The writeup says cosmetic street spellings are not
   rewritten. `FIX_ADDRESS` patches `billing_zip` and `billing_city` only.
   That part agrees.

Undo’s two steps, the server-side colour gate, the 70% scrape abort, the
fingerprint rule, the approval-time re-read, and create-time duplicate
detection agree between the README and the code cited above.

## Documentation ownership

Keep this file current when a change alters a major component, the CRM write
boundary, a proposal kind, the queue schema, or the schedule. In the same
change, update the operator section that owns the rule:

- Diagram, file map, matching table, verdicts, undo, re-runs:
  [README.md](README.md)
- Agent constraints and commands: [AGENTS.md](AGENTS.md)
- Fixture-snapshot narrative: [WRITEUP.md](WRITEUP.md)

Root [AGENTS.md](AGENTS.md) is the persistent entry point. It links here.
Add a nested `AGENTS.md` only for a subsystem with extra local rules, and
link back to the root file.
