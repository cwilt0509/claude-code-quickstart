# Next Steps

You finished setup. Claude Code is running. MCPs are wired. Now what?

Pick whichever section matches what you do.

## If you write content for work

Try this:

> "Dispatch agent-helper. I want an agent that writes [LinkedIn posts / blog drafts / newsletter sections / cold emails] for [your audience]. It should sound like [your voice]."

Once it's built, try it on a real topic. See if you'd actually use the output. If not, edit the agent file directly (it's just markdown in `.claude/agents/`) and tweak the prompt until it sounds right.

Then build a second agent for a different content type. Then a third.

## If you do research as part of your work

Wire up Firecrawl (`mcp/per-mcp/firecrawl.md`). Then try:

> "Use research-helper to find me everything notable about [a competitor / a market / a topic]. Use Firecrawl to actually read their site."

See the output. Notice what you'd want to be different. Then dispatch agent-helper to build a more specific version like `competitor-pricing-tracker` or `market-trend-summarizer`.

## If you work in sales or biz dev

Try:

> "Dispatch agent-helper. I want an agent that researches a prospect company before a discovery call and gives me a 1-page brief — what they do, who's on the leadership team, recent news, hooks I can use to open the call."

Wire up Firecrawl and Brightdata. Test the agent on a real prospect. Iterate until the brief is genuinely useful.

## If you're a founder or solopreneur

Try a few of these:

> "Dispatch agent-helper. I want a weekly competitor digest agent. Every Monday I'll give it 3-5 competitor URLs and it'll tell me what changed since last week."

> "Dispatch agent-helper. I want an agent that takes a meeting transcript and writes me action items + a follow-up email to send."

> "Dispatch agent-helper. I want an agent that helps me write tweet/LinkedIn threads from longer pieces I write."

Build the one that solves your biggest current pain. Use it for a week. Iterate.

## If you're a developer

Wire up GitHub MCP. Then try:

> "Dispatch agent-helper. I want an agent that reviews a PR diff and tells me what's likely to break in production."

Or:

> "Dispatch agent-helper. I want an agent that takes a vague feature request and writes a proper spec with acceptance criteria."

## If you're just curious

Try this:

> "Dispatch research-helper. Find me the 5 most interesting recent posts about [topic that interests you]. Use Firecrawl to actually read them and summarize."

See what comes back. Then think about what would have to be different to make it really useful to you. Then build that.

## General things to try next

- **Read 2-3 principles** in `principles/`. Pick whichever titles interest you.
- **Read one playbook** in `playbooks/`. They're short.
- **Open the example agents** in `examples/`. See how they're written. Copy one and modify it.
- **Add another MCP** you'll actually use. The 11 guides in `mcp/per-mcp/` cover most of the big ones.

## Signs you're getting it

- You can write a new agent file by hand (or by editing one agent-helper produced) and it works
- You instinctively reach for an agent instead of doing things manually that you've done before
- You start having opinions about which model to use for which job

When you hit that point, you've graduated past the quickstart. You can keep growing this same setup, or you can dig into deeper agent design resources.

## Things that take time

Don't expect:
- To use every agent you build (you'll build some that turn out to be wrong; delete them)
- The first version of an agent to be great (iterate; the prompt is markdown, just edit it)
- To know what to build next every day (sometimes you don't need more agents; you need to use the ones you have)

This is a craft. The first month is learning the medium. Be patient with yourself.
