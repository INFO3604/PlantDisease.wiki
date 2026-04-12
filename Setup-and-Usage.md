# Setup and Usage

## Environment setup

Clone the repository and install dependencies.

```bash
git clone <repo-url>
cd PlantDisease
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Quick preprocessing demo

To process manually added images or sample images from the dataset:

```bash
python scripts/demo_single_image.py
```

You can also run with a custom sample count:

```bash
python scripts/demo_single_image.py -n 20
```

## Dataset-wide feature extraction

The updated repository extracts the full **109-feature** table with:

```bash
python scripts/extract_features_dataset.py
```

This writes the main feature table to `data/processed/features.csv`.

## Compare and export all classical models

A key updated workflow is:

```bash
python scripts/evaluate_all_classifiers.py
```

This script:

- trains all six traditional classifiers,
- evaluates them on the extracted feature table,
- exports trained model artifacts into `models/exports/`.

## Train a CNN model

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

## Train the Random Forest path directly

```bash
python scripts/train_rf_cli.py \
  --train data/features/train.npz \
  --val data/features/val.npz \
  --n-estimators 300 \
  --output models/rf_ensemble
```

## Evaluate models

The repository still includes the evaluation CLI:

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

## Run the web app

Because the application entry point lives at `webapp/app/main.py` and the app is written with Streamlit, the standard local launch command is:

```bash
streamlit run webapp/app/main.py
```

## What the app expects

The diagnosis page expects exported artifacts to exist, especially:

- `models/exports/svm.pkl`,
- `models/exports/class_names.json`,
- `models/exports/feature_columns.json`.

A practical setup flow is therefore:

1. install dependencies,
2. extract features,
3. run `evaluate_all_classifiers.py`,
4. launch the Streamlit app.

## Run tests

```bash
pytest tests/ -v
```

You can also run the acceptance script:

```bash
python test_acceptance_criteria.py
```

## Suggested wiki publishing note

If you are publishing this bundle as a GitHub wiki, create each page as its own wiki page and copy the matching markdown into the repository wiki.
