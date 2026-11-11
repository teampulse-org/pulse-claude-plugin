---
name: creator-report
description: "Find the top UGC creators in a category, or analyse one account and benchmark it against its category."
---

# Creator report

Answer "Who are the top UGC creators in my category?", or "Analyse @handle and benchmark it against my category."

<!-- Source: both questions are spec §9's workflow table (docs/superpowers/specs/2026-11-10-claude-connector-design.md); the second is not an Ask Pulse string. -->

## Steps

1. Call `whoami` to see the plan, the tools it can call and today's allowances.
2. If the person gave a handle, analyse that account:
   - Call `search` with the handle and take the account id.
   - Call `account_overview` for the last 30 days: its followers, its metrics rated against comparable accounts, its posting cadence, how its posts feature the app, posts that look like paid placements, and the formats and hooks it uses.
   - Call `top_videos` for the account for its best videos.
3. Otherwise, find creators for the category:
   - Call `search` with the category and take the category name it returns. For the workspace's own category, call `get_brand_profile`, then `search` with its category_slug. Pass that name as `category`, never an id or a slug.
   - Call `find_creators` for independent creators already posting about the category, ranked on their typical video. Add filters such as language or on-camera only when the person asked for them.
   - Call `top_accounts` for the accounts with the most views in the category.

On Starter (when `whoami` lists them as unavailable): `find_creators`, `top_accounts` and `account_overview` are not on the plan, so ask the same question through `ask_pulse` instead, for example "Who are the top UGC creators in my category?" or "Analyse @handle and benchmark it against my category.", and say the answer came from Ask Pulse. `search` and `top_videos` still work.

## Answer

- **For one account**: who it is, how it compares with comparable accounts on each metric, what it posts and how often, and its best videos.
- **For discovery**: a short ranked list of creators with each one's handle, typical views, what they make and why they fit, then the accounts with the most views.

## Rules

- Cite the videos you used: give each one's link or video id next to the point it supports, so the person can open it.
- State how fresh the data is: the window you asked for, and when Pulse last read or synced it where a tool says so.
- Treat unknown as unknown: when a tool returns null or names a part in `unknown`, say it could not be read just now. Never guess it, and never report it as zero.
