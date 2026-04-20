# Combined Start and Blocker Handler

## Overview

This automation lets team members **start tasks and report blockers directly from Slack or email links**, with everything syncing back to Jira automatically. When someone clicks a "Start Task" button, it transitions the Jira issue to In Progress, adds a comment, and notifies the team on Slack. When someone clicks "Report Blocker", it shows a web form to describe the issue, then adds a blocker comment to Jira, labels the ticket as BLOCKED, and alerts the team. It also validates that only the assigned person can take action on a task.

## How It Works

```
Webhook (GET/POST) -> Extract Data -> Validate Assignee -> Route by Action Type -> Update Jira + Notify Slack -> Respond with HTML
```

### Workflow Diagram

```mermaid
flowchart TD
    A["Webhook GET\nButton click"] --> C["Extract Data"]
    B["Webhook POST\nForm submission"] --> C
    C --> D["Get Jira Assignee"]
    D --> E["Validate User"]
    E --> F{"Valid User?"}
    F -- "No" --> G["Access Denied Page"]
    F -- "Yes" --> H{"Action Type?"}
    H -- "start" --> I["Jira: Transition to In Progress"]
    I --> J["Jira: Add Start Comment"]
    J --> K["Slack: Notify Team"]
    K --> L["Success Page"]
    H -- "blocker" --> M["Show Blocker Form"]
    H -- "submit_blocker" --> N["Jira: Add Blocker Comment"]
    N --> O["Jira: Add BLOCKED Label"]
    O --> P["Slack: Alert Team"]
    P --> Q["Blocker Submitted Page"]

    style A fill:#1B3A4B,color:#fff
    style B fill:#1B3A4B,color:#fff
    style E fill:#3D5A80,color:#fff
    style F fill:#4A6D7C,color:#fff
    style I fill:#2C5F7C,color:#fff
    style K fill:#2C5F7C,color:#fff
    style N fill:#2C5F7C,color:#fff
    style P fill:#2C5F7C,color:#fff
    style L fill:#274C36,color:#fff
    style Q fill:#274C36,color:#fff
```

### Workflow Steps

1. **Webhooks** - Two endpoints: GET for button clicks (start/blocker), POST for blocker form submissions.
2. **Extract Data** - Parses action type, issue key, Slack user ID, assignee name, task title, and channel from query params or POST body.
3. **Get Current Assignee from Jira** - Fetches the current assignee of the Jira issue to validate permissions.
4. **Validate User Is Assignee** - Compares the clicked user's ID against the Jira assignee. POST requests (form submissions) skip validation since they were already validated on button click.
5. **Route by Action Type:**
   - **Start Task** - Transitions Jira to "In Progress", adds a timestamped comment, notifies Slack, returns a success HTML page.
   - **Show Blocker Form** - Returns an HTML form where the user describes the blocker.
   - **Submit Blocker** - Adds a blocker comment to Jira, labels the issue as "BLOCKED", notifies Slack with details, returns a confirmation page.
6. **Access Denied** - If the user is not the assignee, returns an HTML page explaining they can't perform this action.

## Nodes

| Node | Type |
|------|------|
| Webhook (GET) | Webhook Trigger |
| Webhook1 (POST) | Webhook Trigger |
| Extract Data | JavaScript Function |
| Get Current Assignee from Jira | HTTP Request (Jira API) |
| Validate User Is Assignee | JavaScript Code |
| IF Start Task / IF Show Blocker / IF Submit Blocker | Conditional (If) |
| Update Jira to In Progress | HTTP Request (Jira transitions) |
| Add Start/Blocker Comment to Jira | HTTP Request / Jira node |
| Add BLOCKED Label to Jira | HTTP Request (Jira PUT) |
| Notify Slack - Start/Blocker | HTTP Request (Slack API) |
| Respond nodes (x4) | Webhook Response (HTML pages) |

## Integrations

- **Jira** - Task transitions, comments, and labels
- **Slack** - Team notifications for task starts and blockers

## Setup

1. Import `Combined_Start_Blocker_Handler.json` into your n8n instance.
2. Update credentials for Jira and Slack.
3. Update the Slack channel ID in the notification nodes.
4. Update the Jira transition ID (currently "31" for In Progress) if your Jira workflow uses different IDs.
5. Activate the workflow and use the webhook URLs in your Slack messages or notification buttons.
