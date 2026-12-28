# Swarm in Claude Code

Call the `Workflow` tool and run the pipeline as one workflow script. Load the `workflow-authoring` skill before you write the script. Agent return values stay inside the script. Only the script's return value reaches your context, so return the synthesis and the report paths, not the reports.

- **Fast workers.** Set the fast model through `model` and `effort` on each `agent()` call. Don't use `agentType: 'Explore'` for Stage 1 workers, because Explore agents can't write files. It's fine for Stage 0 scouts, which only return text.
- **Run directory.** The script can't make a timestamp or a path on its own. Pick the run directory before you call `Workflow` and pass it in through `args`.
- **Strong pass.** Set the strong model through `model`, or omit it to inherit the session model. Pass `schema` when you want the open hypotheses or spikes back as structured data.
- **Stage 0 tracks.** Have the strong agent return the tracks through `schema`, then pass them to Stage 1 in the same script.
- **Stage 1.** Use `parallel()`. Stage 2 needs every report at once, so the barrier is correct here. A failed worker resolves to `null` and the call never rejects, so `.filter(Boolean)` the results and `log()` which workers failed.
- **Reports on disk.** The script itself can't touch the filesystem. Tell each worker to write its raw report to `<run-dir>/worker-<name>.md` and return the full report text. Pass all the text to the Stage 2 prompt.
- **Stage 3.** Use `pipeline()` over the spikes from Stage 2, then one more strong `agent()` call if any result contradicts the synthesis.

## Limits

A workflow runs at most 14 `agent()` calls at a time and queues the rest. The lifetime cap is 1000 agents, so it won't constrain a swarm.

The worker count in Stage 1 is the scale this skill asks for. It overrides the default workflow size guideline.

## Without the Workflow tool

Spawn workers with the `Agent` tool, several per message so they run concurrently. Each worker's final message enters your context, so tell each one to write its report to disk and return only the path and a one-line headline. Then spawn one strong `Agent` that reads every report file and writes the synthesis.
