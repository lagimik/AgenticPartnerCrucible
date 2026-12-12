# Foundry Open Models on AMD MI300X

Captured: 2026-12-12. Original paraphrased public-source summary.

Source: https://techcommunity.microsoft.com/blog/azureinfrastructureblog/fast-adoption-and-strong-performance-for-open-models-on-foundry-with-amd-instinc/4580807

Issue: https://github.com/lagimik/AgenticPartnerCrucible/issues/166

## Source summary

Microsoft summarizes Signal65 tests of four Foundry Managed Compute open-model
templates against hand-tuned MI300X servers at matching GPU counts. Reported
full load requires median decoding of at least 10 tokens/sec and p95 first-token
latency within 20 seconds. Context, model, GPU count and shipped settings matter.
Dedicated compute suits predictable demand; serverless or expert-managed fleets
may suit different usage.

Underlying report pointer: https://signal65.com/research/ai/deploy-open-models-in-minutes-mi300x/

## Limits

The underlying report was not independently reviewed or reproduced. GPU-time
session cost is not total production cost; test-time rates, deployment times and
relative speed are not customer quotes or guarantees.
