
# Robust High-Fidelity Two-Qubit Entanglement

### Via a Detuned Anharmonic Multi-Tone Mølmer–Sørensen Gate

BSc Physics with Theoretical Physics — Imperial College London, May 2025.

**Authors:** Max Beliard and He Wang  
**Supervisors:** Florian Mintert and Nguyen Le

[Read the dissertation (PDF)](https://maxibld.github.io/maxbld.github.io/bachelor_thesis.pdf)

## Overview

This repository contains numerical work carried out as part of
our undergraduate research project at Imperial College London.

We investigated the robustness of entangling gates in trapped-ion
quantum computing against frequency drifts and fluctuations in
the amplitude of the driving fields.

Our approach combines a multitone extension of the
Mølmer–Sørensen gate with off-resonant sideband detunings,
anharmonic trapping potentials and polychromatic pulse shaping.

## Numerical methods

- Modelling of trapped-ion interaction Hamiltonians.
- Numerical propagation of quantum dynamics using QuTiP.
- Fourier parametrisation of control pulses.
- Numerical optimisation of gate fidelity.
- Sampling of amplitude errors and analysis of gate robustness.

## Results

For the optimised three-tone control pulse, our simulations
yielded an average fidelity of 0.9992 over sampled amplitude
errors of up to ±5% per Fourier tone.

The theoretical derivations, numerical methodology and
limitations are discussed in the accompanying dissertation.

## Dependencies

The numerical work was developed in Python using QuTiP.

Additional dependencies and instructions are provided
alongside the computational files.

## Selected results

### Fidelity distribution

![Fidelity distribution](final_image.png)

## Acknowledgements

We thank Florian Mintert and Nguyen Le for their supervision
and guidance throughout this project.

Department of Physics, Imperial College London, 2025.
