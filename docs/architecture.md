# Hermes Agent Architecture

This document describes my local Hermes-based multi-agent architecture at a public-safe level.

## Problem statement

As agent workflows grow, a single assistant identity becomes hard to control. Different tasks require different behavior, different memory scopes, different tool permissions, and different review depth.

The architecture separates these concerns into role-specialized **profiles/agents** coordinated by an orchestrator.

## Profiles / agents

The system uses seven main profiles/agents:

| Profile / agent | Purpose |
|---|---|
| Generalist | Broad assistant tasks, clarification, synthesis, summaries, and default support |
| Coder | Implementation planning, repo-aware changes, tests, debugging support, and patch review preparation |
| Auditor | Risk checks, hidden side effects, consistency review, public/private boundary checks, and safety review |
| Orchestrator | Breaks down work, routes tasks, coordinates profiles/agents, and decides when council or human review is needed |
| Ops | Environment checks, commands, service/log/system state, deployment hygiene, and operational troubleshooting |
| PR Scout | Open-source contribution scanning, issue/PR opportunity triage, repo-fit checks, and contribution planning |
| Researcher | Background research, technical comparisons, source review, documentation support, and decision context |

## Core pattern

1. A request enters the orchestrator.
2. The orchestrator classifies the task and selects the minimum useful profile/agent structure.
3. Memory controls are checked: recall may be On or Off for the session.
4. If recall is On, relevant memory is retrieved and budgeted.
5. Work is routed to one or more profiles/agents.
6. Higher-risk decisions can use an LLM council / Mixture-of-Agents pattern.
7. A judge/reviewer consolidates output or escalates to a human.
8. Ingestion controls are checked: the session may write safe memory/metadata or write nothing.
9. Results are returned with traceability.

## Why profiles matter

Profiles make the system easier to reason about. A coder should not behave the same way as an auditor. A researcher should not have the same output expectations as an ops profile.

Role/profile separation helps with:

- clearer prompts
- narrower memory scopes
- safer tool boundaries
- easier debugging
- better review patterns
- more predictable model routing
- more controlled recall and ingestion behavior

## Recall and ingestion controls

Memory is useful, but it should not be uncontrollable.

This architecture separates two behaviors:

- **Recall** — whether prior memory can be retrieved into the current context.
- **Ingestion** — whether current-session output or metadata can be written back to memory.

This supports sessions such as:

- normal continuity: recall On, ingest On
- temporary private work: recall Off, ingest Off
- use history without recording current work: recall On, ingest Off
- start fresh but allow selected new learnings: recall Off, ingest On

These controls are important because agent systems need memory, but they also need user control over when memory is used and when memory is updated.

## LLM council / Mixture-of-Agents

For higher-risk or ambiguous decisions, multiple agents or model perspectives can produce candidate reasoning. A judge then reviews the candidates and produces a final recommendation or escalates to a human.

This is useful when the task involves:

- architecture trade-offs
- unclear requirements
- hidden side effects
- code review
- public/private boundary decisions
- decisions where one model output should not be trusted blindly

## Upstream-safe extension design

Local extensions should remain separated from upstream platform code where possible. The goal is to customize the system while keeping updates maintainable.

Practical rules:

- keep local memory extensions separate from core code
- document local-only changes
- avoid hardcoding private paths in shared code
- maintain a clear patch boundary
- keep public artifacts sanitized
- keep memory control behavior explicit rather than hidden
