# Connections

Brandlio MCP connects **20+ platforms** to your AI assistant. Each integration is authorized from your Brandlio dashboard — most via OAuth, a few via API key or a platform token. Connect only what you use.

Every connection ships an **auth‑check tool** (e.g. `check_meta_auth`) so the assistant can confirm the link is live before pulling data. If a platform isn't connected, the assistant will tell you and point you to the dashboard.

- [Advertising](#advertising)
- [Analytics & Search](#analytics--search)
- [E‑commerce & product feeds](#e-commerce--product-feeds)
- [Payments](#payments)
- [Google Workspace & content](#google-workspace--content)
- [Brandlio workspace](#brandlio-workspace-built-in)

For the exact tool names behind each capability, see the [tool reference](tools.md).

---

## Advertising

### Google Ads
The deepest integration. Full read and write.
- **Read:** campaign / keyword / search‑term performance, auction insights, bidding‑strategy, device, geo, and hour‑of‑day reports; list campaigns, ad groups, ads, keywords, negatives, assets, PMax asset groups, and invoices; recommendations; run raw **GAQL** queries; keyword ideas, forecasts, and historical metrics.
- **Write:** create/update campaigns, ad groups, responsive search ads, PMax campaigns/asset groups/listing groups, Demand Gen campaigns/ad groups/ads (image, video, carousel); manage keywords, negatives, bids, and final URLs; geo/language targeting; sitelinks, callouts, structured snippets and extension status; custom audiences; apply/dismiss recommendations; low‑level `execute_google_ads_mutate`.
- **Auth:** OAuth.

### Microsoft Advertising (Bing)
- **Read:** account list, campaign performance.
- **Write:** create/update campaigns and ad groups, responsive search ads, keywords; enable/pause campaigns, ad groups, ads, and keywords; upload ad media.
- **Auth:** OAuth.

### Meta (Facebook & Instagram)
- **Read:** ad accounts, campaign performance, top creatives.
- **Write:** create/update campaigns, ad sets, ad creatives, and ads; enable/pause at every level; upload ad images.
- **Auth:** OAuth.

### Amazon Ads
Sponsored Products, Sponsored Brands, and Sponsored Display.
- **Read:** campaign / keyword / search‑term / placement performance, recommendations, anomaly detection, report status; list advertising profiles.
- **Write:** create/update SP, SB, and SD campaigns, ad groups, and ads; add/update keywords and negatives; product targets and negative targets; upload creative assets; enable/pause campaigns and ads.
- **Auth:** OAuth.

### TikTok Ads
- **Read:** advertisers, campaign performance.
- **Write:** create/update campaigns and ad groups, create ads; enable/pause campaigns, ad groups, and ads.
- **Auth:** OAuth.

### LinkedIn Ads
- **Read:** ad accounts, campaign performance.
- **Write:** create campaign groups, campaigns, creatives, and image ads; enable/pause at every level; upload ad images.
- **Auth:** OAuth.

### Pinterest Ads
- **Read:** ad accounts, campaign and ad‑group listings, campaign performance.
- **Write:** create/update campaigns and ad groups; enable/pause campaigns, ad groups, and ads.
- **Auth:** OAuth.

### Snapchat Ads
- **Read:** ad accounts, campaign and ad‑squad listings, campaign performance.
- **Write:** create/update campaigns and ad squads; enable/pause campaigns, ad squads, and ads.
- **Auth:** OAuth.

### Reddit Ads
- **Read:** ad accounts, campaign / ad‑group / ad listings, campaign and ad‑group performance.
- **Write:** create/update campaigns, ad groups, and ads; enable/pause campaigns and ads.
- **Auth:** OAuth.

---

## Analytics & Search

### Google Analytics 4 (GA4)
- **Read:** traffic overview, top pages, acquisition report.
- **Auth:** OAuth.

### Google Search Console
- **Read:** search performance, top queries, top pages (impressions, clicks, CTR, average position).
- **Auth:** OAuth.

---

## E‑commerce & product feeds

### Shopify
- **Read:** sales overview, top products, inventory summary, orders, customers.
- **Auth:** OAuth.

### WooCommerce
- **Read:** sales overview, top products, inventory summary, orders, customers.
- **Auth:** API credentials.

### Amazon Seller Central (SP‑API)
- **Read:** sales & traffic, orders, search‑query performance; list sellers.
- **Auth:** OAuth (Selling Partner API).

### Google Merchant Center
- **Read:** product overview, product issues, feed/account health; list merchant centers.
- **Write:** optimize products and deploy feed optimizations.
- **Auth:** OAuth.

---

## Payments

### Stripe
- **Read:** revenue overview, top products, payment overview.
- **Auth:** OAuth / API key.

---

## Google Workspace & content

### YouTube (Data + Analytics)
- **Read:** channel details, video list, video stats, channel analytics, top videos.
- **Auth:** OAuth.

### Google Business Profile
- **Read:** accounts, locations, reviews.
- **Auth:** OAuth.

### Google Drive
- **Read:** search files, file metadata, recent files.
- **Write:** create files and folders, rename/move, copy, trash.
- **Auth:** OAuth.

### Google Sheets
- **Read:** cell values, spreadsheet metadata.
- **Write:** update values, append rows, clear values, create spreadsheets.
- **Auth:** OAuth.

### Google Calendar
- **Read:** list calendars and events.
- **Auth:** OAuth.

### Google Tag Manager
- **Read:** containers, tags, triggers.
- **Auth:** OAuth.

### Google BigQuery
- **Read:** list datasets and tables, run queries.
- **Auth:** OAuth.

---

## Brandlio workspace (built‑in)

No external connection needed — these are native to your Brandlio account.

- **Brands:** list brands, brand details, and a full brand **manifest**.
- **Brand memory:** preferences, actions, outcomes, and learned patterns per brand — so answers respect your thresholds and history.
- **Account:** profile, credit balance, and credit transactions.
- **Skills:** browse and run [playbooks](skills.md).

---

## A note on OAuth scopes

Brandlio requests the minimum scopes needed for the capabilities above. Several Google products (Ads, GA4, Search Console, Merchant Center, YouTube, Drive, Sheets, Calendar, Tag Manager, BigQuery, Business Profile) are authorized under Google OAuth; connect the Google account that has access to each property. You can revoke access at any time from the platform's own security settings and from your Brandlio dashboard.
