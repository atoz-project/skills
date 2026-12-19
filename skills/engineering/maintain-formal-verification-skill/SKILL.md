---
name: maintain-formal-verification-skill
description: "Check formal verification against current code, update stale models and distinguish drift from real bugs."
disable-model-invocation: true
license: MIT
metadata:
  source: https://github.com/cursor/plugins/tree/37a77f767cd0a409a746e00bff005f6a9166d218/pstack/skills/maintain-formal-verification-skill
---

A passing check can describe an old implementation. Review the correspondence even when every check passes. Edit only the verification artifacts and the project skill.

## Establish the baseline

Read the named project skill or find skills that run a model checker, verifier or prover against named code. If none exists, stop and point the user to `/create-formal-verification-skill`.

For each check, collect the invariant, covered symbols, assumptions, bounds, command and last confirmed commit. If the commit is missing, use the last change to the verification as a provisional starting point and disclose it. If history is unavailable, review the entire mapping and state the gap. Run the existing command before editing and save its result.

## Trace changes

Inspect the commits and diffs since that starting point, plus uncommitted changes. Follow renames and splits. Search the whole repo for new writers to the guarded state. Compare each change with the model or harness.

- **No effect.** Explain why the claim and its mapping still hold.
- **Drift.** Update the mapping and verification to reflect new paths, value ranges or atomic steps. For example, releasing a lock between reading and writing a job creates another possible interleaving.
- **Changed promise.** Record the old and new wording and cite the decision, tests or other evidence of intent. Without that evidence, keep the original property.

Recheck that expected triggers remain reachable. For example, if completion became unreachable, an at-most-once check can still pass. Report the missing coverage separately and keep the check blocked until resolved.

Retain the bounds unless the code warrants changing them. Explain any reduction in coverage.

## Rerun and classify each check

- **Pass.** In an isolated copy, introduce a change that breaks the invariant. Reflect it in any separate model. Confirm the expected violation, discard the change and rerun the original. Repair a check that misses the break and repeat the rehearsal.
- **Counterexample.** Replay each step against the current code. Correct impossible steps in the verification and rerun. If the violation is reachable, report the sequence, harm and introducing commit when confirmed. Preserve the failure.
- **Blocked.** Record missing tools, incomplete searches, unresolved mappings or traces, or a rehearsal that still misses the break. State what would resolve each gap.

Refresh the project skill's commands and coverage record, then follow it once to reproduce the result. Advance each sync commit only to a revision whose mapping and result you confirmed. Leave it unchanged for blocked checks or when the mapping depends on uncommitted product edits.

Report the revisions reviewed and each check's outcome (in sync, updated, bug or blocked), the before and after results, evidence and remaining gaps. An updated model can expose a real bug. Flag any stale pass that hid one.
