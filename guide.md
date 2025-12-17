# Competition Overview: CSIRO - Image2Biomass Prediction

## Description

The goal of this competition is to build models that predict pasture biomass using pasture images, ground-truth measurements, and publicly available datasets. Farmers will utilize these models to determine when and how to graze their livestock. The dataset includes professionally annotated data covering Australian pastures across various seasons, regions, and species mixes, along with NDVI values to enhance model performance.

### The Problem

Farmers need to accurately assess if there is enough grass for their herds to ensure animal welfare and consistent production. Current methods have significant limitations:

- **"Clip and weigh":** Accurate but slow and impossible to scale.
- **Plate/Capacitance meters:** Unreliable in variable conditions.
- **Remote sensing:** Enables broad monitoring but requires manual validation and cannot separate biomass by species.

---

## Evaluation

Model performance is evaluated using a **globally weighted coefficient of determination** ($R^2$) computed over all image and target pairs combined.

### Target Weights

Each row is weighted based on its target type as follows:

| Target | Weight |
|--------|--------|
| `Dry_Total_g` | 0.5 |
| `GDM_g` | 0.2 |
| `Dry_Green_g` | 0.1 |
| `Dry_Dead_g` | 0.1 |
| `Dry_Clover_g` | 0.1 |

### R² Calculation

The weighted coefficient of determination $R^2_w$ is calculated as:

$$R^2_w = 1 - \frac{SS_{res}}{SS_{tot}}$$

where the global weighted mean $\bar{y}_w$ is defined as:

$$\bar{y}_w = \frac{\sum_j w_j \cdot y_j}{\sum_j w_j}$$

#### Components

The calculation is composed of two main sums:

- **Residual Sum of Squares ($SS_{res}$):** Measures the total error of the model's predictions.

$$SS_{res} = \sum_j w_j \cdot (y_j - \hat{y}_j)^2$$

- **Total Sum of Squares ($SS_{tot}$):** Measures the total weighted variance in the data.

$$SS_{tot} = \sum_j w_j \cdot (y_j - \bar{y}_w)^2$$

#### Terms

| Term | Definition |
|------|------------|
| $y_j$ | Ground-truth value for data point $j$ |
| $\hat{y}_j$ | Model prediction for data point $j$ |
| $w_j$ | Per-row weight based on the target type |
| $\bar{y}_w$ | Global weighted mean of all ground-truth values |

### Submission Format

Submissions must be a CSV in **long format** containing exactly two columns:

1. `sample_id`: Constructed from the image ID and target_name pair.
2. `target`: The predicted biomass value in grams.

The file must contain one row per (image, target) pair, resulting in **5 rows for each image** in the test set.

---

## Timeline

| Milestone | Date |
|-----------|------|
| Start Date | October 28, 2025 |
| Entry Deadline | January 21, 2026 |
| Team Merger Deadline | January 21, 2026 |
| Final Submission Deadline | January 28, 2026 |

> All deadlines are at **11:59 PM UTC**.

---

## Prizes

Total prize pool: **$75,000**

| Place | Prize |
|-------|-------|
| 🥇 1st | $50,000 |
| 🥈 2nd | $20,000 |
| 🥉 3rd | $5,000 |

---

## Code Requirements

This is a **code competition** where submissions must be made through Notebooks.

| Requirement | Specification |
|-------------|---------------|
| Runtime | CPU and GPU Notebooks must run in $\leq$ 9 hours |
| Internet | Access must be **disabled** |
| External Data | Freely and publicly available external data, including pre-trained models, is allowed |

---

## Host and Acknowledgements

- **Host:** CSIRO (Commonwealth Scientific and Industrial Research Organization), Australia's national science agency.
- **Partners:** Meat & Livestock Australia (MLA) provided the images, and the work is supported by FrontierSI.
