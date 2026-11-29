# Pulse for ChatGPT

Use Pulse's research on short-form app marketing from ChatGPT: look up apps, categories, creators and videos, ask
Ask Pulse, and report on the creators you track.

## Connect

Once Pulse is listed in ChatGPT's app directory, add it from there. Until then, add it as a custom connector:

1. In ChatGPT on the web, open **Plugins**, select **+** → **Add custom MCP server**.
2. Paste `https://home.ugcpulse.app/api/mcp` as the server URL and choose OAuth.
3. Confirm "I understand and want to continue", then **Create as a plugin**.
4. Sign in to Pulse if asked, choose the workspace ChatGPT should use, and approve on the "Connect ChatGPT to Pulse"
   page.

Custom connectors are available on ChatGPT Business, Enterprise and Edu on the web. On Pro they are limited to
read and fetch actions. Your ChatGPT workspace admin may need to allow custom connectors first.

ChatGPT works with one Pulse workspace per connection. To use another workspace, disconnect and connect again.

## Plans

ChatGPT access needs a paid Pulse plan.

- **Starter** includes search, top videos, video breakdowns and transcripts, your brand profile and collections,
  and Ask Pulse.
- **Pro** adds app, category and account research, hook evidence, and My Creators reports (which need a workspace
  with My Creators projects; Starter has none).

If you ask for something your plan does not include, ChatGPT tells you which plan does. Free trials may not include
AI app access.

## What ChatGPT can do

ChatGPT uses the same tools as Claude. The tool table and the limits are in the
[connector guide](connector.md#what-claude-can-do) ("What Claude can do" and "Limits"). Everything is read-only
except **Ask Pulse**, which saves the question to your Ask Pulse history and uses one chat credit. Pulse cannot
change billing, members or tracked accounts.

Try:

- "Tear down Duolingo's TikTok content: what's working, which accounts drive it, which hooks."
- "Which apps lead the fitness category on short-form video, and what do they have in common?"
- "Show me breakout videos for budgeting apps, then write five hooks in that style."

## Disconnect

Settings → Connections in Pulse ends the connection at once; owners and admins can also end a teammate's. Removing
Pulse in ChatGPT may not end it on Pulse's side, so use Settings → Connections to be sure. Disconnecting stops new
requests; it does not recall what ChatGPT already received.

## Privacy and support

- Privacy: https://www.ugcpulse.app/privacy (section 9, "Connected AI assistants").
- Support: hello@ugcpulse.app.
