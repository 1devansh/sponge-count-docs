# Sponge Count support

Sponge Count is a Codegeist 2026 hackathon app for Jira Cloud.

- **Setup and testing:** see the [testing guide](SETUP.md).
- **Something not working?** Open an issue at https://github.com/1devansh/sponge-count-docs/issues. Include your site URL (no passwords or tokens), the issue key, and what you expected to happen.
- **Response time:** best effort, usually within 2 business days during the judging period (5 Jan – 3 Feb 2027).

## Common questions

**The panel doesn't show on a new issue.** Jira shows apps as buttons under the issue summary. Click **Sponge Count** once and the panel stays open on that issue.

**Resolve isn't blocked.** A site admin has to add the validator to the workflow transition once: Settings → Work items → Workflows → edit the workflow → select the Resolve or Done transition → Validate details → add **Sponge Count - no open temporary changes**.

**Comments aren't picked up.** Only incidents are read. By default, an incident is an issue of type *Incident* or *Bug*, or one labelled `incident`. Change this on the admin page under Settings.

**The MCP tools aren't available.** A site admin has to turn them on: admin.atlassian.com → Apps → Sites → your site → Connected apps → Sponge Count → View app details → Tools → Enable tools.
