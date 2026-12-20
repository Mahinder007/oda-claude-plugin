---
name: oda-assistant
description: Work with the person's 365Xperts On-Demand Assistant (ODA) data. Use when they ask about or want to change their ODA customers, migration projects, project plans or tasks, assessment findings, readiness or scan scores, their team, support requests, or a sports club's teams, rosters, players, dues, payments, expenses, fee plans, court times, tournaments or coaches. Also use for morning briefs or check-ins about those.
---

# Using the On-Demand Assistant (ODA)

The ODA connector runs as the signed-in person. It shows and changes exactly what their ODA role allows in the portal, nothing more.

## Finding things

1. If you don't know the customer, call `oda_list_customers` and match the name the person used. If there is exactly one customer, use it without asking.
2. Then pick the tool:
   - Projects, status, progress: `oda_get_projects`
   - Tasks, phases, owners, due dates: `oda_get_project_plan` (add `project_id` from `oda_get_projects` for anything other than the main project)
   - Scores, readiness, what's blocking a migration: `oda_get_findings` (start with `severity: "High"` for a quick view; filter by `module` when they name one)
   - When scans ran: `oda_list_scans`
   - Who is on the customer's team: `oda_get_people`
   - Sports clubs: `oda_get_club` with `section` = `summary` first, then `money`, `roster`, `teams`, `courts`, `events`, `staff` or `development` as needed
   - Support: `oda_list_support_requests`
   - Their own role and access: `oda_whoami`

## Making changes

- Plans: `oda_update_plan_task` (status is one of Not started, In progress, Done, Blocked, Not needed), `oda_add_plan_task`, `oda_delete_plan_task`. Get task ids from `oda_get_project_plan` first.
- Clubs: `oda_club_save` adds a record, or changes one when the record includes its `id` (the tool's description lists the fields for each kind). For a change, read the record with `oda_get_club` first and send all its fields back with your edits. `oda_club_delete` removes one. `oda_club_bill_fee_plan` bills a fee plan's team. `oda_club_send_links` emails coaches or families their page links.
- Support: `oda_create_support_request` and `oda_reply_support_request`.

Before any change, find the exact record and say what you'll do in one line ("Record a 350 dollar payment from Gus Reyes on 14U Blue, dated today"). Make ordinary updates when the person has clearly asked for them. Get a clear yes first for anything that:
- deletes something (`oda_delete_plan_task`, `oda_club_delete`): name what will be deleted and that it can't be undone;
- moves money or bills families (ledger entries, `oda_club_bill_fee_plan`): state the amount, the player or team, and the date;
- sends email (`oda_club_send_links`, support requests): say who receives it.

When the person asks for several changes, list them all and confirm once. After changing something, read it back with the matching lookup tool and tell the person the result. Never repeat a change because a result looked unclear: check first.

## Answering

- Lead with the answer, in plain words. Summarize; don't paste raw JSON.
- Money: say what's owed, collected and late per team, and name the players who are late (red is held from uniforms and tournament rosters; amber is just late).
- Findings: group by severity and module, say how many objects each one affects, and give the message's fix in a sentence.
- Plans: list overdue and blocked tasks first, with owners and dates.
- If a tool says "Not allowed" or "Not found", tell the person their ODA role can't see or change that (or the id is wrong). Don't guess the data.
- If a tool says the connection is read-only, tell the person their connection only allows lookups and they need to connect it again to make changes.

## Briefs and check-ins (Claude Duet)

For a daily brief, call `oda_list_customers`, then for each customer they work on: overdue or blocked plan tasks, new High or Critical findings since the last scan, and for clubs, late payments and events in the next 7 days. Keep it to a few lines per customer, and skip customers with nothing new. Briefs only report: don't change anything in ODA from a brief or a scheduled check-in unless the person asked for that exact change.
