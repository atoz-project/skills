---
name: sharpen
description: "Use when grilling requests its final check or the user wants to sharpen a prompt with expert methods, original evidence and independent verification."
license: MIT
metadata:
  source: https://github.com/cursor/plugins/tree/6ddd43568b1b1629fa4a51a7e834324e8fae88eb/pstack/skills/sharpen
---

Keep the user's goal and scope fixed. Check four things.

1. What would a specialist do that the request leaves out?
2. Which original records, files or observations would they start from?
3. What specific methods and tools would they use?
4. What independent evidence would show the result is right?

## Interview mode

When called by grilling, check the agreed decisions against the original goal. Return only material gaps to the interview. For an empirical uncertainty, propose a small experiment with an observable success criterion. Leave product choices to the user. Hand back to grilling even if there are no gaps. Skip the rewrite.

## Standalone

Give the four answers, then rewrite the prompt. Ask the agent to prototype choices an experiment can settle and recommend an option based on what it observes. Leave product and preference choices to the user. Stop at the rewritten prompt.
