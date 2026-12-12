---
title: Project Perception Agentic Security Stack
type: resource
created: 2026-08-01
updated: 2026-12-12
tags:
  - security
  - agentic-security
  - project-perception
  - ai-security
  - mdash
sources:
  - raw/2026-12-12-perception-operations/source.md
  - raw/2026-12-12-perception-artex-playbooks/source.md
  - https://techcommunity.microsoft.com/blog/perception-blog/from-first-alert-to-verified-outcome-how-to-operationalize-microsoft-perception/4580424
  - https://www.microsoft.com/en-us/security/blog/2026/11/29/defending-against-artex-with-microsoft-perception/
  - https://news.microsoft.com/events/ignite/2026/book-of-news/
  - https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/
  - raw/2026-11-27-artex-agentic-attack-defense/source.md
  - https://blogs.microsoft.com/blog/2026/10/19/securing-the-agentic-insider/
  - raw/2026-10-27-github-open-issues-125-134/issues.md
  - raw/2026-10-27-github-open-issues-125-134/sources.md
  - https://blogs.microsoft.com/blog/2026/07/27/rethinking-security-for-the-age-of-ai/
  - raw/2026-08-01-github-open-issues-30-41/issues.md
status: active
---

# Project Perception Agentic Security Stack

Microsoft blog introducing Project Perception, an agentic security system built around a new cyber stack for the age of AI and machine-speed attacks.

## Summary

Project Perception coordinates red team, blue team, and green team agents in a closed-loop defense system that can perceive risk, reason over context, and take action while keeping humans in control. The proposed cyber stack includes signals and sensors, security context, models, a harness, agents, and actuators.

The article also connects Project Perception to MDASH and MAI-Cyber-1-Flash for software vulnerability management, including reported CyberGym performance and cost improvements.

## October Update: The Agentic Insider

The [October 19 companion article](https://blogs.microsoft.com/blog/2026/10/19/securing-the-agentic-insider/)
extends the earlier security-stack vision to trusted internal agents. Risk can
arise from excessive permissions, changing context, or goal-directed behavior
without an external compromise.

Microsoft describes agent discovery and identity, permission management,
cross-layer signals, dynamic risk assessment, and guardian-agent supervision
and containment across identity, data, endpoints, network, cloud, and runtime.
Human security practitioners remain accountable for judgment and intervention.

**Interpretation:** Inventory agent identities and authority, constrain
side-effecting actions, correlate activity with business context, and exercise
containment and escalation before expanding autonomy. The post's future model
transparency goals are not a present API guarantee, universal protection claim,
or general-availability announcement for every proposed control.

## November threat-report context

The [November 25 ARTEX report](artex-agentic-attack-defense.md) describes
observed abuse of a separate offensive framework, not an internal Perception
agent. It positions Perception Recon Agent as read-only exposure and
identity-path analysis, distinct from authorized exploitation validation.
Defensive investigations still need collected evidence, qualified attribution,
and supported response actions; the report is not proof that every tenant has
all Perception or Defender capabilities enabled.

## Ignite Launch Context

The [Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/)
announces Microsoft Perception, formerly Project Perception, as GA for the
core agents and playbooks announced in July. This updates the earlier vision,
not every capability's availability: the new web pen-test agent and risk
reduction workflow are preview, AI-agent-security playbooks are private
preview, and MDASH retains separate preview/eligibility boundaries.
The [Ignite security inventory](ignite-2026/security.md#perception) preserves
the capability-specific distinctions.

The historical source title and earlier summaries remain for provenance.
GA of the core does not establish tenant enablement, telemetry completeness,
testing permission or blanket protection.

## December operational evidence

The [operating guide summary](microsoft-perception-operating-guide.md) adds
readiness, named review/approval owners, sampled verdicts, detection engineering
and verified-outcome measures. The [ARTEX playbook demonstration](perception-artex-threat-playbooks.md)
uses simulation tenants: exposure candidates and quiet-data query results are
not verified vulnerabilities or production detection coverage.

These sources make adoption more concrete without changing the capability-
specific GA/preview boundaries above or granting unrestricted action authority.

## Partner relevance

- Sharpens the partner narrative for AI defending against AI.
- Connects agentic security, Microsoft Defender/Sentinel/Entra/Purview signals, MDASH, specialized cyber models, and automated remediation.
- Useful for executive security conversations about why legacy alert-centric security operating models need to evolve.

## Related pages

- [ARTEX Agentic Attack Defense](artex-agentic-attack-defense.md)
- [Microsoft Perception](../10-Notes/entities/microsoft-perception.md)
- [Perception Operating Guide](microsoft-perception-operating-guide.md)
- [Perception ARTEX Threat Playbooks](perception-artex-threat-playbooks.md)
- [Behavior-First Agentic Attack Detection](../10-Notes/concepts/behavior-first-agentic-attack-detection.md)
- [SAFE Agent Controls](safe-agent-controls-foundry.md)
- [Deployment-Context AI Risk](../10-Notes/concepts/deployment-context-ai-risk.md)
- [Defender Agentic ISOC](microsoft-defender-agentic-isoc.md)
- [Security Workloads](../100-Crucible/SecuritySolutionArea.md)
