---
title: Perception ARTEX Threat Playbooks
type: resource
created: 2026-12-12
updated: 2026-12-12
tags: [perception, artex, exposure, detections, evidence]
sources:
  - raw/2026-12-12-perception-artex-playbooks/source.md
  - https://www.microsoft.com/en-us/security/blog/2026/11/29/defending-against-artex-with-microsoft-perception/
status: active
---

# Perception ARTEX Threat Playbooks

## Source summary

The [November 29 article](https://www.microsoft.com/en-us/security/blog/2026/11/29/defending-against-artex-with-microsoft-perception/)
demonstrates the Protect against a threat playbook using Microsoft and Wiz
ARTEX reporting in an internal simulation environment. Threat Intelligence,
Recon, Detection Authoring and Posture Prioritization agents turn an article
into exposure evidence, detection proposals and ranked fixes.

## Evidence boundaries

The demonstrated counts describe demo tenants, not a production deployment,
accuracy score or comparison of intelligence providers. Configuration-based
candidate exposure does not confirm an exploitable upload or SSRF vulnerability.
Identity-path analysis assumes compromise for modeling without exploiting it.

Detection proposals need analyst review, overlap checks and tenant-specific
tuning. Zero hits over quiet demo data show neither true-positive coverage nor
production readiness. Re-run trusted updated reporting as campaigns evolve,
while retaining provenance and separately verifying fixes.

**Interpretation:** Offer a threat-led exposure review, not autonomous
penetration testing or a promise of complete protection.

## Related

- [ARTEX Defense](artex-agentic-attack-defense.md)
- [Perception Operations](microsoft-perception-operating-guide.md)
- [Microsoft Perception](../10-Notes/entities/microsoft-perception.md)
- [Behavior-First Detection](../10-Notes/concepts/behavior-first-agentic-attack-detection.md)
