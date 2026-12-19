---
name: blast-radius
description: "Check what a proposed or implemented change could break outside the diff. Use for downstream impact, compatibility questions or a targeted impact check from code-review."
license: MIT
metadata:
  source: https://github.com/cursor/plugins/tree/37a77f767cd0a409a746e00bff005f6a9166d218/pstack/skills/blast-radius
---

Find the assumption that makes the change safe for an unchanged consumer. Try to break it.

## Trace the behaviour

Use the caller's comparison, including any in-scope local files. For a branch or PR, inspect the diff from its merge base with the target branch. For a proposal, inspect the current behaviour and label predictions. Name what changes for a user or another component. If the scope is ambiguous, resolve it before drawing conclusions.

Follow a changed value or event from producer to consumer. Look past symbol references where the contract crosses a boundary.

- For data, follow stored values, wire names, defaults, migrations and older clients. Try an old payload against the new reader or the reverse, depending on rollout order.
- For timing, trace retries, cache invalidation, unmount and teardown in order. Check the actual dependency version and local patches when its behaviour matters.
- For configuration, follow a default or identifier through its loader, generated files and deployed settings.

Pick the one or two assumptions whose failure would cause the most consequential plausible breakage. Name the trigger and the observable failure for each. A search with no matches only rules out the forms and locations searched.

## Test the assumption

Use a relevant project verification guide or existing test if it exercises that path. Otherwise run a small isolated probe against the real implementation. Make it fail on the predicted symptom. Where practical, compare the same probe on both revisions or with a known failing input. Reproduce in the running app if the result depends on the environment.

Respect the caller's permissions. Keep probes disposable, use isolated data and leave the working tree intact. When execution is unavailable, trace the failure path to the exact guard or missing evidence and mark the assumption **unverified**. Never count a passing unrelated suite as proof.

## Report

Lead with the changed behaviour, the assumption and the strongest evidence obtained. Give a reproducible command or minimal probe, the observed result and relevant `file:line` references. Redact private values.

- **Confirmed** findings name the affected consumer, trigger, likelihood and impact. Distinguish regressions from pre-existing failures.
- **Cleared** cases state what the check ruled out and within which versions or conditions.
- **Unverified** cases name what remains unknown and the cheapest check that would resolve it.

In **review mode**, return just this evidence to the caller. Skip empty categories. Keep one finding per failure, even if several callers share it.
