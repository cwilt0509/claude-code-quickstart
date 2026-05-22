# Be Specific

Agents and prompts should be specific, not generic. Specific beats generic. Always.

## Why

Generic prompts produce generic output. If you ask for "a blog post about marketing," you get a blog post that could be anywhere. If you ask for "a 700 word post for B2B SaaS founders about why their first 10 customers came from cold outreach, written in a conversational tone," you get something useful.

The same applies to agent names, descriptions, and behavior.

## What to do

When naming agents:

| Don't | Do |
|---|---|
| `writer` | `linkedin-cmo-post-writer` |
| `researcher` | `weekly-competitor-pricing-tracker` |
| `helper` | `discovery-call-prep-builder` |
| `analyzer` | `support-ticket-theme-extractor` |

When writing prompts (the agent's body):

- Tell the agent who it's writing for (audience)
- Tell the agent what good output looks like (format, length, tone)
- Tell the agent what to never do (anti-patterns)

When giving an agent inputs:

- Don't say "research the competitor"
- Do say "research [Company Name], focus on pricing and feature gaps versus us, give me 5 bullets"

## What not to do

- Don't build "for someday" agents. Build for work you do today.
- Don't write 500-line prompts trying to cover every case. If a prompt needs 500 lines, the agent is doing too much — split it.
- Don't name a new agent something generic because "I'll figure out what it does later." That's how you end up with three agents called `helper`.
