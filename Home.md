Welcome to the AFODS-Sensor-Fusion-Code wiki!

# Validation Script Usage and Reproducibility

This page documents the essential steps and scripts required to reproduce the quantitative results presented in **Section 4** of the manuscript (vehicles-3989222), specifically the True Positive Rate (TPR), False Positive Rate (FPR), and System Latency.

The scripts assume the environment is set up (see *Installation and Environment Setup* Wiki page).

## 1. Required Input Data

All scripts require access to the pre-processed sensor data logs (`.pkl` or similar files) generated during the validation trials. **These logs are NOT committed to this repository** due to size limitations.

* **Data Source:** Raw validation data must be fetched from the archived Zenodo deposit.
* **Archival Link:** [Insert DOI link to your Zenodo Data/Figures Deposit here]

## 2. Core Validation Scripts

The primary analysis pipeline is executed by the following scripts located in the `validation_scripts/` directory:

### A. `calculate_detection_metrics.py`

This script runs the core comparison of AFODS against the Baseline system across all 320 trials.

| Input Parameter | Description | Valid Options |
| :--- | :--- | :--- |
| `--condition` | Environmental condition for testing. | `night`, `rain`, `fog`, `daylight` |
| `--model` | System to evaluate. | `afods`, `baseline` |

**Execution Example (Reproducing Nighttime TPR):**
```bash
python validation_scripts/calculate_detection_metrics.py --condition night --model afods