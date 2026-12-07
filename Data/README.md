# Dataset files

The project uses the [Human Action Recognition dataset](https://www.kaggle.com/datasets/meetnagadia/human-action-recognition-har-dataset).

| Tracked file | CSV header | Role |
|---|---|---|
| [Training_set.csv](Training_set.csv) | `filename,label` | Labeled image records |
| [Testing_set.csv](Testing_set.csv) | `filename` | Unlabeled image records for prediction |

The first training rows include `Image_1.jpg,sitting` and `Image_2.jpg,using_laptop`. The testing CSV does not contain a label column, so classification accuracy cannot be calculated from it alone. Do not mix the separate train and test image directories merely because filenames overlap.

The [download example](download_data.txt) uses KaggleHub. After acquiring the dataset under its applicable terms, verify that images listed in each CSV exist under the expected directory before running the notebook. Record the downloaded dataset version; the existing download example requests the latest version, which may change.
