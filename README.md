# n8n workflows for lead monitoring and social auto-posting

Four n8n workflows from the X-Place stack, cleaned of all credentials and IDs.

| File | What it does |
|---|---|
| `workflows/lead-score-digest.json` | Every morning: fetches new leads with score 25+ from a Supabase RPC and sends a Telegram digest |
| `workflows/lead-silence-alarm.json` | Daily check: alerts via Telegram if no real lead arrived in 48 hours |
| `workflows/repo-pulse.json` | Every Monday: reads stars, forks and open issues of your GitHub repos and sends a Telegram digest. Replace `<GITHUB_USER>` and the chat ID |
| `workflows/auto-posting-postiz.json` | Every 15 minutes: reads ready posts from a Google Sheet queue, uploads media to Postiz and posts to Instagram, Facebook, LinkedIn and TikTok |

## Setup

1. Import a file in n8n via Workflows, Import from File.
2. Replace every `<PLACEHOLDER>`: Supabase project ref and key, Telegram chat ID, credential IDs, Postiz integration IDs, Google Sheet ID.
3. Create the Supabase RPC functions `lead_score_digest` and `lead_silence_status` for your own lead table. The workflows expect the fields used in the code node (`unit`, `source_type`, `score`, `name`, `email`, `status`, `real_leads_48h`, `qualified_48h`).
4. For auto-posting, create a sheet tab `ContentQueue` with the columns `Caption`, `MediaURL`, `ScheduledAt` (empty means post now) and `Status` (`Ready` or `Posted`).
5. TikTok is set to `UPLOAD` (draft in the TikTok inbox). Change it to `DIRECT_POST` only if you want public posting without review.

Use publishable keys only and keep service keys out of workflows. Test with your own data, never with real customer data.

## Agent skill

This repository ships an agent skill in `skills/n8n-lead-monitoring-and-autoposting`. Install it with:

```
npx skills add pt-svg/n8n-xplace-workflows
```

Agents that support skills (for example Claude) then know when and how to set these workflows up.

## License

MIT

## Used in production

These workflows run in the lead and content stack behind [Twinnar](https://twinnar.com) (interactive avatar presentations, made in Germany for Europe). Issues and pull requests are welcome.
