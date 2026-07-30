# Tool reference

Brandlio MCP exposes **250+ tools** across 20+ platforms. This page catalogs them by platform.

> [!NOTE]
> In your MCP client, every tool name is prefixed with **`brandlio_`** — e.g. the `get_campaign_performance` tool below appears as `brandlio_get_campaign_performance`. The prefix is omitted in the tables for readability.
>
> You rarely need tool names directly — just ask in plain language and the assistant picks the right tool. Two helpers make discovery easy: **`search_tools`** (find a tool by intent) and **`get_tool_schema`** (inspect a tool's arguments).

Most read tools accept a **date range** (presets like `LAST_7_DAYS` or exact `start_date`/`end_date`) and a **brand** or account identifier so the assistant can fan out across the right accounts.

## Contents

**Advertising:** [Google Ads](#google-ads) · [Amazon Ads](#amazon-ads) · [Meta](#meta) · [Microsoft Advertising](#microsoft-advertising) · [TikTok](#tiktok-ads) · [LinkedIn](#linkedin-ads) · [Pinterest](#pinterest-ads) · [Snapchat](#snapchat-ads) · [Reddit](#reddit-ads)
**Analytics & Search:** [GA4](#google-analytics-4-ga4) · [Search Console](#google-search-console)
**Commerce & feeds:** [Amazon Seller Central](#amazon-seller-central) · [Merchant Center](#google-merchant-center) · [Shopify](#shopify) · [WooCommerce](#woocommerce) · [Stripe](#stripe)
**Google Workspace:** [YouTube](#youtube) · [Business Profile](#google-business-profile) · [Drive](#google-drive) · [Sheets](#google-sheets) · [Calendar](#google-calendar) · [Tag Manager](#google-tag-manager) · [BigQuery](#google-bigquery)
**Platform:** [Brand & workspace](#brand--workspace) · [Skills & utility](#skills--utility)

---

## Google Ads

### Read & reporting
| Tool | Description |
|---|---|
| `check_auth_status` | Check the Google Ads connection status. |
| `list_accessible_accounts` | List accessible Google Ads accounts. |
| `get_campaign_performance` | Campaign performance metrics. |
| `get_keyword_performance` | Keyword performance metrics. |
| `get_search_term_report` | Search‑term level performance. |
| `run_gaql_query` | Run a raw GAQL query against the account. |
| `query_google_ads_api_docs` | Query the Google Ads API reference. |
| `get_recommendations` | Account recommendations. |
| `get_google_ads_recommendations` | Detailed recommendations report. |
| `detect_anomalies` | Detect performance anomalies. |
| `generate_keyword_ideas` | Keyword ideas for expansion. |
| `generate_keyword_forecast` | Forecast metrics for keywords. |
| `get_keyword_historical_metrics` | Historical search volume & metrics. |
| `get_google_ads_auction_insights` | Auction insights / competitor overlap. |
| `get_google_ads_bidding_strategy_report` | Bidding strategy performance. |
| `get_google_ads_device_performance` | Performance by device. |
| `get_google_ads_geo_performance` | Performance by location. |
| `get_google_ads_hour_of_day_performance` | Performance by hour of day. |
| `list_google_ads_campaigns` | List campaigns. |
| `list_google_ads_ad_groups` | List ad groups. |
| `list_google_ads_ads` | List ads. |
| `list_google_ads_keywords` | List keywords. |
| `list_google_ads_negative_keywords` | List negative keywords. |
| `list_google_ads_assets` | List assets. |
| `list_google_ads_pmax_asset_groups` | List Performance Max asset groups. |
| `list_google_ads_invoices` | List account invoices. |

### Write & management
| Tool | Description |
|---|---|
| `create_google_ads_campaign` / `update_google_ads_campaign` | Create / update a campaign. |
| `create_google_ads_ad_group` / `update_google_ads_ad_group` | Create / update an ad group. |
| `create_google_ads_responsive_search_ad` | Create a responsive search ad. |
| `update_google_ads_video_ad_text` | Update video ad text. |
| `create_google_ads_pmax_campaign` | Create a Performance Max campaign. |
| `create_google_ads_pmax_asset_group` / `update_google_ads_pmax_asset_group` | Manage PMax asset groups. |
| `create_google_ads_pmax_listing_group` | Create a PMax listing group. |
| `create_google_ads_demand_gen_campaign` | Create a Demand Gen campaign. |
| `create_google_ads_demand_gen_ad_group` | Create a Demand Gen ad group. |
| `create_google_ads_demand_gen_ad` | Create a Demand Gen ad. |
| `create_google_ads_demand_gen_video_ad` | Create a Demand Gen video ad. |
| `create_google_ads_demand_gen_carousel_ad` | Create a Demand Gen carousel ad. |
| `add_google_ads_keywords` / `remove_google_ads_keywords` | Add / remove keywords. |
| `update_google_ads_keyword_bid` | Update a keyword bid. |
| `update_google_ads_keyword_final_url` | Update a keyword's final URL. |
| `add_google_ads_negative_keywords` / `remove_google_ads_negative_keywords` | Manage negative keywords. |
| `create_google_ads_custom_audience` | Create a custom audience. |
| `attach_google_ads_audience_to_campaign` | Attach an audience to a campaign. |
| `create_google_ads_sitelink` | Create a sitelink extension. |
| `create_google_ads_callouts` | Create callout extensions. |
| `create_google_ads_structured_snippet` | Create a structured snippet. |
| `set_google_ads_extension_status` | Enable/disable an extension. |
| `set_google_ads_geo_targeting` | Set geo targeting. |
| `set_google_ads_language_targeting` | Set language targeting. |
| `upload_google_ads_asset` | Upload an image/asset. |
| `apply_google_ads_recommendation` / `dismiss_google_ads_recommendation` | Apply / dismiss a recommendation. |
| `enable_google_ads_campaign` / `pause_google_ads_campaign` | Enable / pause a campaign. |
| `enable_google_ads_ad` / `pause_google_ads_ad` | Enable / pause an ad. |
| `enable_google_ads_keyword` / `pause_google_ads_keyword` | Enable / pause a keyword. |
| `execute_google_ads_mutate` | Low‑level mutate for advanced operations. |

---

## Amazon Ads

### Read & reporting
| Tool | Description |
|---|---|
| `check_amazon_auth_status` | Check the Amazon Ads connection status. |
| `list_amazon_profiles` | List advertising profiles. |
| `get_amazon_campaign_performance` | Campaign performance. |
| `get_amazon_keyword_performance` | Keyword performance. |
| `get_amazon_placement_performance` | Placement performance. |
| `get_amazon_search_term_performance` | Search‑term performance. |
| `get_amazon_recommendations` | Optimization recommendations. |
| `detect_amazon_anomalies` | Detect performance anomalies. |
| `get_amazon_report_status` | Check the status of an async report. |

### Write & management
| Tool | Description |
|---|---|
| `create_amazon_campaign` / `update_amazon_campaign` | Sponsored Products campaign. |
| `create_amazon_ad_group` / `update_amazon_ad_group` | Ad group. |
| `add_amazon_keywords` / `update_amazon_keyword` | Keywords. |
| `add_amazon_negative_keywords` | Ad‑group negative keywords. |
| `add_amazon_campaign_negative_keywords` | Campaign negative keywords. |
| `create_amazon_product_ad` / `update_amazon_product_ad` | Product ads. |
| `add_amazon_product_targets` / `update_amazon_target` | Product targeting. |
| `add_amazon_negative_product_targets` | Negative product targets. |
| `create_amazon_sb_campaign` / `update_amazon_sb_campaign` | Sponsored Brands campaign. |
| `create_amazon_sb_ad_group` / `create_amazon_sb_ad` | Sponsored Brands ad group / ad. |
| `create_amazon_sd_campaign` / `update_amazon_sd_campaign` | Sponsored Display campaign. |
| `upload_amazon_creative_asset` | Upload a creative asset. |
| `enable_amazon_campaign` / `pause_amazon_campaign` | Enable / pause SP campaign. |
| `enable_amazon_sb_campaign` / `pause_amazon_sb_campaign` | Enable / pause SB campaign. |
| `enable_amazon_sb_ad` / `pause_amazon_sb_ad` | Enable / pause SB ad. |
| `enable_amazon_sd_campaign` / `pause_amazon_sd_campaign` | Enable / pause SD campaign. |

---

## Amazon Seller Central
_Selling Partner API (SP‑API)._

| Tool | Description |
|---|---|
| `list_amazon_sellers` | List connected seller accounts. |
| `get_amazon_sales_and_traffic` | Sales & traffic report. |
| `get_amazon_orders` | Orders. |
| `get_amazon_search_query_performance` | Brand Analytics search‑query performance. |

---

## Meta
_Facebook & Instagram Ads._

| Tool | Description |
|---|---|
| `check_meta_auth` | Check the Meta connection status. |
| `get_meta_ad_accounts` | List ad accounts. |
| `get_meta_campaign_performance` | Campaign performance. |
| `get_meta_top_creatives` | Top‑performing creatives. |
| `create_meta_campaign` / `update_meta_campaign` | Campaign. |
| `create_meta_ad_set` / `update_meta_ad_set` | Ad set. |
| `create_meta_ad_creative` | Ad creative. |
| `create_meta_ad` | Ad. |
| `upload_meta_ad_image` | Upload an ad image. |
| `enable_meta_campaign` / `pause_meta_campaign` | Enable / pause campaign. |
| `enable_meta_ad_set` / `pause_meta_ad_set` | Enable / pause ad set. |
| `enable_meta_ad` / `pause_meta_ad` | Enable / pause ad. |

---

## Microsoft Advertising
_Bing._

| Tool | Description |
|---|---|
| `check_microsoft_ads_auth` | Check the Microsoft Ads connection status. |
| `get_microsoft_accounts` | List accounts. |
| `get_microsoft_campaign_performance` | Campaign performance. |
| `create_microsoft_campaign` / `update_microsoft_campaign` | Campaign. |
| `create_microsoft_ad_group` / `update_microsoft_ad_group` | Ad group. |
| `create_microsoft_responsive_search_ad` | Responsive search ad. |
| `add_microsoft_keywords` | Keywords. |
| `upload_microsoft_ad_media` | Upload ad media. |
| `enable_microsoft_campaign` / `pause_microsoft_campaign` | Enable / pause campaign. |
| `enable_microsoft_ad_group` / `pause_microsoft_ad_group` | Enable / pause ad group. |
| `enable_microsoft_ad` / `pause_microsoft_ad` | Enable / pause ad. |
| `enable_microsoft_keyword` / `pause_microsoft_keyword` | Enable / pause keyword. |

---

## TikTok Ads

| Tool | Description |
|---|---|
| `check_tiktok_auth` | Check the TikTok connection status. |
| `get_tiktok_advertisers` | List advertisers. |
| `get_tiktok_campaign_performance` | Campaign performance. |
| `create_tiktok_campaign` / `update_tiktok_campaign` | Campaign. |
| `create_tiktok_ad_group` / `update_tiktok_ad_group` | Ad group. |
| `create_tiktok_ad` | Ad. |
| `enable_tiktok_campaign` / `pause_tiktok_campaign` | Enable / pause campaign. |
| `enable_tiktok_ad_group` / `pause_tiktok_ad_group` | Enable / pause ad group. |
| `enable_tiktok_ad` / `pause_tiktok_ad` | Enable / pause ad. |

---

## LinkedIn Ads

| Tool | Description |
|---|---|
| `check_linkedin_auth` | Check the LinkedIn connection status. |
| `get_linkedin_ad_accounts` | List ad accounts. |
| `get_linkedin_campaign_performance` | Campaign performance. |
| `create_linkedin_campaign_group` / `update_linkedin_campaign_group` | Campaign group. |
| `create_linkedin_campaign` / `update_linkedin_campaign` | Campaign. |
| `create_linkedin_creative` | Creative. |
| `create_linkedin_image_ad` | Image ad. |
| `upload_linkedin_ad_image` | Upload an ad image. |
| `enable_linkedin_campaign` / `pause_linkedin_campaign` | Enable / pause campaign. |
| `enable_linkedin_campaign_group` / `pause_linkedin_campaign_group` | Enable / pause campaign group. |
| `enable_linkedin_creative` / `pause_linkedin_creative` | Enable / pause creative. |

---

## Pinterest Ads

| Tool | Description |
|---|---|
| `check_pinterest_auth` | Check the Pinterest connection status. |
| `get_pinterest_ad_accounts` | List ad accounts. |
| `list_pinterest_campaigns` | List campaigns. |
| `list_pinterest_ad_groups` | List ad groups. |
| `get_pinterest_campaign_performance` | Campaign performance. |
| `create_pinterest_campaign` / `update_pinterest_campaign` | Campaign. |
| `create_pinterest_ad_group` / `update_pinterest_ad_group` | Ad group. |
| `enable_pinterest_campaign` / `pause_pinterest_campaign` | Enable / pause campaign. |
| `enable_pinterest_ad_group` / `pause_pinterest_ad_group` | Enable / pause ad group. |
| `enable_pinterest_ad` / `pause_pinterest_ad` | Enable / pause ad. |

---

## Snapchat Ads

| Tool | Description |
|---|---|
| `check_snapchat_auth` | Check the Snapchat connection status. |
| `get_snapchat_ad_accounts` | List ad accounts. |
| `list_snapchat_campaigns` | List campaigns. |
| `list_snapchat_ad_squads` | List ad squads. |
| `get_snapchat_campaign_performance` | Campaign performance. |
| `create_snapchat_campaign` / `update_snapchat_campaign` | Campaign. |
| `create_snapchat_ad_squad` / `update_snapchat_ad_squad` | Ad squad. |
| `enable_snapchat_campaign` / `pause_snapchat_campaign` | Enable / pause campaign. |
| `enable_snapchat_ad_squad` / `pause_snapchat_ad_squad` | Enable / pause ad squad. |
| `enable_snapchat_ad` / `pause_snapchat_ad` | Enable / pause ad. |

---

## Reddit Ads

| Tool | Description |
|---|---|
| `check_reddit_auth` | Check the Reddit connection status. |
| `get_reddit_ad_accounts` | List ad accounts. |
| `list_reddit_campaigns` | List campaigns. |
| `list_reddit_ad_groups` | List ad groups. |
| `list_reddit_ads` | List ads. |
| `get_reddit_campaign_performance` | Campaign performance. |
| `get_reddit_ad_group_performance` | Ad‑group performance. |
| `create_reddit_campaign` / `update_reddit_campaign` | Campaign. |
| `create_reddit_ad_group` / `update_reddit_ad_group` | Ad group. |
| `create_reddit_ad` / `update_reddit_ad` | Ad. |
| `enable_reddit_campaign` / `pause_reddit_campaign` | Enable / pause campaign. |
| `enable_reddit_ad` / `pause_reddit_ad` | Enable / pause ad. |

---

## Google Analytics 4 (GA4)

| Tool | Description |
|---|---|
| `check_ga4_auth` | Check the GA4 connection status. |
| `get_traffic_overview` | Sessions, users, and engagement overview. |
| `get_top_pages` | Top pages by traffic. |
| `get_acquisition_report` | Acquisition by channel/source. |

---

## Google Search Console

| Tool | Description |
|---|---|
| `check_gsc_auth` | Check the Search Console connection status. |
| `get_search_performance` | Impressions, clicks, CTR, average position. |
| `get_top_queries` | Top search queries. |
| `get_top_pages_gsc` | Top pages by search performance. |

---

## Google Merchant Center

| Tool | Description |
|---|---|
| `check_gmc_auth` | Check the Merchant Center connection status. |
| `list_merchant_centers` | List merchant center accounts. |
| `get_product_overview` | Product / feed overview. |
| `get_product_issues` | Product disapprovals and issues. |
| `optimize_gmc_products` | Generate product feed optimizations. |
| `deploy_gmc_optimizations` | Deploy approved optimizations. |

---

## Shopify

| Tool | Description |
|---|---|
| `check_shopify_auth` | Check the Shopify connection status. |
| `get_sales_overview` | Sales overview. |
| `get_top_products` | Top products by revenue. |
| `get_inventory_summary` | Inventory summary. |
| `get_shopify_orders` | Orders. |
| `get_shopify_customers` | Customers. |

---

## WooCommerce

| Tool | Description |
|---|---|
| `check_woocommerce_auth` | Check the WooCommerce connection status. |
| `get_woocommerce_sales_overview` | Sales overview. |
| `get_woocommerce_top_products` | Top products. |
| `get_woocommerce_inventory_summary` | Inventory summary. |
| `get_woocommerce_orders` | Orders. |
| `get_woocommerce_customers` | Customers. |

---

## Stripe

| Tool | Description |
|---|---|
| `check_stripe_auth` | Check the Stripe connection status. |
| `get_revenue_overview` | Revenue overview. |
| `get_top_stripe_products` | Top products by revenue. |
| `get_payment_overview` | Payments / charges overview. |

---

## YouTube

| Tool | Description |
|---|---|
| `get_youtube_channel` | Channel details. |
| `list_youtube_videos` | List videos. |
| `get_youtube_video_stats` | Video statistics. |
| `get_youtube_channel_analytics` | Channel analytics (views, watch time, subscribers). |
| `get_top_youtube_videos` | Top videos by performance. |

---

## Google Business Profile

| Tool | Description |
|---|---|
| `list_gmb_accounts` | List Business Profile accounts. |
| `list_gmb_locations` | List locations. |
| `list_gmb_reviews` | List reviews. |

---

## Google Drive

| Tool | Description |
|---|---|
| `search_drive_files` | Search files. |
| `get_drive_file_metadata` | File metadata. |
| `list_recent_drive_files` | Recent files. |
| `create_drive_file` | Create a file. |
| `create_drive_folder` | Create a folder. |
| `rename_or_move_drive_file` | Rename or move a file. |
| `copy_drive_file` | Copy a file. |
| `trash_drive_file` | Move a file to trash. |

---

## Google Sheets

| Tool | Description |
|---|---|
| `get_sheet_values` | Read cell values. |
| `get_spreadsheet_metadata` | Spreadsheet metadata. |
| `update_sheet_values` | Update cell values. |
| `append_sheet_rows` | Append rows. |
| `clear_sheet_values` | Clear a range. |
| `create_spreadsheet` | Create a new spreadsheet. |

---

## Google Calendar

| Tool | Description |
|---|---|
| `list_calendars` | List calendars. |
| `list_calendar_events` | List events. |

---

## Google Tag Manager

| Tool | Description |
|---|---|
| `list_gtm_containers` | List containers. |
| `list_gtm_tags` | List tags. |
| `list_gtm_triggers` | List triggers. |

---

## Google BigQuery

| Tool | Description |
|---|---|
| `list_bigquery_datasets` | List datasets. |
| `list_bigquery_tables` | List tables. |
| `run_bigquery_query` | Run a SQL query. |

---

## Brand & workspace
_Native to your Brandlio account — no external connection required._

| Tool | Description |
|---|---|
| `list_brands` | List brands in your workspace. |
| `get_brand` | Brand details. |
| `get_brand_manifest` | Full brand manifest. |
| `get_brand_preferences` | Brand preferences and thresholds. |
| `get_brand_actions` | Recorded actions for a brand. |
| `get_brand_outcomes` | Recorded outcomes for a brand. |
| `get_brand_patterns` | Learned patterns for a brand. |
| `get_console_profile` | Your account profile. |
| `get_credit_balance` | Current credit balance. |
| `list_credit_transactions` | Credit transaction history. |

---

## Skills & utility

| Tool | Description |
|---|---|
| `list_skills` | List available skills (playbooks). |
| `run_skill` | Run a skill by name. |
| `generate_amazon_weekly_report` | Skill: Amazon weekly performance report. |
| `amazon_sp_optimize_from_recommendations` | Skill: optimize Amazon Sponsored Products. |
| `google_ads_negatives_from_search_terms` | Skill: add negatives from search terms. |
| `google_ads_rsa_rewrite` | Skill: rewrite responsive search ads. |
| `ad_account_performance_analyzer` | Skill: diagnose ad performance changes across platforms. |
| `search_tools` | Find a Brandlio tool by intent. |
| `get_tool_schema` | Inspect a tool's input schema. |
| `submit_feedback` | Send feedback to the Brandlio team. |

---

_This catalog reflects the current tool set and grows over time. In any client you can call `list_skills` and `search_tools` to see what's available live._
