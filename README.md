# Hubble Delay Fitting Analysis

This directory contains scripts and data for analyzing the Hubble tension using delay gravity models with real observational data.

## Directory Structure

```
hubble_delay/
├── scripts/                    # Analysis scripts
│   ├── fit_hubble_delay.py     # Basic Hubble delay fitting
│   ├── fit_hubble_delay_cov.py # Covariance matrix version
│   ├── h0Dl.py                # Data downloader
│   └── postprocess_h0.py      # Results postprocessing
├── data/
│   ├── raw/                   # Original downloaded data
│   └── processed/             # Cleaned and formatted data
│       ├── SN/                # Supernovae data
│       └── BAO/               # Baryon Acoustic Oscillation data
├── results/                   # Analysis results and plots
│   ├── sdss_sn/              # SN + SDSS BAO results
│   ├── sn_bao_cov_full/      # Full SN + BAO with covariance
│   └── sn_bao2_cov/          # SN + BAO2 with covariance
└── README.md                  # This file
```

## Data Sources

### Supernovae Data
- **Pantheon+SH0ES**: 1,701 Type Ia supernovae
- **Source**: Official Pantheon+SH0ES collaboration
- **Format**: CSV with columns `z`, `mu`, `sigma_mu`

### BAO Data
- **SDSS DR17**: Baryon Acoustic Oscillation measurements
- **BAO2**: DM/rd measurements at multiple redshifts
- **Format**: CSV with redshift and measurement columns

## Usage

### 1. Download Data
```bash
python scripts/h0Dl.py --all
```

### 2. Basic Fitting (without covariance)
```bash
python scripts/fit_hubble_delay.py \
  --sn data/processed/SN/pantheonplus.csv \
  --bao data/processed/BAO/SDSS_DR17_DV_over_rd.csv \
  --free-rd \
  --out results/basic_fit
```

### 3. Fitting with Covariance Matrices
```bash
python scripts/fit_hubble_delay_cov.py \
  --sn data/processed/SN/pantheonplus.csv \
  --sn-cov data/processed/SN/pantheonplus_cov.csv \
  --bao2 data/processed/BAO/bao_dm_h.csv \
  --bao2-cov-block data/processed/BAO/bao_dm_h_cov.csv \
  --free-rd \
  --out results/covariance_fit
```

## Key Features

- **Real observational data** from Pantheon+SH0ES and SDSS
- **Covariance matrix support** for proper error propagation
- **Multiple cosmological models** (CPL, wCDM, etc.)
- **Free rd parameter** for BAO analysis
- **Comprehensive plotting** and result visualization

## Results

The analysis produces:
- Fitted cosmological parameters (H₀, Ωₘ, w₀, wₐ, etc.)
- Chi-squared statistics and reduced chi-squared
- Fit plots for supernovae and BAO data
- JSON results files with all parameters

## Requirements

- Python 3.7+
- NumPy, SciPy, Pandas, Matplotlib
- Astropy (for cosmological calculations)

## Notes

- All data files are in CSV format for easy processing
- Covariance matrices are diagonal (uncorrelated errors)
- Results include both individual and combined analyses
- Free rd parameter allows for proper BAO distance scale analysis
