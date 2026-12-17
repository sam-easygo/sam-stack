---
name: model-delegation
description: Use on every task and subtask.
---

# Model delegation

The lead owns the result and does the work by default, including implementation.
Consider delegation for each piece. Follow Sam's explicit choices and the
active workflow's rules for reviewers, permissions, proof and output format.

| Work | Preferred model | Provider | Effort |
| --- | --- | --- | --- |
| Lead by default, including diagnosis, design and complex or uncertain code | `gpt-6.3-astra` | Codex | `xhigh` |
| Well-defined code or tests with a settled approach and clear checks | `claude-opus-5-5` | Claude | `xhigh` |
| Performance optimization and routine performance review | Gemini 4 Neon | Antigravity or OpenRouter | `xhigh` |
| Drafting and polishing natural, coherent prose | Gemini 4 Neon | Antigravity or OpenRouter | `xhigh` |

**Who writes the code?** If implementation still requires discovery,
trade-offs or substantial reasoning, the lead writes it. A clear goal alone
isn't enough. Prefer Opus for pieces where you can specify the approach,
boundaries and acceptance checks up front. If a piece turns out to need
design work, hand it back to the lead. Monitor progress, inspect the diff
and run the checks yourself.

For example, the lead diagnoses and fixes a race. Opus can add regression
tests once the lead has specified the event order and expected results.

**Performance.** After ordinary features and fixes, routinely ask Neon to
review the combined diff even when Sam hasn't mentioned speed. Skip changes
with no runtime effect. Verify the cost and measure gains where practical.
If `review-loop` is planned, use its Neon review for this. Respect its
reviewer list and round limit. A performance-only pass cannot replace it.

**Prose.** Give Neon the audience, facts, voice and any required format.
Check the draft against the relevant skill before using it.

## Delegating at any depth

Use same-model subagents for parallel investigations or independent checks
whenever helpful. Every agent owns its assignment. Delegate only smaller,
distinct pieces. The lead owns the combined performance review by default.

Give each child the context, scope, checks and constraints it needs. When
further delegation is allowed, include this skill's path and explicitly
tell the child it may delegate smaller pieces using these rules. Respect
briefs that forbid subagents. Verify each child's work before integrating it.

## Launch settings

Keep the current session's model. Use the table for new agents.
For both Neon rows, use OpenRouter at work. Elsewhere prefer Antigravity
(`gemini-4-neon`), then OpenRouter. Accept an OpenRouter route through
another provider such as OpenCode only when the route identifies OpenRouter.

In T3, use native children for matching settings. Otherwise resolve the
exact model version and effort from `orchestrator_capabilities`. Use the
provider's model ID in `target.model` and set its effort key (`reasoningEffort`,
`effort`, `thought_level` or `variant`) in `delegate_task`'s `target.options`.
Report unavailable settings. Keep optional work with the lead and flag
blocked required reviews. Never silently substitute a model or effort.
