# Repository Structure

## 1. Purpose

This document describes the planned folder organization of the Urban Traffic Intelligence project.

The repository is organized to separate datasets, experiments, source code, application components, configurations, tests, and generated outputs.

## 2. Planned Directory Structure

```text
Urban-Traffic-Intelligence/
├── data/
│   ├── raw/
│   ├── processed/
│   └── annotations/
├── notebooks/
├── src/
│   ├── data/
│   ├── models/
│   ├── training/
│   ├── detection/
│   ├── tracking/
│   └── analytics/
├── app/
│   └── components/
├── configs/
├── tests/
├── outputs/
├── docs/
├── requirements.txt
├── .gitignore
└── README.md
```

## 3. Directory Responsibilities

| Directory | Responsibility |
|---|---|
| `data/raw/` | Store original datasets and videos. |
| `data/processed/` | Store prepared and processed data. |
| `data/annotations/` | Store vehicle labels and bounding-box annotations. |
| `notebooks/` | Explore datasets, study CNN concepts, and experiment with models. |
| `src/data/` | Implement data loading and preprocessing utilities. |
| `src/models/` | Define and manage deep learning models. |
| `src/training/` | Implement model training and validation workflows. |
| `src/detection/` | Implement vehicle detection. |
| `src/tracking/` | Implement multi-object tracking. |
| `src/analytics/` | Calculate vehicle counts and traffic statistics. |
| `app/` | Develop the Streamlit dashboard. |
| `configs/` | Store model and application configurations. |
| `tests/` | Store automated tests. |
| `outputs/` | Store evaluation results and generated outputs. |
| `docs/` | Store project documentation. |

## 4. Root Files

- `requirements.txt`: Python project dependencies.
- `.gitignore`: Files and directories excluded from Git.
- `README.md`: Main project introduction and instructions.

## 5. Data and Model Storage Policy

Large datasets, raw traffic videos, and trained model checkpoints should not be committed directly to GitHub.

They will be stored locally or in an appropriate external storage location. The repository will contain the necessary documentation and configuration files.

## 6. Current Status

This directory structure is a proposed organization for the project. The folders and implementation files will be created progressively as development begins.
