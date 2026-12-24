---
title: "What Do Hitters with High Exit Velocity Do Differently? Motion Capture Data from 98 Hitters"
published: true
description: "Bat speed explains 70% of the differences in exit velocity between hitters. Once bat speed is known, I could not confirm that body movements improve the prediction. A corrected re-analysis."
tags: python, baseball, datascience, biomechanics
canonical_url: https://zenn.dev/shogaku/articles/baseball-cv-hitting-frontleg
cover_image:
---

> **Correction (December 2026)**: This article was rewritten. The first version (March 2026) said that bat speed explains almost nothing and that the front leg does. That was wrong and is withdrawn: the "bat speed" I used was wrist speed. The reasons are at the end.

> **License**: Motion capture data from the [Driveline OpenBiomechanics Project](https://www.openbiomechanics.org/) under **CC BY-NC-SA 4.0** (non-commercial, share-alike).
> **Citation**: Wasserberger KW, Brady AC, Besky DM, Jones BR, Boddy KJ. *The OpenBiomechanics Project: The open source initiative for anonymized, elite-level athletic motion capture data.* (2022).
> License: https://creativecommons.org/licenses/by-nc-sa/4.0/
> The graphs and GIFs in this article follow the same license. Employees, contractors, associates and significant shareholders of professional sports organizations or financial analysis firms may not use this data for any purpose. See the [data license](https://github.com/drivelineresearch/openbiomechanics/blob/main/LICENSE-DATA.md).

## The short version

1. **Bat speed explains about 70% of the differences in exit velocity.** Hitters whose bat is 1 mph faster hit the ball 1.2 mph harder on average.
2. **Once bat speed is known, I could not confirm that body movements improve the prediction.**
3. **I could not narrow down which movement matters.** The movements as a group are related to exit velocity, but some of them go together, and with 96 hitters I could not confirm the part of each one.
4. **I could not confirm a relation between stride length and exit velocity.**

→ **GitHub**: https://github.com/yasumorishima/baseball-cv

---

## Key terms

| Term | Meaning |
|---|---|
| **Motion capture** | Cameras record markers on the body and turn them into 3D coordinates |
| **Exit velocity** | Speed of the ball right after it leaves the bat |
| **Bat speed** | Speed of the bat at contact (measured, mph) |
| **Lead-leg force** | Largest ground force under the front foot, in multiples of body weight |
| **R²** | How much of the difference between people is explained: 1 = all of it, 0 = none |
| **1 SD** | Standard deviation: the typical spread of a measurement |

---

## Data and method

- 677 swings from 98 hitters, measured once each at one facility (74 of the 98 are college players)
- After leaving out people with missing measurements: 97 hitters for bat speed, 96 for body movements
- Bat speed, joint movements and ground forces are the measurements that come with the dataset, or are computed from them
- I averaged each hitter's swings, so one hitter is one data point
- The questions and decision rules were [fixed in a document](https://github.com/yasumorishima/baseball-cv/blob/master/body_efficiency/SPEED_MODEL_PLAN.md) before I looked at how the new movement measurements relate to exit velocity (I already knew the results of my earlier, smaller analysis and the relation between bat speed and exit velocity)

When you test many things, some look related by chance. I used the Holm correction, which makes the test stricter as the number of tests grows. "Confirmed" means p < 0.05 after this correction. The intervals below are not corrected, so one that just excludes 0 can still be "not confirmed". Whenever I compare two models, both use exactly the same people.

---

## Bat speed explains about 70% of exit velocity

![Scatter plots of arm speed against pitch speed, and bat speed against exit velocity](https://raw.githubusercontent.com/yasumorishima/baseball-cv/master/data/output/published/speed_vs_ball_en.png)
*Hitters are on the right. One dot is one person's average. The band is labeled "about two thirds"; here it holds 76 of 97 hitters. The left side is covered in the [pitching article](https://dev.to/yasumorishima/why-two-pitchers-with-the-same-arm-speed-differ-by-10-mph-a-motion-capture-analysis-ljk).*

Bat speed alone explains 70% of the differences in exit velocity. The bat hits the ball directly, so this is close to obvious.

For 76 of the 97 hitters, the exit velocity predicted from bat speed was within 3.7 mph of the real one.

---

## Adding body movements: no confirmed improvement

I compared how well each model predicts hitters it has not seen (cross-validated R²).

| | Without body movements | With body movements |
|---|---|---|
| Bat speed + body size | 0.68 | 0.67 (no better) |
| Body size only | 0.15 | **0.23** (better) |

Body movements are not unrelated to exit velocity: without bat speed in the model, they improve the prediction. But once bat speed is known, I could not confirm that they add anything new.

With each hitter's best swing instead of the average, there was a very small improvement (0.72 → 0.73). I give priority to the average, because that was the analysis I had planned.

---

## Which movement matters? I could not narrow it down

![Size and certainty of the relation between each movement and ball speed](https://raw.githubusercontent.com/yasumorishima/baseball-cv/master/data/output/published/speed_effects_en.png)
*Hitters are on the right. Open dots mean the relation was not confirmed. For hitters, all of them are open.*

With body size and the other movements held equal, not a single movement could be confirmed.

The next table holds only body size equal and looks at one movement at a time. I added this analysis after seeing the first results. It shows the difference in exit velocity (mph) for a hitter who is 1 SD higher, with 95% confidence intervals. The numbers differ from the figure because different things are held equal.

| Movement (1 SD) | Difference in exit velocity | Relation |
|---|---|---|
| Torso rotation speed (72 °/s) | +2.2 [0.7, 3.6] | confirmed |
| Pelvis rotation speed (69 °/s) | +1.7 [0.4, 3.3] | confirmed |
| Forward speed of the body (0.17 m/s) | +1.6 [0.6, 2.6] | confirmed |
| Lead-leg force (0.41 body weights) | +1.6 [0.5, 3.0] | confirmed |
| Hip-shoulder separation (6.9°) | +0.7 [−0.5, 2.0] | not confirmed |
| Stride length (4.3% of height) | +0.5 [−0.6, 1.7] | not confirmed |

Hitters who rotate their torso or pelvis faster tend to hit the ball harder. But people with a fast torso also tend to have a fast pelvis, and the number of hitters is limited, so I cannot say that one particular movement is the reason.

---

## Limits

- One facility, one session per person, mostly college players. It may not apply to MLB or NPB hitters.
- "Related" does not mean that changing the movement makes the ball come off harder.
- "Not confirmed" does not prove that there is no relation, and it does not show that the front leg is unimportant. Some things were not examined here, such as when the front knee stops after landing.

## Summary

- Bat speed explains about 70% of the differences in exit velocity
- Once bat speed is known, I could not confirm that body movements improve the prediction
- This data could not narrow down which movement matters
- A relation with stride length was not confirmed

## What was wrong in the first version

The first version used 40 hitters and claimed that bat speed barely predicts exit velocity. There were three main errors:

- **"Bat speed" was wrist speed.** For the 38 hitters I could match, the measured bat speed explains 63% of exit velocity; wrist speed explains 10%.
- **The steps compared different people.** Adding stride length dropped the sample from 40 hitters to 27, so the jump in R² came mostly from the change of people.
- **The groups guaranteed the gap.** I sorted hitters by how much harder they hit than predicted, and then compared the top and bottom fifths.

With 98 hitters and measured bat speed, the conclusion is the opposite.

→ **Code and all numbers**: https://github.com/yasumorishima/baseball-cv

**Data**: [Driveline OpenBiomechanics Project](https://www.openbiomechanics.org/) (CC BY-NC-SA 4.0, non-commercial, not for professional sports organizations)
