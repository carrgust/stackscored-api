# StackScored API

**Free SaaS pricing data, verified daily from vendor websites.**

Track real pricing for 42 SaaS products across 8 categories. Every price is scraped directly from vendor pages using US-based servers every 24 hours.

## Quick Start

```bash
# Get all pricing data
curl https://stackscored.com/api/pricing/all.json
```

## What You Get

| Category | Products | Example |
|---|---|---|
| Web Hosting | Hostinger, SiteGround, Bluehost, InterServer | $1.99-$17.99/mo |
| Email Marketing | Brevo, AWeber, ActiveCampaign | $0-$499/mo |
| Accounting | Xero, Zoho Books, QuickBooks, FreshBooks | $12-$235/mo |
| HR & Payroll | Deel, Gusto, Buddy Punch | $0-$599/mo |
| Password Managers | 1Password, LastPass | $2.99-$7.99/mo |
| CRM Software | Freshsales, HubSpot, Pipedrive | $0-$1,200/mo |
| PM Tools | Asana, Monday, ClickUp | $0-$24.99/mo |
| Video Conferencing | Zoom, Google Meet, Webex | $0-$21.99/mo |

## Key Features

- **Daily verification** — prices checked every 24 hours from US servers
- **Renewal price exposure** — shows both intro AND renewal pricing
- **Change detection** — tracks when vendors modify prices
- **No signup required** — fully open API
- **AI-friendly** — includes `llms.txt` and OpenAPI spec

## Endpoints

| Endpoint | Description |
|---|---|
| [`/api/pricing/all.json`](https://stackscored.com/api/pricing/all.json) | All pricing data |
| [`/llms.txt`](https://stackscored.com/llms.txt) | AI/LLM context file |
| [`/.well-known/ai-plugin.json`](https://stackscored.com/.well-known/ai-plugin.json) | OpenAPI plugin spec |
| [`/sitemap-index.xml`](https://stackscored.com/sitemap-index.xml) | Full sitemap |

## Why?

SaaS comparison sites show sponsored rankings. StackScored shows **verified daily prices** with no paid placements.

Example: SiteGround advertises $2.99/mo but renews at $17.99/mo — a **502% increase**. We expose that.

## Built With

- [Astro](https://astro.build/) — zero JS by default
- [Cloudflare Pages](https://pages.cloudflare.com/) — edge deployment
- [Playwright](https://playwright.dev/) — headless scraping
- Claude API — fallback for JS-heavy pricing pages

## Links

- 🌐 **Website:** [stackscored.com](https://stackscored.com)
- 📊 **Compare products:** [stackscored.com/pricing/web-hosting/](https://stackscored.com/pricing/web-hosting/)
- 🔍 **Cheapest options:** [stackscored.com/pricing/web-hosting/cheapest/](https://stackscored.com/pricing/web-hosting/cheapest/)

## License

Data is free for personal and non-commercial use. For commercial use, please contact us.

---

*Tracked with ❤️ by [StackScored](https://stackscored.com)*
