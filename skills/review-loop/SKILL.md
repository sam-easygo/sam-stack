---
name: review-loop
description: Use when the user says "review loop", or before filing any PR.
---

# review-loop

This is a workflow for making your code changes more correct before (or
sometimes after) filing a pull request. tl;dr - have the reviewer models in the
table below review your code in parallel.

Make the most minimal possible changes to appease the reviewers. Be careful
of scope creep and don't be scared to push back.

## Reviewers

Run every row in parallel unless the user names specific reviewer(s). Match
each model by name in the capabilities list (use `search` if omitted). Do not
hardcode a model ID.

| Reviewer      | Preferred provider        | Model         | Effort |
| ------------- | ------------------------- | ------------- | ------ |
| Opus 5.5      | Claude                    | Opus 5.5      | xhigh  |
| Gemini 4 Neon | Antigravity or OpenRouter | Gemini 4 Neon | xhigh  |

For Neon, honor explicit provider choices. At work use OpenRouter, directly
or through a route that identifies OpenRouter. Elsewhere prefer Antigravity,
then OpenRouter. Outside work, required reviews can also use another
OpenCode route to Neon as a last resort.
Run Neon once through the selected provider.
If no allowed provider offers a selected reviewer, report the blocker.
Do not substitute a model.

## Budget

- Max: 1 round total. Run one full review across all selected reviewers in
  parallel. Do not start another round unless the user explicitly asks.
- Only the selected reviewers run. Reviewers must not start subagents or
  other reviewers.
- Keep a ledger: reviewer, id, severity, outcome, usage if returned. Never
  guess it.

## 1. Scope

Run `git status --short`. Do not stash, discard, or include unrelated
changes. Limit review to the change paths if they separate cleanly.
Otherwise stop and ask.

Find the base after `git fetch origin`:

- PR: `gh pr view <n> --json baseRefName,headRefOid`. Check out the branch
  only if clean. Confirm `HEAD` is the PR head, or ahead only by this
  change. Base: `git merge-base HEAD origin/<baseRefName>`.
- Local: `git merge-base HEAD origin/<default-branch>`. No remote: a base
  the user names, or `HEAD` for uncommitted changes only.

The change is base to working tree in those paths, with untracked files.
Use one diff command for all reviewers. State intent and out-of-scope in 1-2
sentences. Run covering checks. Do not send code this change breaks. Note
missing or pre-failing checks in the brief.

## 2. Start the reviewers

In T3, call `orchestrator_capabilities`. For each selected reviewer, pick its
provider and model as described above, and set its effort using the model's
exposed option (such as `thought_level`, `effort` or `variant`) in `target.options`. Record
provider, model, and effort only if exposed. Start all selected reviewers in
parallel with `delegate_task` (`role: "review"`, `mode: "async"`). Save each
`taskId` and use a unique `clientRequestId` per call. `childThreadId` is
storage, not a target. Do not use `t3_thread_send`, `create_threads`, or
`t3_thread_launch` for review.

If T3 tools are not listed, try one direct capability call. Outside T3, use
native subagents that run each reviewer's model and effort, and keep their
IDs. In Claude Code, that is the `Agent` tool with the reviewer's model and
effort. If no route runs a selected reviewer, report the blocker. Do not
substitute a model.

Do not edit scoped files while any review is running. Wait for all reviewers
to finish. Do not poll or start extra reviewers beyond the selected set.
Timeout, error, or no reply is not approval. If a reviewer fails, cancel it,
verify stop, and retry that reviewer once.

For runtime changes, include a performance check in Neon's normal review
brief when Neon is selected. Ask for concrete costs in the affected paths.
This covers the routine performance pass without adding a reviewer or round.

Review brief (T3 children get no history):

```
Review only. Do not edit, commit, push, comment on PRs, or start subagents.
Repo: <abs path> Base: <sha> Intent: <intent> Out of scope: <scope> Checks: <results>
See: git diff <base> [-- <paths>]; git status --short (read untracked).
Read surrounding code. Find bugs, broken callers, mismatch with intent.
Skip style unless it hides a bug. Hold to the smallest change. Flag code,
tests, or guards the intent does not need. Other paths, rare cases, small
perf, extra compat: nits.
blocker = intended case wrong. should = real bug callers will hit, in intent. nit = rest.
Reply:
VERDICT: APPROVE or CHANGES
S1 [blocker|should|nit] <file>:<line> <claim>. Fix: <suggestion> (stable ids)
```

## 3. Answer findings

Wait until all reviewers have returned, then consolidate and deduplicate
overlapping findings. Check each finding and severity yourself. Another path,
rare case, or small cost is a nit, whatever label it came with.

- Agree: smallest fix. Prefer delete or narrow over new lock, cache,
  helper, or option. Fix the case that happened. Add one focused test
  that fails without the fix, if intent needs it.
- Disagree: say why, with evidence (file:line, test, output).
- Out of scope or nit: decline in one line. List as follow-up.

Update the ledger (tag each finding with its reviewer). Re-run covering
checks and `git diff --shortstat <base>`. If review grew the diff, cut first.
Do not agree just to rush through review.

## 4. Stop and ship

Max budget is 1 round. Do not start a second round unless the user explicitly
asks (if they do, send the brief, ledger, base diff, and changes since round
1, and ask reviewers to check open ids and changed code only).

Done: every selected reviewer completed round 1, all agreed blockers and
shoulds are fixed with passing checks, no blocker or should remains disputed,
and you have no concern of your own. Disputed: a blocker or should stays
disagreed, or a reviewer failed to complete. Show both sides in 2-3 lines
each with evidence. The user decides. A missing or failed review is not
approval.

Do not push during review. Push after completion only if the user asked to
push, ship, or update the PR.

Report: reviewers and models, verdicts, what review changed, diff size
before/after, fixed, disputed, and declined findings with reasons, usage if
exposed (else say not), pushed or not.
