# AUS Energy Rebates — website

The solar rebate eligibility checker. One static page, no build step, hosted on Netlify.

- `index.html` — the page: countdown banner (days to 1 January), the 8-step form, thank-you screen
- `img/` — logo and favicons
- `netlify.toml` — Netlify settings (publish the repo root, no build)

## Where leads go
The form posts to the Thomas Group CRM: `https://thomas-group-crm.netlify.app/api/rebate-lead`
(set as `LEAD_URL` near the bottom of `index.html`). Leads appear in the CRM under
**AUS Energy Rebates → Leads**, get the instant text, and an email alert is sent.

Ad tracking: any `utm_*`, `marketing_*`, `fbclid` or `gclid` on the link is saved with the lead.

## Deploy on Netlify
Add new site → Import from Git → GitHub → `AUS-ENERGY-REBATES`. Build command: empty. Publish directory: `.`

Then in the **CRM's** Netlify site, set `REBATES_SITE_ORIGINS` to this site's address
(e.g. `https://aus-energy-rebates.netlify.app`) so only this site can post leads.

## Before going live
- Privacy Policy is at `/privacy` — put your contact email in place of `info@ausenergyrebates.com.au`
- Disclaimer at `/disclaimer`, Terms at `/terms`
- Only keep "Join 500,000+ Australians…" if it's true
- Meta Pixel `4608619032787929` (dataset "AUS Energy Rebates Pixel"): PageView on every page, `AER_Step` per question.
  Once the CRM accepts a lead, the visitor is sent to one of two thank-you pages:
  - `/thank-you` (`thank-you.html`): bill $450+ a quarter (homeowners; the form only asks for the quarterly bill). Fires `Lead`, once, only straight after a real submit (not on refresh or a direct visit).
  - `/thanks` (`thanks.html`): everyone else. PageView only, no `Lead`, so Meta doesn't optimise towards them.
  Both pages look the same to the visitor. Every lead still goes to the CRM.
