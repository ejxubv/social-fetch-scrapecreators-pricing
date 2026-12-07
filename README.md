# Social Fetch vs ScrapeCreators: which is cheaper at your volume, where each API is actually deeper, and what failure billing adds to the bill (full plan table)

Social Fetch's entry price is a $14 one-time pack for 1,000 credits, and its monthly Starter plan is $29 for 18,000 credits, which works out to $1.61 per 1,000. ScrapeCreators starts at $47 for 25,000 credits ($1.88 per 1,000) and drops to roughly $0.99 per 1,000 on its $497 pack. The two price ladders cross: Social Fetch is cheaper to start and cheaper through the 25,000 to 150,000 credit band, ScrapeCreators is cheaper once you are buying half a million simple lookups at a time.

Below that line the products stop behaving like substitutes. One is built around a single response shape and a wide platform list, the other around per-platform endpoint depth and low volume pricing. What follows covers the full Social Fetch plan ladder, the exact crossover, third-party benchmark scores endpoint by endpoint, three billing rules that move the effective price (failure charges, cache hits, credits per call), and how much integration work a switch actually costs.

> **Quick pick.** Cross-platform product work that touches LinkedIn, X or Instagram beyond profiles and single posts: Social Fetch Starter, $29 a month for 18,000 credits. Heavy repeat reads of the same TikTok, Instagram or YouTube targets at hundreds of thousands of calls a month: ScrapeCreators' $497 pack at about $0.99 per 1,000. A one-off job under a few thousand lookups: the $14 Social Fetch pack, which never expires.
>
> 👉 [Start on the $29 Social Fetch Starter plan](https://socialfetch.dev/r/cash20)

## The full Social Fetch plan ladder

Social Fetch sells two things that look alike and behave differently. Monthly plans reset their credits each cycle. One-time packs do not expire, so the per-credit math and the commitment are different even where the rates look close.

| Plan | Credits | Price and billing | Effective rate | Best for | Get it |
| --- | --- | --- | --- | --- | --- |
| Free | 100 one-time, plus 250 if you add a card before your first purchase | $0 | Not applicable | Testing your own endpoints before paying | [Claim the free credits](https://socialfetch.dev/r/cash20) |
| Starter pack (one-time) | 1,000 | $14, credits never expire | $14.00 per 1,000 | A single small job, a prototype, a one-off list | [Buy the $14 pack](https://socialfetch.dev/r/cash20) |
| Starter (monthly) | 18,000 per month | $29 per month, 10% off on annual | $1.61 per 1,000 | One developer pulling daily | [Start Starter](https://socialfetch.dev/r/cash20) |
| Growth (monthly) | 50,000 per month | $79 per month, 10% off on annual | $1.58 per 1,000 | Small team, several platforms in one pipeline | [Start Growth](https://socialfetch.dev/r/cash20) |
| Scale (monthly) | 150,000 per month | $225 per month, 10% off on annual | $1.50 per 1,000 | Production volume on standard 1-credit endpoints | [Start Scale](https://socialfetch.dev/r/cash20) |
| 230,000-credit pack (one-time) | 230,000 | $379, credits never expire | $1.65 per 1,000 | Bursty projects that do not want a monthly reset | [Buy the 230,000-credit pack](https://socialfetch.dev/r/cash20) |

Five details sit under that table and change what you actually pay:

- Plan credits reset monthly. Pack credits do not.
- Annual billing takes 10% off the monthly rate, which applies to plans, not to packs.
- Most completed lookups cost 1 credit. Validation errors, `lookup_failed` responses and `503` responses are never charged.
- A confirmed not-found is charged. That is the opposite of "failed calls are free" and matters if you spend a lot of calls checking whether handles exist.
- Social Fetch moved its ladder during 2026. A July 2026 comparison page lists Scale at $379 for 230,000 credits; the November 2026 pricing write-up lists Scale at $225 a month for 150,000. The table follows the November figures and keeps the 230,000-credit pack as the one-time option that a December 2026 listing still describes. Check the current page before you commit to a volume.

## Where the Social Fetch vs ScrapeCreators price curves cross

Social Fetch wins the entry point by a wide margin: $14 against ScrapeCreators' $47 minimum. The gap narrows at the next step. At 25,000 credits Social Fetch's Growth plan prices at $1.58 per 1,000 against $1.88, and at 150,000 credits the monthly Scale plan is $1.50. ScrapeCreators takes over at the top of the range, where its $497 pack carries 500,000 credits at about $0.99 per 1,000. Social Fetch's own comparison page says as much, naming pure high-volume dollars per thousand as a case where ScrapeCreators wins.

One quirk in the Social Fetch ladder is worth pricing out before you buy. The 230,000-credit pack at $379 is $1.65 per 1,000, which is worse per credit than the $225 monthly Scale plan at $1.50. If you can commit to a monthly cycle and genuinely burn 150,000 credits a month, the pack is the more expensive way to buy the same volume. It earns its place when your usage arrives in bursts and you do not want credits to expire at the end of a cycle.

The reverse applies at the bottom. The $14 pack is $14.00 per 1,000 credits, roughly nine times the Starter plan's rate. Buy it for a one-off job, not as a cheap way to run a monthly pipeline.

## Benchmark scores: who is deeper on which endpoint

A third-party testing site, Datacircle, publishes head-to-head runs of both APIs and updated its comparison on 4 December 2026. These are its numbers rather than either vendor's. Cells read as overall score (0 to 100) / accuracy (0 to 100) / median response time, with the plan tested in brackets.

| Endpoint | Social Fetch | ScrapeCreators |
| --- | --- | --- |
| LinkedIn profile | 53.0 / 72 / 2.4 s ($29 Starter) | 37.7 / 14 / 2.6 s ($497 pack) |
| LinkedIn post search | 50.9 / 91 / 11 s ($14 pack) | 51.0 / 93 / 11 s ($47 pack) |
| LinkedIn post details | 52.5 / 52 / 2.1 s ($29 Starter) | 55.9 / 60 / 2.3 s ($497 pack) |
| Instagram profile | 43.1 / 36 / 1.2 s ($29 Starter) | 59.4 / 81 / 8.2 s ($497 pack) |
| TikTok video | 50.3 / 87 / 3.6 s ($14 pack) | 49.4 / 86 / 3.5 s ($47 pack) |
| YouTube channel video | 39.1 / 59 / 6.2 s ($14 pack) | 46.9 / 83 / 4.8 s ($47 pack) |
| Facebook post | 24.6 / 14 / 5.0 s ($14 pack) | 36.9 / 19 / 3.1 s ($497 pack) |

The pattern is not "one API is better". Social Fetch's clearest win is LinkedIn profiles, 53.0 against 37.7 with accuracy at 72 against 14, and it edges TikTok video. ScrapeCreators wins Instagram profiles by a wide margin (59.4 against 43.1, accuracy 81 against 36), YouTube channels, LinkedIn post details and Facebook posts. Latency splits as well: Social Fetch answered Instagram profiles in 1.2 s against 8.2 s, while ScrapeCreators was faster on YouTube channels and Facebook posts.

Two caveats on that table. The plans are not matched, since Social Fetch was tested on its $14 and $29 tiers and ScrapeCreators on its $47 and $497 packs, which flatters ScrapeCreators on the derived per-1,000 prices. And a single benchmark run on a fixed sample says nothing about how either API handles the long tail of private or sparse accounts.

## Endpoint coverage beyond the benchmark

Six endpoints do not tell you whether the API covers the field you need next quarter. Social Fetch publishes a documentation-level comparison dated 13 November 2026 that is worth reading with the source in mind, since it is the vendor grading itself.

On X, Social Fetch documents replies, quote tweets, retweeter lists, followers and following including verified followers, keyword and hashtag search, community members and community search, lists and list tweets, Spaces, account transparency and batch lookups. Its comparison lists ScrapeCreators' X coverage as reply counts only as of that date. On LinkedIn, Social Fetch documents profiles, companies, full post history, comments, reactions, people, company, post and job search, job details and hiring teams, and the Ad Library; ScrapeCreators' docs list profiles, company pages, single posts and the Ad Library. On Instagram, Social Fetch documents followers, likers, stories, hashtags and locations.

Platform breadth leans the same way, though the totals move depending on who is counting. Both cover TikTok including TikTok Shop, YouTube, Facebook, Reddit, Threads, Pinterest, Bluesky, Snapchat, Twitch, Kick and Truth Social. Social Fetch also lists Telegram, Rumble, GitHub, Hacker News, Spotify, Substack, Hugging Face, Stack Overflow, Wikipedia, Vimeo, Mastodon, Shopify storefronts, Steam, Polymarket and Yahoo Finance, none of which appear in ScrapeCreators' docs index as of 13 November 2026. ScrapeCreators' counterargument is depth per platform rather than number of platforms: an August 2026 review counted 22 TikTok and 19 Instagram endpoints on its side, and its payloads mirror each platform's own shape.

## Three billing details that decide the bill

### 1. Failure billing cuts in both directions

Social Fetch charges nothing for infrastructure errors, validation errors, `lookup_failed` and `503` responses, but a confirmed not-found is billed at full price. Datacircle's LinkedIn profile run notes exactly that: "a profile not found costs the full price".

ScrapeCreators is not uniformly generous either. The same benchmark says a LinkedIn profile not found costs nothing on its side, but a LinkedIn post not found costs the full price. If your workload is speculative, such as checking whether a list of 50,000 handles exists before you enrich them, empty hits are a real line item on both invoices. Budget for them rather than assuming a failed call is free.

### 2. Cache hits are free on one side only

ScrapeCreators serves cached results free, according to an August 2026 pricing review of both products. For a monitor that re-reads the same 10,000 profiles every day, cache hits push the effective cost well below the $0.99 per 1,000 sticker. Social Fetch's published material does not describe an equivalent free cache tier, so a re-read-heavy workload pays the listed rate each time. `meta.creditsCharged` on every response tells you what a call actually cost, which makes this measurable on the free credits in an afternoon.

### 3. Credits, calls and results are three different units

A vendor at $3.00 per 1,000 calls returning 20 results per call is $0.15 per 1,000 results, a 20x difference created purely by the denominator. Convert every quote to the same unit, and use your own average results per call rather than the vendor's default.

The same applies inside a single plan. Datacircle prices Social Fetch LinkedIn profiles at $8.06 per 1,000 on a $29 Starter plan whose standard rate is $1.61 per 1,000. Since the plan charges most lookups 1 credit, that gap implies LinkedIn profile calls consume roughly five credits each. Multi-credit endpoints like that one can erase a headline rate advantage in a single route, so test the endpoints you will actually run.

## Integration: envelope, MCP and SDK against curl-first REST

Social Fetch returns `{ data, meta }` on every platform, with `meta.creditsCharged` for per-call cost and `meta.requestId` for support tickets. One key and one response shape means the parser you write for TikTok works on LinkedIn. There is a hosted MCP server that installs with one URL in Cursor, VS Code, Windsurf, Claude Code or Claude Desktop, signs in with OAuth and bills the same as REST. `POST /v1/ask` routes a plain-English request to the right endpoint at no routing charge, and the official `@socialfetch/sdk` ships typed methods with `Result`-based error handling for TypeScript teams.

ScrapeCreators is curl-first REST that returns `credits_remaining` alongside per-platform payloads. There is no official TypeScript SDK, so generated clients are your work. For one platform that is a day of mapping. Across five platforms it is five parsers, five sets of edge cases and five things to fix when a payload shifts.

If your roadmap includes an AI agent or an internal tool, the MCP server plus the `ask` route removes a layer of glue code. If you only need raw JSON into a queue, the envelope buys you less.

👉 [Check the Social Fetch API, MCP setup and current plan prices](https://socialfetch.dev/r/cash20)

## When ScrapeCreators is the better buy

Three situations where the answer flips, stated plainly:

- **You are buying volume.** At 500,000 simple 1-credit calls, ScrapeCreators' $497 pack at about $0.99 per 1,000 beats anything on Social Fetch's published ladder. That is a $0.51 per 1,000 gap, and it compounds.
- **You need maximum depth on Instagram or YouTube.** ScrapeCreators' endpoint counts per platform are higher, and it leads the independent benchmark on Instagram profiles, YouTube channels, LinkedIn post details and Facebook posts.
- **You already integrated it.** Migration cost is real engineering time. If your only complaint is a few hundred dollars a month in rate difference, the rewrite may cost more than the gap.

There is also a hybrid that both vendors describe: keep ScrapeCreators for the one niche route it covers better and run Social Fetch for the multi-platform surface. It works, but two billing systems and two sets of status codes means two places to look when a job fails at 2 a.m.

## Pick by workload, not by sticker price

Match your situation to one line:

- **X or LinkedIn, or a surface spanning social plus GitHub, Steam, Hacker News or finance data:** Social Fetch Starter at $29 a month.
- **Under about 5,000 total lookups:** the $14 pack, after burning the 100 free credits on your real endpoints.
- **25,000 to 150,000 credits a month of standard 1-credit calls:** Social Fetch monthly, cheaper per credit than ScrapeCreators at every step in that band.
- **300,000+ simple lookups a month on TikTok, Instagram or YouTube, with repeated targets:** ScrapeCreators' $497 pack, where free cache hits stretch the $0.99 rate further.

Two things to confirm before you enter a card. First, re-check the plan ladder on the pricing page, because Social Fetch changed its Scale pricing between July and November 2026 and the table above will age. Second, run one call against your highest-volume endpoint and read `meta.creditsCharged`. If it comes back above 1 credit, as LinkedIn profile lookups appear to, recalculate your monthly volume at that multiplier before choosing a tier.

👉 [Test your endpoints with Social Fetch's 100 free credits](https://socialfetch.dev/r/cash20)
