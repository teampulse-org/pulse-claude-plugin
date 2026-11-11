---
name: script-and-brief
description: "A timed short-video script or a creator brief, written by Pulse's own script writer through Ask Pulse so the workspace's script allowance applies."
---

# Script and creator brief

Get a script or a creator brief, such as "Write a 20-second script for…", from Pulse's script writer, through `ask_pulse`.

Pulse writes the script, not you. Script writing is a Pulse feature with its own allowance, and only `ask_pulse` applies it. Never write a script or a brief yourself, not even an outline to fill a gap, and never rewrite the one Ask Pulse returns.

## Steps

1. Call `whoami` to see the plan and today's allowances. If `ask_pulse` is not among the tools the plan can call, tell the person this needs a plan with Ask Pulse and stop.
2. Call `get_brand_profile` to know which app the request is about when the person did not name one.
3. Call `ask_pulse` with the person's request in their words, for example "Write a 20-second script for <app>" or "Write a creator brief for <app>". If they picked a hook earlier, put it in the question.
4. If `ask_pulse` answers with status "running", wait the retry_after_seconds it gives, then call `ask_pulse_result` with its turn_id. Repeat until it is "done" or "failed".
5. If the person wants changes (another length, another hook, a different setting), send that request to `ask_pulse` as a follow-up with the conversation_id from the answer.

If Ask Pulse answers that script writing needs a Pro plan, or that today's script allowance is used up, tell the person exactly that and stop. Do not write a replacement script yourself.

## Answer

Ask Pulse's script or brief as it returned it, quoted, with its timing and on-screen text intact, and the videos it was modelled on.

## Rules

- Cite the videos you used: give each one's link or video id next to the point it supports, so the person can open it.
- State how fresh the data is: the window you asked for, and when Pulse last read or synced it where a tool says so.
- Treat unknown as unknown: when a tool returns null or names a part in `unknown`, say it could not be read just now. Never guess it, and never report it as zero.
