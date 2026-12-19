## What it does

`/create-verification-skill` turns a user journey into a project [skill](https://www.aihero.dev/ai-coding-dictionary/skill) you can run again. It tries the written instructions on a fresh instance and checks that the evidence survives cleanup.

## When to reach for it

Invoke it yourself when verifying a change keeps requiring the same manual setup and steps.

- For a new app or interface, start with the journey you care about most.
- For a feature map you already have, use [maintain-verification-skill](https://github.com/atoz-project/skills/blob/main/docs/engineering/maintain-verification-skill.md).

## Prerequisites

Use a checkout where the app can run with disposable data. The generated files live in the project's local skills directory, usually `.agents/skills/verify-<app>/`.

## The feature map

The map connects an action to an observable result. For a notes CLI, saving a note is only half the check. A separate process must be able to read it back. Looking up a missing ID should fail predictably and leave the saved note intact.

## Common questions

**Does the first run cover the entire app?**

It proves at least one mapped journey before handoff and names the routes still untested. A startup or isolation failure leaves the missing prerequisite explicit.

## It's working if

- You can repeat the journey from a clean start using the generated instructions.
- You can inspect the result after the test data and processes are gone.

## Where it fits

Use the generated skill for everyday checks. [Maintain-verification-skill](https://github.com/atoz-project/skills/blob/main/docs/engineering/maintain-verification-skill.md) revisits the map as the app evolves. [Ask-matt](https://github.com/atoz-project/skills/blob/main/docs/engineering/ask-matt.md) helps you choose a starting point.
