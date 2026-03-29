---
name: skill-autoresearch
description: Initialize and run a toy or lightweight autoresearch loop for a target skill project. Use when the user wants Codex to scaffold program.md, evaluator.py, goal files, and results tracking around a SKILL.md, generate candidate optimization goals from the skill content, let the user accept selected goals, and iteratively improve the skill toward those accepted goals with subagents and minimal context contamination.
---

# Skill Autoresearch

Use this skill when the user wants a repeatable loop that improves one skill against explicit accepted goals and a fixed evaluator.

## Modes

Support these explicit modes:

1. `init`
   Create the autoresearch scaffold for a target skill directory and infer initial optimization goals from the current `SKILL.md`.
2. `generate-goals`
   Propose one or more new candidate goals based on the current skill, evaluator, tests, and recent failures.
3. `accept-goals`
   Take user-selected candidate goals and promote them into the accepted goal set, then mirror them into `SKILL.md`.
4. `run`
   Run one autoresearch round against the currently accepted goals.
5. `collect-real-cases`
   Gather real-world candidate cases based on the currently accepted goals, but keep them separate from the formal evaluation set until the user accepts them.
6. `pause-goals`
   Temporarily disable one or more accepted goals so their guidance and related real-world cases are excluded from optimization rounds.
7. `resume-goals`
   Re-enable one or more paused goals.
8. `collect-more-real-cases`
   Gather additional candidate real-world cases for one specific goal or a selected subset of goals.

## Expected Project Shape

The target directory should usually contain:

- `SKILL.md` - the skill being optimized
- `program.md` - optimization rules for the updater
- `goals.json` - accepted optimization goals
- `goal_candidates.json` - proposed goals waiting for user acceptance
- optional `scripts/prepare.py` - deterministic preprocessing before agent inference
- optional `scripts/postprocess.py` - deterministic repair and normalization after agent inference
- optional `real_cases.jsonl` - accepted real-world evaluation cases
- optional `real_case_candidates.jsonl` - gathered real-world cases waiting for user acceptance
- optional `tests.json`
- optional evaluator such as `evaluator.py`
- optional `results.tsv`
- optional `results/`

If one of these files is missing, create the smallest workable scaffold and state the assumption you made.

When a target skill does not yet have `scripts/prepare.py` or `scripts/postprocess.py`, create them as part of the scaffold.
When a target `SKILL.md` does not yet describe its own execution path, add an `Execution Flow` section that defines the canonical skill path and keeps it separate from `program.md`.
If the target skill already has its own execution flow, `skill-autoresearch` should preserve that structure first and only do the smallest alignment needed, rather than forcing it into a `prepare.py` / `postprocess.py` shape.

## Init Mode

When the user asks to initialize autoresearch for a skill:

1. Read the target `SKILL.md`.
2. Infer the smallest useful optimization scaffold from the skill's current behavior and output contract.
3. Create or update these files as needed:
   - `program.md`
   - `goals.json`
   - `goal_candidates.json`
   - `scripts/prepare.py` when the skill benefits from deterministic preprocessing
   - `scripts/postprocess.py` when the skill benefits from deterministic repair or normalization
   - `tests.json` when fixed test cases are needed
   - `evaluator.py` when a local evaluator is needed
   - `results.tsv`
   - `results/` with a keepalive file if useful
4. Seed `goals.json` with a small accepted goal set inferred from the current skill.
5. Seed `goal_candidates.json` with additional plausible goals that are not yet accepted.
6. Ensure `SKILL.md` contains an `Active Optimization Targets` section that mirrors the accepted goals.
7. If the skill uses the agent-driven execution split, ensure `SKILL.md` also contains an `Execution Flow` section that describes:
   - `scripts/prepare.py`
   - subagent inference using `SKILL.md`
   - `scripts/postprocess.py`
   - evaluation following the same path

Keep the scaffold lightweight and local to the target skill directory.
Prefer minimal alignment over wholesale rewrites when adapting an existing skill project.

## Execution Split

Prefer this separation when the skill benefits from executable behavior:

1. `evaluator.py`
   Fixed scoring logic. Treat this as frozen once the user accepts the evaluation design.
2. `scripts/prepare.py` and `scripts/postprocess.py`
   Optional deterministic edges around an agent-driven inference step.

Do not move evaluator-specific scoring logic into the optimizable behavior files.
When the project uses an agent-driven middle step, prefer this flow:

1. `scripts/prepare.py` turns raw input into a prepared payload
2. a subagent reads `SKILL.md` plus the prepared payload and returns structured JSON
3. `scripts/postprocess.py` repairs and normalizes that JSON
4. the frozen evaluator scores the final output

The evaluation path should be the same as the real skill path. Do not add a parallel eval-only harness that bypasses the subagent inference step.
If the target `SKILL.md` explicitly defines the middle step as `subagent inference`, then `SkillRunner` must explicitly spawn an `InferenceWorker`. A round is invalid if `SkillRunner` performs that inference itself without spawning the worker.
This execution flow belongs in the target `SKILL.md`. Keep `program.md` focused on research policy, optimization rules, and acceptance criteria rather than the skill's behavior definition.
When in doubt:

- `evaluator.py` measures
- the subagent infers
- `scripts/prepare.py` and `scripts/postprocess.py` shape the edges
- `SKILL.md` instructs

## Goal Model

Treat goals as user-visible optimization targets, not hidden internal notes.

Recommended `goals.json` shape:

```json
{
  "active_goal_ids": ["goal-001", "goal-002"],
  "goals": [
    {
      "id": "goal-001",
      "source_candidate_id": "candidate-001",
      "title": "Keep output valid JSON",
      "status": "active",
      "rationale": "Formatting drift breaks downstream evaluation.",
      "acceptance_hint": "Output must be parseable JSON with no markdown wrapper.",
      "validation_materialized": false
    }
  ]
}
```

`status` should usually be one of:

- `active`
- `paused`
- `archived`

Only `active` goals should drive optimization rounds and real-case collection by default.

Recommended `goal_candidates.json` shape:

```json
{
  "generated_at": "2026-03-29T00:00:00Z",
  "candidates": [
    {
      "id": "candidate-001",
      "title": "Tighten sentiment consistency",
      "status": "candidate",
      "rationale": "Recent failures suggest ambiguous tone handling.",
      "proposed_acceptance_hint": "Ambiguous mixed tone should choose the dominant sentiment.",
      "validation_method": "Add mixed-tone cases and check that the chosen label matches the dominant tone.",
      "accepted_as_goal_id": null
    }
  ]
}
```

Accepted goals should be mirrored into `SKILL.md` under a stable section such as:

```markdown
## Active Optimization Targets

- [goal-001] Keep output valid JSON
- [goal-002] Keep sentiment labels within the allowed set
```

The mirror in `SKILL.md` is user-facing. `goals.json` is the canonical machine-readable source.
Accepted goals should retain a back-reference to their originating candidate when available, and accepted candidates should retain a forward reference to the created goal id.

## Goal Generation Mode

When the user asks to "generate goals", "produce goals", or similar:

1. Read `SKILL.md`, `program.md`, `goals.json`, `goal_candidates.json`, tests, evaluator, and recent results as needed.
2. Generate the requested number of candidate goals.
3. Prefer goals that are concrete, testable, narrower than a full rewrite, and grounded in the current skill behavior or observed failures.
4. Write the proposals into `goal_candidates.json`.
5. Do not automatically promote them into `goals.json`.
6. Present them to the user so the user can accept all, accept some, or reject them.

Each candidate goal should include a proposed validation method. The validation method should explain how the user or runner would tell whether the goal is actually being met.

If the user asks for ten goals, generate ten candidates. If the user accepts only some of them, only those selected goals should become active.

## Goal Acceptance Mode

When the user accepts one or more candidate goals:

1. Promote the selected candidates into `goals.json`.
2. Add their ids to `active_goal_ids`.
3. Mark their status as `active`.
4. Record the originating candidate id on the accepted goal, for example `source_candidate_id`.
5. In `goal_candidates.json`, keep or mark those candidates as accepted and store the created goal id in `accepted_as_goal_id`.
6. Update the `Active Optimization Targets` section in `SKILL.md` so the accepted goals are visible inside the skill itself.
7. Before touching `tests.json` or `evaluator.py`, propose collecting a batch of real-world candidate cases for the newly accepted goals.
8. If the user agrees, collect the real-world candidate cases first and wait for user review.
9. After the user reviews and accepts the real-world cases, ask whether validation should now be materialized into `tests.json` and/or `evaluator.py`.
10. If the user says yes, implement the relevant validation changes.
11. If the user says no, keep the goal active but leave evaluator and tests unchanged for now.

Do not auto-accept goals without an explicit user choice.
Do not auto-materialize validation into evaluator/tests without an explicit user choice.
Do not skip straight to evaluator/test implementation when the goal would benefit from real-world case collection first.

## Goal Pause And Resume

When the user pauses one or more goals:

1. Set those goals to `paused` in `goals.json`.
2. Remove their ids from `active_goal_ids`.
3. Keep their historical metadata and related accepted real cases.
4. Exclude paused goals and their related accepted real cases from normal optimization rounds.

When the user resumes one or more paused goals:

1. Set those goals back to `active`.
2. Add their ids back to `active_goal_ids`.
3. Include their related accepted real cases again in future rounds.

## Real-Case Collection Mode

When the user asks to gather real-world cases based on selected or accepted goals:

1. Read `goals.json` and identify the active goals that should drive collection, unless the user explicitly asks to collect for a paused goal.
2. Derive a collection plan from those goals.
3. Gather candidate real-world inputs from appropriate sources, which may include web research when allowed.
4. Store gathered items in `real_case_candidates.jsonl`.
5. Keep accepted real-world cases in `real_cases.jsonl`.
6. Do not automatically promote gathered candidates into the accepted real-case set.
7. Present the gathered cases to the user so the user can choose which ones to accept.

After a new goal is accepted, this collection step should normally happen before asking whether to update `tests.json` or `evaluator.py`.

Each gathered real-world case should include:

- `id`
- `goal_ids`
- `status`
- `bucket`
- `input`
- `source_type`
- `source_ref`
- `why_this_case`
- optional `suggested_checks`

Use accepted goals to drive what to collect. For example:

- mixed-sentiment goals should gather tradeoff-heavy review text
- noisy-input goals should gather typo-heavy, garbled, or partial text
- neutral-overconfidence goals should gather factual low-affect passages

Prefer concise excerpts, summaries, or transformed samples over long copyrighted source text. When web sources are used, keep source attribution.

By default, gathered candidate cases should have `status: "candidate"`. Accepted real-world cases should typically have `status: "accepted"`. If a related goal is paused, those cases may be kept but excluded from active evaluation.

## Real-Case Acceptance Mode

When the user accepts collected real-world cases:

1. Move the selected items from `real_case_candidates.jsonl` into `real_cases.jsonl`.
2. Preserve source metadata.
3. Mark accepted cases with `status: "accepted"`.
4. Keep the `goal_ids` mapping so cases can be filtered by active goal status.
5. If the related goal is paused, preserve the case but do not use it in active evaluation until the goal is resumed.
6. Do not silently add those cases to `tests.json` unless the user explicitly asks to materialize them into the formal evaluator.

## Operating Model

Treat the project as six layers:

1. `SKILL.md` is the optimization target.
2. `scripts/prepare.py` shapes raw input before inference.
3. the subagent inference step performs the real skill reasoning.
4. `scripts/postprocess.py` repairs and normalizes the inference output.
5. `program.md` defines the research policy.
6. `goals.json` defines the active optimization objectives.
7. The current thread orchestrates execution.
8. Optional real-world case files provide a second evaluation surface.
9. Goal status controls which goals and cases are currently in play.

Do not merge these roles together unless the user explicitly asks for a simplified setup.

## Run Mode

When asked to "run a round" or similar:

1. Read `program.md` first.
2. Read `goals.json` and the mirrored `Active Optimization Targets` section in `SKILL.md`.
3. Inspect the target `SKILL.md`, tests, and evaluator only as needed.
4. Spawn `SkillUpdater` with `fork_context=false`.
5. Instruct `SkillUpdater` to:
   - read `program.md`
   - read the accepted goals from `goals.json`
   - update only the target `SKILL.md` and any explicitly allowed behavior files such as `scripts/prepare.py` or `scripts/postprocess.py`
   - run a basic pre-commit check on the files it changed
   - if the changed files fail that basic check, fix them before creating the experiment commit
   - avoid global skill installation
   - respect read-only filesystem guardrails on protected files
   - report changes, expected benefit, and risks
6. Wait for `SkillUpdater` to finish.
7. Spawn `SkillRunner` with `fork_context=false`.
8. Instruct `SkillRunner` to:
   - read the latest on-disk `SKILL.md`
   - read the latest allowed behavior files such as `scripts/prepare.py` and `scripts/postprocess.py`
   - read `goals.json`
   - own the full canonical execution path end-to-end
   - when the project defines an agent-driven path, run `scripts/prepare.py` before inference and `scripts/postprocess.py` after inference
   - if `Execution Flow` defines the middle step as `subagent inference`, `SkillRunner` must spawn a narrow `InferenceWorker` subagent with `fork_context=false`
   - evaluate against the accepted goals using the same formal project path as the real skill execution
   - execute `evaluator.py` itself rather than delegating that responsibility back to the main thread
   - avoid modifying the optimized skill
   - report score, failures, and comparison to the prior round if available
9. Summarize whether to accept the revision.

The main thread should not manually execute `prepare.py`, `postprocess.py`, or the evaluator when a `SkillRunner` subagent is part of the flow. The main thread should only orchestrate, wait, and decide keep/discard from the runner's report.

If `real_cases.jsonl` exists, also run a real-world check alongside the fixed evaluator and report whether the skill regressed on the accepted real cases linked to currently active goals.

## Git Discipline

If the target project is inside a git repo, follow the local `program.md` git workflow first.

If `program.md` does not define one, default to:

1. Keep a clean accepted baseline commit.
2. Run experiments on a dedicated branch such as `autoresearch/<tag>`.
3. Have `SkillUpdater` make one focused revision and commit it before evaluation.
4. Have `SkillRunner` evaluate that revision by owning the complete canonical skill path.
5. `SkillRunner` must independently re-check executability rather than trusting only `SkillUpdater`.
6. Record the result in `results.tsv` if the project uses one.
7. Keep the commit only if the result improves, or ties with a clearly simpler skill.
8. Revert to the prior accepted commit if the result regresses.

Prefer leaving `results.tsv` untracked unless the user explicitly asks to version experiment logs.
If the most recent discarded round failed because of a syntax, import, or runtime execution error, the next round should prioritize preventing or fixing that same failure mode before chasing a new score gain.
`SkillRunner` should perform a basic executability check before formal evaluation, and if the committed files cannot run directly on disk, the round should be marked `invalid` or `discard` without treating the patched run as a valid score.
`SkillUpdater` should also perform a basic pre-commit check so obviously broken experiment commits are not needlessly added to history.

## Context Hygiene

- Prefer `fork_context=false` for both subagents.
- Do not globally install the target skill unless the user explicitly asks.
- Keep each subagent narrowly scoped.
- If a subagent only needs one local skill draft, tell it to read that draft directly instead of installing it.
- If `program.md` marks files as protected, prefer actual read-only file attributes on disk.
- Do not remove read-only protection during a normal round unless the user explicitly asks for a higher-privilege revision mode.
- If a project uses `evaluator.py`, keep it protected and optimize only `SKILL.md` plus allowed behavior files such as `scripts/prepare.py` and `scripts/postprocess.py`.
- If a project uses `scripts/prepare.py` and `scripts/postprocess.py`, treat them as part of the optimizable behavior surface and keep the middle inference step agent-driven unless the user explicitly asks for a pure-script fallback.

## Acceptance Rules

Use `program.md` as the primary authority.

If `program.md` does not define acceptance clearly, default to:

- accept when the target metric improves
- reject when the metric regresses
- if tied, prefer the simpler or clearer `SKILL.md`

## Output

At the end of a round, report:

- whether `SkillUpdater` changed the skill
- which active goals were targeted
- the formal evaluation result
- the real-world case outcome if accepted real cases exist
- the git outcome: keep, discard, or crash when applicable
- whether the change should be accepted
- the most important failure mode or next move

## Prompt Template

Use or adapt this structure:

```text
Run one autoresearch round for <TARGET_DIR>.

SkillUpdater:
- fork_context=false
- read <TARGET_DIR>/program.md
- read <TARGET_DIR>/goals.json
- update only <TARGET_DIR>/SKILL.md unless program.md allows more
- do not install any global skill
- if git is active, make one experiment commit before evaluation

SkillRunner:
- start only after SkillUpdater completes
- fork_context=false
- read the latest <TARGET_DIR>/SKILL.md
- read <TARGET_DIR>/goals.json
- own the same formal path as the real skill execution end-to-end
- if `Execution Flow` says `subagent inference`, explicitly spawn a narrow InferenceWorker for that step
- do not modify the optimized skill
- compare against the accepted baseline and recommend keep or discard
```
