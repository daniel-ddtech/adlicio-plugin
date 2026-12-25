# Adlicio

Adlicio connects your Adlicio marketing research workspace to Claude. Marketers,
founders, and agencies use it to research customer language across 30+ public
feedback channels, analyze public ad libraries, organize brand research, and
turn verbatim quotes with source links into ad angles and creative briefs.

The same connection also:

- inspects public ads in the Meta Ad Library, Google's Ads Transparency Center,
  and the LinkedIn Ad Library
- pulls video transcripts and landing page copy for creative teardowns
- gets SEO and paid keyword data: keyword ideas, organic rankings, paid search keywords, live search results, and backlinks

This plugin connects Claude to Adlicio's hosted MCP server and adds 10 skills
that guide Claude through common marketing, keyword, and content research
workflows.

## Example prompts

- "Check my Adlicio plan and remaining credits."
- "Analyze the reviews on this product page and group the complaints, with a
  link for each quote."
- "What do people on Reddit say about meal kit subscriptions? Quote them and
  link each thread."
- "Which Google and LinkedIn ads is hubspot.com running?"
- "Get the transcript of this video and list every claim it makes."

## Skills

| Skill | What it does |
| --- | --- |
| `adlicio-get-started` | Checks your plan and credits, explains what Adlicio can do, and suggests a first task |
| `adlicio-customer-research` | Finds what customers say about a product, brand, competitor, or problem, and reports themes with verbatim quotes and source links |
| `adlicio-ad-angles` | Writes ad angles, opening lines, and scripts where every line traces back to a customer quote |
| `adlicio-competitor-ads` | Reviews competitors' Meta, Google, and LinkedIn ads, paid search keywords, video ad scripts, landing pages, full domain teardowns, and claim checks against real reviews |
| `adlicio-seo-keywords` | Researches keyword ideas, monthly search volume, keyword difficulty, organic domain rankings, paid search keywords, live SERPs, and backlinks |
| `adlicio-advertorial` | Plans a Meta advertorial funnel: static image ads and the linked article, grounded in customer quotes and competitor examples |
| `adlicio-forum-answers` | Finds forum threads ranking on Google for your questions and drafts transparent answers |
| `adlicio-video-plan` | For creators: what to film next, based on audience questions on YouTube and Reddit |
| `adlicio-repurpose-video` | For creators: short clips with timestamps, social posts, and community posts from one video's transcript and comments |
| `adlicio-viewer-questions` | For creators: questions, requests, and spam under your own videos, with reply drafts |

The three creator skills use a channel profile (`references/channel-profile.md`
in each skill folder). It ships blank: on the first run the skill infers the
profile from the creator's channel so you can review and keep it.

## Tools

The hosted MCP server provides 60 tools; Claude displays the current catalog
when connected:

- **Customer feedback and reviews:** `scrape_url`, `research_topic`,
  `search_reddit`, `search_youtube`, `search_blind`, `search_hackernews`,
  `find_forum_threads`, `start_deep_scrape`, `get_deep_scrape`,
  `scrape_facebook_group`, `get_extension_job`, `start_instagram_followers`,
  `get_instagram_followers`
- **Ads, creators, and video:** `find_competitor_ads`, `find_google_ads`,
  `find_linkedin_ads`, `find_competitor_brands`, `find_tv_ads`,
  `get_ad_transcript`, `get_video_transcript`, `find_scroll_stoppers`,
  `find_creators`, `find_video_mentions`
- **Competitors and SEO:** `research_competitor`, `inspect_landing_page`,
  `check_claims`, `share_claim_check`, `get_keyword_ideas`,
  `get_ranked_keywords`, `get_paid_keywords`, `get_serp_results`,
  `get_backlinks`
- **Products, people, and places:** `find_products`, `find_early_products`,
  `find_local_businesses`, `get_linkedin_profile`
- **Travel prices:** `search_flights`, `search_car_rentals`, `search_stays`,
  `compare_stay_prices`
- **Brands and reports:** `create_brand`, `start_brand_research`,
  `get_brand_research`, `start_voc_report`, `get_voc_report`, `get_audience`,
  `save_script`, `save_evidence`
- **Listening and Radar:** `add_tracked_source`, `update_tracked_source`,
  `remove_tracked_source`, `list_tracked_sources`, `create_radar`,
  `update_radar`, `check_radar`, `list_radar_posts`, `set_radar_post_status`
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
| Starter | $49/mo | 250 | 30+ customer feedback sources, finder tools, and YouTube search |
| Growth | $99/mo | 600 | Adds ad libraries, top-performing intros, creators, multi-platform video transcripts, landing page reads, SEO tools, and travel prices |
| Scale | $199/mo | 1,200 (3 seats) | Adds top niche advertisers and TV ads |

A free account includes a Reddit preview (3 Reddit comment pulls total, 3 Reddit
searches per day, and 5 Instagram comment pulls per week) plus one free run of
most paid tools. Each tool states its credit cost in its description, and every
charged result shows your remaining balance.

## Support and license

- Support: team@tryadlicio.com
- License: MIT for this plugin package (see [LICENSE](LICENSE)). Use of the
  hosted Adlicio service is governed by Adlicio's terms of service and privacy
  policy listed in this plugin's metadata.
