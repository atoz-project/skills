---
name: create-formal-verification-skill
description: "Check one software invariant and write a project skill that can rerun the verification after a change."
disable-model-invocation: true
license: MIT
metadata:
  source: https://github.com/cursor/plugins/tree/37a77f767cd0a409a746e00bff005f6a9166d218/pstack/skills/create-formal-verification-skill
---

## Pick one invariant

Start in the area the user named. Read the code, tests and design decisions. Choose one promise whose failure would hurt users and whose edge cases tests rarely reach. State it in the project's words. For example, once a job is reassigned, the previous worker can no longer complete it. A stale completion could discard the new worker's result.

## Build the check

Prefer a tool the repo already runs. Let the claim decide the method.

- **Event ordering.** Model the smallest state machine that includes the competing actions. Explore their interleavings with a model checker. Map each transition to a file and symbol. Treat a step as atomic only where the implementation guarantees it.
- **Input or data invariants.** Use a verifier that checks the implementation directly. Where a finite bound cannot answer the question, seek a proof with explicit assumptions.
- **No suitable verifier.** Exercise the actual code with generated inputs and report the evidence as testing. State which formal claim remains open.

Check for a vacuous pass. When the promise depends on a trigger, show a reachable example and include that coverage check in the rerun command. For example, a queue that can never complete a job also completes it at most once. Report a missing expected trigger as a coverage gap, separate from a violation.

Make the check reproducible with a pinned tool version and one command. Record the result before changing anything else. A timeout or incomplete search leaves the claim open. For each counterexample, replay the steps against the code. Correct impossible transitions in the model and rerun. Flag traces you cannot resolve as inconclusive. Preserve a reachable violation as a finding. Keep the property intact and leave product fixes to the user unless requested.

## Leave a runnable skill

Follow the project's skill layout, defaulting to `.agents/skills/verify-<app>-formal/SKILL.md`. Reuse an existing formal skill for the same area. Give it a YAML `name` matching its directory and a `description` identifying when to rerun. Include the working directory, setup and exact command.

Include a coverage record per check with its invariant, files and symbols, model mapping, assumptions, bounds, exclusions, and the last commit confirmed to match the verification. Record uncommitted differences separately. Explain how to inspect changes since that commit, update the mapping before running, interpret failures and advance the record only after confirming correspondence.

## Test the skill

Follow it in a disposable copy. Break the invariant in the implementation, for example by dropping the worker ownership check. For a separate model, follow the generated instructions to reflect that change in the model. Require the expected violation. A passing stale model or a build failure misses the break. Repair the verification and retry. Discard the scratch change and reproduce the baseline.

Report the skill path, command, method and why it fits, scope, result, and what remains unchecked. Describe any violation as a sequence of actions and its impact. Point the user to `/maintain-formal-verification-skill` after changes to covered code. Mark the skill as a draft if the rehearsal was incomplete.
