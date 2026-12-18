## What it does

`/reframe` gives you the expert vocabulary for a problem you can describe but can't yet name. The [agent](https://www.aihero.dev/ai-coding-dictionary/agent) starts from your words and files, then ranks terms by how much they'd change what you build.

## When to reach for it

Type `/reframe` yourself, or let the agent use it when a task fits.

- **On its own**, use it when you want to learn the vocabulary, see examples from other fields and get a rewritten description.
- **During an interview**, `grilling` uses it when a new problem comes up, unless the choice is already simple and clear. It reuses what it learned in later rounds. You'll hear a term explained in the question it changes.

## What counts as a duplicate?

Say you ask to “stop duplicate reminders.” Two inboxes can look identical for different reasons.

- One request timed out and the sender retried it. **Idempotency** means retrying the same request has the same effect as sending it once.
- Two separate rules each requested a reminder. A **suppression window** lets you silence the second one for a period you choose.

That distinction gives you a concrete question. Should two different rules still be allowed to notify you about the same event?

## Common questions

**How do I know people actually use a term that way?**

The standalone answer links each term to a real project, paper or system. The agent opens the links to check the usage and explains where comparisons with other fields break down.

## It's working if

- You can point to the evidence that distinguishes two readings of your request.
- You can ask for a specific behaviour that your original wording left open.

## Where it fits

Use `/reframe` as a standalone vocabulary guide or let [grilling](https://aihero.dev/skills-grilling) bring up the distinctions as you make decisions. [Ask-matt](https://aihero.dev/skills-ask-matt) helps you choose where to start.
