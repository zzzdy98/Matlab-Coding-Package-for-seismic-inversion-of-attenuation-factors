# Matlab-Coding-Package-for-Seismic-Inversion-of-Attenuation-Factors

## Description

This repository provides a MATLAB coding package for seismic inversion of P- and S-wave attenuation factors within the frequency-dependent attenuative elastic impedance tensor (FDAEIT) framework.

The inversion implementation is based on the ensemble smoother with multiple data assimilation (ES-MDA) algorithm proposed by Liu and Grana (2018) and Grana et al. (2024). The original ES-MDA implementation is available at: https://github.com/seismicreservoirmodeling/SeReM.

**Note:** The ES-MDA algorithm files must be downloaded from the above repository and added to the MATLAB path before running the inversion code.

## Repository Contents

This package includes the following files and folders:

- Main_attenuation_inversion.m: Main MATLAB script for seismic attenuation inversion.
- LogModel.mat: Example well-log model provided as the input dataset.
- Subfunctions/: MATLAB functions required for FDAEIT modeling, seismic attenuation inversion, and result visualization.

## Reproducibility

The following steps can be followed to reproduce the inversion results:

- Download the ES-MDA algorithm from the SeReM repository.
- Add both the downloaded ES-MDA folder and the provided Subfunctions folder to the MATLAB path.
- Load the provided LogModel.mat file as the input well-log dataset.
- Run Main_attenuation_inversion.m to generate the frequency-dependent attenuative elastic impedance tensor and perform the inversion of P- and S-wave attenuation factors.

## Environment Requirements

- MATLAB R2015 or later.

## References
[1] M. Liu and D. Grana, “Stochastic nonlinear inversion of seismic data for the estimation of petroelastic properties using the ensemble smoother and data reparameterization,” Geophys., vol. 83,  no. 3, pp. M25–M39, Apr. 2018.

[2] D. Grana, M. Liu, and L. Figueiredo, “GeosPIn: A MATLAB library for geostatistical petrophysical inversion,” Geophys., vol. 89,  no. 5, pp. F77–F88, Jun. 2024.

## Contact

For questions or further information, please contact:

- Danyu Zhao
- zhaody23@mails.jlu.edu.cn
