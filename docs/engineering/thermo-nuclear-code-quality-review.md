## What it does

`thermo-nuclear-code-quality-review` runs an unusually strict maintainability audit focused on structural simplification, abstraction quality, file-size growth and spaghetti-condition regressions.

Working behavior alone does not pass its approval bar. The reviewer actively searches for **code judo** moves: restructurings that keep behavior identical while deleting whole branches, layers, wrappers or special cases, and treats files crossing 1,000 lines or ad-hoc branching bolted into shared flows as presumptive blockers.

## When to reach for it

Type `/thermo-nuclear-code-quality-review`, or the agent reaches for it when you ask for a thermo-nuclear code quality audit or harsh maintainability review, or when [thermos](https://github.com/atoz-project/skills/blob/main/docs/engineering/thermos.md) dispatches it.

| Your situation | Reach for |
| --- | --- |
| Harsh maintainability, code-judo simplification, 1k-line and spaghetti review of a diff | `thermo-nuclear-code-quality-review` |
| Combined correctness/security and code-quality audit in parallel | [thermos](https://github.com/atoz-project/skills/blob/main/docs/engineering/thermos.md) |
| Bugs, breakages, security, devex and feature-gate leak audit | [thermo-nuclear-review](https://github.com/atoz-project/skills/blob/main/docs/engineering/thermo-nuclear-review.md) |
| Surveying an entire codebase for deepening opportunities | [improve-codebase-architecture](https://github.com/atoz-project/skills/blob/main/docs/engineering/improve-codebase-architecture.md) |

## Code judo over local polish

Findings are ordered by structural impact first: architectural regressions, missed code-judo simplifications, spaghetti branching growth, weak type or boundary contracts and files crossing 1,000 lines. Cosmetic nits are skipped whenever larger structural problems exist.

## Common questions

**Is crossing 1,000 lines always rejected?**

It is a presumptive blocker when a diff pushes a file from under 1,000 lines to over 1,000 lines without a compelling structural reason. The reviewer asks for decomposition first and waives it only when the larger file has a clear structural justification and stays cleanly organized.

**How does this differ from `improve-codebase-architecture`?**

[improve-codebase-architecture](https://github.com/atoz-project/skills/blob/main/docs/engineering/improve-codebase-architecture.md) surveys the whole codebase for deepening candidates. `thermo-nuclear-code-quality-review` gates a single branch or PR diff before merge.

## It's working if

- Feedback targets structural regressions, unnecessary indirection, weak boundaries or spaghetti branches instead of cosmetic nits.
- Suggestions propose deleting complexity or reframing the model rather than shuffling the same logic into more wrappers.
- A diff that crosses 1,000 lines or scatters feature checks across shared code gets flagged explicitly as a blocker.

## Where it fits

Use `thermo-nuclear-code-quality-review` standalone on a branch or PR, or as the maintainability pass inside [thermos](https://github.com/atoz-project/skills/blob/main/docs/engineering/thermos.md). Pair it with [codebase-design](https://github.com/atoz-project/skills/blob/main/docs/engineering/codebase-design.md) when designing the cleaner module shape. [Ask-matt](https://github.com/atoz-project/skills/blob/main/docs/engineering/ask-matt.md) helps you choose.
