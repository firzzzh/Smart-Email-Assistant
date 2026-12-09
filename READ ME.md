# Smart Email Assistant

An n8n workflow that triages incoming Gmail messages using Google Gemini, drafts replies, sends Telegram notifications for urgent emails, and logs action items to Google Sheets.

## Workflow Overview

1. **Trigger:** Polls Gmail for unread, non-promotional messages.
2. **Filter:** Skips automated `noreply` senders and blank subjects.
3. **Classification:** Uses Gemini (`gemini-3.5-flash-lite`) with a structured output parser to classify emails into `Urgent`, `Academic_Work`, or `General`, extract action items, and write a reply draft.
4. **Routing:**
   - **Urgent:** Sends a Telegram alert and creates a threaded Gmail draft.
   - **Academic_Work:** Creates a Gmail draft and appends a row to Google Sheets.
   - **General:** Appends a row to Google Sheets.

## Setup

1. Create a Google Sheet named `Smart Email Assistant Log` (`Sheet1`) with the columns: `Date`, `Sender`, `Subject`, `Category`, `Summary`, `Action Item`.
2. Import `workflow/Smart_Email_Assistant.json` into n8n.
3. Connect your Gmail, Gemini, Telegram, and Google Sheets credentials, and set your Telegram Chat ID.
4. Run a test execution and publish the workflow.

## Structure

- `workflow/Smart_Email_Assistant.json` — Exported n8n workflow
- `documentation/workflow-explanation.md` — Node-by-node breakdown
- `screenshots/` — Canvas, execution log, and output captures