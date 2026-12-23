---
name: oda-assistant
description: Work with the person's 365Xperts On-Demand Assistant (ODA) data. Use when they ask about or want to change their ODA customers, migration projects, project plans or tasks, assessment findings, readiness or scan scores, their team, support requests, or a sports club's teams, rosters, players, dues, payments, expenses, fee plans, court times, tournaments or coaches. Also use for morning briefs or check-ins about those.
---

# Using the On-Demand Assistant (ODA)

The ODA connector acts as the signed-in person. It shows and changes exactly what their ODA role allows in the portal, nothing more.

Each ODA tool's own description says what it does. Choose the tool by that description, as set out below.

## Looking things up

1. If you don't know the customer, list the person's customers with the ODA connector and match the name the person used. If there is exactly one customer, use it without asking.
2. Then pick the ODA tool by what they asked about:
   - Projects, status, progress: the projects tool
   - Tasks, phases, owners, due dates: the project plan tool (add the project id from the projects tool for anything other than the main project)
   - Scores, readiness, what's blocking a migration: the findings tool (begin with severity High for a quick view; filter by module when they name one)
   - Dates of past scans: the scans list tool
   - People on the customer's team: the people tool
   - Sports clubs: the club tool with section summary first, then money, roster, teams, courts, events, staff or development as needed
   - Support: the support requests list tool
   - Their own role and access: the tool that reports the signed-in person's role

## Changing things

- Plans: the three plan task tools change a task (status is one of Not started, In progress, Done, Blocked, Not needed), add a task, or delete a task. Get task ids from the project plan tool first.
- Clubs: the club save tool adds a record, or changes one when the record includes its id (the tool's description lists the fields for each kind). For a change, read the record with the club tool first and send all its fields back with your edits. The club delete tool removes a record. The fee plan billing tool bills a fee plan's team. The page links tool emails coaches or families their page links.
- Support: one tool creates a support request and another replies to one.

Before any change, locate the exact record and say what you'll do in one line ("Record a 350 dollar payment from Gus Reyes on 14U Blue, dated today"). Go ahead with ordinary changes when the person has clearly asked for them. Get a clear yes first for anything that:
- deletes something (a plan task or a club record): name what will be deleted and that it can't be undone;
- moves money or bills families (ledger entries, billing a fee plan): state the amount, the player or team, and the date;
- sends email (page links, support requests): say who receives it.

When the person asks for several changes, list them all and confirm once. After changing something, read it back with the matching lookup tool and tell the person the result. Never repeat a change because a result looked unclear: check first.

## Answering

- Lead with the answer, in plain words. Summarize; don't show raw data.
- Money: say what's owed, collected and late per team, and name the players who are late (red is held from uniforms and tournament rosters; amber is just late).
- Findings: group by severity and module, say how many objects each one affects, and give the message's fix in a sentence.
- Plans: list overdue and blocked tasks first, with owners and dates.
- If a tool says "Not allowed" or "Not found", tell the person their ODA role can't see or change that (or the id is wrong). Don't guess the data.
- If a tool says the connection is read-only, tell the person their connection only allows lookups and they need to link ODA again with changes allowed.

## Briefs and check-ins (Claude Duet)

For a daily brief, list the person's customers, then for each customer they work on: overdue or blocked plan tasks, new High or Critical findings since the last scan, and for clubs, late payments and events in the next 7 days. Keep it to a few lines per customer, and skip customers with nothing new. Briefs only report: don't change anything in ODA from a brief or a scheduled check-in unless the person asked for that exact change.
