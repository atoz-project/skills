## What it does

`/thermos` runs both thermo-nuclear review passes against a branch or PR in parallel and combines their results into one deduplicated verdict. One [subagent](https://www.aihero.dev/ai-coding-dictionary/subagent) audits correctness, security, devex and feature-gate leaks with [thermo-nuclear-review](https://github.com/atoz-project/skills/blob/main/docs/engineering/thermo-nuclear-review.md), while the second audits structural maintainability with [thermo-nuclear-code-quality-review](https://github.com/atoz-project/skills/blob/main/docs/engineering/thermo-nuclear-code-quality-review.md).

Both passes start in a fresh [context window](https://www.aihero.dev/ai-coding-dictionary/context-window) from the same pre-gathered diff and changed-file contents, and neither pass sees the other's conclusions before reporting. Overlapping findings carry more weight in the final synthesis, and disagreements are resolved explicitly instead of being buried.

## When to reach for it

You invoke this by typing `/thermos`, and the agent will not reach for it on its own.

| Your situation | Reach for |
| --- | --- |
| You want both a deep bug/security audit and a strict structural code-quality audit on a branch | `/thermos` |
| You only want bugs, breakages, security, devex and feature-gate checks | [thermo-nuclear-review](https://github.com/atoz-project/skills/blob/main/docs/engineering/thermo-nuclear-review.md) |
| You only want structural simplification, 1k-line and spaghetti checks | [thermo-nuclear-code-quality-review](https://github.com/atoz-project/skills/blob/main/docs/engineering/thermo-nuclear-code-quality-review.md) |
| You want repo coding standards checked alongside spec compliance | [code-review](https://github.com/atoz-project/skills/blob/main/docs/engineering/code-review.md) |

## Two passes, one synthesis

Gather the diff and full changed-file context once, then dispatch both passes together. Each pass stays scoped to the diff and cannot spawn nested subagents. The final report puts the unified verdict and highest-signal findings first rather than repeating raw subagent logs verbatim.

## Common questions

**How is `/thermos` different from `/code-review`?**

[code-review](https://github.com/atoz-project/skills/blob/main/docs/engineering/code-review.md) checks two axes: documented repo standards plus spec compliance, and keeps those axes separate. `/thermos` checks two different axes: deep correctness/security breakage and harsh structural maintainability, then deduplicates and ranks them into one prioritized verdict.

**Do I need both supporting skills installed?**

Yes. `/thermos` dispatches [thermo-nuclear-review](https://github.com/atoz-project/skills/blob/main/docs/engineering/thermo-nuclear-review.md) and [thermo-nuclear-code-quality-review](https://github.com/atoz-project/skills/blob/main/docs/engineering/thermo-nuclear-code-quality-review.md) so each subagent loads the complete rubric. Installing the plugin bundles all three together.

## It's working if

- Both review passes launch in parallel in fresh context windows with the same diff and changed-file context.
- Overlapping bugs or structural flaws appear once with higher weight instead of duplicated across two reports.
- Every finding cites a concrete `file:line` reference and verified evidence rather than unverified guesses.

## Where it fits

`/thermos` is a standalone pre-merge deep audit you reach for on high-risk or complex branches, alongside or after [code-review](https://github.com/atoz-project/skills/blob/main/docs/engineering/code-review.md). For downstream impact on unchanged consumers, pair it with [blast-radius](https://github.com/atoz-project/skills/blob/main/docs/engineering/blast-radius.md). [Ask-matt](https://github.com/atoz-project/skills/blob/main/docs/engineering/ask-matt.md) helps you choose.
