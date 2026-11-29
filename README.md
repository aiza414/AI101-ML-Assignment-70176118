# AI-101 Machine Learning Assignment - Three Data Modalities

| Field | Value |
|---|---|
| Name | `Aiza Mehmood` |
| Roll No | `70176118` |
| Section | `A` |
| Course | AI-101 Introduction to Artificial Intelligence, Fall 2026, The University of Lahore |

## Tasks attempted (graded)

| Pool | Task | Notebook | Report |
|---|---|---|---|
| A - Numerical | A1 Breast Cancer Diagnosis | [A1_notebook.ipynb](A1_Breast_Cancer/A1_notebook.ipynb) | [PDF](A1_Breast_Cancer/report/) |
| B - Numerical + Text | B2 Wine Review Scores | [B2_notebook.ipynb](B2_Wine_Reviews/B2_notebook.ipynb) | [PDF](B2_Wine_Reviews/report/) |
| C - Seq2Seq | C3 Image Captioning | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [PDF](C3_Image_Captioning/report/) |

Bonus tasks: none

## How to run
```bash
python -m venv venv && source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```
* **A1** - runs locally in a few minutes (dataset is bundled with scikit-learn).
* **B2** - needs `winemag-data-130k-v2.csv` (see `B2_Wine_Reviews/data/README.md`); runs locally or on Kaggle.
* **C3** - run on Google Colab . Upload C3_notebook.ipynb, run the first cell (it mounts Google Drive and downloads Flickr8k), then Runtime -> Run all. Step-by-step instructions: C3_Image_Captioning/data/README.md. Outputs are saved to figures/; cached features and weights (*.pt) are not committed.

Random seed used everywhere: **42**.  AI-use statement: see [AI_DISCLOSURE.md](AI_DISCLOSURE.md).
