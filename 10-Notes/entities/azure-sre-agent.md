---
title: Azure SRE Agent
type: entity
created: 2026-10-16
updated: 2026-12-12
tags: [azure, sre, operations, reliability, agentic-ai]
sources:
  - https://techcommunity.microsoft.com/blog/appsonazureblog/stop-paging-teams-at-2am-let-sre-agent-ask-their-agents-/4580940
  - https://techcommunity.microsoft.com/blog/appsonazureblog/enterprise-adoption-guide-for-azure-sre-agent-part-1-deploying-your-first-azure-/4564306
  - https://techcommunity.microsoft.com/blog/appsonazureblog/enterprise-adoption-guide-for-azure-sre-agent-part-2-from-one-team-to-enterprise/4564311
status: active
---

# Azure SRE Agent

Microsoft's Azure operations agent combines operational context and tools to
investigate issues and support bounded workflows. The October 2026 adoption
series recommends a measured, read-only first use case before reviewed
automation and broader enterprise adoption.

## Important Boundary

An agent's users share its context, memory, knowledge, and configuration.
User RBAC roles do not partition that context. Sharing and topology decisions
must account for what every user may see and what the agent may change.

The [December A2A preview](../../40-Resources/azure-sre-agent-cross-team-a2a.md)
adds read-only questions between separately scoped team agents. Incident
assignment, remediation approval and recovery verification remain separately
owned; cross-team connectivity does not merge permission or visibility scopes.

## Related Pages

- [Microsoft](./microsoft.md)
- [First Deployment and Workflow Adoption](../../40-Resources/azure-sre-agent-first-deployment.md)
- [Enterprise Adoption and Governance](../../40-Resources/azure-sre-agent-enterprise-adoption.md)
- [Configuration Guide](../../40-Resources/azure-sre-agent-configuration-guide.md)
- [Incident Response Playbook](../../40-Resources/azure-sre-agent-incident-response-playbook.md)
- [Cross-Team A2A Preview](../../40-Resources/azure-sre-agent-cross-team-a2a.md)
- [Agentic Cloud Operations](../concepts/agentic-cloud-operations.md)
