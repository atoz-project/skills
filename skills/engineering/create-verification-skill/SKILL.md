---
name: create-verification-skill
description: "Build a project-local skill that drives the real app and records evidence of user-visible behavior."
disable-model-invocation: true
license: MIT
metadata:
  source: https://github.com/cursor/plugins/tree/37a77f767cd0a409a746e00bff005f6a9166d218/pstack/skills/create-verification-skill
---

## Find one repeatable user journey

Identify the requested surface from the repo's entry points, docs and tests. Pick a meaningful action with an observable result. Reuse the project's build commands, fixtures and automation. Ask only about choices the repo leaves open.

Find the project's local skills directory, defaulting to `.agents/skills/`. If an existing skill drives this surface and has a feature map, stop and point the user to `/maintain-verification-skill`. Choose a distinct name if a formal verifier or another skill occupies the target path.

Try the journey against an isolated local target. Use disposable data and a separate profile or port. Check where writes and outbound requests actually go, including in dry-run mode. Use existing test boundaries for external services. Clean up after every attempt, including failed probes. If startup or isolation fails, stop and report the failing step and missing prerequisite. Keep changes within the new skill.

## Write the project skill

Create `verify-<app>/SKILL.md` with a matching YAML `name` and a `description` naming the app, surface and when to verify it. Give a fresh session the actual commands and working directories for each step.

- **Launch.** Start from empty state, including build, migrations, seed data and test sign-in as needed. Wait until the first real operation is usable. Build short-lived tools once and run each case in a fresh session.
- **Doctor.** Give a read-only check for the expected build, target, data and access. Run it before driving and after unexpected results.
- **Drive.** Link to `features/README.md` from the generated skill. Use the public interface with stable selectors, commands or requests. Document how to run each helper you add and make scripts executable.
- **Evidence.** Record the action, visible result and relevant side effects. Choose a named location outside disposable state. Redact secrets and private data.
- **Cleanup.** After every attempt, including failures, stop only processes you started and remove only run-owned state. Check that evidence survived.

## Seed the feature map

Write `features/README.md` linking to a `features/<feature>.md` file per selected feature. Start with the main journeys. For each feature, record its user entry points, prerequisites, exact actions, expected observations and known gotchas. Include a failure or cancellation path where relevant.

For example, confirm a saved note by reopening it from the list. Cancel a second draft and check that it stays absent after reload. A missing fixture is a gap to report, never a reason to weaken the check.

## Replay from scratch

Follow the written instructions through cleanup for at least one mapped feature. Repair broken instructions and rerun. Report the skill path, evidence location, observed results and untested entry points, including differences from any substitute environment. Label the skill a draft if no journey ran successfully, cleanup failed or evidence was lost. Tell the user they can run `/maintain-verification-skill` after the app changes.
