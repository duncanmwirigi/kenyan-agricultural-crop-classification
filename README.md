# CNN Classification of Kenyan Market Farm Produce

Train and compare CNNs that classify **banana**, **maize**, **beans**, and **potato** images under four regularization settings:

1. No regularization  
2. Dropout only  
3. L2 only  
4. Dropout + L2 + early stopping  

## Run in Google Colab (recommended)

1. Open [Google Colab](https://colab.research.google.com/).
2. **File → Upload notebook** and choose either:
   - [`Crop_CNN_Colab.ipynb`](Crop_CNN_Colab.ipynb) (project root), or  
   - [`notebooks/crop_cnn_regularization.ipynb`](notebooks/crop_cnn_regularization.ipynb)
3. **Runtime → Change runtime type → GPU (T4)**.
4. **Runtime → Run all**.

The notebook will:

- Download a Fruits-360 subset mapped to Kenyan market staples (or use your own folder)
- Resize / normalize images and create an 80/20 train–validation split
- Train the four CNN configurations
- Plot training vs validation loss and accuracy
- Write a short report to `crop_cnn_workspace/outputs/regularization_report.md`

## Dataset

**Default:** [Fruits-360 / Fruit-Images-Dataset](https://github.com/Horea94/Fruit-Images-Dataset) folders mapped as:

| Class | Source folder |
|-------|----------------|
| banana | `Banana` |
| maize | `Corn` |
| beans | `Soybeans` / `Peas-green` |
| potato | `Potato White` / `Potato Red` |

**Kenya field photos (optional):** set `CUSTOM_DATA_DIR` in the notebook to an ImageFolder tree:

```text
kenya_crops/
  banana/
  maize/
  beans/
  potato/
```

Useful Kenya-relevant sources:

- [Image Safari](https://github.com/CIAT-Artemis/imagesafari-artemis-crop-images) (includes Kenya; AWS Open Data)
- [Eyes on the Ground](https://source.coop/lacuna/eyes-on-the-ground) (Kenyan smallholder field images)

## Local run

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/crop_cnn_regularization.ipynb
```

## Outputs

After a full run, see `crop_cnn_workspace/outputs/`:

- `training_curves_all.png` — loss/accuracy per config  
- `val_curves_comparison.png` / `acc_bars.png` — comparisons  
- `confusion_best.png` — best model confusion matrix  
- `results_summary.csv` — metrics table  
- `regularization_report.md` — short written report  
- `model_*.keras` — saved weights  

A report outline also lives in [`reports/REPORT.md`](reports/REPORT.md).
