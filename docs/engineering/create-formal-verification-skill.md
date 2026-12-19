## What it does

`/create-formal-verification-skill` takes one promise the code must keep, called an **invariant**, and builds a repeatable check for it. It records what the check covers and tries a deliberately broken copy to see whether the check can catch a violation.

## When to reach for it

Invoke it yourself when a failure depends on a combination of inputs or an order of events that ordinary examples rarely exercise.

- For a promise across possible event orders, use this command.
- For a user journey through the running app, use [create-verification-skill](https://github.com/atoz-project/skills/blob/main/docs/engineering/create-verification-skill.md).

## Prerequisites

The project needs a place for the check and a local [skill](https://www.aihero.dev/ai-coding-dictionary/skill), usually `.agents/skills/verify-<app>-formal/`. The method depends on the property and available verification tools.

## What “at most once” covers

A queue item should complete at most once, even after retries. A check can explore every reachable state of one item when each event is atomic. That still leaves a question about two workers reading the same item before either writes its result. You need a model that includes those separate steps to answer it.

A queue that never completes a job also satisfies “at most once”. A separate coverage check shows that a job can actually complete.

## Common questions

**Is a passing test with generated inputs a proof?**

No. The report identifies that fallback as testing and leaves the formal claim open. An incomplete search also leaves it open.

## It's working if

- One command reproduces the result, and you can see the assumptions and bounds.
- A broken copy produces an actual violation, or the report explains why the check is still a draft.
- A real counterexample includes the steps that reach it.

## Where it fits

Run the generated check after edits. [Maintain-formal-verification-skill](https://github.com/atoz-project/skills/blob/main/docs/engineering/maintain-formal-verification-skill.md) revisits the mapping when the implementation changes. [Ask-matt](https://github.com/atoz-project/skills/blob/main/docs/engineering/ask-matt.md) helps choose between verification methods.
