---
name: deliver
description: Turns a task into a PR that does what was asked, with proof, and follows our engineering principles. Use when the user asks for a code change that should end in a PR, or says "deliver".
---

# Deliver

Run every step in order. If you skip a step, say which one and why when you hand back.

When you brief another thread, write "Use `deliver`" instead of listing these steps.

If you can't continue without the user, ask with your harness's question tool: `AskUserQuestion` in Claude Code or `request_user_input` in Codex. A question in a plain reply makes the thread look finished. Put the context in the question: the PR link if there is one, what blocks you, and the options with your recommendation first. Decide everything else yourself and list those decisions when you hand back.

## 1. Write down the goal

Before you read code, restate the user's task as one to three outcomes a reviewer can check. For example: "Play Store links carry `web_aqid` in the referrer." 

Write one outcome for each consumer of the change, and be specific about where that consumer sees the result. For example: "The data engineering team can join an install to its web session in the `events` table in BigQuery."

Step 5 proves each outcome, and step 7 judges bot findings against them.

## 2. Load the skills that fit

Load `engineering-principles` and apply every section that matches the task. For a bug, also use `fix-issue`. Don't use it for features or config changes.

Before you change any code, run the `how` skill on each subsystem the change touches, and wait for its answer. Reading the code yourself doesn't replace it. If the change moves ownership or layering, or changes defensive or odd-looking code, also run the `why` skill on that code. Scope `why` to source control and the error tracker unless the user asks for more.

If you hand the change to a subagent, tell it to run `how` the same way before it edits anything.

## 3. Make the change

Make the smallest change that meets the goal, with focused tests, then run the `simplify` skill on your diff to identify opportunities for simplification and code clean up.

Then run the `no-comments` skill on your diff.

Run the `blast-radius` skill on the diff, however small.

Run the repo's format, lint, type-check, test, and build commands until they pass.

## 4. Review Loop

1. Check the diff against our `engineering-principles`.
2. Request a code review from a different model than the one that wrote the code. In T3 Code, delegate to Codex 6.2 Sol. If Codex is unavailable fall back to `/code-review`.

Fix a finding only when you can reproduce it. Dismiss one only with evidence: the code or output that disproves it, or the same problem on the base branch.

Repeat until the reviewer approves, at most 3 rounds. If two rounds find bugs in the same mechanism, stop patching it and redesign it or ask the user.

## 5. Prove it works

Prove each outcome from step 1 on the final code, in the running artifact. Passing CI, a clean type check, and your reading of the diff are not proof. See [Prove it works](../engineering-principles/SKILL.md#prove-it-works).

Match the evidence to the change:

- UI: before and after screenshots of the same screen in the same state. For a state change, such as loading, an error, an animation, or focus, record before and after videos.
- Bug: the repro output before and after the fix.
- Performance: before and after measurements, with the run count and spread.
- Analytics or data: the real event payload or query result.

Prove the head commit and name it in the PR. Compare every number you measured before and after, and explain or fix any difference you didn't intend.

If you can't reach an environment where the change runs, ask the user for one. If an outcome stays unproven, say so in one line in the PR, and in full in the hand-back. Don't describe it as tested.

## 6. File the PR

Use `file-pr`. Put the step 5 evidence in the description.

## 7. Babysit the PR

Use `babysit-pr`. Before you act on a bot finding, check that this PR introduced the problem and that fixing it serves the goal from step 1. If not, dismiss it with a reason or ask the user. If a fix changes behaviour, prove that outcome again.

## 8. Hand back

Don't merge. Fetch the base branch, then check the PR's checks, reviews, and mergeability. Reply with:

- The PR link and one verdict:
  - **Ready to merge.** Checks pass, every review finding is fixed or dismissed, and GitHub reports the PR as mergeable.
  - **Waiting on approval.** A human approval is the only thing left.
  - **Blocked.** Say what blocks the PR, what you tried, and what you need.
- How you proved each outcome, and any outcome you couldn't prove.
- What `/simplify` and the Review Loop changed, and the findings you dismissed and why.
- Each comment that the diff still adds, and the outside constraint it states.
- The decisions you made without asking the user, and each place the change differs from what the user asked. These go here and never in the PR description.
- Every claim in this reply or the PR that you didn't verify on the head commit.

## After the hand-back

Any change after the hand-back, including a conflict fix, goes back through steps 3 to 5 and ends with a new step 8 reply.
