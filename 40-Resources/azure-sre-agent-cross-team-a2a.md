---
title: Azure SRE Agent Cross-Team A2A
type: resource
created: 2026-12-12
updated: 2026-12-12
tags: [azure-sre-agent, a2a, incident-response, isolation]
sources:
  - raw/2026-12-12-sre-agent-cross-team/source.md
  - https://techcommunity.microsoft.com/blog/appsonazureblog/stop-paging-teams-at-2am-let-sre-agent-ask-their-agents-/4580940
status: active
---

# Azure SRE Agent Cross-Team A2A

## Source summary

The [cross-team article](https://techcommunity.microsoft.com/blog/appsonazureblog/stop-paging-teams-at-2am-let-sre-agent-ask-their-agents-/4580940)
uses preview A2A question/answer collaboration between separately scoped team
agents. Requests are read-only; the incident system retains ticket and team
assignment ownership.

The lead gathers other teams' evidence and records a root-cause hypothesis.
The owning team proposes remediation, its on-call engineer approves it, and
recovery is verified before ticket resolution. The three-team Caldova Pharmacy
example is a lab, not evidence of production MTTR reduction.

## Delivery boundaries

- Preserve separate telemetry, code and permission scopes. A2A connectivity is
  not a reason to merge team authority or expose unrelated context.
- The described incoming connection grants the caller's managed identity the
  SRE Agent Standard User role. Validate supported roles, caller identity and
  intended information visibility before connecting teams.
- Evidence-bearing replies are hypotheses to verify, not authorization to make
  a change. Human-approved remediation remains separate from read-only A2A.
- Check supported incident-platform integration and routing; do not infer that
  mentioning ServiceNow, PagerDuty and Azure Monitor enables them simultaneously.

**Interpretation:** Pilot cross-team incident replay with access-isolation tests,
auditable handoffs and workload recovery criteria.

## Related

- [Azure SRE Agent](../10-Notes/entities/azure-sre-agent.md)
- [Incident Response Playbook](azure-sre-agent-incident-response-playbook.md)
- [Enterprise Adoption](azure-sre-agent-enterprise-adoption.md)
- [Agentic Cloud Operations](../10-Notes/concepts/agentic-cloud-operations.md)
