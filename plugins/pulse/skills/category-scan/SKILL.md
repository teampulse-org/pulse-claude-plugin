---
name: category-scan
description: "What is working in a category right now: the formats blowing up, the apps breaking out, this week's hooks, and whether TikTok or Instagram is winning."
---

# Category scan

Answer "What formats are blowing up in my category right now?" for one category, with the apps breaking out, the hooks working this week, and whether TikTok or Instagram is working better.

## Steps

1. Call `whoami` to see the plan, the tools it can call and today's allowances.
2. Find the category. If the person named one, call `search` with it and take the category name it returns. If not, call `get_brand_profile`, then call `search` with its category_slug and take the category name that returns; if there is none, ask which category to scan. Pass that name as `category` to the tools below, never an id or a slug.
3. Call `category_overview` for the last 30 days: its metrics against other categories, the leading apps, how concentrated the views are, and the TikTok and Instagram split.
4. Call `category_patterns` for the last 30 days for the formats and trends that work, and again for the last 7 days for the hook lines working this week.
5. Call `top_videos` for the category ranked by breakout to find the apps and videos breaking out. Open one or two of them with `video_breakdown` when the format is not clear from the list.

On Starter (when `whoami` lists them as unavailable): `category_overview` and `category_patterns` are not on the plan, so ask the same questions through `ask_pulse` instead, for example "What formats are blowing up in my category right now?" and "Is TikTok or Instagram working better in my category?", and say the answer came from Ask Pulse. `search`, `top_videos` and `video_breakdown` still work.

## Answer

- **Formats blowing up**: the top three or four, each with its evidence and one or two example videos.
- **Apps breaking out**: the apps whose views are rising fastest, with the videos carrying them.
- **Hooks this week**: the hook lines working in the last 7 days, quoted as Pulse returned them.
- **TikTok or Instagram**: which platform is working better in this category, by views and posts.

## Rules

- Cite the videos you used: give each one's link or video id next to the point it supports, so the person can open it.
- State how fresh the data is: the window you asked for, and when Pulse last read or synced it where a tool says so.
- Treat unknown as unknown: when a tool returns null or names a part in `unknown`, say it could not be read just now. Never guess it, and never report it as zero.
