## What it does

`/maintain-verification-skill` checks each mapped feature against the current source and a running app. It repairs stale verification instructions and helpers. A product failure keeps its original expectation and gets a reproduction.

## When to reach for it

Invoke it yourself after a command, screen or setup step changes, or when a familiar check starts failing.

## Prerequisites

You need an existing project [skill](https://www.aihero.dev/ai-coding-dictionary/skill) with a feature map and an isolated target you can drive. [Create-verification-skill](https://github.com/atoz-project/skills/blob/main/docs/engineering/create-verification-skill.md) builds the first one.

## What changed?

| Observation | Result |
| --- | --- |
| A documented rename replaced `read` with `show`, and the note still opens | Update the instructions and helper, then replay them. |
| The right command loses the saved note | Keep the expectation and report the failure. |
| A test account cannot reach the screen | Name the missing access and leave the route unverified. |

## Common questions

**Can the source review alone clear the map?**

No. Each feature needs a live check. An unreachable route is a gap even when other routes worked.

## It's working if

- You can see which features ran, which were blocked and where the evidence lives.
- Each correction has a successful replay.
- An incomplete pass reports the blocker without changing product code.

## Where it fits

Run this after [create-verification-skill](https://github.com/atoz-project/skills/blob/main/docs/engineering/create-verification-skill.md) when the guide may have drifted. [Ask-matt](https://github.com/atoz-project/skills/blob/main/docs/engineering/ask-matt.md) can route a product failure to diagnosis.
