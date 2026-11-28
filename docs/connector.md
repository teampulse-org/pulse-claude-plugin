# Pulse for Claude

Use Pulse's research on short-form app marketing from Claude: look up apps, categories, creators and videos, ask
Ask Pulse, and report on the creators you track.

## Connect

1. In Claude, open Settings → Connectors → Add custom connector and paste `https://home.ugcpulse.app/api/mcp`.
   (Once Pulse is listed in the Claude directory you can add it from there instead.)
2. Sign in to Pulse if asked, choose the workspace Claude should use, and approve.

Claude works with one workspace per connection. To use another workspace, disconnect and connect again.

Using Claude Code? Install the plugin, which adds the connector and the workflows as skills:

```
/plugin marketplace add teampulse-org/pulse-claude-plugin
/plugin install askpulse@pulse
```

## Plans

Claude access needs a paid Pulse plan.

- **Starter** includes search, top videos, video breakdowns and transcripts, your brand profile and collections,
  and Ask Pulse.
- **Pro** adds app, category and account research, hook evidence, and My Creators reports (which need a workspace
  with My Creators projects; Starter has none).

If you ask for something your plan does not include, Claude tells you which plan does. Free trials may not include
Claude access.

## What Claude can do

| Tool | What it does | Plan |
| --- | --- | --- |
| Who am I | Your workspace and plan, the tools you can use and what is left of today's allowances | Starter, Pro |
| Search the catalog | Finds apps, accounts, categories and videos by name or link | Starter, Pro |
| Top videos | Up to 10 top videos, by views or by breakout | Starter, Pro |
| Video breakdown | One video's analysis, with its cover; Pro adds the full attribute sheet | Starter, Pro |
| Video transcripts | Transcripts for 1–3 videos | Starter, Pro |
| Brand profile | Your workspace's brand profile | Starter, Pro |
| List collections / Read a collection | Your saved collections, and the 20 most-viewed videos in one | Starter, Pro |
| Ask Pulse | Asks Pulse's research assistant a question; uses one chat credit | Starter, Pro |
| Ask Pulse result | Collects an answer that took longer than the first wait | Starter, Pro |
| List My Creators projects | Up to 20 of your projects, newest first | Needs My Creators projects (Pro) |
| My Creators project overview | A project's totals, daily views and posts, and sync state | Needs My Creators projects (Pro) |
| My Creators project creators | Up to 10 of a project's creators | Needs My Creators projects (Pro) |
| My Creators project videos | Up to 10 of a project's videos | Needs My Creators projects (Pro) |
| Hook evidence | Hook patterns with the videos that show them (up to 10) | Pro |
| App overview / App patterns | How an app's content performs, and the hooks and formats that work for it | Pro |
| App's top accounts / App views over time | The accounts driving an app's views, and its views by day | Pro |
| Top apps | Up to 5 leading apps | Pro |
| Category overview / Category patterns | A category's leading apps (up to 5) and the patterns they share | Pro |
| Find creators / Top accounts / Account overview | Find creators, list up to 10 top accounts, and profile one | Pro |

Everything is read-only except Ask Pulse, which saves your question to your Ask Pulse history like a question asked
in the app. Claude cannot change billing, members or tracked accounts.

## Workflows

Pulse adds ten ready-made workflows. In Claude they appear as prompts where the client shows them; in Claude Code they
are skills. You can also just ask for them by name.

| Workflow | What you get |
| --- | --- |
| Competitor teardown | A full breakdown of a competitor app: its accounts, what its winners share, and the hooks and formats carrying it |
| App comparison | Two apps side by side: the hooks, formats and creators each leans on, and who is winning |
| Category scan | What is working in a category now: the formats and apps breaking out, this week's hooks, TikTok against Instagram |
| Content strategy | A content strategy from the last 30 days of winners, with example videos to model each concept on |
| Creator report | The top UGC creators in a category, or one account benchmarked against its category |
| Hook writer | Hooks modelled on an app's best openers, written by Pulse's hook writer through Ask Pulse |
| Script and creator brief | A timed short-video script or a creator brief, written by Pulse's script writer through Ask Pulse |
| UGC playbook | Pulse's answers on UGC craft: who makes it, canvas against creators, hooks and scripts |
| Viral example finder | Real videos in a category that match a kind of video, such as a screen-recording demo |
| Weekly creator report | This week's totals, top videos and accounts needing attention for a My Creators project (shown when you have one) |

## Limits

| Limit | Value |
| --- | --- |
| Requests | 30 a minute and 600 an hour per person; a workspace gets five times that |
| At once | 2 requests in progress per person |
| Daily data | 10,000 rows and 1,000 video analyses per person per day (UTC), shared with the Pulse app; trials get half, and at most 1,000 rows and 100 analyses through Claude |
| Transcripts | 3 per request, 20 per fixed 24-hour window (it starts with your first transcript after the last window ends) |
| Results per request | 5 apps, 10 accounts, 10 videos, or 20 videos from a collection |
| Ask Pulse | One chat credit per new question (Starter 100, Pro 500 per billing period); questions up to 4,000 characters |

When you hit a limit, Claude is told when to try again.

**Freshness.** Video metrics refresh daily around 04:00 UTC; analyses and hook patterns around 12:40 UTC.

## Your data

Claude sees only the workspace you chose. Captions and transcripts are third-party text and are marked as quoted
material. For each request Pulse records which tool was used, by whom and when, not what was asked or answered. To
enforce daily limits it keeps a 30-day record of which catalog videos you were shown. Ask Pulse answers are generated
by Anthropic, and catalog searches are processed by OpenAI, as in the Pulse app. Deleting an Ask Pulse conversation
removes its questions and answers. See the [privacy policy](https://www.ugcpulse.app/privacy) for what Pulse keeps
and for how long.

## Disconnect

In Pulse, open Settings → Connections and disconnect; access ends immediately. Owners and admins can also end a
teammate's connection there. Removing Pulse in Claude, under Customize → Connectors, may not end the connection on
Pulse's side, so disconnect in Pulse too. Disconnecting does not recall what Claude already received.

## Help

Email hello@ugcpulse.app.
