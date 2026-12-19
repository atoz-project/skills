## What it does

`/maintain-formal-verification-skill` checks whether a formal model still represents the implementation. It traces changes since the last confirmed revision, including new ways to modify the same state. A passing result can still describe yesterday's code.

## When to reach for it

Invoke it yourself after a refactor, a change to retries or locking, or a merge that touched verified behaviour.

## Prerequisites

Start with a project [skill](https://www.aihero.dev/ai-coding-dictionary/skill) and a check you can rerun. [Create-formal-verification-skill](https://github.com/atoz-project/skills/blob/main/docs/engineering/create-formal-verification-skill.md) builds them and records the initial coverage.

## Drift or a bug?

| Change | What to expect |
| --- | --- |
| A retry event gets a new name with the same behaviour | Refresh the mapping and verify that the check still detects a broken copy. |
| A completed item can be claimed and completed again | Replay the sequence against the implementation and preserve a reachable violation. |
| A job can no longer complete at all | Flag the missing coverage even if the at-most-once check passes. |
| The verifier stops before exploring the agreed scope | Report the gap and keep the previous confirmed revision. |

## Common questions

**What if the model is stale and the code is wrong too?**

Both can be true. Correcting the model can expose a new counterexample. The report distinguishes the model correction from a failure that the real code reproduces.

## It's working if

- You can identify the revisions reviewed and the result before and after the update.
- You can tell which counterexamples are reachable and which checks remain blocked.
- Every change to the property or its bounds has a reason you can inspect.

## Where it fits

This maintains checks built with [create-formal-verification-skill](https://github.com/atoz-project/skills/blob/main/docs/engineering/create-formal-verification-skill.md). [Ask-matt](https://github.com/atoz-project/skills/blob/main/docs/engineering/ask-matt.md) can point you to a live app check instead.
