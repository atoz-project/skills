## What it does

`/sharpen` turns a rough prompt into one that specifies what evidence to start from, how to investigate and how to check the result independently. It keeps the scope you agreed on.

## When to reach for it

Type `/sharpen` yourself, or let the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) use it when a task fits.

- **On its own**, use it when you know what you want but a vague success criterion would let a weak answer pass. You get a rewritten prompt to use later.
- **During an interview**, `grilling` uses it once per problem, just before asking for confirmation. An interview that only maps open decisions saves this check for later. Only gaps that could change a decision or how you verify it come back to you.

## An independent check

Suppose you've agreed that retrying a reminder must never send it twice. A successful retry alone tells you little. The first attempt might have reached the inbox before its response got lost.

A sharper prompt asks the agent to trace both attempts in the delivery logs, simulate a lost response after the first delivery, retry the same request and count the messages in a test inbox. You should see two attempts and one reminder.

## Common questions

**Does it run the experiment for me?**

The standalone rewrite asks the agent that takes on the task to try the experiment and recommend an option based on the result. Product choices stay with you, like whether two separate reminders should ever be combined.

## It's working if

- You can name an observation that would prove the proposed fix failed.
- If the interview already covered the evidence and the decisions, you go straight to confirmation.

## Where it fits

Use `/sharpen` as a standalone prompt rewrite or let [grilling](https://aihero.dev/skills-grilling) run the final check on your decisions. [Ask-matt](https://aihero.dev/skills-ask-matt) helps you choose where to start.
