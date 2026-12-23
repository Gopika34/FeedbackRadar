# FeedbackRadar

### AI-Powered Customer Feedback Intelligence & Issue Management

[![Automation](https://img.shields.io/badge/Automation-n8n-orange)](https://n8n.io/)
[![AI](https://img.shields.io/badge/AI-Gemini%20%7C%20Groq-blue)](https://groq.com/)
[![Language](https://img.shields.io/badge/Logic-JavaScript-yellow)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Integrations](https://img.shields.io/badge/Integrations-Gmail%20%7C%20Sheets%20%7C%20GitHub-green)](https://github.com/)

FeedbackRadar is an AI-powered customer feedback intelligence and issue management system that transforms unstructured customer emails into structured, actionable product insights.

Built with **n8n, Google Gemini, Groq, JavaScript, Gmail, Google Sheets, and GitHub**, it automates feedback classification, severity assessment, team routing, recurring issue detection, GitHub issue management, and feedback analytics.

The system connects customer communication with engineering operations, helping teams identify important problems, prioritize recurring reports, and track issues through to customer notification.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Key Features](#2-key-features)
3. [System Architecture](#3-system-architecture)
4. [Workflow 1 - Customer Feedback Intelligence](#4-workflow-1--customer-feedback-intelligence)
5. [Workflow 2 - Weekly Feedback Digest](#5-workflow-2--weekly-feedback-digest)
6. [Workflow 3 - GitHub Issue Resolution Monitoring](#6-workflow-3--github-issue-resolution-monitoring)
7. [Outage Spike Detection](#7-outage-spike-detection)
8. [Technology Stack](#8-technology-stack)
9. [Data Storage and Schema](#9-data-storage-and-schema)
10. [AI Processing and Reliability](#10-ai-processing-and-reliability)
11. [Installation and Setup](#11-installation-and-setup)
12. [Security and Configuration](#12-security-and-configuration)
13. [Future Enhancements](#13-future-enhancements)
14. [Project Outcome](#14-project-outcome)

---

## 1. Project Overview

Customer feedback often arrives through emails containing bug reports, feature requests, complaints, and suggestions. Manually understanding their importance, assigning them to the right teams, and tracking their resolution becomes increasingly difficult as feedback volume grows.

FeedbackRadar addresses this challenge through three connected automation workflows.

### Project Objectives

- Convert unstructured customer emails into structured feedback records.
- Classify feedback and extract relevant information using AI.
- Identify severity, sentiment, product, and explicit churn signals.
- Detect recurring reports from the same customer.
- Prioritize issues using customer history and escalation rules.
- Route feedback to the appropriate teams.
- Create or update GitHub issues for eligible bug reports.
- Detect potential widespread issues through customer reporting patterns.
- Monitor engineering progress and notify affected customers.
- Generate weekly feedback analytics and AI-assisted insights.

### End-to-End Processing

```mermaid
flowchart TD
    A["Customer Feedback"] --> B["Gmail Collection"]
    B --> C["AI Classification"]
    C --> D["Validation & Extraction"]
    D --> E["Customer History Analysis"]
    E --> F["Severity & Escalation"]
    F --> G[("Google Sheets")]

    F --> H["Team Notifications"]
    F --> I["GitHub Issue Management"]
    F --> J["Outage Spike Detection"]

    G --> K["Weekly Feedback Analytics"]
    K --> L["AI-Generated Insights"]
    L --> M["Weekly Email Digest"]

    G --> N["GitHub Resolution Monitoring"]
    N --> O["Customer Resolution Notification"]
```

---

## 2. Key Features

| Feature | Description |
|---|---|
| AI Feedback Classification | Categorizes emails into bugs, feature requests, complaints, and praise. |
| Multi-Provider AI Integration | Uses Gemini as the primary provider with Groq as an alternative processing path. |
| Structured Information Extraction | Extracts product, severity, sentiment, issue group, and technical bug details. |
| Response Validation | Parses and validates AI-generated responses before downstream processing. |
| Customer History Analysis | Evaluates recurring reports from the same customer within a 30-day window. |
| Severity Escalation | Uses qualifying repeat reports and explicit churn signals to prioritize issues. |
| Intelligent Team Routing | Routes bugs, feature requests, and complaints to the appropriate teams. |
| GitHub Issue Management | Creates new issues or comments on matching existing issues. |
| Outage Spike Detection | Identifies potential widespread issues from reports by three different customers within one hour. |
| Resolution Monitoring | Tracks GitHub issue status and sends customer resolution notifications. |
| Weekly Feedback Analytics | Calculates category, severity, sentiment, and recurring-issue statistics. |
| Automated Weekly Digest | Delivers AI-assisted feedback insights through Gmail. |

---

## 3. System Architecture

FeedbackRadar uses **n8n for workflow orchestration** and **JavaScript for core processing and business logic**.

The system is organized into six functional layers.

### 3.1 High-Level Architecture

```mermaid
flowchart TB
    subgraph INPUT["INPUT LAYER"]
        A["Customer Emails"]
        B["Gmail"]
        A --> B
    end

    subgraph AI["AI PROCESSING LAYER"]
        C["Email Normalization"]
        D["Google Gemini"]
        E["Groq Alternative Path"]
        F["Shared Response Parser"]
        G["Classification Validation"]

        C --> D
        D -. "Processing failure" .-> E
        D --> F
        E --> F
        F --> G
    end

    subgraph LOGIC["BUSINESS LOGIC LAYER"]
        H["Customer History Analysis"]
        I["Repeat Detection & Escalation"]
        J["Team Routing"]
        K["Outage Spike Detection"]

        G --> H --> I
        I --> J
        I --> K
    end

    subgraph DATA["DATA LAYER"]
        L[("Google Sheets")]
    end

    subgraph INTEGRATIONS["INTEGRATION LAYER"]
        M["Gmail Notifications"]
        N["GitHub Issue Management"]
        O["GitHub Resolution Monitoring"]
    end

    subgraph ANALYTICS["ANALYTICS LAYER"]
        P["Weekly Statistics"]
        Q["AI Insights"]
        R["Weekly Digest"]
    end

    B --> C
    I --> L
    J --> M
    I --> N
    K --> M
    L --> O
    L --> P --> Q --> R
```

### 3.2 Architecture Responsibilities

| Layer | Responsibility |
|---|---|
| Input | Collects incoming customer feedback through Gmail. |
| AI Processing | Performs classification, information extraction, parsing, and validation. |
| Business Logic | Handles customer history, repeat detection, escalation, routing, and outage detection. |
| Data | Stores structured feedback and issue-tracking information in Google Sheets. |
| Integrations | Connects Gmail notifications and GitHub issue management. |
| Analytics | Calculates feedback statistics and generates weekly insights. |

---

## 4. Workflow 1 - Customer Feedback Intelligence

**Objective:** Transform incoming customer emails into structured feedback records, identify recurring issues, and initiate appropriate team and engineering actions.

### 4.1 Workflow Architecture

```mermaid
flowchart TD
    A(["Gmail Trigger"]) --> B["Get a Message"]
    B --> C["Normalize Email"]

    C --> D["Google Gemini"]
    D -->|"Processing Failure"| E["Groq Alternative Path"]

    D --> F["Shared AI Response Parser"]
    E --> F

    F --> G["Validate Classification"]
    G --> H["Read Customer History"]
    H --> I["Repeat Detection & Escalation"]

    I --> J["Save / Update Google Sheets"]
    I --> K["Outage Spike Detection"]

    J --> L{"Team Routing"}

    L -->|"Bug"| M["Engineering"]
    L -->|"Feature"| N["Product"]
    L -->|"Complaint"| O["Support"]
    L -->|"Praise"| P["Log Only"]
    L -->|"Unusable Result"| Q["Manual Review"]

    M --> R{"High or Critical?"}
    R -->|"Yes"| S["Check Existing GitHub Issue"]

    S --> T{"Matching Issue Exists?"}
    T -->|"Yes"| U["Add Comment"]
    T -->|"No"| V["Create GitHub Issue"]

    U --> W["Update Issue Reference"]
    V --> W
    W --> J
```

### 4.2 Processing Pipeline

#### 1. Email Collection

The Gmail Trigger monitors incoming messages using the configured feedback label.

The retrieval and normalization stages extract:

- Email ID and thread ID.
- Customer email address.
- Subject and message body.
- Original received timestamp.

#### 2. AI-Powered Analysis

Google Gemini processes the customer message and generates structured feedback data.

Groq provides an alternative processing path when the primary AI processing fails. Successful outputs from both paths are passed through a shared parsing and validation stage.

#### 3. Response Parsing and Validation

JavaScript parses and validates the AI response.

The extracted fields include:

- Category, product, severity, and sentiment.
- Summary and standardized issue group.
- Churn risk and classification confidence.
- Suggested customer reply.
- Bug reproduction steps.
- Expected and actual results.
- Environment and error message.

Invalid values, missing information, and unusable responses are handled before downstream processing.

#### 4. Customer History and Escalation

The workflow retrieves previous feedback records and evaluates customer history.

- Examines previous reports within a 30-day window.
- Evaluates matching customer and issue records.
- Tracks repeat counts.
- Applies severity escalation when qualifying repeat reports are detected.
- Considers explicit cancellation or switching intent.

#### 5. Feedback Storage

Validated records are inserted or updated in Google Sheets.

The Gmail `email_id` is used as the matching key to prevent duplicate records for the same email.

#### 6. Intelligent Team Routing

| Feedback Category | Destination |
|---|---|
| Bug | Engineering |
| Feature Request | Product |
| Complaint | Support |
| Praise | Stored without team notification |
| Unusable AI Result | Manual Review |

Manual review acts as the final fallback when automated processing cannot produce a usable result.

Manual review items are flagged in Google Sheets and counted in the weekly digest.

#### 7. GitHub Issue Management

Eligible high- and critical-severity bug reports are connected to engineering issues.

1. Search for a matching existing GitHub issue.
2. Add a comment if a matching issue exists.
3. Create a new issue when no suitable match is found.
4. Store the GitHub issue reference in Google Sheets.

---

## 5. Workflow 2 - Weekly Feedback Digest

**Objective:** Provide teams with a consolidated view of customer feedback trends, recurring problems, and product risks.

### 5.1 Workflow Architecture

```mermaid
flowchart TD
    A(["Monday - 9 AM Schedule"]) --> B["Read Feedback Log"]

    B --> C["Calculate Weekly Statistics"]

    C --> D["Category Analysis"]
    C --> E["Severity & Sentiment Analysis"]
    C --> F["Recurring Issue Analysis"]
    C --> G["Churn & Urgent Feedback"]

    D --> H["Aggregate Insights"]
    E --> H
    F --> H
    G --> H

    H --> I["AI Weekly Insights"]
    I --> J["Build HTML Digest"]
    J --> K["Send Weekly Email"]
```

### 5.2 Processing Pipeline

#### 1. Scheduled Execution

The Schedule Trigger initiates the workflow every Monday at 9 AM.

#### 2. Feedback Retrieval

Google Sheets provides the previously processed feedback records.

#### 3. Weekly Statistics

JavaScript calculates:

- Total feedback in the previous completed week (Monday to Sunday, IST).
- Comparison against the week before it.
- Category and severity distribution.
- Customer sentiment distribution.
- Frequently reported products and issue groups.
- Recurring customer problems.
- Pending manual reviews.
- Churn-risk reports.
- Critical and high-severity feedback.

#### 4. AI-Generated Insights

Aggregated statistics are passed to the AI insights stage to identify important observations, emerging patterns, and potential product improvements.

#### 5. Digest Generation and Delivery

The Build Digest Email JavaScript node generates a formatted HTML report containing statistics, comparisons, and AI-generated observations.

Gmail delivers the completed weekly digest to the configured recipients.

---

## 6. Workflow 3 - GitHub Issue Resolution Monitoring

**Objective:** Connect engineering issue progress with customer communication by monitoring GitHub issues and notifying affected customers when their reported problems are completed.

### 6.1 Workflow Architecture

```mermaid
flowchart TD
    A(["Every 15 Minutes"]) --> B["Read Open Tracked Issues"]
    B --> C["Get GitHub Issue Status"]
    C --> D{"Issue Closed?"}
    D -->|"No"| E["Check Again Next Run"]
    D -->|"Yes"| F{"Fixed and Not Yet Emailed?"}
    F -->|"Yes"| G["Email Customer"]
    F -->|"No"| H["Mark Closed in Sheet"]
    G --> H
```

### 6.2 Processing Pipeline

1. A scheduled trigger initiates resolution monitoring.
2. Google Sheets provides feedback records associated with tracked GitHub issues.
3. JavaScript extracts unique issue numbers.
4. GitHub retrieves the latest issue status.
5. GitHub issues are matched with their corresponding feedback records.
6. Closed issues are checked to determine whether they represent completed work.
7. Eligible customers receive resolution notifications.
8. Google Sheets is updated with the latest issue status and notification timestamp.

Processed rows are marked closed, so later runs skip them and customers are not emailed again.

This creates a feedback-to-resolution tracking process between customers and engineering teams.

---

## 7. Outage Spike Detection

Outage spike detection operates as part of Workflow 1.

**Objective:** Identify potential widespread product issues by detecting multiple independent customers reporting matching problems within a short period.

### 7.1 Detection Architecture

```mermaid
flowchart TD
    A["Processed Feedback"] --> B["Validate Feedback Type"]

    B --> C{"Bug or Complaint?"}

    C -->|"No"| D["Skip Detection"]
    C -->|"Yes"| E["Read Previous Reports"]

    E --> F["Filter Previous 1 Hour"]
    F --> G["Group Matching Issues"]
    G --> H["Count Unique Customers"]

    H --> I{"Three Different Customers?"}

    I -->|"No"| J["No Outage Alert"]
    I -->|"Yes"| K["Possible Outage Detected"]

    K --> L["Notify Engineering"]
```

### 7.2 Detection Logic

1. Processes eligible bug and complaint reports.
2. Examines reports received within the previous hour.
3. Groups reports using standardized issue classifications.
4. Applies product matching where relevant.
5. Counts unique customer email addresses.
6. Triggers an engineering alert when the current report brings the count to three different customers.

**Example:** If three different customers report login failures within one hour, FeedbackRadar identifies a potential widespread login issue and sends an engineering alert.

The alert includes the issue group, affected customer count, product information, and relevant feedback summary.

> **Note:** This mechanism identifies potential incidents through customer reporting patterns. It does not independently monitor application uptime or infrastructure health.

---

## 8. Technology Stack

| Technology | Role |
|---|---|
| n8n | Workflow automation, orchestration, and scheduling. |
| Google Gemini | Primary AI-powered feedback analysis. |
| Groq | Alternative AI processing provider. |
| JavaScript | Validation, business logic, repeat detection, escalation, and analytics. |
| Gmail API | Feedback collection and automated email notifications. |
| Google Sheets API | Feedback storage, customer history, and issue tracking. |
| GitHub API | Issue creation, comments, and resolution monitoring. |
| JSON | Structured AI responses and workflow data exchange. |
| Mermaid | Architecture and workflow documentation. |

---

## 9. Data Storage and Schema

Google Sheets acts as the central data store for processed feedback and issue-tracking information.

### 9.1 Feedback Record Structure

| Field | Description |
|---|---|
| `email_id` | Unique Gmail message identifier. |
| `thread_id` | Gmail conversation identifier. |
| `received_at` | Original email received timestamp. |
| `customer_email` | Customer email address. |
| `subject` | Original email subject. |
| `category` | Bug, feature, complaint, or praise. |
| `product` | Associated product or feature. |
| `severity` | Critical, high, medium, or low. |
| `sentiment` | Positive, neutral, or negative. |
| `summary` | Concise feedback summary. |
| `issue_group` | Standardized issue classification. |
| `churn_risk` | Explicit cancellation or switching intent. |
| `confidence` | AI classification confidence. |
| `review_required` | Manual review requirement. |
| `routed_to` | Assigned team or review destination. |
| `suggested_reply` | Suggested customer response. |
| `parse_error` | AI parsing or validation error indicator. |
| `processed_at` | Feedback processing timestamp. |
| `reproduction_steps` | Customer-reported reproduction steps. |
| `expected_result` | Expected application behaviour. |
| `actual_result` | Actual application behaviour. |
| `environment` | Reported device, browser, OS, or version. |
| `error_message` | Reported technical error. |
| `repeat_count` | Matching previous report count. |
| `escalated` | Escalation indicator. |
| `escalation_reason` | Reason for escalation. |
| `review_reason` | Explanation for manual review. |
| `review_status` | Manual review status. |
| `issue_status` | Tracked GitHub issue status. |
| `issue_number` | Associated GitHub issue number. |
| `notified_at` | Customer resolution notification timestamp. |

### 9.2 Data Handling Rules

- `email_id` is used for append-or-update operations.
- Original email timestamps are used for time-based analysis.
- Missing technical details are handled without assuming information customers did not provide.
- Review-required records maintain their review status.
- GitHub references connect feedback records with engineering issues.
- Closed status prevents repeated resolution emails.

---

## 10. AI Processing and Reliability

FeedbackRadar integrates Gemini and Groq to process customer feedback and generate structured outputs.

### 10.1 AI Responsibilities

| Task | Description |
|---|---|
| Classification | Identifies the primary feedback category. |
| Product Identification | Extracts the affected product or feature. |
| Severity Assessment | Evaluates the impact of reported problems. |
| Sentiment Analysis | Identifies customer sentiment. |
| Issue Grouping | Assigns standardized issue classifications. |
| Churn Detection | Identifies explicit cancellation or switching intent. |
| Bug Extraction | Extracts technical information from bug reports. |
| Suggested Reply | Generates a customer response draft. |
| Weekly Insights | Generates observations from aggregate statistics. |

### 10.2 Reliability Measures

- Gemini and Groq provide alternative AI processing paths.
- Successful outputs from both providers pass through a shared parsing stage.
- JavaScript validates categories, severity, sentiment, and required fields.
- Invalid AI output is flagged for manual review; failed AI calls follow the fallback path.
- Manual review acts as the final fallback when automated processing cannot produce a usable result.
- Spreadsheet-bound text is sanitized to reduce formula-injection risks.
- Gmail message IDs support duplicate record prevention.
- GitHub issue references support engineering issue tracking.
- Closed issue status prevents duplicate customer emails.

### 10.3 Models and Fallbacks

- **Gemini (`gemini-3.5-flash-lite`):** primary model, chosen for its free tier and suitability for short classification.
- **Groq (`openai/gpt-oss-20b`):** fallback from a separate provider.
- The brief suggests the Claude API. I used Gemini (free tier) with Groq as fallback to keep the project free to run.


| Failure | Behaviour |
|---|---|
| Gemini call fails | Groq processes the email |
| Both AI calls fail | Manual review record is created |
| Both weekly AI calls fail | Digest is still sent with statistics |
| GitHub issue creation fails | Flow continues without an issue link |

---

## 11. Installation and Setup

### Prerequisites

- Node.js and npm for local n8n installation.
- n8n Cloud or a self-hosted n8n instance.
- Google account with Gmail and Google Sheets access.
- Google Gemini API key.
- Groq API key.
- GitHub account and target repository.

### Step 1: Clone the Repository

```bash
git clone https://github.com/Gopika34/FeedbackRadar.git
cd FeedbackRadar
```

### Step 2: Start n8n

For a local installation:

```bash
npx n8n
```

Open the n8n editor:

```text
http://localhost:5678
```

Alternatively, use n8n Cloud.

### Step 3: Import Workflows

1. Open the n8n dashboard.
2. Select the workflow import option.
3. Import `workflow.json`.
4. Review node configurations and connections.
5. Verify the required integrations.

### Step 4: Configure Credentials

Configure the following credentials in n8n:

- Google Gemini API.
- Groq API.
- Gmail OAuth2.
- Google Sheets OAuth2.
- GitHub API.

### Step 5: Configure Integrations

Verify the following settings:

- Gmail feedback label and filters.
- Google Sheets spreadsheet and worksheet references.
- Gemini and Groq model connections.
- GitHub repository owner and name.
- Team notification recipients.
- Weekly digest recipient.
- Schedule trigger settings.
- Replace the `YOUR_SHEET_ID`, `YOUR_LABEL_ID` and `your-email` placeholders.

### Step 6: Test and Activate

Test the workflows using sample feedback emails covering different categories, severity levels, repeat reports, AI provider failures, and potential outage scenarios.

Verify classification, storage, notifications, GitHub integration, weekly reporting, and resolution monitoring before activating the workflows.

---

## 12. Security and Configuration

- External service credentials are managed through n8n's credential manager.
- Environment variables: `GENERIC_TIMEZONE` and `TZ` (both `Asia/Kolkata`) control scheduling. API keys are stored in n8n credentials.

### Security Practices

- Never hardcode API keys or access tokens in JavaScript nodes.
- Do not commit credentials or sensitive customer information.
- Review exported workflow JSON files before publishing.
- Use appropriate OAuth scopes and GitHub permissions.
- Protect self-hosted n8n encryption keys and deployment configuration.
- Avoid exposing customer information in public logs or reports.

The current architecture does not require a separate Python backend or `python-dotenv` configuration.

---

## Test Cases

| Input | Expected result |
|---|---|
| Login broken | Engineering alert and GitHub issue |
| Dark mode request | Product alert |
| Slow support complaint | Support alert |
| Praise | Logged only |
| Vague email | Manual review |
| 3 customers, same issue, 1 hour | Outage alert |
| Issue closed as completed | Customer emailed once |

---

## 13. Future Enhancements

Potential improvements include:

- Semantic issue matching using embeddings.
- Slack integration for team collaboration.
- Interactive feedback analytics dashboard.
- SLA and issue-resolution time tracking.
- Advanced cross-customer issue correlation.
- Product-level churn and sentiment analytics.

---

## Screenshots

### Feedback log (Google Sheets)
![Feedback log](screenshots/sheet.png)

### Auto-created GitHub issues
![GitHub issues](screenshots/issues.png)

### Engineering alert email
![Alert email](screenshots/alert.png)

### Weekly digest (sample run)
![Weekly digest](screenshots/digest.png)

---

## 14. Project Outcome

FeedbackRadar demonstrates how AI-powered analysis, workflow automation, and external API integrations can connect customer communication with engineering operations.

By combining structured feedback extraction, customer history analysis, severity escalation, GitHub issue management, outage spike detection, resolution monitoring, and weekly analytics, the system establishes an automated process from **customer feedback to engineering action and resolution communication**.

**Repository:** [Gopika34/FeedbackRadar](https://github.com/Gopika34/FeedbackRadar)

**Core Technologies:** n8n · Google Gemini · Groq · JavaScript · Gmail · Google Sheets · GitHub
