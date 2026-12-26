# Sessions 04–05 — Binary Text Classification

This folder is prepared for the dataset files used by the upcoming practical notebook on binary text classification. The CSV files are not uploaded yet; they will be added after the repository file-transfer step is available.

## Dataset files

| File | Samples | Columns |
|---|---:|---|
| `train.csv` | 5,072 | `text`, `label` |
| `test.csv` | 1,260 | `text`, `label` |

Both files use a semicolon (`;`) as the CSV delimiter.

- `text`: input text
- `label`: binary target (0 or 1)

The training split is balanced: 2,536 samples for each class. The test split contains 625 samples of class 0 and 635 samples of class 1.

## Loading the data

```python
import pandas as pd

train_df = pd.read_csv("train.csv", sep=";")
test_df = pd.read_csv("test.csv", sep=";")
```

The notebook and its Google Colab link will be added when the notebook is ready.
