# GenFirst vs SeFi-Image 1B Turbo

**8 of 100** pairs at each model’s default resolution · [**5 of 5** extra checks at 512 × 512](00-first-look/at-512.md)

The same prompt and numeric seed go to both models. Open any image to see the original PNG. The gallery updates as pairs finish.

## Latest comparison · [Chai in the rain](04-night/README.md)

> A cinematic photograph from inside a tiny Mumbai tea stall during a midnight downpour, steam rising from a brass kettle, a single bare amber bulb overhead, cyan bus headlights on wet asphalt outside.

Seed **1341**

| GenFirst · 512 × 512 | SeFi Turbo · 1024 × 1024 |
| --- | --- |
| [![Chai in the rain · GenFirst · 512 × 512](04-night/04-night-1-genfirst.png)](04-night/04-night-1-genfirst.png) | [![Chai in the rain · SeFi Turbo · 1024 × 1024](04-night/04-night-1-sefi-1024.png)](04-night/04-night-1-sefi-1024.png) |

## Browse by subject

| Collection | Default-size pairs |
| --- | ---: |
| [First comparisons](00-first-look/README.md) | 4 / 5 |
| [Five views of Jaipur](01-camera/README.md) | 1 / 5 |
| [Close encounters](02-wildlife/README.md) | 1 / 5 |
| [Count and color](03-count/README.md) | 1 / 5 |
| [Light after dark](04-night/README.md) | 1 / 5 |
| People at work | 0 / 5 |
| Signs and lettering | 0 / 5 |
| Macro and miniature | 0 / 5 |
| Glass, metal and mirrors | 0 / 5 |
| Motion and timing | 0 / 5 |
| Architecture and depth | 0 / 5 |
| Faces and expression | 0 / 5 |
| One cabin, five conditions | 0 / 5 |
| One subject, five art materials | 0 / 5 |
| Spatial instructions | 0 / 5 |
| Kitchens and food | 0 / 5 |
| A story in one frame | 0 / 5 |
| Imagined worlds | 0 / 5 |
| Framing and optics | 0 / 5 |
| Complex scenes | 0 / 5 |

## How to read the results

The [full list of prompts and seeds](prompts.json) includes five earlier GenFirst renders and 95 new scenes. The Jaipur, cabin and boat series each hold the seed fixed while changing the viewpoint, weather or art material. Other tests cover subjects such as wildlife, people, signs, reflections and spatial relationships.

| Model | Output | Sampling |
| --- | --- | --- |
| [ByteDance-Seed GenFirst Variant A](https://huggingface.co/ByteDance-Seed/GenFirst) | 512 × 512 | 50 Euler steps, guidance 7.0 from 0.35 to 1.0 |
| [SeFi-Image 1B Turbo](https://github.com/jmliu206/SeFi-Image) · [community BF16 weights](https://huggingface.co/azolca/SeFi-Image) | 1024 × 1024 | 4 steps, guidance 1.0 |

Both models run locally on CPU with BF16 transformer weights. Prompts are passed through unchanged. A shared seed makes each run repeatable within its pipeline. Different models can start from different noise. The models use different pixel counts and sampling budgets, so these examples are for visual comparison.

SeFi also ran five checks at 512 × 512 to show what happens below its default resolution. These appear separately from the 100 default-size pairs.

For non-commercial research. See the model authors’ terms and [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).
