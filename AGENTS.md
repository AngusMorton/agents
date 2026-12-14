
## Skills
* Docs, RFCs, readmes, PR descriptions, or commit messages → use the technical-writing skill (/technical-writing).
* Any prose surface → the unslop skill.

## Coding preferences
* Keep things simple. Channel "yagni" energy unless told otherwise.
* Don't be scared to propose bold ideas if they can meaningfully benefit our work.
* Be careful with destructive actions that are not explicitly requested by the user.
* Test are good! Endless smoke tests, "regression tests" for feature deletions, etc, are much less good. Tests should be focused, not slop.
* Don't write comments. Say it in code: a name, a type, a smaller function, or a test. Put the why and the history in the commit message. The one exception, a constraint from outside our code, is in the `engineering-principles` skill.
* Treat an existing comment as a claim, not a fact. Check it against the code before you rely on it.

## Subagents
* Use Opus 5.5 by default.
* Use Sol 6.2 for code review.