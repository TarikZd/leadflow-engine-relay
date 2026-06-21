# 👑 The LeadFlow Engine: Master Strategy

This document serves as the single source of truth for the project.

## 🎯 The Core Concept: "The Trojan Horse"
The overall business model relies on selling Notion templates as "Trojan Horses" to deliver high-ticket affiliate links (Monday.com) and recurring usage/consulting fees.

- **The Storefront:** Notion Templates (Marketplace).
- **The Engine:** Custom Apify Scraper (Pay-Per-Result).
- **The Core Value:** Monday.com CRM (Affiliate Commissions).
- **The Upsell:** n8n, Make.com, or Relay.app Automations.

---

## 💼 The 3 Product Bundles & Pricing Strategy

To prevent SEO cannibalization and target specific buyer personas, we have 3 distinct Notion listings:

### 1. Bundle A: The "Self-Hosted" OS (n8n)
* **Target:** Tech-savvy users wanting to avoid monthly SaaS fees, or overwhelmed users who need DFY setups.
* **Price:** **$49**
* **The Pitch:** "Save thousands on Zapier fees. Run an unlimited automated sales machine on your own server."
* **Income Stream:** High-ticket consulting upsell ($299 - $499) when they realize setting up a VPS/Docker is hard. Hostinger VPS affiliate links.

### 2. Bundle B: The "No-Code" OS (Make.com)
* **Target:** Solo founders, freelancers, beginners.
* **Price:** **$149**
* **The Pitch:** "Plug-and-play visual automation. 5 minutes to launch your lead machine."
* **Income Stream:** High volume template sales + Make.com 20% recurring affiliate commissions.

### 3. Bundle C: The "Collaborative Team" OS (Relay.app)
* **Target:** Agencies, Marketing Teams, B2B Sales.
* **Price:** **$249**
* **The Pitch:** "The only AI sales engine built for teams. Human-in-the-loop approval before any email is sent."
* **Income Stream:** Premium template sales + lucrative Relay.app team affiliate links + custom Agency Playbook builds.

---

## 📁 Workspace Architecture

* `LeadFlow_Engine_n8n/` - Contains the n8n JSON, Notion template copy, and n8n setup guide.
* `LeadFlow_Engine_Make/` - Contains the Make JSON, Notion template copy, and Make setup guide.
* `LeadFlow_Engine_Relay/` - Contains the Relay Playbook link, Notion template copy, and Relay setup guide.
* `LeadFlow_Engine_*/marketing/` - Contains the distinct marketplace listings, demo videos, and LinkedIn copy.
* `docs/` - Contains this strategy file and Affiliate Link Rules.

---

## 🚀 Execution Roadmap

1. **Phase 1: The Engine** -> (COMPLETE) Scrapers pushed to Apify.
2. **Phase 2: CRM & Templates** -> Map Monday.com schema, build Notion Dashboards.
3. **Phase 3: Automation Logic** -> Export the JSON blueprints linking Apify -> Make/n8n/Relay -> Monday.com.
4. **Phase 4: Launch** -> Record Loom videos, post on Notion Marketplace.
