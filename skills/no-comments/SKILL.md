---
name: no-comments
description: Removes code comments that don't belong by turning each one into code, a test, or nothing. Use on a diff, which `deliver` does for you, or when the user asks to clean comments out of a path, or says "no-comments".
---

# No comments

The rule and its one exception are in [Write no comments](../engineering-principles/SKILL.md#write-no-comments). This skill applies the rule to a diff or to a path.

## 1. Pick the scope

- **Diff.** The comments that the diff adds or changes, and each existing comment that the diff makes false. `deliver` runs this mode on its own diff.
- **Path.** Every comment in the files or directory the user names. If the user names no path, count the comments in each top-level directory and ask which one to start with. Keep each PR to one module, or about 50 changed comments.

A comment that a tool reads, such as a lint suppression or a license header, is out of scope.

## 2. Classify each comment

Give a fresh subagent the scope and none of your reasoning. In diff mode, an author defends its own comments. Ask it for one outcome per comment, with its file and line:

- **Delete.** The comment repeats the code, narrates it, tells history, is commented-out code, or is false.
- **Reshape.** The comment says what the code should say. Name the rename, the extracted function, the named constant, or the type that replaces it.
- **Keep.** The comment states a constraint from outside our code. Check the claim against its source: the link, the vendor docs, or the commit that added it. Delete a claim that the source doesn't support.
- **Encode.** The comment claims a constraint inside our code: "do not remove", "IMPORTANT", "must run before X". Run the `why` skill on the code, scoped to source control. If the claim is false, delete the comment. If it is true, name the test or type that would enforce it.

When the subagent can't tell which outcome applies, the answer is delete.

## 3. Apply the outcomes

Check each outcome against the code before you apply it.

In diff mode, apply all four. When a comment excused a workaround, fix the workaround. Put any why that the code can't hold in the commit message.

In path mode, change no behavior. A rename, an extraction, and a named constant are fine. For an Encode outcome, write the test when the code already has a cheap place for one. Otherwise, keep the comment and list it as a follow-up. A comment that excuses a workaround is a follow-up too: delete the comment and report the workaround.

List each TODO and FIXME that you delete, with its file and line, so the user can file the ones that matter.

## 4. Check and hand back

Run the repo's format, lint, type-check, test, and build commands until they pass.

In diff mode, return to `deliver`. In path mode, open a PR with `file-pr`. The PR description gives the count of deleted, reshaped, kept, and encoded comments, each kept comment with its source, the deleted TODOs, and the follow-ups.
