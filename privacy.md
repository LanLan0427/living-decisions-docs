---
title: Living Decisions — Privacy Policy
---

# Privacy Policy

**Last updated:** December 12, 2026

Living Decisions ("the app") is a Forge app for Jira, built by LanLan Dev for Atlassian Codegeist 2026. This policy explains what the app stores, where, and for how long.

## What the app stores

The app stores the following in your site's app storage:

- **Decision records** that users create in Jira: title, decision text, rationale, premises, rejected alternatives, scope (components, labels, keywords), status, history, the keys of source issues, and short quotes from those issues' descriptions or comments.
- **Atlassian account IDs:**
  - the account ID of each decision's **owner** (the user who created it)
  - the account IDs of the users who changed a decision, shown in its history
  - the account ID of the administrator who last changed the AI settings

  The app does not store names, email addresses, avatars or any other profile data. Names are shown by Jira at display time.
- **App settings and usage counters:** AI on/off, monthly limit, chosen models, and the number of AI calls and tokens used per month.

## Where it is stored

- All data is stored in Atlassian's Forge hosted storage for your site.
- The app runs entirely on Atlassian's Forge platform. It has no servers of its own and does not send data outside Atlassian.

## AI features

- AI features are **off by default**.
- When a Jira administrator turns them on, the app sends issue text (summary, description and recent comments) to Atlassian's Forge LLM service:
  - to draft a decision when a user asks for it
  - to check AI-watched premises when a related issue is created or updated
- These requests are processed by Atlassian under Atlassian's terms. The app does not send data to any other AI provider.

## What the app does in Jira

- It reads issues and comments that the acting user (or, for background checks, the app) is allowed to see.
- It may create "Decision review" issues and add comments when a premise stops holding.
- It does not edit or transition existing issues.

## Retention and deletion

- **Decision records** are kept until a user deletes the decision on the Decisions page, or until the app is uninstalled.
- **Uninstall:** Atlassian deletes the app's hosted storage according to Forge data retention rules.
- **Closed Atlassian accounts:** once a week the app reports the account IDs it stores to Atlassian, using Atlassian's personal data reporting API. When Atlassian reports an account as closed, the app removes that account ID from all stored records: the owner field and the history entries are cleared. The decision text itself is kept, because it belongs to the team.
- **Monthly AI usage counters** contain no personal data.

## Your choices

- Jira administrators can turn AI features off at any time in the app's AI settings.
- Users can delete decisions they no longer want to keep.
- For other requests, contact us as described below.

## Contact

Please [open an issue](https://github.com/LanLan0427/living-decisions-docs/issues) in this repository. Do not include confidential information in a public issue.
