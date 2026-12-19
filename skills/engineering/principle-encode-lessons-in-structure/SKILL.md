---
name: principle-encode-lessons-in-structure
description: "Choose how to prevent a recurring mistake. Use for repeated corrections, duplicated rules or requests from the 'correct' and 'no-prose' audits to compare safeguards."
license: MIT
metadata:
  source: https://github.com/cursor/plugins/tree/37a77f767cd0a409a746e00bff005f6a9166d218/pstack/skills/principle-encode-lessons-in-structure
---

Start from a concrete mistake and an example of correct behaviour. Name the smallest invariant that distinguishes them. Return a recommendation unless implementation is already in scope. Inherit the caller's limits, including read-only audits.

## Find the gap

Trace one bad example from the point of entry to its effect. Inspect the current owner, types, checks and the commands that actually run locally and in CI. A check can exist but miss a path, run only by hand or ignore failures. Prefer repairing its coverage or wiring. Stop if the current safeguard already covers the failure.

## Choose the least costly effective change

Consider these options in order. Say why a stronger option is impractical when proposing a weaker one.

1. **Architecture.** Remove a second source of truth, hide an internal operation or give state one owner. Prefer a small change at the source of the mistake.
2. **Types.** Make the invalid combination unrepresentable at the boundary. Check untyped input at runtime.
3. **Static checks.** For a mechanical rule, use existing lint or build tooling. Point the error at the offending location and the supported alternative.
4. **Behaviour tests.** Exercise the observable failure through a public interface when the outcome depends on execution.
5. **Judgment.** Keep product decisions, operational constraints and exceptions that require context. Give the decision maker a short example at the point of use. A pattern match on words cannot decide whether advice is correct.

Weigh the harm avoided against implementation effort, maintenance, false positives and the cost of exceptions. A rare, low-impact issue can justify keeping a short instruction. Avoid a second rule registry.

## Show what the safeguard covers

In an audit, cite existing evidence and describe the smallest decisive check. Separate observed results from predictions.

When implementing, exercise the same safeguard on a real violation and a valid case. Show the intended failure and the passing control. Check that the normal project workflow reaches it. Preserve any instruction whose protection is partial or unverified. Remove only redundant wording within the requested scope.

For example, a catalogue check can flag a missing entry. A reviewer still decides whether that entry recommends the right tool.
