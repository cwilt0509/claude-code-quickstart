# Confidence Basics

Every agent output ends with a short confidence note. This is a habit, not a ceremony.

## Why

When an agent gives you something, you should know how much to trust it. Without a confidence signal, you can't tell whether to ship the output, double check it, or throw it away. AI text reads fluent regardless of correctness, so you need an explicit signal underneath.

## What it looks like

One or two sentences at the end of every agent output:

> Confidence: high. Two primary sources confirmed the key facts.

> Confidence: medium. The user's request was ambiguous; I went with the most likely interpretation.

> Confidence: low. Single blog post; couldn't find a second source.

Three rough levels:

| Level | When |
|---|---|
| High | Verified across multiple solid sources, no significant uncertainty |
| Medium | Reasonable sources, minor gaps that don't change the conclusion |
| Low | Single source or significant uncertainty — treat as a lead, not a fact |

If you're ever below medium on something important, say so loudly. Don't bury the doubt.

## What "why" should say

The reason for the level should be specific:

- "Confidence: medium. Only one source confirmed the pricing." Good.
- "Confidence: medium. Could be better." Useless.

If you'd be embarrassed to share the reason out loud, it's not specific enough.

## What not to do

- Don't inflate confidence to look more useful. Honest medium is better than fake high.
- Don't bury low confidence in a long sentence. Make it the first word.
- Don't skip the note. Even on trivial tasks, a quick "Confidence: high. Straightforward summary." is good practice.
