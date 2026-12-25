# AI Lead Collection & Scoring Automation

Built by **Meraj · Taskaxon project**. An n8n workflow that captures leads from a web form, scores them with Google Gemini, saves them to Google Sheets, and sends an instant Telegram alert for high-intent leads.

## Problem
Checking form submissions by hand is slow, and hot leads often get a late reply.

## Solution
A workflow that collects, scores, logs and alerts on its own, with no manual entry.

## Workflow

```
Form Submission → Gemini AI Scoring → Parse & Validate → Google Sheets → IF Score ≥ 7 → Telegram Alert
```

![Workflow](screenshots/workflow.png)

## Tools Used
- n8n (workflow automation)
- Google Gemini API (lead scoring)
- Google Sheets (lead database)
- Telegram Bot (instant alerts)

## How It Works
1. A visitor fills the **Get a Free Consultation** form.
2. Gemini scores the lead from 1 to 10 based on budget and message quality, with a short reason.
3. The category is set from the score: Hot (7-10), Warm (4-6), Cold (1-3).
4. The lead is saved as a new row in Google Sheets.
5. If the score is 7 or higher, a Telegram alert goes out with the lead's details.
6. If Gemini ever returns a malformed answer, the lead is still saved as `Unscored` instead of the workflow failing.

## Screenshots
| Form | Google Sheet |
|------|--------------|
| ![Form](screenshots/form.png) | ![Sheet](screenshots/google-sheet.png) |

### Telegram alert for a hot lead (test data)
<img src="screenshots/04-telegram-alert.png" alt="Telegram alert" width="320">

## How to Import
1. Open n8n and create a new workflow.
2. Click **⋯ → Import from file** and select `workflow.json`.
3. Add your own credentials: Google Gemini, Google Sheets, Telegram.
4. Create a Google Sheet with these columns in row 1:
   `Date | Name | Email | Company | Budget | Message | Score | Category | Reason`
5. In the **Append row in sheet** node, pick your sheet.
6. In the **Telegram Alert** node, set your own chat ID.
7. Run a test submission, then activate the workflow.

## Customize
- Change the alert threshold in the **Score >= 7?** node.
- Edit the scoring prompt in the **Message a model** node to match your business.
- Replace the budget dropdown options in the form node with your own price ranges.

## Author
Meraj · Taskaxon project · [GitHub](https://github.com/meraj97)
