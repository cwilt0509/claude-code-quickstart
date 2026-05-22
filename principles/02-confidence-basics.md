# 02. Confidence Basics

Every agent output should end with a short note on how confident it is. This isn't ceremony — it's what makes the system measurable.

## Why

When an agent gives you something, you should know how much to trust it. Without a confidence signal, you can't tell if it's solid or if you should double check. Worse, AI text reads fluent regardless of accuracy. The same paragraph could be perfect or completely wrong. You need an explicit signal.

## What it looks like

One or two sentences at the end of every agent output:

> Confidence: high. Two primary sources confirmed the key numbers.

> Confidence: medium. One source only; a second would help.

> Confidence: low. Single blog post, couldn't verify. Treat as a lead.

That's it. Three rough levels, with a one-line "why."

## The why matters

A confidence level without a reason is useless. The "why" is what makes the signal actionable.

Bad:

> Confidence: medium.

Good:

> Confidence: medium. The pricing page was last updated in 2024, and they might have changed since.

The good version tells you exactly what to verify if you want to raise confidence.

## When to flag low

Whenever the answer rests on:
- A single source
- An assumption you can't verify
- An interpretation that could go multiple ways

Don't bury low confidence in the middle of a paragraph. Lead with it. The reader needs to see it.

## Don't fake high confidence

The temptation: a high score looks impressive. The cost: when your high-confidence outputs turn out wrong, you can't trust the system anymore.

Honest medium beats fake high. Every time.

## Critical work

If an agent's output is going to be used somewhere it matters — sent to a client, posted publicly, used to make a decision — and the confidence is below medium, stop and verify before acting.

## What this gives you

Over time you'll notice patterns:
- Which agents produce reliable high-confidence outputs
- Which agents are consistently uncertain (probably need prompt improvement)
- Which sources you've come to trust more

That's the start of a real feedback loop. Without confidence signals, you're flying blind.
