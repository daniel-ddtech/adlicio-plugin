# Adlicio (Official Claude Plugin & MCP Server)

Voice-of-customer research, competitor ad intelligence, and creative brief workspace for Claude, Claude Code, Cowork, Cursor, Codex, Copilot, Kimi, and Grok.

Collect public customer feedback and reviews from Reddit, YouTube, TikTok, Instagram, Facebook, X, LinkedIn, Amazon, Trustpilot, G2, Google Maps, the app stores, and forums as verbatim quotes with source links across 35+ platforms.

The same connection also:

- scrapes any public web page, documentation site, or PDF into clean Markdown (with geo country targeting and rendered screenshots), searches and scrapes top web pages in one call, extracts structured JSON, maps up to 500 site URLs, crawls up to 100 pages, and monitors watched competitor pages for price, headline, or copy changes with email and Slack alerts
- reads live Whop Trends market data (gross revenue, active/new businesses, AOV, repeat rate, median revenue, and period-over-period growth across ~1,000 niches and 7 business models at 0 credits)
- inspects competitor ads in the Meta Ad Library, Google Ads Transparency Center, LinkedIn Ad Library, TikTok Ads, Amazon Sponsored Products, and Reddit Ads
- pulls transcripts from YouTube, TikTok, Instagram, and LinkedIn videos
- retrieves SEO keyword volumes, organic rankings, paid search keywords, live SERP results, domain backlinks, and App Store / Google Play intelligence
- tracks falsifiable launch hypotheses and creative test outcomes in each brand's Launch Ledger

This plugin connects your AI assistant to [Adlicio](https://tryadlicio.com)'s hosted MCP server and adds 15 structured marketing, launch-validation, keyword, web-reading, and research skills.

- **Official Claude Directory Plugin (1-click install):** [Install Adlicio in Claude](https://claude.ai/plugins/id/60be59b3-fd58-4997-9057-65212e6bab1d%40anthropic-plugin-directory?via=directory)
- **Plugin overview & prompts:** <https://tryadlicio.com/claude-plugin>
- **Hosted MCP endpoint:** `https://mcp.tryadlicio.com/mcp`

## Install

### Claude (Claude.ai, Desktop, Cowork, and Claude Code)

1. Open the [official Adlicio plugin in the Claude Directory](https://claude.ai/plugins/id/60be59b3-fd58-4997-9057-65212e6bab1d%40anthropic-plugin-directory?via=directory) and select **Add** (installs the bundled `adlicio` MCP connector plus all 15 skills).
2. Open the plugin from [your plugins](https://claude.ai/customize/plugins/yours) and connect **Adlicio** under **Connectors**. Sign in to your Adlicio account via OAuth in the window that opens. On Team and Enterprise plans, an Owner adds the connector for the organization first, and each member connects their own Adlicio account.
3. Describe the task in plain words, or type `/` and pick an Adlicio skill.

On Claude Free (custom connector): open the [prefilled Adlicio connector link](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Adlicio&connectorUrl=https%3A%2F%2Fmcp.tryadlicio.com%2Fmcp), click **Continue**, **Add**, and **Connect**.

To add the plugin from this repository instead, select **Add > Add marketplace** on the plugins page, enter `daniel-ddtech/adlicio-plugin`, then add Adlicio from it.

### Claude Code

A plugin you added on claude.ai loads in Claude Code the next time you start a
session signed in to the same account. In a session that is already running,
use `/reload-plugins`.

To install it from this repository:

```bash
/plugin marketplace add daniel-ddtech/adlicio-plugin
/plugin install adlicio@adlicio
```

Then run `/mcp`, select the Adlicio server and sign in. Skills run as
`/adlicio:<skill-name>`, for example `/adlicio:adlicio-get-started`.

The server alone, without the skills:

```bash
claude mcp add --transport http adlicio https://mcp.tryadlicio.com/mcp
```

### Kimi (Kimi Code and Kimi Work)

In **Kimi Code**, install directly from this repository and reload:

```bash
/plugins install https://github.com/daniel-ddtech/adlicio-plugin
/reload
```

Then run `/mcp` (or ask Kimi to use Adlicio) and complete the Adlicio OAuth sign-in in your browser. Skills run as `/skill:adlicio:<skill-name>`, for example `/skill:adlicio:adlicio-get-started`.

In **Kimi Work**, type `/` → **Plugin Builder** and import `https://github.com/daniel-ddtech/adlicio-plugin`, then install **Adlicio** from **Plugins → Personal**.

### Other apps

The server speaks streamable HTTP and signs you in with OAuth 2.1 and dynamic
client registration, so there is no API key to paste. An app that supports
remote MCP servers with OAuth can use this config:

```json
{
  "mcpServers": {
    "adlicio": {
      "type": "http",
      "url": "https://mcp.tryadlicio.com/mcp"
    }
  }
}
```

Steps for other apps, such as ChatGPT, Perplexity and Cursor, start at
<https://tryadlicio.com/mcp>.

## Try it

- "Check my Adlicio plan and credits."
- "Scrape the reviews on this Amazon listing and group the complaints, with a
  link for each quote: <URL>"
- "What do people on Reddit say about meal kit subscriptions? Quote them and
  link each thread."
- "Which Google and LinkedIn ads is hubspot.com running?"
- "Get the transcript of this TikTok and list every claim it makes: <URL>"
- "Map the docs on <URL> and scrape the top 5 pricing and API pages as Markdown."

## Skills

| Skill | What it does |
| --- | --- |
| `adlicio-get-started` | Checks your plan and credits, says what Adlicio can do, and suggests a first task |
| `adlicio-market-validation` | Validates a new product idea across any vertical (DTC, SaaS, mobile apps, digital, local) with Demand, Alternatives, and Willingness-to-Pay scoring, real buying signals vs polite interest, and Launch Ledger hypotheses |
| `adlicio-red-team-counterevidence` | Actively hunts for counterevidence, churn reasons, graveyard competitors, and fatal assumptions before you spend budget |
| `adlicio-pricing-offer-feasibility` | Benchmarks competitor pricing tiers, IAPs, guarantees, bundles, and delivery friction against real customer price objections |
| `adlicio-claims-and-policy-preflight` | Audits ad scripts, hooks, and landing pages for FTC/FDA/platform policy risk and attaches verified proof before spending on media |
| `adlicio-customer-research` | Finds what customers say about a product, brand, competitor or problem, and reports the themes with verbatim quotes and links |
| `adlicio-ad-angles` | Writes ad angles, hooks and scripts in which every line traces back to a customer quote, and logs tests into the Launch Ledger |
| `adlicio-competitor-ads` | Reads competitors' Meta, Google, LinkedIn, TikTok, Amazon, and Reddit ads, paid search keywords, video ad scripts, landing pages, domain teardowns, and claim checks |
| `adlicio-seo-keywords` | Researches keyword ideas, monthly search volume, keyword difficulty, organic domain rankings, paid search keywords, live SERPs, and backlinks |
| `adlicio-web-scraper` | Reads public web pages, docs sites, or PDFs as Markdown (with geo targeting and screenshots), searches and scrapes top results, extracts structured JSON, maps up to 500 site URLs, and crawls up to 100 pages with `scrape_web` |
| `adlicio-advertorial` | Plans a Meta advertorial funnel: static image ads and the article they link to, built from customer quotes and the advertorials competitors run |
| `adlicio-forum-answers` | Finds forum threads that rank on Google for your questions and drafts honest answers that disclose your product |
| `adlicio-video-plan` | For creators: what to film next, from what the audience asks on YouTube and Reddit, for one video or a week |
| `adlicio-repurpose-video` | For creators: Shorts with timestamps, X posts and community posts from one video's transcript and comments |
| `adlicio-viewer-questions` | For creators: the questions, requests and scam comments under your own videos, with reply drafts |

The three creator skills read a channel profile, `references/channel-profile.md`
in each skill's folder. It ships blank: on the first run the skill works out the
profile from the creator's channel and shows it, so the creator can keep it.

## Tools

The server exposes Adlicio's full MCP tool catalog. Claude shows the current list when you connect.

- **Web scraping, search and market trends:** `scrape_web` (scrape 1 to 10
  public pages or PDFs to Markdown with geo targeting and screenshots, search
  and scrape top pages, extract structured JSON, map up to 500 site URLs, or
  crawl up to 100 pages), `get_whop_trends` (live Whop niche revenue, business
  counts, AOV, repeat rate, and growth at 0 credits)
- **Comments and reviews:** `scrape_url`, `research_topic`, `search_reddit`,
  `search_youtube`, `search_blind`, `search_hackernews`, `find_forum_threads`,
  `start_deep_scrape`, `get_deep_scrape`, `scrape_facebook_group`,
  `get_extension_job`, `start_instagram_followers`, `get_instagram_followers`
- **Ads, creators and video:** `find_competitor_ads`, `find_google_ads`,
  `find_linkedin_ads`, `find_tiktok_ads`, `find_amazon_ads`,
  `find_reddit_ads`, `find_competitor_brands`, `find_tv_ads`,
  `get_ad_transcript`, `get_video_transcript`, `find_scroll_stoppers`,
  `find_creators`, `find_video_mentions`
- **Competitors and SEO:** `research_competitor`, `inspect_landing_page`,
  `check_claims`, `share_claim_check`, `get_keyword_ideas`,
  `get_ranked_keywords`, `get_paid_keywords`, `get_serp_results`,
  `get_backlinks`, `search_apps`, `get_app_keywords`, `get_app_competitors`
- **Products, people and places:** `find_products`, `find_early_products`,
  `find_local_businesses`, `get_linkedin_profile`
- **Travel prices:** `search_flights`, `search_car_rentals`, `search_stays`,
  `compare_stay_prices`
- **Brands, reports and Launch Ledger:** `create_brand`,
  `start_brand_research`, `get_brand_research`, `start_voc_report`,
  `get_voc_report`, `get_audience`, `save_script`, `save_evidence`,
  `upsert_hypothesis`, `log_creative_test`, `get_launch_ledger`
- **Listening and Radar:** `add_tracked_source` (comments, reviews, competitor Meta ads via `meta_ads`, or competitor web pages via `web_page`), `update_tracked_source`,
  `remove_tracked_source`, `list_tracked_sources`, `check_watched_page`,
  `create_radar`, `update_radar`, `check_radar`, `list_radar_posts`,
  `set_radar_post_status`
- **History and account:** `list_history`, `get_history_item`,
  `search_history`, `whoami`

`scrape_url` reads Amazon, Trustpilot, G2, Capterra, AlternativeTo, Shopify
App Store, AppSumo, Chrome Web Store, Angi, Nextdoor, Etsy, Walmart, eBay,
Sephora, Ulta, AliExpress, TripAdvisor, Better Business Bureau, Yelp, Google
Maps, Reviews.io, Shopify product pages with Yotpo, Loox, Judge.me, Ryviu,
LAI, or Okendo reviews, the Apple App Store, Google Play, Steam, YouTube,
TikTok, Instagram, public Facebook posts, public LinkedIn posts, X, Reddit
threads and profiles, Hacker News, Product Hunt, Quora, Stack Exchange, Blind,
forum threads (Discourse, XenForo, vBulletin, phpBB, Invision), Disqus
comments and Notion pages.

## What this plugin runs, sends and fetches

- **Runs:** nothing on your machine. The package is Markdown, JSON and two PNG
  images: no local executable, hooks, commands, agents or install scripts.
  Claude reads `.claude-plugin/plugin.json`, `.mcp.json` and `skills/`. The
  root `plugin.json`, `mcp.json` and `kimi.plugin.json` and the `.codex-plugin`,
  `.cursor-plugin`, `.github/plugin` and `.grok-plugin` folders describe the
  same plugin for other hosts, and `.claude-plugin/marketplace.json` lets
  claude.ai and Claude Code add it from this repository.
- **Sends:** the tool arguments Claude passes (for example a keyword, a page
  URL, or the quotes `save_evidence` keeps) to `https://mcp.tryadlicio.com/mcp`,
  with your Adlicio sign-in token. It does not send your conversation.
- **Sign-in:** a browser OAuth sign-in to your Adlicio account at
  `tryadlicio.com`, with Google sign-in if you choose it.
- **Fetches:** the results of each tool call from the Adlicio server. The
  hosted service retrieves the public pages you ask for, and may use
  collection providers to do so. Results can include the names, usernames and
  public profile details of the people who posted the text. Facebook group
  collection runs through the Adlicio Chrome extension in your own browser,
  with your own access to the group. Instagram follower exports run there too
  when the extension is connected, and on Adlicio's servers otherwise.
- **Stores:** results go to your Adlicio history. Tools that create brands,
  save scripts or evidence, track sources, run Radars or start background jobs
  change your Adlicio workspace. `share_claim_check` can make a public,
  read-only page of one claim check, or switch it off. No tool deletes data or
  posts to the sites it reads.

## What it costs

The plugin is free (MIT license). The tools run on your Adlicio account and
use research credits.

| Plan | Price | Research credits a month | What it opens |
| --- | --- | --- | --- |
| Starter | $49 a month | 250 | The 35+ comment and review sources, general web scraping/mapping/crawling (`scrape_web`), the finder tools and YouTube search |
| Growth | $99 a month | 600 | Adds the ad tools, hooks, creators, video transcripts beyond YouTube, landing page reads, SEO tools and travel prices |
| Scale | $199 a month | 1,200, with 3 seats | Adds the top advertisers in a niche and TV ads |

A free account gets a Reddit preview (3 Reddit comment pulls in total, 3 Reddit
searches a day and 5 Instagram comment pulls a week) and one free run of most
paid tools.

Each tool states its price in its description, and every charged result shows
the credits left. Some examples:

- **0 credits:** `whoami`, reading your history, `get_whop_trends`,
  `check_watched_page` (0 credits to check; 1 credit only when a meaningful
  change delivers an email or Slack alert), `search_youtube`,
  `search_hackernews`, and `scrape_url` on YouTube, the App Store, Google Play,
  Steam and Hacker News
- **1 credit:** `scrape_url` on Reddit, Trustpilot, G2, Instagram, TikTok,
  Facebook, LinkedIn or X; `scrape_web` per 10 scraped, searched, extracted, or
  crawled pages or per site map (crawls hold upfront for `max_pages` and refund
  unused blocks; ordinary same-day `scrape`/`map` repeats and `crawl_status`
  polling cost 0 credits); each delivered `search_reddit` search; each
  `find_competitor_ads` search; each delivered video transcript
- **`research_topic`:** 1 credit per 5 Reddit threads delivered on paid plans
- **Larger jobs:** `start_voc_report` 4 credits, `start_brand_research` 6,
  `research_competitor` 10

## Links

- Guide (connect, prompts, costs): <https://tryadlicio.com/mcp/guide>
- Help: <https://tryadlicio.com/help> or team@tryadlicio.com
- Privacy policy: <https://tryadlicio.com/privacy>
- Terms: <https://tryadlicio.com/terms>
- Website: <https://tryadlicio.com>
- Setup for other apps: <https://tryadlicio.com/mcp>
- CLI: <https://github.com/daniel-ddtech/commentscraper-cli> (npm package
  `commentscraper`)
- MCP Registry entry: `com.tryadlicio/adlicio`
- Glama connector: <https://glama.ai/mcp/connectors/com.tryadlicio/adlicio>

## License

MIT for this plugin package. See [LICENSE](LICENSE). Use of the hosted Adlicio
service is governed by Adlicio's [terms](https://tryadlicio.com/terms).
