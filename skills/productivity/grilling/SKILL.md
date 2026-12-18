---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

Start from the user's original goal, constraints and decisions already made. Respect the scope of the calling skill. If the Skill tool is unavailable, load the named skill's installed instructions and follow them in the same conversation.

Before building the design tree, call the Skill tool with "reframe" in **interview mode**. Skip this only for a simple, well-defined choice whose options and consequences are clear. Reuse the findings across rounds on the same problem.

Map the **design tree**. Each decision branches into the decisions that depend on it. If the caller only asked to map open decisions, stop at the map. Otherwise, interview the user until you reach a shared understanding.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Format a round like so:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Word each question so "yes" accepts your recommended answer.

When a distinction from reframe changes a question, name the established term in that question. Explain it in the user's language through a concrete consequence. For example, “Should retries be **idempotent**, so a lost response and a second attempt still produce just one order?”

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window to find it; don't ask the user for anything you could look up yourself. The _decisions_ are the user's: put each to them and wait.

When every in-scope branch is settled and every fact checked, call the Skill tool with "sharpen" in **interview mode** once for this problem, before final confirmation.

Check any new facts and resume rounds only for missing decisions that affect the agreed outcome or how to verify it. Keep settled answers unless new evidence contradicts them. Once these gaps are resolved, go straight to confirmation without repeating the check.

The session is done when every branch in scope is resolved, every fact looked up and nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.
