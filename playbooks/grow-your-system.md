# Grow Your System

You've got 2-3 agents working. Now what? Here's a sensible path forward.

## Early stage (your first few weeks)

You have 2-3 agents. Goals:

- **Use the agents you have on real work.** Don't build more yet. Find out what's good and what isn't.
- **Edit prompts when something's off.** The prompts are markdown. Just edit. Re-test.
- **Notice what's missing.** What manual work are you still doing that an agent could help with?

When you notice a gap, that's when you build the next agent. Not before.

## Mid stage (3-8 agents)

You've used the kit for a few weeks. You now have a handful of agents that actually help you. Goals:

- **Stop and audit.** Which agents do you actually use? Delete the ones you don't.
- **Notice recurring methodology.** If multiple agents use the same approach (e.g., the same kind of research process), the methodology might want to become a skill — a separate file other agents reference.
- **Wire up another MCP if needed.** As you build more specific agents, you'll find tools you need.
- **Improve your weakest agent.** Look at one that consistently produces below-medium-confidence output. Rewrite its prompt.

## Later stage (8-15 agents)

You're now operating a small system. Goals:

- **Notice patterns of failure.** If similar things break across multiple agents, you've found something worth fixing at the system level (not just one prompt).
- **Consider workflow agents.** If you keep dispatching agent A, then agent B, then agent C in sequence for the same task, build a wrapper that does the sequence for you.
- **Watch session length.** If sessions feel slow, audit context bloat (read `principles/06-test-as-you-go.md` and the section on tight prompts).
- **Keep CLAUDE.md tight.** As you add agents, the agent table grows. Keep entries to one line each.

## When to read more advanced material

If you're hitting any of these:

- "I have 15+ agents and they sometimes do similar things — I want some structure"
- "I want agents to grade each other's work, not just me"
- "I want to run agents on a schedule, not just interactively"
- "I want to detect when an agent's quality has drifted over time"
- "I want to track decisions and their outcomes"

You've outgrown the quickstart. Time to look at fuller agentic systems and frameworks. The patterns you learned here transfer cleanly.

## What NOT to do at any stage

- Don't build agents you don't immediately need
- Don't copy agent designs from random places without understanding them
- Don't let CLAUDE.md grow past a couple hundred lines
- Don't keep failing agents around "just in case"
- Don't ignore confidence scores when they're consistently low — that's signal

## A simple monthly habit

Once a month:

1. Review which agents you actually used in the last 4 weeks
2. Delete the ones you didn't
3. Look at the confidence trend on the ones you kept — any that have been consistently low? Fix the prompt
4. Notice what you're still doing manually that recurs — that's your next agent

15 minutes a month. Keeps the system clean and growing in the right direction.
