---
title: "FibLDM: synthetic CT of lung fibrosis with latent diffusion"
where: DMIC Lab, UT Austin
year: 2025
repo: https://github.com/AkuSax/FibLDM
weight: 40
thumb: /img/thumb-fibldm.webp
summary: Stable Diffusion fine-tuned with low-rank adaptation to generate axial lung CT slices, conditioned on lobe segmentation masks, to supplement scarce fibrosis data.
aliases: [/project/fibldm/]
---

CT scans of lung fibrosis are scarce, which limits the training of segmentation models. FibLDM adapts Stable Diffusion v1.5 to generate synthetic axial slices that could supplement them.

<figure><img src="/img/fibldm.webp" width="1062" height="532" alt="Generated lung CT slices, each above the lobe mask that conditioned it."><figcaption>Validation samples from several training runs. Each generated slice is shown above its conditioning mask.</figcaption></figure>

The U-Net is fine-tuned with low-rank adaptation (LoRA) on latent representations of lung CT slices. The repository also contains DreamBooth and ControlNet training code. The latter conditions generation on lobe masks.
