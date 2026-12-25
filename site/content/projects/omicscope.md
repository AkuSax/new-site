---
title: "OmicScope: an interactive explorer for spatial transcriptomics"
where: Open-source software
year: 2025
repo: https://github.com/AkuSax/OmicScope
demo: http://omicscope.akulsaxena.me
weight: 20
thumb: /img/thumb-omicscope.webp
still: /img/thumb-omicscope-still.webp
summary: A browser dashboard for 10x Visium and other AnnData datasets. It links the tissue and UMAP views of the same spots, with gene search and expression overlaid on histology.
---

OmicScope opens a standard AnnData object as a dashboard in the browser, so that spatial expression can be explored without writing plotting code.

<figure><picture><source srcset="/img/omicscope-still.webp" media="(prefers-reduced-motion: reduce)"><img src="/img/omicscope.webp" width="1200" height="670" alt="OmicScope stepping through a human lymph node dataset: the stained tissue, two genes on the UMAP, and Leiden clusters."></picture><figcaption>A human lymph node dataset: the tissue view, the expression of two genes on the UMAP, and Leiden clusters.</figcaption></figure>

It switches between spatial and UMAP coordinates for the same spots, overlays expression on the H&E image, and lets the user search for any gene in the dataset. Gene descriptions are fetched from MyGene.info.

## Usage

```python
import scanpy as sc
import omicscope

adata = sc.read_h5ad("my_sample.h5ad")
omicscope.view(adata)
```

The object needs spatial coordinates, a UMAP embedding and Leiden cluster labels.
