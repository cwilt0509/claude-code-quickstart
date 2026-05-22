# 04. When to Use an Agent

Not every task needs an agent. Some tasks deserve one. Knowing the difference saves time.

## Use an agent when

- The task is something you'll do more than once in the same shape
- The output is something you want measured (confidence, quality)
- The task is non-trivial (research, drafting, analysis, planning)
- You want the work to compound — same task next month should be easier

## Just do it directly when

- It's a one-line edit
- It's a quick lookup or question
- You're iterating fast on something (read, change, test, repeat)
- The task is so small that dispatching ceremony costs more than the work

## Some real examples

| Task | Agent or direct? |
|---|---|
| "Read this README and summarize" | Direct |
| "Draft a 500-word post about X for my audience" | Agent (you'll do this kind of thing again) |
| "What's in this folder?" | Direct |
| "Research 5 competitors and give me a comparison" | Agent |
| "Fix the typo in line 47" | Direct |
| "Review this PR and tell me what could break" | Agent |
| "What time is the meeting?" | Direct |
| "Build me a weekly digest of competitor moves" | Agent |

## The borderline cases

Sometimes it's not obvious. A few questions to clarify:

1. Will I do this again? If yes → agent.
2. Does the output need to be measured (quality, confidence)? If yes → agent.
3. Is the output going somewhere external (client, public, customer)? If yes → agent (so quality is tracked).
4. Is this part of an iterative loop where I'm rapidly testing? If yes → direct.

## Why this matters

Over-dispatching wastes time. Every agent dispatch has some overhead — even a fast one. Doing a trivial thing through an agent is like asking a coworker to format a single line of code: technically possible, but you should just do it.

Under-dispatching wastes the system. If you do real work directly all the time, the system doesn't compound. You never have measured outputs to learn from. You're stuck doing the work yourself forever.

The sweet spot: use agents for everything that's recurring, non-trivial, or worth measuring. Do everything else directly.

## A note on speed

When you're moving fast on a debug loop (find the bug, fix it, test it, find the next bug), dispatching agents breaks your flow. Just work directly. You can clean up later if needed.
