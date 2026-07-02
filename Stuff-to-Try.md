# Development Ideas

- [Joint embedding space for PE and Detection](#Joint-embedding-space-for-PE-and-Detection)

- [Combining Aframe BBH and BNS Models](#Combining-Aframe-BBH-and-BNS-Models)
  - Investigate methods for combining the existing Aframe BBH and BNS variants into a single detection statistic. Begin with simple approaches such as taking the maximum of the two model scores or explore lightweight fusion models (e.g., an MLP) that take either the final detection scores or the penultimate latent features from both networks as input. The goal is to leverage the complementary strengths of the two specialized models to produce an all-sky CBC search.

- [Unified Raw and Heterodyned Aframe Model](#Unified-Raw-and-Heterodyned-Aframe-Model)
  - Develop a single Aframe architecture that jointly processes both raw strain and heterodyned data. Each detector would provide one raw strain channel and ten heterodyned channels generated using BNS priors, for a total of 22 input channels (11 each for H1 and L1). The hypothesis is that jointly processing the raw strain data alongside multiple heterodyned channels could improve sensitivity across the CBC parameter space while maintaining a single unified architecture.


# Development Status

## Joint embedding space for PE and Detection

---

## Combining Aframe BBH and BNS Models

---

## Unified Raw and Heterodyned Aframe Model

---