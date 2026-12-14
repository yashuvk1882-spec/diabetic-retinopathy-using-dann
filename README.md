---
title: RetinaCare DANN Screening Demo
emoji: 👁️
colorFrom: blue
colorTo: indigo
sdk: docker
app_port: 8502
---

# Diabetic Retinopathy Domain Adaptation

This project includes:

1. Source-only baseline (train on source, test on target).
2. DANN model (Domain-Adversarial Neural Network) for domain adaptation.
3. 3-class research screening output.
4. Flask web app with explainability and deployment setup.

The public demo is for academic illustration only. It is not a medical device and must not be used to diagnose, rule out disease, or guide treatment. Do not upload identifiable or confidential patient images.

## 1) Environment Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## 2) Key DANN Defaults

- label scheme: `three`
- classes: `3`
- epochs: `15`
- backbone: `efficientnet_b2`

## 3) 3-Class Clinical Labels

- Class 0 (No DR): Patient is healthy. See you in a year for your annual checkup.
- Class 1 (Mild/Moderate): Early signs of disease detected. Schedule a routine appointment with an eye doctor to monitor.
- Class 2 (Severe/Proliferative): Vision-threatening disease detected. Urgent medical intervention required to prevent blindness.

Label mapping from 5-class DR labels:

- `0 -> 0`
- `1 -> 1`
- `2 -> 1`
- `3 -> 2`
- `4 -> 2`

## 4) Recommended DANN Run (DDR -> APTOS)

```bash
python -m src.train_dann \
  --source-csv data/ddr/DR_grading.csv \
  --source-img-dir data/ddr/DR_grading \
  --source-image-col id_code \
  --source-label-col diagnosis \
  --target-train-csv data/aptos/target_train_unlabeled.csv \
  --target-train-img-dir data/aptos/train_images \
  --target-train-image-col id_code \
  --target-test-csv data/aptos/target_test.csv \
  --target-test-img-dir data/aptos/train_images \
  --target-test-image-col id_code \
  --target-test-label-col diagnosis \
  --target-test-default-ext .png \
  --label-scheme three \
  --num-classes 3 \
  --backbone efficientnet_b2 \
  --img-size 260 \
  --epochs 15 \
  --batch-size 16 \
  --lr 5e-5 \
  --feature-lr-mult 0.2 \
  --class-head-lr-mult 1.0 \
  --domain-lr-mult 0.25 \
  --domain-loss-weight 0.5 \
  --warmup-epochs 2 \
  --entropy-weight 0.005 \
  --label-smoothing 0.05 \
  --model-selection target_acc \
  --output-dir outputs/dann_ddr_to_aptos_3class
```

## 5) Website Features

- Single-image triage with confidence bars.
- Grad-CAM heatmap overlay (explainability).
- Patient metadata fields (`Patient ID`, `Age`, `Pre-existing Conditions`).
- Downloadable clinical PDF report (includes metadata, prediction, confidence, doctor-signature line).
- Batch processing for multiple scans with summary and downloadable CSV.
- Admin dashboard with prediction history and metadata audit trail.
- Dedicated model metrics page with confusion matrix + DANN architecture diagram.

## 6) Run Website Locally

```bash
export FLASK_SECRET_KEY="$(python -c 'import secrets; print(secrets.token_hex(32))')"
export ADMIN_PASSWORD="$(python -c 'import secrets; print(secrets.token_urlsafe(24))')"
export ADMIN_USER=doctor
MODEL_PATH=models/best_dann.pt \
BACKBONE=efficientnet_b2 \
IMG_SIZE=260 \
python web_app.py
```

Open:

- `http://127.0.0.1:8502/` (screening)
- `http://127.0.0.1:8502/metrics` (academic metrics tab)
- `http://127.0.0.1:8502/login` (doctor login)
- `http://127.0.0.1:8502/admin` (admin dashboard)

Optional env vars:

- `WEB_DEVICE=cpu|mps|cuda|auto`
- `MAX_BATCH_FILES=100`
- `METRICS_DIR=outputs/dann_ddr_to_aptos_3class`
- `PRESENTATION_IDRID_ACCURACY=71.87`
- `PRESENTATION_URGENT_RECALL=79`

## 7) Main API Endpoints

- `POST /predict` (single image + metadata)
- `POST /predict-batch` (multiple images + metadata)
- `POST /report` (PDF generation from prediction payload)

## 8) Docker

Build image:

```bash
docker build -t retina-dann-web .
```

Run container:

```bash
docker run --rm -p 8502:8502 \
  -e PORT=8502 \
  -e MODEL_PATH=models/best_dann.pt \
  -e PUBLIC_DEMO=1 \
  -e BACKBONE=efficientnet_b2 \
  -e IMG_SIZE=260 \
  -e ADMIN_USER="${ADMIN_USER:-doctor}" \
  -e ADMIN_PASSWORD="${ADMIN_PASSWORD:?Set ADMIN_PASSWORD in your shell}" \
  -e FLASK_SECRET_KEY="${FLASK_SECRET_KEY:?Set FLASK_SECRET_KEY in your shell}" \
  retina-dann-web
```

Note: deployment must include the trained checkpoint at `MODEL_PATH`.

## 9) Publish a hosted demo with Hugging Face Spaces

GitHub stores the source code; it does not run this Flask/PyTorch backend. GitHub Pages only serves static files. This repository includes a Docker Space configuration so the same code can run on a Docker-capable host.

1. Sign in to Hugging Face and create a **new Space**. Choose **Docker** and set visibility to **Public** if you want anyone to use it.
2. In the new Space's **Settings**, create the variable `PUBLIC_DEMO` with value `1`. Public mode hides patient metadata fields, processes uploads without saving image files or prediction history in this app, and hides the admin/report controls.
3. Authenticate to Hugging Face on your computer using `hf auth login` (enter the token in the terminal prompt; never put it in this repository or share it in chat).
4. From this project folder, add the Space as a remote and push the code. Replace the placeholders with your Hugging Face username and Space name:

   ```bash
   git remote add hf https://huggingface.co/spaces/USERNAME/SPACE_NAME
   git push hf main
   ```

5. Wait for the Docker build to finish. The public app URL will be `https://USERNAME-SPACE_NAME.hf.space` (Hugging Face may normalize the Space name in this URL).

The app's included checkpoint is `models/best_dann.pt`. On a public Space, image uploads are processed for inference but are not retained by this app. Hosting providers may still process operational metadata under their own terms, so use only non-identifiable sample images. This is a demo, not a clinical service.
