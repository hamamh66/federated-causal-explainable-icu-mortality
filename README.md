# Federated, Causal, and Explainable ICU Mortality Prediction

An end-to-end, reproducible machine-learning pipeline for ICU mortality prediction that combines predictive modelling, nested feature selection, probability calibration, explainability, causal adjustment, and a federated-ready architecture.

The supplied Google Colab notebook runs on the open-access **eICU Collaborative Research Database Demo** and includes a synthetic smoke-test mode. It is intended as an auditable methodological demonstration—not as a clinically validated decision-support system.

## Overview

Clinical prediction models may discriminate well while remaining poorly calibrated, difficult to interpret, vulnerable to selection bias, or easily misread as causal. This repository brings several complementary checks into one seeded workflow:

- baseline mortality prediction with logistic regression, random forest, and gradient-boosted trees;
- repeated stratified cross-validation;
- leakage-controlled QPSO feature selection nested within outer cross-validation;
- probability calibration assessed beyond the Brier score;
- global and patient-level SHAP explanations;
- a one-at-a-time serum-lactate perturbation;
- confounder-adjusted g-computation with bootstrap confidence intervals; and
- hospital-level Federated Averaging (FedAvg), activated only when site-size requirements are met.

## Repository contents

```text
.
├── ICU_Mortality_Pipeline_v3.3_stats.ipynb  # Executable Colab workflow
└── README.md                                 # Repository documentation
```

The manuscript may be added separately if permitted by the target journal's sharing policy.

## Data modes

The notebook supports two modes through the `DATA_SOURCE` configuration variable:

| Mode | Purpose | Evidence status |
|---|---|---|
| `eicu_demo` | Runs the analysis on the open eICU demonstration release | Used for the reported empirical findings |
| `synthetic` | Verifies that the analytical workflow executes end to end | Software smoke test only; not clinical evidence |

The eICU demo preserves the `patient` and `lab` tables and a hospital identifier, allowing the authentic multicentre structure to be retained. It is nevertheless a small demonstration cohort, and its site sizes are insufficient for a credible federated-versus-centralized evaluation under the notebook's prespecified minimum-site criterion. FedAvg is therefore supplied as an architecture for appropriately powered data, not presented as an evaluated result on the demo release.

## Quick start in Google Colab

1. Download or clone this repository.
2. Open `ICU_Mortality_Pipeline_v3.3_stats.ipynb` in Google Colab.
3. Run the notebook first with:

   ```python
   DATA_SOURCE = "synthetic"
   ```

4. For the real demonstration analysis, obtain `patient.csv.gz` and `lab.csv.gz` from the [eICU Collaborative Research Database Demo](https://physionet.org/content/eicu-crd-demo/2.0.1/).
5. Place both files in one Google Drive directory and configure:

   ```python
   DATA_SOURCE = "eicu_demo"
   EICU_DEMO_DIR = "/content/drive/MyDrive/Datasets/EICU_DEMO"
   ```

6. Run all cells in order. Derived artifacts are written under:

   ```text
   MyDrive/Outputs/ICU_Mortality_Federated_Causal/
   ```

The demo project is openly accessible under its PhysioNet terms. A PhysioNet account and acceptance of the applicable data-use terms may still be requested by the hosting platform.

## Main configuration

Important settings are grouped near the beginning of the notebook:

```python
DATA_SOURCE   = "eicu_demo"  # or "synthetic"
PROJECT_NAME  = "ICU_Mortality_Federated_Causal"
EICU_DEMO_DIR = "/content/drive/MyDrive/Datasets/EICU_DEMO"
MIN_SITE_N    = 50
N_CV_REPEATS  = 6
N_OUTER_QPSO  = 5
N_CV_SPLITS   = 5
```

A fixed random seed is used throughout the stochastic stages. Changing the seed, dependency versions, data release, or configuration can change the numerical results.

## Software requirements

The notebook is designed for Python 3 in Google Colab. Its principal dependencies are:

- NumPy
- pandas
- SciPy
- scikit-learn
- XGBoost
- SHAP
- Matplotlib

The notebook installs `xgboost` and `shap` when required; the remaining packages are normally available in Colab.

## Outputs

Only derived artifacts should be exported. Depending on data coverage and enabled analyses, the notebook produces:

- a machine-readable run summary;
- a ranked SHAP feature table;
- discrimination, precision–recall, and calibration figures;
- feature-selection and explanation figures;
- lactate sensitivity and adjusted-association figures; and
- federated comparison outputs only when the minimum site-size condition is satisfied.

Raw patient-level records should not be committed to this repository or exported from a controlled analysis environment.

## Interpreting the causal layer

The g-computation result is reported as a **confounder-adjusted association** between above-median lactate and in-hospital mortality. Lactate is a severity marker rather than a manipulable treatment, important assumptions remain untestable, and residual confounding and selective measurement are plausible. The estimate must therefore not be interpreted as evidence that intervening on lactate would change mortality.

Likewise, the one-at-a-time lactate perturbation is a model-sensitivity probe. It is not an individualized treatment recommendation or an interventional effect.

## Scope and limitations

- The eICU demo analysis is a proof of concept based on a small retrospective cohort.
- No external validation on MIMIC-IV or the full eICU-CRD is included here.
- The demonstrated model is not suitable for bedside use or prospective clinical decision-making.
- Sparse lactate measurement limits the causal subset and may induce selection bias.
- The demo release does not contain sites large enough for the prespecified federated evaluation.
- The current model summarizes an ICU stay retrospectively rather than predicting at a fixed prospective horizon.
- Fairness, prospective utility, distribution shift, secure aggregation, and differential privacy require evaluation at scale.

## Scaling to credentialed datasets

The analytical scaffold can be adapted to the full eICU-CRD and MIMIC-IV after completing their current access and data-use requirements. At scale, external validation, subgroup performance, temporal prediction horizons, decision-curve analysis, privacy guarantees, and robust or personalized federated strategies should be treated as core study components.

## Reproducibility checklist

- Use the stated eICU demo release.
- Preserve the notebook's fixed seed and configuration.
- Execute cells sequentially in a fresh runtime.
- Record package and runtime versions with each run.
- Keep feature selection inside the outer cross-validation loop.
- Confirm lactate coverage and eligible hospital counts before interpreting downstream analyses.
- Export aggregates and figures only; never commit patient-level data.

## Citation

If this repository supports a publication, please cite the associated article. Repository users may also archive a release with Zenodo and add the resulting DOI here:

```bibtex
@software{Hamam_ICU_Mortality_Pipeline_2026,
  author  = {Hamam, H.},
  title   = {Federated, Causal, and Explainable ICU Mortality Prediction},
  year    = {2026},
  url     = {https://github.com/USERNAME/federated-causal-explainable-icu-mortality}
}
```

Replace `USERNAME` after the GitHub repository has been created.

## Responsible use

This software is provided for research and reproducibility. It has not been clinically validated, does not provide medical advice, and must not be used to diagnose patients, determine treatment, or make bedside decisions.

## License

No software license has yet been specified. Before making the repository public, add an appropriate `LICENSE` file and confirm that the selected license is compatible with all dependencies, data terms, and publication requirements. The eICU data remain governed by PhysioNet's applicable terms and are not redistributed here.
