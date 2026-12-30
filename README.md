# SeamlessOps n8n Automations

AI automation workflows built with n8n by [SeamlessOps](https://instagram.com/seamlessops.ai).

## Workflows

### 1. Instagram DM AI Chatbot
`instagram-dm-ai-chatbot.json`

An AI chatbot that replies to Instagram DMs automatically using Google Gemini, with conversation memory stored in Google Sheets.

**Stack:** n8n, Instagram Graph API, Google Gemini, Google Sheets

### 2. Lead Generation & Follow-Up
`lead-generation-follow-up.json`

Finds local businesses with Google Serper, enriches and scores each lead with Google Gemini, then saves qualified prospects to Google Sheets for follow-up.

**Stack:** n8n, Google Serper, Google Gemini, Google Sheets

## Setup

1. Import the JSON file into your n8n instance
2. Replace the placeholder values with your own credentials:
   - `YOUR_GEMINI_API_KEY`
   - `YOUR_SERPER_API_KEY`
   - `YOUR_GOOGLE_SHEET_ID`
   - `YOUR_INSTAGRAM_ACCESS_TOKEN`
3. Connect your Google Sheets account and activate the workflow

## Contact

- Instagram: [@seamlessops.ai](https://instagram.com/seamlessops.ai)
- LinkedIn: [Victor Eke](https://www.linkedin.com/in/victor-eke-b5a3b33b9)
