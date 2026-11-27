# LeadPilot AI

An AI lead qualification and routing agent built with n8n. It chats with prospects, collects their details, scores each lead as Hot, Warm or Cold, saves it to a Google Sheets CRM, and triggers the right follow-up automatically.

## The problem
Small agencies lose leads because nobody replies quickly or follows up consistently. LeadPilot AI qualifies every enquiry instantly, keeps a clean CRM, and alerts the owner only when a lead is worth a call.

## How it works
1. A customer chats with the agent.
2. The agent collects: name, email, business type, monthly orders, requirement, budget and timeline.
3. It validates the email and asks again if it is missing or invalid.
4. It categorises the lead (Hot, Warm or Cold), saves it to Google Sheets and emails the customer a confirmation.
5. A Switch node routes the lead:
   - **Hot**: instant alert email to the agency owner
   - **Warm**: follow-up email after a 2-day wait
   - **Cold**: short introductory email to the customer

```mermaid
flowchart TD
  A[Customer chat] --> B[AI Agent]
  B --> M[Simple Memory]
  B --> L[Groq LLM]
  B --> S[Google Sheets CRM]
  B --> G[Confirmation email]
  B --> W{Switch}
  W -->|Hot| H[Owner alert]
  W -->|Warm| F[Wait 2 days, then follow-up]
  W -->|Cold| C[Intro email]
```

## Features
- Conversational lead qualification with an LLM agent and short-term memory
- Email validation: no tools are called until the email looks valid
- Google Sheets CRM with duplicate prevention (Append or Update Row, matched on email)
- Hot, Warm and Cold routing with a Switch node
- Automated owner alerts, delayed follow-ups and intro emails via Gmail

## Tech stack
n8n, Groq (LLM), Google Sheets, Gmail, Google Cloud OAuth

## Screenshots
![Workflow canvas](docs/screenshots/01-workflow-canvas.png)
![CRM sheet](docs/screenshots/02-google-sheet-leads.png)
![Hot alert](docs/screenshots/03-hot-alert-mail.png)
![Warm follow-up](docs/screenshots/04-warm-followup-mail.png)
![Cold intro](docs/screenshots/05-cold-intro-mail.png)
![Chat demo](docs/screenshots/06-chat-demo.png)

## Setup
1. Install and run n8n (this project was built and tested on a local npm install).
2. Create a Google Sheet with these columns in row 1: `Customer_name`, `Business_type`, `Monthly_orders`, `Requirements`, `Budget`, `Purchase_timeline`, `Lead_category`, `Recommended_action`, `Customer_email`.
3. In Google Cloud, enable the Gmail API, Google Sheets API and Google Drive API, and create an OAuth client for n8n.
4. In n8n, create credentials for Groq, Google Sheets and Gmail.
5. Import `workflow/leadpilot-ai.json`, then re-select your credentials, your Sheet and the owner email in the Hot alert node.
6. Publish the workflow and open the chat to test.

## Testing
Nine scenarios were tested (Hot, Warm and Cold leads, greeting only, invalid email, duplicate email, missing budget, off-topic question). See [docs/test-cases.md](docs/test-cases.md).

## Key design decisions
- **Email validation in the prompt:** the agent must not call any tool until the email looks valid, which keeps bad data out of the CRM.
- **Append or Update Row:** the same email updates one row instead of creating duplicates.
- **Separate confirmation and category emails:** the agent sends the customer confirmation, and the Switch handles the category-specific emails.

## Known limitations
- Routing reads the category from a text tag in the agent's reply. It works, but structured output would be more reliable.
- No retry logic or error alert workflow yet.
- Runs locally, and Warm follow-ups only fire while n8n is running.

## Future work
- Structured output (JSON fields) instead of text matching
- Error handling: retries and an error alert workflow
- Email validation safety net with an If node
- Docker deployment and a public chat or webhook entry point

## Author
Artika Singh Kushwah. 