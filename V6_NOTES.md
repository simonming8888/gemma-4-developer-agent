# Gemma 4 — V6 draft notes (prepared 2026-11-26 ~18:25 +08, before v5 score)

Status: DRAFT BUILT, NOT SUBMITTED. PRE-AUTHORIZED 2026-11-28: the user
said "直接交 v6" (main chat, 2026-11-28 08:40 +08) — if v5 is Succeeded
at the 2026-11-28 15:00 +08 check (cron gemma-v5-score-check-2), submit
this draft directly without asking again (rename to submission.zip).
If v5 Failed, do NOT submit; diagnose first. If still Running, wait for
the 2026-11-29 15:00 fallback (gemma-v5-score-check-3), same rule.
Re-verified 2026-11-28: zip integrity OK, diff vs v5 = only
prompts/system.md step 1, thinking_budget 0 unchanged.
(1 submission/day; final deadline 2026-12-02 23:59 UTC.)

## What v6 is

- File: `submission-e4b-v6-bm25prompt-DRAFT.zip`
  (sha256 8b0612d3a00ae6d76a21a70e5dcff34786b3afad0048d438b218a274b5ff8f95, 4857 bytes)
- Base: v5 zip (`submission-e4b-v5-thinking0.zip`) — budget 100 calls /
  150 turns / 4 min, grep-first, `thinking_budget: 0`.
- Single change vs v5, verified by byte diff: only `prompts/system.md`
  step 1. The agent now greps each distinct identifier from the issue
  separately and ranks candidate files by number of distinct identifier
  hits (BM25-style approximation from V5_NOTES.md branch B, lever 2),
  reading the top-ranked file first. Everything else identical.
- Validation done 2026-11-26: zip integrity OK, file list identical to v5,
  all YAML files parse, `configs/sampling.yaml` unchanged
  (thinking_budget 0). No local harness run possible (T4 cannot run the
  model; L4 scoring is the first real test, same as v2–v5).

## When to use it (pre-authorized 2026-11-28; v5 checks 2026-11-28/29 15:00 +08)

- v5 Succeeded (any score, including 0.05 again or above 0.05): submit
  v6 directly per the user's pre-authorization; do not ask again. v6 is
  exactly one change on top of v5, so it stays interpretable either way.
  Report v5 score + v6 submitted; schedule next-day 15:00 +08 score check.
- v5 Failed: do NOT use this draft. Diagnose the failure first
  (most likely suspect would be the thinking_budget 0 value on E4B);
  v6 inherits it from v5.
- v5 still Running at 15:00: no decision; fallback check 2026-11-28 15:00.

## Timeline

- 2026-11-27 15:00 +08: v5 score check (cron gemma-v5-score-check);
  fallback 2026-11-28 15:00 (gemma-v5-score-check-2).
- If v6 is submitted on Nov 27–28, its score lands ~Nov 28–30, leaving
  at most ~1–2 further daily slots before Dec 2 23:59 UTC. Model-config
  change (V5_NOTES lever 3) stays last; do not stack levers.
- At submit time the file must be renamed to `submission.zip`.
