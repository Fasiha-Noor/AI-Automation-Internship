# n8n – AI Client Onboarding Workflow

## Overview
This folder contains the n8n workflow for the AI Client Onboarding System. It automates client information processing, project classification, and data management using AI and multiple integrations.

## Workflow Architecture

The workflow consists of the following nodes:

1. **Webhook** – Receives client information from the Vapi AI Voice Agent through an HTTP POST request.
2. **Basic LLM Chain** – Analyzes client information using AI and generates project classification, priority, summary, and next action.
3. **Code in JavaScript** – Processes and structures the AI-generated output into organized JSON data.
4. **Airtable – Create a Record** – Stores client information and project details in Airtable.
5. **Notion – Create a Database Page** – Creates a new client project entry in the Notion database.
6. **Slack – Send a Message** – Sends an automated notification to the selected Slack channel with client and project details.

## Technologies Used
- n8n – Workflow Automation
- Groq Chat Model – AI-powered client analysis
- Vapi – AI Voice Agent integration
- Airtable – Client data management
- Notion – Project management
- Slack – Team notifications
- JavaScript – Data processing
- Webhooks – API communication

## Workflow Process

1. The client provides information through the AI voice agent.
2. Vapi sends the collected information to the n8n webhook.
3. AI analyzes the client's requirements.
4. JavaScript structures the generated response.
5. Client details are saved in Airtable.
6. A new project page is created in Notion.
7. Slack sends a notification about the new client onboarding.

## Testing & Validation

The workflow was tested with multiple client scenarios.

- Verified webhook data reception.
- Tested AI-based client classification.
- Verified JavaScript data processing.
- Confirmed successful Airtable record creation.
- Confirmed successful Notion database page creation.
- Verified Slack notification delivery.

**Result:** All workflow nodes executed successfully, and client information was stored and shared across the integrated platforms.

## Files
- `AI Client Onboarding System.json` – Exported n8n workflow.
- `workflow image.jpeg` – Workflow architecture screenshot.
- `README.md` – Workflow documentation.
