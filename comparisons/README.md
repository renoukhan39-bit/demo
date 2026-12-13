# GenFirst vs SeFi-Image 1B Turbo

**34 of 100** pairs at each model’s default resolution · [**5 of 5** extra checks at 512 × 512](00-first-look/at-512.md)

The same prompt and numeric seed go to both models. Open any image to see the original PNG. The gallery updates as pairs finish.

## Latest comparison · [Staircase spiral](10-architecture/README.md)

> Looking straight up through the center of a spiral staircase in an old library. Dark wooden railings coil toward a circular stained-glass skylight. Wide-angle architectural photograph.

Seed **1402**

| GenFirst · 512 × 512 | SeFi Turbo · 1024 × 1024 |
| --- | --- |
| [![Staircase spiral · GenFirst · 512 × 512](10-architecture/10-architecture-2-genfirst.png)](10-architecture/10-architecture-2-genfirst.png) | [![Staircase spiral · SeFi Turbo · 1024 × 1024](10-architecture/10-architecture-2-sefi-1024.png)](10-architecture/10-architecture-2-sefi-1024.png) |

## Browse by subject

| Collection | Default-size pairs |
| --- | ---: |
| [First comparisons](00-first-look/README.md) | 5 / 5 |
| [Five views of Jaipur](01-camera/README.md) | 2 / 5 |
| [Close encounters](02-wildlife/README.md) | 2 / 5 |
| [Count and color](03-count/README.md) | 2 / 5 |
| [Light after dark](04-night/README.md) | 2 / 5 |
| [People at work](05-people/README.md) | 2 / 5 |
| [Signs and lettering](06-text/README.md) | 2 / 5 |
| [Macro and miniature](07-scale/README.md) | 2 / 5 |
| [Glass, metal and mirrors](08-materials/README.md) | 2 / 5 |
| [Motion and timing](09-action/README.md) | 2 / 5 |
| [Architecture and depth](10-architecture/README.md) | 2 / 5 |
| [Faces and expression](11-portraits/README.md) | 1 / 5 |
| [One cabin, five conditions](12-weather/README.md) | 1 / 5 |
| [One subject, five art materials](13-medium/README.md) | 1 / 5 |
| [Spatial instructions](14-space/README.md) | 1 / 5 |
| [Kitchens and food](15-food/README.md) | 1 / 5 |
| [A story in one frame](16-story/README.md) | 1 / 5 |
| [Imagined worlds](17-worlds/README.md) | 1 / 5 |
| [Framing and optics](18-lenses/README.md) | 1 / 5 |
| [Complex scenes](19-constraints/README.md) | 1 / 5 |

## How to read the results

The [full list of prompts and seeds](prompts.json) includes five earlier GenFirst renders and 95 new scenes. The Jaipur, cabin and boat series each hold the seed fixed while changing the viewpoint, weather or art material. Other tests cover subjects such as wildlife, people, signs, reflections and spatial relationships.

| Model | Output | Sampling |
| --- | --- | --- |
| [ByteDance-Seed GenFirst Variant A](https://huggingface.co/ByteDance-Seed/GenFirst) | 512 × 512 | 50 Euler steps, guidance 7.0 from 0.35 to 1.0 |
| [SeFi-Image 1B Turbo](https://github.com/jmliu206/SeFi-Image) · [community BF16 weights](https://huggingface.co/azolca/SeFi-Image) | 1024 × 1024 | 4 steps, guidance 1.0 |

Both models run locally on CPU with BF16 transformer weights. Prompts are passed through unchanged. A shared seed makes each run repeatable within its pipeline. Different models can start from different noise. The models use different pixel counts and sampling budgets, so these examples are for visual comparison.

SeFi also ran five checks at 512 × 512 to show what happens below its default resolution. These appear separately from the 100 default-size pairs.

For non-commercial research. See the model authors’ terms and [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).
