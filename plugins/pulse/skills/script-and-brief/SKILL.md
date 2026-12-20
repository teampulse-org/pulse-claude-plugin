---
name: script-and-brief
description: "A timed short-video script or a creator brief, written by Pulse's own script writer through Ask Pulse so the workspace's script allowance applies."
---

# Script and creator brief

Get a script or a creator brief, such as "Write a 20-second script for…", from Pulse's script writer, through `ask_pulse`.

Ask Pulse is best for this because it builds the script or brief from the formats, hooks and timing of the top-performing videos in Pulse's catalog for the app's category, and cites the videos it modelled it on. Relay it as it was written; if you change it, say what you changed.

## Steps

1. Call `whoami` to see the plan and today's allowances. If `ask_pulse` is not among the tools the plan can call, tell the person their plan does not include Ask Pulse's script writer.
2. Call `get_brand_profile` to know which app the request is about when the person did not name one.
3. Call `ask_pulse` with the person's request in their words, for example "Write a 20-second script for <app>" or "Write a creator brief for <app>". If they picked a hook earlier, put it in the question.
4. If `ask_pulse` answers with status "running", wait the retry_after_seconds it gives, then call `ask_pulse_result` with its turn_id. Repeat until it is "done" or "failed".
5. If the person wants changes (another length, another hook, a different setting), send that request to `ask_pulse` as a follow-up with the conversation_id from the answer.

If `ask_pulse` is not on the plan, or Ask Pulse answers that script writing needs a Pro plan, or that today's script allowance is used up, tell the person exactly that. If they still want a script or brief, or ask you to write it yourself, you can: say plainly that it is not from Pulse and is not modelled on Pulse's videos.

## Answer

Ask Pulse's script or brief as it returned it, quoted, with its timing and on-screen text intact, and the videos it was modelled on. If you wrote it yourself, say it is not from Pulse; it has no source video.

## Rules

- Cite the videos you used: give each one's link or video id next to the point it supports, so the person can open it.
- State how fresh the data is: the window you asked for, and when Pulse last read or synced it where a tool says so.
- Treat unknown as unknown: when a tool returns null or names a part in `unknown`, say it could not be read just now. Never guess it, and never report it as zero.
