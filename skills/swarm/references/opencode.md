# Swarm in opencode

Run the pipeline inside a single Code Mode `execute` script using `agent()` and `llm()`. The `codemode-agents` skill documents both.

- **Fast workers.** Use `agent()` with `agent: "explore"` for read-only scouts and workers.
- **Stage 0 tracks.** Call `llm({ schema })` on the scout reports to get the list of disjoint tracks.
- **Stage 1.** Launch the workers with `Promise.allSettled` so one rejection never drops the batch. Write every raw report to `<run-dir>/worker-<name>.md`.
- **Stage 2.** Call the strong model inside the same script, passing every report in full. Use `schema` when you want the open hypotheses or spikes back as structured data.
- **Stage 3.** Fan out another `agent()` batch inside the same script.

## Limits

Per script, Code Mode allows at most:

- 16 concurrent `agent()` calls, 100 in total.
- 32 concurrent `llm()` calls, 500 in total.
