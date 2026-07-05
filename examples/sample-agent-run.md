# Sample Agent Run

This is a sanitized example of a role-based agent workflow.

## User request

Review a proposed architecture note and identify whether it is safe to publish publicly.

## Session memory settings

- Recall: On
- Ingest: Off

Reasoning: prior public/private rules are useful, but the current review should not write new memory unless explicitly approved.

## Orchestrator

Classifies the task as: documentation review + public/private boundary check.

## Memory retrieval

Because Recall is On, retrieve prior rules about:

- no secrets
- no customer data
- no private paths
- no overclaiming
- public-safe architecture wording
- upstream-safe wording for local extensions

## Role routing

- Researcher: checks whether terminology is clear.
- Auditor: checks for sensitive information and overclaiming.
- Generalist: rewrites unclear sections.
- Judge: consolidates final recommendation.

## Audit result

Decision: needs minor revision.

Findings:

- One sentence implies production deployment; rewrite to “production-minded.”
- One example mentions a private project name; replace with generic wording.
- Architecture diagram is safe to publish.

## Ingestion decision

Because Ingest is Off, the session does not write new memory automatically.

If the final public-safe wording becomes reusable, a human can explicitly approve saving a short summary later.

## Final output

A revised public-safe Markdown document ready for human approval.
