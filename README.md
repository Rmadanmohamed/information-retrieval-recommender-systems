# Information Retrieval and Recommender Systems

## Overview and problem statement

Explore recommendation algorithms and evaluation using item similarity, transaction matrices and synthetic classification examples for information-retrieval study.

## Technology stack and prerequisites

Python 3 and a notebook runtime are required (exact version unspecified). [requirements.txt](requirements.txt) declares matplotlib, numpy, openpyxl, pandas, scikit-learn, seaborn; all versions are unpinned. Local Jupyter must be installed separately. A GPU may accelerate neural network experiments but is not a confirmed requirement.

## Project structure

- [irs-classification-recommender-experiment.ipynb](notebooks/irs-classification-recommender-experiment.ipynb) — notebook source.
- [irs-item-based-recommender.ipynb](notebooks/irs-item-based-recommender.ipynb) — notebook source.
- [irs-recommendation-assignment.ipynb](notebooks/irs-recommendation-assignment.ipynb) — notebook source.
- [requirements.txt](requirements.txt) — dependencies.
- [LICENSE](LICENSE) — repository license, separate from dataset rights.

## Dataset and preprocessing

The item-based notebook expects `Rec_sys_data.xlsx`; the assignment reads sheets `order` and `product`. Workbook provenance and license are unspecified. The classification notebook generates random features and three random recommendation classes (0–2). `user_recommendations.csv` is an output, not a prerequisite.

## Models and workflow

Cosine similarity drives item recommendations. The item-based notebook defines a holdout split and precision/recall-at-K function with K=10 and 20 neighbors. The synthetic classification notebook uses a stratified 80/20 split (seed 42), scaled KNN (5 neighbors), random forest (100 trees) and decision tree.

## Installation and execution

```bash
git clone https://github.com/Rmadanmohamed/information-retrieval-recommender-systems.git
cd information-retrieval-recommender-systems
python -m venv .venv
```

Activate with `source .venv/bin/activate` (Linux/macOS) or `.venv\Scripts\Activate.ps1` (Windows PowerShell).

```bash
python -m pip install -r requirements.txt
python -m pip install jupyter
jupyter notebook notebooks/irs-classification-recommender-experiment.ipynb
```

Alternatively, open the notebooks in Google Colab or the original Kaggle environment where applicable. For local execution, adjust environment-specific data paths in a local working copy. Exact compatible dependency versions and an end-to-end run have not been verified.

## Environment variables

No environment variables are required by the reviewed notebook sections. Dataset paths and model options are defined in cells.

## Usage, results and limitations

Run the relevant notebook with the workbook available in its working directory, or run the synthetic classification notebook without external data. The item-based notebook exposes `recommend_similar_items(item_id, top_n=10)` and `recommend_items_for_user(user_id, top_n=10, neighbors=20)` and writes `user_recommendations.csv`. Evaluation code includes precision/recall@10, weighted classification precision/recall/F1 and confusion matrices; no saved numeric metrics are present. Random labels do not demonstrate meaningful recommendation accuracy; validate against real held-out interactions.

## Testing and validation

No automated test suite is included. Run relevant cells with the required data and inspect generated evaluation outputs. No training or tests were executed in this documentation audit.

## Screenshots and demo

No standalone screenshots or verified live demo are included. Generate relevant charts by running the notebooks.

## Author

**Ramadan Mohamed Hassan** — AI Engineer | AI Researcher | AI Automation | LLM & RAG Systems | Machine Learning

[Portfolio](https://ramadan-ai-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/ramadan-mohamed-89085a366/) · [GitHub](https://github.com/Rmadanmohamed) · [Email](mailto:ramadanmohameddd3@gmail.com)
