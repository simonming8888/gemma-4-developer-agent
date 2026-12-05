# Gemma 4 — V4 draft (budget 100 + grep-first localisation), built 2026-11-24 ~15:20 +08

Status: DRAFT, not submitted. Built after v3 scored 0.05 — identical to baseline
and v2 — proving neither the budget-40 ceiling nor the prompt/thinking change
was the bottleneck. Do NOT submit without the user's go-ahead (1 submission/day;
last submission was v3 on 2026-11-23, so today 2026-11-24 is a fresh slot).

File: `files/submission-e4b-v4-budget100-grep.zip` (built from the v3 zip;
diff vs v3 is exactly 5 files; `sub_agents/code_analyzer.yaml` untouched).

## Why v3 failed — what the evidence now says

Three identical 0.05s (baseline / budget-40 / prompt+thinking-8192) point at
localisation, not wording or ceilings: the agent edits a plausible-but-wrong
file and submits a clean, wrong patch. An independent measured write-up
(Harthik Mallichetty, Kaggle write-ups, "Measure the Harness First") audited
the same harness on 129 public tasks:
- `search_similar_code` as shipped resolves only 2/129 tasks (hit@5 0.02):
  it needs an exact fully-qualified node name, so bare identifiers from the
  issue never hit its dictionary. Our v1–v3 prompts told the agent to prefer
  exactly this tool over grep.
- Identifier grep hit@5 0.54; BM25 over files hit@5 0.70.
- Scored submissions on their track: 0.05/0.06/0.05 at 40 calls vs 0.10 at
  100 calls / 150 turns / 4 min. Prompt changes at 40 calls were inside noise.
- Bounded thinking was slow under the cap: with a 1,024-token thinking budget
  6/10 local tasks hit the 4.5-min cap (vs 2/10 thinking-off). Our v3 doubled
  thinking to 8192 — the wrong direction if time is the constraint.
- Noise floor: differences below ~0.035 are noise on their track; an identical
  file resubmitted once swung 0.12 → 0.17 (ResearchForge run log). So even a
  v4 score of 0.10 would be suggestive, not proof.

Caveats: Harthik's numbers are the 31B main track, not our E4B small-model
track — transfer to E4B is a hypothesis, not a measurement. Small-model
leaderboard top was 0.12 in a community notebook snapshot dated 2026-11-21,
so 0.10 would be near the top of our track if it transfers.

## What changed vs v3

V4 (`eval_config.yaml`): max_tool_calls 40 → 100, max_turns 80 → 150,
max_time_minutes 3 → 4, timeout_seconds 300 → 120. Total time if every task
uses the full allowance: 120 × 4 min = 8 h, inside the 12 h cap.

V4 (`prompts/system.md`): step 1 rewritten — locate the bug FIRST with
`grep -rn` via `run_command` on identifiers/error strings from the issue;
never use `search_similar_code` to find files; only then call the
`code_analyzer` sub-agent with the located paths to confirm root cause and
fix plan; `get_code_neighbors`/`get_code_subgraph` only after grep fixes a
file/symbol. Step 5: retry a failed targeted test up to 3 times while budget
remains, and always submit the best non-empty patch at the end.

V4 (`prompts/analyzer.md`): read-only reminder; start from the grep-located
files; `search_similar_code` only with an exact fully-qualified name; reply
in ≤200 words as LOCATION / ROOT CAUSE / FIX PLAN / RELATED / TESTS /
CONFIDENCE. (Analyzer has no `run_command` tool, so it is NOT told to grep —
grep is the main agent's job.)

V4 (`configs/sampling.yaml`): thinking_budget 8192 → 4096 (reverts v3's
increase; thinking stays on).

V4 (`agent.yaml`): `search_similar_code` removed from the MAIN agent's tool
list (kept in the analyzer, restricted as above). Same E4B model, same
temperature 0.2 / top_p 0.95, same max_output_tokens 16384.

## What did NOT change / attribution warning

- Same E4B model, same tools otherwise, same reproduce-then-fix workflow,
  same anti-patterns (targeted tests only, never touch test files).
- v4 bundles three changes at once (budget, localisation, thinking revert)
  because only ~8 scoring slots remain and each takes ~16–22 h. If v4 scores
  higher, we will NOT know which change did it. That trade was made
  deliberately; note it if v4 is followed by a v5.

## Not verified

- Never run on L4 (T4 cannot run the model at all — 8 versions failed).
  V4's score is unknown until submitted and scored (~16–22 h).
- No official `check_submission.py` run locally (no harness copy here);
  validation done is zip integrity + YAML parse + exact diff vs v3 only.
- Removing `search_similar_code` from the main agent follows the ResearchForge
  12B baseline precedent (code-graph tools removed, still scored), but the
  harness accepting the edited tool list is unproven until submission.

## Timing

- Final submission deadline: 2026-12-02 23:59 UTC. Daily slots left after
  today: Nov 25, 26, 27, 28, 29, 30, Dec 1, 2 — but each scoring round takes
  ~16–22 h, so realistically ~7 more attempts after v4.
- If v4 also scores 0.05, the remaining levers are a different model
  configuration within the small-model rules or stopping: three flat scores
  plus a fourth would mean the E4B starter architecture itself is the ceiling.
