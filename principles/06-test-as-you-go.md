# 06. Test as You Go

When you build an agent, test it before relying on it. When you change a prompt, re-test before assuming it's better. This is obvious advice that almost everyone skips.

## Why

The temptation is: "I built it, the prompt looks good, let me use it on real work." Then the first real output is wrong and you've wasted time on something you could've caught with a 5-minute test.

A new agent's first 5 outputs are calibration. Treat them that way.

## How to test a new agent

After agent-helper writes a new agent:

1. **Dispatch it with a known input.** Something where you know roughly what good output looks like.
2. **Read the output carefully.** Does it actually solve the problem? Or is it close-but-wrong?
3. **Check the confidence note.** Is it calibrated? If the output is great, did the agent score it high? If the output is sketchy, did the agent flag low?
4. **Try an edge case.** Give it weird input. Does it handle it gracefully or crash?

If all three look good, you can start relying on the agent for real work.

## How to test prompt changes

When you edit an agent's prompt to fix something:

1. Reproduce the failure with the OLD prompt. Confirm you can see the failure.
2. Apply the change.
3. Re-run on the same input. Did the failure go away?
4. Run on 1-2 other inputs to make sure you didn't break what was working.

If step 3 still shows the failure, your diagnosis was wrong. Try again.

## What not to do

- **Don't build an agent and immediately use it on production work.** First output is wrong; you waste real time.
- **Don't change five things at once.** When you fix something, change one thing and verify. Otherwise you can't tell what fixed it.
- **Don't iterate prompts in the middle of a batch.** If you're running an agent on 10 inputs, finish all 10 with the same prompt before changing. Otherwise the outputs are inconsistent and unrebuggable.

## The "first 5" habit

The first 5 outputs of any new agent are data. Watch them carefully:
- Were they good?
- Did the confidence note calibrate to actual quality?
- What surprised you?

After 5 solid outputs, you can mostly trust the agent. Before 5, treat each output with skepticism.

## When to retire an agent

If after 3+ prompt iterations, the agent still produces bad output, the agent might be the wrong tool. Options:
- Split it into two agents (probably trying to do too much)
- Replace it with a simpler version
- Just delete it and do that task directly

Retiring an agent is fine. Speculative agents get stale. Failing agents get stale faster.
