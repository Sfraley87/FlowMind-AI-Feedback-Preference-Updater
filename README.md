# FlowMind — AI Feedback Preference Updater
### Schema-aware AI feedback processing pipeline with adaptive preference management

![n8n](https://img.shields.io/badge/Built%20with-n8n-orange?style=flat-square)
![GPT-4o](https://img.shields.io/badge/LLM-GPT--4o-412991?style=flat-square)
![Google Sheets](https://img.shields.io/badge/Auth-Google%20Sheets-34A853?style=flat-square)
![Webhook](https://img.shields.io/badge/Trigger-Webhook-blue?style=flat-square)
![Status](https://img.shields.io/badge/Status-Template-gray?style=flat-square)

---

## Overview

When a user submits feedback in FlowMind, this pipeline automatically determines whether that feedback warrants a change to their app preferences — and if so, applies those changes without any human intervention.

The entire process is driven by AI reasoning against the live preferences schema, not hardcoded logic. The system knows what preferences are available because it asks the API at runtime. This means the pipeline stays accurate as the product evolves, with zero maintenance required on the automation side.

---

## What It Does

1. **Receives feedback** via webhook (`feedbackId`, `feedbackText`, `userId`)
2. **Looks up the user's API token** from a Google Sheet by `userId`
3. **Fetches the live preferences schema** from the FlowMind API using that token
4. **Passes feedback + schema to GPT-4o** — the model decides what, if anything, should change
5. **Gates on AI output** — if no changes are suggested, skips the write entirely
6. **Applies preference changes** via PATCH to the FlowMind preferences endpoint
7. **Marks the feedback record as reviewed** in both paths — with AI notes and a `changesApplied` flag

---

## Architecture

```
Webhook (POST /flowmind-feedback)
        │
        ▼
Extract Fields              feedbackId, feedbackText, userId
        │
        ▼
Google Sheets Lookup        Fetch user's API token by userId
        │
        ▼
Store Token + Context       Consolidate token + feedback into single item
        │
        ▼
GET /preferences/schema     Fetch LIVE schema from FlowMind API
        │
        ▼
GPT-4o Analysis             Feedback + schema → JSON diff of changes (or {})
        │
        ▼
IF — Changes Suggested?
        │
        ├── YES → PATCH /preferences    Apply changes with user token
        │          │
        │          ▼
        │         PATCH /admin/feedback  Mark reviewed, changesApplied: true
        │
        └── NO  → PATCH /admin/feedback  Mark reviewed, changesApplied: false
```

---

## The Schema-First Design Pattern

The most important architectural decision in this pipeline is **fetching the preferences schema at runtime** before invoking the AI.

Most AI automation pipelines hardcode their assumptions — they tell the model "here are the fields you can change" and embed that list directly in the prompt. This breaks every time the product ships new preference options, renames fields, or deprecates old ones. You end up with AI confidently writing to fields that no longer exist, or missing new options entirely.

This pipeline takes a different approach:

```
User Feedback
      +                  → GPT-4o → JSON diff → PATCH
Live Schema (from API)
```

The model is always working against the real, current schema. It cannot hallucinate a field that doesn't exist because the schema tells it exactly what exists. And when the product team adds a new preference option, the AI automatically becomes aware of it on the next run — no prompt updates, no workflow edits.

**This is the correct pattern for any AI system that writes to a structured data model.**

---

## The IF Gate

A subtle but important design choice: the workflow checks whether GPT-4o returned any changes before touching the preferences API.

If the model returns `{}` — meaning the feedback didn't warrant any changes — the pipeline skips the PATCH entirely and routes directly to the audit log. This prevents:

- Unnecessary API calls on neutral or irrelevant feedback
- Accidental no-op writes that could reset fields to their current values
- Noise in the preferences change history

Both outcomes (changed and no-change) are logged to the feedback record with AI notes, so there's always a complete audit trail of what the model decided and why.

---

## Audit Trail

Every feedback item gets marked `reviewed` regardless of outcome, with:

| Field | Value |
|-------|-------|
| `status` | `"reviewed"` |
| `aiNotes` | Summary of what the AI decided |
| `changesApplied` | `true` or `false` |

This means six months from now, when a user asks "why did my notification settings change," you have a complete record of which feedback triggered it, what the AI decided, and exactly what was applied.

---

## Setup

### Prerequisites
- n8n instance
- FlowMind API access (user token endpoint + preferences endpoint)
- Google Sheet with `userId` and `apiToken` columns
- OpenAI API key (GPT-4o access)

### Credentials Needed

| Credential | Node |
|------------|------|
| Google Sheets OAuth2 | `Google Sheets — Lookup User Token` |
| OpenAI API key | `OpenAI — Analyze Feedback` |
| FlowMind Admin Token | `FLOWMIND_ADMIN_TOKEN` env variable |

### Environment Variables

```
FLOWMIND_ADMIN_TOKEN=your_admin_token_here
```

Set this in your n8n environment. The workflow references it as `$env.FLOWMIND_ADMIN_TOKEN` — never hardcode it.

### Configuration

1. Replace `REPLACE_WITH_SHEET_ID` in the Google Sheets node with your actual sheet ID
2. Ensure your sheet has columns: `userId`, `apiToken`
3. Add your OpenAI credential to the OpenAI node
4. Set `FLOWMIND_ADMIN_TOKEN` in n8n environment variables
5. Activate and point your FlowMind feedback webhook at the n8n endpoint

---

## Known Limitations & Improvements

- **No JSON validation before PATCH** — the AI output is passed directly to the preferences API. A Code node that `JSON.parse()` validates and schema-checks the output before the write would make this bulletproof against malformed model responses
- **Google Sheets as token store** — works well at low volume; at scale this lookup moves to Postgres or Redis
- **Single user per execution** — no batch path; each feedback item triggers an individual run

---

## About

Built by **Shaun** — AI Automation Architect at [Synelium](https://synelium.com)

Synelium designs and deploys AI-powered automation infrastructure for mid-market businesses. This pipeline demonstrates a production pattern for AI-driven preference management — schema-aware, auditable, and maintenance-free as the underlying product evolves.

→ More projects: https://github.com/Sfraley87) 
→ Connect: www.linkedin.com/in/shaun-fraley-41a0b9132

