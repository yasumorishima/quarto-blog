---
title: "What Do Hard-Throwing Pitchers Do Differently? Motion Capture Data from 100 Pitchers"
published: true
description: "Arm speed explains 68% of the differences in pitch speed between 100 pitchers. Three body movements are also related to pitch speed, but at the same arm speed only lead-leg force still is. A corrected re-analysis."
tags: python, baseball, datascience, biomechanics
canonical_url: https://zenn.dev/shogaku/articles/baseball-cv-efficient-throwing
cover_image:
---

> **Correction (December 2026)**: This article was rewritten. The first version (March 2026) said that pitchers with the same arm speed can differ by 10 mph because of how they use their bodies. That conclusion, and the five body factors behind it, were wrong and are withdrawn. The reasons are at the end.

> **License**: Motion capture data from the [Driveline OpenBiomechanics Project](https://www.openbiomechanics.org/) under **CC BY-NC-SA 4.0** (non-commercial, share-alike).
> **Citation**: Wasserberger KW, Brady AC, Besky DM, Jones BR, Boddy KJ. *The OpenBiomechanics Project: The open source initiative for anonymized, elite-level athletic motion capture data.* (2022).
> License: https://creativecommons.org/licenses/by-nc-sa/4.0/
> The graphs and GIFs in this article follow the same license. Employees, contractors, associates and significant shareholders of professional sports organizations or financial analysis firms may not use this data for any purpose. See the [data license](https://github.com/drivelineresearch/openbiomechanics/blob/main/LICENSE-DATA.md).

## The short version

1. **Arm speed explains about 70% (68%) of the differences in pitch speed.** For 70 of the 100 pitchers, the pitch speed predicted from arm speed was within 2.7 mph of the real one.
2. **Three movements are related to pitch speed** when body size and the other movements are held equal: torso rotation speed, layback, and how hard the lead leg pushes into the ground.
3. **At the same arm speed, only lead-leg force still shows a confirmed relation.** Pitchers with 1 SD more force (0.30 body weights) throw about 1 mph faster on average.
4. **I could not confirm a relation between stride length and pitch speed.**

→ **GitHub**: https://github.com/yasumorishima/baseball-cv

---

## Key terms

| Term | Meaning |
|---|---|
| **Motion capture** | Cameras record markers on the body and turn them into 3D coordinates |
| **Arm speed** | Peak speed of the wrist just before release (m/s) |
| **Layback** | How far the throwing arm lies back (shoulder external rotation) |
| **Lead-leg force** | Largest ground force under the front foot before release, in multiples of body weight |
| **R²** | How much of the difference between people is explained: 1 = all of it, 0 = none |
| **1 SD** | Standard deviation: the typical spread of a measurement |

---

## Data and method

- 411 pitches from 100 pitchers, measured once each at one facility (75 of the 100 are college players)
- Pitch speed, joint movements and ground forces are the measurements that come with the dataset, or are computed from them
- I averaged each pitcher's pitches, so one pitcher is one data point
- The questions and decision rules were [fixed in a document](https://github.com/yasumorishima/baseball-cv/blob/master/body_efficiency/SPEED_MODEL_PLAN.md) before I looked at how the new movement measurements relate to pitch speed (I already knew the results of my earlier, smaller analysis)

When you test many things, some look related by chance. I used the Holm correction, which makes the test stricter as the number of tests grows. "Confirmed" means p < 0.05 after this correction. The intervals below are not corrected, so one that just excludes 0 can still be "not confirmed".

R² also never goes down when you add variables, even useless ones. So I also checked how well the model predicts pitchers it has not seen (cross-validation).

---

## Arm speed explains about 70% of pitch speed

![Scatter plots of arm speed against pitch speed, and bat speed against exit velocity](https://raw.githubusercontent.com/yasumorishima/baseball-cv/master/data/output/published/speed_vs_ball_en.png)
*Pitchers are on the left. One dot is one person's average. The band is labeled "about two thirds"; here it holds 70 of 100 pitchers. The right side is covered in the [hitting article](https://dev.to/yasumorishima/does-exit-velocity-come-from-the-front-foot-exploring-driveline-motion-capture-data-4d40).*

Arm speed alone explains 68% of the differences in pitch speed. Just before release the hand is still holding the ball, so this is close to obvious. The interesting part is what the rest of the body adds.

---

## Three movements are related to pitch speed

![Size and certainty of the relation between each movement and ball speed](https://raw.githubusercontent.com/yasumorishima/baseball-cv/master/data/output/published/speed_effects_en.png)
*Pitchers are on the left. Filled dots: relation confirmed. Open dots: not confirmed.*

The table shows the difference in pitch speed (mph) for a pitcher who is 1 SD higher in each movement. Brackets are 95% confidence intervals; bold means the relation was confirmed. "Same" means held equal in the calculation.

| Movement (1 SD) | Same body size and other movements | Also same arm speed |
|---|---|---|
| Lead-leg force (0.30 body weights) | **+1.3** [0.6, 2.2] | **+1.0** [0.5, 1.6] |
| Torso rotation speed (85 °/s) | **+1.7** [0.8, 2.6] | +0.7 [0.0, 1.3] |
| Layback (9.9°) | **+1.6** [0.8, 2.3] | +0.3 [−0.3, 0.9] |
| Forward speed of the body (0.24 m/s) | +0.6 [−0.6, 1.7] | +0.3 [−0.5, 1.0] |
| Hip-shoulder separation (6.5°) | +0.2 [−0.8, 1.1] | +0.2 [−0.5, 0.8] |
| Lead-knee extension (11°) | +0.1 [−0.8, 1.1] | 0.0 [−0.6, 0.6] |
| Stride length (5.6% of height) | −0.1 [−1.3, 1.2] | −0.3 [−1.0, 0.5] |
| Pelvis rotation speed (91 °/s) | −0.2 [−1.1, 0.6] | +0.2 [−0.3, 0.8] |

- **Torso rotation and layback**: the difference can no longer be confirmed once arm speed is held equal. That would fit the idea that they work through arm speed, but this analysis cannot prove it.
- **Lead-leg force**: about 1 mph per 1 SD remains at the same arm speed. It also remains when the impact of landing is left out. I added that check after seeing the first results, and it covers 98 pitchers, because the force recordings of two were out of sync.
- **Hip-shoulder separation**: when I looked at each movement alone, holding only body size equal, this one was confirmed too (+1.3 mph; also added afterwards). Stride length was not, even then.

All the movements together improve the prediction only slightly over arm speed and body size (cross-validated R² 0.65 → 0.69).

---

## Comparing two pitchers does not tell you why

![Two pitchers with almost the same arm speed and body size, and the force under their front foot](https://raw.githubusercontent.com/yasumorishima/baseball-cv/master/data/output/published/lead_leg_pair_en.gif)
*Colored leg: lead leg. Arrow and lower graph: force under the front foot, in body weights (BW). Each pitcher is shown by one pitch.*

These two pitchers have almost the same arm speed and body size. There are 30 pairs with the same throwing hand and similar arm speed (within 0.2 m/s), height (within 3 cm) and weight (within 5 kg). From those I took the pair with the largest difference in lead-leg force, without looking at pitch speed.

Across the 100 pitchers, more force goes with a faster pitch. In this pair it is the other way round: the pitcher on the left has less force and throws 2.5 mph harder (87.6 against 85.1; the picture shows rounded numbers). In 20 of the 30 pairs, the one with more force threw harder.

The 3.1 body weights of the pitcher on the right is the impact of landing. Without it, the values are 2.6 (right) and 2.2 (left).

Watching two motions side by side makes you feel you have found the reason, but two people cannot explain a difference in pitch speed.

---

## Limits

- One facility, one session per person, mostly college players. It may not apply to professionals in general.
- "Related" does not mean that changing the movement makes the pitch faster.
- "Not confirmed" does not prove that there is no relation.
- Some movements change together, such as stride length and forward speed of the body, and cannot be separated cleanly.

## Summary

- Arm speed explains about 70% of the differences in pitch speed
- Torso rotation speed, layback and lead-leg force are related to pitch speed when body size and the other movements are held equal
- At the same arm speed, only lead-leg force still shows a difference (about 1 mph per 1 SD)
- A relation with stride length was not confirmed

## What was wrong in the first version

The first version used about 60 pitchers and claimed a 10 mph gap at the same arm speed. These were the main errors:

- **The groups guaranteed the gap.** I sorted pitchers by how much faster they threw than their arm speed predicted, and then compared the top and bottom fifths. Such groups always differ in pitch speed, whatever the pitchers do with their bodies.
- **Foot landing was detected too early**, by a median of 0.125 seconds. Stride length and the movement of the front leg depend on it.
- **I called them professional pitchers.** Most pitchers in this dataset are college players.

With 100 pitchers and the dataset's own measurements, the conclusion changed.

→ **Code and all numbers**: https://github.com/yasumorishima/baseball-cv

**Data**: [Driveline OpenBiomechanics Project](https://www.openbiomechanics.org/) (CC BY-NC-SA 4.0, non-commercial, not for professional sports organizations)
