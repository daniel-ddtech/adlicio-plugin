---
name: adlicio-get-started
description: >-
  Introduce Adlicio, check account plan and research credits, and run a first
  research task. Use when the user has just connected Adlicio, asks what Adlicio
  can do, which Adlicio tools or skills to use, how to start, or asks about
  their Adlicio plan or remaining credits.
---

# Get started with Adlicio

Adlicio collects what customers say in public comments and reviews and returns
it as verbatim quotes with links to the source, for ad angles, hooks, landing
pages and positioning.

1. Call `whoami`. It costs 0 research credits. Tell the user their plan and
   their remaining research credits in one line.
2. Say in two or three sentences what Adlicio can do here: read comments and
   reviews across 35+ platforms, scrape, search, extract JSON from, screenshot,
   map, or crawl public websites and PDFs, check live Whop Trends niche
   revenue, AOV, repeat rate, and growth at 0 credits, search Reddit, YouTube,
   Blind and Hacker News, inspect competitors' Meta, Google, LinkedIn, TikTok,
   Amazon and Reddit ads, research App Store and Google Play niches, run
   competitor teardowns, claim checks and SEO lookups, and track launch
   hypotheses and creative tests in the user's Adlicio brands and Launch Ledger.
3. Ask which product, competitor or market the user wants to understand. Then
   offer one first task that fits:
   - **Launching a new product end to end:** start with
     `adlicio-market-validation`, then `adlicio-red-team-counterevidence`,
     `adlicio-pricing-offer-feasibility`, `adlicio-ad-angles`, and
     `adlicio-claims-and-policy-preflight`, reviewing progress with
     `get_launch_ledger` and, when the user asks to save or track them, saving
     hypotheses and test results with `upsert_hypothesis` and
     `log_creative_test`.
   - **A physical product:** the 1 to 3 star reviews on the product's or a
     competitor's Amazon listing through `scrape_url`, plus `find_amazon_ads`
     and `find_products`.
   - **An app or a game:** `search_apps`, `get_app_keywords`,
     `get_app_competitors`, and App Store, Google Play or Steam reviews through
     `scrape_url`.
   - **Software or a service:** Trustpilot, G2, Capterra, Shopify App Store,
     Chrome Web Store, AppSumo or AlternativeTo reviews through `scrape_url`,
     and Hacker News threads through `search_hackernews`.
   - **A local service:** Angi, Nextdoor, Google Maps or Yelp reviews through
     `scrape_url`, plus `find_local_businesses`.
   - **A problem or a niche:** `research_topic` for what people say on Reddit.
   - **Competitor ads:** `find_competitor_ads` (Meta), `find_google_ads`,
     `find_linkedin_ads`, `find_tiktok_ads`, `find_amazon_ads`, or
     `find_reddit_ads` for a brand or niche.
   - **Full competitor teardown or claim check:** `research_competitor` on a
     domain, or `check_claims` to test a brand's ad and page claims against its
     own reviews.
   - **Any website, docs site, or PDF:** `scrape_web` (or the
     `adlicio-web-scraper` skill) to read 1 to 10 URLs as Markdown (with geo
     targeting and screenshots), search and scrape top pages in one call,
     extract structured JSON, map up to 500 site URLs, or crawl up to 100 pages.
     To keep watching a competitor's pricing, landing, or changelog page for
     meaningful changes, use `add_tracked_source` (`kind: "web_page"`) and
     `check_watched_page` (0 credits to check; 1 credit only when an alert is
     delivered).
   - **Online niche revenue and growth trends:** `get_whop_trends` (0 credits)
     for live revenue, active businesses, AOV, repeat rate, and growth across
     ~1,000 niches and 7 business models.
   - **SEO and paid keywords:** `get_keyword_ideas` (search volume and
     difficulty), `get_ranked_keywords` (organic rankings), `get_paid_keywords`
     (paid search ad keywords), or `get_serp_results`.
   - **Work the user already did:** `list_history` and `search_history`, which
     cost 0 credits.

Each tool's description states its credit cost. Say the cost before any call
that costs more than 1 credit. Some tools need a higher plan. When a tool
returns `upgrade_required`, pass its message on to the user and do not retry.

Quote customers verbatim and keep each source link. Never invent a quote or a
link.
