# LinkedIn Job Monitor — Automated with n8n

An automated workflow built with n8n that monitors LinkedIn daily for new job postings matching target roles across Europe, the UK and the Middle East, and delivers a formatted email digest of new opportunities every morning.

## What it does

Runs every day at 9am, scrapes LinkedIn for relevant job postings published in the last 24 hours, filters out roles outside the target regions and any jobs already seen in previous runs, then sends a clean HTML email summary of new matches directly to my inbox.

## Target roles
- Deployment Strategist
- Technical Account Manager

## Regions covered
- United Kingdom (England, Scotland, Wales, Northern Ireland and major cities)
- Europe (EU member states and major European cities)
- Middle East (UAE, Saudi Arabia, Qatar, Kuwait, Bahrain, Oman, Jordan, Lebanon, Israel, Egypt, Turkey)

## Workflow architecture

The workflow is made up of 6 nodes running in sequence:

| Step | Node | What it does |
|------|------|--------------|
| 1 | **Daily Schedule** | Triggers the workflow every day at 09:00 |
| 2 | **Fetch LinkedIn Jobs via Apify** | Sends POST requests to the Apify LinkedIn Jobs Scraper API, querying for target roles across Europe and the Middle East, filtered to the last 24 hours |
| 3 | **Filter by Location** | Runs a JavaScript filter to match job locations against a comprehensive list of target countries and cities |
| 4 | **Filter New Jobs** | Deduplicates results using persistent workflow static data - tracks up to 1,000 previously seen job URLs to avoid repeat alerts |
| 5 | **Build Email Content** | Constructs a formatted HTML email table with job title (linked), company, location and posted time |
| 6 | **Send Job Alert Email** | Delivers the digest via Gmail OAuth2 with a dynamic subject line showing the number of new roles found |

## Tools and integrations used
- **n8n** - workflow orchestration
- **Apify** - LinkedIn Jobs Scraper (crawlworks actor) via HTTP Request node with Bearer Auth
- **Gmail** - email delivery via OAuth2
- **n8n Code nodes** - custom JavaScript for location filtering and deduplication logic

## Key technical decisions
- Used Apify rather than direct LinkedIn scraping to ensure reliability and compliance
- Deduplication handled via `$getWorkflowStaticData` to persist seen job URLs across daily runs without needing an external database
- Location filtering applied client-side in JavaScript after scraping, covering both country names and major city names to catch varied LinkedIn location formats
- Email built as HTML for readability, with LinkedIn job URLs embedded directly in the job title
