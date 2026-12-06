# Multimodal Information Retrieval – Assignment 1

**Group 28 | BITS Pilani**

![Python](https://img.shields.io/badge/Python-3.11-blue)
![PaddleOCR](https://img.shields.io/badge/PaddleOCR-3.2.0-green)
![CUDA](https://img.shields.io/badge/CUDA-12.9-green)
![Status](https://img.shields.io/badge/Status-In%20Development-orange)

## 📌 Project Overview

This academic project develops a **Multimodal Information Retrieval (MMIR) system** for retrieving relevant document pages containing textual and visual information, including financial reports, tables and structured business documents.

The current implementation focuses on dataset preparation, GPU-accelerated Optical Character Recognition (OCR), text preprocessing, and lexical indexing. These components establish the foundation for subsequent textual, visual and multimodal retrieval and ranking.

## 🎯 Project Objectives

- Explore and validate the TAT-DQA and DUDE document collections.
- Extract text directly from document images using PaddleOCR.
- Preserve document and page identifiers and OCR metadata.
- Normalize, tokenize, remove stopwords and apply stemming or lemmatization.
- Construct inverted and positional indexes for efficient lexical and phrase retrieval.
- Prepare reusable outputs for subsequent retrieval, ranking and evaluation components.

## 📂 Dataset Description

The current corpus combines two document collections supplied as filtered Parquet files, with associated training query annotations.

| Dataset | Description | Pages |
|---|---|---:|
| TAT-DQA | Financial documents containing text and tables | 6,102 |
| DUDE | Diverse document images and layouts | 3,906 |
| **Total** | | **10,008** |

### Input files

| File | Purpose |
|---|---|
| `TAT-DQA_filter.parquet` | TAT-DQA document pages |
| `DUDE_filter.parquet` | DUDE document pages |
| `annotations_top1_negative/TAT-DQA_train.jsonl` | TAT-DQA training annotations |
| `annotations_top1_negative/DUDE_train.jsonl` | DUDE training annotations |

### Reference corpus statistics

The following figures were recorded during an earlier corpus processing run and are reference values, not a claim that the current local GPU run has completed.

| Metric | Value |
|---|---:|
| Total pages | 10,008 |
| Unique page identifiers | 10,008 |
| Unique documents | 930 |
| Successful OCR pages | 9,992 |
| Empty OCR pages | 16 |
| Extracted words | 4,013,036 |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[TAT-DQA Parquet] --> C[Dataset ingestion and validation]
    B[DUDE Parquet] --> C
    C --> D[Document image extraction]
    D --> E[GPU OCR - PP-OCRv5]
    E --> F[OCR corpus and metadata]
    E --> G[Progress and checkpoint files]
    F --> H[Text preprocessing]
    H --> I[Inverted index]
    F --> J[Position-preserving tokenization]
    J --> K[Positional index]
    I --> L[Lexical retrieval - planned]
    K --> L
    D -.-> M[Visual feature extraction - planned]
    L --> N[Multimodal ranking and evaluation - planned]
    M --> N
```

## 📁 Project Structure

```text
Multimodal-Information-Retrieval--Assignment-1_Group28/
├── 01_dataset_preprocessing_indexing/
│   ├── data/
│   │   ├── raw/
│   │   └── processed/
│   ├── indexes/
│   ├── outputs/
│   └── src/
├── environments/                  # Local virtual environments; not committed
├── README.md
└── .gitignore                     # Recommended
```

| Directory | Purpose |
|---|---|
| `data/raw/` | Original datasets and annotations |
| `data/processed/` | OCR corpus and preprocessed document records |
| `indexes/` | Serialized retrieval indexes |
| `outputs/` | Reports, OCR samples, progress and error information |
| `src/` | Python processing scripts |
| `environments/` | Isolated local Python environments |

## ⚙️ Implementation Workflow

### 1. Dataset ingestion and exploration

Load Parquet datasets using Pandas and PyArrow, inspect schemas, validate images and metadata, examine missing values and duplicates, and assign unique page identifiers that distinguish source datasets.

### 2. GPU-accelerated OCR

Extract document images and recognize English text using PaddleOCR 3.2.0 with PP-OCRv5 on `gpu:0`. Preserve recognized text, confidence scores and bounding boxes where available. The batch workflow uses progress, checkpoint and error files; resume behavior should be verified before restarting an interrupted run.

### 3. Text preprocessing

- Normalize case and textual content.
- Tokenize document text and remove unwanted punctuation.
- Remove common English stopwords while preserving important negations such as `no`, `not`, `never` and `without`.
- Preserve meaningful numeric tokens for financial documents.
- Apply stemming or lemmatization for lexical indexing.
- Maintain a separate position-preserving token stream for phrase queries.

### 4. Inverted index

Map normalized terms to the pages in which they occur. Illustrative structure:

```python
{
    "financial": ["TAT-DQA::doc1::page1", "DUDE::doc2::page3"],
    "report": ["TAT-DQA::doc1::page1"]
}
```

### 5. Positional index

Map terms to their token positions within individual pages. Illustrative structure:

```python
{
    "financial": {"TAT-DQA::doc1::page1": [0, 5]},
    "report": {"TAT-DQA::doc1::page1": [1]}
}
```

Retain stopwords and original token offsets in the phrase-query stream so that removed words do not create false phrase matches. Apply compatible tokenization to queries.

### 6. Output generation

Generate structured corpus records, document metadata, processing reports and serialized indexes for downstream retrieval components.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.11 | Core implementation |
| VS Code / Jupyter | Local development and execution |
| Google Colab / Drive | Earlier development and storage |
| PaddleOCR 3.2.0 | Document text recognition |
| PaddlePaddle GPU | GPU inference framework |
| CUDA / cuDNN | GPU acceleration |
| OpenCV / Pillow | Image processing |
| Pandas / PyArrow | Dataset and Parquet processing |
| NumPy | Numerical operations |
| NLTK / Regular expressions | Text preprocessing |
| JSON / JSONL / Pickle | Metadata, checkpoints and index serialization |

## 💻 Verified Local Environment

| Component | Configuration |
|---|---|
| Operating system | Windows |
| Python | 3.11.9 (64-bit) |
| GPU | NVIDIA GeForce RTX 5060 Laptop GPU, 8 GB |
| PaddlePaddle package | `3.0.0.dev20250717` |
| PaddlePaddle runtime | 3.0.0 |
| PaddleOCR | 3.2.0 |
| CUDA build | 12.9 |
| cuDNN | 9.9.0 |
| OCR model | PP-OCRv5 |
| Device | `gpu:0` |

The GPU tensor computation, OCR model initialization and synthetic-image text extraction tests passed. The development PaddlePaddle wheel is hardware-specific and is not a universal installation recommendation.

## 🚀 Getting Started

### 1. Clone the repository

Clone this repository using GitHub's **Code** menu, then open the repository root in VS Code.

### 2. Create the main Python environment

Run the following in PowerShell with Python 3.11 installed:

```powershell
py -3.11 -m venv .venv
& .\.venv\Scripts\python.exe -m pip install --upgrade pip
& .\.venv\Scripts\python.exe -m pip install pandas pyarrow numpy pillow nltk ipykernel
& .\.venv\Scripts\python.exe -m nltk.downloader stopwords
```

Select `.venv` as the VS Code notebook kernel.

### 3. Configure the isolated OCR environment

```powershell
py -3.11 -m venv environments\paddleocr_gpu_py311
$OCR_PYTHON = ".\environments\paddleocr_gpu_py311\Scripts\python.exe"
& $OCR_PYTHON -m pip install --upgrade pip setuptools wheel
```

For the verified RTX 5060 Windows configuration, the following CUDA 12.9 development wheel was used:

```powershell
$PADDLE_WHEEL = "https://paddle-qa.bj.bcebos.com/paddle-pipeline/Develop-TagBuild-Training-Windows-Gpu-Cuda12.9-Cudnn9.9-Trt10.5-Mkl-Avx-VS2019-SelfBuiltPypiUse/86d658f56ebf3a5a7b2b33ace48f22d10680d311/paddlepaddle_gpu-3.0.0.dev20250717-cp311-cp311-win_amd64.whl"
& $OCR_PYTHON -m pip install $PADDLE_WHEEL
& $OCR_PYTHON -m pip install paddleocr==3.2.0
```

The wheel and its CUDA dependencies require several gigabytes of downloads. For other hardware, select a compatible build using the [PaddlePaddle installation documentation](https://www.paddlepaddle.org.cn/en/install/quick). The development wheel's future availability is not guaranteed.

### 4. Verify GPU computation

```powershell
nvidia-smi
& $OCR_PYTHON -c "import paddle; paddle.set_device('gpu:0'); x=paddle.to_tensor([1.,2.,3.]); print(x.place, (x+x).numpy())"
```

Expected result: a GPU tensor and values `[2. 4. 6.]`.

### 5. Prepare and process the datasets

1. Place the input Parquet files and annotations in the configured data directories.
2. Update notebook and batch configuration paths for your local repository.
3. Run dataset exploration and image validation.
4. Initialize OCR models and execute a real-page sample test.
5. Run `process_all_images_ocr.py` using `ocr_batch_configuration.json` and the dedicated OCR interpreter.
6. Monitor OCR progress, checkpoints, errors and GPU utilization.
7. After corpus extraction completes, execute text preprocessing and index construction.
8. Validate page coverage, index integrity and phrase-query behavior.

The full OCR job may take several hours. Actual throughput must be measured on the target machine.

## 📊 Deliverables and Implementation Status

| Component | Output / artifact | Status |
|---|---|---|
| Dataset exploration | `dataset_exploration_report.json` | Implemented |
| Image validation | `image_validation.parquet` | Generated locally |
| GPU OCR setup | Dedicated Python environment | Verified |
| OCR sample | `tat_dqa_sample_ocr.json`, `tat_dqa_sample_ocr.txt` | Generated locally |
| Batch OCR | `process_all_images_ocr.py`, `ocr_batch_configuration.json` | Execution started; completion unverified |
| OCR monitoring | `ocr_processing_progress.json`, `ocr_checkpoint.jsonl`, `ocr_errors.jsonl` | Files created |
| Processed corpus | `processed_documents.parquet`, `processed_documents.jsonl` | Earlier implementation; local regeneration pending verification |
| Document metadata | `document_metadata.csv` | Earlier implementation |
| Inverted index | `inverted_index.pkl` | Earlier implementation |
| Positional index | `positional_index.pkl` | Earlier implementation |
| Multimodal retrieval and evaluation | Retrieval and ranking components | Planned / downstream scope |

## 🔒 Repository Management

Keep source code, notebooks, configuration templates and documentation under version control. Do not commit local virtual environments, model caches, large datasets, generated indexes or machine-specific credentials. A suggested `.gitignore` is:

```gitignore
.venv/
environments/
__pycache__/
.ipynb_checkpoints/
.env
*.pyc
**/data/raw/
**/data/processed/
**/indexes/*.pkl
**/ocr_checkpoint.jsonl
**/ocr_errors.jsonl
**/ocr_processing_progress.json
.paddlex/
.paddleocr/
```

Share large artifacts separately where dataset licenses and institutional policies permit. Only load trusted Pickle files.

## 🔮 Future Enhancements

- Boolean, phrase and proximity query processing.
- TF-IDF and BM25 lexical ranking.
- Semantic retrieval using text embeddings.
- Visual feature extraction and image embeddings.
- Multimodal fusion and relevance ranking.
- Evaluation using Precision@K, Recall@K, MRR and nDCG.
- Interactive document search interface.

## 👥 Team Information

**Institution:** BITS Pilani  
**Assignment:** Multimodal Information Retrieval – Assignment 1  
**Group:** 28

The dataset preprocessing, OCR and indexing module provides the document corpus and lexical indexes for downstream team components.

## 📄 Acknowledgements

This project uses the TAT-DQA and DUDE datasets for academic research. We acknowledge the dataset creators and the open-source communities behind PaddleOCR, PaddlePaddle, NLTK and the Python data ecosystem.

- [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)
- [PaddlePaddle](https://github.com/PaddlePaddle/Paddle)
- [NLTK](https://www.nltk.org/)

---

**Academic project — work in progress.** Dataset statistics, local execution status and retrieval evaluation results will be updated as implementation progresses.
