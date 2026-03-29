---
name: skill-autoresearch
description: Run a toy or lightweight autoresearch loop for a target skill project that contains a SKILL.md to optimize, a program.md with optimization rules, and optional tests/results files. Use when the user wants Codex to iteratively improve a skill toward a metric by orchestrating subagents such as a SkillUpdater and SkillRunner with minimal context contamination.
---

# Skill Autoresearch

Use this skill when the user wants a repeatable loop that improves one skill against a fixed evaluator.

## Expected Project Shape

The target directory should usually contain:

- `SKILL.md` - the skill being optimized
- `program.md` - optimization rules for the updater
- optional `tests.json`
- optional evaluator such as `evaluator.py`
- optional `results.tsv`
- optional `results/`

If one of these files is missing, infer the smallest workable loop and say what assumption you made.

## Operating Model

Treat the project as three layers:

1. `SKILL.md` is the optimization target.
2. `program.md` defines the research policy.
3. The current thread orchestrates execution.

Do not merge these roles together unless the user explicitly asks for a simplified single-file setup.

## Default Loop

When asked to "run a round" or similar:

1. Read `program.md` first.
2. Inspect the target `SKILL.md`, tests, and evaluator only as needed.
3. Spawn `SkillUpdater` with `fork_context=false`.
4. Instruct `SkillUpdater` to:
   - read `program.md`
   - update only the target `SKILL.md` unless `program.md` allows more
   - avoid global skill installation
   - respect read-only filesystem guardrails on protected files
   - report changes, expected benefit, and risks
5. Wait for `SkillUpdater` to finish.
6. Spawn `SkillRunner` with `fork_context=false`.
7. Instruct `SkillRunner` to:
   - read the latest on-disk `SKILL.md`
   - evaluate using the project evaluator or fixed test procedure
   - avoid modifying the optimized skill
   - report score, failures, and comparison to the prior round if available
8. Summarize whether to accept the revision.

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
- update only <TARGET_DIR>/SKILL.md unless program.md allows more
- do not install any global skill
- if git is active, make one experiment commit before evaluation

SkillRunner:
- start only after SkillUpdater completes
- fork_context=false
- read the latest <TARGET_DIR>/SKILL.md
- evaluate using the local evaluator and tests
- do not modify the optimized skill
- compare against the accepted baseline and recommend keep or discard
```
