# Fake News Detection

A small project demonstrating NLP-based fake news detection using classical ML (e.g., SVC) and optional transformer models. The primary work is in the notebook `main.ipynb`.

## Contents

- `main.ipynb` — exploratory analysis, preprocessing, feature extraction, model training and evaluation.

## Quick Start

1. Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
```

2. Install recommended packages:

```bash
pip install jupyter numpy pandas scikit-learn matplotlib seaborn nltk transformers torch
```

Or, if you create a `requirements.txt`, install with:

```bash
pip install -r requirements.txt
```

3. Start Jupyter and open the notebook:

```bash
jupyter notebook main.ipynb
```

## Notebook Overview

The notebook is organized into sections for:
- Data loading and inspection
- Text cleaning and tokenization
- Feature engineering (TF-IDF, embeddings)
- Model training and evaluation (classical ML and transformer experiments)

## Data

This repository does not include a dataset. Suggested public dataset:

- [Fake and Real News Dataset (Kaggle)](https://www.kaggle.com/clmentbisaillon/fake-and-real-news-dataset)

Place your dataset (CSV/JSON) in a known path and update the notebook cells that load data accordingly.

## Notes

- For transformer-based experiments, use a GPU-enabled environment and install a CUDA-enabled `torch` build appropriate for your system.
- Export trained models to disk for long-running experiments and use smaller sample datasets for iterative development.

## Contributing

If you'd like help expanding this project (adding a `requirements.txt`, training scripts, or a CLI), open an issue or request specific changes.

## Contact

- GitHub: https://github.com/saumyaprakashnarayan
- LinkedIn: https://www.linkedin.com/in/saumya-prakash-narayan

