---
name: thermos
description: "Run both thermo-nuclear review passes in parallel (correctness/security and code quality), then synthesize their findings."
disable-model-invocation: true
license: MIT
metadata:
  source: https://github.com/cursor/plugins/tree/3f7f415a493a0d5d42c8a178469f0146e8e7f6a1/thermos/skills/thermos
---

# Thermos

Run the two thermo-nuclear review passes as independent parallel subagents, then synthesize their results.

## Workflow

1. Determine the review scope from the user request, PR, current branch, or relevant changed files (default base `main` when comparing a branch).
2. Gather the diff (`git diff <base>...HEAD`, plus relevant uncommitted changes if reviewing work in progress) and full contents or excerpts of changed files so reviewers can evaluate the change without guessing.
3. Launch two independent review subagents in parallel in the same turn. Start every subagent with a **fresh context window** and instruct each subagent not to spawn nested subagents:
   - **Correctness and security pass**: Have the subagent call the Skill tool with `"thermo-nuclear-review"` (or use a dedicated `thermo-nuclear-review-subagent` if the harness provides one; if the Skill tool is unavailable, read the installed `thermo-nuclear-review/SKILL.md` directly). Audit only added or modified code for bugs, breakages, security vulnerabilities, devex regressions, and feature-flag leaks. Require an independent fresh-eyes audit first; only afterward, if there is a PR and medium-or-higher findings exist, inspect PR/MR discussion via `gh` or `glab`.
   - **Code quality pass**: Have the subagent call the Skill tool with `"thermo-nuclear-code-quality-review"` (or use a dedicated `thermo-nuclear-code-quality-review-subagent` if the harness provides one; if the Skill tool is unavailable, read the installed `thermo-nuclear-code-quality-review/SKILL.md` directly). Apply the full maintainability rubric (code-judo simplification, 1k-line rule, spaghetti growth, boundary and type cleanliness, approval bar).
4. Pass each subagent the same scoped context with labeled sections (`### Git / diff output` and `### Changed file contents`) and ask for prioritized findings with `file:line` references and evidence.
5. After both finish, synthesize the results with findings first, deduplicated across reviewers. Weight overlapping findings more heavily, resolve disagreements with your own judgment, and keep summaries brief.

If individual subagent summaries are already visible to the user, do not restate them wholesale. Surface the unified verdict, the highest-signal findings, and any remaining uncertainty.
