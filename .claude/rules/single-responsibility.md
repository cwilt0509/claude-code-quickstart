# Single Responsibility

Each agent does one thing. If you find yourself writing "and also" in the agent's description, you have two agents.

## Why

Agents that do two things end up doing both poorly. Each thing has different inputs, different outputs, different quality criteria. Squashing them together makes neither measurable and makes both harder to improve.

## Examples

| Don't | Do |
|---|---|
| `content-writer-and-seo-optimizer` | `content-writer` + `seo-helper` (two agents) |
| `lead-researcher-and-scorer` | `lead-researcher` + `lead-scorer` (two agents) |
| `auditor-and-improvement-suggester` | `auditor` + `improvement-recommender` |

Each piece runs separately. The output of one feeds into the next. That's how multi-step work happens.

## How to spot a two-job agent

- The description has "and" in it
- The agent needs two completely different sets of inputs
- The agent produces two unrelated outputs
- You can imagine wanting to use one part without the other

If any of these are true, split it. Two small focused agents beat one big confused one.

## When you actually do need a "do many things" agent

Sometimes you genuinely want an agent that orchestrates a sequence. That's a different pattern — a wrapper agent that dispatches other agents in order. The wrapper itself still has one job: orchestrate the sequence. The actual work is done by the focused agents underneath.
