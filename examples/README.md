# Example Agents

Four example agent files. **Read them. Copy them. Modify them. Don't drop them into `.claude/agents/` as-is** unless you actually want them.

## Why "read and modify, not copy"

A generic `email-drafter.md` won't fit your work. But reading it teaches you the shape:
- How frontmatter is structured
- How a good prompt is written
- What sections matter
- How confidence calibration works

After reading 2-3 examples you'll be able to write your own from scratch (or get agent-helper to do it).

## The 4 examples

| File | Pattern | When you'd build something like it |
|---|---|---|
| `example-writer.md` | Writes structured prose | When you want an agent that drafts a specific kind of content |
| `example-researcher.md` | Pulls info, synthesizes | When you want quick research from web sources |
| `example-summarizer.md` | Takes long input, gives short output | When you want digests, recaps, or distilled briefs |
| `example-helper.md` | General-purpose assistant | When you want a catchall for small tasks |

## How to use them

1. Read whichever one matches what you want
2. Take note of: the frontmatter shape, the section structure, the tone
3. Either:
   - Dispatch agent-helper with a spec inspired by the example, OR
   - Copy the file, rename it, and edit it directly to fit your use case
4. Test it on something real (see `principles/06-test-as-you-go.md`)

## What these are NOT

- Production agents you should rely on as-is
- The "right" way to write an agent (there are many right ways)
- A complete library of patterns (just 4 of many possible shapes)

They're starting templates. Use them as a launchpad, not a destination.
