---
title: "TRACE: a toolkit for cell-free DNA analysis"
where: Software
year: 2025
repo: https://github.com/AkuSax/TRACE
weight: 70
summary: A web application and Snakemake pipeline that turns cell-free DNA sequencing into fragment and methylation features.
---

TRACE (Tool for Rapid Analysis of Circulating Elements) processes whole-genome and bisulfite sequencing of cell-free DNA into a single feature matrix, with a quality report for each sample.

The pipeline is written in Snakemake. A React front end and a FastAPI back end handle uploads and queue runs, and the application is packaged with Docker.
