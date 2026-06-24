# ReneWind — Wind Turbine Failure Prediction

> **Category:** Machine Learning &nbsp;·&nbsp; **Type:** Jupyter notebook project

## Overview

# ReneWind: Predictive Maintenance for Wind Turbines

## 1\. Business Context & Objective

**Context:** As the world shifts towards renewable energy, the efficiency and reliability of wind turbines are paramount. Predictive maintenance, which involves using sensor data to predict component failures before they happen, is a key strategy for reducing operational costs. Unpredicted generator failures can lead to catastrophic damage and expensive replacements, whereas predicting a failure allows for a much cheaper repair.

**Business Objective:** ReneWind, a wind energy company, aims to minimize maintenance costs by predicting generator failures in their wind turbines. The core objective is to build a classification model that can accurately identify turbines at risk of failure based on sensor data.

**Understanding the Costs:** The model's predictions have direct financial implications:

  * **True Positives (TP):** Failures correctly predicted. **Cost = Repair Cost.**
  * **False Negatives (FN):** Real failures missed by the model. **Cost = Replacement Cost (Highest Cost).**
  * **False Positives (FP):** False alarms where no failure exists. **Cost = Inspection Cost (Lowest Cost).**



Given that **Replacement Cost >> Repair Cost > Inspection Cost**, our primary goal is to **minimize False Negatives**. Missing a failure is the most expensive mistake.

## 2\. Data Dictionary

The data is confidential and has been ciphered. We have two datasets:

  * **Train.csv:** 20,000 observations for training and tuning models.
  * **Test.csv:** 5,000 observations for final evaluation of the best model.



Both datasets contain:

  * **40 predictor variables (`V1` to `V40`):** Ciphered sensor readings.
  * **1 target variable (`Target`):**
    * `1`: Represents a generator failure.
    * `0`: Represents no failure.

## Project deep dive

This repository contains a complete, end-to-end notebook for **ReneWind**.
It walks through the full workflow — from framing the problem and exploring the
data, through modeling and evaluation, to the conclusions and recommendations.

- **23 code steps** of analysis and modeling
- Full outputs, tables, and visualizations preserved in the rendered HTML
- A runnable `notebook.ipynb` so you can re-execute and extend the work

## Tech stack

`google-generativeai`, `matplotlib`, `numpy`, `pandas`, `scikit-learn`, `seaborn`, `tensorflow`

## What's in this repo

| File | Description |
|------|-------------|
| [`notebook.ipynb`](notebook.ipynb) | The runnable notebook (code recovered from the original export) |
| [`renewind-failure-prediction.html`](renewind-failure-prediction.html) | Full rendered notebook with **all outputs & plots** preserved |
| `requirements.txt` | Python dependencies inferred from the notebook |

## View the notebook

GitHub renders `.ipynb` files inline — just open [`notebook.ipynb`](notebook.ipynb).
For the fully-rendered version with every saved output and figure:

- **Rendered notebook (nbviewer):** https://nbviewer.org/github/Porche22/renewind-failure-prediction/blob/main/notebook.ipynb
- **Rendered HTML export:** https://htmlpreview.github.io/?https://github.com/Porche22/renewind-failure-prediction/blob/main/renewind-failure-prediction.html

> Replace `Porche22` with your GitHub username after pushing.

## Run it locally

```bash
git clone https://github.com/Porche22/renewind-failure-prediction.git
cd renewind-failure-prediction
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

---

<sub>Notebook reconstructed from an nbconvert HTML export; code cells recovered
faithfully, rich outputs are preserved in the accompanying `.html`.</sub>
