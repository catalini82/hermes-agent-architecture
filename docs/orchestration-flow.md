# Orchestration Flow

## Example flow

1. User asks for a technical change, investigation, or analysis.
2. Orchestrator clarifies intent and classifies the task.
3. Session memory settings are checked:
   - Recall On/Off
   - Ingest On/Off
4. If Recall is On, the memory router retrieves relevant context and applies context budgeting.
5. Task is routed to one or more profiles/agents.
6. Agents produce candidate outputs or subtasks.
7. Auditor reviews for risk, missing requirements, public/private boundary issues, or side effects.
8. Judge consolidates the final answer or asks for human approval.
9. If Ingest is On, safe metadata/output can be persisted.
10. Output is returned to the user.

## Routing examples

| Task type | Likely route |
|---|---|
| Small explanation | Generalist |
| Code patch | Coder + Auditor |
| Architecture decision | Orchestrator + Researcher + Auditor + Judge |
| Environment issue | Ops + Auditor |
| Open-source PR scan | PR Scout + Researcher |
| High-risk change | Council + Judge + Human approval |
| Public profile / resume proof artifact | Generalist + Auditor + Researcher |
| Memory-sensitive session | Orchestrator + Auditor with Recall/Ingest controls reviewed |

## Profiles / agents

- Generalist
- Coder
- Auditor
- Orchestrator
- Ops
- PR Scout
- Researcher

## Routing principle

The goal is not to use more agents for everything. The goal is to use the minimum useful structure for the task.

Simple tasks should stay simple. Ambiguous, risky, or high-impact tasks should get stronger routing, audit, and human review.

## Memory-control principle

Recall and ingestion should be explicit decisions, not hidden side effects.

- Use **Recall On** when prior project or user context helps.
- Use **Recall Off** when a clean session is needed.
- Use **Ingest On** when safe outputs should support future continuity.
- Use **Ingest Off** when the session is temporary, sensitive, noisy, or not worth saving.
