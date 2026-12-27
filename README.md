# Adlicio

Adlicio connects your Adlicio marketing research workspace to Claude. Marketers,
founders, and agencies use it to research customer language across 35+ public
feedback channels, validate new product launches, analyze public ad libraries,
organize brand research and launch hypotheses, and turn verbatim quotes with
source links into compliant ad angles and creative briefs.

The same connection also:

- reads public web pages, documentation sites, and PDFs as clean Markdown, maps up to 500 site URLs, crawls up to 100 pages, and monitors watched competitor pages for price, headline, or copy changes with email and Slack alerts
- inspects public ads across Meta Ad Library, Google Ads Transparency Center,
  LinkedIn Ad Library, TikTok Ads, Amazon Sponsored Products, and Reddit Ads
- researches Apple App Store and Google Play niches, keywords, and rivals
- pulls video transcripts and landing page copy for creative teardowns
- gets SEO and paid keyword data: keyword ideas, organic rankings, paid search keywords, live search results, and backlinks
- persists launch hypotheses, counterevidence links, and creative test metrics
  in each brand's Launch Ledger

This plugin connects Claude to Adlicio's hosted MCP server and adds 15 skills
that guide Claude through product launch validation, red-teaming, pricing,
compliance pre-flight, ad angles, SEO, web reading, and content research
workflows.

## Example prompts

- "Check my Adlicio plan and remaining credits."
- "Analyze the reviews on this product page and group the complaints, with a
  link for each quote."
- "What do people on Reddit say about meal kit subscriptions? Quote them and
  link each thread."
- "Which Google and LinkedIn ads is HubSpot running?"
- "Get the transcript of this video and list every claim it makes."
- "Map the documentation on this site and read the top 5 pricing and API pages as Markdown."

## Skills

| Skill | What it does |
| --- | --- |
| `adlicio-get-started` | Checks your plan and credits, explains what Adlicio can do, and suggests a first task |
| `adlicio-market-validation` | Validates a new product or market across physical goods, software, apps, digital offers, and local services, scoring evidence sufficiency and outputting a GO, NARROW, TEST-FIRST, or KILL verdict |
| `adlicio-red-team-counterevidence` | Searches for disconfirming buyer language, audits sampling and survivorship biases, runs a premortem, and maps the five launch risk types |
| `adlicio-pricing-offer-feasibility` | Maps status-quo and direct alternatives, structures offer packaging, designs willingness-to-pay tests, and checks unit economics and allowable CAC |
| `adlicio-claims-and-policy-preflight` | Screens draft hooks, scripts, UGC briefs, and landing pages for claim substantiation, disclosures, and ad policy risk with compliant rewrites |
| `adlicio-customer-research` | Finds what customers say about a product, brand, competitor, or problem, and reports themes with verbatim quotes and source links |
| `adlicio-ad-angles` | Writes ad angles, opening lines, and scripts where every line traces back to a customer quote, ranked with kill conditions and compliance handoff |
| `adlicio-competitor-ads` | Reviews competitors' Meta, Google, LinkedIn, TikTok, Amazon, and Reddit ads, paid search keywords, video ad scripts, landing pages, full domain teardowns, and claim checks against real reviews |
| `adlicio-seo-keywords` | Researches keyword ideas, monthly search volume, keyword difficulty, organic domain rankings, paid search keywords, live SERPs, and backlinks |
| `adlicio-web-scraper` | Reads public web pages, documentation sites, or PDFs as clean Markdown (with geo targeting and screenshots), searches and scrapes top results, extracts structured JSON, maps up to 500 site URLs, crawls up to 100 pages with `scrape_web`, and watches competitor pages for price or copy changes with `add_tracked_source` (`web_page`) and `check_watched_page` |
| `adlicio-advertorial` | Plans a Meta advertorial funnel: static image ads and the linked article, grounded in customer quotes and competitor examples |
| `adlicio-forum-answers` | Finds forum threads ranking on Google for your questions and drafts transparent answers |
| `adlicio-video-plan` | For creators: what to film next, based on audience questions on YouTube and Reddit |
| `adlicio-repurpose-video` | For creators: short clips with timestamps, social posts, and community posts from one video's transcript and comments |
| `adlicio-viewer-questions` | For creators: questions, requests, and spam under your own videos, with reply drafts |

The three creator skills use a channel profile (`references/channel-profile.md`
in each skill folder). It ships blank: on the first run the skill infers the
profile from the creator's channel so you can review and keep it.

## Tools

The hosted MCP server provides 73 tools; Claude displays the current catalog
when connected:

- **Web reading, search, extraction, mapping, crawling, and market trends:**
  `scrape_web` (read 1 to 10 public pages or PDFs as Markdown with geo
  targeting and screenshots, search and scrape top pages, extract structured
  JSON, map up to 500 site URLs, or crawl up to 100 pages), `get_whop_trends`
  (live Whop niche revenue, active businesses, AOV, repeat rate, and growth at
  0 credits)
- **Customer feedback and reviews:** `scrape_url`, `research_topic`,
  `search_reddit`, `search_youtube`, `search_blind`, `search_hackernews`,
  `find_forum_threads`, `start_deep_scrape`, `get_deep_scrape`,
  `scrape_facebook_group`, `get_extension_job`, `start_instagram_followers`,
  `get_instagram_followers`
- **Ads, creators, and video:** `find_competitor_ads`, `find_google_ads`,
  `find_linkedin_ads`, `find_tiktok_ads`, `find_amazon_ads`,
  `find_reddit_ads`, `find_competitor_brands`, `find_tv_ads`,
  `get_ad_transcript`, `get_video_transcript`, `find_scroll_stoppers`,
  `find_creators`, `find_video_mentions`
- **App store intelligence:** `search_apps`, `get_app_keywords`,
  `get_app_competitors`
- **Competitors and SEO:** `research_competitor`, `inspect_landing_page`,
  `check_claims`, `share_claim_check`, `get_keyword_ideas`,
  `get_ranked_keywords`, `get_paid_keywords`, `get_serp_results`,
  `get_backlinks`
- **Products, people, and places:** `find_products`, `find_early_products`,
  `find_local_businesses`, `get_linkedin_profile`
- **Travel prices:** `search_flights`, `search_car_rentals`, `search_stays`,
  `compare_stay_prices`
- **Brands, Launch Ledger, and reports:** `create_brand`,
  `start_brand_research`, `get_brand_research`, `start_voc_report`,
  `get_voc_report`, `get_audience`, `save_script`, `save_evidence`,
  `upsert_hypothesis`, `log_creative_test`, `get_launch_ledger`
- **Listening and Radar:** `add_tracked_source` (comments, reviews, competitor
  Meta ads via `meta_ads`, or competitor web pages via `web_page`),
  `update_tracked_source`, `remove_tracked_source`, `list_tracked_sources`,
  `check_watched_page`, `create_radar`, `update_radar`, `check_radar`,
  `list_radar_posts`, `set_radar_post_status`
- **History and account:** `list_history`, `get_history_item`,
  `search_history`, `whoami`

## Data handling

- **Local footprint:** Nothing runs on your machine. The plugin contains only
  Markdown skills, manifest metadata, and the plugin icon.
- **Data sent:** Only the tool inputs Claude passes (such as a keyword, page
  URL, or saved quotes) are sent to Adlicio's hosted MCP server with your
  OAuth sign-in token. Your full conversation is not sent.
- **Sign-in:** Browser OAuth sign-in to your Adlicio account (with optional
  Google sign-in).
- **Data stored:** Results are saved to your Adlicio research history so you can
  reuse them later. Workspace tools can create brands, save scripts or evidence,
  track sources, run Radars, or start background jobs inside your Adlicio
  account. One workspace tool (`remove_tracked_source`) removes a scheduled
  listening source you created while keeping already-collected history intact;
  no tool deletes external data or posts to third-party sites.

## Plans and credits

The plugin is free (MIT license). Tools run on your Adlicio account and use
research credits.

| Plan | Price | Research credits per month | Highlights |
| --- | --- | --- | --- |
| Starter | $49/mo | 250 | 35+ customer feedback sources, web scraping/search/extraction/crawling (`scrape_web`), watched page change monitoring (`check_watched_page`, 0 credits to check; 1 credit only when an alert is delivered), Whop Trends (`get_whop_trends`, 0 credits), finder tools, and YouTube search |
| Growth | $99/mo | 600 | Adds ad libraries, top-performing intros, creators, multi-platform video transcripts, landing page reads, SEO tools, and travel prices |
| Scale | $199/mo | 1,200 (3 seats) | Adds top niche advertisers and TV ads |

A free account includes a Reddit preview (3 Reddit comment pulls total, 3 Reddit
searches per day, and 5 Instagram comment pulls per week) plus one free run of
most paid tools. Each tool states its credit cost in its description, and every
charged result shows your remaining balance.

## Support and license

- Support: available via the support link listed in this plugin's directory metadata.
- License: MIT for this plugin package (see the LICENSE file). Use of the
  hosted Adlicio service is governed by Adlicio's terms of service and privacy
  policy listed in this plugin's metadata.
