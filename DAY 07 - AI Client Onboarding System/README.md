#  DAY 07 – AI Client Onboarding System

##  Project Overview

The **AI Client Onboarding System** is an AI-powered automation solution designed to streamline the client onboarding process for an IT services company.

The system uses a Vapi AI Voice Agent to interact with potential clients, collect their project requirements, and automatically process their information through n8n.

It integrates Airtable, Notion, and Slack to ensure that client information is organized, project records are created automatically, and team members receive real-time notifications.

The main goal is to reduce manual data entry, improve communication, and make client onboarding faster and more efficient.

---

##  Project Objectives

- Automate the client onboarding process using AI.
- Collect client information through natural voice conversations.
- Analyze project requirements using an AI-powered LLM.
- Automatically categorize services and determine project priority.
- Store client information in Airtable.
- Create project records in Notion.
- Send automated notifications to Slack.
- Connect Vapi with n8n through webhooks and API tools.

---

##  Technologies & Tools Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and integration |
| Vapi | AI-powered voice assistant |
| Groq | LLM processing |
| Airtable | Client information database |
| Notion | Project management and documentation |
| Slack | Team notifications |
| Webhooks | Communication between systems |
| JavaScript | Data transformation and processing |

---

##  Workflow Architecture

The complete automation follows this process:

1. **Client Interaction:** The client communicates with the Vapi AI Voice Agent.
2. **Information Collection:** The agent collects client name, company name, email, required service, project description, and estimated budget.
3. **Tool Execution:** Vapi calls the `submit_client_onboarding` API tool.
4. **Webhook Trigger:** The collected information is sent to the n8n webhook.
5. **AI Processing:** The Basic LLM Chain, powered by Groq, analyzes project requirements.
6. **Data Transformation:** The JavaScript Code node structures the collected information and generates additional project details.
7. **Airtable Integration:** A new client record is created in Airtable.
8. **Notion Integration:** A corresponding project page is created in the Notion database.
9. **Slack Notification:** A formatted notification is automatically sent to the designated Slack channel.

---

##  AI-Powered Features

The system uses AI to generate meaningful project insights.

### Service Categorization
Automatically identifies the appropriate service category based on client requirements.

### Priority Classification
Assigns project priority:

- 🔴 HIGH
- 🟡 MEDIUM
- 🟢 LOW

### Project Summary
Generates a concise summary of the client's requirements.

### Next Action Recommendation
Suggests the next appropriate action, such as scheduling a discovery call to discuss project requirements and timelines.

---

##  Client Information Collected

The system collects the following information:

1. Client Name
2. Company Name
3. Email Address
4. Service Required
5. Project Description
6. Estimated Budget (PKR)

Additional AI-generated information includes:

- Service Category
- Project Priority
- Project Summary
- Next Action
- Project Status
- Created At Timestamp

---

##  Integrations

### 1. n8n – Workflow Automation

The central automation workflow connects all integrated platforms and handles data processing.

**Workflow Nodes:**
- Webhook
- Basic LLM Chain
- Groq Chat Model
- Code in JavaScript
- Airtable – Create a Record
- Notion – Create a Database Page
- Slack – Send a Message

### 2. Airtable – Client Database

Stores client information in a structured database, including contact details, project descriptions, budget, priority, category, and status.

### 3. Notion – Project Management

Automatically creates project pages in the Client Projects database to organize and track client projects.

### 4. Slack – Team Notifications

Sends automatic notifications whenever a new client is onboarded.

Notifications include client details, project summary, budget, priority, next action, and status.

### 5. Vapi – AI Voice Agent

The Client Onboarding Agent communicates with clients through voice conversations and submits collected information using the `submit_client_onboarding` API tool.

---

##  Testing & Validation

The workflow was tested using three different client scenarios to validate AI processing and platform integrations.

| Client | Company | Priority | Budget (PKR) |
|---|---|---|---:|
| Ahmed | Tech Solution | HIGH | 6,000,000 |
| Sara | Fashion House | MEDIUM | 300,000 |
| Abdullah | Smart | LOW | 100,000 |

### Testing Results

- Successfully collected client information.
- Verified AI-generated service categories and priorities.
- Tested JavaScript data transformation.
- Verified Airtable record creation.
- Verified Notion project page creation.
- Confirmed Slack notifications.
- Tested different client scenarios and priority levels.

**Result:** All three test scenarios completed successfully, with records and notifications generated in the connected platforms.

---

##  Project Structure

```text
DAY 07 - AI Client Onboarding System/
│
├── n8n/
│   ├── AI Client Onboarding System.json
│   ├── workflow.image.jpeg
│   └── README.md
│
├── Slack/
│   ├── 01-Ahmed-High-Priority-Notification.png
│   ├── 02-Sara-Medium-Priority-Notification.png
│   ├── 03-Abdullah-Low-Priority-Notification.png
│   └── README.md
│
├── Notion/
│   ├── Client-Projects-Database.png
│   └── README.md
│
├── Airtable/
│   ├── Client-Onboarding-Database.png
│   └── README.md
│
├── Vapi-Configuration/
│   ├── 01-Vapi-Client-Onboarding-Agent.png
│   ├── 02-Vapi-Submit-Client-Onboarding-Tool.png
│   └── README.md
│
└── README.md
```

---

##  Key Benefits

- Reduces manual client onboarding tasks.
- Improves data accuracy and consistency.
- Provides AI-powered project insights.
- Keeps client information organized.
- Enables faster internal communication.
- Connects multiple business tools into one automated workflow.
- Improves overall operational efficiency.

---

##  Learning Outcomes

Through this project, I gained practical experience in:

- Building AI-powered automation workflows with n8n.
- Integrating LLMs using Groq.
- Creating AI voice agents using Vapi.
- Working with webhooks and API requests.
- Transforming structured data using JavaScript.
- Integrating Airtable, Notion, and Slack.
- Testing and validating multi-platform automation workflows.

---

##  Project Information

**Project:** AI Client Onboarding System  
**Day:** 07 – AI Automation Internship  
**Category:** AI & Workflow Automation  
**Automation Platform:** n8n  
**AI Voice Platform:** Vapi  

**Developed by:** Fasiha Noor

---

 If you find this project interesting, feel free to explore the repository and connect with me!

#AI #Automation #n8n #Vapi #Airtable #Notion #Slack #ArtificialIntelligence #WorkflowAutomation
