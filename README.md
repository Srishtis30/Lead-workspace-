# Fleek Media CRM

A personal-use CRM prototype for Fleek Media. It keeps the core workflow focused on **Leads, Accounts, and Activities**. Contacts and Opportunities are not separate modules. A prospect's name, role, email, and phone stay with the Lead; a qualified Lead can be linked to a company Account. Activities can be logged against a Lead or Account.

## Run this prototype

Open `index.html` in a modern browser. If the browser restricts local storage for files opened from disk, serve this folder locally:

```powershell
cd C:\Users\Lenovo\Documents\Codex\2026-11-19\act-as-a-senior-sales-operations\outputs
py -m http.server 8000
```

Then open `http://localhost:8000`. This only previews the static prototype. Records stay in the current browser profile and are not synced or protected by login.

## Sales workflow

1. **Capture a lead:** store the prospect's name and contact details, company, business type, role, location, needs, requested Fleek services, stated budget range, source, campaign, contact preference, owner, and next follow-up.
2. **Qualify:** before moving a lead to Qualified, complete business fit, service fit, need, budget, authority, timing, requested service, prospect-stated budget range (or `Not disclosed`), and qualification reason. Disqualified leads need a reason.
3. **Link the company:** use the link action on a Qualified lead to create or reuse an Account with the matching company name. The Lead remains the record for the individual prospect; the Account is the company profile.
4. **Follow up:** use Activities to record a call, email, meeting, task, or note against a Lead or Account. Due dates appear on the Overview. The prototype shows reminders in the app only.
5. **Review:** Overview summarizes open leads, qualification, conversion, source performance, overdue follow-ups, activity completion, and lead age by status.

## Fleek-specific choices

- Services: Brand identity and branding, Communication design, Digital marketing, Social media marketing, Performance marketing, SEO, Influencer marketing, Studio and production, and Web and technology.
- Business types include sectors named on Fleek's public site, plus `Other` and `Not yet known`.
- Budget range is free text so the CRM does not invent Fleek's pricing or price bands.
- INR is the default reporting currency for a new browser workspace. Amount conversion is not performed.

## Production recommendation

For a protected, persistent deployment, replace the static prototype with **Next.js 16 + TypeScript**, use **Supabase Auth and Postgres** with row-level security, and deploy the app from this GitHub repository to **Vercel**. Configure Supabase project URL and publishable key as Vercel environment variables. Disable public signup and create the single personal user in Supabase Auth. Do not put a Supabase service-role key in browser code or commit secrets.

This repository currently contains the static prototype, not the production stack. The hosted database, authentication, Vercel environment variables, server-side session handling, and database policies have not been implemented or verified here.

## Existing browser data

The updated interface no longer reads or shows the old Contacts and Opportunities collections. To avoid silently deleting existing browser data, those legacy arrays may remain inside the current local-storage backup. Export a backup before clearing or replacing browser data.
