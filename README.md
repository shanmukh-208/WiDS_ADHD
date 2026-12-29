# WiDS ADHD and Sex Prediction

**Pattern Recognition and Machine Learning course project · September–December 2026**

This notebook explores two binary labels from the [WiDS Datathon 2025 dataset](https://www.kaggle.com/competitions/widsdatathon2025/data), `ADHD_Outcome` and `Sex_F`. It compares models trained on questionnaire and demographic metadata, fMRI functional connectomes, and both feature groups together. The datathon dataset is from 2025. The course project ran in 2026.

## Approach

1. Join categorical metadata, quantitative metadata, connectivity features, and labels by participant ID. Drop the ID from the feature matrix.
2. Set aside a 20% holdout using the joint ADHD/sex labels for stratification, then run five-fold cross-validation on the development partition with the same stratification and seed 42.
3. Compare dummy and logistic-regression baselines against PCA and supervised feature-selection pipelines, tree-based classifiers, RBF SVM, and a probability-weighted ensemble.
4. Refit the selected ensemble on the development data. Report the saved holdout result and export test predictions separately for the ensemble and the exploratory SVM variant.

The project metric averages the positive-class F1 scores for the two labels. Samples positive on both targets receive weight 2, and the others receive weight 1.

## Recorded results

| Evaluation | ADHD F1 | Sex F1 | Project score |
| --- | ---: | ---: | ---: |
| Five-fold development CV, mean ± standard deviation | 0.881 ± 0.008 | 0.699 ± 0.028 | 0.790 ± 0.014 |
| 20% stratified holdout, 243 participants | 0.879 | 0.702 | 0.791 |

Both rows describe the original final ensemble. These are local course-project results on the supplied dataset. The SVM submission variant is a separate experiment. The model has no external or clinical validation.

## Run it

Use **Python 3.12**, a fresh Jupyter kernel, and the dataset from the [official Kaggle data page](https://www.kaggle.com/competitions/widsdatathon2025/data). Place the files under `data/` using the layout below. Follow the [competition rules](https://www.kaggle.com/competitions/widsdatathon2025/rules) for access and use. The full connectivity matrices take substantial memory to load and the complete tuning grid can take time on CPU.

```text
data/
├── Data Dictionary.xlsx
├── TRAIN_NEW/
│   ├── TRAIN_CATEGORICAL_METADATA_new.xlsx
│   ├── TRAIN_QUANTITATIVE_METADATA_new.xlsx
│   ├── TRAIN_FUNCTIONAL_CONNECTOME_MATRICES_new_36P_Pearson.csv
│   └── TRAINING_SOLUTIONS.xlsx
└── TEST/
    ├── TEST_CATEGORICAL.xlsx
    ├── TEST_QUANTITATIVE_METADATA.xlsx
    └── TEST_FUNCTIONAL_CONNECTOME_MATRICES.csv
```

Windows PowerShell, from the repository root:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt jupyterlab
.\.venv\Scripts\python.exe -m jupyterlab run_all.ipynb
```

Mac or Linux users can run the same commands with `python3.12 -m venv .venv` and `.venv/bin/python`. Select the project kernel, restart it, and run all cells in order. The notebook writes comparison tables, figures, and prediction files under the local `outputs/` directory. Run it locally with authorized data. The public notebook ships with cleared cell outputs.

## Repository map

| Path | Contents |
| --- | --- |
| [`run_all.ipynb`](run_all.ipynb) | Data join, evaluation, model comparison, holdout, and prediction exports |
| [`requirements.txt`](requirements.txt) | Recorded project environment |
| [`results/aggregate_scores.csv`](results/aggregate_scores.csv) | Aggregate CV and holdout scores transcribed from the supplied outputs |

The dataset was made available through [WiDS Worldwide](https://www.widsworldwide.org/get-inspired/blog/8th-annual-wids-datathon-challenges-unraveling-the-mysteries-of-the-female-brain/), the Healthy Brain Network, and the Reproducible Brain Charts project. Download the inputs from the official challenge. Raw data, participant identifiers, predictions, and notebook cell outputs stay local.
