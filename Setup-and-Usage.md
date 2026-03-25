## Environment setup

Clone the repository and install dependencies.

```bash
git clone <repo-url>
cd PlantDisease
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Quick demo

To process manually added images or sample images from the dataset and produce visualization outputs:

```bash
python scripts/demo_single_image.py
```

You can also request a sampled run with a custom count:

```bash
python scripts/demo_single_image.py -n 20
```

## Extract features across the dataset

The repository includes a dataset-wide feature extraction script that writes a structured CSV:

```bash
python scripts/extract_features_dataset.py
```

This produces `data/processed/features.csv`.

## Create splits

```bash
python scripts/02_make_splits.py --manifest data/processed/manifest.csv --output data/splits
```

## Train CNN model

```bash
python scripts/train_cnn_cli.py \
  --data-dir data/processed \
  --backbone mobilenet_v3_small \
  --epochs 50 \
  --batch-size 32 \
  --learning-rate 0.001 \
  --augment \
  --scheduler cosine \
  --output models/cnn
```

## Train Random Forest model

```bash
python scripts/train_rf_cli.py \
  --train data/features/train.npz \
  --val data/features/val.npz \
  --n-estimators 300 \
  --output models/rf_ensemble
```

## Evaluate models

The current evaluation CLI is oriented to **CNN** and **XGBoost** entry points.

### CNN example

```bash
python scripts/evaluate_cli.py \
  --model cnn \
  --model-path models/cnn/best_model.pt \
  --test-dir data/processed/test \
  --img-size 224
```

### XGBoost example

```bash
python scripts/evaluate_cli.py \
  --model xgboost \
  --model-path models/xgboost/xgboost_model \
  --test-data data/features/test.npz
```

## Run tests

```bash
pytest tests/ -v
```

## Suggested wiki usage note

If you are publishing this bundle as a GitHub wiki, create each page as its own wiki page and copy the matching markdown into the repo wiki.
