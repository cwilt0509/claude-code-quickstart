# 01. Be Specific

Specific beats generic. Everywhere, every time.

## In agents

Generic agents produce generic output. A "writer" agent gives you something that could've been written by anyone, for anyone. A "linkedin-post-writer-for-fintech-founders" agent gives you something useful.

| Generic | Specific |
|---|---|
| `writer` | `linkedin-post-writer-for-fintech-founders` |
| `researcher` | `weekly-competitor-pricing-tracker` |
| `helper` | `discovery-call-prep-brief-builder` |
| `analyzer` | `support-ticket-theme-extractor` |

When you build a new agent, name it after the specific function it serves. Specific names force specific thinking.

## In prompts

When you ask an agent to do something:

Don't:

> "Write a blog post about marketing."

Do:

> "Write a 700-word blog post for B2B SaaS founders about how cold outreach actually works at the seed stage. Conversational tone. Hook on a counterintuitive insight."

The second prompt produces something usable. The first one produces filler.

## In rules

The same applies to rules and prompts inside agents:

- "Be concise" — useless, every prompt says that
- "Keep posts under 200 words. No setup paragraph. Open with a stake, not a topic." — actionable

## Why this works

LLMs are statistical machines. They generate the most likely continuation given what came before. Generic input has high entropy — many likely continuations. Specific input has lower entropy — fewer possibilities, more aligned with what you actually wanted.

## How to spot generic

When you read something an agent produced, ask: "could this have been written for anyone?" If yes, the agent needs more specificity in its prompt. Or the agent name needs to be more specific so future-you remembers what it's for.

## When generic is actually fine

For the operator-level CLAUDE.md, broad guidance is appropriate ("answer questions directly, dispatch tasks to agents"). For individual agent prompts, specificity wins.
