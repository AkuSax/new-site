---
title: Pan-cancer classification from RNA-seq and copy number
where: Notebook
year: 2025
notebook: /projects/tgca-classifier/classifer.html
weight: 50
thumb: /img/thumb-tcga.webp
summary: A comparison of classifiers on TCGA with and without copy-number features. Adding them raised the best test accuracy from 94.4% to 95.3%.
aliases: [/project/tgca-classifier/]
---

This study asks whether combining copy-number variation with RNA-seq classifies TCGA cancer types more accurately than RNA-seq alone.

<figure><img src="/img/tcga.webp" width="1190" height="758" alt="t-SNE plot of TCGA test samples colored by cancer type."><figcaption>t-SNE of the test set, colored by cancer type.</figcaption></figure>

On RNA-seq alone, the best model was a tuned logistic regression with 94.39% test accuracy. With copy-number features added, the best accuracy was 95.30%, and every model type improved except k-nearest neighbors, which fell from 90.55% to 78.59%. That model weighs all features equally, so the 1,000 added features mostly contributed noise.
