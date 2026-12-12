---
title: "Moment Tensor Estimation under 3D Earth-Structure Uncertainty"
excerpt: "Quantifying how velocity-model uncertainty and seismic noise affect Bayesian moment tensor estimates, in collaboration with Lawrence Livermore National Laboratory"
collection: projects
order: 1
---

The seismic moment tensor describes the size and style of faulting in an earthquake (or the nature of other seismic sources, such as explosions). It is routinely estimated by fitting observed waveforms with synthetic waveforms computed in an assumed model of Earth structure. Those structural models are themselves uncertain, and that uncertainty is rarely carried through into moment tensor estimates.

**Tomographic model uncertainty.** During my 2025 internship in the Lawrence Livermore National Laboratory (LLNL) Data Science Summer Institute, I ran parallel full-waveform tomographic inversions on LLNL high-performance computing systems using Salvus. These inversions produced an ensemble of data-derived velocity models, which we used to quantify how velocity-model uncertainty propagates into moment tensor estimates. A manuscript on this work is in review at *JGR: Solid Earth*. I also contributed to LLNL's [mttime](https://github.com/LLNL/mttime) Python moment tensor inversion package.

**Noise covariances and samplers.** In 2026 I returned to LLNL's Atmospheric, Earth, & Energy Division. I compiled a large global seismic station dataset to characterize station-to-station variability in ambient noise correlation, and calibrated the [pocoMC](https://pocomc.readthedocs.io/) sampler, originally developed for astrophysics, for Bayesian seismic source inversion.

**Complex earthquake sequences.** With collaborators, I have applied massively parallel grid-search moment tensor inversion to the 2025 Santorini seismic swarm to quantify source uncertainty across a complex sequence.
