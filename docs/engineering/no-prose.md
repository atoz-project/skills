## What it does

`/no-prose` audits instructions one claim at a time. It shows what to keep, move, remove or enforce. An operational rule stays in place while the proposed replacement is unverified.

## When to reach for it

Invoke it yourself when instructions get crowded or when you suspect that a check already enforces a rule.

| Request | Result |
| --- | --- |
| `/no-prose AGENTS.md` | A read-only report with file locations, evidence and a reason for each decision |
| `/no-prose --fix` | Apply justified changes in scope and report what now covers each removed rule |
| `/no-prose --eval` | Compare disputed guidance in isolated runs and recommend what to keep |

By default the audit starts with the root `AGENTS.md` and `CLAUDE.md` files. Name a file or directory to narrow or expand it.

## One sentence, two promises

“Every label must be unique and visible in the picker.” A duplicate check can justify removing the first half once a real duplicate fails and a valid case passes in the usual workflow. An omitted label might still pass that same check. The visibility requirement remains.

## Common questions

**What happens to product decisions and generated sections?**

Product decisions and safety constraints stay explicit. A generated block keeps its boundaries. Changes belong in the source that owns it. Specialised guidance can move to an existing document if the reader can still find it at the right time.

**Do I need a comparative evaluation to clean up one file?**

No. Request it when the value of the remaining advice is disputed. Three conditions with three trials each cost nine runs per task. A comparison of just two wordings takes six. Missing isolation or evidence leaves the result inconclusive.

## It's working if

- You can distinguish suggested changes from completed edits.
- Each replacement has evidence or a clear reason the original rule remains.
- A shorter instruction still tells you when to consult the relevant guidance.

## Where it fits

Use it after [correct](https://github.com/atoz-project/skills/blob/main/docs/engineering/correct.md) closes a gap or on its own. [Writing-for-agents](https://github.com/atoz-project/skills/blob/main/docs/productivity/writing-for-agents.md) guides rewrites. [Ask-matt](https://github.com/atoz-project/skills/blob/main/docs/engineering/ask-matt.md) helps you choose.
