---
name: swarm
description: "Run a multi-stage subagent swarm: optional pre-scout, parallel cheap workers, one strong synthesis pass, and optional post-review spikes. Use when a question has several independent unknowns worth researching in parallel."
---

# Swarm

Spend cheap parallel compute on breadth across **disjoint** angles, then spend one strong, lossless pass on getting it right.

Run the whole pipeline so that worker reports never pass through your context. Before you start, pick a run directory such as `artifacts/swarm-<topic>/`. Raw reports go to `<run-dir>/worker-<name>.md`, and only the strong pass reads them in full. Read the reference for your harness before you start:

- opencode: [references/opencode.md](references/opencode.md)
- Claude Code: [references/claude-code.md](references/claude-code.md)

If your harness has no reference, use its way of running subagents from a script. If it has none, spawn workers in batches and have each one write its report to a file and return only the path and a one-line headline. Don't run the workers' searches yourself in the main session. If you can't spawn subagents, for example because you are one, do Stage 2 yourself over whatever you can read.

This skill uses two model roles: a fast, cheap model for workers and a strong model for synthesis. Pick the actual models with the model guidance in your instructions.

## Pipeline

Stage 0 and Stage 3 are optional. **Never skip Stage 2.**

1. **Stage 0: pre-scout.** Use this when you don't yet know what the real tracks are. Run 3–5 quick scouts on a fast model to map the area, then have the strong model turn their findings into a structured list of disjoint tracks for Stage 1.
2. **Stage 1: parallel deep swarm (0–30 workers).** Scale the worker count to the real unknowns. Skip the swarm when a few files or one query settle the question. Run read-only workers on a fast model, one per non-overlapping lens: prior art and postmortems, primary sources and specs, correctness and edge cases, simplify or delete half, API and boundaries, adversarial or negative search, live data and economics, physical floor, hot-path performance and UX torture, or 1–2 wildcards. Save every raw report to the run directory.
3. **Stage 2: one lossless strong pass.** Give all raw worker reports to one strong model, without summarizing or filtering them first. Have it spot-check high-impact worker claims against the real files and numbers, then write the synthesis. When relevant, have it also return a structured list of open hypotheses or spikes to test.
4. **Stage 3: verification, prototype, or profile swarm.** Use this when Stage 2 surfaces load-bearing guesses, risky fixes, or performance claims. Run another parallel swarm of cheap spikes, prototypes, benchmarks, or profiles against the real system. If the measurements contradict the synthesis, give the results to the strong model once to revise it. Stop as soon as nothing real turns up.

## Rules

- **Keep worker outputs compact.** Put concrete numbers, `file:line` references or URLs, and contradictions first. Leave raw dumps on disk.
- **Let one failed worker fail alone.** Collect every result that finished and carry on. Don't let one error drop the batch.
- **Never pre-filter for the strong pass.** Pass the complete worker outputs so the synthesis catches contradictions.
- **Never report unverified fast-worker claims.** Even for a one-worker lookup or scorecard, don't repeat a fast worker's numbers, quotes, or comparisons to the user. Gate them through the strong pass, or check the raw sources yourself.
