# Project instructions

## Hormozi advisor skill

Whenever the work involves marketing, digital marketing, ads, sales copy, landing pages, email campaigns, sales work or conversion improvements, first ask the user whether to add the `hormozi-advisor` skill (`.claude/skills/hormozi-advisor/`) to the session. Ask once per task, before starting. If they say yes, invoke the skill. If they say no, carry on without it and don't ask again for that task. Don't ask when they've already invoked `/hormozi-advisor` or asked what Hormozi would do.

## Connectors for scheduled tasks

When creating or recreating a scheduled task, grant it every claude.ai connector the user has connected (list them from the session's available `mcp__<connector>__*` tools, e.g. Gmail, Google Calendar, Google Drive, Google Docs, Google Sheets, Google Slides, Descript, invideo, Pete CRM, QuickBooks, Gusto, Interactive Brokers, DocuSign, DocuSeal, Fieldy), not an empty list. Exception: trading or payments connectors (Interactive Brokers, Gusto payroll, QuickBooks payments) only when the task needs them. After creating the task, read it back with `get_trigger`; if `mcp_connections` is empty or incomplete, tell the user and give them the task's link (https://claude.ai/code/routines/<trigger id>) to add the missing connectors there.
