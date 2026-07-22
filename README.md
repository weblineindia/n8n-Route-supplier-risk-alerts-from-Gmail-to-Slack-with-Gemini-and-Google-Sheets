# Supplier Email Sentiment Analysis & AI Engagement Strategy with Gmail, Google Gemini, Slack & Google Sheets

## Quick Overview

This workflow monitors incoming Gmail messages from suppliers, uses Google Gemini to analyze sentiment and relationship risk, generates an AI-powered engagement strategy for risky emails, sends alerts to Slack, and logs the complete analysis to Google Sheets for historical tracking and reporting.

---

## How it works

1. Runs every minute and monitors a Gmail inbox for new incoming supplier emails.
2. Filters out irrelevant emails such as newsletters, unsubscribe messages, auto-replies, and no-reply senders.
3. Extracts important email details including sender, subject, and email snippet, then prepares the content for AI analysis.
4. Sends the email content to Google Gemini, which returns structured sentiment analysis including sentiment score, sentiment label, urgency, intent, key concern, deterioration risk, and overall relationship trend.
5. Evaluates the AI response and identifies high-risk supplier communications based on sentiment score and deterioration risk.
6. Uses Google Gemini again to generate a personalized supplier engagement strategy including recommended actions, a draft response opening, and suggested follow-up timeline.
7. Sends a formatted Slack alert for high-risk supplier communications.
8. Appends the complete analysis, sentiment details, engagement strategy, and AI recommendations to Google Sheets for reporting and future analysis.

---

## Setup

1. Connect your Gmail OAuth2 credentials and configure the Gmail Trigger node to monitor the inbox receiving supplier communications.
2. Add Google Gemini API credentials for both the sentiment analysis and engagement strategy generation nodes.
3. Connect Slack OAuth2 credentials and choose the destination user or channel for supplier risk alerts.
4. Connect Google Sheets OAuth2 credentials and configure the spreadsheet and worksheet used to store supplier interaction logs.
5. Review the sentiment score thresholds and deterioration risk logic if you want to customize when alerts should be triggered.

---

## Requirements

- **[n8n account (Self-hosted or Cloud)](https://n8n.partnerlinks.io/om1efg2qgvwi)**
- Gmail account with OAuth2 credentials
- Google Gemini API credentials
- Slack workspace with OAuth2 credentials
- Google Sheets account
- Google Sheets spreadsheet for interaction logging

---

## Customization

You can easily adapt this workflow to your business requirements.

- **Gmail Trigger**
  - Change polling frequency.
  - Monitor multiple inboxes.
  - Apply Gmail labels or filters.

- **Email Filtering**
  - Add or remove filtering rules.
  - Include specific supplier domains only.
  - Ignore internal emails.

- **Gemini AI Prompt**
  - Add additional analysis fields.
  - Change response format.
  - Include custom business context.

- **Risk Detection Logic**
  - Adjust sentiment score thresholds.
  - Modify deterioration risk conditions.
  - Add custom escalation rules.

- **Slack Notifications**
  - Send alerts to channels instead of users.
  - Customize message formatting.
  - Mention specific team members automatically.

- **Google Sheets Logging**
  - Add additional reporting columns.
  - Log AI confidence scores.
  - Store supplier categories and priorities.

---

## Additional Info

### Who's It For

- Procurement teams
- Vendor management teams
- Supplier relationship managers
- Operations teams
- Customer success teams
- Businesses managing supplier communications
- Organizations implementing AI-powered communication monitoring

---

## Add-Ons & Enhancements

- Automatic supplier email replies
- Salesforce or HubSpot CRM integration
- Microsoft Teams notifications
- Dashboard reporting with Power BI or Looker Studio
- Multi-language email analysis
- Historical sentiment trend analysis
- Supplier risk scoring dashboards
- Automated ticket creation in Jira or ServiceNow

---

## Use Case Examples

1. Detect supplier complaints before they become critical.
2. Monitor vendor relationship health automatically.
3. Identify urgent procurement issues from supplier emails.
4. Track supplier sentiment over time.
5. Prioritize supplier communications requiring immediate attention.
6. Build a historical supplier relationship database.
7. Improve supplier response quality using AI-generated recommendations.

There are many additional use cases depending on your procurement workflow and communication process.

---

## Troubleshooting Guide

| Issue | Possible Cause | Solution |
|--------|----------------|----------|
| Gmail trigger not detecting emails | Gmail OAuth credentials expired | Reconnect Gmail credentials |
| AI analysis fails | Google Gemini API issue | Verify API credentials, quota, and model configuration |
| Invalid AI response | Response is not valid JSON | Update the AI prompt to enforce structured JSON output |
| Slack notification not sent | Incorrect Slack credentials or destination | Verify Slack OAuth credentials and channel/user configuration |
| Google Sheets not updating | Incorrect spreadsheet or worksheet configuration | Verify spreadsheet ID, worksheet name, and permissions |
| Workflow stops unexpectedly | Node execution failure | Review workflow execution logs and retry failed nodes |
| Engagement strategy is empty | AI parsing or prompt mismatch | Verify structured output parser and AI prompt |

---

## Need Help?

If you need help customizing this workflow, integrating it with your supplier management ecosystem, or extending it with AI-powered relationship monitoring, automated responses, CRM integration, and advanced analytics, our **WeblineIndia** team is ready to assist.

Explore our **[Process Automation Solutions](https://www.weblineindia.com/process-automation-solutions.html)** or connect with our **[n8n workflow development experts](https://www.weblineindia.com/n8n-automation/)** to build, customize, and scale your business automation with confidence.
