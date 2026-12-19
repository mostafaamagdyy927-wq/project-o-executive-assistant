@'
# Project O - AI Executive Assistant

An n8n workflow that turns Telegram into a personal executive assistant. You message it in plain language and it decides which tool to call.

## What it does

- Reads and sends email through Gmail
- Creates and checks events in Google Calendar
- Adds and updates tasks in Google Tasks
- Reads and writes structured data in Google Sheets
- Keeps conversation context with a windowed memory buffer
- Routes between specialised sub-agents

## Architecture

Telegram Trigger -> AI Agent (OpenAI chat model)

Tools available to the agent:

- gmailTool
- googleCalendarTool
- googleTasksTool
- googleSheetsTool
- agentTool (sub-agents)
- toolThink (reasoning step)

Memory: buffer window keyed by the Telegram chat ID.

42 nodes total.

## Setup

1. Import project-o-v1.json into n8n (Workflows, Import from File).
2. Create credentials in n8n for Telegram, OpenAI, Gmail, Google Calendar, Google Tasks and Google Sheets.
3. Attach each credential to its node.
4. Set your own Telegram chat ID in the memory session key.
5. Activate the workflow and send the bot a message.

## Notes

No credentials, API keys or execution data are included in this repository. The exported workflow was stripped of pinned execution data before publishing.
'@ | Set-Content -Path README.md -Encoding UTF8
