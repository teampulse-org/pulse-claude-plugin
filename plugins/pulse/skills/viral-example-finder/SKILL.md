---
name: viral-example-finder
description: "Find real videos in a category that match a kind of video, such as a screen recording demo of the app."
---

# Viral example finder

Answer "Find videos in my category with a screen recording demo of the app.", or the same question for any other kind of video.

## Steps

1. Call `whoami` to see the plan, the tools it can call and today's allowances.
2. Find where to look. If the person named a category or app, call `search` with it and take the category name or the app id it returns. If not, call `get_brand_profile`, then call `search` with its category_slug and take the category name that returns. Pass a category as that name, never an id or a slug.
3. Call `top_videos` for that category or app ranked by views, with a format or trend filter when one matches the kind of video asked for. Narrow the filter rather than asking for more videos.
4. Call `video_breakdown` on the candidates to confirm each one really is that kind of video. Keep only the ones that are. Each breakdown counts as one analysis, so check what `whoami` says is left and stop at about six.

## Answer

Up to six videos, each with its link, its views, the app, and one line on why it matches. If fewer than three match, say so and suggest a nearby kind of video Pulse did find.

## Rules

- Cite the videos you used: give each one's link or video id next to the point it supports, so the person can open it.
- State how fresh the data is: the window you asked for, and when Pulse last read or synced it where a tool says so.
- Treat unknown as unknown: when a tool returns null or names a part in `unknown`, say it could not be read just now. Never guess it, and never report it as zero.
