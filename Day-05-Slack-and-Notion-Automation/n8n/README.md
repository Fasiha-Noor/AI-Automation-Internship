# n8n Workflows – Day 05

## Overview
This folder contains three n8n automation workflows developed as part of my AI Automation Internship (Day 05 – Slack and Notion Automation).

## Workflows

### 1. Client Onboarding Automation
**File:** `Client Onboarding Automation.json`

- Triggered when a new client is added to the Notion Client Management database.
- Automatically creates a dedicated Slack channel for the client.
- Sends a welcome message containing client information.
- Connects Notion and Slack using n8n.

### 2. Student Registration Automation
**File:** `Student Registration Automation.json`

- Monitors new student registrations in Notion.
- Sends automated registration notifications to Slack.
- Includes student name, email, course, and registration status.

### 3. Notion Task Notification
**File:** `Notion Task Notification.json`

- Monitors task creation in Notion Task Management.
- Sends automated task notifications to the Slack channel.
- Includes task name and status.

## Technologies Used
- n8n – Workflow Automation
- Notion – Database Management
- Slack – Automated Notifications

## Implementation
All three workflows were tested successfully, and their JSON exports are included in this folder.

## Purpose
To automate client onboarding, student registration notifications, and task management using Notion, Slack, and n8n.
