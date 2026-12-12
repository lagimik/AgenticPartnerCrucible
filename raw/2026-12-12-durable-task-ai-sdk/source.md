# Azure Durable Task Integration for the AI SDK

Captured: 2026-12-12. Original paraphrased public-source summary.

Source: https://techcommunity.microsoft.com/blog/appsonazureblog/announcing-azure-durable-task-integration-for-the-vercel-ai-sdk/4579107

Issue: https://github.com/lagimik/AgenticPartnerCrucible/issues/171

## Source summary

The public-preview package connects TypeScript/JavaScript AI SDK agents to Azure
Durable Task Scheduler. It provides durable execution, bounded per-tool retries,
persisted approvals and reconnectable chat. Committed results survive compatible
worker restarts; interrupted uncommitted work can execute again.

Persist approval decisions and shared conversation identifiers, messages, cursors
and retained stream events. Browser disconnection does not cancel a run.
Node.js 22.15+ and ES modules are prerequisites in the reviewed article.

## Limits

Durability is not exactly-once external effects, and idle waits do not eliminate
hosting costs. No installation, deployment or independent runtime test was performed.
