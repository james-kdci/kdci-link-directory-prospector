---
name: link-directory-prospect
description: Directory-prospecting engine for link building. Surfaces and validates NEW (never-repeated) web directories where a company can self-submit a profile, for domain-authority growth. Parallel web-search discovery → root-domain dedup against a persistent ledger → live fetch-and-confirm validation → human approval gate → CSV output + ledger append. Prospect-only (never submits). Asks for its output location on first run. Trigger with "/link-directory-prospect", "directory prospect run", "find link directories", or "run the directory prospector".
---

# Link Directory Prospector

A **prospect-only** engine. It surfaces + validates directories where a company can self-submit a profile, and hands a human a qualified CSV to act on. It **never** signs up, submits, or sends anything.

Built for KDCI (two brands: `kdci.co` outsourcing/BPO, `kdci.ai` AI services), but relocatable — the relevance anchor and profile are editable (see `templates/`).

---

## 0. First-run setup (ask once, then remember)

On the **first run**, before anything else:

1. Check for a config file at `~/.link-prospector/config.json` (Windows: `%USERPROFILE%\.link-prospector\config.json`).
2. **If missing:** ask the user two things:
   - **"Where should I store outputs?"** — an absolute path for the project root. `ledgers/` and `runs/` are created under it.
   - **"Which brand(s) am I prospecting for, and what's the relevance anchor?"** — point them to `templates/kdci-profile.template.md`; capture a 2-line description per brand so discovery/qualify agents can judge relevance. Save alongside as `<project_root>/prospect-profile.md`.
   Then write `config.json`: `{"project_root": "<abs path>", "profile_path": "<project_root>/prospect-profile.md"}` and create `<project_root>/ledgers/` + `<project_root>/runs/directories/`.
3. **If present:** read it, use `project_root` + `profile_path`. Do not re-ask.

**Prior-submissions backfill (one-time, ask once).** Check `config.json` for a `prior_submissions_ingested` flag. If absent, ask: "Have you already submitted to any directories before this skill existed? If you've got a file tracking them (CSV/Excel/plain list), give me the path and I'll merge it into the ledger as `submitted` so they're never re-surfaced." If given a file: read it, normalize each entry to root domain (same rule as ledger dedup), skip anything already in the ledger (never downgrade an existing status), append the rest as new ledger rows with `ledger_status=submitted` — or, if the source file carries its own per-row status (e.g. live/pending/rejected), map it directly instead of flattening everything to `submitted`. Report rows read / new appended / skipped-as-duplicate. Either way (file given or declined), set `prior_submissions_ingested: true` in `config.json` so this is asked at most once.

All paths below are relative to the configured `project_root`.

---

## 1. Token-saving measures (always on)

- **Invoke `/caveman` at run start** for all internal/status narration (bundled at `skills/caveman/SKILL.md`). Keeps deliverables — CSV, tables, commits — in normal prose.
- **Watch the session limit.** Discovery + qualify fan-outs are the token spike. If a usage/session limit is hit or looms:
  - Stop spawning subagents. Finish the current phase **inline** (direct WebSearch/WebFetch), not via new agents.
  - Prefer one wide agent over many narrow ones when degraded.
- **No re-fetching.** Every judged domain enters the ledger (kept or dropped) so future runs never spend a fetch on it again.
- **Cache-aware:** WebFetch caches per-URL ~15 min; batch related fetches in one pass.
- **Honesty over padding:** never pad to the target with unverified rows. Report shortfalls plainly.

---

## 2. Hard rules (never violate)

1. **Prospect only.** No account creation, submission, or outreach. Output is a list for a human.
2. **No fabrication.** Every row traces to a real, verifiable URL. Can't verify → the row dies or is flagged, never invented.
3. **No repetition.** Dedup every candidate against the ledger BEFORE qualifying. Never re-surface a ledger domain.
4. **Quality gate.** Drop link farms / spam directories — listing there hurts the client.
5. **Natural link profile.** Record dofollow/nofollow when determinable; never filter to dofollow-only.

---

## 3. Fixed parameters

| Param | Value |
|---|---|
| Target | 50 validated rows/run (best-effort ceiling, not a hard fail) |
| Validation bar | FETCH the site + CONFIRM: real directory + open self-submission path + relevant + not spam |
| Free/paid | Free-first; paid allowed with cost noted |
| Authority | Free proxy estimate (`est:LOW|MED|HIGH` + one-line basis) unless a paid authority API (e.g. Semrush) is wired in |
| Dedup key | Root domain — lowercase, strip scheme + `www.` + path |
| Tools | WebSearch + WebFetch (via subagents when healthy, inline when limited) |
| Badge check | Flag-only, never disqualifying. `badge_required`: `yes|no|unknown` + one-line note (e.g. "must embed HTML badge on homepage to get verified listing") |

---

## 4. Pipeline

### 4.1 Load ledger
Read `ledgers/directories_ledger.csv` (create with header `domain,first_surfaced,ledger_status,name` if missing). Build the known-domain set.

### 4.2 Discovery (parallel agents when healthy)
Spawn parallel discovery agents (general-purpose w/ WebSearch), each owning a distinct query family; rotate phrasings each run (check prior runs' `source_query` values). Example families: `"submit your business" tech directory`, `outsourcing/BPO directory add listing`, `IT services company directory`, `AI company/tool directory submit`, `B2B services directory free listing`, `staffing/agency directory`, competitor-footprint lists. Each agent returns `{name, homepage_url, likely_submit_url, source_query}` — real directories/listing sites, not articles (articles may be mined for the dirs they name, if each URL resolves). No invented URLs. Collect ~3× target (~150 raw) to survive attrition.

### 4.3 Dedup
Normalize to root domain. Drop ledger hits + intra-run dups. Report: raw → after-ledger → after-intra.

### 4.4 Qualify — live fetch-and-confirm (parallel agents when healthy, ~10/agent)
Per domain: fetch homepage (+ submit page if discoverable) and assign a **verdict**:
- **KEEP** if ALL: live · real directory (not blog/listicle) · open self-submission path · relevant (a category the client fits) · not spam/link-farm.
- else DROP: `dropped_dead` | `dropped_irrelevant` | `dropped_no_submission` | `dropped_spam`.

For each judged domain also set a **verification** status:
- `verified` — page fetched and the KEEP criteria confirmed on the live page.
- `blocked_known` — fetch returned 403/404/redirect (enterprise anti-bot or path drift) on a domain known-real from SERP/knowledge. Keep; human confirms submit path in-browser.
- `flag_verify` — server error / ambiguous submission model. Keep; human must verify before submitting.
- `assessed` — (degraded mode only) judged without a live fetch because a limit blocked fetching. Flag for a later fetch-confirm pass.

**Badge check** — does approval/verification require placing a badge/widget/embed code on the client's own domain? Check the submit/signup page + any "verified badge"/"trust seal" copy. Flag only, never a drop reason: `badge_required` `yes|no|unknown` + one-line note on what's required.

Keepers extract: `submit_url, free_or_paid (+cost), dofollow (yes|no|unknown), authority_est, brand_fit, relevance_note, signup_notes, badge_required (+note)`. Use `unknown` freely; never fabricate.

> **Known limit:** WebFetch cannot pierce enterprise anti-bot — big directories (Clutch, GoodFirms, Manta, Kompass, etc.) return 403. Mark those `blocked_known`, not `dropped_dead`. A 403 is a tool limitation, not evidence the site is dead.

### 4.5 Loop until target
Keepers < target after a wave → run another discovery wave (fresh phrasings; dedup includes this run's judged domains). Stop at target OR when 2 consecutive waves add < 5 new keepers → report shortfall honestly.

### 4.6 Rank
Free before paid → higher authority estimate → stronger relevance. (Within that, `verified` above `blocked_known` above `flag_verify`.)

### 4.7 Human approval gate
Present the ranked list as a compact table (name, domain, free/paid, authority, brand fit, badge_required, verification, one-line note). Ask: approve all / cut rows. **Do not write the CSV before approval.**

### 4.8 Output + ledger append
On approval:
1. Write `runs/directories/<YYYY-MM-DD>/directories_<YYYY-MM-DD>.csv`, columns:
   `run_date,name,homepage_url,submit_url,authority_est,free_or_paid,cost,dofollow,relevance_note,brand_fit,badge_required,badge_note,signup_notes,source_query,status,verification`
   — `status=NEW` for every row. User-cut rows are excluded.
2. Append to ledger: approved rows as `surfaced`; user-cut as `rejected`; qualification-dropped domains with their `dropped_*` status. (Do not ledger-bury domains dropped only by non-fetch assessment — leave them for a real fetch-confirm.)
3. Report: rows in CSV, ledger delta, shortfall + cause (if any), verification breakdown.

### 4.9 Log
Append a progress entry to `<project_root>/SPEC.md` (or a `runs/PROGRESS.md` if none): counts per stage, output path, verification split, tuning notes (which query families hit/missed).

---

## 5. Optional: fetch-confirm pass
If a run produced `assessed` rows (degraded mode), a later `fetch-confirm` pass re-fetches only those (cheap — the approved subset, not the raw pool), upgrades survivors to `verified`/`blocked_known`, drops live failures, and corrects free/paid + submit_url from real pages. Re-write the CSV and update the ledger.

---

## 6. Output schema reference
`run_date` · `name` · `homepage_url` · `submit_url` · `authority_est` (`est:LOW|MED|HIGH — basis`) · `free_or_paid` (`free|paid|freemium`) · `cost` · `dofollow` (`yes|no|unknown`) · `relevance_note` · `brand_fit` (`ai|co|both` — adapt to your brands) · `badge_required` (`yes|no|unknown`) · `badge_note` · `signup_notes` · `source_query` · `status` (`NEW`) · `verification` (`verified|blocked_known|flag_verify|assessed`)
