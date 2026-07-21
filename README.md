# Link Directory Prospector

A **prospect-only** [Claude Code](https://claude.com/claude-code) skill for link-building teams. It surfaces and validates **new, never-repeated** web directories where a company can self-submit a profile — for domain-authority growth — and hands a human a qualified CSV to act on.

It **never** signs up, submits, or sends anything. Finding and qualifying targets is the automatable, low-risk slice; the risky parts (mass auto-submission, fabricated content) are deliberately out of scope.

Built for KDCI (brands `kdci.co` outsourcing/BPO and `kdci.ai` AI services), but relocatable to any company by editing the profile.

---

## What it does

```
load ledger → discover (parallel web search) → dedup (root domain, vs persistent ledger)
   → qualify (live fetch-and-confirm) → loop to target → rank → HUMAN APPROVAL GATE
   → write CSV + append ledger → log run
```

- **Discovery** — parallel web-search agents, one per query family (BPO, IT, AI, B2B marketplaces, general business, staffing…), collecting ~3× the target to survive attrition.
- **Dedup** — normalizes to root domain and drops anything already in the ledger, so **no directory is ever surfaced twice** across runs.
- **Qualify** — fetches each candidate and confirms it's a live, real directory with an **open self-submission path**, relevant, and not spam. Each row gets a `verification` status (below).
- **Approval gate** — nothing is written until a human approves the ranked list.
- **Output** — a dated CSV + an append-only ledger that doubles as the running link ledger.

## Verification statuses

| Status | Meaning |
|---|---|
| `verified` | Page fetched; live + open-submission + relevant + not-spam all confirmed. Submit-ready. |
| `blocked_known` | Fetch hit 403/404/redirect (enterprise anti-bot or path drift) on a domain known-real from search. Keep; human confirms the submit path in-browser. |
| `flag_verify` | Server error or ambiguous submission model. Keep; human verifies before submitting. |
| `assessed` | Degraded mode only — judged without a live fetch because a usage limit blocked fetching. Re-run the fetch-confirm pass to upgrade. |

> **Known limitation:** automated fetching can't pierce enterprise anti-bot. Big directories (Clutch, GoodFirms, Manta, Kompass, …) return 403 — they're marked `blocked_known`, **not** dropped as dead. A 403 is a tool limit, not proof the site is gone. This is by design and flagged honestly rather than faked as verified.

## Badge check

Some directories require embedding a badge/widget/HTML snippet on your own domain to get an approved or verified listing — extra work beyond a plain profile submission. The qualify step flags this (never disqualifying): `badge_required` (`yes|no|unknown`) + a one-line note on what's required, so a human can weigh that cost before submitting.

## Output schema

`run_date, name, homepage_url, submit_url, authority_est, free_or_paid, cost, dofollow, relevance_note, brand_fit, badge_required, badge_note, signup_notes, source_query, status, verification`

See [`examples/directories_2026-07-16.example.csv`](examples/directories_2026-07-16.example.csv) for real output from a first run (predates the `badge_required`/`badge_note` columns).

## Install

1. Copy this folder into your Claude Code skills directory:
   - user scope: `~/.claude/skills/link-directory-prospect/`
   - the bundled `skills/caveman/` can go to `~/.claude/skills/caveman/` (token-saving mode).
2. Run `/link-directory-prospect`.

## First run

On first run the skill asks:
1. **Where to store outputs** — an absolute project-root path (`ledgers/` and `runs/` are created under it).
2. **Relevance anchor** — copy [`templates/prospect-profile.template.md`](templates/prospect-profile.template.md) to `<project_root>/prospect-profile.md` and fill in your brand(s). This is how the agents judge "does this company fit this directory."
3. **Prior submissions (optional, one-time)** — already submitted to directories before installing this skill? Hand over a tracking file (CSV/Excel/plain list) and it merges into the ledger as `submitted` so nothing you've already done gets re-surfaced. Asked once, then never again.

Answers are saved to `~/.link-prospector/config.json`, so later runs don't re-ask.

## Token-saving

- Auto-invokes the bundled **`/caveman`** skill for internal narration (~75% fewer tokens on status chatter; deliverables stay in normal prose).
- **Session-limit aware:** if a usage limit is hit, it stops spawning subagents and finishes inline.
- **No re-fetching:** every judged domain (kept or dropped) enters the ledger, so future runs never re-spend a fetch on it.

## Guarantees & guardrails

- Prospect-only — never submits or contacts anyone.
- No fabrication — every row traces to a real URL; unverifiable rows are flagged or dropped, never invented.
- No repetition — persistent per-run dedup against the ledger.
- Quality gate — link farms / spam directories are dropped.
- Honest shortfalls — never pads to the target with weak rows.

## Repository layout

```
SKILL.md                              # the skill (self-contained)
skills/caveman/SKILL.md               # bundled token-saving skill
templates/prospect-profile.template.md
templates/directories_ledger.header.csv
examples/directories_2026-07-16.example.csv
LICENSE
```

## License

MIT — see [LICENSE](LICENSE).
