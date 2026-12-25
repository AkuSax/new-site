---
title: In-context methylation deconvolution with incomplete references
where: Course project, NYU
year: 2026
repo: https://github.com/AkuSax/in-context-methylation-deconvolution
slides: /talks/methylation-deconvolution/
weight: 10
thumb: /img/thumb-network.webp
still: /img/thumb-network-still.webp
summary: A reference-conditioned network that estimates cell-type fractions from bulk blood methylation, with an explicit fraction for cell types missing from the reference. It reduces error by 17% when a type is missing, but does not beat the classical solver when the reference is complete.
---

Reference-based deconvolution estimates the cell-type composition of a blood sample from its DNA methylation. It works well when the reference panel contains every cell type in the sample. When a type is missing, classical solvers assign its signal to the types that remain.

This project trains a network that takes an arbitrary reference panel and a bulk methylation profile, and returns a fraction for each reference type plus an "other" fraction for signal the panel cannot explain. It is trained only on simulated mixtures of public sorted-cell arrays, and starts from the robust partial correlation (RPC) fit used by EpiDISH.

<figure class="deck"><iframe src="/talks/methylation-deconvolution/" title="Slides: Deconvolving blood methylation when the reference is wrong" loading="lazy" allowfullscreen></iframe><figcaption>Class presentation, November 2026. Use the arrows to move through the slides, or <a href="/talks/methylation-deconvolution/">open them on their own page</a>.</figcaption></figure>

<figure><picture><source srcset="/img/network-still.webp" media="(prefers-reduced-motion: reduce)"><img src="/img/network.webp" width="1400" height="538" alt="Diagram of the network. Inputs are the bulk profile, RPC residuals and weights, and the reference panel. Axial attention runs across CpGs within one cell type, then across types within one CpG. Outputs are a Dirichlet over retained types and a zero-inflated Beta for the other fraction."></picture><figcaption>The network has one token per CpG and reference type. Attention runs across CpGs within each type, then across types within each CpG, for four blocks.</figcaption></figure>

## Results

The held-out test used 12 physical mixtures and a 12-type reference. It was run once, with targets fixed in advance.

<figure><img src="/img/deconv.webp" width="1066" height="598" alt="Bar chart of error for RPC and the network. Complete reference: 1.81 and 2.03. One type missing: 3.21 and 2.65. Missing, excluding neutrophils: 3.20 and 2.65."><figcaption>Error on retained cell types, in percentage points. "Frozen v6" is the network.</figcaption></figure>

With one cell type missing, error fell from 3.21 to 2.65, a 17% reduction against a target of 30%. With a complete reference, RPC remained better (1.81 against 2.03) and is still the right default. The "other" fraction responds to large omissions but not to closely related cell types, and it is not calibrated.

The repository documents the evaluation protocol, further experiments and limitations.
