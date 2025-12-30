## Project Overview

**A two-stage deep learning and computer vision system for authenticating Aadhaar cards and detecting forgeries using ultra-strict pixel-perfect verification.**

- **Classification Module**: MobileNetV2 CNN for binary Aadhaar/Non-Aadhaar classification
- **Verification Module**: Four-metric image matching (SSIM, ORB, Histogram, Pixel-perfect)
- **Web Interface**: Flask application with drag-and-drop upload
- **Accuracy**: 95.7% overall (100% genuine detection, 90.9% forgery detection, 100% non-Aadhaar classification)

---

## System Architecture

### Two-Stage Pipeline

1. **Stage 1: Classification (Aadhaar Classifier)**
   - **Model**: MobileNetV2 transfer learning (ImageNet pre-trained)
   - **Input**: 224×224 RGB images
   - **Output**: Binary classification (Aadhaar/Non-Aadhaar) + confidence score
   - **Location**: `aadhaar_classifier/model/aadhar_model.keras` (20.3 MB)
   - **Inference**: ~200ms after initial model load (~8-10s first request)

2. **Stage 2: Verification (Forgery Verification)**
   - **Method**: Image matching against reference database
   - **Metrics**: 4 ultra-strict similarity measures
   - **Database**: 71 genuine Aadhaar reference images in `forgery_verification/reference_db/`
   - **Decision**: ALL 4 metrics must pass for verification
   - **Processing**: ~60-70 seconds per image (71 comparisons)

### Integration Layer

- **File**: `analyze_document.py`
- **Function**: `analyze_document(image_path, verbose=True)`
- **Thread-Safety**: Singleton pattern with double-checked locking for model
- **Returns**: JSON dict with classification + verification results

### Web Application

- **File**: `app_ui.py`
- **Framework**: Flask 3.0
- **Port**: localhost:5000
- **Routes**: 
  - `GET /` → Upload page
  - `POST /upload` → Process image
  - Result page with verdict display

---

## Verification Thresholds

### PIXEL-PERFECT MODE (4 Metrics)

| Metric | Threshold | Purpose | Strictness |
|--------|-----------|---------|------------|
| **SSIM** | ≥ 0.9999 | Structural similarity | 99.99% match required |
| **ORB** | ≥ 500 matches | Feature correspondence | 500+ perfect matches (distance <5) |
| **Histogram** | ≥ 0.9999 | Color distribution | 99.99% color correlation |
| **Pixel** | ≥ 0.9999 | Exact pixel comparison | 99.99% identical pixels |

**Decision Rule**: `if (SSIM ≥ 0.9999) AND (ORB ≥ 500) AND (Histogram ≥ 0.9999) AND (Pixel ≥ 0.9999)` → **MATCH_FOUND**, else → **FORGED**

