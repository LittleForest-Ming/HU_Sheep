# HU Sheep

HU Sheep is a breed-specific parametric template for reconstructing the 3D shape of individual Hu sheep from a single view. It represents body shape and posture separately, so that animals observed in different poses can be measured in a standardised standing pose while retaining their individual proportions.

## Template structure

The triangulated mesh follows the contours of the head, trunk and limbs. The skeleton is shown through a translucent surface to reveal how the joints are arranged within the body.

![HU Sheep in a standing pose, shown from the same angle in both panels. The surface mesh is on the left and the articulated skeleton is on the right.](./hu-sheep-structure.png)

## Rotate the mesh

[Open the interactive mesh viewer](https://littleforest-ming.github.io/HU_Sheep/) to rotate the mesh by hand, play a full turn or pause at a particular angle.

<a href="https://littleforest-ming.github.io/HU_Sheep/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./hu-sheep-orbit-poster.webp">
    <img src="./hu-sheep-orbit.gif" width="540" alt="A full turn around the Hu sheep surface mesh. Open the viewer to control the rotation.">
  </picture>
</a>

## Shape parameters

The individual shape vector **β** comprises 15 anatomical proportion coefficients (**α**), 6 muzzle coefficients, 36 regional surface coefficients and 3 population shape coefficients.

| Indices in β | Count | Parameter group | Coefficients in template order |
| --- | ---: | --- | --- |
| 1–3 | 3 | Body proportions | Body half-width, body length, standing height |
| 4–6 | 3 | Head proportions | Head length, head height, head width |
| 7–10 | 4 | Trunk proportions | Chest width, chest depth, abdominal width, abdominal depth |
| 11–12 | 2 | Limb proportions | Forelimb shank length, hindlimb shank length |
| 13–15 | 3 | Chest, rump and neck | Lower chest contour, rump depth, neck length |
| 16–21 | 6 | Muzzle shape | Nasal bridge height, lower jaw depth, muzzle-tip thickness, nasal width, forward projection of the lateral nasal margins, muzzle length |
| 22–45 | 24 | Regional surface shape | Surface modes 1–4. Each mode has one coefficient per region, in the order trunk, neck, cranium, forelimbs, hindlimbs and tail. |
| 46–48 | 3 | Population shape | The first three principal components of residual body shape variation across individuals |
| 49–60 | 12 | Regional surface shape | Surface modes 5–6, each in the same six-region order |
| **1–60** | **60** | **Full shape vector** | |

## Availability

We will release the HU Sheep template in this repository immediately upon publication of the study.
