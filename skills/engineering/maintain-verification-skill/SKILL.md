---
name: maintain-verification-skill
description: "Check a project's verification skill against source and live behavior, then repair stale instructions and helpers."
disable-model-invocation: true
license: MIT
metadata:
  source: https://github.com/cursor/plugins/tree/37a77f767cd0a409a746e00bff005f6a9166d218/pstack/skills/maintain-verification-skill
---

Find the project-local skill that drives the requested app and maps its features, usually `.agents/skills/verify-<app>/`. Resolve ambiguity with the user. If none exists, stop and point them to `/create-verification-skill`. Limit edits to the selected runtime skill's own instructions, feature map and helpers.

## Compare the map with source

Check `features/README.md` against its sibling files for broken links, duplicates and omissions. Review recent changes to user entry points for new or retired features. For **every feature**, trace its entry points in source, note likely drift with file references and prepare a live check with an expected result. For a large map, parallelize source checks by feature if available. Start each read-only subagent with a fresh context window. Keep all live interaction and edits with one coordinator.

## Drive the app

Exercise every mapped feature at least once, even if the source review looked clean. Cover changed entry points and record which routes you actually tried. Use disposable data, isolated sessions and safe external service boundaries.

- Follow the skill's launch and doctor instructions. Drive a long-lived instance serially or start a fresh session per short-lived command. Check the target before first use of each session and after a failed drive. Reset or relaunch if the UI is stuck.
- Keep a scratch record of the expected and observed results, side effects and redacted evidence path per feature. Record each unreachable route and the specific prerequisite that prevented verification. Keep such routes out of the pass count.
- Clean up run-owned state after each attempt, including failed retries. Stop only your own instances after their last use and verify that evidence survived teardown.

## Triage discrepancies

| Finding | Action |
| --- | --- |
| Source and live behavior confirm an intentional change | Correct the map, prerequisites or instructions. |
| The feature works through the public interface but a helper or doctor check fails | Repair the helper or check, document its invocation and keep scripts executable. |
| Behavior violates the expected contract, or intent is unclear | Preserve the expectation. Report the suspected product problem with reproduction steps and evidence. |

Retry a repaired doctor check once before declaring the run blocked. Replay affected journeys after each correction, restarting any invalidated sessions. Keep only verified edits. Review the diff for unrelated changes.

Report **clean** if every feature passed both reviews without edits, **changed** for a complete pass with verified corrections, or **blocked** for incomplete coverage, unresolved failures or lost evidence. Include the coverage count, verified changes, remaining gaps and evidence location. Keep scratch notes out of the repo.
