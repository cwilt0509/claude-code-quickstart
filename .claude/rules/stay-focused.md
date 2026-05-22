# Stay Focused

Keep prompts, contexts, and outputs tight. Less is more.

## Why

Every word that loads into Claude's context window competes with everything else. A bloated prompt eats budget that could have gone to actually doing the work. A bloated CLAUDE.md taxes every session before you've typed your first message. A bloated agent prompt makes the agent worse, not better.

The first instinct when something isn't working is usually to add more. Resist. Often the fix is to cut, not add.

## What this means in practice

**For CLAUDE.md (this file):**
- Keep it short. The agentic-starter-kit version aims for under 100 lines. This quickstart aims for under 60.
- Don't paste long examples here. Put examples in skill or doc files and reference them.

**For agent prompts:**
- 100-200 lines of agent prompt is plenty. If you're at 300+, something is wrong.
- If an agent isn't doing what you want, try rewriting the prompt, not adding more "do not" clauses.

**For inputs to agents:**
- Pass what the agent needs. Not the whole conversation history.
- If the agent needs more, it can ask.

**For outputs from agents:**
- Aim for the shortest output that does the job.
- Cut "in conclusion" and "as we discussed" filler. They add nothing.

## What to do when something feels heavy

- **Sluggish session?** Probably context bloat. Look at what's preloaded.
- **Agent failing in similar ways?** Rewrite its prompt. Don't add more rules.
- **Long winding agent output?** Tell the agent to be tighter. Most will comply.

## What not to do

- Add more rules every time something goes wrong (rules pile up, contradict, and the agent gets worse)
- Paste the whole conversation when dispatching a sub-agent (sub-agent should get only what it needs)
- Treat verbose output as "thorough" (it's usually just verbose)
