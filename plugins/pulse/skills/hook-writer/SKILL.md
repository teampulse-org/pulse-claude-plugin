---
name: hook-writer
description: "Hooks modelled on an app's best openers, written by Pulse's own hook writer through Ask Pulse so the workspace's hook allowance applies."
---

# Hook writer

Get hooks for "Write hooks like {app}'s best openers" from Pulse's hook writer, through `ask_pulse`.

Ask Pulse is best for this because it models each hook on the openers of the app's top-performing videos in Pulse's catalog and cites the video behind each one, so the person can check what a hook is based on. Relay its hooks as it wrote them; if you change one, say what you changed.

## Steps

1. Call `whoami` to see the plan and today's allowances. If `ask_pulse` is not among the tools the plan can call, tell the person their plan does not include Ask Pulse's hook writer.
2. Call `ask_pulse` with the question "Write hooks like <app>'s best openers", adding the person's angle if they gave one. Use the app the person named; if they named none, ask which app.
3. If `ask_pulse` answers with status "running", wait the retry_after_seconds it gives, then call `ask_pulse_result` with its turn_id. Repeat until it is "done" or "failed".
4. If the person wants changes (shorter, another angle, more of them), send that request to `ask_pulse` as a follow-up with the conversation_id from the answer.
5. Optionally call `video_breakdown` on a cited video to show the opener a hook was modelled on.

If `ask_pulse` is not on the plan, or Ask Pulse answers that hook writing needs a Pro plan, or that today's hook allowance is used up, tell the person exactly that. If they still want hooks, or ask you to write them yourself, you can: say plainly that they are not from Pulse and are not modelled on Pulse's videos.

## Answer

Ask Pulse's hooks as it returned them, quoted, each with the video it was modelled on. Add one line on what those openers have in common, from Ask Pulse's answer. If you wrote the hooks yourself, say they are not from Pulse; they have no source video.

## Rules

- Cite the videos you used: give each one's link or video id next to the point it supports, so the person can open it.
- State how fresh the data is: the window you asked for, and when Pulse last read or synced it where a tool says so.
- Treat unknown as unknown: when a tool returns null or names a part in `unknown`, say it could not be read just now. Never guess it, and never report it as zero.
