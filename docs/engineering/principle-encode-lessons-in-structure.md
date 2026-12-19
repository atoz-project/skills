## What it does

`/principle-encode-lessons-in-structure` takes one correction and asks where the mistake could have been prevented. It compares the cost of changing the design, using types, adding a static check or testing the behaviour. It also identifies decisions that still need judgment.

## When to reach for it

- Ask directly when you are about to repeat an instruction and want a better way to prevent the error.
- [Correct](https://github.com/atoz-project/skills/blob/main/docs/engineering/correct.md) uses it to weigh fixes for recurring incidents.
- [No-prose](https://github.com/atoz-project/skills/blob/main/docs/engineering/no-prose.md) uses it to decide whether an instruction has a reliable replacement.

The shared [skill](https://www.aihero.dev/ai-coding-dictionary/skill) respects the caller's scope. A read-only audit stays read-only.

## Which part can a check decide?

Suppose a catalogue lists every command with a recommendation for when to use it. A generated catalogue could eliminate omissions. If people curate its grouping and order, a small completeness check may be cheaper. A reviewer still decides whether the recommendation makes sense.

## Common questions

**Do we need another check if one already exists?**

Trace the failure through the existing workflow first. A check might cover the exact case but never run on the affected path. Connecting it can close the gap without adding another rule.

## It's working if

- You know which wrong example the safeguard catches and which valid example it accepts.
- The proposal explains its cost and why a stronger option would be a poor fit.
- A judgment call retains the guidance a person needs to make it.

## Where it fits

This is a standalone design aid shared by both audits. [Ask-matt](https://github.com/atoz-project/skills/blob/main/docs/engineering/ask-matt.md) can help you choose between a specific correction and a broader review.
