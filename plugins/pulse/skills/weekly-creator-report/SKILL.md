---
name: weekly-creator-report
description: "A weekly report on the creators a My Creators project tracks: this week's totals, views and posts against the week before, the top videos, and accounts that need attention."
---

# Weekly creator report

A weekly report on the creators the workspace tracks in My Creators.

## Steps

1. Call `whoami` to see the plan and the tools it can call.
2. Call `list_projects`. If there are none, tell the person they have no My Creators projects yet and stop. If they named a project, use it; if not and there are several, report on each, newest first, up to three.
3. Call `project_overview` with range: "7d" for this week's totals and the sync state.
4. Call `project_overview` with range: "30d" for its daily series, views_over_time.points (one date, views and posts per day).
5. Sort that daily series by date. Add up views and posts over the last 7 days, and over the 7 days that precede them. That is the week-over-week change, for views and posts only. If the series is null or covers fewer than 14 days, say the change could not be worked out.
6. Call `project_creators` with range: "7d" for each creator's totals this week and posting health.
7. Call `project_videos` with range: "7d" ordered by views for the top videos.

## Answer

- **This week**: videos, views, likes, comments, shares, saves and engagement over the last 7 days.
- **Against the week before**: views and posts, each with its change.
- Likes, comments, shares, saves, engagement and per-creator change are not available week over week: say so, and never estimate them (for example by subtracting this week from the last 30 days).
- **Top videos**: the five most viewed this week, each with its creator and link.
- **Creators this week**: the creators with the most views this week, and the ones with the fewest.
- **Needs attention**: creators who did not post this week, or whose posting health is flagged.
- **Sync**: when the project last synced. If the data is stale or the project has not synced yet, say so first.

## Rules

- Cite the videos you used: give each one's link or video id next to the point it supports, so the person can open it.
- State how fresh the data is: the window you asked for, and when Pulse last read or synced it where a tool says so.
- Treat unknown as unknown: when a tool returns null or names a part in `unknown`, say it could not be read just now. Never guess it, and never report it as zero.
