# Docs realignment — Local Prospect Engine

**Date:** 2026-09-26 · **Branch:** `docs/local-prospect-engine-tickets` · **Status:** done 2026-09-26 — docs realigned, committed
**Scope:** docs only — no application code. The specs now disagree with decisions taken in session; this
brings them back into line and re-slices the tickets that moved.

---

## Decisions taken this session

These were open (or decided differently) in the docs. Recorded here so the next session plans against them.

| # | Decision | Replaces |
|---|---|---|
| D1 | **Deterministic weekly pipeline**, LLM only at `resolve_owner` and `classify_rollup` | architecture → *Recommended approach* ("a Claude Agent SDK loop calls five generic MCP tools") |
| D2 | **Agent SDK used for the two judgment nodes + manifest authoring**, not run-time orchestration | CLAUDE.md stack line |
| D3 | **Manifest-authoring agent is in the MVP** — proposes a DRAFT `vertical_manifest` row, founder activates | new scope, not in T1–T10 |
| D4 | **Our service owns cadence schedule; HubSpot owns outcomes.** Tasks remain the human surface | architecture → *Cadence stays HubSpot's*; "task state is not mirrored into Supabase" |
| D5 | **Done signal = Task complete OR matching activity logged after task creation** (ties break toward done) | new — no rule existed |
| D6 | **`app/cadence/` becomes its own slice** (state machine · scheduling · outcome sync · adoption). T9 narrows to write-gate + Company/Contact create | CLAUDE.md architecture map; T9 scope |
| D7 | **Vertical #1 = Freight & 3PL** | PRD §9 open question ("Founder's call") |
| D8 | **Spike 1 runs as specified; T1/T2/T3 built alongside.** After it ends, surviving prospects of the 22 are **adopted** into the cadence machine | ticket doc → *The Spike 1 fork* |
| D9 | **No budget ceiling — measure first**, with a hard circuit breaker of 500 Places calls/run. Cost instrumentation moves to T1 | PRD "Budget: none stated"; architecture open question |
| D10 | **Qualification runs before verification** — spend nothing until the free filters have run | new — pipeline ordering |
| D11 | **Hosted Supabase, two free projects (dev + prod). Local first, small VPS later.** Compose drops its Postgres service; scheduling stays external | undecided |
| D12 | **Draft manifests reviewed via CLI** (`propose` / `show` / `activate --accept-terms`); `activate` is where terms-of-use is recorded | undecided |
| D13 | **GATE-A left as-is** — the `$999 assessment` pipeline is not created; T10 reports M3 as *not configured*, never as `0` | ticket doc → *Gates & open decisions* |
| D14 | **Review surface stays the HubSpot list view**, revisited if it hurts | unchanged — confirmed |

**Evidence gathered:** SPIKE-3 is answered — portal 244766495 offers seats `core`, `sales-starter`,
`service-starter`, `view-only`; no professional seat, so **no sequences**, and Starter workflows are capped
(~10 actions, one workflow per trigger, no branching). This is what forced D4. FMCSA QCMobile is free, keyed,
and public domain (CC PDM 1.0); it is a **lookup** API, not a search API — geography comes from the bulk
Company Census File.

---

## Tasks

### 1. `CLAUDE.md`
- [x] Stack line: Agent SDK scoped to judgment nodes + manifest authoring, not run-time orchestration (D1, D2)
- [x] Replace the *"cadence is HubSpot's"* ground rule with the schedule/outcome split (D4) and the done-signal rule (D5)
- [x] Architecture map: add `app/cadence/`; restate `app/tools/` as pipeline stages; narrow `promotion/` (D6)
- [x] Note hosted Supabase, dev/prod projects, local-then-VPS, external scheduling (D11)
- [x] Keep the "deliberately left out" list intact — Redis, Langfuse, Celery, frontend, auth, RLS all still out

### 2. `docs/local-prospect-engine.architecture.md`
- [x] Rewrite *Recommended approach* for the deterministic pipeline (D1, D10), keeping the manifest abstraction
- [x] Rewrite *Cadence stays HubSpot's* → the split (D4), with the Starter-tier evidence as the reason
- [x] Record **SPIKE-3 as answered** with the seat-list evidence; state the consequence
- [x] Widen **SPIKE-2** to test headcount as well as named principal — FMCSA's power-unit/driver fields describe carriers, not brokers, so a non-asset brokerage shows near-zero regardless of office size; expect the headcount half to fail
- [x] Rewrite the FMCSA contract: bulk census file for geography, QCMobile for per-record detail
- [x] Close settled open questions: Redis (out), terms-of-use (recorded at manifest `activate`, D12), Places cost (circuit breaker not ceiling, D9)
- [x] Add the new open question raised by D3: who owns manifest quality review beyond terms-of-use

### 3. `docs/tickets/local-prospect-engine.md`
- [x] Assumptions table → decisions table; A1/A2 resolved by D8/D7
- [x] **T1** — add per-run cost instrumentation; drop Postgres from compose; point at hosted Supabase (D9, D11)
- [x] **T2** — add draft lifecycle (DRAFT → ACTIVE), write path, and the CLI (D12); keep the no-`if vertical ==` test and the terms-of-use activation gate
- [x] **T5** — rescope: pipeline stages, not an agent loop; census-file-first FMCSA adapter (D1)
- [x] **T6** — ordering after qualification; 500-call circuit breaker replaces the unstated budget (D9, D10)
- [x] **NEW ticket** — manifest-authoring agent slice (D3)
- [x] **NEW ticket** — `app/cadence/` slice: state machine, scheduling, outcome sync (D6); depends only on T1 + T3
- [x] **T9** — narrow to write-gate + Company/Contact create; note the gate governs prospect field writes, not task creation
- [x] **T10** — M3 renders *not configured*, never `0` (D13)
- [x] **T-ALT1** — rescope as post-Spike-1 **adoption**: adopted candidates carry honest provenance (`retrieval_method = "manual_hubspot_entry"`, source = HubSpot record URL, `retrieved_at` = record create date); cycle position reconstructed from logged activity, not reset (D8)
- [x] Redraw the dependency graph and the wave table for the new slices

### 4. Ship
- [x] Re-read all three files together for internal consistency
- [x] Commit per `.claude/references/conventions.md` — conventional tag, no AI attribution

---

## Deferred / still open

- **FMCSA webkey** — free, ~2 min; not needed if SPIKE-2 runs against the census file
- **Google Places key** — needs a GCP project with billing; not needed until T6 (fixtures until then)
- **Places pricing** — verify actual per-call cost when planning T6; the ~$20–30/month estimate is unverified
- **Who rewrites the opener** (E16) — blocks the email leg, not any ticket; nothing sends until Spike 4
- **PRD §9 questions left untouched** — conversation-target conflict, niche-selection framing, whether the
  $999 offer converts, sending domain, compliance posture, dormant network, door-to-conversation rate

---

## Review

**What worked.** Checking the HubSpot portal directly answered SPIKE-3 in one read-only call instead of the
budgeted hour — and the answer (Starter, no sequences) reversed an architecture decision before any code was
written against it. Cheap evidence beat a planned spike.

**What we added mid-pass.** Two files were not on the original list and turned out to contradict the
decisions outright: `.claude/references/hubspot-integration.md` (said "the cadence is HubSpot's") and
`.claude/references/adding-a-vertical.md` (said "the agent loop calls five generic tools"). Both are
on-demand context a future session loads by name, so stale text there is worse than stale text in a spec.
Two PRD §9 open questions were also marked decided. Lesson: when reversing a decision, grep the whole AI
layer for the phrase, not just the spec that owns it.

**What to improve.** The ticket file needed a wholesale rewrite rather than edits, because the wave order,
dependency graph and ticket numbering all moved together. Re-slicing is cheap while nothing is built; it
would not have been cheap two waves in. Worth re-running `/rules-check-drift` once `app/` actually exists.

**Still unresolved and deliberately so.** Who reviews manifest *quality* beyond terms of use (T12 can propose
a plausible-but-wrong source — E10 all over again); Google Places terms and real pricing; whether to keep
Langfuse. All recorded in the architecture doc's open questions rather than guessed at.

---

# T1 — Project scaffold, core infrastructure, provenance primitive

**Date:** 2026-09-26 · **Branch:** `docs/local-prospect-engine-tickets` · **Status:** done — all gates green
**Plan:** `.claude/plans/t1-scaffold-core-provenance.md` · **Report:** `.claude/reports/t1-scaffold-core-provenance-report.md`

## Tasks

- [x] `pyproject.toml` + `.python-version` — uv project, ruff · MyPy strict · Pyright strict · pytest
- [x] `app/shared/provenance.py` — `ProvenancedValue[T]`, `RetrievalMethod`, `is_promotable()`
- [x] `app/core/config.py` — pydantic-settings, strict 12-factor, required fields undefaulted
- [x] `app/core/logging.py` — structlog JSON, correlation id, typed (no `Any`)
- [x] `app/core/exceptions.py` — `LocalProspectEngineError` + three derivations
- [x] `app/core/database.py` — async engine/session, `DeclarativeBase`, lazily built
- [x] `app/core/cost.py` — `RunCost`, `BillableKind`, `check_cap`
- [x] `app/core/middleware.py` + `app/core/dependencies.py`
- [x] `app/main.py` — lifespan, middleware, centralized handlers, `GET /health`
- [x] `alembic/` async `env.py` + `0001_baseline` (no domain tables)
- [x] `docker-compose.yml` (app only) + `Dockerfile` + `.env.example`
- [x] Tests: config · logging · cost · provenance · health · structure — 68 passing
- [x] Full validation: ruff, ruff format, mypy, pyright, pytest — all green, zero suppressions

## Review

**What worked.** Building the toolchain first and proving it green on an empty project caught the
one configuration error that would otherwise have surfaced as ~50 bogus type errors at the end:
pyright was resolving against the system interpreter rather than `.venv`, so every third-party
import read as unknown. Five minutes at Phase 1; an afternoon at Phase 5.

**Where the plan met reality.** Two of its prescriptions needed checking rather than copying, and
both were checked empirically before writing code:

- `Settings.model_validate({})` **does** load the environment (verified), so the plan's
  suppression-free workaround is correct — worth confirming, since `model_validate` bypasses
  `__init__` and it was not obvious that pydantic-settings' sources still run.
- `extra="forbid"` does **not** reject unknown *process* env vars — only unknown keys in `.env`.
  AC3's "fails loudly on an unknown one" holds for the surface a person actually edits. The test
  and `.env.example` now say precisely that instead of implying more.

**What to improve.** The plan's `Any` guard was specified as a grep for `: Any` / `-> Any`; it
fired on this project's own docstrings, which discuss the rule. Parsing the AST is barely more code
and has no false positives. Worth being the default for "assert an absence" tests — a guard that
cries wolf gets muted, which is worse than not having it.

**Left undone, and why.** The Alembic round-trip was validated against a throwaway local Postgres
container rather than Supabase: assumption #1 of the plan (a reachable Supabase project) is still
unmet. The tooling is proven; the dev and prod projects still need creating before T2.

---

## PR #2 review findings — deferred

Fixed in the review-fix pass: #1 (shallow `frozen`), #3 (handler wiring untested), #5 (engine globals
not reset). Full review: `.claude/code-reviews/pr-2-review.md`. The rest are real but deliberately not
in that PR — logged here rather than as GitHub issues, matching how this file already tracks deferred work.

- [ ] **#2 · `source_url` has no URL-shape validation** (`app/shared/provenance.py`). `"n/a"` passes the
      gate. The T1 plan's IMPORTS line named `HttpUrl`; bare `str` was chosen without recording why.
      **Do before T5** — that is the first ticket writing real sourced URLs.
- [ ] **#4 · 422 responses carry no field-level detail** (`app/main.py`). `backend-api-best-practices.md`
      requires it. Every future route inherits the current generic message. **Do before T10** adds the
      first endpoint taking a request body.
- [ ] **#6 · `RunCost.record()` and `check_cap()` are decoupled**, so nothing structurally prevents
      spending without counting. Consider `guard_and_record(...)`. **Do before T6** copies the pattern.
- [ ] **#7 · the `Any` guard misses `cast(Any, ...)` and string annotations**
      (`tests/test_structure.py`). It is the only backstop, since deviation #10 declines mypy's
      `disallow_any_explicit`. Low risk; extend the AST walk when convenient.
- [x] **#8 · `os.environ.setdefault("DATABASE_URL", ...)`** in `tests/conftest.py` won't override an
      exported value, so a developer with a real hosted URL could run tests against real infrastructure.
      ~~Do before T4~~ — **done in the Wave 2 prep pass below**: forking into worktrees copies `.env`
      into each one, which turned this from theoretical into live a ticket early.

---

## D15 — Supabase connection: session pooler, not direct (2026-09-27)

| # | Decision | Replaces |
|---|---|---|
| D15 | **Connect via the pooler in SESSION mode** (`aws-<n>-<region>.pooler.supabase.com:5432`, user `postgres.<project-ref>`). Transaction mode (6543) stays out. | T1 plan assumption #2, "direct connection (5432), not the pooler" |

**Why it changed.** Not a preference — the direct host is unreachable. `db.<ref>.supabase.co` has an AAAA
record and no A record: Supabase made direct connections IPv6-only for projects created after early 2024,
with IPv4 sold as an add-on. On a network without IPv6 it fails at DNS with
`socket.gaierror: nodename nor servname provided`, which looks like a typo and is not one.

**Why session mode specifically.** The original decision existed to protect asyncpg's prepared statements
from PgBouncer. Session mode holds one dedicated server connection for the life of the client session, so
prepared statements survive — the property is preserved, only the hostname and username change. Transaction
mode (6543) is the one that breaks them, and that warning stands unchanged.

**Cost of the change:** documentation only. No application code moved; session mode needs no
`statement_cache_size` workaround.

**Recorded in:** `.env.example`, `app/core/config.py`, `alembic/env.py`, and the T1 plan's AMENDMENTS.

---

# Wave 2 prep — make the repo safe to fork (2026-09-27)

**Branches:** `docs/d15-supabase-session-pooler` (D15 — PR #3, `effd0e2`) · `chore/wave-2-prep`
(the guards — PR #4, `8c2d84b`) · **Status:** done — both merged 2026-09-27, B2 closed 2026-10-01
**Why now:** Wave 2 is T2 ∥ T3 in two worktrees. T1 left four things that fail *identically in both
branches*, which is the worst shape for a merge — each branch fixes them differently and the conflict is
in the fix, not the feature. Cheaper to fix once on the trunk than twice in parallel.

## Tasks

- [x] **B1 · the structure test encoded a snapshot, not its intent.** `test_slices_are_not_scaffolded_
      ahead_of_their_tickets` asserted `present == {"core", "shared"}`. T2 adds `manifests/` and T3 adds
      `promotion/`, so both branches went red on the same line and conflicted on merge. Inverted to assert
      the rule it always meant — *no package under `app/` is empty* — which slices satisfy by having code
      in them. Never needs editing again as slices land. Split the "core and shared exist" half into its
      own test so the two assertions fail for distinguishable reasons.
- [x] **B3 · Alembic single-head guard added** (`test_migrations_have_exactly_one_head`, via
      `ScriptDirectory.get_heads()`). Two branches adding migrations both set
      `down_revision = "0001_baseline"`; git merges that cleanly because the files do not overlap, and the
      break only appears at `alembic upgrade head` — deploy-time damage from a merge-time mistake. Added
      now, while it costs nothing, because Wave 3 (T4 ∥ T11) is where it actually bites.
- [x] **Both guards verified by making them fail**, not by assuming: an empty `app/manifests/` trips B1
      and passes once it holds a module; two probe migrations off `0001_baseline` trip B3. Probes removed.
- [x] **Review finding #8 fixed** — `conftest.py` now assigns `DATABASE_URL` unconditionally instead of
      `setdefault`. Pulled forward from T4 because the worktree setup copies `.env` into every worktree.
- [x] **B4 · lockfile and migration merge policy recorded** in `.claude/references/conventions.md` (new
      `## merge` section): `uv.lock` is regenerated on conflict, never hand-merged; a forked migration
      rebases its `down_revision` rather than reaching for `alembic merge`.
- [x] **`.env` driver prefix fixed** — it read `postgresql://`, which resolves to the sync psycopg
      dialect and makes `create_async_engine` raise *"The asyncio extension requires an async driver"*.
      Now `postgresql+asyncpg://`, matching `.env.example`. Unrelated to the rotation; found while
      checking it.
- [x] **B2 · rotate the password in `.env`** — **done 2026-10-01 by the human.** Verified by connecting:
      `uv run alembic current` reaches hosted dev and reports `0001_baseline`. The URL shape is what D15
      requires — `postgresql+asyncpg`, the pooler host, port 5432 (session mode), user `postgres.<ref>`.
      Wave 3's `/worktree-create` can now copy a live `.env` into each worktree.

- [x] **Dev brought up to head — 2026-10-01.** It sat at `0001_baseline`; `0002_vertical_manifest` and
      `0003_seed_freight_and_fire` are now applied. Verified on dev: revision is `0003` (head),
      `alembic check` reports no pending operations, the `ck_vertical_manifest_status` check constraint
      and all four indexes exist — including `uq_vertical_manifest_one_active_per_vertical` — and
      `lpe manifest list` renders freight and fire, both DRAFT.

      **The amend window is now closed.** Amending `0002` in place during the T2 review (PR #6, round 2)
      was safe because no environment had applied it. That is no longer true. **Any future change to
      `vertical_manifest`'s shape is a new revision, never an amend** — including anything T4 or T11
      discovers it wants.

## Deliberately not done

- **Per-worktree database.** One hosted dev project cannot serve two worktrees running
  `alembic upgrade head` — they fight over `alembic_version`. Decided: a throwaway local Postgres per
  worktree while iterating on migrations, hosted dev reserved for a pre-merge check, one branch at a time.
  No code change; it is a working rule, recorded here so Wave 3 does not rediscover it.
- **Wave 3 held to two worktrees, not three.** The doc's table says T4 ∥ T11 ∥ T12. T4 and T11 both
  migrate and are the first real exercise of the B3 guard; three-way parallelism should not be the
  experiment that also tests an unproven mechanism. Revisit once the guard has caught something real.


# T2 — Vertical manifest slice, the M9 lever (2026-09-26)

**Branch:** `feat/t2-vertical-manifest` · **Plan:** `.claude/plans/t2-vertical-manifest.md` ·
**Report:** `.claude/reports/t2-vertical-manifest-report.md` · **Status:** merged 2026-09-30 —
PR #6 (`74b1e17`), two review rounds, findings fixed first

Vertical became data. `vertical_manifest` carries identity and lifecycle in columns and the cited
content in one JSONB `body`; a manifest is born DRAFT and only a human moves it to ACTIVE on the CLI,
where the per-source terms-of-use decision is recorded.

- [x] `app/manifests/` — `schemas` · `models` · `repository` · `exceptions` · `service` · `routes` ·
      `cli` · README.
- [x] `0002_vertical_manifest` (hand-written — autogenerate omits `postgresql_where`) and `0003`,
      seeding freight and fire fully cited and **both DRAFT**.
- [x] Two guards, deliberately doubled: the terms gate in the service (the good error, naming what is
      missing) and the partial unique index in the database (still true when a future slice writes by a
      path nobody anticipated).
- [x] `lpe manifest list | show | activate --accept-terms`, with `app/cli.py` as the one place a
      deliberate failure becomes an exit code. `propose` is T12's and deliberately absent.
- [x] `RetrievalMethod.manual_research` added — the seeds are hand-read sources, and `web_lookup`
      (defined as a *per-request* lookup) would have been the small lie the primitive exists to prevent.
- [x] No-`if vertical ==` AST guard, proven by making it fail on both `if` and `match`.
- [x] `tests/manifests/` — 6 modules plus shared builders and CLI fixtures: 126 passed / 43 skipped
      with no database, 169 passed against a throwaway Postgres.

## Deviations from the plan

Nine, all recorded with their measurements in the report. The four that outlive the ticket:

| # | Deviation | Why |
|---|---|---|
| 1 | **The partial unique index is declared in the model *and* the migration**, against the plan's instruction. | The plan's two requirements contradicted: with the index only in the migration, `alembic check` reports it as *removed*, so the next `--autogenerate` would silently emit a `drop_index` for the one invariant this slice exists to guarantee. |
| 2 | **`register(parser)`, not `register(subparsers)`.** | Annotating a subparsers action means naming `argparse._SubParsersAction` — private usage under Pyright strict, and no suppression is allowed. The CLI surface is identical. |
| 3 | **The CLI logs to stderr**, not in the plan. | A service's stdout is its log; a CLI's stdout *is* the review surface, and JSON lines interleaved into `manifest show` corrupt the output the command exists to produce. |
| 4 | **`activate(..., licenses=...)` takes a mapping, and the CLI has no `--license` flag.** | Nothing on `ManifestSource` holds a licence. Flagged rather than inventing a flag the plan did not specify — see *Still open* below. |

## Still open after T2

- [ ] **A CLI activation records `license=None`**, so FMCSA's CC PDM 1.0 is not captured on the row
      today. A two-line `--license` flag closes it; it was left out rather than invented.
- **Fire cannot be activated** while Google Places' terms of use remain unread — which is the gate
  working, not a defect. Freight can.
- **Who reviews manifest *quality* beyond terms of use** — `activate` catches the legal question, not
  the correctness one. Bites at T12, not here. If a `reviewed_note` recorded at activation is wanted it
  is a schema change, and cheaper before a second manifest exists than after.
- **Two Starlette deprecation warnings** (`HTTP_422_UNPROCESSABLE_ENTITY`, T1 code) surfaced because T2
  is the first slice to produce a 422. Lands naturally with deferred finding #4, already queued before T10.

## Review passes (PR #6, two rounds, 2026-09-30)

Round 1 (`.claude/code-reviews/pr-6-review.md`) raised two Mediums, no Critical or High: `status` was a
plain string column, so `'Active'` inserted cleanly — exempt from the one-ACTIVE invariant *and* invisible
to every reader filtering on `'active'`; and the CLI let an `IntegrityError` escape as a traceback against
a contract that says "never a traceback" without a qualifier. Both fixed. Round 2
(`.claude/code-reviews/pr-6-review-round-2.md`) confirmed them closed and raised one more: the refusal
message named *activation* while living in the file every slice's CLI shares — so T12's `propose`, which
reaches the second unique constraint through a racy select-max-then-insert, would have been told an
activation landed first and pointed at an id it does not have. Fixed in `82b0c63`.

**What worked.** Declining two of round 1's suggestions with reasons — the argparse `Namespace` soundness
note (inherent to typeshed; no fix without a suppression) and a defensive terms-gate `assert` in the
repository (duplicating the rule across two layers is how two layers drift apart). A review is evidence,
not an instruction list.

**What didn't.** The `status` hole was reachable from the first line of the model and survived authoring,
self-review and a full green suite. A column constrained in prose and nowhere else is the same shape as
the `if vertical ==` problem this slice exists to solve, and the slice's own README argued the general
case — *a check can be forgotten by a new slice; a constraint cannot be written around* — while the table
it described left one unconstrained.

**To improve.** When a column's legal values are named anywhere in prose, they belong in a CHECK
constraint in the same commit. Worth a line in the plan template beside the retry-table note T3 earned.

---

# T3 — HubSpot gateway (2026-09-27)

**Branch:** `feat/t3-hubspot-gateway` · **Plan:** `.claude/plans/t3-hubspot-gateway.md` ·
**Report:** `.claude/reports/t3-hubspot-gateway-report.md` · **Status:** merged 2026-09-30 —
PR #5 (`a78967e`), review findings fixed first

The gateway with no caller: client, the five custom properties, dedupe, and the write-gate enforced
at the boundary. T9 and T11 are its consumers.

- [x] `httpx` moved to runtime deps; `uv.lock` regenerated.
- [x] `app/promotion/` — `exceptions` · `schemas` · `client` · `properties` · `dedupe` · README.
- [x] Write-gate by signature: `to_property_payload` takes `ProvenancedValue`s, collects every
      uncitable field and raises once, before serializing anything.
- [x] `create_task` ungated, with a test — the T13 guarantee.
- [x] 63 new tests, all against fixtures through an injected `MockTransport`; unrouted requests raise.
- [x] Lifespan closes the client next to the engine; `.env.example` carries the seven scopes.

## Decisions taken while implementing

| # | Decision | Why |
|---|---|---|
| D16 | **Task enums read from the live portal, not the docs.** `hs_task_status` has five members (`NOT_STARTED`, `IN_PROGRESS`, `WAITING`, `COMPLETED`, `DEFERRED`), `hs_task_priority` four (incl. `NONE`). | HubSpot's docs contradict themselves; the plan flagged it as open. Settled read-only against portal 244766495. |
| D17 | **`TaskType` excludes `LINKED_IN_CONNECT` / `LINKED_IN_MESSAGE`**, which the live property does offer. | PRD §8: LinkedIn automation is a non-goal — it violates Sales Navigator's terms and risks the one seat. The write vocabulary should not offer them. |
| D18 | **A blank `HUBSPOT_PRIVATE_APP_TOKEN` counts as missing.** | `.env.example` ships the key uncommented and empty, so the empty string is what a fresh clone produces. A client built on it sends `Bearer ` and 401s three layers from the cause. Same reasoning as provenance's blank-`source_url` rejection. |
| D19 | **Status codes are spelled as module constants, not taken from httpx's enum.** | Its members carry a `(value, phrase)` pair through a custom `__new__`; Pyright strict reads that as a tuple and calls every comparison permanently false. |
| D20 | **A 423 Locked is never retried on a create** — only on a read, and then exactly once (`_LOCKED_MAX_ATTEMPTS`). | The plan's retry table said "423 Locked — once, after ≥2 s" without distinguishing creates from reads. A lock says nothing about whether our write landed, so it carries the same ambiguity as a 5xx, and the search index lag means a duplicate made this way is invisible until a human finds it. Found by the PR #5 review. |

## Still open after T3

- **Who owns `lpe_sourced_at`** — the caller (as built) or derived by the client from a designated
  record-defining field. **Decide when planning T9**, per the plan.
- **The 409 body for a duplicate property** is still community-reported, not documented. Handled by
  status, never by message string — so the live shape does not matter until someone reads it.
- **Google Places terms of use and pricing** — unchanged, blocks nothing in T3.
- [ ] **The live-portal provisioning run — blocked, needs the human.** Writes five custom properties
      to portal 244766495, and property internal names are permanent in HubSpot: no rename, no clean
      undo. AC2's "a second run no-ops" is proven by test only until this runs. One-way door.

## Review pass (PR #5, 2026-09-30)

Reviewed by the `code-reviewer` agent in a clean context — report at `.claude/code-reviews/pr-5-review.md`.
One Critical, one Medium, one Low, all in `_request`; all three fixed in `d604fa2`, suite back green at
156 passed.

**What worked.** Dispatching a separate reviewer rather than self-reviewing. The Critical was a branch
the authoring session had read several times without seeing it — every other retry path gated on
`retry_on_server_error` and this one silently did not.

**What didn't.** A green suite proved nothing here: the 423 test only covered a read, so the create path
had no coverage at all. The 5xx and timeout cases each had an explicit "a create is never retried" test
and 423 did not — the asymmetry was the tell, and it was visible in the test names alone.

**To improve.** When a policy flag like `retry_on_server_error` governs several branches, the branches
should be checked as a set, not reviewed one at a time — and each should get the paired test the others
have. Worth a line in the plan template for anything with a retry table.


---

# Wave 2 closed — where `main` stands (2026-09-30)

Both Wave 2 tickets are merged and `main` is clean at `9bbf26c`. T1, T2 and T3 have shipped: the service
boots, validates clean, the provenance primitive exists, and two slices are built — `manifests/`, and the
gateway half of `promotion/`.

| | |
|---|---|
| Suite on `main` | **191 passed, 43 skipped** with no database (verified 2026-09-30); the skips name the exact `docker run` |
| Merged | PR #3 `effd0e2` · PR #4 `8c2d84b` · PR #5 `a78967e` (T3) · PR #6 `74b1e17` (T2) |
| Dev Supabase | at `0003_seed_freight_and_fire` (head); freight and fire both DRAFT |
| Prod Supabase | not created yet |

**The amend window is closed** — recorded above under Wave 2 prep and repeated here because it is the
rule most likely to be broken by someone reading only the newest section. Dev has applied `0002` and
`0003`. Any future change to `vertical_manifest`'s shape is a new revision, never an amend, including
anything T4 or T11 discovers it wants.

## Blocked on the human

- [ ] **The live-portal provisioning run** (T3) — writes five custom properties to portal 244766495.
      Internal names are permanent in HubSpot: no rename, no clean undo. AC2's "a second run no-ops" is
      proven by test only until this runs. The one outstanding one-way door.

## Carried into Wave 3

Deferred review findings, unchanged and still due at the tickets named above: **#2** `source_url` URL-shape
(before T5) · **#4** 422 field-level detail (before T10) · **#6** `RunCost` record/check coupling (before
T6) · **#7** the `Any` guard's blind spots (when convenient). T2's `--license` flag joins them, due
whenever a licence first needs to be on a row.

**Next: Wave 3 — T4 ∥ T11**, held to two worktrees rather than the doc's three (reason under *Deliberately
not done* above: T4 and T11 both migrate and are the first real exercise of the B3 single-head guard;
three-way parallelism should not be the experiment that also tests an unproven mechanism). T12 follows.
Plan just-in-time — a dependent ticket waits until its dependency is *implemented*, not merely sliced.

---

# Wave 3 — T4 ∥ T11 ∥ T12 (2026-10-08 → 2026-10-09)

**Base:** `main` @ `bbed27a` · **Landed:** PR #7 `bd691c5` (T4) · PR #9 `d46e147` (T11) · PR #8 `dee4cdf` (T12)

**Three worktrees, not the two Wave 2 closed on.** The note above held Wave 3 to T4 ∥ T11 with T12 after, so
the single-head guard's first real test would not share a wave with a third branch. The human asked for all
three in parallel, and that overrode the note. It was not raised at the time because the note was missed (this
file was overwritten from its first 80 lines and later restored — see *Review*). The guard held: one linear
chain, verified on the integration branch before anything landed.

| Ticket | PR | Branch | Slice | Migration |
|---|---|---|---|---|
| **T4** sourcing data model | #7 | `feat/t4-sourcing-model` | `app/sourcing/` | `0004_sourcing` → `0003` |
| **T11** cadence state machine | #9 | `feat/t11-cadence` | `app/cadence/` (+ reads in `promotion/`) | `0005_cadence` → `0004` (rebased at merge) |
| **T12** manifest-authoring agent | #8 | `feat/t12-manifest-agent` | `app/manifests/{agent,prompts,proposal}.py` | none |

## Tasks

- [x] Three worktrees under `my-dynamous-muse/worktrees/`, `.env` copied, 234 passed in each. DB tests ran on a
      throwaway Postgres (`lpe-wave3-pg`, port **5434** — 5433 was taken), one database per worktree
- [x] Plan → implement → validate → report → PR, one background agent per ticket, autonomous to PR (human's call)
- [x] Fresh-eyes review per PR (`piv-review-pr`, posted as comments) → `.claude/code-reviews/pr-{7,8,9}-review.md`
- [x] Findings fixed per PR (`piv-fix-review-findings`), each fix with a test that failed first
- [x] T11 due-date floor folded in at merge (`336cb21`)
- [x] Integration branch `integration/wave-3`: T4 → T11 → T12, full suite green, then each PR landed on GitHub in
      that order with `main` merged into the next branch; final `main` tree identical to the validated one
- [x] `CLAUDE.md` architecture map and commands updated

## Review findings and how they closed

| PR | Review | After fixes |
|---|---|---|
| #7 T4 | approve-after: 0 Crit · 0 High · 4 Med · 10 Low | all 4 Med fixed; Lows fixed or deferred to T5 |
| #8 T12 | request changes: 1 Crit · 1 High · 2 Med · ~13 Low | all fixed; the replay harness now drives the SDK's real `query()` |
| #9 T11 | request changes: 0 Crit · 2 High · 5 Med · 4 Low | all High/Med fixed; L1, L3 deferred |

The two that would have hurt in production: **T12** cited pages whose fetch had returned 403/404 or
redirected off-host; **T11** could create a duplicate HubSpot task after an ambiguous 5xx, and paired a ticked
task with activity meant for the next touch. Both were invisible to their own suites — T12's replay modelled the
SDK wrongly, and T11's failure test failed the create *before* HubSpot recorded it.

## Decided (human, 2026-10-08)

- **T4 field ownership:** each candidate field has one owning stage (`app/sourcing/stages.py`); a non-owner may
  fill an empty field, never overwrite. Owners: `registry_id`/`legal_name`/`dba_name` → `search_registry`;
  `address`/`phone`/`website` → `verify_business`.
- **T4:** keep the unrequested `manifest_id` FK (a run needs an ACTIVE manifest). Merge-never-clears,
  cost-at-finish and the `(run, registry id)` key stand; their follow-ups are T5's.
- **T11 sync:** **daily, by an external launchd job**, separate from the weekly sourcing run. Due dates are
  floored at the end of the sync's own day, so a touch found the next morning is never born overdue.
- **T11:** notes count as a matching activity; no enrol route/CLI (T9/T13 call `enrol`); no exit on a reached
  conversation; superseded tasks reported, never completed; a default task-owner setting added.
- **M5** counts touches the cadence machine closed, not HubSpot task completion (T10 reads it).
- **T12:** quality review stays an **open question** — no gate, `propose` prints a note. Quote not stored;
  terms questions printed, not persisted; caps 40 turns / $5.00 until a real run logs cost.

---

# Wave 3 closed — where `main` stands (2026-10-09)

`main` is at `dee4cdf`, clean. T1, T2, T3, T4, T11 and T12 have shipped.

| | |
|---|---|
| Suite on `main` | **538 passed** with a database; **376 passed, 162 skipped** without one |
| Types / lint | mypy 99 files, pyright 0, ruff clean; zero suppressions |
| Migrations | one head, `0005_cadence`; empty → head → `alembic check` → base → head all clean |
| Dev Supabase | at **`0005_cadence` (head)** since 2026-10-09; `alembic check` clean |
| Prod Supabase | not created yet |

**The amend window for `0004` and `0005` is closed** (2026-10-09). Both were edited in place during review —
legitimately, nothing real had run them — and dev has now applied them. Any change to `sourcing_run`,
`candidate` or `cadence_state` is a new revision, never an amend.

## Blocked on the human

- [x] **Apply `0004` and `0005` to dev Supabase** — **done 2026-10-09.** Dev was unreachable at first: the pooler
      answered `tenant/user … not found` because the free project had paused; restored by the human. Applied
      `0003 → 0004 → 0005`; verified `alembic current` = `0005_cadence (head)`, `alembic check` clean, all three
      tables present and empty with every check/unique/FK constraint, both manifests still DRAFT.
- [x] **`.env` driver prefix had regressed** to `postgresql://` (file edited 2026-10-05), which selects psycopg and
      fails at startup. **Fixed by the human 2026-10-09**; verified — `alembic current` reaches dev with `.env`
      as-is and reports `0005_cadence (head)`. A URL pasted from the Supabase dashboard always loses the
      `+asyncpg`, so check the prefix after any rotation
- [x] **Dev pauses when idle** (free tier, ~7 days). **Accepted 2026-10-09 (human):** dev is temporary and is
      replaced by a real project once the service runs. Meanwhile the daily 07:00 sync touches dev every day,
      which should keep it from pausing. That holds only while the Mac is awake; after a week away, expect
      `tenant/user … not found` and restore from the dashboard
- [x] **`HUBSPOT_DEFAULT_OWNER_ID` in `.env`** — done 2026-10-09 (Sandeep, owner `86826215`; owners read via the
      HubSpot connector). The HubSpot credential is now a **Service Key** (legacy private apps are being phased
      out), still read from `HUBSPOT_PRIVATE_APP_TOKEN`; same `Bearer` header, no code change
- [x] **Daily launchd job installed** — 2026-10-09. `~/Library/LaunchAgents/com.compumatrice.lpe.cadence-sync.plist`,
      07:00 daily, log at `~/Library/Logs/lpe/cadence-sync.log`. A `launchctl kickstart` run exited 0 (0 live)
- [x] **Read-only HubSpot check** — 2026-10-09, through the app's own client: tasks search, tasks→contact and
      contact→tasks/calls/emails/notes/meetings associations, batch reads; every call 200, the association
      body parsed (no `associations_unrecognised`), `hs_timestamp` is ISO-8601. **Still unconfirmed:** that
      the `lpe-cadence:` key survives in a task body — no cadence task exists yet; check on the first one
- [x] **Advisory lock through the session pooler** — 2026-10-09: with the lock held on dev, a second
      `lpe cadence sync` skipped and exited 0
- [x] **One live `propose` run** — 2026-10-09, `propose --vertical freight "freight brokerages and non-asset 3PLs,
      DFW"` → **freight v2 DRAFT** `866929c2-df6f-49ab-9588-aadd32efda67` on dev. **$0.78, 36 of 40 turns.**
      Acceptance holds live: FMCSA named (census, QCMobile, authority history, revocations) and an
      `asset_based_carrier` exclusion. 18 fetches counted as reads; **6 refused** (four `http_403`, two
      `http_302`) and none of them cited — PR #8's Critical fix confirmed against the real CLI. A same-host
      redirect ending in 200 did not occur, so that path is still unexercised.
  - [ ] **Turn cap is tight**: 36 of 40. Raise `MANIFEST_AGENT_MAX_TURNS` (e.g. 60) before vertical #2; budget is ample
  - [ ] **Quality, before anyone activates v2** (the open question, now concrete): `no_broker_entity_type` lists the
        `carship` values to *exclude*, so any unlisted combination without a `B` passes; the DFW metro has no
        cited boundary; the ICP band (6–50) rests on one benchmark survey; three sources' terms point at
        `project-open-data.cio.gov/unknown-license/`
  - [x] **Disqualifier review → freight v3 DRAFT** `ecdc1c8e-f6d3-4eec-81a7-6a80cacb70d3` (2026-10-09). Checked against
        the census file's real values (FMCSA publishes no column definitions). Rule language gained
        `not_contains` (PR #10) and `not_in_set` (PR #11): both rules v2 needed meant "exclude by absence".
        v3 = v2 with three rules rewritten, cited `manual_research`: `outside_dfw_metro` → `phy_cnty not_in_set`
        the 11 counties of OMB's 2023 CBSA 19100 (codes checked against Census's FIPS file); `no_broker_entity_type`
        → `carship not_contains 'B'`; `asset_based_carrier` → `power_units greater_than 10` (ATA's small-fleet line,
        91.5% of carriers run ≤10). DFW boundary: the human chose the 11 counties for now, more later.
        **Census funnel with v3's free predicates:** TX 377,926 → active 194,663 → DFW 45,855 → broker code 4,518
        → ≤10 units **4,449**. That is ~7× the ticket doc's "~600", before QCMobile and the two judgment rules
  - [ ] **For T7's evaluator:** `power_units` is **text** in the census dataset (a numeric compare 400s without a
        cast); predicates need a source per field (`allowToOperate` is QCMobile, not census); `authority_revoked`
        is a join, kept as judgment only because the rule shape cannot say "join"
  - [ ] **For T5–T7 sizing:** two judgment rules × ~4,400 candidates is ~8,800 `classify_rollup` calls a run unless
        something cheaper runs first — re-plan the funnel order before T7
  - [ ] Never activate freight v1 (its `carrier_operation equals 'asset_based'` matches nothing; real values are
        A/B/C) or v2 (superseded by v3)
  - [ ] **Not yet a fixture**: the CLI does not save its transcript, so the live run cannot replace T12's synthetic
        fixture without a small recording hook
  - [x] Cosmetic: cost prints as `$0.7817127400000001`. **Done 2026-10-09:** `core.cost.format_usd` rounds
        to the cent, half up, for display only; logs keep the exact value
- [x] **The live-portal provisioning run** (T3) — **done 2026-10-09.** Run 1 created the `lpe` group on companies
      and contacts, five properties on companies and three on contacts; run 2 issued no writes (all
      `property_present` / `group_present`, no drift). AC2's "a second run no-ops" is now proven live

## Carried into Wave 4

- **Due before T5:** #2 `source_url` URL-shape (from Wave 2) · crash path for a run (cost and `failed` status on
  a fresh session; DB-clock `finished_at`; conditional finish) · source-prefixed registry ids before the first
  real write · T5 callers must pass `stage`
- **Due before T8:** "owned ≠ verified" — a verified address is told apart by `retrieval_method`, not presence
- **Due before T13:** `lpe cadence park <contact>`; `lpe cadence sync --dry-run` for the first run on the 22
- **Deferred, when convenient:** the per-touch "closed by a note" line · T11 L1 (enrol race — reuse H1's key) ·
  T12's deferred Lows (listed in `pr-8-review.md`) · #4 (before T10), #6 (before T6), #7 from Wave 2
- ~~**Fix the AI layer:** `piv-validate` is an unfilled template~~ — **done 2026-10-09 (`515c020`)**: wired to
  ruff · mypy · pyright · pytest · alembic check; the verdict names its tier (full / offline + skip count).
  Verified green on `main` (538 passed, no drift) and verified to fail on a deliberate lint/type break

**Next: Wave 4 — T7 ∥ T8 ∥ T13** per the ticket doc, T13 still gated on Spike 1 closing.

## Review

**Worked.** One background agent per ticket, each in its own worktree with its own database, ran plan-to-PR
without collisions. Fixing collision points up front (migration names, merge order) made the merge mechanical:
two one-file conflicts, both resolved once on the integration branch and replayed onto the PR branches with
`git checkout integration/wave-3 -- <file>`. Fresh-eyes review earned its cost — all three PRs passed their own
suites and two still carried a High or worse.

**Didn't.** This file was overwritten at the start of the wave from a read of its first 80 lines, which hid
the Wave 2 close-out — including the decision to run two worktrees, not three. It was restored before commit.
Both serious bugs passed their authors' tests because the test doubles encoded the author's assumption about
the external system (the SDK's stream; when HubSpot records a create).

**Next time.** Read the whole work log before planning a wave, and append — never replace. For anything behind
an external boundary, the review should ask first whether the fake behaves like the real thing.

---

# Funnel re-plan — before T7 (2026-10-09)

**Why:** the ticket doc's funnel assumes ~600 census records → ~120 after disqualification → ~80 verified. Freight
v3's free predicates leave **4,449** DFW broker candidates. Planned as written, T7's two judgment rules are ~8,800
`classify_rollup` calls a run, and T6's paid verification sees thousands, not ~80.
**Scope:** docs only — architecture *Recommended approach* / funnel, tickets T5–T7 (+ T6 sizing), no code.

- [x] Read the current funnel: architecture doc, tickets T5–T7, PRD metrics and cost lines
- [x] Measured free census signals on the 4,449 pool: active MC authority 95% (cuts ~200) · `prior_revoke_flag`
      and `business_org_desc` ~always empty (useless) · MCS-150 filed within 2y only 17% · **`company_officer_1`
      present 67%** · phone 97% · email 67%. Active MC + current MCS-150 = 680
- [x] Priced the paid steps: Places Text Search Pro $32/1,000 after 5,000 free a month (phone/website may need a
      higher SKU, so confirm at T6); a judgment call ~$0.08 (live `propose` measured ~$0.02/turn × ~4 turns)
- [x] Proposed A (as written, ~$700/wk, ✗) · B (narrow to 680 on recency, drops 85% on a guess) · **C (backlog
      queue, weekly batch)** → **human chose C**, Places before the judgment call (D8 revised), one judgment call
      per candidate, census officer before `resolve_owner`, free data before any model call
- [x] Updated: architecture *Recommended approach* (backlog paragraph), *Boundaries* (Places), *Cost* (measured
      shape), *Open questions* (decided); tickets D8 (revised) + **D12** (new), measured funnel, T5 (backlog,
      batch, free checks, text casts), T6 (before judgment, census owner first, SKU, no longer depends on T7),
      T7 (evaluator needs, one call per candidate), graph (T7→T6 removed), wave 6 note, SPIKE-2 principal half;
      `CLAUDE.md` working principle

## Review

**Worked.** Measuring before deciding. The census query API answered in minutes what the docs had guessed,
and the guess was ~7× low. Reading the tickets before costing changed the frame. Suppression (T7) already made
the pool a backlog, so the fix was batching, not a smaller pool. Using the live `propose` run's cost as the
per-call anchor beat a token estimate.
**Watch.** The batch size (150) and the ~20/week yield are estimates until T10's first runs. The judgment-call
price is per agentic call with fetches. A bare classification without fetches would be cheaper. The census
officer is a named principal, not proven to be the decision-maker, so M6 still needs checking.
**Next.** Wave 4 (T7 ∥ T8, T13 if Spike 1 is closed) can be planned against these docs.

---

# Spike 1 closed — discipline, not sourcing (2026-10-09)

**Why:** T13 is gated on Spike 1 closing. The timebox (2026-09-26 → 10-10) ends tomorrow, and nothing a day
could add would reach the decision rule's bar. **Human closed it today.**
**Scope:** docs only. No code.

**Evidence, read-only from HubSpot (2026-10-09):**
- **Tasks: 1 of 22 completed.** The only completion is the GFS Fire Pros follow-up call, ticked on 10-09. The
  other 21 are NOT_STARTED, and 20 of them are past due. Only the Crisp-LaDew re-approach (11-23) is still in
  date. The portal holds 26 tasks: the 22, two HubSpot sample tasks, and two created during the spike (the
  Kodiak call and the Sentinel follow-up, both 09-29 and both unworked).
- **Activity: 10 notes, 0 logged calls, 0 meetings, 0 emails** since 09-26. All of it happened 09-27 → 09-29:
  one website teardown, a morning of calls on 09-28 and two door knocks on 09-29. **Nothing has been logged
  since 09-29.**
- **Decision-maker conversations: 0** (human, 2026-10-09). The three 09-28 call outcomes did not reach a
  decision-maker: a "not interested" from Justin, "not interested right now", and "no more new customers, do
  not call them again". At the Sentinel door knock the front desk (Beth) took collateral for Brian, the
  decision-maker.
- **Rule:** ≥3 decision-maker conversations a week → sourcing is the bottleneck. Measured: 0 over two weeks,
  with work stopping after day 4 → **discipline. Cadence enforcement carries more weight than sourcing.**

**What the data says about the machine (T11/T13):**
- When the work was done, it was logged as a **note**, not a call, and the task was **not ticked**. Example:
  Jorge was called twice on 09-28 and both of his tasks are still open. T11's *task done OR matching activity
  after creation, notes count* rule is what makes these touches visible. Without it, the machine would nag
  about work already done.
- For T13, "surviving prospects" has to exclude explicit refusals, above all the "do not call them again"
  company. They need parking or exiting, not enrolment.

## Tasks

- [x] Architecture doc → *Spike 1*: **ANSWERED 2026-10-09**, with finding, consequence and what it showed about
      the machine
- [x] PRD → *"Is the bottleneck sourcing at all, or discipline?"* checked and answered
- [x] Tickets → D6, the SPIKE-1 gate row, the graph label, T13 (gate cleared, refusals excluded, notes count),
      the Wave 4 note and T10 (M5 checkpoint before the first real run)
- [x] Further reorder? **Decided (human): no.** T7 ∥ T8 ∥ T13 stands. I proposed T13 first and alone, and the
      human pushed back: lapses are a fact of life, and the machine exists to absorb them. Running alone would
      not ship T13 sooner, and new prospects cannot reach HubSpot before T9/T10 anyway. Guard: a **checkpoint**
      (M5 on the adopted prospects before T10's first real run), not a pause

## Review

**Worked.** The spike's evidence was already in HubSpot. One read-only pull gave the verdict, so no
self-report was needed. Asking the human only the question the data could not answer (were the 09-28 calls
with decision-makers?) kept the verdict honest.
**Didn't.** My first reorder proposal (T13 alone) treated the finding as a reason to slow sourcing. It
optimised for focus, which doesn't need serialising when the slices are disjoint. The human's framing was
right: the spike justifies the machine, not a pause.
**Watch.** The 22 is reconstructed from E15's counts (20 from September plus 2 from February). Recheck the
exact set when T13 is planned. Two tasks created during the spike (Kodiak, Sentinel) are adoption candidates
too.

---

# Manifest agent: turn cap and quality review (2026-10-09)

**Why:** two open items from the live `propose` run. Turns were the binding cap (36 of 40, $0.78 of $5.00),
and a capped run fails whole, writing nothing. Activation checks terms of use, not correctness, and freight
v1 and v2 were both wrong in ways only a check against real data caught.

- [x] Turn cap default **40 → 60** (`app/core/config.py`, `.env.example`, the cap-message test). `.env` does not
      set it, so the default applies. The $5.00 budget stays as the runaway guard
- [x] Quality review **decided (human): a mechanical dry-run, built in T7.** `lpe manifest dry-run <id>`
      reports step-by-step pool counts and sample rows from the free rules against real data; `activate`
      requires a recorded one. Optional: a check at proposal time that rule values exist in the source data.
      Recorded in T7, the ticket doc's *Still open* and the architecture doc's open questions
- [ ] Still open for **freight v3** before anyone activates it: the ICP band (6–50) rests on one survey
      (human's call), and three sources' terms point at `unknown-license` (answered at `activate`)

## Review

**Worked.** Both decisions came out of evidence already on hand: the live run's turn count, and the two
manifests the hand check caught. The quality gate copies the check that actually worked, rather than
inventing a review step.
**Watch.** The dry-run makes T7 bigger, by a CLI command plus an activation precondition (likely a column, so
a new migration). Re-size T7 when it's planned.

---

# Google Places: terms and pricing → D13 (2026-10-09)

**Why:** open before T6. The terms were unread and the SKU was unconfirmed.
**Finding:** the Maps Platform Terms §3.2.3(a) forbid us to "pre-fetch, index, store, reshare, or rehost" Places
content, or to "copy and save business names, addresses, or user reviews". The only storage allowed is place IDs
(indefinitely) and lat/lng (30 days), and Places lat/lng is barred from point-in-polygon analysis. T6, T8 and T9
as written would have stored Places address, phone and website and sent them to HubSpot. Pricing was never the
problem: phone and website are Enterprise ($35 per 1,000, 1,000 free), and the Pro tier is ~$0 at a batch of 150.

- [x] **Decided (human): option A.** Places is a check, never a source. Three rules: look up within the run,
      never ahead; use and discard, keeping only the place ID and our verdict; Places never discovers prospects.
      Census for address and phone, the email domain or web search for website, the US Census Geocoder for
      coordinates. The review-name owner signal is dropped
- [x] Recorded: architecture *Recommended approach* step 2, *Boundaries* (Places rewritten, Census Geocoder
      added), the terms open question; tickets **D13**, T6, T7, T8, the fire seed line, *Still open*;
      `adding-a-vertical.md`; a `CLAUDE.md` ground rule
- [ ] **T6 planning:** store the verdict, or only the place ID and a timestamp (the zero-ambiguity option)
- [ ] **T12 follow-up:** the authoring agent's prompt should know rule 3, so it never proposes Places as a
      vertical's discovery source. Check `app/manifests/prompts.py` and the seeded fire manifest's source list
      before vertical #2
- [ ] At `activate` for freight v3: if Places is declared, accept its terms on this basis

## Review

**Worked.** Reading the primary text (`curl` on the terms page) rather than a summary. The page-summariser
returned noise twice; the extracted clause was unambiguous. Pricing and terms answered different questions,
and only the terms changed the design.
**Watch.** "Pre-fetch" for an unattended batch is a grey area. Rule 1 is the defensible reading, not a ruling.

---

# Before T13: `lpe cadence park` and `lpe cadence sync --dry-run` (2026-10-09)

**Why:** both are deferred in `app/cadence/README.md` and wanted before T13 adopts the 22. `park` lets a human
stop a prospect, for example after a conversation is reached. `--dry-run` shows what a sync would do before it
does it. **Scope:** `app/cadence/` only, CLI only. No migration, no route.

**Proposed behaviour (confirm before building):**
- `park <contact>`
  - **Final.** `uq_cadence_state_contact` already makes a parked contact un-enrollable, and there is no unpark.
  - **Leaves the open HubSpot task alone** and prints its id ("close it in HubSpot"). The slice never writes to
    the founder's tasks.
  - **Stores no reason.** Outcomes live in HubSpot, so it prints a reminder to log a note there.
  - **Takes the sync lock** and refuses while a sync runs. Otherwise a sync that already loaded the row could
    advance a parked prospect.
  - Errors: contact not enrolled; already parked. A row with a pending create is parked, its pending key is
    cleared, and the CLI warns that a task may exist in HubSpot.
- `sync --dry-run`
  - **Reads only.** HubSpot reads as a real sync does; no task creates, no database writes, no lock.
  - Per prospect: the touches that would close and **by what** (task, call, note…, which also covers the
    deferred "closed by a note" line), then the next task and its due date, or "would park". A pending row says
    whether the interrupted task was found.
  - Exit 1 when any prospect's reads fail, as `sync` does.

## Tasks

**Decided (human):** park is final (no unpark), and the open task is left alone with its id printed. The
plan was approved as written.

- [x] `service.py`: `_sync_one` split into `_decide` (reads, then `plan_advance`) and apply. `sync(dry_run=True)`
      stops after deciding, takes no lock and logs no `touch_done`. `park(contact_id)` runs under the sync lock.
      The sync loop also skips a row that is no longer live
- [x] `schemas.py`: `ProspectPlan`, `PendingTask`, `ParkResult`; `SyncReport.dry_run` and `.plans`
- [x] `exceptions.py`: `NotEnrolledError` (404), `AlreadyParkedError` (409), `SyncRunningError` (409)
- [x] `cli.py`: `sync --dry-run` prints per prospect what closes each touch ("task ticked", "note 880…"), then
      the next task and its due date. `park <contact>` prints the open task to close and asks for a HubSpot note
- [x] Tests first, each failing first: 13 service, 5 CLI
- [x] README (*Dry run*, *Parking by hand*; *Deferred* trimmed), `CLAUDE.md` commands, package exports
- [x] Validation: ruff, mypy, pyright clean; **562 passed with the database**, 382 passed / 180 skipped without;
      `alembic check` clean (no migration)

**Found on the way:** `b0d1e3c` (the cost rounding) broke a database-tier assertion in `test_cli_propose.py`.
It was validated without a database, so the test skipped. Fixed on `main` in `029da00`, and this branch is
rebased on it.

## Review

**Worked.** Splitting decide from apply made the dry run honest by construction: it is the real sync minus the
writes, not a second code path that could drift. Every new test failed before its code existed.
**Didn't.** I validated the earlier cost-rounding fix offline only, and a database-tier test caught it a
commit later. **Run the database tier before any push that changes output text.** The skip count is the
signal: 162 skipped means 162 tests did not look.
**Watch.** A dry run plans with "no task" for an interrupted create it would make. That equals a fresh open
task only because an open task closes nothing, which `find_signal` guarantees today.

**PR #12 review (2026-10-09):** fresh-eyes review by the `code-reviewer` agent, report in
`.claude/code-reviews/pr-12-review.md`. 0 Critical, 0 High, 1 Medium, 6 Low. All fixed except one CLI test,
each with a test that failed first. The Medium was a dry run racing a real sync and calling a moved task
"deleted". **Lesson for test doubles:** an ORM `update()` also refreshes the session's copy, so a test
simulating "another process changed the row" needs `synchronize_session=False`. The first L4 test passed on the
broken code.

---

# Before T8: "owned ≠ verified", redone for D13 (2026-10-09)

**Why:** the T4 review's item had T8 tell a verified address by `retrieval_method == web_lookup`, because
`verify_business` would overwrite the census address with the Places one. D13 bans storing Places content, so
the address is always the census copy and `retrieval_method` can no longer tell verified from not. Verification
is now a separate fact. **Decided (human): option A.** We store the place ID and when it was checked, nothing
else. "Verified" means Places found this business from the census name and address. This closes the T6 open
item from D13.

## Tasks

- [x] `stages.py`: `address` and `phone` → `search_registry`; `website` stays `verify_business`;
      `business_check` → `verify_business`; module docstring says owning ≠ verifying
- [x] `schemas.py`: `PlaceCheck` (frozen, non-blank `place_id`); `CandidateFields.business_check`;
      `has_verified_address()`; the **D13 guard** refuses any other field cited to `places.googleapis.com`,
      `maps.googleapis.com`, `maps.google.com`, `maps.app.goo.gl` or `google.com/maps` (Google search is allowed)
- [x] Tests: 15 new (business check, truth table, guard, ownership). The pre-D13 tests that stored a Places phone
      are rewritten around a web-searched website. **Mutation-checked:** handing phone back to `verify_business`
      fails 3 tests, and disabling the guard fails 5
- [x] `unprovenanced_fields()` now also lists `business_check` when absent: honest, and T9 decides what is required
- [x] Docs: sourcing README (ownership table, *Verified is a field, not a source*, the guard); T8 and T6 tickets;
      the architecture doc's open T6 item closed
- [x] Validation: ruff, mypy, pyright clean; **587 passed with the database**, 400 / 187 skipped without;
      `alembic check` clean (no migration: JSONB)
- [x] PR #13 + fresh-eyes review (`.claude/code-reviews/pr-13-review.md`): 0 Critical, 0 High, 1 Medium, 4 Low.
      M1 (a `model_copy` bypassed the D13 guard; reproduced) fixed by re-validating in `upsert_candidate`. L1
      (4 host forms missed) fixed. L3 tests and L4 docs added. L2 (tie the check to the address) deferred to
      T6 with a note. 604 passed with the database

---

# T13 — Adoption: the hand-worked prospects into the cadence (planned 2026-10-10)

**Why:** Spike 1 closed as discipline. The cadence machine has zero live prospects, and the September
prospects stalled after day 4. **Plan:** `.claude/plans/t13-cadence-adoption.md`.

**Found in the live portal (read-only):** 26 tasks do not map to 22 prospects (Jorge has 3 tasks, and
Koetter, APS, Central and DSS have 2 each). Kodiak has no contact. The 09-22 calls were logged twice, once
on the company and once on the contact. The three refusals have notes but no tasks.

**Decided (human, 2026-10-10):** an explicit TOML roster (adopt / park, optional `start` override) after a
dry run · evidence from the contact only, matching the sync · old hand tasks left and listed · **no
`candidate` rows**: the ticket is amended, and T9 owns provenance for these records.

**Found while planning:** `enrol` drops `anchor_ref` (`repository.create` hard-codes `None`), so the first
sync after an adoption that ended on a note would re-credit that note. Fixed in T13, with the deferred
pr-9 L1 (look before create, IntegrityError → AlreadyEnrolledError).

## Tasks

- [x] `SearchOperator.neq`
- [x] `repository.create(anchor_ref=)` + `create_parked`
- [x] `enrol`: `anchor_ref`, look-before-create by key, IntegrityError → AlreadyEnrolledError
- [x] `service.adopt_parked`
- [x] `RosterError`; adoption schemas
- [x] `adoption.py`: roster + `parse_position` + pure `reconstruct` + `Adopter` (discover / rehearse / apply, under the lock)
- [x] `lpe cadence adopt [--roster] [--dry-run]`
- [x] Fake portal: tasks search, contacts batch read, task→contact and contact→company associations, hand tasks
- [x] Tests first: pure, DB tier (13 cases), CLI
- [x] Docs: T13 and T9 tickets, hubspot-integration Adoption, cadence README, `CLAUDE.md` commands
- [x] `/piv-validate` on the full tier (with database)
- [x] **Human-gated live run:** dry run → roster → roster dry run → apply on approval → `sync --dry-run` closes nothing

## Review (implementation, 2026-10-10)

**Done:** all code, tests and docs on `feat/cadence-adoption`. Report: `.claude/reports/t13-cadence-adoption-report.md`.
664 passed with the database (60 new, 0 skipped); ruff, mypy, pyright and `alembic check` are clean.

- **Worked:** reusing `plan_advance` made the core about 40 lines, and adoption and the sync cannot disagree.
  Putting the fake portal's routes above the generic ones kept the "no field write" property provable. A
  mutation check confirmed that the anchor and look-before-create tests bite.
- **Didn't:** the two new adoption test files were never seen failing before their code existed; the mutation
  check covered that. Port 5433 was taken by `langfuse-postgres`, so the test database ran on 5434.
- **Improve:** `/piv-validate` and `CLAUDE.md` hard-code 5433. Make the port a variable, or check that it is
  free first.
- **Live run (2026-10-10, approved):**
  - Applied `~/lpe/adopt-2026-10.toml`: 14 adopted, 3 parked (Five Star, Complete Fire, Lone Star), 0 failures.
  - `sync --dry-run` straight after: checked 14 · would advance 0. The anchor round-trip holds on live data.
  - Spot-checked tasks 406124314353 and 406124393189: the `Ref: lpe-cadence:…` key survives in the body, the
    owner is set, and they are due 23:59 Dallas.
  - The first dry run's misleading "add a contact" advice was fixed in the same branch (company → contacts lookup).
- **Still open:**
  - Close the 15 old hand tasks.
  - Kodiak and DSS Fire, Inc. need contacts.
  - Company-logged activity (README *Deferred*).

## PR #14 review fixes (2026-10-10)

Triage approved: fix M1, M2, L1, L3, L4 with tests; L2 as a README note; defer the rest of the test gaps to #15.

- [x] M1 — a non-UTF-8 roster is one `RosterError` ("not UTF-8 text"), not a traceback (`load_roster`).
- [x] M2 — `apply` records a plan only after `_apply` succeeds; a failed or race-skipped entry shows no plan.
- [x] L1 — a losing enrol that created its own task logs `cadence.service.task_orphaned` and names the task.
- [x] L2 — README *Enrolment*: a task reused by key keeps HubSpot's old due date; `overdue` goes by the row.
- [x] L3 — ids accept ASCII digits only; `_POSITION` is `re.ASCII`.
- [x] L4 — plural company-only messages say "them".
- [x] Test gaps fixed here: the `_guarded` database-error path (next entry still adopts); lock test renamed to "refuses".
- [x] Deferred: the remaining test gaps → issue #15.

**Review:** 672 passed (6 new; all 7 new cases failed on the PR head first, then passed). ruff, mypy, pyright and
`alembic check` clean. **Worked:** watching each new test fail on the stashed PR-head code before trusting it.
**Didn't:** a first draft of the database-error test used a pyright suppression; replaced with a typed ParamSpec
wrapper. **Improve:** `-k` filters miss hyphenated parametrize ids — select those by full node id.

## PR #14 round-2 review fixes (2026-10-10)

Both round-2 findings fixed in this PR (Low, small, in scope); nothing deferred.

- [x] N1 — `AlreadyEnrolledError.orphan_task_id`; `AdoptionReport.orphaned_tasks`; `adopt` prints the
  orphaned task among the ones to close. README *Enrolment* corrected.
- [x] N2 — removed the CLI's dead `failed` and `done` filters; `AdoptionReport.plans` documents that apply
  reports only applied plans.

**Review:** 674 passed (2 new tests, 2 extended). All 4 race tests failed on `c9943ec` first, then passed.
ruff, mypy, pyright and `alembic check` are clean. **Worked:** the shared `raced_by_another_run` helper makes a
lost race reproducible at both the service tier and the CLI tier without touching private attributes.
**Improve:** assert on whole output lines, not bare ids. A short task id can sit inside a random contact id.

## Issue #15: close the deferred T13 adoption test gaps (2026-10-10)

Branch: `test/adoption-test-gaps`, cut from `main`. Tests only; app code changes only if a test exposes a real bug, and then I stop and report first.

- [x] **`enrol` re-raise** (`tests/cadence/test_service.py`): an `IntegrityError` naming another constraint
  (e.g. `ck_cadence_state_cycle`) reaches the caller as `IntegrityError`, not `AlreadyEnrolledError`, after a
  rollback. Inject it by wrapping `CadenceRepository.create`.
- [x] **`adopt_parked` re-raise:** the same check, by wrapping `create_parked`.
- [x] **First sync after adoption closes nothing** (`tests/cadence/test_adoption_service.py`), two more cases:
  - no history: anchor `(createdAt, None)`;
  - a roster `start` override: anchor `(now, None)`, with earlier evidence that must not be re-credited.
- [x] **CLI output** (`tests/cadence/test_cli.py`, `adopt --roster`):
  - a `park` entry prints `parked X at 1/3 … — final, it will not be enrolled again`;
  - an entry that fails on apply (unknown contact) exits 1 and prints `failed (contact_not_found)`;
  - apply while a sync holds the lock gives one `error:` line saying a sync is running, with no traceback;
  - a company-only task whose contact is already enrolled says `already in the cadence — close this task by hand`.
- [x] The race-skip output (only `already has a cadence — skipped`, no `start …` line) is already pinned by
  `test_a_lost_enrol_race_names_the_task_it_left_open`. Nothing to add; note it on the issue.
- [x] Validate (ruff, format, mypy, pyright, pytest with the database), then commit, push, open a PR that closes #15.

**Review:** 682 passed (8 new tests); ruff, mypy and pyright are clean. No app code changed, and no bug was found.
**Worked:** a mutation check proved every new test bites. Disabling the re-raise, moving either anchor, making
failures exit 0, dropping the parked line, or dropping the enrolled company-only branch each fails its test.
**Didn't:** the first draft of the no-history test could not fail, because with no evidence there is nothing
to re-credit. It now also checks that a call logged after adoption is counted. **Improve:** when a test
asserts "nothing happens", pair it with "and the next real thing does", or it passes on broken code.


## Wave 5 (revised): T5 ∥ T7 ∥ T8 in parallel worktrees (2026-10-10)

T9 is blocked on T7 and T8, so the parallel set is T5 ∥ T7 ∥ T8; T9 follows after T7 and T8 merge.
**Decided 2026-10-10:** SPIKE-2's headcount half does not gate T5. The principal half (67%) clears the 50% bar.

- [x] **0. Record the decisions** in `docs/tickets/local-prospect-engine.md`: SPIKE-2 is no longer gating T5, and the wave order is revised.
- [ ] **1. Seam PR on `main`, merged before the worktrees are cut** *(superseded as written: what was built is in **Step 1 changed from the plan** below)* (built and validated on `feat/tools-stage-seam`; PR open, not merged): `app/tools/__init__.py` with
  - a `Stage` Protocol, keyed by the existing `PipelineStage`;
  - a `StageContext`: run id, active manifest, batch candidate ids, session, cost recorder;
  - an empty `STAGES` registry, where adding a stage is a one-line append;
  - a structure test checking that every registered stage is a `PipelineStage` and that no stage is registered twice.
  - About 60 lines, and green under `/piv-validate`.
- [x] **2. Three worktrees** (`/worktree-create`) from the updated `main`: `feat/t5-pipeline-fmcsa`, `feat/t7-qualification`, `feat/t8-routing`.
  - Done 2026-10-10, cut from `5a80710`, at `my-dynamous-muse/worktrees/{t5,t7,t8}`: the git toplevel, not the app folder, so `mypy .` in the main checkout never scans them. App dir: `<worktree>/agentic-course-2.0/my-example-app`. In each: `.env` copied, `uv sync`, ruff, mypy and pyright clean, pytest 455 passed and 235 skipped (no database).
- [ ] **3. In each worktree:**
  - `/piv-plan-implementation` for its ticket, with the plan in `.claude/plans/`;
  - I review each plan **before** implementation starts;
  - `/piv-implement`, then `/piv-validate`, then `/piv-create-pr`, then `/piv-review-pr`.
- [ ] **4. Migration numbers set up front:** T5 → `0006`, T8 → `0007`, T7 → `0008`.
  - Each starts with `down_revision = "0005"`.
  - Each is re-chained when it merges, and `alembic check` must pass after every merge.
- [ ] **5. Merge order** (`/worktree-merge`, with validation after each merge):
  1. T5, which owns the runner and the stage-1 registration;
  2. T8, the smallest;
  3. T7, which adds `lpe manifest dry-run` and the `activate` gate.
- [ ] **6. After the merge,** plan T9 against the real T7 and T8.

**Risks:**
- T5 and T7 can both touch `app/sourcing/` (the runner and the re-source suppression check). Each plan has to name which files it edits there.
- T7 changes `manifests/` (the `activate` gate), and T12 also lives there. That doesn't clash with T5 or T8.
- Postgres port 5433 is taken. Three worktrees need three test databases: 5434, 5435 and 5436.

**Step 1 changed from the plan:**
- **No shared list.** A stage registers by **being a file**: `app/tools/<PipelineStage value>.py` exporting `STAGE`,
  found by `registered_stages()`. A "one-line append" to a shared registry would conflict whenever three
  branches append at the same spot.
- **Where the contract lives.** It is in `app/tools/registry.py`, not `__init__.py`: the structure guard rejects a
  package whose only module is `__init__.py`.
- **Tests:** 7 new, 689 passed with the database; ruff, mypy and pyright are clean. A mutation check showed that
  the three guards (missing `STAGE`, misnamed stage, broken import) are each caught by a test.


## PR #17 review findings: fix all four Lows (2026-10-10)

Review: `.claude/code-reviews/pr-17-review.md`. Triage: all four fixed in this PR, since the Wave 5 worktrees are cut from it.

- [x] **L1.** A non-enum `STAGE.stage` gives an `AttributeError` from `.value`. Check it is a `PipelineStage` first, and add a test.
- [x] **L2.** The real-package test is trivially true. Also assert that no stage is registered twice.
- [x] **L3.** T5's `Files:` line in the tickets still lists `app/tools/__init__.py`.
- [x] **L4.** Mark the step 1 checkbox in Wave 5 as superseded by its "changed from the plan" note.
- [x] Validate, commit, push.

**Review:** 690 passed (1 new test, and one assertion added to an existing test); ruff, mypy and pyright are clean.
**Worked:** the L1 test was written first and failed with the exact `AttributeError` before the fix.
**Didn't:** a direct `isinstance(exported.stage, PipelineStage)` would trip Pyright strict's unnecessary-isinstance
check, because the Protocol already types `stage` statically. Reading it back as `object` via `getattr` matches the `STAGE` lookup above it.
**Improve:** a runtime-checkable Protocol proves only that attributes exist. Every attribute the registry reads
from a loaded module needs its own runtime check.


---

# T5 — pipeline, `search_registry`, FMCSA adapter: plan (2026-10-10)

**Plan:** `.claude/plans/t5-pipeline-fmcsa.md`, **awaiting human review before `/piv-implement`** (Wave 5 step 3).
**Branch / worktree:** `feat/t5-pipeline-fmcsa` · test Postgres on **5434** · migration `0006_sourcing_pool`.

**Decided with the human while planning:**
- The backlog is a new `sourcing_pool` table keyed `(vertical, registry_id)`. A failed run's batch returns to the pool.
- **T5 fetches, T7 decides.** QCMobile and revocations are stored as cited `CandidateFields.source_records`. T5
  drops nothing after the pool. The plan's *Contract with T7* (where rule fields live, `str|int` values, null
  semantics, the suppression key) must be read by T7's plan.
- Census predicate rules are pushed down to SoQL in T5. `allowToOperate` is left for T7.
- `lpe sourcing run` is added as the manual entry point before T10.

**Found while planning (research 2026-10-10):**
- FMCSA moved to **Motus** on 2026-05-14. The legacy revocation dataset freight v3 declares (`rwr4-5nkg` /
  `sa6p-acbp`) is **frozen**. T5 binds only Motus RevokeSuspend `wb4f-neki`.
- [ ] **Human, before the first live run:** freight v4 with revocations → `https://data.transportation.gov/d/wb4f-neki`
  (and consider Motus Carrier `inys-ebih` for authority history)
- [ ] **Human:** get the FMCSA webKey (Login.gov). Without it, runs end `degraded`. Then capture one real
  `/carriers/{dot}` response to settle `allowToOperate` vs `allowedToOperate`
- [ ] T7's plan confirms or objects to the pushdown null semantics

**Closes deferred items:** #2 (`source_url` URL shape) · T4 review decisions 3 and 4 (crash path on a fresh
session, DB-clock and conditional finish, stale-run reaper, `run_id` in the log context, `usdot:` namespacing).

## T5 implementation (2026-10-10)

- [x] Plan executed task by task on `feat/t5-pipeline-fmcsa`; report at `.claude/reports/t5-pipeline-fmcsa-report.md`
- [x] Level 4 checked **before** coding, live and read-only: SoQL `contains()` and `::number` work; v3's `$where` → **4,464**; Motus `usdot_number` unpadded
- [x] Validation: ruff, format, mypy, pyright clean; **816 passed, 0 skipped** with the DB (690 → 816); one migration head `0006_sourcing_pool`; `alembic check` clean
- [x] Mutation check: 10 of 11 deliberate breaks caught (never-batched-twice, failed-run returns batch, rollback before finish, portability, best-first order, conditional finish, webKey in citation, stop after auth failure, reaper)
- [x] Commit (`d4ed48f`), PR #21, review (`.claude/code-reviews/pr-21-review.md`): approve, 0 Critical/High, 1 Medium, 5 Low; merged on the human's call
- [x] **M1** — fixed on `fix/t5-allow-degraded` (section below). Was: **decide before the first live run:** a `degraded` run keeps its batch, so with no webKey every live run would burn 150 candidates without `allowToOperate`. Recommended: refuse to batch when a recognised lookup source is unavailable, unless `--allow-degraded` is passed
- [ ] PR #21 Lows, deferred: L1 orphan `running` if `ManifestService.get` fails after `start_run` · L2 unbound sources silent in the run output · L3 webKey as `SecretStr` and quiet the httpx logger · L4 build `PoolSelection` before commit · L5 weak tests
- [ ] Untracked `.claude/plans/t8-route-clustering.md` sits in this worktree — not T5's; left alone, not committed

### Review
**Worked.** Hitting the live public endpoints before writing code (four `curl`s) turned the plan's top three risks into facts, and the
fixtures copy real shapes. Mutation testing caught one test that could not fail as written (the "zero-padded" join) and one design point
the plan overstated (below).
**Didn't.** The one surviving mutation: finishing on the *same* session after the rollback also works, so no test can show the fresh
session is needed — it only matters when the rollback itself fails (dropped connection). Kept as defence, docstring corrected, not claimed
as tested. Two lint-guard surprises cost a round each: the event-name regex (`action_state` has exactly one underscore) and a `# pyright: ignore`
written by reflex in a zero-suppression codebase.
**Improve.** Plans should name the event-name guard's regex when they list log events, and the session-factory fixture should live in
the root `tests/conftest.py` if a second package needs it.

---

# PR #21 M1: refuse to batch when a lookup source can't run, unless `--allow-degraded` (2026-10-10)

**Why:** a `degraded` run keeps its batch, and nothing re-looks those candidates up. With no webKey yet, every
live run would take 150 candidates without `allowToOperate` and move on. **Branch:** `fix/t5-allow-degraded` off `main` @ `ba5f76e`.

- [x] `app/sourcing/exceptions.py`: `SourceUnavailableError` (409). It names the source and the reason, and tells the person to fix it or pass `--allow-degraded`
- [x] `app/tools/search_registry.py`: `allow_degraded: bool = False`. After `bind_sources` and **before** the pull or pool refresh, raise if `bound.degraded` is non-empty, so the run is `failed` and no batch is taken. With the flag, today's behaviour. `with_batch_size` becomes `configured(batch_size=…, allow_degraded=…)`, which keeps the rest of the stage's configuration
- [x] Refused key mid-batch (`SourceAuthError`): the same rule. Without the flag, re-raise → run `failed` → the batch goes back to the pool. With it, today's behaviour (stop asking, `degraded`). *(decided by the human: fail the run)*
- [x] Sporadic per-candidate lookup failures (5xx after retries) stay `degraded` either way: a transient blip should not throw away a batch. Recorded as a known gap
- [x] `app/sourcing/cli.py`: `--allow-degraded` flag, with help text naming the cost (the batch is used up without that evidence)
- [x] Tests:
  - [x] no webKey → `failed`, no batch taken (the next run takes the same entries), zero census or QCMobile calls
  - [x] no webKey + flag → `degraded`, as today
  - [x] refused key mid-batch → `failed`, batch returned / with the flag → `degraded`
  - [x] CLI: refusal → exit 1 with one `error:` line naming `--allow-degraded`; flag → exit 0 with a warning
  - [x] mutation-check the guard
- [x] Docs: `app/sourcing/README.md` (the run section and the CLI), the T5 ticket note, the `CLAUDE.md` command line, and M1 ticked in this file
- [x] `/piv-validate` → commit → PR. 820 passed, 0 skipped (816 + 4 new); ruff, mypy and pyright clean; 4 of 4 mutations of the guard caught

# T8 — routing slice: DFW route clustering (2026-10-10)

**Plan:** `.claude/plans/t8-route-clustering.md`. **Branch / worktree:** `feat/t8-routing` · test Postgres on
**5436** (`lpe-test-pg-t8`; 5435 is T7's) · migration `0007_routing` (`down_revision = "0005_cadence"`, re-chain onto
T5's `0006` at merge).

**Decided with the human while planning:**
- Eligibility is a **verified address only**. T8 does not read T7's `disqualification`. Narrowing to qualified
  candidates is a **T9/T10 follow-up**.
- Storage is routing's own **`route_assignment`** table. `CandidateFields` and `stages.py` are untouched.

- [x] `route_max_doors` setting (default 12) + `.env.example`
- [x] `app/routing/schemas.py`, `clustering.py` (recursive balanced median bisection), and 16 unit tests
- [x] `app/routing/geocoder.py` (Census one-line JSON endpoint, 3 tries, injected transport and sleep), 11 tests over fixtures
- [x] `route_assignment` model + `0007_routing` + `env.py` registration; repository (replace, list), 5 DB tests
- [x] `RoutingService.cluster_run` (verified only; misses counted; all-failed raises), 9 DB tests
- [x] `app/tools/cluster_routes.py` exporting `STAGE`; registry and stage-contract tests (3)
- [x] Slice README, CLAUDE.md map, ticket note

**Review.** 734 passed with the database tier (0 skipped). ruff, format, mypy and pyright are clean, and `alembic check`
reports no drift. A live geocode of Dallas City Hall returned 32.7767, −96.7958, so x→longitude holds against real data.
**Worked:** the clustering function is pure, so determinism, caps and order-independence were proven exhaustively
(n = 1..60 × three caps) with no database. The DB tests could then stay about behaviour.
**Didn't:** a first draft of the service test carried a `# type: ignore`. It was caught before any run and replaced with
a typed helper.
**Improve / follow-ups:**
- [ ] **At merge:** re-chain `0007_routing.down_revision` onto T5's `0006_sourcing_pool`.
- [x] **After T5 merges:** T5 adds `StageResult.degraded_reason`. Routing should set it when
  `routing_geocode_failed > 0`, so a partial geocode shows on the run as `degraded` rather than only in the counts.
- [x] **T9/T10:** *(handed over: now in T9/T10 acceptance criteria)* route only qualified candidates, and decide whether to re-route after disqualification. Until then a
  batch of 150 makes ~13 routes, not 2.


## PR #19 review findings: fix M1–M3 and the cheap Lows (2026-10-10)

Review: `.claude/code-reviews/pr-19-review.md` (0 Critical, 0 High, 3 Medium, 6 Low). Triage: M1–M3 and L1, L3–L6 fixed in
this PR. The L2 composite foreign key is deferred to **#20**, because it needs `unique(run_id, id)` on T4's `candidate`
during a parallel wave; it is documented as service-enforced in the model docstring.

- [x] **M1.** An all-failed pass with any unreadable body committed an empty success and erased the run's routes. The
  guard now counts unavailable + unreadable and raises the last error *before* any write.
- [x] **M2.** `httpx.DecodingError` escaped unretried, and so did an out-of-range coordinate. `_get` now catches
  `RequestError`, and point construction sits inside the shape-error `try`.
- [x] **M3.** Tests added: all unreadable, a mix, an unreadable body counted as failed, and a failed re-run keeping the
  earlier rows.
- [x] **L1** eligible candidates paired with their address, so there is no unreachable skip. **L3** a `census` fixture
  closes every geocoder it handed out. **L4** a typed stub instead of the zero-argument lambda. **L5** tests for 429
  retried, transport error then success, and a corrupt body. **L6** `geocode_missed` moved to debug.
- [x] Validate, commit, push.

**Review:** 742 passed (8 new tests). ruff, format, mypy and pyright are clean; alembic shows no drift.
**Worked:** each fix was test-first. The three M1 tests and the two M2 tests failed with exactly the predicted
behaviour before the fix; the M1 log line showed `routing_clusters=0` committed as a success.
**Didn't:** a `*args, **kwargs` lambda is "partially unknown" under Pyright strict, so the L4 fix needed a typed
`def`. A fixture in `tests/routing/conftest.py` is not visible to `tests/tools/`, so the stage test closes its own mock.
**Improve:** the original all-failed test exercised only the one branch that worked (503s). Test a rule across every
input class it claims to cover, not just the first one that comes to mind.


## T8 follow-ups after merge: degraded on failed geocodes, hand-over to T9/T10 (2026-10-10)

PR #19 merged as `a218da9` (with `0007_routing` re-chained onto `0006_sourcing_pool`). Two of its three follow-ups land
here; the third, the composite foreign key, stays parked on **#20** until T7 merges.

- [x] `cluster_routes` sets `StageResult.degraded_reason` when `routing_geocode_failed > 0` ("1 of 3 geocode(s) failed;
  those candidates are on no route"), so the runner finishes the run `degraded`. Unmatched and ambiguous never degrade.
- [x] Tests: a partial failure is degraded, an unmatched address is not, and a clean run has no reason.
- [x] Tickets doc: the qualified-only rule added to T9's and T10's acceptance criteria, where their planners will read
  it. Routing README updated.
- [x] Validate, commit, PR.

**Review:** the reason is computed in the stage from the service's counts, so `RoutingService` is unchanged.
**Worked:** test-first. The degraded test failed (no reason) before the change and passed after.
**Improve:** a decision that binds a later ticket belongs in that ticket's acceptance criteria from the start, not
only in the ticket that made it.

**PR #25 review** (`.claude/code-reviews/pr-25-review.md`): approve, 4 Low. Fixed L1 (the unmatched test now also
scripts an ambiguous match and asserts `failed == 0` and no reason) and L2 (one `_run_stage` helper replaces the
three copies of setup). L3 wording and L4 key coupling left as noted; both optional.


## QCMobile field spelling: `allowedToOperate`, verified live (2026-10-10)

With the webKey in hand, one live `/carriers/7989` call settled T5's open question: QCMobile says `allowedToOperate`,
not the docs' `allowToOperate`. Freight v4 (`9c2d4a48…`, Motus revocations) kept the wrong spelling, so its
`not_allowed_to_operate` rule would never fire. **Freight v5 (`6454f442…`) is the draft to activate**: the field
renamed, and `authority_revoked` cited to Motus. The adapter stores fields as returned, so no code change was needed.

- [x] Fixture `qcmobile_carrier.json` rebuilt on the live key set (identity and values made up): `allowedToOperate`,
  `isPassengerCarrier` as `"N"`, no `outOfService`, the live `_links`.
- [x] New fixture `qcmobile_webkey_not_found.json`, the live 404 for a bad key, added to the refused-key cases.
- [x] The bool-skip assertion moved to its own test, since the live record has no booleans.
- [x] Builders, schema and socrata tests, docstrings, README contract, config comment (stale since M1), docs renamed.
- [x] Validate, commit, PR.

**Also seen live:** an unknown USDOT is `200 {"content": null}` (matches the fixture); a missing key is a 404 saying
"Must provide Webkey".


## Freight v5 → first live batch → v6 active; doc follow-ups (2026-10-10)

- [x] Freight v5 (`6454f442…`) activated. First run failed in `cluster_routes`: dev lacked `0007_routing`. The failed
  run handed its batch back, and the rerun took the same 10. Applied `0007`; run `f033aebe` completed: pool 4,464,
  10 batched, QCMobile 10/10 found, 0 revocation matches, routing 10 `unverified_address` (no T6 yet), $0.00.
- [x] 4 of the 10 had QCMobile `brokerAuthorityStatus` `I`, and 1 had every authority field null. Freight v6
  (`0cc09930…`) adds `broker_authority_not_active` (`not_equals 'A'`, so it fires on absent too) and is ACTIVE.
- [x] Doc follow-ups from the PR #26 review: L1 (`fmcsa.py` "a v4 is needed"), L2 (README "would never have
  matched"), and the T5 ticket note now names v6 as active. The review file is committed.

**Worked:** the failed-run path (batch returned, same 10 re-taken) held on its first live outing.
**Didn't:** a run needs every merged migration on dev. T8's `0007` landed between activation and the run.
**Improve:** run `alembic upgrade head` on dev as part of every merge that adds a migration, not at first use.
**Open:** PR #26 L3, whether the QCMobile scalars (incl. `ein`) are stored whole or deny-listed. Needs a decision.


## Drop `ein` from the stored QCMobile record (2026-10-10)

PR #26 review L3, decided by the owner: the QCMobile adapter kept every scalar, so each looked-up carrier's EIN was
stored in `source_records`. Now `_QCMOBILE_NEVER_STORED = {"ein"}` drops it in `_scalars`, whatever its type.

- [x] `fmcsa.py`: deny-list plus docstring. README contract: "never stored; no rule may read it".
- [x] Test: an int or string EIN never reaches the row, the serialised record or a log line. It fails without the fix.
- [x] Validate, commit, PR.

**Open:** the 20 candidate rows already in dev (runs `61aadfb4` and `f033aebe`) still carry `ein`. Scrubbing them is a
separate, irreversible data write and needs the owner's go-ahead.


## T7: qualification slice, planned (2026-10-10)

Plan: `.claude/plans/t7-qualification.md`. Branch `feat/t7-qualification`, test DB on port 5435, migration `0008`.
**Decided (human, 2026-10-10):**
- T7 owns the evaluator and wires it into T5's backlog at merge.
- The dry-run reads local bulk-file extracts.
- `classify_rollup` gets WebSearch + WebFetch, and the read tracker moves to `app/shared/`.
- The M6 accuracy bar uses replay offline plus an opt-in `live` eval.

- [x] **Plan reviewed by the human.** The human said "go ahead" on 2026-10-10. Assumptions A1–A8 stand
      as written.
- [x] Phase 1: the read tracker moved (split into `page_reads` and `agent_reads`) · rule `source` · dry-run record shapes · `CandidateFields.priority` · qualification schemas
- [x] Phase 2: evaluator · scoring · dry-run (pure, tested first)
- [x] Phase 3: migration 0008 · disqualification + suppression · `activate` requires a recorded dry-run
- [x] Phase 4: judgment node (replay-tested) · `app/tools/classify_rollup.py`
- [ ] Phase 5: ~~`lpe manifest dry-run` · live eval marker · structure allow-list · docs · validation~~ done · **PR not yet opened**
- [ ] Phase 6 (after T5 and T8 merge): re-chain 0008 · wire `apply_predicates` and suppression into T5 · end-to-end two-run test
- [ ] Human: dry-run freight v3 on the real census extract must reproduce 4,518 → 4,449, and the human supplies ≥20 labelled local fire companies

**Review (implementation, 2026-10-10):** 837 passed and 2 skipped (the paid live eval). ruff, mypy and pyright
are clean, and `alembic check` shows no drift. Report: `.claude/reports/t7-qualification-report.md`.
**Worked:** the pure core (evaluator, scoring, dry-run) went first and has no I/O, so it was tested to exact
counts before any database or SDK code existed. A manual dry-run of the seeded freight v1 flagged its dead
rule exactly as the hand check had.
**Didn't:** the existing log-naming guard caught four event names (two underscores in the last segment)
only at the full-suite run. Running the whole suite once per phase, not just per slice, would have caught
them earlier.
**Improve:** a judged-but-unscored candidate is judged again on a retry. Add a "judged" marker if retries
turn out to be common.

## PR #18 review fixes (2026-10-10)

Review: `.claude/code-reviews/pr-18-review.md` (1 High, 2 Medium, 6 Low). **Triage (human):** fix H1, M1 and M2,
plus L1, L2, L3, L5 and L6; defer L4 (#22) and checking quotes against fetched text (#23).

- [x] **H1.** A manifest with no `bulk_file` source (fire) could never be activated. Dry-run now needs an extract
      for every bulk source and none otherwise; with none, every predicate is recorded `not_evaluable_offline`,
      and the CLI says NOTHING was checked against data. `--source-file` is now optional.
- [x] **M1.** The registry record can no longer back a fired judgment rule, only a signal answer.
- [x] **M2.** Google Maps citations are refused in the gate (`is_google_maps` is now public), and a refused
      `priority` write counts as `judgment_failed` instead of stopping the batch.
- [x] **L1** the BOM test asserts `row_id_column` · **L2** blank CSV lines are skipped · **L3** repeated header
      columns are refused · **L5** a judgment-disqualified candidate gets no `priority` · **L6** the inverted test
      rule is now `not_allowed_to_operate` (`equals "N"`), with `is_true` documented
- [x] Mutation-checked: re-introducing each bug (H1, M1, M2 ×2, L1, L2, L3, L5) fails its new test.


## T7 Phase 6 (task 28): wire the evaluator into the pipeline (2026-10-10)

`main` (T5, T8, #26–#28) merged into `feat/t7-qualification` as `a1448b3`, with `0008` moved onto `0007_routing`
(task 27): 1,036 passed. Task 28 as written predates T5. Its "interim filter in the pool build" doesn't exist,
because T5 pushes census rules into SoQL instead. Re-scoped to how T5 actually works.

**Decided (owner, 2026-10-10):**
- **Null semantics:** on a *found* record, a missing or blank field **fires** `not_equals`, `not_in_set` and
  `not_contains`, matching T5's SoQL pushdown, so the dry-run and the live pool agree. A missing *record* (never
  looked, lookup failed, or QCMobile found nothing) stays `not_evaluable` for every operator.
- **Placement:** the free predicates run at the **end of `search_registry`** (stage 1), before any paid step (D8).
  `app/tools/` calls `QualificationService`, so `sourcing/` still never imports `qualification/`.

- [x] `rules.py`: the new missing-field rule for the three negated operators; module docstring; `test_rules.py`
  cases (each negated op fires on a missing field; positive ops stay `not_evaluable`; a missing source stays
  `not_evaluable` for all).
- [x] `dry_run.py`: confirm it calls the same evaluator. Re-pin any funnel counts the semantics change moves, and
  say why in the test.
- [x] `qualification/records.py` (new): `records_from(fields) -> (RecordSet, source_urls)`. One-row sources become
  `{field: str(value)}`. `rows=()` and multi-row sources (revocations) are left out; they are the judgment node's.
  Each source's citation URL feeds `disqualify_by_predicates(source_urls=…)`.
- [x] `tools/search_registry.py`: after `record_candidates`, run `disqualify_by_predicates` per candidate. Before
  selection, pass `suppressed_registry_ids(vertical, pull ids)` into `refresh_pool_and_select(exclude=…)`. New
  counts: `qualification_disqualified`, `qualification_not_evaluable`, `pool_suppressed`.
- [x] `sourcing/service.py`, `sourcing/pool.py`: `exclude` on selection. The pool row stays; it just isn't selected.
- [x] Evidence text for a missing field: `brokerAuthorityStatus absent`, not `=None`.
- [x] Tests:
  - the two-run test. Run 1 disqualifies a QCMobile `brokerAuthorityStatus 'I'` candidate and then fails, so its
    batch goes back. Run 2 takes the rest of that batch but not the suppressed one.
  - a candidate with no QCMobile record is never disqualified by a QCMobile rule.
  - the "one evaluator" grep guard.
  - `source` routing on a stage run.
- [x] Docs: the sourcing README's *Contract with T7* (confirmed, with the owner's decision), the qualification
  README, the T7 plan's AMENDMENTS, the ticket note, and the PR #18 body.
- [x] `/piv-validate`, commit, push, re-review PR #18.

**After merge (data, not code):** freight v7 sets `source: fmcsa_qcmobile` on `not_allowed_to_operate` and
`broker_authority_not_active`. Without it they read the census record and never fire. Then `lpe manifest dry-run`
(T7's activation gate) and activate. Dev Supabase needs `0008` (`alembic upgrade head`).

**Review:** 1,081 passed, 2 skipped. ruff, format, mypy and pyright clean. Mutation check 6/6.
**Worked:** tracing a v6 run through the new code *before* running it found the one-run backlog wipe-out
(a QCMobile rule with no `source` reading the census, absent on every record, firing everywhere). The guard
now refuses that run before taking a batch.
**Didn't:** the plan's "one evaluator" grep could never pass beside T5's SoQL translation. It was replaced
by a parity test that compares what the two do rather than counting them.
**Improve:** when a semantics change widens what fires, look for the inputs that make it fire on *everything*.


## PR #18 Phase 6 review fixes — M1, M2, L1 (owner approved 2026-10-11)

- [x] **M1, the batch-wide circuit breaker.** `rules.check_batch(results)`: if one predicate rule fires on at least
  `TRIP_SHARE` (90%) of the batch candidates that have a record for its source, with at least `MIN_SAMPLE` (5) of
  them, raise `BatchWideDisqualificationError`. `QualificationService.disqualify_batch` evaluates the whole batch,
  checks it, and only then records. The run fails and hands its batch back, so nothing is suppressed.
- [x] **M2.** Refuse a predicate rule routed to a join source (revocations) before the pull.
- [x] **L1.** `check_shape` every predicate rule before the pull, not inside the first disqualification.
- [x] Tests: unit tests for `check_batch` (trips, below sample, under share, absent source does not count); wiring
  tests (a misspelled QCMobile field trips and suppresses nothing; a join-routed predicate and a malformed rule
  refuse with no request made).
- [x] Docs: the review file's resolution, the sourcing README's T7 contract, the T7 report. Then validate, commit and push.

**Review:** 1,087 passed, 2 skipped. ruff, format, mypy and pyright clean. Mutation check 5/5.
**Worked:** evaluating the whole batch before recording anything made the breaker a pure function over outcomes,
easy to unit-test.
**Didn't:** the first missing-source test passed with or without the fix. The mutation check caught it, and the
test was rewritten so unknown carriers must neither dilute a trip nor make up the sample.
**Improve:** for a guard, test the direction the guard tightens, not only the direction it loosens.

## Dry-run row id (2026-10-11)

The freight v8 dry-run labelled census samples by `mcs150_date`: Socrata's export leads with it, and the dry-run took
the first column.

- [x] `qualification/dry_run.py`: `_row_id_column` takes the first column named `id` or ending in `_id`, `_number`
  or `_no`, falling back to the first column. Chosen by name, so no source is named in code.
- [x] Tests: Socrata column order gives `dot_number`; with no identifier-like column, the first column is used.
- [x] Checked against the real extracts: census gives `dot_number`, revocations gives `docket_number`.

**Review:** 1,089 passed, 2 skipped; ruff, mypy and pyright clean. **Trade-off:** a name heuristic can pick an
id-like column that isn't the key (a `phone_number` before the real id). It's only a label, and the report prints
the column it used. A `--row-id SOURCE=COLUMN` override can follow if a source ever needs one.


## Issue #20: a routed (or disqualified) candidate must belong to its run, enforced in the database (2026-10-11)

Issue: https://github.com/sandeepjunaghare/my-dynamous-muse/issues/20 (deferred from PR #19 review, L2). Wave 5 has
merged (T5 #21, T8 #19, T7 #18), so `candidate` is safe to change. T7's `disqualification` has the same gap: separate
`candidate_id` and `run_id` FKs, and `run_id` means the candidate's run (`disqualified_candidate_ids(run_id)`).

- [x] Branch `fix/candidate-run-scoped-fks` off main.
- [x] `0009_candidate_run_scoped_fks`, hand-written, revising `0008_qualification`:
  - `candidate`: add `uq_candidate_run_id_id` = `unique(run_id, id)` (the composite FK's target).
  - `route_assignment`: replace `route_assignment_candidate_id_fkey` with `fk_route_assignment_run_candidate`,
    `(run_id, candidate_id) → candidate(run_id, id)`.
  - `disqualification` (in scope, decided 2026-10-11): the same, as `fk_disqualification_run_candidate`.
  - The `run_id → sourcing_run` FKs stay. Downgrade reverses every step.
  - Existing rows that break the rule make the upgrade fail loudly, which is wanted: there should be none.
- [x] Models declare the same constraints (so `alembic check` stays clean); `RouteAssignment`'s
  "service-enforced" docstring becomes "database-enforced".
- [x] Tests, test-first: a row pairing run A with run B's candidate is refused with `IntegrityError` naming the
  constraint (route_assignment and disqualification); the existing round trips still pass.
- [x] CLAUDE.md alembic line gains `0009`; validate; PR with "Closes #20".

**Review:** 1,091 passed, 2 skipped (the paid live eval); ruff, mypy, pyright clean; `alembic check` clean after
upgrade, after a downgrade/upgrade round trip, and on a fresh 0001→0009 build.
**Worked:** test-first. Both new tests failed with "DID NOT RAISE" before the migration. The names of the keys being
replaced were read from a migrated database rather than guessed: Postgres named them `<table>_candidate_id_fkey`.
**Note:** `alembic upgrade head` on the dev and prod Supabase projects will refuse if any existing row already pairs
a run with another run's candidate. None should exist; if one does, the upgrade names it.



## Seam PR before T6 ∥ T9: the owner field and the promotion contract (planned 2026-10-11)

T6 fills the owner; T9 writes it to a HubSpot Contact. Agreeing the field first stops T9 planning against a guess,
as the `app/tools/registry.py` seam did for Wave 5. Decided 2026-10-11: name + title; promotion requires identity +
verified + owner; headcount band deferred to T6 (T6 merges first, T9 rebases onto it).

**Guard revised against live data.** "Owner name ≠ legal/dba name" was checked on FMCSA census TX brokers (14,347
with an officer): 480 have officer = legal name (sole proprietors, e.g. `JAMES OEHLKE`), 43 have officer = dba (the
person's own name), and only 17 are the E18 failure (`KZ TRANS INC`). Name equality would refuse real owners, so
the guard refuses a **legal-entity designator** in the name instead.

- [x] Branch `feat/owner-field-seam` off a fast-forwarded main.
- [x] `app/sourcing/schemas.py`: frozen `Principal(name: str, title: str | None = None)`. `name` stripped and
  non-blank, kept as the source stated it (no first/last split; that is T9's write-time concern). A validator
  refuses a name containing a whole-word entity designator (LLC, L.L.C., INC, INCORPORATED, CORP, CORPORATION,
  LTD, LLP, PLLC, LP), with a message naming E18.
- [x] `CandidateFields.owner: ProvenancedValue[Principal] | None`, its docstring saying who fills it and how
  (census `company_officer_1` first, `bulk_file`; the judgment node only where that is absent). The existing D13
  guard already covers it (no Google Maps citation).
- [x] `app/sourcing/stages.py`: `FIELD_OWNERS["owner"] = resolve_owner`; update the stage docstring.
- [x] Tests (test-first): `test_stages.py` resolve_owner owns `owner` (the coverage test fails until the row
  exists); `test_schemas.py` round trip, blank refused, each designator refused, sole-proprietor name equal to
  legal name accepted, D13 citation refused, `unprovenanced_fields` lists `owner`.
- [x] Docs: T9 ticket states the required-for-promotion set (registry_id, legal_name, address, phone,
  business_check, owner) and why (cadence is keyed on a contact; no owner → stays in pool, counted); T6 ticket
  states it writes `owner` and owns headcount band's shape; sourcing README field table; drop "owner" from the
  `CandidateFields` "T6's to add" docstring line.
- [x] Validate (`/piv-validate`); no migration (JSONB). Commit, PR.

**Review:** 1,118 passed, 2 skipped (DB tier on); ruff, format, mypy, pyright clean; `alembic check` clean on the
test DB (no migration: JSONB). One DB-tier test hard-coded the unprovenanced tuple and gained `owner`.
**Worked:** checking the approved guard against live census data before writing it. Name equality would have
refused 480+ real sole-proprietor owners and still passed `I.N.R TRUCKING LLC`.
**Didn't:** I guessed the test DB port at first; 5433 is Langfuse's Postgres, and the project's is `lpe-test-pg` on 5434.
**Improve:** the CLAUDE.md test-DB recipe says 5433, which clashes with Langfuse here; worth saying 5434.


## PR #31 review fixes (2026-10-11)

- [x] M1: dotted LP/LLP/PLLC and `LIMITED`; CO/LC/PC excluded on purpose, with a test pinning that.
- [x] M2: a refused census officer counts as absent, so the judgment node runs for it, caught per candidate (T6 ticket, README, `stages.py`).
- [x] L3: Unicode-aware letter edges. L4: dated count moved out of the docstring.
- [x] L1 and L2 carried into the T6 ticket.

**Review:** 1,127 passed, 2 skipped; all checks clean. The regex run over all 14,347 TX broker officers refused 16, all
companies. **Worked:** writing the failing cases first, then checking the whole real column rather than samples.

## Freight v9 DRAFT, adds Places (2026-10-12)

- [x] Created freight **v9 DRAFT** `e0d32bec-fe5d-4d1a-a341-7f99917bcad7` on dev: v8's body (`11601d3b…`) plus source
  `places` (`web_lookup`, `https://places.googleapis.com/v1/places:searchText`, cited to the Places docs,
  `manual_research`), `terms` cleared. Created through `ManifestService.create_draft` by a one-off scratchpad script.
- [ ] Human: `lpe manifest dry-run e0d32bec-… --source-file fmcsa_company_census=<census.csv>`, then
  `lpe manifest activate e0d32bec-… --accept-terms fmcsa_company_census,fmcsa_qcmobile,fmcsa_revocations,places`
  (Places accepted on the D13 basis).
- **Blocker found:** `Settings` is `extra="forbid"` and main has no `google_places_api_key` field (T6 adds it), so
  with `GOOGLE_PLACES_API_KEY` in `.env`, every `lpe` command on main fails at startup. Comment the line out until T6
  merges, or land T6's config field first.

---

# T6 — planned: enrichment stages `verify_business` + `resolve_owner` (2026-10-12)

**Plan:** `.claude/plans/t6-enrichment.md`. **Branch / worktree:** `feat/t6-enrichment` (off `752a994`) · test
Postgres `lpe-test-pg-t6` on **5436** (T9 is on 5437) · **no migration** (JSONB; head stays `0009`).
**Status:** planned, waiting for the human to answer OQ-1…OQ-5 before `/piv-implement`.

**Measured while planning (live census, read-only, 2026-10-11, freight v8 predicates, 4,462 DFW rows):**
- `company_officer_1` citable (passes `Principal`) for **3,008 (67.4%)**. Refused: 5. `company_officer_2` rescues 2.
- Email present for 2,976, but **only 1,080 (24%) on a business domain**. The rest is free-mail (gmail 1,344…),
  and ~45 are shared process-agent or franchisor domains. The docs' "website from email domain (67%)" is ~3× high.
- **Freight v8 (ACTIVE) declares no Places source**, so a freight v9 declaring Places must be activated first.

**Open questions for the human** (recommendation in bold; the plan is written to the recommendations):
- [ ] OQ-1 website beyond the email domain: **`classify_rollup`'s existing call reports the fetched homepage**
      (vs. email only; Brave API, whose terms forbid storing results; SDK WebSearch, which breaks D1)
- [ ] OQ-2 record "checked, not found": **no, count only** (never a marker inside `business_check`, which would
      pass T9's gate)
- [ ] OQ-3 headcount band: **`HeadcountBand(low, high|None)`, answered by `classify_rollup`'s call, owned there**
- [ ] OQ-4 SOS/filing source: **none in T6**; a Texas Comptroller API spike before T10 (free and keyed, limits unverified)
- [ ] OQ-5 **skip both paid judgment steps for candidates Places did not verify** (T9 cannot promote them)

**Derived, flag if wrong:**
- A1 reorder: `classify_rollup` before `resolve_owner`, per D8 (2026-10-09).
- A2 the census adapter fills `owner` and `email`; `has_principal` uses `principal_or_none` (L1).
- A3 no Places source, or no key, refuses the run unless `--allow-degraded`.
- A8 `PlaceCheck.checked_address`.

**Human, before the first run:** a Google Places API (New) key (`GOOGLE_PLACES_API_KEY`, Pro tier, 5,000 free
calls a month) and freight v9 with a `places` source: dry-run, then `activate --accept-terms …,places`.

**Finding (not T6's to change):** `classify_rollup` raises at its call cap, and its docstring says "degraded",
but the runner finishes the run **failed**.

---

## T6 PR A implemented: `verify_business`, the reorder, the census owner and email (2026-10-12)

**Scope** (plan *AMENDMENTS* item 2): tasks 1–11, 20, 21, their docs (part of 23) and full validation (24).
OQ-1…OQ-5 all went with the recommendations. PR B (tasks 12–19, 22, and amendment 3) is not started.
Branch `feat/t6-enrichment`, worktree `worktrees/t6`, test Postgres `lpe-test-pg-t6` on 5436. Not pushed.

- [x] 1 `RunCost.charge`: the cap check and the record in one call (closes deferred #6)
- [x] 2 `principal_or_none` / `has_entity_designator`, `PlaceCheck.checked_address`, value-compared
      `has_verified_address`, `HeadcountBand`, `email` + `headcount_band`, `PlacesEvidence` moved to sourcing
- [x] 3 stage reorder (D8): `… verify_business → classify_rollup → resolve_owner …`; owner rows for the new fields
- [x] 4 settings: Places list price, owner-node breakers, `max_places_calls_per_run > 0` (the key was already on main)
- [x] 5 the census adapter fills `owner` (via `principal_or_none`) and `email`; `has_principal` uses the same test
- [x] 6 `http.post` on the shared retry loop (reads only; headers never logged)
- [x] 7–8 `sources/google_places.py`: Pro-only client, bad-key detection, binding by declared source, the matcher
- [x] 9 `website.py` + `shared_email_domains`: free-mail and shared domains refused, one homepage fetch
- [x] 10 `StageContext.places`, one dict per run, shared by every stage
- [x] 11 `verify_business` (stage 2), with the refusal, the breaker and the stored-row D13 assertion
- [x] 20 `--allow-degraded` reaches `verify_business`
- [x] 21 D13 structure guard (call site, Pro mask, no Places shape in a field or a column)
- [x] 23 (PR A part) CLAUDE.md map, `app/sourcing/README.md`, `adding-a-vertical.md`, tickets (T6 built note, T9
      hand-over), architecture (*Boundaries*: 24%, the checked address)
- [x] 24 validation: ruff, format, mypy, pyright clean; pytest **1262 passed, 2 skipped** with the DB (offline
      901 passed, 363 skipped); `alembic check` no drift, head still `0009`; zero suppressions. Mutation checks:
      all 7 applicable caught (mask gains `websiteUri`; display name copied into the check; the `removed` filter
      dropped; `search_registry` owns `owner`; `has_verified_address` ignores the address; a fresh dict per stage;
      the breaker caught without stopping). The two owner-node mutations are PR B's.

### Review

- **Worked:** the plan's patterns were all in the codebase (T5's refusal, T8's MockTransport tests), so the stage
  went in with no design surprises. Running the mutation list as one script that reverts with `git checkout` was
  quick and left the tree clean. Committing per phase kept the commits atomic, including splitting `stages.py`
  into the owner rows (with the schema) and the reorder.
- **Didn't:** the sandbox's writable `.` is the main checkout, not this worktree, and heredocs fail inside it, so
  every scripted edit needed the sandbox off. One `ruff format --check` failure was masked by a `| tail` in a
  chained command and needed an amend of an unpushed commit.
- **Improve:** a sourcing-wide `MockWeb` is now in `tests/sourcing/conftest.py`; PR B's end-to-end run should
  reuse it rather than fork one. The plan's matcher text is ambiguous on a census street with no leading number
  ("required only when it starts with digits" vs "a PO box can never match"). **Decided 2026-10-12: a PO box
  never matches**, and `search_query` treats it as uncheckable, so no Places call is paid for it.

**Divergences:** the channel test lives in `tests/sourcing/test_places_channel.py` (it needs that suite's
`session_factory`), not `tests/tools/`. `tests/sourcing/builders._source` became public `a_source`. The blank-key
test sits with the Places adapter tests rather than in `tests/core/test_config.py` (core tests should not import a
sourcing adapter). The end-to-end five-stage run in *Testing strategy* is PR B's: it needs both judgment nodes.

**Human, Level 4 (not run here):** set `GOOGLE_PLACES_API_KEY` in `.env`; dry-run and activate freight v9
(`e0d32bec`) with `--accept-terms fmcsa_company_census,fmcsa_qcmobile,fmcsa_revocations,places`; then
`uv run lpe sourcing run --vertical freight --batch-size 10` and check `places_verified`, `website_found`, the
`places_lookup` cost (≤ 10 calls), and that no stored candidate holds a Places display name or formatted address.
**Until v9 is active, a freight run refuses at `verify_business`** (pass `--allow-degraded` to run without Places).

## PR #32 review fixes (2026-10-12)

Scope (owner): all findings, H1–H3, M1–M3, L1–L3. H3 approach (owner): (a) stricter name overlap, no pool data.

- [x] H1: the homepage check catches `httpx.InvalidURL` and `ValueError` (`bad_url`); every parse is inside the guard.
- [x] H2: IP-address email domains refused; each hop fenced (`https`, own host) before it is requested; status and
  headers only via `stream`; the whole check bounded by `asyncio.timeout(10)`. Not fenced, and documented: a domain
  whose own DNS points at a private address.
- [x] H3: the street number must start `formattedAddress`; the name needs all distinguishing words of a 1–2 word
  name, two of a longer one (`_MIN_SHARED_WORDS`). No trade words in code.
- [x] M1: one `_checkable` precondition shared by `search_query` and `match_place`.
- [x] M2: a live match beats a closed one listed ahead of it.
- [x] M3: `PlaceCheck`'s fields pinned; the adapter importer scan widened to all of `app/`.
- [x] L1: CLI help names the paid Places step. L2: `VerifyBusinessStage.preflight` refuses from the manifest before
  the census pull; the CLI calls it, and the stage's own refusal stays as the backstop (T10 should call it too).
  L3: the breaker docstring says a retry across runs pays again.

**Review:** 1,282 passed, 2 skipped (DB tier on 5436); 921 without the DB; ruff, format, mypy, pyright, `alembic
check` clean. Each new test failed first; both widened guards were mutation-checked.
**Worked:** reproducing H3 before fixing it. The fix then broke one existing test, which had been passing *because*
of the bug ("Alpha Freight" verified against "Acme Freight" on the word FREIGHT).
**Didn't:** two of the planned `bad_url` reasons were wrong. httpx parses `https://x:abc/` and `//[bad` leniently, so
those cases end as `other_host` or a transport error. Still `None`, never raised, which is the property that matters.
**Improve:** the `Stage` protocol has no preflight, so the CLI special-cases `VerifyBusinessStage`. T10 is the point
to decide whether every stage gets a `preflight(manifest)` hook.

## PR #32 round-2 review fixes (2026-10-12)

Scope (owner): M1–M3 and L1–L3; L4 deferred to the Level 4 live run (it needs live data).

- [x] M1: `email_domain` refuses a domain whose TLD does not start with a letter, so short-form IPs (`127.1`,
  `0x7f.1`, `169.254.43518`) are refused too; `ipaddress` dropped.
- [x] M2: `_imports_from` resolves `from pkg import google_places`, aliases and relative imports against the
  file's package. Its own spelling tests; the old matcher misses all four new spellings (mutation-checked).
- [x] M3: docs say two or more distinguishing words are needed to tell a neighbour apart; the one-word limit
  (`AJ LOGISTICS LLC`) is pinned by a test.
- [x] L1: a hop off port 443 is `other_host`. L2: hosts compared as `raw_host`, so `xn--` domains work, and the
  origin is kept in its ASCII form. L3: the query uses the DBA only if it has a distinguishing word.
- [ ] L4 (deferred): does requiring the address to start with the street number miss listings where Google puts
  a building name first? Count `places_not_found` against the raw results during the Level 4 run.

**Review:** 1,304 passed, 2 skipped (paid live eval; DB tier on 5436); ruff, format, mypy, pyright, `alembic check`
clean. Each new test failed first.
**Didn't:** comparing raw hosts let `acme[.test` through the fence, because httpx percent-encodes it the same way
on both sides. Fixed by refusing a `%` in the host as `bad_url` before any request.
**Improve:** a fence that compares two values httpx built can't catch anything httpx normalises. Check the
input's own shape first.

## PR #32 round-3 review and its Lows (2026-10-12)

Round 3 approved `ec7ccb2`: no Critical, High or Medium findings. The reviewer could only read code, so the httpx
behaviour it relied on was run on the PR head and held.

- [x] L1: the import guard catches `from <adapter's package> import *` (the adapter has no `__all__`). Attribute
  access through a package is a documented limit, pinned by a test.
- [x] L2: the malformed-domain test asserts `bad_url` and that nothing was requested.
- [x] L3: a Unicode census domain (`bücher.de`) is fetched and cited in its punycode form, now tested.

**Review:** 1,309 passed, 2 skipped (DB tier on 5436); all checks clean. The star-import cases fail with the new
condition disabled.

---

# T9 — Promotion slice: planned (2026-10-12)

**Plan:** `.claude/plans/t9-promotion.md` · **Branch / worktree:** `feat/t9-promotion` (worktrees/t9), off `main` @ `752a994`
· migration `0010_promotion` → `0009_candidate_run_scoped_fks` (re-point and renumber after T6 merges, per
`conventions.md` § merge). **Awaiting human answers to the plan's eight Open Questions before `/piv-implement`.**

**Found while planning (read-only, 2026-10-11):**
- No `pending review` stage exists in the portal. `hs_lead_status` is already used by the founders (10 contacts:
  `NEW`, `CONNECTED`), so reusing it would collide. Recommended: a new `lpe_review_status` enum on COMPANY (one-way door).
- Census `company_officer_1` (3,000 TX brokers): always given-name first; 73.5% split confidently, 26.5% ambiguous
  (middle name vs compound surname vs a glued title), 1 single word. ALL CAPS in 99%.
- `find_task_by_key` avoids search for recovery (index lag); companies have no association to walk, so company
  recovery searches by `lpe_source_url` behind a 10-minute age guard. Contacts recover through the association walk.

- [ ] Human answers OQ1–OQ8 (qualified rule · where pending review lives · what "accept" is · name split · dedupe hit ·
      engine-metadata carve-out · CLI vs route · routes with disqualified doors)
- [ ] `/piv-implement` the plan, then `/piv-validate` on the database tier (port 5434), report, PR, review
- [ ] Human-gated: provision `lpe_review_status`, live `promote --dry-run`, first real promote, accept/reject in HubSpot,
      `sync`, add `lpe promotion sync` to the 07:00 launchd job, `alembic upgrade head` on dev
- [ ] Follow-ups: map T6's headcount band; a T7 "judged" marker would let promotion exclude never-judged candidates

## Review (planning)

**Worked.** Measuring the officer-name shapes on live census data before designing the split: the plan's options now
carry percentages instead of guesses. Checking the portal settled that `pending review` must be new, not reused.
**Watch.** OQ6 widens the gate's documented carve-out (engine metadata); it is an epic-level wording change, so it is
the human's call. Under OQ5-A the `manual_hubspot_entry` criterion has nothing to act on yet, and the plan says so.

# T9 part 1: T6-independent tasks (2026-10-12)

**Plan:** `.claude/plans/t9-promotion.md` (all OQs decided to the recommendations) · **Branch:** `feat/t9-promotion`
(worktrees/t9) · test DB `lpe-test-pg-t9` on **5437**. Scope: the tasks that do not read T6 PR A's `CandidateFields`
changes. Tasks 7, 8, 11-13 and the task 16 docs that describe them wait for the rebase onto T6 PR A (AMENDMENTS 2).
Baseline before starting: 1,127 passed, 2 skipped.

- [x] Task 1: `hubspot_portal_id`, `hubspot_ui_domain` in config + `.env.example` (plus a guard: every
      `.env.example` key is a `Settings` field)
- [x] Tasks 2-5: `ReviewStatus`, `PropertyOption`, `RecordMeta`, associations on `ObjectWriteRequest`; `lpe_review_status`
      provisioning; `create_contact(company_id=)` + meta merge; `PromotionRefusedError`, `RunNotPromotableError`,
      `PromotionStateError`, `RefusalReason`
- [x] Task 6: `names.py` (OQ4 split)
- [x] Task 9: `Promotion` model + `0010_promotion` + `env.py`
- [x] Task 10: `PromotionRepository` (claim, dedupe lookup, CAS transition)
- [x] Task 14: `cluster_routes` excludes the run's disqualified candidates (OQ8-B)
- [x] Tests for each; ruff, format, mypy, pyright, pytest (DB tier on 5437), `alembic check`
- [x] Atomic commits; plan AMENDMENTS note
- [ ] Rebase onto T6 PR A, then Tasks 7, 8, 11-13, the `FakeCrm` + service/CLI tests, Task 16 docs

**Review:** 1,229 passed, 2 skipped (was 1,127): +102 tests. ruff, format, mypy, pyright clean; `alembic check` clean;
one head (`0010_promotion`); downgrade to `0009` and back clean. Every ledger CHECK was neutralised in turn and each
was caught by its test. **Worked:** writing the client, names and routing tests first; they failed for the right
reason before the code existed. **Didn't:** the ledger's constraint tests came after the model and migration, so they
were proven by the mutation pass instead; a first blunt mutation (renaming the unique key) broke `claim` everywhere
and proved nothing. **Improve:** at rebase, re-run the routing tests: the new ones build candidates through
`a_verified_candidate`, whose `place_checked` call T6 PR A changes (`place_checked(address)`); the builder is T6's
to update, but the reorder may move `has_verified_address`. Textual conflicts are likeliest in `.env.example` /
`config.py` (if T6 touches the integrations block), `_tasks/todo.md` and the plan.

---

# T9 part 2: the T6-dependent tasks (2026-10-13)

**Plan:** `.claude/plans/t9-promotion.md` · **Branch:** `feat/t9-promotion` (worktrees/t9), rebased onto main
`3682736` · test DB `lpe-test-pg-t9` on **5437** · dev Supabase already at `0010_promotion`. Confirmed by the
human 2026-10-13: unscored candidates stay promotable (OQ1-D). Baseline: 1,411 passed, 2 skipped.

- [x] Task 7: `eligibility.py` (required set, OQ1-D; `manifest_has_signals` dropped as the plan says under D)
- [x] Task 8: `mapping.py` (company/contact writes, `record_url`); no 8b (OQ5-A)
- [x] Task 11: `PromotionService.promote_run` (claim, ledger + portal dedupe, creates, recovery)
- [x] Task 12: `PromotionService.sync_reviews` (accept → `CadenceService.enrol`, reject, withdrawn)
- [x] Task 13: `lpe promotion promote | sync`, registered in `app/cli.py`
- [x] Task 15: `FakeCrm`, `test_eligibility`, `test_mapping`, `test_promote`, `test_review_sync`, `test_cli`
- [x] Task 16: docs (promotion README, provenance/exception docstrings, hubspot-integration, CLAUDE.md, tickets)
- [x] Validate: ruff, format, mypy, pyright, full pytest on 5437, `alembic check`; mutation checks (a)-(g)
- [x] Report `.claude/reports/t9-promotion-report.md`; commit; nothing written to the live portal

**Review:** 1,503 passed, 2 skipped (was 1,411): +92 tests. ruff, format, mypy, pyright clean; `alembic check`
clean. 9 of 9 mutations caught. **Worked:** a dry run that is the real pass minus the writes, asserted directly
(`dry.counts == real.counts`), on both promote and sync; running the real `CadenceService.enrol` against the same
fake as promotion, so the hand-off is tested end to end. **Didn't:** one mutation (enrol a rejected company) was
unreachable as first written — the `rejected` branch runs first — and passed for the wrong reason until rewritten;
a test matched "the first company create" by path suffix and caught a property create instead. **Improve:** the
sandbox blocks writes to a worktree outside the session directory, so every edit there needs the editor tools or an
unsandboxed command; start such sessions in the worktree. Nothing was written to the live portal.

## PR #33 review fixes (2026-10-14)

Scope (owner): all findings, M1–M4 and L1–L7. M1 (owner): reuse `updated_at`, stamped by a
`pending_create → pending_create` transition before every company create; no migration. M2 (owner): a retried
`enrolling` row follows the current value — `accepted` enrols, `rejected` → rejected, not found → withdrawn,
anything else → back to `pending_review`. L7 (owner): synced decisions are final; the README says so.

- [x] M1: stamp and commit before every company create; the recovery guard reads `updated_at`; test two lost creates.
- [x] M2: `enrolling` rows join the batch read; `_move` takes `from_status`; test accepted → 5xx → rejected.
- [x] M3: the batch read reports explicit not-found ids; only those withdraw; any other absence stays and is counted.
- [x] M4: test a lost enrol race followed by a second accepted row.
- [x] L1: the client raises `HubSpotResponseShapeError` on an unreadable body. The cadence's per-prospect
  failure code for one is now the gateway's `hubspot_response_shape_unrecognised`; one cadence test updated.
- [x] L2: a blank `HUBSPOT_UI_DOMAIN` falls back to the default.
- [x] L3: a dry run records keys only for would-create / would-fail.
- [x] L4: test that a refused contact payload creates nothing.
- [x] L5: test the lost-claim branch.
- [x] L6: `_mark_duplicate` honours the compare-and-set.
- [x] L7: README: decisions are final once synced.

**Review:** 1,518 passed, 2 skipped (DB tier on 5434); ruff, format, mypy, pyright and `alembic check` clean; no
migration. 15 new tests: 12 failed first for the reason each finding gave. The other 3 (L4, L5 and M4) pin
behaviour that was already right but untested.
**Worked:** writing every test before any fix showed which findings were real defects and which were coverage gaps.
**Didn't:** the first M1 design compared the app clock with the database's `now()`. In tests that is the
transaction's start time, so the guard could never fire. The stamp now carries the caller's clock (`touched_at`).
The first README draft told a reader to delete a ledger row by hand, which CLAUDE.md forbids; it was reworded.
**Improve:** the cadence's own `batch_read` callers still treat every absence as "deleted" (task gone → re-create).
They now have `batch_read_with_not_found` available. Whether they should use it is a T11 question, not this PR's.


## PR #33 round-2 review and its Lows (2026-10-15)

Scope (owner): all Lows, L1–L5. L2 (owner): document `decided_at` as when a sync last acted on a decision;
`transition` keeps never clearing a column.

- [x] L1: README: recovery waits 10 minutes after the last create attempt.
- [x] L2: `decided_at` docstring and README: the latest decision a sync acted on.
- [x] L3: `_decide` skips the count and the decision when its move loses the compare-and-set; test a lost reject.
- [x] L4: dry-run test with two `enrolling` rows, one flipped to rejected and one to blank.
- [x] L5: the cadence's `invalid_hubspot_response` message names a validation failure, not HubSpot's body.

**Review:** 1,520 passed, 2 skipped (DB tier on 5434); ruff, format, mypy, pyright and `alembic check` clean. The
L3 test failed first; the L4 test passed first, since the branch was right but untested.
**Worked:** a reviewer with a fresh context caught the README line M1 left stale, which the round-1 fix pass missed
while writing the fix.
**Improve:** promotion sync has no run lock, so L3 only stops double reporting; two syncs can still both read
the same rows. The cadence sync has a lock. T10's launchd wiring is the place to decide whether `lpe promotion
sync` gets one too.


## T6 PR B: `resolve_owner`, the T7 node edits, the headcount band (planned 2026-10-15)

Plan: `.claude/plans/t6-enrichment-pr-b.md` (the second half of `t6-enrichment.md`; OQ-1…OQ-5 and A1–A10 inherited).
Branch `feat/t6-owner` in the main checkout; test DB on 5434; no migration. Approved and built 2026-10-15.

- [x] B1: `OwnerJudgmentError` in `app/sourcing/exceptions.py`
- [x] B2: `app/sourcing/owner/schemas.py` (`OwnerAnswer`, `AdmittedOwner`)
- [x] B3: `app/sourcing/owner/prompts.py` (vertical-free; cited identity + email)
- [x] B4: `app/sourcing/owner/judgment.py` (node mirrors T7's; `admit_owner`, A10's eight rules)
- [x] B5: SDK allow-list gains the owner node
- [x] B6: `app/tools/resolve_owner.py` (stage 4; OQ-5 skip; cap → degraded) + PR #31 L2 test
- [x] B7: `classify_rollup`: reads `context.places`, skips unverified, cap → degraded (Amendment 3)
- [x] B8: `JudgmentAnswer.website` / `.headcount`; `AdmittedJudgment` gains both
- [x] B9: prompt asks + admission (homepage path only; `HeadcountBand`)
- [x] B10: `classify_rollup` writes website (fill only) and headcount
- [x] B11: five-stage end-to-end test (carried from PR A)
- [x] B12: opt-in live eval + empty `officerless_sample.json`
- [x] B13: docs (CLAUDE.md map, sourcing README, tickets, adding-a-vertical)
- [x] B14: `/piv-validate` + nine mutation checks, then PR

### Review (2026-10-15)

- **Worked:** the node and stage really were copies of T7's proven shape; the E2E test (the plan's riskiest
  item) passed on its first wiring once one enum name was fixed (`places_lookup`). All nine mutation checks were
  caught, each by the test written for it, against a clean baseline.
- **Didn't:** a log-capture assertion for "cost recorded with `usd=None`" was order-dependent (structlog caches
  the `core.cost` logger on first use), so it passed alone and failed in the full suite. Replaced by a typed
  `RunCost` spy. My first mutation run also grepped the wrong summary line (`-x` prints "stopping after 1
  failures", not "failed"); rerun with a baseline and the failing test named.
- **Improve:** `RunCost` exposes totals only, so "an entry was recorded" is only testable by spying; worth a
  small read API if a fourth node appears. The three *Decide* items in the T6 ticket (Spearpoint, mail drop,
  unscored) were outside this plan and are left open, not answered.


## PR #34 review fixes: M1, M2, L1–L3 (2026-10-15)

Review: `.claude/code-reviews/pr-34-review.md`. Scope chosen by the owner: M1 + M2 + L1–L3; M1 refuses (fail
closed) rather than redacts. M3 → the website-verification follow-up ticket; L4–L6 logged as deferred.

- [x] M1: `admit_judgment` refuses a rule reason / signal answer (or its quote) that repeats the Places listing
  name, unless that name is one of the candidate's own cited names; stage passes it; unit + stage tests
- [x] M2: `admit_owner` logs a fixed omission reason; the model's free text stays on `omitted` only; log test
- [x] L1: surname matched on word boundaries, suffixes (`jr`, `sr`, `ii`…) skipped; tests
- [x] L2: agent titles also matched in the quote, plus "agent for service of process"; tests
- [x] L3: trailing `,;:` stripped from the name before it is stored; test asserts the stored value
- [x] Log M3, L4–L6 as deferred: M3 on the website-verification follow-up in the T6 ticket; L4–L6 → issue #35
- [x] `/piv-validate`, commit, push

### Review (2026-10-15)

- **Worked:** each fix was small and lived where the reviewer said. Five mutation checks, one per finding, each
  undid a fix and was caught by the test written for it; files restored and diffed afterwards.
- **M1 nuance the review missed:** a Places name usually *is* the business's own name, which the census already
  gives cited. Refusing any text containing it would have dropped most valid verdicts, so `listing_name` holds
  back only a listing name not contained in the legal or DBA name.
- **Didn't:** one fix script broke on an apostrophe inside a Python heredoc and silently changed nothing; caught
  only because ruff still failed. Edit is the safer tool for prose edits.
- **Validation:** ruff, format, mypy, pyright clean; pytest with the DB 1,607 passed, 4 skipped (paid `live`);
  alembic check no drift.


## T6 follow-up: website verification, the Places verdict, the owner page tie (planned 2026-10-15)

Plan: `.claude/plans/t6-website-verification.md`. Implements the founder's (b) + (c) of 2026-10-15 and PR #34 M3.
OQ-1…OQ-4 (verdict field · which types/kinds · routing website-verified · owner page tie) decided 2026-10-15:
all four recommendations.

- [x] OQ-1…OQ-4 answered — 2026-10-15, the founder took all four recommendations
- [x] Phase 1: `PlacesVerdict`/`MissKind`, `places_verdict` + owner, D13 allow-list, `is_verified` / `has_own_domain_website` / `has_routable_address`, name-word test moved to `schemas.py` — pure move, the matcher's tests passed unchanged
- [x] Phase 2: `classify_miss` + fixtures; `verify_business` records the verdict, skips a current one, counts — `_Outcome` replaces the bare `Checked | None`
- [x] Phase 3: classify/owner skips on `is_verified()`, prompt verdict line, structure pin, routing, owner page tie, T9 `unverified` — `PROMOTE_COUNTS` needed `refused_unverified` too (not in the plan)
- [x] Phase 4: five-stage E2E case, docs (ticket, READMEs, CLAUDE.md), validation — 1,696 passed, 4 skipped; alembic no drift
- [x] Level 4 read-only Places rerun over run `9ca51e17`: done 2026-10-16 with the founder's go-ahead. 4 of 4 named as expected; TBJ borderline (see the ticket)
- [x] Level 4 paid batch: run `f412e485` (10, $0.19) on 2026-10-16. 1 website-verified (then disqualified by judgment), 0 Places-verified; promote dry-run 0 created, 8 disqualified, 2 unverified. Results in ticket T6

### Review

- **Worked:** writing the plan to the recommendations meant "go with the recommendations" was a complete answer,
  and the task order held. Phase 3 was independent of Phase 2, as the plan said. Pinning the predicates on
  `CandidateFields` kept each consumer change to one line.
- **Didn't, at first:** the plan missed two things the code forced. `PROMOTE_COUNTS` is a fixed key list, so
  the new refusal reason needed a key there. And OQ-4's tie broke two existing fixtures that quoted an owner
  off-site with no business name (the E2E's BRAVO and the `resolve_owner` stage tests). Both are the tie working
  as designed. The fixtures were updated, not the rule.
- **A judgment call recorded as a deviation:** `other_business` needs the listing to have at least one
  distinguishing word. An empty name set is vacuously disjoint, and a nameless business result is no evidence
  that someone else is there.
- **Next time:** a plan that adds a refusal reason or a count should grep for the fixed key lists
  (`PROMOTE_COUNTS`, `COUNT_KEYS`) up front.
- **Validation:** ruff, format, mypy, pyright clean; pytest with the DB 1,696 passed, 4 skipped (paid `live`);
  alembic check no drift.


## PR #36 review fixes: M1, M2, M3, L3–L5 (2026-10-15)

Review: `.claude/code-reviews/pr-36-review.md`. Scope chosen by the owner: M1 + M2 + M3 + the quick Lows. M1 is
unit-aware (the owner's pick of three rules). M4, L1, L2 → issue #37.

- [x] M1: `mail_drop` counts only at our unit. A result naming no unit is the whole building; one naming a unit
  counts only if the census street names it (`_units`, `_our_unit`). `RM` is left out (a Texas road). Tests: the
  agreed seven-row table, the neighbour not masking `no_listing`, an RM road
- [x] M2: `_tied` takes the person, drops their words from the business name, and needs `MIN_SHARED_WORDS` of the
  rest off-site; tests for `RODRIGUEZ LLC`, `RODRIGUEZ TRUCKING LLC`, `AJ FREIGHT LLC`, plus two admitted cases
- [x] M3: ISP and country webmail domains added; a subdomain of a listed provider is free-mail (`tx.rr.com`); tests,
  and `starr.com` stays a business
- [x] L3: `verify_website_only` counted on a retry that writes nothing; DB test
- [x] L4: every `MissKind` has its `places_*` count key; test
- [x] L5: the refusal docstrings no longer claim declaration order is check order
- [x] Docs: sourcing README, ticket T6 *Built*; issue #37 for M4, L1, L2 and `other_business`'s unit
- [x] `/piv-validate`, commit, push

### Review (2026-10-15)

- **Worked:** a mutation check per fix (M1, M2, M3) each undid the fix and was caught by its new tests; files
  restored and diffed afterwards.
- **M2 nuance the review missed:** subtracting the surname from the *quote* would break a business named for its
  owner even with a true quote ("Maria Rodriguez of Rodriguez Trucking"). It is subtracted from the *name*
  instead, so an owner-named business ties off-site only by two other words, and on its own site always.
- **M1 nuance:** a Texas `RM 620` road would have read as a unit, so `RM` is not a designator.
- **Didn't:** L5's enum order predates this PR and a test pins it, so the docstring was fixed, not the order.


## PR #36 round-2 review fixes: R1 (2026-10-15)

Review: `.claude/code-reviews/pr-36-review-round-2.md`. Scope chosen by the owner: R1 only, using the rule that
locators must agree. R2, R3 and R4 → issue #37 (comment added).

- [x] R1: `_units` splits doors (STE, SUITE, UNIT, APT, ROOM, PMB, `#`) from locators (BLDG/BUILDING, FL/FLOOR,
  kept with their kind). `_our_unit` needs every locator the result names to be ours, and its door (if any) to
  match ours. Locators are removed before doors are read, so `Bldg #3` is not door 3
- [x] Tests: nine rows added to `TestMailDropUnit` (the six agreed rows, `Building`/`Bldg.` spelling, floor ≠
  building, `Bldg #3`). Mutation check: with the fix reverted, 5 of the new rows fail
- [x] Docs: the sourcing README and ticket T6 describe the building rule
- [x] `/piv-validate`, commit, push

### Review (2026-10-15)

- **Worked:** asking for the rule before coding settled the one real design choice: what a result naming only
  another building means. It now fails toward "not a mail drop", which matches the M1 direction (never drop a
  real tenant because of a neighbour).
- **Note:** the `Bldg 5` row passed under the old code as well (5 is not in {3, 300}). It pins the agreed rule
  rather than proving the fix.

## Unverified survivors reach review (planned 2026-10-16)

Founder's decision on the open question from the T6 Level 4 paid batch (run `f412e485`): a survivor with a census
owner but no Places match and no own-domain homepage goes to review instead of being refused `unverified`. The
three choices behind it (asked 2026-10-16):
- **Scope:** refuse only when a **current** Places verdict contradicts the address (`mail_drop` or
  `other_business`). `no_listing`, a plain miss with no verdict, and a candidate never checked all reach review
  if every required field is cited. A verdict is stale once the address changes (`has_current_verdict`), so it
  no longer refuses.
- **Judgment:** unchanged. `classify_rollup` and `resolve_owner` still skip unverified candidates, so these reach
  review unscored, owner from the census only. The founder catches rollups at review.
- **Flag:** a new company property, `lpe_verification` (`places` / `website` / `none`), added to `RecordMeta`.
  That set is closed on purpose, so this is a deliberate widening of it, pinned by a test.
- Unchanged: routing (unverified addresses are never geocoded, so `lpe_route_cluster` stays empty; the cadence
  is call/voicemail/email, so no route is needed), `REQUIRED_FIELDS`, and the write-gate.

- [x] `app/sourcing/schemas.py`: `CandidateFields.has_contradicting_verdict()`, which is true for a current
  `mail_drop` or `other_business`
- [x] `app/promotion/exceptions.py` + `eligibility.py`: replace `RefusalReason.unverified` with `contradicted`,
  using the same ordering slot (after `disqualified`). Docstrings: an unverified candidate without a census
  owner is now honestly `no_principal`
- [x] `app/promotion/schemas.py`: `refused_unverified` → `refused_contradicted` in `PROMOTE_COUNTS`, plus a
  count of `promoted_unverified` so the Friday report can show how many records reached review unverified;
  `RecordMeta.verification` (a `Verification` StrEnum), rendered on COMPANY only
- [x] `app/promotion/properties.py`: provision `lpe_verification` (an enumeration, the same pattern as
  `lpe_review_status`, idempotent)
- [x] `app/promotion/mapping.py`: work out `verification` from the fields (Places > website > none). Also on
  `CompanyWrite`, so the report reads it without an optional; `PromotedProspect.verification` and a CLI column
- [x] Tests: eligibility matrix (no_listing / no verdict / unchecked → promotable; mail_drop / other_business →
  `contradicted`; stale verdict → promotable; unverified without an owner → `no_principal`), the RecordMeta
  pin, the property provisioning, mapping, the promote counts, and updates to the E2E case
- [x] Docs: ticket T6 (the decision), T10's report counters, the promotion README, the CLAUDE.md command
  blurb if its wording now misleads
- [x] `/piv-validate`, then a promote `--dry-run` over `f412e485` (read-only) and a check that the 2 unverified
  now show as promotable
  — PASS (full): 1,747 passed, 4 skipped (the paid live evals), no alembic drift. Dry run over `f412e485`:
  SYMZI TECH SOLUTIONS and ACROSS THE LANDS would be created, `verified none`, no route, 0 duplicates; 8
  `refused_disqualified`, `promoted_unverified` 2. No HubSpot or Supabase writes

### Review (2026-10-16)

- **Worked:** asking the three questions before planning. "Unverified" covered four different states, and only
  two of them are evidence against an address. The scope question is what split them.
- **Worked:** carrying `verification` on `CompanyWrite` as well as in `RecordMeta`. The report reads it without
  an optional field, and no `or none` fallback hides a missing value.
- **Note:** the test database for this project is `lpe-test-pg` on **5434**, not 5433 (5433 is Langfuse's
  Postgres; the password was refused, so nothing touched it). `/piv-validate`'s example port is a suggestion only.
- **Open:** the first real promote provisions `lpe_verification` in the portal, a permanent property name. The
  dry run left `ACROSS THE LANDS` with an uncertain name split (first=JORGE, last=ARMANDO ROBLES) to check at review.

### PR #38 review fixes (2026-10-17)

- [x] H1: contradiction refuses only an unverified candidate (`not is_verified() and has_contradicting_verdict()`);
  a website-verified candidate with a mail-drop or other-business verdict promotes as it did before the PR
- [x] L1–L2: stale property and placement counts (seven / ten) in `properties.py`, README, test docstring
- [x] L3–L4: service tests for a website-verified promote, an unverified recovery and an unverified dry run
- [ ] L5 (CLI wording `verified none`): skipped, optional polish
- **Lesson:** a gate rewritten from "not verified" to "contradicted" needs the old gate's other half kept: the
  new check silently widened to verified candidates. The fresh-context review caught it; my own pass didn't.
  — PASS (full): 1,752 passed, 4 skipped, no drift

### PR #38 round-2 review fixes (planned 2026-10-17)

All four Lows describe the old "verification required" gate that this PR replaced, so they belong here.
Comment and doc edits only; no behaviour changes.

- [x] L1: `app/sourcing/README.md`, three places: `:58-59` (required fields no longer include
  verification), `:116` (T9 uses `is_verified()` only to exempt; it refuses on `has_contradicting_verdict()`),
  `:199` (an unverified candidate is not paid for and reaches review only with a census owner)
- [x] L2: `app/sourcing/schemas.py:649-650`, the `has_contradicting_verdict` docstring: the gate refuses an
  *unverified* candidate on it, and a verified one is exempt
- [x] L3: add `verification` to the `RecordMeta` lists in `app/promotion/exceptions.py:116` and
  `app/shared/provenance.py:186`
- [x] L4: `docs/tickets/local-prospect-engine.md:424`, T9 "Required for promotion": a dated *Superseded* note
  (`business_check` is out; verification no longer required)
- [x] `/piv-validate`, then commit and push to `feat/unverified-to-review`
  — PASS (full): ruff, mypy, pyright clean; 1,752 passed, 4 skipped; no alembic drift. No new tests: all four
  are wording, and the suite staying green is the check
- **Lesson:** a decision that changes a gate goes stale in every place that *describes* the gate, not only
  the code: the sourcing README, a docstring in another slice, and the ticket that first set the rule. Grep for
  the old rule's wording (`cannot be promoted`, `is_verified()`), not only the renamed symbol.

## T10: the weekly run, `POST /runs`, the Friday report (planned 2026-10-17)

Plan: `.claude/plans/t10-weekly-run.md`. Founder's decisions, asked before planning (2026-10-17):
- **Friday numbers from note prefixes.** A read-only portal check found every real touch is a free-text NOTE
  (calls and meetings are sample data). Notes starting `Door knock` / `Owner conversation` /
  `Assessment booked` count toward those numbers. Any other note is shown as an unclassified touch. Paid
  sold renders `not configured` (GATE-A).
- **`POST /runs` returns 202 and runs in the background.** `GET /runs/{id}` shows progress, and
  `lpe runs start` runs the same service in-process for launchd.
- **Real promotion by default**, with `dry_run` on the route and the CLI.

- [x] Task 1: settings `WEEKLY_RUN_STALE_HOURS` (2) and `WEEKLY_RUN_TARGET_MINUTES` (60), plus `.env.example`
- [x] Task 2: HubSpot search `GTE`/`LT` and `after` paging
- [x] Task 3: `configured_stages` / `preflight` move to `pipeline.py`; `SourcingPipeline.run(on_started=)`
- [x] Task 4: `WeeklyRun` model, `0011_weekly_run`, `env.py`
- [x] Task 5: `app/runs/schemas.py` and `exceptions.py`
- [x] Task 6: `WeeklyRunRepository`
- [x] Task 7: `ReviewTally` and `PromotionService.review_tally` (read-only)
- [x] Task 8: `WeeklyRunService` (start / execute / run / get)
- [x] Task 9: `touches.py` (`classify_note`, `week_window`, `epoch_ms`)
- [x] Task 10: `WeeklyReportService`
- [x] Task 11: routes and `app/main.py`
- [x] Task 12: `lpe runs start | show | report` and `app/cli.py`
- [x] Task 13: tests (`tests/runs/`, plus pipeline and client additions)
- [x] Task 14: docs (slice README, CLAUDE.md incl. the test-DB port 5434, HubSpot reference, ticket T10)
- [x] `/piv-validate`, then Level 4 steps 1-4 (dry). Steps 5-8 (M5 check, first real run, launchd, logging
  convention) are the human's

### Review (implemented 2026-10-17, branch `feature/t10-weekly-run`)

- **Validation:** ruff, format, mypy, pyright clean; pytest 1855 passed / 4 skipped (was 1752 / 4); alembic
  head `0011_weekly_run`, no drift. Zero suppressions.
- **Level 4 (dev):** `0011` applied to dev Supabase. `lpe runs report --week 2026-09-28` → 2 door knocks,
  0, 0, paid `not configured`, 7 unclassified of 9 notes (the epoch-ms `hs_timestamp` filter works). Dry run
  `--batch-size 5`: completed in 29 s, $0.03, 1 would-create (unverified), only search calls to HubSpot.
  `POST /runs` → 202, second POST → 409 naming the run, `GET /runs/{id}` → completed at 0.43 min.
- **Worked:** the plan's shape held. The service tests caught a real ordering bug: `on_started` ran after
  the pipeline's session had opened its next transaction, and a rollback could take the link with it. It
  now runs straight after `start_run` commits, and the manifest read moved inside the `try`.
- **Deviations:** reused the existing `Paging`/`PagingNext` models instead of new `SearchPaging*`; the
  one-running `IntegrityError` is caught in the service, not the repository (rollback is the service's);
  `brief_to_hubspot_minutes` is a validator-filled field, not `computed_field` (which needs a type
  suppression); `session_factory` lifted to `tests/conftest.py`; the DST test uses the week of 2026-10-26
  (DST ends 2026-11-01, so the plan's 2026-11-02 week does not cross it).
- **Follow-ups for the human:** (1) `FUNNEL_COUNTERS` omits `places_not_found` and
  `routing_unverified_address`; in the dry run the one survivor appeared in neither, so the funnel does not
  add up on Friday. Two-line change if wanted. (2) `.claude/skills/piv-validate/SKILL.md` still says port
  5433. (3) Level 4 steps 5-8: the M5 check on the adopted 22, the first real run, the launchd jobs, telling
  the founders the note-prefix convention. (4) Cross-check the 2 door knocks of 2026-09-28 in HubSpot by hand.

### PR #39 review fixes: L2–L4 (2026-11-13)

- [x] L2: `classify_note` accepts a prefix only at a word boundary ("Door knocking planned" is not a door knock);
  cases in `tests/runs/test_touches.py`
- [x] L3: `--vertical` validated by an argparse `_slug` type, as `lpe manifest` does: a usage error, no
  traceback (instead of the review's catch-`ValidationError`, to match `_positive`/`_day` beside it); test
- [x] L4: only `start` maps a failed run to exit 1; `show` of a failed run exits 0; test
- [x] `/piv-validate`, commit, push to `feature/t10-weekly-run`
  — PASS: ruff, format, mypy, pyright clean; 1862 passed, 4 skipped. No migration touched, so no alembic step
- Also: the slice README now says the prefixes match as whole words

### PR #39 review L1: the two missing funnel counters (2026-11-13)

- [x] `FUNNEL_COUNTERS` gains `places_not_found` (beside `places_verified`) and `routing_unverified_address`
  (first of routing's, in `routing/service.py` emit order), so an unverified survivor shows up in the funnel
  — PASS: ruff, format, mypy, pyright clean; 1862 passed, 4 skipped. The existing pin test covers both keys

## PR #39 merged; M5 read on the adopted prospects (2026-11-13)

- PR #39 merged (`f663349`); local main fast-forwarded.
- Dev Supabase refused connections (`tenant/user … not found`): most likely paused for inactivity. Needs an
  unpause in the dashboard before any `lpe` command that touches the database.
- **M5, read from HubSpot (read-only):** 0 of 14 adopted prospects have finished even one touch since
  adoption on 2026-10-10. All 14 `Cadence N/3 · …` tasks are `NOT_STARTED`, overdue since 2026-10-11 and
  unchanged. No calls or emails logged since then. The 29 notes since then (2026-10-18/19) all sit on 15 new
  contacts / 22 new companies from a trade show, none adopted, none in the cadence.
- Per the ticket's checkpoint, the first real run waits: adding volume would not fix the touches not getting done.

### Options 1 + 2: daily cadence for real, trade-show contacts adopted (2026-11-13)

- **Found:** `com.compumatrice.lpe.cadence-sync` was already loaded. 11 good runs 10-09 → 10-23 (0 touches
  closed, 14 overdue every day), then exit 1 daily since ~10-24 on the paused Supabase project: three weeks of
  silent failure. launchd's exit code reaches nobody.
- [x] `~/lpe/bin/lpe-job.sh`: runs each `lpe` command in order, one failure doesn't skip the rest, posts a
  macOS notification on failure
- [x] `~/lpe/launchd/`: `daily-sync` (07:00: promotion sync → cadence sync; replaces `cadence-sync`),
  `friday-report` (Fri 07:30), `weekly-run` (Mon 06:00, **written, not to be loaded** until M5 moves)
- [x] `~/lpe/adopt-2026-11-tradeshow.toml`: 8 engaged trade-show contacts, all `start = "1-call"`; 5 engaged
  company-only ones listed to get contacts first. Passes `load_roster`
- [ ] Human: unpause dev Supabase · install the plists · roster review → dry-run → apply · agree who works
  the tasks daily · re-read M5 on 2026-11-27

### Jobs live, daily sync green, trade-show roster dry-run (2026-11-14)

- [x] Old `cadence-sync` booted out, its plist moved to `~/lpe/launchd/retired-cadence-sync.plist`;
  `daily-sync` and `friday-report` bootstrapped. `weekly-run` still not loaded
- **Supabase:** "healthy" in the dashboard came well before the database answered. First the project hostname
  didn't resolve, then the API was up while the pooler still said `tenant/user … not found` (on both
  `aws-0` and `aws-1`; the direct host is IPv6-only, which this Mac can't reach). A few minutes later
  `aws-0` answered with no `.env` change. All 17 `cadence_state` rows survived (14 adopted, 3 parked)
- [x] `daily-sync` kickstart, run 5: exit 0. Promotion sync read 0 (nothing promoted yet). Cadence sync
  checked 14, closed 0, all 14 now 35 days overdue. Runs 1–4 failed on the pooler and each fired the alert
- [x] `lpe cadence adopt --roster ~/lpe/adopt-2026-11-tradeshow.toml --dry-run`: would adopt 8, park 0,
  already enrolled 0, failed 0; every one starts `1/3 call` and the 2026-10-18 booth notes are ignored as intended
- [x] Two contacts were each linked to duplicate companies created seconds apart (two web domains). The
  roster now sets `company` to the record matching the contact's email domain: Jorge Martinez →
  353589155527 (`primecrest.co`), Michael Ludwig → 353576466110 (`mrbcg.com`). Re-run: no warnings
- [ ] Human: check each roster contact's timeline (who-said-what came from note text only) → apply (writes 8
  tasks; Monday morning for a clean start) · merge the PrimeCrest and MRB duplicates (353577179897,
  353570784999) · confirm the failure notification appeared · agree who works the tasks daily · re-read M5
  on 2026-11-27

### M5 re-read from HubSpot, a week early (2026-11-20)

- **M5 still 0%.** All 14 `Cadence N/3 · …` tasks `NOT_STARTED`, due 2026-10-11 (40 days overdue), untouched
  since the engine's own 10-11 update. 0 calls, emails or meetings logged portal-wide since 2026-10-10. The 14
  adopted contacts have no activity after 2026-10-11 either, so no done-signal exists to sync (notes would
  count: `app/cadence/sync.py:61-63`). Read-only; nothing written
- **Trade-show roster not applied:** no new cadence tasks exist
- **The selling went elsewhere:** 35 notes since 11-13, all on new relationships. About 20 from the Dallas
  Electric Club program (11-13), with a referral to Majestic Turbo (outreach 11-16, follow-up call 11-20).
  5 Energy Forum (11-18) follow-up emails sent from Outlook on 11-19, two of them asking for coffee in early Dec.
  Real outbound work, but invisible to M5 because none of those contacts is in the cadence
- **Read:** the touches aren't failing for lack of a tracker; the time is going to event networking instead of
  the 14 fire prospects. `weekly-run` stays unloaded
- [ ] Human: decide on the 14 fire prospects (work them, or `lpe cadence park`) · decide whether to adopt
  the event contacts (trade-show 8, plus an Energy Forum roster) so follow-ups already being done get tracked

### CRM opportunity scan, `crm-event-roster` skill, Energy Forum roster (2026-11-29)

- [x] `/opportunity-scan` over 2026-10-01 → 11-29, theme HubSpot/CRM busywork:
  `.claude/reports/opportunity-scan-2026-11-29-crm.html`. Main finding: the 35 event notes of 11-13 → 11-19
  were written outside Claude Code (no HubSpot prompt in `history.jsonl` that week), so this scan saw only part
  of the work; rerun it over that surface's logs. Ranked: (1) event → roster skill, (2) M5 and overdue count in
  the Friday report (`app/runs/report.py` prints neither; a code ticket), (3) call sheet, wait for a second use,
  (4) the "no HubSpot writes" rule is memory-only: no `.claude/settings.json`, so `pre_tool_use.py` isn't wired
- [x] `.claude/skills/crm-event-roster/SKILL.md` (`b1a27f6`): event notes → draft roster in `~/lpe`, dry-run,
  stop before apply; HubSpot read-only
- [x] Tested on the Energy Forum (11-18): `~/lpe/adopt-2026-11-energy-forum.toml`, dry-run would adopt 3
  (David Williamson, Anil Kumar, Bobby Flournoy), failed 0, no warnings. Left out: Gary Knapp (lukewarm), Wesley
  Adams (EAG, a partner, not a prospect), 2 speakers not met
- [x] The test fixed four things in the skill: engaged is judged by what the contact said, not what was sent;
  a partner group; company picks wait for the dry-run's warnings; open hand tasks go in the handover
- **Found by the dry-run:** the three already have 5 open hand tasks ("Nudge … to book a Frisco meeting",
  "Follow up: … Plano coffee", "Check in: …"), so event follow-ups are tracked, just outside the cadence
- [ ] Human: check the three timelines → decide cadence vs. waiting on the coffee asks → apply (Monday) →
  close the 5 hand tasks · trade-show roster still unapplied · decide on the 14 fire prospects · keep or
  retire the "no HubSpot writes" rule (hook it if kept) · M5 in the Friday report as a ticket?
