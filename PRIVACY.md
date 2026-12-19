# Sponge Count privacy policy

Last updated: 18 December 2026

Sponge Count is a Jira Cloud app built on Atlassian Forge. It runs entirely on Atlassian's infrastructure. It sends no data to any server outside Atlassian, and the developer cannot access your data.

## What it stores

The app uses Forge storage inside your Atlassian site to keep:

- **Temporary changes** found on incidents: the issue key, what changed, the system, how to undo it, a category, the quote from the comment it came from, and timestamps.
- **Atlassian account IDs** of the person who wrote the comment, the person who resolved the change, and the owner of a hand-off task. It stores account IDs only, never names or email addresses. Jira shows names from those IDs at display time, under its own permissions.
- **Bookkeeping:** which comment IDs have been processed, and the date of the last reminder on each hand-off task.
- **Settings** an admin saves on the app's admin page.

## How it uses AI

When a comment on an incident matches the app's keyword filter, its text goes to a language model through **Forge LLMs**, Atlassian's hosted AI service, to find temporary changes. That processing happens within Atlassian's platform under Atlassian's terms. An admin can turn AI off on the admin page. Sponge Count then uses keyword matching only, and no comment text goes to a model.

## What it writes to Jira

At a user's request, Sponge Count creates hand-off tasks, issue links and demo issues. Once a day, it comments on overdue hand-off tasks. It does all of this through the Jira API under the permissions you granted at install.

## Retention and deletion

Data stays in your site's Forge storage until it is removed:

- **Remove demo data** on the admin page deletes the demo issues and their tracked changes.
- Uninstalling the app makes its Forge storage inaccessible. Atlassian deletes it under the Forge data retention policy.

## Contact

Questions about privacy: open an issue at https://github.com/1devansh/sponge-count-docs/issues.
