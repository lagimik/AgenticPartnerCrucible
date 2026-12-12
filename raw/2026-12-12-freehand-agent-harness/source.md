# FreeHand Agent Harness

Captured: 2026-12-12. Original paraphrased README and repository metadata.

Source: https://github.com/microsoft/FreeHand

Issue: https://github.com/lagimik/AgenticPartnerCrucible/issues/161

## Source summary

The public repository metadata identifies an MIT license. The README describes
an alpha harness with a short runtime prompt, one bash tool and model-controlled
context. Its hypothesis favors frontier models; traditional harnesses can do
better with weaker models.

FreeHand explicitly has no sandbox or approval prompts; commands run with the
user's permissions. macOS/Linux and Linux under WSL2 are supported; native Windows
is forthcoming. Desktop builds are beta/preview.

## Limits

Use an isolated container/VM for evaluation with scoped data and credentials.
Maintainer benchmark claims were not reproduced and are not enterprise support
or general superiority evidence. No installation or execution was performed.
