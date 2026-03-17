## Environment setup

Clone the repository and install dependencies.

```bash
git clone <repo-url>
cd PlantDisease
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scriptsctivate
pip install -r requirements.txt
```

## Quick demo

To process sample or manually added images and produce visualization outputs:

```bash
python scripts/demo_single_image.py
```

You can also sample a larger set of images:

```bash
python scripts/demo_single_image.py -n 20
```

## Create splits

```bash
python scripts/02_make_splits.py --manifest data/processed/manifest.csv --output data/splits
```

## Train CNN model

```bash
python scripts/train_cnn_cli.py   --data-dir data/processed   --backbone mobilenet_v3_small   --epochs 50   --batch-size 32   --learning-rate 0.001   --augment   --scheduler cosine   --output models/checkpoints
```

## Train Random Forest model

```bash
python scripts/train_rf_cli.py   --train data/features/train.npz   --val data/features/val.npz   --n-estimators 300   --output models/rf_ensemble
```

## Evaluate model

```bash
python scripts/evaluate_cli.py   --model-path models/checkpoints/best_model.pt   --test-data data/processed   --model-type cnn
```

## Run tests

```bash
pytest tests/ -v
```

## Suggested wiki usage note

If you are publishing this as a GitHub wiki, create each page as its own wiki page and copy the matching markdown from this bundle.
