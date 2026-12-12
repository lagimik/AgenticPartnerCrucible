---
title: Azure Durable Task
type: entity
created: 2026-12-12
updated: 2026-12-12
tags: [azure, durable-task, orchestration, reliability]
sources:
  - https://techcommunity.microsoft.com/blog/appsonazureblog/announcing-azure-durable-task-integration-for-the-vercel-ai-sdk/4579107
status: active
---

# Azure Durable Task

Azure Durable Task Scheduler provides the orchestration backing for the
reviewed AI SDK integration. The integration package is public preview;
that status should not be generalized to every Scheduler capability.

Persisted execution results and approval waits improve recovery, but do not
make external side effects exactly-once or remove hosting costs.

## Related

- [AI SDK Integration](../../40-Resources/azure-durable-task-ai-sdk.md)
- [Durable Agent Side Effects](../concepts/durable-agent-side-effects.md)
- [Azure](azure.md)
