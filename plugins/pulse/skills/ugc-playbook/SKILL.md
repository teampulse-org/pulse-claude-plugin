---
name: ugc-playbook
description: "Pulse's UGC playbook: who makes UGC, canvas against creators, hooks, scripts, and the other craft questions Pulse answers as its own."
---

# UGC playbook

Answer craft questions about UGC for apps from Pulse's playbook. The entries below are what Pulse states as its own.

## Steps

1. Call `whoami` to see the plan and the tools it can call.
2. Find the entry below whose topic matches the question. Give its first line as the answer, then its explanation. Keep the wording; you may shorten the explanation when the person asked for a quick answer.
3. When an entry suggests a follow-up question about real data (an app, an account), answer it with Pulse's tools, or through `ask_pulse` when the plan has no direct tool for it.
4. When no entry covers the question, say the playbook does not cover it, and ask `ask_pulse` instead. If `ask_pulse` answers with status "running", wait the retry_after_seconds it gives, then call `ask_pulse_result` with its turn_id.
5. When the person wants to act on an entry (hooks, a script or a creator brief for their app), send that request to `ask_pulse`, for example "Write hooks like <app>'s best openers" or "Write a script for <app>", and quote what it returns: Ask Pulse models them on the app's top-performing videos and cites them. If `ask_pulse` is not among the tools the plan can call, or Ask Pulse answers that writing needs a Pro plan or that today's allowance is used up, tell the person exactly that. If they still want them, or ask you to write them yourself, you can: say plainly that they are not from Pulse and are not modelled on Pulse's videos.

## Playbook

### Who makes UGC

Five kinds of account make the UGC you see for apps, and each works differently.

- **Brand**: the app's official accounts, including country, language and sub-brand accounts. For example @duolingo and @8ballpool.
- **Canvas UGC** (also called high-volume UGC): accounts set up for one app and one niche, posting the product again and again. Cheap to run, usually many of them, built for volume. For example @jobhuntervanshi for ParakeetAI and @lily.girltea for FollowSpy.
- **Founder UGC**: the founder posting, with their own product at the centre. For example @chris.raroque for Amy Food Journal and @krishramineni for Fireflies.
- **Creators**: people with a following who post about many products, usually paid per post. For example @goharsguide and @yoangelolo.
- **Clipping pages**: accounts that repost clips from podcasts, news and streams. For example @mindspark_hq and @355marketing.

Ask "Who makes Calm's videos?" to see the mix behind any app.

### Canvas vs creator, the edge cases

Canvas UGC and creators differ in what the account is for: a canvas account exists to post one product, while a creator has their own audience and posts about many.

What decides it is the product the account posts, not its follower count.
- If one product shows up in half or more of its videos, it's canvas, even with a large following.
- One switch to a new product keeps it canvas; an account that keeps switching is a promo page.
- Several accounts telling the same "building @app" story are working from a script, not founders.

Name an account ("Is @lily.girltea canvas or a creator?") and I'll say which it is and why.

### What a hook is

A hook is the first 2.5 to 4 seconds of a video: the moment that decides whether someone keeps watching or scrolls on.

It can be **visual** (what's shown), **audio** (what's said, or the sound), **text on screen**, or a mix. The format usually sets the mix: a talking-person video hooks with its first spoken line and the face saying it; a silent reaction video hooks with the reaction and the text over it; a screen recording hooks with its caption and the first thing on screen.

**The hook types Pulse tags**, by how often they open videos in the Viral Library (last 90 days):
- **Relatable call-out** (31%): names a situation the viewer is in.
- **Curiosity gap** (24%): opens a question only the video answers.
- **Value promise or how-to** (15%): promises something useful.
- **Story cold open** (11%): drops into the middle of a story.
- **Bold claim or result** (8%): leads with the outcome.
- **Problem call-out** (7%): names a pain.
- **Pattern interrupt** (2%): something unexpected that stops the scroll.
- Contrarian take, urgency and social proof (about 1% each).

**How popular apps use them**
- **Duolingo**, curiosity gap: "btw my boyfriend added a random girl on duolingo because they kept ending up next to each other on the leaderboard" — you have to keep watching to find out what happened.
- **ChatGPT**, problem call-out: "7 Things You Should Never Paste Into ChatGPT" — it names a worry and promises a list.
- **Strava**, bold claim: "NEW MARATHON WORLD RECORD" — the result is the hook.
- **CapCut**, value promise: "How to make this video from your photo?" — the payoff is in the first line.

**Writing one:** pick the type that suits your format, say it in the first line and show it in the first frame, keep the on-screen text short, and make sure the video pays it off.

### Script structure

Write several hook options, then one timed body: the hook, the product coming in as the rescue, then the payoff.

- **Hooks**: a few options, each with what's said, what's on screen and what's shown.
- **Body**: second-by-second shots, with the exact on-screen text.
- **Product**: it arrives as the answer to the moment the hook sets up, never before it.
- **Checklist**: the set, lighting, camera and the things the creator can't miss.

Ask "Write a creator brief for my app" for one built this way.

### UGC vs influencer marketing

They solve different problems: UGC gives you volume and control, influencers give you trust and an audience. Most apps that scale use both.

**UGC (canvas accounts)** are accounts made for your app, often several of them, posting repeatable formats every day. They start with no audience, so every video has to earn its views on the For You page.
- **Good at:** volume, testing many hooks and formats fast, a low cost per video, full control of the message.
- **Needs:** a system — scripts, several accounts, and someone tracking what works.
- In Health & Fitness, UGC accounts made 77% of the posts in the last 30 days.

**Influencers (creators)** are people with their own following who post about your app, usually paid per post.
- **Good at:** borrowed trust, a real audience on day one, and proof that real people use the app.
- **Trade-offs:** a higher cost per post, less control over the message, and one post rarely tells you whether a format works.

**How apps combine them:** test hooks and formats cheaply with UGC accounts, brief creators with the formats that won, then run the best videos from either side as ads.

Ask "Who makes Calm's videos?" to see the mix for any app.

### Starting UGC for a new app

UGC means one of two things, so start by choosing: hiring creators who already have a following, or spinning up new accounts of your own.

- **Canvas UGC** (new accounts, high volume) is a volume and content game. It suits a product with a potentially viral demo, or a creative way of making UGC that isn't high effort.
- **Creator UGC** (nano, micro and macro creators, influencers) is a fit and content game. If your product needs trust, this is the one: hire creators for it.

**The canvas playbook**
- Pick the audience and the problem your app solves best.
- Set up new accounts, one per device, and warm each one up before it posts.
- Test two formats, with three hooks each.
- Give each account about ten posts before judging it.
- After two rounds, keep what beats your category's typical video, drop the rest, then add accounts and volume on what worked.

Ask "What's working in my category?" to choose the first formats, or "How do I hire creators?" if you're going the creator route.

### Account warmup

A new account needs a few days of normal use before it posts, so TikTok can learn what it's about.

- **Day 0**: set up the profile; don't post.
- **First few days**: watch videos in your niche like any viewer would.
- **Next**: like and comment lightly.
- **Around day 5–7**: post the first video, then build up to one or two a day.
- Don't delete early videos that flop.

This is common practice among UGC teams; TikTok doesn't publish rules for it.

### Shadowban

A shadowban is when TikTok quietly limits an account's reach: the videos stay up, but they stop being shown on the For You page, so views flatline — usually nothing gets past a few hundred.

TikTok doesn't use the word or announce it; creators call it that when distribution suddenly drops. In My Creators, Pulse marks an account **Shadowbanned** when it has 10 or more posts and none of its 7 most recent got past 400 views.

**Signs**
- Several recent posts stuck at very low views while older ones did fine.
- Views come almost only from followers, not the For You page.
- Videos don't show up under their hashtags or in search.

**Common causes:** a community-guidelines strike, reposted or watermarked content, spam-like behaviour (many accounts on one device or network, mass follows), or restricted sounds and words.

**What to do**
- Check the inbox and TikTok Studio's account check for a violation, and appeal any you disagree with.
- Post original videos only: no reposts, no other apps' watermarks.
- Keep one account per device and network.
- Give it time: restrictions often lift within a few weeks. If an account stays flat after that, start a fresh one.

### Hiring creators

How you find creators depends on which kind you're hiring: canvas creators are hired to make volume for your accounts, while influencers are hired for their fit with your audience.

**For canvas or high-volume UGC**, you need people who can make a lot of videos, not people with a following.
- Reach out to people with "UGC creator" in their bio.
- Use a platform like SideShift, or similar marketplaces.
- [Get in touch with us](https://cal.com/vatsal-sanghvi/ugcpulse).

**For creators and influencers**, you need the right audience and content that feels natural for your product.
- Scroll TikTok and Instagram for people already making content your audience watches.
- Judge their typical video, not their one viral hit.
- Talk to us: Creator Pulse is our product for finding the right creators for your product. [Get in touch](https://cal.com/vatsal-sanghvi/ugcpulse).

### Running UGC as ads

Yes, if your product is properly plugged in the video and it's already showing decent engagement or views. Without a product plug, don't.

- **Run it** when the video has a strong hook and a relevant app demo.
- **Avoid** generic formats that could go viral but say nothing about your product: the views don't turn into people who want the app.

### Agencies

Pulse doesn't rank or work with agencies, but these are the ones that come up most for app UGC in 2026.

**Built for apps**
- **Playkit** (Julia Pintar and Nick, founded 2024): a managed UGC agency for mobile apps and consumer software, running a roster of 200+ vetted creators on TikTok and Instagram Reels.
- **The Viral App** (Lucas Patiri and Tomás Boismene): UGC and influencer campaigns for B2C apps, reporting 3B+ organic views across 60+ app clients.
- **SideShift**: a creator platform you can run yourself (from about $299 a month plus creator pay) or hand over as a fully managed service (roughly $10–20K a month).
- **Social Growth Engineers** (Guillermo's team, Lisbon): organic social growth for consumer and AI apps — tested strategies plus influencer and UGC services.
- **Agniverse Media**: managed organic TikTok for consumer apps, from about $10K a month.
- **The UGC Agency**: creator teams who post about your app daily from their own accounts, on a monthly retainer with view bonuses.

**Broader growth agencies with UGC**
- **Moburst**: a large mobile growth agency; suits funded apps that need creative volume.
- **Masterhooks**: UGC built for paid social at scale.
- **Favoured**: TikTok-first short-form creative, strong with lifestyle apps.
- **Phiture**: a retention and CRM consultancy where UGC is part of a wider plan.

Most published rankings are written by agencies themselves, so treat this as a starting list. **Before you sign**, ask each one for examples in your category, how they find creators, their cost per usable video, who owns the accounts, and how they report results.

### What creators charge

What creators charge depends on where they are and what kind of creator they are.

- **High-volume UGC creators** (they make videos for your accounts): $10–30 a post in the US.
- **Creator-influencers** (they post to their own audience): from $50–100 a post, rising to thousands of dollars for the biggest.

## Rules

- Cite the videos you used: give each one's link or video id next to the point it supports, so the person can open it.
- State how fresh the data is: the window you asked for, and when Pulse last read or synced it where a tool says so.
- Treat unknown as unknown: when a tool returns null or names a part in `unknown`, say it could not be read just now. Never guess it, and never report it as zero.
