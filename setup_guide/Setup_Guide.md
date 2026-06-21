# 🚀 Automated Sales OS: Relay.app Team Setup Guide

Welcome to the Automated Sales OS (Relay.app Agency Edition)! This guide will walk you through exactly how to set up your team workspace in Relay.app, configure your Monday.com board, map the scraping integrations, and launch human-in-the-loop approvals.

---

## Step 1: Set Up Your CRM (Monday.com)

Monday.com is the heart of your operating system. It’s where all your leads, contacts, and statuses will be securely managed.

1. **Create an Account:** If you don't have one yet, sign up here: [Create Monday.com Account]([PENDING: Please provide your Monday.com Affiliate Link])
2. **Build the Board:** Inside Monday.com, create a new Board. You MUST create the following columns exactly as named so the automation connects properly:
   - `Lead Status` (Status column type)
   - `LinkedIn URL` (Link column type)
   - `Scraped Email` (Email column type)
   - `Website` (Link column type)
   - `Contact Phone` (Phone column type)
   - `AI Pitch` (Long Text column type)
   - `Source` (Dropdown or Status column type)
3. **Get Your Credentials:** Click your profile icon, go to **Developers > My Access Tokens**, and generate an API Token. You will need this for Step 2.

---

## Step 2: Configure Relay.app Workspace & Team Roles

Relay.app is built for team collaboration. It lets you automate tasks while keeping a "human-in-the-loop" for critical checks (like approving outbound emails).

1. **Create a Workspace:** Sign up for your workspace: [Create Relay.app Account](https://relay.app/)
2. **Invite Teammates:** Go to **Settings > Team** and invite the representatives who will review leads.
3. **Clone the Playbook:** Click the shared playbook link provided in your Notion Control Center to clone the pre-built outreach template.

---

## Step 3: Connect and Map Your monday.com CRM

1. **Authorize Monday.com:** In your Relay workspace, navigate to **Connections**, select Monday.com, and paste your API access token.
2. **Configure Triggers:** Connect your incoming webhook (from Apify or your landing page) as the starting trigger in Relay.
3. **Map the Fields:**
   - Under the Monday.com card inside the playbook, select your **Moorish Dev Leads** board.
   - Map each incoming webhook key (e.g. Website, Scraped Email, LinkedIn Profile) to the corresponding Monday column.

---

## Step 4: Configure Human-in-the-Loop Approvals

Relay allows you to halt a playbook run until a team member checks a box or clicks a button.

1. Locate the **Approval Block** inside your cloned playbook.
2. Set the owner to your sales reps or yourself.
3. Define the outcomes:
   - **Approve Lead:** Relay updates the Monday.com `Lead Status` to `Enriched` and automatically fires your outbound email sequence.
   - **Reject Lead:** Relay updates the Monday.com `Lead Status` to `Dead / Unqualified` and halts the run.

---

## Step 5: Launch Your Scrapers (Apify)

1. **Access the Scraper:** Go to the official Google Maps Local Business Scraper here: [Apify Maps Scraper](https://apify.com/moorish-dev/google-maps-local-business-scraper?fpr=4zc7bw)
2. **Attach the Webhook:** Scroll to the **Integrations** tab in Apify, click **Add Webhook**, and paste your Relay.app webhook URL. Set event to **Run succeeded**.
3. **Start Scraping!** Click **Save & Start**. Leads will start flowing through Relay, requesting teammate approvals before updating Monday.com!

---

## 📚 Video Walkthrough & Support
🎥 **[Watch the 2-Minute Setup Video]([PENDING: Loom Setup Video Link])**

---

> ⚖️ **FTC Affiliate Disclosure:** This guide contains affiliate links to the software tools required to run this operating system (Monday.com, Relay.app, and Apify). If you sign up using these links, I earn a small commission at zero extra cost to you. This helps support the development of this OS!
