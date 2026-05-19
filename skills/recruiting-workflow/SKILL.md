---
name: recruiting-workflow
description: Use when the user wants to manage hiring pipelines — moving candidates through stages, scheduling interviews, rejecting with reasons, or running bulk pipeline actions in 100Hires ATS.
---

# Recruiting workflow with 100Hires

Use the parameter names, types, and enums exactly as below — they match the MCP tool schemas. Never invent fields. If you're unsure of an ID, look it up with the matching `hires_list_*` tool first.

All Unix timestamps below are in **seconds** (integers), not milliseconds, not ISO strings.

## Intent patterns (recognize and route)

Map natural-language asks to tool chains. These five patterns cover the canonical use cases for the 100Hires MCP server:

| User intent | Tool chain |
|---|---|
| "Show top N candidates for `<job>` by AI score" | `hires_list_jobs(q=<job>)` → `hires_list_applications(job_id, sort="-ai_score", page=1, size=N, include="candidate")` |
| "Reject everyone below AI score X with reason `<reason>`" | `hires_list_rejection_reasons` → `hires_list_applications(job_id, sort="-ai_score")` (filter client-side by score < X) → `hires_batch_reject_applications(ids=[...], rejection_reason_id=<id>)` |
| "Post a note on `<candidate>`: `<text>`" | `hires_list_candidates(q=<name>)` → `hires_create_note(candidate_id, body=<HTML>)` |
| "Follow up with everyone stuck in `<stage>` for >N days using template `<name>`" | `hires_list_workflow_stages(job_id=)` → `hires_list_applications(stage_id, ...)` → filter by stage history age → `hires_list_email_templates` → `hires_batch_create_messages(messages=[...])` |
| "Summarize interviews from last N days and add to notes" | `hires_list_interviews(date_from=<unix>)` → for each: `hires_get_interview(id, include="candidate,application")` → `hires_create_note(candidate_id, body=<summary>)` |

When the user names a candidate, job, or stage by string, **always** resolve to ID via the matching `hires_list_*` first — never invent IDs.

## Pipeline 101

A **job** has a **workflow** with ordered **stages**. A **candidate** applying to a job creates an **application**, which moves through stages until hired, rejected, or transferred to another job.

**Discover stages for a job:**

```
hires_list_workflow_stages(job_id=<job_id>)
```

or, if you already know the workflow:

```
hires_get_workflow_stages(id=<workflow_id>)
```

Both return stage IDs and labels. Stage IDs differ across workflows — don't reuse.

## Move an application

To a specific stage:

```
hires_move_application(id=<application_id>, stage_id=<target_stage_id>)
```

To the next stage in the workflow (system picks):

```
hires_advance_application(id=<application_id>)
```

## Bulk move (up to 100)

```
hires_batch_move_applications(
  ids=[1, 2, 3],       # numeric application IDs only — no aliases
  stage_id=<id>
)
```

The response includes per-item status — verify each succeeded before reporting back.

## Schedule an interview

`hires_create_interview` is on the **application** endpoint. The signature:

```
hires_create_interview(
  id=<application_id>,      # path param — the application
  start_time=<unix_seconds>,
  end_time=<unix_seconds>,
  interviewer_ids=[<user_id>, ...],   # array, plural
  location=<string>,        # optional
  include=<string>          # optional: candidate,application,job
)
```

There is no `scheduled_at`, `duration_minutes`, `type`, or `interviewer_user_id`. Use `start_time` + `end_time` to express duration.

**Workflow:**

1. `hires_get_application(id=<id>)` — confirm candidate, job, current stage.
2. `hires_list_users(search="<name>")` — resolve interviewer name(s) to user IDs.
3. Compute `start_time` and `end_time` (Unix seconds).
4. Call `hires_create_interview(...)`.

## Reject with a reason

```
hires_reject_application(
  id=<application_id>,
  rejection_reason_id=<id>,    # optional — from hires_list_rejection_reasons
  suppress_notification=false  # optional — set true to skip the auto rejection email
)
```

There is no `send_email`, no `email_template_id`. The rejection email is sent automatically unless `suppress_notification=true`. To cancel an already-scheduled rejection email after the fact:

```
hires_cancel_all_notification_messages(candidate_id=<id>)
```

## Hire

```
hires_hire_application(id=<application_id>)
```

No body params. Sets `status="hired"` and `hired_at`.

## Bulk reject (up to 100)

```
hires_batch_reject_applications(
  ids=[1, 2, 3],
  rejection_reason_id=<id>     # optional
)
```

## Disqualify a candidate entirely

Rejects **every active application** for the candidate:

```
hires_disqualify_candidate(
  id=<candidate_id_or_alias>,
  reasons=[<rejection_reason_id>, ...]   # optional
)
```

Always confirm with the user before disqualifying — this is broader than rejecting a single application.

## Common pitfalls

- **Application IDs are numeric only.** No aliases. Resolve candidate alias → application ID via `hires_list_applications(candidate_id=...)`.
- **Stage IDs are per-workflow.** Always look them up for the specific job/workflow you're operating on.
- **Stage history is append-only.** A wrong move stays in `hires_list_application_stage_history` — fix by moving again, not by trying to undo.
- **Batch results are per-item.** Inspect each item's status, not just the top-level response. Max 100 items per batch.
- **Interview times are Unix seconds.** Not ISO strings, not milliseconds.
- **`rejection_reason_id` is optional but recommended** — picks the canned email template tied to the reason.
