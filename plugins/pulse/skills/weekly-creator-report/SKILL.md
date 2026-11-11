---
name: weekly-creator-report
description: "A weekly report on the creators a My Creators project tracks: this week against last, the top videos, who is up or down, and accounts that need attention."
---

# Weekly creator report

A weekly report on the creators the workspace tracks in My Creators.

## Steps

1. Call `whoami` to see the plan and the tools it can call.
2. Call `list_projects`. If there are none, tell the person they have no My Creators projects yet and stop. If they named a project, use it; if not and there are several, report on each, newest first, up to three.
3. Call `project_overview` for the last 7 days, and again for the 7 days before, for the totals, views and posts per day, and the sync state.
4. Call `project_creators` for the last 7 days for each creator's totals and posting health.
5. Call `project_videos` for the last 7 days ordered by views for the top videos.

## Answer

- **This week against last**: videos, views, likes, comments, shares, saves and engagement, each with its change.
- **Top videos**: the five most viewed this week, each with its creator and link.
- **Creators up and down**: who gained and who dropped the most views.
- **Needs attention**: creators who did not post this week, or whose posting health is flagged.
- **Sync**: when the project last synced. If the data is stale or the project has not synced yet, say so first.

## Rules

- Cite the videos you used: give each one's link or video id next to the point it supports, so the person can open it.
- State how fresh the data is: the window you asked for, and when Pulse last read or synced it where a tool says so.
- Treat unknown as unknown: when a tool returns null or names a part in `unknown`, say it could not be read just now. Never guess it, and never report it as zero.
