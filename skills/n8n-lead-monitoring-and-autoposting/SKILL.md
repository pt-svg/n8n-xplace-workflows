---
name: n8n-lead-monitoring-and-autoposting
description: Set up three ready-made n8n workflows - daily Telegram lead-score digest, 48-hour lead silence alarm, and Google-Sheet-driven auto-posting to Instagram, Facebook, LinkedIn and TikTok via Postiz. Use when asked to monitor leads in Supabase with n8n, alert on missing leads, or automate social posting from a content queue.
---

# n8n lead monitoring and auto-posting

Three cleaned n8n workflows live in `workflows/` of this repository. All credentials and IDs are replaced by `<PLACEHOLDER>` values.

| Workflow file | Use it when |
|---|---|
| `workflows/lead-score-digest.json` | A daily Telegram summary of new leads with score 25 or higher is wanted (Supabase RPC `lead_score_digest`) |
| `workflows/lead-silence-alarm.json` | An alert is wanted if no real lead arrived in 48 hours (Supabase RPC `lead_silence_status`) |
| `workflows/auto-posting-postiz.json` | Posts should go out every 15 minutes from a Google Sheet queue to Instagram, Facebook, LinkedIn and TikTok through Postiz |

## Steps

1. Pick the workflow that matches the goal and import it in n8n (Workflows, Import from File).
2. Replace every `<PLACEHOLDER>` (Supabase project ref and key, Telegram chat ID, credential IDs, Postiz integration IDs, Google Sheet ID). Search the JSON for `<` to find them all.
3. Lead workflows: create the Supabase RPC functions for the user's own lead table. The code node expects the fields `unit`, `source_type`, `score`, `name`, `email`, `status`, `real_leads_48h`, `qualified_48h`.
4. Auto-posting: create a sheet tab `ContentQueue` with the columns `Caption`, `MediaURL`, `ScheduledAt` (empty means post now) and `Status` (`Ready` or `Posted`).
5. Run each workflow once manually with test data and check the Telegram message or the post before activating the schedule.

## Rules

- TikTok is set to `UPLOAD` (draft in the TikTok inbox). Switch to `DIRECT_POST` only when public posting without review is explicitly wanted.
- Use publishable keys only. Never put service keys into a workflow.
- Test with the user's own data, never with real customer data.
- Do not invent field names or IDs: ask for them or read them from the user's Supabase and Postiz setup.
