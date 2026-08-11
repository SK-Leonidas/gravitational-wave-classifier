# Machine Learning Classification of Binary Neutron Star Remnants

Machine learning project for classifying the post-merger remnants of binary neutron star (BNS) mergers using gravitational-wave data and astrophysical observables.

This project was developed as part of my MSc in Artificial Intelligence and Machine Learning in Science at Queen Mary University of London, under the supervision of Dr. Michalis Agathos.

## Overview

Binary neutron star mergers are among the most energetic events in the Universe and produce gravitational waves as well as potentially observable electromagnetic counterparts.

One of the key questions following a BNS merger is the fate of the remnant. Depending on the physical properties of the system, the merger may result in:

- Prompt collapse to a black hole (PCBH)
- A short-lived hypermassive neutron star (HMNS)
- A long-lived hypermassive neutron star
- A surviving neutron star / no collapse

The aim of this project was to investigate whether machine learning models could classify these possible outcomes using information available from the binary inspiral and, where available, electromagnetic observations.

## Research Objective

The project builds upon existing work using machine learning to predict BNS post-merger outcomes from inspiral parameters.

The main objectives were to:

- Develop machine learning classifiers for BNS remnant outcomes.
- Investigate different levels of classification granularity.
- Analyse the relationship between physical parameters and remnant outcomes.
- Apply the trained classifiers to real gravitational-wave events.
- Investigate the effect of additional astrophysical information such as the neutron-star equation of state (EoS), kilonova (KN), and gamma-ray burst (GRB) observations.
- Use explainable AI techniques to understand the features influencing model predictions.

## Classification Tasks

Three classifiers were developed:

### Classifier A

Binary classification:

- Prompt collapse to a black hole (PCBH)
- Neutron-star remnant survival (RNS)

### Classifier B

Three-class classification:

- Prompt collapse to a black hole (PCBH)
- Hypermassive neutron star (HMNS)
- No collapse (NC)

### Classifier C

Four-class classification:

- Prompt collapse to a black hole (PCBH)
- Short-lived HMNS
- Long-lived HMNS
- No collapse (NC)

## Machine Learning Approach

The primary machine learning method used in the project was Gradient Boosted Decision Trees (GBDT).

The workflow included:

1. Loading and processing gravitational-wave and numerical-relativity datasets.
2. Preparing relevant physical parameters.
3. Data preprocessing and feature scaling.
4. Splitting data into training and validation sets.
5. Training Gradient Boosted Decision Tree classifiers.
6. Evaluating model performance using accuracy and Matthews Correlation Coefficient (MCC).
7. Analysing confusion matrices and classification behaviour.
8. Applying SHAP-based explainability techniques.
9. Applying the classifiers to real gravitational-wave events.

Key parameters investigated include:

- Total mass
- Mass ratio
- Mass-weighted tidal deformability
- Effective inspiral spin

Additional information was incorporated for selected analyses, including:

- Neutron-star equation of state constraints
- Kilonova observations
- Gamma-ray burst observations

## Results

The three classifiers achieved strong performance on the available datasets.

| Classifier | Task | Validation Accuracy | Validation MCC | Total Dataset Accuracy | Total Dataset MCC |
|------------|------|----------------------|----------------|------------------------|-------------------|
| Classifier A | Binary | 97.6% | 0.946 | 99.8% | 0.994 |
| Classifier B | Three-class | 94.1% | 0.909 | 99.1% | 0.985 |
| Classifier C | Four-class | 88.2% | 0.831 | 97.5% | 0.964 |

Classifier A achieved the strongest performance, while the more granular Classifier C showed the expected reduction in performance as the distinction between physically similar remnant scenarios became more difficult.

## Explainable AI

SHAP (SHapley Additive exPlanations) was used to investigate feature importance and understand the behaviour of the classifiers.

The analysis showed that the mass-weighted tidal deformability was consistently one of the most important features, with total mass also playing a major role in determining the predicted remnant outcome.

This provided an interpretable connection between the machine learning predictions and the underlying astrophysical parameters.

## Application to Real Events

The trained classifiers were applied to posterior samples from observed gravitational-wave events, including:

- GW170817
- GW190425

The analysis investigated how the predicted remnant probabilities changed when additional information was incorporated.

For GW170817, the models generally favoured a surviving neutron-star remnant, while the higher-mass GW190425 system strongly favoured prompt collapse to a black hole.

## Project Structure

The repository contains the different stages and iterations of the research project.

The Jupyter notebooks represent the development of the analysis over the course of the project, while the accompanying PDF documents contain research notes, progress reports, and the final research work.

### Main files

- `GW_ClassifierCode_August.ipynb` – August analysis
- `GW_ClassifierCode_August_v2 (1).ipynb` – updated August analysis
- `GW_ClassifierCode_July_v3.ipynb` – July analysis
- `GW_Classifier_Code_July.ipynb` – earlier July analysis
- `SK_GW_PROJECT_v_3.ipynb` – project analysis and modelling
- `GW170817.h5` – GW170817 posterior data
- `GW190425.h5` – GW190425 posterior data
- `GW170717+EoS.csv` – EoS-related dataset
- `dataset_classifierA.json` – dataset used for Classifier A
- `dataset_classifierBandC.json` – datasets used for Classifiers B and C

The different notebook versions have been retained to preserve the progression and development of the research rather than presenting only a final cleaned implementation.

## Technologies

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- SHAP
- h5py
- Astropy
- Gradient Boosted Decision Trees
- Explainable AI

## Data Sources

The project uses publicly available gravitational-wave and numerical-relativity-related data, including posterior samples for observed gravitational-wave events.

The analysis was informed by published research on machine-learning classification of binary neutron star merger remnants.

## Project History

This project was originally developed during my MSc research project in a separate GitHub repository.

The original repository contains the development history and commit record from the research period:

**Original repository:** https://github.com/SurendaranathK/GW-Classifier

This repository is maintained as part of my personal portfolio while preserving the original project files and analysis iterations.

## Academic Context

**Degree:** MSc Artificial Intelligence and Machine Learning in Science  
**University:** Queen Mary University of London  
**Supervisor:** Dr. Michalis Agathos

**Project:** Machine Learning Classification of Binary Neutron Star Remnants Using Gravitational Wave Data

## References

Puecher, A. & Dietrich, T. (2025). *A machine-learning classifier for the postmerger remnant of binary neutron stars.*

The relevant research paper is included in this repository as:

`2408.10678v2.pdf` 

##Author 

**Surendaranath Kanniyappan**