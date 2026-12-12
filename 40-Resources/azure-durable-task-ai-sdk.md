---
title: Azure Durable Task Integration for the AI SDK
type: resource
created: 2026-12-12
updated: 2026-12-12
tags: [azure, durable-task, ai-sdk, reliability, approvals]
sources:
  - raw/2026-12-12-durable-task-ai-sdk/source.md
  - https://techcommunity.microsoft.com/blog/appsonazureblog/announcing-azure-durable-task-integration-for-the-vercel-ai-sdk/4579107
  - https://github.com/vercel-labs/ai-sdk-azure-durable-task
status: active
---

# Azure Durable Task Integration for the AI SDK

## Source summary

The [announcement](https://techcommunity.microsoft.com/blog/appsonazureblog/announcing-azure-durable-task-integration-for-the-vercel-ai-sdk/4579107)
introduces a public-preview integration package connecting TypeScript/JavaScript
AI SDK agents to Azure Durable Task Scheduler. It provides durable execution,
bounded tool retries, persisted approval waits and reconnectable chat without
requiring a rewrite of the agent's business logic.

## Delivery boundaries

- `attachDurability` integrates the runtime; `durableTool` wraps tool execution.
  The reviewed prerequisites include Node.js 22.15+ and an ES module project.
- Committed activity results can survive compatible worker restarts. An
  interrupted activity that has not committed can run again; durability is not
  an exactly-once guarantee for external side effects.
- Persist approval decisions and shared conversation state, including identifiers,
  messages, cursors and retained stream events. Process-local state is not a
  durable approval or reconnect design.
- A browser disconnect does not cancel the run. Idle approval waits do not
  eliminate hosting, storage or infrastructure costs.

**Interpretation:** Offer a reliability pilot that rehearses crashes, duplicate
effects, approval expiry and client reconnection. Define idempotency keys,
retention, access checks and recovery evidence before expanding authority.
No package was installed or workload deployed; preview support and compatibility
must be checked for the intended deployment.

## Related

- [Azure Durable Task](../10-Notes/entities/azure-durable-task.md)
- [Durable Agent Side Effects](../10-Notes/concepts/durable-agent-side-effects.md)
- [Azure](../10-Notes/entities/azure.md)
- [Digital Apps and Innovation](../100-Crucible/DigitalAppsandInnovationSolutionArea.md)
