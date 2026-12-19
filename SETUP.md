# Sponge Count: setup and testing guide

Surgeons count every sponge before closing. Sponge Count does that for incidents: it finds the temporary changes responders make (muted alerts, granted access, scaled services, disabled limits) and blocks resolving the incident until each one is undone, handed off or dismissed.

Install link: **[Install Sponge Count](https://developer.atlassian.com/console/install/9f319c61-7f9a-4b35-ae9e-f223f4a718b9?signature=AYABeGM0jiTWqJnn6uXK5Cv8O3QAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBu1XMj9zFmNsGbmWfRZ1p6gAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDOfJcZi%2Bz2e6%2BHMNagIBEIA7VagZHtr6shSoe7BdRiBj3k89%2B3G0SbvOhUOBKBAoL7WBA4jhpPXNaVVXWcbeaPdBnrgfJ1NCWZEHMK8AB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgGMipoGQy4Yj9eUmhBou8%2FyAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMW3nCaRiB602lB%2FXtAgEQgDujvJIg%2Bs%2FcGzpPM3yBfIgSQ9VV8axJo9bljEMNP2k01AVsdwvs6wzSD%2BqEp6SKWQ8D5%2FEMngAvuxFFWAAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEAaoDYjUUApsc2GHuoKnmMdIAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAxoGyj2k3h49UTnOJ4CARCAO0gnd7eZ6xQBdtOg6nujJnqfRPRYTdnB12hScwySJiM%2BPnDxLRqC3kp6vgHLvakwIZ9TfmlnD0CeDOGOAgAAAAAMAAAQAAAAAAAAAAAAAAAAAPuXIYpXX5jUfNEeZAiMfbn%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADKVpv5BuBVwxMbiZ947U4r6a4cD2mSErJGVU%2BdHuI00qy9AOZl00HmfC2KOVlnX8EBsVuU9j%2Fp9%2B5cJ5J%2FSq4hGWXw%3D&product=jira)** (Jira Cloud. Install as a site admin.)

Testing takes about 5 minutes. Steps 1–3 need no setup at all.

## 1. Load the demo incident (1 minute)

1. In Jira, open **Settings (gear, top right) → Marketplace apps**. In the left sidebar under **Apps**, click **Sponge Count**. The first load after install can take up to a minute while the app starts.
2. Under **Try it with a demo incident**, pick any project and click **Load demo incident**.
3. Click the issue link in the green message (for example `ITO-12`).
4. Click the **Apps** icon (four squares) to the right of the issue title and choose **Sponge Count**. Some Jira layouts show it as a **Sponge Count** button under the summary instead. The panel stays open on that issue from then on.

![Admin page](img/admin.jpg)

The demo posts 8 responder comments. Within about 10 seconds the panel lists **6 temporary changes**: muted paging alerts, admin access granted to Priya, scaled replicas, a disabled rate limit, an opened firewall rule and debug logging. The 2 ordinary comments ("root cause looks like a missing index…") create nothing.

![Panel](img/panel.jpg)

Each card shows what changed, where, how to undo it, who wrote it, and the exact quote from the comment (**Show quote**). The quote is checked word for word against the comment, so the AI can't invent a change that nobody wrote.

The panel's first load can take 5–10 seconds while the function starts. Later loads are fast.

## 2. Try to resolve the incident (2 minutes, one-time setup)

Jira only runs a validator on a workflow transition that an admin has added it to. That takes about 2 minutes:

1. **Settings → Work items → Workflows**. Edit the workflow your demo project uses.
2. Select the transition that resolves or closes an issue (for example **Resolve** or **Done**).
3. Under **Rules → Validate details**, click **+**, pick **Sponge Count - no open temporary changes**, and save the workflow. It has no options to fill in.

![Validator on the Resolve transition](img/validator-setup.jpg)

Now move the demo incident to Resolved or Done. Jira refuses and lists what is still open:

![Resolve blocked](img/resolve-blocked.jpg)

## 3. Account for each change (2 minutes)

On each card in the panel:

- **Undone**: add a link or a short note as evidence. The change moves to *Accounted for*.
- **Hand off**: pick an owner and a due date. Sponge Count creates a Jira task "Undo: …", linked to the incident with *relates to* and labelled `sponge-count`. The change counts as accounted for, because now somebody owns it.
- **Dismiss**: pick a reason, such as *Not temporary*.

When the panel shows nothing open ("Nothing left inside."), the incident resolves normally.

## 4. The dashboard

**Apps → Sponge Count** in the main Jira sidebar shows every open change across all incidents: totals, a count per category, the oldest open changes, and hand-off tasks that are past their due date and not done. You can filter by project and category.

![Dashboard](img/global.jpg)

Once a day, Sponge Count also comments on each overdue hand-off task, mentioning its assignee. It comments at most once per task per day.

## 5. MCP: log a change from Claude Code, Cursor or any MCP client (optional)

Sponge Count exposes three tools through Atlassian's MCP server:

| Tool | What it does |
|---|---|
| `log_temporary_change` | Records a change on an incident: issue key, what, how to undo it, and optionally the system and category. |
| `list_open_sponges` | Lists the open changes on one incident, or on all incidents you can see. |
| `mark_sponge_undone` | Marks a change undone, with evidence. |

Every tool runs as the signed-in user and respects Jira permissions. An incident you can't see looks the same as one that doesn't exist.

**Turn the tools on (site admin, once):** admin.atlassian.com → **Apps → Sites** → your site → **Connected apps** → **Sponge Count** → **View app details** → under **Tools**, click **Enable tools**.

**Connect a client.** In Claude Code:

```
claude mcp add --transport http sponge-count https://mcp.atlassian.com/forge/9f319c61-7f9a-4b35-ae9e-f223f4a718b9
```

Then run `/mcp`, choose `sponge-count`, and sign in with your Atlassian account. In Cursor or any other MCP client, add the same URL as an HTTP MCP server.

Try: *"Log a temporary change on ITO-12: I bumped the checkout-api memory limit to 4Gi; undo by setting it back to 2Gi."* The change appears in the panel marked **Logged via MCP**. Then ask *"What's still open on ITO-12?"*

## 6. Settings

The admin page also has settings:

- **Incident issue types and labels.** By default an issue counts as an incident if its type is *Incident* or *Bug*, or it has the label `incident`. Comments on other issues are ignored.
- **Extra keywords.** Words your team uses, for example `kill switch`.
- **Use AI to find temporary changes.** Turn it off and Sponge Count uses keyword matching only. Those cards are tagged *found by keywords*.

## Clean up

On the admin page, click **Remove demo data**. It deletes every issue labelled `sponge-count-demo` (the demo incident and any hand-off tasks made from it) and their tracked changes.

## How it works

- A Jira comment trigger queues each new comment on an incident. An async consumer runs a cheap keyword filter first, so comments with no hint of a temporary change never reach the AI.
- Comments that pass the filter go to Claude Haiku through Forge LLMs, which returns structured changes. Any item whose quote is not an exact substring of the comment is dropped. If the AI is off, over quota or returns bad output, Sponge Count falls back to keyword matching, so nothing is silently lost.
- Data lives in Forge storage. The app's scopes are `read:jira-work`, `write:jira-work` and `storage:app`. It has no outside egress and runs entirely on Atlassian (eligible for **Runs on Atlassian**).
- The workflow validator, MCP tools, issue panel, dashboard and daily reminder all read the same store.
- Pure logic (keyword filter, quote check, validator decision, reminder selection) lives in `src/core/` and has 225 unit tests (`npm test`).
