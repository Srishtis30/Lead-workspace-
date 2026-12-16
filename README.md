# Fleek Media CRM starter

A browser-based CRM adaptation for Fleek Media, using the existing Northstar app structure and its local-storage model. The app starts with an empty workspace; it does not create example prospects.

## Start it

Open `index.html` in a modern browser. If your browser restricts local storage for files opened directly from disk, serve this folder locally from PowerShell:

```powershell
cd C:\Users\Lenovo\Documents\Codex\2026-11-19\act-as-a-senior-sales-operations\outputs
py -m http.server 8000
```

Then open `http://localhost:8000`. This local server only serves the static app; it does not provide shared storage or a backend.

## Fleek-specific CRM fields

- **Business type:** Education / EdTech, FMCG, Fashion / Lifestyle, E-commerce, Real estate / Interiors, Finance / Fintech, Hotels / Hospitality, Retail / Shops, Food / Restaurants, Technology, Other, and Not yet known.
- **Services requested:** Brand identity and branding, Communication design, Digital marketing, Social media marketing, Performance marketing, SEO, Influencer marketing, Studio and production, and Web and technology.
- **Prospect context:** Company, contact, role, location, business needs, requested services, prospect-stated budget range and currency, source, campaign, contact preference, owner, next action, and due date.

These service labels and business types come from Fleek Media's public homepage and service pages. The budget range is free text: the app does not assume or imply agency pricing.

## Working sales workflow

1. **Capture:** add a lead from Website, Referral, Social media, Outbound prospecting, Campaign, Partner, Event, search, or Other. Name, work email, company, business type, source, and contact preference are required. Use Not yet known if the business type is not clear yet.
2. **Follow up:** assign an owner, record the next action and due date, and log calls, emails, meetings, tasks, or notes against the lead. The Overview places overdue items first.
3. **Qualify:** before setting a lead to Qualified, complete business fit, service fit, need clarity, budget status, decision authority, and timing. Record business needs, at least one requested service, the prospect-stated budget range (or enter Not disclosed), and the qualification reason. A Disqualified lead needs a reason.
4. **Convert and discover:** converting a qualified lead creates or reuses an account and contact, then creates an opportunity at Qualification. The owner, business type, needs, requested services, budget range, location, and contact preference carry into linked records. Use the opportunity's next action to plan discovery.
5. **Propose and close:** progress the opportunity through Discovery, Proposal, Negotiation, Won, or Lost. Add value in the selected reporting currency, expected close, owner, and follow-up. Won and Lost outcomes require a reason.
6. **Review:** dashboard cards show open leads, pipeline value, win rate, and follow-ups due. Other panels show lead-source qualification rate, reached-stage counts and share of captured leads, follow-up completion, stage aging, and win/loss reasons. Account and contact cards show linked opportunities and recent activities.

## Assumptions to confirm

- The existing CRM stages are retained: New, Working, Qualified, Disqualified, and Converted for leads; Qualification, Discovery, Proposal, Negotiation, Won, and Lost for opportunities. Website copy does not describe Fleek's internal sales stages. Working is treated as first-contact / follow-up in this starter.
- Qualification checks use business fit, service fit, stated need, budget status and range, decision authority, and timing. The site describes delivery approach, not a formal sales qualification rubric.
- INR is the default dashboard currency for a new workspace because Fleek lists its address in Ahmedabad, India. If an existing workspace already has opportunity records but no saved currency preference, the prior USD default is retained to avoid silently relabeling those values. Change the reporting currency in Data & setup if the sales team forecasts in another currency. Amount conversion is not performed.
- Industry choices reflect sectors named on Fleek's pages and examples such as furniture and food. The list includes other sectors for flexibility; it does not encode an exclusive ideal-client profile.

## Data model and limits

- **Lead:** source/campaign, prospect and company details, business type, needs, requested services, budget range, contact preference, owner, lifecycle status, qualification dimensions, reason, and next action.
- **Account:** company, business type, location, owner, and notes; may link many contacts and opportunities.
- **Contact:** person, role, contact preference, and account link.
- **Opportunity:** linked account and contact, service scope, budget range, stage history, value, expected close, owner, next action, and win/loss reason.
- **Activity:** type, subject, optional related lead/account/contact/opportunity, owner, due date, completion, notes, and creation time. Account/contact timelines include activities linked to their converted lead and opportunities.

Records remain in one browser profile and device. There is no login, team sync, role-based access control, email/calendar integration, or notification delivery. Dashboard due items are in-app reminders only. Browser local storage is not a secure CRM database; do not enter sensitive personal data. Contact preference is an internal field and does not establish legal consent. Export JSON backups before changing browsers; importing a backup replaces the records in the current browser.

## Source references

- [Fleek Media homepage](https://www.fleek.media/)
- [Branding service page](https://www.fleek.media/service/crafting-brand)
- [Communication design service page](https://www.fleek.media/service/communication-design)
