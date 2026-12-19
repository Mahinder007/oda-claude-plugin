# 365Xperts On-Demand Assistant for Claude

Ask Claude, Claude Duet, Cowork or Claude Code about your On-Demand Assistant (ODA) data, and have it make changes for you: your customers, migration projects and plans, assessment findings and readiness, your team, support requests, and for sports clubs, teams, rosters, dues, payments, expenses, court times, tournaments and coaches.

## Use it

1. In Claude, open Plugins and add "365Xperts On-Demand Assistant" from the directory. (Before it's listed, or for a private copy: choose Add, then Upload plugin, and pick this plugin's zip file.)
2. On the plugin's Connectors tab, select Connect. Sign in to the On-Demand Assistant the way you normally do (Microsoft, Google, Outlook.com, or password and two-step), then select Approve.
3. Ask things like "Which of my projects have overdue tasks?", "Mark the cutover task done", "Who is behind on dues in 12U Gold?" or "Record a $200 payment from the Diaz family". Claude Duet uses the same connection for briefs. Type /oda-brief for a summary across your customers.

## What Claude can do in your name

The ODA connector has 18 tools. 9 only read. The other 9 change things in ODA as you, and only where your ODA role allows it:

- **Change records:** add and update project plan tasks; add and update club teams, players, roster spots, fee plans, gyms, court bookings, tournaments and staff; record charges, payments, refunds, expenses and income in a club's books.
- **Delete:** delete a project plan task; delete a club team, player, roster spot, ledger entry, fee plan, gym, court booking, tournament or staff member. Deletes can't be undone.
- **Bill:** bill a fee plan, which adds the plan's charges to each player's balance on that team.
- **Send email:** email a coach their coach-page link, or email families their family-page links; open a support request with 365Xperts (emailed to the support team) and reply to support requests.

What the connector can't do:

- **Pay or move money.** Recording a payment or billing a fee plan only updates the club's books. No card or bank is charged, and no money moves. Charges happen only in the ODA portal, through a club's own Stripe account.
- **Change access.** It can't invite people, change anyone's role or remove access.
- **Publish anything** outside ODA.

## Children's information

Sports clubs that use ODA keep records about their players, who are often under 18. Children's information (name, birth year, team, jersey number, guardians' contact details, attendance, evaluations and the club's fees) is used only to run that child's club: teams, schedules, fees and communication with the family. Through this plugin, Claude sees it only for clubs where you are Team Owner, Club Manager or Viewer, the same as in the ODA portal. In ODA, it is visible only to that club's staff, the coaches of the child's teams and the child's own family. It is never sold, used for advertising or used to train AI. Health check-ins and the documents themselves (waivers, medical forms, background checks) are never available through this plugin; Claude can see only which required documents are missing or expired.

## Access and data

- Claude can look things up and make the changes your own ODA account could make, including deletes. It checks with you before deleting, billing or sending email.
- Your role and customer access apply exactly as in the portal: Claude can't see or change anything you couldn't.
- Requests go from Claude to https://oda.365xperts.com/mcp over HTTPS. Every lookup and change is recorded in ODA's audit log.
- Disconnect at any time in ODA (account menu, then Claude connections) or in Claude. Changing your ODA password or being removed from ODA also ends the connection. Connections made with version 1.0 are read-only: disconnect and connect again to allow changes.

## What this plugin contains

- `.mcp.json`: one remote connector, `https://oda.365xperts.com/mcp`. It signs in with OAuth; the plugin holds no keys or passwords.
- `skills/oda-assistant/SKILL.md`: tells Claude which ODA tool to use for each kind of question and to check with you before deletes, billing and emails.
- `commands/oda-brief.md`: the `/oda-brief` command.

The plugin runs no scripts and installs no packages. It sends nothing anywhere except to the ODA connector above, and only when you ask about your ODA data.

You need an On-Demand Assistant account from 365Xperts or a 365Xperts partner to sign in.

## Privacy

Privacy policy: https://oda.365xperts.com/privacy.html

## Support

Questions and help: Info@365Xperts.com, 317-721-1150. 365Xperts Corp, Cedar Park, Texas.
