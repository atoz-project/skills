## What it does

`/blast-radius` checks what a change could break in code that stayed the same. It identifies the assumption a consumer relies on and tries to disprove it with a real input. Anything it cannot check stays visible as unverified.

## When to reach for it

- Ask directly when you want to know who depends on a field, default or event order before changing it.
- During [code-review](https://github.com/atoz-project/skills/blob/main/docs/engineering/code-review.md), the reviewer brings it in when a change could affect an unchanged consumer.

## A failure hidden by a default

A worker changes its summary field from `failed` to `errors`. The dashboard treats a missing `failed` count as zero. A batch of successful jobs looks fine on both versions.

Feed one failed job through each worker and into the same dashboard. If the old summary shows “needs attention” and the new one shows “complete”, you have a reproducible failure and a small regression test.

## Common questions

**Can I use it before the change exists?**

Yes. It can check how today's consumer handles a proposed input. It labels the prediction about future code separately.

**What if the app cannot run here?**

You get the path through the source, the remaining uncertainty and the smallest check that could resolve it.

## It's working if

- You can name an affected consumer and the input or timing that matters.
- You can repeat the check and tell which cases it ruled out.
- A check that could not run remains unverified.

## Where it fits

Use it on its own for an impact question or within [code-review](https://github.com/atoz-project/skills/blob/main/docs/engineering/code-review.md) for evidence about a specific change. [Ask-matt](https://github.com/atoz-project/skills/blob/main/docs/engineering/ask-matt.md) helps you choose.
