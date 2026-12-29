# Vapi Configuration – Client Onboarding Agent

## Overview
This folder contains the Vapi configuration for the AI Client Onboarding System.

Vapi is used to create an AI-powered voice agent that interacts with potential clients, understands their project requirements, and collects essential business information through natural conversations.

## Assistant Configuration

**Assistant Name:** Client Onboarding Agent

**Platform:** Vapi

**Model Provider:** Soniox

**Assistant Role:** Professional IT Services Client Onboarding Agent

### Agent Responsibilities

The AI voice agent is designed to:

- Welcome new clients professionally.
- Collect client name and company name.
- Ask for email address.
- Understand the required service.
- Collect project descriptions.
- Ask for the estimated budget in PKR.
- Gather complete project requirements.
- Submit collected information to the onboarding workflow.

## Tool Configuration

**Tool Name:** `submit_client_onboarding`

**Tool Type:** API Request

**Description:** Submit the collected client information to the onboarding system.

The tool connects the Vapi assistant with the n8n webhook to automate client information submission.

## Workflow Integration

1. Client starts a voice conversation with the Vapi assistant.
2. The assistant asks questions and collects client details.
3. The assistant calls the `submit_client_onboarding` tool.
4. The tool sends collected information to the n8n webhook.
5. n8n processes the information and generates project details.
6. Client records are stored in Airtable and Notion.
7. Slack sends an automatic notification about the new client.

## Testing

The voice agent was configured and tested with different client scenarios.

The tests verified:
- Client information collection.
- Project requirement understanding.
- Budget collection.
- Tool configuration.
- Integration with the n8n workflow.

## Files Included

- `01-Vapi-Client-Onboarding-Agent.png` – Assistant and system prompt configuration.
- `02-Vapi-Submit-Client-Onboarding-Tool.png` – API request tool configuration.
- `README.md` – Vapi integration documentation.

## Result

Successfully configured the Vapi AI voice assistant and its API request tool to support automated client onboarding.

**Status: Configuration Completed**
