---
name: skill-autoresearch
description: Initialize and run a toy or lightweight autoresearch loop for a target skill project. Use when the user wants Codex to scaffold program.md, evaluator.py, goal files, and results tracking around a SKILL.md, generate candidate optimization goals from the skill content, let the user accept selected goals, and iteratively improve the skill toward those accepted goals with subagents and minimal context contamination.
---

# Skill Autoresearch

Use this skill when the user wants a repeatable loop that improves one skill against explicit accepted goals and a fixed evaluator.

## Modes

Support four explicit modes:

1. `init`
   Create the autoresearch scaffold for a target skill directory and infer initial optimization goals from the current `SKILL.md`.
2. `generate-goals`
   Propose one or more new candidate goals based on the current skill, evaluator, tests, and recent failures.
3. `accept-goals`
   Take user-selected candidate goals and promote them into the accepted goal set, then mirror them into `SKILL.md`.
4. `run`
   Run one autoresearch round against the currently accepted goals.

## Expected Project Shape

The target directory should usually contain:

- `SKILL.md` - the skill being optimized
- `program.md` - optimization rules for the updater
- `goals.json` - accepted optimization goals
- `goal_candidates.json` - proposed goals waiting for user acceptance
- optional `tests.json`
- optional evaluator such as `evaluator.py`
- optional `results.tsv`
- optional `results/`

If one of these files is missing, create the smallest workable scaffold and state the assumption you made.

## Init Mode

When the user asks to initialize autoresearch for a skill:

1. Read the target `SKILL.md`.
2. Infer the smallest useful optimization scaffold from the skill's current behavior and output contract.
3. Create or update these files as needed:
   - `program.md`
   - `goals.json`
   - `goal_candidates.json`
   - `tests.json` when fixed test cases are needed
   - `evaluator.py` when a local evaluator is needed
   - `results.tsv`
   - `results/` with a keepalive file if useful
4. Seed `goals.json` with a small accepted goal set inferred from the current skill.
5. Seed `goal_candidates.json` with additional plausible goals that are not yet accepted.
6. Ensure `SKILL.md` contains an `Active Optimization Targets` section that mirrors the accepted goals.

Keep the scaffold lightweight and local to the target skill directory.

## Goal Model

Treat goals as user-visible optimization targets, not hidden internal notes.

Recommended `goals.json` shape:

```json
{
  "active_goal_ids": ["goal-001", "goal-002"],
  "goals": [
    {
      "id": "goal-001",
      "title": "Keep output valid JSON",
      "rationale": "Formatting drift breaks downstream evaluation.",
      "acceptance_hint": "Output must be parseable JSON with no markdown wrapper."
    }
  ]
}
```

Recommended `goal_candidates.json` shape:

```json
{
  "generated_at": "2026-03-29T00:00:00Z",
  "candidates": [
    {
      "id": "candidate-001",
      "title": "Tighten sentiment consistency",
      "rationale": "Recent failures suggest ambiguous tone handling.",
      "proposed_acceptance_hint": "Ambiguous mixed tone should choose the dominant sentiment."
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

## Goal Generation Mode

When the user asks to "generate goals", "produce goals", or similar:

1. Read `SKILL.md`, `program.md`, `goals.json`, `goal_candidates.json`, tests, evaluator, and recent results as needed.
2. Generate the requested number of candidate goals.
3. Prefer goals that are concrete, testable, narrower than a full rewrite, and grounded in the current skill behavior or observed failures.
4. Write the proposals into `goal_candidates.json`.
5. Do not automatically promote them into `goals.json`.
6. Present them to the user so the user can accept all, accept some, or reject them.

If the user asks for ten goals, generate ten candidates. If the user accepts only some of them, only those selected goals should become active.

## Goal Acceptance Mode

When the user accepts one or more candidate goals:

1. Promote the selected candidates into `goals.json`.
2. Add their ids to `active_goal_ids`.
3. Remove or mark those candidates as accepted in `goal_candidates.json`.
4. Update the `Active Optimization Targets` section in `SKILL.md` so the accepted goals are visible inside the skill itself.

Do not auto-accept goals without an explicit user choice.

## Operating Model

Treat the project as four layers:

1. `SKILL.md` is the optimization target.
2. `program.md` defines the research policy.
3. `goals.json` defines the active optimization objectives.
4. The current thread orchestrates execution.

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
   - update only the target `SKILL.md` unless `program.md` allows more
   - avoid global skill installation
   - respect read-only filesystem guardrails on protected files
   - report changes, expected benefit, and risks
6. Wait for `SkillUpdater` to finish.
7. Spawn `SkillRunner` with `fork_context=false`.
8. Instruct `SkillRunner` to:
   - read the latest on-disk `SKILL.md`
   - read `goals.json`
   - evaluate against the accepted goals and the local evaluator
   - avoid modifying the optimized skill
   - report score, failures, and comparison to the prior round if available
9. Summarize whether to accept the revision.

## Git Discipline

If the target project is inside a git repo, follow the local `program.md` git workflow first.

If `program.md` does not define one, default to:

1. Keep a clean accepted baseline commit.
2. Run experiments on a dedicated branch such as `autoresearch/<tag>`.
3. Have `SkillUpdater` make one focused revision and commit it before evaluation.
4. Have `SkillRunner` evaluate that revision.
5. Record the result in `results.tsv` if the project uses one.
6. Keep the commit only if the result improves, or ties with a clearly simpler skill.
7. Revert to the prior accepted commit if the result regresses.

Prefer leaving `results.tsv` untracked unless the user explicitly asks to version experiment logs.

## Context Hygiene

- Prefer `fork_context=false` for both subagents.
- Do not globally install the target skill unless the user explicitly asks.
- Keep each subagent narrowly scoped.
- If a subagent only needs one local skill draft, tell it to read that draft directly instead of installing it.
- If `program.md` marks files as protected, prefer actual read-only file attributes on disk.
- Do not remove read-only protection during a normal round unless the user explicitly asks for a higher-privilege revision mode.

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
- the runner score or observed result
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
- evaluate using the local evaluator and tests
- do not modify the optimized skill
- compare against the accepted baseline and recommend keep or discard
```
