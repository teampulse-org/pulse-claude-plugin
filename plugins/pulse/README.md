# Askpulse

Pulse is a research catalog of short-form app marketing: the TikTok and Instagram videos brands and creators post to promote mobile apps, with views, hooks, formats and the patterns behind the ones that break out.

This plugin adds the Pulse connector and ten workflows that turn its data into finished work:

- Category scan: the formats blowing up in a category, the apps breaking out, this week's hooks, and whether TikTok or Instagram is winning.
- Competitor teardown: how many accounts an app runs, what its winners have in common, and the hooks and formats carrying it.
- App comparison: two apps side by side, with the hooks, formats and creators each leans on.
- Creator report: the top UGC creators in a category, or one account benchmarked against its category.
- Viral example finder: real videos in a category that match a kind of video, such as a screen-recording demo.
- Content strategy: a plan built from the last 30 days of winners, with the formats and hook patterns to prioritise and the videos to model.
- Hook writer: hooks modelled on an app's best openers, written by Pulse's hook writer.
- Script and brief: a timed short-video script or a creator brief.
- UGC playbook: Pulse's answers to craft questions such as who makes UGC, canvas versus creators, hooks and scripts.
- Weekly creator report: the creators a My Creators project tracks, this week against last.

Every answer cites the videos it used. Each workflow checks your plan first and says what isn't included instead of failing.

A paid Pulse plan is required. The first time a workflow calls Pulse, you sign in and approve access for one workspace; you can disconnect at any time from Settings → Connections in Pulse. The connector is read-only apart from Ask Pulse questions, which use your chat credits, and it cannot change billing, members or tracked accounts.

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

## Install

```text
/plugin marketplace add teampulse-org/pulse-claude-plugin
/plugin install askpulse@pulse
```

## Demo video

[Watch the Askpulse demo (2:28)](https://drive.google.com/file/d/1Sl5VmBxY6FB5JUUkvl2Tzyx2BywTLQ_9/view?usp=sharing)

## Example prompts

- Tear down Duolingo's TikTok content: what's working, which accounts drive it, which hooks.
- Which apps lead the fitness category on short-form video, and what do they have in common?
- Show me breakout videos for budgeting apps, then write five hooks in that style.

## Documentation

[Connector guide](https://github.com/teampulse-org/pulse-claude-plugin/blob/main/docs/connector.md)

## Privacy and terms

[Privacy Policy](https://www.ugcpulse.app/privacy) · [Terms](https://www.ugcpulse.app/terms)

## Support

Email hello@ugcpulse.app.

## License

MIT. See [LICENSE](https://github.com/teampulse-org/pulse-claude-plugin/blob/main/LICENSE).
