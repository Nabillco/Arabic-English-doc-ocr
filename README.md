# Arabic-English Document OCR Pipeline

> High-accuracy OCR for Arabic & English documents — built to handle real-world low-quality, degraded, and old scanned images.

---

## Overview

This project is a production-grade OCR pipeline designed to extract text from **official Arabic and English documents** — even when the source image is blurry, noisy, low-resolution, or poorly scanned. It combines **classical computer vision preprocessing** with the **Surya OCR model** to achieve **97% accuracy** on a challenging low-quality document test set.

---

##  Key Features

- **Bilingual Support** — Handles Arabic (RTL) and English (LTR) in the same document
- **Adaptive Preprocessing** — Automatically analyzes image quality and selects the best enhancement strategy
- **Multiple Input Formats** — Supports `.pdf`, `.docx`, and image files (`.jpg`, `.png`, etc.)
- **RTL Reading Order** — Correctly sorts detected text blocks right-to-left for Arabic content
- **GPU Memory Optimized** — Configurable batch sizes to prevent VRAM out-of-memory errors
- **Surya OCR Backend** — State-of-the-art Arabic+English document recognition model
- **Quality-Aware Strategy Selection** — Tries multiple preprocessing strategies and picks the best result automatically

---

## Architecture

```
Input File (PDF / Image / DOCX)
        │
        ▼
┌─────────────────────┐
│  ImageQualityAnalyzer│  ← Laplacian blur, noise std, contrast, resolution scores
└────────┬────────────┘
         │  doc_type: printed_hq / printed_lq / low_quality / handwritten
         ▼
┌─────────────────────┐
│     Preprocessors    │  ← Generates candidate-enhanced versions of the image
│  - original          │
│  - deskew (Hough)    │
│  - gentle (unsharp)  │
│  - printed_std       │
│  - low_quality       │     ← Morphological Top-Hat + Otsu threshold
│  - handwriting       │     ← CLAHE on LAB L-channel
└────────┬────────────┘
         │  All candidates passed to Surya OCR
         ▼
┌─────────────────────┐
│   Surya OCR Engine   │  ← DetectionPredictor + RecognitionPredictor
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│     OCRScorer        │  ← Scores each candidate: mean_confidence × log(1 + total_chars)
└────────┬────────────┘
         │  Selects best strategy
         ▼
┌─────────────────────┐
│  RTL Reading Order   │  ← Sort top-to-bottom, then right-to-left per line
└────────┬────────────┘
         │
         ▼
     Extracted Text (plain string or structured dict)
```

---

## Preprocessing Strategies

| Strategy | Technique | Best For |
|---|---|---|
| `original` | No changes | Clean, high-quality images |
| `deskew` | Hough Line Transform → rotation correction | Slightly rotated scans |
| `gentle` | Upscale + mild unsharp mask | Good quality, slight blur |
| `printed_std` | Upscale + strong unsharp + LAB percentile normalization | Standard printed docs |
| `low_quality` | Morphological Black-Hat + Otsu threshold | Old, faded, blurry Arabic text |
| `handwriting` | CLAHE on LAB L-channel | Handwritten or low-contrast docs |

The pipeline runs **all applicable strategies** for the detected document type and selects the one scoring highest via the confidence-weighted scorer.

---

## Installation

```bash
git clone https://github.com/Nabillco/Arabic-English-doc-ocr.git
cd Arabic-English-doc-ocr
pip install surya-ocr opencv-python pillow langdetect python-docx pdfplumber pdf2image torch
```

> **Note:** `pdf2image` requires [Poppler](https://poppler.freedesktop.org/) to be installed on your system.

---

## Usage

### Basic Usage

```python
from main import process_contract

# Process any supported file
text = process_contract("document.pdf")
print(text)
```

### Structured Output (with bounding boxes & confidence scores)

```python
result = process_contract("document.jpg", return_structured=True)

for block in result["blocks"]:
    print(f"[{block['language']}] ({block['confidence']:.2f}) {block['text']}")
```

### Custom Configuration

```python
from main import get_pipeline

pipeline = get_pipeline(
    min_confidence=0.40,   # Filter out low-confidence detections
    dpi=400                # Higher DPI for very small-text documents
)

text = pipeline.process("contract.pdf")
```

### GPU Memory Management

If you're running into VRAM issues, tune these before importing:

```python
import os
os.environ["RECOGNITION_BATCH_SIZE"] = "4"   # Default 8 (~2GB VRAM)
os.environ["DETECTOR_BATCH_SIZE"] = "1"      # Default 2 (~1GB VRAM)

# Or fall back to CPU entirely:
os.environ["TORCH_DEVICE"] = "cpu"
```

---

## Supported Input Formats

| Format | Handling |
|---|---|
| `.pdf` | Converted to images at specified DPI, then OCR'd page by page |
| `.docx` | Native text extraction first; OCR only if no text found |
| `.jpg` / `.png` / other images | Direct image OCR |

---

## Results

| Dataset | Accuracy |
|---|---|
| Low-quality scanned documents (test set) | **97%** |

The test set consisted of degraded, old, and poorly scanned Arabic and English official documents — the most challenging real-world condition for OCR systems.

---

## Tech Stack

| Component | Technology |
|---|---|
| OCR Model | [Surya OCR](https://github.com/VikParuchuri/surya) |
| Image Processing | OpenCV, Pillow |
| Language Detection | `langdetect` |
| PDF Handling | `pdfplumber`, `pdf2image` |
| Deep Learning | PyTorch |
| Document Parsing | `python-docx` |

---

## Project Structure

```
Arabic-English-doc-ocr/
│
├── main.py                  # Full OCR pipeline (single-file implementation)
│   ├── ImageQualityAnalyzer # Quality scoring (blur, noise, contrast, resolution)
│   ├── Preprocessors        # All CV enhancement strategies
│   ├── OCRScorer            # Strategy selection via confidence scoring
│   └── ContractDocumentPipeline  # Main orchestrator class
```

---

## How RTL Ordering Works

Arabic is a right-to-left language. After OCR detection, text blocks are sorted using a two-pass algorithm:

1. **Top → Bottom**: Sort all bounding boxes by their top Y-coordinate
2. **Right → Left per line**: For blocks on the same horizontal level (within 1.5× line height tolerance), sort by right X-coordinate descending

This ensures proper reading order for mixed Arabic/English documents.

---

## Notes

- The pipeline is optimized for **official documents** (contracts, IDs, forms, certificates)
- Minimum confidence threshold defaults to `0.30` — lower this only if many words are missed
- For very large PDFs, consider processing page-by-page to manage memory
- DOCX files with embedded text skip OCR entirely for speed

---

## 🙋 Author

**Nabil** — [@Nabillco](https://github.com/Nabillco)
