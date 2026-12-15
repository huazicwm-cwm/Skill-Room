# FLUX Pricing (as stated in the January 2026 guide)

Detail file for `OpenMontageInc__OpenMontage/.claude/skills/flux-best-practices/AGENTS.md`
(Black Forest Labs guide, version 1.0.0, January 2026).

These figures are dated. Verify current pricing at https://bfl.ai/pricing before
quoting a cost to anyone; use its calculator for exact costs at a given resolution.

## FLUX.2 — megapixel-based

1 credit = $0.01 USD. Pricing formula, in cents:
`(firstMP + (outputMP - 1) * mpPrice) + (inputMP * mpPrice)`

| Model | 1st MP | +MP | 1MP T2I | 1MP I2I | Volume recommendation |
| --- | --- | --- | --- | --- | --- |
| FLUX.2 [klein] 4B | 1.4c | 0.1c | $0.014 | $0.015 | High volume, previews |
| FLUX.2 [klein] 9B | 1.5c | 0.2c | $0.015 | $0.017 | High volume, better quality |
| FLUX.2 [pro] | 3c | 1.5c | $0.03 | $0.045 | Production workloads |
| FLUX.2 [max] | 7c | 3c | $0.07 | $0.10 | Hero images, premium |
| FLUX.2 [flex] | 6c | 6c | $0.06 | $0.12 | Typography |
| FLUX.2 [dev] | — | — | Free | Free | Local dev (non-commercial) |

## FLUX.1 — per image

| Model | Price/image | Use case |
| --- | --- | --- |
| FLUX.1 Kontext [pro] | $0.04 | Context-aware editing |
| FLUX.1 Kontext [max] | $0.08 | Max quality editing |
| FLUX1.1 [pro] | $0.04 | Standard T2I |
| FLUX1.1 [pro] Ultra | $0.06 | Ultra high-resolution |
| FLUX1.1 [pro] Raw | $0.06 | Candid photography feel |
| FLUX.1 Fill [pro] | $0.05 | Inpainting |
| FLUX.1 [pro] | $0.05 | Original pro model |
