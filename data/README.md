# B2 dataset - how to get the data

Wine Reviews (WineEnthusiast), Kaggle: https://www.kaggle.com/datasets/zynicide/wine-reviews
File needed: `winemag-data-130k-v2.csv`

**On Kaggle:** Add Input -> search `wine-reviews` (zynicide). The notebook finds it under `/kaggle/input` automatically.

**Locally:**
```bash
pip install kaggle        # put kaggle.json (Kaggle Account -> Create New Token) in ~/.kaggle/
kaggle datasets download -d zynicide/wine-reviews --unzip -p data/
```
Or download the zip from the Kaggle page and unzip it into this `data/` folder. **Do not commit the CSV.**
