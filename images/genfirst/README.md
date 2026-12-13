# GenFirst at 512 × 512

[Open the latest GenFirst and SeFi comparisons](../../comparisons/README.md) to see new images as they finish. The five original samples are below.

These images were generated locally with [ByteDance-Seed GenFirst](https://huggingface.co/ByteDance-Seed/GenFirst/tree/5a2fdd943c444e2b019cab922e0391bf8f9163c3/text-to-image/variant-a), MMDiT-XL/2 Variant A. Each image uses the original prompt, 50 Euler steps and guidance 7.0 over the interval [0.35, 1.0]. Select an image to open the original PNG.

## Mug and lemons

> A photo of a red ceramic mug to the left of two yellow lemons on a pale blue table.

| Seed 42 | Seed 8 |
| --- | --- |
| [![Mug and lemons, seed 42](mug-and-lemons.png)](mug-and-lemons.png) | [![Mug and lemons, seed 8](mug-and-lemons-8.png)](mug-and-lemons-8.png) |

## Lion at the station

> A majestic male lion sitting on a railway station platform, a red train in the background, golden morning light, wildlife photograph.

Seed 43

[![Lion at the station](lion-at-the-station.png)](lion-at-the-station.png)

## Deer at the lake

> An oil painting of five deer drinking water at the edge of a woodland lake, autumn trees reflected in the water, warm evening light.

| Seed 44 | Seed 7 |
| --- | --- |
| [![Deer at the lake, seed 44](deer-at-the-lake.png)](deer-at-the-lake.png) | [![Deer at the lake, seed 7](deer-at-the-lake-7.png)](deer-at-the-lake-7.png) |

## Model and license

The [GenFirst implementation](https://github.com/ByteDance-Seed/GenFirst/tree/138509545c1adcec14da7638c0fe3539ff962821) ran on CPU with BF16 MMDiT weights, frozen CLIP-L/14 and the matching Variant A autoencoder. The authors release the weights for non-commercial research under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). See the [model card](https://huggingface.co/ByteDance-Seed/GenFirst) for attribution and third-party terms.
