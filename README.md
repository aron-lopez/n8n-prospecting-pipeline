# n8n Prospecting Pipeline

Automated B2B prospecting built with n8n: from a raw list of companies to a reviewed, personalized first message.

![Workflow in n8n](docs/workflow.png)

## What it does
1. **Input** – reads a list of companies (Google Sheets or CSV).
2. **Enrich** – finds each company's website and what it does.
3. **Qualify** – an AI step scores fit against an ideal customer profile and explains why.
4. **Draft** – writes a short, personalized first email for each qualified lead.
5. **Output** – everything lands in a sheet, ready for a human to review. Nothing is sent automatically.

## Status
Steps 1–5 working end to end with demo data (fictional companies).
Next: read companies from Google Sheets and write the review queue back to a sheet.

## Example output
| Company | Fit | Why |
|---|---|---|
| Northside Plumbing Co. | 9/10 ✅ | Takes bookings by phone and web form; owner calls every lead back by hand |
| Brightpath Dental | 9/10 ✅ | Front desk confirms appointments and sends reminders manually |
| Lumen Marketing Studio | 6/10 | Right size, but no evidence of inbound leads or bookings |
| Oakridge Steel Fabrication | 2/10 | 320 employees, in-house IT and enterprise ERP |
| Cafe Solano | 2/10 | Walk-in only, no leads or bookings to automate |

Sample draft for a qualified lead:
> **Automating morning appointment reminders at Brightpath**
> Hi Brightpath team, I noticed your front desk sends appointment confirmations and reminders by hand every morning across your two locations. I build small automations that handle this kind of repetitive follow-up so your staff can focus on patients. Would a 15-minute call make sense to see whether a similar setup could fit your clinic? Best, Aron

## Setup
1. Import `workflows/prospecting-pipeline.json` into n8n.
2. Open the **Qualify & draft (Claude)** node and add an Anthropic credential (your own API key).
3. Edit the ideal customer profile in **Enrich (company profile)**.
4. Click **Execute workflow**.

## Run it locally
Requires Node.js 20.19–24.x.
```
npm install n8n -g
n8n start
```
Open http://localhost:5678 and import the files in `/workflows`.
