<div align="center">

# HeteroST

### Uncertainty-Aware Heterogeneous Graph Learning for Spatial Transcriptomics Prediction from Histology

[![arXiv](https://img.shields.io/badge/arXiv-2612.07070-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.07070)
[![AAAI 2027](https://img.shields.io/badge/AAAI-2027-1f6feb?style=flat-square)](https://openreview.net/forum?id=CwiMvz226D)
[![OpenReview](https://img.shields.io/badge/OpenReview-Page-8e44ad?style=flat-square)](https://openreview.net/forum?id=CwiMvz226D)
[![Code](https://img.shields.io/badge/Code-1f883d?style=flat-square&logo=github&logoColor=white)](https://github.com/SIYIQ/HST)
[![Homepage](https://img.shields.io/badge/Homepage-siyiq.github.io-555555?style=flat-square)](https://siyiq.github.io/)

**Bai Sun**, **Jingkun Yu**, **Haoyang Li**

Intelligent Spatial Medicine Lab, Westlake University · Sun Yat-sen University

</div>

<p align="center">
  <img src="assets/overview.png" width="95%">
</p>

## Overview

**HeteroST** predicts spatial gene expression directly from H&E-stained histology slides by learning on a **heterogeneous graph** that unifies image and gene modalities, with explicit **uncertainty estimation**.

The pipeline has three parts:

1. **Input & feature extraction.** Tissue patches are embedded with a pathology foundation model (e.g. H0-mini) to obtain image embeddings; observed spots are encoded by a gene encoder, while masked spots are handled by an image-to-gene encoder that provides fallback gene embeddings.
2. **Heterogeneous graph transformer.** Image nodes and gene nodes are linked by two relation types — **spatial edges** (neighbours within 150 μm) and **morphological edges** (cosine similarity > 0.6) — and updated through heterogeneous message passing (HGT convolution layers × L).
3. **Prediction & uncertainty.** An MLP predictor outputs the predicted gene expression together with a per-gene uncertainty (log σ²) map. The model is supervised with a Gaussian-likelihood uncertainty loss, so predictions come with calibrated confidence rather than point estimates.

## Code

Training and evaluation code for the HEST-Bench experiments is available in **[SIYIQ/HST](https://github.com/SIYIQ/HST)**.

## Citation

```bibtex
@inproceedings{sun2027heterost,
  title     = {Uncertainty-Aware Heterogeneous Graph Learning for Spatial Transcriptomics Prediction from Histology},
  author    = {Sun, Bai and Yu, Jingkun and Li, Haoyang},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence (AAAI)},
  year      = {2027}
}
```

## Contact

- **Bai Sun** — [Homepage](https://siyiq.github.io/) · [Google Scholar](https://scholar.google.com/citations?hl=en&user=LPbZ54wAAAAJ) · baisun89@outlook.com
- Issues and pull requests are welcome.
