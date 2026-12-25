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
   reviews across 30+ platforms, search Reddit, YouTube, Blind and Hacker News,
   inspect competitors' Meta, Google and LinkedIn ads, run competitor teardowns,
   claim checks and SEO lookups, and keep results in the user's Adlicio history
   and brands.
3. Ask which product, competitor or market the user wants to understand. Then
   offer one first task that fits:
   - **A physical product:** the 1 to 3 star reviews on the product's or a
     competitor's Amazon listing, through `scrape_url`.
   - **An app or a game:** App Store, Google Play or Steam reviews, through
     `scrape_url`.
   - **Software or a service:** Trustpilot or G2 reviews through `scrape_url`,
     and Hacker News threads through `search_hackernews`.
   - **A problem or a niche:** `research_topic` for what people say on Reddit.
   - **Competitor ads:** `find_competitor_ads` (Meta), `find_google_ads`, or
     `find_linkedin_ads` for a brand or niche.
   - **Full competitor teardown or claim check:** `research_competitor` on a
     domain, or `check_claims` to test a brand's ad and page claims against its
     own reviews.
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
