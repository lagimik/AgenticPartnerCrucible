# Azure SRE Agent Cross-Team Collaboration

Captured: 2026-12-12. Original paraphrased public-source summary.

Source: https://techcommunity.microsoft.com/blog/appsonazureblog/stop-paging-teams-at-2am-let-sre-agent-ask-their-agents-/4580940

Issue: https://github.com/lagimik/AgenticPartnerCrucible/issues/168

## Source summary

Preview A2A requests provide read-only question/answer collaboration between
separately scoped team agents. The incident system owns assignment, while the
lead gathers evidence and records a root-cause hypothesis. The owning team
proposes remediation; an on-call engineer approves it and verifies recovery.
An incoming connection grants the caller managed identity SRE Agent Standard User.

## Limits

Caldova Pharmacy is a three-team lab, not production or MTTR evidence.
Validate access visibility and supported incident-platform integration.
No role, connection, ticket or remediation was changed.
