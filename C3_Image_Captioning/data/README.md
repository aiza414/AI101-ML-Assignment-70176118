# C3 dataset: Flickr8k (Google Colab)

**Dataset:** Flickr8k, 8,091 images with 5 captions each (Kaggle: `adityajn105/flickr8k`).
https://www.kaggle.com/datasets/adityajn105/flickr8k
The data is **not in this repo**; the notebook downloads it.

**Platform:** Google Colab, T4 GPU. Hardware: `<GPU name>`, training time: `<minutes>`.

## How to run
1. Upload `C3_notebook.ipynb` to https://colab.research.google.com and set `Runtime -> Change runtime type -> T4 GPU`.
2. Run the first cell. Get the data in one of two ways:
   - **Kaggle (default):** paste your Kaggle API token (starts with `KGAT_`) when asked. It is never saved in the notebook. Do not commit it.
   - **Drive zip:** upload `flickr8k.zip` (with `Images/` and `captions.txt`) to My Drive and set `DATA_SOURCE = "drive_zip"`.
3. `Runtime -> Run all` (about 30-60 min). Use `QUICK_TEST = False`, seed 42.
4. Results are saved in Google Drive: `My Drive/AI101_C3/figures`. Do not upload `checkpoints/` or `*.pt` files to GitHub.

**Split:** 6,000 / 1,000 / 1,091 images (by image).
**Citation:** Hodosh, Young, Hockenmaier, "Framing image description as a ranking task," JAIR, 2013.
