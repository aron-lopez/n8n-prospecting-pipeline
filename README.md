# n8n Prospecting Pipeline

Automated B2B prospecting built with n8n: from a raw list of companies to a reviewed, personalized first message.

## What it does
1. **Input** – reads a list of companies (Google Sheets or CSV).
2. **Enrich** – finds each company's website and what it does.
3. **Qualify** – an AI step scores fit against an ideal customer profile and explains why.
4. **Draft** – writes a short, personalized first email for each qualified lead.
5. **Output** – everything lands in a sheet, ready for a human to review. Nothing is sent automatically.

## Status
🚧 In progress — step 1 (input + normalization) done.

## Run it locally
Requires Node.js 20.19–24.x.
```
npm install n8n -g
n8n start
```
Open http://localhost:5678 and import the files in `/workflows`.
