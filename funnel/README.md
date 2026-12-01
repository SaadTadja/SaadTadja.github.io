# Recruiter funnel

The "Propose an internship" form on the portfolio turns a visitor into a qualified lead and answers them automatically.

```
Portfolio visitor
   │  clicks "Propose an internship" (hero button or Contact section)
   ▼
Form (index.html, #lead-form)
   │  name, role, company, work email, opportunity, start date, focus, location, brief
   │  client-side checks + honeypot field against bots
   ▼  POST JSON
n8n workflow (recruiter-funnel.n8n.json)
   1. Lead webhook          receives the form (CORS limited to saadtadja.github.io)
   2. Clean lead            trims fields, validates the email, flags bots
   3. Valid lead?           invalid or spam entries stop here
   4. Fetch résumé PDF      downloads Saad_Tadjaoui_cv.pdf from the site
   5. Auto-reply            Gmail to the recruiter, résumé attached, reply promised within 48 h
   6. Notify Saad           Gmail to saadodin3@gmail.com with every field of the lead
   7. Log lead              new row in the Google Sheet "Leads" with status "CV envoyé, réponse à faire"
```

## Setup (about 10 minutes)

1. Open n8n (n8n Cloud or a self-hosted instance) and import `recruiter-funnel.n8n.json`
   (Workflows, Import from file).
2. Create two credentials, both signed in with saadodin3@gmail.com:
   - Gmail OAuth2, then select it in "Auto-reply to recruiter" and "Notify Saad";
   - Google Sheets OAuth2, then select it in "Log lead in Google Sheets".
3. Create a Google Sheet with a tab named `Leads` and this header row:
   `submittedAt, name, role, company, email, opportunity, start, focus, location, message, status`.
   Paste its URL into the Google Sheets node.
4. Activate the workflow and copy the **Production URL** of the "Lead webhook" node.
5. In `index.html`, set `var LEAD_WEBHOOK = '...';` to that URL, commit and push.

Until step 5 is done, the form still works: it opens the visitor's email app with the proposal pre-filled to saadodin3@gmail.com, so no lead is lost.

## Test

Submit the form with your own second address. Within a few seconds you should see:
- the auto-reply with the résumé attached in that inbox;
- the notification in saadodin3@gmail.com;
- a new row in the `Leads` sheet;
- an execution marked successful in n8n.
