## What it does

`thermo-nuclear-review` performs a diff-scoped correctness and security audit of a branch, hunting for subtle bugs, cross-module breakages, security vulnerabilities, developer-experience regressions and feature-gate leaks.

It only reports issues introduced or modified by the diff and refuses to present findings with unfinished research. Whenever the codebase is accessible, the reviewer traces callers, backends and side effects end-to-end before assigning priority, and checks PR/MR discussion only after completing an independent fresh-eyes audit.

## When to reach for it

Type `/thermo-nuclear-review`, or the agent reaches for it when you ask for a thermo-nuclear or deep security and correctness review, or when [thermos](https://github.com/atoz-project/skills/blob/main/docs/engineering/thermos.md) dispatches it.

| Your situation | Reach for |
| --- | --- |
| Deep audit of a branch for bugs, breakages, security, devex and feature leaks | `thermo-nuclear-review` |
| Combined security/correctness and harsh maintainability review in parallel | [thermos](https://github.com/atoz-project/skills/blob/main/docs/engineering/thermos.md) |
| Maintainability, 1k-line file growth and structural simplification audit | [thermo-nuclear-code-quality-review](https://github.com/atoz-project/skills/blob/main/docs/engineering/thermo-nuclear-code-quality-review.md) |
| Spec compliance and documented coding standards review | [code-review](https://github.com/atoz-project/skills/blob/main/docs/engineering/code-review.md) |

## Fresh eyes first, then PR context

The reviewer audits the diff independently first so existing comments do not anchor its attention. Only if medium-to-high findings emerge and a PR exists does it inspect PR/MR threads (such as BugBot or human review comments) with `gh` or `glab`, validating and attributing any extra findings it incorporates.

## Common questions

**Why did it skip an obvious intentional breaking change?**

Under its intended breakage rule, a well-constrained breaking change that matches the branch's clear intent is not flagged unless the author appears unaware of wider implications or the change looks unsafe.

**Does it audit pre-existing issues in untouched code?**

No. Scope is strictly limited to added or modified code in the diff, including side effects that changed code causes elsewhere.

## It's working if

- Every finding traces directly to code added or modified in the diff, with concrete `file:line` evidence.
- No finding relies on "if handled elsewhere then this is ok" when the other side is readable in the repo.
- High-priority labels are reserved for verified, meaningful breakage or security risks.

## Where it fits

Use `thermo-nuclear-review` on its own for deep correctness and security audits, or as the correctness pass inside [thermos](https://github.com/atoz-project/skills/blob/main/docs/engineering/thermos.md). Pair it with [blast-radius](https://github.com/atoz-project/skills/blob/main/docs/engineering/blast-radius.md) when you need a live probe against an unchanged consumer. [Ask-matt](https://github.com/atoz-project/skills/blob/main/docs/engineering/ask-matt.md) helps you choose.
