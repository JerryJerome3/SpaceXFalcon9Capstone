# SpaceX Falcon 9 Landing Outcomes
**IBM Data Science Capstone · Python · SQL · Data visualization · Classification**

This project asks how well four classifiers can distinguish first-stage landing outcomes in a historical Falcon 9 dataset. It includes API and web collection labs, data-quality checks, SQL exploration, visualizations, and a model comparison. The modeling snapshot covers **90 launches from June 2010 to November 2020**.

**Start here:** [SQL analysis](SpaceXEDA.ipynb) · [Exploratory charts](SpaceXEDAVisualization.ipynb) · [Modeling notebook](SpaceXPredictive_Analysis.ipynb)

![From 2010 to 2020, the share labeled successful rose across the periods shown. On the 18-row test set, logistic regression and SVM each scored 15 correct, compared with 12 for the majority-class baseline.](docs/falcon9-results.svg)

## What the data shows

- **The share labeled successful changed over time.** It was 0 of 5 in 2010–2013, 9 of 20 in 2014–2016, and 51 of 65 in 2017–2020. The earliest group is small, and these counts do not isolate the effects of hardware changes, mission mix, or attempted landings.
- **Logistic regression and SVM tied on the held-out split.** Each correctly classified 15 of 18 launches. Each caught all 12 positive labels but predicted success for three of six negative labels.
- **Training cross-validation and test performance told different stories.** The decision tree had the highest training cross-validation score in this replay, but matched the majority-class baseline on the held-out split. With 18 test cases, one different prediction moves accuracy by 5.6 percentage points.

### Held-out model comparison

| Model | Correct / 18 | Accuracy | F1 (success class) |
| --- | ---: | ---: | ---: |
| Logistic regression | 15 | 83.3% | 0.889 |
| Support vector machine | 15 | 83.3% | 0.889 |
| K-nearest neighbors | 14 | 77.8% | 0.833 |
| Decision tree | 12 | 66.7% | 0.769 |
| Majority-class baseline (always predicts success) | 12 | 66.7% | 0.800 |

Results are from one replay of the model cells using the IBM-provided label and feature snapshots, the notebook's stratified 80/20 split (`random_state=2`), and NumPy seed 2 before fitting. The baseline predicts the majority class in the training split.

## Project walkthrough

| Stage | Notebook | What to look for |
| --- | --- | --- |
| Collect | [API collection](SpaceX_DataCollection.ipynb) · [Web scraping](SpaceXDataCollectionWithWebScraping.ipynb) | Parse historical records and assemble launch-level data. |
| Prepare | [Data wrangling](SpaceXDataWrangling.ipynb) | Audit missing values and duplicates; distinguish explicitly failed landings from unknown or unattempted landings. |
| Explore | [SQL EDA](SpaceXEDA.ipynb) · [EDA and feature engineering](SpaceXEDAVisualization.ipynb) | Query launch records, compare recorded outcomes, and one-hot encode features. |
| Visualize | [Interactive map](SpaceXInteractiveVisuals.ipynb) | Explore launch sites and clustered observations in a separate Folium lab. |
| Evaluate | [Predictive analysis](SpaceXPredictive_Analysis.ipynb) | Compare four classifiers; inspect class-level errors on a held-out split. |

## Reproduce the model results

In a Python 3.12 environment:

```bash
python -m pip install -r requirements.txt
python -m notebook
```

Open [Predictive Analysis](SpaceXPredictive_Analysis.ipynb), run the cells from the top, and set `np.random.seed(2)` after imports, before model fitting, to match the replay. The notebook downloads the [IBM labels](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBM-DS0321EN-SkillsNetwork/datasets/dataset_part_2.csv) and [encoded features](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBM-DS0321EN-SkillsNetwork/datasets/dataset_part_3.csv); both are needed. The labs use separate upstream snapshots and do **not** run as a single end-to-end pipeline. The visual summaries in this README are based on the modeling label snapshot, not the separate map dataset.

## Limitations and next steps

- **What the label measures:** `Class` measures first-stage landing, not overall mission success. The IBM modeling snapshot labels 21 unknown or unattempted (`None …`) outcomes as 0. The revised wrangling notebook would instead leave those outcomes unlabeled; its export was **not** used for the model scores above.
- **Validation:** The holdout is random, not chronological. The scaler is fitted on the training split but outside the inner cross-validation folds. For a stronger comparison, move preprocessing into a fitted pipeline for each fold and validate on launches later in time.
- **Intended use:** This is a historical course project, not a forecast of current performance. Before interpreting any model as a pre-launch forecast, verify when each feature becomes available.

**Author:** Jerry Jerome · **Source:** IBM Skills Network course materials and the public launch records cited in the collection notebooks.
