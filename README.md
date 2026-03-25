# SH0ES Re-analysis: Joint Distributions

This repository contains a re-analysis of the SH0ES dataset using a joint-distribution based parameter estimation framework. The notebook explores covariance-aware fitting, distance-dependent parameter splitting, and model comparison to study how inferred parameters such as $H_0$ behave under different distance-threshold assumptions.

## Overview

The main analysis is implemented in the notebook:

- `SH0ES_Re_analysis_Joint_Analysis.ipynb`

The workflow includes:

- loading SH0ES FITS data products and auxiliary distance files,
- constructing and inverting the covariance matrix,
- reorganizing the likelihood/design matrix for parameter analysis,
- splitting selected parameters into short-distance and long-distance components,
- scanning critical distance thresholds,
- estimating best-fit parameters under each split,
- comparing models using information criteria such as AIC and related diagnostics,
- visualizing the behavior of parameters such as `bW`, `MB`, `ZW`, and `H0` across distance cuts.

## Scientific Goal

The notebook investigates whether allowing distance-dependent splits in selected calibration or nuisance parameters can improve the fit to the SH0ES data and potentially reveal transitions or systematic shifts across distance ranges.

In particular, the analysis focuses on joint parameter distributions and threshold-based modeling rather than relying only on a single global stationary parameterization.

## Dataset

The SH0ES dataset used in this analysis is available here:

- [PantheonPlusSH0ES DataRelease – SH0ES_Data](https://github.com/PantheonPlusSH0ES/DataRelease/tree/main/SH0ES_Data)

Typical files used by the notebook include:

- SH0ES FITS data arrays,
- covariance matrix files,
- likelihood/design matrix files,
- distance tables such as `distall.dat` and related inputs.

## Related Paper / Citation

If you use this repository, please cite the related paper:

**Mohit K. Sharma, Leandros Perivolaropoulos, and M. Sami**  
*Multi-Parameter Transitions in Cosmological Calibrators: A Resolution to the Hubble Tension from SH0ES Data Analysis*  
May 2, 2025  
ArXiv: `2504.19807 [astro-ph.CO]`

### BibTeX

```bibtex
@article{sharma2025multiparameter,
  title={Multi-Parameter Transitions in Cosmological Calibrators: A Resolution to the Hubble Tension from SH0ES Data Analysis},
  author={Sharma, Mohit K. and Perivolaropoulos, Leandros and Sami, M.},
  year={2025},
  eprint={2504.19807},
  archivePrefix={arXiv},
  primaryClass={astro-ph.CO}
}
```

## Requirements

The notebook uses Python with scientific computing libraries such as:

- `numpy`
- `pandas`
- `scipy`
- `matplotlib`
- `astropy`

Install them with:

```bash
pip install numpy pandas scipy matplotlib astropy
```

## How to Run

1. Clone this repository.
2. Download the required SH0ES data files from the dataset link above.
3. Update local file paths in the notebook if needed.
4. Open the notebook:

```bash
jupyter notebook SH0ES_Re_analysis_Joint_Analysis.ipynb
```

## Notes

- The current notebook uses local absolute file paths, so these may need to be changed before running on another machine.
- This repository is intended for reproducible exploration and further scientific inspection of SH0ES parameter behavior under split-distance models.

## Acknowledgement

Please also acknowledge the original SH0ES/Pantheon+ data release:

- [PantheonPlusSH0ES/DataRelease](https://github.com/PantheonPlusSH0ES/DataRelease)

## Repository Description

**Re-analysis of SH0ES data using joint-distribution based parameter estimation and distance-dependent split modeling.**
