# 05. Basic Failure Handling

When something goes wrong, have a plan. Otherwise you end up in infinite retry loops or chasing the wrong thing.

## Three common failures and what to do

### A tool fails (MCP timeout, API error)

1. Retry once or twice (sometimes it's transient)
2. If it keeps failing, check the actual cause (often auth or rate limit)
3. If the tool just isn't going to work today, fall back to another approach
4. Don't loop retries forever — three attempts is plenty

### An agent gives consistently bad output

After 2-3 bad outputs in a row, the prompt is probably wrong. Don't keep retrying — that won't fix a bad prompt.

What to do:
1. Stop retrying
2. Read the bad outputs and identify what's wrong about them
3. Edit the agent file (`.claude/agents/[name].md`) and fix the prompt
4. Test on the same input that was failing
5. If it works, great. If not, the diagnosis was wrong — try again.

### An assumption was wrong

You built an agent assuming the source data was structured a certain way. Turns out it isn't. What now:

1. Stop the work that depends on the wrong assumption
2. Verify the actual state of things
3. Update either the source data or the agent's prompt to handle reality
4. Re-run

Never silently continue past an assumption that you've discovered was wrong. The output will be worse than no output.

## The three-strike rule

If the same thing fails 3 times in a row, stop. Don't try a 4th time hoping for randomness. Investigate the cause:

- Tool failure? Check auth, rate limits, service status.
- Bad output? The prompt is wrong. Edit it.
- Wrong assumption? Stop, verify, restart.

Three strikes and you switch from "doing" to "diagnosing." This single rule saves a lot of wasted time.

## When to escalate

If you're truly stuck after 3 attempts and don't know what's wrong:
- Ask Claude to help debug ("Why might X be failing? Walk through possible causes.")
- Step back and reconsider the approach (maybe an agent isn't the right tool here)
- Check the per-MCP guide if it's a tool issue

## What not to do

- Don't loop indefinitely hoping it'll work this time
- Don't change five things at once when debugging — change one, test, see if it helped
- Don't blame the agent when the prompt is the problem
- Don't blame the prompt when the input is the problem

## A simple debug habit

When something fails, write down (or just think clearly):
- What was the input?
- What output did I expect?
- What output did I get?
- What's the gap?

The gap is your fix.
