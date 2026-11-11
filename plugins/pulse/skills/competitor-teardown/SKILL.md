---
name: competitor-teardown
description: "A full breakdown of a competitor app: how many accounts they run, what their winners have in common, and the hooks and formats carrying it."
---

# Competitor teardown

Answer "Give me a full breakdown of a competitor app: how many accounts they run, what their winners have in common, and the hooks and formats carrying it."

## Steps

1. Call `whoami` to see the plan, the tools it can call and today's allowances.
2. Call `search` with the app the person named and take its app id. If more than one app matches, ask which one.
3. Call `app_overview` for the last 30 days: views, posts, viral posts, accounts, and how the app shows up in its winning posts.
4. Call `app_accounts` for the accounts posting for it, and `app_patterns` for its formats, trends, hook lines, posting cadence and platform split.
5. Call `app_views_over_time` to see whether the app is rising or fading, and its peak day.
6. Call `top_videos` for the app ranked by views, then `video_breakdown` on its three biggest winners to see what they have in common.

On Starter (when `whoami` lists them as unavailable): `app_overview`, `app_accounts`, `app_patterns` and `app_views_over_time` are not on the plan, so ask the same question through `ask_pulse` instead, for example "Give me a full breakdown of <app>: how many accounts they run, what their winners have in common, and the hooks and formats carrying it.", and say the answer came from Ask Pulse. `search`, `top_videos` and `video_breakdown` still work.

## Answer

- **How they run UGC**: how many accounts post for the app, what kind they are, and how often they post.
- **What their winners have in common**: the formats, hooks and app demo that recur in the top videos.
- **Hooks and formats carrying it**: the hook lines and formats behind most of the views, quoted as Pulse returned them.
- **Momentum**: whether views are rising or falling over the window, and the peak day.

## Rules

- Cite the videos you used: give each one's link or video id next to the point it supports, so the person can open it.
- State how fresh the data is: the window you asked for, and when Pulse last read or synced it where a tool says so.
- Treat unknown as unknown: when a tool returns null or names a part in `unknown`, say it could not be read just now. Never guess it, and never report it as zero.
