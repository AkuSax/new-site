---
title: "CycleTransMorph: diffeomorphic registration of inhale and exhale lung CT"
where: DMIC Lab, UT Austin
year: 2025
repo: https://github.com/AkuSax/CycleTransMorph
weight: 30
thumb: /img/thumb-lungs.webp
still: /img/thumb-lungs-still.webp
summary: A transformer-based model that registers inhale and exhale CT volumes with a smooth, invertible deformation. The local volume change of the deformation gives a map of ventilation.
aliases: [/project/exhale_pred/]
---

Registering a patient's inhale and exhale CT scans shows how each region of the lung expands during a breath, which can be used to estimate regional ventilation.

<figure><picture><source srcset="/img/lungs-still.webp" media="(prefers-reduced-motion: reduce)"><img src="/img/lungs.webp" width="960" height="320" alt="Axial chest CT slices, the ventilation map for the same slices, and the two overlaid."></picture><figcaption>Axial slices through one case: CT, ventilation map and overlay. Color is the Jacobian determinant of the deformation. Red regions expand and blue regions contract.</figcaption></figure>

## Method

A SwinUNETR takes the two volumes as input and predicts a stationary velocity field. The field is integrated by scaling and squaring to give a diffeomorphic deformation, which warps one scan onto the other.

The training loss combines normalized cross-correlation, a smoothness penalty on the deformation, cycle consistency between the inhale-to-exhale and exhale-to-inhale directions, and a penalty on implausible volume change. Training is distributed across GPUs on volumes of 128 × 128 × 128 voxels.

The repository includes evaluation notebooks, one of them for the DIR-Lab dataset.
