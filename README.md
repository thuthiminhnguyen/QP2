# Unbiased and Consistent Nested Sampling via Sequential Monte Carlo

This repository contains code and report materials for Qualifying Paper 2, studying Adaptive Nested Sampling via Sequential Monte Carlo (ANS-SMC) and Adaptive Temperature-Annealed SMC (ATA-SMC) following Salomone et al. (2025), with a focus on the spike-and-slab phase-transition benchmark.

## What's Inside `report`

- **Paper Summary & Limitations:** Overview of ATA-SMC and ANS-SMC, discussion of the adaptation parameter $\alpha$ choices, and methodological limitations and trade-offs.
- **Algorithmic & Dimensionality Analysis:** Single-run diagnostics at $d = 10$ ($N = 10{,}000$) and $100$-run comparisons ($N = 1{,}000$) across $d \in \{2, 4, 6, 8, 10\}$.
- **Mini-Project 1 (Smoothed Barrier Schedule):** Derivation of $\lambda(\beta)$, $\Lambda(\beta)$, and $\beta_t^*$ along a sigmoid-smoothed threshold path, tested on $d = 2$.
- **Mini-Project 2 (ATA-SMC Investigation):** Tests with higher $\mathrm{ESS}_{\mathrm{target}}$, smaller/schedule-adaptive step sizes, and an exact rejection-sampling move step across $d \in \{2, 4, 6, 8, 10\}$.

## Key Takeaways

- **ANS-SMC** stays closely aligned with the true normalizing constant $Z$ across $d \in \{2, 4, 6, 8, 10\}$, and larger $\alpha$ gives denser thresholds with lower standard errors.
- **ATA-SMC** works well at low dimensions ($d = 2, 4$), but degrades at higher dimensions because of the phase transition and large proposal scales relative to the narrow spike in the original setup.
- **Mini-Project 1** produces a smooth barrier-based schedule and reasonable $Z$ estimates at $d = 2$, leaving schedule density, $\tau$, round-based refinement, and multi-modal diversity as open questions.
- **Mini-Project 2** shows that higher $\mathrm{ESS}_{\mathrm{target}}$ and smaller or schedule-adaptive step sizes still do not fully overcome higher-dimensional degradation (though schedule-adaptive step sizes help empirically in several settings without formal theory guarantees), while exact rejection sampling matches $Z$ closely when it finishes but suffers from very low acceptance rates and hits proposal caps in higher dimensions.

## Code Overview

- `ATA-SMC-exact.ipynb`: Runs an exact rejection-sampling move step inside ATA-SMC.
- `functions.ipynb`: Contains core utility functions, exact and MCMC samplers, and plotting helpers for NS, NS-SMC, ANS-SMC, TA-SMC, and ATA-SMC.
- `initial-analysis.ipynb`: Dissects how ATA-SMC and ANS-SMC behave on the spike-and-slab experiment with a single simulation.
- `local-barrier.ipynb`: Computes the local/cumulative barrier and builds an offline threshold schedule for NS-SMC.
- `low-dimension-ANS-SMC.ipynb`: Estimates normalizing constants across $d \in \{2, 4, 6, 8, 10\}$ using ANS-SMC.
- `low-dimension-ATA-SMC-adaptive.ipynb`: Estimates normalizing constants across $d \in \{2, 4, 6, 8, 10\}$ using ATA-SMC with schedule-adaptive step sizes.
- `low-dimension-ATA-SMC.ipynb`: Estimates normalizing constants across $d \in \{2, 4, 6, 8, 10\}$ using ATA-SMC with fixed step sizes.
- `ref-check.ipynb`: Cross-checks implementations and results against the reference source code.
- `spike-and-slab-2d.ipynb`: Visualizes the 2D spike-and-slab likelihood and posterior surfaces.

## Reference

- Salomone, R., South, L. F., Drovandi, C., Kroese, D. P., & Johansen, A. M. (2025). Unbiased and consistent nested sampling via sequential monte carlo. *Journal of the Royal Statistical Society Series B: Statistical Methodology*, 87, 1221–1238. https://doi.org/10.1093/jrsssb/qkaf015