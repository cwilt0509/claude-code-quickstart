# Add a New Agent

You've identified something you'd want an agent to handle. Here's how to add it.

About 15-20 minutes from "I want this" to "the agent exists and works."

## Before you start

Confirm this is worth an agent:

- [ ] You've done this work manually at least 2-3 times
- [ ] No existing agent does this with a small tweak
- [ ] The task has clear inputs and outputs
- [ ] You'll use it more than once

If any are "no," reconsider. Maybe you don't need an agent. Or maybe you can extend an existing one.

## Step 1: spec it out (5 min)

Write a short description, one paragraph max. Specific, not abstract:

> "An agent that takes a meeting transcript and produces a follow-up email with action items, owners, and deadlines. For my weekly client check-ins."

Then know your answers to these:

- **Name**: kebab-case, specific. `client-meeting-followup-drafter`, not `helper`.
- **What does it do?** One sentence.
- **When do I dispatch it?** What's the trigger?
- **What inputs does it need?** A transcript? A topic? Something else?
- **What does the output look like?** Length, format, sections.
- **Model tier**: Sonnet is the default. Opus only if the work needs real reasoning. Haiku only if it's high-volume simple stuff.

## Step 2: dispatch agent-helper (10 min)

In Claude Code:

> "Dispatch agent-helper. I want an agent based on this spec: [paste your spec]."

agent-helper will ask you a few questions to fill in the gaps, then write the agent file to `.claude/agents/[name].md`.

If the agent it produced isn't quite right, just say:
> "Rebuild it — change [X], add [Y]."

And re-dispatch.

## Step 3: update CLAUDE.md

Make sure the new agent is listed in the agent table in `.claude/CLAUDE.md`. agent-helper should do this; if it didn't, do it manually. One row per agent.

Without this, Claude Code may not know to dispatch to your new agent when you ask for related work.

## Step 4: test it (5 min)

Read `principles/06-test-as-you-go.md`.

Quick version:

1. Dispatch the new agent with a realistic test input
2. Look at the output critically — is it actually what you wanted?
3. Look at the confidence note — does it match the actual quality?
4. Try one edge case (weird input, missing data)

If it passes all three: ready for real work.

If something's off: edit the agent file directly. It's just markdown. Adjust the prompt and re-test.

## Step 5: use it for real

Run it on something that actually matters. The first 5 real runs are calibration. Watch:
- Output quality
- Confidence calibration
- Any consistent failure modes

If you notice a pattern of bad outputs, fix the prompt. Don't keep retrying.

## Common mistakes

- Building agents speculatively for work you don't currently do
- Naming them generic things ("writer") instead of specific things ("linkedin-post-writer")
- Not updating CLAUDE.md so Claude doesn't know they exist
- Trusting the agent on real work before testing on known inputs
- Not editing the prompt when output is consistently weak

## After a few agents

Once you have 3-5 working agents, you'll start to notice patterns:
- Some methodologies show up in multiple agents
- Some agents naturally feed into others
- You start wanting orchestration

That's natural growth. The kit doesn't ship that complexity, but you can add it as needed. Most people don't need it for a long time.
