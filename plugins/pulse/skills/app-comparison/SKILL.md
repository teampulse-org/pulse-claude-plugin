---
name: app-comparison
description: "Two apps side by side: which hooks, formats and creators each of them leans on, and who is winning."
---

# App comparison

Answer "Compare two apps in my category side by side: which hooks, formats and creators each of them leans on, and who is winning."

## Steps

1. Call `whoami` to see the plan, the tools it can call and today's allowances.
2. Call `search` for each app and take both app ids. If the person named only one, ask which app to compare it with.
3. For each app, over the same last 30 days, call `app_overview` (views, posts, viral posts, accounts) and `app_patterns` (formats, trends, hook lines, cadence, platform split).
4. For each app, call `app_accounts` for the creators and accounts it leans on.
5. For each app, call `top_videos` ranked by views for the videos to model.

On Starter (when `whoami` lists them as unavailable): `app_overview`, `app_patterns` and `app_accounts` are not on the plan, so ask the same question through `ask_pulse` instead, for example "Compare <first app> and <second app> side by side: which hooks, formats and creators each of them leans on, and who is winning.", and say the answer came from Ask Pulse. `search` and `top_videos` still work.

## Answer

One table with a column per app and a row each for views, posts, viral posts, accounts, top formats, top hooks, top creators and platform split. Then say who is winning and why, in two or three sentences, and the one thing each app does that the other does not.

## Rules

- Cite the videos you used: give each one's link or video id next to the point it supports, so the person can open it.
- State how fresh the data is: the window you asked for, and when Pulse last read or synced it where a tool says so.
- Treat unknown as unknown: when a tool returns null or names a part in `unknown`, say it could not be read just now. Never guess it, and never report it as zero.
