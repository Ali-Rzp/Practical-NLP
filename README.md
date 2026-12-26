# Practical NLP

A collection of hands-on Jupyter notebooks for learning Natural Language Processing through practical Python examples.

## Session 01 — Text Processing and Linguistic Analysis

The first notebook follows a small text corpus through a practical NLP workflow:

- Corpus creation and inspection
- Lowercasing
- Punctuation and special-character removal
- Sentence and word tokenization
- Stop-word removal
- Stemming and lemmatization
- Part-of-speech (POS) tagging
- Chunking and parsing
- WordNet hypernyms and hyponyms
- Regular expressions: pattern matching, extraction, substitution, groups, and validation
- A combined preprocessing pipeline

## Session 02 — Text Representation and Embeddings

The second notebook introduces common ways to represent words and sentences as numerical vectors:

- Bag of Words (BoW)
- TF-IDF
- One-Hot Encoding
- Word2Vec
- FastText and subword information
- Sentence embeddings with Sentence Transformers
- Cosine similarity for comparing sentence embeddings

[Open the Session 02 notebook](Session-02/NLP_Session_2_Embeddings_Very_Simple.ipynb) · [Open Session 02 in Google Colab](https://colab.research.google.com/github/Ali-Rzp/Practical-NLP/blob/main/Session-02/NLP_Session_2_Embeddings_Very_Simple.ipynb)

The Word2Vec and FastText examples use a deliberately tiny toy corpus to demonstrate the APIs; their similarity results are not meaningful representations of language.

## Session 03 — Machine Learning for Text Classification

This session applies classical machine-learning algorithms to a multi-class text-classification task using the AG News dataset.

Topics and workflow:

- Dataset loading and exploratory data analysis
- Text cleaning and preprocessing
- TF-IDF feature extraction with unigrams and bigrams
- Training six classifiers: Logistic Regression, Multinomial Naive Bayes, Linear SVM, Decision Tree, Random Forest, and XGBoost
- Evaluation with Accuracy, Macro Precision, Macro Recall, Macro F1, and Weighted F1
- Classification reports, confusion matrices, and model comparison plots
- Measuring training and prediction time
- Predicting categories for new news samples

The notebook uses the full 120,000-example training split and keeps the original 7,600-example test split for final evaluation. All models use fixed baseline parameters; no hyperparameter tuning is performed.

In the recorded run, Linear SVM achieved the highest Macro F1 (**0.9202**) and an Accuracy of **0.9204**. Results and execution times may vary with the environment.

[Open the Session 03 notebook](Session-03/AG_News_Machine_Learning_Text_Classification.ipynb) · [Open Session 03 in Google Colab](https://colab.research.google.com/github/Ali-Rzp/Practical-NLP/blob/main/Session-03/AG_News_Machine_Learning_Text_Classification.ipynb)

## Sessions 04–05 — Binary Text Classification

The upcoming practical session uses a binary text-classification dataset with separate training and test CSV files. The dataset contains 5,072 training samples and 1,260 test samples, with `text` and `label` columns. The CSV delimiter is a semicolon (`;`).

[Open the Sessions 04–05 dataset folder](session-04-05/README.md)

The notebook and Google Colab link will be added when the notebook is available.

## Getting started

### Option 1: Google Colab

1. Choose a session notebook from the sections above.
2. Open it in this repository or use its Google Colab link.
3. Run the cells from top to bottom.

### Option 2: Run locally

Use Python 3.10 or newer.

```bash
git clone https://github.com/Ali-Rzp/Practical-NLP.git
cd Practical-NLP
python -m venv .venv
```

Activate the environment, then install dependencies:

**Windows PowerShell**
```powershell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter notebook
```

**macOS / Linux**
```bash
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

The Session 01 notebook downloads the required NLTK data packages (such as Punkt, stopwords, and WordNet) when the relevant cells run. The Session 03 notebook loads AG News through Hugging Face Datasets, so an internet connection is required when the dataset is not already cached.

## Repository structure

```text
Practical-NLP/
├── Session-01/
│   └── NLP_Text_Processing_and_Analysis.ipynb
├── Session-02/
│   └── NLP_Session_2_Embeddings_Very_Simple.ipynb
├── Session-03/
│   └── AG_News_Machine_Learning_Text_Classification.ipynb
├── README.md
└── requirements.txt
```

## Notes

- Run the notebook cells in order because later sections reuse objects and resources created earlier.
- The examples use English text and English-language resources.
- Preprocessing choices are task-dependent; removing punctuation or stop words is not always appropriate for every NLP application.
