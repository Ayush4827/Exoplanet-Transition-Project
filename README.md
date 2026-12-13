# Exoplanet Transit Detection and Characterisation

**Project:** Exoplanet Transit Detection using Kepler/TESS Photometric Data  
**Target Star:** Pi Mensae (π Mensae)  
**Planet of Interest:** π Mensae c  
**Repository:** [exoplanet-transit-winter-project](https://github.com/Nightwings24/exoplanet-transit-winter-project)

## 1. Project Overview

This project aims to detect and characterise exoplanets using photometric observations from space telescopes such as NASA's Kepler and TESS missions.

The primary objective is to analyse stellar light curves, identify periodic reductions in stellar brightness caused by planetary transits, and estimate important planetary parameters.

The project focuses on developing a reproducible scientific workflow involving astronomical data acquisition, preprocessing, transit detection, model fitting, and validation.

## 2. Objectives

- Retrieve real astronomical observations from NASA's MAST archive.
- Understand and analyse stellar photometric light curves.
- Perform data cleaning, quality filtering, and normalisation.
- Apply detrending techniques to remove instrumental and stellar variability.
- Detect periodic transit signals using the Box Least Squares (BLS) algorithm.
- Fit transit models to estimate planetary parameters.
- Validate detection reliability using injection-recovery experiments.

## 3. Current Work Completed

### A. Repository Setup and Environment

- Cloned the official project repository.
- Configured the Python environment in Google Colab.
- Installed the required scientific Python libraries:
  - `lightkurve`
  - `batman-package`
  - `wotan`
  - `tqdm`
- Imported NumPy and Matplotlib.
- Configured the repository's `src` directory for accessing the `transitpipe` package.

### B. Python Fundamentals

Worked through the introductory Python notebook (Notebook 00), covering the programming fundamentals required for subsequent astronomical data analysis.

The work was developed in a separate Jupyter notebook; integration into the main repository is pending verification.

### C. Target Selection

Selected **Pi Mensae (π Mensae)** as the target star, with particular interest in its confirmed exoplanet π Mensae c.

The target provides an opportunity to investigate transit photometry using real space-telescope observations.

### D. Initial Photometric Data Analysis

Prepared the initial analysis workflow for the target using Lightkurve.

The planned analysis includes:

- Searching and downloading TESS observations.
- Extracting PDCSAP and SAP flux measurements.
- Normalising the observed flux.
- Plotting the stellar light curve.
- Identifying observational gaps.
- Estimating photometric noise.
- Examining short-duration sections of the light curve.
- Investigating periodic variability using a Lomb–Scargle periodogram.

The initial analysis code has been prepared, but the complete execution and validation of these steps remain in progress.

## 4. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Primary programming language |
| NumPy | Numerical computations |
| Pandas | Data manipulation |
| Matplotlib | Scientific visualisation |
| Lightkurve | Astronomical light-curve analysis |
| Astropy | Astronomical computations |
| Batman | Transit light-curve modelling |
| Wotan | Light-curve detrending |
| SciPy | Scientific computing |
| Google Colab / Jupyter | Development environment |

## 5. Planned Methodology

The project will follow this workflow:

1. **Data Acquisition:** Retrieve photometric observations from MAST.
2. **Data Preprocessing:** Remove invalid observations, handle quality flags, and normalise flux.
3. **Detrending:** Remove long-term instrumental and stellar variability.
4. **Transit Detection:** Apply the Box Least Squares algorithm to identify periodic transit signals.
5. **Transit Modelling:** Fit a physical transit model to the detected signal.
6. **Parameter Estimation:** Estimate orbital period, transit depth, duration, and other relevant parameters.
7. **Validation:** Perform injection-recovery experiments to evaluate detection sensitivity and reliability.

## 6. Expected Outcomes

The final project aims to produce:

- Cleaned and detrended stellar light curves.
- Visualisation of potential transit events.
- Periodicity analysis and BLS periodograms.
- Best-fit transit models.
- Estimated planetary and orbital parameters.
- Validation results through injection-recovery experiments.
- A reproducible end-to-end exoplanet detection pipeline.

## 7. Project Status

**Current stage:** Initial setup and target-specific data analysis.

| Component | Status |
|---|---|
| Repository setup | Completed |
| Python environment setup | Completed |
| Python fundamentals notebook | Developed separately |
| Target selection (π Mensae) | Completed |
| Initial target-analysis code | Prepared |
| Complete light-curve analysis | In progress |
| Data preprocessing and detrending | Pending |
| BLS transit detection | Pending |
| Transit model fitting | Pending |
| Planetary parameter estimation | Pending |
| Injection-recovery validation | Pending |

## 8. References and Data Sources

- [NASA MAST Archive](https://mast.stsci.edu/)
- [TESS Mission](https://science.nasa.gov/mission/tess/)
- [Kepler Mission](https://science.nasa.gov/mission/kepler/)
- [Lightkurve Documentation](https://lightkurve.github.io/lightkurve/)
- [Astropy Documentation](https://docs.astropy.org/)

---

*This repository documents the ongoing development of an exoplanet transit detection and characterisation pipeline. Results and methodology will be updated as the project progresses.*
