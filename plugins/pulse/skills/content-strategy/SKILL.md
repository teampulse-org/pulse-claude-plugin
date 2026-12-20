---
name: content-strategy
description: "A concrete content strategy from the last 30 days of winners: which formats and hook patterns to prioritise, how many of each, and the example videos to model each concept on."
---

# Content strategy

Answer "Based on recent winners from the last 30 days, build me a concrete content strategy: which formats and hooks to prioritize, how many of each, and the example videos to model each concept on."

## Steps

1. Call `whoami` to see the plan, the tools it can call and today's allowances.
2. Call `get_brand_profile` for the app, audience and tone the strategy is for. Find the category: call `search` with the one the person named, or with the brand profile's category_slug for the workspace's own, and take the category name it returns. Pass that name as `category`, never an id or a slug.
3. Call `category_patterns` for the last 30 days for the formats and trends that work, and how strong the evidence for each is.
4. Call `top_videos` for the category over the last 30 days, ranked by views and again by breakout, for the winners.
5. Call `hook_evidence` for the hook patterns that recur across those winners, with their sample sizes.
6. Call `video_breakdown` on the one example you will model each concept on.

On Starter (when `whoami` lists them as unavailable): `category_patterns` and `hook_evidence` are not on the plan, so ask the same question through `ask_pulse` instead, for example "Based on recent winners from the last 30 days, build me a concrete content strategy: which formats and hooks to prioritize, how many of each, and the example videos to model each concept on.", and say the answer came from Ask Pulse. `search`, `top_videos` and `video_breakdown` still work.

## Answer

- **Three to five concepts**, each one a format and a hook pattern, with why it fits this brand, how many videos of it to make in the next two weeks, and the example video to model it on.
- **What to skip**: a format that is popular in the category but does not fit this brand, if there is one.

This workflow names hook patterns and formats from Pulse's evidence rather than full hook lines or scripts. For written hooks or a script modelled on Pulse's videos, the person can run the hook writer or script and brief workflow, which go through Ask Pulse.

## Rules

- Cite the videos you used: give each one's link or video id next to the point it supports, so the person can open it.
- State how fresh the data is: the window you asked for, and when Pulse last read or synced it where a tool says so.
- Treat unknown as unknown: when a tool returns null or names a part in `unknown`, say it could not be read just now. Never guess it, and never report it as zero.
