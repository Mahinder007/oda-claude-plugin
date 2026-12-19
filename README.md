# 365Xperts On-Demand Assistant for Claude

Ask Claude, Claude Duet, Cowork or Claude Code about your On-Demand Assistant (ODA) data, and have it make changes for you: your customers, migration projects and plans, assessment findings and readiness, your team, support requests, and for sports clubs, teams, rosters, dues, payments, expenses, court times, tournaments and coaches.

## Use it

1. In Claude, open Plugins and add "365Xperts On-Demand Assistant" from the directory. (Before it's listed, or for a private copy: choose Add, then Upload plugin, and pick this plugin's zip file.)
2. On the plugin's Connectors tab, select Connect. Sign in to the On-Demand Assistant the way you normally do (Microsoft, Google, Outlook.com, or password and two-step), then select Approve.
3. Ask things like "Which of my projects have overdue tasks?", "Mark the cutover task done", "Who is behind on dues in 12U Gold?" or "Record a $200 payment from the Diaz family". Claude Duet uses the same connection for briefs. Type /oda-brief for a summary across your customers.

## Access and data

- Claude can look things up and make the changes your own ODA account could make, including deletes. It checks with you before deleting, moving money or sending email.
- Your role and customer access apply exactly as in the portal: Claude can't see or change anything you couldn't.
- Requests go from Claude to https://oda.365xperts.com/mcp over HTTPS. Every lookup and change is recorded in ODA's audit log.
- Disconnect at any time in ODA (account menu, then Claude connections) or in Claude. Changing your ODA password or being removed from ODA also ends the connection. Connections made with version 1.0 are read-only: disconnect and connect again to allow changes.

## What this plugin contains

- `.mcp.json`: one remote connector, `https://oda.365xperts.com/mcp`. It signs in with OAuth; the plugin holds no keys or passwords.
- `skills/oda-assistant/SKILL.md`: tells Claude which ODA tool to use for each kind of question and to confirm before deletes, payments and emails.
- `commands/oda-brief.md`: the `/oda-brief` command.

The plugin runs no scripts and installs no packages. It sends nothing anywhere except to the ODA connector above, and only when you ask about your ODA data.

You need an On-Demand Assistant account from 365Xperts or a 365Xperts partner to sign in.

## Privacy

Privacy policy: https://oda.365xperts.com/privacy.html

## Support

Questions and help: Info@365Xperts.com, 317-721-1150. 365Xperts Corp, Cedar Park, Texas.
