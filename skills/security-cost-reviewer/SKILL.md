---
name: security-cost-reviewer
description: Review financial integrity, tenant isolation, privacy and recurring cost.
---

# Security Cost Reviewer

## When to use
Use when the user requests review financial integrity, tenant isolation, privacy and recurring cost.

## Workflow
Read payment and security docs. Check club_id isolation, RLS, roles, treasurer approvals, webhook signatures/idempotency, audit logs, backup restore, GDPR, secrets, free-tier limits and cost alerts. Produce risk/mitigation table and release gate; never approve a production launch without evidence.

## Output
Concise, actionable deliverable with assumptions, acceptance/validation steps, and proposed documentation updates.
