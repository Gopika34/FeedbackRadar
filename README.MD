# FeedbackRadar
### AI-Powered Customer Feedback Intelligence & Issue Management

[![Automation](https://img.shields.io/badge/Automation-n8n-orange)](https://n8n.io/)
[![AI](https://img.shields.io/badge/AI-Gemini%20%7C%20Groq-blue)](https://groq.com/)
[![Language](https://img.shields.io/badge/Logic-JavaScript-yellow)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Integrations](https://img.shields.io/badge/Integrations-Gmail%20%7C%20Sheets%20%7C%20GitHub-green)](https://github.com/)

FeedbackRadar is an AI-powered customer feedback intelligence and issue management automation system that transforms unstructured customer emails into structured, actionable product insights.

Built using **n8n, Google Gemini, Groq, JavaScript, Gmail, Google Sheets, and GitHub**, the system automates customer feedback classification, severity assessment, intelligent team routing, recurring issue detection, GitHub issue management, and feedback analytics.

It helps engineering, product, and support teams identify important customer problems, prioritize recurring issues, and maintain visibility throughout the issue resolution lifecycle.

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
9. [Database Design](#9-database-design)
10. [AI Processing and Model Configuration](#10-ai-processing-and-model-configuration)
11. [Installation and Setup](#11-installation-and-setup)
12. [Credentials and Environment Configuration](#YOUR_SHEET_ID)
13. [Reliability and Error Handling](#13-reliability-and-error-handling)
14. [Future Enhancements](#14-future-enhancements)

---

## 1. Project Overview

Customer feedback frequently arrives through emails containing unstructured descriptions of bugs, feature requests, complaints, and suggestions.

Manually reviewing these messages, identifying their severity, assigning them to teams, and tracking their resolution can be time-consuming.

FeedbackRadar addresses this challenge through an automated AI-driven workflow.

### Project Objectives

- Convert unstructured customer emails into structured feedback records.
- Classify feedback using large language models.
- Identify severity, sentiment, product, and potential churn risk.
- Detect recurring customer issues and escalate important reports.
- Automatically route feedback to relevant teams.
- Create and maintain GitHub issues for high-priority bugs.
- Identify potential widespread issues through customer reporting patterns.
- Track issue resolution and notify affected customers.
- Generate weekly reports containing actionable feedback insights.

### End-to-End Processing

```mermaid
flowchart TD
    A["Customer Feedback"] --> B["Email Collection"]
    B --> C["AI Classification"]
    C --> D["Data Validation"]
    D --> E["Customer History Analysis"]
    E --> F["Severity and Escalation"]
    F --> G[("Google Sheets")]
    G --> H["Team Notifications"]
    F --> I["GitHub Issue Management"]
    F --> J["Outage Detection"]
    I --> K["Issue Resolution Monitoring"]
    K --> L["Customer Follow-up"]
    G --> M["Weekly Analytics"]
    M --> N["Weekly Email Digest"]
```

---

## 2. Key Features

| Feature | Description |
|---|---|
| AI Feedback Classification | Categorizes customer emails into bugs, feature requests, complaints, and praise. |
| Multi-Provider AI Integration | Integrates Google Gemini and Groq for AI-powered processing. |
| Severity Assessment | Classifies issues as critical, high, medium, or low. |
| Sentiment Analysis | Identifies positive, neutral, and negative customer sentiment. |
| Bug Information Extraction | Extracts reproduction steps, expected results, actual results, environment, and error messages. |
| Confidence-Based Review | Flags uncertain or incomplete AI classifications for human review. |
| Customer Churn Detection | Identifies explicit cancellation or switching intent. |
| Intelligent Team Routing | Routes feedback to engineering, product, and support teams. |
| Repeat Customer Detection | Identifies recurring reports from the same customer within a 30-day window. |
| Automatic Severity Escalation | Escalates recurring issues based on customer history and churn signals. |
| GitHub Integration | Creates issues or adds comments to matching existing issues. |
| Outage Spike Detection | Detects three different customers reporting the same issue within one hour. |
| Resolution Monitoring | Tracks GitHub issue status and sends customer notifications when issues are completed. |
| Weekly Analytics | Generates feedback statistics, comparisons, and AI-assisted insights. |

---

## 3. System Architecture

FeedbackRadar follows a modular workflow architecture using n8n as the central orchestration platform.

The system consists of three primary automation workflows, with outage detection operating as part of the customer feedback processing pipeline.

### 3.1 High-Level Architecture

```mermaid
flowchart TB
    subgraph INPUT["INPUT LAYER"]
        A["Customer Emails"]
        B["Gmail"]
    end

    subgraph AI["AI PROCESSING LAYER"]
        C["Email Normalization"]
        D["Google Gemini"]
        E["Groq"]
        F["AI Response Parsing"]
        G["Classification Validation"]
    end

    subgraph LOGIC["BUSINESS LOGIC LAYER"]
        H["Customer History Analysis"]
        I["Severity Escalation"]
        J["Team Routing"]
        K["Outage Spike Detection"]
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
        R["Weekly Email Digest"]
    end

    A --> B --> C
    C --> D
    C --> E
    D --> F
    E --> F
    F --> G --> H --> I
    I --> L
    I --> J
    I --> K
    J --> M
    I --> N
    K --> M
    L --> O
    O --> M
    L --> P --> Q --> R

    style AI fill:#eaf2ff,stroke:#3974c6,color:#172b4d
    style DATA fill:#e9f8ef,stroke:#31965c,color:#173d29
    style ANALYTICS fill:#f3edff,stroke:#8055bf,color:#33204e
```

*The Gemini and Groq branches represent the AI provider integrations; their actual execution and fallback order depend on the configured n8n model connections.*

### 3.2 Architecture Layers

| Layer | Responsibility |
|---|---|
| Input Layer | Collects incoming customer feedback through Gmail. |
| AI Processing Layer | Uses Gemini and Groq integrations for AI-powered analysis. |
| Business Logic Layer | Handles classification validation, customer history, escalation, and routing. |
| Data Layer | Maintains structured feedback records in Google Sheets. |
| Integration Layer | Connects Gmail notifications and GitHub issue management. |
| Analytics Layer | Calculates weekly statistics and generates feedback insights. |

---

## 4. Workflow 1 - Customer Feedback Intelligence

**Objective:** Automatically process incoming customer emails, extract meaningful information, identify recurring issues, and route feedback to the appropriate teams.

### Architecture Diagram

```mermaid
flowchart TD
    A(["Gmail Trigger"]) --> B["Get a Message"]
    B --> C["Normalize Email"]
    C --> D["AI Model Processing"]
    D --> E["Parse AI Output"]
    E --> F["Validate Classification"]
    F --> G["Read Customer History"]
    G --> H["Apply Repeat and Escalation Logic"]
    H --> I["Save / Update Google Sheets"]

    H --> J["Outage Spike Detection"]
    I --> K{"Team Routing"}

    K -->|Bug| L["Engineering Notification"]
    K -->|Feature| M["Product Notification"]
    K -->|Complaint| N["Support Notification"]
    K -->|Praise| O["No Team Alert"]
    K -->|Manual Review| P["Human Review"]

    L --> Q{"High or Critical?"}
    Q -->|Yes| R["Check Existing GitHub Issue"]
    R --> S{"Matching Issue Exists?"}
    S -->|Yes| T["Add Comment"]
    S -->|No| U["Create GitHub Issue"]
    T --> V["Update Issue Reference"]
    U --> V
    V --> I

    style D fill:#dbeafe,stroke:#2563eb,color:#111827
    style H fill:#fef3c7,stroke:#d97706,color:#111827
    style I fill:#dcfce7,stroke:#16a34a,color:#111827
```

### Processing Pipeline

**Step 1: Email Collection**

- Gmail Trigger monitors incoming emails with the configured feedback label.
- Get a Message retrieves the complete email.
- Normalize Email extracts:
  - Email ID
  - Thread ID
  - Sender address
  - Subject
  - Message body
  - Received timestamp

**Step 2: AI-Powered Analysis**

The email content is passed to the configured AI model integration.

The AI analyzes the customer message and generates structured JSON containing:

- `category`
- `product`
- `severity`
- `sentiment`
- `summary`
- `issue_group`
- `churn_risk`
- `confidence`
- `review_required`
- `suggested_reply`
- `reproduction_steps`
- `expected_result`
- `actual_result`
- `environment`
- `error_message`

**Step 3: Classification Validation**

The Parse AI Output JavaScript node:

- Parses the model response.
- Validates allowed category, severity, sentiment, and issue-group values.
- Detects invalid or incomplete responses.
- Identifies low-confidence classifications.
- Generates reasons for manual review.
- Sanitizes spreadsheet-bound text to prevent formula injection.

**Step 4: Customer History Analysis**

The workflow retrieves previous reports from the feedback database.

It compares incoming feedback against customer history to identify recurring problems.

- Examines a 30-day history window.
- Identifies matching customer reports.
- Tracks repeat counts.
- Escalates severity when recurring problems are detected.
- Considers explicit churn signals during escalation.

**Step 5: Feedback Storage**

The processed record is inserted or updated in Google Sheets.

The Gmail `email_id` is used as the matching key to prevent duplicate records for the same email.

**Step 6: Intelligent Team Routing**

| Feedback Category | Destination |
|---|---|
| Bug | Engineering |
| Feature Request | Product |
| Complaint | Support Lead |
| Praise | No notification |
| Uncertain Classification | Manual Review |

**Step 7: GitHub Issue Management**

High and critical severity bug reports can be linked to GitHub issues.

The workflow:

1. Checks for a matching existing issue.
2. Adds a comment when an appropriate issue already exists.
3. Creates a new issue when no matching issue is found.
4. Stores the GitHub issue reference for further tracking.

---

## 5. Workflow 2 - Weekly Feedback Digest

**Objective:** Generate a weekly report that helps teams understand customer feedback trends, recurring problems, and product risks.

### Architecture Diagram

```mermaid
flowchart TD
    A(["Every Monday - 9 AM"]) --> B["Read Feedback Log"]
    B --> C["Calculate Weekly Statistics"]

    C --> D["Feedback Category Analysis"]
    C --> E["Severity and Sentiment Analysis"]
    C --> F["Recurring Issue Analysis"]
    C --> G["Churn and Urgent Feedback"]

    D --> H["Prepare Aggregate Insights"]
    E --> H
    F --> H
    G --> H

    H --> I["AI Weekly Insights"]
    I --> J["Build HTML Digest"]
    J --> K["Send Weekly Email"]

    style C fill:#dbeafe,stroke:#2563eb,color:#111827
    style I fill:#ede9fe,stroke:#7c3aed,color:#111827
    style K fill:#dcfce7,stroke:#16a34a,color:#111827
```

### Processing Pipeline

**Step 1: Scheduled Execution**

The Schedule Trigger executes the workflow every Monday at 9 AM.

**Step 2: Retrieve Feedback**

Google Sheets retrieves the previously processed customer feedback records.

**Step 3: Calculate Weekly Statistics**

JavaScript processes the records and calculates:

- Total feedback received in the last seven days.
- Comparison against the previous seven days.
- Feedback distribution by category.
- Severity distribution.
- Sentiment distribution.
- Top reported products.
- Most frequent issue groups.
- Recurring customer problems.
- Pending manual reviews.
- Churn-risk reports.
- Critical and high-severity feedback.

**Step 4: AI-Generated Insights**

The weekly insights stage uses aggregate statistics to generate observations and recommendations for the product team.

Potential outputs include:

- Weekly headline.
- Key feedback observations.
- Emerging issue patterns.
- Suggested areas of product improvement.

**Step 5: HTML Report Generation**

The Build Digest Email JavaScript node generates a formatted HTML report containing weekly statistics, comparisons, and insights.

**Step 6: Email Delivery**

Gmail sends the completed weekly digest to the configured recipients.

---

## 6. Workflow 3 - GitHub Issue Resolution Monitoring

**Objective:** Monitor GitHub issues created from customer feedback and automatically inform affected customers when their reported problems are resolved.

### Architecture Diagram

```mermaid
flowchart TD
    A(["Scheduled Trigger"]) --> B["Read Tracked Issues"]
    B --> C["Extract GitHub Issue Numbers"]
    C --> D["Retrieve GitHub Issue Status"]
    D --> E["Match Feedback Records"]

    E --> F{"Issue Closed?"}

    F -->|No| G["Continue Monitoring"]
    F -->|Yes| H{"Closed as Completed?"}

    H -->|No| I["Update Issue Status"]
    H -->|Yes| J["Check Notification Status"]

    J --> K["Send Resolution Email"]
    K --> L["Update Google Sheets"]

    G --> L
    I --> L

    style D fill:#dbeafe,stroke:#2563eb,color:#111827
    style K fill:#dcfce7,stroke:#16a34a,color:#111827
```

### Processing Pipeline

1. A scheduled trigger initiates resolution monitoring.
2. Google Sheets provides records associated with tracked GitHub issues.
3. JavaScript extracts the unique issue numbers.
4. GitHub API retrieves the latest status of each issue.
5. The workflow matches GitHub issues with their corresponding feedback records.
6. Closed issues are checked for completion status.
7. Customers associated with completed issues receive resolution notifications.
8. Google Sheets is updated with the latest issue status and notification timestamp.

The notification process checks existing notification records to avoid repeatedly notifying the same customer about the same issue.

This creates a feedback loop between customer reporting, engineering issue tracking, and customer communication.

---

## 7. Outage Spike Detection

Outage spike detection is an additional capability integrated into the customer feedback processing workflow.

**Objective:** Identify possible widespread product problems by detecting multiple independent customers reporting the same issue within a short period.

### Architecture Diagram

```mermaid
flowchart TD
    A["Processed Feedback"] --> B["Validate Feedback Type"]
    B --> C{"Bug or Complaint?"}
    C -->|No| D["Skip Detection"]
    C -->|Yes| E["Check Previous Reports"]

    E --> F["Filter Last 1 Hour"]
    F --> G["Group by Issue Type"]
    G --> H["Count Unique Customers"]

    H --> I{"Three Different Customers?"}
    I -->|No| J["No Outage Alert"]
    I -->|Yes| K["Possible Outage Detected"]

    K --> L["Send Engineering Alert"]

    style K fill:#fee2e2,stroke:#dc2626,color:#111827
    style L fill:#fef3c7,stroke:#d97706,color:#111827
```

### Detection Logic

The detection mechanism:

1. Processes eligible bug and complaint reports.
2. Filters reports received within the previous hour.
3. Groups reports using standardized issue classifications.
4. Applies product matching for broad issue groups.
5. Counts unique customer email addresses.
6. Sends an engineering notification when the current report brings the count to exactly three different customers.

### Example

If three different customers report login failures within one hour, FeedbackRadar identifies a possible widespread login problem and sends an alert to the engineering team.

The alert includes the relevant issue group, affected customer count, product information, and feedback summary.

**Important:** This mechanism identifies a possible outage from customer feedback patterns. It does not independently verify application uptime or infrastructure health.

---

## 8. Technology Stack

| Technology | Role |
|---|---|
| **n8n** | Workflow automation, orchestration, scheduling, and integration management. |
| **Google Gemini** | AI-powered customer feedback analysis and classification. |
| **Groq** | Additional AI model provider for language-model processing. |
| **JavaScript** | Data normalization, validation, repeat detection, escalation, outage detection, and analytics. |
| **Gmail API** | Customer feedback collection and automated email notifications. |
| **Google Sheets API** | Structured feedback storage, customer history, and issue tracking. |
| **GitHub API** | Issue creation, comments, and issue resolution monitoring. |
| **JSON** | Structured AI responses and workflow data exchange. |
| **Mermaid** | System architecture and workflow documentation. |

---

## 9. Database Design

Google Sheets is used as the central feedback database.

The primary `Feedback` worksheet maintains customer feedback, AI analysis results, escalation information, manual review status, and GitHub issue references.

### 9.1 Feedback Database Schema

| Column | Description |
|---|---|
| `email_id` | Unique Gmail message identifier and matching key. |
| `thread_id` | Gmail conversation/thread identifier. |
| `received_at` | Original email received timestamp. |
| `customer_email` | Email address of the customer. |
| `subject` | Original email subject. |
| `category` | Bug, feature, complaint, or praise. |
| `product` | Product or feature associated with the feedback. |
| `severity` | Critical, high, medium, or low. |
| `sentiment` | Positive, neutral, or negative. |
| `summary` | Concise AI-generated feedback summary. |
| `issue_group` | Standardized issue classification. |
| `churn_risk` | Indicates explicit cancellation or switching intent. |
| `confidence` | AI classification confidence level. |
| `review_required` | Indicates whether manual review is necessary. |
| `routed_to` | Team or review destination. |
| `suggested_reply` | Suggested response to the customer. |
| `parse_error` | Indicates whether AI response parsing failed. |
| `processed_at` | Timestamp when feedback was processed. |
| `reproduction_steps` | Customer-reported steps to reproduce a bug. |
| `expected_result` | Expected application behaviour. |
| `actual_result` | Actual application behaviour. |
| `environment` | Reported browser, OS, device, or app version. |
| `error_message` | Customer-reported error message. |
| `repeat_count` | Number of matching previous reports. |
| `escalated` | Indicates whether the issue was escalated. |
| `escalation_reason` | Reason for severity escalation. |
| `review_reason` | Explanation for requiring manual review. |
| `review_status` | Manual review status, such as pending. |
| `issue_status` | Tracked GitHub issue status. |
| `notified_at` | Timestamp of customer resolution notification. |
| `issue_number` | Associated GitHub issue number. |

### 9.2 Data Processing Rules

- `email_id` is used for append-or-update operations.
- Non-bug feedback does not require bug-specific reproduction fields.
- Missing bug details are represented as `unknown` where applicable.
- Feedback requiring human review receives a pending review status.
- GitHub issue references connect customer feedback with engineering work.
- Issue notification timestamps help prevent duplicate customer follow-ups.

---

## 10. AI Processing and Model Configuration

FeedbackRadar integrates two AI model providers:

- **Google Gemini**
- **Groq**

These integrations provide access to language models for processing unstructured customer feedback.

### AI Processing Responsibilities

| Processing Task | Description |
|---|---|
| Classification | Identifies the primary feedback category. |
| Product Identification | Extracts the affected product or feature. |
| Severity Assessment | Evaluates the impact of reported problems. |
| Sentiment Analysis | Identifies customer sentiment. |
| Issue Grouping | Assigns standardized issue labels. |
| Churn Detection | Detects explicit cancellation or switching intent. |
| Bug Extraction | Extracts technical details from bug reports. |
| Suggested Reply | Generates a polite, non-committal response. |
| Weekly Insights | Generates observations from aggregate feedback statistics. |

### Classification Categories

| Category | Meaning |
|---|---|
| `bug` | Technical malfunction or product defect. |
| `feature` | Request for new functionality or enhancement. |
| `complaint` | Customer dissatisfaction without a clearly identified defect or feature request. |
| `praise` | Primarily positive customer feedback. |

### Severity Levels

| Severity | Meaning |
|---|---|
| Critical | Major outage, data loss, security issue, or widespread failure. |
| High | Important functionality is broken and significantly affects usage. |
| Medium | An issue exists but a reasonable workaround is available. |
| Low | Minor inconvenience, suggestion, praise, or non-urgent request. |

### Confidence-Based Review

The classification process uses three confidence levels:

- High: Main category, product, and relevant details are clear.
- Medium: Main intent is clear, but some details are ambiguous.
- Low: Important information is missing, unclear, or contradictory.

Low-confidence results and invalid model responses are routed for manual review.

---

## 11. Installation and Setup

### Prerequisites

- Node.js and npm for running n8n locally, if using the local installation method.
- An n8n Cloud account or self-hosted n8n instance.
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

Open:

```text
http://localhost:5678
```

Alternatively, sign in to your n8n Cloud account.

### Step 3: Import the Workflow

1. Open the n8n dashboard.
2. Select the workflow import option.
3. Import the exported `workflow.json` file.
4. Review the imported nodes and connections.
5. Confirm that all required integrations are available.

### Step 4: Configure AI Providers

Configure the required model-provider credentials in n8n:

- Google Gemini API credentials.
- Groq API credentials.

Select the intended models and verify the corresponding connections in the workflow.

### Step 5: Configure Other Integrations

Configure:

- Gmail OAuth2 credentials.
- Google Sheets OAuth2 credentials.
- GitHub API credentials.

### Step 6: Configure Workflow Settings

Verify the following:

- Gmail feedback label and filters.
- Google Sheets spreadsheet and worksheet.
- Gemini and Groq model settings.
- GitHub repository owner and repository name.
- Team notification recipients.
- Weekly digest recipient.
- Schedule trigger settings.

### Step 7: Test the System

Send sample feedback emails representing:

- Bug reports.
- Feature requests.
- Complaints.
- Praise.
- Repeated customer issues.
- High and critical severity problems.
- Possible outage scenarios.

Verify that:

1. AI classification is correct.
2. Feedback is stored in Google Sheets.
3. Manual review is triggered when necessary.
4. Notifications reach the correct teams.
5. GitHub issues are created or updated correctly.
6. Weekly reports are generated.
7. Resolution notifications are sent when appropriate.

### Step 8: Activate the Workflows

Once testing is complete, activate the required workflows and verify that scheduled executions are running correctly.

---

## 12. Credentials and Environment Configuration

FeedbackRadar currently uses n8n-managed credentials for external service authentication.

It does not require a separate Python backend or `python-dotenv` configuration.

| Credential | Purpose |
|---|---|
| Google Gemini API Key | Access to Gemini models. |
| Groq API Key | Access to Groq-hosted models. |
| Gmail OAuth2 | Reading customer emails and sending notifications. |
| Google Sheets OAuth2 | Reading and updating feedback records. |
| GitHub API Token | Creating issues, adding comments, and retrieving issue status. |

### Security Practices

- Store credentials securely using n8n's credential manager.
- Never hardcode API keys or access tokens in JavaScript nodes.
- Never commit private credentials to GitHub.
- Review exported workflow JSON before publishing.
- Use appropriate repository permissions and API scopes.
- Avoid exposing customer information in public logs or reports.

**Note:** If self-hosting n8n, its encryption key and deployment configuration should also be secured independently.

---

## 13. Reliability and Error Handling

FeedbackRadar incorporates several safeguards to improve processing reliability.

| Area | Safeguard |
|---|---|
| AI Output | JSON parsing and allowed-value validation. |
| Classification | Manual review for uncertain results. |
| Missing Information | Explicit handling of unknown or incomplete values. |
| Duplicate Feedback | Gmail message ID-based matching. |
| Spreadsheet Security | Formula-injection protection. |
| Repeat Reports | Customer history-based issue tracking. |
| GitHub Integration | Existing issue checks before issue creation. |
| Customer Notifications | Notification status tracking. |
| Weekly Analytics | Fallback handling for AI insight parsing failures. |

The system also separates customer-provided content from processing instructions to reduce the risk of prompt injection through incoming emails.

---

## 14. Future Enhancements

Potential improvements include:

- Semantic similarity-based issue matching using embeddings.
- Slack integration for real-time team collaboration.
- Interactive feedback analytics dashboard.
- SLA and issue-resolution time tracking.
- Advanced customer feedback trend detection.
- Product-level sentiment and churn analytics.
- Expanded MCP integrations for developer-tool automation.
- More advanced duplicate detection across different customers.

---

## Project Outcome

FeedbackRadar demonstrates the practical application of AI, workflow automation, and external API integrations to solve a real-world customer feedback management problem.

By combining AI-based classification, customer-history analysis, automated team routing, GitHub issue management, outage detection, resolution monitoring, and weekly analytics, it transforms unstructured customer communication into actionable engineering and product intelligence.

The system aims to reduce manual feedback triage, improve issue visibility, and create a more consistent feedback-to-resolution process.

---

**Repository:** [Gopika34/FeedbackRadar](https://github.com/Gopika34/FeedbackRadar)

**Core Technologies:** n8n · Google Gemini · Groq · JavaScript · Gmail · Google Sheets · GitHub