# Urban Company Discovery Agent

A chat agent that answers questions about why customers do or do not book Urban Company again. It reads a hand-corrected sheet of 162 public reviews and posts. It does not read anything else and does not use Urban Company's app or logged-in pages.

Built in n8n for a NextLeap PM Fellowship graduation project.

## What it does
- You ask a question, for example "What do customers who switched say?"
- The agent looks up the sheet (`final_tags`) and answers only from it.
- It reports counts as "X of N items in this sample", lists the item ids, and quotes one or two short reasons.
- If the sheet does not show the answer, it says so.

## The data
- 162 public items: Play Store 143, Reddit 13, Trustpilot 3, YouTube 3.
- Each item was tagged by an AI step with 9 fields (relevant, stance, category, journey stage, rebook signal, alternative used, stated reason, unmet need, confidence).
- I checked 40 items by hand. The AI matched me on 83% of fields on a fresh test set, and 89% after I reviewed each difference.
- Corrections are kept in a separate tab with the reason, and the raw AI output is kept unchanged.

## How to run it
1. In n8n, choose Import from file and select `discovery_agent_workflow.json`.
2. Add your own credentials: an OpenAI API key and a Google account for Google Sheets.
3. Point the Google Sheets tool at your copy of the `final_tags` sheet.
4. Open the chat link, or press Test workflow and ask a question.

Workflow: Chat Trigger, then AI Agent (OpenAI chat model, temperature 0), with a Google Sheets tool on the `final_tags` tab.

## Limits
- Public reviews lean negative, and people who never came back leave no trace.
- Play Store is most of the sample (143 of 162).
- Only 5 posts say the customer returned and 5 say they switched, so returners and switchers cannot be compared with statistics.
- Counts are for this sample, not for all customers.

## Links
- Testable chat link: [PASTE ENGINE LINK]
- AI Evidence Log: https://claude.ai/artifact/PZmAiP5ZyADjbhBhgRwiek
- Survey form: https://forms.gle/rEEAVkU33YwAuQAq8
