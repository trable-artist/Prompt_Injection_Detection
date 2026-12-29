# Prompt Injection Detection

I used Logistic Regression and TF-IDF to detect prompt injection attempts. The goal was to see how different text features and class weights affect the detection of malicious prompts.

## Results

All four models were evaluated on a strict test set of 1,983 prompts, including 623 attacks and 1,360 benign prompts.

| Model | Accuracy | Precision | Recall | F1-score |
|-------|----------|-----------|--------|----------|
| A | 99.09% | **99.67%** | 97.43% | 98.54% |
| B | 98.99% | 99.18% | 97.59% | 98.38% |
| C | 99.09% | 98.87% | **98.23%** | 98.55% |
| D | **99.19%** | 99.51% | 97.91% | **98.71%** |

Model D achieved the highest F1-score. It detected 610 out of 623 attacks and incorrectly flagged 3 benign prompts.

Model C detected two more attacks but produced four additional false positives.

## Approach

### Data preparation

- Checked for missing values and empty prompts.
- Removed duplicates and prompts with conflicting labels.
- Checked for overlapping prompts across the datasets.
- Used cosine similarity to identify near-duplicates with a similarity score of 0.95 or higher.

### Models

I trained four versions of Logistic Regression using different TF-IDF features and class weights.

| Model | Features | Class weights |
|-------|----------|---------------|
| A | Character n-grams (3–5) | Default |
| B | Character n-grams (3–5) | Balanced |
| C | Word n-grams (1–2) | Balanced |
| D | Character and word n-grams | Balanced |

### Threshold selection

I tested different decision thresholds on the validation set and selected the one with the highest F1-score for each model. These thresholds remained fixed during testing.

## Dataset

[Safe Guard Prompt Injection Dataset](https://huggingface.co/datasets/xTRam1/safe-guard-prompt-injection) from Hugging Face.

The original dataset contains 10,296 prompts with two labels:

- 0 — Benign
- 1 — Malicious

## Limitations

The training and test data come from the same dataset. The models may perform differently on prompts from other sources or on unfamiliar attack patterns.

## How to Run

You can run the [notebook](ML_Prompt_Injection.ipynb) in Google Colab or locally using Jupyter Notebook.

To install the required libraries locally, run the following command:

```bash
pip install -r requirements.txt
```

The dataset is downloaded automatically from Hugging Face.

## Libraries

- Scikit-learn
- Pandas
- NumPy
- SciPy
- Matplotlib
- Hugging Face Datasets
