# ai-lead-collection-automation

AI-powered lead collection and scoring system built with **n8n**. It captures leads from a web form, scores them with Google Gemini, saves them to Google Sheets, and sends instant Telegram alerts for high-intent leads.

## Problem
Manually checking form submissions is slow, and hot leads often get a late reply.

## Solution
A fully automated workflow that collects, scores, logs and alerts, with zero manual work.

## Demo
- Video demo: 
- Case study: 

## Workflow
![Workflow](screenshots/01-workflow.png)

```
Form Submission → Gemini AI Scoring → Parse JSON → Google Sheets → IF Score ≥ 7 → Telegram Alert
```

## Tools Used
- n8n (workflow automation)
- Google Gemini API (lead scoring)
- Google Sheets (lead database)
- Telegram Bot (instant alerts)

## How It Works
1. A visitor fills the **Get a Free Consultation** form.
2. Gemini scores the lead from 1-10 and sets a category (Hot / Warm / Cold) with a short reason.
3. The lead is saved as a new row in Google Sheets.
4. If the score is 7 or higher, a Telegram alert is sent immediately.

## Screenshots
| Form | Google Sheet |
|------|--------------|
| ![Form](screenshots/02-form.png) | ![Sheet](screenshots/03-google-sheet.png) |

![Telegram Alert](screenshots/04-telegram-alert.png)

## Results
- Manual lead entry: **100% automated**
- Lead response time: from hours to **under 1 minute**
- Every lead gets an AI score and category automatically

## How to Import
1. Open n8n and create a new workflow.
2. Click **⋯ → Import from file** and select `workflow.json`.
3. Add your own credentials: Google Gemini, Google Sheets, Telegram.
4. Create a Google Sheet with these columns:
   `Date | Name | Email | Company | Budget | Message | Score | Category | Reason`
5. Activate the workflow.

## Author
Meraj | [LinkedIn] | [Portfolio]