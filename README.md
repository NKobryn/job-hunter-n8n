# Job Hunter: AI job search assistant in n8n

Every morning this n8n workflow collects new vacancies from Djinni and DOU and uses an LLM to score how well each one fits my profile. For good matches it writes a short cover letter, saves everything to Google Sheets and sends me a digest in Telegram.

![Workflow](docs/workflow.png)

## What it does

1. **Collects vacancies** at 9:00 (Europe/Kyiv) from two sources:
   - Djinni through its RSS feed.
   - DOU through HTTP Request, then XML parsing and a split into single vacancies.
2. **Cleans the data.** Both sources get the same 5 fields (`title`, `link`, `source`, `published`, `description`), and HTML tags are removed.
3. **Skips vacancies it has already seen.** Remove Duplicates checks `link` across previous executions.
4. **Scores each vacancy** from 0 to 100 against the candidate profile (gpt-4.1-mini, structured output). The output has the score, company, work format, English level, matching and missing skills, and the reasons for the score.
5. **Keeps only good matches** (score ≥ 60).
6. **Writes a cover letter** in the language of the vacancy (120–180 words, no invented facts).
7. **Saves to Google Sheets** with Append or Update by `link`, so a vacancy never appears twice.
8. **Sends a Telegram digest** with the score, title, company and link.
9. **Sends a heartbeat message** ("no new matching vacancies today") when there is nothing to report. This way silence always means something is broken.

## Tech

n8n (self-hosted in Docker) · RSS · HTTP Request · XML · OpenAI API · Structured Output Parser · Google Sheets (OAuth2) · Telegram Bot API

## Problems I solved

- **DOU returned 403** to the RSS node. The site blocks its User-Agent, so I switched to HTTP Request with a custom `User-Agent` header and parsed the XML myself.
- **Telegram "can't parse entities".** Vacancy titles contain `_` and `*`, which broke Markdown. I switched to HTML parse mode and escaped `&`, `<`, `>`.
- **The morning run didn't happen.** The workflow was not published, and the Docker container ran in UTC. I published it and set the workflow timezone to Europe/Kyiv.
- **Silence was ambiguous.** Telegram stayed silent both when there were no matches and when something failed. I added `Always Output Data` and two If nodes that send a heartbeat message instead.

## How to run it

1. Start n8n (for example `docker compose up -d`) and open http://localhost:5678.
2. **Import:** Workflows → Import from File → `workflow/job-hunter.json`.
3. **Create credentials:**
   - OpenAI API key.
   - Google Sheets OAuth2. You need a Google Cloud project with the Sheets and Drive APIs enabled, and the redirect URL `http://localhost:5678/rest/oauth2-credential/callback`.
   - Telegram bot token from @BotFather.
4. **Create a Google Sheet** with a tab `Jobs` and these columns in row 1:
   `date_found score title company source work_format english_required matching_skills missing_skills reasons link cover_letter status`
5. **Replace the placeholders:**
   - `YOUR_SPREADSHEET_ID` in **Save to tracker**. The ID is the part of the sheet URL between `/d/` and `/edit`.
   - `YOUR_TELEGRAM_CHAT_ID` in **Send to Telegram** and **Telegram: no jobs**. You can get it from @userinfobot.
   - The text in **My Profile**: your roles, skills, experience and preferences.
6. Click **Execute workflow** to test, then **Publish**.

Your computer must be awake at 9:00 for a local n8n to run on schedule. For a 24/7 setup, host n8n on a server.

## Ideas for next steps

- An error workflow (Error Trigger → Telegram alert) and Retry On Fail on network and AI nodes.
- More sources: Work.ua and LinkedIn email alerts through a Gmail Trigger.
- Hosting n8n on a VPS so it runs without my laptop.
