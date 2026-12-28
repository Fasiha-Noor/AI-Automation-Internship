# Day 6 – Airtable & n8n Automation

## MATalogics AI Operations System

This repository contains my Day 6 internship task at **MATalogics**, focused on building an organized Airtable database and integrating it with n8n to automate business operations and team notifications.

## Project Overview

The goal of this task was to create a centralized Airtable database and connect it with n8n workflows to automate client onboarding, lead management, project tracking, AI agent monitoring, and intern performance tracking.

## Airtable Database

**Base Name:** MATalogics AI Operations Base

Five tables were created to organize operational data:

| Table | Purpose |
|---|---|
| Clients | Manage client information, IDs, companies, emails, and status. |
| Projects | Track project names, assigned members, deadlines, and status. |
| Leads | Store lead details, sources, contact numbers, and interested services. |
| AI Agents | Monitor agent names, types, deployment status, and updates. |
| Interns | Track intern details, departments, task counts, and performance scores. |

## n8n Automation Workflows

Five workflows were created to automate different operations:

1. **Lead Management:** Detects new leads in Airtable and sends Slack notifications.
2. **Client Onboarding:** Generates a unique Client ID, updates the Airtable record, and notifies the team.
3. **Project Tracking:** Sends email notifications when project information is updated.
4. **AI Agent Monitoring:** Sends Slack alerts about AI agent records and their deployment information.
5. **Internship Tracker:** Evaluates intern performance status, updates Airtable, and sends Slack notifications.

## Slack Integration

Slack was integrated with n8n to send automated notifications to relevant channels:

- `#n8n-alerts`
- `#client-updates`
- `#internship`

These notifications help the team stay informed about new leads, client onboarding, intern performance, and AI agent updates.

## Project Structure

```text
DAY 6 - Airtable/
│
├── Airtable Task/
│   ├── README.md
│   ├── Clients-Table.png
│   ├── Projects-Table.png
│   ├── Leads-Table.png
│   ├── AI-Agents-Table.png
│   └── Interns-Table.png
│
├── n8n/
│   ├── README.md
│   └── Workflow JSON file
│
└── Slack/
    ├── README.md
    ├── Lead-Management-Notification.png
    ├── Client-Onboarding-Notification.png
    ├── Intern-Performance-Alert.png
    └── AI-Agent-Monitoring-Alert.png
```

## Technologies & Tools Used

- **Airtable** – Database management
- **n8n** – Workflow automation
- **Slack** – Team notifications
- **Gmail** – Email notifications
- **JavaScript** – Data processing and Client ID generation

## Key Learning Outcomes

- Understanding Airtable Bases, Tables, Fields, and Views.
- Designing and managing structured databases.
- Integrating Airtable with n8n.
- Creating automated workflows using triggers and actions.
- Implementing Create, Update, Delete, and Search operations.
- Integrating Slack and Gmail for automated communication.
- Monitoring business operations through automation.

## Conclusion

This task provided practical experience in database management, workflow automation, and third-party integrations. It demonstrated how Airtable and n8n can work together to reduce manual tasks, improve operational efficiency, and streamline team communication.

---

**Internship:** MATalogics  
**Task:** Day 6 – Airtable & n8n Automation
