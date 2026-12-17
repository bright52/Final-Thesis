# Dataset

The thesis uses the public Kaggle **"Network Intrusion Detection"** dataset, file **`Train_data.csv`**
(25,192 labelled connection records, 41 predictors + a `class` label with values `normal` / `anomaly`;
the feature schema is the NSL-KDD / KDD'99 schema).

1. Download `Train_data.csv` from the Kaggle dataset page: https://www.kaggle.com/datasets/sampadab17/network-intrusion-detection
2. Place it at `data/Train_data.csv`.
   (In Google Colab you can instead upload it to `/content/` — the notebook checks both locations.)

The file is **not** committed to this repository (see `.gitignore`); please respect the dataset's licence/terms on Kaggle.

Dataset: Sampada Bhosale, Network Intrusion Detection, Kaggle. The Kaggle page lists the licence as "Unknown", so the file is not redistributed here.

Expected profile (thesis Table 4.1): 25,192 rows, 0 missing values, 0 duplicates, 13,449 normal (53.39 %), 11,743 anomalous (46.61 %).
