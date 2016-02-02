# Models for Non-Linear Fitting

Here you find a description of the available fit-models in SpectraFox for [non-linear curve fitting](NonLinearFit).
You can always add multiple models to fit several spectral features, and couple the parameters in between the models.

## Distribution Models

- [Gaussian peak](FitModel_Gaussian)
- [Lorentzian peak](FitModel_Lorentzian)
- [Fermi-Dirac distribution](FitModel_FermiDirac)

## Interference Models

- [Fano function](FitModel_Fano)
- [Frota function and numeric derivative](FitModel_Frota)

## General Models

- [Polynomial function](FitModel_Polynomial)
- [Exponential function](FitModel_Exponential)

## Tip-Sample Convolution Models

The following fit functions are suited for scanning tunneling spectroscopy.
They calculate the current between tip and sample, and are able to return the differential conductance.
These fit-models require more calculation time, which is why their parameter space has to be configured accurately.

### Superconductors

- [BCS - normal tip / superconducting sample](FitModel_BCS_NormalTipSCSample)

### Inelastic Tunneling Spectroscopy \(IETS\)

- [spin-flip spectroscopy](FitModel_IETS_SpinFlip)
