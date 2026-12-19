## What it does

`/correct` finds engineering mistakes that escaped through the same gap on separate occasions. It ranks ways to prevent the next incident. Each recommendation needs at least two independent examples and a gap that still exists.

## When to reach for it

Run it yourself when a fix feels familiar. For a question about one [session](https://www.aihero.dev/ai-coding-dictionary/session), start with [retro](https://github.com/atoz-project/skills/blob/main/docs/engineering/retro.md).

| Request | Scope |
| --- | --- |
| `/correct` | A read-only report starting from recent changes and tracing their causes |
| `/correct --full-history` | A read-only audit across all reachable history in scope |
| `/correct --fix` | Implement the selected prevention measures, starting with the highest-return class by default |

You can combine the two options or describe the same intent in plain language. Fixing leaves commits and publication to separate instructions.

## Prerequisites

Use a checkout with the relevant Git history. A shallow clone or missing review records can limit the evidence. The report names what it could inspect.

## Count incidents

A command was added to a registry and left out of the catalogue. Its fix was backported to another branch. Those commits describe one incident. If a later command is independently left out, the pair qualifies.

A catalogue check might already catch both omissions. The next question is whether the usual workflow actually runs it.

## Common questions

**What if the proposed solution costs more than the mistake?**

The ranking weighs avoided harm against implementation, upkeep and the risk of needless complexity. Leaving a low-impact case alone can be the best outcome.

**What if there is only one example?**

It stays out of the ranking. For a known failure you want to prevent now, use [principle-encode-lessons-in-structure](https://github.com/atoz-project/skills/blob/main/docs/engineering/principle-encode-lessons-in-structure.md).

## It's working if

- Each ranked item points to separate incidents and a concrete remaining gap.
- Existing checks get credit for exactly the paths they cover.
- After a fix, you can reproduce the failure on a past mistake and see a valid case pass.

## Where it fits

Use this periodically or after [retro](https://github.com/atoz-project/skills/blob/main/docs/engineering/retro.md) spots a pattern. [No-prose](https://github.com/atoz-project/skills/blob/main/docs/engineering/no-prose.md) can revisit instructions after a fix. [Ask-matt](https://github.com/atoz-project/skills/blob/main/docs/engineering/ask-matt.md) helps choose the next step.
