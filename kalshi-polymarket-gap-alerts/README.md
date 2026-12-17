# Kalshi vs Polymarket odds gap alerts (n8n template)

Get a Slack alert and a Google Sheets row when the same question is priced differently on Kalshi and Polymarket. For prediction-market traders and researchers who watch both venues.

![Workflow](workflow.png)

## How it works
1. Every hour, the Apify [Kalshi & Polymarket Scraper](https://apify.com/clearstream/kalshi-polymarket-scraper) pulls live YES prices for markets that match your search on both venues and pairs up the same question across them.
2. **Score matched pairs** works out the price gap and the edge of buying YES on one venue and NO on the other, then takes off your fee buffer. Pairs with low match confidence, low volume or close times far apart are dropped.
3. **Skip gaps already alerted** stops repeats: a gap alerts again only on a new day or after it widens by your step.
4. New gaps go to Google Sheets and to Slack as one message. If the scrape fails, a warning goes to Slack instead.

## Setup
1. Install Apify's verified community node **@apify/n8n-nodes-apify** (tested with 0.10.0 on n8n 2.50.12). Self-hosted: **Settings > Community Nodes**. n8n Cloud: search "Apify" on the canvas (verified community nodes must be turned on in the Cloud Admin Panel). Guide: https://docs.apify.com/platform/integrations/n8n
2. Import [workflow.json](workflow.json).
3. Add credentials: Apify API key, Google Sheets, Slack.
4. Fill in every field in **Set alert settings**: your search, thresholds, Google Sheet ID, tab name and Slack channel ID.

The scraper bills per market returned; prices are on its [Store page](https://apify.com/clearstream/kalshi-polymarket-scraper). A run returns at most 2 x maxMarketsPerVenue markets.

Matching is by title, so similar questions can settle differently. Check both venues' rules before trading. This is not financial advice.
