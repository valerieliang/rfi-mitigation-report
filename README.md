# Learning the Eigenvalue Knee

**A Per-Interval Convolutional Neural Network for Radio Frequency Interference Detection in NISAR Level-0B Radar Data**

Valerie Liang (Johns Hopkins University). Mentor: Bo Huang, Jet Propulsion Laboratory. Co-mentor: Heresh Fattahi, Jet Propulsion Laboratory.
Caltech Summer Undergraduate Research Fellowship (SURF), Summer 2026.

- **[Report (PDF)](rfi-mitigation-report.pdf)**
- **[Slides (PDF)](surf-final-presentation.pdf)**

## Abstract

The NASA-ISRO Synthetic Aperture Radar (NISAR) mission records L-band data in a band it shares with many ground-based emitters, so its raw data picks up radio frequency interference (RFI). The Slow-Time Eigenvalue Decomposition (ST-EVD) pipeline removes RFI by finding the "knee" in the eigenvalue spectrum of each Coherent Processing Interval (CPI). The current thresholding stage sets one threshold per block of CPIs. As a result, it over-suppresses clean CPIs inside contaminated blocks and misses contaminated CPIs inside clean blocks.

This work replaces that stage with a convolutional neural network that predicts the knee index for each CPI on its own. The network is trained on clean NISAR Level-0 data with synthetic RFI injected at known power levels, so every training example has an exact label. It reaches 88.67% exact accuracy on held-out synthetic data, and it almost never flags a clean interval as contaminated. On real NISAR scenes it suppresses strong and moderate interference and leaves clean areas visibly unchanged. Weak interference, only slightly stronger than the surface return, is its main limitation.

## Results

Composite images of real NISAR scenes, unmitigated (before) and after CNN-EVD mitigation.

| Location | Before | After |
|---|---|---|
| Vienna, Austria | [before](figures/vienna/before.png) | [after](figures/vienna/after.png) |
| Lubbock, Texas | [before](figures/lubbock/before.png) | [after](figures/lubbock/after.png) |
| Midland, Texas | [before](figures/midland/before.png) | [after](figures/midland/after.png) |
| Mexico coast | [before](figures/mexico-coast/before.png) | [after](figures/mexico-coast/after.png) |
| Medicine Hat, Canada | [before](figures/medicine-hat/before.png) | [after](figures/medicine-hat/after.png) |
| Los Angeles, California | [before](figures/los-angeles/before.png) | [after](figures/los-angeles/after.png) |

## How to cite

See [CITATION.cff](CITATION.cff), or use the "Cite this repository" button on GitHub.

## License

The report, figures and slides are licensed under [CC BY 4.0](LICENSE).
