# Skills (playbooks)

Skills are pre‑built, multi‑step workflows Brandlio hands to your AI assistant as ready‑to‑run instructions. Instead of prompting the model step by step, you invoke a skill and it executes the whole routine using the Brandlio tools — then delivers the finished output.

Skills are exposed two ways so they work in every client:

- As native **MCP prompts** — surface as slash commands in clients that support prompts (e.g. Cursor, Claude Code).
- As **tools** — the primitive that connector clients (claude.ai, Claude Desktop, ChatGPT) support. Each skill is callable directly, and two catalog tools let the assistant browse and run them:
  - **`list_skills`** — lists every available skill with its name, description, and arguments.
  - **`run_skill`** — runs a skill by name with its arguments.

You don't need to memorize any of this — just ask in plain language ("run the Amazon weekly report for Acme Coffee") and the assistant picks the right skill.

---

## Available skills

### Amazon weekly report
**`generate_amazon_weekly_report`**

Produces a polished last‑7‑days Amazon Ads performance report for a brand: headline KPIs, top campaigns, top keywords, wasted spend, and recommended actions.

> _"Run the Amazon weekly report for Acme Coffee."_

### Amazon SP: optimize from recommendations
**`amazon_sp_optimize_from_recommendations`**

Audits a brand's Amazon **Sponsored Products** using recommendations and search‑term data, then applies safe optimizations — pausing wasteful keywords, adding negatives, adjusting budgets — **after you confirm**.

> _"Optimize my Sponsored Products for Acme Coffee based on recommendations."_

### Google Ads: add negatives from search terms
**`google_ads_negatives_from_search_terms`**

Audits a Google Ads account's search terms, identifies wasteful queries, and adds them as negative keywords — **after confirming with you**.

> _"Find wasteful search terms in my Google Ads and add negatives."_

### Google Ads: RSA rewrite
**`google_ads_rsa_rewrite`**

Reviews an ad group's responsive search ads, drafts stronger headlines and descriptions grounded in performance and brand voice, and creates a new RSA (**paused**) after your approval.

> _"Rewrite the RSAs in my Brand ad group."_

### Ad account performance analyzer
**`ad_account_performance_analyzer`**

Diagnoses *why* ad performance moved — sales, CTR, clicks, conversions, ROAS, ACOS — across any connected ad platform (Google Ads, Amazon Ads, Meta, Microsoft, TikTok, LinkedIn, and more).

> _"Why did my sales drop last week?"_

---

## How invocation works

1. The assistant (or you) calls **`list_skills`** to see what's available and each skill's arguments.
2. It calls **`run_skill`** with the exact `skill_name` and an `args` object — for example:
   ```json
   {
     "skill_name": "generate_amazon_weekly_report",
     "args": { "brand_name": "Acme Coffee" }
   }
   ```
3. Brandlio returns the crafted instructions; the assistant executes them with the Brandlio tools and hands you the finished report or set of changes.

Write‑oriented skills always **confirm with you** before applying changes, and destructive‑looking actions (new RSAs, budget changes) are created **paused** or staged for review where appropriate.
