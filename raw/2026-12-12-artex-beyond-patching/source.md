# ARTEX: Beyond Patching

Captured: 2026-12-12. Public source, preserved as an original paraphrased summary;
not a copy of the article.

Source: https://www.microsoft.com/en-us/security/blog/2026/12/11/beyond-patching-protecting-your-business-against-ai-enabled-attacks-like-artex/

Issue provenance:
- https://github.com/lagimik/AgenticPartnerCrucible/issues/172
- https://github.com/lagimik/AgenticPartnerCrucible/issues/165

These two issues contain the same source and are processed once.

## Source summary

Microsoft describes AI-enabled acceleration of familiar attack stages and
active ASP.NET/IIS exploitation. Patching prevents relevant future exploitation
but does not remove existing access. Suspected compromise requires evidence
preservation, persistence investigation and replacement of potentially compromised
machine keys and application secrets.

WAF and AMSI measures supplement patches. Perception can help assess exposure,
propose detections and prioritize fixes; retain human review and verify supported
controls. Incident timings are source examples, not guarantees.

## Limits

No attack, hunt or tenant action was performed. The article's operations-guide
label links to an IIS/WAF article; do not propagate that mismatched destination.
The separately reviewed Perception operations article supplies the guide pointer.
