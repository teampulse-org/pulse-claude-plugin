# Pulse for Claude Code

UGC Pulse's workflows as Claude Code skills, connected to the Pulse connector. You can ask what is working in a
category, tear down a competitor, find creators, or get hooks and scripts. The answers come from Pulse's TikTok and
Instagram data, and each one cites the videos it used.

## Install

```
/plugin marketplace add teampulse-org/pulse-claude-plugin
/plugin install askpulse@pulse
```

The plugin adds the Pulse connector:

```
https://home.ugcpulse.app/api/mcp
```

The first time a skill calls Pulse, Claude Code opens a browser so you can sign in and approve access for one
workspace. You can revoke that access at any time in Pulse under Settings, Connections.

Using Claude on the web or desktop instead? See the [connector guide](docs/connector.md): how to connect, which
plan includes which tools, limits, and what Pulse keeps. Using ChatGPT? See [Pulse for ChatGPT](docs/chatgpt.md).

## Workflows

| Skill | What it does |
| --- | --- |
| `category-scan` | What is working in a category: the formats blowing up, the apps breaking out, this week's hooks, and whether TikTok or Instagram is winning. |
| `competitor-teardown` | A competitor app: how many accounts it runs, what its winners have in common, and the hooks and formats carrying it. |
| `app-comparison` | Two apps side by side: which hooks, formats and creators each leans on, and who is winning. |
| `creator-report` | The top UGC creators in a category, or one account benchmarked against its category. |
| `viral-example-finder` | Real videos in a category that match a kind of video, such as a screen-recording demo. |
| `content-strategy` | A content plan from the last 30 days of winners: which formats and hook patterns to prioritise, how many of each, and the example videos to model. |
| `hook-writer` | Hooks modelled on an app's best openers, written by Pulse's hook writer (Ask Pulse, Pro plan). |
| `script-and-brief` | A timed short-video script or a creator brief, written by Pulse's script writer (Ask Pulse, Pro plan). |
| `ugc-playbook` | Pulse's UGC playbook: who makes UGC, canvas against creators, hooks, scripts and other craft questions. |
| `weekly-creator-report` | The creators a My Creators project tracks: this week against last, the top videos, who is up or down. |

Some tools need a paid plan. Each workflow checks with `whoami` first, and on Starter it says which parts are
unavailable and falls back to what the plan includes.

## Who writes Ask Pulse's answers

Ask Pulse's answers are written by AI models that UGC Pulse runs, not by the Claude you are talking to. Today those
are Anthropic's Claude or OpenAI's GPT; UGC Pulse chooses them and may switch or fall back between providers, and Ask
Pulse may search the web when a question goes beyond the catalog. The providers are listed in the
[Privacy Policy](https://www.ugcpulse.app/privacy#ai-assistants). Everything else the plugin shows comes straight from
Pulse's catalog.

## How Pulse promotes itself in results

Results carry no ads or affiliate links. Pulse promotes its own products in these places:

- When a tool is not on your plan, its error names the Pulse plan that includes it.
- `whoami` lists, for each tool your plan does not include, the plan that does.
- When a hook or script allowance runs out, Ask Pulse says so and may suggest Pro. When your Ask Pulse chat credits
  run out, it says so.
- The UGC playbook's entry on finding creators, and some Ask Pulse answers on strategy, link to book a call with UGC
  Pulse, including about Creator Pulse, its creator-finding service.

## For maintainers

The files in `plugins/pulse/skills/` are generated from the workflows the Pulse connector serves, so the plugin and the
connector say the same thing. Do not edit them by hand here: change the workflow in Pulse, then re-export it into this
repository and commit the result.

## Privacy and terms

The connector reads your Pulse workspace only with the access you approve at sign-in. See the
[Privacy Policy](https://www.ugcpulse.app/privacy) and [Terms](https://www.ugcpulse.app/terms).

## Support

Email hello@ugcpulse.app.

## License

MIT. See [LICENSE](LICENSE).
