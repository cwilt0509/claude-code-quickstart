# 03. Keep Agents Focused

Each agent does one thing well. If you find yourself writing "and also" in an agent's description, you have two agents trying to live in one file.

## Why

Agents doing two things end up doing both poorly. Each thing has:
- Different inputs
- Different outputs
- Different quality criteria
- Different ideal model tier

Squashing them together makes neither measurable and makes both harder to improve. When the agent fails, you can't tell which job it failed at.

## Examples

| Don't | Do |
|---|---|
| `content-writer-and-seo-optimizer` | `content-writer` + `seo-helper` |
| `lead-researcher-and-scorer` | `lead-researcher` + `lead-scorer` |
| `auditor-and-fixer` | `auditor` + `fixer` |

Two small focused agents beat one big confused one.

## How to spot a two-job agent

- The description has "and" in it
- The agent needs two completely different sets of inputs
- The agent produces two unrelated outputs
- You can imagine wanting one part without the other

If any are true, split.

## Workflow agents are different

Sometimes you want an agent that runs a sequence: researcher → analyzer → writer. That's a workflow, and the wrapper agent still has one job: orchestrate the sequence. The actual work is done by the focused agents inside.

This is fine. Just be honest about it — the wrapper isn't a "do everything" agent, it's an orchestrator.

## What "focused" means in the prompt

Inside the agent file:

- One clear role at the top
- One clear output format
- 3-5 numbered steps it follows
- A short list of anti-patterns

If the prompt is 200+ lines, the agent is probably trying to do too much. Either split it, or simplify the job description.

## Why this compounds

Focused agents:
- Are easier to debug (you know exactly what they're for)
- Are easier to combine (you can pipe one's output into another)
- Get better over time (you iterate on a clear target, not a moving one)
- Are easier to share or hand off (their job is legible at a glance)
