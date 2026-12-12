---
title: Durable Agent Side Effects
type: concept
created: 2026-12-12
updated: 2026-12-12
tags: [agents, durability, idempotency, approvals, reliability]
sources:
  - https://techcommunity.microsoft.com/blog/appsonazureblog/announcing-azure-durable-task-integration-for-the-vercel-ai-sdk/4579107
status: active
---

# Durable Agent Side Effects

Durable orchestration preserves committed work and resumes execution after
interruptions, but a tool can affect an external system before its result is
committed. Re-execution can therefore duplicate the external effect.
The [AI SDK integration](../../40-Resources/azure-durable-task-ai-sdk.md)
motivates this distinction between orchestration recovery and exactly-once effects.

**Interpretation:** Use idempotency or reconciliation at the effect boundary,
persist approvals in shared storage, bind decisions to the correct run and
action, and rehearse interruption before and after the effect/commit boundary.
Treat reconnectable output and cancellation as separate policies; disappearing
clients do not automatically stop durable work.

## Related

- [Azure Durable Task](../entities/azure-durable-task.md)
- [AI SDK Integration](../../40-Resources/azure-durable-task-ai-sdk.md)
- [Agentic Cloud Operations](agentic-cloud-operations.md)
