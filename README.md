# Fake News Detection

NLP and SVC based Fake news detection

## Overview

This repository contains a Jupyter notebook that demonstrates a pipeline for detecting fake news using NLP techniques and machine learning models. The primary analysis and experiments live in the notebook `main.ipynb`.

## Contents

- `main.ipynb` — exploratory analysis, preprocessing, feature extraction, model training and evaluation.

## Requirements

- Python 3.8+
- Recommended packages: `jupyter`, `numpy`, `pandas`, `scikit-learn`, `matplotlib`, `seaborn`, `nltk`, `transformers`, `torch`

Create and activate a virtual environment, then install dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install jupyter numpy pandas scikit-learn matplotlib seaborn nltk transformers torch


## Usage

Start Jupyter and open the notebook:

```bash
jupyter notebook main.ipynb
```

Inside the notebook you will find sections for:
- Loading / preparing a dataset (not included by default)
- Text cleaning and tokenization
- Feature engineering (TF-IDF, embeddings, etc.)
- Model training and evaluation (classical ML and optionally transformer-based models)

## Data
https://www.kaggle.com/clmentbisaillon/fake-and-real-news-dataset
## Notes

- For transformer-based experiments, prefer a GPU-enabled environment and install the appropriate CUDA-enabled `torch` build for your system.
- If you plan to run long training jobs, consider exporting trained models and using smaller sample datasets for iterative development.



## Contact

https://github.com/saumyaprakashnarayan 
www.linkedin.com/in/saumya-prakash-narayan