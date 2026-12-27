# Day 05 – Slack and Notion Automation

**AI Automation Internship | MATalogics**

## Project Overview

This project focuses on building practical business process automation workflows using **n8n, Notion, Slack, Google Forms, and Google Sheets**.

The main objective is to automate client onboarding, student registration, and task management notifications by integrating different applications into connected workflows.

Instead of performing these activities manually, n8n connects the applications and automatically transfers information, creates records, and sends notifications when specific events occur.

## Objectives

- Automate client onboarding using Notion and Slack.
- Create dedicated Slack channels for new clients.
- Send automatic welcome messages and client information.
- Automate task notifications from Notion to Slack.
- Collect student information through Google Forms.
- Store student registration responses in Google Sheets.
- Create student records in Notion automatically.
- Understand application integration and event-driven automation using n8n.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| n8n | Workflow automation and integration |
| Notion | Client management, task management, and student records |
| Slack | Automated messages and notifications |
| Google Forms | Student registration form |
| Google Sheets | Storing registration responses |

## Workflows Implemented

### 1. Client Onboarding Automation

**Workflow:** `Client Onboarding Automation`

This workflow automates the client onboarding process using Notion and Slack.

**Workflow Steps:**

1. A new client is added to the Notion Client Management database.
2. The Notion Trigger detects the newly added client.
3. n8n creates a dedicated Slack channel for that client.
4. A welcome message is automatically sent to Slack.
5. The message contains the client's information, including name, email, company, service, and status.

**Workflow Architecture:**

Notion Trigger → Create a Slack Channel → Send a Slack Message

**Result:** Successfully automated client onboarding and Slack channel creation.

### 2. Notion Task Notification Automation

**Workflow:** `Notion Task Notification`

This workflow sends automatic Slack notifications whenever a new task is added to the Notion Task Management database.

**Workflow Steps:**

1. A new task is added to the Notion Task Management database.
2. The Notion Trigger detects the new task.
3. n8n retrieves the task information.
4. A notification is automatically sent to the designated Slack channel.
5. The notification includes the task name and status.

**Workflow Architecture:**

Notion Trigger → Send a Slack Message

**Result:** Successfully automated task notifications between Notion and Slack.

### 3. Student Registration Automation

**Workflow:** `Student Registration Automation`

This workflow automates student registration by integrating Google Forms, Google Sheets, Slack, and Notion.

**Workflow Steps:**

1. Students submit their information through a Google Form.
2. Google Sheets stores the submitted registration responses.
3. The Google Sheets Trigger detects a newly added response.
4. n8n sends a student registration notification to Slack.
5. A new student record is automatically created in the Notion database.

**Workflow Architecture:**

Google Sheets Trigger → Send a Slack Message → Create a Notion Database Page

**Result:** Successfully automated student registration, data storage, Slack notifications, and Notion record creation.

## Project Structure

```text
Day-05-Slack-and-Notion-Automation/
│
├── Notion/
│   └── Notion-related resources
│
├── Slack/
│   └── Slack-related resources
│
├── n8n/
│   ├── Client Onboarding Automation.json
│   ├── Notion Task Notification.json
│   └── Student Registration Automation.json
│
├── Screenshots/
│   ├── README.md
│   ├── client-onboarding-workflow.png.jpeg
│   ├── google-sheets-responses.png.jpeg
│   ├── notion-task-workflow.png.jpeg
│   ├── student-registration-form.png.jpeg
│   └── student-registration-workflow.png.jpeg
│
└── README.md
```

## Screenshots and Workflow Demonstrations

The `Screenshots/` folder contains visual evidence of the implemented workflows and their successful execution.

The screenshots include:

- Client onboarding workflow in n8n.
- Client welcome notification in Slack.
- Notion task notification workflow.
- Task notification received in Slack.
- Student registration form.
- Google Sheets registration responses.
- Student registration automation workflow.

## Testing and Verification

All three workflows were executed and tested using sample records.

| Workflow | Testing Result |
|---|---|
| Client Onboarding Automation | Successfully Executed |
| Notion Task Notification | Successfully Executed |
| Student Registration Automation | Successfully Executed |

The executions were verified through successful workflow runs, generated records, and Slack notifications.

## Key Features

- Automated client onboarding.
- Dynamic Slack channel creation.
- Automated welcome messages.
- Notion task notifications.
- Automated student registration.
- Google Forms and Google Sheets integration.
- Automatic Notion database record creation.
- Multi-platform application integration.

## Learning Outcomes

Through this project, I gained practical experience in:

- Building multi-step workflows using n8n.
- Integrating Notion and Slack.
- Working with Google Forms and Google Sheets.
- Configuring application triggers and actions.
- Passing data between different applications.
- Exporting and organizing n8n workflows in JSON format.
- Testing and debugging automation workflows.
- Understanding real-world business process automation.

## Conclusion

Successfully completed three practical automation workflows integrating Notion, Slack, Google Forms, and Google Sheets using n8n.

These workflows demonstrate how repetitive business operations such as client onboarding, task notifications, and student registration can be simplified through automation.

This project strengthened my understanding of workflow design, application integration, data handling, and practical AI automation concepts.

---

**Project:** Day 05 – Slack and Notion Automation  
**Program:** AI Automation Internship  
**Organization:** MATalogics  
**Developer:** Fasiha Noor
