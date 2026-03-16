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

To run the demo that processes input images and produces visualization grids:

```bash
python scripts/demo_single_image.py --input data/demo_input --output data/demo_output/rembg_run
```

## Full pipeline visual test

```bash
python scripts/test_pipeline.py
```

## Batch preprocessing

```bash
python scripts/preprocess_cli.py \
  --input data/raw \
  --output data/processed \
  --denoise bilateral \
  --contrast clahe \
  --resize 224 \
  --num-workers 4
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
  --output models/checkpoints
```

## Train XGBoost model

```bash
python scripts/train_xgb_cli.py \
  --data-dir data/features \
  --estimators 100 \
  --max-depth 6 \
  --learning-rate 0.1 \
  --output models/xgboost
```

## Evaluate model

```bash
python scripts/evaluate_cli.py \
  --model-path models/checkpoints/best_model.pt \
  --test-data data/processed \
  --model-type cnn
```

## Run tests

```bash
pytest tests/ -v
```

## Suggested wiki usage note

If you are publishing this as a GitHub wiki, create each page as its own wiki page and copy the matching markdown from this bundle.
